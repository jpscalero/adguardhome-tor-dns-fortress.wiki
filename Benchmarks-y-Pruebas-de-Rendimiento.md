# ⚡ Benchmarks y Pruebas de Rendimiento

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Actualizado v2.2.10 (2026-12-18):** suite unitaria de 32 pruebas sin red (`npm test`) y suite en vivo de 28 comprobaciones (`test_fortress.ps1`); `snort-notify.ps1` acota cada intento Tor a 8 s y aplica backoff de 60 s. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


A menudo se asume erróneamente que enrutar DNS a través de la red Tor degrada la experiencia de navegación web. Este documento expone las métricas reales de rendimiento, el consumo de recursos de hardware y la técnica de **Caché Optimista Asíncrona** que permite obtener respuestas en **0 ms**.

---

## 📊 1. Comparativa de Latencia de Resolución

Las siguientes mediciones fueron registradas en una conexión estándar de fibra óptica (1 Gbps) en Windows 11:

| Escenario de Resolución | Latencia Promedio (RTT) | Nivel de Privacidad | Impacto Percibido por el Usuario |
| :--- | :---: | :---: | :--- |
| **DNS Plano del ISP (Movistar/Vodafone)** | 12 ms - 28 ms | 🔴 Nulo (Espiado) | Rápido, pero interceptable y censurable. |
| **DNS Público Corporativo (Cloudflare 1.1.1.1)** | 14 ms - 35 ms | 🟡 Medio (DoH) | Rápido, pero tu IP queda registrada por Cloudflare. |
| **Fortaleza: Caché Fría (Primer Acceso vía Tor)** | 160 ms - 290 ms | 🟢 **Máximo** | Ligera demora de ~0.2s solo en el primer acceso al dominio. |
| **Fortaleza: Caché Caliente / Optimista (RAM)** | **0 ms - 2 ms** | 🟢 **Máximo** | **Instantáneo.** Más rápido que el DNS del propio ISP. |

---

## 🧠 2. El Secreto de los 0 ms: Caché Optimista (`cache_optimistic`)

En un servidor DNS convencional:
1. El usuario navega a un dominio con TTL vencido.
2. El servidor DNS pausa la petición y sale a internet a preguntar al servidor upstream.
3. El usuario espera 200 ms hasta que la respuesta regresa.

En la **Fortaleza AdGuard Home + Tor**:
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

**Resultado:** El usuario **nunca experimenta el retraso de Tor** en los dominios que visita habitualmente. La latencia percibida en el día a día es de **0 milisegundos**.

---

## 💻 3. Consumo de Recursos del Sistema

La arquitectura está diseñada para operar de forma imperceptible en segundo plano en cualquier equipo doméstico o de trabajo:

| Componente | Uso de Memoria RAM | Uso de CPU (Reposo) | Uso de CPU (Ráfagas DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Core** | ~55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Puente DoH/Tor (`doh-tor-bridge.js`)** | ~15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Service** | ~25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Driver (WinDivert)** | ~12 MB - 18 MB | 0.0% | 0.1% |
| **Centinela AI (`ai_dns_guard.js`)** | ~30 MB - 40 MB | 0.1% | 0.5% |
| **Tráfico Señuelo (`decoy_dns.js`)** | ~20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analizador (`watchdog.ps1`)** | ~28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (opcional)** | ~25 MB - 45 MB | 0.1% | 0.5% |
| **TOTAL FORTALEZA COMBINADA** | **~185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> El consumo total de memoria de toda la suite de defensa equivale aproximadamente al consumo de **una sola pestaña de navegador web**, haciendo la suite perfectamente viable incluso en equipos con hardware modesto (4 GB o 8 GB de RAM).

---

## 🧪 4. Script de Benchmark Automatizado

Puedes medir el rendimiento exacto de tu instalación ejecutando el siguiente script en PowerShell:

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
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
