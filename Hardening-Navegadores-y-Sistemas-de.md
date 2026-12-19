# 🌐 Advanced Navigation Hardening und Betriebssystem

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** Die Netzwerkhärtung des Hosts wird verifiziert: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD und `NetbiosOptions=2` in aktiven Adaptern; Snort Alerts `1000060` – `1000062` / `1000070` stammen von synthetischen `verify_snort.ps1` und mDNS von anderen LAN-Geräten, sie werden unverborgen gezeigt und haben Filter `threshold.conf` (300 s / 120 s). · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Damit eine DNS-Architektur wie **AdGuard Home + Tor** ihr maximales Datenschutz- und Sicherheitspotenzial erreicht, müssen lokale Kunden (Betriebssystem und Webbrowser) ordnungsgemäß konfiguriert sein, um sekundäre Fluchtkanäle zu vermeiden (*Seitenkanallecks*).

---

## 1. Fan-Entfernung in Windows auf Systemebene

Standardmäßig enthält Windows Legacy-Namenauflösungsprotokolle, die in den 1990er Jahren für lokale Büronetzwerke entwickelt wurden. Diese Protokolle können Anforderungen außerhalb des lokalen DNS-Tunnels filtern:

### A. LLMNR Deaktivierung (Link-Local Multiast Name Resolution)
LLMNR ist ein kritischer Vergiftungsvektor in lokalen Netzwerken (Angriffe vom Typ *Responder* / NetNTLM Hash Capture).
Öffnen Sie PowerShell als Administrator und führen Sie aus:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. NetBIOS Deaktivierung auf TCP / IP
NetBIOS überträgt periodische (*broadcast*) Übertragungen, die den Namen der Geräte und internen Domänen melden.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Definitive Neutralisation von WPAD (Web Proxy Auto-Discovery)
WPAD sucht aktiv nach `wpad.<tudominio>`-Host, um Proxy-Kiefern herunterzuladen. Wenn ein Angreifer oder Ihr IPS eine WPAD-Registrierung einfügen, können Sie Ihren gesamten Web-Traffic umleiten.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
Um sicherzustellen, dass Windows alte Router- oder ISP-Antworten nicht erneut verwendet:
```powershell
Clear-DnsClientCache
```

---

## 2. Härtung für Chrom-Navigation (Brave, Google Chrome, Microsoft Edge)

Chrom-basierte Browser haben einen fortschrittlichen asynchronen Netzwerkstapel (`BuiltInDnsClient`), um mit der lokalen Festung zu koordinieren.

### A. Sichere DNS Optimale Einrichtung im Browser
* Gehen Sie zu: **Konfiguration** (`brave://settings/security` oder `chrome://settings/security`).
* In Abschnitt **Verwenden Sie DNS Secure**:
  * **empfohlene Option:**Wählen Sie**"mit Ihrem aktuellen Dienstleister"**.
*Warum?* Das delegiert die Auflösung an das Betriebssystem (`127.0.0.1:53`), mit AdGuard Home, dem optimistischen RAM-Speicher (0 ms), dem Tor-Tunnel und dem AI Sentinel.
  * **EVITAR:** konfiguriert `https://127.0.0.1/dns-query` manuell im Browser, es sei denn, es wurde ein lokales SSL-Zertifikat mit einer für die `127.0.0.1`-IP spezifischen Erweiterung SAN ausgestellt und importiert. Falte DoH in eine numerische IP ohne SAN-beglaubigte Ursache `DNS_PROBE_POSSIBLE`-Blockade.

### B. Encrypt Client Hello (ECH)
ECH verschlüsselt den Domainnamen (SNI) während des anfänglichen TLS-1.3-*Handshakes* und verhindert so, dass Vermittler im physischen Netz erkennen, mit welchem Server Sie sich verbinden.
* Um zu überprüfen, ob Ihr Browser ein aktives ECH hat: Navigieren Sie zu `https://crypto.cloudflare.com/cdn-cgi/trace` und erhalten Sie die `sni=encrypted`-Linie.
* An der Festung löst und liefert AdGuard Home DNS **Typ 65 (HTTPS / SVCB)**, das für ECH-Verhandlungen erforderlich ist, ohne die Verschlüsselung zu stören.

### C WebRTC Fugas Minderung (IP Leakage)
WebRTC kann versuchen, Proxies und Tunnel zu überspringen, indem es STON / TURN-Pakete an UDP sendet.
In Brave:
* Gehen Sie zu: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Auswählen: **"To disabled UDP without proxy"** (*Unable non-proxy UDP*).

---

## 3. Härten für Mozilla Firefox

Firefox verwendet einen unabhängigen Netzwerkstapel (Necko) mit erweiterten Sicherheitsoptionen, die bei `about:config` verfügbar sind:

| Parameter bei `about:config` | Empfohlener Wert | Zweck |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (deaktiviert) oder `5` (Standard) | Es verwendet einen lokalen Systemresolver (`127.0.0.1:53`), der von AdGuard Home + Tor gechannelt wird, anstatt von Mozilla an CloudFlare / NextDNS zu delegieren. |
| `network.dns.echconfig.enabled` | `true` | Aktivieren der SNI-Verschlüsselung mit Encrypted Client Hello auf TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Es ermöglicht die Verwendung von DNS HTTPS-Logs, um HTTP / 3 und ECH zu beschleunigen. |
| `media.peerconnection.ice.default_address_only` | `true` | Es blockiert die liste der lokalen netzwerkschnittstellen über webrtc. |
| `network.prefetch-next` | `false` | Ermüden des prädiktiven Vorladens von unerwünschten Links. |
| `network.dns.disablePrefetch` | `true` | Verhindern Sie, dass Firefox Domainnamen löst, bevor Benutzer klicken. |

---

## 4. Härtungsautomatisierung und passives Audit (Snort IDS)

Der Fort Installer automatisiert alle diese Maßnahmen, ohne manuelle Änderungen einzeln vorzunehmen:

* `scripts\harden-network-protocols.ps1`: deaktiviert **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) und **SMBv1** auf allen aktiven Schnittstellen.
* `scripts\harden-browser-doh.ps1`: blockiert über Registrierungsrichtlinien das interne DoH von **Chrome**, **Edge** und **Brave**, um die Umgehung von AdGuard Home + Tor zu verhindern.
* `scripts\harden-browser-privacy.ps1`: normalisiert *Fingerprinting*, Telemetrie und Isolationsrichtlinien in Browsern.
* **passives Netzwerk-Audit mit Snort 2.9.x ids (`config/local.rules`):** Auch wenn der Host LLMNR / NBT-NS / WPAD deaktiviert hat, können andere LAN-Geräte `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) oder `wpad` Umfragen ausstellen. Snort zeichnet diese Ereignisse bei `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) auf, um in Echtzeit zu bestätigen, dass es keine Lecks oder aktive Suplantationen im lokalen Netzwerk gibt.

Wenn Sie es vorziehen, nur die Verschärfung von Windows-Protokollen aus PowerShell als Administrator erneut anzuwenden:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
