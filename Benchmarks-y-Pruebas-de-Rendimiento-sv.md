# ⚡ Benchmarks och prestandatester

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **uppdaterad v2.2.10 (2026-12-18):** Unitary svit med 32 tester utan nätverk (`npm test`) och live svit med 28 kontroller (`test_fortress.ps1`); `snort-notify.ps1` citerar varje Tor-försök på 8 s och tillämpar backoff på 60 s. [språk](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Det är ofta felaktigt att routing DNS genom Tor-nätverket försämrar webbläsningsupplevelsen. Papperet anger de faktiska prestandamätningarna, konsumtionen av hårdvaruresurser och **Gaple och Asynkron**-tekniken som kan få svar på **0 ms**.

---

## 📊 1. Resolution Latency Comparison

Följande mätningar registrerades med en standard fiberoptik (1 Gbps) anslutning på Windows 11:

| Resolution stage | Genomsnittlig latens (RTT) | Nivå av integritet | Påverkan uppfattas av användaren |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Snabb men avlyssnad och censurerad. |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | South 🟡 (DoH) | Snabbt, men din IP är registrerad hos Cloudflare. |
| **Fortaleza: Fairy cache (First Access via Tor)** | 160 ms - 290 ms | 🟢 **Maximal** | En liten fördröjning av ~ 0,2s endast vid första inloggningen. |
| **Fortaleza:** | **0 ms - 2 ms** | 🟢 **Maximal** | **direkt.** snabbare än IAPA:s egna DNS. |

---

## 🧠 2. Hemligheten för 0 ms: Mouldfish (`cache_optimistic`)

På en konventionell DNS-server:
1. Användaren navigerar till en domän med besegrade TTL.
2. DNS-servern pausar begäran och går online för att fråga uppströmsservern.
3. Användaren förväntar sig 200 ms tills svaret returneras.

På **Fortaleza AdGuard Home + Tor**:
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

**Resultat:** Användare **upplever aldrig Tor**s fördröjning i de domäner du normalt besöker. Latency kändes dagligen är **0 milliegonds**.

---

## 💻 3. Systemresursförbrukning

Arkitekturen är utformad för att ha en oupptäckbar bakgrundsdrift med någon inhemsk eller arbetsutrustning:

| Komponent | Använda RAM minne | Använda CPU (Rest) | Använda CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Core** | 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Bridge DoH / Tor (`doh-tor-bridge.js`)** | 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Service** | 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Driver (WinDivert)** | 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI (`ai_dns_guard.js`)** | 30 MB - 40 MB | 0.1% | 0.5% |
| **Seat Traffic (`decoy_dns.js`)** | 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analyzer (`watchdog.ps1`)** | 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (tillval)** | 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA** | **~ 185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> Den totala minnesförbrukningen för hela försvarspaketet motsvarar ungefär konsumtionen av **en enda**-webbläsarflik, vilket gör Suite helt genomförbart även med blygsam hårdvara (4 GB eller 8 GB RAM).

---

## 🧪 4. Automatisk Benchmark Script

Du kan mäta exakt prestanda för din installation genom att tillämpa följande skript till PowerShell:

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
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
