# 🛡️ Witamy w AdGuard HomeWiki + Tor DNS Forteca Prywatności

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Wersja udokumentowana: v2.2.10 (2026- 12- 18)** · [Języki](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Przewodnik instalacyjny](Guia-de-Instalacion-pl)

Zapraszamy do oficjalnej i kompletnej dokumentacji projektu **`adguardhome-tor-dns-fortress`**, architektury o wysokiej prywatności, eluzji cenzury, łagodzenia wycieków i osłon perymetralnych dla Windows 11 i 10 stacji roboczych i sieci.

---

## Indeks tematyczny dokumentacji 📚

### 📖 [Master Manual of Forteca (wiki- adcare)](wiki-adguard-pl)
Główny dokument encyklopedyczny, który konsoliduje się w jednym artykule: filozofia projektowania, model zagrożenia, schematy topologiczne, wzory matematyczne wykrywania DGA, optymalizacja pamięci podręcznej, montaż i monitoring matrycy.

---

### 🏛️ Architektura i bezpieczeństwo
* **[Architecture and Data Flow](Arquitectura-y-Flujo-de-Datos-pl):** Schemat tymczasowej sekwencji (Syrenka) z ścieżką pakietów od aplikacji do DoH / Most Tor, Unbound rekursywne i pasywne fazy Snort ids.
* **[Snort 2.9.x IDS Native to Windows 11](Snort-IDS-Nativo-Windows-11-pl):** pasywna integracja z **Npcap** współistniejąca z `WinDivert` (GoodbyeDPI), 55 lokalnych zasad (`config/local.rules`), `ntfy` DPAPI alerty za pośrednictwem Tor i czysta rewersja (`revert_snort.ps1`).
* **[Ryptografia DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl):** Kryptograficzny łańcuch zaufania (KSK, ZSK, RRSIG) oraz neutralizacja komercyjnego porwania nieistniejących domen przez dostawców usług internetowych.
* **[Ostateczny port 53 rozwiązanie na Windows 11](Solucion-Puerto-53-Windows-11-pl):** niskie poziomy procedury sądowej i inżynierii odwrotnej `ipnathlp.dll` rozwiązać porwanie `SharedAccess` (ICS / Hyper- V).

---

### 🧠 Wywiad i filtrowanie
* **[Sentinel AI i Seat Traffic](Centinela-AI-y-Trafico-Senuelo-pl):** Matematyczne wyjaśnienie obliczeń Shannon Entropy dla DGA złośliwego i DIY systemu hałasu z dynamicznym jitter (20- 55s).
* **[Czarne listy i](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) Feeds zagrożenia:** Katalog aktywnych filtrów, AdGuard Home zaawansowana składnia przepisów i subskrybowanie danych wywiadowczych (URLhaus, ThreatFox).

---

### Wdrożenie i utwardzanie 🚀
* **[Rapid Installation Guide (1- Click)](Guia-de-Instalacion-pl):** Deployment 1- Kliknij na **`INSTALAR-TODO.cmd`** (SHA- 256 / Authenticode check, AdGuard Home assist bez przeglądarki i haseł w linii poleceń, profile DNS, opcjonalne Snort i 28 check suite).
* **[Hardening Sailors and](Hardening-Navegadores-y-Sistemas-pl) Systems:** Optymalna konfiguracja Brave, Chrome, Edge i Firefox Encrypted Client Hello (ECH) Automatyczna deaktywacja LLMNR, NetBIOS i WPAD z systemem Windows.
* **[Integracja z urządzeniami Ruter i](Integracion-en-Router-y-Dispositivos-Moviles-pl):** Jak chronić całą sieć krajową (Smart TV, konsole, Android mobilne i iOS) oraz konfigurację tunelu mobilnego z WireGuard / Tailscale.

---

