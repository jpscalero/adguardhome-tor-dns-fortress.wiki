# 🛡️ Καλώς ήλθατε στο Wiki του AdGuard Home + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Έγγραφο έκδοσης: v2.2.10 (2026-12-18)** · [Γλώσσες](Idiomas-el) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Οδηγός εγκατάστασης](Guia-de-Instalacion-el)

Καλώς ήρθατε στην επίσημη και ολοκληρωμένη τεκμηρίωση του έργου **`adguardhome-tor-dns-fortress`**, μια αρχιτεκτονική με υψηλή ιδιωτικότητα, έλλειψη λογοκρισίας, μετριασμός κατά της διαρροής και περιμετρική θωράκιση για τα Windows 11 και 10 σταθμούς εργασίας και δίκτυα.

---

## Θεματικός δείκτης τεκμηρίωσης 📚

### 📖 [κύριο εγχειρίδιο του φρουρίου (wiki- adcare)](wiki-adguard-el)
Το κύριο εγκυκλοπαιδικό έγγραφο που ενοποιεί σε ένα μόνο άρθρο: φιλοσοφία σχεδιασμού, μοντέλο απειλής, διαγράμματα τοπολογίας, μαθηματικοί τύποι ανίχνευσης DGA, βελτιστοποίηση cache, εγκατάσταση και παρακολούθηση μήτρας.

---

### 🏛️ Αρχιτεκτονική και Ασφάλεια
* **[Αρχιτεκτονική και ροή δεδομένων](Arquitectura-y-Flujo-de-Datos-el):** Προσωρινό διάγραμμα ακολουθίας (Mermaid) με διαδρομή πακέτου από την εφαρμογή σε DoH / Tor γέφυρα, Unbound αναδρομική και παθητική φάση Snort ids.
* **[Snort 2.9.x IDS Native to Windows 11](Snort-IDS-Nativo-Windows-11-el):**Παθητική ενσωμάτωση με**Npcap** συνυπάρχουν με `WinDivert` (GoodbyeDPI), 55 τοπικούς κανόνες (`config/local.rules`), `ntfy` DPAPI ειδοποιήσεις μέσω Tor και καθαρής επαναφοράς (`revert_snort.ps1`).
* **[Ριπτογραφία DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-el):** Κρυπτογραφική αλυσίδα εμπιστοσύνης (KSK, ZSK, RRSIG) και εξουδετέρωση της εμπορικής αεροπειρατείας ανύπαρκτων τομέων από ISPs.
* **[Τελική Θύρα 53 στα Windows 11](Solucion-Puerto-53-Windows-11-el):** χαμηλού επιπέδου εγκληματολογική διαδικασία και αντίστροφη μηχανική του `ipnathlp.dll` για την επίλυση της αεροπειρατείας του `SharedAccess` (ICS / Hyper-V).

---

### Νοημοσύνη και φιλτράρισμα 🧠
* **[Sentinel AI και Seat Traffic](Centinela-AI-y-Trafico-Senuelo-el):** Μαθηματική εξήγηση του υπολογισμού Entropy της Shannon για το κακόβουλο λογισμικό DGA και το σύστημα θορύβου DIY με δυναμική jitter (20-55s).
* **[μαύρες λίστες και](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) ζωοτροφές απειλή:** Active Filter Directory, AdGuard Home προηγμένη σύνταξη κανόνων και την εγγραφή πληροφοριών (URLhaus, απειλήFox).

---

### Ανάπτυξη και σκλήρυνση 🚀
* **[Οδηγός ταχείας εγκατάστασης (1-Click)](Guia-de-Instalacion-el):**Deplation 1-Click with**`INSTALAR-TODO.cmd`** (SHA-256 / Authenticode check, AdGuard Home assist without browser and passwords at command line, DNS profiles, προαιρετικό Snort and 28 check suite).
* **[Χάρνινγκ Ναύτες και](Hardening-Navegadores-y-Sistemas-el) Συστήματα:** Βέλτιστη ρύθμιση του Brave, Chrome, Edge και Firefox Κρυπτογραφημένος Πελάτης Γεια σας (ECH) Αυτόματη απενεργοποίηση των LLMNR, NetBIOS και WPAD με Windows.
* **[Ενσωμάτωση σε Router και](Integracion-en-Router-y-Dispositivos-Moviles-el) Κινητές Συσκευές:** Πώς να προστατεύσετε ολόκληρο το εγχώριο δίκτυο σας (Έξυπνες τηλεοράσεις, κονσόλες, κινητά Android και iOS) και ρυθμίσεις κινητής σήραγγας με WireGuard / Tailscale.

---

