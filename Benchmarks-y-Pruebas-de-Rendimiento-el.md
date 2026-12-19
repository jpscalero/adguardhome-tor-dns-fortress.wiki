# ⚡ Αξιολόγηση και δοκιμές επιδόσεων

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** Ενωτική σουίτα με 32 δοκιμές χωρίς δίκτυο (`npm test`) και ζωντανή σουίτα με 28 ελέγχους (`test_fortress.ps1`)· `snort-notify.ps1` παραθέτει κάθε προσπάθεια Tor σε 8 s και εφαρμογή αντιγράφων ασφαλείας των 60 s. · [Γλώσσες](Idiomas-el) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Συχνά είναι λανθασμένο ότι η δρομολόγηση DNS μέσω του δικτύου Tor υποβαθμίζει την εμπειρία περιήγησης ιστού. Το χαρτί καθορίζει τις πραγματικές μετρήσεις απόδοσης, την κατανάλωση των πόρων υλικού και τις τεχνολογίες **Gaple και Ασύγχρονες**που μπορούν να πάρουν απαντήσεις στο**0 ms**.

---

## 📊 1. Σύγκριση έλλειψης ανάλυσης

Οι παρακάτω μετρήσεις καταγράφηκαν με μια τυπική σύνδεση οπτικών ινών (1 Gbps) στα Windows 11:

| Στάδιο ανάλυσης | Μέσος όρος μεταβλητότητας (RTT) | Επίπεδο απορρήτου | Επίδραση που έχει λάβει ο χρήστης |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Σπιάντο) | Γρήγορο αλλά υποκλέψει και λογοκρίθηκε. |
| **DNS Δημόσια Επιχείρηση (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | Νότια 🟡 (DoH) | Γρήγορα, αλλά η IP σου είναι καταχωρημένη στο Cloudflare. |
| **Φορταλέζα: Fairy cache (Πρώτη πρόσβαση μέσω Tor)**| 160 ms - 290 ms | 🟢**Μέγιστο** | Μια μικρή καθυστέρηση ~ 0,2s μόνο κατά την πρώτη σύνδεση. |
| **Φορταλέζα:**(στα Αγγλικά) |**0 ms - 2 ms**| 🟢**Μέγιστο**|**Άμεση.** γρηγορότερα από το DNS του IAPA. |

---

## 🧠 2. Το μυστικό των 0 ms: Μύδια (`cache_optimistic`)

Σε έναν συμβατικό εξυπηρετητή DNS:
1. Ο χρήστης πλοηγείται σε ένα domain με νικημένο TTL.
2. Ο διακομιστής DNS σταματά το αίτημα και μπαίνει στο διαδίκτυο για να ρωτήσει τον διακομιστή ανάντη.
3. Ο χρήστης περιμένει 200 ms μέχρι να επιστρέψει η απάντηση.

Στο **Fortaleza AdGuard Home + Tor**:
```mermaid
sequenceDiagram
    autonumber
    participant Browser as 🌐 Πρόγραμμα περιήγησης (Brave / Chrome / Firefox)
    participant RAM as ⚡ Μνήμη cache RAM (AdGuard Home)
    participant Tor as 🧅 Δίκτυο Tor (3 άλματα)
    participant Upstream as 🌍 Διακομιστής DoH

    Browser->>RAM: Ερώτημα 'wikipedia.org' (έληξε το TTL)
    RAM-->>Browser: 🚀 Επιστρέφει εγγραφή από τη μνήμη (0 ms)
    Note over Browser: Η ιστοσελίδα αρχίζει να φορτώνει αμέσως

    rect rgb(30, 45, 60)
    Note over RAM,Upstream: Διεργασία παρασκηνίου (ασύγχρονη)
    RAM->>Tor: Παράλληλο ερώτημα ανανέωσης
    Tor->>Upstream: Κρυπτογραφημένο αίτημα DoH
    Upstream-->>Tor: Νέο TTL και υπογραφή DNSSEC
    Tor-->>RAM: Ενημερώνει εγγραφή στη RAM
    end
```

**Αποτέλεσμα:**Ο χρήστης**δεν βιώνει ποτέ την καθυστέρηση του Tor**στους τομείς που κανονικά επισκέπτεστε. Η λανθάνουσα αίσθηση καθημερινά είναι**0 milliegonds**.

---

## 💻 3. Κατανάλωση πόρων συστήματος

Η αρχιτεκτονική έχει σχεδιαστεί για να έχει ανεπαίσθητη λειτουργία υποβάθρου με οποιοδήποτε οικιακό ή εργασιακό εξοπλισμό:

| Συστατικό | Χρήση μνήμης RAM | Χρήση CPU (Rest) | Χρήση CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Πυρήνας** | ~ 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| Γέφυρα **DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 υπηρεσία** | ~ 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| Οδηγός **GoodbyeDPI (WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI (`ai_dns_guard.js`)** | ~ 30 MB - 40 MB | 0.1% | 0.5% |
| **Κυκλοφορία καθισμάτων (`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Αναλυτής (`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Παρατηρητής (προαιρετικό)** | ~ 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA**|**~ 185 MB - 275 MB**|**< 0.3%**|**< 3.0%** |

> [!TIP]
> Η συνολική κατανάλωση μνήμης ολόκληρης της αμυντικής σουίτας ισούται περίπου με την κατανάλωση **μια ενιαία καρτέλα του προγράμματος περιήγησης**, καθιστώντας την Σουίτα απόλυτα εφικτή ακόμα και με μέτριο υλικό (4 GB ή 8 GB RAM).

---

## 🧪 4. Αυτόματο σενάριο αναφοράς

Μπορείτε να μετρήσετε την ακριβή απόδοση της εγκατάστασής σας εφαρμόζοντας το ακόλουθο σενάριο στο PowerShell:

```powershell
<#
.SYNOPSIS
    Benchmark de Latencia para AdGuard Home Fortaleza Local
#>

$testDomains = @(
    "github.com", "google.com", "wikipedia.org", "kernel.org",
    "microsoft.com", "amazon.com", "cloudflare.com", "reddit.com",
    "duckduckgo.com", "eff.org"
)

Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host "   ⚡ BENCHMARK DE LATENCIA DNS (FORTALEZA LOCAL)        " -ForegroundColor Cyan
Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host ""

$results = @()

foreach ($domain in $testDomains) {
    # 1. Primera consulta (Posible consulta a Upstream Tor o Caché)
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    $r1 = Resolve-DnsName -Name $domain -Server "127.0.0.1" -QuickTimeout -DnsOnly -ErrorAction SilentlyContinue
    $sw.Stop()
    $t1 = $sw.ElapsedMilliseconds

    # 2. Segunda consulta (Garantizado en RAM Caché)
    $sw.Restart()
    $r2 = Resolve-DnsName -Name $domain -Server "127.0.0.1" -QuickTimeout -DnsOnly -ErrorAction SilentlyContinue
    $sw.Stop()
    $t2 = $sw.ElapsedMilliseconds

    $results += [PSCustomObject]@{
        Dominio = $domain
        "Primer Acceso (ms)" = $t1
        "Caché RAM (ms)" = $t2
    }
}

$results | Format-Table -AutoSize

$avgCache = ($results | Measure-Object -Property "Caché RAM (ms)" -Average).Average
Write-Host "🚀 Latencia Media en Caché RAM: $avgCache ms" -ForegroundColor Green
```

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
