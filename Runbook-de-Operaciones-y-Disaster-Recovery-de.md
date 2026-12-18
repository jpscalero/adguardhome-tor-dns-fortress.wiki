# 🚨 Runbook of Operations und Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** `snort-notify` fehlgeschlagen (siehe `[WARN]` bei `C:\Snort\log\notify\snort-notify.log`), tolerant Failsecure (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 Optionen), `integrity-check.ps1 -Create/-Verify` und externe Backups vor dem Spielen von `C:\AdGuardHome` oder `C:\Snort`. · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Das Dokument beschreibt die Standardbetriebsverfahren (SOP) für die tägliche Wartung, kryptographische Rotation, binäre Aktualisierung und Fort Disaster Recovery.

---

## 🔄 1. Sicheres AdGuard Home Core Update

So aktualisieren Sie die AdGuard Home-Motorversion, ohne Ihre Listen, Einstellungen und statistischen Datenbanken zu verlieren:

### Automatisierte Prozedur (PowerShell als Administrator):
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

Wenn ein Tor-Ausgabeknoten langsam ist oder eine dedizierte Website ein sich wiederholendes CAPTCHA hat, können Sie eine neue dreistufige Identität und Schaltung erzwingen:

### Schnelle Methode (Clean Service Reinitiation):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Datenbankwartung und Compact

Im Laufe der Monate können SQLite `stats.db`- und `sessions.db`-Dateien Fragmentierung ansammeln. Um die Latenz bei 0 ms aufrechtzuerhalten:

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

## 🛠️ 4. Disaster Recovery Richtlinien (Playbooks)

### Szenario A: Intax oder korrupter YAML Fehler
**Symptome:** AdGuard Home startet nicht und der Dienst bietet schlechte Wartezeiten.
**Diagnose:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Wiederfindung:**
Reformiert die ursprüngliche Vorlage oder zuletzt zurück:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Szenario B: Ein Windows-Update Reanudó `SharedAccess` am Port 53
**Symptome:** Nach einem Akkumulations-Patch oder Windows Update-Reset wirft der Browser `DNS_PROBE_POSSIBLE`.
**Diagnose:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Wenn `svchost.exe` anstelle von `AdGuardHome.exe` erscheint:
**Sofortige Wiederherstellung (nicht destruktiv) ändert sich nie `ServiceDll`):**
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

### Szenario C: Tor SOCKS5 geschlossen, Zensur oder Socket Erschöpfung
**Symptome:** AdGuard Home ist aktiv, aber die Konsultationen lösen sich nicht (`SERVFAIL` kontinuierlich) oder Tor bekommt kein Ende.
**Wiederfindung:**
Der Watchdog (`watchdog.ps1`) und `fortress-analyzer.ps1` starten die Dienste neu und wechseln bei Bedarf zum konfigurierten Fallback. Für manuelle Eingriffe:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Szenario D: Der Browser Samples `ERR_ADDRESS_INVALID` auf einer legitimeren Website (S. 1). 3) e. g Netflix
**Symptome:** `ERR_ADDRESS_INVALID` wird angezeigt, während andere Websites normalerweise geladen werden und der `SnortIDS`-Dienst aktiviert ist.
**Diagnose und Lösung:**
**Snort arbeitet im passiven IDS-Modus und blockiert niemals den Webverkehr.** Dieser Fehler tritt auf, wenn AdGuard Home auf `0.0.0.0` antwortet, weil der Dienst in `filtering.blocked_services.ids` oder einer benutzerdefinierten `C:\AdGuardHome\AdGuardHome.yaml`-Regel blockiert ist:
1. Überprüfen Sie `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) oder `http://127.0.0.1` Web-Panel > **Filter** > **Closed Services**.
2. Falten Sie den Dienst oder fügen Sie eine Ausnahme zu **benutzerdefinierten Regeln** hinzu und führen Sie `Clear-DnsClientCache` aus.

---

### Szenario E: Internet-Cut an der Universität, verursacht Portal oder mit VPN + DNS
Wenn der Laptop sein Netzwerk an einer Universität verliert (*eduroam*, Captive Portal, Firewall Blocking Tor) oder während er ein VPN aktiviert (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` erzwingt `127.0.0.1` an der VPN-Schnittstelle und WFP-Regeln Block `:53` / NRPT oder `HaGeZi filter_52` blockieren den VPN-Server, schauen Sie sich das komplette Playbook der Koexistenz und klare Zeitpause an **[Rees-Universitary-VPN-und -Course-from -Red](Redes-Universitarias-VPN-y-Cortes-de-Red-de)** an.

---

## 🔎 4. Snort's Runbook 2.9.x ids (`C:\Snort`)

### Überprüfen Sie 1 Clic und Service Status
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Sichere Verwaltung von Push Notifics (`ntfy` + DPAPI via Tor)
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

### `alert.ids` Manuelle Rotation und Safer Snort Reversion
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. Null-Vertrauensprüfung (überprüfen, ob nichts falsch ist)

Um von externen internen Suiten zu validieren, die jeder Block, anonymiza, bei `alert.ids` erkennt und mit tatsächlichen Fehlfunktionen autorisiert, überprüfen Sie mit den 8 empirischen und destruktiven Tests bei **[Verificaciones -Jero-Consuanza - und -](Verificacion-Cero-Confianza-y-Auditorias-de)** Audits.

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
