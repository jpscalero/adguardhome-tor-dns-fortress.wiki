# 🚀 Szybki przewodnik instalacyjny (1- Click)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Aktualizacja dla **v2.2.10** · [Languages](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Ten przewodnik opisuje procedurę rozmieszczania twierdzy DNS na stacji Windows 11 lub Windows 10 od podstaw.

---

## 📋 Poprzednie wymagania

1. **System operacyjny:** Windows 11 lub 10 (64 bity).
2. **PowerShell:** Wersja 5.1 (Windows) lub PowerShell 7 +.
3. **Polecane oprogramowanie bazowe:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Ekstrakt do `C:\AdGuardHome` (automatycznie pobrany i zweryfikowany (SHA- 256 + Authenticode) przez `INSTALAR-TODO.cmd`, jeśli brakuje).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Instalacja jako usługa (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Instalacja jako usługa (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Dla DoH / Most Tor (`5336`), Rye AI i Fancy Traffic.
   *  **Opcjonalne (pasywne):** **[Npcap](https://npcap.com/)** (z *Wsparcie dla pętli*) + **Snort 2.9.x Win64** w `C:\Snort` do aktywacji sieci lokalnej i wycieku [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-pl).

---

## Instalacja zautomatyzowana ⚡

### Opcja A - Instalacja na etapie (nowy sprzęt, zalecane v2.2.10)
Kliknij dwukrotnie **`INSTALAR-TODO.cmd`** w katalogu głównym repozytorium: podnosi uprawnienia, pobiera **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** i **GoodbyeDPI 0.2.2** z zweryfikowanym **przypiętym SHA-256 i Authenticode** (przerywa z kodem 1, jeśli się nie zgadzają), kończy kreator AdGuard Home przez API bez otwierania przeglądarki i bez przekazywania haseł w wierszu poleceń (plik tymczasowy z ACL `SYSTEM`/`Administradores`), stosuje fortecę i sprawdza wynik. Snort jest opcjonalny i jest pytany na końcu.

> **Wiadomości bezpieczeństwa v2.2.10:** `asistente-adguard.ps1` zapisuje rzeczywiste hasło (`$panelSecret`) w `PANEL-CREDENCIALES.txt` z opancerzonym ACL i usuwa zmienną pamięci. `snort-notify.ps1` tworzy pusty `.curlcfg`, Ważne ACL z prawdziwymi ASI i `$LASTEXITCODE` i tylko wtedy pisze referencje. Hashs SHA- 256 identyczny repo ↔ `C:\Snort` (CRLF) oraz `VER_SNORT.exe` bez znaku wycofanego `failsafe-dns.ps1` wykorzystuje rzeczywistą sondę UDP z 6,5 s timeout i korekcji `test_fortress.ps1` wsparcie `-Pause` Kolektor SA- 256 wraca na koniec. Instrukcja obsługi `INSTALAR.cmd` pozostaje dostępna jako wariant B

### Opcja B - zaawansowane PowerShell (montaż ręczny)
1. Otwórz **PowerShell jako Administrator** (kliknij prawym przyciskiem myszy na Home > menu) *Terminal (Administrator)* lub *Windows PowerShell (Administrator)*.
2. Klonuj oficjalne repozytorium:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Uruchom skrypt instalatora (dodaj `-IncludeSnort` jeśli masz Npcap / Snort i chcesz zintegrować idy w tym samym przejściu):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Skrypt będzie automatycznie interesował się:
* Zastosuj rejestrację `IcsDnsEnabled` do portu 53 (bez zmiany `ServiceDll`).
* Wyjazd `AdGuardHome.template.yaml`, DoH / Most Tor (`5336`), Rye AI, Decoy, Watchdog i `fortress-analyzer.ps1`.
* Konfiguracja wszystkich aktywnych adapterów innych niż loopback do celu `127.0.0.1` (`::1` tylko wtedy, gdy IPv6 jest aktywowany) i dokręcanie protokołów (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Aby poznać sekrety `config\.env` z **DPAPI** (`protect-env-secrets.ps1`), ekranowany ACLs / SHA- 256 (`protect-fortress.ps1`) i stosować antyprzeciekowe zasady firewalla (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Stworzenie zaplanowanych zadań (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, opt- in rotation) i opcjonalnie zintegrowanie **Snort ids** (`scripts\setup-snort.ps1`).
* Aby uruchomić `test_fortress.ps1` zestaw diagnostyczny (**28** kontrole).

### Wariant C - Dodanie lub aktualizacja Snort 2.9.x IDS (55 zasad) niezależnie
Jeśli Forteca jest już zainstalowana i chcesz dodać pasywną pelerynę:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 Kontrola państwowa

* **kompletna forteca DNS (28 / 28 kontroli):**Podwójne kliknięcie**`COMPROBAR.cmd`** lub uruchomić:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + 1-klik twierdzy:**Podwójne kliknięcie**`COMPROBAR_SNORT.cmd`** (lub `GESTOR_SNORT.cmd` dla 12 opcji zarządzania) lub uruchomić:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Jeżeli wszystkie badania zaznaczone `OK`Twój sprzęt jest w 100% opancerzony. Aby odwrócić tylko Snort bez dotykania AdGuard, Tor i GoodbyeDPIBiegnij! `.\revert_snort.ps1`.
