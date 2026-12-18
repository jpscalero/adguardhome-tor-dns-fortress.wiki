# ⚡ Benchmarks and Performance Tests

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Updated v2.2.10 (2026-12-18):** Unitary suite with 32 tests without network (`npm test`) and live suite with 28 checks (`test_fortress.ps1`); `snort-notify.ps1` cites every Tor attempt at 8 s and applying backoff of 60 s. · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


It's often misassumed that routing DNS through the Tor network degrades web browsing experience. The paper sets out the actual performance metrics, the consumption of hardware resources and the **Gaple and Asynchronous** technologies that can get responses at **0 ms**.

---

## 📊 1. Resolution Latency Comparison

The following measurements were recorded with a standard fiber optics (1 Gbps) connection on Windows 11:

| Resolution stage | Average Latency (RTT) | Level of Privacy | Impact Perceived by User |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Fast but intercepted and censored. |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | South 🟡 (DoH) | Fast, but your IP's registered with Cloudflare. |
| **Fortaleza: Fairy cache (First Access via Tor)** | 160 ms - 290 ms | 🟢 **Maximum** | A slight delay of ~ 0.2s only at first login. |
| **Fortaleza:** | **0 ms - 2 ms** | 🟢 **Maximum** | **Instant.** faster than IAPA's own DNS. |

---

## 🧠 2. The Secret of the 0 ms: Mouldfish (`cache_optimistic`)

On a conventional DNS server:
1. The user navigate to a domain with defeated TTL.
2. The DNS server pauses the request and goes online to ask the upstream server.
3. The user expects 200 ms till the answer returns.

At **Fortaleza AdGuard Home + Tor**:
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

**Result:** User **never experiences Tor**'s delay in the domains you normally visit. The latency felt daily is **0 milliegonds**.

---

## 💻 3. System Resource Consumption

The architecture is designed to have an inperceptible background operation with any domestic or work equipment:

| Component | Using RAM memory | Using CPU (Rest) | Using CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Core** | ~ 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Bridge DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Service** | ~ 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Driver (WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI (`ai_dns_guard.js`)** | ~ 30 MB - 40 MB | 0.1% | 0.5% |
| **Seat Traffic (`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analyzer (`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (optional)** | ~ 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA** | **~ 185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> The total memory consumption of the whole defence suite approximately equals the consumption of **a single** web browser tab, making the Suite perfectly feasible even with modest hardware (4 GB or 8 GB RAM).

---

## 🧪 4. Automatic Benchmark Script

You can measure the exact performance of your installation by applying the following script to PowerShell:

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
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
