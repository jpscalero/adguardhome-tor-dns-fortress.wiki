# 🏫 University Networks, VPN och Internet Connection Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **uppdaterad v2.2.10 (2026-12-18):** Failsafe DNS går inte längre i nöd med en långsam Tor-krets: UDP-sond med 6,5 s timeout, flera rundor (`ProbeAttempts` / `ProbeDelaySeconds`) och extra runda om tjänsten körs med Socks 9050 öppen. uttrycklig restaurering med `scripts\failsafe-dns.ps1 -Restore`. [språk](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **cape-by-cape teknisk analys av varför Internet kan klippas på ett universitet, arbetscentrum eller offentligt nätverk - båda använder bara Fästningens DNS och kombinerar med en VPN - med alla andra potentiella fallscenarier och hur man löser dem.**

---

## 1. Karta över misslyckade institutionella och med VPN

```mermaid
flowchart TD
    Red["🏫 Universitetsnätverk / VPN"] --> Gate{"Captive portal eller Tor/53-blockering?"}
    Gate -->|"Captive portal / inget tidigare internet"| Fail1["⚠️ Failsafe ser 127.0.0.1:53 TCP aktiv<br/>Går inte till EMERGENCY; brandvägg blockerar :53 DHCP"]
    Gate -->|"NGFW-brandvägg blockerar Tor eller UDP :53"| Fail2["⚠️ Tor 9050 eller Unbound 5335 blockerad<br/>Brygga 5336 returnerar SERVFAIL"]
    Gate -->|"Split-DNS VPN eller aktiv kill-switch"| Fail3["⚠️ failsafe/analyzer tvingar 127.0.0.1 på VPN-NIC<br/>:53/NRPT-blockering bryter intranät eller kill-switch"]
    Gate -->|"HaGeZi-filter + GoodbyeDPI-MTU"| Fail4["⚠️ filter_52 blockerar VPN-värd eller WinDivert fragmenterar paket vid låg MTU"]
```

---

## 2. Fall A: Klipp med bara fästningens DNS vid ett universitet eller centrum

Även utan att slå på en VPN, ansluta till WiFi (*eduroan*, gästnätverk) eller Ethernet från ett centrum kan skära anslutningen av fem verkliga arkitektur skäl:

1. **captive portal fäst vid stängd slinga (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` kontrollerar om AdGuard svarade genom att öppna en TCP-uttag till `127.0.0.1:53` (`Test-AdGuard53`), utan att konsultera Internet (för att undvika en nödsituation om bara en uppgradering misslyckas).
   - Eftersom `AdGuardHome.exe` förblir lokalt aktiv går **inte in i `MODO EMERGENCIA`**: håller `127.0.0.1` i Wi-Fi-adaptern och håller `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) aktiverat.
   - Campus router kräver att han använder sin interna DNS DHCP (`10.x.x.x` / `172.16.x.x`) för att lösa den fångna autentiseringsportalen och blockera tidigare extern trafik. Resultat: Tor (`9050`) slutför inte *bootstrap* -> `doh-tor-bridge.js` (`5336`) returnerar `SERVFAIL` -> Windows löser inte portalen av UDP `:53` Eftersom brandväggen blockerar honom.
2. **University brandväggar blockerar Tor direkt eller DoH offentliga**-noder:
   - Många campus använder NGFW / IPS brandväggar som blockerar Tor (`9001`, `9030`) portar, TLS Tor-utskrifter och allmänt kända DoH IPS.
   - `127.0.0.1:53` lyssnar på lokal nivå men icke-kallade konsultationer löper ut (`upstream_timeout: 5s` på `AdGuardHome.yaml` hoppat före `12s` på `doh-tor-bridge.js` bro). lösning: möjliggör broar (`snowflake` eller `obfs4`) och `censorship`-profilen.
3. **Inspection TLS (institutionell proxy MITM) eller WPAD / PAC**:
   - `doh-tor-bridge.js` gäller strikt fjärrkontroll TLS-intyg mot `dns.quad9.net` och `cloudflare-dns.com` med hjälp av fasta ipes på SOCKS5. En företags HTTPS-proxy med eget certifikat bryter validering om Tor inte kommer runt med en bro.
   - Dessutom ställer `scripts/harden-network-protocols.ps1` `AutoDetect = 0` och `DisableWpad = 1`, som nullifierar WPAD / PAC autodetection om centrumets nätverk kräver att de kommer in på Internet.
