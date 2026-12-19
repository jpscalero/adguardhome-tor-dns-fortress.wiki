# 🚀 Snabb installationsguide (1-klick)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Uppdaterad för **v2.2.10** · [Languages](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Den guiden beskriver proceduren för att distribuera DNS-fästning vid en Windows 11 eller Windows 10-station från början.

---

## 📋 tidigare krav

1. **operativsystem:** Windows 11 eller 10 (64 bitar).
2. **PowerShell:** Version 5.1 (Windows) eller PowerShell 7 +.
3. **rekommenderad basprogramvara:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extract in `C:\AdGuardHome` (automatiskt nedladdat och verifierat (SHA-256 + Authenticode) av `INSTALAR-TODO.cmd` om det saknas).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** För att installera som tjänst (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** För att installera som tjänst (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** För DoH / Tor bron (`5336`), Rye AI och Fancy Traffic.
   *  **Valfria (passiva id):** **[Npcap](https://npcap.com/)** (med *Loopback Support*) + **Snort 2.9.x Win64** in i `C:\Snort` att aktivera lokalt nätverk och läcka med [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-sv).

---

## ⚡ Automatiserad installation

### Alternativ A - Installation vid ett steg (ny utrustning, rekommenderad v2.2.10)
Dubbelklicka på **`INSTALAR-TODO.cmd`** i förvarets rot: höjer privilegier, laddar ned **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** och **GoodbyeDPI 0.2.2** med verifierad **fäst SHA-256 och Authenticode** (avbryter med kod 1 om de inte matchar), slutför AdGuard Home-guiden via API utan att öppna webbläsaren och utan att skicka lösenord via kommandoraden (efemär fil med ACL `SYSTEM`/`Administradores`), tillämpar fästningen och kontrollerar resultatet. Snort är valfritt och frågas i slutet.

> **säkerhetsnyheter v2.2.10:** `asistente-adguard.ps1` skriver det faktiska lösenordet (`$panelSecret`) i `PANEL-CREDENCIALES.txt` med bepansrad ACL och tar bort minnesvariabeln. `snort-notify.ps1` skapar en tom `.curlcfg`, Valids ACL med riktiga ASI och `$LASTEXITCODE` och skriver först sedan referenser. Hashes SHA-256 identiska repo ↔ `C:\Snort` (CRLF) och `VER_SNORT.exe` utan återkallad sign `failsafe-dns.ps1` använder faktiska UDP-sond med 6,5 s timeout och återinför `test_fortress.ps1` stöder `-Pause` SHA-256 manifold återfår i slutet. Handboken med `INSTALAR.cmd` är fortfarande tillgänglig som alternativ B.

### Alternativ B - avancerad PowerShell (manuell installation)
1. Öppna **PowerShell som administratör** (högerklicka på Hem >-menyn) *Terminal (administratör)* eller *Windows PowerShell (administratör)*).
2. Klon det officiella förvaret:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Kör installationsskriptet (lägg till `-IncludeSnort` om du har Npcap / Snort och du vill integrera id-erna i samma pass):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Skriptet kommer automatiskt att bry sig om:
* Applicera `IcsDnsEnabled` registrering fix till port 53 (utan att ändra `ServiceDll`).
* Avgång `AdGuardHome.template.yaml`, DoH / Tor bridge (`5336`), Rye AI, Decoy, Watchdog och `fortress-analyzer.ps1`.
* Konfigurera alla aktiva icke-loopback-adaptrar för att rikta `127.0.0.1` (`::1` endast om IPv6 aktiveras) och skärpt protokoll (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* För att räkna ut hemligheterna i `config\.env` med **DPAPI** (`protect-env-secrets.ps1`), skyddade ACLs / SHA-256 (`protect-fortress.ps1`) och tillämpa anti-läcker brandväggsregler (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* För att skapa schemalagda uppgifter (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, opt-in rotation) och valfritt integrera **Snort ids** (`scripts\setup-snort.ps1`).
* För att starta `test_fortress.ps1` diagnos svit (**28** kontroller).

### Alternativ C - Lägg till eller uppdatera Snort 2.9.x IDS (55 regler) självständigt
Om fästningen redan är installerad och du vill lägga till passiv scant cape:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 Statskontroll

* **komplett DNS fästning (28 / 28 kontroller):**Dubbelklicka**`COMPROBAR.cmd`** eller kör:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + 1-klick fästning:**Dubbelklicka på**`COMPROBAR_SNORT.cmd`** (eller `GESTOR_SNORT.cmd` för 12 ledningsalternativ) eller kör:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Om alla tester markerar `OK`, är din utrustning 100% bepansrad. För att vända endast Snort utan att röra AdGuard, Tor och GoodbyeDPI, kör `.\revert_snort.ps1`.
