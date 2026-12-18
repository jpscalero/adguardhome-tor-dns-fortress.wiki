# 🚨 Runbook of Operations and Disaster Recovery (DR) (альбом)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Updated v2.2.10 (2026-12-18):** `snort-notify` потерпел неудачу (проверьте `[WARN]` в `C:\Snort\log\notify\snort-notify.log`), толерантный Failsecure (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 опций), `integrity-check.ps1 -Create/-Verify` и внешние резервные копии перед игрой `C:\AdGuardHome` или `C:\Snort`. Языки [](Idiomas-ru) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


В документе описаны стандартные операционные процедуры (SOP) для ежедневного обслуживания, криптографического вращения, бинарного обновления и аварийного восстановления форта.

---

## 🔄 1. Обновление Secure AdGuard Home Core

Для обновления версии движка AdGuard Home без потери списков, настроек и статистических баз данных:

### Автоматизированная процедура (PowerShell в качестве администратора):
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

## 🧅 2. Tor (новый идентификатор вылета)

Если выходной узел Tor работает медленно или выделенный веб-сайт имеет повторяющуюся CAPTCHA, вы можете заставить новый 3-кратный идентификатор и схему:

### Быстрый метод (Clean Service Reinitiation):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Обслуживание базы данных и компактность

В течение нескольких месяцев файлы SQLite `stats.db` и `sessions.db` могут накапливать фрагментацию. Для поддержания латентности в 0 мс:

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

## 🛠️ 4. Руководство по восстановлению после стихийных бедствий (Playbooks)

### Сценарий А: Налог или коррупционная ошибка YAML
Симптомы **:** AdGuard Home не запускается и сервис дает плохое время ожидания.
**Диагностика:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Восстановление:**
Реформирует исходный шаблон или последний back up:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Сценарий Б: Обновление Windows Reanudó `SharedAccess` на порту 53
**Симптомы:** После патча накопления или сброса обновления Windows браузер бросает `DNS_PROBE_POSSIBLE`.
**Диагностика:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Если вместо `AdGuardHome.exe` появляется `svchost.exe`:
**Немедленное восстановление (неразрушающее) никогда не изменяется `ServiceDll`):**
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

### Сценарий С: Tor SOCKS5 закрыт, цензура или истощение сокетов
Симптомы **:** AdGuard Home активен, но консультации не решают (`SERVFAIL` непрерывный) или Tor не получает конца.
**Восстановление:**
Watchdog (`watchdog.ps1`) и `fortress-analyzer.ps1` перезапускают сервисы и при необходимости переходят на настроенный запасной вариант. Для ручного вмешательства:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Сценарий D: Образцы браузера `ERR_ADDRESS_INVALID` на сайте Legitimer (p. 3) е. G Netflix
Симптомы **:** `ERR_ADDRESS_INVALID` появляется при обычной загрузке других сайтов и активации сервиса `SnortIDS`.
**Диагностика и решение:**
**Snort работает в пассивном режиме IDS и никогда не блокирует веб-трафик.** Эта ошибка возникает, когда AdGuard Home отвечать `0.0.0.0` Поскольку сервис заблокирован в `filtering.blocked_services.ids` или обычай `C:\AdGuardHome\AdGuardHome.yaml` Правило:
1. Проверьте `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) или веб-панель `http://127.0.0.1` > **Filters** > **Closed Services**.
2. Сложите сервис или добавьте исключение **таможенные правила** бегать `Clear-DnsClientCache`.

---

### Сценарий E: Отключение интернета в университете, создание портала или использование VPN + DNS
Если ноутбук теряет свою сеть в университете (*eduroam*, закрытый портал, брандмауэр, блокирующий Tor) или при активации VPN (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` сила `127.0.0.1` на VPN-интерфейсе и правила WFP блокируют `:53` / NRPT или `HaGeZi filter_52` блокируют VPN-сервер, ознакомьтесь с полной плейбуком сосуществования и четкой временной паузой в **[Rees-Universitary-VPN- и -Course-from -Red](Redes-Universitarias-VPN-y-Cortes-de-Red-ru)**.

---

## 🔎 4. Snort's Runbook 2.9.x ids (`C:\Snort`)

### Проверить 1 Clic и статус сервиса
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Безопасное управление Push-уведомлениями (`ntfy` + DPAPI через Tor)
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

### Оригинальное название: `alert.ids` Manual Rotation and Safer Snort Reversion
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. Проверка на отсутствие доверия (проверить, что нет ничего ложного)

Чтобы проверить из внешних внутренних наборов, что каждый блок, анонимиза, обнаруживает в `alert.ids` и ауторектиматизирует с фактическими неисправностями, проверьте 8 эмпирических и разрушительных тестов в **[Verificaciones -Jero-Consuanza - и -](Verificacion-Cero-Confianza-y-Auditorias-ru)** Audits.

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
