# ⚡ бенчмарки и тесты производительности

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Updated v2.2.10 (2026-12-18): Унитарный пакет** с 32 тестами без сети (`npm test`) и живой пакет с 28 проверками (`test_fortress.ps1`); `snort-notify.ps1` ссылается на каждую попытку Tor в 8 с и применение обратной связи 60 с. • [Языки](Idiomas-ru) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Часто ошибочно полагают, что маршрутизация DNS через сеть Tor ухудшает просмотр веб-страниц. В статье излагаются фактические показатели производительности, потребление аппаратных ресурсов и технологии **Gaple и Asynchronous**, которые могут получать ответы на **0 мс**.

---

## 📊 1. Сравнение задержки разрешения

Следующие измерения были записаны со стандартным соединением волоконной оптики (1 Гбит/с) на Windows 11:

| Этап урегулирования | Средняя задержка (RTT) | Уровень конфиденциальности | Влияние, воспринимаемое пользователем |
| :--- | :---: | :---: | :--- |
| **Самолет DNS IAPA (Movistar / Vodafone)** | 12 мс - 28 мс | 🔴 Nil (Спиадо) | Быстро, но перехвачено и подвергнуто цензуре. |
| **DNS Public Corporate (CloudFlare 1.1.1.1)** | 14 мс - 35 мс | Южный 🟡 (DoH) | Быстро, но ваш IP зарегистрирован в Cloudflare. |
| **Fortaleza: Fairy cache (первый доступ через Tor)** | 160 мс - 290 мс | 🟢 **Максимум** | Небольшая задержка ~ 0,2s только при первом входе. |
| **Форталеза:** | **0 мс - 2 мс** | 🟢 **Максимум** | **Instant.** быстрее, чем собственный DNS IAPA. |

---

## 🧠 2. Секрет 0 мс: Рыба плесень (`cache_optimistic`)

На обычном DNS-сервере:
1. Пользователь переходит на домен с побежденным TTL.
2. DNS-сервер приостанавливает запрос и выходит в интернет, чтобы спросить вышестоящий сервер.
3. Пользователь ожидает 200 мс, пока ответ не вернется.

В **Fortaleza AdGuard Home + Tor**:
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

**Результат:** Пользователь **Никогда не используйте Tor**Задержка в доменах, которые вы обычно посещаете. **0 миллигонд**.

---

## 💻 3. Потребление системных ресурсов

Архитектура спроектирована так, чтобы иметь незаметную фоновую работу с любым бытовым или рабочим оборудованием:

| компонент | Использование RAM памяти | Использование CPU (Rest) | Использование CPU (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home Ядро** | 55 МБ - 75 МБ | 0.0% | 0.4% - 1.2% |
| **Мост DoH / Тор.`doh-tor-bridge.js`)** | ~ 15 Мб - 22 Мб | 0.0% | 0.2% |
| **Tor Win32 Сервис** | ~ 25 МБ - 35 МБ | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Водитель ()WinDivert)** | ~ 12 Мб - 18 Мб | 0.0% | 0.1% |
| **Sentinel AI`ai_dns_guard.js`)** | ~ 30 Мб - 40 Мб | 0.1% | 0.5% |
| **Движение сидений`decoy_dns.js`)** | ~ 20 Мб - 28 Мб | 0.0% | 0.1% |
| **Сторожевой пёс + анализатор`watchdog.ps1`)** | ~ 28 МБ - 35 МБ | 0.0% | 0.2% |
| **Snort 2.9.x IDS + Watcher (необязательно)** | ~ 25 МБ - 45 МБ | 0.1% | 0.5% |
| **Слишком FORTALEZA COMBINADA** | **~ 185 МБ - 275 МБ** | **< 0.3%** | **< 3.0%** |

> [!TIP]
> Общее потребление памяти всего защитного пакета примерно равно потреблению **одной вкладки веб-браузера**, что делает Suite вполне осуществимым даже при скромном оборудовании (4 ГБ или 8 ГБ оперативной памяти).

---

## 🧪 4. Автоматический сценарий Benchmark

Вы можете измерить точную производительность вашей установки, применив следующий скрипт к PowerShell:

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
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
