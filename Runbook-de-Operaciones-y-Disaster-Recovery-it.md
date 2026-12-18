# 🚨 Runbook of Operations and Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Aggiornato v2.2.10 (2026-12-18):** `snort-notify` ha fallito (controlla `[WARN]` a `C:\Snort\log\notify\snort-notify.log`), Faylsecure tollerante (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 opzioni), `integrity-check.ps1 -Create/-Verify` e backup esterni prima di giocare a `C:\AdGuardHome` o `C:\Snort`. · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Il documento descrive le procedure operative standard (SOP) per la manutenzione quotidiana, la rotazione crittografica, l'aggiornamento binario e il ripristino dei disastri forti.

---

## 🔄 1. Aggiornamento sicuro del core AdGuard Home

Per aggiornare la versione del motore AdGuard Home senza perdere liste, impostazioni e database statistici:

### Procedura automatizzata (PowerShell come amministratore):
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

## 🧅 2. Tor (Nuova Partenza Identificante)

Se un nodo di uscita Tor sperimenta lento o un sito web dedicato ha un CAPTCHA ripetitivo, è possibile forzare una nuova identità e circuito a 3 livelli:

### Metodo rapido (Reiniziazione del servizio civile):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Manutenzione e Compatto del Database

Nel corso dei mesi, i file SQLite `stats.db` e `sessions.db` possono accumulare la frammentazione. Per mantenere la latenza a 0 ms:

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

### Scenario A: Errore Intax o danneggiato YAML
Sintomi **:** AdGuard Home non inizia e il servizio dà un brutto tempo di attesa.
Diagnosi **:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Recupero:**
Riforma il modello originale o ultimo backup:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Scenario B: Un Windows Updating Reanudó `SharedAccess` alla porta 53
Sintomi **:** Dopo una patch di accumulo o ripristino di aggiornamento di Windows, il browser lancia `DNS_PROBE_POSSIBLE`.
Diagnosi **:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Se `svchost.exe` appare invece di `AdGuardHome.exe`:
**Recupero immediato (non distruttivo) non modifica mai `ServiceDll`):**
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

### Scenario C: Tor SOCKS5 Chiuso, Censura o Esaurimento Presa
Sintomi **:** AdGuard Home è attivo ma le consultazioni non risolvono (`SERVFAIL` continua) o Tor non finisce.
**Recupero:**
Il Watchdog (`watchdog.ps1`) e `fortress-analyzer.ps1` riavviano i servizi e si spostano al fallback configurato se necessario. Per interventi manuali:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Scenario D: Il Browser Campioni `ERR_ADDRESS_INVALID` in un sito legittimo (p. 3) e. g Netflix)
Sintomi **:** `ERR_ADDRESS_INVALID` appare mentre altri siti normalmente caricano e il servizio `SnortIDS` viene attivato.
Diagnosi e soluzione **:**
**Snort opera in modalità IDS passiva e non blocca mai il traffico web.** Questo errore accade quando AdGuard Home risponde `0.0.0.0` perché il servizio è bloccato in `filtering.blocked_services.ids` o una regola `C:\AdGuardHome\AdGuardHome.yaml` personalizzata:
1. Controllare `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) o `http://127.0.0.1` pannello web > **Filtri** > **Servizi chiusi**.
2. Piegare il servizio o aggiungere l'eccezione a **regole personalizzate** ed eseguire `Clear-DnsClientCache`.

---

### Scenario E: Internet tagliato all'Università, Causing Portal o utilizzando VPN + DNS
Se il computer portatile perde la sua rete in un'università (*Eduroam*, portale cattivo, firewall che blocca Tor) o mentre attiva una VPN (*Cisco QualsiasiConnessione*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` forza `127.0.0.1` all’interfaccia VPN e alle regole del WFP `:53` / NRPT o `HaGeZi filter_52` bloccare il server VPN, controllare la cartella completa di coesistenza e la pausa di tempo libero **[Rees-Universitary-VPN-e -Course-da-Red](Redes-Universitarias-VPN-y-Cortes-de-Red-it)**.

---

## 🔎 4. Runbook 2.9.x di Snort (`C:\Snort`)

### Controllare 1 Clic e stato di servizio
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Gestione sicura dei notifici push (`ntfy` + DPAPI via Tor)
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

### Rotazione manuale `alert.ids` e conversione sicura del rumore
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. zero controllo di fiducia (controllare che nulla è falso)

Per convalidare da suite interne esterne che ogni blocco, anonymiza, rileva a `alert.ids` e autorectimatates con malfunzionamenti effettivi, controllare con gli 8 test empirici e distruttivi a **[Verifiche -Jero-Consuanza - e -](Verificacion-Cero-Confianza-y-Auditorias-it)** Audits.

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
