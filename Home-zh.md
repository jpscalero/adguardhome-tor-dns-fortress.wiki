# 🛡️ 欢迎来到AdGuard Home的维基 + Tor DNS 隐私堡垒

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **文献版本:v2.2.10(2026-12-18)** · [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [安装指南](Guia-de-Instalacion-zh)

欢迎收看**`adguardhome-tor-dns-fortress`**项目的官方完整文件,该项目是一个具有高度隐私,审查器超常,防漏缓解和超音速屏蔽功能的建筑,用于Windows 11和10个工作站和网络.

---

## 📚 文件主题索引

### 📖 [堡垒主手册 (wiki-adcare)](wiki-adguard-zh)
主要百科全书文档整合为单文: 设计哲学,威胁模型,地形图,DGA检测数学公式,缓存优化,安装和监测矩阵.

---

### 🏛️ 建筑和安全
* **[建筑与数据流](Arquitectura-y-Flujo-de-Datos-zh):**临时序列图(Mermaid),包含从应用到DoH / Tor桥,Unbound递归和被动相 Snort ids的包路.
* **[Snort 2.9.x IDS 原生到 Windows 11](Snort-IDS-Nativo-Windows-11-zh):**被动结合**Npcap** 与 `WinDivert` (GoodbyeDPI)),55条地方规则(`config/local.rules`), `ntfy` DPAPI 通过 Tor 和干净的还原提醒(C)`revert_snort.ps1`).
* **[撕裂图解 DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh):**加密信任链(KSK, ZSK, RRSIG),并解除ISP对不存在域的商业劫持.
* **[Windows 11 的最终端口 53 解决方案](Solucion-Puerto-53-Windows-11-zh):** 低水平法医程序和反向工程 `ipnathlp.dll` 解决劫持 `SharedAccess` (ICS / Hyper-V) (中文(简体)).

---

### 🧠 智能和过滤
* **[哨兵AI和座位交通](Centinela-AI-y-Trafico-Senuelo-zh):**对香农对DGA恶意软件和DIY噪声系统的Entropy计算进行数学解释,具有动态的jitter(20-55s).
* **[黑名单和](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh)威胁种子:** 活动过滤器目录,AdGuard Home 高级规则语法和智能种子签名(URLhaus,威胁Fox).

---

### 🚀 部署和硬化
* **[快速安装指南(1-Click)](Guia-de-Instalacion-zh):**部署1-Click with**`INSTALAR-TODO.cmd`**(SHA-256 / Authenticode检查,AdGuard Home在命令行没有浏览器和密码,DNS配置,可选Snort和28检查套件).
* **[硬化水手和](Hardening-Navegadores-y-Sistemas-zh)系统:**优化配置Brave,Chrome,Edge和Firefox加密客户端 Hello (ECH) 自动解除LLMNR,NetBIOS和WPAD的Windows.
* **[集成到路由器和](Integracion-en-Router-y-Dispositivos-Moviles-zh)移动设备中:** 如何保护整个国内网络(Smart TV,控制台,Android Mobile和iOS)以及带有WireGuard / Tailscale的移动隧道配置.

---

### 📊 业务和医疗
* **[基准和](Benchmarks-y-Pruebas-de-Rendimiento-zh)延迟试验:**经验反应时间测量(内存缓存中为0ms),内存影响(整个套件的 < 180 MB)和自动登录脚本.
* **[运营和灾后恢复](Runbook-de-Operaciones-y-Disaster-Recovery-zh):**标准操作程序(SOP),无数据更新,Tor电路旋转和事件恢复游戏本.
* **[大学网络,VPN和](Redes-Universitarias-VPN-y-Cortes-de-Red-zh)连接科尔特斯:**完成校园诊断(*eduroma*),俘虏门户,VPN *Split-DNS* / *Kill-Switch* 带有堡垒dNS和其他互联网切片.
* **[零信任核查(零信仰)](Verificacion-Cero-Confianza-y-Auditorias-zh):** 8 外部和破坏性经验试验(`8.8.8.8` / `853`,`dnssec-failed.org`,Tor,`alert.ids`,`Stop-Service` Watchdog,SHA-256),以检查什么也没有模拟.

---

## ⚡ 链接和外部资源
* 📂 [GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)官方仓库
* 🧪 [生活诊断套件(`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [作者简介 (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 新闻v2.2.10(审计结束)

* **全权证书委员会助理:** `asistente-adguard.ps1`屏蔽ACL后将实际的面板密码(`$panelSecret`)写到`PANEL-CREDENCIALES.txt`,清理内存变量,并验证`$LASTEXITCODE`.
* **通知中ACL未关闭:** `snort-notify.ps1` 创建空 `.curlcfg`,应用 `icacls` 带有有效ASids(`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`),检查 `$LASTEXITCODE` 然后只写证书。如果错过返回 `acl-failed-<código>`.
* **`C:\Snort` 中的一致性与清理：** 在 `.gitattributes` 中固定 EOL 为 CRLF，9 个共享文件的 SHA-256 哈希一致，`VER_SNORT.exe`（未签名查看器）已移除并备份，且已记录签名的 `AdGuardHome.exe` v1.0.2，与固定版本 v1.0.2 对应。
* **UX 和 线条:** `test_fortress.ps1` 添加 `-Pause` 和交互式暂停(Lint / PSSA 除外) `.git`, `node_modules` 和 `dist` `tools/check-i18n.py` block stubs, 需要等值的 \\ 80% 部分和当前版本。 完整的翻译为 12 Repository 和 Wiki 语言。

### v2.2.9 - 继承基础(前一次审计)

* **失败关闭隐私:** `snort-notify.ps1`没有使用Active Tor的无声回落`https-direct`. 仅与 `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` 。 退休时,有身份证明的旋转式SOCKS,60s后卫,并一直注册为`[WARN]`.
* **受控安装器：** `descargar-componentes.ps1` 固定版本与 SHA-256（AdGuard Home v1.0.2、Tor 16.0.4、GoodbyeDPI 0.2.2），并验证 `AdGuardHome.exe` 的 Authenticode 签名；任何不匹配都会以代码 1 中止。
* **保护机密:**密码通过ephemeral文件使用独家ACL,即时ACL使用`PANEL-CREDENCIALES.txt`和`.env` Without `-SkipEnvAcl`.
* **不安全宽容:**实际使用`TimeoutMs=6500`的UDP DNS探测器,在启用紧急情况前进行重试和服务检查/SOCKS 9050.
* 统一 **鼻音:** 55规则调谐(`1000103`和`1000110` - `1000112` rev.2),NSSM日志旋转,mutex表狗/`Snort_Health`,`verify_snort.ps1`和`snort-manager.ps1`与`jpscalero/snort-fortress` v1.1.0.
* **质量和12种语言:** CI带有通用BOM,PSSA屏蔽,版本验证器,链接和i18N. 在寄存器中12种语言的文档,并按语言覆盖在这个维基语([语言](Idiomas-zh)语言).
