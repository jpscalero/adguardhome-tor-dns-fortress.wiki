# 🌐 Advanced Navigation Hardening and Operating System

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Updated v2.2.10 (2026-12-18):** The host's network Hardening is verified: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD and `NetbiosOptions=2` in active adaptors; Snort alerts `1000060` – `1000062` / `1000070` come from synthetic `verify_snort.ps1` and mDNS from other LAN equipment, they are shown unhidden and have filter `threshold.conf` (300 s / 120 s). · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


For a DNS architecture such as **AdGuard Home + Tor** to achieve its maximum privacy and security potential, local customers (the operating system and web browsers) are required to be properly configured to avoid secondary escape channels (*side-channel leaks*).

---

## 1. Fan Removal in Windows at System Level

By default, Windows incorporates legacy name resolution protocols designed for local office networks in the 1990s. These protocols can filter requests outside the local DNS tunnel:

### A. LLMNR Deactivation (Link-Local Multiast Name Resolution)
LLMNR is a critical vector of poisoning in local networks (*-type attacks Responder* / NetNTLM hash capture).
Open PowerShell as an Administrator and run:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. NetBIOS deactivation on TCP / IP
NetBIOS transmits periodic (*broadcast*) transmissions that report the name of the equipment and internal domains.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Definitive Neutralization of WPAD (Web Proxy Auto- Discovery)
WPAD actively looks for `wpad.<tudominio>` host to download proxy pines. If an attacker or your IPS inject an WPAD registry, you can redirect your entire web traffic.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
To ensure that Windows does not re-use old router or ISP pitted responses:
```powershell
Clear-DnsClientCache
```

---

## 2. Hardening for Chromium Navigation (Brave, Google Chrome, Microsoft Edge)

Chromium-based browsers have an advanced asynchronous network pile (`BuiltInDnsClient`) to coordinate with local fortress.

### A. Secure DNS Optimal Setup at the Browser
* Go to:  **configuration** (`brave://settings/security` or `chrome://settings/security`).
* In Section **Use DNS secure**:
  * **Recommended Option:**Select**"with your current service provider"**.
*Why?* That delegate the resolution to the operating system (`127.0.0.1:53`), using AdGuard Home, the optimistic RAM memory (0 ms), the Tor tunnel and the AI Sentinel.
  * **EVITAR:** manually configure `https://127.0.0.1/dns-query` in the browser unless a local SSL certificate with an extension SAN specific to the `127.0.0.1` IP has been issued and imported. Fold DoH into a numerical IP without SAN attested cause `DNS_PROBE_POSSIBLE` blockade.

### B. Encrypt Client Hello (ECH)
ECH encrypts the domain name (SNI) during the initial TLS 1.3 *handshake*, preventing intermediaries on the physical network from learning which server you connect to.
* To check if your browser has an active ECH: navigate to `https://crypto.cloudflare.com/cdn-cgi/trace` and get the `sni=encrypted` line.
* At the fortress, AdGuard Home resolves and delivers DNS **Type 65 (HTTPS / SVCB)** required for ECH negotiation without interfering with encryption.

### C WebRTC Fugas Mitigation (IP Leakage)
WebRTC can try to skip proxies and tunnels by sending STON / TURN packages onto UDP.
In Brave:
* Go to: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Select: **"To disabled UDP without proxy"** (*Unable non-proxy UDP*).

---

## 3. Hardening for Mozilla Firefox

Firefox uses an independent network pile (Necko) with advanced security options available at `about:config`:

| Parameter at `about:config` | Recommended Value | Purpose |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (disabled) or `5` (default) | It uses local system resolver (`127.0.0.1:53`) channelled by AdGuard Home + Tor instead of delegate to CloudFlare / NextDNS from Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Enabling SNI encryption using Encrypted Client Hello on TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | It enables the use of DNS HTTPS logs to accelerate HTTP / 3 and ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | It blocks the list of local network interfaces through WebRTC. |
| `network.prefetch-next` | `false` | Untiring the predictive preload of unsolicited links. |
| `network.dns.disablePrefetch` | `true` | Prevent Firefox from solving domain names before users click. |

---

## 4. Hardening Automation and Passive Audit (Snort IDS)

The fort installer automates all these measures without applying manual changes one by one:

* `scripts\harden-network-protocols.ps1`: disables **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) and **SMBv1** on all active interfaces.
* `scripts\harden-browser-doh.ps1`: blocks the built-in DoH of **Chrome**, **Edge** and **Brave** through Registry policies to prevent bypassing AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: normalizes *fingerprinting*, telemetry and isolation policies in browsers.
* **passive network audit with Snort 2.9.x ids (`config/local.rules`):** Even if the host has LLMNR / NBT-NS / WPAD disabled, other LAN devices can issue `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) or `wpad` polls. Snort records these events at `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) to confirm in real time that there are no leaks or active suplantations on the local network.

If you prefer to re-apply only the tightening of Windows protocols from PowerShell as Administrator:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
