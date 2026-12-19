# Wartości odniesienia i badania wydajności ⚡

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** Unitarny apartament z 32 testami bez sieci (`npm test`) i na żywo apartament z 28 kontrolami (`test_fortress.ps1`); `snort-notify.ps1` cytuje każdą próbę Tor 8 s i stosuje backup 60 s. · [Languages](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Często błędnie zakłada się, że przekierowanie DNS przez sieć Tor degraduje doświadczenie przeglądania stron internetowych. W dokumencie przedstawiono rzeczywiste wskaźniki wydajności, zużycie zasobów sprzętowych oraz technologie **Gaple i Asynchroniczne**, które mogą uzyskać odpowiedzi na**0 ms**.

---

## 📊 1. Porównanie latencji restrukturyzacji i uporządkowanej likwidacji

Poniższe pomiary zarejestrowano przy użyciu standardowego połączenia światłowodowego (1 Gbps) w systemie Windows 11:

| Faza restrukturyzacji i uporządkowanej likwidacji | Średnie opóźnienie (RTT) | Poziom prywatności | Wpływ Dostrzegany przez użytkownika |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Szybkie, ale przechwycone i cenzurowane. |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | South 🟡 (DoH) | Szybko, ale twój IP jest zarejestrowany na Cloudflare. |
| **Fortaleza: Fairy cache (pierwszy dostęp przez Tor)**| 160 ms - 290 ms | 🟢**Maksymalna** | Niewielkie opóźnienie ~ 0.2 tylko przy pierwszym zalogowaniu. |
| **Fortaleza:**|**0 ms - 2 ms**| 🟢**Maksymalna**|**Natychmiast.** szybciej niż własne DNS IAPA. |

---

## 🧠 2. The Secret of the 0 ms: Grzyby (`cache_optimistic`)

Na tradycyjnym serwerze DNS:
1. Użytkownik kieruje się do domeny z pokonanym TTL.
2. Serwer DNS wstrzymuje żądanie i wchodzi do sieci, aby zapytać serwer źródłowy.
3. Użytkownik spodziewa się 200 ms do czasu powrotu odpowiedzi.

W **Fortaleza AdGuard Home + Tor**:
```mermaid
sequenceDiagram
    autonumber
    participant Browser as 🌐 Przeglądarka (Brave / Chrome / Firefox)
    participant RAM as ⚡ Cache RAM (AdGuard Home)
    participant Tor as 🧅 Sieć Tor (3 przeskoki)
    participant Upstream as 🌍 Serwer DoH

    Browser->>RAM: Zapytanie 'wikipedia.org' (TTL wygasł)
    RAM-->>Browser: 🚀 Zwraca rekord z pamięci (0 ms)
    Note over Browser: Strona internetowa natychmiast zaczyna się ładować

    rect rgb(30, 45, 60)
    Note over RAM,Upstream: Proces w tle (asynchroniczny)
    RAM->>Tor: Równoległe zapytanie odświeżające
    Tor->>Upstream: Zaszyfrowane zapytanie DoH
    Upstream-->>Tor: Nowy TTL i podpis DNSSEC
    Tor-->>RAM: Aktualizuje rekord w RAM
    end
```

**Wynik:**Użytkownik**nigdy nie doświadcza Tor**opóźnienia w domenach, które zwykle odwiedzasz. Opóźnienie odczuwane codziennie jest**0 miliegonds**.

---

## 💻 3. Zużycie zasobów systemu

Architektura jest zaprojektowana tak, aby miała niezauważalną pracę w tle z dowolnym sprzętem domowym lub roboczym:

| Składnik | Korzystanie z pamięci RAM | Korzystanie z procesora (odpoczynek) | Korzystanie z procesora (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home rdzeń** | 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **Most DoH / Tor (`doh-tor-bridge.js`)** | 15 MB - 22 MB | 0.0% | 0.2% |
| Usługa **Tor Win32** | 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| Sterownik **GoodbyeDPI (WinDivert)** | ~ 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI (`ai_dns_guard.js`)** | 30 MB - 40 MB | 0.1% | 0.5% |
| **Seat Traffic (`decoy_dns.js`)** | ~ 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analyzer (`watchdog.ps1`)** | ~ 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (opcjonalnie)** | 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA**|**~ 185 MB - 275 MB**|**< 0.3%**|**< 3.0%** |

> [!TIP]
> Całkowite zużycie pamięci całego pakietu obronnego w przybliżeniu równa się zużyciu przez **jednej zakładki przeglądarki internetowej**, co sprawia, że Suite doskonale wykonalny nawet z skromnym sprzętem (4 GB lub 8 GB RAM).

---

## 🧪 4. Automatyczny skrypt benchmark

Dokładną wydajność instalacji można zmierzyć stosując następujący skrypt do PowerShell:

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
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
