# 🚀 Guía de Instalación Rápida (1-Click)

Esta guía describe el procedimiento para desplegar la fortaleza DNS en una estación Windows 11 o Windows 10 desde cero.

---

## 📋 Requisitos Previos

1. **Sistema Operativo:** Windows 11 o 10 (64 bits).
2. **PowerShell:** Versión 5.1 (incluida en Windows) o PowerShell 7+.
3. **Software Base Recomendado:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extraer en `C:\AdGuardHome`.
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Instalar como servicio (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Instalar como servicio.
   * **[Node.js](https://nodejs.org/):** Para los scripts Centinela AI y Tráfico Señuelo.

---

## ⚡ Instalación Automatizada

1. Abre **PowerShell como Administrador** (clic derecho en el menú Inicio > *Terminal (Administrador)* o *Windows PowerShell (Administrador)*).
2. Clona el repositorio oficial:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Ejecuta el script instalador:
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

El script se encargará automáticamente de:
* Aplicar el fix de registro `IcsDnsEnabled` para el puerto 53.
* Desplegar la plantilla de configuración blindada en `C:\AdGuardHome\AdGuardHome.yaml`.
* Copiar los módulos Centinela AI, Decoy y Watchdog.
* Configurar los adaptadores de red activos para apuntar a `127.0.0.1`.
* Crear la tarea programada `AdGuardHome_Fortress_Watchdog` para arranque automático con el sistema.
* Purgar la caché local de Windows (`Clear-DnsClientCache`).
* Lanzar la suite de diagnóstico `test_fortress.ps1`.

---

## 🧪 Comprobación de Estado

Para verificar en cualquier momento la operatividad de los 6 pilares de la fortaleza:
```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```
Si todas las pruebas marcan `OK`, tu equipo está 100% blindado.
