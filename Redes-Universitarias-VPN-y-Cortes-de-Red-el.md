# 🏫 Πανεπιστημιακά Δίκτυα, VPN και Σύνδεση Διαδικτύου Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** Failsafe DNS δεν πηγαίνει πλέον σε κατάσταση έκτακτης ανάγκης με ένα αργό κύκλωμα Tor: πραγματικό ανιχνευτή UDP με 6,5 s του χρονικού ορίου, αρκετούς γύρους (`ProbeAttempts` / `ProbeDelaySeconds`) και επιπλέον γύρος αν η υπηρεσία εκτελείται με Κάλτσες 9050 ανοιχτό. ρητή αποκατάσταση με `scripts\failsafe-dns.ps1 -Restore`. · [Γλώσσες](Idiomas-el) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **cape-by-cape τεχνική ανάλυση του γιατί το Διαδίκτυο μπορεί να κοπεί σε ένα πανεπιστήμιο, κέντρο εργασίας ή δημόσιο δίκτυο - τόσο χρησιμοποιώντας μόνο το DNS του Φρουρίου και συνδυάζοντας με ένα VPN - με όλα τα άλλα πιθανά σενάρια πτώσης και πώς να τα λύσει.** (στα Αγγλικά)

---

## 1. Χάρτης αποτυχημένων θεσμικών οργάνων και με VPN

```mermaid
flowchart TD
    Red["🏫 Πανεπιστημιακό δίκτυο / VPN"] --> Gate{"Captive portal ή αποκλεισμός Tor/53;"}
    Gate -->|"Captive portal / χωρίς προηγούμενο internet"| Fail1["⚠️ Το failsafe βλέπει ενεργό 127.0.0.1:53 TCP<br/>Δεν περνά σε EMERGENCY· το firewall αποκλείει :53 DHCP"]
    Gate -->|"Το firewall NGFW αποκλείει Tor ή UDP :53"| Fail2["⚠️ Tor 9050 ή Unbound 5335 αποκλεισμένο<br/>Η γέφυρα 5336 επιστρέφει SERVFAIL"]
    Gate -->|"VPN split-DNS ή ενεργό kill-switch"| Fail3["⚠️ failsafe/analyzer επιβάλλουν 127.0.0.1 στην κάρτα VPN<br/>Ο αποκλεισμός :53/NRPT σπάει το intranet ή το kill-switch"]
    Gate -->|"Φίλτρο HaGeZi + MTU GoodbyeDPI"| Fail4["⚠️ filter_52 αποκλείει διακομιστή VPN ή WinDivert κατακερματίζει πακέτα με χαμηλό MTU"]
```

---

## 2. Υπόθεση Α: Κόψτε χρησιμοποιώντας ΜΟΝΟ το DNS του Φρουρίου σε ένα Πανεπιστήμιο ή Κέντρο

Ακόμα και χωρίς να ενεργοποιήσετε ένα VPN, σύνδεση με το WiFi (*eduroan*, δίκτυο επισκεπτών) ή Ethernet από ένα κέντρο μπορεί να μειώσει τη σύνδεση για πέντε πραγματικούς λόγους αρχιτεκτονικής:

