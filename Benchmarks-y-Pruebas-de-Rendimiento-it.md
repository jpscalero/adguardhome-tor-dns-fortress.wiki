# ⚡ Benchmarks e test di performance

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Aggiornato v2.2.10 (2026-12-18):** Suite unitaria con 32 test senza rete (`npm test`) e suite live con 28 controlli (`test_fortress.ps1`); `snort-notify.ps1` cita ogni tentativo Tor a 8 s e applica il backoff di 60 s. · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


È spesso dissuaso che il routing DNS attraverso la rete Tor degrada l'esperienza di navigazione web. La carta definisce le metriche di performance effettive, il consumo di risorse hardware e le tecnologie **Gaple e Asynchronous** che possono ottenere risposte a **0 ms**.

---

## 📊 1. Confronto di risoluzione della distanza

Le seguenti misurazioni sono state registrate con una connessione standard in fibra ottica (1 Gbps) su Windows 11:

| Fase di risoluzione | Tempo medio (RTT) | Livello di Privacy | Impatto Percepito dall'utente |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Veloce ma intercettato e censurato. |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | 🟡 meridionale (DoH) | Veloce, ma il tuo IP è registrato con Cloudflare. |
| **Fortaleza: cache delle Fairy (First Access via Tor)** | 160 ms - 290 ms | 🟢 **Massimo** | Un leggero ritardo di ~ 0.2s solo al primo login. |
| **Fortaleza:** | **0 ms - 2 ms** | 🟢 **Massimo** | **Instant.** più veloce del DNS di IAPA. |

---

## 🧠 2. Il segreto degli 0 ms: Mouldfish (`cache_optimistic`)

Su un server DNS convenzionale:
1. L'utente naviga in un dominio con TTL sconfitto.
2. Il server DNS interrompe la richiesta e va online per chiedere al server a monte.
3. L'utente si aspetta 200 ms fino al ritorno della risposta.

A **Fortaleza AdGuard Home + Tor**:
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

Risultato **:** User **non sperimenta mai il ritardo di Tor** nei domini normalmente visitati. La latenza si sentiva ogni giorno è **0 milliegonds**.

---

## 💻 3. Consumo di risorse di sistema

L'architettura è progettata per avere un funzionamento inpercettibile di sfondo con qualsiasi attrezzatura domestica o di lavoro:

| Componenti | Utilizzo della memoria RAM | Utilizzo della CPU (Rest) | Utilizzo della CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Core** | ~ 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Bridge DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Servizio** | ~ 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| Driver **GoodbyeDPI (WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI (`ai_dns_guard.js`)** | ~ 30 MB - 40 MB | 0.1% | 0.5% |
| Traffico di sedili **(`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analyzer (`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (opzionale)** | ~ 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA** | **~ 185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> Il consumo totale di memoria di tutta la suite di difesa equivale approssimativamente al consumo di **una singola scheda del browser web**, rendendo la Suite perfettamente fattibile anche con hardware modesto (4 GB o 8 GB RAM).

---

## 🧪 4. Script di Benchmark automatico

È possibile misurare le prestazioni esatte dell'installazione applicando lo script seguente a PowerShell:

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
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
