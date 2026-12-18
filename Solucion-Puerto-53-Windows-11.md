# 🛠️ Solución Definitiva al Conflicto del Puerto 53 en Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Actualizado v2.2.10 (2026-12-18):** documentación alineada con v2.2.10; el failsafe con sonda UDP real y la verificación de integridad refuerzan la recuperación del puerto 53 sin tocar `ServiceDll`. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Este artículo documenta el procedimiento técnico de bajo nivel para resolver la colisión entre el servicio `SharedAccess` (ICS / Hyper-V) y los servidores DNS locales como **AdGuard Home**.

---

## 🔍 Descripción del Problema

En Windows 11, el servicio del sistema `SharedAccess` (Conexión compartida a Internet) es iniciado de manera persistente por el **Servicio de Red de Host (`hns`)** o por el **Default Switch de Hyper-V** (`vEthernet (Default Switch)`).

La biblioteca `C:\Windows\System32\ipnathlp.dll` inicia un servidor proxy DNS en `0.0.0.0:53 UDP` con la directiva `SO_EXCLUSIVEADDRUSE`.

### Consecuencias
1. AdGuard Home no puede abrir el puerto `53 UDP` en IPv4 (`127.0.0.1` o `0.0.0.0`), arrojando el error `WSAEACCES (10013)`.
2. AdGuard Home solo logra escuchar en IPv6 (`[::]:53`).
3. Las peticiones DNS de los navegadores (Brave, Chrome) caen en el proxy de `SharedAccess`, el cual no soporta consultas asíncronas ni registros `HTTPS` (Tipo 65), provocando en el navegador el estado de bloqueo:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 Procedimiento de Reparación Permanente

Ejecuta los siguientes comandos en una consola de **PowerShell como Administrador**:

### 1. Desactivación del Proxy DNS Interno en el Registro
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralización del Servicio sin Alterar DLLs Protegidas
*(Nota: no se modifica `ServiceDll`. Si una versión temprana la cambió a `ipnathlp.dll.disabled`, restáurala con `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Terminación de Procesos Conflictivos
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Enlace Explícito en `AdGuardHome.yaml`
Edita `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Reinicia el servicio:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ Verificación del Resultado

Ejecuta en PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Salida esperada:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
El puerto `53` queda 100% liberado y en control exclusivo de AdGuard Home.

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
