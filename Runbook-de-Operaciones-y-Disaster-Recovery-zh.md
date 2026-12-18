# 🚨 行动和灾后恢复运行手册(DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **更新 v2.2.10(2026-12-18):** `snort-notify` 失败(请检查 `[WARN]` 时间 `C:\Snort\log\notify\snort-notify.log`),宽容的无保障`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12个选项), `integrity-check.ps1 -Create/-Verify` 和播放前的外部备份 `C:\AdGuardHome` 或 `C:\Snort`. · [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


文件介绍了日常维护、密码旋转、二进制更新和堡垒灾后恢复的标准作业程序。

---

## 🔄 1. (英语). 安全 AdGuard Home 核心更新

要更新 AdGuard Home 引擎版本而不丢失您的列表、设置和统计数据库:

### 自动程序PowerShell 作为署长:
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

## 🧅 2. (英语). Tor(新的离境标识符)

如果 Tor 输出节点经历缓慢或专用网站具有重复的 CAPTCHA,您可以强制使用新的 3 lept 身份和电路:

### 快速方法(清理服务重新启动):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. (英语). 数据库维护与契约

在几个月内,SQLite `stats.db`和`sessions.db`文件可以累积破碎. 保持0毫秒的耐久性:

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

## 🛠️ 4. (英语). 灾后恢复准则(手册)

### 设想A: 内税或腐败的 YAML 错误
**症状:** AdGuard Home不启动,服务给等待时间差.
**诊断:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**恢复:**
修改原始模板或最后备份:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### 设想B:窗口更新Reanudó `SharedAccess` 港口53
**症状:**在积累补丁或Windows Update重置后,浏览器会抛出`DNS_PROBE_POSSIBLE`.
**诊断:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
如果 `svchost.exe` 出现而非 `AdGuardHome.exe`:
**立即恢复(无损) `ServiceDll`):**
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

### 设想C: Tor SOCKS5 关闭、检查或索克特耗尽
**症状:** AdGuard Home是活跃的,但协商没有解决(`SERVFAIL`连续)或Tor没有获得结束.
**恢复:**
观察者`watchdog.ps1`和 `fortress-analyzer.ps1` 重新启动服务,并在必要时转向已配置的倒计时。
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### 情景D:浏览器样本 `ERR_ADDRESS_INVALID` (第3页)
**症状:** `ERR_ADDRESS_INVALID`出现时,其他站点正常加载,`SnortIDS`服务启动.
**诊断和解决办法:**
**Snort以被动的IDS模式运行,从不屏蔽网络流量.** 该错误发生在AdGuard Home响应`0.0.0.0`时,因为服务在`filtering.blocked_services.ids`或自定义的`C:\AdGuardHome\AdGuardHome.yaml`规则中被屏蔽:
1. 请检查access-date=中的日期值 (帮助) `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`)或 `http://127.0.0.1`网络面板 > **过滤器** > **闭合服务**.
2. 取消服务或添加例外 **自定义规则** 运行 `Clear-DnsClientCache`.

---

### 设想E: 大学的互联网断路、制造门户或使用VPN + DNS
如果笔记本电脑在大学失去网络(*埃杜兰*,封存的门户,防火墙屏蔽 Tor)或同时激活 VPN(*Cisco AnyConnect 游戏*, *全球保护组织*, *线导*, *PrononVPN 计划*, *穆尔瓦德*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` 部队 `127.0.0.1` 在虚拟网络接口和粮食计划署规则块 `:53` / NRPT 或 `HaGeZi filter_52` 屏蔽 VPN 服务器,检查共存的完整游戏本,并清空暂停时间 。 **[Rees-Universitary-VPN-和 -Course- from -Red (中文(简体)).](Redes-Universitarias-VPN-y-Cortes-de-Red-zh)**.

---

## 🔎 4. (英语). Snort 的 Runbook 2.9.x ids (`C:\Snort`) (英语).

### 请检查access-date=中的日期值 (帮助) 1 Clic and Service status
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### 推进信息的安全管理`ntfy` + DPAPI 通过 Tor)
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

### `alert.ids` 手动旋转和更安全的吸尘器还原
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. (英语). 零信任度检查(请检查无任何错误)

从外部的内部套房中验证每个区块、匿名、在`alert.ids`检测并自动估计实际故障,检查**[Verificaciones - Jero-Consuanza - 和](Verificacion-Cero-Confianza-y-Auditorias-zh)**审计的8个经验测试和破坏性测试。

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