### 📊 Operacje i Métrics
* **[i badania latencji](Benchmarks-y-Pruebas-de-Rendimiento-pl):** pomiary czasu odpowiedzi empirycznej (0 ms w pamięci podręcznej RAM), uderzenie pamięci (< 180 MB dla całego pakietu) oraz automatyczny skrypt logowania.
* **[Odzysk operacyjny i awaryjny](Runbook-de-Operaciones-y-Disaster-Recovery-pl):** Standard Operating Procedures (SOP), data-free update, Tor rotation Circle and incident recovery playbook.
* **[University Networks, VPN i](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) Connecting Cortes:** kompletna diagnoza kampusu (*eduma*), portale wewnętrzne, VPN *Split- DNS* / *Kill- Switch* z fortecą dNS i innymi cięciami internetowymi.
* **[Zero Trust Weryfikacja (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-pl):** 8 zewnętrzne i destrukcyjne testy empiryczne (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA- 256) w celu sprawdzenia, czy nic nie jest symulowane.

---

## ⚡ Linki i zasoby zewnętrzne
* 📂 [Oficjalne repozytorium w GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Living Diagnostics Suite (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Profil autora (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (zamknięcie kontroli)

* **Asystent:** `asistente-adguard.ps1` zapisuje rzeczywiste hasło panela (`$panelSecret`) do `PANEL-CREDENCIALES.txt` po osłonięciu ACL, czyści zmienną pamięci i weryfikuje `$LASTEXITCODE`.
* **ACL nie powiodło się w powiadomieniach:** `snort-notify.ps1` tworzy pusty `.curlcfg`, stosując `icacls` z poprawnymi Asids (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), sprawdza `$LASTEXITCODE` i dopiero potem pisze referencje. Jeśli nie zwrócisz `acl-failed-<código>`.
* **Parity i czyszczenia w `C:\Snort`:** EOL CRLF set at `.gitattributes`, identyczny SHA- 256 hash na 9 współdzielonych plikach, `VER_SNORT.exe` (bez znaku) usunięte i obsługiwane i `AdGuardHome.exe` v1.0.2 podpisane udokumentowane w stosunku do pin v1.0.0.
* **UX i lint:** `test_fortress.ps1` dodaje `-Pause` i interaktywna pauza lint / PSSA wykluczyć `.git`, `node_modules` oraz `dist` `tools/check-i18n.py` bloki, wymaga parytetu ≥ 80% sekcje i bieżącą wersję. pełne tłumaczenie na 12 języków Repozytorium i Wiki.

### v2.2.9 - podstawa dziedziczenia (poprzedni audyt)

* **Zamknięta prywatność:** `snort-notify.ps1` nie ma cichego Fallback do `https-direct` z Active Tor. tylko z `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. `[WARN]`.
* Instalator sterowany **:** `descargar-componentes.ps1` naprawia wersję i SHA- 256 (AdGuard Home v1.0.0, Tor 16.0.4, GoodbyeDPI 0.2.2) i Authenticode ważne z `AdGuardHome.exe` Przerwać z kodem 1, jeśli coś nie pasuje.
* **Tajemnice chronione:** haseł przez efemeryczny plik z wyłącznym ACL i natychmiast ACL z `PANEL-CREDENCIALES.txt` oraz `.env` Bez `-SkipEnvAcl`.
* **Niebezpieczna tolerancja:** rzeczywista sonda UDP DNS z `TimeoutMs=6500`, przywracanie i kontrola serwisowa / SOCKS 9050 przed włączeniem awaryjnego.
* **Snort:** 55 zasad dostrojonych (`1000103` i `1000110` - `1000112` rev.2), rotacji dziennika NSSM, mutex watch dog / `Snort_Health`, `verify_snort.ps1` i `snort-manager.ps1` wyrównane z `jpscalero/snort-fortress` v1.1.1.1.g
* Jakość **i 12 języków:** CI z uniwersalnym BOM, blokowaniem PSSA, walidatorem wersji, linkami i i18N. dokumentacja w 12 językach w repozytorium i pokrycie według języka w tym Wiki ([](Idiomas-pl) languages).