### Λειτουργία και μητρική 📊
* **[Benchmarks και](Benchmarks-y-Pruebas-de-Rendimiento-el) δοκιμές Λατένσι:** εμπειρικές μετρήσεις χρόνου απόκρισης (0 ms in RAM cache), αντίκτυπος μνήμης (< 180 MB για ολόκληρη τη σουίτα) και σενάριο αυτόματης σύνδεσης.
* **[Λειτουργία και ανάκτηση καταστροφών](Runbook-de-Operaciones-y-Disaster-Recovery-el): Τυποποιημένες διαδικασίες λειτουργίας** (SOP), ενημέρωση χωρίς δεδομένα, περιστροφή κυκλωμάτων Tor και playbooks αποκατάστασης συμβάντων.
* **[Πανεπιστημιακά Δίκτυα, VPN και](Redes-Universitarias-VPN-y-Cortes-de-Red-el) Σύνδεση Κορτές:** πλήρης διάγνωση πανεπιστημιούπολη (*eduroma*), πύλες αιχμαλωσίας, VPN *Split-DNS* / *Kill-Switch* με φρούριο dNS και άλλες περικοπές στο Διαδίκτυο.
* **[Zero Trust Επαλήθευση (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-el):** 8 εξωτερικές και καταστροφικές εμπειρικές δοκιμές (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) για να ελέγξετε ότι τίποτα δεν προσομοιώνεται.

---

## Σύνδεσμοι ⚡ και Εξωτερικοί Πόροι
* 📂 [Επίσημο Αποθετήριο στο GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [ζωντανή διαγνωστική σουίτα (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Προφίλ συγγραφέα (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (κλείσιμο ελέγχου)

* **Βοηθός εκπαίδευσης:** `asistente-adguard.ps1` γράφει το πραγματικό κωδικό πρόσβασης πίνακα (`$panelSecret`) σε `PANEL-CREDENCIALES.txt` μετά την θωράκιση ACL, καθαρίζει τη μεταβλητή μνήμης και επαληθεύει `$LASTEXITCODE`.
* Το **ACL απέτυχε στις ειδοποιήσεις:** `snort-notify.ps1` δημιουργεί ένα άδειο `.curlcfg`, εφαρμόζοντας `icacls` με έγκυρες ASids (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), ελέγχει `$LASTEXITCODE` και μόνο στη συνέχεια γράφει διαπιστευτήρια. Αν χάσετε την επιστροφή `acl-failed-<código>`.
* **Παρομοίωση και καθαρισμός στο `C:\Snort`:** EOL CRLF set at `.gitattributes`, πανομοιότυπα hashes SHA-256 σε 9 κοινά αρχεία, `VER_SNORT.exe` (χωρίς υπογραφή) αφαιρέθηκαν και υποστηρίζονται και `AdGuardHome.exe` v1.0.2 υπογεγραμμένα τεκμηριωμένα έναντι pin v1.0.
* **UX και χνούδι:** `test_fortress.ps1` προσθέτει `-Pause` και διαδραστική ίνα παύσης / PSSA αποκλείουν `.git`, `node_modules` και `dist` `tools/check-i18n.py` μπλοκ, απαιτεί ισοτιμία ≥ 80% τμήματα και τρέχουσα έκδοση. πλήρης μετάφραση σε 12 γλώσσες αποθετηρίου και Wiki.

### v2.2.9 - κληρονομική βάση (προηγούμενος έλεγχος)

* **Αποτυχία κλειστού απορρήτου:** `snort-notify.ps1` δεν έχει ένα σιωπηλό Fallback σε `https-direct` με ενεργό Tor. Μόνο με `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Ανασύνταξη με πτερύγια, πιστοποιημένη περιστροφική SOCKS, εφεδρική 60 s και πάντα καταχωρημένη `[WARN]`.
* **Επαληθευμένος εγκαταστάτης:** το `descargar-componentes.ps1` καθορίζει έκδοση και SHA-256 (AdGuard Home v1.0.2, Tor 16.0.4, GoodbyeDPI 0.2.2) και επαληθεύει το Authenticode του `AdGuardHome.exe`· διακόπτει με κωδικό 1 αν κάτι δεν ταιριάζει.
* **Προστατευόμενα μυστικά:** κωδικούς πρόσβασης από εφήμερο αρχείο με αποκλειστικό ACL και άμεση ACL με `PANEL-CREDENCIALES.txt` και `.env` Χωρίς `-SkipEnvAcl`.
* **Failsafe ανεκτική:** πραγματική UDP DNS καθετήρα με `TimeoutMs=6500`, reattemps και τον έλεγχο υπηρεσιών / SOCKS 9050 πριν την ενεργοποίηση έκτακτης ανάγκης.
* Ενοποιημένο **Σνορτ:** 55 κανόνες συντονισμένοι (`1000103` και `1000110` - `1000112` rev.2), NSSM log περιστροφή, mutex ρολόι σκύλος / `Snort_Health`, `verify_snort.ps1` και `snort-manager.ps1` ευθυγραμμισμένα με `jpscalero/snort-fortress` v1.1.1.g.
* **Ποιότητα και 12 γλώσσες:** CI με καθολική BOM, PSSA μπλοκάρισμα, επικυρωτή έκδοσης, συνδέσμους και i18N. τεκμηρίωση σε 12 γλώσσες στο αποθετήριο και κάλυψη ανά γλώσσα σε αυτό το Wiki (γλώσσες [Γλώσσες](Idiomas-el)).
