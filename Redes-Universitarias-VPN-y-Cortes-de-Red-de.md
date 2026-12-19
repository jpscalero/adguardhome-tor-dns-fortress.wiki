# 🏫 Universitätsnetzwerke, VPN und Internetverbindung Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** Failsafe DNS geht mit einer langsamen Tor-Schaltung nicht mehr in den Notfall: aktuelle UDP-Sonde mit 6,5 s Timeout, mehrere Runden (`ProbeAttempts` / `ProbeDelaySeconds`) und zusätzliche Runde, wenn der Service mit geöffneten Socken 9050 läuft. explizite Wiederherstellung mit `scripts\failsafe-dns.ps1 -Restore`. · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Cape-by-cape technische Analyse, warum das Internet an einer Universität, einem Arbeitszentrum oder einem öffentlichen Netzwerk unterbrochen werden kann - sowohl mit dem DNS der Festung als auch mit einem VPN - mit allen anderen potenziellen Fallszenarien und wie sie gelöst werden können.** 

---

## 1. Karte der gescheiterten institutionellen und mit VPN

```mermaid
flowchart TD
    Red["🏫 Universitätsnetzwerk / VPN"] --> Gate{"Captive Portal oder Tor/53-Sperre?"}
    Gate -->|"Captive Portal / kein vorheriges Internet"| Fail1["⚠️ Failsafe sieht 127.0.0.1:53 TCP aktiv<br/>Kein Wechsel in den NOTFALL; Firewall blockiert :53 DHCP"]
    Gate -->|"NGFW-Firewall blockiert Tor oder UDP :53"| Fail2["⚠️ Tor 9050 oder Unbound 5335 blockiert<br/>Brücke 5336 liefert SERVFAIL"]
    Gate -->|"Split-DNS-VPN oder Kill-Switch aktiv"| Fail3["⚠️ failsafe/analyzer erzwingen 127.0.0.1 auf der VPN-NIC<br/>:53/NRPT-Sperre bricht Intranet oder Kill-Switch"]
    Gate -->|"HaGeZi-Filter + GoodbyeDPI-MTU"| Fail4["⚠️ filter_52 blockiert VPN-Host oder WinDivert fragmentiert Pakete bei niedriger MTU"]
```

---

## 2. Fall A: Schneiden Sie NUR mit dem DNS der Festung an einer Universität oder einem Zentrum

Auch ohne ein VPN einzuschalten, kann die Verbindung zum WiFi (*eduroan*, Gastnetzwerk) oder Ethernet von einem Zentrum aus die Verbindung aus fünf echten Architekturgründen unterbrechen:

1. **Captive Portal Attachmented To Closed Loop (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` prüft, ob AdGuard reagiert hat, indem er einen TCP-Socket zu `127.0.0.1:53` (`Test-AdGuard53`) öffnet, ohne das Internet zu konsultieren (um einen Notfall zu vermeiden, wenn nur ein Upgrade fehlschlägt).
   - Da `AdGuardHome.exe` lokal aktiv bleibt, gibt **`MODO EMERGENCIA`** nicht ein: hält `127.0.0.1` im Wi-Fi-Adapter und hält `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) aktiviert.
   - Der Campus-Router benötigt seinen internen DNS DHCP (`10.x.x.x` / `172.16.x.x`), um das Captive-Authentifizierungsportal zu lösen und vorherigen externen Datenverkehr zu blockieren. Ergebnis: Tor (`9050`) vervollständigt *bootstrap* -> `doh-tor-bridge.js` (`5336`) gibt `SERVFAIL` zurück -> Windows löst das Portal auch nicht durch UDP `:53`, weil die Firewall ihn blockiert.
2. **Uni-Firewalls blockieren Tor direkt oder DoH öffentlich** Knoten:
   - Viele Campusse verwenden NGFW / IPS-Firewalls, die Tor-Ports (`9001`, `9030`), TLS-Tor-Drucke und öffentlich bekannte DoH-IPS blockieren.
   - `127.0.0.1:53` hört auf lokaler Ebene, aber nicht-caked Konsultationen ablaufen (`upstream_timeout: 5s` bei `AdGuardHome.yaml` sprang vor `12s` bei `doh-tor-bridge.js` Brücke). Lösung: Brücken (`snowflake` oder `obfs4`) und das `censorship`-Profil.
3. **Inspection TLS (institutioneller Proxy MITM) oder WPAD / PAC**:
   - `doh-tor-bridge.js` validiert die Fern-TLS-Bestätigung gegen `dns.quad9.net` und `cloudflare-dns.com` mit festen IPes auf SOCKS5. Ein unternehmens-https-proxy mit eigenem zertifikat unterbricht die validierung, wenn tor nicht mit einer bridge herumkommt.
   - Darüber hinaus setzt `scripts/harden-network-protocols.ps1` `AutoDetect = 0` und `DisableWpad = 1`, wodurch die WPAD / PAC-Autodetektion aufgehoben wird, wenn das Netzwerk des Zentrums es erfordert, dass sie ins Internet gelangen.
