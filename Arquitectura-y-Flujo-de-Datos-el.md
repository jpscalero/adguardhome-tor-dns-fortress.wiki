# Αρχιτεκτονική και ροή δεδομένων 🏛️

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** `snort-notify.ps1` Αποτυχία-κλειστή μέσω Tor, Αποτυχία με πραγματική ανεκτή UDP καθετήρα (6,5 s + reattemps), 55 κανόνες Snort, σκυλί ρολόι mutex / `Snort_Health` και σε βάθος άμυνα με SHA-256 check στον εγκαταστάτη. [Γλώσσες](Idiomas-el) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Το Τμήμα δηλώνει προσεκτικά τον κύκλο ζωής μιας διαβούλευσης DNS και τον τρόπο με τον οποίο τα πακέτα δικτύου διασχίζουν κάθε ένα από τα αμυντικά στρώματα του φρουρίου.

---

## 🔄 A DNS Αίτηση κύκλου ζωής

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplicación / Navegador
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ RAM Optimistic Cache
    participant AI as 🤖 Centinela AI (Gemini vía Tor)
    participant Bridge as 🔐 Puente DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nodos de Salida Tor
    participant Upstream as 🌍 DoH Neutrales (Quad9 / Cloudflare)

    App->>AGH: Consulta DNS UDP (ej. github.com o servicio.onion)
    alt Dominio .onion (Servicio Oculto Dark Web)
        AGH->>TorDNS: Enruta consulta hacia 127.0.0.1:5350
        TorDNS-->>AGH: Devuelve IP virtual sintética (10.192.0.0/10)
        AGH-->>App: Entrega IP virtual mapeada para navegación anónima
    else Dominio en Caché RAM
        AGH->>Cache: Búsqueda en memoria
        Cache-->>AGH: Registro A/HTTPS válido
        AGH-->>App: Respuesta Instantánea (0 ms)
        Note over AGH,Upstream: Si el TTL expiró, refresca en segundo plano vía Tor
    else Dominio Nuevo (Sin Caché)
        AGH->>AI: Inspección heurística y filtrado por listas negras
        alt Dominio Malicioso / DGA / Telemetría
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqueado)
        else Dominio Legítimo
            AGH->>Bridge: Consulta DoH local o Unbound recursivo (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flujo TCP local hacia Guard Nodes de Tor
            GDPI->>TorExit: Evasión de DPI en kernel (fragmentación SNI / TCP)
            TorExit->>Upstream: Entrega consulta cifrada DoH
            Upstream-->>TorExit: Respuesta DoH con firma DNSSEC
            TorExit-->>TorSocks: Retorna por el circuito de 3 saltos
            TorSocks-->>Bridge: Respuesta verificada
            Bridge-->>AGH: Devuelve respuesta limpia
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end

    Note over GDPI,Snort: Capa pasiva Npcap (sin interferir con WinDivert ni puerto 53)
    Snort-->>Snort: Detecta escaneos Nmap, SSH/RDP, WPAD y fugas :53/:853
    Snort->>TorSocks: Envía alertas ntfy DPAPI sanitizadas (snort-notify.ps1)
```

---

## 🛡️ Αμυντικά και σκοπικά ακρωτήρια

### 1. Τοπική μονάδα υποδοχής (Socket Βιβλιοδεσία Explicit)
* Υποδοχές **:** `127.0.0.1:53` και `::1:53` (UDP και TCP) συν το τοπικό IPv4 της ενεργού διασύνδεσης.
* **άλεση EDNS Customer Subnet (ECS):** Ψητή φρυγανιά (`edns_client_subnet.enabled: false`). Κανένα στοιχείο σχετικά με τη γεωγραφική θέση ή το υποδίκτυο του πελάτη δεν εισάγεται στη διαβούλευση.
* **αποκλεισμός AAAA:** αποτρέπει τις διαρροές κυκλοφορίας μέσω μη κρυπτογραφημένων σηράγγων IPv6.
* Δυναμικός συγχρονισμός δικτύου **:** Το Watchdog ανιχνεύει αυτόματα αλλαγές IP στο WiFi ή DHCP και αναδιαμορφώνει τις θύρες σύνδεσης για να εξασφαλίσει συνεχή διαθεσιμότητα.

### 2. Στρώμα ελέγχου του IA (`ai_dns_guard.js`)
* Παρακολούθηση σε πραγματικό χρόνο με χρήση `ai_dns_guard.js`.
* Προσωρινή ανάλυση διασποράς για την ανίχνευση Trojan beacons (C2 Beatoning).
* Ανίχνευση εντροπίας στον καταχωρημένο τομέα (*Apex Domain*) για την εξουδετέρωση της DGA χωρίς ψευδώς θετική σε πλατφόρμες cloud.
* Επικύρωση κειμένου με τη χρήση τηλεφωνικών κλήσεων στο Gemini API της Google δρομολογήθηκε από Tor SOCKS5 (`AI_USE_TOR=1`, *απέτυχε-κλειστό*).

### 3. Στρώμα εξόδου επιπέδου πυρήνα (GoodbyeDPI)
* Χρησιμοποιώντας τον οδηγό `WinDivert.sys`, επιλέξτε τα εξερχόμενα πακέτα TCP στους κόμβους *του Tor Guard* (*Server Name*).
* Τα παθητικά συστήματα λογοκρισίας IPS του IPS αδυνατούν να ξαναχτίσουν το κατακερματισμένο πακέτο και να επιτρέψουν τη σύνδεση.

### 4. Στρώμα πλήρωσης, διαφυγής και ανώνυμων μεταφορών (`doh-tor-bridge.js`, Unbound και Tor)
* Κάθε ανάντη αίτημα ταξιδεύει από προεπιλογή μέσω της τοπικής γέφυρας **DoH / Tor (`127.0.0.1:5336`)** σε `socks5://127.0.0.1:9050`, χωρίς μοναδική `User-Agent`, με **EDNS0 σφυρηλάτηση RFC 8467** (128 byt blocks) και SOCKS5 διαπιστευτήρια περιστροφή κάθε 10 λεπτά (`IsolateSOCKSAuth`). Προαιρετικό, το προφίλ `privacy` μεταβιβάζει το θέρετρο στο **Unbound (`127.0.0.1:5335`)**.
* Το πιστοποιητικό ταυτοποίησης ροής και ελέγχου **:** με `IsolateDestAddr IsolateDestPort` και `CookieAuthentication 1` σε `ControlPort 9051`, κάθε DoH disliver χρησιμοποιεί ένα ανεξάρτητο κύκλωμα Tor και τοπικές διαβουλεύσεις παρακολούθησης είναι περιορισμένες.
* **Native Κρυφή Ανάλυση Υπηρεσιών: Οι ερωτήσεις** σε τομείς `.onion` ανακατευθύνονται σε `127.0.0.1:5350`, όπου η Tor παράγει δυναμικά μια εικονική IP χαρτογράφηση στο υποδίκτυο `10.192.0.0/10` με `AutomapHostsOnResolve 1`.
* **Μηδέν δίσκος γράφει:** Η οδηγία `AvoidDiskWrites 1` εμποδίζει τον Tor από την καταγραφή της δραστηριότητας του δίσκου, μεγιστοποιώντας την αντίσταση στην εγκληματολογική ανάλυση.

### 5. Κατάλληλη και ασφαλής κάπα (`Snort 2.9.x Win64`)
* NSSM `SnortIDS` υπηρεσία με παθητική λειτουργία και με **Npcap** (`checksum_mode: none`) και με `WinDivert64.sys` χωρίς να παρεμβαίνει στη θύρα `53`.
* Evalúa **55 τοπικούς κανόνες** (`config/local.rules`, `SID 1000001` – `1000112`: domains παρακολούθησης, ICMP LAN pings, Nmap scans, SSH `:22` RDP `:3389` DNS διαρροή `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS και επιθέσεις WPAD).
* `scripts/snort-notify.ps1` παρακολουθεί `C:\Snort\log\alert.ids` στο `SERVICIO LOCAL` (`S-1-5-19`) λογαριασμό, εικόνα υψηλής εντροπίας URL / θέμα `ntfy` με **DPAPI (`LocalMachine`)**, sanitiza εσωτερική ips και να εκδώσει τιμές περιορισμένη ειδοποιήσεις μέσω Tor SOCKS5.

### 6. Ακρωτήριο Anti-Tampering, Watchdog και Analyzer (`v2.2.x`)
* **μυστικό DPAPI και πολλαπλή:** `protect-env-secrets.ps1` εικόνα τα ευαίσθητα πλήκτρα για `config/.env` `integrity-check.ps1` επαληθεύει SHA-256 και Authenticode υπογραφές.
* Παρακολούθηση πολλαπλών επιπέδων **:** `watchdog.ps1`, `watchdog-guard.ps1` και `fortress-analyzer.ps1` (1 λεπτός κύκλος με αυτόματη περιστροφή και έλεγχος `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Firewall:** explicitητό αποκλεισμό του DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) και του δημόσιου Ips DoH (`443`), συντονισμένο με το Linux `nftables-fortress.sh`.

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
