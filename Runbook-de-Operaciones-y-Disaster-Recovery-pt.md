# 🚨 Runbook of Operations and Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Actualizado v2.2.10 (2026-12-18):** `snort-notify` falhou (verifique `[WARN]` no `C:\Snort\log\notify\snort-notify.log`), Failsecure tolerante (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 opções), `integrity-check.ps1 -Create/-Verify` e backups externos antes de jogar `C:\AdGuardHome` ou `C:\Snort`. · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


O documento descreve os procedimentos operacionais padrão (SOP) para manutenção diária, rotação criptográfica, atualização binária e recuperação de desastres do forte.

---

## 🔄 1. Actualização segura do núcleo AdGuard Home

Para atualizar a versão do motor AdGuard Home sem perder suas listas, configurações e bancos de dados estatísticos:

### Procedimento automatizado (PowerShell como Administrador):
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

## 🧅 2. Tor (Novo identificador de partida)

Se um nó de saída Tor experimenta lento ou um site dedicado tem um CAPTCHA repetitivo, você pode forçar uma nova identidade e circuito de 3 folhas:

### Método Rápido (Reiniciação do Serviço Limpo):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Manutenção de Banco de Dados e Compacto

Ao longo dos meses, os arquivos SQLite `stats.db` e `sessions.db` podem acumular fragmentação. Para manter a latência a 0 ms:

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

## 🛠️ 4. Diretrizes de recuperação de desastres (Playbooks)

### Cenário A: Intax ou erro YAML corrompido
Sintomas de **:** AdGuard Home não começa e o serviço dá mau tempo de espera.
Diagnóstico de **:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
Recuperação **:**
Reforma o modelo original ou último backup:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Cenário B: Um Windows Updating Reanudó `SharedAccess` na porta 53
Sintomas de **:** Após um patch de acumulação ou o reset do Windows Update, o navegador lança o `DNS_PROBE_POSSIBLE`.
Diagnóstico de **:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Se aparecer `svchost.exe` em vez de `AdGuardHome.exe`:
**Recuperação imediata (não destrutiva) nunca modifica `ServiceDll`):**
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

### Cenário C: Tor SOCKS5 Fechado, Censura ou Exaustão de Suporte
Sintomas de **:** AdGuard Home está ativo, mas as consultas não resolvem (`SERVFAIL` contínuo) ou Tor não tem um fim.
Recuperação **:**
O Watchdog (`watchdog.ps1`) e `fortress-analyzer.ps1` reiniciam os serviços e mudam para o backback configurado, se necessário. Para intervenção manual:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Cenário D: O navegador samples `ERR_ADDRESS_INVALID` em um sítio legitímero (p. 3) e. g Netflix)
Sintomas de **:** `ERR_ADDRESS_INVALID` aparece enquanto outros sites normalmente carregam e o serviço `SnortIDS` é ativado.
**Diagnóstico e solução:**
O **Snort opera no modo IDS passivo e nunca bloqueia o tráfego web.** Esse erro acontece quando AdGuard Home responde `0.0.0.0` porque o serviço está bloqueado em `filtering.blocked_services.ids` ou uma regra personalizada `C:\AdGuardHome\AdGuardHome.yaml`:
1. Verificar `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) ou `http://127.0.0.1` painel web > **Filtros** > **Serviços fechados**.
2. Dobre o serviço ou adicione exceção às regras personalizadas **** e execute `Clear-DnsClientCache`.

---

### Cenário E: Corte de Internet na Universidade, Causando Portal ou usando VPN + DNS
Se o laptop perder sua rede em uma universidade (*eduroam*, portal cativo, firewall bloqueando Tor) ou enquanto ativa uma VPN (*Cisco AnyConnect*, *GlobalProtect*, *Guarda- Fios*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` força `127.0.0.1` na interface VPN e bloco de regras do PAM `:53` / NRPT ou `HaGeZi filter_52` bloquear o servidor VPN, verificar o playbook completo de coexistência e pausa de tempo clara em **[Rees-Universitário-VPN-e-Curso-de-Vermelho](Redes-Universitarias-VPN-y-Cortes-de-Red-pt)**.

---

## 🔎 4. Snort's Runbook 2.9.x ids (`C:\Snort`)

### Verificar 1 Clic e status do serviço
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Gestão segura de Notificações de Push (`ntfy` + DPAPI via Tor)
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

### Rotação manual `alert.ids` e Reversão do Snort Mais Segura
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. verificação de confiança zero (verifique se nada é falso)

Para validar a partir de suítes internas externas que cada bloco, anonymiza, detecta em `alert.ids` e autorrecita com falhas reais, verifique com os 8 testes empíricos e destrutivos em **[Verificaciones -Jero-Consuanza - e -](Verificacion-Cero-Confianza-y-Auditorias-pt)** Audits.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
