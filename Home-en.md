# 🛡️ Welcome to AdGuard Home's Wiki + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Documented version: v2.2.10 (2026-12-18)** · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Installation guide](Guia-de-Instalacion-en)

Welcome to the official and complete documentation of the **`adguardhome-tor-dns-fortress`** project, an architecture with high privacy, censorship elusion, anti-leaking mitigation and perimetral shielding for Windows 11 and 10 workstations and networks.

---

## 📚 Documentation Thematic Index

### 📖 [Master Manual of Fortress (wiki- adcare)](wiki-adguard-en)
The main encyclopedic document that consolidates into a single article: design philosophy, threat model, topology diagrams, DGA detection mathematical formulas, cache optimization, installation and monitoring matrix.

---

### 🏛️ Architecture and Security
* **[Architecture and Data Flow](Arquitectura-y-Flujo-de-Datos-en):** Temporary sequence diagram (Mermaid) with package path from application to DoH / Tor bridge, Unbound recursive and passive phase Snort ids.
* **[Snort 2.9.x IDS Native to Windows 11](Snort-IDS-Nativo-Windows-11-en):**Passive integration with**Npcap** co-existing with `WinDivert` (GoodbyeDPI), 55 local rules (`config/local.rules`), `ntfy` DPAPI alerts via Tor and clean reversion (`revert_snort.ps1`).
* **[Riptography DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-en):** Cryptographic confidence chain (KSK, ZSK, RRSIG) and neutralisation of commercial hijacking of nonexistent domains by ISPs.
* **[Final Port 53 solution on Windows 11](Solucion-Puerto-53-Windows-11-en):** low-level forensic procedure and inverse engineering of `ipnathlp.dll` to resolve the hijacking of `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Intelligence and Filtering
* **[Sentinel AI and Seat Traffic](Centinela-AI-y-Trafico-Senuelo-en):** Mathematical explanation of Shannon's Entropy calculation for DGA malware and DIY noise system with dynamic jitter (20-55s).
* **[Black Lists and](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) Threat Feeds:** Active Filter Directory, AdGuard Home advanced rule syntax and intelligence feed subscribing (URLhaus, ThreatFox).

---

### 🚀 Deployment and Hardening
* **[Rapid Installation Guide (1-Click)](Guia-de-Instalacion-en):**Deployment 1-Click with**`INSTALAR-TODO.cmd`** (SHA-256 / Authenticode check, AdGuard Home assist without browser and passwords at command line, DNS profiles, optional Snort and 28 check suite).
* **[Hardening Sailors and](Hardening-Navegadores-y-Sistemas-en) Systems:** Optimal configuration of Brave, Chrome, Edge and Firefox Encrypted Client Hello (ECH) Automatic deactivation of LLMNR, NetBIOS and WPAD with Windows.
* **[Integration into Router and](Integracion-en-Router-y-Dispositivos-Moviles-en) Mobile Devices:** How to protect your whole domestic network (Smart TVs, consoles, Android mobile and iOS) and mobile tunnel configuration with WireGuard / Tailscale.

---

### 📊 Operations and Métrics
* **[Benchmarks and](Benchmarks-y-Pruebas-de-Rendimiento-en) Latency Tests:** empirical response time measurements (0 ms in RAM cache), memory impact (< 180 MB for the whole suite) and automated login script.
* **[Operating and Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery-en):** Standard Operating Procedures (SOP), data-free update, Tor circuit rotation and incident recovery playbooks.
* **[University Networks, VPN and](Redes-Universitarias-VPN-y-Cortes-de-Red-en) Connecting Cortes:** complete campus diagnosis (*eduroma*), captive portals, VPN *Split-DNS* / *Kill-Switch* with fortress dNS and other Internet cuts.
* **[Zero Trust Verification (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-en):** 8 external and destructive empirical tests (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) to check that nothing's simulated.

---

## ⚡ Links and External Resources
* 📂 [Official Repository at GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Living Diagnostics Suite (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Author's Profile (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (audit closure)

* **Credentials Assistant:** `asistente-adguard.ps1` writes the actual Panel Password (`$panelSecret`) to `PANEL-CREDENCIALES.txt` after shielding ACL, cleans the memory variable and verifies `$LASTEXITCODE`.
* **ACL failed-closed in notifications:** `snort-notify.ps1` creates an empty `.curlcfg`, applying `icacls` with valid ASids (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), checks `$LASTEXITCODE` and only then writes credentials. If you miss return `acl-failed-<código>`.
* **Parity and cleaning at `C:\Snort`:** EOL CRLF set at `.gitattributes`, identical SHA-256 hashes on 9 shared files, `VER_SNORT.exe` (without sign) removed and supported and `AdGuardHome.exe` v1.0.2 signed documented versus pin v1.0.2.
* **UX and lint:** `test_fortress.ps1` adds `-Pause` and interactive pause lint / PSSA exclude `.git`, `node_modules` and `dist` `tools/check-i18n.py` blocks stubs, requires parity ≥ 80% sections and current version. complete translation into 12 Repository and Wiki languages.

### v2.2.9 - inherited basis (previous audit)

* **Fail-closed privacy:** `snort-notify.ps1` does not have a silent Fallback to `https-direct` with Active Tor. only with `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Retirement tiptoked, credential rotary SOCKS, backoff 60 s and always registered `[WARN]`.
* **Controlled installer:** `descargar-componentes.ps1` fixes version and SHA-256 (AdGuard Home v1.0.2, Tor 16.0.4, GoodbyeDPI 0.2.2) and Authenticode valid from `AdGuardHome.exe` Abort with code 1 if something doesn't match.
* **Protected secrets:** passwords by ephemeral file with exclusive ACL and immediate ACL with `PANEL-CREDENCIALES.txt` and `.env` Without `-SkipEnvAcl`.
* **Failsafe tolerant:** actual UDP DNS probe with `TimeoutMs=6500`, reattempts and service check / SOCKS 9050 before enabling emergency.
* Unified **Snort:** 55 rules tuned (`1000103` and `1000110` - `1000112` rev.2), NSSM log rotation, mutex watch dog / `Snort_Health`, `verify_snort.ps1` and `snort-manager.ps1` aligned with `jpscalero/snort-fortress` v1.1.0.
* **Quality and 12 languages:** CI with universal BOM, PSSA blocking, version validator, links and i18N. documentation in 12 languages in the repository and cover by language at this Wiki ([Languages](Idiomas-en) languages).
