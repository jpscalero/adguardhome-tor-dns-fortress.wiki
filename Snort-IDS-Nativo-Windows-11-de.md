# 🔎 Snort 2.9.x IDS Native zu Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Aktualisiert auf **v2.2.10** · [Sprachen](Idiomas-de)

> **Passive Real-time Perimetral Detection Cap (`Snort 2.9.20-WIN64 GRE` + `Npcap`), koexistierend ohne Konflikt mit `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) und `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Warum Snort 2.9.x Win64 im passiven Modus (und nicht Snort 3)?

Unter Windows 11 hat **Snort 3 keine stabile native**-Unterstützung außerhalb von WSL / Linux. Der**Snort 2.9.x Win64**-Zweig (über `2.9.20-WIN64 GRE Build 82` verifiziert) bietet eine native Erfassung mit**Npcap** ohne Virtualisierung oder Netzwerküberlastung und läuft als Windows-Dienst (`SnortIDS`) mit reduziertem RAM-Verbrauch.

| Technische Entscheidung | Umsetzung in der Festung | Grund |
| :--- | :--- | :--- |
| **IDS Motor** | `Snort 2.9.20-WIN64` bei `C:\Snort\bin\snort.exe` | Natürliche Stabilität x64 mit `sf_engine.dll` / `sf_*.dll` Präprozessoren |
| **Treibererfassung** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Unberührtes NDIS LWB koexistiert mit `WinDivert64.sys` (`GoodbyeDPI`) |
| **Betriebsart** | passive IDs (`-A fast` bis `C:\Snort\log\alert.ids`) | Null Risiko einer Blockierung des `53`-Ports oder einer Verschlechterung der DNS-Latenz |
| **Sichere Benachrichtigung**| `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**fehlgeschlagen - geschlossen**) | Ohne stillen Fallback zu `https-direct` nur Opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` Gruppe Anti-Spam Bursts |

---

## 2. Architektur und Integration mit der Festung

```mermaid
flowchart LR
    LAN["🌐 Physischer LAN-/WLAN-Adapter"] -->|"Passive L2-Kopie (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Koexistenz ohne Beeinträchtigung"| LAN
    Snort -->|"Schreibt Warnmeldungen (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (LOKALER DIENST)"]
    Notify -->|"Liest DPAPI-verschlüsselte URL"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed über SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Tor-Netzwerk"]
    Tor --> Ntfy["📱 Privates ntfy-Topic"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Überwacht SnortIDS, alert.ids und Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Komprimiert > 10 MB / behält 14 .zip-Dateien"| AlertLog
```

---

## 3. Automatisierte Bereitstellung

