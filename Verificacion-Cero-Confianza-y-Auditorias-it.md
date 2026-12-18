# 🔍 Controllo della fiducia zero: Per controllare che nulla sia falso

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Aggiornato v2.2.10 (2026-12-18):** `npm test` (35 Unitary Test Without Network), BOM / AST dei 47 `.ps1`, PSSA con 0 avvisi di blocco, validatore link (0 rotti), i18N (21 / 21 famiglie in 12 lingue), versione coerente 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK e `verify_snort.ps1` 28. [Lingue](Idiomas-it) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Come dimostrare con prove esterne, negative e distruttive che ogni strato della Fortezza protegge i pacchetti effettivi e non restituisce falsi "OK".**

---

## 0. Suite automatizzate + simulazione di caduta effettiva

Prima eseguire le suite resort, passando `-TestRecovery` per fermare `SnortIDS` di proposito e controllare che `watchdog.ps1` lo resuscits:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Quindi controllare ogni mantello **dall'esterno** seguendo questi test **8** effettivo:

---

## 1. Test negativo del firewall: forzare una perdita DNS (da perdere)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Si conferma che `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` e `AdGuard_Block_Outbound_DOH_IPs_TCP` hanno tagliato qualsiasi perdita fuori AdGuard.

---

## 2. Esclusiva proprietà port 53 e zero collegamenti esterni diretti AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Solo `AdGuardHome` dovrebbe ascoltare `:53` (`127.0.0.1` / `::1`) e **no** dovrebbe mantenere le connessioni TCP stabilite agli ipes esterni alle porte `53`, `443` e `853`.

---

## 3. Tor, `.onion` effettivo e assenza di IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` dovrebbe confermare `"IsTor":true` con un IP diverso da quello del tuo IAPA. Il dominio `.onion` dovrebbe essere mappato su `10.192.x.x`; e a **`https://dnsleaktest.com`** (*Extended* Test) o **`https://ipleak.net`** il vostro operatore domestico non dovrebbe mai apparire.

---

## 4. Nessuna cache RAM, validazione effettiva DNSSEC e blocco attivo

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Controlla `http://127.0.0.1:3000` (*Consultation Record*) che il dominio casuale è stato risolto dal vivo da `127.0.0.1:5336`.

---

## 5. Controlla che il browser non salti con il proprio DoH

* Aprire **`chrome://policy`**, **`edge://policy`** o **`brave://policy`** -> `DnsOverHttpsMode = off`.
* In Firefox (`about:config`): `network.trr.mode` a `0` o `5`.

---

## 6. Processi Living Node, driver paralleli (`Npcap` + `WinDivert`) e login attivo

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Reactual Snort IRS cattura, crescita `alert.ids` e allarme DPAPI via Tor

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

* Conferma un aumento di byte a `alert.ids`, crittografia `DPAPI:` a `notify.env` e l'arrivo della notifica mobile da Tor SOCKS5.

---

## 8. Un test distruttivo di auto-recupero e integrità

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* In meno di **30-40 secondi**, `watchdog.log` dovrebbe riflettere un reset automatico (`SNORT_RESTART`) senza intervento umano (`Ctrl+C` per lasciare `-Wait`). Vedi anche [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
