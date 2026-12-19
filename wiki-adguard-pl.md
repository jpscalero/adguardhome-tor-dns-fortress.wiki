# 🛡️ Master Manual of DNS Fortress: AdGuard Home + Tor + Anti- DPI + Żyto A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** zweryfikowany instalator SHA- 256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` niesprawnie zamknięty przez Tor, tolerowany z prawdziwą sondą UDP, 55 Snort + `GESTOR_SNORT.cmd` zasad, CLI- wolne tajemnice i 12 języków. · [Languages](Idiomas-pl) · [Installation Guide](Guia-de-Instalacion-pl)


> **Techniczny przewodnik po operacjach**
> **Projekt:** `adguardhome-tor-dns-fortress`
> **Autor:** [Jpscalero](https://github.com/jpscalero)
> **Reference Environment:** Windows 11 / 10 Pro / Enterprise (x64)
> **Licencja:** MIT

---

## 📑 Spis treści
1. [Ogólna wizja i filozofia projektowania](#1-ogólna-wizja-i-filozofia-projektowania)
2. [Zagrożenie i model wektorowy Łagodzenie](#2-zagrożenie-zakłócone-i-model-wektorowy)
3. Metodologia [i diagram architektury wielowarstwowej](#3-metodologia-i-diagram-architektury-multicapa)
4. [Głęboka analiza komponentów](#4-głęboka-analiza-składników)
   * 4.1. Silnik podstawowy AdGuard Home
   * 4.2. Palec (SOCKS5 + DNS.ion)
   * 4.3. Silnik anty- DPI Evasion (GoodbyeDPI / WinDivert)
   * 4.4. Żyto (`ai_dns_guard.js`)
   * 4.5. Generator hałasu (`decoy_dns.js`)
   * 4.6. Self- Reparation Watchdog (`watchdog.ps1`)
   * 4.7. Zobowiązania IRS i wpisy dotyczące bezpieczeństwa (`Snort 2.9.x Win64 + Npcap`)
5. [Rozwiązanie porwania portu 53 w systemie Windows 11 (`ipnathlp.dll`)](#5-emerytura-portu-53-w-systemie-windows-11-ipnathlpdll)
6. [Deployment and Installation Guide krok po kroku](#6-deployment-i-montaż-przewodnik-krok-po-kroku)
7. Konfiguracja klienta i nawigacja [(Brave, Chrome, Firefox)](#7-ustawienia-klienta-i-nawigacji-brave-chrome-firefox)
8. Wydajność [i Optymista Caché](#8-wydajność-i-optymalizacja-caché-optymalizacja)
9. [Vivo Weryfikacja i Diagnoza Suite](#9-vire-weryfikacja-i-diagnoza-suite)
10. Utrzymanie [, kopie bezpieczeństwa i odzyskiwanie](#10-kopie-konserwacji-bezpieczeństwa-i-odzysku)
11. [Rozwiązanie problemu Matrix (Rozwiązywanie problemów)](#11-rozwiązanie-problemu-matrix-rozwiązywanie-problemów)

---

## 1. Ogólna wizja i filozofia projektowania

System **AdGuard Home + Tor DNS Forteca prywatności**jest lokalną stacją obronną perymetralną przeznaczoną do przekształcenia dowolnej stacji roboczej Windows w węzeł**odporność na masowy nadzór**,**brak telemetrii**,**Wypełnianie całkowitej cenzury przez IAPA**oraz**proaktywna ochrona przed zagrożeniami poprzez sztuczną inteligencję**.

W przeciwieństwie do tradycyjnych ustawień DNS, w których wnioski są ślepo przekazywane decydentom publicznym z dużych korporacji (Cloudflare, Google) lub samemu operatorowi telekomunikacyjnemu (IAPA):
* **Zero Trust at Operator:** IAPA przygląda się tylko ruchowi TCP / UDP, którego nie da się rozróżnić i zaszyfrować do sieci Tor. Nie można odczytać jakie nazwy domeny konsultacje, o której godzinie i jak często.
* **Zero Fited by Upstream Resoluver: Serwery** Final DNS (Quad9, Cloudfrare lub rekursywna rozdzielczość przy użyciu Unbound) otrzymują żądania, które pojawiają się z odległych lub odizolowanych obwodów węzłów wyjściowych Tor. Nikt nie zna twojego prawdziwego adresu IP.
* **Zero Fugas według metatów (ECS):** Nagłówek klienta *EDNS* (ECS) jest całkowicie okaleczony. Twoja podsieć nigdy nie była włączona do konsultacji.
* **Ekstremalna odporność w 0 ms:** Dzięki optymistycznej pamięci podręcznej pamięci RAM (32 MB / > 100.000 logów), użytkownicy poruszają się z prędkością 0 ms przy powtarzających się konsultacjach, podczas gdy forteca aktualizuje logi w tle.

---

## 2. Zagrożenie zakłócone i model wektorowy

| Wektor zagrożenia | Tradycyjny mechanizm ataku | Łagodzenie Wdrożone w forcie |
| :--- | :--- | :--- |
| **Klejnot IAPA /**Zatrzymanie danych | Pasywna rejestracja konsultacji DNS UDP w formacie płaskim (port 53) i metadanych nawigacyjnych. |**Tunel SOCKS5**: W DoH konsultacje podróż przez 3 skoki zjonizowane. Dla IAPA, lokalny ruch DNS nie istnieje. |
| **Deep Package Inspection (DPI)** | Analiza stanu lub ISP SNI (*Server Name Indication*) i porwania RST. | **GoodbyeDPI + WinDivert**: Rozdrobnienie TCP na poziomie jądra, przechylanie pakietów SYN / ACK i fałszerstwo nagłówka hosta. |
| **Fished by**Traffic Correlation | Statystyczne modele czasowe łączące działalność sieciową z tożsamością osobistą. |**Decoy DNS Whitewashing**: Nieobjawowe ciągłe generowanie hałasu DNS do źródeł akademickich *jitter* randomizowane od 20 do 55 sekund. |
| **OpenDGA i złe tunele DNS**| Troyany, które generują losowe domeny o wysokim porządku, aby przeskoczyć czarną listę. |**Sentinel AI (Entropia Shannon)**: Heurystyczne wykrywanie domen DGA z $H (X) > $3.8 i natychmiastowe prewencyjne wygnanie z `NXDOMAIN`. |
| **Balizas C2 (Command & Control)** | złośliwe implanty emitujące *nadajniki regularne* w regularnych odstępach czasu. | **Sentinel AI (tymczasowa analiza wariancji)**: Standardowe obliczenia odchylenia ($\ sigma < 400\ tekst {ms} $) w odstępach czasu konsultacji. |
| **Portowanie portu 53 przez Windows 11**| Usługa `SharedAccess` (ICS / Hyper- V) blokuje port 53 dla AdGuard Home. |**Wstrzyknięcie do `IcsDnsEnabled = 0`** Record: Dezaktywacja proxy DNS w `ipnathlp.dll` i przypisanie gniazda wyraźnego. |
| **Podrabianie i podrabianie**| Uszkodzone odpowiedzi DNS (DNS Spoofing / man- in- the- Middle). |**DNSSEC Zamknięte + Równoległe DoH**: Kryptograficzne walidacja RRSIG i wielowymiarowej rozdzielczości konkurencyjnej |

---

## 3. Metodologia i diagram architektury Multicapa

```mermaid
flowchart TD
    subgraph Host ["💻 Lokalny host (Windows 11)"]
        Browser["🌐 Przeglądarka (Brave / Chrome / Firefox)"]
        Decoy["🎲 Szum DNS wabika (decoy_dns.js)"]
        Apps["📦 Aplikacje systemowe"]

        Browser -->|Zapytanie UDP/TCP 0 ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Jitter ruchu wabika 20-55 s| AGH
        Apps -->|Zapytanie UDP/TCP 0 ms| AGH

        subgraph LocalDefense ["🧠 Lokalne moduły obrony"]
            Centinela["🤖 Strażnik AI (ai_dns_guard.js)<br/>• Entropia DGA Shannona<br/>• Wykrywanie beaconów C2<br/>• Wstrzykiwanie reguł NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Skanowanie Nmap, SSH, RDP<br/>• Wycieki DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Samonaprawiający watchdog (watchdog.ps1)<br/>• Monitor usług (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitraż portu 53"]
            Cache["⚡ Optymistyczny cache RAM<br/>• 32 MB RAM (~100 tys. wpisów)<br/>• Optymistyczny TTL 1 min - 24 h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Monitoruje i naprawia automatycznie| AGH
        Watchdog -.->|Monitoruje i naprawia automatycznie| TorProxy
        Watchdog -.->|Monitoruje i naprawia automatycznie| GDPI
        Watchdog -.->|Monitoruje i naprawia automatycznie| Snort
        Snort -->|Powiadomienia DPAPI przez SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Warstwa antyinspekcji (przestrzeń jądra)"]
        GDPI["⚡ GoodbyeDPI (WinDivert64.sys)<br/>• Segmentacja TCP pakietów SNI<br/>• Fałszywy nagłówek Host<br/>• Zaciemnianie SNI"]
    end

    subgraph AnonymityLayer ["🧅 Warstwa anonimizacji (sieć Tor)"]
        DoHBridge["🔌 Most DoH/Tor (127.0.0.1:5336)"]
        TorProxy["🧅 Brama Tor SOCKS5 (127.0.0.1:9050)"]
        OnionDNS["🧅 Natywny resolver DNS Tor (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Sieć zewnętrzna (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 główny + zapasowy Cloudflare przez Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare)<br/>• EDNS0 Padding + zweryfikowany DNSSEC"]
        OnionNet["🧅 Sieć Tor (usługi ukryte .onion)"]
    end

    AGH -->|Pętla DNS 5336| DoHBridge
    DoHBridge -->|SOCKS5 9050| TorProxy
    AGH -->|Zapytania .onion| OnionDNS
    TorProxy -->|Zaszyfrowany tunel 3 przeskoków| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Głęboka analiza składników

### 4.1. Silnik podstawowy AdGuard Home
AdGuard Home pełni rolę koordynującego mózgu architektury:
* Profil domyślny **(`tor`) + Profile przełączalne:** AdGuard Home rozwiązuje problem z lokalnym mostem `127.0.0.1:5336` (`doh-tor-bridge.js`, HTTP / 2 powyżej Tor SOCKS5 do pierwotnego Quad9 i CloudFlare z *EDNS0 uderzając* RFC 8467 i DNSSEC walidacji). Opcjonalnie `scripts/apply-dns-profile.ps1 -Profile privacy` zmienia własnego rekursora **Unbound** (`127.0.0.1:5335`).
* **Metodates Milling EDNS:** z `edns_client_subnet.enabled = false`, informacje geograficzne użytkownika nigdy nie podróżuje w górę rzeki.
* **Aktywny AAAA (`aaaa_disabled: true`) blokada:** W systemach, w których łączność IPv6 jest niekonsekwentnie obsługiwana przez IAPA lub VPN, wyłączenie odpowiedzi AAAA neutralizuje przecieki DNS do IPv6 (*Wyciek IPv6*).
* **Blokowanie TLDS:** Są automatycznie odrzucane przez domeny `$deny` ukończone w `.zip` i `.mov`, aby zapobiec *autograf phishing* i wykonywania złośliwych plików.

### 4.2. Most DoH nad Tor (SOCKS5 + DNS.ion)
*  **Dlaczego nie? `http_proxy` bezpośrednio dla DNS:**W AdGuard Home `http_proxy: socks5://127.0.0.1:9050` obejmuje tylko klienta zarządzania HTTP (pobieranie list / aktualizacji); `dnsproxy` Nie mogę znieść `socks5://` jako DNS. Dlatego wszystkie standardowe pytania podróżują**`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** z obrotem `IsolateSOCKSAuth`.
* **Rozdzielczość domeny rodzimej `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Każda próba ukrytej rozdzielczości usługi `.onion` jest skierowana bezpośrednio i wyłącznie do wewnętrznego rozwiązania Tor w porcie `5350`, co umożliwia przejrzysty dostęp do usług sieci jonowej z obsługiwanych aplikacji.

### 4.3. Silnik anty- DPI Evasion (GoodbyeDPI / WinDivert)
GoodbyeDPI działa na poziomie jądra za pomocą sterownika `WinDivert.sys`. Jego celem jest przechwycenie i modyfikacja ruchu wyjazdowego przed dotknięciem fizycznej karty sieciowej:
1. **Segmentacja pakietu SSI:** Podziel początkowy pakiet TLS Clientello na dwie części przy dokładnym limicie, w którym zaczyna się nagłówek wskazania nazwy serwera. Głęboki monitoring zapory (DPI) mają nadzieję zobaczyć nazwę domeny w jednym pakiecie. Kiedy stają się rozdrobnione, pasywni analitycy nie odbudują przepływu i nie pozwalają na przejście połączenia bez blokowania ich.
2. **Wstrzyknięcie fałszywej głowy gospodarza w płaskim HTTP:** dodaje nagłówek z dodatkową przestrzenią oznaczającą listy blokujące dostawców Internetu.

### 4.4. Żyto (`ai_dns_guard.js`)
Niezależny agent wywiadu i reagowania napisany w Node.js, który monitoruje rejestrację wydarzeń w czasie rzeczywistym:
* **Detection of DGA (Domain Generation Algorithms) przy użyciu Entropii Shannon:**
Oblicza poziom niepewności informacji w nazwie domeny:
$H (X) = -\ sum _ {i = 1} ^ {n} P (x _ i)\ log _ 2 P (x _ i) $
Gdzie $P (x _ i) $jest częstotliwość znaków $x _ i $na etykiecie domeny. Jeśli entropia przekracza krytyczny próg ($H (X) > $3.8), a długość wynosi ponad 12 znaków (typowych dla rodzin Ransomware, takich jak Locky, CryptoLocker lub Necurs), Sentinel natychmiast wprowadza dynamiczną zasadę blokowania:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Wykrywanie świateł okresowych C2:**
Śledź ostatnie 10 znaczników czasu dla każdej domeny. Jeśli domena ma średni zakres $\ bar {t} < 30\ text {s} $i odchylenie standardowe $\ sigma < 400\ text {ms} $, klasyfikuje wzór jako automatyczną komunikację sygnalizacyjną i odcina połączenie o 0 ms.

### 4.5. Generator hałasu (`decoy_dns.js`)
* Emituje syntetyczny i randomizowany ruch DNS do ponad 40 domen o wysokiej reputacji (międzynarodowe uniwersytety: MIT, Stanford, Oxford, Cambridge Science Repositories: CERN, ArXiv, Wikipedia, Gutenberg i standard Internetu: IETF, W3C, IANA, EFR).
* Używa algorytmu **Jitter Dynamic Gaussian**, który waha się od 20 000 ms do 55 000 ms, niszcząc możliwość, że obserwator zewnętrzny zbuduje wykres aktywności użytkownika lub dedukcji, gdy użytkownik jest aktywny lub nieobecny ze swojego komputera.

### 4.6. Self- Reparation Watchdog (`watchdog.ps1`)
Proces ciągłego monitorowania pętli prowadzony na koncie `NT AUTHORITY\SYSTEM`:
1. Sprawdzić co 15 sekund gotowość portu SOCKS5 Tor (`127.0.0.1:9050`). Jeśli zostaną znalezione dwa kolejne wyroki, ponownie uruchom usługę `tor` siłą.
2. Prowadzi życiowe konsultacje próbne z AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Jeśli nie otrzymasz odpowiedzi, zresetuj `AdGuardHome`.
3. Aktywne monitorowanie portu `53 UDP`. Jeśli zauważysz, że `svchost.exe` lub inny proces systemowy próbował przejąć port 53, zneutralizuje proces podprzestrzenny i resuscytuje gniazdo dla AdGuard Home.
4. Utrzymuje `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` i, jeśli Snort jest zainstalowany, monitoruje usługę NSSM `SnortIDS`, wzrost / istnienie `C:\Snort\log\alert.ids` i zegarek `Snort_Notify_Watcher`.

### 4.7. Zobowiązania IRS i wpisy dotyczące bezpieczeństwa (`Snort 2.9.x Win64 + Npcap`)
*  **Native partnership:**`scripts/setup-snort.ps1` rozmieszczenie**Snort 2.9.x Win64**w trybie pasywnym o adapterze fizycznym LAN**Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), współistnienie bez konfliktu z `WinDivert64.sys` (`GoodbyeDPI`) oraz z automatycznym odchyleniem od Winphoud x86 do `legacy-x86-winpcap-bak\`.
* **55 lokalnych zasad (`config/local.rules`):** Wykrywają dostęp do monitorowanych domen, Ping CRI w LAN, skanowanie Nmap (SYN / FIN / XMAS / NULL / Payload), próby SSH (`:22`) i RDP (`:3389`), wyciek DNS (`:53`) / DoT (`:853`), ruch `mDNS` / `LLMNR` / `NBT-NS` i ataki `WPAD`.
* **Powiadomienia `ntfy` DPAPI przez Tor (`scripts/snort-notify.ps1`) i rotacji (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` zgodnie z minimalnymi uprawnieniami (`S-1-5-19`), rysunek URL / temat z DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), oczyszcza wewnętrzne ipy i obraca skompresowane logowanie na `C:\Snort\log\archive\`. Kompletny przewodnik po [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-pl).

---

## 5. Emerytura portu 53 w systemie Windows 11 (`ipnathlp.dll`)

### Diagnoza kryminalna
W systemie Windows 11 i Windows 10, jednocześnie umożliwiając takie komponenty jak **Hyper- V**,**WSL2**i**Mobile Wireless Coverage**, system operacyjny generuje wirtualne adaptery sieciowe (takie jak `vEthernet (Default Switch)`).

Aby zapewnić łączność z tymi wirtualnymi adapterami, system Windows uruchamia usługę **`SharedAccess` (**). Odpowiedzialna biblioteka (`C:\Windows\System32\ipnathlp.dll`) zawiera archaiczny serwer proxy DNS, który łączy się z `0.0.0.0:53 UDP` za pomocą flagi gniazda `SO_EXCLUSIVEADDRUSE`.

To stwarza dwa katastrofalne problemy dla lokalnego serwera DNS:
1. Blok **Link dla AdGuard Home:** AdGuard Home nie może otworzyć `127.0.0.1:53` i `0.0.0.0:53`, ponieważ Windows odmawia im dostępu (`WSAEACCES` / Error 10013). AdGuard Home pozostaje pozbawiony możliwości słuchania tylko w IPv6 (`[::]:53`).
2. **Navigation Falling (`DNS_PROBE_POSSIBLE`):** Kiedy przeglądarka (Brave, Chrome) wysyła pytania IPv4, wpadają do proxy DNS `SharedAccess`. Ponieważ ten komponent systemu Windows nie rozumie nowoczesnego `HTTPS` (Typ 65) i asynchronicznej rozdzielczości Chromium, żądania są wieszane cicho, prowadząc do błędu `DNS_PROBE_POSSIBLE`.

### Rozwiązanie "Bezpieczne bez dotyku" (`ipnathlp.dll`)
Za pomocą analizy łańcuchów binarnych `ipnathlp.dll` zidentyfikowano natywny klucz rejestracyjny systemu Windows 11: **`IcsDnsEnabled`**. `ServiceDll` nie jest modyfikowany ani renombra.

Podczas stosowania następujących poleceń do wysokiej wartości PowerShell, proxy systemu Windows DNS będą trwale wyłączone bez wpływu na pliki chronione systemem:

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

Po zastosowaniu tej metody port 53 jest wolny do 100%, tak aby AdGuard Home łączył się wyłącznie z:
* `127.0.0.1:53` (UDP i TCP)
* `::1:53` (UDP i TCP)

---

## 6. Deployment i Montaż Przewodnik krok po kroku

### Etap 1: Repozytorium klonowania
Otwórz PowerShell jako **Administrator** i klon projektu:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Etap 2: Uruchom automatyczną instalację
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
Instalator działa odpowiednio:
1. Neutralizacja `SharedAccess` w rejestracji (bez zmiany `ServiceDll`).
2. Kopia opancerzonej konfiguracji `C:\AdGuardHome\AdGuardHome.yaml`.
3. Wdrożenie skryptów `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` i `decoy_dns.js`.
4. Powiązanie aktywowanych adapterów bezpętlowych z `127.0.0.1` (`::1` tylko w przypadku aktywacji IPv6) i szyfrem DPAPI z `config\.env`.
5. Rejestracja zaplanowanych zadań (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) oraz, jeśli wskazuje `-IncludeSnort`, pełna integracja **Snort ids** (`scripts\setup-snort.ps1`).
6. Zakupiony system DNS cache (`Clear-DnsClientCache`) i uruchomić **28** kontroli.

---

## 7. Ustawienia klienta i nawigacji (Brave, Chrome, Firefox)

### Dla nawigacji Chromium (Brave, Google Chrome, Microsoft Edge)
1. **Unikaj DoH wewnętrznie wymuszone na IPS numeryczne:**
Chrom ściśle potwierdza certyfikaty SSL przy użyciu DNS- Over- HTTPS bezpośrednio. Aby jak najlepiej wykorzystać gazociąg Tor twierdzy w 0 ms:
   * Przejdź do: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * W **za pomocą**bezpiecznej sekcji DNS, wybierz**"z aktualnym dostawcą usług"** (lub usunąć go do wyraźnego użycia `127.0.0.1` OS).
2. **Zaszyfrowany Klient Hello (ECH):**
Brave i Chrome mają wsparcie ECH. Po rozwiązaniu przez AdGuard Home żądań HTTPS (Typ 65) z parametrami serwera wyższego, przeglądarka automatycznie będzie negocjować ECH z obsługiwanymi witrynami (takimi jak CloudFlare i GitHub), szyfrować SNI w uścisku dłoni TLS.
3. **Ożywić przeglądarkę:**
Po instalacji twierdzy, to **fundamentalne** zresetować cały proces przeglądarki (`brave://restart` lub `chrome://restart`) opróżnić narzędzia pamięciowo-klikowanych gniazd.

---

## 8. Wydajność i optymalizacja Caché Optymalizacja

Wspólnym problemem konsultacji DNS w całej sieci Tor jest opóźnienie (150 ms - 400 ms na 3 obwód skoku). Architektura ta rozwiązuje wpływ na nawigację stosując strategię pamięci podręcznej **na dwóch poziomach**:

1. **Hojny rozmiar cache:** `cache_size: 33554432` (32 Megabajty w pamięci RAM, wystarczające do zachowania ponad 100.000 nazw domen).
2. **Caché Optimma (`cache_optimistic: true`):**
Po wygaśnięciu TTL z wcześniej konsultowanej domeny, AdGuard Home **dostarcza natychmiastową odpowiedź na 0 m** do przeglądarki z pamięci i, w tle, wysyła zapytanie przez Tor, aby odnowić rejestr. Użytkownik nigdy nie dostrzega opóźnienia obwodu Tor.
3. Minimum TTL **(`cache_ttl_min: 300`):**
Uniemożliwia mikroskopowe TT (30 sekund) wymuszanie niepotrzebnych powtarzanych rozdzielczości.

---

## 9. Vire Weryfikacja i Diagnoza Suite

Repozytorium zawiera zintegrowane narzędzie monitorowania `scripts\test_fortress.ps1`. Zrób to w każdej chwili:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Wyniki badania referencyjnego:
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

Aby niezależnie potwierdzić, że nie ma wycieków, mylących cache lub zatrzymanych usług (negatywne anty-`8.8.8.8` / `853`, `dnssec-failed.org`, rzeczywiste IP Tor, wzrost bajtów `alert.ids`, destrukcyjny odzysk `Stop-Service` i integralność **[Checks](Verificacion-Cero-Confianza-y-Auditorias-pl)**.

---

## 10. Kopie konserwacji, bezpieczeństwa i odzysku

### Szybka kopia bezpieczeństwa
Uruchom z PowerShell, aby utworzyć kopię zapasową konfiguracji i zasad:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Weryfikacja dzienników czasu rzeczywistego
* Strażnik **Dziennik:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Dziennik Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log z ruchu miejsc:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Ostrzeżenia dotyczące bezpieczeństwa i obserwacji:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Rozwiązanie problemu Matrix (Rozwiązywanie problemów)

| Obserwowane objawy | prawdopodobna przyczyna | Roztwór natychmiastowy |
| :--- | :--- | :--- |
| Przeglądarka wyświetla `DNS_PROBE_POSSIBLE` podczas otwierania sieci. | Przeglądarka posiada otwarte gniazda lub `SharedAccess` przejął port 53. | 1. Biegnij `scripts\test_fortress.ps1`. <br/> 2. Restart przeglądarki za pomocą `brave://restart`. <br/> 3. Czyszczenie pamięci podręcznej Windows `Clear-DnsClientCache`. |
| Port SOCKS5 `9050` daje błąd połączenia. | Usługa Tor jest lub jest obecnie w trakcie aktualizacji do swojego konsensusu sieciowego. | Biegnij `Restart-Service tor -Force` i czekać 5 sekund, aby ustawić wszystkie 3 skoki. |
| AdGuard Home nie zaczyna się od "portu w użyciu". | Inny proces lub usługa Windows próbuje otworzyć port 53. | Uruchom krok 1 `scripts\install_fortress.ps1`, aby przypisać port wyłącznie AdGuard Home. |
| Po włączeniu komputera strony ładują powoli przy pierwszym dostępie. | AdGuard HomeJest zimno, a Tor negocjuje pierwszy. DoH obwody. | Normalny przez pierwsze 60 sekund po starcie. Po wypełnieniu optymistycznego bufora odpowiedzi są dostarczane w 0 ms. |
| Przeglądarka wyświetla `ERR_ADDRESS_INVALID` w dedykowanej usłudze (p. 3) e. `netflix.com`). | Snort jest pasywny i nie blokuje ruchu. AdGuard Home zwraca `0.0.0.0` używając `filtering.blocked_services.ids` lub lokalnej reguły. | Sprawdź `filtering.blocked_services.ids` na `C:\AdGuardHome\AdGuardHome.yaml` (lub panelu internetowego) i uruchom `Clear-DnsClientCache`. |
| `snort.exe -V` lub `SnortIDS` nie powiodło się przez DLLs Winphoud x86 lub Driver Npcap. | Instalator Snort Win64 zostawia DLLs x86 w `C:\Snort\bin\`. | Prowadzi `scripts\setup-snort.ps1` (zdalny DLS x86 i wyzywa `C:\Windows\System32\Npcap` w `PATH` bez dotykania `WinDivert`) i waliduje `COMPROBAR_SNORT.cmd`. |
| Bez Internetu na portalu uniwersyteckim / niewolniczym lub w świetle VPN. | `failsafe-dns.ps1` widzi `127.0.0.1:53` żywy (nie-awaryjny), nadpisuje VPN DNS lub blokuje `:53` / NRPT lub `HaGeZi filter_52` / `GoodbyeDPI` / Tor zderzenie z siecią. | Zastosuj współistnienie (`-Profile censorship` + `tor-bridges.ps1` + wyjątek VPN) lub wyraźną przerwę w zadaniach monitorujących + `failsafe-dns.ps1 -Restore`. Zob. [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-pl). |
| Wszystkie zewnętrzne DNS daje `SERVFAIL` po rozpoczęciu lub zmianie zegarka / hibernacji. | Szybki zegar systemowy (nieprawidłowy DNSSEC / Tor), profil `privacy` z złapanym UDP `:53` lub stare gniazda po Docku / hibernacji. | Zsynchronizowana godzina (`w32tm /resync /force`), powrót do `-Profile tor` jeśli jesteś siecią publiczną, lub zresetować `tor` i `AdGuardHome_Fortress_DoHBridge`. |

---

*Ręczne przygotowanie i konserwacja [Jpscalero](https://github.com/jpscalero). Projekt chroniony na licencji open source MIT.*
