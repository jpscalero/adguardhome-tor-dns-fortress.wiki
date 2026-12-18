# 🏛️ 结构和数据流

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **更新 v2.2.10(2026-12-18):** `snort-notify.ps1` 通过 Tor 关闭失败, 无法使用实际容忍的 UDP 探测器(6.5 s + 重试), 55 Snort 规则, mutex watch dog / `Snort_Health` 和SHA-256的深入防御 在安装器检查。 [语文](Idiomas-zh) [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


该科仔细说明了DNS咨询的生命周期以及网络包如何跨越各堡垒的防御层.

---

## 🔄 DNS 请求生命周期

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplicación / Navegador
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ RAM Optimistic Cache
    participant AI as 🤖 Centinela AI (Gemini vía Tor)
    participant Bridge as 🔐 Puente DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nodos de Salida Tor
    participant Upstream as 🌍 DoH Neutrales (Quad9 / Cloudflare)

    App->>AGH: Consulta DNS UDP (ej. github.com o servicio.onion)
    alt Dominio .onion (Servicio Oculto Dark Web)
        AGH->>TorDNS: Enruta consulta hacia 127.0.0.1:5350
        TorDNS-->>AGH: Devuelve IP virtual sintética (10.192.0.0/10)
        AGH-->>App: Entrega IP virtual mapeada para navegación anónima
    else Dominio en Caché RAM
        AGH->>Cache: Búsqueda en memoria
        Cache-->>AGH: Registro A/HTTPS válido
        AGH-->>App: Respuesta Instantánea (0 ms)
        Note over AGH,Upstream: Si el TTL expiró, refresca en segundo plano vía Tor
    else Dominio Nuevo (Sin Caché)
        AGH->>AI: Inspección heurística y filtrado por listas negras
        alt Dominio Malicioso / DGA / Telemetría
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqueado)
        else Dominio Legítimo
            AGH->>Bridge: Consulta DoH local o Unbound recursivo (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flujo TCP local hacia Guard Nodes de Tor
            GDPI->>TorExit: Evasión de DPI en kernel (fragmentación SNI / TCP)
            TorExit->>Upstream: Entrega consulta cifrada DoH
            Upstream-->>TorExit: Respuesta DoH con firma DNSSEC
            TorExit-->>TorSocks: Retorna por el circuito de 3 saltos
            TorSocks-->>Bridge: Respuesta verificada
            Bridge-->>AGH: Devuelve respuesta limpia
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end

    Note over GDPI,Snort: Capa pasiva Npcap (sin interferir con WinDivert ni puerto 53)
    Snort-->>Snort: Detecta escaneos Nmap, SSH/RDP, WPAD y fugas :53/:853
    Snort->>TorSocks: Envía alertas ntfy DPAPI sanitizadas (snort-notify.ps1)
```

---

## 🛡️ 防御和目的角

### 1. 联合国 当地接待股(装订袋)
* **袜子:** `127.0.0.1:53` 和 `::1:53` (UDP和TCP)加上活动界面的本地IPv4.
* **Milling EDNS客户子网:** 已装配的烤肉(R)`edns_client_subnet.enabled: false`),没有为咨询输入客户的地理位置或子网络数据.
* **AAA 封锁:** 通过非加密的IPv6隧道防止交通泄漏.
* **网络动态同步:** Watchdog在WiFi或DHCP中自动检测IP更改,并重新配置链接端口,以确保持续可用.

### 2. 高压和IA检查层`ai_dns_guard.js`)
* 使用`ai_dns_guard.js`进行实时监测.
* 探测特洛伊信标的临时差异分析(C2 Beatoning).
* 在注册域(*Apex Domain*)中检测Entropy,使DGA在云平台上无假阳性.
* 使用手机验证Google的双子座API路由Tor SOCKS5(`AI_USE_TOR=1`,*故障关闭的*).

### 3个 内核水平外溢层(GoodbyeDPI)
* 使用`WinDivert.sys`驱动程序,选择向Tor的*Guard Nodes*(*Server Name*)发送的TCP包.
* IPS的被动式IPS审查系统无法重建破碎的套件并允许连接.

### 4. 填充、撤离和匿名运输层(`doh-tor-bridge.js`, Unbound 页:1
* 任何上游请求都默认通过本地桥**DoH / Tor(`127.0.0.1:5336`)**前往`socks5://127.0.0.1:9050`,没有独特的`User-Agent`,其中**EDNS0 磅RFC 8467**(128字节区块)和SOCKS5证书每10分钟旋转一次(`IsolateSOCKSAuth`). 可选,`privacy`简介授权使用**Unbound(`127.0.0.1:5335`)**.
* **流动和控制隔离认证:**与`IsolateDestAddr IsolateDestPort`和`CookieAuthentication 1`在`ControlPort 9051`,每个DoH解析器使用独立的Tor电路,局部监测咨询受到限制.
* **本地隐藏服务解析:**问讯到`.onion`域被重定向到`127.0.0.1:5350`,Tor在`10.192.0.0/10`子网络中动态生成一个虚拟IP映射与`AutomapHostsOnResolve 1`.
* **零盘写法:** 该 `AvoidDiskWrites 1` 指令防止Tor登记磁盘活动,最大限度地增强对法证分析的阻力.

### 5个 合适和安全的推斗篷(`Snort 2.9.x Win64`)
* NSM 系统 `SnortIDS` 使用被动模式和 **Npcap** (`checksum_mode: none`),并与 `WinDivert64.sys` 不干扰 `53` 端口 。
* 埃瓦卢亚 **55项地方规则** (`config/local.rules`, `SID 1000001` – `1000112`: 监测域、ICMP局域网平面、Nmap扫描、SSH `:22` 区域发展方案 `:3389` DNS 泄漏 `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS 袭击 WPAD).
* `scripts/snort-notify.ps1` 显示器 `C:\Snort\log\alert.ids` 下级 `SERVICIO LOCAL` (`S-1-5-19`) 账户, 数字高等 URL / 话题 `ntfy` 与 **DPAPI (`LocalMachine`)**,通过Tor进行内部消毒并发布限速通知 SOCKS5.

### 6个 防盗、监视和分析器(`v2.2.x`)披风
* **机密 DPAPI 和多个:** `protect-env-secrets.ps1` 将敏感的密钥图到 `config/.env` `integrity-check.ps1` 核查SHA-256和 Authenticode 签名。
* **多层次监测:** `watchdog.ps1`,`watchdog-guard.ps1`和`fortress-analyzer.ps1`(1分钟周期,自动旋转并检查`SnortIDS` + `alert.ids`).
* **粮食计划署/防火墙:** 明确封锁 DoT (`853/TCP`),DoQ (中文(简体)).`853/UDP`), mDNS (`5353`) 和公立医院 DoH (`443`),与 Linux 协调 `nftables-fortress.sh`.

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
