# 🔎 Snort 2.9.x IDS Nativo do Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Actualizado para **v2.2.10** · [Línguas](Idiomas-pt)

> **Passive Perimetral Detection Cap (`Snort 2.9.20-WIN64 GRE` + `Npcap`), coexistente sem conflito com `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) e `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Por que Snort 2.9.x Win64 em modo passivo (e não Snort 3)?

No Windows 11, **Snort 3 não tem suporte** nativo estável fora do WSL / Linux. O **Snort 2.9.x Win64** branch (verificado sobre `2.9.20-WIN64 GRE Build 82`) oferece captura nativa usando **Npcap** sem virtualização ou sobrecarga de rede e executar como serviço Windows (`SnortIDS`) com menor consumo de RAM.

| Decisão técnica | Implementação na Fortaleza | Justificação |
| :--- | :--- | :--- |
| **Motor IDS** | `Snort 2.9.20-WIN64` em `C:\Snort\bin\snort.exe` | Estabilidade natural x64 com pré-processadores `sf_engine.dll` / `sf_*.dll` |
| **Captura do condutor** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | O NDIS LWF não tocado coexiste com o `WinDivert64.sys` (`GoodbyeDPI`) |
| Modo de funcionamento **** | ids passivos (`-A fast` a `C:\Snort\log\alert.ids`) | Risco zero de bloqueio da porta `53` ou degradação da latência do DNS |
| **Notificação segura** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (falha no **- fecho no**) | Sem retorno silencioso para `https-direct` apenas opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` grupo anti-spam rajadas |

---

## 2. Arquitetura e Integração com a Fortaleza

```mermaid
flowchart LR
    LAN["🌐 Adaptador Físico LAN / Wi-Fi"] -->|"Copia pasiva L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Coexistencia sin interferencia"| LAN
    Snort -->|"Escribe alertas (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (SERVICIO LOCAL)"]
    Notify -->|"Lee URL cifrada DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed vía SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Red Tor"]
    Tor --> Ntfy["📱 Topic Privado ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Monitoriza SnortIDS, alert.ids y Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Comprime > 10 MB / Retiene 14 .zip"| AlertLog
```

---

## 3. Implantação automatizada

O script [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (ou instalador mestre com `-IncludeSnort`) automatiza a integração completa no Windows 11 / 10:

1. **Pré-voo sem conflito:** Verifica `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` na porta `53` e detecta automaticamente a subrede LAN real, a porta de ligação e a interface `\Device\NPF_{GUID}` ativada.
2. **DLS Mitigação x86:** Snort 2.9.20 Win64 32-bit DLS Winpchap (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) está dentro de `C:\Snort\bin\`. O integrador os remove automaticamente para `C:\Snort\bin\legacy-x86-winpcap-bak\` e desafia `C:\Windows\System32\Npcap` em `PATH` e `AppEnvironmentExtra`.
3. Configuração Validada pelo **:** Gera `C:\Snort\etc\snort.conf` de `config/snort.conf.template` (com `config checksum_mode: none` para tolerar *TCP checksum offload*) e instala `config/local.rules` (55 regras). Válido com `snort.exe -T -c C:\Snort\etc\snort.conf`.
4. **Serviço e tarefas:** Registration `SnortIDS` track **NSSM** (`AppDirectory=C:\Snort\bin` Unit `npcap`), tarefas `Snort_Notify_Watcher` (privilégios mínimos) `S-1-5-19`), `Snort_LogRotate` e `Snort_Health` (cada 5 min, mutex share) `Global\\FortressSnortService` com cão de guarda), Npcap `AdminOnly=1` fixo e actualiza `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` e `snort-manager.ps1` coincidem com o irmão do repositório `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. As 55 Regras Locais (`config/local.rules`)

Todas as regras usam variáveis dinâmicas (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), formato de linha e intervalo `SID 1000001` - `1000112`:

| Intervalo SID | Categoria | O que é que ela está a apanhar? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Monitoring Domains** | HTTP / SNI / DNS acesso a `facebook`, `instagram`, `tiktok` e `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN/** externo | `echo-request` entre `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) e pings externos |
| `1000020`–`1000028` | **Scaneos Nmap** | `Nmap` Para `:53` / `:80` de `$LOCAL_IP` e varrendo `$HOME_NET` |
| `1000030` | **Access SSH** | TCP tenta portar `22` da máquina protegida |
| `1000040` | **RDP Access** | TCP tenta na porta `3389` em `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | Porta de tráfego UDP / TCP `53` de `$HOME_NET` para servidores que não `127.0.0.1`, `$GATEWAY_IP` e `$LOCAL_IP` |
| `1000060`–`1000062` | **Descoberta local** | `mDNS` (`5353`), `LLMNR` (`5355`) e `NBT-NS` (`137` / `138`) em LAN |
| `1000070`–`1000071` | **Ataque WPAD** | HTTP / DNS consultas ou pedidos com `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Portos Fortaleza** | DoT (`853`) tentativas de saída e de saída dos portos internos (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Regras alargadas (2.2.7 +)** | Força bruta SSH / RDP, varreduras ICMP e Alimentos, acessos externos remotos, Telnet / FTP / SMB / RDP / VNC / SSDP para a Internet, portas de backdoor, exfiltração ICMP (`1000103` agora `dsize:>512` rev: 2) e usuários suspeitos |
| `1000110`–`1000112` | **Download HTTP** | `.exe`, `.ps1` e `.bat` no final real da URI usando `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) sem `.battery` falso ou `/exec` |

---

## 5. Alertas de pressão seguros (`snort-notify.ps1`), rotação e cão de guarda

* Encriptação de alta entropia do tópico **com DPAPI:** Quando implantado, um tópico randomizado de 128 bits (`fortress-snort-<32 hex>`) com `DPAPI LocalMachine` no `C:\Snort\etc\notify.env` (`ACL` restrito a `SYSTEM`, `Administradores` e `SERVICIO LOCAL` / `S-1-5-19`) é gerado.
* Privacidade fechada por falha do **(v2.2.10):** com `SNORT_NTFY_VIA_TOR=1` (combinação) **não tem retorno automático para `https-direct`**. O envio direto só é permitido com `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (opt-in explícito que expõe o IP real) ou independentemente sem Tor. Cada tentativa usa `--max-time 8` com 2 tentativas e uma credencial efêmera SOCKS5 (`--proxy-user`) para forçar outro circuito. Se Tor falhar, você registrará `[WARN]` com o bug e eventos pendentes com retrocesso de 60 s para evitar bloquear a leitura do `alert.ids`. O URL / tópico e token nunca são passados para a linha de comando (arquivo de tempo com ACL restrito excluído do `finally`).
* **Preenchimento v2.2.10:** o arquivo de tempo `.curlcfg` é criado vazio, combina com `icacls` usando ASids reais (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) e somente cópias são escritas se `$LASTEXITCODE` for 0 (se você falhar: `acl-failed-<código>`) `VER_SNORT.exe` (Visor WinForms, `FileVersion 0.0.0.0`) foi retirado do `C:\Snort` e preservado como um encosto externo. utilizar `COMPROBAR_SNORT.cmd` ou `GESTOR_SNORT.cmd`.
* **Antispam e privacidade:** Surtos de alerta de uva (supressão DIY do `20 s` geral / `60 s` na descoberta da LAN e no topo de 6 remessas cada `15 s`) e esconde octetes internos (`LAN(.xxx)`, `LAN-IPv6`).
* **Rotação completa:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) diariamente `03:30` e cada `6 horas`: Comprimir `alert.ids` enquanto passa `10 MB` em `C:\Snort\log\archive\alert-*.ids.zip` (retém 14), purgar capturas `snort.log.*` mais de 24 h, **conserva o último 10 NSSM login** (`snort-service.stderr-*` / `stdout-*`) e quebrado `notify\snort-notify.log` um `.old` se mais de 1 MB.
* **Watchdog (`watchdog.ps1`) e `Snort_Health`:** tanto assistir `SnortIDS`, `snort.exe`, `alert.ids` e `Snort_Notify_Watcher`. compartilhar o mutex `Global\\FortressSnortService` para evitar reiniciar o serviço imediatamente. O cão de observação também reinicia Tor se sua saída falhar.

