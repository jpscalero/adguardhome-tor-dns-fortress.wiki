# 🔍 零信任检查:检查什么也不是虚假的

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **更新 v2.2.10(2026-12-18):** `npm test` (35次无网络统一试验),BOM/AST,47次 `.ps1`, PSSA 有 0 封堵通知, 链接验证器(0 破), i18N(21 / 21 个家庭用 12 种语言), 一致版本 2.2. 10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK,还有 `verify_snort.ps1` 28 确定/0 错误。 [语文](Idiomas-zh) [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **如何用外部的,负的和破坏性的测试证明堡垒的每一层都保护实际的包,而不返回假的"OK".**

---

## 零点 自动套房+实际秋季模拟

首先运行度假套房,经过`-TestRecovery`,目的阻止`SnortIDS`,并检查`watchdog.ps1`是否恢复了他:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

然后检查每个 **从外面披风** 之后 **8个实际** 测试:

---

## 1. 联合国 负防火墙测试: 强迫 DNS 泄漏(必须错过)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* 它证实,`AdGuard_Block_Outbound_DNS_UDP`、`AdGuard_Block_Outbound_DOT_853`和`AdGuard_Block_Outbound_DOH_IPs_TCP`切断了AdGuard以外的任何泄漏。

---

## 2. 国家 专用港口财产 53和零

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* 只有`AdGuardHome`应该听`:53`(`127.0.0.1` / `::1`),**no**应该维持`53`,`443`和`853`港口与外部ipe的既有TCP连接.

---

## 3个 托尔、实际`.onion`和没有IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` 应确认 `"IsTor":true` 与除你IPA以外的一个IP。 `.onion` 域名应映射到 `10.192.x.x`; 时 **`https://dnsleaktest.com`** (*扩展* 测试)或 **`https://ipleak.net`** 您的家用操作员不应该出现。

---

## 4个 没有 RAM 缓存, 实际 DNSSEC 验证和主动封锁

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* 请检查access-date=中的日期值 (帮助) `http://127.0.0.1:3000`(*Consulting Record*) 随机域已被`127.0.0.1:5336`现场解析.

---

## 5. 检查浏览器没有跳动自己的 DoH

* 开门 **`chrome://policy`**, **`edge://policy`** 或 **`brave://policy`** -> `DnsOverHttpsMode = off`.
* 在Firefox(`about:config`)中: `network.trr.mode`位于`0`或`5`.

---

## 6. 活节点过程,平行驱动(`Npcap` + `WinDivert`)和活动登录

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. IRS捕捉到的反向喷雾器, `alert.ids` 增长和 DPAPI 通过 Tor 提醒

```powershell
$log = 'C:\Snort\log\alert.ids'
$antes = (Get-Item $log).Length
$gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' | Sort-Object RouteMetric | Select-Object -First 1).NextHop
ping.exe -n 2 $gw | Out-Null
Start-Sleep -Seconds 2
Write-Host "alert.ids: $antes -> $((Get-Item $log).Length) bytes"
Get-Content $log -Tail 5
Get-Content C:\Snort\etc\notify.env
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

* 确认在 `alert.ids`, `DPAPI:` 加密时间 `notify.env` Tor提供的移动通知 SOCKS5.

---

## 8. 联合国 自我恢复和廉正的破坏性考验

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* 在不到**30-40秒的**,`watchdog.log`应反映自动重置(`SNORT_RESTART`)而无需人干预(`Ctrl+C`离开`-Wait`). 另见[docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
