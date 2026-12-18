# 🔎 Snort 2.9.x IDS Nativo en Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Actualizado para **v2.2.10** · [Idiomas](Idiomas)

> **Capa pasiva de detección perimetral en tiempo real (`Snort 2.9.20-WIN64 GRE` + `Npcap`), coexistiendo sin conflicto con `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) y `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. ¿Por qué Snort 2.9.x Win64 en modo pasivo (y no Snort 3)?

En Windows 11, **Snort 3 no cuenta con soporte nativo estable** fuera de WSL/Linux. La rama **Snort 2.9.x Win64** (verificada sobre `2.9.20-WIN64 GRE Build 82`) ofrece captura nativa mediante **Npcap** sin virtualización ni sobrecarga de red, ejecutándose como servicio Windows (`SnortIDS`) con consumo de RAM reducido.

| Decisión técnica | Implementación en The Fortress | Motivo |
| :--- | :--- | :--- |
| **Motor IDS** | `Snort 2.9.20-WIN64` en `C:\Snort\bin\snort.exe` | Estabilidad nativa x64 con preprocesadores `sf_engine.dll` / `sf_*.dll` |
| **Driver de captura** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Coexiste en NDIS LWF sin tocar `WinDivert64.sys` (`GoodbyeDPI`) |
| **Modo de operación** | IDS pasivo (`-A fast` hacia `C:\Snort\log\alert.ids`) | Cero riesgo de bloquear el puerto `53` ni degradar la latencia DNS |
| **Notificación segura** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**fail-closed**) | Sin fallback silencioso a `https-direct`; solo opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`; agrupa ráfagas anti-spam |

---

## 2. Arquitectura e Integración con The Fortress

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

## 3. Despliegue Automatizado

El script [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (o el instalador maestro con `-IncludeSnort`) automatiza la integración completa en Windows 11/10:

1. **Pre-flight sin conflictos:** Verifica `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` en puerto `53` y autodetecta la subred LAN real, puerta de enlace e interfaz `\Device\NPF_{GUID}` activa.
2. **Mitigación de DLLs x86:** El instalador oficial de Snort 2.9.20 Win64 copia DLLs WinPcap de 32 bits (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) en `C:\Snort\bin\`. El integrador las aparta automáticamente a `C:\Snort\bin\legacy-x86-winpcap-bak\` y antepone `C:\Windows\System32\Npcap` en `PATH` y `AppEnvironmentExtra`.
3. **Configuración validada:** Genera `C:\Snort\etc\snort.conf` desde `config/snort.conf.template` (con `config checksum_mode: none` para tolerar *TCP checksum offload*) e instala `config/local.rules` (55 reglas). Valida con `snort.exe -T -c C:\Snort\etc\snort.conf`.
4. **Servicio y tareas:** Registra `SnortIDS` vía **NSSM** (`AppDirectory=C:\Snort\bin`, dependencia `npcap`), las tareas `Snort_Notify_Watcher` (privilegios mínimos `S-1-5-19`), `Snort_LogRotate` y `Snort_Health` (cada 5 min, mutex compartido `Global\\FortressSnortService` con el watchdog), fija Npcap `AdminOnly=1` y actualiza `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` y `snort-manager.ps1` coinciden con el repositorio hermano `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. Las 55 Reglas Locales (`config/local.rules`)

Todas las reglas usan variables dinámicas (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), formato de una línea y rango `SID 1000001`–`1000112`:

