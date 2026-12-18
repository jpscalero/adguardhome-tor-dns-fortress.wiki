# 🚀 Guía de Instalación Rápida (1-Click)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Actualizado para **v2.2.10** · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Esta guía describe el procedimiento para desplegar la fortaleza DNS en una estación Windows 11 o Windows 10 desde cero.

---

## 📋 Requisitos Previos

1. **Sistema Operativo:** Windows 11 o 10 (64 bits).
2. **PowerShell:** Versión 5.1 (incluida en Windows) o PowerShell 7+.
3. **Software Base Recomendado:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extraer en `C:\AdGuardHome` (descargado y verificado automáticamente (SHA-256 + Authenticode) por `INSTALAR-TODO.cmd` si falta).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Instalar como servicio (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Instalar como servicio (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Para el puente DoH/Tor (`5336`), Centinela AI y Tráfico Señuelo.
   * **Opcional (IDS pasivo):** **[Npcap](https://npcap.com/)** (con *Loopback Support*) + **Snort 2.9.x Win64** en `C:\Snort` para activar la detección de red local y fugas con [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11).

---

## ⚡ Instalación Automatizada

### Opción A — Instalación en un paso (Equipos Nuevos, recomendada v2.2.10)
Haz doble clic en **`INSTALAR-TODO.cmd`** en la raíz del repositorio: eleva privilegios, descarga **AdGuard Home v1.0.0**, **Tor Expert Bundle 16.0.4** y **GoodbyeDPI 0.2.2** con **SHA-256 fijado y Authenticode** verificado (aborta con código 1 si no coinciden), completa el asistente de AdGuard Home por API sin abrir el navegador y sin pasar contraseñas por la línea de comandos (fichero efímero con ACL `SYSTEM`/`Administradores`), aplica la fortaleza y comprueba el resultado. Snort es opcional y se pregunta al final.

> **Novedades de seguridad v2.2.10:** `asistente-adguard.ps1` escribe la contraseña real (`$panelSecret`) en `PANEL-CREDENCIALES.txt` con ACL blindada y limpia la variable de memoria; `snort-notify.ps1` crea el `.curlcfg` vacío, valida la ACL con SIDs reales y `$LASTEXITCODE` y solo entonces escribe credenciales; hashes SHA-256 idénticos repo↔`C:\Snort` (CRLF) y `VER_SNORT.exe` sin firma retirado; `failsafe-dns.ps1` usa sonda UDP real con 6,5 s de timeout y reintentos; `test_fortress.ps1` admite `-Pause`; el manifiesto SHA-256 se regenera al final. La vía manual con `INSTALAR.cmd` sigue disponible como Opción B.

### Opción B — PowerShell avanzado (instalación manual)
1. Abre **PowerShell como Administrador** (clic derecho en el menú Inicio > *Terminal (Administrador)* o *Windows PowerShell (Administrador)*).
2. Clona el repositorio oficial:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Ejecuta el script instalador (añade `-IncludeSnort` si ya tienes Npcap/Snort y deseas integrar el IDS en la misma pasada):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

El script se encargará automáticamente de:
* Aplicar el fix de registro `IcsDnsEnabled` para el puerto 53 (sin modificar `ServiceDll`).
* Desplegar `AdGuardHome.template.yaml`, el puente DoH/Tor (`5336`), Centinela AI, Decoy, Watchdog y `fortress-analyzer.ps1`.
* Configurar todos los adaptadores no-loopback activos para apuntar a `127.0.0.1` (`::1` solo si IPv6 está activo) y endurecer protocolos (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Cifrar secretos de `config\.env` con **DPAPI** (`protect-env-secrets.ps1`), blindar ACLs/manifiesto SHA-256 (`protect-fortress.ps1`) y aplicar reglas firewall anti-fuga (`853/TCP`, `853/UDP`, `5353`, IPs DoH `443`).
* Crear las tareas programadas (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, rotación opt-in) y opcionalmente integrar **Snort IDS** (`scripts\setup-snort.ps1`).
* Lanzar la suite de diagnóstico `test_fortress.ps1` (**28 comprobaciones**).

### Opción C — Añadir o actualizar Snort 2.9.x IDS (55 reglas) de forma independiente
Si The Fortress ya está instalado y deseas sumar la capa pasiva de Snort:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 Comprobación de Estado

* **Fortaleza DNS completa (28/28 checks):** Doble clic en **`COMPROBAR.cmd`** o ejecuta:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + Fortaleza en 1 clic:** Doble clic en **`COMPROBAR_SNORT.cmd`** (o `GESTOR_SNORT.cmd` para las 12 opciones de gestión) o ejecuta:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Si todas las pruebas marcan `OK`, tu equipo está 100% blindado. Para revertir únicamente Snort sin tocar AdGuard, Tor ni GoodbyeDPI, ejecuta `.\revert_snort.ps1`.
