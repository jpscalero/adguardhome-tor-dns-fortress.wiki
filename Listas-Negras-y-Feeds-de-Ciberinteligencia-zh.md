# 🎯 内格拉列表和网络智能种子

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **更新 v2.2.10(2026-12-18):**最新文件为v2.2.10,以12种语言覆盖. 扩大的Snort(55)规则加强了对下载和C2的检测. [语言](Idiomas-zh) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


堡垒包括一个弯曲选择的块滤波器,将防侵入性广告,生物鉴别跟踪仪/遥测仪,以及主要是**主动威胁情报费**(疟疾,血栓,肉网C2)结合起来.

---

## 📋 1. (英语). 纳入植株的列表目录

| 列表/种子 | 供应商/维护者 | 安保办法 | Aprox数量。 行政和预算问题咨询委员会 |
| :--- | :--- | :--- | :---: |
| **adGuard DNS 过滤器** | 警卫队 | 广告、遥测标语和全球网络分析。 | ~60.000 |
| **AdWay 默认块列表** | 社区开源 | 移动和应用生态系统特有的广告和遥测领域。 | ~15.000 |
| **OISD 块状小**| Stephan Schilders (OISD) (英语). |**0 假**正数退役名单. 它在不突破合法导航的情况下阻断了轨道. | ~45.000 |
| **大块块列表** | 恶梦 | 全面整合计量,遥测和入侵广告服务器. | ~80.000 |
| **马拉韦勒家政师** | MalawereDomainList.com 互联网档案馆的存檔,存档日期2013-12-02. | 涉及经证实的开采和特洛伊的分布活动的演讲和领域。 | ~1.500 |
| **伪军** | 伪军项目 | 积极开展信用盗窃,银行倾斜和银行恶意软件等活动. | ~35.000 |
| **扫描块列表** | 丹德利翁芽 | 伪造技术支持骗局、非法发电机和欺诈门户。 | ~12.000 |
| **WindowsSpyBlocker (Spy Rules) (英语:Spy Rules) (英语).** | 疯了 | 微软Windows的Telemetries,背景诊断和诊断服务器. | ~800 |

---

## 🛠️ 2. (英语). AdGuard Home 高级过滤语法指南

您可以在 `user_rules:` 部分下将自定义规则添加到 `C:\AdGuardHome\AdGuardHome.yaml` 或直接添加到网络界面(`Filtros` > `Reglas personalizadas`):

### A类. 基本域和子域封锁
```adblock
||tracker.ejemplo.com^
```
* 它阻断了`tracker.ejemplo.com`和任何子域作为`sub.tracker.ejemplo.com`.
* `^`字符充当端名或端口分隔符.

### B类. 重写到 NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* 返回“不存在域”的标准代码,而不是与 `0.0.0.0` 响应。 DoH金丝雀(和Firefox一样)想要强迫系统DNS.

### C 完全TLDS封锁(密度)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* 拒绝在新的高水平域(TLD)下对任何域进行解析,常用于与所附档案的匹配.

### D类. 豁免和白名单(白名单)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* 该 `@@` 前缀定义了排除规则。
* `$important`修饰者给予该规则以高度优先地位,并忽略任何误包括域的共同体黑名单.

### E. 阻止隐藏解析器（Apple Private Relay / iCloud Mask）
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* 它防止网络中的苹果设备引导流量到iCloud的代理,确保所有查询通过对要塞的监控和加密.

---

## 🌐 3. (英语). 将网络智能种子整合到实时

对于企业或高度安全的环境,您可以订阅AdGuard Home的动态开放威胁情报信息:

### 建议种子:
1. **URLhaus (Abuse.ch) (英语).**
积极发布恶意软件和恶意下载 URL:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **威胁狐狸(Abuse.ch):**
IoCs和博特网:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX(开放威胁交换):**
以主机列表格式导出威胁脉冲 。

### 如何补充:
1. 输入 AdGuard Home 小组 `http://127.0.0.1`.
2. 前往 **过滤器** > **DNS 阻止列表**。
3. 点击 **添加**>**添加自定义的** 列表.
4. 输入种子的名称和 URL 。 AdGuard Home将自动下载列表并将其编译为RAM内存,并按预定的间隔更新.

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
