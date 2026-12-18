# 🏫 University Networks, VPN and Internet Connection Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Updated v2.2.10 (2026-12-18):** Failsafe DNS no longer goes into emergency with a slow Tor circuit: actual UDP probe with 6.5 s of timeout, several rounds (`ProbeAttempts` / `ProbeDelaySeconds`) and extra round if service is running with Socks 9050 open. explicit restoration with `scripts\failsafe-dns.ps1 -Restore`. · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


> **cape-by-cape technical analysis of why Internet can be cut at a university, work centre or public network - both using only The Fortress's DNS and combining with a VPN - with all other potential fall scenarios and how to solve them.** 

---

## 1. Map of Failed Institutional and with VPN

```mermaid
flowchart TD
    Red["🏫 Red Universitaria / VPN"] --> Gate{"¿Portal cautivo o bloqueo Tor/53?"}
    Gate -->|"Portal cautivo / Sin internet previo"| Fail1["⚠️ Failsafe ve 127.0.0.1:53 TCP vivo<br/>No pasa a EMERGENCIA; Firewall bloquea :53 DHCP"]
    Gate -->|"Firewall NGFW bloquea Tor o UDP :53"| Fail2["⚠️ Tor 9050 o Unbound 5335 bloqueados<br/>Puente 5336 devuelve SERVFAIL"]
    Gate -->|"VPN Split-DNS o Kill-Switch activa"| Fail3["⚠️ failsafe/analyzer fuerzan 127.0.0.1 en NIC VPN<br/>Bloqueo :53/NRPT rompe intranet o Kill-Switch"]
    Gate -->|"Filtro HaGeZi + GoodbyeDPI MTU"| Fail4["⚠️ filter_52 bloquea host VPN o WinDivert<br/>fragmenta paquetes con MTU bajo"]
```

---

## 2. Case A: Cut using ONLY The Fortress's DNS at a University or Center

Even without turning on a VPN, connecting to the WiFi (*eduroan*, guest network) or Ethernet from a centre can cut the connection for five real architecture reasons:

1. **captive portal attached to closed loop (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` checks if AdGuard responded by opening a TCP socket to `127.0.0.1:53` (`Test-AdGuard53`), without consulting the Internet (to avoid an emergency if only an upgrade fails).
   - Since `AdGuardHome.exe` remains locally active, **does not enter `MODO EMERGENCIA`**: keeps `127.0.0.1` in the Wi-Fi adapter and keeps `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) activated.
   - The campus router requires using his internal DNS DHCP (`10.x.x.x` / `172.16.x.x`) to solve the captive authentication portal and block previous external traffic. Outcome: Tor (`9050`) does not complete *bootstrap* -> `doh-tor-bridge.js` (`5336`) returns `SERVFAIL` - > Windows also doesn't solve the portal by UDP `:53` Because the firewall's blocking him.
2. **University firewalls blocking Tor directly or DoH public** nodes:
   - Many campuses use NGFW / IPS firewalls that block Tor (`9001`, `9030`) ports, TLS Tor prints and public known DoH IPS.
   - `127.0.0.1:53` listens at local level but non-caked consultations expire (`upstream_timeout: 5s` at `AdGuardHome.yaml` leapt before `12s` at `doh-tor-bridge.js` bridge). solution: enabling bridges (`snowflake` or `obfs4`) and the `censorship` profile.
3. **Inspection TLS (institutional proxy MITM) or WPAD / PAC**:
   - `doh-tor-bridge.js` strictly valids remote TLS attestation against `dns.quad9.net` and `cloudflare-dns.com` using fixed ipes onto SOCKS5. A corporate HTTPS proxy with its own certificate breaks validation if Tor doesn't get around with a bridge.
   - In addition, `scripts/harden-network-protocols.ps1` sets `AutoDetect = 0` and `DisableWpad = 1`, nullifying the WPAD / PAC autodetection if the centre's network requires them to get onto the Internet.
4. **Using `privacy` (Unbound recursive `:5335`)** profile:
   - Unbound looks clear by `53/UDP` to root and authoritative servers Almost all university networks block any outbound `:53` UDP that doesn't go to local DNS (`SERVFAIL` instant).
5. **`GoodbyeDPI` (`WinDivert64.sys`) interference with NAC 802.1X or TSO strict**:
   - NEC 802.1X controls or boxes *middlebox* Rejected TCP fragmentation `ClientHello` leave HTTPS websites hung up with `ERR_CONNECTION_TIMED_OUT` or `ERR_CONNECTION_RESET` Although DNS does solve.

---

## 3. Case B: Court using VPN + The Fortress's DNS at University or Company

When activates a **VPN** (university as *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *WireGuard* and or commercial as *Mullvad*, *PrononVPN*, *Tailscale*) above **The Fortress** interacted **7 simultaneous cases** That cut both intranet and Internet:

1. **VPN virtual adapter hijacking by `failsafe-dns.ps1` and `fortress-analyzer.ps1`**:
   - Both `Get-TargetAdapters` (`failsafe-dns.ps1`) as `Get-FortressAdapters` (`fortress-analyzer.ps1`) select **all** adaptors (`Get-NetAdapter -IncludeHidden`) with an IP that does not contain `*Loopback*`, capturing VPN virtual cards (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Each `1–2 minutos` overwrite the DNS from the VPN card to `127.0.0.1` (and `::1`) and reactivate `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria and NRPT table from Windows**:
   - Center VPNs assign internal DNS (`10.x.x.x` / `172.16.x.x`) and **NRPT** (`Get-DnsClientNrptPolicy`) standards for internal domains (`*.uni.local`, virtual campus, libraries).
   - By forcing `127.0.0.1`, AdGuard sends his private names by Tor to Quad9 / Cloudflare (`NXDOMAIN`). If Windows tries to use the NRPT table to the VPN DNS by `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) quietly discard it. Many VPN customers detect this inconsistency and **overthrow the VPN connection or block all** traffic.
