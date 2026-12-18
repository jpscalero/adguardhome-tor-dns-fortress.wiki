# 🛡️ Master Manual of DNS Fortress: AdGuard Home + Tor + Anti- DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Updated v2.2.10 (2026-12-18):** verified installer SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` failed-closed via Tor, tolerated Failsecure with real UDP probe, 55 Snort + `GESTOR_SNORT.cmd` rules, CLI-free secrets and 12 languages. · [Languages](Idiomas-en) · [Installation Guide](Guia-de-Instalacion-en)


> **Technical Reference and Operation Guide**
> **Project:** `adguardhome-tor-dns-fortress`
> **Author:** [Jpscalero](https://github.com/jpscalero)
> **Reference Environment:** Windows 11 / 10 Pro / Enterprise (x64)
> **License:** MIT

---

## 📑 Table of Contents
1. [General Vision and Philosophy of Design](#1-general-vision-and-philosophy-of-design)
2. [Threat and Vector Model Mitigation](#2-mitigated-threat-and-vector-model)
3. [Methodology and Multilayer Architecture Diagram](#3-methodology-and-diagram-of-multicapa-architecture)
4. [Deep analysis of](#4-deep-analysis-of-components) components
   * 4.1. AdGuard Home Core Engine
   * 4.2. Finger Tor (SOCKS5 + DNS.ion)
   * 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
   * 4.4. Rye (`ai_dns_guard.js`)
   * 4.5. Noise Generator (`decoy_dns.js`)
   * 4.6. Self-Reparation Watchdog (`watchdog.ps1`)
   * 4.7. IRS Liabilities and Security alerts (`Snort 2.9.x Win64 + Npcap`)
5. [The solution to port 53's hijacking on Windows 11 (`ipnathlp.dll`)](#5-the-retirement-of-port-53-at-windows-11-ipnathlpdll)
6. [Deployment and Installation Guide step by step](#6-deployment-and-installation-guide-step-by-step)
7. [Customer and Navigation Setup (Brave, Chrome, Firefox)](#7-customer-and-navigation-setup-brave-chrome-firefox)
8. [Performance and Caché Optimist](#8-performance-and-caché-optimist-optimization)
9. [Vivo Verification and Diagnosis Suite](#9-vire-verification-and-diagnosis-suite)
10. [Maintenance, Security Copies and Recovery](#10-maintenance-security-and-recovery-copies)
11. [Problem Resolution Matrix (Troublehooting)](#11-problem-resolution-matrix-troublehooting)

---

## 1. General vision and Philosophy of Design

The system **AdGuard Home + Tor DNS Privacy Fortress** is a local perimetral defence station designed to transform any Windows workstation into a node with **immunity from mass surveillance**, **zero telemetry leaked**, **Filling of total censorship by IAPA** and **proactive protection from threats through artificial intelligence**.

Unlike traditional DNS settings where requests are blindly delegated to public decision makers from big corporations (Cloudflare, Google) or to the telecommunications operator itself (IAPA):
* **Zero Trust at Operator:** The IAPA only looks at TCP / UDP traffic indistinguishable and encrypted to the Tor network. Can't read what domain names consultations, what time and how often.
* **Zero Fitted by Upstream Resolver:** Final DNS servers (Quad9, Cloudfrare or recursive resolution using Unbound) get requests that emerge from remote or circuit-isolated Tor output nodes. Nobody knows your real IP address.
* **Zero Fugas by Methates (ECS):** The *EDNS Customer Subnet* (ECS) header is completely mutilated. Your subnet's never been included in the consultation.
* **Extreme Resiliency in 0 ms:** Thanks to an optimistic cache in RAM memory (32 MB / > 100,000 logs), users navigate at instant speed (0 ms) at repeated consultations while the fortress updates the logs at background.

---

## 2. Mitigated Threat and Vector Model

| Threat Vector | Traditional Attack Mechanism | Mitigation Implemented at the fort |
| :--- | :--- | :--- |
| **IAPA Spieling /** Data Retention | Passive registration of DNS UDP consultations flat text (port 53) and navigation metadata. | **Tunnel Tor SOCKS5**: The DoH consultations travel through 3 Ionized leaps. For IAPA, local DNS traffic doesn't exist. |
| **Deep Package Inspection (DPI)** | State or ISP analysis of SNI (*Server Name Indication*) and RST hijacking. | **GoodbyeDPI + WinDivert**: TCP fragmentation at kernel level, tipping of SYN / ACK packets and host header forgery. |
| **Fitted by** Traffic Correlation | Statistical models of timing that associate network activity with a personal identity. | **Decoy DNS Whitewashing**: Asymptomatic continuous DNS noise generation to academic sources with *jitter* randomized from 20 to 55 seconds. |
| **Malware DGA and bad DNS Tunes** | Troyans that generate high order random domains to leap blacklists. | **Sentinel AI (Shannon's Entropy)**: Heuristic detection of DGA domains with $H (X) > $3.8 and instant preventive banishment with `NXDOMAIN`. |
| **Balizas C2 (Command & Control)** | malware implants emitting *beacons regular* at regular time intervals. | **Sentinel AI (Temporary Variance Analysis)**: Standard deviation calculation ($\ sigma < 400\ text {ms} $) at consultation intervals. |
| **Port 53 hijacking by Windows 11** | The `SharedAccess` service (ICS / Hyper-V) blocks port 53 for AdGuard Home. | **Injection into `IcsDnsEnabled = 0`** Record: DNS proxy deactivation at `ipnathlp.dll` and explicit socket assignment. |
| **Faking and Faking** | Fraudulent DNS responses (DNS Spoofing / man-in-the-Middle). | **DNSSEC Closed + Parallel DoH**: Cryptographic Validation of RRSIG and Multijurisdictional Competitive Resolution |

---

## 3. Methodology and Diagram of Multicapa Architecture

```mermaid
flowchart TD
    subgraph Host ["💻 Host Local (Windows 11)"]
        Browser["🌐 Navegador (Brave / Chrome / Firefox)"]
        Decoy["🎲 Decoy DNS Noise (decoy_dns.js)"]
        Apps["📦 Aplicaciones del Sistema Operativo"]
        
        Browser -->|Petición UDP/TCP 0ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Tráfico Señuelo Jitter 20-55s| AGH
        Apps -->|Petición UDP/TCP 0ms| AGH

        subgraph LocalDefense ["🧠 Módulos de Defensa Local"]
            Centinela["🤖 Centinela AI (ai_dns_guard.js)<br/>• Entropía de Shannon DGA<br/>• Detección de Balizas C2<br/>• Inyección de Reglas NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Escaneos Nmap, SSH, RDP<br/>• Fugas DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Self-Healing Watchdog (watchdog.ps1)<br/>• Monitor de Servicios (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitraje Puerto 53"]
            Cache["⚡ RAM Optimistic Cache<br/>• 32 MB de RAM (~100k registros)<br/>• TTL Optimista 1m - 24h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Supervisa y Auto-Repara| AGH
        Watchdog -.->|Supervisa y Auto-Repara| TorProxy
        Watchdog -.->|Supervisa y Auto-Repara| GDPI
        Watchdog -.->|Supervisa y Auto-Repara| Snort
        Snort -->|Alertas DPAPI vía SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Capa Anti-Inspección (Kernel Space)"]
        GDPI["⚡ GoodbyeDPI (WinDivert.sys)<br/>• Segmentación TCP de paquetes SNI<br/>• Inyección de cabeceras HTTP desfasadas<br/>• Evasión de Bloqueos Regionales"]
    end

    subgraph AnonymityLayer ["🧅 Capa de Anonimización (Tor Network)"]
        TorProxy["🧅 Tor SOCKS5 Gateway (127.0.0.1:9050)"]
        OnionDNS["🧅 Tor Native DNS Resolver (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Red Externa (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primario + Cloudflare respaldo vía Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare fallback)<br/>• EDNS0 Padding + DNSSEC validado"]
        OnionNet["🧅 Servicios Ocultos (.onion Hidden Services)"]
    end

    AGH -->|Puente local 5336| TorProxy
    AGH -->|Consultas específicas .onion| OnionDNS
    TorProxy --> GDPI
    GDPI -->|Circuito Criptográfico 3 Saltos| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Deep analysis of components

### 4.1. AdGuard Home Core Engine
AdGuard Home acts as the coordinating brain of architecture:
* **Default Profile (`tor`) + Switchable profiles:** AdGuard Home resolves against local `127.0.0.1:5336` bridge (`doh-tor-bridge.js`, HTTP / 2 above Tor SOCKS5 to Primary Quad9 and CloudFlare backup with *EDNS0 pounding* RFC 8467 and DNSSEC validation). Optional, `scripts/apply-dns-profile.ps1 -Profile privacy` changes its own recursor **Unbound** (`127.0.0.1:5335`).
* **Methodates Milling EDNS:** with `edns_client_subnet.enabled = false`, the user's geographical information never travels to the upstream.
* **Active AAAA (`aaaa_disabled: true`) blockade:** In systems where IPv6 connectivity is run inconsistently by the IAPA or VPN, disabling AAAA responses neutralizes DNS leaks onto IPv6 (*IPv6 Leak*).
*  **High-risk TLDS blocking:** They are automatically refused by `$deny` domains completed at `.zip` and `.mov` to prevent *autograph phishing* and performing malicious files.

### 4.2. DoH bridge over Tor (SOCKS5 + DNS.ion)
*  **Why not? `http_proxy` directly for DNS:** In AdGuard Home `http_proxy: socks5://127.0.0.1:9050` cover only the HTTP management client (download of lists / updates); `dnsproxy` Can't stand `socks5://` as upstream DNS. That's why all standard queries travel by **`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** with rotation `IsolateSOCKSAuth`.
* **Native Domain Resolution `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Any `.onion` hidden service resolution attempt is directly and exclusively directed to Tor's internal solution at `5350` port, enabling transparent access to ion network services from supported applications.

### 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
GoodbyeDPI runs at kernel level using the `WinDivert.sys` controller. It aims to intercept and modify outbound traffic before they touch the physical network card:
1. **SSI Package Segmentation:** Divide the initial TLS Clientello package into two parts at the exact limit where the Server Name Indication header begins. The profound monitoring firewalls (DPI) hope to see the domain name in a single contiguous package. When they get fragmented, passive analysts fail to rebuild the flow and allow the connection to pass without blocking them.
2. **Injection of Host False Head at flat HTTP:** adds a header with additional space that denotes the blocking lists of internet providers.

### 4.4. Rye (`ai_dns_guard.js`)
An independent intelligence and response agent written at Node.js that monitors the registration of events in real time:
* **Detection of DGA (Domain Generation Algorithms) using Shannon's Entropy:**
Calculates information uncertainty level of domain name:
$H (X) = -\ sum _ {i = 1} ^ {n} P (x _ i)\ log _ 2 P (x _ i) $
Where $P (x _ i) $is the character frequency of $x _ i $on the domain label. If entropy exceeds the critical threshold ($H (X) > $3.8) and length is more than 12 characters (typical of Ransomware families such as Locky, CryptoLocker or Necurs), the Sentinel immediately injects a dynamic blocking rule:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Detection of periodic lights C2:**
Track the last 10 time stamps for each domain. If a domain has an average range of $\ bar {t} < 30\ text {s} $and a standard deviation of $\ sigma < 400\ text {ms} $, it classifies the pattern as an automated beacon communication and cuts the connection by 0 ms.

### 4.5. Noise Generator (`decoy_dns.js`)
* It emits synthetic and randomized DNS traffic to more than 40 high reputation domains (international universities: MIT, Stanford, Oxford, Cambridge Science repositories: CERN, ArXiv, Wikipedia, Gutenberg and Internet standards: IETF, W3C, IANA, EFF).
* It uses an algorithm of **Jitter Dynamic Gaussian** that ranges from 20,000 ms to 55,000 ms, destroying any possibility that an outside observer will build a user activity graph or deduce when the user is active or absent from his or her computer.

### 4.6. Self-Reparation Watchdog (`watchdog.ps1`)
A continuous loop monitoring process run under the `NT AUTHORITY\SYSTEM` account:
1. Check every 15 seconds the receptivity of Tor's SOCKS5 port (`127.0.0.1:9050`). If 2 consecutive judgements are found, re-start `tor` service with force.
2. He runs a living trial consultation with AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). If you get no response, reset `AdGuardHome`.
3. Active monitoring of `53 UDP` port. If you notice that `svchost.exe` or another system process has been trying to take port 53, neutralizes the infran process and resuscits the socket for AdGuard Home.
4. It keeps the `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` and, if Snort is installed, monitors the NSSM `SnortIDS` service, `C:\Snort\log\alert.ids`'s growth / existence and `Snort_Notify_Watcher`'s watch.

### 4.7. IRS Liabilities and Security alerts (`Snort 2.9.x Win64 + Npcap`)
*  **Native partnership:** `scripts/setup-snort.ps1` deployes **Snort 2.9.x Win64** in passive mode about the LAN physical adapter by **Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), coexisting without conflict with `WinDivert64.sys` (`GoodbyeDPI`) and with an automatic deviation from Winpchap x86 to `legacy-x86-winpcap-bak\`.
*  **55 local rules (`config/local.rules`):** They detect access to monitored domains, CRI pings at LAN, Nmap scans (SYN / FIN / XMAS / NULL / Payload), SSH attempts (`:22`) and RDP (`:3389`), DNS leaking (`:53`) / DoT (`:853`), traffic `mDNS` / `LLMNR` / `NBT-NS` and attacks `WPAD`.
* **Notifications `ntfy` DPAPI via Tor (`scripts/snort-notify.ps1`) and Rotation (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` under minimum privileges (`S-1-5-19`), figure the URL / topic with DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), sanitizes internal ips and rotates the compressed login at `C:\Snort\log\archive\`. A complete guide to [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-en).

---

## 5. The Retirement of Port 53 at Windows 11 (`ipnathlp.dll`)

### Forensic Diagnosis
On Windows 11 and Windows 10, while enabling components such as **Hyper-V**, **WSL2** and **Mobile Wireless Coverage Zone (Hotspot)**, the operating system generates virtual network adaptors (such as `vEthernet (Default Switch)`).

To provide connectivity to these virtual adaptors, Windows starts **`SharedAccess` (**) service. The responsible library (`C:\Windows\System32\ipnathlp.dll`) contains an archaic proxy DNS server that links to `0.0.0.0:53 UDP` using the `SO_EXCLUSIVEADDRUSE` socket flag.

That creates two catastrophic problems for any local DNS server:
1. **Link block for AdGuard Home:** AdGuard Home cannot open `127.0.0.1:53` and `0.0.0.0:53` because Windows denies them access (`WSAEACCES` / Error 10013). AdGuard Home remains relegated to listening only at IPv6 (`[::]:53`).
2. **Navigation Falling (`DNS_PROBE_POSSIBLE`):** When the browser (Brave, Chrome) sends IPv4 queries, they fall into `SharedAccess`'s DNS proxy. Since this component of Windows does not understand modern `HTTPS` (Type 65) and Chromium's asynchronous resolution, requests are hung quietly, leading to `DNS_PROBE_POSSIBLE` error.

### The Secure Without Touch solution Windows binaries (`ipnathlp.dll`)
Using `ipnathlp.dll` binary string analysis, the native Windows 11 registration key was identified: **`IcsDnsEnabled`**. `ServiceDll` is not modified or renombra.

When applying the following commands to high PowerShell, Windows's proxy DNS will be permanently disabled without affecting system protected files:

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

After applying this, port 53 is free to 100% so that AdGuard Home will link exclusively to:
* `127.0.0.1:53` (UDP and TCP)
* `::1:53` (UDP and TCP)

---

## 6. Deployment and Installation Guide step by step

### Step 1: Cloning Repository
Open PowerShell as **Administrator** and clone project:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Step 2: Run Automated Install
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
The installer shall run accordingly:
1. Neutralization of `SharedAccess` in registration (without altering `ServiceDll`).
2. Copy of an armoured `C:\AdGuardHome\AdGuardHome.yaml` configuration.
3. Deployment of `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` and `decoy_dns.js` scripts.
4. Linkage of activated non-loopback adaptors to `127.0.0.1` (`::1` only if IPv6 is activated) and cipher DPAPI of `config\.env`.
5. Registration of scheduled tasks (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) and, if `-IncludeSnort` indicates, complete integration of **Snort ids** (`scripts\setup-snort.ps1`).
6. Purchased system DNS cache (`Clear-DnsClientCache`) and run of **28** checks.

---

## 7. Customer and Navigation Setup (Brave, Chrome, Firefox)

### For Chromium Navigators (Brave, Google Chrome, Microsoft Edge)
1. **Avoid DoH Internal Forced onto Numeric IPS:**
Chromium strictly validates SSL certificates when using DNS-Over-HTTPS directly. To make the best use of the fortress's Tor pipeline at 0 ms:
   * Go to: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * In **using** secure DNS Section, select **"with your current service provider"** (or remove it for clear use of `127.0.0.1` OS).
2. **Encrypted Customer Hello (ECH):**
Brave and Chrome have ECH support. Following AdGuard Home's resolution of HTTPS (Type 65) requests with upstream server parameters, the browser will automatically negotiate ECH with supported sites (such as CloudFlare and GitHub), cipher the SNI in the TLS handshake.
3. **Relaunch of the Browser:**
Following the installation of the fortress, it's **fundamental** to reset the entire browser process (`brave://restart` or `chrome://restart`) to empty the tools of memory-clicked sockets.

---

## 8. Performance and Caché Optimist optimization

A common concern with DNS consultations across the Tor network is latency (150 ms - 400 ms per 3 leapt circuit). That architecture resolves the impact on navigation using a **cache strategy at two levels**:

1. **Generous Cache Size:** `cache_size: 33554432` (32 Megabytes in RAM, sufficient to retain more than 100,000 domain names).
2. **Caché Optimma (`cache_optimistic: true`):**
When the TTL expires from an already consulted domain, AdGuard Home **delivers the instant response at 0 m** to the browser from memory and, at the background, sends the query through Tor to renew the registry. The user never perceives the delay of the Tor circuit.
3. **TTL Minimum Forced (`cache_ttl_min: 300`):**
It prevents microscopic TTs (30 seconds) from forcing unnecessary repeated resolutions.

---

## 9. Vire Verification and Diagnosis Suite

The repository includes an integral `scripts\test_fortress.ps1` monitoring tool. Do it at any time:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Reference Test Results:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

To independently validate that there are no leaking, misleading cache or stopped services (negative anti- `8.8.8.8` / `853`, `dnssec-failed.org`, actual IP Tor, growth in bytes of `alert.ids`, destructive recovery `Stop-Service` and integrity **[Checks](Verificacion-Cero-Confianza-y-Auditorias-en)**.

---

## 10. Maintenance, Security and Recovery Copies

### Rapid Security Copy
Run with PowerShell to back up the configuration and rules:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Verification of Real-time Logs
* Watchdog's **Log:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log of Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log from Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Security and Watcher push alerts:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Problem Resolution Matrix (Troublehooting)

| Observed symptoms | probable root cause | Immediate solution |
| :--- | :--- | :--- |
| The browser displays `DNS_PROBE_POSSIBLE` while opening any web. | The browser has open residual sockets or `SharedAccess` has taken port 53. | 1. Run `scripts\test_fortress.ps1`. <br/> 2. Reboot the browser with `brave://restart`. <br/> 3. Purge Windows cache with `Clear-DnsClientCache`. |
| The port SOCKS5 `9050` gives connection error. | Tor's service has been or is currently undergoing an upgrade to its network consensus. | Run `Restart-Service tor -Force` and wait 5 seconds to set all 3 jumps. |
| AdGuard Home does not start with "port in use." | Another Windows process or service has been trying to open port 53. | Run step 1 of `scripts\install_fortress.ps1` to assign port exclusively to AdGuard Home. |
| The pages load slow at first access after turning on the PC. | AdGuard Home's cache's cold and Tor's negotiating his first DoH circuits. | Normal for the first 60 seconds after start. Once the optimistic cache's filled up, the answers are delivered in 0 ms. |
| The browser displays `ERR_ADDRESS_INVALID` in a dedicated service (p. 3) e. g `netflix.com`). | Snort's passive and doesn't block traffic. AdGuard Home returns `0.0.0.0` using `filtering.blocked_services.ids` or a local rule. | Check `filtering.blocked_services.ids` at `C:\AdGuardHome\AdGuardHome.yaml` (or web panel) and run `Clear-DnsClientCache`. |
| `snort.exe -V` or `SnortIDS` Failed by DLLs Winpchap x86 or Driver Npcap. | The Snort Win64 installer leaves DLLs x86 at `C:\Snort\bin\`. | It runs `scripts\setup-snort.ps1` (remote DLS x86 and challenges `C:\Windows\System32\Npcap` at `PATH` without touching `WinDivert`) and valids with `COMPROBAR_SNORT.cmd`. |
| Without the Internet at university / captive portal or at light an VPN. | `failsafe-dns.ps1` sees `127.0.0.1:53` alive (non-emergency), overwrites VPN DNS or blocks `:53` / NRPT or `HaGeZi filter_52` / `GoodbyeDPI` / Tor clash with the network. | Apply co-existence (`-Profile censorship` + `tor-bridges.ps1` + exception VPN) or clear pause of monitoring tasks + `failsafe-dns.ps1 -Restore`. See [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-en). |
| All external DNS gives `SERVFAIL` after start or change of watch / hibernation. | Fast system clock (invalid DNSSEC / Tor), `privacy` profile with UDP `:53` caught or old sockets after Dock / hibernation. | Synchronized hour (`w32tm /resync /force`), return to `-Profile tor` if you are public network, or reset `tor` and `AdGuardHome_Fortress_DoHBridge`. |

---

*Manual prepared and maintained by [Jpscalero](https://github.com/jpscalero). Project protected under an open source license MIT.*
