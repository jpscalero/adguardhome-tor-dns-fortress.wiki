# 🚀 Guía de Instalación Rápida (1-Click)

Esta guía describe el procedimiento para desplegar la fortaleza DNS en una estación Windows 11 o Windows 10 desde cero.

---

## 📋 Requisitos Previos

1. **Sistema Operativo:** Windows 11 o 10 (64 bits).
2. **PowerShell:** Versión 5.1 (incluida en Windows) o PowerShell 7+.
3. **Software Base Recomendado:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extraer en `C:\AdGuardHome` (descargado y verificado automáticamente por `INSTALAR.cmd` si falta).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Instalar como servicio (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Instalar como servicio (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Para el puente DoH/Tor (`5336`), Centinela AI y Tráfico Señuelo.
   * **Opcional (IDS pasivo):** **[Npcap](https://npcap.com/)** (con *Loopback Support*) + **Snort 2.9.x Win64** en `C:\Snort` para activar la detección de red local y fugas con [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11).

---

## ⚡ Instalación Automatizada

### Opción A — Lanzador GUI 1-Click (Equipos Nuevos)
Haz doble clic en **`INSTALAR.cmd`** en la raíz del repositorio: eleva privilegios, descarga los binarios base verificando sus hashes SHA-256, crea credenciales y despliega la fortaleza completa.

### Opción B — PowerShell Avanzado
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

### Opción C — Añadir o Actualizar Snort 2.9.x IDS Independientemente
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
* **Snort 2.9.x IDS + Fortaleza en 1 clic:** Doble clic en **`COMPROBAR_SNORT.cmd`** o ejecuta:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Si todas las pruebas marcan `OK`, tu equipo está 100% blindado. Para revertir únicamente Snort sin tocar AdGuard, Tor ni GoodbyeDPI, ejecuta `.\revert_snort.ps1`.
