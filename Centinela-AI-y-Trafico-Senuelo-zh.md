# 🤖 哨兵AI和Fan引擎

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **更新 v2.2.10(2026-12-18):** Harden Secret Management (命令行中没有密码/ 令牌, 带有独家ACL的麻黄文件, 保护) `.env`和 `AI_MODE=off` 当没有双子座/奥拉玛设置时透明. [语文](Idiomas-zh) [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


该要塞包含两个自主模块,旨在提供智能主动防御,提供人工智能和统计导航功能.

---

## 🛡️ 1. (英语). Rye (`ai_dns_guard.js` v2.1) (中文(简体)).

AI Sentinel是一个主动积极的背景恶魔 监视着人类 *查询日志(T)*(单位:千美元) AdGuard Home 通过其内部的实时REST API. 它结合了信息数学,临时规律分析和基因人工智能.

### A类. DGA 探测算法在Raiz Domination (Shannon's Entropy)
现代恶意软件使用域生成算法(*域生成* 或DGA)通过避免静态黑名单来联系其指挥和控制服务器(C2).

Shannon的Entropy在字符序列中测量随机性或信息紊乱率:

$H(X)= -\ sum {i=1} ^ {n} P(x i)\日志 2 P(x i)$

* **合法的人类领域:**有可辨别的词典结构(e. (单位:千美元) `wikipedia.org`,`github.com`),典型的 en在2.1至3.2之间.
* **域名 DGA / 恶意文件夹:**伪随机链(e. (单位:千美元) `x7k9p2mqz1b4.com`,`a99fd83b2c1.biz`),具有一般高于3.85元的 en.
* **智能顶层域提取器(`extractApexLabel`):** 不同于检查第一个子域(导致Cloud Run,AWS或Azure等假阳性云平台向容器指派ids hash)的智能算法,哨兵在考虑ccTLDs(`.co.uk`,`.com.es`等)的同时,取消了实际可注册的根域(SLD).

### B类. 周期性信标c2(光圈)的热度分析
许多先进的入侵植入器(Cobalt Strike、Havoc Demon、Empire和Bank Trojanes)每1美元秒就向它们的C2基础设施发射定期信标脉冲。

《哨兵》记录了每个非域名的时间封条,
1. 它测量连续磋商之间的间隔时间(\Delta t i=t i-t {i-1}美元)。
2. 如果协商发生在信标范围内(在10\文本{s}美元和300\文本{s}美元之间),则计算**标准偏差(\签署$)**阻滞(*jitter*):
$==============================================================================================================================================================================================================================================================
3. 低标准差 (\ sigma < 4. 0\ text {s} $) 表示机器生成的机械凸起, 触发 C2 信标提醒 。

### C. 与双子体AI进行的背景仲裁
当一个域被高 en或周期信标列为可疑时:
1. **解锁**:域及其衡量标准发送给 **双子体AI** API(通过 Tor 运行) SOCKS5 何时 `AI_USE_TOR=1` 与 DPAPI对 `config/.env` 加密密钥 API)使用威胁法证分析器即时.
2. **云基础设施意识**:该模型区分了合法的云坑(Cloud Run, Azure, AWS, CDNs)和真恶意软件域.
3. **外科封锁**: 只有模型确认判决为`MALICIOUS`,热阻规则(`||dominio^`)才会使用它的API注入AdGuard Home.
4. **红色托尔(`.onion`)** 排除: Tor v3域(56个字符随机坑)通过设计省略,以避免在浏览暗网时出现假阳性.

---

## 🎲 2. (英语). 座椅交通发动机(`decoy_dns.js`)

即使使用DNS加密到Tor上,一个接入电信的网络观察者也可以尝试进行流量分析攻击(英语:*时间攻击*通过审查:
* DNS请求启动当天的准确突起和瞬间.
* 启动音量和会话时间比 。

### 他如何操作诱饵
1. **Benign域目录:** 包括50多个受人尊敬的和最有声誉的目的地(国际大学、免费软件项目、美国航天局/欧空局等空间机构、博物馆和IETF和W3C等标准联合体)。
2. **Jitter 动态反琴器:** 问询不定期播放。每个请求的节目在连续随机延迟的间隔时间中如下: **20秒55秒**.
3. **存在收益:** 合成噪声与实际请求相融合,使其在面对计算机时不会浏览和阻止推断.

---

## 🧪 核查和诊断摘要

这两个单元都由**自赔观察组织**(`watchdog.ps1`)持续监测,该观察组织:
* 请检查access-date=中的日期值 (帮助) `node.exe`和`ai_dns_guard.js`和`decoy_dns.js`保持活动.
* 如果这些改革是完整的,则以无形的背景对其进行改革。
* 它自动删除任何重复实例以优化系统资源.

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