Das Skript [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (oder Master Installer mit `-IncludeSnort`) automatisiert die vollständige Integration in Windows 11 / 10:

1. **Vorflug ohne Konflikt:** verifiziert `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` am `53`-Port und erkennt automatisch das eigentliche LAN-Subnetz, die Linktür und die aktivierte `\Device\NPF_{GUID}`-Schnittstelle.
2. **DLS Mitigation x86:** Der offizielle Snort 2.9.20 Win64 Installer kopiert 32-Bit DLS Winpchap`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) `C:\Snort\bin\`. Der Integrator entfernt sie automatisch auf `C:\Snort\bin\legacy-x86-winpcap-bak\` und Herausforderungen `C:\Windows\System32\Npcap` bei `PATH` und `AppEnvironmentExtra`.
3. **Validierte Konfiguration:** generiert `C:\Snort\etc\snort.conf` aus `config/snort.conf.template` (mit `config checksum_mode: none`, um *TCP-Prüfsummenabladung* zu tolerieren) und installiert `config/local.rules` (55 Regeln). Gültig mit `snort.exe -T -c C:\Snort\etc\snort.conf`.
4. **Service und Aufgaben:**Registration `SnortIDS` track**NSSM** (`AppDirectory=C:\Snort\bin` Unit `npcap`), tasks `Snort_Notify_Watcher` (Mindestprivilegien) `S-1-5-19`, `Snort_LogRotate` und `Snort_Health` (alle 5 min, mutex share) `Global\\FortressSnortService` mit watchdog), Npcap `AdminOnly=1` fixiert und `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json` aktualisiert. `verify_snort.ps1` und `snort-manager.ps1` fallen mit dem Repository-Bruder `jpscalero/snort-fortress` v1.1.0 zusammen.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. Die 55 lokalen Regeln (`config/local.rules`)

Alle Regeln verwenden dynamische Variablen (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), Linienformat und Bereich `SID 1000001` - `1000112`:

| SID-Bereich | Kategorie | Was nimmt sie auf? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Monitoring Domains** | HTTP / SNI / DNS-Zugriff auf `facebook`, `instagram`, `tiktok` und `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / Externes** | `echo-request` zwischen `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) und externen Pings |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NULL und Nutzlastumfragen `Nmap` Zu `:53` / `:80` von `$LOCAL_IP` und geschwungenem `$HOME_NET` |
| `1000030` | **Access SSH** | TCP versucht `22` der geschützten Maschine zu portieren |
| `1000040` | **RDP-Zugang** | TCP-Versuche am `3389`-Port am `$HOME_NET` |
| `1000050`–`1000051` | **DNS-Leck (Port 53)** | UDP/TCP-Datenverkehr an Port `53` von `$HOME_NET` zu anderen Servern als `127.0.0.1`, `$GATEWAY_IP` und `$LOCAL_IP` |
| `1000060`–`1000062` | **Lokale Entdeckung** | Multicast Traffic / Broadcast `mDNS` (`5353`), `LLMNR` (`5355`) und `NBT-NS` (`137` / `138`) in LAN |
| `1000070`–`1000071` | **Angriff WPAD** | HTTP / DNS Konsultationen oder Anfragen mit `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Hafenfestung** | DoT (`853`) ausgehende und externe Versuche zu internen Ports (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Erweiterte Regeln (2.2.7 +)** | SSH / RDP Bruttokraft, ICMP-Scans und Lebensmittel, externe Fernzugriffe, Telnet / FTP / SMB / RDP / VNC / SSDP zum Internet, Backdoor-Ports, ICMP-Exfiltration (`1000103` jetzt `dsize:>512` rev:) 2 und verdächtige Benutzer |
| `1000110`–`1000112` | **Download HTTP** | `.exe`, `.ps1` und `.bat` am tatsächlichen Ende des URI mit `pcre:"/\.ext([?#]|$)/iU"` (rev:) 2) ohne falsches `.battery` oder `/exec` |

---

## 5. Secure Push Alerts (`snort-notify.ps1`), Rotation und Watchdog

* **Topic High Entropy Verschlüsselung mit DPAPI:** Wird ein 128-Bit (`fortress-snort-<32 hex>`) randomisiertes Thema mit `DPAPI LocalMachine` bei `C:\Snort\etc\notify.env` (`ACL` beschränkt auf `SYSTEM`, `Administradores` und `SERVICIO LOCAL` / `S-1-5-19`) generiert.
* **Nicht geschlossene Privatsphäre (v2.2.10):**mit `SNORT_NTFY_VIA_TOR=1` (Kombination)**haben keinen automatischen Fallback zu `https-direct`**. Direktes Senden ist nur mit `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (explizites Opt-in, das die eigentliche IP freilegt) oder unabhängig ohne Tor erlaubt. Jeder Versuch verwendet `--max-time 8` mit 2 Versuchen und einem ephemeren SOCKS5-Berechtigung (`--proxy-user`), um eine andere Schaltung zu erzwingen. Wenn Tor fehlschlägt, registrieren Sie `[WARN]` mit dem Fehler und ausstehenden Ereignissen mit einem Backoff von 60 s, um das Lesen von `alert.ids` nicht zu blockieren. URL/Thema und Token werden nie an die Kommandozeile übergeben (Zeitdatei mit eingeschränkter ACL aus `finally` gelöscht).
* **Füllung v2.2.10:** Die `.curlcfg`-Zeitdatei wird leer erstellt, mit `icacls` unter Verwendung von tatsächlichen ASids (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) gemischt und es werden nur Kopien geschrieben, wenn `$LASTEXITCODE` 0 ist (wenn Sie Folgendes verpassen: `acl-failed-<código>` `VER_SNORT.exe` (Unsigned WinForms Visor, `FileVersion 0.0.0.0`) wurde aus `C:\Snort` zurückgezogen und als Außenlehne konserviert. `COMPROBAR_SNORT.cmd` oder `GESTOR_SNORT.cmd` verwenden.
* **Antispam und Privatsphäre:** Traubenalarm (DIY Unterdrückung von allgemeinen `20 s` / `60 s` bei LAN Entdeckung und Spitze von 6 Sendungen je `15 s`) und verbirgt interne Oktette (`LAN(.xxx)`, `LAN-IPv6`).
* **Vollrotation:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) täglich `03:30` und jedes `6 horas`: komprimieren `alert.ids` beim Passieren `10 MB` in `C:\Snort\log\archive\alert-*.ids.zip` (behält 14), Purge fängt `snort.log.*` mehr als 24 h, **speichert die neuesten 10 NSSM Login** (`snort-service.stderr-*` / `stdout-*`) und gebrochen `notify\snort-notify.log` ein `.old`, wenn mehr als 1 MB.
* **Watchdog (`watchdog.ps1`) und `Snort_Health`:** sehen beide `SnortIDS`, `snort.exe`, `alert.ids` und `Snort_Notify_Watcher`. Teilen Sie den `Global\\FortressSnortService`-Mutex, um zu vermeiden, dass der Dienst sofort wieder gestartet wird. Der Wachhund startet auch Tor neu, wenn seine Ausgabe fehlschlägt.

```powershell
# Consultar la URL/topic actual para suscribir el móvil en ntfy (Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar notificación de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

---

## 6. NPF-Schnittstellen und Einschränkungen unter Windows 11

| NPF-Schnittstelle | Verwendung in der Festung | Anmerkungen und Einschränkungen |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **kontinuierlicher Service `SnortIDS`** | Erfassung von LAN-Traffic, Leaking und Multicast / Broadcast-Traffic von Dritten (S. 4). 3) e. g mDNS. In Wi-Fi *und* (`Dot11Support=0`) Adapter, Firmware 802.11 verwerfen Unicast ausschließlich für andere LAN MTS |
| `\Device\NPF_Loopback` | **Rechtzeitiges Audit nach Bedarf** | Erfassen Sie `127.0.0.1` und lokale Verbindungen zu Ihrer eigenen IP. Es ist vom Dauerbetrieb ausgeschlossen, um konstantes Rauschen von `decoy_dns.js` und `doh-tor-bridge.js` zu vermeiden: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` im Browser kommt nicht von Snort:** Snort arbeitet im passiven Modus und blockiert keine Verbindungen. Wenn eine legitime Domain (z. B. `netflix.com`) `ERR_ADDRESS_INVALID` anzeigt, gibt AdGuard Home `0.0.0.0` mit `filtering.blocked_services.ids` oder einer benutzerdefinierten Regel bei `C:\AdGuardHome\AdGuardHome.yaml` zurück.

---

## 7. Validierung bei 1 Clic und Cleaner Reversion

* **Umfassende Verifizierung:**Doppelklicken Sie auf**`COMPROBAR_SNORT.cmd`**(oder laufen) `verify_snort.ps1`), das die komplette Suite**28/28**von The Fortress (`test_fortress.ps1`), Status von `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 Regeln, Lesen / Rotation von `alert.ids` Hausaufgaben `Snort_Notify_Watcher`, Push ntfy von Tor und Manifest SHA-256.**`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) bietet 12 Optionen: Status, Warnungen, Regeln, Konfiguration, Überprüfung, Dienst, Rotation, Benachrichtigungen, Integrität, Bericht, Aufgaben und Hilfe.
* **Vollständige und zerstörungsfreie Reversion:**Um Snort vollständig zu entfernen (`SnortIDS`-Aufgaben, `C:\Snort` und hinzugefügte Eingaben zu `PATH`) Wiederherstellung von `watchdog.ps1` und `fortress.manifest.json` Original**Unberührt `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` und `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Siehe auch Referenzbericht [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Beziehung zu `jpscalero/snort-fortress`:** Snort ids wird auch als unabhängiges Repository und Release veröffentlicht (`jpscalero/snort-fortress` v1.1.0). In diesem Repository sind `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` und `snort-logrotate.ps1` mit dieser Version identisch. `scripts/setup-snort.ps1` ist die kanonische Implementierung und `extras/snort/*.ps1` sind Kompatibilitäts-Wrapper.
