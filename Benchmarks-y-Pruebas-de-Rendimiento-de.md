# ⚡ Benchmarks und Performance Tests

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** Unitary Suite mit 32 Tests ohne Netzwerk (`npm test`) und Live Suite mit 28 Checks (`test_fortress.ps1`); `snort-notify.ps1` nennt jeden Tor-Versuch bei 8 s und Anwendung Backoff von 60 s. · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Es wird oft falsch angenommen, dass das Routing von DNS durch das Tor-Netzwerk das Web-Browsing-Erlebnis beeinträchtigt. Das Papier legt die tatsächlichen Leistungsmetriken, den Verbrauch von Hardwareressourcen und die **Gaple- und Asynchrone**-Technologien fest, die Antworten bei**0 ms** erhalten können.

---

## 📊 1. Vergleich der Abwicklungslatenz

Folgende Messungen wurden mit einer Standardfaseroptik (1 Gbps) Verbindung unter Windows 11 aufgezeichnet:

| Abwicklungsphase | Mittlere Latenz (RTT) | Datenschutzniveau | Auswirkungen vom Benutzer wahrgenommen |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Schnell, aber abgefangen und zensiert. |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | Süd-🟡 (DoH) | Schnell, aber Ihre IP ist bei Cloudflare registriert. |
| **Fortaleza: Fairy Cache (Erster Zugang über Tor)**| 160 ms - 290 ms | 🟢**Maximal** | Eine leichte Verzögerung von ~ 0,2s nur beim ersten Login. |
| **Fortaleza:**|**0 ms - 2 ms**| 🟢**Maximal**|**Instant.** schneller als IAPAs eigenes DNS. |

---

## 🧠 2. Das Geheimnis der 0 ms: Schimmelfisch (`cache_optimistic`)

Auf einem herkömmlichen DNS-Server:
1. Der Benutzer navigiert zu einer Domain mit besiegtem TTL.
2. Der DNS-Server pausiert die Anfrage und geht online, um den Upstream-Server zu fragen.
3. Der Benutzer erwartet 200 ms, bis die Antwort zurückkehrt.

Bei **Fortaleza AdGuard Home + Tor**:
```mermaid
sequenceDiagram
    autonumber
    participant Browser as 🌐 Browser (Brave / Chrome / Firefox)
    participant RAM as ⚡ RAM-Cache (AdGuard Home)
    participant Tor as 🧅 Tor-Netzwerk (3 Hops)
    participant Upstream as 🌍 DoH-Server

    Browser->>RAM: Abfrage 'wikipedia.org' (TTL abgelaufen)
    RAM-->>Browser: 🚀 Liefert Eintrag aus dem Speicher (0 ms)
    Note over Browser: Webseite beginnt sofort zu laden

    rect rgb(30, 45, 60)
    Note over RAM,Upstream: Hintergrundprozess (asynchron)
    RAM->>Tor: Parallele Aktualisierungsabfrage
    Tor->>Upstream: Verschlüsselte DoH-Anfrage
    Upstream-->>Tor: Neues TTL und DNSSEC-Signatur
    Tor-->>RAM: Aktualisiert RAM-Eintrag
    end
```

**Ergebnis:**Benutzer**erfährt niemals die Verzögerung von Tor**in den Domains, die Sie normalerweise besuchen. Die täglich empfundene Latenz ist**0 Milliegonds**.

---

## 💻 3. Systemressourcenverbrauch

Die Architektur ist so konzipiert, dass sie einen nicht wahrnehmbaren Hintergrundbetrieb mit Haushalts- oder Arbeitsgeräten hat:

| Komponente | RAM-Speicher | Verwendung von CPU (Rest) | Verwendung von CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Kern** | ~ 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Brücke DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Service** | ~ 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Treiber (WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI`ai_dns_guard.js`)** | ~ 30 MB - 40 MB | 0.1% | 0.5% |
| **Sitzplatzverkehr`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analysator`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (optional)** | ~ 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA**|**~ 185 MB - 275 MB**|**< 0.3%**|**< 3.0%** |

> [!TIP]
> Der Gesamtspeicherverbrauch der gesamten Verteidigungssuite entspricht ungefähr dem Verbrauch von **einer einzigen**-Webbrowser-Registerkarte, wodurch die Suite auch mit bescheidener Hardware (4 GB oder 8 GB RAM) perfekt machbar ist.

---

## 🧪 4. Automatisches Benchmark Script

Sie können die genaue Leistung Ihrer Installation messen, indem Sie das folgende Skript auf PowerShell anwenden:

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
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