1. **πύλη δέσμευσης που συνδέεται με κλειστό βρόχο (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` ελέγχει εάν AdGuard απάντησε ανοίγοντας μια υποδοχή TCP σε `127.0.0.1:53` (`Test-AdGuard53`), χωρίς να συμβουλευτεί το Διαδίκτυο (για να αποφύγει μια κατάσταση έκτακτης ανάγκης, εάν μόνο μια αναβάθμιση αποτύχει).
   - Δεδομένου ότι το `AdGuardHome.exe` παραμένει τοπικά ενεργό, το **δεν εισάγει το `MODO EMERGENCIA`**: διατηρεί το `127.0.0.1` στον προσαρμογέα Wi-Fi και διατηρεί ενεργοποιημένο το `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`).
   - Ο δρομολογητής της πανεπιστημιούπολης απαιτεί τη χρήση του εσωτερικού DNS DHCP (`10.x.x.x` / `172.16.x.x`) για την επίλυση της αιχμάλωτης πύλης ταυτοποίησης και να μπλοκάρει την προηγούμενη εξωτερική κυκλοφορία. Αποτέλεσμα: Το Tor (`9050`) δεν συμπληρώνει το *bootstrap* -> Το `doh-tor-bridge.js` (`5336`) επιστρέφει το `SERVFAIL` - > Τα Windows επίσης δεν λύνουν την πύλη από το UDP `:53` Επειδή το τείχος προστασίας τον εμποδίζει.
2. **Πανεπιστημιακά τείχη προστασίας που μπλοκάρουν Tor άμεσα ή DoH δημόσιους κόμβους**:
   - Πολλές πανεπιστημιουπόλεις χρησιμοποιούν NGFW / IPS firewalls που μπλοκάρουν θύρες Tor (`9001`, `9030`), TLS Tor εκτυπώσεις και το κοινό γνωστό DoH IPS.
   - Η `127.0.0.1:53` ακούει σε τοπικό επίπεδο αλλά οι μη καλυμμένες διαβουλεύσεις λήγουν (`upstream_timeout: 5s` στο `AdGuardHome.yaml` jumpt πριν την `12s` στη γέφυρα `doh-tor-bridge.js`). διάλυμα: ενεργοποίηση γεφυρών (`snowflake` ή `obfs4`) και του προφίλ `censorship`.
3. **Επιθεώρηση TLS (θεσμικός πληρεξούσιος MITM) ή WPAD / PAC**:
   - `doh-tor-bridge.js` ισχύει αυστηρά απομακρυσμένη βεβαίωση TLS έναντι `dns.quad9.net` και `cloudflare-dns.com` χρησιμοποιώντας σταθερή ipes σε SOCKS5. Ένας εταιρικός πληρεξούσιος HTTPS με δικό του πιστοποιητικό σπάει την επικύρωση αν Tor δεν πάρει γύρω με μια γέφυρα.
   - Επιπλέον, η `scripts/harden-network-protocols.ps1` θέτει `AutoDetect = 0` και `DisableWpad = 1`, ακυρώνοντας την αυτόματη ανίχνευση WPAD / PAC αν το δίκτυο του κέντρου απαιτεί να μπουν στο Διαδίκτυο.
4. **Χρησιμοποιώντας `privacy` (Unbound αναδρομικό `:5335`)** προφίλ:
   - Unbound φαίνεται σαφές από `53/UDP` να ρίζα και έγκυρη servers Σχεδόν όλα τα πανεπιστημιακά δίκτυα μπλοκάρουν κάθε έξοδο `:53` UDP που δεν πηγαίνει στο τοπικό DNS (`SERVFAIL` στιγμιαία).
5. **`GoodbyeDPI` (`WinDivert64.sys`) παρεμβολή στην NAC 802.1X ή στην αυστηρή** ΔΣΜ:
   - NEC 802.1X ελέγχους ή κουτιά *middlebox* Απορρίφθηκε κατακερματισμός TCP `ClientHello` αφήσει HTTPS ιστοσελίδες κλεισμένες με `ERR_CONNECTION_TIMED_OUT` ή `ERR_CONNECTION_RESET` Αν και DNS λύνει.

---

## 3. Υπόθεση Β: Δικαστήριο χρησιμοποιώντας VPN + το DNS του Φρουρίου στο Πανεπιστήμιο ή την Εταιρεία

Όταν ενεργοποιεί a **VPN** (Πανεπιστήμιο *Cisco οποιοδήποτε πλαίσιο*, *Παγκόσμια προστασία*, *Φόρτι Πελάτης*, *OpenVPN*, *Καλώδιο Guard* και ή εμπορική όπως *Μαλβάδα*, *ΠρόνονVPN*, *Κλίμακα ουράς*) ανωτέρω **Το φρούριο**Αλληλεπίδραση**7 ταυτόχρονες περιπτώσεις** Αυτό έκοψε τόσο το ενδοδίκτυο όσο και το διαδίκτυο:

1. **VPN εικονική πειρατεία προσαρμογέα από `failsafe-dns.ps1` και `fortress-analyzer.ps1`**:
   - Και οι δύο `Get-TargetAdapters` (`failsafe-dns.ps1`) ως `Get-FortressAdapters` (`fortress-analyzer.ps1`) επιλέξτε **όλους τους προσαρμογείς** (`Get-NetAdapter -IncludeHidden`) με ένα IP που δεν περιέχει `*Loopback*`, σύλληψη VPN εικονικές κάρτες (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Κάθε `1–2 minutos` αντικαθιστά το DNS από την κάρτα VPN στο `127.0.0.1` (και `::1`) και επανενεργοποιεί το `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria και NRPT πίνακα από τα Windows**:
   - Τα κεντρικά VPNs ορίζουν εσωτερικά πρότυπα DNS (`10.x.x.x` / `172.16.x.x`) και **NRPT** (`Get-DnsClientNrptPolicy`) για εσωτερικούς τομείς (`*.uni.local`, εικονική πανεπιστημιούπολη, βιβλιοθήκες).
   - Με την επιβολή `127.0.0.1`, AdGuard στέλνει τα προσωπικά του ονόματα από Tor στην Quad9 / Cloudflare (`NXDOMAIN`). Εάν τα Windows προσπαθήσουν να χρησιμοποιήσουν τον πίνακα NRPT στο VPN DNS από `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) αθόρυβα απορρίψτε τον. Πολλοί πελάτες VPN ανιχνεύουν αυτή την ασυνέπεια και **ανατρέπουν τη σύνδεση VPN ή μπλοκάρουν όλη την κίνηση**.
3. **Colision με *Kill-Switch* / anti-WFP διαρροή από VPN Full-Tunnel**:
   - Το εμπορικό VPN μπλοκάρει τις τοπικές διαβουλεύσεις με το `127.0.0.1:53` έξω από τη σήραγγα ενώ το Φρούριο μπλοκάρει `:53`, `853` και Ips DoH από τη σήραγγα VPN (`AdGuard_Block_Outbound_*`). Και τα δύο τείχη προστασίας μπλοκάρουν το ένα το άλλο: **μηδενική έξοδος DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Κλειστός εξυπηρετητής VPN από τη λίστα `HaGeZi filter_52`**:
   - `config/AdGuardHome.template.yaml` περιλαμβάνει ενεργοποιημένη **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, η οποία μπορεί να επιστρέψει `0.0.0.0` / `NXDOMAIN` στον τομέα του πανεπιστημίου ή του εμπορικού διαδρόμου VPN πριν από τη δημιουργία της σήραγγας.
5. **Tor- over-VPN και `5s` vs. Επαναφορά κυκλώματος `12s`**:
   - Σύνδεση των αλλαγών VPN Προεπιλεγμένη πόρτα σύνδεσης των Windows Τα κυκλώματα `tor.exe` (`9050`) είναι ορφανά και πρέπει να ξαναχτιστούν σε 3 άλματα *εντός* από τη σήραγγα (10-30 s). Με υψηλή λανθάνουσα ισχύ, `upstream_timeout: 5s` στο AdGuard κόβει τα αιτήματα πριν `12s` από `doh-tor-bridge.js` γέφυρα.
6. **Διπλός κατακερματισμός από `GoodbyeDPI` + MTU μειώνεται από VPN**:
   - Τα WireGuard (`MTU ~1420`) και OpenVPN/IPsec (`MTU 1280–1380`) συγκρούονται με τα κατακερματισμένα/τροποποιημένα πακέτα του `WinDivert`, μπλοκάροντας τη *χειραψία* TLS.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` σύγκρουση με Tor**:
   - Στο `config/torrc.template`, το `.onion` χαρτογραφείται στο `10.192.0.0/10`. Εάν το πανεπιστημιακό δίκτυο ή η πισίνα VPN εκχωρήσουν διευθύνσεις σε `10.192.0.0` - `10.255.255.255`, τοπικές και Tor διαδρομές αλληλεπικαλύπτονται.

---

## 4. Διάγνωση και τρόποι διακανονισμού

### Ταχεία ιατρική διοίκηση (PowerShell Διαχειριστής)

```powershell
# Ver DNS en cada adaptador (incluidas tarjetas virtuales VPN y ocultas)
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 |
  Where-Object { $_.ServerAddresses } |
  Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# Ver reglas NRPT y rutas por defecto
Get-DnsClientNrptPolicy -ErrorAction SilentlyContinue
Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
  Select-Object InterfaceAlias, NextHop, RouteMetric

# Logs clave y aislamiento Tor vs DNS vs HTTPS
Get-Content C:\AdGuardHome\failsafe.log -Tail 20
Get-Content C:\AdGuardHome\analyzer.log -Tail 20
Get-Content C:\AdGuardHome\doh-bridge.log -Tail 20
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
curl.exe --socks5-hostname 127.0.0.1:9050 -I --max-time 12 https://check.torproject.org/
```

### Επιλογή Α - Ζώντας με AdGuard + Tor (Split-DNS ή Tor φιλτράρισμα πανεπιστημιούπολη)

1. Προσθήκη εξαίρεσης προτεραιότητας στο AdGuard (*Filters - >* προσαρμοσμένοι κανόνες) για τον τομέα VPN σας έναντι `filter_52`: `@@||vpn.tu-universidad.edu^$important` (στα Αγγλικά).
2. Εναλλαγή στο προφίλ **`censorship`** (`upstream_timeout: 10s`) και ενεργοποίηση των γεφυρών `snowflake` εάν η πανεπιστημιούπολη φιλτράρει Tor άμεσα:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Εάν TLS ιστοσελίδες λείπει MTU / NEC μετά την επίλυση DNS, παύση προσωρινά `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Εάν το ενδοδίκτυο / VPN χρησιμοποιεί το `10.192.0.0/10`, αλλάξτε το `VirtualAddrNetworkIPv4` στο `torrc` ένα `172.16.0.0/12` και επαναφέρετε το `tor`.

### Επιλογή Β - Καθαρό χρονικό εύρος (πύλες δέσμευσης, απαιτείται WPAD ή VPN Full-Tunnel με Kill-Switch)

> [!IMPORTANT]
> Για να εκτελέσετε μόνο `failsafe-dns.ps1 -Restore` δεν είναι αρκετό, επειδή `Analyzer` (1 λεπτό), `Failsafe` (2 λεπτά), `Watchdog` (5 λεπτά) και `Guard` (10 λεπτά) θα αποκαταστήσει `127.0.0.1` και κανόνες τείχους προστασίας αυτόματα.

```powershell
# 1. PAUSAR tareas supervisoras y restaurar DNS DHCP + apagar reglas anti-fuga
$fortressTasks = @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)
foreach ($t in $fortressTasks) {
  Stop-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
  Disable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
}
Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
  Where-Object { $_.CommandLine -like '*watchdog.ps1*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Restore
# Solo si el centro obliga WPAD/PAC: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -Undo
```

```powershell
# 2. REACTIVAR toda la fortaleza tras iniciar sesion en el portal o desconectar la VPN
foreach ($t in @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)) {
  Enable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
  Start-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
}
# Si hiciste -Undo antes: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -TargetDir C:\AdGuardHome
powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Trace
powershell -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

