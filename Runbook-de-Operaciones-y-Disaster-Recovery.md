# 🚨 Runbook de Operaciones y Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Actualizado v2.2.10 (2026-12-18):** `snort-notify` fail-closed (revisar `[WARN]` en `C:\Snort\log\notify\snort-notify.log`), failsafe tolerante (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 opciones), `integrity-check.ps1 -Create/-Verify` y respaldos externos antes de tocar `C:\AdGuardHome` o `C:\Snort`. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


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

### Escenario C: Tor SOCKS5 Bloqueado, Censura o Agotamiento de Sockets
**Síntoma:** AdGuard Home está activo pero las consultas no resuelven (`SERVFAIL` continuo) o Tor no consigue salida.
**Recuperación:**
El Watchdog (`watchdog.ps1`) y `fortress-analyzer.ps1` reinician servicios y cambian al fallback configurado si es necesario. Para intervención manual:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Escenario D: El Navegador Muestra `ERR_ADDRESS_INVALID` en un Sitio Legítimo (p. ej. Netflix)
**Síntoma:** Al abrir una web concreta aparece `ERR_ADDRESS_INVALID` aunque otros sitios cargan con normalidad y el servicio `SnortIDS` está activo.
**Diagnóstico y solución:**
**Snort opera en modo IDS pasivo y nunca bloquea tráfico web.** Ese error ocurre cuando AdGuard Home responde `0.0.0.0` porque el servicio está bloqueado en `filtering.blocked_services.ids` o en una regla personalizada de `C:\AdGuardHome\AdGuardHome.yaml`:
1. Comprueba `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) o el panel web `http://127.0.0.1` > **Filtros** > **Servicios bloqueados**.
2. Desactiva el servicio correspondiente o añade excepción en **Reglas personalizadas**, y ejecuta `Clear-DnsClientCache`.

---

### Escenario E: Corte de Internet en Universidad, Portal Cautivo o usando VPN + DNS
Si el portátil pierde la red en una universidad (*eduroam*, portal cautivo, firewall bloqueando Tor) o al activar una VPN (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *ProtonVPN*, *Mullvad*) porque `failsafe-dns.ps1` / `fortress-analyzer.ps1` fuerzan `127.0.0.1` en la interfaz VPN y las reglas WFP bloquean `:53` / NRPT o `HaGeZi filter_52` bloquea el servidor VPN, consulta el playbook completo de convivencia y pausa temporal limpia en **[Redes-Universitarias-VPN-y-Cortes-de-Red](Redes-Universitarias-VPN-y-Cortes-de-Red)**.

---

## 🔎 4. Runbook de Snort 2.9.x IDS (`C:\Snort`)

### Comprobación en 1 Clic y Estado del Servicio
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Gestión Segura de Notificaciones Push (`ntfy` + DPAPI vía Tor)
```powershell
# Ver URL/topic privado actual (requiere Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente (128 bits) y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar alerta manual de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

### Rotación Manual de `alert.ids` y Reversión Segura de Snort
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. Verificación Cero Confianza (Comprobar que Nada es Falso)

Para validar desde fuera de las suites internas que todo bloquea, anonimiza, detecta en `alert.ids` y autorrecupera ante fallos reales, consulta las 8 pruebas empíricas y destructivas en **[Verificacion-Cero-Confianza-y-Auditorias](Verificacion-Cero-Confianza-y-Auditorias)**.

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
