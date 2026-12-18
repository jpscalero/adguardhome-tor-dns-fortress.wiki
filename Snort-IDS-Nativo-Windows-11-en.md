# 🔎 Snort 2.9.x IDS Native to Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Updated to **v2.2.10** · [Languages](Idiomas-en) 

> **Passive Real-time Perimetral Detection Cap (`Snort 2.9.20-WIN64 GRE` + `Npcap`), co-existing without conflict with `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) and `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Why Snort 2.9.x Win64 in passive mode (and not Snort 3)?

On Windows 11, **Snort 3 does not have stable native** support outside WSL / Linux. The **Snort 2.9.x Win64** branch (verified about `2.9.20-WIN64 GRE Build 82`) offers native capture using **Npcap** without virtualization or network overload and run as Windows (`SnortIDS`) service with reduced RAM consumption.

| Technical decision | Implementation at The Fortress | Reason |
| :--- | :--- | :--- |
| **IDS Engine** | `Snort 2.9.20-WIN64` at `C:\Snort\bin\snort.exe` | Natural stability x64 with `sf_engine.dll` / `sf_*.dll` preprocessors |
| **Driver capture** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Untouched NDIS LWF coexists with `WinDivert64.sys` (`GoodbyeDPI`) |
| **Operating Mode** | passive ids (`-A fast` to `C:\Snort\log\alert.ids`) | Zero risk of blocking `53` port or degradation of DNS latency |
| **Secure notification** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**failed - closed**) | Without silent fallback to `https-direct` only opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` group anti-spam bursts |

---

## 2. Architecture and Integration with The Fortress

```mermaid
flowchart LR
    LAN["🌐 Adaptador Físico LAN / Wi-Fi"] -->|"Copia pasiva L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Coexistencia sin interferencia"| LAN
    Snort -->|"Escribe alertas (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (SERVICIO LOCAL)"]
    Notify -->|"Lee URL cifrada DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed vía SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Red Tor"]
    Tor --> Ntfy["📱 Topic Privado ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Monitoriza SnortIDS, alert.ids y Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Comprime > 10 MB / Retiene 14 .zip"| AlertLog
```

---

## 3. Automated Deployment

The [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (or master installer with `-IncludeSnort`) script automates complete integration into Windows 11 / 10:

1. **Pre-flight without conflict:** Verifies `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` at `53` port and autodetects the actual LAN subnetwork, link door and activated `\Device\NPF_{GUID}` interface.
2. **DLS Mitigation x86:** The official Snort 2.9.20 Win64 installer copies 32-bit DLS Winpchap (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) at `C:\Snort\bin\`. The integrator automatically removes them to `C:\Snort\bin\legacy-x86-winpcap-bak\` and challenges `C:\Windows\System32\Npcap` at `PATH` and `AppEnvironmentExtra`.
3. **Validated Configure:** Generates `C:\Snort\etc\snort.conf` from `config/snort.conf.template` (with `config checksum_mode: none` to tolerate *TCP checksum offload*) and installs `config/local.rules` (55 rules). Valid with `snort.exe -T -c C:\Snort\etc\snort.conf`.
4.  **Service and tasks:** Registration `SnortIDS` track **NSSM** (`AppDirectory=C:\Snort\bin` Unit `npcap`), tasks `Snort_Notify_Watcher` (minimum privileges) `S-1-5-19`), `Snort_LogRotate` and `Snort_Health` (every 5 min, mutex share) `Global\\FortressSnortService` with watchdog), fixed Npcap `AdminOnly=1` and updates `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` and `snort-manager.ps1` coincide with the repository brother `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. The 55 Local Rules (`config/local.rules`)

All rules use dynamic variables (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), line format and range `SID 1000001` - `1000112`:

| SID range | Category | What's she picking up? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Monitoring Domains** | HTTP / SNI / DNS access to `facebook`, `instagram`, `tiktok` and `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / External** | `echo-request` between `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) and external pings |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NULL and payload polls `Nmap` To `:53` / `:80` of `$LOCAL_IP` and sweeping `$HOME_NET`  |
| `1000030` | **Access SSH** | TCP attempts to port `22` of the protected machine |
| `1000040` | **RDP Access** | TCP attempts at `3389` port at `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | UDP / TCP traffic port `53` from `$HOME_NET` to servers other than `127.0.0.1`, `$GATEWAY_IP` and `$LOCAL_IP` |
| `1000060`–`1000062` | **Local discovery** | Multicast traffic / broadcast `mDNS` (`5353`), `LLMNR` (`5355`) and `NBT-NS` (`137` / `138`) in LAN |
| `1000070`–`1000071` | **Attack WPAD** | HTTP / DNS consultations or requests with `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Ports Fortress** | DoT (`853`) outbound and outside attempts to internal ports (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Extended rules (2.2.7 +)** | SSH / RDP gross force, ICMP scans and Food, remote external accesses, Telnet / FTP / SMB / RDP / VNC / SSDP to the Internet, backdoor ports, ICMP exfiltration (`1000103` now `dsize:>512` rev: 2) and suspected users |
| `1000110`–`1000112` | **Download HTTP** | `.exe`, `.ps1` and `.bat` at the actual end of URI using `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) without false `.battery` or `/exec` |

---

## 5. Secure Push Alerts (`snort-notify.ps1`), Rotation and Watchdog

* **Topic high entropy encryption with DPAPI:** When deployed, a 128-bit (`fortress-snort-<32 hex>`) randomized topic with `DPAPI LocalMachine` at `C:\Snort\etc\notify.env` (`ACL` restricted to `SYSTEM`, `Administradores` and `SERVICIO LOCAL` / `S-1-5-19`) is generated.
* **Fail-closed privacy (v2.2.10):** with `SNORT_NTFY_VIA_TOR=1` (combination) **have no automatic Fallback to `https-direct`**. Direct sending is only allowed with `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (explicit opt-in that exposes the actual IP) or independently without Tor. Each attempt uses `--max-time 8` with 2 attempts and an ephemeral SOCKS5 credential (`--proxy-user`) to force another circuit. If Tor fails you will register `[WARN]` with the bug and outstanding events with backoff of 60 s to avoid blocking the reading of `alert.ids`. The URL / topic and token are never passed onto the command line (time file with restricted ACL deleted from `finally`).
* **Filling v2.2.10:** the `.curlcfg` time file is created empty, blends with `icacls` using actual ASids (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) and only copies are written if `$LASTEXITCODE` is 0 (if you miss: `acl-failed-<código>`) `VER_SNORT.exe` (Unsigned WinForms Visor, `FileVersion 0.0.0.0`) was withdrawn from `C:\Snort` and preserved as an outside backrest. use `COMPROBAR_SNORT.cmd` or `GESTOR_SNORT.cmd`.
* **Antispam and privacy:** Grape alert bursts (DIY suppression of general `20 s` / `60 s` at LAN discovery and top of 6 shipments each `15 s`) and hides internal octetes (`LAN(.xxx)`, `LAN-IPv6`).
*  **Full rotation:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) daily `03:30` and every `6 horas`: compress `alert.ids` while passing `10 MB` in `C:\Snort\log\archive\alert-*.ids.zip` (retains 14), purge catches `snort.log.*` more than 24 h, **conserves the latest 10 NSSM login** (`snort-service.stderr-*` / `stdout-*`) and broken `notify\snort-notify.log` a `.old` if more than 1 MB.
* **Watchdog (`watchdog.ps1`) and `Snort_Health`:** both watch `SnortIDS`, `snort.exe`, `alert.ids` and `Snort_Notify_Watcher`. share the `Global\\FortressSnortService` mutex so as to avoid re-initiating the service at once. The watch dog also restarts Tor if its output fails.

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

## 6. NPF interfaces and constraints on Windows 11

| NPF interface | Use at The Fortress | Notes and constraints |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **continuous service `SnortIDS`** | Capture of LAN traffic, leaking and multicast / broadcast traffic from third parties (p. 3) e. g mDNS). In Wi-Fi *and* (`Dot11Support=0`) adaptors, firmware 802.11 discard unicast intended exclusively for other LAN MTS |
| `\Device\NPF_Loopback` | **Timely audit under demand** | Capture `127.0.0.1` and local connections to your own IP. It's excluded from continuous service to avoid constant noise from `decoy_dns.js` and `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` in the browser does not come from Snort:** Snort operates in passive mode and doesn't block connections. If a legitimate domain (such as `netflix.com`) shows `ERR_ADDRESS_INVALID`, AdGuard Home is returning `0.0.0.0` using `filtering.blocked_services.ids` or a custom rule at `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Validation at 1 Clic and Cleaner Reversion

*  **Comprehensive verification:** Double-click **`COMPROBAR_SNORT.cmd`** (or run) `verify_snort.ps1`), that checks the complete suite **28/28** from The Fortress (`test_fortress.ps1`), status of `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 rules, reading / rotation of `alert.ids` homework `Snort_Notify_Watcher`, push ntfy by Tor and manifesto SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) offers 12 options: status, alerts, rules, configuration, verification, service, rotation, notifications, integrity, report, tasks and help.
*  **Complete and non-destructive reversion:** To completely remove Snort (`SnortIDS` tasks, `C:\Snort` and added inputs to `PATH`) restoring `watchdog.ps1` and `fortress.manifest.json` original **Untouched `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` and `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

See also reference report [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Relationship with `jpscalero/snort-fortress`:** Snort ids is also published as an independent repository and release (`jpscalero/snort-fortress` v1.1.0). At this repository, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` and `snort-logrotate.ps1` are identical to that version. `scripts/setup-snort.ps1` is the canonical implementation and `extras/snort/*.ps1` are compatibility wrappers.
