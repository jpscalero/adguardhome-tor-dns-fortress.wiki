# 🌐 高级导航加固和操作系统

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **更新 v2.2.10(2026-12-18):** 主机的网络Hardening被验证: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD 和 `NetbiosOptions=2` 在活动适配器中; Snort 提醒 `1000060` – `1000062` / `1000070` 来自合成 `verify_snort.ps1` 和 mDNS 从其他局域网设备中,它们被显示为无遮蔽并具有过滤器 `threshold.conf` (300 s / 120 s) ^ [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


对于像**AdGuard Home + Tor**这样的DNS架构,为了实现其最大限度的隐私和安全潜力,当地客户(操作系统和网络浏览器)需要进行适当的配置,以避免二次逃逸通道(*侧通道泄露*).

---

## 1. 联合国 系统级窗口中的扇形删除

默认情况下,Windows会纳入1990年代为本地办公网络设计的遗留名称解析协议. 这些协议可以在本地 DNS 隧道外过滤请求:

### A类. LLMNR 解禁(Link- Local multiast Name 分辨率)
LLMNR是局部网络中毒的关键载体(*型攻击Responder* / NetNTLM hash捕获).
打开 PowerShell 作为管理员并运行:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B类. TCP/ IP 上的 NetBIOS 失能
NetBIOS定期传输(*广播*)报告设备名称和内部域名的传输.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C 确定WPAD的中立性(Web代理自动发现)
WPAD积极寻找`wpad.<tudominio>`主机下载代理松. 如果攻击者或您的IPS注入WPAD注册,您可以重新定向您的整个网络流量.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D类. Caché del Resolvador Stub de Windows 图书馆
为确保Windows不重复使用旧路由器或ISP的平移响应:
```powershell
Clear-DnsClientCache
```

---

## 2. 国家 硬化铬导航(Brave、Google Chrome、微软边缘)

基于铬的浏览器有一个先进的同步网络堆积器(`BuiltInDnsClient`)来协调本地的要塞.

### A类. 浏览器上的安全 DNS 优化设置
* 转到: **配置**(`brave://settings/security`或`chrome://settings/security`).
* 在**部分,使用DNS安全**:
  * **建议的备选办法:**选择**"与你目前的服务供应商"**.
*为什么?* 将决议委托给操作系统`127.0.0.1:53`),使用 AdGuard Home,乐观的RAM内存(0ms),Tor隧道和AI Sentinel.
  * **邪恶:** 手动配置 `https://127.0.0.1/dns-query` 在浏览器中,除非本地 SSL 证书中有一个扩展 SAN 专用 `127.0.0.1` 已发行和导入 IP。 Fold DoH 输入没有 SAN 证明原因的数字 IP `DNS_PROBE_POSSIBLE` 封锁

### B类. 加密客户端 Hello(ECH)
ECH 在初始 TLS 1.3 *握手*期间加密域名（SNI），防止物理网络中的中间人得知您连接的是哪台服务器。
* 要检查您的浏览器是否有活动 ECH: 导航到 `https://crypto.cloudflare.com/cdn-cgi/trace` 获取 `sni=encrypted` 线条。
* 在要塞,AdGuard Home解析并交付了ECH谈判所需的DNS **65型(HTTPS / SVCB)**,而不影响加密.

### C WebRTC 氟化气体缓解方案
WebRTC可以通过将STON / TURN 包发送到UDP来尝试跳过代理和隧道.
在勇敢中:
* 转到: `Configuración` > `Privacidad y Seguridad` > `WebRTC`. (原始内容存档于2019-09-04).
* 选择: **"致禁用无代理的UDP"**(*无法替代的UDP*).

---

## 3个 Mozilla Firefox 的硬化

Firefox使用独立的网络堆积(Necko),在`about:config`有先进的安全选项:

| 参数 `about:config` | 建议值 | 目的 |
| :--- | :--- | :--- |
| `network.trr.mode` | `0`(残疾)或`5`(违约) | 它使用由AdGuard Home + Tor 输送的本地系统解析器(`127.0.0.1:53`),而不是从Mozilla传到CloudFlare / NextDNS. |
| `network.dns.echconfig.enabled` | `true` | 在TLS 1.3上使用加密客户端 Hello 启用 SNI 加密. |
| `network.dns.use_https_rr_as_alpn` | `true` | 它能够使用DNS HTTPS日志来加速HTTP / 3和ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | 它通过WebRTC屏蔽本地网络接口列表. |
| `network.prefetch-next` | `false` | 解除对主动链接的预测预装。 |
| `network.dns.disablePrefetch` | `true` | 防止Firefox在用户点击前解决域名. |

---

## 4个 硬化自动化和被动审计

堡垒安装器在不采用手动修改的情况下将所有这些措施自动化:

* `scripts\harden-network-protocols.ps1`: 在所有活动接口上禁用 **LLMNR**、**NetBIOS over TCP/IP**、**WPAD**（`AutoDetect=0` + `DisableWpad=1`）和 **SMBv1**。
* `scripts\harden-browser-doh.ps1`: 通过注册表策略阻止 **Chrome**、**Edge** 和 **Brave** 的内置 DoH，防止绕过 AdGuard Home + Tor。
* `scripts\harden-browser-privacy.ps1`: 统一浏览器中的*指纹识别*、遥测和隔离策略。
* **用 Snort 2.9.x ids 进行被动网络审计(`config/local.rules`):** 即使主机已经 LLMNR / NBT-NS / WPAD 禁用,其他局域网设备可发布 `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`)或(或) `wpad` 民意调查 斯诺特记录这些事件 `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`(d) 实时确认当地网络没有漏水或主动倾斜。

如果您喜欢只重新应用 Windows 协议的收紧 PowerShell 作为管理员:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
