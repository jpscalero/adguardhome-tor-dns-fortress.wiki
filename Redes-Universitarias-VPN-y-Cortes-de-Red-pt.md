# Redes Universitárias 🏫, VPN e Cortes de Ligação à Internet

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Actualizado v2.2.10 (2026-12-18):** Failsafe DNS já não entra em emergência com um circuito Tor lento: sonda UDP real com 6,5 s de tempo limite, várias rodadas (`ProbeAttempts` / `ProbeDelaySeconds`) e extra rodada se o serviço está funcionando com Socks 9050 aberto. restauração explícita com `scripts\failsafe-dns.ps1 -Restore`. · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **análise técnica do porquê Internet pode ser cortada em uma universidade, centro de trabalho ou rede pública - tanto usando apenas o DNS da Fortaleza e combinando com uma VPN - com todos os outros cenários potenciais de queda e como resolvê-los.**

---

## 1. Mapa da falha institucional e com VPN

```mermaid
flowchart TD
    Red["🏫 Rede universitária / VPN"] --> Gate{"Portal cativo ou bloqueio Tor/53?"}
    Gate -->|"Portal cativo / sem Internet prévia"| Fail1["⚠️ O failsafe vê 127.0.0.1:53 TCP ativo<br/>Não entra em EMERGÊNCIA; firewall bloqueia :53 DHCP"]
    Gate -->|"Firewall NGFW bloqueia Tor ou UDP :53"| Fail2["⚠️ Tor 9050 ou Unbound 5335 bloqueados<br/>Ponte 5336 devolve SERVFAIL"]
    Gate -->|"VPN split-DNS ou kill-switch ativa"| Fail3["⚠️ failsafe/analyzer forçam 127.0.0.1 na NIC VPN<br/>Bloqueio :53/NRPT quebra intranet ou kill-switch"]
    Gate -->|"Filtro HaGeZi + MTU GoodbyeDPI"| Fail4["⚠️ filter_52 bloqueia host VPN ou WinDivert fragmenta pacotes com MTU baixo"]
```

---

## 2. Caso A: Corte usando apenas o DNS da Fortaleza em uma universidade ou centro

Mesmo sem ligar uma VPN, conectar-se ao WiFi (*eduroan*, rede de hóspedes) ou Ethernet de um centro pode cortar a conexão por cinco razões de arquitetura reais:

1. **portal cativo ligado ao circuito fechado (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` verifica se o AdGuard respondeu abrindo um soquete TCP para o `127.0.0.1:53` (`Test-AdGuard53`), sem consultar a Internet (para evitar uma emergência se apenas uma atualização falhar).
   - Uma vez que `AdGuardHome.exe` permanece localmente ativo, **não entra em `MODO EMERGENCIA`**: mantém `127.0.0.1` no adaptador Wi-Fi e mantém `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) ativado.
   - O roteador do campus requer usar seu DNS DHCP interno (`10.x.x.x` / `172.16.x.x`) para resolver o portal de autenticação cativo e bloquear o tráfego externo anterior. Resultado: Tor (`9050`) não completa *bootstrap* -> `doh-tor-bridge.js` (`5336`) retorna `SERVFAIL` - > Windows também não resolve o portal por UDP `:53` Porque o firewall está bloqueando-o.
2. Firewalls **University bloqueando diretamente os nós DoH públicos**:
   - Muitos campus usam firewalls NGFW / IPS que bloqueiam portas Tor (`9001`, `9030`), TLS Tor imprime e DoH IPS conhecido pelo público.
   - `127.0.0.1:53` escuta a nível local, mas consultas não-caked expiram (`upstream_timeout: 5s` em `AdGuardHome.yaml` saltou antes `12s` na ponte `doh-tor-bridge.js`). solução: Pontes de habilitação (`snowflake` ou `obfs4`) e o perfil `censorship`.
3. Inspeção **TLS (proxy institucional MITM) ou WPAD / PAC**:
   - O `doh-tor-bridge.js` valida rigorosamente o certificado TLS remoto contra o `dns.quad9.net` e o `cloudflare-dns.com` utilizando ipes fixos no SOCKS5. Um proxy HTTPS corporativo com seu próprio certificado quebra a validação se Tor não se locomover com uma ponte.
   - Além disso, `scripts/harden-network-protocols.ps1` define `AutoDetect = 0` e `DisableWpad = 1`, anulando a autodetecção WPAD / PAC se a rede do centro requer que eles entrem na Internet.
4. **Usando o perfil `privacy` (Unbound recursivo `:5335`)**:
   - Unbound parece claro por `53/UDP` para root e servidores autoritários Quase todas as redes universitárias bloqueiam qualquer saída `:53` UDP que não vá para DNS local (`SERVFAIL` instant).
