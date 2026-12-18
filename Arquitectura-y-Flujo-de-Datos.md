# 🏛️ Arquitectura y Flujo de Datos

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Actualizado v2.2.10 (2026-12-18):** `snort-notify.ps1` fail-closed vía Tor, failsafe con sonda UDP real tolerante (6,5 s + reintentos), 55 reglas Snort, mutex watchdog/`Snort_Health` y defensa en profundidad con verificación SHA-256 en el instalador. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Esta sección desglosa minuciosamente el ciclo de vida de una consulta DNS y cómo los paquetes de red atraviesan cada una de las capas defensivas de la fortaleza.

---

## 🔄 Ciclo de Vida de una Petición DNS

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplicación / Navegador
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ RAM Optimistic Cache
    participant AI as 🤖 Centinela AI (Gemini vía Tor)
    participant Bridge as 🔐 Puente DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nodos de Salida Tor
    participant Upstream as 🌍 DoH Neutrales (Quad9 / Cloudflare)

    App->>AGH: Consulta DNS UDP (ej. github.com o servicio.onion)
    alt Dominio .onion (Servicio Oculto Dark Web)
        AGH->>TorDNS: Enruta consulta hacia 127.0.0.1:5350
        TorDNS-->>AGH: Devuelve IP virtual sintética (10.192.0.0/10)
        AGH-->>App: Entrega IP virtual mapeada para navegación anónima
    else Dominio en Caché RAM
        AGH->>Cache: Búsqueda en memoria
        Cache-->>AGH: Registro A/HTTPS válido
        AGH-->>App: Respuesta Instantánea (0 ms)
        Note over AGH,Upstream: Si el TTL expiró, refresca en segundo plano vía Tor
    else Dominio Nuevo (Sin Caché)
        AGH->>AI: Inspección heurística y filtrado por listas negras
        alt Dominio Malicioso / DGA / Telemetría
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqueado)
        else Dominio Legítimo
            AGH->>Bridge: Consulta DoH local o Unbound recursivo (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flujo TCP local hacia Guard Nodes de Tor
            GDPI->>TorExit: Evasión de DPI en kernel (fragmentación SNI / TCP)
            TorExit->>Upstream: Entrega consulta cifrada DoH
            Upstream-->>TorExit: Respuesta DoH con firma DNSSEC
            TorExit-->>TorSocks: Retorna por el circuito de 3 saltos
            TorSocks-->>Bridge: Respuesta verificada
            Bridge-->>AGH: Devuelve respuesta limpia
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end

    Note over GDPI,Snort: Capa pasiva Npcap (sin interferir con WinDivert ni puerto 53)
    Snort-->>Snort: Detecta escaneos Nmap, SSH/RDP, WPAD y fugas :53/:853
    Snort->>TorSocks: Envía alertas ntfy DPAPI sanitizadas (snort-notify.ps1)
```

---

## 🛡️ Capas Defensivas y Propósito

### 1. Capa de Recepción Local (Socket Binding Explícito)
* **Sockets:** `127.0.0.1:53` y `::1:53` (UDP y TCP) más la IPv4 local de la interfaz activa.
* **Mutilación EDNS Client Subnet (ECS):** Desactivado de raíz (`edns_client_subnet.enabled: false`). Ningún dato de ubicación geográfica o subred del cliente se inyecta en la consulta.
* **Bloqueo AAAA:** Evita fugas de tráfico por túneles IPv6 no cifrados.
* **Sincronización Dinámica de Red:** El Watchdog detecta automáticamente cambios de IP en Wi-Fi o DHCP y reconfigura los puertos de enlace para garantizar disponibilidad ininterrumpida.

### 2. Capa de Inspección Heurística e IA (`ai_dns_guard.js`)
* Supervisión en tiempo real mediante `ai_dns_guard.js`.
* Análisis de varianza temporal para detectar balizas de troyanos (C2 Beaconing).
* Detección de entropía en el dominio registrable (*Apex Domain*) para neutralizar DGA sin falsos positivos en plataformas cloud.
* Validación contextual mediante llamadas a la API de Google Gemini enrutadas por Tor SOCKS5 (`AI_USE_TOR=1`, *fail-closed*).

### 3. Capa de Evasión a Nivel de Kernel (GoodbyeDPI)
* Mediante el driver `WinDivert.sys`, segmenta los paquetes TCP salientes hacia los *Guard Nodes* de Tor que contienen la cabecera SNI (*Server Name Indication*).
* Los sistemas DPI de censura pasiva del ISP son incapaces de reconstruir el paquete fragmentado y permiten la conexión.

### 4. Capa de Transporte Cifrado, Evasión y Anonimización (`doh-tor-bridge.js`, Unbound y Tor)
* Toda petición upstream viaja por defecto a través del puente local **DoH/Tor (`127.0.0.1:5336`)** sobre `socks5://127.0.0.1:9050`, sin `User-Agent` único, con **EDNS0 Padding RFC 8467** (bloques de 128 bytes) y rotación de credenciales SOCKS5 cada 10 minutos (`IsolateSOCKSAuth`). Opcionalmente, el perfil `privacy` delega la recursión a **Unbound (`127.0.0.1:5335`)**.
* **Aislamiento de Flujo y ControlPort autenticado:** Con `IsolateDestAddr IsolateDestPort` y `CookieAuthentication 1` en `ControlPort 9051`, cada resolvedor DoH utiliza un circuito Tor independiente y las consultas de control locales quedan restringidas.
* **Resolución Nativa de Servicios Ocultos:** Las consultas hacia dominios `.onion` son redirigidas a `127.0.0.1:5350`, donde Tor genera dinámicamente un mapeo de IP virtual en la subred `10.192.0.0/10` gracias a `AutomapHostsOnResolve 1`.
* **Zero Disk Writes:** La directiva `AvoidDiskWrites 1` evita que Tor registre actividad en disco, maximizando la resistencia ante análisis forenses.

### 5. Capa Pasiva IDS y Push Seguro (`Snort 2.9.x Win64`)
* Servicio NSSM `SnortIDS` en modo pasivo sobre el adaptador LAN físico mediante **Npcap** (`checksum_mode: none`), conviviendo con `WinDivert64.sys` sin interferir en el puerto `53`.
* Evalúa **55 reglas locales** (`config/local.rules`, `SID 1000001`–`1000112`: dominios monitorizados, pings ICMP LAN, escaneos Nmap, SSH `:22`, RDP `:3389`, fugas DNS `:53` / DoT `:853`, mDNS/LLMNR/NBT-NS y ataques WPAD).
* `scripts/snort-notify.ps1` vigila `C:\Snort\log\alert.ids` bajo cuenta `SERVICIO LOCAL` (`S-1-5-19`), cifra la URL/topic `ntfy` de alta entropía con **DPAPI (`LocalMachine`)**, sanitiza IPs internas y despacha notificaciones rate-limited vía Tor SOCKS5.

### 6. Capa Anti-Tampering, Watchdog y Analizador (`v2.2.x`)
* **Secretos DPAPI y manifiesto:** `protect-env-secrets.ps1` cifra las claves sensibles de `config/.env`; `integrity-check.ps1` verifica hashes SHA-256 y firmas Authenticode.
* **Supervisión multinivel:** `watchdog.ps1`, `watchdog-guard.ps1` y `fortress-analyzer.ps1` (ciclo de 1 minuto con rotación automática y comprobación de `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Firewall:** Bloqueo explícito de DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) e IPs públicas DoH (`443`), coordinado con Linux `nftables-fortress.sh`.

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
