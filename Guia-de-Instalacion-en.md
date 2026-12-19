# 🚀 Rapid Installation Guide (1-Click)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Updated for **v2.2.10** · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

That guide describes the procedure for deploying DNS fortress at a Windows 11 or Windows 10 station from scratch.

---

## 📋 Previous requirements

1. **Operating System:** Windows 11 or 10 (64 bits).
2. **PowerShell:** Version 5.1 (Windows) or PowerShell 7 +.
3. **Recommended Base Software:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extract into `C:\AdGuardHome` (automatically downloaded and verified (SHA-256 + Authenticode) by `INSTALAR-TODO.cmd` if missing).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** To install as service (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** To install as service (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** For the DoH / Tor bridge (`5336`), Rye AI and Fancy Traffic.
   *  **Optional (passive ids):** **[Npcap](https://npcap.com/)** (with *Loopback Support*) + **Snort 2.9.x Win64** in `C:\Snort` to activate local network and leaking with [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-en).

---

## ⚡ Automated Installation

### Option A - Installation at a step (New equipment, recommended v2.2.10)
Double-click **`INSTALAR-TODO.cmd`** in the repository root: it elevates privileges, downloads **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** and **GoodbyeDPI 0.2.2** with verified **pinned SHA-256 and Authenticode** (aborts with code 1 if they do not match), completes the AdGuard Home wizard via API without opening the browser and without passing passwords on the command line (ephemeral file with ACL `SYSTEM`/`Administradores`), applies the fortress and checks the result. Snort is optional and is offered at the end.

> **Security news v2.2.10:** `asistente-adguard.ps1` writes the actual password (`$panelSecret`) in `PANEL-CREDENCIALES.txt` with armoured ACL and removes the memory variable. `snort-notify.ps1` creates an empty `.curlcfg`, Valids ACL with real ASIs and `$LASTEXITCODE` and only then writes credentials. Hashes SHA-256 identical repo ↔ `C:\Snort` (CRLF) and `VER_SNORT.exe` without withdrawn sign `failsafe-dns.ps1` uses actual UDP probe with 6.5 s of timeout and reattempts `test_fortress.ps1` supports `-Pause` The SHA-256 manifold regains at the end. The manual with `INSTALAR.cmd` remains available as Option B.

### Option B - advanced PowerShell (manual installation)
1. Open up **PowerShell as Administrator** (right click the Home > menu) *Terminal (Administrator)* or *Windows PowerShell (Administrator)*).
2. Clone the official repository:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Run the installer script (add `-IncludeSnort` if you have Npcap / Snort and you wish to integrate the ids into the same passing):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

The script will automatically care about:
* Apply `IcsDnsEnabled` registration fix to port 53 (without changing `ServiceDll`).
* Departure `AdGuardHome.template.yaml`, DoH / Tor bridge (`5336`), Rye AI, Decoy, Watchdog and `fortress-analyzer.ps1`.
* Configure all active non-loopback adaptors to target `127.0.0.1` (`::1` only if IPv6 is activated) and tighten protocols (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* To figure out the secrets of `config\.env` with **DPAPI** (`protect-env-secrets.ps1`), shielded ACLs / SHA-256 (`protect-fortress.ps1`) and apply anti-leaking firewall rules (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* To create scheduled tasks (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, opt-in rotation) and optionally integrate **Snort ids** (`scripts\setup-snort.ps1`).
* To launch the `test_fortress.ps1` diagnosis suite (**28** checks).

### Option C - Add or update Snort 2.9.x IDS (55 rules) independently
If The Fortress is already installed and you wish to add the passive scant cape:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 State check

* **complete DNS fortress (28 / 28 checks):**Double-click**`COMPROBAR.cmd`** or run:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
*  **Snort 2.9.x IDS + 1-click fortress:**Double clicking**`COMPROBAR_SNORT.cmd`** (or `GESTOR_SNORT.cmd` for the 12 management options) or run:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
If all tests mark `OK`, your equipment's 100% armoured. To reverse only Snort without touching AdGuard, Tor and GoodbyeDPI, run `.\revert_snort.ps1`.
