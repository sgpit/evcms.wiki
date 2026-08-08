Ενα SQL σενάριο με δοκιμαστικά δεδομένα (Seed Data) και παραδείγματα queries για έλεγχο των Exclusion Constraints.

Ακολουθεί ένα πλήρες σενάριο SQL που περιλαμβάνει:
* Seed Data (Δοκιμαστικά Δεδομένα): Αρχικοποίηση χρηστών, σταθμών, connectors και μιας επιβεβαιωμένης κράτησης.
* Test Cases (Δοκιμές Exclusion Constraint): Παραδείγματα που αποδεικνύουν στην πράξη πότε η PostgreSQL απορρίπτει μια κράτηση λόγω επικάλυψης και πότε την επιτρέπει.

### Seed Data (Εισαγωγή Αρχικών Δεδομένων)

`1. ΧΡΗΣΤΕΣ (identity.users)

INSERT INTO identity.users (user_id, email, password_hash, full_name, role) VALUES 
('11111111-1111-1111-1111-111111111111', 'yiannis@example.com', 'hash_123', 'Γιάννης Παπαδόπουλος', 'driver'),
('22222222-2222-2222-2222-222222222222', 'eleni@example.com', 'hash_456', 'Ελένη Γεωργίου', 'driver');



2. ΣΤΑΘΜΟΣ & CONNECTORS (station schema)

Εισαγωγή Σταθμού Φόρτισης στο Περιστέρι

INSERT INTO station.charging_stations (station_id, name, address, metadata) VALUES 
('33333333-3333-3333-3333-333333333333', 'Peristeri Fast Hub', 'Λεωφ. Παναγή Τσαλδάρη 50', '{"operator": "EVCharge_GR", "max_station_power_kw": 150}'::jsonb);

-- Εισαγωγή Connector 1 (CCS2 - 50kW)
INSERT INTO station.connectors (connector_id, station_id, connector_number, max_power_kw, type) VALUES 
('44444444-4444-4444-4444-444444444444', '33333333-3333-3333-3333-333333333333', 1, 50.00, 'CCS');


3. ΑΡΧΙΚΗ ΕΠΙΒΕΒΑΙΩΜΕΝΗ ΚΡΑΤΗΣΗ (reservation.bookings)

Ο Γιάννης κλείνει τον Connector 1 για τις 10 Αυγούστου 2026, από τις 10:00 έως τις 12:00

INSERT INTO reservation.bookings (booking_id, connector_id, user_id, booking_period, status) VALUES 
(
    '55555555-5555-5555-5555-555555555555',
    '44444444-4444-4444-4444-444444444444', -- Connector 1
    '11111111-1111-1111-1111-111111111111', -- Γιάννης
    tstzrange('2026-08-10 10:00:00+03', '2026-08-10 12:00:00+03', '[)'),
    'confirmed'
);
`
Δοκιμές Exclusion Constraints (Test Cases)

Δοκιμή: Αποτυχία λόγω πλήρους επικάλυψης (Double Booking)

Η Ελένη προσπαθεί να κλείσει τον ίδιο Connector 1 από τις 10:30 έως τις 11:30 (εντός του διαστήματος 10:00-12:00)

`INSERT INTO reservation.bookings (connector_id, user_id, booking_period, status) VALUES 
(
    '44444444-4444-4444-4444-444444444444',
    '22222222-2222-2222-2222-222222222222',
    tstzrange('2026-08-10 10:30:00+03', '2026-08-10 11:30:00+03', '[)'),
    'confirmed'
);
`

Αποτέλεσμα PostgreSQL: ERROR: conflicting key value violates exclusion constraint "no_overlapping_connector_bookings"

H PostgreSQL μπλοκάρει αυτόματα την εγγραφή.

Δοκιμή : Αποτυχία λόγω μερικής επικάλυψης (Partial Overlap)

Η Ελένη προσπαθεί να κλείσει τον Connector 1 από τις 11:30 έως τις 13:00 (επικαλύπτει το 11:30-12:00).

`INSERT INTO reservation.bookings (connector_id, user_id, booking_period, status) VALUES 
(
    '44444444-4444-4444-4444-444444444444',
    '22222222-2222-2222-2222-222222222222',
    tstzrange('2026-08-10 11:30:00+03', '2026-08-10 13:00:00+03', '[)'),
    'confirmed'
);
`

Αποτέλεσμα PostgreSQL: ERROR: conflicting key value violates exclusion constraint "no_overlapping_connector_bookings"

Δοκιμή : Επιτυχία λόγω διαδοχικών ωρών (Adjacent Bounds [))

Η Ελένη προσπαθεί να κλείσει τον Connector 1 ακριβώς μόλις τελειώνει η κράτηση του Γιάννη (12:00 έως 14:00).

`INSERT INTO reservation.bookings (connector_id, user_id, booking_period, status) VALUES 
(
    '44444444-4444-4444-4444-444444444444',
    '22222222-2222-2222-2222-222222222222',
    tstzrange('2026-08-10 12:00:00+03', '2026-08-10 14:00:00+03', '[)'),
    'confirmed'
);
`

Αποτέλεσμα PostgreSQL: INSERT 0 1 (Επιτυχία! Επειδή χρησιμοποιούμε [) bounds, το 12:00 της 1ης κράτησης εξαιρείται, οπότε η 2η μπορεί να ξεκινήσει ακριβώς στις 12:00

Δοκιμή : Επιτυχία σε Ακυρωμένη Κράτηση (Partial Exclusion Condition)

Ας υποθέσουμε ότι ο Γιάννης ακυρώνει την αρχική του κράτηση (status = 'cancelled'

`-- 1. Ακύρωση αρχικής κράτησης

UPDATE reservation.bookings 
SET status = 'cancelled' 
WHERE booking_id = '55555555-5555-5555-5555-555555555555';

-- 2. Η Ελένη προσπαθεί ξανά για το διάστημα 10:00 - 12:00

INSERT INTO reservation.bookings (connector_id, user_id, booking_period, status) VALUES 
(
    '44444444-4444-4444-4444-444444444444',
    '22222222-2222-2222-2222-222222222222',
    tstzrange('2026-08-10 10:00:00+03', '2026-08-10 12:00:00+03', '[)'),
    'confirmed'
);
`

Αποτέλεσμα PostgreSQL: INSERT 0 1 (Επιτυχία! Χάρη στη συνθήκη WHERE (status = 'confirmed') στο Exclusion Constraint, οι ακυρωμένες κρατήσεις αγνοούνται και το διάστημα ελευθερώνεται).

Query Αναζήτησης Διαθεσιμότητας (Range Check)

Για να ελέγξετε προγραμματιστικά ποιες ώρες ή ποιοι φορτιστές είναι ελεύθεροι σε ένα χρονικό διάστημα (π.χ. στις 10 Αυγούστου 2026, 15:00 - 17:00):

`SELECT c.connector_id, c.connector_number, c.max_power_kw, s.name AS station_name
FROM station.connectors c
JOIN station.charging_stations s ON c.station_id = s.station_id
WHERE NOT EXISTS (
    SELECT 1 
    FROM reservation.bookings b
    WHERE b.connector_id = c.connector_id
      AND b.status = 'confirmed'
      -- Τελεστής επικάλυψης (&&)
      AND b.booking_period && tstzrange('2026-08-10 15:00:00+03', '2026-08-10 17:00:00+03', '[)')
);
`







