# 🌐 Hardening Avanzado de Navegadores y Sistema Operativo

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Actualizado v2.2.10 (2026-12-18):** el hardening de red del host está verificado: `EnableMulticast=0` (LLMNR), `AutoDetect=0`/WPAD y `NetbiosOptions=2` en adaptadores activos; las alertas Snort `1000060`–`1000062`/`1000070` provienen de sondas sintéticas de `verify_snort.ps1` y de mDNS de otros equipos de la LAN, se muestran sin ocultarse y tienen filtro `threshold.conf` (300 s/120 s). · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Para que una arquitectura DNS como **AdGuard Home + Tor** alcance su máximo potencial de privacidad y seguridad, es imprescindible que los clientes locales (el sistema operativo y los navegadores web) estén debidamente configurados para evitar canales secundarios de fuga (*side-channel leaks*).

---

## 1. Eliminación de Fugas en Windows a Nivel de Sistema

Por defecto, Windows incorpora protocolos de resolución de nombres de legado diseñados para redes locales de oficinas en los años 90. Estos protocolos pueden filtrar peticiones fuera del túnel DNS local:

### A. Desactivación de LLMNR (Link-Local Multicast Name Resolution)
LLMNR es un vector crítico de envenenamiento en redes locales (ataques de tipo *Responder* / NetNTLM hash capture).
Abre PowerShell como Administrador y ejecuta:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. Desactivación de NetBIOS sobre TCP/IP
NetBIOS transmite transmisiones (*broadcast*) periódicas que delatan el nombre del equipo y los dominios internos.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C. Neutralización Definitiva de WPAD (Web Proxy Auto-Discovery)
WPAD busca activamente el host `wpad.<tudominio>` para descargar archivos PAC de proxy. Si un atacante o tu ISP inyecta un registro WPAD, puede redirigir todo tu tráfico web.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvedor Stub de Windows
Para garantizar que Windows no reutilice respuestas cacheadas antiguas del router o ISP:
```powershell
Clear-DnsClientCache
```

---

## 2. Hardening para Navegadores Chromium (Brave, Google Chrome, Microsoft Edge)

Los navegadores basados en Chromium incorporan una pila de red asíncrona avanzada (`BuiltInDnsClient`) que debe coordinarse con la fortaleza local.

### A. Configuración Óptima de DNS Seguro en el Navegador
* Ve a: **Configuración** (`brave://settings/security` o `chrome://settings/security`).
* En el apartado **Usar DNS seguro**:
  * **Opción Recomendada:** Seleccionar **"Con tu proveedor de servicios actual"**.  
    *¿Por qué?* Esto delega la resolución al sistema operativo (`127.0.0.1:53`), aprovechando AdGuard Home, la memoria RAM optimista (0 ms), el túnel Tor y el Centinela AI.
  * **EVITAR:** Configurar manualmente `https://127.0.0.1/dns-query` en el navegador a menos que se haya emitido e importado un certificado SSL local con extensión SAN específica para la IP `127.0.0.1`. Forzar DoH hacia una IP numérica sin certificado SAN causa el bloqueo `DNS_PROBE_POSSIBLE`.

### B. Encrypted Client Hello (ECH)
ECH cifra el nombre de dominio (SNI) durante el *handshake* inicial TLS 1.3, evitando que intermediarios en la red física sepan a qué servidor te conectas.
* Para verificar si tu navegador tiene ECH activo: navega a `https://crypto.cloudflare.com/cdn-cgi/trace` y busca la línea `sni=encrypted`.
* En la fortaleza, AdGuard Home resuelve y entrega los registros DNS **Tipo 65 (HTTPS / SVCB)** requeridos para la negociación ECH sin interferir con el cifrado.

### C. Mitigación de Fugas WebRTC (IP Leakage)
WebRTC puede intentar saltarse proxies y túneles enviando paquetes STUN/TURN sobre UDP.
En Brave:
* Ve a: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Selecciona: **"Deshabilitar UDP sin proxy"** (*Disable non-proxied UDP*).

---

## 3. Hardening para Mozilla Firefox

Firefox utiliza una pila de red independiente (Necko) con opciones de seguridad avanzadas accesibles en `about:config`:

| Parámetro en `about:config` | Valor Recomendado | Propósito |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (Desactivado) o `5` (Off por defecto) | Utiliza el resolvedor local del sistema (`127.0.0.1:53`) canalizado por AdGuard Home + Tor en lugar de delegar a Cloudflare/NextDNS de Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Habilita el cifrado del SNI mediante Encrypted Client Hello sobre TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Habilita el uso de registros HTTPS de DNS para acelerar HTTP/3 y ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Bloquea la enumeración de interfaces de red locales a través de WebRTC. |
| `network.prefetch-next` | `false` | Desactiva la precarga predictiva de enlaces no solicitados. |
| `network.dns.disablePrefetch` | `true` | Impide que Firefox resuelva nombres de dominio antes de que el usuario haga clic. |

---

## 4. Automatización del Hardening y Auditoría Pasiva (Snort IDS)

El instalador de la fortaleza automatiza todas estas medidas sin necesidad de aplicar cambios manuales uno por uno:

* `scripts\harden-network-protocols.ps1`: desactiva **LLMNR**, **NetBIOS sobre TCP/IP**, **WPAD** (`AutoDetect = 0` + `DisableWpad = 1`) y **SMBv1** en todas las interfaces activas.
* `scripts\harden-browser-doh.ps1`: bloquea mediante políticas del Registro el DoH interno de **Chrome**, **Edge** y **Brave** para impedir el *bypass* de AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: normaliza *fingerprinting*, telemetría y políticas de aislamiento en navegadores.
* **Auditoría pasiva en red con Snort 2.9.x IDS (`config/local.rules`):** Aunque el host tenga LLMNR/NBT-NS/WPAD desactivados, otros dispositivos de la LAN pueden emitir peticiones `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137`/`138`) o sondeos `wpad`. Snort registra esos eventos en `C:\Snort\log\alert.ids` (`SID 1000060`–`1000071`) para confirmar en tiempo real que no existen fugas ni suplantaciones activas en la red local.

Si prefieres reaplicar únicamente el endurecimiento de protocolos de Windows desde PowerShell como Administrador:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