4. **Verwenden `privacy` (Unbound rekursives `:5335`)** Profil:
   - Unbound sieht von `53/UDP` klar zu Root und autoritative Server Fast alle Universitätsnetzwerke blockieren alle ausgehenden `:53` UDP, die nicht zu lokalem DNS gehen (`SERVFAIL` instant).
5. **`GoodbyeDPI` (`WinDivert64.sys`) Interferenz mit NAC 802.1X oder ÜNB streng**:
   - NEC 802.1X-Steuerelemente oder Boxen *Middlebox* Abgelehnte TCP-Fragmentierung `ClientHello` lassen HTTPS-Websites mit `ERR_CONNECTION_TIMED_OUT` oder `ERR_CONNECTION_RESET` aufgehängt Obwohl DNS löst.

---

## 3. Fall B: Gericht mit vpn + dns der festung an der universität oder firma.

Wenn aktiviert a **VPN** (Universität als) *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *WireGuard* und/oder kommerziell als *Mullvad*, *ProtonVPN*, *Schwanzwaden*) oben **Die Festung**interagiert**7 gleichzeitige Fälle** Das schnitt sowohl Intranet als auch Internet:

1. **VPN virtuelle Adapter-Hijacking von `failsafe-dns.ps1` und `fortress-analyzer.ps1`**:
   - Sowohl `Get-TargetAdapters` (`failsafe-dns.ps1`) als `Get-FortressAdapters` (`fortress-analyzer.ps1`) wählen **alle**-Adapter (`Get-NetAdapter -IncludeHidden`) mit einer IP, die kein `*Loopback*` enthält, und erfassen virtuelle VPN-Karten (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Jedes `1–2 minutos` überschreibt das DNS von der VPN-Karte zu `127.0.0.1` (und `::1`) und reaktiviert `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria und NRPT-Tabelle von Windows**:
   - Center VPNs weisen interne DNS (`10.x.x.x` / `172.16.x.x`) und **NRPT** (`Get-DnsClientNrptPolicy`) Standards für interne Domains (`*.uni.local`, virtueller Campus, Bibliotheken) zu.
   - durch Antrieb `127.0.0.1`, schickt AdGuard seine privaten Namen per Tor an Quad9 / Cloudflare ()`NXDOMAIN`. Wenn Windows versucht, die NRPT-Tabelle zum VPN-DNS zu verwenden, indem `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`Und lass es ruhig weg. Viele vpn-kunden erkennen diese inkonsistenz und. **Stürzen Sie die VPN-Verbindung oder blockieren Sie alle** Verkehr.
3. **Colision mit *Kill-Switch* / Anti-WFP undicht von VPN Full-Tunnel**:
   - Kommerzielle VPN blockieren lokale Konsultationen mit `127.0.0.1:53` außerhalb des Tunnels, während die Festung `:53`, `853` und Ips DoH aus dem VPN-Tunnel (`AdGuard_Block_Outbound_*`) blockiert. Beide Firewalls blockieren sich gegenseitig: **Nullausgang DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Geschlossener VPN-Server von `HaGeZi filter_52`** Liste:
   - `config/AdGuardHome.template.yaml` beinhaltet aktiviertes **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, das `0.0.0.0` / `NXDOMAIN` in die Domäne der Universität oder der kommerziellen VPN-Startbahn zurückgeben kann, bevor der Tunnel eingerichtet wird.
5. **Tor-over-VPN und `5s` vs. `12s`** Schaltung zurückgesetzt:
   - Die `tor.exe` (`9050`) -Schaltungen sind verwaist und müssen in 3 *-Sprünge innerhalb von* aus dem Tunnel (10-30 s) umgebaut werden. Mit hoher Latenz schneidet `upstream_timeout: 5s` bei AdGuard die Anfragen vor `12s` von `doh-tor-bridge.js` bridge.
6. **Doppelte Fragmentierung durch `GoodbyeDPI` + MTU reduziert von VPN**:
   - WireGuard (`MTU ~1420`) und OpenVPN/IPsec (`MTU 1280–1380`) kollidieren mit den von `WinDivert` fragmentierten/veränderten Paketen und blockieren den TLS-*Handshake*.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` Kollision mit Tor**:
   - Bei `config/torrc.template` wird `.onion` auf `10.192.0.0/10` abgebildet. Wenn das Universitätsnetzwerk oder der VPN-Pool Adressen an `10.192.0.0` - `10.255.255.255` zuweisen, überschneiden sich lokale und Tor-Routen.

---

## 4. Diagnose und Abrechnungsmodi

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

### Option A - Leben mit AdGuard + Tor (Split-DNS oder Tor Filtering Campus)

1. Fügen Sie AdGuard (*Filter - >* benutzerdefinierte Regeln) eine Prioritätsausnahme für Ihre VPN-Domain gegenüber `filter_52` hinzu: `@@||vpn.tu-universidad.edu^$important`.
2. Wechseln Sie zu **`censorship`** (`upstream_timeout: 10s`) Profil und aktivieren Sie `snowflake` Brücken, wenn der Campus Tor direkt filtert:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Wenn TLS-Websites MTU / NEC nach dem Lösen von DNS verpassen, pausieren Sie vorübergehend `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`
4. Wenn Intranet / VPN `10.192.0.0/10` verwendet, ändern Sie `VirtualAddrNetworkIPv4` in `torrc` ein `172.16.0.0/12` und setzen `tor` zurück.

### Option B - Sauberer Zeitbereich (eigene Portale, benötigtes WPAD oder VPN Full-Tunnel mit Kill-Switch)

> [!IMPORTANT]
> Es reicht nicht aus, nur `failsafe-dns.ps1 -Restore` auszuführen, da `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) und `Guard` (10 min) `127.0.0.1` und Firewall-Regeln automatisch wiederherstellen.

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

## 5. Zusätzlicher Katalog von Internet Connection Cortes

| Ursache | Symptome | Technische Ursache / Lösung |
|---|---|---|
| **Captive Portal (Hotel / Flughafen / Zug)**| "Mit keinem Internet verbunden" öffnet kein Webportal. | `failsafe-dns.ps1` sieht `:53` TCP lebendig und blockiert DHCPs `:53` UDP. Es verwendet vorübergehend**Option B** und reaktiviert durch Authentifizierung. |
| **Schnelle Systemuhr (NTP / CMOS / Dual-Boot)** | Fast jede Domain gibt `SERVFAIL` und Tor verpasst Bootstrap. | Tor lehnt den Konsens nach der Stunde ab und DNSSEC (`enable_dnssec: true`) macht `RRSIG` ungültig. Synonyza Stunde (`w32tm /resync /force`) und zurücksetzen `tor` + `AdGuardHome`. |
| **Profil `privacy` blockiert bei UDP `:53` ausgehendem** | Es schneidet alles nach dem Übergang zu `-Profile privacy` Er ist zurück bei `tor`. | Unbound `5335` sollte sich über `53/UDP` im Klaren sein Viele Netzwerke blockieren ihn. Zurück zu `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6-only oder RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Verbinden Sie nur IPv6 oder DNS IPv6 vom Betreiber ohne IPv4-Ausgang. | Überprüfen Sie `Get-DnsClientServerAddress`, `ClientUseIPv6` bei `torrc` und `aaaa_disabled` bei `AdGuardHome.yaml` oder verwenden Sie Option B. |
| **Hibernation / WiFi ändern <-> USB-Dock`Ethernet 2`)** | Timeouts 30-90 s nach dem Aufwachen oder Wechsel des Adapters. | `watchdog.ps1` synchronisiert `bind_hosts` nur für `Wi-Fi` / `Ethernet` und HTTP / 2 / SOCKS5 Sockets sind aufgehängt. Starten Sie `tor`, `AdGuardHome_Fortress_DoHBridge` und führen Sie `Clear-DnsClientCache` aus. |
| **Brücke DoH / Tor `5336` gestoppt oder gesättigt** | `:53` hören, aber neue Domains geben `SERVFAIL`. | Testen Sie `Test-NetConnection 127.0.0.1 -Port 5336` und `doh-bridge.log` `fortress-analyzer.ps1 -Once` ausführen oder `AdGuardHome_Fortress_DoHBridge` zurücksetzen. |
| **2 min Fenster nach manuellem Fall von `AdGuardHome`** | Abrupt Cut als AdGuard wird manuell gestoppt. | Aktive `AdGuard_Block_Outbound_DNS_*`-Regeln, bis `failsafe-dns.ps1` läuft. Starten Sie `AdGuardHome` oder führen Sie `failsafe-dns.ps1 -Trace` aus. |
| **Inkompatibilität `GoodbyeDPI` mit EDR / Anticheat / DPI** | DNS löst auf (`127.0.0.1`), aber HTTPS gibt `ERR_CONNECTION_RESET`. | Einfach aufhören `Stop-Service GoodbyeDPI -Force` DNS-Tunnel über Tor bleibt geschützt. |
| **Falsche selektive Blockierung (`ERR_ADDRESS_INVALID` / `HaGeZi` / KI)** | Bestimmte Websites oder CDNs schlagen fehl und wirken wie ein Netzausfall. | Prüfen Sie das *Abfrageprotokoll* unter `http://127.0.0.1:3000` (`blocked_services` oder `ai_dns_guard.js`-Quarantäne), heben Sie die Sperre auf und führen Sie `Clear-DnsClientCache` aus. |
| **Entry Guard Tor fallen oder erdrosseln von** | `tor` `Running` bei `9050`, aber `check.torproject.org` scheitert. | Es aktiviert Brücken mit `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Überprüfen Sie auch die vollständigen Details bei [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
