# 🔒 Ριπτογραφία DNSSEC και την ορθογραφική ασφάλεια

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** κρυπτογραφική παρακολούθηση του εγκαταστάτη (SHA-256 και Authenticode `AdGuardHome.exe`), SHA-256 πολλαπλή ακεραιότητα 49 αρχείων σε `C:\AdGuardHome` και DPAPI γενιά του θέματος ntfy. [Γλώσσες](Idiomas-el) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Στην αρχιτεκτονική του φρουρίου, η κρυπτογράφηση του καναλιού μεταφοράς (DoH about Tor) επιλύει το απόρρητο **** και **ανωνυμία** αλλά η αυθεντικότητα **** πληροφορίες στην πηγή του.

Για να εξασφαλιστεί ότι κανείς δεν μπορεί να νοθεύσει την απάντηση DNS, το σύστημα υλοποιεί **DNSSEC (Επεκτάσεις Ασφαλείας Συστήματος Domain Name)** και μια ενότητα ανίχνευσης **Bugus NXDOMAIN**.

---

## 1. DNSSEC Κρυπτογραφική αλυσίδα εμπιστοσύνης

Η DNSSEC προσθέτει ψηφιακές υπογραφές στα μητρώα DNS με βάση ασύμμετρη κρυπτογραφία κλειδιού (ECDSA / RSA-SHA256).

```mermaid
graph TD
    Root["🔑 Zona Raíz (.)<br/>Clave KSK Raíz (ICANN)"] -->|Firma DS| TLD["🔑 Zona TLD (.org / .com)<br/>Clave ZSK / KSK de Zona"]
    TLD -->|Firma DS| Domain["🔑 Zona de Dominio (github.com)<br/>Clave Pública del Dominio"]
    Domain -->|Firma RRSIG| Record["📄 Registros A / AAAA / HTTPS<br/>(Datos Verificados)"]
    
    subgraph ValidacionLocal ["🛡️ Validación Criptográfica en AdGuard Home"]
        Record -.->|Comprobación RRSIG| Validator["Cálculo Criptográfico Local<br/>(enable_dnssec: true)"]
        Validator -->|Firma Válida| Trust["✅ Auténtico y No Modificado"]
        Validator -->|Firma Inválida / Tamper| Drop["🚨 SERVFAIL (Ataque Bloqueado)"]
    end
```

### Ενεχόμενα αρχεία
1. **RRSIG (Υπογραφή αρχείου πόρων):** Περιέχει υπολογιστική ψηφιακή υπογραφή σε ένα σύνολο αρχείων καταγραφής (RRset) χρησιμοποιώντας το ιδιωτικό κλειδί της περιοχής.
2. **DNSKEY:** περιέχει το δημόσιο κλειδί που χρησιμοποιείται από AdGuard Home για την επικύρωση της υπογραφής `RRSIG`.
3. **DS (υπογράφων μεταβίβασης):** Το κρυπτογραφικό κλειδί *Hash* `DNSKEY` που δημοσιεύθηκε στην περιοχή του πατέρα (e. ζ. στο `.com` για τον τομέα `ejemplo.com`), δημιουργώντας μια αδιάκοπη αλυσίδα μέχρι το βασικό κλειδί του ICANN.
4. **NSEC / NSEC3 (Επόμενη ασφαλής εγγραφή):** Εισέβαλε κρυπτογραφική επίδειξη ότι ένας τομέας **δεν υπάρχει**, εμποδίζοντας τους μεσάζοντες να εφεύρουν απαντήσεις ή καταργώντας νόμιμους τομείς.

---

## 2. Απειλές Mitiged από DNSSEC στο φρούριο

| Επίθεση Mitigado | Μηχανισμός επίθεσης | Πώς DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (επίθεση Kaminsky)** | Ένεση πλαστών πακέτων UDP με αναγνωριστικά εκποιημένων συναλλαγών για τη σύνδεση ενός πάγκου με μια κακόβουλη IP. | Ο επιτιθέμενος δεν έχει το ιδιωτικό κλειδί για τη δημιουργία ενός μαθηματικά συνεπούς μητρώου `RRSIG`. AdGuard Home απορρίψτε τη διεφθαρμένη απάντηση. |
| **Απαγωγή BSP Rite (BGP Hijacking)** | Ανακοίνωση δόλιων διαδρομών από κακόβουλη AS για την υποκλοπή της κυκλοφορίας σε δημόσιους διακομιστές DNS. | Ακόμα και αν η κυκλοφορία πέσει σε έναν απατεώνα διακομιστή DNS, οποιαδήποτε τροποποιημένη απάντηση δεν θα έχει έγκυρη υπογραφή και θα απορριφθεί. |
| **Συνταξιοδότηση Domains από την IAPA** | Χειριστές που ανακατευθύνουν τις λογοκριμένες τοποθεσίες στις πύλες αποκλεισμού της κυβέρνησης. | Η υπογραφή του νόμιμου ιστότοπου δεν θα ταιριάζει με την IP της πύλης αποκλεισμού του IAPA, οδηγώντας σε άμεση απόρριψη. |

