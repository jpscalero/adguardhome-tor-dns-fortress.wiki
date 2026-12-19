# Architektura i przepływ danych 🏛️

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** `snort-notify.ps1` - zamknięty przez Tor, zabezpieczony z faktycznie tolerowaną sondą UDP (6,5 s + reattemps), 55 zasad Snort, mutex watch dog / `Snort_Health` i in- despective defense with SHA- 256 check at the installer. [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Sekcja ostrożnie określa cykl życiowy konsultacji DNS i sposób, w jaki pakiety sieciowe przekraczają każdą z warstw obronnych twierdzy.

---

## 🔄 Prośba DNS Cykl życia

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplikacja / przeglądarka
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ Cache RAM optymistyczny
    participant AI as 🤖 Strażnik AI (Gemini przez Tor)
    participant Bridge as 🔐 Most DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Węzły wyjściowe Tor
    participant Upstream as 🌍 Neutralny DoH (Quad9 / Cloudflare)

    App->>AGH: Zapytanie DNS UDP (np. github.com lub usługa.onion)
    alt Domena .onion (usługa ukryta Dark Web)
        AGH->>TorDNS: Kieruje zapytanie do 127.0.0.1:5350
        TorDNS-->>AGH: Zwraca syntetyczny wirtualny adres IP (10.192.0.0/10)
        AGH-->>App: Zwraca zmapowany wirtualny adres IP do anonimowego przeglądania
    else Domena w cache RAM
        AGH->>Cache: Wyszukiwanie w pamięci
        Cache-->>AGH: Ważny rekord A/HTTPS
        AGH-->>App: Natychmiastowa odpowiedź (0 ms)
        Note over AGH,Upstream: Jeśli TTL wygasł, odświeża w tle przez Tor
    else Nowa domena (poza cache)
        AGH->>AI: Inspekcja heurystyczna i filtrowanie list blokujących
        alt Domena złośliwa / DGA / telemetria
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Zablokowany)
        else Domena legalna
            AGH->>Bridge: Lokalne zapytanie DoH lub rekurencyjny Unbound (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Lokalny strumień TCP do węzłów strażniczych Tor
            GDPI->>TorExit: Omijanie DPI w jądrze (fragmentacja SNI / TCP)
            TorExit->>Upstream: Wysyła zaszyfrowane zapytanie DoH
            Upstream-->>TorExit: Odpowiedź DoH z podpisem DNSSEC
            TorExit-->>TorSocks: Powrót przez obwód 3 przeskoków
            TorSocks-->>Bridge: Zweryfikowana odpowiedź
            Bridge-->>AGH: Zwraca czystą odpowiedź
            AGH->>Cache: Zapisuje w RAM (32 MB / optymistyczny TTL)
            AGH-->>App: Dostarcza zweryfikowany adres IP do urządzenia
        end
    end

    Note over GDPI,Snort: Pasywna warstwa Npcap (bez zakłócania WinDivert ani portu 53)
    Snort-->>Snort: Wykrywa skany Nmap, SSH/RDP, WPAD i wycieki :53/:853
    Snort->>TorSocks: Wysyła oczyszczone powiadomienia ntfy DPAPI (snort-notify.ps1)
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
* Wszelkie wcześniejsze żądania podróżują domyślnie przez lokalny most **DoH / Tor (`127.0.0.1:5336`)**na `socks5://127.0.0.1:9050`, bez unikalnego `User-Agent`, z**EDNS0 uderzając RFC 8467**(128 bloków bajtowych) i SOCKS5 rotacja referencji co 10 minut (`IsolateSOCKSAuth`). Opcjonalnie profil `privacy` przekazuje ośrodek**Unbound (`127.0.0.1:5335`)**.
* Izolacja **uwierzytelniona:** z `IsolateDestAddr IsolateDestPort` i `CookieAuthentication 1` w `ControlPort 9051`, każdy rozrusznik DoH wykorzystuje niezależny obwód Tor i lokalne konsultacje monitorujące są ograniczone.
* **Rezolucja Native Hidden Services:** Pytania `.onion` domeny są przekierowywane do `127.0.0.1:5350`, gdzie Tor dynamicznie generuje wirtualne mapowanie IP w `10.192.0.0/10` podsieć `AutomapHostsOnResolve 1`.
* **Zero Disk Writes:** W `AvoidDiskWrites 1` Dyrektywa uniemożliwia Tor rejestrowanie aktywności dysku, maksymalizując odporność na analizę sądową.

### 5. Odpowiednia i bezpieczna peleryna (`Snort 2.9.x Win64`)
* Usługa NSSM `SnortIDS` z trybem pasywnym i **Npcap** (`checksum_mode: none`) oraz `WinDivert64.sys` bez ingerencji w port `53`.
* Evalúa **55 lokalnych zasad** (`config/local.rules`, `SID 1000001` - `1000112`: monitoring domen, ICMP LAN pings, Nmap scann, SSH `:22` RDP `:3389` DNS wyciek `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS i atakuje WPAD).
* `scripts/snort-notify.ps1` monitoruje `C:\Snort\log\alert.ids` pod kontem `SERVICIO LOCAL` (`S-1-5-19`), figuruje na wysokim poziomie entropii URL / temat `ntfy` z **DPAPI (`LocalMachine`)**, wewnętrznych iPs i wydawania ograniczonych powiadomień za pośrednictwem Tor SOCKS5.

### 6. Peleryna antymanipulacyjna, Watchdog i Analyzer (`v2.2.x`)
* **Tajemnica DPAPI i kolektor:** `protect-env-secrets.ps1` figuruje wrażliwe klawisze do `config/.env` `integrity-check.ps1` weryfikuje SHA- 256 i Authenticode Podpisy.
* **Monitorowanie wielopoziomowe:** `watchdog.ps1`, `watchdog-guard.ps1` i `fortress-analyzer.ps1` (1-minutowy cykl z automatycznym obrotem i sprawdzianem `SnortIDS` + `alert.ids`).
* **Przeciw-bypass WFP / Firewall:** wyraźna blokada DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) oraz publiczne Ips DoH (`443`), koordynowany z Linuksem `nftables-fortress.sh`.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
