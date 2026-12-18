# 🛡️ Manual Maestro de la Fortaleza DNS: AdGuard Home + Tor + Anti-DPI + Centinela AI

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Actualizado v2.2.10 (2026-12-18):** instalador verificado SHA-256/Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` fail-closed vía Tor, failsafe tolerante con sonda UDP real, 55 reglas Snort + `GESTOR_SNORT.cmd`, secretos sin CLI y 12 idiomas. · [Idiomas](Idiomas) · [Guía de instalación](Guia-de-Instalacion)


> **Guía Técnica de Referencia y Operación de Alta Seguridad**  
> **Proyecto:** `adguardhome-tor-dns-fortress`  
> **Autor:** [jpscalero](https://github.com/jpscalero)  
> **Entorno de Referencia:** Windows 11 / 10 Pro / Enterprise (x64)  
> **Licencia:** MIT  

---

## 📑 Tabla de Contenidos
1. [Visión General y Filosofía de Diseño](#1-visión-general-y-filosofía-de-diseño)
2. [Modelo de Amenazas y Vectores Mitigados](#2-modelo-de-amenazas-y-vectores-mitigados)
3. [Topología y Diagrama de Arquitectura Multicapa](#3-topología-y-diagrama-de-arquitectura-multicapa)
4. [Análisis Profundo de los Componentes](#4-análisis-profundo-de-los-componentes)
   * 4.1. AdGuard Home Core Engine
   * 4.2. Pasarela Cifrada Tor (SOCKS5 + DNS .onion)
   * 4.3. Motor de Evasión Anti-DPI (GoodbyeDPI / WinDivert)
   * 4.4. Centinela AI (`ai_dns_guard.js`)
   * 4.5. Generador de Ruido Señuelo (`decoy_dns.js`)
   * 4.6. Watchdog de Autorreparación (`watchdog.ps1`)
   * 4.7. IDS Pasivo y Alertas Seguras (`Snort 2.9.x Win64 + Npcap`)
5. [La Solución al Secuestro del Puerto 53 en Windows 11 (`ipnathlp.dll`)](#5-la-solución-al-secuestro-del-puerto-53-en-windows-11-ipnathlpdll)
6. [Guía de Despliegue e Instalación Paso a Paso](#6-guía-de-despliegue-e-instalación-paso-a-paso)
7. [Configuración de Clientes y Navegadores (Brave, Chrome, Firefox)](#7-configuración-de-clientes-y-navegadores-brave-chrome-firefox)
8. [Optimización de Rendimiento y Caché Optimista](#8-optimización-de-rendimiento-y-caché-optimista)
9. [Suite de Verificación y Diagnóstico en Vivo](#9-suite-de-verificación-y-diagnóstico-en-vivo)
10. [Mantenimiento, Copias de Seguridad y Recuperación](#10-mantenimiento-copias-de-seguridad-y-recuperación)
11. [Matriz de Resolución de Problemas (Troubleshooting)](#11-matriz-de-resolución-de-problemas-troubleshooting)

---

## 1. Visión General y Filosofía de Diseño

El sistema **AdGuard Home + Tor DNS Privacy Fortress** es una estación de defensa perimetral local diseñada para transformar cualquier estación de trabajo Windows en un nodo con **inmunidad frente a vigilancia masiva**, **cero filtraciones de telemetría**, **elusión total de censura por ISP** y **protección proactiva contra amenazas mediante Inteligencia Artificial**.

A diferencia de las configuraciones DNS tradicionales donde las peticiones se delegan ciegamente a resolvedores públicos de grandes corporaciones (Cloudflare, Google) o al propio operador de telecomunicaciones (ISP):
* **Cero Confianza en el Operador:** El ISP solo observa tráfico TCP/UDP indistinguible y cifrado hacia la red Tor. No puede leer qué nombres de dominio consultas, a qué hora ni con qué frecuencia.
* **Cero Perfilado por el Resolvedor Upstream:** Los servidores DNS finales (Quad9, Cloudflare o resolución recursiva vía Unbound) reciben peticiones que emergen de nodos de salida Tor aleatorios o aisladas por circuito. Ninguno conoce tu dirección IP real.
* **Cero Fugas por Metadatos (ECS):** La cabecera *EDNS Client Subnet* (ECS) está terminantemente mutilada. Tu subred jamás se incluye en la consulta.
* **Resiliencia Extrema en 0 ms:** Gracias a una caché optimista en memoria RAM (32 MB / >100.000 registros), el usuario navega a velocidad instantánea (0 ms) en consultas repetidas, mientras la fortaleza actualiza los registros en segundo plano.

---

## 2. Modelo de Amenazas y Vectores Mitigados

| Vector de Amenaza | Mecanismo de Ataque Tradicional | Mitigación Implementada en la Fortaleza |
| :--- | :--- | :--- |
| **Espionaje del ISP / Retención de Datos** | Registro pasivo de consultas DNS UDP texto plano (puerto 53) y metadatos de navegación. | **Túnel Tor SOCKS5**: Las consultas DoH viajan a través de 3 saltos cifrados onion. Para el ISP, el tráfico DNS local no existe. |
| **Inspección Profunda de Paquetes (DPI)** | Análisis estatal o de ISP de cabeceras SNI (*Server Name Indication*) y RST hijacking. | **GoodbyeDPI + WinDivert**: Fragmentación TCP a nivel de kernel, desincronización de paquetes SYN/ACK y falsificación de cabeceras Host. |
| **Perfilado por Correlación de Tráfico** | Modelos estadísticos de timing que asocian la actividad de red con una identidad personal. | **Decoy DNS Whitewashing**: Generación asíncrona de ruido DNS continuo a fuentes académicas con *jitter* aleatorio de 20 a 55 segundos. |
| **Malware DGA y Túneles DNS Maliciosos** | Troyanos que generan dominios aleatorios de alto orden para saltar listas negras. | **Centinela AI (Entropía de Shannon)**: Detección heurística de dominios DGA con $H(X) > 3.8$ y baneo preventivo instantáneo con `NXDOMAIN`. |
| **Balizas C2 (Command & Control)** | Implantes de malware que emiten *beacons* regulares a intervalos temporales fijos. | **Centinela AI (Análisis de Varianza Temporal)**: Cálculo de desviación estándar ($\sigma < 400\text{ ms}$) en intervalos de consulta. |
| **Secuestro de Port 53 por Windows 11** | El servicio `SharedAccess` (ICS / Hyper-V) bloquea el puerto 53 para AdGuard Home. | **Inyección en Registro de `IcsDnsEnabled = 0`**: Desactivación del proxy DNS en `ipnathlp.dll` y asignación de sockets explícitos. |
| **Falsificación y Envenenamiento de Caché** | Respuestas DNS fraudulentas (DNS Spoofing / Man-in-the-Middle). | **DNSSEC Forzado + Parallel DoH**: Validación criptográfica de firmas RRSIG y resolución competitiva multijurisdiccional. |

---

## 3. Topología y Diagrama de Arquitectura Multicapa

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

## 4. Análisis Profundo de los Componentes

### 4.1. AdGuard Home Core Engine
AdGuard Home actúa como el cerebro coordinador de la arquitectura:
* **Perfil por defecto (`tor`) + perfiles conmutables:** AdGuard Home resuelve contra el puente local `127.0.0.1:5336` (`doh-tor-bridge.js`, HTTP/2 sobre Tor SOCKS5 hacia Quad9 primario y Cloudflare de respaldo, con *EDNS0 Padding* RFC 8467 y validación DNSSEC). Opcionalmente, `scripts/apply-dns-profile.ps1 -Profile privacy` cambia al resolutor recursivo propio **Unbound** (`127.0.0.1:5335`).
* **Mutilación de Metadatos EDNS:** Con `edns_client_subnet.enabled = false`, la información geográfica del usuario nunca viaja hacia el upstream.
* **Bloqueo AAAA Proactivo (`aaaa_disabled: true`):** En sistemas donde la conectividad IPv6 es manejada de forma inconsistente por el ISP o la VPN, deshabilitar respuestas AAAA neutraliza las fugas de DNS sobre IPv6 (*IPv6 Leak*).
* **Bloqueo de TLDs de Alto Riesgo:** Se deniegan automáticamente mediante `$deny` los dominios terminados en `.zip` y `.mov` para prevenir ataques de *homograph phishing* y ejecución de archivos maliciosos.

### 4.2. Puente DoH sobre Tor (SOCKS5 + DNS .onion)
* **Por qué no `http_proxy` directo para DNS:** En AdGuard Home `http_proxy: socks5://127.0.0.1:9050` cubre únicamente el cliente HTTP de gestión (descarga de listas/actualizaciones); `dnsproxy` no soporta `socks5://` como upstream DNS. Por eso todas las consultas estándar viajan por **`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** con rotación `IsolateSOCKSAuth`.
* **Resolución Nativa de Dominios `.onion`:** Mediante la directiva:
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
  Cualquier intento de resolución de servicios ocultos `.onion` se enruta de forma directa y exclusiva hacia el resolvedor interno de Tor en el puerto `5350`, permitiendo acceso transparente a servicios de la red onion desde aplicaciones compatibles.

