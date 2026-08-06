## Σκοπός της βάσης δεδομένων

Η PostgreSQL ως βάση του Electric Vehicle Charging Management System – EVCMS θα αποτελεί το κεντρικό σημείο αποθήκευσης και διαχείρισης:

* των χρηστών και των ρόλων,
* των ηλεκτρικών οχημάτων,
* των σταθμών φόρτισης,
* των connectors κάθε σταθμού,
* των κρατήσεων,
* των συνεδριών φόρτισης,
* των μετρήσεων ενέργειας,
* των τιμολογιακών δεδομένων,
* των λειτουργικών συμβάντων,
* του ιστορικού διαχειριστικών ενεργειών

Η σχεδίαση θα πρέπει να εξασφαλίζει:

* Ακεραιότητα δεδομένων.
* Αποτροπή διπλών κρατήσεων.
* Μία μόνο ενεργή φόρτιση ανά connector.
* Ιστορικότητα τιμών και συναλλαγών.
* Ασφαλή σύνδεση με το REST API.
* Υποστήριξη Domain-Driven Design.
* Δυνατότητα μελλοντικής επέκτασης.

## Επιλογή της PostgreSQL

Η PostgreSQL επιλεκτικές  ως  κατάλληλη για το project επειδή υποστηρίζει:

*Για τις  συναλλαγές ACID (ACID Transactions) 
*Τα Ξένα Κλειδιά (Foreign Keys) και οι Σύνθετοι Περιορισμοί (Composite/Complex Constraints) ως  τα βασικά εργαλεία,
*Η χρήση των UUID (Universally Unique Identifiers) ως Primary Keys (Πρωτεύοντα Κλειδιά),
*Η διαχείριση της ώρας (χρονικά πεδία) και των ζωνών ώρας (timezones)
*Οι δείκτες (Indexes) και τα Partial Indexes (Μερικοί Δείκτες),
*Οι Range Types (Τύποι Εύρους) για χρονικά διαστήματα,
*Τα Exclusion Constraints (Περιορισμοί Αποκλεισμού) και τρόπος για την αποτροπή επικαλύψεων (overlaps) σε χρονικά διαστήματα,
*Η χρήση του τύπου JSONB (JSON Binary) για συμπληρωματικά μη δομημένα δεδομένα JSON,
*Η καλή συνεργασία με το Entity Framework Core (EF Core),
*Η εύκολη εκτέλεση σε περιβάλλον Docker και Docker Compose.•	Για τις  συναλλαγές ACID (ACID Transactions) 

