# 🏛️ Architektur und Datenfluss

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-closed via Tor, Failsecure mit tatsächlich tolerierter UDP-Sonde (6,5 s + Reattempts), 55 Snort-Regeln, Mutex Watch Dog / `Snort_Health` und eine eingehende Verteidigung mit SHA-256 Check beim Installateur. [Sprachen](Idiomas-de) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Der Abschnitt beschreibt sorgfältig den Lebenszyklus einer DNS-Konsultation und wie Netzwerkpakete jede der Verteidigungsschichten der Festung durchqueren.

---

## 🔄 A DNS Request Lebenszyklus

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

## 🛡️ Defensive und Purpose Capes

### 1. Lokale Empfangseinheit (Socket Binding Explicit)
* **Sockets:** `127.0.0.1:53` und `::1:53` (UDP und TCP) plus lokale IPv4 der aktiven Schnittstelle.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (`edns_client_subnet.enabled: false`). Es werden keine Daten über den geografischen Standort oder das Subnetz des Kunden in die Konsultation eingespeist.
* **AAAA Blockade:** verhindert Verkehrslecks durch nicht verschlüsselte IPv6-Tunnel.
* **Network Dynamic Sync:** Der Watchdog erkennt automatisch IP-Änderungen bei WiFi oder DHCP und konfiguriert die Link-Ports neu, um eine kontinuierliche Verfügbarkeit zu gewährleisten.

### 2. Heuristische und IA-Inspektionsschicht (`ai_dns_guard.js`)
* Echtzeitüberwachung mit `ai_dns_guard.js`.
* Temporäre Varianzanalyse zum Nachweis von Trojanischen Beacons (C2 Beatoning).
* Erkennung von Entropie in der registrierten Domäne (*Apex Domain*) zur Neutralisierung von DGA ohne falsch positive Ergebnisse auf Cloud-Plattformen.
* Kontextvalidierung mit Telefonanrufen an Googles Gemini-API, die von Tor SOCKS5 geroutet werden (`AI_USE_TOR=1`, *failed-closed*).

### 3. Emanzipationsschicht (GoodbyeDPI)
* Wählen Sie mit dem `WinDivert.sys`-Treiber die ausgehenden TCP-Pakete zu Tors *Guard Nodes* (*Server Name*).
* Die passiven IPS-Zensursysteme des IPS sind nicht in der Lage, das fragmentierte Paket wieder aufzubauen und die Verbindung zu ermöglichen.

### 4. Befüllen, Ausweichen und anonyme Transportschicht (`doh-tor-bridge.js`, Unbound und Tor)
* Jede Upstream-Anfrage wird standardmäßig über die lokale Brücke **DoH / Tor (`127.0.0.1:5336`)** auf `socks5://127.0.0.1:9050` übertragen, ohne eindeutiges `User-Agent`, wobei **EDNS0 RFC 8467** (128 Byt-Blöcke) und SOCKS5-Anmeldeinformationen alle 10 Minuten rotiert (`IsolateSOCKSAuth`). Optional delegiert das `privacy`-Profil das Resort an **Unbound (`127.0.0.1:5335`)**.
* **Flow and Control Isolation authentifiziert:** mit `IsolateDestAddr IsolateDestPort` und `CookieAuthentication 1` bei `ControlPort 9051` verwendet jeder DoH-Resolver eine unabhängige Tor-Schaltung und lokale Überwachungskonsultationen sind eingeschränkt.
* **Native Hidden Services Auflösung:**-Anfragen an `.onion`-Domänen werden an `127.0.0.1:5350` weitergeleitet, wo Tor dynamisch eine virtuelle IP-Zuordnung im `10.192.0.0/10`-Subnetz mit `AutomapHostsOnResolve 1` generiert.
* **Zero Disk schreibt:** Die `AvoidDiskWrites 1`-Direktive verhindert, dass Tor die Festplattenaktivität registriert, wodurch der Widerstand gegen forensische Analysen maximiert wird.

### 5. Geeigneter und sicherer Drücker (`Snort 2.9.x Win64`)
* NSSM `SnortIDS`-Dienst mit passivem Modus und mit **Npcap** (`checksum_mode: none`) und mit `WinDivert64.sys`, ohne den `53`-Port zu stören.
* Evalúa **55 lokale Regeln** (`config/local.rules`, `SID 1000001` – `1000112`): Überwachungsdomänen, ICMP-LAN-Pings, Nmap-Scans, SSH `:22` RDP `:3389` DNS undicht `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS und Angriffe WPAD.
* `scripts/snort-notify.ps1` überwacht `C:\Snort\log\alert.ids` unter `SERVICIO LOCAL` (`S-1-5-19`) Konto, Figur hohe Entropie URL / Thema `ntfy` mit **DPAPI (`LocalMachine`)**, sanitiza interne IPs und Ausgabe Rate begrenzte Benachrichtigungen über Tor SOCKS5.

### 6. Anti-Tampering, Watchdog und Analyzer (`v2.2.x`)
* **Secret DPAPI und Mannigfaltigkeit:** `protect-env-secrets.ps1` stellt fest, dass die sensiblen Schlüssel für `config/.env` `integrity-check.ps1` SHA-256 und Authenticode Signaturen verifiziert.
* **Multilevel Monitoring:** `watchdog.ps1`, `watchdog-guard.ps1` und `fortress-analyzer.ps1` (1-Minuten-Zyklus mit automatischer Rotation und Überprüfung von `SnortIDS` + `alert.ids`).
* **Anti-Bypass WFP / Firewall:** explizite Blockade von DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) und öffentlichen Ips DoH (`443`), koordiniert mit Linux `nftables-fortress.sh`.

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
