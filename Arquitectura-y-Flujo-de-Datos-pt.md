# Arquitetura 🏛️ e fluxo de dados

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Actualizado v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-closed via Tor, Failsecure with real tolerated UDP probe (6,5 s + reattempts), 55 regras Snort, mutex watch dog / `Snort_Health` and in-profundly defense with SHA-256 check at the installer. [Línguas](Idiomas-pt) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


A Seção denota cuidadosamente o ciclo de vida de uma consulta DNS e como os pacotes de rede cruzam cada uma das camadas defensivas da fortaleza.

---

## 🔄 A ciclo de vida de pedido de DNS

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

## 🛡️ Capas de defesa e finalidade

### 1. Unidade de Recepção Local (Explícito de ligação ao soquete)
* Meias **:** `127.0.0.1:53` e `::1:53` (UDP e TCP) mais IPv4 local da interface ativa.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (`edns_client_subnet.enabled: false`). Nenhum dado sobre a localização geográfica ou subrede do cliente é injetado na consulta.
* Bloqueio **AAAA:** evita vazamentos de tráfego através de túneis IPv6 não criptografados.
* Sincronização dinâmica da rede **:** O Watchdog detecta automaticamente alterações de IP no WiFi ou DHCP e reconfigura as portas de ligação para garantir a disponibilidade contínua.

### 2. Camada de Inspeção Heurística e IA (`ai_dns_guard.js`)
* Monitoramento em tempo real usando `ai_dns_guard.js`.
* Análise de variância temporária para detectar faróis de Tróia (C2 Beatoning).
* Detecção de entropia no domínio registrado (*Apex Domain*) para neutralizar a DGA sem falsos positivos em plataformas de nuvem.
* Validação de Contexto usando chamadas telefônicas para a API Gemini do Google roteado por Tor SOCKS5 (`AI_USE_TOR=1`, *falhou-fechado*).

### 3. Camada de Evasão de Nível do Kernel (GoodbyeDPI)
* Usando o driver `WinDivert.sys`, selecione os pacotes TCP de saída para *Guard Nodes* (*Server Name*).
* Os sistemas passivos de censura IPS do IPS são incapazes de reconstruir o pacote fragmentado e permitir a conexão.

### 4. Enchimento, evacuação e camada de transporte anónima (`doh-tor-bridge.js`, Unbound e Tor)
* Qualquer pedido a montante viaja por padrão através da ponte local **DoH / Tor (`127.0.0.1:5336`)** para `socks5://127.0.0.1:9050`, sem `User-Agent` exclusivo, com **EDNS0 batendo RFC 8467** (128 blocos de byt) e SOCKS5 rotação credenciais a cada 10 minutos (`IsolateSOCKSAuth`). Opcional, o perfil `privacy` delega o recurso à **Unbound (`127.0.0.1:5335`)**.
* **Flow and Control Isolation autenticado:** com `IsolateDestAddr IsolateDestPort` e `CookieAuthentication 1` no `ControlPort 9051`, cada solucionador DoH utiliza um circuito Tor independente e as consultas de monitoramento local são restritas.
* **Resolução de Serviços Ocultos Nativos:** Consultas para domínios `.onion` são redirecionadas para `127.0.0.1:5350`, onde Tor gera dinamicamente um mapeamento IP virtual na subrede `10.192.0.0/10` com `AutomapHostsOnResolve 1`.
* **Zero Disco Grava:** A diretiva `AvoidDiskWrites 1` impede Tor de registrar atividade de disco, maximizando a resistência à análise forense.

### 5. Capa de empurrão adequada e segura (`Snort 2.9.x Win64`)
* NSSM `SnortIDS` serviço com modo passivo e com **Npcap** (`checksum_mode: none`) e com `WinDivert64.sys` sem interferir com `53` porta.
* Evalúa **55 regras locais** (`config/local.rules`, `SID 1000001` – `1000112`: domínios de monitoramento, ICMP LAN pings, Nmap scans, SSH `:22` RDP `:3389` DNS vazando `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS e ataques WPAD).
* `scripts/snort-notify.ps1` monitora `C:\Snort\log\alert.ids` sob conta `SERVICIO LOCAL` (`S-1-5-19`), figura URL de alta entropia / tópico `ntfy` com **DPAPI (`LocalMachine`)**, ips internos sanitiza e notificações limitadas por taxa de emissão via Tor SOCKS5.

### 6. Capa anti-tampão, cão de guarda e analisador (`v2.2.x`)
* **Secret DPAPI e colector:** `protect-env-secrets.ps1` figura as chaves sensíveis para `config/.env` `integrity-check.ps1` verifica assinaturas SHA-256 e Authenticode.
* Monitorização multinível **:** `watchdog.ps1`, `watchdog-guard.ps1` e `fortress-analyzer.ps1` (1 ciclo de minutos com rotação automática e verificação de `SnortIDS` + `alert.ids`).
* **Anti- Bypass PAM / Firewall:** bloqueio explícito de DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) e Ips DoH (`443`), coordenado com Linux `nftables-fortress.sh`.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
