# Architecture 🏛️ et flux de données

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Mise à jour v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-fermé via Tor, Failsecure avec réelle sonde UDP tolérée (6,5 s + réattaques), 55 règles de snort, chien de montre mutex / `Snort_Health` et défense en profondeur avec contrôle SHA-256 à l'installateur. Langues [Langues](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La section indique soigneusement le cycle de vie d'une consultation DNS et comment les paquets réseau traversent chacune des couches défensives de la forteresse.

---

## 🔄 A DNS demande cycle de vie

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Application / navigateur
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ Cache RAM optimiste
    participant AI as 🤖 Sentinelle IA (Gemini via Tor)
    participant Bridge as 🔐 Pont DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nœuds de sortie Tor
    participant Upstream as 🌍 DoH neutre (Quad9 / Cloudflare)

    App->>AGH: Requête DNS UDP (ex. github.com ou service.onion)
    alt Domaine .onion (service caché du Dark Web)
        AGH->>TorDNS: Route la requête vers 127.0.0.1:5350
        TorDNS-->>AGH: Retourne une IP virtuelle synthétique (10.192.0.0/10)
        AGH-->>App: Retourne l'IP virtuelle mappée pour une navigation anonyme
    else Domaine dans le cache RAM
        AGH->>Cache: Recherche en mémoire
        Cache-->>AGH: Enregistrement A/HTTPS valide
        AGH-->>App: Réponse instantanée (0 ms)
        Note over AGH,Upstream: Si le TTL a expiré, rafraîchit en arrière-plan via Tor
    else Nouveau domaine (hors cache)
        AGH->>AI: Inspection heuristique et filtrage par listes de blocage
        alt Domaine malveillant / DGA / télémétrie
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqué)
        else Domaine légitime
            AGH->>Bridge: Requête DoH locale ou Unbound récursif (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flux TCP local vers les nœuds de garde Tor
            GDPI->>TorExit: Évitement DPI noyau (fragmentation SNI / TCP)
            TorExit->>Upstream: Transmet la requête DoH chiffrée
            Upstream-->>TorExit: Réponse DoH avec signature DNSSEC
            TorExit-->>TorSocks: Retour par le circuit à 3 sauts
            TorSocks-->>Bridge: Réponse vérifiée
            Bridge-->>AGH: Retourne une réponse propre
            AGH->>Cache: Stocke en RAM (32 Mo / TTL optimiste)
            AGH-->>App: Livre l'adresse IP vérifiée au client
        end
    end

    Note over GDPI,Snort: Couche Npcap passive (sans gêner WinDivert ni le port 53)
    Snort-->>Snort: Détecte les scans Nmap, SSH/RDP, WPAD et les fuites :53/:853
    Snort->>TorSocks: Envoie des alertes ntfy DPAPI assainies (snort-notify.ps1)
```

---

## Caps défensifs et fins 🛡️

### 1. Unité de réception locale (Socket Reliant Explicit)
* **Prises:** `127.0.0.1:53` et `::1:53` (UDP et TCP) plus IPv4 local de l'interface active.
* **Sous-réseau client de fraisage d'EDNS:** Roast Fitted (`edns_client_subnet.enabled: false`). Aucune donnée sur l'emplacement géographique ou le sous-réseau du client n'est injectée dans la consultation.
* Blocage **AAAA:** empêche les fuites de circulation dans les tunnels IPv6 non chiffrés.
* Réseau **Synchronisation dynamique:** Le Watchdog détecte automatiquement les modifications IP au WiFi ou au DHCP et reconfigure les ports de liaison pour assurer une disponibilité continue.

### 2. Couche d'inspection heuristique et IA (`ai_dns_guard.js`)
* Surveillance en temps réel avec `ai_dns_guard.js`.
* Analyse de variance temporaire pour détecter les balises Trojan (C2 Beatoning).
* Détection de l'entropie dans le domaine enregistré (*Apex Domain*) pour neutraliser la DGA sans faux positif sur les plateformes cloud.
* Validation du contexte à l'aide d'appels téléphoniques vers l'API Gemini de Google via Tor SOCKS5 (`AI_USE_TOR=1`, *non fermée*).

### 3. Couche d'évacuation au niveau du noyau (GoodbyeDPI)
* En utilisant le pilote `WinDivert.sys`, sélectionnez les paquets TCP sortants vers les nœuds de garde **de Tor (nom du serveur**).
* Les systèmes passifs de censure IPS de l'IPS sont incapables de reconstruire le paquet fragmenté et de permettre la connexion.

### 4. Remplissage, évacuation et couche de transport anonyme (`doh-tor-bridge.js`, Unbound et Tor)
* Toute demande en amont voyage par défaut à travers le pont local **DoH / Tor (`127.0.0.1:5336`)**sur `socks5://127.0.0.1:9050`, sans `User-Agent` unique, avec**EDNS0 pilonnant RFC 8467**(128 blocs d'octets) et SOCKS5 identifie la rotation toutes les 10 minutes (`IsolateSOCKSAuth`). En option, le profil `privacy` délègue le recours à**Unbound (`127.0.0.1:5335`)**.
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
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
