# Αρχιτεκτονική και ροή δεδομένων 🏛️

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** `snort-notify.ps1` Αποτυχία-κλειστή μέσω Tor, Αποτυχία με πραγματική ανεκτή UDP καθετήρα (6,5 s + reattemps), 55 κανόνες Snort, σκυλί ρολόι mutex / `Snort_Health` και σε βάθος άμυνα με SHA-256 check στον εγκαταστάτη. [Γλώσσες](Idiomas-el) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Το Τμήμα δηλώνει προσεκτικά τον κύκλο ζωής μιας διαβούλευσης DNS και τον τρόπο με τον οποίο τα πακέτα δικτύου διασχίζουν κάθε ένα από τα αμυντικά στρώματα του φρουρίου.

---

## 🔄 A DNS Αίτηση κύκλου ζωής

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Εφαρμογή / πρόγραμμα περιήγησης
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ Αισιόδοξη μνήμη cache RAM
    participant AI as 🤖 Φύλακας AI (Gemini μέσω Tor)
    participant Bridge as 🔐 Γέφυρα DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Κόμβοι εξόδου Tor
    participant Upstream as 🌍 Ουδέτερο DoH (Quad9 / Cloudflare)

    App->>AGH: Ερώτημα DNS UDP (π.χ. github.com ή service.onion)
    alt Τομέας .onion (κρυφή υπηρεσία Dark Web)
        AGH->>TorDNS: Δρομολογεί το ερώτημα στο 127.0.0.1:5350
        TorDNS-->>AGH: Επιστρέφει συνθετική εικονική IP (10.192.0.0/10)
        AGH-->>App: Επιστρέφει αντιστοιχισμένη εικονική IP για ανώνυμη περιήγηση
    else Τομέας στη μνήμη cache RAM
        AGH->>Cache: Αναζήτηση στη μνήμη
        Cache-->>AGH: Έγκυρη εγγραφή A/HTTPS
        AGH-->>App: Άμεση απάντηση (0 ms)
        Note over AGH,Upstream: Αν έληξε το TTL, ανανεώνει στο παρασκήνιο μέσω Tor
    else Νέος τομέας (χωρίς cache)
        AGH->>AI: Ευρετική επιθεώρηση και φιλτράρισμα λιστών αποκλεισμού
        alt Κακόβουλος τομέας / DGA / τηλεμετρία
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Αποκλείστηκε)
        else Νόμιμος τομέας
            AGH->>Bridge: Τοπικό ερώτημα DoH ή αναδρομικό Unbound (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Τοπική ροή TCP προς κόμβους φύλαξης Tor
            GDPI->>TorExit: Αποφυγή DPI στον πυρήνα (κατάτμηση SNI / TCP)
            TorExit->>Upstream: Παραδίδει κρυπτογραφημένο ερώτημα DoH
            Upstream-->>TorExit: Απάντηση DoH με υπογραφή DNSSEC
            TorExit-->>TorSocks: Επιστροφή μέσω κυκλώματος 3 αλμάτων
            TorSocks-->>Bridge: Επαληθευμένη απάντηση
            Bridge-->>AGH: Επιστρέφει καθαρή απάντηση
            AGH->>Cache: Αποθηκεύει στη RAM (32 MB / αισιόδοξο TTL)
            AGH-->>App: Παραδίδει την επαληθευμένη διεύθυνση IP στη συσκευή
        end
    end

    Note over GDPI,Snort: Παθητικό επίπεδο Npcap (χωρίς παρεμβολή σε WinDivert ή θύρα 53)
    Snort-->>Snort: Ανιχνεύει σαρώσεις Nmap, SSH/RDP, WPAD και διαρροές :53/:853
    Snort->>TorSocks: Στέλνει καθαρισμένες ειδοποιήσεις ntfy DPAPI (snort-notify.ps1)
```

---

## 🛡️ Αμυντικά και σκοπικά ακρωτήρια

### 1. Τοπική μονάδα υποδοχής (Socket Βιβλιοδεσία Explicit)
* **Υποδοχές:** `127.0.0.1:53` και `::1:53` (UDP και TCP) συν το τοπικό IPv4 της ενεργού διασύνδεσης.
* **άλεση EDNS Customer Subnet (ECS):** Ψητή φρυγανιά (`edns_client_subnet.enabled: false`). Κανένα στοιχείο σχετικά με τη γεωγραφική θέση ή το υποδίκτυο του πελάτη δεν εισάγεται στη διαβούλευση.
* **αποκλεισμός AAAA:** αποτρέπει τις διαρροές κυκλοφορίας μέσω μη κρυπτογραφημένων σηράγγων IPv6.
* **Δυναμικός συγχρονισμός δικτύου:** Το Watchdog ανιχνεύει αυτόματα αλλαγές IP στο WiFi ή DHCP και αναδιαμορφώνει τις θύρες σύνδεσης για να εξασφαλίσει συνεχή διαθεσιμότητα.

### 2. Στρώμα ελέγχου του IA (`ai_dns_guard.js`)
* Παρακολούθηση σε πραγματικό χρόνο με χρήση `ai_dns_guard.js`.
* Προσωρινή ανάλυση διασποράς για την ανίχνευση Trojan beacons (C2 Beatoning).
* Ανίχνευση εντροπίας στον καταχωρημένο τομέα (*Apex Domain*) για την εξουδετέρωση της DGA χωρίς ψευδώς θετική σε πλατφόρμες cloud.
* Επικύρωση κειμένου με τη χρήση τηλεφωνικών κλήσεων στο Gemini API της Google δρομολογήθηκε από Tor SOCKS5 (`AI_USE_TOR=1`, *απέτυχε-κλειστό*).

### 3. Στρώμα εξόδου επιπέδου πυρήνα (GoodbyeDPI)
* Χρησιμοποιώντας τον οδηγό `WinDivert.sys`, επιλέξτε τα εξερχόμενα πακέτα TCP στους κόμβους *του Tor Guard* (*Server Name*).
* Τα παθητικά συστήματα λογοκρισίας IPS του IPS αδυνατούν να ξαναχτίσουν το κατακερματισμένο πακέτο και να επιτρέψουν τη σύνδεση.

### 4. Στρώμα πλήρωσης, διαφυγής και ανώνυμων μεταφορών (`doh-tor-bridge.js`, Unbound και Tor)
* Κάθε ανάντη αίτημα ταξιδεύει από προεπιλογή μέσω της τοπικής γέφυρας **DoH / Tor (`127.0.0.1:5336`)**σε `socks5://127.0.0.1:9050`, χωρίς μοναδική `User-Agent`, με**EDNS0 σφυρηλάτηση RFC 8467**(128 byt blocks) και SOCKS5 διαπιστευτήρια περιστροφή κάθε 10 λεπτά (`IsolateSOCKSAuth`). Προαιρετικό, το προφίλ `privacy` μεταβιβάζει το θέρετρο στο**Unbound (`127.0.0.1:5335`)**.
* **Το πιστοποιητικό ταυτοποίησης ροής και ελέγχου:** με `IsolateDestAddr IsolateDestPort` και `CookieAuthentication 1` σε `ControlPort 9051`, κάθε DoH disliver χρησιμοποιεί ένα ανεξάρτητο κύκλωμα Tor και τοπικές διαβουλεύσεις παρακολούθησης είναι περιορισμένες.
* **Native Κρυφή Ανάλυση Υπηρεσιών: Οι ερωτήσεις** σε τομείς `.onion` ανακατευθύνονται σε `127.0.0.1:5350`, όπου η Tor παράγει δυναμικά μια εικονική IP χαρτογράφηση στο υποδίκτυο `10.192.0.0/10` με `AutomapHostsOnResolve 1`.
* **Μηδέν δίσκος γράφει:** Η οδηγία `AvoidDiskWrites 1` εμποδίζει τον Tor από την καταγραφή της δραστηριότητας του δίσκου, μεγιστοποιώντας την αντίσταση στην εγκληματολογική ανάλυση.

### 5. Κατάλληλη και ασφαλής κάπα (`Snort 2.9.x Win64`)
* NSSM `SnortIDS` υπηρεσία με παθητική λειτουργία και με **Npcap** (`checksum_mode: none`) και με `WinDivert64.sys` χωρίς να παρεμβαίνει στη θύρα `53`.
* Evalúa **55 τοπικούς κανόνες** (`config/local.rules`, `SID 1000001` – `1000112`: domains παρακολούθησης, ICMP LAN pings, Nmap scans, SSH `:22` RDP `:3389` DNS διαρροή `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS και επιθέσεις WPAD).
* `scripts/snort-notify.ps1` παρακολουθεί `C:\Snort\log\alert.ids` στο `SERVICIO LOCAL` (`S-1-5-19`) λογαριασμό, εικόνα υψηλής εντροπίας URL / θέμα `ntfy` με **DPAPI (`LocalMachine`)**, sanitiza εσωτερική ips και να εκδώσει τιμές περιορισμένη ειδοποιήσεις μέσω Tor SOCKS5.

### 6. Ακρωτήριο Anti-Tampering, Watchdog και Analyzer (`v2.2.x`)
* **μυστικό DPAPI και πολλαπλή:** `protect-env-secrets.ps1` εικόνα τα ευαίσθητα πλήκτρα για `config/.env` `integrity-check.ps1` επαληθεύει SHA-256 και Authenticode υπογραφές.
* **Παρακολούθηση πολλαπλών επιπέδων:** `watchdog.ps1`, `watchdog-guard.ps1` και `fortress-analyzer.ps1` (1 λεπτός κύκλος με αυτόματη περιστροφή και έλεγχος `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Firewall:** explicitητό αποκλεισμό του DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) και του δημόσιου Ips DoH (`443`), συντονισμένο με το Linux `nftables-fortress.sh`.

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
