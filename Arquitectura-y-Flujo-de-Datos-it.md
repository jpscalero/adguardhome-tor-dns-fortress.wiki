# Architettura e flusso di dati 🏛️

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Aggiornato v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-chiuso via Tor, Failsecure con sonda UDP effettiva tollerata (6.5 s + reattempts), 55 regole Snort, cane da orologio mutex / `Snort_Health` e difesa approfondita con controllo SHA-256 all'installatore. [Lingue](Idiomas-it) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La Sezione denota attentamente il ciclo di vita di una consultazione DNS e come i pacchetti di rete attraversano ciascuno degli strati difensivi della fortezza.

---

## 🔄 A DNS Request Life cycle

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Applicazione / browser
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ Cache RAM ottimistica
    participant AI as 🤖 Sentinella IA (Gemini via Tor)
    participant Bridge as 🔐 Ponte DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nodi di uscita Tor
    participant Upstream as 🌍 DoH neutro (Quad9 / Cloudflare)

    App->>AGH: Richiesta DNS UDP (es. github.com o servizio.onion)
    alt Dominio .onion (servizio nascosto Dark Web)
        AGH->>TorDNS: Instrada la richiesta a 127.0.0.1:5350
        TorDNS-->>AGH: Restituisce IP virtuale sintetico (10.192.0.0/10)
        AGH-->>App: Restituisce IP virtuale mappato per navigazione anonima
    else Dominio nella cache RAM
        AGH->>Cache: Ricerca in memoria
        Cache-->>AGH: Record A/HTTPS valido
        AGH-->>App: Risposta istantanea (0 ms)
        Note over AGH,Upstream: Se il TTL è scaduto, aggiorna in background via Tor
    else Nuovo dominio (non in cache)
        AGH->>AI: Ispezione euristica e filtro con blacklist
        alt Dominio maligno / DGA / telemetria
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloccato)
        else Dominio legittimo
            AGH->>Bridge: Richiesta DoH locale o Unbound ricorsivo (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flusso TCP locale verso i nodi guardia Tor
            GDPI->>TorExit: Elusione DPI nel kernel (frammentazione SNI / TCP)
            TorExit->>Upstream: Consegna richiesta DoH cifrata
            Upstream-->>TorExit: Risposta DoH con firma DNSSEC
            TorExit-->>TorSocks: Ritorna attraverso il circuito a 3 salti
            TorSocks-->>Bridge: Risposta verificata
            Bridge-->>AGH: Restituisce risposta pulita
            AGH->>Cache: Memorizza in RAM (32 MB / TTL ottimistico)
            AGH-->>App: Consegna l'indirizzo IP verificato al dispositivo
        end
    end

    Note over GDPI,Snort: Livello Npcap passivo (senza interferire con WinDivert o porta 53)
    Snort-->>Snort: Rileva scansioni Nmap, SSH/RDP, WPAD e perdite :53/:853
    Snort->>TorSocks: Invia avvisi ntfy DPAPI sanitizzati (snort-notify.ps1)
```

---

## 🛡️ Capo difensivo e scopo

### 1. Unità di ricezione locale (Socket Binding Explicit)
* **Prese:** `127.0.0.1:53` e `::1:53` (UDP e TCP) più IPv4 locale dell'interfaccia attiva.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (`edns_client_subnet.enabled: false`). Nessun dato sulla posizione geografica del cliente o sottorete sono iniettati nella consultazione.
* blocco **AAAA:** impedisce perdite di traffico attraverso tunnel IPv6 non crittografati.
* **Sincronizzazione dinamica della rete:** Il Watchdog rileva automaticamente le modifiche IP a WiFi o DHCP e riconfigura le porte di collegamento per garantire la disponibilità continua.

### 2. Livello di ispezione euristica (`ai_dns_guard.js`)
* Monitoraggio in tempo reale utilizzando `ai_dns_guard.js`.
* Analisi di varianza temporanea per rilevare i beacon di Troia (C2 Beatoning).
* Rilevamento dell'entropia nel dominio registrato (*Apex Domain*) per neutralizzare DGA senza falsi positivi su piattaforme cloud.
* Context Validation utilizzando le telefonate all'API Gemini di Google indirizzate da Tor SOCKS5 (`AI_USE_TOR=1`, *non chiuso*).

### 3. Livello di evasione del Kernel (GoodbyeDPI)
* Utilizzando il driver `WinDivert.sys`, selezionare i pacchetti TCP in uscita su *Guard Nodes* (*Server Name*).
* I sistemi di censura IPS passivi non sono in grado di ricostruire il pacchetto frammentato e consentire la connessione.

### 4. Riempimento, evasione e livello di trasporto anonimo (`doh-tor-bridge.js`, Unbound e Tor)
* Qualsiasi richiesta a monte viaggia per impostazione predefinita tramite ponte locale **DoH / Tor (in inglese)`127.0.0.1:5336`)**su `socks5://127.0.0.1:9050`, senza unico `User-Agent`Con**EDNS0 pounding RFC 8467**(128 isolati) e SOCKS5 la rotazione delle credenziali ogni 10 minuti (`IsolateSOCKSAuth`). Opzionale, il `privacy` profilo delegato al resort a**Unbound (`127.0.0.1:5335`)**.
* Isolamento di flusso e controllo **autenticato:** con `IsolateDestAddr IsolateDestPort` e `CookieAuthentication 1` a `ControlPort 9051`, ogni risolutore DoH utilizza un circuito Tor indipendente e le consultazioni locali di monitoraggio sono limitate.
* **Risoluzione dei servizi nascosti nativi:** Richiesta di informazioni `.onion` domini sono reindirizzati a `127.0.0.1:5350`, dove Tor genera dinamicamente una mappatura IP virtuale nel `10.192.0.0/10` subnetwork con `AutomapHostsOnResolve 1`.
* **Zero Disk Scrive:** La direttiva `AvoidDiskWrites 1` impedisce a Tor di registrare attività disco, massimizzando la resistenza all'analisi forense.

### 5. Tappo di spinta adatto e sicuro (`Snort 2.9.x Win64`)
* Servizio NSSM `SnortIDS` con modalità passiva e con **Npcap** (`checksum_mode: none`) e con `WinDivert64.sys` senza interferire con la porta `53`.
* Evalúa **55 regole locali** (`config/local.rules`, `SID 1000001` – `1000112`: domini di monitoraggio, Ping LAN ICMP, Scansioni Nmap, SSH `:22` PIL `:3389` Perdita DNS `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS e attacchi WPAD).
* `scripts/snort-notify.ps1` monitora `C:\Snort\log\alert.ids` sotto l'account `SERVICIO LOCAL` (`S-1-5-19`), figura URL di entropia alta / argomento `ntfy` con **DPAPI (`LocalMachine`)**, ips interni sanitiza e notifiche limite di emissione tramite Tor SOCKS5.

### 6. Anti-Tampering, Watchdog e Analyzer (`v2.2.x`) cape
* **Secret DPAPI e collettore:** `protect-env-secrets.ps1` figura le chiavi sensibili per `config/.env` `integrity-check.ps1` verifica le firme SHA-256 e Authenticode.
* **Monitoraggio multilivello:** `watchdog.ps1`, `watchdog-guard.ps1` e `fortress-analyzer.ps1` (1-minuto ciclo con rotazione automatica e controllo di `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Firewall:** blocco esplicito di DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) e Ips DoH (`443`), coordinato con Linux `nftables-fortress.sh`.

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