4. **Använda `privacy` (Unbound rekursiv `:5335`)**-profil:
   - Unbound ser tydligt av `53/UDP` till rot och auktoritativa servrar Nästan alla universitetsnätverk blockerar alla utgående `:53` UDP som inte går till lokala DNS (`SERVFAIL` direkt).
5. **`GoodbyeDPI` (`WinDivert64.sys`) störningar med NAC 802.1X eller TSO strikt**:
   - NEC 802.1X kontroller eller lådor *mellanbox* Avvisad TCP fragmentering `ClientHello` lämnar HTTPS webbplatser hängde upp med `ERR_CONNECTION_TIMED_OUT` eller `ERR_CONNECTION_RESET` Även om DNS löser.

---

## 3. Fall B: Domstolen använder VPN + Fästningens DNS vid universitetet eller företaget

När aktiverar en **VPN VPN VPN** (universitetet som *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *WireGuard* och eller kommersiell som *Mullvad*, *ProtonVPN*, *Tailscale*) ovan **Fästningen**interagerade**7 samtidiga fall** Det skär både intranät och Internet:

1. **VPN virtuell adapter kapning av `failsafe-dns.ps1` och `fortress-analyzer.ps1`**:
   - Båda båda `Get-TargetAdapters` (`failsafe-dns.ps1`) som `Get-FortressAdapters` (`fortress-analyzer.ps1`) Välj **Alla alla** adaptrar (`Get-NetAdapter -IncludeHidden`) med en IP som inte innehåller `*Loopback*` Fånga VPN virtuella kort `Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Varje `1–2 minutos` överskriver DNS från VPN-kortet till `127.0.0.1` (och `::1`) och återaktiverar `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria och NRPT-tabell från Windows**:
   - Center VPN tilldela interna DNS (`10.x.x.x` / `172.16.x.x`) och **NRPT** (`Get-DnsClientNrptPolicy`) standarder för interna domäner (`*.uni.local`, virtuell campus, bibliotek).
   - Genom att tvinga `127.0.0.1` skickar AdGuard sina privata namn av Tor till Quad9 / Cloudflare (`NXDOMAIN`). Om Windows försöker använda NRPT-tabellen till VPN DNS av `:53`, kastar `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) tyst det. Många VPN-kunder upptäcker denna inkonsekvens och **störta VPN-anslutningen eller blockera all**-trafik.
3. **kollision med *Kill-Switch* / anti-WFP läcker från VPN Full-Tunnel**:
   - Kommersiell VPN blockerar lokala konsultationer med `127.0.0.1:53` utanför tunneln medan fästningen blockerar `:53`, `853` och Ips DoH från VPN-tunneln (`AdGuard_Block_Outbound_*`). Båda brandväggarna blockerar varandra: **nollutgång DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Stängd VPN-server av `HaGeZi filter_52`** lista:
   - `config/AdGuardHome.template.yaml` inkluderar aktiverad **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, som kan returnera `0.0.0.0` / `NXDOMAIN` till domänen för universitetet eller kommersiell VPN-banan innan du ställer in tunneln.
5. **Tor-over-VPN och `5s` vs. `12s`**-kretsåterställning:
   - Ansluta VPN ändrar Windows standardlänkdörr `tor.exe` (`9050`) kretsar är föräldralösa och måste byggas in i 3 *hopp inom* från tunneln (10-30 s). Med hög latens skär `upstream_timeout: 5s` på AdGuard förfrågningarna innan `12s` från `doh-tor-bridge.js`-bron.
6. **Dubbel fragmentering av `GoodbyeDPI` + MTU reducerad från VPN**:
   - WireGuard (`MTU ~1420`) och OpenVPN/IPsec (`MTU 1280–1380`) kolliderar med de fragmenterade/ändrade paketen från `WinDivert`, vilket blockerar TLS-*handskakningen*.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` kollision med Tor**:
   - På `config/torrc.template` kartläggs `.onion` på `10.192.0.0/10`. Om universitetsnätverket eller VPN-poolen tilldela adresser på `10.192.0.0` - `10.255.255.255`, överlappar lokala och Tor-rutter.

---

## 4. Diagnos och bosättningslägen

### Rapid Medical Command (PowerShell Administrator)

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

### Alternativ A - Living med AdGuard + Tor (Split-DNS eller Tor-filtreringscampus)