```powershell
# Consultar la URL/topic actual para suscribir el móvil en ntfy (Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar notificación de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

---

## 6. Interfaces NPF e restrições no Windows 11

| Interface NPF | Uso na Fortaleza | Notas e restrições |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **serviço contínuo `SnortIDS`** | Captura de tráfego LAN, vazamento e tráfego multicast / transmissão de terceiros (p. 3) e. g mDNS). Em adaptadores Wi-Fi *e* (`Dot11Support=0`), firmware 802.11 descarte unicast destinado exclusivamente a outras LAN MTS |
| `\Device\NPF_Loopback` | **Auditoria atempada sob demanda** | Capture `127.0.0.1` e conexões locais para seu próprio IP. Está excluído do serviço contínuo para evitar ruído constante de `decoy_dns.js` e `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` no navegador não vem de Snort: O** Snort opera em modo passivo e não bloqueia conexões. Se um domínio legítimo (como `netflix.com`) mostra `ERR_ADDRESS_INVALID`, AdGuard Home retorna `0.0.0.0` usando `filtering.blocked_services.ids` ou uma regra personalizada no `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Validação em 1 Clic e Reversão Limpa

*  **Verificação global:** Duplo- clique **`COMPROBAR_SNORT.cmd`** (ou correr) `verify_snort.ps1`), que verifica a suite completa **28/28** da Fortaleza (`test_fortress.ps1`), situação da `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 regras, leitura / rotação de `alert.ids` lição de casa `Snort_Notify_Watcher`, empurre ntfy por Tor e manifesto SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) oferece 12 opções: estado, alertas, regras, configuração, verificação, serviço, rotação, notificações, integridade, relatório, tarefas e ajuda.
* **Reversão completa e não destrutiva:** Para remover completamente Snort (tarefas `SnortIDS`, `C:\Snort` e entradas adicionadas a `PATH`) restaurando `watchdog.ps1` e `fortress.manifest.json` **original `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` e `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Ver também relatório de referência [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Relação com `jpscalero/snort-fortress`:** Snort ids também é publicado como um repositório independente e lançamento (`jpscalero/snort-fortress` v1.1.0). Neste repositório, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` e `snort-logrotate.ps1` são idênticos a essa versão. `scripts/setup-snort.ps1` é a implementação canônica e `extras/snort/*.ps1` são invólucros de compatibilidade.
