# 🔍 Zero kontroli ufności: Aby sprawdzić, czy nic nie jest fałszywe

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** `npm test` (35 jednolitych testów bez sieci), BOM / AST z 47 `.ps1`, PSSA z 0 ogłoszeniami blokującymi, walidator łącza (0 złamanych), i18N (21 / 21 rodzin w 12 językach), spójna wersja 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK i `verify_snort.ps1` 28 błędów OK / 0. [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Jak udowodnić z zewnętrznych, negatywnych i destrukcyjnych testów, że każda warstwa Twierdzy chroni rzeczywiste pakiety i nie zwraca fałszywego "OK".**

---

## 0. Automatyczne apartamenty + rzeczywista symulacja upadku

Najpierw uruchomić apartamenty kurortu, mijając `-TestRecovery` zatrzymać `SnortIDS` celowo i sprawdzić, że `watchdog.ps1` resuscytuje go:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Następnie sprawdzić każdy **peleryna z zewnątrz** ich następstwa **8** badania:

---

## 1. Negatywny test zapory: wymuszenie wycieku DNS (trzeba przegapić)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Potwierdza, że `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` oraz `AdGuard_Block_Outbound_DOH_IPs_TCP` Odetnij przeciek poza AdGuard.

---

## 2. Nieruchomości portów wyłącznych 53 i zero bezpośrednich połączeń zewnętrznych AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Tylko `AdGuardHome` powinien słuchać `:53` (`127.0.0.1` / `::1`) i **bez** powinny utrzymywać ustanowione połączenia TCP z zewnętrznymi ipami w portach `53`, `443` i `853`.

---

## 3. Tor, faktyczne `.onion` i brak IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` powinien potwierdzić `"IsTor":true` z innym IP niż w przypadku IAPA. Domena `.onion` powinna być odwzorowana na `10.192.x.x`; oraz w **`https://dnsleaktest.com`** (*Extended* Test) lub **`https://ipleak.net`** Twój operator krajowy nigdy nie powinien się pojawić.

---

## 4. Brak pamięci podręcznej RAM, aktualna walidacja DNSSEC i aktywna blokada

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Sprawdź `http://127.0.0.1:3000` (*Consultation Record*), czy domena losowa została rozwiązana na żywo przez `127.0.0.1:5336`.

---

## 5. Sprawdź, czy przeglądarka nie skacze własnym DoH

* Otwórz **`chrome://policy`**, **`edge://policy`** lub **`brave://policy`** - > `DnsOverHttpsMode = off`.
* W Firefox (`about:config`): `network.trr.mode` w `0` lub `5`.

---

## 6. Procesy żyjącego węzła, sterowniki równoległe (`Npcap` + `WinDivert`) i aktywne logowanie

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Ponowne przechwycenie Snort IRS, wzrost `alert.ids` i alarm DPAPI przez Tor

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

* Potwierdza wzrost liczby bajtów na `alert.ids`, szyfrowanie `DPAPI:` na `notify.env` i przybycie zgłoszenia mobilnego przez Tor SOCKS5.

---

## 8. Destrukcyjny test samoodzysku i integralności

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* W mniej niż **30- 40 sekund**, `watchdog.log` powinien odzwierciedlać automatyczny reset (`SNORT_RESTART`) bez interwencji człowieka (`Ctrl+C` opuścić `-Wait`). Zob. także [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
