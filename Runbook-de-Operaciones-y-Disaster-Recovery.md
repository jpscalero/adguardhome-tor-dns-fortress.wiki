# 🚨 Runbook de Operaciones y Disaster Recovery (DR)

Este documento describe los procedimientos operativos estándar (SOP) para el mantenimiento diario, rotación criptográfica, actualización de binarios y recuperación ante desastres de la fortaleza.

---

## 🔄 1. Actualización Segura de AdGuard Home Core

Para actualizar la versión del motor de AdGuard Home sin perder tus listas, configuraciones ni bases de datos de estadísticas:

### Procedimiento Automatizado (PowerShell como Administrador):
```powershell
# 1. Detener el servicio temporalmente
Stop-Service AdGuardHome -Force

# 2. Realizar copia de seguridad inmediata de la configuración
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.pre-update.yaml" -Force

# 3. Ejecutar comando de auto-actualización del binario
& "C:\AdGuardHome\AdGuardHome.exe" -s restart -c "C:\AdGuardHome\AdGuardHome.yaml"

# 4. Verificar versión y estado
Get-Service AdGuardHome
& "C:\AdGuardHome\AdGuardHome.exe" --version
```

---

## 🧅 2. Rotación Forzada de Circuitos Tor (Nuevo Identificador de Salida)

Si un nodo de salida Tor experimenta lentitud o un sitio web específico presenta un CAPTCHA repetitivo, puedes forzar una nueva identidad y circuito de 3 saltos:

### Método Rápido (Reinicio Limpio del Servicio):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Mantenimiento y Compactación de Bases de Datos

Con el paso de los meses, los archivos SQLite `stats.db` y `sessions.db` pueden acumular fragmentación. Para mantener la latencia en 0 ms:

```powershell
# Detener el servicio
Stop-Service AdGuardHome -Force

# Truncar logs antiguos si superan 50 MB
$queryLog = "C:\AdGuardHome\data\querylog.json"
if ((Test-Path $queryLog) -and ((Get-Item $queryLog).Length -gt 50MB)) {
    Remove-Item $queryLog -Force
    Write-Host "🧹 QueryLog antiguo purgado." -ForegroundColor Cyan
}

# Reiniciar servicio
Start-Service AdGuardHome
```

---

## 🛠️ 4. Guías de Recuperación ante Desastres (Playbooks)

### Escenario A: Error de Sintaxis o YAML Corrupto
**Síntoma:** AdGuard Home no arranca y el servicio da error de tiempo de espera.
**Diagnóstico:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Recuperación:**
Restaura la plantilla original o la última copia de seguridad:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Escenario B: Una Actualización de Windows Reanudó `SharedAccess` en el Puerto 53
**Síntoma:** Tras un parche acumulativo o reinicio de Windows Update, el navegador arroja `DNS_PROBE_POSSIBLE`.
**Diagnóstico:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Si aparece `svchost.exe` en lugar de `AdGuardHome.exe`:
**Recuperación Inmediata (no destructiva; nunca modifica `ServiceDll`):**
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
sc.exe config SharedAccess start= disabled

# Restaura ServiceDll original si una version antigua lo altero
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'ServiceDll' -Value '%SystemRoot%\System32\ipnathlp.dll' -Type ExpandString -Force

Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($p -and $p.ProcessName -eq "svchost") { Stop-Process -Id $p.Id -Force }
}

Restart-Service AdGuardHome -Force
Clear-DnsClientCache
```

---

### Escenario C: Tor SOCKS5 Bloqueado o Agotamiento de Sockets
**Síntoma:** AdGuard Home está activo pero las consultas no resuelven (SERVFAIL continuo).
**Recuperación:**
El Watchdog (`watchdog.ps1`) resuelve esto automáticamente en 15 segundos. Para intervención manual:
```powershell
Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```