5. **`GoodbyeDPI` (`WinDivert64.sys`) Interferência com NAC 802.1X ou** restrito ao ORT:
   - NEC 802.1X controles ou caixas *middlebox* Rejeitado fragmentação TCP `ClientHello` deixar sites HTTPS pendurados com `ERR_CONNECTION_TIMED_OUT` ou `ERR_CONNECTION_RESET` Embora o DNS resolva.

---

## 3. Caso B: Corte usando VPN + DNS da Fortaleza na Universidade ou Companhia

Quando activa uma **VPN** (universidade como *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *Guarda- Fios* e ou comercial como *Mullvad*, *ProtonVPN*, *Escala de caudas*) acima **A Fortaleza**interagida**7 casos simultâneos** Que cortou tanto intranet e Internet:

1. **VPN adaptador virtual sequestro por `failsafe-dns.ps1` e `fortress-analyzer.ps1`**:
   - Ambos `Get-TargetAdapters` (`failsafe-dns.ps1`) como `Get-FortressAdapters` (`fortress-analyzer.ps1`) seleccionar **tudo** adaptadores (`Get-NetAdapter -IncludeHidden`) com um IP que não contém `*Loopback*`, captura de cartões virtuais VPN (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Cada `1–2 minutos` substitui o DNS do cartão VPN para `127.0.0.1` (e `::1`) e reativa o `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split- DNS Rupture, Intranet Universitaria e tabela NRPT do Windows**:
   - As VPNs centrais atribuem padrões internos de DNS (`10.x.x.x` / `172.16.x.x`) e **NRPT** (`Get-DnsClientNrptPolicy`) para domínios internos (`*.uni.local`, campus virtual, bibliotecas).
   - Ao forçar `127.0.0.1`, o AdGuard envia seus nomes privados por Tor para Quad9 / Cloudflare (`NXDOMAIN`). Se o Windows tentar usar a tabela NRPT para o DNS VPN pelo `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) descartá-la silenciosamente. Muitos clientes VPN detectam essa inconsistência e **derruba a conexão VPN ou bloqueia todo o tráfego**.
3. **Colisão com *Kill-Switch* / anti-WFP vazando de VPN Full-Tunnel**:
   - VPN comercial bloqueia consultas locais com `127.0.0.1:53` fora do túnel, enquanto a Fortaleza bloqueia `:53`, `853` e Ips DoH do túnel VPN (`AdGuard_Block_Outbound_*`). Ambos os firewalls bloqueiam uns aos outros: **saída zero DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Servidor VPN fechado pela lista `HaGeZi filter_52`**:
   - `config/AdGuardHome.template.yaml` inclui **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` ativado (`filter_52`)**, que pode retornar `0.0.0.0` / `NXDOMAIN` para o domínio da universidade ou pista VPN comercial antes de configurar o túnel.
5. **Tor-over-VPN e `5s` vs. `12s`** circuito reiniciado:
   - Conectando as alterações VPN Porta de ligação padrão do Windows Os circuitos `tor.exe` (`9050`) estão órfãos e têm que ser reconstruídos em 3 saltos *dentro do* do túnel (10-30 s). Com alta latência, `upstream_timeout: 5s` no AdGuard corta os pedidos antes do `12s` da ponte `doh-tor-bridge.js`.
6. **Fragmentação dupla por `GoodbyeDPI` + MTU reduzida de VPN**:
   - WireGuard (`MTU ~1420`) e OpenVPN/IPsec (`MTU 1280–1380`) colidem com os pacotes fragmentados/alterados pelo `WinDivert`, bloqueando o *handshake* TLS.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` colisão com Tor**:
   - Em `config/torrc.template`, `.onion` é mapeado em `10.192.0.0/10`. Se a rede universitária ou VPN pool atribuir endereços em `10.192.0.0` - `10.255.255.255`, rotas locais e Tor se sobrepõem.

---

## 4. Modos de diagnóstico e liquidação

### Comando médico rápido (administrador PowerShell)

```powershell
# Ver DNS en cada adaptador (incluidas tarjetas virtuales VPN y ocultas)
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 |
  Where-Object { $_.ServerAddresses } |
  Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# Ver reglas NRPT y rutas por defecto
Get-DnsClientNrptPolicy -ErrorAction SilentlyContinue
Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
  Select-Object InterfaceAlias, NextHop, RouteMetric

# Logs clave y aislamiento Tor vs DNS vs HTTPS
Get-Content C:\AdGuardHome\failsafe.log -Tail 20
Get-Content C:\AdGuardHome\analyzer.log -Tail 20
Get-Content C:\AdGuardHome\doh-bridge.log -Tail 20
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
curl.exe --socks5-hostname 127.0.0.1:9050 -I --max-time 12 https://check.torproject.org/
```

### Opção A - Viver com o AdGuard + Tor (campus de filtragem do Split-DNS ou Tor)

