# ⚡ المعايير واختبارات الأداء

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Updated v2.2.10 (2026-12-18):** جناح وحدة بـ 32 اختبارا بدون شبكة `npm test` جناح حي بـ 28 شيك `test_fortress.ps1`); `snort-notify.ps1` يستشهد بكل محاولة من طراز Tor في 8 s ويطبق التخلف من 60 s. · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


غالباً ما يكون مُذهلًا أنّ توجيه الـ "دي إن إس" عبر شبكة "تور" يُحطّم من الخبرة على الإنترنت **Gaple and Asynchronous** التكنولوجيات التي يمكن أن تحصل على ردود **0 ms**.

---

## 📊 1. القرار

وقد سُجلت القياسات التالية بصلة قياسية من الألياف الضوئية (1 Gbps) على النوافذ 11:

| مرحلة القرار | متوسط درجة الحرارة | مستوى الخصوصية | الأثر الذي يتصوره المستخدم |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 نيل (Spiado) | سريع لكن معترض ومراقب |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | الجنوب 🟡 (DoH) | بسرعة، لكن شركتك سجلت مع (كلاودفلور) |
| **فورتاليزا: مقهى الجنيات (موقع الوصول الأول عبر تور)** | 160 ms - 290 ms | 🟢 **Maximum** | تأخير طفيف قدره 0.2 في أول لوح |
| **Fortaleza:** | **0 ms - 2 ms** | 🟢 **Maximum** | **مذهل** أسرع من الـ دي إن أي أي أي أي إس أي. |

---

## 🧠 2. سر الـ 0 ms: Mouldfish (`cache_optimistic`)

على خادم تقليدي لـ دي إن إس:
1. المستعمل ينتقل إلى مجال مع هزيمة TTL.
2. خادم الـ دي إن يوقف الطلب ويذهب إلى الإنترنت ليطلب من الخادم
3. المستعمل يتوقع 200 متر حتى يعود الجواب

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

**النتيجة:** مستخدم **أبداً لا يُخبرُ Tor**التأخير في المجالات التي تزورها عادة الشعور بالمرض يومياً **0 ملليجوند**.

---

## 💻 3. الاستهلاك من موارد المنظومة

وقد صمم هذا الهيكل بحيث تكون له عملية خلفية لا يمكن تصورها مع أي معدات محلية أو معدات عمل:

| العنصر | استخدام ذاكرة RAM | استخدام وحدة منع الحمل (الغرب) | استخدام وحدة منع الحمل |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Core** | 55 MB - 75 MB | 0.0% | 0.4% - 1.2% |
| **bridge DoH / Tor (`doh-tor-bridge.js`)** | 15 MB - 22 MB | 0.0% | 0.2% |
| **Tor Win32 Service** | 25 MB - 35 MB | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Driver (WinDivert)** | 12 MB - 18 MB | 0.0% | 0.1% |
| **Sentinel AI (`ai_dns_guard.js`)** | 30 MB - 40 MB | 0.1% | 0.5% |
| **Seat Traffic (`decoy_dns.js`)** | 20 MB - 28 MB | 0.0% | 0.1% |
| **Watchdog + Analyzer (`watchdog.ps1`)** | 28 MB - 35 MB | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (optional)** | 25 MB - 45 MB | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINAD** | **: 185 MB - 275 MB** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> الاستهلاك الكلي للذاكرة لجهة الدفاع بأكملها يساوي تقريبا استهلاك **(أ)** على شبكة الإنترنت، مما يجعل الموقع مجدياً تماماً حتى مع معدات متواضعة (4 GB أو 8 GB RAM).

---

## 🧪 4. المعيار الآلي

يمكنك قياس الأداء الدقيق لتركيبك بتطبيق النص التالي PowerShell:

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
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
