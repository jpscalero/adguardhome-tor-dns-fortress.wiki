# 🛡️ Willkommen zu AdGuard HomeWiki + Tor DNS Privacy Festung

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Dokumentierte Version: v2.2.10 (2026-12-18)** · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Installationsanleitung](Guia-de-Instalacion-de)

Willkommen bei der offiziellen und vollständigen Dokumentation des **`adguardhome-tor-dns-fortress`**-Projekts, einer Architektur mit hoher Privatsphäre, Zensur, Anti-Lecking-Abschwächung und perimetraler Abschirmung für Windows 11- und 10-Workstations und -Netzwerke.

---

## 📚 Dokumentation Thematischer Index

### 📖 [Master Manual of Fortress (Wiki-Adcare)](wiki-adguard-de)
Das enzyklopädische Hauptdokument, das sich in einem einzigen Artikel zusammenfasst: Designphilosophie, Bedrohungsmodell, Topologiediagramme, mathematische Formeln zur DGA-Erkennung, Cache-Optimierung, Installations- und Überwachungsmatrix.

---

### 🏛️ Architektur und Sicherheit
* **[Architektur und Datenfluss](Arquitectura-y-Flujo-de-Datos-de):** Temporäres Sequenzdiagramm (Mermaid) mit Paketpfad von der Anwendung zu DoH / Tor Bridge, Unbound rekursive und passive Phase Snort ids.
* **[Snort 2.9.x IDS Native to Windows 11](Snort-IDS-Nativo-Windows-11-de):**Passive Integration mit**Npcap** koexistierend mit `WinDivert` (GoodbyeDPI), 55 lokalen Regeln (`config/local.rules`), `ntfy` DPAPI Warnungen über Tor und saubere Reversion (`revert_snort.ps1`).
* **[Riptographie DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-de):** Kryptografische Vertrauenskette (KSK, ZSK, RRSIG) und Neutralisierung der kommerziellen Entführung nicht vorhandener Domains durch ISPs.
* **[Final Port 53 Lösung unter Windows 11](Solucion-Puerto-53-Windows-11-de):** low-level forensic procedure and inverse engineering of `ipnathlp.dll` to resolve the hijacking of `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Intelligenz und Filterung
* **[Sentinel AI und Seat Traffic](Centinela-AI-y-Trafico-Senuelo-de):** Mathematische Erklärung von Shannons Entropy-Berechnung für DGA-Malware und DIY-Lärmsystem mit dynamischem Jitter (20-55s).
* **[Black Lists und](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) Threat Feeds:** Active Filter Directory, AdGuard Home Advanced Rule Syntax und Intelligence Feed Subscribing (URLhaus, ThreatFox).

---

### 🚀 Deployment und Hardening
* **[Rapid Installation Guide (1-Klick)](Guia-de-Instalacion-de):**Deployment 1-Click mit**`INSTALAR-TODO.cmd`** (SHA-256 / Authenticode check, AdGuard Home assistieren ohne Browser und Passwörter an der Kommandozeile, DNS-Profile, optional Snort und 28 check suite).
* **[Hardening Sailors und](Hardening-Navegadores-y-Sistemas-de) Systeme:** Optimale Konfiguration von Brave, Chrome, Edge und Firefox Encrypted Client Hello (ECH) Automatische Deaktivierung von LLMNR, NetBIOS und WPAD mit Windows.
* **[Integration in Router und](Integracion-en-Router-y-Dispositivos-Moviles-de) Mobile Devices:** So schützen Sie Ihr gesamtes heimisches Netzwerk (Smart TVs, Konsolen, Android Mobile und iOS) und die mobile Tunnelkonfiguration mit WireGuard / Tailscale.

---

### 📊 Operations und Métrics
* **[Benchmarks und](Benchmarks-y-Pruebas-de-Rendimiento-de) Latenztests:** empirische Reaktionszeitmessungen (0 ms im RAM-Cache), Memory Impact (< 180 MB für die gesamte Suite) und automatisiertes Anmeldeskript.
* **[Betrieb und Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery-de):** Standard Operating Procedures (SOP), datenfreies Update, Tor Circuit Rotation und Incident Recovery Playbooks.
* **[University Networks, VPN und](Redes-Universitarias-VPN-y-Cortes-de-Red-de) Connecting Cortes:** komplette Campus-Diagnose (*Eduroma*), Gefangenschaftsportale, VPN *Split-DNS* / *Kill-Switch* mit Festung dNS und anderen Internet-Kürzungen.
* **[Zero Trust Verification (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-de):** 8 externe und destruktive empirische Tests (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256), um zu überprüfen, dass nichts simuliert wird.

---

## ⚡ Links und externe Ressourcen
* 📂 [Offizielles Repository bei GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Living Diagnostics Suite (Deutsche Übersetzung)`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Autorenprofil (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (Auditabschluss)

* **Credentials Assistant:** `asistente-adguard.ps1` schreibt das eigentliche Panel-Passwort (`$panelSecret`) nach dem Abschirmen von ACL in `PANEL-CREDENCIALES.txt`, bereinigt die Speichervariable und überprüft `$LASTEXITCODE`.
* **ACL fehlgeschlagen-geschlossen in Benachrichtigungen:** `snort-notify.ps1` erstellt ein leeres `.curlcfg` und verwendet `icacls` mit gültigen ASids (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), prüft `$LASTEXITCODE` und schreibt erst dann Anmeldeinformationen. Wenn Sie `acl-failed-<código>` zurück verpassen.
* **Parität und Reinigung bei `C:\Snort`:** EOL CRLF gesetzt auf `.gitattributes`, identische SHA-256 Hashes auf 9 freigegebenen Dateien, `VER_SNORT.exe` (ohne Zeichen) entfernt und unterstützt und `AdGuardHome.exe` v1.0.2 signiert dokumentiert im Vergleich zu Pin v1.0.2.
* **UX und Flusen:** `test_fortress.ps1` fügt `-Pause` und interaktive Pause Flusen / PSSA ausschließen `.git`, `node_modules` und `dist` `tools/check-i18n.py` Blöcke Stubs, erfordert Parität ≥ 80% Abschnitte und aktuelle Version. Vollständige Übersetzung in 12 Repository- und Wiki-Sprachen.

### v2.2.9 - geerbte Basis (vorheriges Audit)

* **Fail-closed Privatsphäre:** `snort-notify.ps1` hat keinen stillen Fallback zu `https-direct` mit Active Tor. Nur mit `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Retirement tiptoked, Credential Dreh SOCKS, Backoff 60 s und immer registriert `[WARN]`.
* **Kontrollierter Installer:** `descargar-componentes.ps1` fixiert Version und SHA-256 (AdGuard Home v1.0.2, Tor 16.0.4, GoodbyeDPI 0.2.2) und Authenticode von `AdGuardHome.exe`; bricht mit Code 1, ab, ab, wenn etwas nicht übereinstimmt.
* **Geschützte Geheimnisse:** Passwörter durch ephemere Datei mit exklusiver ACL und sofortige ACL mit `PANEL-CREDENCIALES.txt` und `.env` ohne `-SkipEnvAcl`.
* **Failsafe tolerant:** tatsächliche UDP-DNS-Sonde mit `TimeoutMs=6500`, erneute Versuche und Service-Check / SOCKS 9050 vor dem Aktivieren von Notfall.
* Einheitlicher **Snort:** 55 Regeln abgestimmt (`1000103` und `1000110` - `1000112` rev.2), NSSM log rotation, mutex watch dog / `Snort_Health`, `verify_snort.ps1` und `snort-manager.ps1` ausgerichtet auf `jpscalero/snort-fortress` v1.1.0.
* **Qualität und 12 Sprachen:** CI mit universeller Stückliste, PSSA-Blockierung, Versionsvalidator, Links und i18N. Dokumentation in 12 Sprachen im Repository und Abdeckung nach Sprache in diesem Wiki ([Sprachen](Idiomas-de) Sprachen).
