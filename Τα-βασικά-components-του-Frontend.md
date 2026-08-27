Τα βασικά components του γραφικού μέρους (Frontend): το Dashboard, τη ΔιαχείρισηΣταθμών, το Modal Προσθήκης Σταθμού , καθώς και το ProtectedRoute
για τηνασφάλεια των διαδρομών.

Το Protected Layout / Route για ναδιασφαλίσουμε ότι οι χρήστες δεν μπορούν να επισκέπτονται το Dashboard ή τηΔιαχείριση Σταθμών χωρίς να είναι συνδεδεμένοι (δηλαδή χωρίς να υπάρχει το JWTtoken στο localStorage).Το component ελέγχει αν υπάρχει αποθηκευμένο token. Αν υπάρχει, επιτρέπει τηνπρόσβαση στο παιδί component (π.χ. Dashboard), αλλιώς τους ανακατευθύνειαυτόματα στη σελίδα σύνδεσης (/login).

Το Express Backend για τα endpoints/auth/login, /stats/summary και /stations στη PostgreSQL), ή προτιμάς να προσθέσουμε κάποια επιπλέον φόρμα (π.χ. modalπροσθήκης νέου σταθμού φόρτισης με Zod & React Hook Form)