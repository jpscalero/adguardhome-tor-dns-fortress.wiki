# 🔍 Noll förtroendekontroll: Att kontrollera att ingenting är falskt

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **uppdaterad v2.2.10 (2026-12-18):** `npm test` (35 Unitary Test Without Network), BOM / AST av 47 `.ps1`, PSSA med 0 blockerande meddelanden, länk validator (0 bruten), i18N (21 / 21 familjer på 12 språk), konsekvent version 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK och `verify_snort.ps1` 28 OK / 0 fel. [språk](Idiomas-sv) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Hur man bevisar med externa, negativa och destruktiva tester att varje lager av fästningen skyddar faktiska paket och inte returnerar falska "OK".**

---

## 0. Automatiserade sviter + faktisk fallsimulering

Först kör orten sviter, passerar `-TestRecovery` för att stoppa `SnortIDS` med syfte och kontrollera att `watchdog.ps1` återupplivar honom:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Kontrollera sedan varje **-kap från utanför** efter dessa **8 faktiska**-test:

---

## 1. Negativa brandväggstest: Tvinga en DNS läcka (har att missa)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Det bekräftar att `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` och `AdGuard_Block_Outbound_DOH_IPs_TCP` skär av alla läckage utanför AdGuard.

---

## 2. Exklusiv hamnfastighet 53 och noll AdGuards direkta externa anslutningar

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Endast `AdGuardHome` bör lyssna på `:53` (`127.0.0.1` / `::1`) och **ingen** bör upprätthålla etablerade TCP-anslutningar till externa ipes på `53`, `443` och `853` hamnar.

---

## 3. Tor, faktisk `.onion` och frånvaro av IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` bör bekräfta `"IsTor":true` med en annan IP än din IAPA. `.onion`-domänen ska kartläggas till `10.192.x.x`; och **`https://dnsleaktest.com`** (*Extended* Test) eller **`https://ipleak.net`** din inhemska operatör bör aldrig visas.

---

## 4. Ingen RAM cache, faktisk DNSSEC validering och aktiv blockad

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Kontrollera `http://127.0.0.1:3000` (*Consultation Record*) att den slumpmässiga domänen har lösts live av `127.0.0.1:5336`.

---

## 5. Kontrollera att webbläsaren inte hoppar med sin egen DoH

* Öppna **`chrome://policy`**, **`edge://policy`** eller **`brave://policy`** -> `DnsOverHttpsMode = off`.
* I Firefox (`about:config`): `network.trr.mode` på `0` eller `5`.

---

## 6. Living Node processer, parallella förare (`Npcap` + `WinDivert`) och aktiv inloggning

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Reactual Snort IRS capture, `alert.ids` tillväxt och DPAPI varning via Tor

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

* Bekräftar en ökning av byte vid `alert.ids`, `DPAPI:`-kryptering vid `notify.env` och ankomsten av mobilmeddelande från Tor SOCKS5.

---

## 8. Ett destruktivt test av självåterhämtning och integritet

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* På mindre än **30-40 sekunder**, bör `watchdog.log` reflektera en automatisk återställning (`SNORT_RESTART`) utan mänsklig intervention (`Ctrl+C` att lämna `-Wait`). Se även [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
