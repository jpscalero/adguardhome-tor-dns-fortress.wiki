# 🤖 Silnik Sentinel AI i wentylatora

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** Harden Secret Management (bez haseł / żetonów w linii poleceń, efemeryczne pliki z ekskluzywnym ACL, chronione `.env`) oraz przejrzystość `AI_MODE=off`, gdy nie ma ustawionych Gemini / Olama. [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Forteca składa się z dwóch autonomicznych modułów zaprojektowanych w celu zapewnienia inteligentnej, aktywnej obrony ze sztuczną inteligencją i statystyczną nawigacją.

---

## 🛡️ 1. Żyto (`ai_dns_guard.js` v2.1)

AI Sentinel jest proaktywnym demonem tła, który monitoruje querylog *(*) AdGuard Home poprzez jego wewnętrzny API REST w czasie rzeczywistym. Łączy w sobie matematykę informacyjną, analizę tymczasowych wzorców i sztuczną inteligencję.

### A. Algorytm wykrywania DGA w Raiz Domination (Entropia Shannon)
Nowoczesne złośliwe oprogramowanie wykorzystuje algorytmy generowania domen (*Domain Generation Algalities* lub DGA), aby skontaktować się z serwerami poleceń i kontroli (C2) unikając statycznych czarnych list.

Entropia Shannon mierzy szybkość przypadkowości lub zaburzeń informacji w sekwencji znaków:

$H (X) = -\ sum _ {i = 1} ^ {n} P (x _ i)\ log _ 2 P (x _ i) $

* **Legal Human Domens:** posiadają czytelne struktury leksykowe (e. "Oprogramowanie" specjalnie zaprojektowane lub zmodyfikowane do "użytkowania" urządzeń wyszczególnionych w pozycji 1C001.b.2. `wikipedia.org`, `github.com`) z typową entropią pomiędzy $2.1 a $3.2.
* **Domeny DGA / malware:** Łańcuchy pseudolosowe (e. "Oprogramowanie" specjalnie zaprojektowane lub zmodyfikowane do "użytkowania" urządzeń wyszczególnionych w pozycji 1C001.b.2. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) z entropią zazwyczaj powyżej 3.85 dolarów.
* **Inteligentna ekstrakcja domeny Apex (`extractApexLabel`):** W przeciwieństwie do pomysłowych algorytmów, które kontrolują pierwszą subdomenę (prowadzącą do fałszywie dodatnich platform w chmurze, takich jak Cloud Run, AWS lub Azure, które przypisują ids hash do kontenerów), Sentinel usuwa rzeczywistą rejestrowalną domenę roota (SLD) przy jednoczesnym uwzględnieniu ccTLD (`.co.uk`, `.com.es` itp.).

### B. Heurystyczna analiza okresowego nadajnika C2 (Beaconing)
Wiele zaawansowanych implantów intruzów (Cobalt Strike, Havoc Demon, Empire, and Bank Trojan) emituje regularne impulsy sygnalizacyjne do ich infrastruktury C2 co $N $sekund.

Sentinel zapisuje uszczelnienia czasowe każdej niełagodnej domeny w rekordzie pamięci czasu:
1. Mierzy odstępy między kolejnymi konsultacjami ($\ Delta t _ i = t _ i - t _ {i-1} $).
2. Jeżeli konsultacje będą miały miejsce w ramach zakresu sygnalizacji (między $10\ text {s} $a $300\ text {s} $), oblicza odchylenie standardowe **($\ sign $)** retard (*jitter*):
$$$\ sigma =\ sqrt {\ frac {1} {N}\ sum _ {i = 1} {N} (\ Delta t _ i -\ bar {t}) {2} $
3. Niskie odchylenie standardowe ($\ sigma < 4.0\ text {s} $) oznacza mechaniczną kadencję generowaną maszynowo, uruchamiającą alarm sygnalizacyjny C2.

### C Arbitraż kontekstowy z Gemini AI
Gdy dziedzina jest wymieniona jako podejrzana przez wysoką entropię lub okresowy sygnał ostrzegawczy:
1. **Odblokowany**: Domena i jej wskaźniki są wysyłane do **Gemini AI** API (kierowane przez Tor SOCKS5, gdy `AI_USE_TOR=1` z DPAPI klucz szyfrujący `config/.env` API) za pomocą polecenia kryminoanalityka.
2. **Cloud Infrastructure Świadomość**: Model rozróżnia między legalnymi domami chmur (Cloud Run, Azure, AWS, CDN) a prawdziwymi domenami złośliwego oprogramowania.
3. **Blokada chirurgiczna**: Tylko jeśli model potwierdza werdykt jako `MALICIOUS`, zasada gorącego blokowania (`||dominio^`) zostanie wstrzyknięta do AdGuard Home korzystanie z API.
4. **Czerwony Tor (`.onion`)** wyłączenie: Domeny Tor v3 (56 znaków przypadkowych) są pomijane przez projekt, aby uniknąć fałszywych pozytywnych podczas przeglądania Dark Web.

---

## 🎲 2. Silnik ruchu siedzenia (`decoy_dns.js`)

Nawet przy użyciu DNS zaszyfrowanych na Tor, obserwator sieci z dostępem do telekomunikacji może próbować przeprowadzić ataki analizy ruchu (*czas ataków*) badając:
* Dokładne wybuchy i momenty dnia żądania DNS są inicjowane.
* Aktywowany współczynnik głośności i czasu sesji.

### W jaki sposób On działa
1. **Katalog Beniign Domens:** Zawiera ponad 50 szanowanych i najbardziej renomowanych miejsc docelowych (międzynarodowe uniwersytety, projekty wolnego oprogramowania, agencje kosmiczne takie jak NASA / ESA, muzea i standardowe konsorcja, takie jak IETF i W3C).
2. **Jitter Dynamic Anti- Finger:** Pytania nie są nadawane w regularnych odstępach czasu. Każdy program prośby następujący z konsekwentnym randomizowanym opóźnieniem pomiędzy **20 i 55 sekund**.
3. **Obecność:** Syntetyczny hałas przenika do rzeczywistych żądań i powstrzymuje ich od przeglądania i uniemożliwienia im wywołania, gdy tylko staną przed komputerem.

---

## 🧪 Podsumowanie weryfikacji i diagnostyki

Oba moduły są stale monitorowane przez **Watchdog of Self Reparation** (`watchdog.ps1`), który:
* Sprawdź te procesy `node.exe` oraz `ai_dns_guard.js` oraz `decoy_dns.js` Bądź aktywny.
* Reformuje je z niewidzialnego tła, jeśli są kompletne.
* Automatycznie usuwa wszystkie duplikowane instancje w celu optymalizacji zasobów systemowych.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
