# 🌐 Advanced Navigation Hardening och Operating System

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Uppdaterad v2.2.10 (2026-12-18):** Värdens nätverk Hardening verifieras: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD och `NetbiosOptions=2` i aktiva adaptrar; Snort varningar `1000060` – `1000062` / `1000070` kommer från syntetiska `verify_snort.ps1` och mDNS från annan LAN-utrustning visas de ohidden och har filter `threshold.conf` (300 s / 120 s). · [Språk](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


För en DNS-arkitektur som **AdGuard Home + Tor** för att uppnå sin maximala integritets- och säkerhetspotential krävs lokala kunder (operativsystemet och webbläsare) för att konfigureras korrekt för att undvika sekundära flyktkanaler (*sidokanal läcker*).

---

## 1. Fan borttagning i Windows på Systemnivå

Som standard innehåller Windows arvsnamnslösningsprotokoll avsedda för lokala kontorsnätverk på 1990-talet. Dessa protokoll kan filtrera förfrågningar utanför den lokala DNS tunneln:

### A. LLMNR Deactivation (Link-Local Multiast Name Resolution)
LLMNR är en kritisk vektor för förgiftning i lokala nätverk (*-typ attacker Responder* / NetNTLM hash capture).
Öppna PowerShell som administratör och kör:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. NetBIOS deaktivering på TCP / IP
NetBIOS överför periodiska (*-sändningar*) överföringar som rapporterar namnet på utrustningen och interna domäner.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Definitiv neutralisering av WPAD (Web Proxy Auto-upptäckt)
WPAD söker aktivt `wpad.<tudominio>`-värd för att ladda ner proxybanor. Om en angripare eller din IPS injicerar ett WPAD-register kan du omdirigera hela din webbtrafik.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
För att säkerställa att Windows inte återanvänder gammal router eller ISP-pitade svar:
```powershell
Clear-DnsClientCache
```

---

## 2. Hardening för Chromium Navigation (Brave, Google Chrome, Microsoft Edge)

Krombaserade webbläsare har en avancerad asynkron nätverkshög (`BuiltInDnsClient`) för att samordna med lokal fästning.

### A. Säkra DNS Optimal Setup på webbläsaren
* Gå till:  **konfiguration** (`brave://settings/security` eller `chrome://settings/security`).
* I avsnitt **Använd DNS säker**:
  * **rekommenderat alternativ:**Välj**"med din nuvarande tjänsteleverantör"**.
*Varför?* som delegerar upplösningen till operativsystemet (`127.0.0.1:53`), med hjälp av AdGuard Home, det optimistiska RAM-minnet (0 ms), Tor-tunneln och AI-sentinel.
  * **EVITAR:** konfigurerar manuellt `https://127.0.0.1/dns-query` i webbläsaren om inte ett lokalt SSL-certifikat med en förlängning SAN specifikt för `127.0.0.1` IP har utfärdats och importerats. Fäll DoH i en numerisk IP utan SAN intygad orsak `DNS_PROBE_POSSIBLE` blockad.

### B. Kryptera klienten Hello (ECH)
ECH krypterar domännamnet (SNI) under den inledande TLS 1.3-*handskakningen*, så att mellanhänder i det fysiska nätet inte kan se vilken server du ansluter till.
* För att kontrollera om din webbläsare har ett aktivt ECH: navigera till `https://crypto.cloudflare.com/cdn-cgi/trace` och få `sni=encrypted`-linjen.
* Vid fästningen, AdGuard Home löser och levererar DNS **Type 65 (HTTPS / SVCB)** krävs för ECH förhandling utan att störa kryptering.

### C WebRTC Fugas Mitigation (IP-läckage)
WebRTC kan försöka hoppa över proxyer och tunnlar genom att skicka STON / TURN-paket till UDP.
I Brave:
* Gå till: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Välj: **"Att inaktivera UDP utan proxy"** (*Unable icke-proxy UDP*).

---

## 3. Hardening för Mozilla Firefox

Firefox använder en oberoende nätverkshög (Necko) med avancerade säkerhetsalternativ som finns på `about:config`:

| Parameter vid `about:config` | Rekommenderat värde | Syfte |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (inaktiverad) eller `5` (standard) | Den använder lokal systemlösare (`127.0.0.1:53`) kanaliserad av AdGuard Home + Tor istället för delegat till CloudFlare / NextDNS från Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Gör det möjligt för SNI-kryptering med hjälp av krypterad klient Hello på TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Det möjliggör användning av DNS HTTPS-loggar för att påskynda HTTP/3 och ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Den blockerar listan över lokala nätverksgränssnitt via WebRTC. |
| `network.prefetch-next` | `false` | Untiring den prediktiva preload av oönskade länkar. |
| `network.dns.disablePrefetch` | `true` | Förhindra Firefox från att lösa domännamn innan användarna klickar. |

---

## 4. Hardening Automation och Passiv Audit (Snort IDS)

Fort installer automatiserar alla dessa åtgärder utan att tillämpa manuella ändringar en efter en:

* `scripts\harden-network-protocols.ps1`: inaktiverar **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) och **SMBv1** på alla aktiva gränssnitt.
* `scripts\harden-browser-doh.ps1`: blockerar den inbyggda DoH:n i **Chrome**, **Edge** och **Brave** via registerprinciper för att förhindra kringgående av AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: normaliserar *fingerprinting*, telemetri och isoleringsprinciper i webbläsare.
* **passiv nätverksrevision med Snort 2.9.x ids (`config/local.rules`):** Även om värden har LLMNR / NBT-NS / WPAD inaktiverade, andra LAN-enheter kan utfärda `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) eller `wpad` omröstningar. Snort registrerar dessa händelser på `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`att i realtid bekräfta att det inte finns några läckor eller aktiva suplantationer på det lokala nätverket.

Om du föredrar att återanvända endast skärpningen av Windows-protokoll från PowerShell som administratör:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