---

## 3. Άμυνα κατά της απαγωγής "Bogus NXDOMAIN"

### Η πρακτική κατάχρησης του IAPA
Όταν ένας χρήστης πληκτρολογεί έναν ανύπαρκτο τομέα (π.χ. `web-que-no-existe-12345.com`), το πρότυπο DNS ορίζει για να επιστρέψει έναν κωδικό απόκρισης **`NXDOMAIN`** (Μη Υφιστάμενος Τομέας).

Παρ' όλα αυτά, πολυάριθμοι πάροχοι Διαδικτύου (Movistar / Telefónica, Vodafone, Orange, Comcast και Verizon) αμφισβητούν ερωτήματα που θα πρέπει να επιστραφούν `NXDOMAIN` και απάντησαν με μια ψεύτικη διεύθυνση IP **** με τους δικούς της διαφημιστές:
* Ανακατεύθυνση του προγράμματος περιήγησης σε πύλες με διαφημίσεις, χορηγούς συνδέσμους και pixels κομμάτι.
* Διακοπή εφαρμογών που εξαρτώνται από τη λήψη ενός νόμιμου `NXDOMAIN` για την επικύρωση ονομάτων ή την ανίχνευση διαθεσιμότητας υπηρεσιών.

### Η λίστα NXDOMAIN στο `AdGuardHome.yaml`
Στο φρούριο, δημιουργήσαμε την οδηγία `bogus_nxdomain` με τις πιο διαδεδομένες φωτογραφίες αεροπειρατείας:

```yaml
dns:
  bogus_nxdomain:
    - 92.242.140.21       # Barefruit ISP Hijack
    - 92.242.132.16       # Barefruit ISP Hijack
    - 92.242.132.24       # Barefruit ISP Hijack
    - 212.166.190.241     # Telefónica / Movistar España DNS Redirector
    - 212.166.190.242     # Telefónica / Movistar España DNS Redirector
    - 80.58.61.250        # Terra Networks / Telefónica Ads
    - 80.58.61.254        # Terra Networks / Telefónica Ads
    - 62.36.225.150       # Vodafone España Redirector
    - 146.112.61.106      # OpenDNS Block/Search Guide
    - 8.15.7.117          # Level 3 Search Hijack
    - 8.15.7.118          # Level 3 Search Hijack
    - 63.251.179.17       # Qwest / CenturyLink Hijack
```

Μηχανισμός δράσης **:** Εάν οποιοσδήποτε διακομιστής ανάντη επιστρέφει μια διεύθυνση IP που αναφέρεται στο `bogus_nxdomain`, το AdGuard Home ανιχνεύει εμπορική αεροπειρατεία, απορρίπτει το IP και δίνει στον πελάτη τον σαφή τυπικό κωδικό `NXDOMAIN`.

---

## 4. Ιδιοκτησιακό Matrix Σύγκρισης Προσωπικών Δεδομένων

| Πρωτόκολλο | Συμπλήρωση Διαμετακόμισης | Αυθεντικότητα δεδομένων | IP Απόκρυψη σε διαλύτη | Άρδευση IPR σε IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | Αριθ. ❌ | Αριθ. ❌ | ❌ αριθ. (IP που εκτίθεται σε IPS και server) | ❌ Νούλα |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Μόνο αν υπάρχουν DNSSEC | ❌ αριθ. (IP που εκτίθεται στον εξυπηρετητή) | ⚠️ Φτωχό (λιμάνι 853 εύκολα μπλοκαρισμένο) |
| **DNS-Over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Μόνο αν υπάρχουν DNSSEC | ❌ αριθ. (IP που εκτίθεται στον εξυπηρετητή) | 🟡 Media (ανάμεικτα με 443 διαδικτυακή κυκλοφορία) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Tor | ✅ **Ριπτογραφία DNSSEC** | ✅ **100% Ανώνυμος (Κωδικός Αναχώρησης / IP)** | ✅ **Μέγιστο (κατακερματισμός WinDivert TCP)** |

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
