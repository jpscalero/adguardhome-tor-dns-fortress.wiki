# 🛡️ Master Manual av DNS Fortress: AdGuard Home + Tor + Anti-DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **uppdaterad v2.2.10 (2026-12-18):** verifierad installatör SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` misslyckades via Tor, tolererade Failsecure med riktig UDP-sond, 55 Snort + `GESTOR_SNORT.cmd` regler, CLI-fria hemligheter och 12 språk. [Språk](Idiomas-sv) · [Installationsguide](Guia-de-Instalacion-sv)


> **Technical Reference and Operation Guide**
> **Project:** `adguardhome-tor-dns-fortress`
> **Författare:** [Jpscalero](https://github.com/jpscalero)
> **Referensmiljö:** Windows 11 / 10 Pro / Enterprise (x64)
> **License:** MIT

---

## 📑 Tabell över innehåll
1. [General Vision och filosofi av design](#1-allmän-vision-och-filosofi-av-design)
2. [Threat och Vector Model Mitigation](#2-mitigated-threat-och-vector-model)
3. [Metodologi och Multilayer Architecture Diagram](#3-metodologi-och-diagram-av-multicapa-architecture)
4. [Djup analys av](#4-djup-analys-av-komponenter) komponenter
   * 4.1. AdGuard Home Kärnmotor
   * 4.2. Finger Tor (SOCKS5 + DNS.ion)
   * 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
   * 4.4. Rye (`ai_dns_guard.js`)
   * 4.5. Bullergenerator (`decoy_dns.js`)
   * 4.6. Self-Reparation Watchdog (`watchdog.ps1`)
   * 4.7. IRS skulder och säkerhetsvarningar (`Snort 2.9.x Win64 + Npcap`)
5. [Lösningen på port 53 kapning på Windows 11 (`ipnathlp.dll`)](#5-pensionering-av-port-53-vid-windows-11-ipnathlpdll)
6. [Deployment and Installation Guide steg för steg](#6-utplacering-och-installationsguide-steg-för-steg)
7. [Kund och Navigation Setup (Brave, Chrome, Firefox)](#7-kund--och-navigationsinställning-brave-chrome-firefox)
8. [Performance och Caché Optimist](#8-prestanda-och-caché-optimist-optimering)
9. [Vivo Verification och Diagnosis Suite](#9-vire-verification-och-diagnosis-suite)
10. [Underhåll, säkerhetskopior och återställning](#10-underhåll-säkerhet-och-återhämtning-kopior)
11. [Problem Resolution Matrix (Troublehooting)](#11-problemlösning-matrix-troublehooting)

---

## 1. Allmän vision och filosofi av design

Systemet **AdGuard Home Tor DNS Privacy Fortress** är en lokal perimetral försvarsstation utformad för att omvandla alla Windows-arbetsstationer till en nod med **immunitet från massövervakning**, **noll telemetri läckt**, **Fyllning av total censur av IAPA** och **proaktivt skydd mot hot genom artificiell intelligens**.

Till skillnad från traditionella DNS-inställningar där förfrågningar är blint delegerade till offentliga beslutsfattare från stora företag (Cloudflare, Google) eller till teleoperatören själv (IAPA):
* **noll förtroende för operatören:** IAPA tittar bara på TCP / UDP-trafiken oskiljbar och krypterad till Tor-nätverket. Kan inte läsa vilka domännamnskonsultationer, vilken tid och hur ofta.
* **Zero Fitted av Upstream Resolver:** Final DNS-servrar (Quad9, Cloudfrare eller återkommande upplösning med hjälp av Unbound) får förfrågningar som kommer från fjärr- eller krets-isolerade Tor-utgångsnoder. Ingen vet din riktiga IP-adress.
* **Zero Fugas av Methates (ECS):** *EDNS Customer Subnet* (ECS) header är helt stympad. Ditt undernät har aldrig inkluderats i samrådet.
* **Extreme Resiliency på 0 ms:** Tack vare en optimistisk cache i RAM-minne (32 MB / > 100 000 loggar), navigerar användarna i omedelbar hastighet (0 ms) vid upprepade konsultationer medan fästningen uppdaterar loggarna i bakgrunden.

---

## 2. Mitigated Threat och Vector Model

| Hot Vector | Traditionell Attack Mechanism | Mitigation implementerad i fortet |
| :--- | :--- | :--- |
| **IAPA Spieling /** Data Retention | Passiv registrering av DNS UDP-konsultationer platt text (port 53) och navigationsmetadata. | **Tunnel Tor SOCKS5**: DoH-konsultationerna reser genom 3 Joniserade språng. För IAPA finns inte lokal DNS-trafik. |
| **Deep Package Inspection (DPI)** | Statlig eller ISP-analys av SNI (*Server Name Indication*) och RST kapning. | **GoodbyeDPI + WinDivert**: TCP fragmentering på kärnnivå, tippning av SYN / ACK paket och värd header förfalskning. |
| **Fitted av** Traffic Correlation | Statistiska modeller av timing som associerar nätverksaktivitet med en personlig identitet. | **Decoy DNS Whitewashing**: Asymptomatisk kontinuerlig DNS-brusgenerering till akademiska källor med *jitter* randomiserad från 20 till 55 sekunder. |
| **Malware DGA och dåliga DNS Tunes** | Trojaner som genererar hög order slumpmässiga domäner för att hoppa svartlistor. | **Sentinel AI (Shannons Entropy)**: Heuristisk upptäckt av DGA-domäner med $ H (X) > $ 3,8 och omedelbar förebyggande förvisning med `NXDOMAIN`. |
| **Balizas C2 (Command & Control)** | malware implantat som avger *beacons vanliga* vid regelbundna tidsintervaller. | **Sentinel AI (Temporary Variance Analysis)**: Standardavvikelse beräkning ($\ sigma < 400\ text {ms} $) vid samrådsintervaller. |
| **Port 53 kapning av Windows 11** | `SharedAccess`-tjänsten (ICS / Hyper-V) blockerar port 53 för AdGuard Home. | **Injektion i `IcsDnsEnabled = 0`** Record: DNS proxy deaktivering vid `ipnathlp.dll` och explicit uttagsuppdrag. |
| **Faking och Faking** | Bedrägerliga DNS-svar (DNS Spoofing / man-in-the-Middle). | **DNSSEC Stängt + Parallel DoH**: Kryptografisk validering av RRSIG och multijurisdiktionell konkurrenskraft |

---

## 3. Metodologi och diagram av Multicapa Architecture

```mermaid
flowchart TD
    subgraph Host ["💻 Host Local (Windows 11)"]
        Browser["🌐 Navegador (Brave / Chrome / Firefox)"]
        Decoy["🎲 Decoy DNS Noise (decoy_dns.js)"]
        Apps["📦 Aplicaciones del Sistema Operativo"]
        
        Browser -->|Petición UDP/TCP 0ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Tráfico Señuelo Jitter 20-55s| AGH
        Apps -->|Petición UDP/TCP 0ms| AGH

        subgraph LocalDefense ["🧠 Módulos de Defensa Local"]
            Centinela["🤖 Centinela AI (ai_dns_guard.js)<br/>• Entropía de Shannon DGA<br/>• Detección de Balizas C2<br/>• Inyección de Reglas NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Escaneos Nmap, SSH, RDP<br/>• Fugas DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Self-Healing Watchdog (watchdog.ps1)<br/>• Monitor de Servicios (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitraje Puerto 53"]
            Cache["⚡ RAM Optimistic Cache<br/>• 32 MB de RAM (~100k registros)<br/>• TTL Optimista 1m - 24h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Supervisa y Auto-Repara| AGH
        Watchdog -.->|Supervisa y Auto-Repara| TorProxy
        Watchdog -.->|Supervisa y Auto-Repara| GDPI
        Watchdog -.->|Supervisa y Auto-Repara| Snort
        Snort -->|Alertas DPAPI vía SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Capa Anti-Inspección (Kernel Space)"]
        GDPI["⚡ GoodbyeDPI (WinDivert.sys)<br/>• Segmentación TCP de paquetes SNI<br/>• Inyección de cabeceras HTTP desfasadas<br/>• Evasión de Bloqueos Regionales"]
    end

    subgraph AnonymityLayer ["🧅 Capa de Anonimización (Tor Network)"]
        TorProxy["🧅 Tor SOCKS5 Gateway (127.0.0.1:9050)"]
        OnionDNS["🧅 Tor Native DNS Resolver (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Red Externa (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primario + Cloudflare respaldo vía Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare fallback)<br/>• EDNS0 Padding + DNSSEC validado"]
        OnionNet["🧅 Servicios Ocultos (.onion Hidden Services)"]
    end

    AGH -->|Puente local 5336| TorProxy
    AGH -->|Consultas específicas .onion| OnionDNS
    TorProxy --> GDPI
    GDPI -->|Circuito Criptográfico 3 Saltos| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Djup analys av komponenter

### 4.1. AdGuard Home Kärnmotor
AdGuard Home fungerar som den samordnande arkitekturhjärnan:
* **Default Profile (`tor`) + Växlande profiler:** AdGuard Home löser mot lokal `127.0.0.1:5336`-bro (`doh-tor-bridge.js`, HTTP / 2 ovanför Tor SOCKS5 till Primär Quad9 och CloudFlare backup med *EDNS0 pounding* RFC 8467 och DNSSEC validering). Valfritt, `scripts/apply-dns-profile.ps1 -Profile privacy` ändrar sin egen rekursor **Unbound** (`127.0.0.1:5335`).
* **Methodates Milling EDNS:** med `edns_client_subnet.enabled = false`, användarens geografiska information reser aldrig till uppströms.
* **Active AAA (`aaaa_disabled: true`) blockad:** I system där IPv6-anslutning körs inkonsekvent av IAPA eller VPN, inaktivera AAA-svar neutraliserar DNS-läckor på IPv6 (*IPv6 Leak*).
* **högrisk TLDS blockering:** De nekas automatiskt av `$deny`-domäner som är färdiga på `.zip` och `.mov` för att förhindra *autograf phishing* och utföra skadliga filer.

### 4.2. DoH brygga över Tor (SOCKS5 + DNS.ion)
* **Varför inte? `http_proxy` direkt för DNS:** I AdGuard Home `http_proxy: socks5://127.0.0.1:9050` täcker endast HTTP-hanteringskunden (nedladdning av listor / uppdateringar); `dnsproxy` kan inte stå `socks5://` som uppströms DNS. Det är därför alla standardfrågor reser med **`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** med rotation `IsolateSOCKSAuth`.
* **Native Domain Resolution `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Alla `.onion` dolda tjänsteupplösningsförsök riktas direkt och uteslutande till Tors interna lösning på `5350`-porten, vilket möjliggör transparent åtkomst till jonnnätstjänster från stödda applikationer.

### 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
GoodbyeDPI körs på kärnnivå med hjälp av `WinDivert.sys`-kontrollen. Det syftar till att avlyssna och ändra utgående trafik innan de rör det fysiska nätverkskortet:
1. **SSI-paketsegmentering:** Dela det första TLS Clientello-paketet i två delar på den exakta gränsen där rubriken Server Name Indication börjar. Den djupgående övervakningen av brandväggar (DPI) hoppas kunna se domännamnet i ett enda sammanhängande paket. När de blir fragmenterade misslyckas passiva analytiker att bygga om flödet och låta anslutningen passera utan att blockera dem.
2. **Injection of Host False Head på platt HTTP:** lägger till en rubrik med ytterligare utrymme som betecknar blockeringslistorna för internetleverantörer.

### 4.4. Rye (`ai_dns_guard.js`)
En oberoende underrättelse- och svarsagent skriven på Node.js som övervakar registreringen av händelser i realtid:
* **Detection of DGA (Domain Generation Algorithms) med Shannons Entropy:**
Beräknar informationssäkerhetsnivån för domännamn:
$H (X) = -\ sum   {i = 1} ^ {n} P (x   i)\ log  2 P (x   i) $
Där $ P (x   i) $ är karaktärsfrekvensen på $x   i $on domänetiketten. Om entropi överstiger det kritiska tröskelvärdet ($H (X) > $ 3,8) och längd är mer än 12 tecken (typiskt för Ransomware-familjer som Locky, CryptoLocker eller Necurs), injicerar Sentinel omedelbart en dynamisk blockeringsregel:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **upptäckt av periodiska ljus C2:**
Spåra de senaste 10 tidsstämplarna för varje domän. Om en domän har ett genomsnittligt intervall på $\ bar {t} <30\ text {s} $ och en standardavvikelse på $\ sigma < 400\ text {ms} $, klassificerar den mönstret som en automatiserad beacon-kommunikation och skär anslutningen med 0 ms.

### 4.5. Bullergenerator (`decoy_dns.js`)
* Den avger syntetisk och randomiserad DNS-trafik till mer än 40 högpresterande domäner (internationella universitet: MIT, Stanford, Oxford, Cambridge Science repositories: CERN, ArXiv, Wikipedia, Gutenberg och Internetstandarder: IETF, W3C, IANA, EFF).
* Den använder en algoritm av **Jitter Dynamic Gaussian** som sträcker sig från 20 000 ms till 55 000 ms, förstör någon möjlighet att en utomstående observatör kommer att bygga en användaraktivitetsdiagram eller härleda när användaren är aktiv eller frånvarande från sin dator.

### 4.6. Self-Reparation Watchdog (`watchdog.ps1`)
En kontinuerlig loopövervakningsprocess som körs under `NT AUTHORITY\SYSTEM`-kontot:
1. Kontrollera var 15: e sekund mottagligheten av Tors SOCKS5-port (`127.0.0.1:9050`). Om 2 på varandra följande domar finns, starta om `tor` tjänst med våld.
2. Han driver en levande provkonsultation med AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Om du inte får något svar, återställ `AdGuardHome`.
3. Aktiv övervakning av `53 UDP`-port. Om du märker att `svchost.exe` eller annan systemprocess har försökt ta port 53, neutraliserar infranprocessen och återupplivar uttaget för AdGuard Home.
4. Den håller `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` och, om Snort installeras, övervakar NSSM `SnortIDS` service, `C:\Snort\log\alert.ids` tillväxt / existens och `Snort_Notify_Watcher` klocka.

### 4.7. IRS skulder och säkerhetsvarningar (`Snort 2.9.x Win64 + Npcap`)
* **Native partnerskap:** `scripts/setup-snort.ps1` distribuerar **Snort 2.9.x Win64** i passivt läge om LAN-fysisk adapter av **Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), som existerar utan konflikt med `WinDivert64.sys` (`GoodbyeDPI`) och med en automatisk avvikelse från Winpchap x86 till `legacy-x86-winpcap-bak\`.
*  **55 lokala regler (`config/local.rules`):** De upptäcker tillgång till övervakade domäner, CRI-pings på LAN, Nmap-skanningar (SYN / FIN / XMAS / NULL / Payload), SSH-försök (`:22` och RDP (`:3389` DNS läckage (DNS) `:53`) / DoT (`:853`), trafik `mDNS` / `LLMNR` / `NBT-NS` och attacker `WPAD`.
* **Notifications `ntfy` DPAPI via Tor (`scripts/snort-notify.ps1`) och Rotation (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` under minsta privilegier (`S-1-5-19`), siffra URL / ämne med DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), sanerar interna ips och roterar komprimerad inloggning på `C:\Snort\log\archive\`. En komplett guide till [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-sv).

---

## 5. Pensionering av Port 53 vid Windows 11 (`ipnathlp.dll`)

### Kriminalteknisk diagnos
På Windows 11 och Windows 10, samtidigt som komponenter som **Hyper-V**, **WSL2** och **Mobile Wireless Coverage Zone (Hotspot)**, genererar operativsystemet virtuella nätverksadaptrar (som `vEthernet (Default Switch)`).

För att ge anslutning till dessa virtuella adaptrar, startar Windows **`SharedAccess` (**) tjänst. Det ansvariga biblioteket (`C:\Windows\System32\ipnathlp.dll`) innehåller en arkaisk proxy DNS-server som länkar till `0.0.0.0:53 UDP` med hjälp av `SO_EXCLUSIVEADDRUSE`-uttagsflaggan.

Det skapar två katastrofala problem för någon lokal DNS-server:
1. **Link block för AdGuard Home:** AdGuard Home kan inte öppna `127.0.0.1:53` och `0.0.0.0:53` eftersom Windows förnekar åtkomst (`WSAEACCES` / Fel 10013). AdGuard Home förblir förpassad till att bara lyssna på IPv6 (`[::]:53`).
2. **Navigation Falling (`DNS_PROBE_POSSIBLE`):** När webbläsaren (Brave, Chrome) skickar IPv4-frågor faller de i `SharedAccess`s DNS-proxy. Eftersom denna komponent i Windows inte förstår modern `HTTPS` (Type 65) och Chromiums asynkrona upplösning hängs förfrågningar tyst, vilket leder till `DNS_PROBE_POSSIBLE`-fel.

### Secure Without Touch-lösningen Windows-binärer (`ipnathlp.dll`)
Med hjälp av `ipnathlp.dll` binär stränganalys identifierades den infödda Windows 11-registreringsnyckeln: **`IcsDnsEnabled`**. `ServiceDll` är inte modifierad eller renombra.

När du använder följande kommandon till hög PowerShell, kommer Windows proxy DNS att vara permanent inaktiverad utan att påverka systemskyddade filer:

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

Efter att ha ansökt detta är port 53 gratis till 100% så att AdGuard Home enbart länkar till:
* `127.0.0.1:53` (UDP och TCP)
* `::1:53` (UDP och TCP)

---

## 6. Utplacering och installationsguide steg för steg

### Steg 1: Kloning Repository
Öppna PowerShell som **Administrator** och klonprojekt:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Steg 2: Kör automatiserad installation
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
Installationsprogrammet ska köras i enlighet med följande:
1. Neutralisering av `SharedAccess` vid registrering (utan att ändra `ServiceDll`).
2. Kopiera en bepansrad `C:\AdGuardHome\AdGuardHome.yaml`-konfiguration.
3. Utplacering av `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` och `decoy_dns.js` skript.
4. Länkning av aktiva icke-loopback-adaptrar till `127.0.0.1` (`::1` endast om IPv6 aktiveras) och chiffer DPAPI av `config\.env`.
5. Registrering av schemalagda uppgifter (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) och, om `-IncludeSnort` indikerar, fullständig integration av **Snort ids** (`scripts\setup-snort.ps1`).
6. Inköpt system DNS cache (`Clear-DnsClientCache`) och körning av **28** kontroller.

---

## 7. Kund- och navigationsinställning (Brave, Chrome, Firefox)

### För Chromium Navigators (Brave, Google Chrome, Microsoft Edge)
1. **Undvik DoH Internal Forced på Numeric IPS:**
Chromium validerar strikt SSL-certifikat när du använder DNS-Over-HTTPS direkt. För att utnyttja fästningens Tor-rörledning på 0 ms:
   * Gå till: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * I **med** säker DNS-sektion, välj **"med din nuvarande tjänsteleverantör"** (eller ta bort den för tydlig användning av `127.0.0.1` OS).
2. **Encrypted Customer Hello (ECH):**
Brave och Chrome har ECH stöd. Efter AdGuard Home: s upplösning av HTTPS (Type 65) förfrågningar med uppströms serverparametrar, kommer webbläsaren automatiskt förhandla ECH med stödda webbplatser (t.ex. CloudFlare och GitHub), chiffer SNI i TLS handskakning.
3. **Återlansering av webbläsaren:**
Efter installationen av fästningen är det **grundläggande** för att återställa hela webbläsarprocessen (`brave://restart` eller `chrome://restart`) för att tömma verktygen för minnesklickade uttag.

---

## 8. Prestanda och Caché Optimist optimering

Ett vanligt problem med DNS-konsultationer över Tor-nätverket är latens (150 ms - 400 ms per 3 skottkrets). Den arkitekturen löser inverkan på navigering med hjälp av en **cache strategi på två nivåer**:

1. **Generous Cache Storlek:** `cache_size: 33554432` (32 megabyte i RAM, tillräckligt för att behålla mer än 100 000 domännamn).
2. **Caché Optimma (`cache_optimistic: true`):**
När TTL går ut från en redan konsulterad domän, levererar AdGuard Home **omedelbar respons på 0 m** till webbläsaren från minnet och, i bakgrunden, skickar frågan genom Tor förnya registret. Användaren uppfattar aldrig förseningen av Tor-kretsen.
3. **TTL Minimum Forced (`cache_ttl_min: 300`):**
Det hindrar mikroskopiska TT (30 sekunder) från att tvinga onödiga upprepade resolutioner.

---

## 9. Vire Verification och Diagnosis Suite

Förvaret innehåller ett integrerat `scripts\test_fortress.ps1`-övervakningsverktyg. Gör det när som helst:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Referenstestresultat:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

Att självständigt validera att det inte finns någon läckage, vilseledande cache eller stoppade tjänster (negativ anti-- `8.8.8.8` / `853`, `dnssec-failed.org` faktisk IP Tor, tillväxt i byte av `alert.ids` Destruktiv återhämtning `Stop-Service` och integritet **[kontroller](Verificacion-Cero-Confianza-y-Auditorias-sv)**.

---

## 10. Underhåll, säkerhet och återhämtning Kopior

### Snabb säkerhetskopia
Kör med PowerShell för att säkerhetskopiera konfiguration och regler:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Verifiering av realtidsloggar
* Watchdogs **Log:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log för Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log från Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Security och Watcher trycker på varningar:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Problemlösning Matrix (Troublehooting)

| Observerade symtom | sannolik grundorsak | Omedelbar lösning |
| :--- | :--- | :--- |
| Webbläsaren visar `DNS_PROBE_POSSIBLE` medan du öppnar någon webb. | Webbläsaren har öppna restuttag eller `SharedAccess` har tagit port 53. | 1. Kör `scripts\test_fortress.ps1`. <br/> 2. Starta om webbläsaren med `brave://restart`. <br/> 3. Rengör Windows cache med `Clear-DnsClientCache`. |
| Porten SOCKS5 `9050` ger anslutningsfel. | Tors tjänst har varit eller genomgår för närvarande en uppgradering till sin nätverkskonsensus. | Kör `Restart-Service tor -Force` och vänta 5 sekunder för att ställa in alla 3 hopp. |
| AdGuard Home börjar inte med "port i bruk". | En annan Windows-process eller tjänst har försökt öppna port 53. | Kör steg 1 av `scripts\install_fortress.ps1` för att tilldela port uteslutande till AdGuard Home. |
| Sidorna laddas långsamt vid första åtkomst efter att ha vridit på datorn. | AdGuard Homes cache är kall och Tor förhandlar om sina första DoH-kretsar. | Normal under de första 60 sekunderna efter start. När den optimistiska cache fylls upp levereras svaren på 0 ms. |
| Webbläsaren visar `ERR_ADDRESS_INVALID` i en dedikerad tjänst (p. 3) e. g `netflix.com`). | Snorts passiva och blockerar inte trafiken. AdGuard Home returnerar `0.0.0.0` med hjälp av `filtering.blocked_services.ids` eller en lokal regel. | Kontrollera `filtering.blocked_services.ids` på `C:\AdGuardHome\AdGuardHome.yaml` (eller webbpanel) och kör `Clear-DnsClientCache`. |
| `snort.exe -V` eller `SnortIDS` Misslyckades av DLLs Winpchap x86 eller Driver Npcap. | Snort Win64 installer lämnar DLLs x86 på `C:\Snort\bin\`. | Den kör `scripts\setup-snort.ps1` (fjärr DLS x86 och utmanar `C:\Windows\System32\Npcap` på `PATH` utan att röra `WinDivert`) och gäller med `COMPROBAR_SNORT.cmd`. |
| Utan Internet på universitet / fångenskap portal eller ljus en VPN. | `failsafe-dns.ps1` ser `127.0.0.1:53` levande (icke-nödsituation), överskriver VPN DNS eller blockerar `:53` / NRPT eller `HaGeZi filter_52` / `GoodbyeDPI` / Tor-kontakt med nätverket. | Applicera samexistens (`-Profile censorship` + `tor-bridges.ps1` + undantag VPN) eller tydlig paus för övervakningsuppgifter + `failsafe-dns.ps1 -Restore`. Se [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-sv). |
| Alla externa DNS ger `SERVFAIL` efter start eller förändring av klocka / viloläge. | Snabb systemklocka (ogiltig DNSSEC / Tor), `privacy`-profil med UDP `:53` fångad eller gamla uttag efter Dock / viloläge. | Synkroniserad timme (`w32tm /resync /force`), återgå till `-Profile tor` om du är offentligt nätverk eller återställa `tor` och `AdGuardHome_Fortress_DoHBridge`. |

---

*Manual förberedd och underhållen av [Jpscalero](https://github.com/jpscalero). Projekt som skyddas under en öppen källkod licens MIT.*