### 4.3. Motor de Evasión Anti-DPI (GoodbyeDPI / WinDivert)
GoodbyeDPI se ejecuta a nivel de kernel mediante el controlador `WinDivert.sys`. Su propósito es interceptar el tráfico saliente y modificarlo antes de que toque la tarjeta de red física:
1. **Segmentación de Paquetes SNI:** Divide el paquete inicial TLS ClientHello en dos partes en el límite exacto donde comienza la cabecera Server Name Indication. Los firewalls de inspección profunda (DPI) esperan ver el nombre del dominio en un solo paquete contiguo; al llegar fragmentado, los analizadores pasivos fallan al reconstruir el flujo y permiten el paso de la conexión sin bloquearla.
2. **Inyección de Cabecera Host Falsa en HTTP plano:** Añade una cabecera con espacio adicional que desincroniza las listas de bloqueo de los proveedores de internet.

### 4.4. Centinela AI (`ai_dns_guard.js`)
Un agente de inteligencia y respuesta autónoma escrito en Node.js que supervisa el registro de eventos en tiempo real:
* **Detección de DGA (Domain Generation Algorithms) mediante Entropía de Shannon:**  
  Calcula el nivel de incertidumbre informativa del nombre del dominio:
  $$H(X) = -\sum_{i=1}^{n} P(x_i) \log_2 P(x_i)$$
  Donde $P(x_i)$ es la frecuencia de aparición del caracter $x_i$ en la etiqueta del dominio. Si la entropía supera el umbral crítico ($H(X) > 3.8$) y la longitud es superior a 12 caracteres (típico de familias de ransomware como Locky, CryptoLocker o Necurs), el Centinela inyecta de inmediato una regla de bloqueo dinámico:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Detección de Balizas Periódicas C2:**  
  Rastrea los últimos 10 sellos de tiempo de cada dominio. Si un dominio presenta un intervalo medio $\bar{t} < 30\text{ s}$ y una desviación estándar $\sigma < 400\text{ ms}$, clasifica el patrón como comunicación de baliza automatizada y corta la conexión en 0 ms.

