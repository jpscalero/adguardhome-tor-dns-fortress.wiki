# Lista 🎯 Negra i Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** up- to- date documentation to v2.2.10 and coverage in 12 languages. Rozszerzone zasady Snort (55) wzmacniają wykrywanie pobrań i C2. [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


W forcie znajduje się zakrzywiony wybór filtrów blokowych łączących ochronę przed intruzyjną reklamą, biometrycznymi nadajnikami / telemetrią oraz, głównie, **Active Threat Intelligence Fees** (malware, phying, botnets C2).

---

## 📋 1. Katalog list zintegrowanych z Plantacją

| Lista / Pasza | Dostawca / opiekun | Podejście do bezpieczeństwa | Ilość aproksu. oraz pytania budżetowe |
| :--- | :--- | :--- | :---: |
| **Filtr DNS AdGuard** | Zespół AdGuard | reklamy, banery telemetryczne i globalna analiza stron internetowych. | ~60.000 |
| Domyślna lista bloków **AdWay** | Wspólnotowe otwarte źródło | Domeny reklamowe i telemetryczne właściwe dla ekosystemów mobilnych i aplikacji. | ~15.000 |
| **OISD Blocklist Small**| Stefan Schilders (OISD) | Retiring list with**zero false** dodatni. Blokuje tor bez naruszania legalnej nawigacji. | ~45.000 |
| **The Big Blocklist** | Trzęsienie ziemi | Kompleksowa konsolidacja serwerów metrycznych, telemetrycznych i inwazyjnych. | ~80.000 |
| **MalawayDomainList** | MalawaseDomainList.com | Adresy i domeny z potwierdzoną aktywnością dystrybucji wyczynów i trojan. | ~1.500 |
| **Fying Army** | Projekt armii filmowej | Aktywne kampanie z kradzieżą kredytów, suplantacją bankową i złośliwym oprogramowaniem bankowym. | ~35.000 |
| **Skanuj blocklistę** | Sprout dandelion | Fałszywe wsparcie techniczne, nielegalne generatory i oszukańcze portale. | ~12.000 |
| **WindowsSpyBlocker (Spy Rules)** | Szaleństwo. | Telemetrie, podstawowe serwery diagnostyczne i diagnostyczne z Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Zaawansowany przewodnik składni filtrowania

Możesz dodać własne zasady do `C:\AdGuardHome\AdGuardHome.yaml` w sekcji `user_rules:` lub bezpośrednio do interfejsu internetowego (`Filtros` > `Reglas personalizadas`):

### A. Podstawowa blokada domeny i poddomeny
```adblock
||tracker.ejemplo.com^
```
* Blokuje `tracker.ejemplo.com` i każdą subdomenę jako `sub.tracker.ejemplo.com`.
* W `^` znak działa jako nazwa końcowa lub ograniczenie portu.

### B. Przepisz na NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Zwraca standardowy kod "nieistniejącej domeny" zamiast odpowiadać za pomocą `0.0.0.0`. Idealny dla kanarków DoH (jak w przypadku Firefox) do wymuszenia systemu DNS.

### C Kompletna blokada TLDS ($denic)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Odmawia rozdzielczości dowolnej domeny w nowych domenach wysokiego poziomu (TLD) często używanych do dopasowywania do dołączonych archiwów.

### D. Wyłączenie i biała lista (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* Prefiks `@@` definiuje zasadę wyłączenia.
* Modifier `$important` daje wysoki priorytet regule i ignoruje każdą czarną listę Wspólnoty, która przez pomyłkę obejmuje domenę.

### E. Ukryta blokada rozdzielczości (Apple Private relative / iCloud Mask)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Uniemożliwia to urządzeniom Apple w sieci prowadzenie ruchu do proxy iCloud, zapewniając, że wszystkie zapytania przechodzą przez monitorowanie i szyfrowanie twierdzy.

---

## 🌐 3. Integracja zasobów Cyberinteligencji w czasie rzeczywistym

Dla środowiska korporacyjnego lub o wysokim poziomie bezpieczeństwa, możesz zapisać AdGuard Home do dynamicznych otwartych kanałów wywiadowczych:

### Zalecane podajniki:
1. **URLhaus (Abuse.ch):**
Aktywna dystrybucja złośliwych adresów URL:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreateFox (Abuse.ch):**
IoC i botnety:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**
Eksport impulsów zagrożenia w formacie listy gospodarzy.

### Jak je dodać:
1. Wprowadź AdGuard Home Panel `http://127.0.0.1`.
2. Przejdź do **Filtry** > **Listy blokowania DNS**.
3. Kliknij **Dodaj**>**Aby dodać zwyczaj** lista.
4. Wprowadź nazwę i adres URL kanału. AdGuard Home automatycznie pobiera i kompiluje listę do pamięci RAM i aktualizuje ją w regularnych odstępach czasu.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
