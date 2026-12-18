# 🔎 Snort 2.9.x IDS 原生到 Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> 更新到 **v2.2.10** → [语言](Idiomas-zh)

> **被动实时Perimetral检测卡普(`Snort 2.9.20-WIN64 GRE` + `Npcap`),与`AdGuard Home`(`127.0.0.1:53` / `::1:53`),`Tor SOCKS5`(`127.0.0.1:9050`)和`GoodbyeDPI`(`WinDivert64.sys`)在不发生冲突的情况下共同存在.** 基辅语

---

## 1. 联合国 为什么Snort 2.9.x Win64处于被动模式(而不是Snort 3)?.

在Windows 11上,**Snort 3在WSL / Linux之外没有稳定的本地**支持. **Snort 2.9.x Win64**分支(关于`2.9.20-WIN64 GRE Build 82`的验证)提供使用**Npcap**的本土捕获,没有虚拟化或网络超载,并作为Windows(`SnortIDS`)服务运行,减少内存消耗.

| 技术决定 | 在要塞执行 | 原因 |
| :--- | :--- | :--- |
| **IDS 引擎** | `Snort 2.9.20-WIN64` 时间 `C:\Snort\bin\snort.exe` | 自然稳定性 x64 与 `sf_engine.dll` / `sf_*.dll` 预处理器 |
| **驱动程序抓取** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) (中文(简体)). | 未触及的NDIS LWF与 `WinDivert64.sys` (`GoodbyeDPI`) |
| **操作模式** | 被动 IDs (`-A fast` 改为: `C:\Snort\log\alert.ids`) | 封锁`53`港口或DNS延迟退化的风险为零 |
| **安全通知** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**失败 - 关闭的**) | 没有静悄悄地回落到`https-direct`只选择在`SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`团体的反垃圾桶中 |

---

## 2. 国家 建筑和与堡垒的融合

```mermaid
flowchart LR
    LAN["🌐 Adaptador Físico LAN / Wi-Fi"] -->|"Copia pasiva L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Coexistencia sin interferencia"| LAN
    Snort -->|"Escribe alertas (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (SERVICIO LOCAL)"]
    Notify -->|"Lee URL cifrada DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed vía SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Red Tor"]
    Tor --> Ntfy["📱 Topic Privado ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Monitoriza SnortIDS, alert.ids y Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Comprime > 10 MB / Retiene 14 .zip"| AlertLog
```

---

## 3个 自动部署

