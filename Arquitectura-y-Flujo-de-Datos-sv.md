# 🏛️ Arkitektur och dataflöde

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **uppdaterad v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-closed via Tor, Failsecure med faktiska tolererade UDP-sond (6,5 s + reattempts), 55 Snort regler, mutex klocka hund / `Snort_Health` och fördjupad försvar med SHA-256 check på installatören. [språk](Idiomas-sv) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Avsnittet betecknar noggrant livscykeln för en DNS-konsultation och hur nätverkspaket korsar var och en av fästningens defensiva lager.

---

## 🔄 En DNS Begär livscykel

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

## 🛡️ Defensiv och syfte Capes

### 1. Local Reception Unit (Socket Binding Explicit)
* **Sockets:** `127.0.0.1:53` och `::1:53` (UDP och TCP) plus lokal IPv4 i det aktiva gränssnittet.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (`edns_client_subnet.enabled: false`). Inga uppgifter om kundens geografiska plats eller undernät injiceras i samrådet.
* **AAA blockad:** förhindrar trafikläckor genom icke-krypterade IPv6-tunnlar.
* **Network Dynamic sync:** The Watchdog upptäcker automatiskt IP-ändringar på WiFi eller DHCP och omkonfigurerar länkportarna för att säkerställa kontinuerlig tillgänglighet.

### 2. Heuristisk och IA Inspection Layer (`ai_dns_guard.js`)
* Realtidsövervakning med `ai_dns_guard.js`.
* Tillfällig variansanalys för att upptäcka trojanska beacons (C2 Beatoning).
* Detektering av entropi i den registrerade domänen (*Apex Domain*) för att neutralisera DGA utan falskt positivt på molnplattformar.
* Context Validation med telefonsamtal till Googles Gemini API som dirigeras av Tor SOCKS5 (`AI_USE_TOR=1`, *misslyckad*).

### 3. Kernel Level Evasion Layer (GoodbyeDPI)
* Med hjälp av `WinDivert.sys`-drivrutinen väljer du de utgående TCP-paketen till Tors *Guard Nodes* (*Server Name*).
* De passiva IPS-censursystemen i IPS kan inte bygga om det fragmenterade paketet och tillåta anslutningen.

### 4. Fyllning, Evasion och Anonym Transport Layer (`doh-tor-bridge.js`, Unbound och Tor)
* Varje uppströms begäran reser som standard genom lokal bro **DoH / Tor (`127.0.0.1:5336`)** på `socks5://127.0.0.1:9050`, utan unik `User-Agent`, med **EDNS0 pounding RFC 8467** (128 bytet block) och SOCKS5 credentials rotation var 10: e minut (`IsolateSOCKSAuth`). Valfritt, `privacy`-profilen delegerar utvägen till **Unbound (`127.0.0.1:5335`)**.
* **Flow and Control Isolation autentiseras:** med `IsolateDestAddr IsolateDestPort` och `CookieAuthentication 1` på `ControlPort 9051`, varje DoH beslutsfattare använder en oberoende Tor-krets och lokala övervakningskonsultationer är begränsade.
* **Native Hidden Services Resolution:** Förfrågningar till `.onion` domäner omdirigeras till `127.0.0.1:5350`där Tor dynamiskt genererar en virtuell IP-kartläggning i `10.192.0.0/10` subnetwork med `AutomapHostsOnResolve 1`.
* **Zero Disk skriver:** `AvoidDiskWrites 1`-direktivet hindrar Tor från att registrera diskaktivitet, vilket maximerar motståndet mot rättsmedicinsk analys.

### 5. Lämplig och säker push cape (`Snort 2.9.x Win64`)
* NSSM `SnortIDS` service med passivt läge och med **Npcap** (`checksum_mode: none`) och med `WinDivert64.sys` utan att störa `53` port.
* Evalúa **55 lokala regler** (`config/local.rules`, `SID 1000001` – `1000112`: övervakning domäner, ICMP LAN pings, Nmap scans, SSH `:22` RDP `:3389` DNS läcker `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS och attacker WPAD).
* `scripts/snort-notify.ps1` övervakar `C:\Snort\log\alert.ids` under `SERVICIO LOCAL` (`S-1-5-19`) konto, siffra hög entropi URL / ämne `ntfy` med **DPAPI (`LocalMachine`)**, sanitiza interna ips och utfärda räntebegränsade meddelanden via Tor SOCKS5.

### 6. Anti-Tampering, Watchdog och Analyzer (`v2.2.x`) cape
* **Secret DPAPI och manifold:** `protect-env-secrets.ps1` bildar de känsliga nycklarna till `config/.env` `integrity-check.ps1` verifierar SHA-256 och Authenticode signaturer.
* övervakning av **Multilevel:** `watchdog.ps1`, `watchdog-guard.ps1` och `fortress-analyzer.ps1` (1-minuters cykel med automatisk rotation och kontroll av `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Brandvägg:** explicit blockad av DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) och offentliga Ips DoH (`443`), samordnad med Linux `nftables-fortress.sh`.

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