1. Adicionar exceção de prioridade ao AdGuard (Filtros *- > Regras personalizadas*) para seu domínio VPN versus `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Mudar para o perfil **`censorship`** (`upstream_timeout: 10s`) e ativar pontes `snowflake` se o campus filtra diretamente Tor:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Se sites TLS perderem MTU / NEC após resolver DNS, pause temporariamente `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Se intranet / VPN usa `10.192.0.0/10`, alterar `VirtualAddrNetworkIPv4` em `torrc` um `172.16.0.0/12` e reiniciar `tor`.

### Opção B - Intervalo de tempo limpo (portais cativos, WPAD ou VPN Full-Tunnel com Kill-Switch)

> [!IMPORTANT]
> Para executar apenas `failsafe-dns.ps1 -Restore` não é suficiente, porque `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) e `Guard` (10 min) irá restaurar `127.0.0.1` e regras de firewall automaticamente.

```powershell
# 1. PAUSAR tareas supervisoras y restaurar DNS DHCP + apagar reglas anti-fuga
$fortressTasks = @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)
foreach ($t in $fortressTasks) {
  Stop-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
  Disable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
}
Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
  Where-Object { $_.CommandLine -like '*watchdog.ps1*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Restore
# Solo si el centro obliga WPAD/PAC: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -Undo
```

```powershell
# 2. REACTIVAR toda la fortaleza tras iniciar sesion en el portal o desconectar la VPN
foreach ($t in @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)) {
  Enable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
  Start-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
}
# Si hiciste -Undo antes: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -TargetDir C:\AdGuardHome
powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Trace
powershell -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

## 5. Catálogo adicional de Cortes de Ligação à Internet

| Causa | Sintomas | Causa / solução técnica |
|---|---|---|
| **portal cativo (hotel / aeroporto / trem)**| "Conectado sem Internet" não abre portal web. | `failsafe-dns.ps1` vê `:53` TCP vivo e bloqueia `:53` UDP da DHCP. Ele usa temporariamente**Opção B** e reativa por autenticação. |
| **Relógio rápido do sistema (NTP / CMOS / bota dupla)** | Quase todos os domínios dão `SERVFAIL` e Tor perde bootstrap. | Tor rejeita o consenso pós-hora e DNSSEC (`enable_dnssec: true`) invalida `RRSIG`. Hora de Synonyza (`w32tm /resync /force`) e reiniciar `tor` + `AdGuardHome`. |
| **Perfil `privacy` indisponível em UDP `:53` de saída** | Corta tudo depois de passar para o `-Profile privacy`. Ele está de volta ao `tor`. | Unbound `5335` deve ser claro sobre `53/UDP` Muitas redes o bloqueiam. Volta para `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6- only ou RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Conectando apenas IPv6 ou DNS IPv6 do operador sem saída IPv4. | Verificar `Get-DnsClientServerAddress`, `ClientUseIPv6` em `torrc` e `aaaa_disabled` em `AdGuardHome.yaml`, ou utilizar a Opção B. |
| **Hibernação / alteração WiFi <-> USB Dock (`Ethernet 2`)** | Tempo limite 30-90 s após acordar ou mudar o adaptador. | `watchdog.ps1` sincroniza `bind_hosts` apenas para `Wi-Fi` / `Ethernet` e HTTP / 2 / SOCKS5 soquetes são pendurados. Reinicie `tor`, `AdGuardHome_Fortress_DoHBridge` e execute `Clear-DnsClientCache`. |
| **Bridge DoH / Tor `5336` parado ou saturado** | `:53` ouvir, mas novos domínios dar `SERVFAIL`. | Teste `Test-NetConnection 127.0.0.1 -Port 5336` e `doh-bridge.log` executar `fortress-analyzer.ps1 -Once` ou reiniciar `AdGuardHome_Fortress_DoHBridge`. |
| **2 minutos janela após queda manual de `AdGuardHome`** | Corte abrupto como o AdGuard pára manualmente. | Regras `AdGuard_Block_Outbound_DNS_*` ativas até que o `failsafe-dns.ps1` seja executado. Iniciar `AdGuardHome` ou executar `failsafe-dns.ps1 -Trace`. |
| **Incompatibilidade `GoodbyeDPI` com EDR / Antiqueat / DPI** | DNS resolve (`127.0.0.1`) mas HTTPS dá `ERR_CONNECTION_RESET`. | Basta parar `Stop-Service GoodbyeDPI -Force` DNS túnel sobre Tor permanece protegido. |
| **Falso bloqueio seletivo (`ERR_ADDRESS_INVALID` / `HaGeZi` / IA)** | Sites ou CDNs específicos falham e parecem uma queda de rede. | Verifique o *Registo de consultas* em `http://127.0.0.1:3000` (`blocked_services` ou quarentena de `ai_dns_guard.js`), desbloqueie e execute `Clear-DnsClientCache`. |
| **Guarda de Entrada Tor caindo ou estrangulando** | `tor` `Running` em `9050` mas `check.torproject.org` falha. | Activa pontes com `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Confira também os detalhes completos no [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
