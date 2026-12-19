# 🚀 快速安装指南 (1- 点击)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> 更新时间 **v2.2.10 (中文(简体)).** · [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

该指南描述了从零开始在Windows 11或Windows 10站部署DNS要塞的程序.

---

## 📋 以往所需经费

1. **操作系统:** Windows 11或10(64位).
2. **PowerShell: (中文(简体)).**版本5.1(Windows)或PowerShell 7+.
3. **建议的基础软件:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** 提取到 `C:\AdGuardHome` (自动下载和核实(SHA-256+) Authenticode作者: `INSTALAR-TODO.cmd` 如果缺少的话).
   * **[托尔专家 Bundle](https://www.torproject.org/download/tor/):**作为服务安装(`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** 作为服务安装(E)`WinDivert64.sys`).
   * **[节点.js](https://nodejs.org/):**为DoH / Tor桥(`5336`),Rye AI和Fancy交通.
   *  **可选(被动身份):** **[Npcap](https://npcap.com/)** (与 *循环支持*) + **2.9.x 鼻涕虫 Win64** 输入 `C:\Snort` 以激活本地网络和泄漏 [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-zh).

---

## ⚡ 自动安装

### 方案 A — 一键安装（新设备，推荐 v2.2.10）
双击仓库根目录中的 **`INSTALAR-TODO.cmd`**：提升权限，下载 **AdGuard Home v1.0.2**、**Tor Expert Bundle 16.0.4** 和 **GoodbyeDPI 0.2.2**，并校验固定的 **SHA-256 与 Authenticode**（不一致则以代码 1 中止）；随后通过 API 完成 AdGuard Home 向导，无需打开浏览器，也不通过命令行传递密码（使用 ACL 为 `SYSTEM`/`Administradores` 的临时文件），应用堡垒配置并检查结果。Snort 为可选项，最后会询问是否安装。

> **安全新闻v2.2.10:** `asistente-adguard.ps1`用装甲ACL在`PANEL-CREDENCIALES.txt`中写下实际密码(`$panelSecret`),并删除内存变量. `snort-notify.ps1`创建一个空的`.curlcfg`,使用真实的ASI和`$LASTEXITCODE`验证ACL,然后只写证书. Hashes SHA-256 完全相同 repo ↔ `C:\Snort` (CRLF)和`VER_SNORT.exe` 没有撤销的标志 `failsafe-dns.ps1`使用6.5秒超时的实际UDP探测器,并重新尝试 `test_fortress.ps1`支持 `-Pause` 最终SHA-256 倍数重获. 附有`INSTALAR.cmd`的手册仍作为备选B提供。

### 备选案文B - 高级PowerShell(人工安装)
1. 打开 **PowerShell 作为管理员**(右键点击主菜单) *终端(管理员)*或*Windows PowerShell(管理员)*.
2. 克隆官方仓库:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. 运行安装脚本(添加) `-IncludeSnort` 如果你有的话 Npcap / Snort and you wish to complete the ids into the same pass: / Snort and you wish to difference the ids into the same pass: -你想要把身份标识整合到同一个传承中:
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

脚本会自动关心:
* 应用 `IcsDnsEnabled` 注册表修复以处理端口 53（不修改 `ServiceDll`）。
* 部署 `AdGuardHome.template.yaml`、DoH/Tor 桥（`5336`）、AI 哨兵、Decoy、Watchdog 和 `fortress-analyzer.ps1`。
* 配置所有活动的非启动式适配器以瞄准`127.0.0.1`(仅在IPv6激活的情况下才使用`::1`),并收紧协议(`LLMNR`,`NetBIOS`,`WPAD`,`SMBv1`).
* 为了找出秘密 `config\.env` 与 **DPAPI** (`protect-env-secrets.ps1`),屏蔽的ACLs / SHA-256 (`protect-fortress.ps1`),并应用防漏墙规则(`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* 创建计划任务(`Watchdog`,`Analyzer`,`Watchdog_Guard`,`Failsafe`,选入旋转),可选整合**Snort ids**(`scripts\setup-snort.ps1`).
* 推出`test_fortress.ps1`诊断套件(**28**检查).

### 备选案文C - 独立添加或更新Snort 2.9.x IDS(55条规则)
如果要塞已经安装了, 您希望添加被动的微小披风:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 国家检查

* **完成DNS要塞(28/28次检查):**双击**`COMPROBAR.cmd`** 或运行:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + 1 点击要塞:**双击**`COMPROBAR_SNORT.cmd`**(或12个管理选项的`GESTOR_SNORT.cmd`)或运行:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
如果所有的测试都标记为`OK`,你的装备是100%的装甲. 只反转不触摸AdGuard,Tor和GoodbyeDPI的Snort,运行`.\revert_snort.ps1`.
