# Architektura i przepływ danych 🏛️

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** `snort-notify.ps1` - zamknięty przez Tor, zabezpieczony z faktycznie tolerowaną sondą UDP (6,5 s + reattemps), 55 zasad Snort, mutex watch dog / `Snort_Health` i in- despective defense with SHA- 256 check at the installer. [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Sekcja ostrożnie określa cykl życiowy konsultacji DNS i sposób, w jaki pakiety sieciowe przekraczają każdą z warstw obronnych twierdzy.

---

## 🔄 Prośba DNS Cykl życia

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

## 🛡️ Kapelusze obronne i celowe

### 1. Lokalna jednostka odbiorcza (Socket Blinding Explicit)
* **Gniazda:** `127.0.0.1:53` oraz `::1:53` (UDP i TCP) plus lokalny IPv4 aktywnego interfejsu.
* **Frezowanie podsieci klienta EDNS (ECS):** Pieczeń (`edns_client_subnet.enabled: false`). W konsultacjach nie wprowadza się żadnych danych dotyczących lokalizacji geograficznej lub podsieci klienta.
* **Blokada AAAA:** zapobiega przeciekom ulicznym przez niezaszyfrowane tunele IPv6.
* **Network Dynamiczna synchronizacja:** Watchdog automatycznie wykrywa zmiany IP w WiFi lub DHCP i rekonfiguruje porty łącza, aby zapewnić stałą dostępność.

### 2. Warstwa inspekcji heurystycznej i IA (`ai_dns_guard.js`)
* Monitorowanie czasu rzeczywistego przy użyciu `ai_dns_guard.js`.
* Tymczasowa analiza wariancji w celu wykrycia nadajników trojańskich (C2 Beatoning).
* Wykrywanie entropii w zarejestrowanej domenie (*Apex Domain*) w celu neutralizacji DGA bez fałszywie dodatniego wyniku na platformach w chmurze.
* Walidacja kontextu za pomocą połączeń telefonicznych do Google Gemini API kierowane przez Tor SOCKS5 (`AI_USE_TOR=1`, *niesprawnie zamknięte*).

### 3. Jądro Poziom warstwy evasion (GoodbyeDPI)
* Korzystanie z `WinDivert.sys` driver, wybierz wychodzące pakiety TCP do Tor *Węzły straży* (*Nazwa serwera*).
* bierne systemy cenzury IPS nie są w stanie odbudować fragmentarycznego pakietu i umożliwić połączenia.

### 4. Wypełnienie, uchylenie i anonimowa warstwa transportowa (`doh-tor-bridge.js`, Unbound i Tor)
* Wszelkie wcześniejsze żądania podróżują domyślnie przez lokalny most **DoH / Tor (`127.0.0.1:5336`)** na `socks5://127.0.0.1:9050`, bez unikalnego `User-Agent`, z **EDNS0 uderzając RFC 8467** (128 bloków bajtowych) i SOCKS5 rotacja referencji co 10 minut (`IsolateSOCKSAuth`). Opcjonalnie profil `privacy` przekazuje ośrodek **Unbound (`127.0.0.1:5335`)**.
* Izolacja **uwierzytelniona:** z `IsolateDestAddr IsolateDestPort` i `CookieAuthentication 1` w `ControlPort 9051`, każdy rozrusznik DoH wykorzystuje niezależny obwód Tor i lokalne konsultacje monitorujące są ograniczone.
* **Rezolucja Native Hidden Services:** Pytania `.onion` domeny są przekierowywane do `127.0.0.1:5350`, gdzie Tor dynamicznie generuje wirtualne mapowanie IP w `10.192.0.0/10` podsieć `AutomapHostsOnResolve 1`.
* **Zero Disk Writes:** W `AvoidDiskWrites 1` Dyrektywa uniemożliwia Tor rejestrowanie aktywności dysku, maksymalizując odporność na analizę sądową.

### 5. Odpowiednia i bezpieczna peleryna (`Snort 2.9.x Win64`)
* Usługa NSSM `SnortIDS` z trybem pasywnym i **Npcap** (`checksum_mode: none`) oraz `WinDivert64.sys` bez ingerencji w port `53`.
* Evalúa **55 lokalnych zasad** (`config/local.rules`, `SID 1000001` - `1000112`: monitoring domen, ICMP LAN pings, Nmap scann, SSH `:22` RDP `:3389` DNS wyciek `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS i atakuje WPAD).
* `scripts/snort-notify.ps1` monitoruje `C:\Snort\log\alert.ids` pod kontem `SERVICIO LOCAL` (`S-1-5-19`), figuruje na wysokim poziomie entropii URL / temat `ntfy` z **DPAPI (`LocalMachine`)**, wewnętrznych iPs i wydawania ograniczonych powiadomień za pośrednictwem Tor SOCKS5.

### 6. Peleryna antymanipulacyjna, Watchdog i Analyzer (`v2.2.x`)
* **Tajemnica DPAPI i kolektor:** `protect-env-secrets.ps1` figuruje wrażliwe klawisze do `config/.env` `integrity-check.ps1` weryfikuje SHA- 256 i Authenticode Podpisy.
* Monitorowanie wielopoziomowe **:** `watchdog.ps1`, `watchdog-guard.ps1` i `fortress-analyzer.ps1` (1-minutowy cykl z automatycznym obrotem i sprawdzianem `SnortIDS` + `alert.ids`).
* **Przeciw-bypass WFP / Firewall:** wyraźna blokada DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) oraz publiczne Ips DoH (`443`), koordynowany z Linuksem `nftables-fortress.sh`.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
