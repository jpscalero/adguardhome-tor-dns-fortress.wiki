# Architecture 🏛️ et flux de données

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Mise à jour v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-fermé via Tor, Failsecure avec réelle sonde UDP tolérée (6,5 s + réattaques), 55 règles de snort, chien de montre mutex / `Snort_Health` et défense en profondeur avec contrôle SHA-256 à l'installateur. Langues [](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La section indique soigneusement le cycle de vie d'une consultation DNS et comment les paquets réseau traversent chacune des couches défensives de la forteresse.

---

## 🔄 A DNS demande cycle de vie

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

## Caps défensifs et fins 🛡️

### 1. Unité de réception locale (Socket Reliant Explicit)
* Prises **:** `127.0.0.1:53` et `::1:53` (UDP et TCP) plus IPv4 local de l'interface active.
* Sous-réseau client de fraisage d'EDNS de **:** Roast Fitted (`edns_client_subnet.enabled: false`). Aucune donnée sur l'emplacement géographique ou le sous-réseau du client n'est injectée dans la consultation.
* Blocage **AAAA:** empêche les fuites de circulation dans les tunnels IPv6 non chiffrés.
* Réseau **Synchronisation dynamique:** Le Watchdog détecte automatiquement les modifications IP au WiFi ou au DHCP et reconfigure les ports de liaison pour assurer une disponibilité continue.

### 2. Couche d'inspection heuristique et IA (`ai_dns_guard.js`)
* Surveillance en temps réel avec `ai_dns_guard.js`.
* Analyse de variance temporaire pour détecter les balises Trojan (C2 Beatoning).
* Détection de l'entropie dans le domaine enregistré (*Apex Domain*) pour neutraliser la DGA sans faux positif sur les plateformes cloud.
* Validation du contexte à l'aide d'appels téléphoniques vers l'API Gemini de Google via Tor SOCKS5 (`AI_USE_TOR=1`, *non fermée*).

### 3. Couche d'évacuation au niveau du noyau (GoodbyeDPI)
* En utilisant le pilote `WinDivert.sys`, sélectionnez les paquets TCP sortants vers les nœuds de garde ** de Tor (nom du serveur **).
* Les systèmes passifs de censure IPS de l'IPS sont incapables de reconstruire le paquet fragmenté et de permettre la connexion.

### 4. Remplissage, évacuation et couche de transport anonyme (`doh-tor-bridge.js`, Unbound et Tor)
* Toute demande en amont voyage par défaut à travers le pont local **DoH / Tor (`127.0.0.1:5336`)** sur `socks5://127.0.0.1:9050`, sans `User-Agent` unique, avec **EDNS0 pilonnant RFC 8467** (128 blocs d'octets) et SOCKS5 identifie la rotation toutes les 10 minutes (`IsolateSOCKSAuth`). En option, le profil `privacy` délègue le recours à **Unbound (`127.0.0.1:5335`)**.
* **Isolation de débit et de contrôle authentifiée:** avec `IsolateDestAddr IsolateDestPort` et `CookieAuthentication 1` à `ControlPort 9051`, chaque résolveur DoH utilise un circuit Tor indépendant et les consultations locales de surveillance sont limitées.
* **Native Hidden Services Résolution:** Les demandes de renseignements vers les domaines `.onion` sont redirigées vers `127.0.0.1:5350`, où Tor génère dynamiquement une cartographie IP virtuelle dans le sous-réseau `10.192.0.0/10` avec `AutomapHostsOnResolve 1`.
* **Zero Disk Writes:** La directive `AvoidDiskWrites 1` empêche Tor d'enregistrer l'activité du disque, maximisant la résistance à l'analyse médico-légale.

### 5. Cape de poussée appropriée et sécurisée (`Snort 2.9.x Win64`)
* Service NSSM `SnortIDS` en mode passif et avec **Npcap** (`checksum_mode: none`) et `WinDivert64.sys` sans interférer avec le port `53`.
* Evalúa **55 règles locales** (`config/local.rules`, `SID 1000001` – `1000112`: domaines de surveillance, Pings LAN ICMP, Nmap scans, SSH `:22` RDP `:3389` DNS fuite `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS et attaques WPAD).
* `scripts/snort-notify.ps1` surveille `C:\Snort\log\alert.ids` sous le compte `SERVICIO LOCAL` (`S-1-5-19`), figure haute entropie URL / sujet `ntfy` avec **DPAPI (`LocalMachine`)**, sanitiza interne ips et émet des notifications à taux limité via Tor SOCKS5.

### 6. Cape anti-taupe, chien de garde et analyseur (`v2.2.x`)
* **Secret DPAPI et multiple:** `protect-env-secrets.ps1` figure les clés sensibles de `config/.env` `integrity-check.ps1` vérifie les signatures SHA-256 et Authenticode.
* **Surveillance à plusieurs niveaux:** `watchdog.ps1`, `watchdog-guard.ps1` et `fortress-analyzer.ps1` (cycle d'une minute avec rotation automatique et contrôle de `SnortIDS` + `alert.ids`).
* **Anti-bypass PAM / Pare-feu:** blocage explicite de DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) et public Ips DoH (`443`), coordonné avec Linux `nftables-fortress.sh`.

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
