# 🚨 Runbook of Operations and Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Updated v2.2.10 (2026-12-18):** `snort-notify` failed (check `[WARN]` at `C:\Snort\log\notify\snort-notify.log`), tolerant Failsecure (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 options), `integrity-check.ps1 -Create/-Verify` and external backups before playing `C:\AdGuardHome` or `C:\Snort`. · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


The document describes the standard operating procedures (SOP) for daily maintenance, cryptographic rotation, binary update and fort disaster recovery.

---

## 🔄 1. Secure AdGuard Home Core Updating

To update the AdGuard Home engine version without losing your lists, settings and statistical databases:

### Automated procedure (PowerShell as Administrator):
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

## 🧅 2. Tor (New Departure Identifier)

If a Tor output node experiences slow or a dedicated website has a repetitive CAPTCHA, you can force a new 3-leapt identity and circuit:

### Rapid Method (Clean Service Reinitiation):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Database Maintenance and Compact

Over the months, SQLite `stats.db` and `sessions.db` files can accumulate fragmentation. To maintain latency at 0 ms:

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

## 🛠️ 4. Disaster Recovery Guidelines (Playbooks)

### Scenario A: Intax or corrupt YAML error
**Symptoms:** AdGuard Home does not start and the service gives bad waiting time.
**Diagnosis:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Recovery:**
Reforms the original template or last back up:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Scenario B: A Windows Updating Reanudó `SharedAccess` at port 53
**Symptoms:** Following an accumulation patch or Windows Update reset, the browser throws `DNS_PROBE_POSSIBLE`.
**Diagnosis:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
If `svchost.exe` appears instead of `AdGuardHome.exe`:
**Immediate Recovery (non-destructive) never modifies `ServiceDll`):**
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

### Scenario C: Tor SOCKS5 Closed, Censorship or Socket Exhaustion
**Symptoms:** AdGuard Home is active but the consultations do not solve (`SERVFAIL` continuous) or Tor does not get an end.
**Recovery:**
The Watchdog (`watchdog.ps1`) and `fortress-analyzer.ps1` re-start services and shift to the configured fallback if necessary. For manual intervention:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Scenario D: The Browser Samples `ERR_ADDRESS_INVALID` at a Legitimer Site (p. 3) e. g Netflix)
**Symptoms:** `ERR_ADDRESS_INVALID` appears while other sites normally load and the `SnortIDS` service is activated.
**Diagnosis and solution:**
**Snort operates in passive IDS mode and never blocks web traffic.** That error happens when AdGuard Home responds `0.0.0.0` because the service is blocked in `filtering.blocked_services.ids` or a custom `C:\AdGuardHome\AdGuardHome.yaml` rule:
1. Check `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) or `http://127.0.0.1` web panel > **Filters** > **Closed Services**.
2. Fold the service or add exception to **custom rules** and run `Clear-DnsClientCache`.

---

### Scenario E: Internet cut at University, Causing Portal or using VPN + DNS
If the laptop lose its network at a university (*eduroam*, captive portal, firewall blocking Tor) or while activates a VPN (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` force `127.0.0.1` at VPN interface and WFP rules block `:53` / NRPT or `HaGeZi filter_52` block the VPN server, check out the complete playbook of co-existence and clear time pause at **[Rees-Universitary-VPN-and -Course-from -Red](Redes-Universitarias-VPN-y-Cortes-de-Red-en)**.

---

## 🔎 4. Snort's Runbook 2.9.x ids (`C:\Snort`)

### Check 1 Clic and Service Status
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Secure Management of Push Notifics (`ntfy` + DPAPI via Tor)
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

### `alert.ids` Manual Rotation and Safer Snort Reversion
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. zero confidence check (check that nothing's false)

To validate from outside internal suites that every block, anonymiza, detects at `alert.ids` and autorectimatates with actual malfunctions, check with the 8 empirical and destructive tests at **[Verificaciones -Jero-Consuanza -and -](Verificacion-Cero-Confianza-y-Auditorias-en)** Audits.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
