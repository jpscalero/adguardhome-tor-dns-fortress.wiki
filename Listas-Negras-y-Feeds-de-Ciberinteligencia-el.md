# 🎯 Negra Lists and Cyberintelligence Feeds Κατάλογος και Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** ενημερωμένη τεκμηρίωση για v2.2.10 και κάλυψη σε 12 γλώσσες Οι κανόνες διευρυμένου Snort (55) ενισχύουν την ανίχνευση των λήψεων και C2. [Γλώσσες](Idiomas-el) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Το φρούριο περιλαμβάνει μια κυρτή επιλογή φίλτρων φραγμών που συνδυάζουν προστασία από την παρεμβατική διαφήμιση, βιομετρικούς ιχνηλάτες / τηλεμετρία και, κυρίως, **Active Threat Intelligence Fees** (malware, phying, botnets C2).

---

## 📋 1. Κατάλογος καταλόγων ενσωματωμένων στη φύτευση

| Λίστα / Τροφή | Προμηθευτής / συντηρητής | Προσέγγιση ασφαλείας | Περίπου ποσότητα. Ερώτηση αριθ. |
| :--- | :--- | :--- | :---: |
| Φίλτρο **AdGuard DNS** | Ομάδα AdGuard | Διαφημίσεις, τηλεμετρία πανό και παγκόσμια ανάλυση ιστού. | ~60.000 |
| **Προκαθορισμένη λίστα φραγμών AdWay** | Κοινοτική ανοικτή πηγή | Τομείς διαφήμισης και τηλεμετρίας ειδικά για τα οικοσυστήματα κινητών και εφαρμογών. | ~15.000 |
| **Blocklist Μικρό**| Stephan Schilders (OISD) (στα Αγγλικά). | Λίστα συνταξιοδότησης με**μηδενικό ψευδές** θετικό. Μπλοκάρει την τροχιά χωρίς να σπάσει τη νόμιμη πλοήγηση. | ~45.000 |
| **Η μεγάλη λίστα μπλοκ** | Διαρροή | Πλήρης ενοποίηση των μετρικών, τηλεμετρία και επεμβατικών διακομιστών διαφήμισης. | ~80.000 |
| **Malawere DomainList** | MalawareDomainList.com (στα Αγγλικά). | Διευθύνσεις και domains με επιβεβαιωμένη δραστηριότητα της διανομής των εκμεταλλευμάτων και του Τρώα. | ~1.500 |
| **Στρατός Φυσικής** | Σχέδιο Στρατιάς Phying | Ενεργές εκστρατείες με πιστωτική κλοπή, τραπεζική μεταμόσχευση και τραπεζικό κακόβουλο λογισμικό. | ~35.000 |
| **Scan Blocklist** | Dandelion Sprout (στα Αγγλικά) | Ψεύτικες απάτες τεχνικής υποστήριξης, παράνομες γεννήτριες και ψεύτικες πύλες. | ~12.000 |
| **WindowsSpyBlocker (Κανόνες κατάσκοπου)** | Τρελό. | Τηλεμετρίες, διαγνωστικοί διακομιστές υποβάθρου και διάγνωσης από τα Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Σύνθετος οδηγός φιλτραρίσματος

Μπορείτε να προσθέσετε προσαρμοσμένους κανόνες στο `C:\AdGuardHome\AdGuardHome.yaml` κάτω από την ενότητα `user_rules:` ή απευθείας στη διασύνδεση ιστού (`Filtros` > `Reglas personalizadas`):

### Α. Βασικός αποκλεισμός Domain και Subdomain
```adblock
||tracker.ejemplo.com^
```
* Μπλοκάρει το `tracker.ejemplo.com` και κάθε subdomain ως `sub.tracker.ejemplo.com`.
* Ο χαρακτήρας `^` λειτουργεί ως τελικό όνομα ή οριστικό θύρας.

### Β. Επανεγγραφή στο NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Επιστρέφει έναν τυποποιημένο κώδικα του "Μη υπάρχοντος τομέα" αντί να ανταποκρίνεται με `0.0.0.0`. Ιδανικό για καναρίνια DoH (όπως με το Firefox) για να αναγκάσει το σύστημα DNS.

### C Πλήρης αποκλεισμός TLDS ($deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Αρνείται την επίλυση οποιουδήποτε τομέα κάτω από νέους τομείς υψηλού επιπέδου (TLD) που χρησιμοποιούνται συχνά για την αντιστοίχιση με συνημμένα αρχεία.

### Δ. Απαλλαγή και Λευκή Λίστα (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* Το πρόθεμα `@@` ορίζει έναν κανόνα αποκλεισμού.
* Ο τροποποιητής `$important` δίνει υψηλή προτεραιότητα στον κανόνα και αγνοεί κάθε κοινοτική μαύρη λίστα που κατά λάθος περιλαμβάνει τον τομέα.

### Ε. Κρυφή Αποκλεισμός Ανάλυσης (Apple Ιδιωτικός συγγενής / μάσκα iCloud)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Εμποδίζει τις συσκευές Apple στο δίκτυο από το να οδηγήσουν την κυκλοφορία στο πληρεξούσιο του iCloud, εξασφαλίζοντας ότι όλα τα ερωτήματα περνούν από την παρακολούθηση και κρυπτογράφηση του φρουρίου.

---

## 🌐 3. Η ενσωμάτωση της Cyberintelligence τροφοδοτεί σε πραγματικό χρόνο

Για εταιρικά ή υψηλής ασφάλειας περιβάλλοντα, μπορείτε να εγγραφείτε AdGuard Home σε δυναμικές ανοικτές πληροφορίες απειλής:

### Συνιστώμενες ζωοτροφές:
1. **URLhaus (Abuse.ch):** (στα Αγγλικά)
Ενεργή διανομή κακόβουλου λογισμικού και κακόβουλων URL λήψης:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ΑπειλήFox (Abuse.ch):** (στα Αγγλικά)
ΙοCs και botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Ανοιχτή ανταλλαγή απειλών):** (στα Αγγλικά)
Εξαγωγή παλμών απειλής σε μορφή λίστας υποδοχής.

### Πώς να τα προσθέσετε:
1. Εισάγετε τον πίνακα AdGuard Home στο `http://127.0.0.1`.
2. Μεταβείτε στα **Φίλτρα** > **Λίστες αποκλεισμού DNS**.
3. Κάντε κλικ στο **Προσθήκη**>**Για να προσθέσετε μια προσαρμοσμένη λίστα**.
4. Εισάγετε το όνομα και το URL της ροής. Το AdGuard Home θα κατεβάσει και θα μεταγλωττίσει τη λίστα αυτόματα στη μνήμη RAM και θα την ενημερώσει σε προγραμματισμένα διαστήματα.

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
