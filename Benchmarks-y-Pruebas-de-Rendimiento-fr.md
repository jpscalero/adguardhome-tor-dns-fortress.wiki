# ⚡ Points de repère et essais de performance

[Español](Benchmarks-y-Pruebas-de-Rendimiento) · [English](Benchmarks-y-Pruebas-de-Rendimiento-en) · [Français](Benchmarks-y-Pruebas-de-Rendimiento-fr) · [Deutsch](Benchmarks-y-Pruebas-de-Rendimiento-de) · [Português](Benchmarks-y-Pruebas-de-Rendimiento-pt) · [Italiano](Benchmarks-y-Pruebas-de-Rendimiento-it) · [Polski](Benchmarks-y-Pruebas-de-Rendimiento-pl) · [Русский](Benchmarks-y-Pruebas-de-Rendimiento-ru) · [中文](Benchmarks-y-Pruebas-de-Rendimiento-zh) · [العربية](Benchmarks-y-Pruebas-de-Rendimiento-ar) · [Ελληνικά](Benchmarks-y-Pruebas-de-Rendimiento-el) · [Svenska](Benchmarks-y-Pruebas-de-Rendimiento-sv)

> **Mise à jour v2.2.10 (2026-12-18):** Suite unitaire avec 32 tests sans réseau (`npm test`) et suite live avec 28 contrôles (`test_fortress.ps1`); `snort-notify.ps1` cite toutes les tentatives de Tor à 8 s et applique le recul de 60 s. · Langues [Langues](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Il est souvent insupposé que le routage DNS à travers le réseau Tor dégrade l'expérience de navigation web. Le document présente les mesures de performance réelles, la consommation de ressources matérielles et les technologies **Gaple et Asynchrone**qui peuvent obtenir des réponses à**0 ms**.

---

## 📊 1. Comparaison des latences de résolution

Les mesures suivantes ont été enregistrées avec une connexion standard en fibre optique (1 Gbps) sur Windows 11:

| Étape de la résolution | Latence moyenne (RTT) | Niveau de confidentialité | Impact perçu par l'utilisateur |
| :--- | :---: | :---: | :--- |
| **DNS IAPA Plane (Movistar / Vodafone)** | 12 ms - 28 ms | 🔴 Nil (Spiado) | Rapide mais intercepté et censuré. |
| **DNS Entreprise publique (CloudFlare 1.1.1.1)** | 14 ms - 35 ms | 🟡 Sud (DoH) | Rapide, mais votre IP est enregistré avec Cloudflare. |
| **Fortaleza: cache fée (premier accès par Tor)**| 160 ms - 290 ms | 🟢**Maximum** | Un léger retard de ~ 0.2s seulement à la première connexion. |
| **Fortaleza:**|**0 ms - 2 ms**| 🟢**Maximum**|**instantanée.** plus vite que le DNS de l'IAPA. |

---

## 🧠 2. Le Secret des 0 ms: Poisson moulu (`cache_optimistic`)

Sur un serveur DNS conventionnel:
1. L'utilisateur navigue vers un domaine avec TTL vaincu.
2. Le serveur DNS met en pause la requête et va en ligne pour demander au serveur en amont.
3. L'utilisateur attend 200 ms jusqu'à ce que la réponse revienne.

À **Fortaleza AdGuard Home + Tor**:
```mermaid
sequenceDiagram
    autonumber
    participant Browser as 🌐 Navigateur (Brave / Chrome / Firefox)
    participant RAM as ⚡ Cache RAM (AdGuard Home)
    participant Tor as 🧅 Réseau Tor (3 sauts)
    participant Upstream as 🌍 Serveur DoH

    Browser->>RAM: Requête 'wikipedia.org' (TTL expiré)
    RAM-->>Browser: 🚀 Retourne l'enregistrement en mémoire (0 ms)
    Note over Browser: La page web commence à charger immédiatement

    rect rgb(30, 45, 60)
    Note over RAM,Upstream: Processus en arrière-plan (asynchrone)
    RAM->>Tor: Requête de rafraîchissement parallèle
    Tor->>Upstream: Requête DoH chiffrée
    Upstream-->>Tor: Nouveau TTL et signature DNSSEC
    Tor-->>RAM: Met à jour l'enregistrement RAM
    end
```

**Résultat:**Utilisateur**ne connaît jamais le retard de Tor**dans les domaines que vous visitez normalement. Le feutre de latence quotidien est**0 milliegonds**.

---

## 💻 3. Consommation de ressources du système

L'architecture est conçue pour avoir une opération de fond inperceptible avec tout équipement domestique ou de travail:

| Composante | Utilisation de la mémoire RAM | Utilisation du CPU (Rest) | Utilisation du processeur (DNS) |
| :--- | :---: | :---: | :---: |
| **AdGuard Home cœur** | ~ 55 Mo - 75 Mo | 0.0% | 0.4% - 1.2% |
| Pont **DoH / Tor (`doh-tor-bridge.js`)** | ~ 15 Mo - 22 Mo | 0.0% | 0.2% |
| **Tor Win32 Service** | ~ 25 Mo - 35 Mo | 0.0% | 0.2% - 0.8% |
| **GoodbyeDPI Pilote (WinDivert)** | ~ 12 Mo - 18 Mo | 0.0% | 0.1% |
| **Sentinelle AI (`ai_dns_guard.js`)** | ~ 30 Mo - 40 Mo | 0.1% | 0.5% |
| **Circulation des sièges (`decoy_dns.js`)** | ~ 20 Mo - 28 Mo | 0.0% | 0.1% |
| **chien de garde + analyseur (`watchdog.ps1`)** | ~ 28 Mo - 35 Mo | 0.0% | 0.2% |
| Snort **2.9.x IDS + Watcher (facultatif)** | ~ 25 Mo - 45 Mo | 0.1% | 0.5% |
| **TOO FORTALEZA COMBINADA**|**~ 185 MB - 275 MB**|**< 0.3%**|**< 3.0%** |

> [!TIP]
> La consommation totale de mémoire de l'ensemble de la suite de défense équivaut approximativement à la consommation de **un seul onglet de navigateur web**, rendant la Suite parfaitement réalisable même avec un matériel modeste (4 Go ou 8 Go RAM).

---

## 🧪 4. Scénario de référence automatique

Vous pouvez mesurer la performance exacte de votre installation en appliquant le script suivant à PowerShell:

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
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