| Rango SID | Categoría | Qué detecta |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Dominios monitorizados** | Accesos HTTP/SNI/DNS a `facebook`, `instagram`, `tiktok` y `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / Externo** | `echo-request` entre equipos de `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) y pings externos |
| `1000020`–`1000028` | **Escaneos Nmap** | Sondeos SYN, FIN, XMAS, NULL y payload `Nmap` hacia `:53`/`:80` de `$LOCAL_IP` y barridos en `$HOME_NET` |
| `1000030` | **Acceso SSH** | Intentos TCP hacia el puerto `22` de la máquina protegida |
| `1000040` | **Acceso RDP** | Intentos TCP hacia el puerto `3389` en `$HOME_NET` |
| `1000050`–`1000051` | **Fuga DNS (:53)** | Tráfico UDP/TCP puerto `53` desde `$HOME_NET` hacia servidores distintos de `127.0.0.1`, `$GATEWAY_IP` y `$LOCAL_IP` |
| `1000060`–`1000062` | **Descubrimiento local** | Tráfico multicast/broadcast `mDNS` (`5353`), `LLMNR` (`5355`) y `NBT-NS` (`137`/`138`) en LAN |
| `1000070`–`1000071` | **Ataque WPAD** | Consultas o peticiones HTTP/DNS con `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Puertos Fortress** | Salidas DoT (`853`) directas fuera de Tor e intentos externos hacia puertos internos (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Reglas ampliadas (2.2.7+)** | Fuerza bruta SSH/RDP, escaneos y flood ICMP, accesos remotos externos, Telnet/FTP/SMB/RDP/VNC/SSDP hacia Internet, puertos backdoor, exfiltración ICMP (`1000103` ahora `dsize:>512` rev:2) y user-agents sospechosos |
| `1000110`–`1000112` | **Descargas HTTP** | `.exe`, `.ps1` y `.bat` al final real de la URI mediante `pcre:"/\.ext([?#]|$)/iU"` (rev:2), sin falsos positivos en `.battery` o `/exec` |

---

## 5. Alertas Push Seguras (`snort-notify.ps1`), Rotación y Watchdog

* **Topic de alta entropía cifrado con DPAPI:** Al desplegar, se genera un topic aleatorio de 128 bits (`fortress-snort-<32 hex>`) cifrado con `DPAPI LocalMachine` en `C:\Snort\etc\notify.env` (`ACL` restringida a `SYSTEM`, `Administradores` y `SERVICIO LOCAL` / `S-1-5-19`).
* **Privacidad fail-closed (v2.2.10):** con `SNORT_NTFY_VIA_TOR=1` (modo conjunto) **no hay fallback automático a `https-direct`**. El envío directo solo se permite con `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (opt-in explícito que expone la IP real) o en modo autónomo sin Tor. Cada intento usa `--max-time 8`, con 2 intentos y credencial SOCKS5 efímera (`--proxy-user`) para forzar otro circuito; si Tor falla se registra `[WARN]` con el error y los eventos pendientes, con backoff de 60 s para no bloquear la lectura de `alert.ids`. La URL/topic y el token nunca se pasan en la línea de comandos (fichero temporal con ACL restringida borrado en `finally`).
* **Endurecimiento v2.2.10:** el fichero temporal `.curlcfg` se crea vacío, se blinda con `icacls` usando SIDs reales (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) y solo se escriben credenciales si `$LASTEXITCODE` es 0 (si falla: `acl-failed-<código>`); `VER_SNORT.exe` (visor WinForms sin firma, `FileVersion 0.0.0.0`) se retiró de `C:\Snort` y se conserva en respaldo externo; usa `COMPROBAR_SNORT.cmd` o `GESTOR_SNORT.cmd`.
* **Anti-spam y privacidad:** Agrupa ráfagas de alertas (supresión por SID de `20 s` generales / `60 s` en descubrimiento LAN y tope de 6 envíos cada `15 s`) y oculta los octetos internos (`LAN(.xxx)`, `LAN-IPv6`).
* **Rotación completa:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) ejecuta diariamente a las `03:30` y cada `6 horas`: comprime `alert.ids` al superar `10 MB` en `C:\Snort\log\archive\alert-*.ids.zip` (retiene 14), purga capturas `snort.log.*` de más de 24 h, **conserva los 10 logs NSSM más recientes** (`snort-service.stderr-*`/`stdout-*`) y rota `notify\snort-notify.log` a `.old` si supera 1 MB.
* **Watchdog (`watchdog.ps1`) y `Snort_Health`:** ambos vigilan `SnortIDS`, `snort.exe`, `alert.ids` y `Snort_Notify_Watcher`; comparten el mutex `Global\\FortressSnortService` para no reiniciar el servicio a la vez. El watchdog también reinicia Tor si su salida falla.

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

## 6. Interfaces NPF y Limitaciones en Windows 11

| Interfaz NPF | Uso en The Fortress | Notas y limitaciones |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **Servicio continuo `SnortIDS`** | Captura tráfico LAN, fugas salientes y tráfico multicast/broadcast de terceros (p. ej. mDNS). En adaptadores Wi-Fi *managed* (`Dot11Support=0`), el firmware 802.11 descarta unicast dirigido exclusivamente a otras MACs de la LAN |
| `\Device\NPF_Loopback` | **Auditoría puntual bajo demanda** | Captura `127.0.0.1` y conexiones locales hacia tu propia IP. Se excluye del servicio continuo para evitar ruido constante de `decoy_dns.js` y `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` en el navegador no proviene de Snort:** Snort opera en modo pasivo y no bloquea conexiones. Si un dominio legítimo (como `netflix.com`) muestra `ERR_ADDRESS_INVALID`, AdGuard Home está devolviendo `0.0.0.0` mediante `filtering.blocked_services.ids` o una regla personalizada en `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Validación en 1 Clic y Reversión Limpia

* **Verificación integral:** Haz doble clic en **`COMPROBAR_SNORT.cmd`** (o ejecuta `verify_snort.ps1`), que comprueba la suite completa **28/28** de The Fortress (`test_fortress.ps1`), estado de `SnortIDS` + `npcap` + `WinDivert`, `snort -T`, 55 reglas, lectura/rotación de `alert.ids`, tarea `Snort_Notify_Watcher`, push ntfy por Tor y manifiesto SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) ofrece 12 opciones: estado, alertas, reglas, configuración, verificación, servicio, rotación, notificaciones, integridad, informe, tareas y ayuda.
* **Reversión completa y no destructiva:** Para retirar por completo Snort (`SnortIDS`, tareas, `C:\Snort`, entradas añadidas al `PATH`) restaurando el `watchdog.ps1` y `fortress.manifest.json` originales **sin tocar `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` ni `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Consulta también el informe de referencia [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Relación con `jpscalero/snort-fortress`:** Snort IDS se publica también como repositorio y release independientes (`jpscalero/snort-fortress` v1.1.0). En este repositorio, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` y `snort-logrotate.ps1` se mantienen idénticos a esa versión; `scripts/setup-snort.ps1` es la implementación canónica y `extras/snort/*.ps1` son wrappers de compatibilidad.
