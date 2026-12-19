# 🛡️ Manual Mestre da Fortaleza DNS: AdGuard Home + Tor + Anti- DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Actualizado v2.2.10 (2026-12-18):** instalador verificado SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` Failsecure com sonda UDP real, 55 Snort + `GESTOR_SNORT.cmd` regras, segredos sem CLI e 12 línguas. · [Línguas](Idiomas-pt) · [Guia de Instalação](Guia-de-Instalacion-pt)


> Guia Técnico de Referência e Operação 
> **Projeto:** `adguardhome-tor-dns-fortress`
> **Autor:** [Jpscalero](https://github.com/jpscalero)
> **Ambiente de referência:** Windows 11 / 10 Pro / Enterprise (x64)
> **Licença:** MIT

---

## Índice 📑
1. [Visão Geral e Filosofia do Design](#1-visão-geral-e-filosofia-do-design)
2. [Ameaça e Modelo de Vetor Mitigação](#2-ameaça-mitigada-e-modelo-vetor)
3. Metodologia [e Diagrama de Arquitetura Multicamadas](#3-metodologia-e-diagrama-de-arquitetura-multicapa)
4. [Análise profunda dos componentes](#4-análise-profunda-dos-componentes)
   * 4.1. Motor Principal AdGuard Home
   * 4.2. Finger Tor (SOCKS5 + DNS.ion)
   * 4.3. Motor de Evasão Anti-DPI (GoodbyeDPI / WinDivert)
   * 4.4. Centeio (`ai_dns_guard.js`)
   * 4.5. Gerador de ruído (`decoy_dns.js`)
   * 4.6. Cão de guarda de auto-reparação (`watchdog.ps1`)
   * 4.7. IRS Responsabilidades e Alertas de Segurança (`Snort 2.9.x Win64 + Npcap`)
5. [A solução para o sequestro da porta 53 no Windows 11 (`ipnathlp.dll`)](#5-a-aposentadoria-da-porta-53-no-windows-11-ipnathlpdll)
6. Guia de implantação e implantação [passo a passo](#6-guia-de-implantação-e-instalação-passo-a-passo)
7. Configuração do Cliente e Navegação [(Brave, Chrome, Firefox)](#7-configuração-de-cliente-e-navegação-brave-chrome-firefox)
8. [Performance e Caché Optimist](#8-desempenho-e-otimização-de-optimistas-caché)
9. Suíte de verificação e diagnóstico [Vivo](#9-conjunto-de-verificação-e-diagnóstico-de-vírus)
10. [Manutenção, Cópias de Segurança e Recuperação](#10-cópias-de-manutenção-segurança-e-recuperação)
11. [Problem Resolution Matrix (Troubleshooting)](#11-matrix-de-resolução-de-problemas-troublehooting)

---

## 1. Visão geral e Filosofia do Design

O sistema **AdGuard Home + Tor DNS Privacy Fortress**é uma estação de defesa perimetral local projetada para transformar qualquer estação de trabalho Windows em um nó com imunidade**de vigilância em massa**,**zero telemetria vazada**,**Preenchimento de censura total por IAPA**e**proteção proativa contra ameaças através da inteligência artificial**.

Ao contrário das configurações tradicionais do DNS, onde as solicitações são delegadas cegamente aos tomadores de decisão públicos de grandes corporações (Cloudflare, Google) ou ao próprio operador de telecomunicações (IAPA):
* **Zero Trust na Operadora:** A IAPA só olha para TCP / UDP tráfego indistinguível e criptografado para a rede Tor. Não é possível ler quais nomes de domínio consultas, a que horas e quantas vezes.
* **Zero Adaptado ao Resolver Upstream: Os servidores DNS finais** (Quad9, Cloudfrare ou resolução recursiva usando Unbound) recebem solicitações que emergem de nós de saída Tor remotos ou isolados por circuito. Ninguém sabe o teu verdadeiro endereço IP.
* **Zero Fugas por Methates (ECS):** O cabeçalho *EDNS Customer Subnet* (ECS) está completamente mutilado. A sua sub-rede nunca foi incluída na consulta.
* Resiliência extrema **em 0 ms:** Graças a um cache otimista na memória RAM (32 MB / > 100.000 logs), os usuários navegam em velocidade instantânea (0 ms) em consultas repetidas enquanto a fortaleza atualiza os logs em segundo plano.

---

## 2. Ameaça Mitigada e Modelo Vetor

| Vetor de Ameaça | Mecanismo de Ataque Tradicional | Mitigação aplicada no forte |
| :--- | :--- | :--- |
| **IAPA Spieling / retenção de dados**| Registro passivo de consultas DNS UDP texto plano (porto 53) e metadados de navegação. |**Túnel Tor SOCKS5**: As consultas DoH viajam por 3 saltos ionizados. Para a SIP, o tráfego DNS local não existe. |
| **Deep Package Inspection (DPI)** | Análise Estado ou ISP do SNI (*Server Name Indication*) e sequestro de RST. | **GoodbyeDPI + WinDivert**: Fragmentação TCP ao nível do kernel, inclinação de pacotes SYN / ACK e falsificação de cabeçalho host. |
| **Adaptado pela Correlação de Tráfego**| Modelos estatísticos de cronometragem que associam atividade de rede com identidade pessoal. |**Decoy DNS Whitewashing**: Geração contínua de ruído DNS assintomática para fontes acadêmicas com *jitter* randomizada de 20 a 55 segundos. |
| **Malware DGA e mau DNS Tunes**| Troyans que geram domínios aleatórios de alta ordem para saltar listas negras. |**Sentinel AI (Entropia de Shannon)**: Detecção heurística de domínios DGA com $H (X) > $3,8 e banimento preventivo instantâneo com `NXDOMAIN`. |
| **Balizas C2 (Comando e Controle)** | implantes de malware que emitem balizas *regulares* em intervalos de tempo regulares. | **Sentinel AI (Análise de Variância Temporária)**: Cálculo do desvio padrão ($\ sigma < 400\ texto {ms} $) em intervalos de consulta. |
| **Porto 53 sequestro pelo Windows 11**| O serviço `SharedAccess` (ICS / Hyper-V) bloqueia a porta 53 para AdGuard Home. |**Injection in `IcsDnsEnabled = 0`** Record: Desactivação do proxy DNS no `ipnathlp.dll` e atribuição explícita do socket. |
| **Faking and Faking**| Respostas DNS fraudulentas (DNS Spoofing / man-in-the-Middle). |**DNSSEC Fechado + Paralelo DoH**: Validação criptográfica da Resolução Competitiva RRSIG e Multijurisdicional |

---

## 3. Metodologia e Diagrama de Arquitetura Multicapa

```mermaid
flowchart TD
    subgraph Host ["💻 Host local (Windows 11)"]
        Browser["🌐 Navegador (Brave / Chrome / Firefox)"]
        Decoy["🎲 Ruído DNS de engodo (decoy_dns.js)"]
        Apps["📦 Aplicações do sistema"]

        Browser -->|Pedido UDP/TCP 0 ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Jitter do tráfego de engodo 20-55 s| AGH
        Apps -->|Pedido UDP/TCP 0 ms| AGH

        subgraph LocalDefense ["🧠 Módulos de defesa local"]
            Centinela["🤖 Sentinela IA (ai_dns_guard.js)<br/>• Entropia DGA de Shannon<br/>• Deteção de beacons C2<br/>• Injeção de regras NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Varrimentos Nmap, SSH, RDP<br/>• Fugas DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Watchdog autorreparador (watchdog.ps1)<br/>• Monitorização de serviços (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitragem da porta 53"]
            Cache["⚡ Cache RAM otimista<br/>• 32 MB de RAM (~100k registos)<br/>• TTL otimista 1 min - 24 h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Monitoriza e repara automaticamente| AGH
        Watchdog -.->|Monitoriza e repara automaticamente| TorProxy
        Watchdog -.->|Monitoriza e repara automaticamente| GDPI
        Watchdog -.->|Monitoriza e repara automaticamente| Snort
        Snort -->|Avisos DPAPI via SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Camada anti-inspeção (espaço do kernel)"]
        GDPI["⚡ GoodbyeDPI (WinDivert64.sys)<br/>• Segmentação TCP de pacotes SNI<br/>• Cabeçalho Host falso<br/>• Ofuscação SNI"]
    end

    subgraph AnonymityLayer ["🧅 Camada de anonimização (rede Tor)"]
        DoHBridge["🔌 Ponte DoH/Tor (127.0.0.1:5336)"]
        TorProxy["🧅 Gateway Tor SOCKS5 (127.0.0.1:9050)"]
        OnionDNS["🧅 Resolvedor DNS nativo Tor (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Rede externa (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primário + Cloudflare reserva via Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare)<br/>• EDNS0 Padding + DNSSEC validado"]
        OnionNet["🧅 Rede Tor (serviços ocultos .onion)"]
    end

    AGH -->|Loopback DNS 5336| DoHBridge
    DoHBridge -->|SOCKS5 9050| TorProxy
    AGH -->|Pedidos .onion| OnionDNS
    TorProxy -->|Túnel encriptado de 3 saltos| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Análise profunda dos componentes

### 4.1. Motor Principal AdGuard Home
AdGuard Home atua como o cérebro coordenador da arquitetura:
* Perfil padrão **(`tor`) + Perfis comutáveis:** AdGuard Home resolve contra ponte `127.0.0.1:5336` local (`doh-tor-bridge.js`, HTTP / 2 acima Tor SOCKS5 para primário Quad9 e CloudFlare backup com *EDNS0 batendo* RFC 8467 e validação DNSSEC). Opcional, `scripts/apply-dns-profile.ps1 -Profile privacy` altera o seu próprio recursor **Unbound** (`127.0.0.1:5335`).
* **Methodates Milling EDNS:** com `edns_client_subnet.enabled = false`, a informação geográfica do usuário nunca viaja para o montante.
* bloqueio **Active AAAA (`aaaa_disabled: true`):** Em sistemas onde a conectividade IPv6 é executada de forma inconsistente pela IAPA ou VPN, desativar respostas AAAA neutraliza vazamentos de DNS no IPv6 (*IPv6 Leak*).
* **Bloqueio de TLDS de alto risco:** Eles são automaticamente recusados pelos domínios `$deny` completados no `.zip` e `.mov` para impedir *autografar phishing* e executar arquivos maliciosos.

### 4.2. Ponte DoH sobre Tor (SOCKS5 + DNS.ion)
* **Porque não? `http_proxy` diretamente para DNS:**Em AdGuard Home `http_proxy: socks5://127.0.0.1:9050` cobre apenas o cliente de gerenciamento HTTP (download de listas / atualizações); `dnsproxy` não suporta `socks5://` como DNS ascendente. É por isso que todas as consultas padrão viajar por**`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** com rotação `IsolateSOCKSAuth`.
* **Resolução de Domínio Nativo `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Qualquer tentativa de resolução de serviço oculto `.onion` é direta e exclusivamente direcionada para a solução interna de Tor na porta `5350`, permitindo acesso transparente aos serviços de rede iônica de aplicações suportadas.

### 4.3. Motor de Evasão Anti-DPI (GoodbyeDPI / WinDivert)
O GoodbyeDPI é executado ao nível do kernel usando o controlador `WinDivert.sys`. Visa interceptar e modificar o tráfego de saída antes de tocar no cartão de rede físico:
1. Segmentação do pacote **SSI:** Divida o pacote TLS Clientello inicial em duas partes no limite exato onde o cabeçalho Indicação de Nome do Servidor começa. Os firewalls de monitoramento profundo (DPI) esperam ver o nome de domínio em um único pacote contíguo. Quando eles ficam fragmentados, analistas passivos não conseguem reconstruir o fluxo e permitem que a conexão passe sem bloqueá-los.
2. **Injeção de Cabeça Falsa do Host em HTTP plano:** adiciona um cabeçalho com espaço adicional que denota as listas de bloqueio de provedores de internet.

### 4.4. Centeio (`ai_dns_guard.js`)
Um agente independente de inteligência e resposta escrito em Node.js que monitora o registro de eventos em tempo real:
* Detecção **de DGA (Algoritmos de Geração de Domínio) utilizando a Entropia de Shannon:**
Calcula o nível de incerteza da informação do nome do domínio:
$H (X) = -\ soma   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $
Onde $P (x   i) $é a frequência de caracteres de $x   i $no label de domínio. Se a entropia exceder o limiar crítico ($H (X) > 3,8) e o comprimento for superior a 12 caracteres (típico das famílias Ransomware como Locky, CryptoLocker ou Necurs), o Sentinel injeta imediatamente uma regra de bloqueio dinâmica:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Detecção de luzes periódicas C2:**
Acompanhe os últimos 10 selos de tempo para cada domínio. Se um domínio tem um intervalo médio de $\ bar {t} < 30\ text {s} $e um desvio padrão de $\ sigma < 400\ text {ms} $, ele classifica o padrão como uma comunicação de farol automatizada e corta a conexão por 0 ms.

### 4.5. Gerador de ruído (`decoy_dns.js`)
* Emite tráfego DNS sintético e randomizado para mais de 40 domínios de alta reputação (universidades internacionais: MIT, Stanford, Oxford, Cambridge Science repositórios: CERN, ArXiv, Wikipedia, Gutenberg e padrões de Internet: IETF, W3C, IANA, EFF).
* Ele usa um algoritmo de **Jitter Dynamic Gaussian** que varia de 20.000 ms a 55.000 ms, destruindo qualquer possibilidade de que um observador externo construa um gráfico de atividade do usuário ou deduza quando o usuário está ativo ou ausente de seu computador.

### 4.6. Cão de guarda de auto-reparação (`watchdog.ps1`)
Um processo contínuo de monitoramento de loop executado na conta `NT AUTHORITY\SYSTEM`:
1. Verifique a cada 15 segundos a receptividade da porta SOCKS5 de Tor (`127.0.0.1:9050`). Se forem encontrados 2 julgamentos consecutivos, reinicie o serviço `tor` com força.
2. Ele dirige uma consulta experimental viva com AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Se não obtiveres resposta, repõe o `AdGuardHome`.
3. Monitorização ativa da porta `53 UDP`. Se você notar que `svchost.exe` ou outro processo de sistema tem tentado tomar a porta 53, neutraliza o processo infran e ressuscita o soquete para AdGuard Home.
4. Mantém o `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` e, se Snort estiver instalado, monitora o serviço `SnortIDS` NSSM, o crescimento / existência do `C:\Snort\log\alert.ids` e o relógio do `Snort_Notify_Watcher`.

### 4.7. IRS Responsabilidades e Alertas de Segurança (`Snort 2.9.x Win64 + Npcap`)
* **Parceria nativa:**`scripts/setup-snort.ps1` implementa**Snort 2.9.x Win64**em modo passivo sobre o adaptador físico da LAN por**Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), coexistindo sem conflito com `WinDivert64.sys` (`GoodbyeDPI`) e com um desvio automático do Winpchap x86 para `legacy-x86-winpcap-bak\`.
* **55 regras locais (`config/local.rules`):** Eles detectam acesso a domínios monitorados, Pings CRI na LAN, Nmap scans (SYN / FIN / XMAS / NULL / Payload), tentativas de SSH (`:22`) e RDP (`:3389`), vazamento de DNS (`:53`) / DoT (`:853`), tráfego `mDNS` / `LLMNR` / `NBT-NS` e ataques `WPAD`.
* Notificações **`ntfy` DPAPI via Tor (`scripts/snort-notify.ps1`) e rotação (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` sob privilégios mínimos (`S-1-5-19`), figurar o URL / tópico com DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), higieniza ips internos e gira o login comprimido em `C:\Snort\log\archive\`. Um guia completo para [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-pt).

---

## 5. A aposentadoria da porta 53 no Windows 11 (`ipnathlp.dll`)

### Diagnóstico Forense
No Windows 11 e Windows 10, enquanto habilita componentes como **Hyper-V**,**WSL2**e**Mobile Wireless Coverage Zone (Hotspot)**, o sistema operacional gera adaptadores de rede virtuais (como `vEthernet (Default Switch)`).

Para fornecer conectividade a esses adaptadores virtuais, o Windows inicia o serviço **`SharedAccess` (**). A biblioteca responsável (`C:\Windows\System32\ipnathlp.dll`) contém um servidor DNS proxy arcaico que se conecta ao `0.0.0.0:53 UDP` usando a bandeira do soquete `SO_EXCLUSIVEADDRUSE`.

Isso cria dois problemas catastróficos para qualquer servidor DNS local:
1. Bloco de ligação **para AdGuard Home:** AdGuard Home não pode abrir `127.0.0.1:53` e `0.0.0.0:53` porque o Windows nega o acesso (`WSAEACCES` / Erro 10013). AdGuard Home permanece relegado apenas para ouvir no IPv6 (`[::]:53`).
2. **Navegação caindo (`DNS_PROBE_POSSIBLE`):** Quando o navegador (Brave, Chrome) envia consultas IPv4, eles caem no proxy DNS do `SharedAccess`. Como este componente do Windows não entende o `HTTPS` moderno (Tipo 65) e a resolução assíncrona do Chromium, as solicitações são suspensas silenciosamente, levando ao erro do `DNS_PROBE_POSSIBLE`.

### Os binários da solução Secure Without Touch Windows (`ipnathlp.dll`)
Usando a análise de strings binárias `ipnathlp.dll`, foi identificada a chave de registro nativa do Windows 11: **`IcsDnsEnabled`**. `ServiceDll` não é modificado ou anombra.

Ao aplicar os seguintes comandos ao PowerShell alto, o proxy do Windows DNS será permanentemente desativado sem afetar arquivos protegidos pelo sistema:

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

Depois de aplicar isso, a porta 53 é livre para 100% para que AdGuard Home irá ligar exclusivamente a:
* `127.0.0.1:53` (UDP e TCP)
* `::1:53` (UDP e TCP)

---

## 6. Guia de implantação e instalação passo a passo

### Passo 1: Repositório de Clonagem
Abra PowerShell como Administrador  e projeto clone:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Passo 2: Executar instalação automatizada
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
O instalador deve funcionar em conformidade:
1. Neutralização do `SharedAccess` no registo (sem alterar o `ServiceDll`).
2. Cópia de uma configuração blindada do `C:\AdGuardHome\AdGuardHome.yaml`.
3. Implantação de scripts `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` e `decoy_dns.js`.
4. Ligação de adaptadores ativados sem loopback para `127.0.0.1` (`::1` somente se IPv6 for ativado) e cifrar DPAPI de `config\.env`.
5. Registo de tarefas programadas (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) e, se o `-IncludeSnort` indicar, integração completa do **Snort ids** (`scripts\setup-snort.ps1`).
6. Sistema comprado cache DNS (`Clear-DnsClientCache`) e execução de verificações **28**.

---

## 7. Configuração de Cliente e Navegação (Brave, Chrome, Firefox)

### Para Navegadores de Chromium (Brave, Google Chrome, Microsoft Edge)
1. **Evite DoH Internamente Forçado a IPS Numérica:**
O Chromium valida rigorosamente os certificados SSL ao usar diretamente o DNS-Over-HTTPS. Para fazer o melhor uso do gasoduto Tor da fortaleza em 0 ms:
   * Ir para: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * Em **usando**Seção DNS segura, selecione**"com seu provedor de serviço atual"** (ou remova-o para uso claro do `127.0.0.1` OS).
2. **Cliente criptografado Olá (ECH):**
Brave e Chrome têm suporte ECH. Seguindo a resolução do AdGuard Home de solicitações HTTPS (Tipo 65) com parâmetros de servidor upstream, o navegador irá negociar automaticamente ECH com sites suportados (como CloudFlare e GitHub), cifrar o SNI no aperto de mão TLS.
3. **Relaunch do Navegador:**
Após a instalação da fortaleza, é **fundamental** para redefinir todo o processo de navegador (`brave://restart` ou `chrome://restart`) para esvaziar as ferramentas de sockets com cliques de memória.

---

## 8. Desempenho e otimização de Optimistas Caché

Uma preocupação comum com as consultas de DNS em toda a rede Tor é a latência (150 ms - 400 ms por 3 circuito de salto). Essa arquitetura resolve o impacto na navegação usando uma estratégia de cache **em dois níveis**:

1. **Tamanho da Cache Generosa:** `cache_size: 33554432` (32 Megabytes em RAM, suficiente para reter mais de 100.000 nomes de domínio).
2. **Caché Optimma (`cache_optimistic: true`):**
Quando o TTL expira de um domínio já consultado, AdGuard Home **oferece a resposta instantânea a 0 m** para o navegador de memória e, ao fundo, envia a consulta através de Tor para renovar o registro. O usuário nunca percebe o atraso do circuito Tor.
3. **TTL Mínimo Forçado (`cache_ttl_min: 300`):**
Impede que TTs microscópicos (30 segundos) forcem resoluções repetidas desnecessárias.

---

## 9. Conjunto de verificação e diagnóstico de vírus

O repositório inclui uma ferramenta de monitoramento integral do `scripts\test_fortress.ps1`. Fá-lo a qualquer momento:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Resultados do ensaio de referência:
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

Para validar independentemente que não há vazamento, cache enganosa ou serviços parados (negativos anti-`8.8.8.8` / `853`, `dnssec-failed.org`, IP Tor real, crescimento em bytes de `alert.ids`, recuperação destrutiva `Stop-Service` e integridade **[Verifica](Verificacion-Cero-Confianza-y-Auditorias-pt)**.

---

## 10. Cópias de manutenção, segurança e recuperação

### Cópia de segurança rápida
Executar com PowerShell para fazer backup da configuração e regras:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Verificação dos registos em tempo real
* Registo **do cão de guarda:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log of Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log from Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Alertas de segurança e observação:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Matrix de resolução de problemas (Troubleshooting)

| Sintomas observados | causa provável da raiz | Solução imediata |
| :--- | :--- | :--- |
| O navegador exibe `DNS_PROBE_POSSIBLE` ao abrir qualquer web. | O navegador tem soquetes residuais abertos ou `SharedAccess` tomou a porta 53. | 1. Corre `scripts\test_fortress.ps1`. <br/> 2. Reinicie o navegador com `brave://restart`. <br/> 3. Purgar cache do Windows com `Clear-DnsClientCache`. |
| A porta SOCKS5 `9050` dá erro de conexão. | O serviço de Tor tem sido ou está atualmente passando por uma atualização para o seu consenso de rede. | Executar `Restart-Service tor -Force` e esperar 5 segundos para definir todos os 3 saltos. |
| O AdGuard Home não começa com "porta em uso". | Outro processo ou serviço do Windows tem tentado abrir a porta 53. | Executar o passo 1 do `scripts\install_fortress.ps1` para atribuir o porto exclusivamente ao AdGuard Home. |
| As páginas carregam lentamente no primeiro acesso após ligar o PC. | O cache do AdGuard Home está frio e Tor está negociando seus primeiros circuitos DoH. | Normal nos primeiros 60 segundos após o início. Uma vez que o cache otimista é preenchido, as respostas são entregues em 0 ms. |
| O navegador exibe `ERR_ADDRESS_INVALID` em um serviço dedicado (p. 3) e. g `netflix.com`). | O Snort é passivo e não bloqueia o tráfego. AdGuard Home retorna `0.0.0.0` usando `filtering.blocked_services.ids` ou uma regra local. | Verifique `filtering.blocked_services.ids` em `C:\AdGuardHome\AdGuardHome.yaml` (ou painel web) e execute `Clear-DnsClientCache`. |
| `snort.exe -V`, `SnortIDS` Falhou pelos DLLs Winpchap x86, Driver Npcap. | O instalador do Snort Win64 deixa DLLs x86 em `C:\Snort\bin\`. | Ele roda `scripts\setup-snort.ps1` (DLS remoto x86 e desafios `C:\Windows\System32\Npcap` em `PATH` sem tocar `WinDivert`) e válidos com `COMPROBAR_SNORT.cmd`. |
| Sem a Internet na universidade / portal cativo ou na luz de uma VPN. | `failsafe-dns.ps1` vê `127.0.0.1:53` vivo (não emergência), substitui VPN DNS ou bloqueia `:53` / NRPT ou `HaGeZi filter_52` / `GoodbyeDPI` / Tor colidir com a rede. | Aplicar coexistência (`-Profile censorship` + `tor-bridges.ps1` + exceção VPN) ou pausa clara de tarefas de monitoramento + `failsafe-dns.ps1 -Restore`. Ver [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-pt). |
| Todos os DNS externos dão `SERVFAIL` após o início ou mudança de relógio / hibernação. | Relógio rápido do sistema (inválido DNSSEC / Tor), perfil `privacy` com UDP `:53` capturado ou tomadas antigas após Dock / hibernação. | Hora sincronizada (`w32tm /resync /force`), voltar para `-Profile tor` se você é rede pública, ou reiniciar `tor` e `AdGuardHome_Fortress_DoHBridge`. |

---

*Manual preparado e mantido por [Jpscalero](https://github.com/jpscalero). Projeto protegido sob uma licença de código aberto MIT.*