### 4.5. Generador de Ruido Señuelo (`decoy_dns.js`)
* Emite tráfico DNS sintético y aleatorizado hacia más de 40 dominios de alta reputación (universidades internacionales: MIT, Stanford, Oxford, Cambridge; repositorios de ciencia: CERN, ArXiv, Wikipedia, Gutenberg; y estándares de internet: IETF, W3C, IANA, EFF).
* Aplica un algoritmo de **Jitter Dinámico Gaussiano** que varía los intervalos entre 20.000 ms y 55.000 ms, destruyendo cualquier posibilidad de que un observador externo construya un grafo de actividad de usuario o deduzca cuándo el usuario está activo o ausente de su equipo.

### 4.6. Watchdog de Autorreparación (`watchdog.ps1`)
Un proceso supervisor en bucle continuo ejecutado bajo la cuenta `NT AUTHORITY\SYSTEM`:
1. Comprueba cada 15 segundos la receptividad del puerto SOCKS5 de Tor (`127.0.0.1:9050`). Si se detectan 2 fallos consecutivos, reinicia el servicio `tor` de forma forzada.
2. Ejecuta una consulta de prueba viva contra AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Si no obtiene respuesta, reinicia `AdGuardHome`.
3. Vigila activamente el puerto `53 UDP`. Si detecta que `svchost.exe` u otro proceso del sistema ha intentado tomar el puerto 53, neutraliza el proceso infractor y reasegura el socket para AdGuard Home.
4. Mantiene activos los servicios `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` y, si Snort está instalado, supervisa el servicio NSSM `SnortIDS`, el crecimiento/existencia de `C:\Snort\log\alert.ids` y el watcher `Snort_Notify_Watcher`.

