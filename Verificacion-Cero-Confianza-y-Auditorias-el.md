# 🔍 Μηδέν έλεγχος εμπιστοσύνης: Για να ελέγξετε ότι τίποτα δεν είναι λάθος

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** `npm test` (35 Unitary Test Without Network), BOM / AST του 47 `.ps1`, PSSA με 0 ανακοινώσεις μπλοκαρίσματος, επικυρωτής σύνδεσης (0 σπασμένα), i18N (21 / 21 οικογένειες σε 12 γλώσσες), συνεπή έκδοση 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK και `verify_snort.ps1` 28 OK / 0 λάθη. [Γλώσσες](Idiomas-el) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Πώς να αποδείξετε με εξωτερικές, αρνητικές και καταστροφικές δοκιμές ότι κάθε στρώμα του Φρουρίου προστατεύει τα πραγματικά πακέτα και δεν επιστρέφει ψευδώς "OK."**

---

## 0. Αυτοματοποιημένες σουίτες + πραγματική προσομοίωση πτώσης

Πρώτα τρέξτε τις σουίτες θέρετρο, περνώντας `-TestRecovery` για να σταματήσει `SnortIDS` από το σκοπό και ελέγξτε ότι `watchdog.ps1` τον επαναφέρει:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Στη συνέχεια, ελέγξτε κάθε κάπα **από έξω** μετά από αυτές τις δοκιμές **8 πραγματικές**:

---

## 1. Δοκιμή αρνητικού τείχους προστασίας: αναγκάζοντας μια διαρροή DNS (πρέπει να χάσετε)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Επιβεβαιώνει ότι οι `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` και `AdGuard_Block_Outbound_DOH_IPs_TCP` έκοψαν κάθε διαρροή έξω από το AdGuard.

---

## 2. Αποκλειστική ιδιοκτησία θύρας 53 και μηδέν Άμεσες εξωτερικές συνδέσεις του AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Μόνο η `AdGuardHome` πρέπει να ακούει `:53` (`127.0.0.1` / `::1`) και η **καμία** δεν πρέπει να διατηρεί καθιερωμένες συνδέσεις TCP σε εξωτερικούς ίππους στις θύρες `53`, `443` και `853`.

---

## 3. Tor, πραγματική `.onion` και απουσία του IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` θα πρέπει να επιβεβαιώσει `"IsTor":true` με ένα IP εκτός από αυτό του IAPA σας. Ο τομέας `.onion` θα πρέπει να χαρτογραφηθεί στο `10.192.x.x`. και στο **`https://dnsleaktest.com`** (*Extended* Test) ή **`https://ipleak.net`** ο εγχώριος χειριστής σας δεν θα πρέπει ποτέ να εμφανιστεί.

---

## 4. Καμία μνήμη μνήμης RAM, πραγματική επικύρωση DNSSEC και ενεργός αποκλεισμός

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Ελέγξτε `http://127.0.0.1:3000` (*Διαβούλευση Εγγραφή*) ότι ο τυχαίος τομέας έχει λυθεί ζωντανά από `127.0.0.1:5336`.

---

## 5. Ελέγξτε ότι ο περιηγητής δεν πηδάει με το δικό του DoH

* Ανοίξτε **`chrome://policy`**, **`edge://policy`** ή **`brave://policy`** -> `DnsOverHttpsMode = off`.
* Στο Firefox (`about:config`): `network.trr.mode` στο `0` ή `5`.

---

## 6. Διαδικασίες ζωντανού κόμβου, παράλληλοι οδηγοί (`Npcap` + `WinDivert`) και ενεργός σύνδεση

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Αντιδραστική σύλληψη Snort IRS, ανάπτυξη `alert.ids` και συναγερμός DPAPI μέσω Tor

```powershell
$log = 'C:\Snort\log\alert.ids'
$antes = (Get-Item $log).Length
$gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' | Sort-Object RouteMetric | Select-Object -First 1).NextHop
ping.exe -n 2 $gw | Out-Null
Start-Sleep -Seconds 2
Write-Host "alert.ids: $antes -> $((Get-Item $log).Length) bytes"
Get-Content $log -Tail 5
Get-Content C:\Snort\etc\notify.env
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

* Επιβεβαιώνει την αύξηση των bytes σε `alert.ids`, `DPAPI:` κρυπτογράφηση σε `notify.env` και την άφιξη της ειδοποίησης κινητής τηλεφωνίας από Tor SOCKS5.

---

## 8. Μια καταστροφική δοκιμή αυτοανόρθωσης και ακεραιότητας

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* Σε λιγότερο από **30-40 δευτερόλεπτα**, `watchdog.log` θα πρέπει να αντικατοπτρίζει μια αυτόματη επαναφορά (`SNORT_RESTART`) χωρίς ανθρώπινη παρέμβαση (`Ctrl+C` για να αφήσει `-Wait`). Βλέπε επίσης [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