## 5. Πρόσθετος κατάλογος σύνδεσης Internet Cortes

| Αιτία | Συμπτώματα | Τεχνική αιτία / διάλυμα |
|---|---|---|
| **αιχμάλωτη πύλη (ξενοδοχείο / αεροδρόμιο / τρένο)**| "Συνδέεται χωρίς Διαδίκτυο" δεν ανοίγει διαδικτυακή πύλη. | `failsafe-dns.ps1` βλέπει `:53` TCP ζωντανός και μπλοκ DHCP του `:53` UDP. Χρησιμοποιεί προσωρινά το**Option B** και επανενεργοποιεί με ταυτοποίηση. |
| **Γρήγορη ρολόι συστήματος (NTP / CMOS / διπλή-boot)** | Σχεδόν κάθε τομέας δίνει `SERVFAIL` και Tor χάνει μπότες παγίδα. | Το Tor απορρίπτει τη συναίνεση μετά την ώρα και DNSSEC (`enable_dnssec: true`) ακυρώνει `RRSIG`. Synonyza ώρα (`w32tm /resync /force`) και επαναφορά `tor` + `AdGuardHome`. |
| **Προφίλ `privacy` μπλοκαρισμένο στο UDP `:53` εξερχόμενη** | Κόβει τα πάντα μετά το πέρασμα στο `-Profile privacy` Είναι πίσω στο `tor`. | Unbound `5335` θα πρέπει να είναι σαφής για `53/UDP` Πολλά δίκτυα τον μπλοκάρουν. Πήγαινε πίσω στο `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Δίκτυο IPv6- μόνο ή RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Σύνδεση μόνο IPv6 ή DNS IPv6 από τον χειριστή χωρίς έξοδο IPv4. | Ελέγξτε `Get-DnsClientServerAddress`, `ClientUseIPv6` σε `torrc` και `aaaa_disabled` σε `AdGuardHome.yaml`, ή χρησιμοποιήστε την επιλογή B. |
| **Κλιμάκωση / αλλαγή WiFi <-> USB Dock (`Ethernet 2`)** | Χρονικά όρια 30-90 s μετά την αφύπνιση ή αλλαγή προσαρμογέα. | `watchdog.ps1` συγχρονίζει `bind_hosts` μόνο για `Wi-Fi` / `Ethernet` και HTTP / 2 / SOCKS5 υποδοχές είναι κρεμασμένα. Επανεκκίνηση `tor`, `AdGuardHome_Fortress_DoHBridge` και εκτελέστε `Clear-DnsClientCache`. |
| **Γέφυρα DoH / Tor `5336` σταμάτησε ή κορεσμένα** | `:53` ακούστε αλλά οι νέοι τομείς δίνουν `SERVFAIL`. | Δοκιμή `Test-NetConnection 127.0.0.1 -Port 5336` και `doh-bridge.log` τρέχει `fortress-analyzer.ps1 -Once` ή επαναφορά `AdGuardHome_Fortress_DoHBridge`. |
| **2 λεπτά παράθυρο μετά από χειροκίνητη πτώση του `AdGuardHome`** | Απότομο κόψιμο καθώς το AdGuard σταματά χειροκίνητα. | Ενεργοί κανόνες `AdGuard_Block_Outbound_DNS_*` μέχρι `failsafe-dns.ps1` τρέχει. Εκκίνηση `AdGuardHome` ή εκτέλεση `failsafe-dns.ps1 -Trace`. |
| **Ασυμβατότητα `GoodbyeDPI` με EDR / Anticheat / DPI** | Το DNS επιλύει (`127.0.0.1`) αλλά το HTTPS δίνει `ERR_CONNECTION_RESET`. | Απλά σταματήστε `Stop-Service GoodbyeDPI -Force` σήραγγα DNS για Tor παραμένει προστατευμένη. |
| **Ψευδής επιλεκτικός αποκλεισμός (`ERR_ADDRESS_INVALID` / `HaGeZi` / AI)** | Συγκεκριμένοι ιστότοποι ή CDN αποτυγχάνουν και μοιάζουν με διακοπή δικτύου. | Ελέγξτε το *Αρχείο καταγραφής ερωτημάτων* στο `http://127.0.0.1:3000` (`blocked_services` ή καραντίνα `ai_dns_guard.js`), άρετε τον αποκλεισμό και εκτελέστε `Clear-DnsClientCache`. |
| **Φρουρά εισόδου Tor πτώση ή στραγγαλισμός του** | `tor` `Running` στο `9050` αλλά `check.torproject.org` αποτυγχάνει. | Ενεργοποιεί γέφυρες με `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Επίσης ελέγξτε τις πλήρεις λεπτομέρειες στο [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