3. **Colision with *Kill-Switch* / anti-WFP leaking from VPN Full-Tunnel**:
   - Commercial VPN block local consultations with `127.0.0.1:53` outside the tunnel while The Fortress blocks `:53`, `853` and Ips DoH from the VPN tunnel (`AdGuard_Block_Outbound_*`). Both firewalls block each other: **zero output DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Closed VPN server by `HaGeZi filter_52`** list:
   - `config/AdGuardHome.template.yaml` includes activated **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, which can return `0.0.0.0` / `NXDOMAIN` to the domain of the university or commercial VPN runway before setting up the tunnel.
5. **Tor-over-VPN and `5s` vs. `12s`** circuit reset:
   - Connecting the VPN changes Windows's default link door The `tor.exe` (`9050`) circuits are orphaned and have to be rebuilt into 3 *jumps within* from the tunnel (10-30 s). With high latency, `upstream_timeout: 5s` at AdGuard cuts the requests before `12s` from `doh-tor-bridge.js` bridge.
6. **Double fragmentation by `GoodbyeDPI` + MTU reduced from VPN**:
   - WireGuard (`MTU ~1420`) and OpenVPN / IPsec (`MTU 1280–1380`) clash with `WinDivert`'s fragmented / altered packages, blocking *handshake* TLS.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` collision with Tor**:
   - At `config/torrc.template`, `.onion` is mapped at `10.192.0.0/10`. If the university network or VPN pool assign addresses at `10.192.0.0` - `10.255.255.255`, local and Tor routes overlap.

---

## 4. Diagnosis and Settlement Modes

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

### Option A - Living with AdGuard + Tor (Split-DNS or Tor filtering campus)

1. Add priority exception to AdGuard (*Filters - >* custom rules) for your VPN domain versus `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Switch to **`censorship`** (`upstream_timeout: 10s`) profile and activate `snowflake` bridges if the campus filters Tor directly:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. If TLS websites miss MTU / NEC after solving DNS, pause temporarily `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. If intranet / VPN uses `10.192.0.0/10`, change `VirtualAddrNetworkIPv4` in `torrc` a `172.16.0.0/12` and reset `tor`.

### Option B - Clean time range (captive portals, required WPAD or VPN Full-Tunnel with Kill-Switch)

> [!IMPORTANT]
> To run only `failsafe-dns.ps1 -Restore` isn't enough, because `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) and `Guard` (10 min) will restore `127.0.0.1` and firewall rules automatically.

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

## 5. Additional catalogue of Internet Connection Cortes

| Cause | Symptoms | Technical cause / solution |
|---|---|---|
| **captive portal (hotel / airport / train)** | "Connected with no Internet" does not open web portal. | `failsafe-dns.ps1` sees `:53` TCP alive and blocks DHCP's `:53` UDP. It temporarily uses **Option B** and reactivates by authentication. |
| **Fast system clock (NTP / CMOS / dual-boot)** | Almost every domain gives `SERVFAIL` and Tor misses bootstrap. | Tor rejects after-hour consensus and DNSSEC (`enable_dnssec: true`) invalidate `RRSIG`. Synonyza hour (`w32tm /resync /force`) and reset `tor` + `AdGuardHome`. |
| **Profile `privacy` blocked at UDP `:53` outgoing** | It cuts everything after passing to `-Profile privacy` He's back at `tor`. | Unbound `5335` should be clear about `53/UDP` Many networks block him. Go back to `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6-only or RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Connecting only IPv6 or DNS IPv6 from the operator with no IPv4 output. | Check `Get-DnsClientServerAddress`, `ClientUseIPv6` at `torrc` and `aaaa_disabled` at `AdGuardHome.yaml`, or use Option B. |
| **Hibernation / change WiFi <-> USB Dock (`Ethernet 2`)** | Timeouts 30-90 s after awaking or changing adapter. | `watchdog.ps1` synchronizes `bind_hosts` only for `Wi-Fi` / `Ethernet` and HTTP / 2 / SOCKS5 sockets are hung. Reboot `tor`, `AdGuardHome_Fortress_DoHBridge` and run `Clear-DnsClientCache`. |
| **Bridge DoH / Tor `5336` stopped or saturated** | `:53` listen but new domains give `SERVFAIL`. | Test `Test-NetConnection 127.0.0.1 -Port 5336` and `doh-bridge.log` run `fortress-analyzer.ps1 -Once` or reset `AdGuardHome_Fortress_DoHBridge`. |
| **2 min window after manual fall of `AdGuardHome`** | Abrupt cut as AdGuard stops manually. | Active `AdGuard_Block_Outbound_DNS_*` rules till `failsafe-dns.ps1` runs. Start `AdGuardHome` or run `failsafe-dns.ps1 -Trace`. |
|  **Incompatibility `GoodbyeDPI` with EDR / Anticheat / DPI**  | DNS resolves (`127.0.0.1`) but HTTPS gives `ERR_CONNECTION_RESET`. | Just stop `Stop-Service GoodbyeDPI -Force` DNS tunnel about Tor remains protected. |
| **False selective block (`ERR_ADDRESS_INVALID` / `HaGeZi` / IA)** | Failed specific sites or CDNs looking like network fall. | Check ** Consultation Record at `http://127.0.0.1:3000` (`blocked_services` or `ai_dns_guard.js` quarantine), unlock and run `Clear-DnsClientCache`. |
| **Entry Guard Tor falling or strangling of** | `tor` `Running` at `9050` but `check.torproject.org` fails. | It activates bridges with `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Also check out the complete details at [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
