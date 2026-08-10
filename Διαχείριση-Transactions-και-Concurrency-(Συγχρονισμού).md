Για την ασφαλή και αξιόπιστη υλοποίηση της διαδικασίας Φόρτισης Ηλεκτρικού Οχήματος (EV Charging) σε C# / EF Core, η διαχείριση Transactions και Concurrency (Συγχρονισμού) είναι κρίσιμη.

Σε ένα σύστημα φόρτισης, πολλαπλές διεργασίες (π.χ. ασύγχρονα telemetry events από τον σταθμό φόρτισης, αιτήματα τερματισμού/έναρξης από το Mobile App, background billing jobs) προσπαθούν να ενημερώσουν ταυτόχρονα το υπόλοιπο του χρήστη, την κατάσταση της συνεδρίας (Session) ή τη συνολική ενέργεια (kWh).

Μ## οντέλο Δεδομένων (Domain Models)

Ορίζουμε τις οντότητες με υποστήριξη Optimistic Concurrency Token (RowVersion).

`using System.ComponentModel.DataAnnotations;

public class Wallet
{
    public Guid Id { get; set; };
    public Guid UserId { get; set; };
    public decimal Balance { get; set; };

    // Concurrency Token για Optimistic Locking
    [Timestamp]
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();
}

public enum SessionStatus
{
    Pending,
    Active,
    Completed,
    Failed
}

public class ChargingSession
{
    public Guid Id { get; set; };
    public Guid UserId { get; set; };
    public Guid ChargerId { get; set; };
    public decimal TotalKwh { get; set; };
    public decimal TotalCost { get; set; };
    public SessionStatus Status { get; set; };
    
    public DateTime StartedAt { get; set; };
    public DateTime? EndedAt { get; set; };

    [Timestamp]
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();
}`

## Fluent API Configuration (DbContext)

Εναλλακτικά, χρήση  Data Annotations ([Timestamp]), ορίζουμε το RowVersion στο DbContext:

`protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Wallet>()
        .Property(w => w.RowVersion)
        .IsRowVersion();

    modelBuilder.Entity<ChargingSession>()
        .Property(cs => cs.RowVersion)
        .IsRowVersion();
}`

## Υλοποίηση Financial Transaction (Start Session & Pre-Authorization)

Κατά την έναρξη φόρτισης, θέλουμε Isolation Level: ReadCommitted ή RepeatableRead και χρήση Pessimistic Locking ή αυστηρού Transaction, ώστε να δεσμευτούν τα χρήματα χωρίς race condition.

`public async Task<bool> StartChargingSessionAsync(Guid userId, Guid chargerId, decimal preAuthAmount)
{
    // Χρήση Execution Strategy για υποστήριξη Retries σε περιπτώσεις Transient Failure ( Postgres)
    var strategy = _context.Database.CreateExecutionStrategy();

    return await strategy.ExecuteAsync(async () =>
    {
        using var transaction = await _context.Database.BeginTransactionAsync(
            System.Data.IsolationLevel.ReadCommitted
        );

        try
        {
            // 1. Pessimistic Lock / Raw SQL lock αν η βάση το υποστηρίζει (π.χ. PostgreSQL / SQL Server)
            // Για PostgreSQL: SELECT * FROM "Wallets" WHERE "UserId" = @p0 FOR UPDATE
            var wallet = await _context.Wallets
                .FirstOrDefaultAsync(w => w.UserId == userId);

            if (wallet == null || wallet.Balance < preAuthAmount)
            {
                // Ανεπαρκές υπόλοιπο
                await transaction.RollbackAsync();
                return false;
            }

            // 2. Δέσμευση ποσού
            wallet.Balance -= preAuthAmount;

            // 3. Δημιουργία Session
            var session = new ChargingSession
            {
                Id = Guid.NewGuid(),
                UserId = userId,
                ChargerId = chargerId,
                TotalKwh = 0,
                TotalCost = preAuthAmount,
                Status = SessionStatus.Active,
                StartedAt = DateTime.UtcNow
            };

            _context.ChargingSessions.Add(session);

            // 4. Αποθήκευση & Commit
            await _context.SaveChangesAsync();
            await transaction.CommitAsync();

            return true;
        }
        catch (Exception ex)
        {
            await transaction.RollbackAsync();
            // Logging exception
            throw;
        }
    });
}`

## Διαχείριση Telemetry Updates με Optimistic Concurrency & Retry Pattern

Όταν ο φορτιστής στέλνει συνεχώς ενημερώσεις (kWh), χρησιμοποιούμε Optimistic Concurrency με Automatic Retry για την αντιμετώπιση συγκρούσεων (DbUpdateConcurrencyException).

`public async Task UpdateChargingProgressAsync(Guid sessionId, decimal addedKwh, decimal incrementalCost)
{
    int maxRetries = 3;
    int currentAttempt = 0;
    bool saved = false;

    while (!saved && currentAttempt < maxRetries)
    {
        try
        {
            currentAttempt++;

            // Διαβάζουμε την τρέχουσα κατάσταση
            var session = await _context.ChargingSessions
                .FirstOrDefaultAsync(s => s.Id == sessionId);

            if (session == null || session.Status != SessionStatus.Active)
            {
                throw new InvalidOperationException("To Session δεν είναι ενεργό.");
            }

            // Ενημέρωση δεδομένων
            session.TotalKwh += addedKwh;
            session.TotalCost += incrementalCost;

            // Προσπάθεια αποθήκευσης
            await _context.SaveChangesAsync();
            saved = true; // Επιτυχία
        }
        catch (DbUpdateConcurrencyException ex)
        {
            if (currentAttempt >= maxRetries)
            {
                // Αποτυχία μετά από όλες τις προσπάθειες - Handling/Logging
                throw new Exception("Αποτυχία ενημέρωσης φόρτισης λόγω αυξημένου Concurrency.", ex);
            }

            // Client Wins / Refresh Strategy:
            // Επαναφέρουμε το Entity state από τη βάση για να πάρουμε το νέο RowVersion και ξαναπροσπαθούμε
            foreach (var entry in ex.Entries)
            {
                if (entry.Entity is ChargingSession)
                {
                    var proposedValues = entry.CurrentValues;
                    var databaseValues = await entry.GetDatabaseValuesAsync();

                    if (databaseValues == null)
                    {
                        throw new Exception("Το Session διαγράφηκε από άλλη διεργασία.");
                    }

                    // Ανανεώνουμε τα αρχικά values ώστε το EF Core να δει τη νέα έκδοση
                    entry.OriginalValues.SetValues(databaseValues);
                }
            }

            // Μικρή καθυστέρηση (Backoff) πριν το retry
            await Task.Delay(50 * currentAttempt);
        }
    }
}`