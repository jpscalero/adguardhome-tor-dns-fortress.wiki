# 🔍 Null-Vertrauensprüfung: Um zu überprüfen, dass nichts falsch ist

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** `npm test` (35 Unitary Test Without Network), Stückliste / AST des 47 `.ps1`, PSSA mit 0 Sperrhinweisen, Link Validator (0 gebrochen), i18N (21 / 21 Familien in 12 Sprachen), konsistente Version 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK und `verify_snort.ps1` 28 OK / 0 Fehler. [Sprachen](Idiomas-de) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Wie man mit externen, negativen und destruktiven Tests beweist, dass jede Schicht der Festung die tatsächlichen Pakete schützt und kein falsches "OK" zurückgibt.**

---

## 0. Automatisierte Suiten + tatsächliche Fallsimulation

Führen Sie zuerst die Resort-Suiten durch, passieren Sie `-TestRecovery`, um `SnortIDS` absichtlich zu stoppen und überprüfen Sie, ob `watchdog.ps1` ihn wiederbelebt:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Überprüfen Sie dann jeden **-Umhang von außerhalb von** nach diesen **8 tatsächlichen**-Tests:

---

## 1. Negativer Firewall-Test: Erzwingen eines DNS-Lecks (muss fehlen)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Sie bestätigt, dass `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` und `AdGuard_Block_Outbound_DOH_IPs_TCP` jegliche Leckagen außerhalb von AdGuard abgeschnitten haben.

---

## 2. Exklusives Hafengelände 53 und keine direkten externen Verbindungen von AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Nur `AdGuardHome` sollte `:53` (`127.0.0.1` / `::1`) hören und **kein** sollte etablierte TCP-Verbindungen zu externen IPes an `53`, `443` und `853` Ports beibehalten.

---

## 3. Tor, tatsächliches `.onion` und Abwesenheit von IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` sollte `"IsTor":true` mit einer anderen IP als der Ihres IAPA bestätigen. Die `.onion`-Domäne sollte auf `10.192.x.x` abgebildet werden; und bei **`https://dnsleaktest.com`** (*Extended* Test) oder **`https://ipleak.net`** sollte Ihr inländischer Betreiber niemals erscheinen.

---

## 4. Kein RAM-Cache, tatsächliche DNSSEC-Validierung und aktive Blockade

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Überprüfen Sie `http://127.0.0.1:3000` (*Consultation Record*), dass die zufällige Domäne live von `127.0.0.1:5336` gelöst wurde.

---

## 5. Überprüfen Sie, ob der Browser nicht mit seinem eigenen DoH springt

* Öffnen Sie **`chrome://policy`**, **`edge://policy`** oder **`brave://policy`** -> `DnsOverHttpsMode = off`.
* In Firefox (`about:config`): `network.trr.mode` bei `0` oder `5`.

---

## 6. Living Node Prozesse, Paralleltreiber (`Npcap` + `WinDivert`) und aktives Login

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Reactual Snort IRS Capture, `alert.ids` Wachstum und DPAPI Alarm über Tor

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

* Bestätigt einen Anstieg der Bytes bei `alert.ids`, `DPAPI:`-Verschlüsselung bei `notify.env` und Ankunft der mobilen Benachrichtigung durch Tor SOCKS5.

---

## 8. Ein destruktiver Test der Selbsterholung und Integrität

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* In weniger als **30-40 Sekunden** sollte `watchdog.log` einen automatischen Reset (`SNORT_RESTART`) ohne menschliches Eingreifen widerspiegeln (`Ctrl+C`, um `-Wait` zu verlassen). Siehe auch [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