[`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1)(或带有`-IncludeSnort`的主安装器)脚本自动化完成集成到Windows 11/10中:

1. **飞行前不发生冲突:** 验证 `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` 时间 `53` 端口和自动检测实际的局域网子网络、链接门和激活 `\Device\NPF_{GUID}` 接口。
2. **DLS 缓解 x86:** 官方Snort 2.9.20 (英语). Win64 安装器复制 32 位 DLS Winpchap (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`时 `C:\Snort\bin\`。合并器将自动删除到 `C:\Snort\bin\legacy-x86-winpcap-bak\` 和挑战 `C:\Windows\System32\Npcap` 时间 `PATH` 和 `AppEnvironmentExtra`.
3. **已验证配置:** 生成 `C:\Snort\etc\snort.conf` 从 `config/snort.conf.template` (与 `config checksum_mode: none` 宽容 *TCP 校验和卸载*)和安装 `config/local.rules` (55条规则) `snort.exe -T -c C:\Snort\etc\snort.conf`.
4.  **服务和任务:** 登记 `SnortIDS` 音轨 **NSM 系统** (`AppDirectory=C:\Snort\bin` 单位 `npcap`),任务 `Snort_Notify_Watcher` (最低特权) `S-1-5-19`), `Snort_LogRotate` 和 `Snort_Health` (每5分钟,mutex股份) `Global\\FortressSnortService` 有监督的,固定 Npcap `AdminOnly=1` 和最新情况 `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` 和 `snort-manager.ps1` 与寄存器的哥哥重合 `jpscalero/snort-fortress` v1.1.0 (英语).

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4个 55项地方规则(`config/local.rules`)

所有规则都使用动态变量(`$HOME_NET`,`$LOCAL_IP`,`$GATEWAY_IP`),行格式和范围`SID 1000001` - `1000112`:

| SID 范围 | 类别 | 她在接什么电话? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **监测领域** | HTTP / SNI / DNS 访问 `facebook`, `instagram`, `tiktok`和 `pastebin.com` |
| `1000010`–`1000011` | **ICMP 局域网/外部** | `echo-request` 介于 `$HOME_NET` (`"Haciendo ping entre equipos de la red"`)和外部敲击 |
| `1000020`–`1000028` | **扫描图** | SYN、FIN、XMAS、NULL和有效载荷民意测验 `Nmap` 改为 `:53` / `:80` 页:1 `$LOCAL_IP` 并扫荡 `$HOME_NET`  |
| `1000030` | **访问 SSH** | TCP试图移植受保护机器的 `22` |
| `1000040` | **RDP 访问** | TCP试图 `3389` 端口位于 `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS(: 53.** | UDP/TCP交通口岸`53`从`$HOME_NET`到除`127.0.0.1`,`$GATEWAY_IP`和`$LOCAL_IP`以外的服务器. |
| `1000060`–`1000062` | **当地发现** | 多广播交通/广播 `mDNS` (`5353`), `LLMNR` (`5355`和 `NBT-NS` (`137` / `138`(单位:千美元) |
| `1000070`–`1000071` | **攻击 WPAD** | HTTP / DNS 与 `content:"wpad"; nocase;` 的协商或请求 |
| `1000080`–`1000081` | **Fuga DoT和港口要塞** | DoT(`853`)出入境企图进入内港(`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **扩展规则(2.2.7 +)** | SSH / RDP 毛力, ICMP扫描与食品, 远程外部访问, Telnet / FTP / SMB / RDP / VNC / SSDP 互联网, 后门端口, ICMP 过滤(`1000103` 现在 `dsize:>512` rev:2)和疑似用户 |
| `1000110`–`1000112` | **下载 HTTP** | `.exe`, `.ps1` 和 `.bat` 使用 `pcre:"/\.ext([?#]|$)/iU"` (修订版:2)无虚假 `.battery` 或 `/exec` |

---

## 5个 安全推力警报(`snort-notify.ps1`),旋转和监视

* **主题高 en加密 DPAPI:** 部署时,一个128位元(`fortress-snort-<32 hex>`随机化主题 `DPAPI LocalMachine` 时间 `C:\Snort\etc\notify.env` (`ACL` 仅限于 `SYSTEM`, `Administradores` 和 `SERVICIO LOCAL` / `S-1-5-19`)生成。
* **故障隐私(v2.2.10):**配属`SNORT_NTFY_VIA_TOR=1`(合并)**没有自动回落到`https-direct`**. 直接发送只允许与`SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`(显式的选入,暴露实际IP)或独立无Tor. 每一次尝试都使用`--max-time 8`,有2次尝试,还有一次麻黄的SOCKS5证书(`--proxy-user`)强迫另一条线路. 如果 Tor 失败, 您会将 `[WARN]` 与错误和未解决的事件一起注册, 并备份为 60 s, 以避免阻碍 `alert.ids` 的读取 。 URL / 话题和令牌从未传递到命令行(从`finally`删除了限制的ACL的时间文件).
* **填充 v2.2.10:**的`.curlcfg`时间文件是空的,使用实际的ASids(`*S-1-5-18:F`,`*S-1-5-32-544:F`,`*S-1-5-19:R`)与`icacls`混合,如果`$LASTEXITCODE`为0,则只写副本(如果错过: `acl-failed-<código>`) `VER_SNORT.exe`(未签名的WinForms Visor,`FileVersion 0.0.0.0`)从`C:\Snort`撤出,并保存为外部后卫. 使用`COMPROBAR_SNORT.cmd`或`GESTOR_SNORT.cmd`.
* **反垃圾邮件和隐私:** 葡萄警戒暴发(DIY对一般 `20 s` / `60 s` 在局域网发现时,每批货物最多6批 `15 s`)并隐藏内八分体(`LAN(.xxx)`, `LAN-IPv6`).
*  **全旋转:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1` (日数) `03:30` 和每个 `6 horas`: 压缩 `alert.ids` 路过时 `10 MB` 输入 `C:\Snort\log\archive\alert-*.ids.zip` (保留14),清洗渔获物 `snort.log.*` 超过24小时 **保存最新的 10 个NSSM 登录** (`snort-service.stderr-*` / `stdout-*`)和断开 `notify\snort-notify.log` (单位:千美元) `.old` 如果超过 1 MB 。
* **监视器(W)`watchdog.ps1`和 `Snort_Health`:** 两个表 `SnortIDS`, `snort.exe`, `alert.ids` 和 `Snort_Notify_Watcher`共享 `Global\\FortressSnortService` mutex 以避免立即重新开始服务。 如果输出失败, 监视狗也会重新启动 Tor 。

```powershell
# Consultar la URL/topic actual para suscribir el móvil en ntfy (Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar notificación de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

---

## 6个 Windows 11的NPF接口和限制

| NPF 接口 | 在要塞使用 | 说明和制约因素 |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **连续服务 `SnortIDS`** | 从第三方获取局域网流量、泄密和多播/广播流量(p. 3)e. (中文(简体)). g mDNS). 在Wi-Fi *和*(`Dot11Support=0`)适配器中,802.11 专门供其他局域网 MTS使用的单装装置 |
| `\Device\NPF_Loopback` | **根据要求及时进行审计** | 抓取 `127.0.0.1` 和本地连接到您的 IP 。 它被排除在连续服务之外,以避免来自`decoy_dns.js`和`doh-tor-bridge.js`的恒定噪声: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> 浏览器中的**`ERR_ADDRESS_INVALID`并非来自Snort:** Snort以被动模式运行,不阻断连接. 如果一个合法域(如`netflix.com`)显示`ERR_ADDRESS_INVALID`,AdGuard Home正使用`filtering.blocked_services.ids`或`C:\AdGuardHome\AdGuardHome.yaml`的自定义规则返回`0.0.0.0`.

---

## 7个 1Clic和清洁还原的验证

*  **全面核查:** 双击 **`COMPROBAR_SNORT.cmd`** (或运行) `verify_snort.ps1`),检查完整的套房 **28/28** 从要塞 `test_fortress.ps1` 页:1 `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55条规则,阅读/旋转 `alert.ids` 作业 `Snort_Notify_Watcher`,推动 ntfy 根据Tor和宣言SHA-256。 **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`)提供了12个选项:状态,警报,规则,配置,验证,服务,旋转,通知,完整性,报告,任务和帮助.
*  **完整和无损还原:** 要完全删除 Snort (`SnortIDS` 任务, `C:\Snort` 并增加了投入 `PATH` 恢复 `watchdog.ps1` 和 `fortress.manifest.json` 原件 **未触及 `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` 和 `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

另见参考报告[SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md)。

> **与`jpscalero/snort-fortress`的关系:** Snort ids也作为独立的寄存器发布(`jpscalero/snort-fortress` v1.1.0). 在这个寄存器中,`verify_snort.ps1`,`snort-manager.ps1`,`snort-notify.ps1`,`snort-health.ps1`和`snort-logrotate.ps1`与该版本完全相同. `scripts/setup-snort.ps1`是犬科植物的执行,`extras/snort/*.ps1`是兼容的包装器.
