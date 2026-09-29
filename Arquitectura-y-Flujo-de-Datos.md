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
    participant Watchdog as 🐕 Watchdog / Centinela
    participant Tor as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert)
    participant Upstream as 🌍 DoH Servidores Neutrales (Suiza / Austria)

    App->>AGH: Consulta DNS UDP (ej. github.com)
    alt Dominio en Caché RAM
        AGH->>Cache: Búsqueda en memoria
        Cache-->>AGH: Registro A/HTTPS válido
        AGH-->>App: Respuesta Instantánea (0 ms)
        Note over AGH,Upstream: Si el TTL expiró, refresca en segundo plano vía Tor
    else Dominio Nuevo (Sin Caché)
        AGH->>Watchdog: Filtro por listas negras y reglas de usuario
        alt Dominio Malicioso / Rastreo
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqueado)
        else Dominio Legítimo
            AGH->>Tor: Encapsula consulta DoH sobre SOCKS5 (127.0.0.1:9050)
            Tor->>GDPI: Paquetes TCP salientes hacia nodos de entrada Tor
            GDPI->>Upstream: Segmentación TCP SNI (elude inspección del ISP)
            Upstream-->>Tor: Respuesta DoH con firma DNSSEC
            Tor-->>AGH: Entrega respuesta por socket SOCKS5
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end
```

---

## 🛡️ Capas Defensivas y Propósito

### 1. Capa de Recepción Local (Socket Binding Explícito)
* **Sockets:** `127.0.0.1:53` y `::1:53` (UDP y TCP).
* **Mutilación EDNS Client Subnet (ECS):** Desactivado de raíz (`edns_client_subnet.enabled: false`). Ningún dato de ubicación geográfica o subred se inyecta en la consulta.
* **Bloqueo AAAA:** Evita fugas por túneles IPv6 no cifrados.

### 2. Capa de Inspección Heurística e IA
* Supervisión en tiempo real mediante `ai_dns_guard.js`.
* Análisis de varianza temporal para detectar balizas de troyanos.
* Detección de entropía para neutralizar DGA (*Domain Generation Algorithms*).

### 3. Capa de Evasión a Nivel de Kernel (GoodbyeDPI)
* Mediante el driver `WinDivert.sys`, segmenta el primer paquete TCP que contiene la cabecera SNI (*Server Name Indication*).
* Los sistemas DPI de censura pasiva del ISP son incapaces de reconstruir el paquete fragmentado y permiten la conexión.

### 4. Capa de Anonimización en 3 Saltos (Red Tor)
* Cada conexión DoH enviada a los resolutores neutrales se enruta a través de tres nodos Tor:
  1. **Guard Node:** Conoce tu IP, pero no sabe qué consultas ni a dónde vas.
  2. **Middle Relay:** Solo conoce al Guard y al Exit.
  3. **Exit Node:** Entrega la petición DoH al servidor neutral en Suiza/Austria. Conoce la petición, pero no sabe quién eres tú.
