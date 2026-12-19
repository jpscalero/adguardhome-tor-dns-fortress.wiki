# 🛡️ εγχειρίδιο του Φρουρίου DNS: AdGuard Home + Tor + Anti- DPI + Σίκαλη A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** επαληθευμένος εγκαταστάτης SHA-256/Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` απέτυχε-κλειστό μέσω Tor, ανεκτή Αποτυχία με πραγματικό UDP καθετήρα, 55 κανόνες Snort + `GESTOR_SNORT.cmd`, μυστικά χωρίς CLI και 12 γλώσσες. · [Γλώσσες](Idiomas-el) · [Οδηγός εγκατάστασης](Guia-de-Instalacion-el)


> **τεχνικός οδηγός αναφοράς και λειτουργίας**
> **Έργο:** `adguardhome-tor-dns-fortress`
> **Συγγραφέας:** [Jpscalero](https://github.com/jpscalero)
> **Περιβάλλον αναφοράς:** Windows 11 / 10 Pro / Enterprise (x64)
> **Άδεια:** ΜΙΤ

---

## Πίνακας Περιεχομένων 📑
1. [Γενικό Όραμα και Φιλοσοφία του Σχεδίου](#1-γενικό-όραμα-και-φιλοσοφία-του-σχεδιασμού)
2. [Απειλή και διανυσματικό μοντέλο Mitigation](#2-mitigated-απειλή-και-vector-model)
3. [Μεθοδολογία και Πολυστρωματική Αρχιτεκτονική Διάγραμμα](#3-μεθοδολογία-και-διάγραμμα-αρχιτεκτονικής-multicapa)
4. [Βαθιά ανάλυση των στοιχείων](#4-βαθιά-ανάλυση-των-συστατικών-στοιχείων)
   * 4.1. Πυρήνας AdGuard Home
   * 4.2. Δακτύλιος (SOCKS5 + DNS.ion)
   * 4.3. Μηχανή κατά της DPI (GoodbyeDPI/WinDivert)
   * 4. 4. Σίκαλη (`ai_dns_guard.js`)
   * 4.5. Γεννήτρια θορύβου (`decoy_dns.js`)
   * 4.6. Επιτηρητής αυτοαναστολής (`watchdog.ps1`)
   * 4.7. Συναγερμοί Εφορίας και Ασφάλειας (`Snort 2.9.x Win64 + Npcap`)
5. [Η λύση για την αεροπειρατεία του λιμένα 53 στα Windows 11 (`ipnathlp.dll`)](#5-η-συνταξιοδότηση-της-θύρας-53-στα-windows-11-ipnathlpdll)
6. [Ανάπτυξη και Οδηγός Εγκατάστασης βήμα προς βήμα](#6-οδηγός-ανάπτυξης-και-εγκατάστασης-βήμα-προς-βήμα)
7. Set πελατών και πλοήγησης [(Brave, Chrome, Firefox)](#7-set-πελατών-και-πλοήγησης-brave-chrome-firefox)
8. [Performance και Caché Optimist](#8-απόδοση-και-caché-βελτιστοποίηση)
9. [Vivo επαλήθευση και διάγνωση σουίτα](#9-σουίτα-επαλήθευσης-και-διάγνωσης-δονήσεων)
10. Συντήρηση [, αντίγραφα ασφαλείας και ανάκτηση](#10-αντίγραφα-συντήρησης-ασφάλειας-και-ανάκτησης)
11. [Matrix επίλυσης προβλημάτων (Troubleshooting)](#11-μάτριξ-επίλυσης-προβλημάτων-troublehooting)

---

## 1. Γενικό όραμα και φιλοσοφία του σχεδιασμού

Το σύστημα **AdGuard Home + Tor DNS Privacy Fortress**είναι ένας τοπικός περιμετρικός αμυντικός σταθμός σχεδιασμένος για τη μετατροπή οποιουδήποτε σταθμού εργασίας των Windows σε κόμβο με ανοσία**από τη μαζική επιτήρηση**,**μηδενική τηλεμετρία διέρρευσε**,**Πλήρωση της συνολικής λογοκρισίας από IAPA**και**προληπτική προστασία από απειλές μέσω τεχνητής νοημοσύνης**.

Σε αντίθεση με τις παραδοσιακές ρυθμίσεις DNS όπου τα αιτήματα μεταβιβάζονται τυφλά σε δημόσιους φορείς λήψης αποφάσεων από μεγάλες εταιρείες (Cloudflare, Google) ή στον ίδιο τον τηλεπικοινωνιακό φορέα (IAPA):
* **Zero Trust στον Operator:** Το IAPA εξετάζει μόνο την κυκλοφορία TCP / UDP δυσδιάκριτη και κρυπτογραφημένη στο δίκτυο Tor. Δεν μπορώ να διαβάσω ποιες συμβουλές ονομάτων τομέα, τι ώρα και πόσο συχνά.
* **Zero που έχει τοποθετηθεί από το Upstream Resolver:** Τελικοί διακομιστές DNS (Quad9, Cloudfrare ή αναδρομική ανάλυση χρησιμοποιώντας Unbound) λαμβάνουν αιτήματα που προκύπτουν από απομακρυσμένους ή απομονωμένους κόμβους εξόδου Tor κύκλωμα. Κανείς δεν ξέρει την πραγματική σου διεύθυνση IP.
* **Μηδέν Fugas από Methates (ECS):** Η κεφαλίδα *EDNS Customer Subnet* (ECS) είναι εντελώς ακρωτηριασμένη. Το υποδικτύο σου δεν έχει συμπεριληφθεί ποτέ στη διαβούλευση.
* **Μεγάλη ανθεκτικότητα σε 0 ms:** Χάρη σε μια αισιόδοξη λανθάνουσα μνήμη RAM (32 MB / > 100.000 κορμών), οι χρήστες περιηγούνται με άμεση ταχύτητα (0 ms) σε επαναλαμβανόμενες διαβουλεύσεις ενώ το φρούριο ενημερώνει τα αρχεία καταγραφής στο παρασκήνιο.

---

## 2. Mitigated Απειλή και Vector Model

| Διάνυσμα απειλής | Παραδοσιακός μηχανισμός επίθεσης | Μείωση που εφαρμόζεται στο φρούριο |
| :--- | :--- | :--- |
| Διατήρηση δεδομένων **IAPA/**| Παθητική καταχώριση του DNS UDP διαβουλεύσεις επίπεδο κείμενο (λιμάνι 53) και μεταδεδομένα πλοήγησης. | Σήραγγα**Tor SOCKS5**: Οι διαβουλεύσεις DoH ταξιδεύουν μέσω 3 ιονισμένων πηδημάτων. Για το IAPA, η τοπική κίνηση DNS δεν υπάρχει. |
| **Βαθιά επιθεώρηση συσκευασίας (DPI)** | Ανάλυση SNI ή ISP (*Server Name Indiction*) και αεροπειρατεία RST. | **GoodbyeDPI + WinDivert**: Κατακερματισμός TCP σε επίπεδο πυρήνα, φιλοδώρημα πακέτων SYN/ACK και πλαστογραφία κεφαλίδας υπολογιστή. |
| **Διασύνδεση κυκλοφορίας**| Στατιστικά μοντέλα συγχρονισμού που συνδέουν τη δραστηριότητα του δικτύου με μια προσωπική ταυτότητα. |**Decoy DNS Whitewashing**: Ασυμπτωματική συνεχής παραγωγή θορύβου DNS σε ακαδημαϊκές πηγές με *jitter* τυχαιοποιούνται από 20 έως 55 δευτερόλεπτα. |
| **Κακόβουλο λογισμικό DGA και κακό DNS Tunes**| Troyans που παράγουν υψηλής τάξης τυχαία πεδία για να άλμα μαύρες λίστες. |**Sentinel AI (Εισαγωγή του Shannon)**: Εριστική ανίχνευση των τομέων DGA με $H (X) > $ 3,8 και άμεση προληπτική εξορία με `NXDOMAIN`. |
| **Balizas C2 (χειρισμός και έλεγχος)** | εμφυτεύματα κακόβουλου λογισμικού που εκπέμπουν *φάροι κανονικοί* σε τακτά χρονικά διαστήματα. | **Sentinel AI (Προσωρινή Ανάλυση Μεταβολής)**: Τυπικός υπολογισμός απόκλισης ($\ sigma < 400\ κείμενο {ms} $) σε διαστήματα διαβούλευσης. |
| **Λιμάνι 53 αεροπειρατεία από τα Windows 11**| Η υπηρεσία `SharedAccess` (ICS / Hyper-V) μπλοκάρει τη θύρα 53 για AdGuard Home. |**ένεση σε `IcsDnsEnabled = 0`** εγγραφή: Απενεργοποίηση διαμεσολαβητή DNS σε `ipnathlp.dll` και ρητή ανάθεση υποδοχή. |
| **Faking και Faking**| Απάτη απαντήσεις DNS (DNS Spoofing / άνθρωπος στο μέσο). |**DNSSEC Κλειστό + Παράλληλο DoH**: Κρυπτογραφική επικύρωση της απόφασης RRSIG και πολυδικαστικής ανταγωνιστικής |

---

## 3. Μεθοδολογία και Διάγραμμα Αρχιτεκτονικής Multicapa

```mermaid
flowchart TD
    subgraph Host ["💻 Τοπικός κεντρικός υπολογιστής (Windows 11)"]
        Browser["🌐 Πρόγραμμα περιήγησης (Brave / Chrome / Firefox)"]
        Decoy["🎲 Θόρυβος δολώματος DNS (decoy_dns.js)"]
        Apps["📦 Εφαρμογές συστήματος"]

        Browser -->|Αίτημα UDP/TCP 0 ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Jitter κίνησης δολώματος 20-55 s| AGH
        Apps -->|Αίτημα UDP/TCP 0 ms| AGH

        subgraph LocalDefense ["🧠 Τοπικές μονάδες άμυνας"]
            Centinela["🤖 Φύλακας AI (ai_dns_guard.js)<br/>• Εντροπία DGA Shannon<br/>• Ανίχνευση σημάτων C2<br/>• Έγχυση κανόνων NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Σαρώσεις Nmap, SSH, RDP<br/>• Διαρροές DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Αυτοθεραπευόμενος watchdog (watchdog.ps1)<br/>• Παρακολούθηση υπηρεσιών (Tor, AGH, GDPI, SnortIDS)<br/>• Διαιτησία θύρας 53"]
            Cache["⚡ Αισιόδοξη μνήμη cache RAM<br/>• 32 MB RAM (~100k εγγραφές)<br/>• Αισιόδοξο TTL 1 min - 24 h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Παρακολουθεί και επισκευάζει αυτόματα| AGH
        Watchdog -.->|Παρακολουθεί και επισκευάζει αυτόματα| TorProxy
        Watchdog -.->|Παρακολουθεί και επισκευάζει αυτόματα| GDPI
        Watchdog -.->|Παρακολουθεί και επισκευάζει αυτόματα| Snort
        Snort -->|Ειδοποιήσεις DPAPI μέσω SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Επίπεδο κατά επιθεώρησης (χώρος πυρήνα)"]
        GDPI["⚡ GoodbyeDPI (WinDivert64.sys)<br/>• Κατάτμηση TCP πακέτων SNI<br/>• Ψεύτικη κεφαλίδα Host<br/>• Συσκότιση SNI"]
    end

    subgraph AnonymityLayer ["🧅 Επίπεδο ανωνυμοποίησης (δίκτυο Tor)"]
        DoHBridge["🔌 Γέφυρα DoH/Tor (127.0.0.1:5336)"]
        TorProxy["🧅 Πύλη Tor SOCKS5 (127.0.0.1:9050)"]
        OnionDNS["🧅 Εγγενής resolver DNS Tor (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Εξωτερικό δίκτυο (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 κύριο + Cloudflare εφεδρικό μέσω Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare)<br/>• EDNS0 Padding + επικυρωμένο DNSSEC"]
        OnionNet["🧅 Δίκτυο Tor (κρυφές υπηρεσίες .onion)"]
    end

    AGH -->|Βρόχος DNS 5336| DoHBridge
    DoHBridge -->|SOCKS5 9050| TorProxy
    AGH -->|Ερωτήματα .onion| OnionDNS
    TorProxy -->|Κρυπτογραφημένη σήραγγα 3 αλμάτων| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Βαθιά ανάλυση των συστατικών στοιχείων

### 4.1. Πυρήνας AdGuard Home
AdGuard Home λειτουργεί ως ο συντονιστικός εγκέφαλος της αρχιτεκτονικής:
* **Προκαθορισμένο Προφίλ (`tor`) + Εναλλάξιμα προφίλ:** AdGuard Home επιλύει έναντι της τοπικής γέφυρας `127.0.0.1:5336` (`doh-tor-bridge.js`, HTTP / 2 πάνω Tor SOCKS5 σε Πρωτοβάθμια Quad9 και CloudFlare αντιγράφων ασφαλείας με *EDNS0 pounding* RFC 8467 και DNSSEC επικύρωση). Προαιρετικά, η `scripts/apply-dns-profile.ps1 -Profile privacy` αλλάζει τον δικό της αναδρομέα **Unbound** (`127.0.0.1:5335`).
* **Μέθοδοι άλεσης EDNS:** με `edns_client_subnet.enabled = false`, οι γεωγραφικές πληροφορίες του χρήστη δεν ταξιδεύουν ποτέ προς τα ανάντη.
* αποκλεισμός **Active AAA (`aaaa_disabled: true`):** Σε συστήματα όπου η συνδεσιμότητα IPv6 εκτελείται ασυνεπή από το IAPA ή VPN, η απενεργοποίηση των απαντήσεων AAA εξουδετερώνει τις διαρροές DNS στο IPv6 (*IPv6 Leak*).
* **Μπλοκάρισμα TLDS υψηλού κινδύνου:** Τους αρνούνται αυτόματα οι τομείς `$deny` που ολοκληρώθηκαν στις `.zip` και `.mov` για να αποτρέψουν το αυτόγραφο *phishing* και την εκτέλεση κακόβουλων αρχείων.

### 4.2. Γέφυρα DoH πάνω από Tor (SOCKS5 + DNS.ion)
*  **Γιατί όχι; `http_proxy` απευθείας για DNS:**Μέσα AdGuard Home `http_proxy: socks5://127.0.0.1:9050` καλύπτει μόνο τον πελάτη διαχείρισης HTTP (κατεβάστε λίστες / ενημερώσεις)· `dnsproxy` Δεν μπορώ να σταθώ `socks5://` Αυτός είναι ο λόγος για τον οποίο όλες οι τυπικές ερωτήσεις ταξιδεύουν από**`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** με περιστροφή `IsolateSOCKSAuth`.
* **Ανάλυση Ιθαγενών Τομέα `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Οποιαδήποτε προσπάθεια επίλυσης κρυφών υπηρεσιών `.onion` απευθύνεται άμεσα και αποκλειστικά στην εσωτερική λύση του Tor στη θύρα `5350`, επιτρέποντας διαφανή πρόσβαση σε υπηρεσίες δικτύου ιόντων από υποστηριζόμενες εφαρμογές.

### 4.3. Μηχανή κατά της DPI (GoodbyeDPI/WinDivert)
GoodbyeDPI τρέχει σε επίπεδο πυρήνα χρησιμοποιώντας το χειριστήριο `WinDivert.sys`. Έχει ως στόχο να αναχαιτίσει και να τροποποιήσει την εξερχόμενη κυκλοφορία πριν αγγίξει τη φυσική κάρτα δικτύου:
1. **SSI Τμήμα συσκευασίας:** Διαιρούμε το αρχικό πακέτο TLS Clientello σε δύο μέρη στο ακριβές όριο όπου αρχίζει η επικεφαλίδα ένδειξης ονόματος εξυπηρετητή. Τα βαθιά τείχη προστασίας παρακολούθησης (DPI) ελπίζουν να δουν το όνομα τομέα σε ένα ενιαίο συνεχές πακέτο. Όταν κατακερματίζονται, οι παθητικοί αναλυτές αποτυγχάνουν να ξαναχτίσουν τη ροή και επιτρέπουν στη σύνδεση να περάσει χωρίς να τους μπλοκάρουν.
2. **Ένεση Host False Head σε επίπεδο HTTP:** προσθέτει μια κεφαλίδα με πρόσθετο χώρο που υποδηλώνει τις λίστες αποκλεισμού των παρόχων Διαδικτύου.

### 4. 4. Σίκαλη (`ai_dns_guard.js`)
Ένας ανεξάρτητος πράκτορας πληροφοριών και απάντησης γραμμένος στο Node.js που παρακολουθεί την εγγραφή των γεγονότων σε πραγματικό χρόνο:
* **Ανίχνευση της DGA (Αλγόριθμοι της γενιάς Domain) χρησιμοποιώντας την Entropy Shannon:** (στα Αγγλικά)
Υπολογίζει το επίπεδο αβεβαιότητας πληροφοριών του ονόματος τομέα:
$H (X) = - \ άθροισμα   {i = 1} ↑ {n} P (x   i) \ log   2 P (x   i) $
Όπου $P (x   i) $ είναι η συχνότητα χαρακτήρα των $x   i $ για την ετικέτα τομέα. Εάν η εντροπία υπερβαίνει το κρίσιμο όριο ($H (X) > 3,8) και το μήκος είναι πάνω από 12 χαρακτήρες (τυπικό των οικογενειών Ransomware όπως το Locky, CryptoLocker ή Necurs), το Sentinel αμέσως εγχέει έναν δυναμικό κανόνα αποκλεισμού:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Ανίχνευση περιοδικών φώτων C2:** (στα Αγγλικά)
Εντοπίστε τα τελευταία 10 χρονικά γραμματόσημα για κάθε τομέα. Αν ένας τομέας έχει ένα μέσο εύρος $\ bar {t} < 30\ κείμενο {s} $ και μια τυπική απόκλιση $\ sigma < 400\ κείμενο {ms} $, ταξινομεί το μοτίβο ως αυτοματοποιημένη επικοινωνία φάρου και κόβει τη σύνδεση κατά 0 ms.

### 4.5. Γεννήτρια θορύβου (`decoy_dns.js`)
* Εκπέμπει συνθετική και τυχαιοποιημένη κίνηση DNS σε περισσότερους από 40 τομείς υψηλής φήμης (διεθνή πανεπιστήμια: MIT, Stanford, Οξφόρδη, Cambridge Science αποθετήρια: CERN, ArXiv, Wikipedia, Gutenberg και πρότυπα Διαδικτύου: IETF, W3C, IANA, EFF).
* Χρησιμοποιεί έναν αλγόριθμο του **Jitter Dynamic Gaussian** που κυμαίνεται από 20.000 ms έως 55.000 ms, καταστρέφοντας κάθε πιθανότητα ότι ένας εξωτερικός παρατηρητής θα κατασκευάσει ένα γράφημα δραστηριότητας χρήστη ή συμπεραίνει όταν ο χρήστης είναι ενεργός ή απουσιάζει από τον υπολογιστή του.

### 4.6. Επιτηρητής αυτοαναστολής (`watchdog.ps1`)
Μια διαδικασία συνεχούς παρακολούθησης βρόχου που εκτελείται κάτω από το λογαριασμό `NT AUTHORITY\SYSTEM`:
1. Ελέγξτε κάθε 15 δευτερόλεπτα την υποδοχή της θύρας SOCKS5 του Tor (`127.0.0.1:9050`). Εάν βρεθούν 2 διαδοχικές κρίσεις, επανεκκινήστε την υπηρεσία `tor` με δύναμη.
2. Διευθύνει μια ζωντανή δοκιμαστική διαβούλευση με AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Αν δεν έχετε καμία απάντηση, επαναφέρετε `AdGuardHome`.
3. Ενεργή παρακολούθηση της θύρας `53 UDP`. Εάν παρατηρήσετε ότι `svchost.exe` ή άλλη διαδικασία του συστήματος έχει προσπαθήσει να πάρει τη θύρα 53, εξουδετερώνει τη διαδικασία infran και επαναφέρει την υποδοχή για AdGuard Home.
4. Διατηρεί το `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` και, αν είναι εγκατεστημένο ο Snort, παρακολουθεί την υπηρεσία NSSM `SnortIDS`, την ανάπτυξη / ύπαρξη του `C:\Snort\log\alert.ids` και το ρολόι `Snort_Notify_Watcher`.

### 4.7. Συναγερμοί Εφορίας και Ασφάλειας (`Snort 2.9.x Win64 + Npcap`)
* **μητρική συνεργασία:**`scripts/setup-snort.ps1` αναπτύσσει**Snort 2.9.x Win64**σε παθητική λειτουργία για το φυσικό προσαρμογέα LAN από**Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), συνυπάρχουν χωρίς σύγκρουση με `WinDivert64.sys` (`GoodbyeDPI`) και με αυτόματη απόκλιση από Winpchap x86 σε `legacy-x86-winpcap-bak\`.
* **55 τοπικούς κανόνες (`config/local.rules`):** Εντοπίζουν πρόσβαση σε παρακολουθούνται τομείς, CRI pings σε LAN, Nmap scans (SYN / FIN / XMAS / NULL / Payload), SSH προσπάθειες (`:22`) και RDP (`:3389`), DNS διαρροή (`:53`) / DoT (`:853`), κίνηση `mDNS` / `LLMNR` / `NBT-NS` και επιθέσεις `WPAD`.
* **Ειδοποιήσεις `ntfy` DPAPI μέσω Tor (`scripts/snort-notify.ps1`) και Περιστροφή (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` κάτω από τα ελάχιστα προνόμια (`S-1-5-19`), εικόνα του URL / θέμα με DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), απολυμαίνει το εσωτερικό ips και περιστρέφεται η συμπιεσμένη σύνδεση στο `C:\Snort\log\archive\`. Ένας πλήρης οδηγός για [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-el).

---

## 5. Η συνταξιοδότηση της θύρας 53 στα Windows 11 (`ipnathlp.dll`)

### Εγκληματική διάγνωση
Στα Windows 11 και Windows 10, ενώ επιτρέπουν εξαρτήματα όπως **Hyper-V**,**WSL2**και**Mobile Wireless Coverage**, το λειτουργικό σύστημα παράγει εικονικούς προσαρμογείς δικτύου (όπως `vEthernet (Default Switch)`).

Για την παροχή συνδεσιμότητας σε αυτούς τους εικονικούς προσαρμογείς, τα Windows ξεκινούν την υπηρεσία **`SharedAccess` (**). Η υπεύθυνη βιβλιοθήκη (`C:\Windows\System32\ipnathlp.dll`) περιέχει έναν αρχαϊκό διακομιστή DNS μεσολάβησης που συνδέει με το `0.0.0.0:53 UDP` χρησιμοποιώντας τη σημαία υποδοχής `SO_EXCLUSIVEADDRUSE`.

Αυτό δημιουργεί δύο καταστροφικά προβλήματα για κάθε τοπικό διακομιστή DNS:
1. Συγκρότημα σύνδεσης **για AdGuard Home:** AdGuard Home δεν μπορεί να ανοίξει `127.0.0.1:53` και `0.0.0.0:53` επειδή τα Windows τους αρνείται την πρόσβαση (`WSAEACCES` / Σφάλμα 10013). Το AdGuard Home εξακολουθεί να υποβιβάζεται σε ακρόαση μόνο στο IPv6 (`[::]:53`).
2. **Πτώση πλοήγησης (`DNS_PROBE_POSSIBLE`):** Όταν ο περιηγητής (Brave, Chrome) στέλνει ερωτήματα IPv4, εμπίπτουν στο διαμεσολαβητή DNS του `SharedAccess`. Δεδομένου ότι αυτό το συστατικό των Windows δεν καταλαβαίνει το σύγχρονο `HTTPS` (Τύπος 65) και την ασύγχρονη ανάλυση του Chromium, τα αιτήματα κρέμονται ήσυχα, οδηγώντας σε σφάλμα `DNS_PROBE_POSSIBLE`.

### Η ασφαλής λύση χωρίς αφή Windows δυαδικά (`ipnathlp.dll`)
Χρησιμοποιώντας την ανάλυση δυαδικών συμβολοσειρών `ipnathlp.dll`, εντοπίστηκε το εγγενές κλειδί εγγραφής Windows 11: **`IcsDnsEnabled`**. Το `ServiceDll` δεν είναι τροποποιημένο ή ρενόμπρα.

Κατά την εφαρμογή των ακόλουθων εντολών σε υψηλά PowerShell, το proxy DNS των Windows θα απενεργοποιηθεί μόνιμα χωρίς να επηρεάζει τα προστατευμένα αρχεία συστήματος:

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

Μετά την εφαρμογή αυτού, η θύρα 53 είναι ελεύθερη στο 100%, έτσι ώστε η AdGuard Home να συνδεθεί αποκλειστικά με:
* `127.0.0.1:53` (UDP και TCP)
* `::1:53` (UDP και TCP)

---

## 6. Οδηγός ανάπτυξης και εγκατάστασης βήμα προς βήμα

### Βήμα 1: Αποθετήριο κλωνοποίησης
Άνοιγμα PowerShell ως **Διαχειριστής** και έργο κλώνων:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Βήμα 2: Εκτέλεση αυτοματοποιημένης εγκατάστασης
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
Ο εγκαταστάτης εκτελεί αναλόγως:
1. Εξουδετέρωση `SharedAccess` στην εγγραφή (χωρίς τροποποίηση `ServiceDll`).
2. Αντίγραφο ρύθμισης θωρακισμένων `C:\AdGuardHome\AdGuardHome.yaml`.
3. Ανάπτυξη των σεναρίων `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` και `decoy_dns.js`.
4. Σύνδεση ενεργοποιημένων προσαρμοστών μη loopback με `127.0.0.1` (`::1` μόνο εάν ενεργοποιηθεί το IPv6) και κρυπτογράφημα DPAPI `config\.env`.
5. Καταχώριση προγραμματισμένων εργασιών (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) και, εάν το `-IncludeSnort` υποδεικνύει, πλήρη ενσωμάτωση των **Snortids** (`scripts\setup-snort.ps1`).
6. Αγοράστηκε σύστημα DNS cache (`Clear-DnsClientCache`) και τρέχει **28** ελέγχους.

---

## 7. Set Πελατών και Πλοήγησης (Brave, Chrome, Firefox)

### Για Ναυτεμπορικούς Χρώμιο (Brave, Google Chrome, Microsoft Edge)
1. **Αποφύγετε DoH Εσωτερική δύναμη σε αριθμητικό IPS:**
Το Chromium επικυρώνει αυστηρά τα πιστοποιητικά SSL κατά τη χρήση DNS-Over-HTTPS απευθείας. Για την καλύτερη χρήση του αγωγού Tor του φρουρίου σε 0 ms:
   * Πήγαινε στο: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * Σε **χρησιμοποιώντας**ασφαλή DNS Section, επιλέξτε**"με τον τρέχοντα πάροχο υπηρεσιών σας"** (ή αφαιρέστε το για σαφή χρήση του `127.0.0.1` OS).
2. **Κρυπτογραφημένος Πελάτης Γεια σας (ECH):** (στα Αγγλικά)
Γενναίοι και Chrome έχουν υποστήριξη ECH. Μετά την ανάλυση των αιτήσεων του AdGuard Home για HTTPS (Type 65) με παραμέτρους του εξυπηρετητή upstream, ο περιηγητής θα διαπραγματευτεί αυτόματα την ECH με υποστηριζόμενους ιστότοπους (όπως το CloudFlare και το GitHub), κρυπτογραφώντας το SNI στη χειραψία TLS.
3. **Επανεκκίνηση του περιηγητή:** (στα Αγγλικά)
Μετά την εγκατάσταση του φρουρίου, είναι **θεμελιώδη** για να επαναφέρετε ολόκληρη τη διαδικασία του προγράμματος περιήγησης (`brave://restart` ή `chrome://restart`) για να αδειάσετε τα εργαλεία των υποδοχών με κλικ μνήμης.

---

## 8. Απόδοση και Caché Βελτιστοποίηση

Μια κοινή ανησυχία με τις διαβουλεύσεις DNS σε όλο το δίκτυο Tor είναι λανθάνουσα (150 ms - 400 ms ανά 3 falft κύκλωμα). Αυτή η αρχιτεκτονική επιλύει τον αντίκτυπο στην πλοήγηση χρησιμοποιώντας μια στρατηγική **cache σε δύο επίπεδα**:

1. **Μέγεθος λανθάνουσας λανθάνουσας μνήμης:** `cache_size: 33554432` (32 Megabytes σε RAM, επαρκής για να διατηρήσει περισσότερα από 100.000 ονόματα τομέα).
2. **Κασέ Όπτιμμα (`cache_optimistic: true`):**
Όταν το TTL λήξει από έναν ήδη συμβουλευόμενο τομέα, το AdGuard Home **παρέχει την άμεση απάντηση στα 0 m** στο πρόγραμμα περιήγησης από τη μνήμη και, στο παρασκήνιο, στέλνει το ερώτημα μέσω Tor για να ανανεώσει το μητρώο. Ο χρήστης δεν αντιλαμβάνεται ποτέ την καθυστέρηση του κυκλώματος Tor.
3. **Ελάχιστη δύναμη TTL (`cache_ttl_min: 300`):**
Εμποδίζει τα μικροσκοπικά ΤΤ (30 δευτερόλεπτα) από το να εξαναγκάσουν περιττά επαναλαμβανόμενα ψηφίσματα.

---

## 9. Σουίτα επαλήθευσης και διάγνωσης δονήσεων

Το αποθετήριο περιλαμβάνει ένα αναπόσπαστο εργαλείο παρακολούθησης `scripts\test_fortress.ps1`. Κάντε το οποιαδήποτε στιγμή:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Αποτελέσματα δοκιμών αναφοράς:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

Για να επικυρώσετε ανεξάρτητα ότι δεν υπάρχουν διαρροές, παραπλανητική cache ή σταματημένες υπηρεσίες (αρνητικό anti- `8.8.8.8` / `853`, `dnssec-failed.org`, πραγματικό IP Tor, ανάπτυξη σε ψηφιολέξεις `alert.ids`, καταστροφική ανάκτηση `Stop-Service` και ακεραιότητα **[Έλεγχοι](Verificacion-Cero-Confianza-y-Auditorias-el)**.

---

## 10. Αντίγραφα συντήρησης, ασφάλειας και ανάκτησης

### Γρήγορο αντίγραφο ασφαλείας
Εκτέλεση με PowerShell για υποστήριξη των ρυθμίσεων και των κανόνων:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Επαλήθευση καταχωρίσεων σε πραγματικό χρόνο
* Ημερολόγιο **του Watchdog:** (στα Αγγλικά)
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Ημερολόγιο της Σίκαλης AI:** (στα Αγγλικά)
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* Καταγραφή **από την κυκλοφορία καθισμάτων:** (στα Αγγλικά)
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Ασφάλεια και Παρατηρητής ειδοποιήσεις:** (στα Αγγλικά)
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Μάτριξ επίλυσης προβλημάτων (Troubleshooting)

| Παρατηρηθέντα συμπτώματα | πιθανή ριζική αιτία | Άμεσο διάλυμα |
| :--- | :--- | :--- |
| Ο περιηγητής εμφανίζει `DNS_PROBE_POSSIBLE` κατά το άνοιγμα οποιουδήποτε ιστού. | Ο περιηγητής έχει ανοιχτές υπολειπόμενες υποδοχές ή `SharedAccess` έχει λάβει θύρα 53. | 1. Τρέξε `scripts\test_fortress.ps1`. <br/> 2. Επανεκκίνηση του προγράμματος περιήγησης με `brave://restart`. <br/> 3. Εκκαθάριση λανθάνουσας μνήμης Windows με `Clear-DnsClientCache`. |
| Η θύρα SOCKS5 `9050` δίνει σφάλμα σύνδεσης. | Η υπηρεσία της Tor βρίσκεται ή βρίσκεται υπό αναβάθμιση στη συναίνεση του δικτύου της. | Εκτέλεση `Restart-Service tor -Force` και περιμένετε 5 δευτερόλεπτα για να ρυθμίσετε και τα 3 άλματα. |
| AdGuard Home δεν ξεκινά με " λιμένα σε χρήση. | Μια άλλη διαδικασία ή υπηρεσία Windows έχει προσπαθήσει να ανοίξει τη θύρα 53. | Εκτελέστε το βήμα 1 του `scripts\install_fortress.ps1` για να εκχωρήσετε τη θύρα αποκλειστικά στο AdGuard Home. |
| Οι σελίδες φορτώνουν αργά στην πρώτη πρόσβαση μετά την ενεργοποίηση του υπολογιστή. | Η κρύπτη του AdGuard Home είναι κρύα και ο Tor διαπραγματεύεται τα πρώτα του κυκλώματα DoH. | Κανονικό για τα πρώτα 60 δευτερόλεπτα μετά την έναρξη. Μόλις γεμίσει η αισιόδοξη κρύπτη, οι απαντήσεις παραδίδονται σε 0 ms. |
| Ο περιηγητής εμφανίζει `ERR_ADDRESS_INVALID` σε μια ειδική υπηρεσία (p. 3) ε. ζ `netflix.com`). | Ο Σνορτ είναι παθητικός και δεν εμποδίζει την κίνηση. AdGuard Home επιστρέφει `0.0.0.0` χρησιμοποιώντας `filtering.blocked_services.ids` ή έναν τοπικό κανόνα. | Ελέγξτε `filtering.blocked_services.ids` σε `C:\AdGuardHome\AdGuardHome.yaml` (ή web panel) και εκτελέστε `Clear-DnsClientCache`. |
| `snort.exe -V` ή `SnortIDS` Αποτυχία από DLLs Winpchap x86 ή Driver Npcap. | Ο εγκαταστάτης Snort Win64 αφήνει DLLs x86 στο `C:\Snort\bin\`. | Τρέχει `scripts\setup-snort.ps1` (απομακρυσμένη DLS x86 και προκλήσεις `C:\Windows\System32\Npcap` σε `PATH` χωρίς να αγγίζει `WinDivert`) και ισχύει με `COMPROBAR_SNORT.cmd`. |
| Χωρίς το Διαδίκτυο στο πανεπιστήμιο / αιχμάλωτη πύλη ή στο φως ενός VPN. | `failsafe-dns.ps1` βλέπει `127.0.0.1:53` ζωντανός (μη έκτακτης ανάγκης), αντικαθιστά VPN DNS ή μπλοκ `:53` / NRPT ή `HaGeZi filter_52` / `GoodbyeDPI` / Tor συγκρούονται με το δίκτυο. | Εφαρμογή συνύπαρξης (`-Profile censorship` + `tor-bridges.ps1` + εξαίρεση VPN) ή σαφής παύση των εργασιών παρακολούθησης + `failsafe-dns.ps1 -Restore`. Βλέπε [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-el). |
| Όλα τα εξωτερικά DNS δίνουν `SERVFAIL` μετά την έναρξη ή την αλλαγή του watchολογιού / χειμερία νάρκη. | Ρολόι γρήγορου συστήματος (μη έγκυρο DNSSEC / Tor), `privacy` προφίλ με UDP `:53` αλιεύονται ή παλιές υποδοχές μετά από Dock / χειμερία νάρκη. | Συγχρονισμένη ώρα (`w32tm /resync /force`), επιστροφή στο `-Profile tor` εάν είστε δημόσιο δίκτυο, ή επαναφορά `tor` και `AdGuardHome_Fortress_DoHBridge`. |

---

*Εγχειρίδιο που εκπονήθηκε και διατηρείται από [Jpscalero](https://github.com/jpscalero). Το έργο προστατεύεται με άδεια ανοικτού κώδικα MIT.*
