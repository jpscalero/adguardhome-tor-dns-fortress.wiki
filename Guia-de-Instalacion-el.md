# Οδηγός ταχείας εγκατάστασης 🚀 (1-Click)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Ενημέρωση για **v2.2.10** · [Γλώσσες](Idiomas-el) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Αυτός ο οδηγός περιγράφει τη διαδικασία για την ανάπτυξη DNS φρούριο σε ένα Windows 11 ή Windows 10 σταθμό από το μηδέν.

---

## Προηγούμενες απαιτήσεις 📋

1. **Λειτουργικό σύστημα:** Windows 11 ή 10 (64 bits).
2. **PowerShell:** Έκδοση 5.1 (Windows) ή PowerShell 7 +.
3. **Προτεινόμενο βασικό λογισμικό:** (στα Αγγλικά)
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extract into `C:\AdGuardHome` (αυτόματο κατέβασμα και επαλήθευση (SHA-256 + Authenticode) από `INSTALAR-TODO.cmd` αν λείπει).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Για να εγκαταστήσετε ως υπηρεσία (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Για να εγκαταστήσετε ως υπηρεσία (`WinDivert64.sys`).
   * **[κόμβος.js](https://nodejs.org/):** Για τη γέφυρα DoH / Tor (`5336`), Rye AI και Fancy Traffic.
   * **Προαιρετικό (παθητικά στοιχεία):** **[Npcap](https://npcap.com/)** (με *Loopback Support*) + **Snort 2.9.x Win64** σε `C:\Snort` για την ενεργοποίηση του τοπικού δικτύου και τη διαρροή με [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-el).

---

## Αυτοματοποιημένη εγκατάσταση ⚡

### Επιλογή Α - Εγκατάσταση σε ένα βήμα (νέος εξοπλισμός, συνιστάται v2.2.10)
Κάντε διπλό κλικ στο **`INSTALAR-TODO.cmd`** στη ρίζα του αποθετηρίου: ανεβάζει δικαιώματα, κατεβάζει **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** και **GoodbyeDPI 0.2.2** με επαληθευμένα **καρφιτσωμένα SHA-256 και Authenticode** (διακόπτει με κωδικό 1 αν δεν ταιριάζουν), ολοκληρώνει τον οδηγό του AdGuard Home μέσω API χωρίς άνοιγμα του προγράμματος περιήγησης και χωρίς μετάδοση κωδικών από τη γραμμή εντολών (προσωρινό αρχείο με ACL `SYSTEM`/`Administradores`), εφαρμόζει την οχύρωση και ελέγχει το αποτέλεσμα. Το Snort είναι προαιρετικό και ερωτάται στο τέλος.

> **Ειδήσεις ασφαλείας v2.2.10:** `asistente-adguard.ps1` γράφει τον πραγματικό κωδικό πρόσβασης (`$panelSecret`) σε `PANEL-CREDENCIALES.txt` με θωρακισμένη ACL και αφαιρεί τη μεταβλητή μνήμης. `snort-notify.ps1` δημιουργεί ένα άδειο `.curlcfg`, Ισχύει ACL με πραγματικές ASIs και `$LASTEXITCODE` και μόνο στη συνέχεια γράφει διαπιστευτήρια. Hashes SHA-256 πανομοιότυπη repo ↔ `C:\Snort` (CRLF) και `VER_SNORT.exe` χωρίς αποσυρθέν σήμα `failsafe-dns.ps1` χρησιμοποιεί πραγματικό ανιχνευτή UDP με 6,5 s χρονοδιακόπτη και Reatts `test_fortress.ps1` υποστηρίζει `-Pause` Η πολλαπλή SHA-256 επανακτά στο τέλος. Το εγχειρίδιο με `INSTALAR.cmd` παραμένει διαθέσιμο ως επιλογή Β.

### Επιλογή Β - προηγμένη PowerShell (χειρωνακτική εγκατάσταση)
1. Ανοίξτε **PowerShell ως Διαχειριστής** (δεξιά κάντε κλικ στο μενού Home >) *Terminal (Administrator)* ή *Windows PowerShell (Administrator)*).
2. Κλώνος του επίσημου αποθετηρίου:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Εκτέλεση του σεναρίου εγκατάστασης (προσθήκη `-IncludeSnort` αν έχετε Npcap / Snort και θέλετε να ενσωματώσετε τα ids στο ίδιο πέρασμα):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Το σενάριο θα σας ενδιαφέρει αυτόματα:
* Εφαρμόστε `IcsDnsEnabled` καθορισμό εγγραφής στη θύρα 53 (χωρίς αλλαγή `ServiceDll`).
* Αναχώρηση `AdGuardHome.template.yaml`, DoH / Tor γέφυρα (`5336`), Σίκαλη AI, Decoy, Watchdog και `fortress-analyzer.ps1`.
* Ρυθμίστε όλους τους ενεργούς προσαρμογείς χωρίς loopback στο στόχο `127.0.0.1` (`::1` μόνο εάν ενεργοποιηθεί το IPv6) και σφίξτε τα πρωτόκολλα (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Για να καταλάβω τα μυστικά της `config\.env` με **DPAPI** (`protect-env-secrets.ps1`), θωρακισμένα ACLs / SHA-256 (`protect-fortress.ps1`) και να εφαρμόσει τους κανόνες αντι-εκπέμποντας τείχος προστασίας (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Για να δημιουργήσετε προγραμματισμένες εργασίες (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, opt-in περιστροφή) και να ενσωματώσετε προαιρετικά **Snortids** (`scripts\setup-snort.ps1`).
* Για να ξεκινήσει η σουίτα διάγνωσης `test_fortress.ps1` (**28** έλεγχοι).

### Επιλογή Γ - Προσθήκη ή ενημέρωση Snort 2.9.x IDS (55 κανόνες) ανεξάρτητα
Αν το Φρούριο είναι ήδη εγκατεστημένο και θέλετε να προσθέσετε την παθητική σμίκρυνση:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## Έλεγχος κατάστασης 🧪

* **πλήρες φρούριο DNS (28 / 28 έλεγχοι):**Κάντε διπλό κλικ στο**`COMPROBAR.cmd`** ή τρέξτε:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + 1-κλικ φρούριο:**Διπλό κλικ**`COMPROBAR_SNORT.cmd`** (ή `GESTOR_SNORT.cmd` για τις 12 επιλογές διαχείρισης) ή να τρέξει:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Αν όλα τα τεστ σημειώσουν `OK`, ο εξοπλισμός σας είναι 100% θωρακισμένος. Για να αντιστρέψει μόνο Snort χωρίς να αγγίξει AdGuard, Tor και GoodbyeDPI, εκτελέστε `.\revert_snort.ps1`.
