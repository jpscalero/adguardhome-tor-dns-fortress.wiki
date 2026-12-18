# 🏛️ Architecture and Data Flow

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Updated v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-closed via Tor, Failsecure with actual tolerated UDP probe (6.5 s + reattempts), 55 Snort rules, mutex watch dog / `Snort_Health` and in-depth defence with SHA-256 check at the installer. [Languages](Idiomas-en) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


The Section carefully denotes the life cycle of a DNS consultation and how network packages cross each of the fortress's defensive layers.

---

## 🔄 A DNS Request Life cycle

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplicación / Navegador
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ RAM Optimistic Cache
    participant AI as 🤖 Centinela AI (Gemini vía Tor)
    participant Bridge as 🔐 Puente DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nodos de Salida Tor
    participant Upstream as 🌍 DoH Neutrales (Quad9 / Cloudflare)

    App->>AGH: Consulta DNS UDP (ej. github.com o servicio.onion)
    alt Dominio .onion (Servicio Oculto Dark Web)
        AGH->>TorDNS: Enruta consulta hacia 127.0.0.1:5350
        TorDNS-->>AGH: Devuelve IP virtual sintética (10.192.0.0/10)
        AGH-->>App: Entrega IP virtual mapeada para navegación anónima
    else Dominio en Caché RAM
        AGH->>Cache: Búsqueda en memoria
        Cache-->>AGH: Registro A/HTTPS válido
        AGH-->>App: Respuesta Instantánea (0 ms)
        Note over AGH,Upstream: Si el TTL expiró, refresca en segundo plano vía Tor
    else Dominio Nuevo (Sin Caché)
        AGH->>AI: Inspección heurística y filtrado por listas negras
        alt Dominio Malicioso / DGA / Telemetría
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqueado)
        else Dominio Legítimo
            AGH->>Bridge: Consulta DoH local o Unbound recursivo (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flujo TCP local hacia Guard Nodes de Tor
            GDPI->>TorExit: Evasión de DPI en kernel (fragmentación SNI / TCP)
            TorExit->>Upstream: Entrega consulta cifrada DoH
            Upstream-->>TorExit: Respuesta DoH con firma DNSSEC
            TorExit-->>TorSocks: Retorna por el circuito de 3 saltos
            TorSocks-->>Bridge: Respuesta verificada
            Bridge-->>AGH: Devuelve respuesta limpia
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end

    Note over GDPI,Snort: Capa pasiva Npcap (sin interferir con WinDivert ni puerto 53)
    Snort-->>Snort: Detecta escaneos Nmap, SSH/RDP, WPAD y fugas :53/:853
    Snort->>TorSocks: Envía alertas ntfy DPAPI sanitizadas (snort-notify.ps1)
```

---

## 🛡️ Defensive and Purpose Capes

### 1. Local Reception Unit (Socket Binding Explicit)
* **Sockets:** `127.0.0.1:53` and `::1:53` (UDP and TCP) plus local IPv4 of the active interface.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (`edns_client_subnet.enabled: false`). No data about the client's geographical location or subnetwork are injected into the consultation.
* **AAAA blockade:** prevents traffic leaks through non-encrypted IPv6 tunnels.
* **Network Dynamic sync:** The Watchdog automatically detects IP changes at WiFi or DHCP and reconfigure the link ports to ensure continuous availability.

### 2. Heuristic and IA Inspection Layer (`ai_dns_guard.js`)
* Real-time monitoring using `ai_dns_guard.js`.
* Temporary variance analysis to detect Trojan beacons (C2 Beatoning).
* Detection of entropy in the registered domain (*Apex Domain*) to neutralise DGA without false positive at cloud platforms.
* Context Validation using phone calls to Google's Gemini API routed by Tor SOCKS5 (`AI_USE_TOR=1`, *failed-closed*).

### 3. Kernel Level Evasion Layer (GoodbyeDPI)
* Using the `WinDivert.sys` driver, select the outgoing TCP packages to Tor's *Guard Nodes* (*Server Name*).
* The passive IPS censorship systems of the IPS are unable to rebuild the fragmented package and allow the connection.

### 4. Filling, Evasion and Anonymous Transport Layer (`doh-tor-bridge.js`, Unbound and Tor)
* Any upstream request travels by default through local bridge **DoH / Tor (`127.0.0.1:5336`)** onto `socks5://127.0.0.1:9050`, without unique `User-Agent`, with **EDNS0 pounding RFC 8467** (128 byt blocks) and SOCKS5 credentials rotation every 10 minutes (`IsolateSOCKSAuth`). Optional, the `privacy` profile delegate the resort to **Unbound (`127.0.0.1:5335`)**.
* **Flow and Control Isolation authenticated:** with `IsolateDestAddr IsolateDestPort` and `CookieAuthentication 1` at `ControlPort 9051`, each DoH resolver uses an independent Tor circuit and local monitoring consultations are restricted.
* **Native Hidden Services Resolution:** Inquiries to `.onion` domains are redirected to `127.0.0.1:5350`, where Tor dynamically generates a virtual IP mapping in the `10.192.0.0/10` subnetwork with `AutomapHostsOnResolve 1`.
* **Zero Disk Writes:** The `AvoidDiskWrites 1` directive prevents Tor from registering disk activity, maximizing resistance to forensic analysis.

### 5. Suitable and secure push cape (`Snort 2.9.x Win64`)
* NSSM `SnortIDS` service with passive mode and with **Npcap** (`checksum_mode: none`) and with `WinDivert64.sys` without interfering with `53` port.
* Evalúa **55 local rules** (`config/local.rules`, `SID 1000001` – `1000112`: monitoring domains, ICMP LAN pings, Nmap scans, SSH `:22` RDP `:3389` DNS leaking `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS and attacks WPAD).
* `scripts/snort-notify.ps1` monitors `C:\Snort\log\alert.ids` under `SERVICIO LOCAL` (`S-1-5-19`) account, figure high entropy URL / topic `ntfy` with **DPAPI (`LocalMachine`)**, sanitiza internal ips and issue rate-limited notifications via Tor SOCKS5.

### 6. Anti-Tampering, Watchdog and Analyzer (`v2.2.x`) cape
* **Secret DPAPI and manifold:** `protect-env-secrets.ps1` figure the sensitive keys to `config/.env` `integrity-check.ps1` verifies SHA-256 and Authenticode signatures.
* **Multilevel monitoring:** `watchdog.ps1`, `watchdog-guard.ps1` and `fortress-analyzer.ps1` (1-minute cycle with automatic rotation and check of `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Firewall:** explicit blockade of DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) and public Ips DoH (`443`), coordinated with Linux `nftables-fortress.sh`.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
