# 📡 与路由器和移动设备的整合(全网络)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **更新 v2.2.10(2026-12-18):**文档与v2.2.10对齐(验证安装器,12种语言和更新的问题解决指南). [语言](Idiomas-zh) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


即使要塞安装在您的 Windows 11 ()`192.168.1.50`)主队,可以将其外围防护,Tor和Sentinel AI隧道延伸至 **你家或小办公室的所有设备** (Android / iOS智能手机,智能电视,电子游戏控制台和IOT设备).

---

## 🏠 1. (英语). 路由器级别配置 (Whole Network)

在将要塞所在的机器的IP设置为路由器的DHCP服务器上的主要DNS服务器时,任何连接到Wi-Fi或以太网的设备都会自动继承保护而无需安装额外的软件.

### 一般步骤:
1. 访问您的路由器的网络界面(通常是) `http://192.168.1.1` 或本地网络的网关。
2. 至**本地网络设置科(LAN)** > **DHCP**服务器.
3. 地点 **DNS 服务器**:
   * **DNS 小学:** 用要塞输入您的计算机本地IP地址(例如: `192.168.1.50`).
   * **DNS 中学:** **在布兰科的DIJALO** 或设置相同的IP(`192.168.1.50`).
   > [!CAUTION]
   > **从不引入二级公共DNS(作为8.8.8.8或1.1.1.1)**. 现代操作系统同时向两台服务器发送询问,或者说,导致您的一些询问从Tor隧道中泄露出来,没有保护或过滤.
4. 保存更改并重置路由器以续签特许权(*DHCP租赁*).

---

## 🔒 2. (英语). 路由器(先进防火墙)

许多IoT设备(如Google Chromecast,三星/LG Smart TV或Roku)在其固件(如 `8.8.8.8` 或 `8.8.4.4`,忽略 DHCP 服务器选项。

如果您正在使用高级路由器(W)**打开Wt**, **语气**, **OPNsense 语句**, **米克罗蒂克** 或固件 **类似梅林**),可以通过防火墙规则强制路由:

### 第1条: 53号港口(NAT港口转运)
抓取任何试图上互联网的 DNS 请求并将其送回 AdGuard Home:
* **议定书:** UDP 和 TCP
* **原港:** 任何端口
* **目标港:** `53` 苏维埃社会主义共和国
* **重定向目标:** `192.168.1.50:53` 苏维埃社会主义共和国

> [!TIP]
> 如果您已被激活 **2.9.x 喷雾器** (`scripts/setup-snort.ps1`),DNS (中文(简体)). `SID 1000050` – `1000051`)和发现(`SID 1000060` – `1000062` 立即检测寻求咨询外部DNS服务器的IOT设备(`8.8.8.8` 或宣布 `mDNS` / `LLMNR` 地方网.

### 第2条:扩大DNSDoT)
它在853端口防止使用DoT的设备跳过本地过滤器:
* **动作:** `REJECT` 或 `DROP`
* **议定书:** TCP 主题
* **目标港:** `853` 苏维埃社会主义共和国

---

## 📱 3. (英语). 移动设备设置

### Android (连接到本地无线网络)
1. 前往****调整 >**红色和互联网** >**Wi-Fi**.
2. 保留您的Wi-Fi,并选择**来修改**(或Gear图标).
3. 未倍数的 **高级选项** > **IP调整** > 更改 *DHCP* a **Static**.
4. 输入:
   * **DNS 1: (中文(简体)).** `192.168.1.50`(IP来自您的AdGuard Home服务器).
   * **DNS 2: (英语).** `192.168.1.50` (英语).

### 苹果iOS / ipadOS 软件
1. 转到**** 调整 > **Wi-Fi**.
2. 触摸信息按钮 **(一)**与您连接的WiFi网络.
3. 折叠并选择 **配置** DNS > 切换到 **手册**.
4. 删除任何现有的服务器,只添加:
   * `192.168.1.50`

---

## 🌍 4. (英语). 房屋外保护(VPN公路战车,带电线护卫/帆梯)

享受堡垒(AdGuard Home + Tor),同时使用移动数据或您家外的公共WiFi网络:

```mermaid
flowchart LR
    Mobile["📱 Móvil en 4G/5G / Red Wi-Fi Pública"] -->|Túnel Cifrado WireGuard/Tailscale| HomeHost["💻 Servidor Fortaleza (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (Puerto 53)"]
    AGH --> Tor["🧅 Circuito Tor SOCKS5"]
    Tor --> Internet["🌍 DoH Neutral / Unbound"]
```

1. 在您的要塞机上安装 **Tailscale** 或 **WireGuard** 。
2. 配置 AdGuard Home 听VPN的虚拟界面(在`AdGuardHome.yaml`将Tailscale的专用IP添加到`bind_hosts`).
3. 在Tailscale的移动应用程序中,选择要塞机作为您的 **全球名称** 启动本地 **覆盖 DNS**.
4. **结果:** 所有出家的DNS移动流量将前往您的个人电脑密码,并通过Tor网络通过AdGuard Home离开.

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