Η δυνατότητα χρήσης του tstzrange (Time Stamp with Time Zone Range) σε συνδυασμό με τα Exclusion Constraints είναι πράγματι ένας από τους πιο ισχυρούς, κομψούς και "Database-native" τρόπους για την διαχείριση κρατήσεων στην PostgreSQL. Η μη χρήση πολύπλοκου κώδικα στην εφαρμογή σας (Backend) με πολλαπλά SELECT και IF/ELSE για να αποφύγετε τα διπλοκρατημένα ραντεβού (double-booking), μεταφέρετε αυτή την ευθύνη απευθείας στη βάση δεδομένων. Αυτό εξασφαλίζει εγγυημένη ακεραιότητα δεδομένων (data integrity), ακόμα και σε συνθήκες ταυτόχρονων αιτημάτων (concurrency / race conditions. 

## Προτεινόμενα database schemas

Προτείνεται να μη συγκεντρωθούν όλοι οι πίνακες στο προεπιλεγμένο public schema.

Schema 	        Περιεχόμενο 

identity 	Χρήστες, ρόλοι, authentication 

station 	Σταθμοί, connectors, συντηρήσεις 

reservation 	Κρατήσεις και κανόνες δέσμευσης 

charging 	Συνεδρίες και μετρήσεις φόρτισης 

audit 	        Ιστορικό ενεργειών 

reporting 	Views και materialized views 

Αυτή η οργάνωση αντιστοιχεί στα bounded contexts του Domain Model.
Για  το παρόν  Project  θα χρησιμοποιηθεί μόνο το public .
Ωστόσο, η χρήση χωριστών schemas παρουσιάζει καλύτερα τη λογική του DDD.
Η οργάνωση μιας βάσης δεδομένων σε ξεχωριστά Schemas στην PostgreSQL είναι μία πρακτική architecture-level. Ευθυγραμμίζεται απόλυτα με τις αρχές του Domain-Driven Design (DDD) και τα Bounded Contexts, προσφέροντας καθαρό διαχωρισμό αρμοδιοτήτων (Separation of Concerns), καλύτερη διαχείριση δικαιωμάτων πρόσβασης (RBAC), και ευκολία στη μελλοντική μετάβαση σε Microservices (αν αυτό απαιτηθεί).


`-- =============================================================================
-- 1. ΕΝΕΡΓΟΠΟΙΗΣΗ ΕΠΕΚΤΑΣΕΩΝ & ΔΗΜΙΟΥΡΓΙΑ SCHEMAS
-- =============================================================================
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE SCHEMA identity;
CREATE SCHEMA station;
CREATE SCHEMA reservation;
CREATE SCHEMA charging;
CREATE SCHEMA audit;
CREATE SCHEMA reporting;

-- =============================================================================
-- 2. SCHEMA: IDENTITY (Χρήστες & Αυθεντικοποίηση)
-- =============================================================================
CREATE TABLE identity.users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'driver', -- 'driver', 'admin', 'technician'
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Partial Index για γρήγορη αναζήτηση ενεργών χρηστών
CREATE INDEX idx_users_active_email ON identity.users (email) WHERE is_active IS TRUE;

-- =============================================================================
-- 3. SCHEMA: STATION (Σταθμοί, Φορτιστές & Συντήρηση)
-- =============================================================================
CREATE TABLE station.charging_stations (
    station_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    address TEXT NOT NULL,
    coordinates POINT, -- Γεωγραφικό στίγμα
    metadata JSONB DEFAULT '{}'::jsonb, -- Δυναμικά στοιχεία (π.χ. κατασκευαστής, firmware)
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE station.connectors (
    connector_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_id UUID NOT NULL REFERENCES station.charging_stations(station_id) ON DELETE CASCADE,
    connector_number INT NOT NULL, -- π.χ. Θύρα 1, Θύρα 2
    max_power_kw NUMERIC(6, 2) NOT NULL,
    type TEXT NOT NULL, -- 'CCS', 'Type2', 'CHAdeMO'
    status TEXT NOT NULL DEFAULT 'available', -- 'available', 'charging', 'out_of_service'
    CONSTRAINT uq_station_connector UNIQUE (station_id, connector_number)
);

-- =============================================================================
-- 4. SCHEMA: RESERVATION (Κρατήσεις & Κανόνες Δέσμευσης)
-- =============================================================================
CREATE TABLE reservation.bookings (
    booking_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id UUID NOT NULL REFERENCES station.connectors(connector_id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES identity.users(user_id) ON DELETE RESTRICT,
    booking_period TSTZRANGE NOT NULL,
    status TEXT NOT NULL DEFAULT 'confirmed', -- 'confirmed', 'cancelled', 'completed'
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    -- Αποτροπή διπλοκρατήσεων στον ίδιο φορτιστή (Exclusion Constraint)
    -- Ισχύει ΜΟΝΟ για επιβεβαιωμένες κρατήσεις!
    CONSTRAINT no_overlapping_connector_bookings 
        EXCLUDE USING gist (
            connector_id WITH =,
            booking_period WITH &&
        )
        WHERE (status = 'confirmed')
);

-- =============================================================================
-- 5. SCHEMA: CHARGING (Συνεδρίες & Μετρήσεις Φόρτισης)
-- =============================================================================
CREATE TABLE charging.sessions (
    session_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id UUID REFERENCES reservation.bookings(booking_id) ON DELETE SET NULL,
    connector_id UUID NOT NULL REFERENCES station.connectors(connector_id),
    user_id UUID NOT NULL REFERENCES identity.users(user_id),
    start_time TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    end_time TIMESTAMPTZ,
    total_kwh_delivered NUMERIC(8, 3) DEFAULT 0.000,
    status TEXT NOT NULL DEFAULT 'active' -- 'active', 'finished', 'faulted'
);

-- Μετρήσεις τηλεμετρίας σε πραγματικό χρόνο (High-volume inserts)
CREATE TABLE charging.telemetry (
    telemetry_id BIGSERIAL PRIMARY KEY,
    session_id UUID NOT NULL REFERENCES charging.sessions(session_id) ON DELETE CASCADE,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    current_power_kw NUMERIC(6, 2) NOT NULL,
    metrics JSONB DEFAULT '{}'::jsonb -- Τάση, θερμοκρασία, % μπαταρίας
);

-- Index για ταχεία ανάλυση χρονοσειρών ανά συνεδρία
CREATE INDEX idx_telemetry_session ON charging.telemetry (session_id, recorded_at DESC);

-- =============================================================================
-- 6. SCHEMA: AUDIT (Ιστορικό Ενεργειών)
-- =============================================================================
CREATE TABLE audit.logs (
    log_id BIGSERIAL PRIMARY KEY,
    user_id UUID REFERENCES identity.users(user_id) ON DELETE SET NULL,
    action TEXT NOT NULL, -- 'USER_LOGIN', 'BOOKING_CANCELLED', 'STATION_CREATED'
    entity_name TEXT NOT NULL,
    entity_id UUID,
    payload JSONB DEFAULT '{}'::jsonb, -- Τα δεδομένα πριν/μετά την ενέργεια
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- =============================================================================
-- 7. SCHEMA: REPORTING (Views & Materialized Views)
-- =============================================================================
-- Materialized View για στατιστικά χρήσης φορτιστών ανά ημέρα
CREATE MATERIALIZED VIEW reporting.daily_station_usage AS
SELECT 
    s.station_id,
    s.name AS station_name,
    DATE_TRUNC('day', sess.start_time) AS usage_date,
    COUNT(sess.session_id) AS total_sessions,
    SUM(sess.total_kwh_delivered) AS total_kwh
FROM station.charging_stations s
JOIN station.connectors c ON s.station_id = c.station_id
JOIN charging.sessions sess ON c.connector_id = sess.connector_id
GROUP BY s.station_id, s.name, DATE_TRUNC('day', sess.start_time);

CREATE UNIQUE INDEX idx_reporting_daily_usage 
ON reporting.daily_station_usage (station_id, usage_date);
Ακολουθεί το πλήρες διάγραμμα οντοτήτων-συσχετίσεων (ERD - Entity Relationship Diagram) που οπτικοποιεί τη δομή των Bounded Contexts / Schemas και τις μεταξύ τους συσχετίσεις (Foreign Keys, Range Constraints & Indexes) για το σύστημα EV Charging.

erDiagram
    %% IDENTITY SCHEMA
    "identity.users" {
        UUID user_id PK
        TEXT email UK
        TEXT password_hash
        TEXT full_name
        TEXT role
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    %% STATION SCHEMA
    "station.charging_stations" {
        UUID station_id PK
        TEXT name
        TEXT address
        POINT coordinates
        JSONB metadata
        TIMESTAMPTZ created_at
    }

    "station.connectors" {
        UUID connector_id PK
        UUID station_id FK
        INT connector_number
        NUMERIC max_power_kw
        TEXT type
        TEXT status
    }

    %% RESERVATION SCHEMA
    "reservation.bookings" {
        UUID booking_id PK
        UUID connector_id FK
        UUID user_id FK
        TSTZRANGE booking_period "EXCLUDE &&"
        TEXT status
        TIMESTAMPTZ created_at
    }

    %% CHARGING SCHEMA
    "charging.sessions" {
        UUID session_id PK
        UUID booking_id FK "OPTIONAL"
        UUID connector_id FK
        UUID user_id FK
        TIMESTAMPTZ start_time
        TIMESTAMPTZ end_time
        NUMERIC total_kwh_delivered
        TEXT status
    }

    "charging.telemetry" {
        BIGSERIAL telemetry_id PK
        UUID session_id FK
        TIMESTAMPTZ recorded_at
        NUMERIC current_power_kw
        JSONB metrics
    }

    %% AUDIT SCHEMA
    "audit.logs" {
        BIGSERIAL log_id PK
        UUID user_id FK "OPTIONAL"
        TEXT action
        TEXT entity_name
        UUID entity_id
        JSONB payload
        TIMESTAMPTZ created_at
    }

    %% RELATIONSHIPS
    "station.charging_stations" ||--|{ "station.connectors" : "contains (1:N)"
    "identity.users" ||--o{ "reservation.bookings" : "makes (1:N)"
    "station.connectors" ||--o{ "reservation.bookings" : "reserved_for (1:N)"
    "reservation.bookings" ||--o| "charging.sessions" : "initiates (0..1:1)"
    "station.connectors" ||--o{ "charging.sessions" : "used_in (1:N)"
    "identity.users" ||--o{ "charging.sessions" : "charges (1:N)"
    "charging.sessions" ||--|{ "charging.telemetry" : "records (1:N)"
    "identity.users" o|--o{ "audit.logs" : "triggers (0..1:N)"

`
