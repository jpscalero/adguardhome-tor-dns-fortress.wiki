# 🚨 Runbook of Operations and Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **uppdaterad v2.2.10 (2026-12-18):** `snort-notify` misslyckades (kontrollera `[WARN]` på `C:\Snort\log\notify\snort-notify.log`), tolerant Failsecure (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 alternativ), `integrity-check.ps1 -Create/-Verify` och externa säkerhetskopior innan du spelar `C:\AdGuardHome` eller `C:\Snort`. [språk](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Dokumentet beskriver standardförfarandena (SOP) för dagligt underhåll, kryptografisk rotation, binär uppdatering och fortkatastrofåterställning.

---

## 🔄 1. Säker AdGuard Home Core Updating

För att uppdatera AdGuard Home-motorversionen utan att förlora dina listor, inställningar och statistiska databaser:

### Automatiserat förfarande (PowerShell som administratör):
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

Om en Tor-utgångsnod upplever långsam eller en dedikerad webbplats har en repetitiv CAPTCHA, kan du tvinga en ny 3-ledig identitet och krets:

### Snabb metod (Clean Service Reinitiation):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Databasunderhåll och kompakt

Under månaderna kan SQLite `stats.db` och `sessions.db`-filer samla fragmentering. För att upprätthålla latens på 0 ms:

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

### Scenario A: Intax eller korrupt YAML-fel
**Symptom:** AdGuard Home startar inte och tjänsten ger dålig väntetid.
**Diagnos:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**återhämtning:**
Reformerar den ursprungliga mallen eller senast upp:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Scenario B: En Windows-uppdatering av Reanudó `SharedAccess` vid port 53
**Symptom:** Efter en ackumulering patch eller Windows Update återställning, webbläsaren kastar `DNS_PROBE_POSSIBLE`.
**Diagnos:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Om `svchost.exe` visas istället för `AdGuardHome.exe`:
**Immediate Recovery (icke-destruktiv) ändrar aldrig `ServiceDll`:**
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

### Scenario C: Tor SOCKS5 Stängt, Censur eller Socket Utmattning
**Symptom:** AdGuard Home är aktiv men konsultationerna löser inte (`SERVFAIL` kontinuerligt) eller Tor får inte ett slut.
**återhämtning:**
Watchdog (`watchdog.ps1`) och `fortress-analyzer.ps1` omstart tjänster och flytta till den konfigurerade nedgången om det behövs. För manuell intervention:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Scenario D: Webbläsaren Samplar `ERR_ADDRESS_INVALID` på en Legitimer-webbplats (p. 3) e. g Netflix)
**Symptom:** `ERR_ADDRESS_INVALID` visas medan andra webbplatser normalt laddas och `SnortIDS`-tjänsten aktiveras.
**Diagnos och lösning:**
**Snort fungerar i passiv IDS-läge och blockerar aldrig webbtrafik.** Det felet händer när AdGuard Home svarar `0.0.0.0` eftersom tjänsten är blockerad i `filtering.blocked_services.ids` eller en anpassad `C:\AdGuardHome\AdGuardHome.yaml`-regel:
1. Kontrollera `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) eller `http://127.0.0.1` webbpanel > **Filters** > **Stängda tjänster**.
2. Vik tjänsten eller lägg till undantag för **anpassade regler** och kör `Clear-DnsClientCache`.

---

### Scenario E: Internetklippning vid universitetet, orsakar portal eller använder VPN + DNS
Om den bärbara datorn förlorar sitt nätverk på ett universitet *eduroam* fängslande portal, brandvägg blockering av Tor) eller när du aktiverar en VPN (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` Styrka `127.0.0.1` på VPN-gränssnitt och WFP-regler blockerar `:53` NRPT eller `HaGeZi filter_52` blockera VPN-servern, kolla in hela spelboken för samexistens och tydlig tidspaus på **[Rees-Universitary-VPN-and -Course-från -Red](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)**.

---

## 🔎 4. Snorts Runbook 2.9.x ids (`C:\Snort`)

### Kontrollera 1 Clic och Service Status
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Säker hantering av Push Notifics (`ntfy` + DPAPI via Tor)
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

### `alert.ids` Manuell Rotation och Safer Snort Reversion
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. noll självförtroende check (kontrollera att ingenting är falskt)

För att validera från externa interna sviter som varje block, anonymiza, upptäcker på `alert.ids` och autorectimatates med faktiska funktionsfel, kontrollera med de 8 empiriska och destruktiva testerna på **[Verificaciones -Jero-Consuanza - och -](Verificacion-Cero-Confianza-y-Auditorias-sv)** Audits.

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
