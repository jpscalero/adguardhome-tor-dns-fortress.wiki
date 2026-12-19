# Sistema operativo e di indurimento avanzato di navigazione 🌐

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Aggiornato v2.2.10 (2026-12-18):** L'indurimento della rete dell'host è verificato: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD e `NetbiosOptions=2` in adattatori attivi; Avvisi Snort `1000060` – `1000062` / `1000070` provengono da sintetico `verify_snort.ps1` e mDNS da altre apparecchiature LAN, sono mostrati non nascosti e hanno filtro `threshold.conf` (300 s / 120 s). · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


Per un'architettura DNS come **AdGuard Home + Tor** per raggiungere il suo massimo potenziale di privacy e sicurezza, i clienti locali (il sistema operativo e i browser web) sono tenuti a essere configurati correttamente per evitare canali di fuga secondari (*lato canale perdite*).

---

## 1. Rimozione dei fan in Windows a livello di sistema

Per impostazione predefinita, Windows incorpora i protocolli di risoluzione dei nomi legacy progettati per le reti di uffici locali negli anni '90. Questi protocolli possono filtrare le richieste al di fuori del tunnel DNS locale:

### A. Disattivazione LLMNR (Risoluzione Multiast Name Link-Local)
LLMNR è un vettore critico di avvelenamento nelle reti locali (*attacchi di tipo Responder* / NetNTLM hash capture).
Aprire PowerShell come amministratore ed eseguire:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. Disattivazione NetBIOS su TCP / IP
NetBIOS trasmette trasmissioni periodiche (*broadcast*) che segnalano il nome dell'apparecchiatura e dei domini interni.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Neutralizzazione Definitiva di WPAD (Web Proxy Auto- Discovery)
WPAD cerca attivamente l'host `wpad.<tudominio>` per scaricare i pini proxy. Se un aggressore o un IPS iniettano un registro WPAD, è possibile reindirizzare l'intero traffico web.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
Per garantire che Windows non riutilizza il vecchio router o ISP risposte bloccate:
```powershell
Clear-DnsClientCache
```

---

## 2. Indurimento per Chromium Navigation (Brave, Google Chrome, Microsoft Edge)

I browser basati su cromo hanno un pila di rete asincrono avanzato (`BuiltInDnsClient`) per coordinare con la fortezza locale.

### A. Impostazione ottimale DNS sicura al Browser
* Vai a: Configurazione  (`brave://settings/security` o `chrome://settings/security`).
* Nella sezione **Utilizzare DNS sicuro**:
  * **Opzione consigliata:**Selezionare**"con il provider di servizi corrente"**.
*Perché?* Che delega la risoluzione al sistema operativo (`127.0.0.1:53`), utilizzando AdGuard Home, la memoria RAM ottimista (0 ms), il tunnel Tor e l'AI Sentinel.
  * **EVITAR:** configura manualmente `https://127.0.0.1/dns-query` nel browser a meno che non sia stato rilasciato e importato un certificato SSL locale con un'estensione SAN specifica del IP `127.0.0.1`. Piegare DoH in un IP numerico senza SAN attestato causa blocco `DNS_PROBE_POSSIBLE`.

### B. Crittografia Client Hello (ECH)
ECH cifra il nome di dominio (SNI) durante l'*handshake* iniziale TLS 1.3, impedendo agli intermediari sulla rete fisica di sapere a quale server ti connetti.
* Per verificare se il browser ha un ECH attivo: passare a `https://crypto.cloudflare.com/cdn-cgi/trace` e ottenere la linea `sni=encrypted`.
* Nella fortezza, AdGuard Home risolve e consegna DNS **Type 65 (HTTPS / SVCB)** richiesto per la negoziazione ECH senza interferire con la crittografia.

### C WebRTC Fugas Mitigation (IP Leakage)
WebRTC può provare a saltare i proxy e i tunnel inviando pacchetti STON / TURN su UDP.
A Brave:
* Vai a: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Seleziona: **"Per disattivare UDP senza proxy"** (*Inable non-proxy UDP*).

---

## 3. Indurimento per Mozilla Firefox

Firefox utilizza un stack di rete indipendente (Necko) con opzioni di sicurezza avanzate disponibili presso `about:config`:

| Parametro a `about:config` | Valore consigliato | Oggetto |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (disabilitato) o `5` (default) | Utilizza il risolutore di sistema locale (`127.0.0.1:53`) canalizzato da AdGuard Home + Tor invece di delegare a CloudFlare / NextDNS da Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Abilitare la crittografia SNI utilizzando il client crittografato Hello su TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Consente l'utilizzo dei log HTTPS DNS per accelerare HTTP / 3 e ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Blocca l'elenco delle interfacce di rete locali tramite WebRTC. |
| `network.prefetch-next` | `false` | Sfruttando il precarico predittivo di link non richiesti. |
| `network.dns.disablePrefetch` | `true` | Impedire a Firefox di risolvere i nomi di dominio prima di fare clic sugli utenti. |

---

## 4. Automazione di indurimento e Audit passivo (Snort IDS)

Il fort installer automatizza tutte queste misure senza applicare modifiche manuali una per una:

* `scripts\harden-network-protocols.ps1`: disattiva **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) e **SMBv1** su tutte le interfacce attive.
* `scripts\harden-browser-doh.ps1`: blocca il DoH integrato di **Chrome**, **Edge** e **Brave** tramite criteri di Registro per impedire l’aggiramento di AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: normalizza *fingerprinting*, telemetria e criteri di isolamento nei browser.
* Controllo di rete passivo **con Snort 2.9.x ids (`config/local.rules`):** Anche se l'host ha disabilitato LLMNR / NBT-NS / WPAD, altri dispositivi LAN possono emettere `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) o `wpad`. Snort registra questi eventi a `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) per confermare in tempo reale che non ci sono perdite o sopianti attivi sulla rete locale.

Se si preferisce riapplicare solo il serraggio dei protocolli di Windows da PowerShell come amministratore:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
