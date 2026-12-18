# 🏫 大学网络、 VPN 和互联网连接

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **更新 v2.2.10(2026-12-18):** 故障安全DNS不再与慢速Tor电路发生紧急情况:实际UDP探测器超时6.5秒,数发(`ProbeAttempts` / `ProbeDelaySeconds`),如果服务运行时 Socks 9050 打开,则额外回合。 `scripts\failsafe-dns.ps1 -Restore`. · [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


> **对大学、工作中心或公共网络为何可以截断互联网,** 

---

## 1. 联合国 机构及VPN失败地图

```mermaid
flowchart TD
    Red["🏫 Red Universitaria / VPN"] --> Gate{"¿Portal cautivo o bloqueo Tor/53?"}
    Gate -->|"Portal cautivo / Sin internet previo"| Fail1["⚠️ Failsafe ve 127.0.0.1:53 TCP vivo<br/>No pasa a EMERGENCIA; Firewall bloquea :53 DHCP"]
    Gate -->|"Firewall NGFW bloquea Tor o UDP :53"| Fail2["⚠️ Tor 9050 o Unbound 5335 bloqueados<br/>Puente 5336 devuelve SERVFAIL"]
    Gate -->|"VPN Split-DNS o Kill-Switch activa"| Fail3["⚠️ failsafe/analyzer fuerzan 127.0.0.1 en NIC VPN<br/>Bloqueo :53/NRPT rompe intranet o Kill-Switch"]
    Gate -->|"Filtro HaGeZi + GoodbyeDPI MTU"| Fail4["⚠️ filter_52 bloquea host VPN o WinDivert<br/>fragmenta paquetes con MTU bajo"]
```

---

## 2. 国家 案例A: 在大学或中心只使用要塞的 DNS 剪切

即使没有打开VPN,连接到WiFi(*埃杜兰*,嘉宾网络)或来自中心的以太网(Ethernet)可以切断连接,原因有五种真正的建筑原因:

1. **闭环(`Test-AdGuard53`) 闭环(ZQAQZ) 闭环(**):
   - `scripts/failsafe-dns.ps1`检查AdGuard是否响应,在不咨询互联网的情况下打开了`127.0.0.1:53`(`Test-AdGuard53`)的TCP套接字(如果升级失败,则避免出现紧急情况).
   - 由于`AdGuardHome.exe`仍然在当地活动,**不进入`MODO EMERGENCIA`**: 在Wi-Fi适配器中保持`127.0.0.1`,并保持`AdGuard_Block_Outbound_DNS_UDP/TCP`(`Program=Any`)的激活.
   - 校园路由器需要使用他内部的DNS DHCP(`10.x.x.x` / `172.16.x.x`) 解决被封存的认证门户并屏蔽先前的外部流量。结果: Tor(`9050`)没有完成 *拖带* -> `doh-tor-bridge.js` (`5336` 返回 `SERVFAIL` - > Windows 也不通过 UDP 解决门户 `:53` 因为防火墙挡住了他
2. **大学防火墙直接封锁Tor或DoH公共**节点:
   - 许多校园使用NGFW / IPS防火墙来阻挡Tor(`9001`, `9030`() 端口、 TLS Tor 打印和公众已知 DoH IPS. (英语).
   - `127.0.0.1:53`在当地听,但非蛋糕协商到期(`upstream_timeout: 5s`在`AdGuardHome.yaml`跳跃前`12s`在`doh-tor-bridge.js`桥). 解决方案: 允许桥(`snowflake`或`obfs4`)和`censorship`简介.
3. **检查 TLS(机构代理MITM)或 WPAD /常设咨询委员会**:
   - `doh-tor-bridge.js`严格有效远程TLS证明`dns.quad9.net`和`cloudflare-dns.com`使用固定ipe对SOCKS5. 一个拥有自己证书的企业HTTPS代理,如果Tor没有用桥来绕行,则会中断验证.
   - 此外,`scripts/harden-network-protocols.ps1`还设置了`AutoDetect = 0`和`DisableWpad = 1`,如果中心的网络要求它们进入互联网,则取消了WPAD / PAC的自动检测.
4. **使用 `privacy` (Unbound递归 `:5335`)** profile:
   - Unbound看似清晰的`53/UDP`对root和权威服务器来说几乎所有大学网络都屏蔽了任何未进入本地DNS(`SERVFAIL`即时)的外出`:53` UDP.
5. **`GoodbyeDPI`(`WinDivert64.sys`)干扰NAC 802.1X或TSO严格的**:
   - NEC 802.1X 控制器或盒 *中间框* 拒绝 TCP 分裂 `ClientHello` 离开 HTTPS 网站挂载 `ERR_CONNECTION_TIMED_OUT` 或 `ERR_CONNECTION_RESET` 虽然DNS确实解决了.

---

## 3个 案例B: 法院使用VPN + 堡垒在大学或公司的DNS

当激活 a **虚拟网络** (大学为 *Cisco AnyConnect 游戏*, *全球保护组织*, *堡垒*, *打开VPN*, *线导* 或商业 *穆尔瓦德*, *PrononVPN 计划*, *缩放* 页:1 **堡垒** 交互 **7个同时处理的案件** 这切断了内联网和互联网:

1. **VPN 虚拟适配器劫持 `failsafe-dns.ps1` 和 `fortress-analyzer.ps1`**:
   - 两者 `Get-TargetAdapters` (`failsafe-dns.ps1` 作为 `Get-FortressAdapters` (`fortress-analyzer.ps1` 选择 **全部** 适配器(`Get-NetAdapter -IncludeHidden`)与不包含 IP 的 IP `*Loopback*`,捕获 VPN 虚拟卡(`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - 每个`1–2 minutos`覆盖从VPN卡到`127.0.0.1`(和`::1`)的DNS,并重新启动`AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture、内联网Universitaria和来自Windows的NRPT表格**:
   - 中心VPN为内部域(`*.uni.local`,虚拟校园,图书馆)指定内部DNS(`10.x.x.x` / `172.16.x.x`)和**NRPT**(`Get-DnsClientNrptPolicy`)标准.
   - 通过强迫`127.0.0.1`,AdGuard将自己的私人名字通过Tor发送给Quad9 / Cloudflare(`NXDOMAIN`). 如果Windows试图使用`:53`给VPN DNS的NRPT表,则`AdGuard_Block_Outbound_DNS_UDP/TCP`(`Program=Any`)悄悄地将其丢弃. 许多VPN客户发现这种不一致,**推翻了VPN的连接,或者封锁了**的所有交通.
3. **Colilision with *Kill-Switch* / 反WFP从VPN Full-Tunnel**泄露:
   - 商业VPN在隧道外阻断与`127.0.0.1:53`的局部协商,而要塞则从VPN隧道(`AdGuard_Block_Outbound_*`)中阻断`:53`,`853`和Ips DoH. 两个防火墙互相屏蔽: **零输出 DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **关闭 VPN 服务器由 `HaGeZi filter_52`** 列表:
   - `config/AdGuardHome.template.yaml`包括已激活的**`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass`(`filter_52`)**,在设置隧道之前,它可以将`0.0.0.0` /`NXDOMAIN`交还大学或商业VPN跑道的域.
5. **超声波反射和 `5s` 报告 `12s`** 电路重置:
   - 连接 VPN 更改 Windows 默认链接门 `tor.exe` (`9050`电路成为孤儿,必须重建为3 *跳转到内部* 从地道(10-30秒)上, `upstream_timeout: 5s` 在AdGuard公司削减之前的请求 `12s` 从 `doh-tor-bridge.js` 桥。
6. **由 `GoodbyeDPI` + MTU 从 VPN** 减少:
   - WireGuard(`MTU ~1420`)和OpenVPN / IPsec(`MTU 1280–1380`)与`WinDivert`的零碎/更改包冲突,阻断了*握手* TLS.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10`与Tor**的碰撞:
   - 时 `config/torrc.template`, `.onion` 绘制为 `10.192.0.0/10`。如果大学网络或 VPN 池在 `10.192.0.0` - `10.255.255.255`,本地路线和Tor路线重叠。

---

## 4个 诊断和结算模式

### 快速医疗指挥部(PowerShell管理员)

```powershell
# Ver DNS en cada adaptador (incluidas tarjetas virtuales VPN y ocultas)
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 |
  Where-Object { $_.ServerAddresses } |
  Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# Ver reglas NRPT y rutas por defecto
Get-DnsClientNrptPolicy -ErrorAction SilentlyContinue
Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
  Select-Object InterfaceAlias, NextHop, RouteMetric

# Logs clave y aislamiento Tor vs DNS vs HTTPS
Get-Content C:\AdGuardHome\failsafe.log -Tail 20
Get-Content C:\AdGuardHome\analyzer.log -Tail 20
Get-Content C:\AdGuardHome\doh-bridge.log -Tail 20
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
curl.exe --socks5-hostname 127.0.0.1:9050 -I --max-time 12 https://check.torproject.org/
```

### 选项A - 与AdGuard + Tor(Split-DNS或Tor过滤校区)生活

1. 添加优先例外到 AdGuard (*过滤器 - >* 自定义规则),用于您的 VPN 域名相对于 `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. 切换到 **`censorship`** (`upstream_timeout: 10s`) 配置图,如果校园直接过滤Tor,则激活 `snowflake` 桥:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. 如果 TLS 网站在解析 DNS 后错过 MTU / NEC, 请暂停 `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. 如果内联网/VPN使用`10.192.0.0/10`,则改变`torrc`中的`VirtualAddrNetworkIPv4` a `172.16.0.0/12`,并重置`tor`.

### 选项B - 清洁时间范围(限制入口,需要WPAD或VPN Full-Tunnel带有Kill-Switch)

> [!IMPORTANT]
> 只运行`failsafe-dns.ps1 -Restore`是不够的,因为`Analyzer`(1分钟),`Failsafe`(2分钟),`Watchdog`(5分钟)和`Guard`(10分钟)将自动恢复`127.0.0.1`和防火墙规则.

```powershell
# 1. PAUSAR tareas supervisoras y restaurar DNS DHCP + apagar reglas anti-fuga
$fortressTasks = @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)
foreach ($t in $fortressTasks) {
  Stop-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
  Disable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
}
Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
  Where-Object { $_.CommandLine -like '*watchdog.ps1*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Restore
# Solo si el centro obliga WPAD/PAC: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -Undo
```

```powershell
# 2. REACTIVAR toda la fortaleza tras iniciar sesion en el portal o desconectar la VPN
foreach ($t in @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)) {
  Enable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
  Start-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
}
# Si hiciste -Undo antes: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -TargetDir C:\AdGuardHome
powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Trace
powershell -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

## 5个 互联网连接目录

| 原因 | 症状 | 技术原因/解决办法 |
|---|---|---|
| **专用门户(旅馆/机场/火车)** | "无互联网连接"不开放网络门户. | `failsafe-dns.ps1`看到`:53` TCP还活着,并屏蔽了DHCP的`:53` UDP. 它暂时使用**Option B**,并通过认证重新启动. |
| **快系统时钟(NTP / CMOS / 双启动)** | 几乎每个域都给出了`SERVFAIL`和Tor错过了靴子陷阱. | Tor拒绝小时后共识,DNSSEC(`enable_dnssec: true`)宣布`RRSIG`无效. Synonyza小时(`w32tm /resync /force`)并重置`tor` + `AdGuardHome`. |
| **Profile `privacy` 封锁UDP `:53` 离任** | 它在经过`-Profile privacy`后削减了一切 他回到了`tor`. | Unbound `5335`应该清楚`53/UDP` 许多网络封杀他. 滚回`apply-dns-profile.ps1 -Profile tor -Restart` |
| **网络 IPv6 或 RDNSS `fec0:...` 报告 `aaaa_disabled: true`** | 仅从没有IPv4输出的操作员连接IPv6或DNS IPv6. | 请检查access-date=中的日期值 (帮助) `Get-DnsClientServerAddress`,`ClientUseIPv6` at `torrc`和`aaaa_disabled` at `AdGuardHome.yaml`,或使用选项B. |
| **休眠 / 更改 WiFi <-> USB Dock (`Ethernet 2`)** | 30-90秒后暂停 或改变适配器。 | `watchdog.ps1` 同步 `bind_hosts` 仅用于 `Wi-Fi` / `Ethernet` 和 HTTP / 2 / 数据 SOCKS5 套接字挂起, 重新启动 `tor`, `AdGuardHome_Fortress_DoHBridge` 运行 `Clear-DnsClientCache`. |
| **桥 DoH / Tor `5336` 停止或饱和** | `:53`听,但新域给予`SERVFAIL`. | 测试`Test-NetConnection 127.0.0.1 -Port 5336`和`doh-bridge.log`运行`fortress-analyzer.ps1 -Once`或重置`AdGuardHome_Fortress_DoHBridge`. |
| **手动倒下2分钟窗口 `AdGuardHome`** | 随着AdGuard手动停止,Abrupt切. | 活动`AdGuard_Block_Outbound_DNS_*`规则直到`failsafe-dns.ps1`运行. 启动`AdGuardHome`或运行`failsafe-dns.ps1 -Trace`. |
| **与 EDR / Anticheat / DPI** 的不兼容性 `GoodbyeDPI` | DNS解析(`127.0.0.1`)但HTTPS给予`ERR_CONNECTION_RESET`. | 别闹了 `Stop-Service GoodbyeDPI -Force` 关于Tor的DNS隧道仍然受到保护. |
| **错误的选择性块`ERR_ADDRESS_INVALID` / `HaGeZi` / 内 容 提 要** | 特定网站或CDN看起来像网络坠落失败. | 请检查access-date=中的日期值 (帮助) **咨询记录在`http://127.0.0.1:3000`(`blocked_services`或`ai_dns_guard.js`隔离),解锁并运行`Clear-DnsClientCache`. |
| **入境警卫队 坠落或扼杀** | `tor` `Running`位于`9050`,但`check.torproject.org`失败. | 它与`scripts\tor-bridges.ps1 -Apply snowflake -Restart`激活桥梁. |

还要查查所有细节 [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
