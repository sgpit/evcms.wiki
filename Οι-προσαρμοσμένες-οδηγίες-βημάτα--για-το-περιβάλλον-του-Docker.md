### Βήμα 1: Το αρχείο .env βασισμένο στις μεταβλητές που απαιτούνται από το σύστημα:
* κώδικα
  `POSTGRES_DB=evcms
POSTGRES_USER=evcms_app
POSTGRES_PASSWORD=evcms_dev_password
DATABASE_URL=postgresql://evcms_app:evcms_dev_password@postgres:5432/evcms
JWT_SECRET=your-super-secret-jwt-key-change-this
API_PORT=3000
VITE_API_URL=http://localhost:3000/api
`
### Εκκίνηση Υποδομής και Εφαρμογή με docker-compose.yml 
* Εκτελέση της εντολή δόμησης και εκκίνησης `docker compose up -d --build`
 1. Database Container (postgres): Σηκώνει μια βάση PostgreSQL (έκδοση 16-alpine) και δημιουργεί αυτόματα την database evcms με τους ορισμένους χρήστες. 
 2. Healthcheck: Το backend περιμένει έξυπνα να λάβει σήμα ετοιμότητας (pg_isready) από τη βάση προτού επιχειρήσει να συνδεθεί, αποτρέποντας τα σφάλματα  εκκίνησης. 
 3. Backend & Frontend Containers: Χτίζονται αυτόματα μέσα από τα αντίστοιχα Dockerfile των υποφακέλων τους, αξιοποιώντας τις εξαρτήσεις των npm workspaces.
* Έλεγχος και Επιβεβαίωση Λειτουργίας
 1. Έλεγχος κατάστασης containers `docker compose ps`
 2. Παρακολούθηση για τα logs σε πραγματικό χρόνο `docker compose logs -f`
* Πλήρης επανεκκίνηση (Συντήρηση π.χ. αλλαγές) `     docker compose down -v
 
                                                docker compose up -d --build `

<img width="1313" height="1034" alt="Screenshot 2026-08-31 223709" src="https://github.com/user-attachments/assets/1f7ff289-1ffd-4642-a71a-c1a33c56aebd" />


