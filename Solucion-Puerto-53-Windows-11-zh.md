# Windows 11上的 🛠️ 最终港口冲突解决方案 53

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **更新 v2.2.10(2026-12-18):** 与 v2.2.10 一致的文件 `ServiceDll`. · [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


该文章记录了解决`SharedAccess`服务(ICS / Hyper-V)与作为**AdGuard Home**的本地DNS服务器之间碰撞的低级技术程序.

---

## 🔍 问题描述

在Windows 11上,`SharedAccess`(互联网共享)系统服务由**主机网络服务(`hns`)**或由来自Hyper-V**(`vEthernet (Default Switch)`)的**默认开关持续启动.

`C:\Windows\System32\ipnathlp.dll`库以`SO_EXCLUSIVEADDRUSE`指令在`0.0.0.0:53 UDP`启动代理服务器.

### 影响
1. AdGuard Home无法在IPv4(`127.0.0.1`或`0.0.0.0`)打开`53 UDP`端口,并带有`WSAEACCES (10013)`错误.
2. AdGuard Home只能在IPv6(`[::]:53`)上收听.
3. 浏览器(Brave, Chrome)的 DNS 请求属于 `SharedAccess` 代理,它不支持同步查询或 `HTTPS` (Type 65) 日志,导致屏蔽状态:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 永久赔偿程序

使用 **PowerShell 控制台作为** 管理器运行以下命令:

### 1. 联合国 在登记册中退出内部代理DNS
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. 国家 未损坏处的中立
*(说明: `ServiceDll` 如果以前的版本已移到 `ipnathlp.dll.disabled`,用 `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3个 完成冲突进程
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4个 在 `AdGuardHome.yaml` 中明确链接
编辑 `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

重启服务:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ 结果监测

运行 PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

预期产出:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
港口`53`保持100%的自由,完全由AdGuard Home控制.

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