### 4.7. IDS Pasivo y Alertas Seguras (`Snort 2.9.x Win64 + Npcap`)
* **Convivencia nativa:** `scripts/setup-snort.ps1` despliega **Snort 2.9.x Win64** en modo pasivo sobre el adaptador físico LAN mediante **Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), coexistiendo sin conflicto con `WinDivert64.sys` (`GoodbyeDPI`) y apartando automáticamente las DLLs WinPcap x86 a `legacy-x86-winpcap-bak\`.
* **55 reglas locales (`config/local.rules`):** Detectan accesos a dominios monitorizados, pings ICMP en LAN, escaneos Nmap (SYN/FIN/XMAS/NULL/Payload), intentos SSH (`:22`) y RDP (`:3389`), fugas DNS (`:53`) / DoT (`:853`), tráfico `mDNS`/`LLMNR`/`NBT-NS` y ataques `WPAD`.
* **Notificaciones `ntfy` DPAPI vía Tor (`scripts/snort-notify.ps1`) y rotación (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` bajo privilegios mínimos (`S-1-5-19`), cifra la URL/topic con DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), sanitiza IPs internas y rota los logs comprimidos en `C:\Snort\log\archive\`. Guía completa en [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11).

---

## 5. La Solución al Secuestro del Puerto 53 en Windows 11 (`ipnathlp.dll`)

### El Diagnóstico Forense
En Windows 11 y Windows 10, cuando se habilitan componentes como **Hyper-V**, **WSL2** o la **Zona de Cobertura Inalámbrica Móvil (Hotspot)**, el sistema operativo genera adaptadores de red virtuales (como `vEthernet (Default Switch)`).

Para brindar conectividad a estos adaptadores virtuales, Windows arranca el servicio **`SharedAccess` (Conexión compartida a Internet / ICS)**. La biblioteca responsable (`C:\Windows\System32\ipnathlp.dll`) contiene un servidor proxy DNS arcaico que se vincula a `0.0.0.0:53 UDP` utilizando la bandera de socket `SO_EXCLUSIVEADDRUSE`.

Esto genera dos problemas catastróficos para cualquier servidor DNS local:
1. **Bloqueo de enlace para AdGuard Home:** AdGuard Home no puede abrir `127.0.0.1:53` ni `0.0.0.0:53` porque Windows le niega el acceso (`WSAEACCES` / Error 10013). AdGuard Home queda relegado a escuchar únicamente en IPv6 (`[::]:53`).
2. **Caída del Navegador (`DNS_PROBE_POSSIBLE`):** Cuando el navegador (Brave, Chrome) envía consultas IPv4, caen en el proxy DNS de `SharedAccess`. Como este componente de Windows no entiende los registros modernos tipo `HTTPS` (Tipo 65) ni la resolución asíncrona de Chromium, las peticiones se cuelgan en silencio, provocando el error `DNS_PROBE_POSSIBLE`.

### La Solución Segura sin Tocar Binarios de Windows (`ipnathlp.dll`)
Mediante el análisis de cadenas del binario `ipnathlp.dll`, se identificó la clave de registro nativa de Windows 11: **`IcsDnsEnabled`**. No se modifica ni renombra `ServiceDll`.

Al aplicar los siguientes comandos en PowerShell elevado, el proxy DNS de Windows se desactiva permanentemente sin afectar archivos protegidos del sistema:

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

Tras aplicar esto, el puerto 53 queda libre al 100% para que AdGuard Home se enlace de forma exclusiva a:
* `127.0.0.1:53` (UDP y TCP)
* `::1:53` (UDP y TCP)

---

## 6. Guía de Despliegue e Instalación Paso a Paso

### Paso 1: Clonar el Repositorio
Abre PowerShell como **Administrador** y clona el proyecto:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Paso 2: Ejecutar el Instalador Automatizado
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
El instalador ejecutará de forma secuencial:
1. Neutralización de `SharedAccess` en el registro (sin alterar `ServiceDll`).
2. Copia de la configuración blindada a `C:\AdGuardHome\AdGuardHome.yaml`.
3. Despliegue de los scripts `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` y `decoy_dns.js`.
4. Vinculación de los adaptadores no-loopback activos hacia `127.0.0.1` (`::1` solo si IPv6 está activo) y cifrado DPAPI de `config\.env`.
5. Registro de las tareas programadas (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) y, si se indica `-IncludeSnort`, integración completa de **Snort IDS** (`scripts\setup-snort.ps1`).
6. Purgado de la caché DNS del sistema (`Clear-DnsClientCache`) y ejecución de las **28 comprobaciones**.

---

## 7. Configuración de Clientes y Navegadores (Brave, Chrome, Firefox)

### Para Navegadores Chromium (Brave, Google Chrome, Microsoft Edge)
1. **Evitar DoH Interno Forzado hacia IPs Numéricas:**  
   Chromium valida estrictamente los certificados SSL cuando se utiliza DNS-over-HTTPS directo. Para que el navegador aproveche al máximo el pipeline Tor de la fortaleza a 0 ms:
   * Ve a: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * En la sección **Usar DNS seguro**, selecciona **"Con tu proveedor de servicios actual"** (o desactívalo para que utilice de forma limpia el resolvedor del sistema operativo `127.0.0.1`).
2. **Encrypted Client Hello (ECH):**  
   Brave y Chrome tienen soporte para ECH. Al estar AdGuard Home resolviendo peticiones HTTPS (registro Tipo 65) con los parámetros del servidor upstream, el navegador negociará ECH automáticamente con sitios compatibles (como Cloudflare y GitHub), cifrando el SNI en el handshake TLS.
3. **Reinicio del Navegador:**  
   Tras la instalación de la fortaleza, es **fundamental** reiniciar el proceso del navegador por completo (`brave://restart` o `chrome://restart`) para vaciar los pools de sockets cacheados en memoria.

