# 🚀 Rapid Installation Guide (1-Klick)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Aktualisiert für **v2.2.10** · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

In diesem Handbuch wird das Verfahren zum Bereitstellen der DNS-Festung an einer Windows 11- oder Windows 10-Station von Grund auf beschrieben.

---

## 📋 Frühere Anforderungen

1. **Betriebssystem:** Windows 11 oder 10 (64 Bit).
2. **PowerShell:** Version 5.1 (Windows) oder PowerShell 7 +.
3. **Empfohlene Basissoftware:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extrahieren in `C:\AdGuardHome` (automatisch heruntergeladen und verifiziert (SHA-256 + Authenticode) von `INSTALAR-TODO.cmd`, falls fehlend).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Als Dienst installieren (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Als Service installieren (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Für die DoH / Tor Bridge (`5336`), Rye AI und Fancy Traffic.
   *  **Fakultativ (passive IDs):** **[Npcap](https://npcap.com/)** (mit) *Loopback Unterstützung*) + **Snort 2.9.x Win64** in `C:\Snort` lokales Netzwerk zu aktivieren und mit [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-de).

---

## ⚡ Automatisierte Installation

### Option A - Installation im Schritt (Neue Geräte, empfohlen v2.2.10)
Doppelklicken Sie auf **`INSTALAR-TODO.cmd`** am Stamm des Repositorys: Erhöht Privilegien, lädt **AdGuard Home v1.0.0**, **Tor Expert Bundle 16.0.4** und **GoodbyeDPI 0.2.2** mit **SHA-256 gesetzt und Authenticode** geprüft (Code 1 abbrechen, wenn sie nicht übereinstimmen), vervollständigen Sie die AdGuard Home durch API, ohne den Browser zu öffnen und Passwörter durch die Befehlszeile zu übergeben (ephemerale Datei mit ACL `SYSTEM` / `Administradores`), Anwendung der Festung und überprüft das Ergebnis. Snort ist optional und sie fragt sich am ende.

> **Security news v2.2.10:** `asistente-adguard.ps1` schreibt das eigentliche Passwort (`$panelSecret`) mit gepanzerter ACL in `PANEL-CREDENCIALES.txt` und entfernt die Speichervariable. `snort-notify.ps1` erstellt ein leeres `.curlcfg`, Valids ACL mit echten ASIs und `$LASTEXITCODE` und schreibt erst dann Anmeldeinformationen. Hashes SHA-256 identisches Repo ↔ `C:\Snort` (CRLF) und `VER_SNORT.exe` ohne zurückgezogenes Zeichen `failsafe-dns.ps1` verwendet tatsächliche UDP-Sonde mit 6,5 s Timeout und erneute Versuche `test_fortress.ps1` unterstützt `-Pause` Die SHA-256 Mannigfaltigkeit gewinnt am Ende. Das Handbuch mit `INSTALAR.cmd` bleibt als Option B verfügbar.

### Option B - Advanced PowerShell (manuelle Installation)
1. Öffnen Sie **PowerShell als Administrator** (Rechtsklick auf Home > Menü) *Terminal (Administrator)* oder *Windows PowerShell (Administrator)*.
2. Klonen Sie das offizielle Repository:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Führen Sie das Installationsskript aus (fügen Sie `-IncludeSnort` hinzu, wenn Sie Npcap / Snort haben und die IDs in dasselbe Passieren integrieren möchten):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Das Skript kümmert sich automatisch um:
* `IcsDnsEnabled` Registration Fix auf Port 53 anwenden (ohne `ServiceDll` zu ändern).
* Abfahrt `AdGuardHome.template.yaml`, DoH / Tor Bridge (`5336`), Rye AI, Decoy, Watchdog und `fortress-analyzer.ps1`.
* Konfigurieren Sie alle aktiven Nicht-Loopback-Adapter für `127.0.0.1` (`::1` nur, wenn IPv6 aktiviert ist) und straffen Sie die Protokolle (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Um die Geheimnisse von `config\.env` mit **DPAPI** (`protect-env-secrets.ps1`) herauszufinden, abgeschirmte ACLs / SHA-256 (`protect-fortress.ps1`) und anzuwenden Anti-Lecking-Firewall-Regeln (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Erstellen von geplanten Aufgaben (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, Opt-in-Rotation) und optional Integration von **Snort ids** (`scripts\setup-snort.ps1`).
* So starten Sie die `test_fortress.ps1`-Diagnose-Suite (**28**-Prüfungen).

### Option C - Hinzufügen oder Aktualisieren von Snort 2.9.x IDS (55 Regeln) unabhängig
Wenn die Festung bereits installiert ist und Sie den passiven Umhang hinzufügen möchten:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 Staatliche Kontrolle

* **komplette DNS Festung (28 / 28 Prüfungen):** Doppelklick auf **`COMPROBAR.cmd`** oder ausführen:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + 1-Klick-Festung:** Doppelklick auf **`COMPROBAR_SNORT.cmd`** (oder `GESTOR_SNORT.cmd` für die 12 Managementoptionen) oder ausführen:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Wenn alle Tests `OK` markieren, ist Ihre Ausrüstung zu 100% gepanzert. Um nur Snort umzukehren, ohne AdGuard, Tor und GoodbyeDPI zu berühren, führen Sie `.\revert_snort.ps1` aus.
