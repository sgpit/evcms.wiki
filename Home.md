
<img width="858" height="765" alt="4τ325476856738457" src="https://github.com/user-attachments/assets/3e9b408f-60f3-4d8d-aca1-79dee39cd84c" />


### Παρουσίαση Project EVCMS
* Επισκόπηση Project: Το EVCMS (Electronic Vehicle Charging Management System) αποτελεί μια σύγχρονη εφαρμογή διαχείρισης σταθμών φόρτισης ηλεκτρικών οχημάτων, βασισμένη σε αρχιτεκτονική μικροεπηρεσιών/monorepo. 
* Τεχνολογική περιγραφή : Αξιοποιεί σύγχρονες τεχνολογίες και βιβλιοθήκες, συνδυάζοντας Node.js, Express, React, PostgreSQL και Docker για την εύρυθμη λειτουργία του.

### Αρχιτεκτονική Υποδομής & Υπηρεσιών (Docker)
* PostgreSQL Service: Βασίζεται στην  postgres:16-alpine, διαχειρίζεται τα δεδομένα μόνιμα μέσω τόμων (postgres_data) και διαθέτει ενσωματωμένο μηχανισμό healthcheck (pg_isready). 
* Backend Service: Αναπτύσσεται από τον directory ./backend, συνδέεται αυτόματα με τη βάση δεδομένων και εξυπηρετεί τα αιτήματα API στη θύρα 3000 μέσω μεταβλητών περιβάλλοντος. 
* Frontend Service: Αναπτύσσεται από τον directory ./frontend, ρυθμίζεται με τη μεταβλητή VITE_API_URL και εκθέτει το περιβάλλον χρήστη μέσω web server στη θύρα 8080. 

### Διαχείριση Περιβάλλοντος
* Παραμετροποίηση (.env): Καθορίζει τις κρίσιμες παραμέτρους σύνδεσης (POSTGRES_DB, POSTGRES_USER, DATABASE_URL), καθώς και τα κλειδιά ασφαλείας όπως το JWT_SECRET για την αυθεντικοποίηση. 
* Διαχείριση Monorepo (package.json): Συντονίζει συνολικά τα workspaces (backend και frontend) προσφέροντας κεντρικά scripts για την ανάπτυξη (dev), τον έλεγχο (test) και την κατασκευή (build). 
* Καταγραφή Βιβλιοθηκών (package-lock.json): Περιλαμβάνει προηγμένα πακέτα για το backend (express, pg, bcryptjs, jsonwebtoken, zod, cors) και ισχυρά εργαλεία UI/State για το frontend (react, @tanstack/react-query, axios, react-hook-form, tailwindcss, recharts)

### Έκδοση & Νομικό Πλαίσιο
* Έλεγχος Έκδοσης (.gitignore): Εξαιρεί επιτυχώς από το αποθετήριο ευαίσθητα ή παράγωγα αρχεία όπως τα node_modules/, dist/, τα αρχεία καταγραφής (*.log) και το τοπικό αρχείο .env. 
* Αδειοδότηση (LICENSE): Διανέμεται επίσημα υπό την άδεια ελεύθερου λογισμικού GNU General Public License v3, εγγυώμενη τα δικαιώματα χρήσης, τροποποίησης και διανομής. 


