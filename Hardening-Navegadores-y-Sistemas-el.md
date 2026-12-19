# 🌐 Προηγμένη σκλήρυνση πλοήγησης και λειτουργικό σύστημα

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Ενημερώθηκε v2.2.10 (2026-12-18):** Το δίκτυο του ξενιστή Hardening επαληθεύεται: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD και `NetbiosOptions=2` σε ενεργούς προσαρμογείς· σήματα Snort `1000060` – `1000062` / `1000070` προέρχονται από συνθετικό `verify_snort.ps1` και mDNS από άλλο εξοπλισμό LAN, εμφανίζονται ακλόνητα και έχουν φίλτρο `threshold.conf` (300 s / 120 s). · [Γλώσσες](Idiomas-el) · [Τροποποίηση log](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


Για μια αρχιτεκτονική DNS όπως το **AdGuard Home + Tor** για την επίτευξη του μέγιστου δυναμικού προστασίας της ιδιωτικής ζωής και ασφάλειας, οι ντόπιοι πελάτες (το λειτουργικό σύστημα και οι περιηγητές ιστού) πρέπει να ρυθμιστούν κατάλληλα για να αποφύγουν δευτερεύοντα κανάλια διαφυγής (*side-channel διαρροές*).

---

## 1. Απομάκρυνση ανεμιστήρων στα Windows σε επίπεδο συστήματος

Από προεπιλογή, τα Windows ενσωματώνουν πρωτόκολλα ανάλυσης ονομάτων που έχουν σχεδιαστεί για τοπικά δίκτυα γραφείων τη δεκαετία του 1990. Αυτά τα πρωτόκολλα μπορούν να φιλτράρουν αιτήματα έξω από την τοπική σήραγγα DNS:

### Α. LLMNR Απενεργοποίηση (Link-Local Multiast Name Resolution)
LLMNR είναι ένα κρίσιμο διάνυσμα της δηλητηρίασης σε τοπικά δίκτυα (*τύπου επιθέσεις Responder* / NetNTLM hash σύλληψη).
Άνοιγμα PowerShell ως Διαχειριστής και εκτέλεση:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### Β. Απενεργοποίηση NetBIOS στο TCP / IP
Το NetBIOS μεταδίδει περιοδικές (*μεταδόσεις*) μεταδόσεις που αναφέρουν το όνομα του εξοπλισμού και των εσωτερικών τομέων.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Οριστική εξουδετέρωση του WPAD (Web Proxy Auto- Discovery)
WPAD ψάχνει ενεργά για `wpad.<tudominio>` host για να κατεβάσετε proxy πεύκα. Εάν ένας επιτιθέμενος ή ο IPS σας εγχύσει ένα μητρώο WPAD, μπορείτε να ανακατευθύνετε ολόκληρη την κυκλοφορία του ιστού σας.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### Δ. Purgado de Caché del Resolvador Stub de Windows
Για να διασφαλιστεί ότι τα Windows δεν επαναχρησιμοποιούν παλιές απαντήσεις δρομολογητή ή ISP:
```powershell
Clear-DnsClientCache
```

---

## 2. Σκληρυντικό για πλοήγηση Chromium (Brave, Google Chrome, Microsoft Edge)

Τα προγράμματα περιήγησης με βάση το χρώμιο έχουν έναν προηγμένο ασύγχρονο σωρό δικτύου (`BuiltInDnsClient`) για να συντονίζονται με το τοπικό φρούριο.

### Α. Ασφαλής DNS Βέλτιστη ρύθμιση στον περιηγητή
* Πήγαινε στο: Διαμόρφωση  (`brave://settings/security` ή `chrome://settings/security`).
* Στην ενότητα **Χρησιμοποιήστε DNS ασφαλή**:
  * **Προτεινόμενη επιλογή:**Επιλέξτε**"με τον τρέχοντα πάροχο υπηρεσιών σας"**.
*Γιατί;* Αυτό αναθέτει το ψήφισμα στο λειτουργικό σύστημα (`127.0.0.1:53`), με τη χρήση AdGuard Home, την αισιόδοξη μνήμη RAM (0 ms), τη σήραγγα Tor και το AI Sentinel.
  * **EVITAR: Το** ρυθμίζει χειροκίνητα το `https://127.0.0.1/dns-query` στο πρόγραμμα περιήγησης εκτός εάν έχει εκδοθεί και εισαχθεί τοπικό πιστοποιητικό SSL με επέκταση SAN ειδικά για το `127.0.0.1` IP. Διπλώστε DoH σε ένα αριθμητικό IP χωρίς SAN επιβεβαιωμένη αιτία αποκλεισμού `DNS_PROBE_POSSIBLE`.

### Β. Κρυπτογράφηση πελάτη Γεια σας (ECH)
Το ECH κρυπτογραφεί το όνομα τομέα (SNI) κατά την αρχική *χειραψία* TLS 1.3, εμποδίζοντας τους μεσάζοντες στο φυσικό δίκτυο να μάθουν σε ποιον διακομιστή συνδέεστε.
* Για να ελέγξετε αν ο περιηγητής σας έχει ενεργό ECH: πλοηγηθείτε στο `https://crypto.cloudflare.com/cdn-cgi/trace` και αποκτήστε τη γραμμή `sni=encrypted`.
* Στο φρούριο, AdGuard Home επιλύει και παραδίδει DNS **Type 65 (HTTPS / SVCB)** που απαιτείται για τις διαπραγματεύσεις ECH χωρίς να παρεμβαίνει στην κρυπτογράφηση.

### C WebRTC Mitigation Fugas (IP Διαρροή)
WebRTC μπορεί να προσπαθήσει να παρακάμψει πληρεξούσια και σήραγγες στέλνοντας STON / TURN πακέτα σε UDP.
Στη Γενναία:
* Πήγαινε στο: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Επιλογή: **"Για να απενεργοποιήσετε UDP χωρίς πληρεξούσιο"** (*Αδυναμία μη-προσέγγισης UDP*).

---

## 3. Σκληρυντικό για Mozilla Firefox

Ο Firefox χρησιμοποιεί ένα ανεξάρτητο σωρό δικτύου (Necko) με προηγμένες επιλογές ασφαλείας διαθέσιμες στο `about:config`:

| Παράμετρος στο `about:config` | Συνιστώμενη τιμή | Αντικείμενο |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (απενεργοποιημένο) ή `5` (προκαθορισμένο) | Χρησιμοποιεί το τοπικό σύστημα disliver (`127.0.0.1:53`) που διοχετεύεται από AdGuard Home + Tor αντί να αναθέσει στο CloudFlare / NextDNS από Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Ενεργοποίηση κρυπτογράφησης SNI με χρήση κρυπτογραφημένου πελάτη Γεια σας στο TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Επιτρέπει τη χρήση αρχείων καταγραφής DNS HTTPS για την επιτάχυνση HTTP / 3 και ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Μπλοκάρει τη λίστα των τοπικών διεπαφών δικτύου μέσω WebRTC. |
| `network.prefetch-next` | `false` | Ξεκούραση των προγνωστικών προγεμισμένων δεσμών. |
| `network.dns.disablePrefetch` | `true` | Αποτροπή του Firefox από την επίλυση ονομάτων τομέα πριν από τους χρήστες κλικ. |

---

## 4. σκλήρυνση Αυτοματισμού και παθητικού ελέγχου (Snort IDS)

Ο εγκαταστάτης του οχυρού αυτοματοποιεί όλα αυτά τα μέτρα χωρίς να εφαρμόζει χειροκίνητες αλλαγές ένα προς ένα:

* `scripts\harden-network-protocols.ps1`: απενεργοποιεί **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) και **SMBv1** σε όλες τις ενεργές διεπαφές.
* `scripts\harden-browser-doh.ps1`: μπλοκάρει το ενσωματωμένο DoH των **Chrome**, **Edge** και **Brave** μέσω πολιτικών Μητρώου για να αποτραπεί η παράκαμψη του AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: κανονικοποιεί το *fingerprinting*, την τηλεμετρία και τις πολιτικές απομόνωσης στους περιηγητές.
* **παθητικός έλεγχος δικτύου με Snort 2.9.x ids (`config/local.rules`):** Ακόμα κι αν ο οικοδεσπότης έχει LLMNR / NBT-NS / WPAD απενεργοποιημένο, άλλες συσκευές LAN μπορεί να εκδώσει `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) ή `wpad` δημοσκοπήσεις. `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) να επιβεβαιώσει σε πραγματικό χρόνο ότι δεν υπάρχουν διαρροές ή ενεργές μελανιές στο τοπικό δίκτυο.

Εάν προτιμάτε να εφαρμόσετε εκ νέου μόνο τη σύσφιξη των πρωτοκόλλων των Windows από PowerShell ως Διαχειριστής:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
