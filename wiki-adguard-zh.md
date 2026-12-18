# 🛡️ DNS要塞主手册: AdGuard Home + Tor + 反DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **更新 v2.2.10(2026-12-18):** 已核实安装器 SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` 通过 Tor 关闭失败, 用真实的 UDP 探测器容忍 Failsecurity, 55 Snort + `GESTOR_SNORT.cmd` · 规则、无CLI秘密和12种语言。 [语文](Idiomas-zh) · [安装指南](Guia-de-Instalacion-zh)


> **技术参考和业务指南**
> **项目:** `adguardhome-tor-dns-fortress` 苏维埃社会主义共和国
> **作者:** [Jpscalero](https://github.com/jpscalero)
> **参考环境:** Windows 11 / 10 Pro / Enterprise (x64) (英语).
> **许可证:** 麻省理工学院

---

## 📑 目录
1. [总体愿景和设计哲学](#1-联合国-一般视野和设计哲学)
2. [威胁和矢量模型缓解](#2-国家-减轻威胁和矢量模型)
3. [方法和多层结构图](#3个-多卡帕结构的方法和图表)
4. [对](#4个-对构成部分的深入分析)组件的深入分析
   * 4.1. AdGuard Home 核心引擎
   * 4.2 (英语). 手指托尔(SOCKS5 + DNS.离子)
   * 4.3. 反新闻部撤离引擎GoodbyeDPI / WinDivert)
   * 4.4. Rye (英语:`ai_dns_guard.js`)
   * 4.5 (英语). 噪音生成器(`decoy_dns.js`)
   * 4.6 (中文(简体)). 自我补偿监察犬(`watchdog.ps1`)
   * 4.7 (英语). IRS 负债和安全警报(`Snort 2.9.x Win64 + Npcap`)
5. [关于Windows 11(`ipnathlp.dll`)](#5个-windows-11ipnathlpdll停用端口53)上端口53劫持的解决方案
6. [逐步部署和安装指南](#6个-逐步部署和安装指南)
7. [客户和导航设置(Brave, Chrome, Firefox)](#7个-客户和导航设置brave-chrome-firefox)
8. [性能与卡切乐观](#8-联合国-业绩和卡切优化)
9. [Vivo 验证和诊断套件](#9-国家-vire-验证和诊断套件)
10. [维修、安保副本和回收](#10个-维修安全和回收)
11. [问题解决矩阵(roublehooting)](#11个-问题解决矩阵roublehooting)

---

## 1. 联合国 一般视野和设计哲学

系统 **AdGuard Home + Tor DNS 隐私堡垒** 是一个局部近距离防御站,旨在将任何Windows工作站转变为节点 **免于大规模监视**, **零遥测泄露**, **IAPA 填补全部审查** 和 **通过人工智能主动防范威胁**.

与传统的DNS环境不同,这种环境将请求盲目委托给大公司(Cloudflare,Google)或电信运营商本身(IAPA)的公共决策者:
* **操作员的零信任:** IAPA只查看TCP / UDP 流量不可分,加密到Tor网络,无法读取什么域名咨询,时间和频率.
* **0 由上游解析器装配:** Final DNS服务器(Quad9,Cloudfrare或使用Unbound的递归分辨率)获得从远程或电路同位素Tor输出节点产生的请求. 没人知道你真正的IP地址
* **零氟化碳由甲醚(ECS):** *EDNS客户Subnet*(ECS)头部被完全肢解. 您的子网从来没有被纳入咨询。
* **极端耐力0毫秒:** 由于RAM内存中的乐观缓存(32 MB / > 100,000日志),用户在反复协商时以即时速度(0ms)导航,而堡垒则在背景上更新日志.

---

## 2. 国家 减轻威胁和矢量模型

| 威胁矢量 | 传统攻击机制 | 在堡垒执行的缓解措施 |
| :--- | :--- | :--- |
| **IAPA 间谍/** 数据保留 | 被动登记DNS UDP咨询平面文本(端口53)和导航元数据. | **隧道 Tor SOCKS5**: DoH咨询经过3次电离飞跃. 对于IAPA来说,当地DNS流量并不存在. |
| **深包检查(DPI)** | 国家或ISP对SNI的分析*服务器名称标识*和RST劫持。 | **GoodbyeDPI + WinDivert**: TCP在内核层面的破碎,尖端的SYN / ACK包和主机头伪造. |
| **由** 交通关联 | 将网络活动与个人身份联系起来的时间统计模型。 | **Decoy DNS 白洗**: 不对称连续DNS噪声生成到学术来源,*jitter*随机化为20至55秒. |
| **恶意 DGA 和 坏 DNS Tunes** | 生成高序随机域以跳跃黑名单的特洛伊人. | **Sentinel AI (Shannon's Entropy)**: han: 高血压检测DGA域的H(X) > 3.8美元,即时预防性驱逐`NXDOMAIN`。 |
| **Balizas C2(指挥和控制)** | 恶意软件植入 *经常信标* 在正常的时间间隔。 | **临时差异分析**: 标准偏差计算 (\ sigma < 400\ text {ms} $) 在协商间隔时间。 |
| **Windows 11劫持的53号港口** | `SharedAccess`服务(ICS / Hyper-V)为AdGuard Home设置的53号区间. | **注入`IcsDnsEnabled = 0`**记录: 在 `ipnathlp.dll` 启用 DNS 代理服务器, 并指定明确的套接字 。 |
| **装模作样** | 欺诈性的DNS反应(DNS Spoofing / man-in-the-Middle). | **DNSSEC 闭合+平行DoH**: RRSIG 加密验证和多法域竞争性解决 |

---

## 3个 多卡帕结构的方法和图表

```mermaid
flowchart TD
    subgraph Host ["💻 Host Local (Windows 11)"]
        Browser["🌐 Navegador (Brave / Chrome / Firefox)"]
        Decoy["🎲 Decoy DNS Noise (decoy_dns.js)"]
        Apps["📦 Aplicaciones del Sistema Operativo"]
        
        Browser -->|Petición UDP/TCP 0ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Tráfico Señuelo Jitter 20-55s| AGH
        Apps -->|Petición UDP/TCP 0ms| AGH

        subgraph LocalDefense ["🧠 Módulos de Defensa Local"]
            Centinela["🤖 Centinela AI (ai_dns_guard.js)<br/>• Entropía de Shannon DGA<br/>• Detección de Balizas C2<br/>• Inyección de Reglas NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Escaneos Nmap, SSH, RDP<br/>• Fugas DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Self-Healing Watchdog (watchdog.ps1)<br/>• Monitor de Servicios (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitraje Puerto 53"]
            Cache["⚡ RAM Optimistic Cache<br/>• 32 MB de RAM (~100k registros)<br/>• TTL Optimista 1m - 24h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Supervisa y Auto-Repara| AGH
        Watchdog -.->|Supervisa y Auto-Repara| TorProxy
        Watchdog -.->|Supervisa y Auto-Repara| GDPI
        Watchdog -.->|Supervisa y Auto-Repara| Snort
        Snort -->|Alertas DPAPI vía SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Capa Anti-Inspección (Kernel Space)"]
        GDPI["⚡ GoodbyeDPI (WinDivert.sys)<br/>• Segmentación TCP de paquetes SNI<br/>• Inyección de cabeceras HTTP desfasadas<br/>• Evasión de Bloqueos Regionales"]
    end

    subgraph AnonymityLayer ["🧅 Capa de Anonimización (Tor Network)"]
        TorProxy["🧅 Tor SOCKS5 Gateway (127.0.0.1:9050)"]
        OnionDNS["🧅 Tor Native DNS Resolver (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Red Externa (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primario + Cloudflare respaldo vía Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare fallback)<br/>• EDNS0 Padding + DNSSEC validado"]
        OnionNet["🧅 Servicios Ocultos (.onion Hidden Services)"]
    end

    AGH -->|Puente local 5336| TorProxy
    AGH -->|Consultas específicas .onion| OnionDNS
    TorProxy --> GDPI
    GDPI -->|Circuito Criptográfico 3 Saltos| Resolvers
    OnionDNS --> OnionNet
```

---

## 4个 对构成部分的深入分析

### 4.1. AdGuard Home 核心引擎
AdGuard Home作为建筑的协调大脑:
* **默认配置文件 (`tor`) + 可切换配置文件:** AdGuard Home针对当地`127.0.0.1:5336`大桥(`doh-tor-bridge.js`,HTTP / 2以上Tor SOCKS5至初级Quad9和CloudFlare备份,配有*EDNS0 pounding* RFC 8467和DNSSEC验证)进行解析. 可选,`scripts/apply-dns-profile.ps1 -Profile privacy`改变自己的复发器**Unbound**(`127.0.0.1:5335`).
* **方法磨坊 EDNS:**与`edns_client_subnet.enabled = false`,用户的地理信息从未前往上游.
* **活动AAAA(`aaaa_disabled: true`)封锁:** 在IPv6互联互通被IAPA或VPN不一致运行的系统中,失效的AAAA响应可以中和DNS泄露到IPv6(*IPv6 Leak*).
* **高风险 TLDS 屏蔽:**被`$deny`完成的`.zip`域和`.mov`自动拒绝,以防止*签名钓鱼*并进行恶意文件.

### 4.2 (英语). DoH桥过托尔(SOCKS5 + DNS.
*  **为什么? `http_proxy` 直接用于 DNS:** 单位 AdGuard Home `http_proxy: socks5://127.0.0.1:9050` 只覆盖 HTTP 管理客户端(下载列表/ 更新); `dnsproxy` 无法忍受 `socks5://` 因此所有标准查询都会通过 **`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** 旋转 `IsolateSOCKSAuth`.
* **土著域分辨率 `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
任何`.onion`隐藏服务解析尝试都是直接和专门针对Tor在`5350`端口的内部解决方案,使得能够从支持的应用程序中透明地访问离子网络服务.

### 4.3. 反新闻部撤离引擎GoodbyeDPI / WinDivert)
GoodbyeDPI使用`WinDivert.sys`控制器在内核级别运行. 目的是在接触物理网络卡之前拦截和修改出入境流量:
1. **SSI 软件包分割:** 将初始的 TLS 客户端软件包在服务器名称指示头开始的确切限度下分割成两个部分 。 深刻的监控防火墙(DPI)希望看到域名在一个单一的毗连包中. 当他们变得支离破碎时,被动分析师无法重建流量,并允许连接通过而不阻碍它们.
2. **在平面HTTP注入主机假头:** 增加了一个标题, 并增加了空间, 表示互联网供应商的封锁列表 。

### 4.4. Rye (英语:`ai_dns_guard.js`)
在Node.js撰写的独立情报和反应代理,实时监测事件的登记:
* **使用 Shannon 的 Entropy 检测 DGA(域生成算法):**
计算域名的信息不确定性水平:
$H(X)= -\ sum {i=1} ^ {n} P(x i)\日志 2 P(x i)$
其中$P(x i)是$x i域标签上的字符频率. 如果 en超过临界阈值(H(X) > 3.8),且长度超过12个字符(典型的Ransomware家族如洛克,CryptoLocker或Necurs),哨兵立即注入动态阻断规则:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **检测周期灯C2:**
追踪每个域的最后10个时间邮票 。 如果一个域的平均范围为$\ bar {t} < 30\ text {s} $和 $\ sigma < 400\ text {ms} $ 的标准偏差, 它将模式归类为自动信标通信, 并削减 0 ms 连接 。

### 4.5 (英语). 噪音生成器(`decoy_dns.js`)
* 它向40多个高声誉领域(国际大学: 麻省理工学院、斯坦福大学、牛津大学、剑桥科学资料库: CERN, ArXiv, 维基百科, 古腾堡与互联网标准: IETF, W3C, IANA, EFF). 互联网档案馆的存檔,存档日期2011-09-02..
* 它使用**Jitter Dynamic Gaussian**的算法,从20,000毫秒到55,000毫秒不等,摧毁了外部观察者建立用户活动图或者在用户活跃或不在计算机时推断出的任何可能性.

### 4.6 (中文(简体)). 自我补偿监察犬(`watchdog.ps1`)
`NT AUTHORITY\SYSTEM`账户下运行的连续循环监测程序:
1. 每15秒检查一次Tor的SOCKS5端口(`127.0.0.1:9050`)的可接受性. 如果发现有两项连续判决,则重新启动`tor`服务。
2. 他与AdGuard Home(`Resolve-DnsName -Server 127.0.0.1`)进行了现场审判咨询。 如果没有反应,则重置`AdGuardHome`.
3. 积极监测`53 UDP`口岸. 如果您注意到 `svchost.exe` 或其他系统进程正在尝试夺取端口 53, 请中和 infran 进程并恢复 AdGuard Home 的套接字 。
4. 它保留了`GoodbyeDPI`,`Centinela AI`,`Decoy Traffic`,如果安装了Snort,则监视NSSM `SnortIDS`的服务,`C:\Snort\log\alert.ids`的生长/存在和`Snort_Notify_Watcher`的表.

### 4.7 (英语). IRS 负债和安全警报(`Snort 2.9.x Win64 + Npcap`)
*  **土著伙伴关系:** `scripts/setup-snort.ps1` 部署数 **2.9.x 鼻涕虫 Win64** 关于局域网物理适配器的被动模式 **Npcap** (`LoopbackSupport=1`, `checksum_mode: none`),无冲突地共存 `WinDivert64.sys` (`GoodbyeDPI`),并自动从Winpchap x86向 `legacy-x86-winpcap-bak\`.
*  **55项地方规则(`config/local.rules`):** 它们探测到被监测域的进入、局域网的CRI提示、Nmap扫描(SYN / FIN / XMAS / NULL / 有效载荷)、SSH尝试(`:22`)和RDP(`:3389`), DNS 泄漏(`:53`) / DoT (`:853`),流量 `mDNS` / `LLMNR` / `NBT-NS` 袭击 `WPAD`.
* **通知 `ntfy` DPAPI 通过 Tor (`scripts/snort-notify.ps1`)和旋转(`scripts/snort-logrotate.ps1`):** 维吉拉 `alert.ids` 最低特权`S-1-5-19`),以 DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`),将内部自动消毒,并在 `C:\Snort\log\archive\`。完整的指南 [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-zh).

---

## 5个 Windows 11(`ipnathlp.dll`)停用端口53

### 法医诊断
在Windows 11和Windows 10上,同时启用组件,例如 **超V级**, **WSL2 维基月球** 和 **移动无线覆盖区(霍茨波特)**,操作系统生成虚拟网络适配器(例如 `vEthernet (Default Switch)`).

为这些虚拟适配器提供连接, Windows 开始 **`SharedAccess` (**(a) 服务。`C:\Windows\System32\ipnathlp.dll`)包含一个过时的代理 DNS 服务器,可以链接到 `0.0.0.0:53 UDP` 使用 `SO_EXCLUSIVEADDRUSE` 插座旗帜 。

这给任何本地 DNS 服务器造成了两个灾难性的问题:
1. **链接块 AdGuard Home:** AdGuard Home 无法打开 `127.0.0.1:53` 和 `0.0.0.0:53` 因为Windows拒绝访问(`WSAEACCES` / 错误 10013。 AdGuard Home 仍然只听IPv6(`[::]:53`).
2. **导航下降(U)`DNS_PROBE_POSSIBLE`):** 当浏览器(Brave, Chrome) 发送 IPv4 查询时,它们会掉入 `SharedAccess`DNS 代理服务器。 由于 Windows 的这个组件不理解现代 `HTTPS` (第65版)和Chrimium的同步解析,请求被悄悄挂起,导致 `DNS_PROBE_POSSIBLE` 错误。

### 安全无触解 Windows 二进制(`ipnathlp.dll`)
使用`ipnathlp.dll`二进制字符串分析,确定了本地Windows 11注册密钥: **`IcsDnsEnabled`**. (原始内容存档于2019-09-09). `ServiceDll`没有修改或背号.

当对高PowerShell应用以下命令时,Windows的代理DNS将永久禁用,而不影响系统保护文件:

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

在应用后,端口53可以免费到100%,这样AdGuard Home就可以完全连接到:
* `127.0.0.1:53` (UDP 和 TCP)
* `::1:53` (UDP 和 TCP)

---

## 6个 逐步部署和安装指南

### 步骤1: 克隆仓库
打开 PowerShell 作为 **管理员** 和克隆项目:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### 步骤2: 运行自动安装
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
安装器应相应运行:
1. 登记中`SharedAccess`的中立性(不改变`ServiceDll`).
2. 装甲复制件 `C:\AdGuardHome\AdGuardHome.yaml` 配置 。
3. 部署`watchdog.ps1`,`fortress-analyzer.ps1`,`doh-tor-bridge.js`,`ai_dns_guard.js`和`decoy_dns.js`脚本.
4. 将激活的非roopback适配器连接到`127.0.0.1`(仅在IPv6启动的情况下才能连接到`::1`)和`config\.env`的密码DPAPI.
5. 计划任务的登记(`Watchdog`,`Analyzer`,`Watchdog_Guard`,`Failsafe`),如果`-IncludeSnort`表示,则完全整合**Snort ids**(`scripts\setup-snort.ps1`).
6. 购买系统DNS缓存(`Clear-DnsClientCache`),运行**28**检查.

---

## 7个 客户和导航设置(Brave, Chrome, Firefox)

### 对于 Chromium 导航器(布拉夫,Google Chrome,微软边缘)
1. **避免 DoH 内部强制到数字 IPS:**
Chromium在直接使用DNS-Over-HTTPS时严格验证SSL证书. 为了最好地利用堡垒的Tor输油管,在0ms:
   * 转到: `Configuración` > `Privacidad y Seguridad` > `Seguridad`. (原始内容存档于2019-09-04).
   * 单位 **使用** 安全 DNS 区域, 选择 **"与你目前的服务供应商"** (或为明确用途而去掉) `127.0.0.1` (原始内容存档于2017-09-28). Official website.
2. **加密客户你好(ECH):**
勇敢和Chrome得到了ECH的支持. 在AdGuard Home用上游服务器参数解析HTTPS(Type 65)请求后,浏览器会自动与所支持的网站(如CloudFlare和GitHub)谈判ECH,在TLS握手时对SNI进行密码.
3. **重新启动浏览器:**
堡垒布置后 **基础** 以重置整个浏览器进程(E)`brave://restart` 或 `chrome://restart`来清空内存点击套接字的工具。

---

## 8. 联合国 业绩和卡切优化

整个Tor网络对DNS协商的共同关注是耐久性(每3个跃进电路150米-400米)。 **两个级别的缓存策略**:

1. **慷慨缓存大小:** `cache_size: 33554432` (32兆字节在RAM中,足以保留超过10万个域名).
2. **卡切·乐观(Caché Optima)`cache_optimistic: true`):**
当TTL从一个已经咨询过的域名过期时,AdGuard Home **从内存向浏览器发送0m**的即时响应,并在背景上通过Tor发送查询以更新注册. 用户从未看到 Tor 电路的延迟 。
3. **TTL 最低强制(`cache_ttl_min: 300`):**
它防止显微镜TT(30秒)强迫不必要的重复分辨率.

---

## 9. 国家 Vire 验证和诊断套件

该存储库包括一个完整的`scripts\test_fortress.ps1`监测工具. 随时做:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### 参考测试结果:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

独立验证不存在泄漏、误导性缓存或停止的服务(负面反 `8.8.8.8` / `853`, `dnssec-failed.org`, 实际IP Tor, 以字节表示增长 `alert.ids`,破坏性恢复 `Stop-Service` 和诚信 **[检查](Verificacion-Cero-Confianza-y-Auditorias-zh)**.

---

## 10个 维修、安全和回收

### 快速安全副本
与 PowerShell 运行以备份配置和规则:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### 实时日志核查
* 监视者 **日志:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Rye AI的日志:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **位置交通记录:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **保安和监视器推进警报:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11个 问题解决矩阵(roublehooting)

| 观察到的症状 | 可能的根本原因 | 立即解决 |
| :--- | :--- | :--- |
| 浏览器显示 `DNS_PROBE_POSSIBLE` 同时打开任何网络。 | 浏览器有开放的剩余套接字,或者`SharedAccess`取了端口53. | 1. 运行 `scripts\test_fortress.ps1`. <br/> 2. 重新启动浏览器 `brave://restart`. <br/> 3. 清洗窗口缓存 `Clear-DnsClientCache`. |
| 港口 SOCKS5 `9050` 给出连接错误。 | Tor的服务已经或正在升级到网络共识。 | 运行 `Restart-Service tor -Force` 并等待5秒设置全部3跳. |
| AdGuard Home不以"使用中的港口"开头. | 另一个Windows进程或服务一直试图打开端口53. | 运行`scripts\install_fortress.ps1`的第1步,将端口完全分配给AdGuard Home. |
| 打开个人电脑后,页面在第一次访问时加载速度缓慢. | AdGuard Home的缓存很冷,托尔正在谈判他的第一个DoH电路. | 开始后60秒正常 一旦乐观的缓存被填满,答案就会以0毫秒的速度发出. |
| 浏览器显示 `ERR_ADDRESS_INVALID` (第3页) `netflix.com`). | 斯诺特被动,不会堵塞交通. AdGuard Home使用`filtering.blocked_services.ids`或本地规则返回`0.0.0.0`. | 检查 `filtering.blocked_services.ids` 时间 `C:\AdGuardHome\AdGuardHome.yaml` (或网络面板)并运行 `Clear-DnsClientCache`. |
| `snort.exe -V` 或 `SnortIDS` DLLs Winpchap x86 或驱动程序失败 Npcap. | 荡妇 Win64 安装器离开 DLLs x86 时 `C:\Snort\bin\`. | 它运行 `scripts\setup-snort.ps1` (远程DLS x86 和挑战) `C:\Windows\System32\Npcap` 时间 `PATH` 没有触摸 `WinDivert`)和有效单位 `COMPROBAR_SNORT.cmd`. |
| 没有互联网在大学/俘虏门户 或点亮VPN。 | `failsafe-dns.ps1` 看见 `127.0.0.1:53` 活(非紧急),覆盖 VPN DNS 或块 `:53` / NRPT 或 `HaGeZi filter_52` / `GoodbyeDPI` /Tor与网络冲突. | 应用共存(`-Profile censorship` + `tor-bridges.ps1` + 例外 VPN)或明确暂停监测任务 + `failsafe-dns.ps1 -Restore`. 见[`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-zh). |
| 所有外部DNS在开始或改变表/休眠后给出`SERVFAIL`. | 快系统时钟(无效) DNSSEC /托尔),, `privacy` 带有 UDP 的配置文件 `:53` 在Dock / 休眠后捕获或旧插座 。 | 同步小时(`w32tm /resync /force`),如果您是公共网络,则返回`-Profile tor`,或者重置`tor`和`AdGuardHome_Fortress_DoHBridge`. |

---

*手册编写和维护 [缩写](https://github.com/jpscalero). 受开源许可证MIT保护的项目.*