1. Lägg till prioritet undantag till AdGuard (*Filters - >* anpassade regler) för din VPN-domän kontra `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Byt till **`censorship`** (`upstream_timeout: 10s`) profil och aktivera `snowflake` broar om campus filtrerar Tor direkt:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Om TLS-webbplatser missar MTU / NEC efter att ha löst DNS, pausa tillfälligt `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Om intranät / VPN använder `10.192.0.0/10`, ändra `VirtualAddrNetworkIPv4` i `torrc` en `172.16.0.0/12` och återställa `tor`.

### Alternativ B - Ren tidsintervall (captive portaler, krävs WPAD eller VPN Full-Tunnel med Kill-Switch)

> [!IMPORTANT]
> Att köra endast `failsafe-dns.ps1 -Restore` räcker inte, eftersom `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) och `Guard` (10 min) kommer att återställa `127.0.0.1` och brandvägg regler automatiskt.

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

## 5. Ytterligare katalog över Internet Connection Cortes

| Orsak | Symptom | Teknisk orsak/lösning |
|---|---|---|
| **captive portal (hotell / flygplats / tåg)**| "Connected with no Internet" öppnar inte webbportalen. | `failsafe-dns.ps1` ser `:53` TCP levande och blockerar DHCP `:53` UDP. Det använder tillfälligt**Option B** och aktiveras genom autentisering. |
| **Snabb systemklocka (NTP / CMOS / dual-boot)** | Nästan varje domän ger `SERVFAIL` och Tor missar bootstrap. | Tor avvisar konsensus efter timme och DNSSEC (`enable_dnssec: true`) ogiltigförklarar `RRSIG`. Synonyza timme (`w32tm /resync /force`) och återställ `tor` + `AdGuardHome`. |
| **Profil `privacy` blockerad vid UDP `:53` utgående** | Det skär allt efter att ha passerat till `-Profile privacy` Han är tillbaka på `tor`. | Unbound `5335` bör vara klart om `53/UDP` Många nätverk blockerar honom. Gå tillbaka till `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6-bara eller RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Anslut endast IPv6 eller DNS IPv6 från operatören utan IPv4-utgång. | Kontrollera `Get-DnsClientServerAddress`, `ClientUseIPv6` på `torrc` och `aaaa_disabled` på `AdGuardHome.yaml`, eller använd Option B. |
| **Hibernation / ändra WiFi <-> USB Dock (`Ethernet 2`)** | Timeouts 30-90 s efter att ha vaknat eller bytt adapter. | `watchdog.ps1` synkroniserar `bind_hosts` endast för `Wi-Fi` / `Ethernet` och HTTP / 2 / SOCKS5-uttag hängs. Starta om `tor`, `AdGuardHome_Fortress_DoHBridge` och kör `Clear-DnsClientCache`. |
| **Bridge DoH / Tor `5336` stoppade eller mättade** | `:53` lyssnar men nya domäner ger `SERVFAIL`. | Test `Test-NetConnection 127.0.0.1 -Port 5336` och `doh-bridge.log` kör `fortress-analyzer.ps1 -Once` eller återställ `AdGuardHome_Fortress_DoHBridge`. |
| **2 min fönster efter manuellt fall av `AdGuardHome`** | Abrupt skär som AdGuard stoppar manuellt. | Aktiva `AdGuard_Block_Outbound_DNS_*` regler till `failsafe-dns.ps1` körs. Starta `AdGuardHome` eller kör `failsafe-dns.ps1 -Trace`. |
| **Inkompatibilitet `GoodbyeDPI` med EDR / Anticheat / DPI** | DNS löser (`127.0.0.1`) men HTTPS ger `ERR_CONNECTION_RESET`. | Bara stoppa `Stop-Service GoodbyeDPI -Force` DNS tunnel om Tor förblir skyddad. |
| **Falsk selektiv blockering (`ERR_ADDRESS_INVALID` / `HaGeZi` / AI)** | Vissa webbplatser eller CDN:er misslyckas och ser ut som ett nätavbrott. | Kontrollera *Frågeloggen* på `http://127.0.0.1:3000` (`blocked_services` eller karantän för `ai_dns_guard.js`), avblockera och kör `Clear-DnsClientCache`. |
| **Entry Guard Tor faller eller stryper** | `tor` `Running` på `9050` men `check.torproject.org` misslyckas. | Den aktiverar broar med `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Kolla också in fullständiga detaljer på [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