---

## 8. Optimización de Rendimiento y Caché Optimista

Una preocupación habitual al enrutar consultas DNS a través de la red Tor es la latencia (150 ms - 400 ms por circuito de 3 saltos). Esta arquitectura resuelve el impacto en la navegación mediante una **estrategia de caché en dos niveles**:

1. **Tamaño de Caché Generoso:** `cache_size: 33554432` (32 Megabytes en RAM, suficiente para retener más de 100.000 nombres de dominio).
2. **Caché Optimista (`cache_optimistic: true`):**  
   Cuando expira el TTL de un dominio ya consultado, AdGuard Home **entrega la respuesta instantánea en 0 ms** al navegador desde la memoria y, en segundo plano, despacha la consulta a través de Tor para renovar el registro. El usuario nunca percibe el retraso del circuito Tor.
3. **TTL Mínimo Forzado (`cache_ttl_min: 300`):**  
   Previene que sitios con TTLs microscópicos (30 segundos) fuercen resoluciones repetidas innecesarias.

---

## 9. Suite de Verificación y Diagnóstico en Vivo

El repositorio incluye la herramienta de comprobación integral `scripts\test_fortress.ps1`. Ejecútala en cualquier momento:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Resultados de Prueba de Referencia:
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

Para validar de forma independiente que no hay fugas, cachés engañosas ni servicios parados (pruebas negativas contra `8.8.8.8`/`853`, `dnssec-failed.org`, IP real Tor, crecimiento en bytes de `alert.ids`, recuperación destructiva `Stop-Service` e integridad SHA-256), consulta **[Verificacion-Cero-Confianza-y-Auditorias](Verificacion-Cero-Confianza-y-Auditorias)**.

