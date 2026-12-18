# ⚡ Benchmarks e testes de desempenho

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Actualizado v2.2.10 (2026-12-18):** Suíte unitária com 32 testes sem rede (`npm test`) e suíte ao vivo com 28 verificações (`test_fortress.ps1`); `snort-notify.ps1` cita cada tentativa de Tor em 8 s e aplicando retrocesso de 60 s. · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Muitas vezes é desacreditado que rotear DNS através da rede Tor degrada a experiência de navegação na web. O artigo apresenta as métricas de desempenho reais, o consumo de recursos de hardware e as tecnologias **Gaple e Assíncrona** que podem obter respostas no **0 ms**.

---

## 📊 1. Comparação da Latência da Resolução

As seguintes medidas foram registradas com uma conexão padrão de fibra óptica (1 Gbps) no Windows 11:

| Fase de resolução | Latência Média (RTT) | Nível de Privacidade | Impacto Percebido pelo Usuário |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Rápido, mas interceptado e censurado. |
| **DNS Corporativo Público (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | 🟡 Sul (DoH) | Rápido, mas o teu IP está registado na Cloudflare. |
| **Fortaleza: Cache de fadas (primeiro acesso via Tor)** | 160 ms - 290 ms | 🟢 **Máximo** | Um ligeiro atraso de ~ 0.2s apenas no primeiro login. |
| **Fortaleza:** | **0 ms - 2 ms** | 🟢 **Máximo** | **Instant.** mais rápido que o próprio DNS da IAPA. |

---

## 🧠 2. O segredo dos 0ms: Mouldfish (`cache_optimistic`)

Num servidor DNS convencional:
1. O usuário navega para um domínio com TTL derrotado.
2. O servidor DNS pausa a solicitação e vai on-line para perguntar ao servidor upstream.
3. O usuário espera 200 ms até que a resposta retorne.

Na **Fortaleza AdGuard Home + Tor**:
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

Resultado do **:** Usuário **nunca experimenta o atraso de Tor** nos domínios que você normalmente visita. A latência sentida diariamente é **0 miliegonds**.

---

## 💻 3. Consumo de Recursos do Sistema

A arquitetura é projetada para ter uma operação de fundo imperceptível com qualquer equipamento doméstico ou de trabalho:

| Componente | Usando memória RAM | Usando CPU (Rest) | Usando CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Core** | ~ 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Bridge DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Serviço** | ~ 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Driver (WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel IA (`ai_dns_guard.js`)** | ~ 30 MB - 40 MB | 0.1% | 0.5% |
| **Seat Traffic (`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analisador (`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (opcional)** | ~ 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA** | **~ 185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> O consumo total de memória de toda a suíte de defesa equivale aproximadamente ao consumo de **uma única guia de navegador**, tornando a Suite perfeitamente viável mesmo com hardware modesto (4 GB ou 8 GB de RAM).

---

## 🧪 4. Programa de Benchmark Automático

Você pode medir o desempenho exato de sua instalação aplicando o seguinte script para PowerShell:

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
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
