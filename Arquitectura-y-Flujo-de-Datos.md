# 🏛️ Arquitectura y Flujo de Datos

Esta sección desglosa minuciosamente el ciclo de vida de una consulta DNS y cómo los paquetes de red atraviesan cada una de las capas defensivas de la fortaleza.

---

## 🔄 Ciclo de Vida de una Petición DNS

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplicación / Navegador
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ RAM Optimistic Cache
    participant AI as 🤖 Centinela AI (Gemini 3.5)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert Kernel)
    participant TorExit as 🌐 Nodos de Salida Tor
    participant Upstream as 🌍 DoH Servidores Neutrales (Suiza / Austria)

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
            AGH->>TorSocks: Encapsula consulta DoH sobre SOCKS5 (Puerto 9050)
            TorSocks->>GDPI: Flujo TCP local hacia Guard Nodes de Tor
            GDPI->>TorExit: Evasión de DPI en kernel (fragmentación SNI / TCP)
            TorExit->>Upstream: Entrega consulta cifrada DoH en Suiza/Austria
            Upstream-->>TorExit: Respuesta DoH con firma DNSSEC
            TorExit-->>TorSocks: Retorna por el circuito de 3 saltos
            TorSocks-->>AGH: Entrega respuesta por socket SOCKS5
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end
```

---

## 🛡️ Capas Defensivas y Propósito

### 1. Capa de Recepción Local (Socket Binding Explícito)
* **Sockets:** `127.0.0.1:53` y `::1:53` (UDP y TCP) más la IPv4 local de la interfaz activa.
* **Mutilación EDNS Client Subnet (ECS):** Desactivado de raíz (`edns_client_subnet.enabled: false`). Ningún dato de ubicación geográfica o subred del cliente se inyecta en la consulta.
* **Bloqueo AAAA:** Evita fugas de tráfico por túneles IPv6 no cifrados.
* **Sincronización Dinámica de Red:** El Watchdog detecta automáticamente cambios de IP en Wi-Fi o DHCP y reconfigura los puertos de enlace para garantizar disponibilidad ininterrumpida.

### 2. Capa de Inspección Heurística e IA (Centinela v2.1)
* Supervisión en tiempo real mediante `ai_dns_guard.js`.
* Análisis de varianza temporal para detectar balizas de troyanos (C2 Beaconing).
* Detección de entropía en el dominio registrable (*Apex Domain*) para neutralizar DGA sin falsos positivos en plataformas cloud.
* Validación contextual mediante llamadas a la API de Google Gemini.

### 3. Capa de Evasión a Nivel de Kernel (GoodbyeDPI)
* Mediante el driver `WinDivert.sys`, segmenta los paquetes TCP salientes hacia los *Guard Nodes* de Tor que contienen la cabecera SNI (*Server Name Indication*).
* Los sistemas DPI de censura pasiva del ISP son incapaces de reconstruir el paquete fragmentado y permiten la conexión.

### 4. Capa de Anonimización en 3 Saltos (Red Tor)
* Toda petición upstream viaja obligatoriamente a través del túnel `socks5://127.0.0.1:9050`.
* **Aislamiento de Flujo:** Con las directivas `IsolateDestAddr IsolateDestPort`, cada resolvedor DoH utiliza un circuito Tor independiente.
* **Resolución Nativa de Servicios Ocultos:** Las consultas hacia dominios `.onion` son redirigidas a `127.0.0.1:5350`, donde Tor genera dinámicamente un mapeo de IP virtual en la subred `10.192.0.0/10` gracias a `AutomapHostsOnResolve 1`.
* **Zero Disk Writes:** La directiva `AvoidDiskWrites 1` evita que Tor registre actividad en disco, maximizando la resistencia ante análisis forenses.
