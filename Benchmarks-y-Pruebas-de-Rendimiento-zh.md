# ⚡ 基准和性能测试

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **更新 v2.2.10(2026-12-18):** 统一套房,32个测试没有网络(`npm test` 提供28张支票的直播套房(`test_fortress.ps1`); `snort-notify.ps1` 引用 Tor 的每次尝试为 8 s, 并应用 60 s 的后退 。 [语文](Idiomas-zh) · [更改日志](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


人们常常误认为通过Tor网络的路由DNS会降解网页浏览体验. 论文列出了实际性能指标,硬件资源的消耗以及**Gaple和A同步**技术,这些技术可以在**0 ms**得到响应.

---

## 📊 1. (英语). 解析延迟比较

在Windows 11上用标准的光纤(1Gbps)连接记录了下列测量结果:

| 解决阶段 | 平均延迟(RTT) | 隐私水平 | 用户看到的影响 |
| :--- | :---: | :---: | :--- |
| **DNS IAPA 计划(莫维斯塔/沃达丰)** | 12米 - 28米) | 🔴 Nil (斯皮亚多) | 快速但拦截和审查。 |
| **DNS 公营公司(CloudFlare 1.1.1.1)** | 14米 - 35米) | 南🟡(DoH) | 快 但你的IP在Cloudflare注册了 |
| **福塔莱萨: 仙女缓存(通过 Tor 第一次访问)** | 160毫秒 - 290毫秒 | 🟢 **最大** 最大 | 初始登录时只略微延迟~0.2s. |
| **福塔莱萨:** | **0毫秒 - 2毫秒** | 🟢 **最大** 最大 | **即时.** 比IAPA自己的DNS更快. |

---

## 🧠 2. (英语). 0毫秒的秘密: Mou鱼(`cache_optimistic`)

在传统的 DNS 服务器上:
1. 用户以失败的 TTL 导航到一个域 。
2. DNS服务器暂停请求并在线询问上游服务器.
3. 用户期望200 ms直到答案返回.

在**Fortaleza AdGuard Home + Tor**:
```mermaid
sequenceDiagram
    autonumber
    participant Browser as 🌐 Navegador
    participant RAM as ⚡ RAM Cache (AdGuard Home)
    participant Tor as 🧅 Red Tor (3 Saltos)
    participant Upstream as 🌍 Servidor DoH

    Browser->>RAM: Consulta 'wikipedia.org' (TTL expirado)
    RAM-->>Browser: 🚀 Entrega Registro en Memoria (0 ms)
    Note over Browser: La página web comienza a cargar de inmediato
    
    rect rgb(30, 45, 60)
    Note over RAM,Upstream: Proceso en Segundo Plano (Asíncrono)
    RAM->>Tor: Consulta de Refresco en Paralelo
    Tor->>Upstream: Petición DoH cifrada
    Upstream-->>Tor: Nuevo TTL y Firma DNSSEC
    Tor-->>RAM: Actualiza Registro en RAM
    end
```

**结果:**用户**在您通常访问的域中从未体验过Tor**的延迟. 每日感受到的潜伏状态是**0毫埃贡兹**.

---

## 💻 3. (英语). 系统资源消耗

该建筑设计具有无法理解的背景操作,配有家庭或工作设备:

| 构成部分 | 使用内存 | 使用 CPU (Rest) | 使用 CPU(DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home 核心** | ~ 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **大桥 DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 服务** | ~ 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI 司机(WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **哨兵AI(`ai_dns_guard.js`)** | ~ 30 MB - 40 MB | 0.1% | 0.5% |
| **座椅交通(`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **监视犬 + 分析器 (`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + 监视器(可选)** | ~ 25 MB - 45 MB | 0.1% | 0.5% |
| **太福塔莱萨公司** | **~ 185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> 整个防御套件的总内存消耗量大约等于**的消耗量一个**网页浏览器标签,这使得套件即使使用微小的硬件(4GB或8GB RAM)也完全可行.

---

## 🧪 4. (英语). 自动基准脚本

您可以对 PowerShell 应用以下脚本来测量安装的确切性能:

```powershell
<#
.SYNOPSIS
    Benchmark de Latencia para AdGuard Home Fortaleza Local
#>

$testDomains = @(
    "github.com", "google.com", "wikipedia.org", "kernel.org",
    "microsoft.com", "amazon.com", "cloudflare.com", "reddit.com",
    "duckduckgo.com", "eff.org"
)

Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host "   ⚡ BENCHMARK DE LATENCIA DNS (FORTALEZA LOCAL)        " -ForegroundColor Cyan
Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host ""

$results = @()

foreach ($domain in $testDomains) {
    # 1. Primera consulta (Posible consulta a Upstream Tor o Caché)
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    $r1 = Resolve-DnsName -Name $domain -Server "127.0.0.1" -QuickTimeout -DnsOnly -ErrorAction SilentlyContinue
    $sw.Stop()
    $t1 = $sw.ElapsedMilliseconds

    # 2. Segunda consulta (Garantizado en RAM Caché)
    $sw.Restart()
    $r2 = Resolve-DnsName -Name $domain -Server "127.0.0.1" -QuickTimeout -DnsOnly -ErrorAction SilentlyContinue
    $sw.Stop()
    $t2 = $sw.ElapsedMilliseconds

    $results += [PSCustomObject]@{
        Dominio = $domain
        "Primer Acceso (ms)" = $t1
        "Caché RAM (ms)" = $t2
    }
}

$results | Format-Table -AutoSize

$avgCache = ($results | Measure-Object -Property "Caché RAM (ms)" -Average).Average
Write-Host "🚀 Latencia Media en Caché RAM: $avgCache ms" -ForegroundColor Green
```

---
*v2.2.10 更新的文件检查 [语文](Idiomas-zh) 用于12个门和翻译寄存器文件。*