---

## 10. Mantenimiento, Copias de Seguridad y Recuperación

### Copia de Seguridad Rápida
Ejecuta en PowerShell para respaldar la configuración y las reglas:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Verificación de Logs en Tiempo Real
* **Log del Watchdog:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log del Centinela AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log del Tráfico Señuelo:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Alertas de Snort IDS y Watcher push:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Matriz de Resolución de Problemas (Troubleshooting)

| Síntoma Observado | Causa Raíz Probable | Solución Inmediata |
| :--- | :--- | :--- |
| El navegador muestra `DNS_PROBE_POSSIBLE` al abrir cualquier web. | El navegador tiene sockets residuales abiertos o `SharedAccess` ha tomado el puerto 53. | 1. Ejecuta `scripts\test_fortress.ps1`.<br/>2. Reinicia el navegador con `brave://restart`.<br/>3. Purga la caché de Windows con `Clear-DnsClientCache`. |
| El puerto SOCKS5 `9050` da error de conexión. | El servicio de Tor se ha detenido o está actualizando sus consensos de red. | Ejecuta `Restart-Service tor -Force` y espera 5 segundos a que establezca los 3 saltos. |
| AdGuard Home no inicia por "puerto en uso". | Otro proceso o servicio de Windows ha intentado abrir el puerto 53. | Ejecuta el paso 1 de `scripts\install_fortress.ps1` para reasignar el puerto exclusivamente a AdGuard Home. |
| Las páginas cargan lentas en el primer acceso tras encender el PC. | La caché de AdGuard Home está fría y Tor está negociando los primeros circuitos DoH. | Normal durante los primeros 60 segundos tras el arranque. Una vez que la caché optimista se llena, las respuestas se entregan en 0 ms. |
| El navegador muestra `ERR_ADDRESS_INVALID` en un servicio concreto (p. ej. `netflix.com`). | Snort es pasivo y no bloquea tráfico; AdGuard Home devuelve `0.0.0.0` vía `filtering.blocked_services.ids` o una regla local. | Revisa `filtering.blocked_services.ids` en `C:\AdGuardHome\AdGuardHome.yaml` (o el panel web) y ejecuta `Clear-DnsClientCache`. |
| `snort.exe -V` o `SnortIDS` falla por DLLs WinPcap x86 o driver Npcap. | El instalador de Snort Win64 deja DLLs x86 en `C:\Snort\bin\`. | Ejecuta `scripts\setup-snort.ps1` (aparta DLLs x86 y antepone `C:\Windows\System32\Npcap` en `PATH` sin tocar `WinDivert`) y valida con `COMPROBAR_SNORT.cmd`. |
| Sin Internet en universidad / portal cautivo o al encender una VPN. | `failsafe-dns.ps1` ve `127.0.0.1:53` vivo (no pasa a emergencia), sobreescribe el DNS de la VPN o bloquea `:53` / NRPT; o `HaGeZi filter_52` / `GoodbyeDPI` / Tor chocan con la red. | Aplica convivencia (`-Profile censorship` + `tor-bridges.ps1` + excepción VPN) o pausa limpia de tareas supervisoras + `failsafe-dns.ps1 -Restore`. Ver [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red). |
| Todo DNS externo da `SERVFAIL` tras arranque o cambio de reloj/hibernación. | Reloj del sistema desfasado (invalida DNSSEC/Tor), perfil `privacy` con UDP `:53` capado o sockets viejos tras Dock/hibernación. | Sincroniza hora (`w32tm /resync /force`), vuelve a `-Profile tor` si estás en red pública, o reinicia `tor` y `AdGuardHome_Fortress_DoHBridge`. |

---

*Manual elaborado y mantenido por [jpscalero](https://github.com/jpscalero). Proyecto protegido bajo licencia de código abierto MIT.*
