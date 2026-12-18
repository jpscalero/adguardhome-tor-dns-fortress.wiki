# 🔒 撕裂图 DNSSEC和摄影安全

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **更新 v2.2.10(2026-12-18):** 对安装器进行加密监测(SHA-256和 Authenticode `AdGuardHome.exe`),SHA-256 完整性倍数,49个文件在 `C:\AdGuardHome` 和 DPAPI 生成 ntfy 主题。 [语文](Idiomas-zh) [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


在要塞的建筑中,运输通道的加密(DoH 关于 Tor) 解析 **保密性** 和 **匿名** 不过 **真实性** 资料来源。 

为确保无人能够掺和DNS响应,该系统执行**DNSSEC(域名系统安全扩展)**和一个**Bugus NXDOMAIN**检测模块.

---

## 1. DNSSEC 加密信任链

DNSSEC基于不对称密钥加密法(ECDSA / RSA-SHA256)向DNS登记册添加数字签名.

```mermaid
graph TD
    Root["🔑 Zona Raíz (.)<br/>Clave KSK Raíz (ICANN)"] -->|Firma DS| TLD["🔑 Zona TLD (.org / .com)<br/>Clave ZSK / KSK de Zona"]
    TLD -->|Firma DS| Domain["🔑 Zona de Dominio (github.com)<br/>Clave Pública del Dominio"]
    Domain -->|Firma RRSIG| Record["📄 Registros A / AAAA / HTTPS<br/>(Datos Verificados)"]
    
    subgraph ValidacionLocal ["🛡️ Validación Criptográfica en AdGuard Home"]
        Record -.->|Comprobación RRSIG| Validator["Cálculo Criptográfico Local<br/>(enable_dnssec: true)"]
        Validator -->|Firma Válida| Trust["✅ Auténtico y No Modificado"]
        Validator -->|Firma Inválida / Tamper| Drop["🚨 SERVFAIL (Ataque Bloqueado)"]
    end
```

### 参与记录
1. **RRSIG(资源记录签名):** 包含使用区域私人密钥在一组日志上计算数字签名。
2. **邓斯基:** 包含用于 AdGuard Home 以验证 `RRSIG` 签名。
3.  **DS(代表团签名人):** 这个 *哈许* 密码密钥 `DNSKEY` 在父区(例如: `.com` 用于域 `ejemplo.com`),创建一个不间断的链条,直到ICANN的根键.
4. **NSEC / NSEC3(下一个安全记录):**侵入密码演示,**域不存在**,阻止中间人发明响应或废除合法域.

---

## 2. 减轻威胁 DNSSEC 在堡垒上

| 米蒂加多攻击 | 攻击机制 | 怎么样 DNSSEC 伸缩 |
| :--- | :--- | :--- |
| **卡切(卡明斯基袭击)** | 注射假冒的UDP套件并带有剥离的交易ID,将一个长凳与恶意IP联系起来. | 攻击者没有生成数学一致的私钥 `RRSIG` 登记。 AdGuard Home 放弃腐败反应。 |
| **BGP Rite 绑架(BGP劫持)** | 宣布恶意AS的欺诈路线拦截到公共DNS服务器的流量. | 即使流量落在冒牌DNS服务器上,任何更改后的响应都会没有有效的签名,会被拒绝. |
| **IAPA的域名退休** | 运营商将审查过的场所转移到政府封锁门。 | 合法网站的签名不会与IAPA屏蔽门户的IP匹配,导致立即拒绝. |

---

## 3个 反对绑架 "Bogus NXDOMAIN"

### 协会的虐待做法
当用户键入一个不存在域(例如. `web-que-no-existe-12345.com`),DNS标准规定返回一个**`NXDOMAIN`**(非存在域)响应代码.

然而,许多互联网供应商(Movistar / Telefónica、Vodafone、Orange、Comcast和Verizon)截取了应当退回的`NXDOMAIN`的查询,并用**假IP地址**用自己的广告服务器回复:
* 将浏览器重新导向带有广告的门户网站,赞助链接和跟踪像素.
* 中断依赖于接收合法`NXDOMAIN`的应用程序,以验证名称或检测服务可用性.

### NXDOMAIN 列表于 `AdGuardHome.yaml`
在堡垒上,我们制定了`bogus_nxdomain`指令,其中最广泛的劫持图片:

```yaml
dns:
  bogus_nxdomain:
    - 92.242.140.21       # Barefruit ISP Hijack
    - 92.242.132.16       # Barefruit ISP Hijack
    - 92.242.132.24       # Barefruit ISP Hijack
    - 212.166.190.241     # Telefónica / Movistar España DNS Redirector
    - 212.166.190.242     # Telefónica / Movistar España DNS Redirector
    - 80.58.61.250        # Terra Networks / Telefónica Ads
    - 80.58.61.254        # Terra Networks / Telefónica Ads
    - 62.36.225.150       # Vodafone España Redirector
    - 146.112.61.106      # OpenDNS Block/Search Guide
    - 8.15.7.117          # Level 3 Search Hijack
    - 8.15.7.118          # Level 3 Search Hijack
    - 63.251.179.17       # Qwest / CenturyLink Hijack
```

**行动机制:** 如果上游服务器返回 IP 地址 `bogus_nxdomain`, AdGuard Home 检测商业劫持,丢弃 IP 并给予客户端明确的标准 `NXDOMAIN` 代码。

---

## 4个 专有隐私比较矩阵

| 议定书 | 过境填充 | 数据认证 | IP 隐藏到溶剂 | IPS知识产权的灌溉 |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ 没有 | ❌ 没有 | ❌ 号(IP暴露于IPS和服务器) | ❌ 纽拉 |
| **DNS超TLS(DoT 853)** | ✅ 拖线 | ⚠️ 只有这样 DNSSEC | ❌ 号(IP暴露于服务器) | ⚠️ Poor(第853号港口易于封锁) |
| **DNS-Over-HTTPS (中文(简体)).DoH 443)**| ✅ 拖线 | ⚠️ 只有这样 DNSSEC | ❌ 号(IP暴露于服务器) | 🟡媒体(与443网络流量混合) |
| **福塔莱萨(福塔莱萨)DoH +托尔+ DNSSEC + GDPI(+ GDPI)** | ✅ TLS + 托尔 | ✅ **撕裂图 DNSSEC** | ✅ **100%匿名(或离开节点IP)** | ✅ **最大值(E)WinDivert 分散式 TCP)** |

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
