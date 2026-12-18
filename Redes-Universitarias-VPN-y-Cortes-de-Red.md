# 🏫 Redes Universitarias, VPN y Cortes de Conexión a Internet

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Actualizado v2.2.10 (2026-12-18):** el failsafe DNS ya no entra en emergencia por un circuito Tor lento: sonda UDP real con 6,5 s de timeout, varias rondas (`ProbeAttempts`/`ProbeDelaySeconds`) y ronda extra si el servicio está Running con SOCKS 9050 abierto. Restauración explícita con `scripts\failsafe-dns.ps1 -Restore`. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Análisis técnico capa por capa de por qué puede cortarse Internet en una universidad, centro de trabajo o red pública —tanto usando solo el DNS de The Fortress como combinándolo con una VPN— junto con todos los demás escenarios posibles de caída y cómo solucionarlos.**

---

## 1. Mapa de Fallos en Entornos Institucionales y con VPN

```mermaid
flowchart TD
    Red["🏫 Red Universitaria / VPN"] --> Gate{"¿Portal cautivo o bloqueo Tor/53?"}
    Gate -->|"Portal cautivo / Sin internet previo"| Fail1["⚠️ Failsafe ve 127.0.0.1:53 TCP vivo<br/>No pasa a EMERGENCIA; Firewall bloquea :53 DHCP"]
    Gate -->|"Firewall NGFW bloquea Tor o UDP :53"| Fail2["⚠️ Tor 9050 o Unbound 5335 bloqueados<br/>Puente 5336 devuelve SERVFAIL"]
    Gate -->|"VPN Split-DNS o Kill-Switch activa"| Fail3["⚠️ failsafe/analyzer fuerzan 127.0.0.1 en NIC VPN<br/>Bloqueo :53/NRPT rompe intranet o Kill-Switch"]
    Gate -->|"Filtro HaGeZi + GoodbyeDPI MTU"| Fail4["⚠️ filter_52 bloquea host VPN o WinDivert<br/>fragmenta paquetes con MTU bajo"]
```

---

## 2. Caso A: Corte usando SOLO el DNS de The Fortress en una Universidad o Centro

Incluso sin encender ninguna VPN, conectarte al Wi-Fi (*eduroam*, red de invitados) o Ethernet de un centro puede cortar la conexión por cinco motivos reales de arquitectura:

1. **Portal cautivo atascado en bucle cerrado (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` comprueba si AdGuard responde abriendo un socket TCP a `127.0.0.1:53` (`Test-AdGuard53`), no consultando Internet (para evitar entrar en emergencia si solo falla un upstream).
   - Como `AdGuardHome.exe` sigue activo localmente, **no entra en `MODO EMERGENCIA`**: mantiene `127.0.0.1` en el adaptador Wi-Fi y mantiene activas `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`).
   - El router del campus exige usar su DNS DHCP interno (`10.x.x.x` / `172.16.x.x`) para resolver el portal cautivo de autenticación y bloquea el tráfico externo previo. Resultado: Tor (`9050`) no completa el *bootstrap* -> `doh-tor-bridge.js` (`5336`) devuelve `SERVFAIL` -> Windows tampoco resuelve el portal por UDP `:53` porque el firewall lo bloquea.
2. **Cortafuegos universitario bloqueando nodos Tor directos o DoH públicos**:
   - Muchos campus emplean firewalls NGFW/IPS que bloquean puertos de Tor (`9001`, `9030`), huellas TLS Tor y las IPs DoH públicas conocidas.
   - `127.0.0.1:53` escucha en local, pero las consultas no cacheadas caducan (`upstream_timeout: 5s` en `AdGuardHome.yaml` salta antes que los `12s` del puente `doh-tor-bridge.js`). Solución: habilitar puentes (`snowflake` u `obfs4`) y el perfil `censorship`.
3. **Inspección TLS (proxy MITM institucional) o proxy WPAD/PAC obligatorio**:
   - `doh-tor-bridge.js` valida estrictamente el certificado TLS remoto contra `dns.quad9.net` y `cloudflare-dns.com` vía IPs fijas sobre SOCKS5. Un proxy HTTPS corporativo con certificado propio rompe la validación si Tor no logra rodearlo mediante puente.
   - Además, `scripts/harden-network-protocols.ps1` fija `AutoDetect = 0` y `DisableWpad = 1`, anulando la autodetección WPAD/PAC si la red del centro la exige para salir a Internet.
4. **Uso del perfil `privacy` (Unbound recursivo `:5335`)**:
   - Unbound consulta en claro por `53/UDP` hacia servidores raíz y autoritativos; casi todas las redes universitarias bloquean cualquier UDP `:53` saliente que no vaya al DNS del DHCP local (`SERVFAIL` instantáneo).
5. **Interferencia de `GoodbyeDPI` (`WinDivert64.sys`) con NAC 802.1X o MTU estricto**:
   - Controles NAC 802.1X o cajas *middlebox* que rechazan la fragmentación TCP de `ClientHello` dejan las webs HTTPS colgadas en `ERR_CONNECTION_TIMED_OUT` o `ERR_CONNECTION_RESET` aunque el DNS sí resuelva.

---

## 3. Caso B: Corte usando VPN + el DNS de The Fortress en Universidad o Empresa

Al activar una **VPN** (universitaria como *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *WireGuard*; o comercial como *Mullvad*, *ProtonVPN*, *Tailscale*) encima de **The Fortress**, interactúan **siete causas simultáneas** que cortan tanto la intranet como Internet:

1. **Secuestro del adaptador virtual VPN por `failsafe-dns.ps1` y `fortress-analyzer.ps1`**:
   - Tanto `Get-TargetAdapters` (`failsafe-dns.ps1`) como `Get-FortressAdapters` (`fortress-analyzer.ps1`) seleccionan **todos** los adaptadores (`Get-NetAdapter -IncludeHidden`) con IP que no contengan `*Loopback*`, capturando tarjetas virtuales VPN (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Cada `1–2 minutos` sobreescriben el DNS de la tarjeta VPN a `127.0.0.1` (y `::1`) y reactivan `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Ruptura de Split-DNS, Intranet Universitaria y tabla NRPT de Windows**:
   - Las VPN de centros asignan DNS internos (`10.x.x.x` / `172.16.x.x`) y reglas **NRPT** (`Get-DnsClientNrptPolicy`) para dominios internos (`*.uni.local`, campus virtual, bibliotecas).
   - Al forzar `127.0.0.1`, AdGuard manda los nombres privados por Tor a Quad9/Cloudflare (`NXDOMAIN`). Si Windows intenta usar la tabla NRPT hacia el DNS de la VPN por `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) lo descarta en silencio. Muchos clientes VPN detectan esta inconsistencia y **tumban la conexión VPN o bloquean todo el tráfico**.
3. **Colisión con reglas *Kill-Switch* / anti-fugas WFP de VPN Full-Tunnel**:
   - VPN comerciales bloquean consultas locales a `127.0.0.1:53` fuera del túnel, mientras The Fortress bloquea las salidas `:53`, `853` e IPs DoH del túnel VPN (`AdGuard_Block_Outbound_*`). Ambos firewalls se bloquean mutuamente: **cero salida DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Bloqueo del servidor VPN por la lista `HaGeZi filter_52`**:
   - `config/AdGuardHome.template.yaml` incluye activa **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, que puede devolver `0.0.0.0` / `NXDOMAIN` al dominio de la pasarela VPN universitaria o comercial antes de establecer el túnel.
5. **Reseteo de circuitos Tor-sobre-VPN y choque `5s` vs `12s`**:
   - Al conectar la VPN cambia la puerta de enlace por defecto de Windows; los circuitos de `tor.exe` (`9050`) quedan huérfanos y deben reconstruirse en 3 saltos *dentro* del túnel (10–30 s). Con alta latencia, `upstream_timeout: 5s` en AdGuard corta las peticiones antes de los `12s` del puente `doh-tor-bridge.js`.
6. **Fragmentación doble por `GoodbyeDPI` + MTU reducido de VPN**:
   - WireGuard (`MTU ~1420`) y OpenVPN/IPsec (`MTU 1280–1380`) chocan con los paquetes fragmentados/alterados por `WinDivert`, bloqueando el *handshake* TLS.
7. **Colisión con `VirtualAddrNetworkIPv4 10.192.0.0/10` de Tor**:
   - En `config/torrc.template`, `.onion` se mapea en `10.192.0.0/10`. Si la red universitaria o el pool VPN asigna direcciones en `10.192.0.0`–`10.255.255.255`, se solapan las rutas locales y Tor.

---

## 4. Diagnóstico y Modos de Solución

### Comandos rápidos de diagnóstico (PowerShell Administrador)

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

### Opción A — Convivencia manteniendo AdGuard + Tor (Split-DNS o campus que filtra Tor)

1. Añadir excepción prioritaria en AdGuard (*Filtros -> Reglas personalizadas*) para el dominio de tu VPN frente a `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Cambiar al perfil **`censorship`** (`upstream_timeout: 10s`) y activar puentes `snowflake` si el campus filtra Tor directo:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Si las webs TLS fallan por MTU/NAC tras resolver DNS, pausar temporalmente `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Si la intranet/VPN usa `10.192.0.0/10`, cambiar `VirtualAddrNetworkIPv4` en `torrc` a `172.16.0.0/12` y reiniciar `tor`.

### Opción B — Pausa temporal limpia (portales cautivos, WPAD obligatorio o VPN Full-Tunnel con Kill-Switch)

> [!IMPORTANT]
> Ejecutar solo `failsafe-dns.ps1 -Restore` no basta, porque `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) y `Guard` (10 min) restaurarán `127.0.0.1` y las reglas de firewall automáticamente.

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

## 5. Catálogo Adicional de Cortes de Conexión a Internet

| Causa | Síntoma | Causa técnica / Solución |
|---|---|---|
| **Portal cautivo (hotel / aeropuerto / tren)** | «Conectado, sin Internet»; no abre portal web. | `failsafe-dns.ps1` ve `:53` TCP vivo y bloquea UDP `:53` del DHCP. Usa temporalmente **Opción B** y reactiva al autenticarte. |
| **Reloj del sistema desfasado (NTP / CMOS / dual-boot)** | Casi todos los dominios dan `SERVFAIL` y Tor falla bootstrap. | Tor rechaza consensos fuera de hora y DNSSEC (`enable_dnssec: true`) invalida `RRSIG`. Sincroniza hora (`w32tm /resync /force`) y reinicia `tor` + `AdGuardHome`. |
| **Perfil `privacy` bloqueado en UDP `:53` saliente** | Se corta todo al pasar a `-Profile privacy`; vuelve en `tor`. | Unbound `5335` consulta en claro por `53/UDP`; muchas redes lo bloquean. Vuelve a `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Red IPv6-only o RDNSS `fec0:...` vs `aaaa_disabled: true`** | Conexión solo IPv6 o DNS IPv6 del operador sin salida IPv4. | Revisa `Get-DnsClientServerAddress`, `ClientUseIPv6` en `torrc` y `aaaa_disabled` en `AdGuardHome.yaml`, o usa Opción B. |
| **Hibernación / cambio Wi-Fi <-> Dock USB (`Ethernet 2`)** | Timeouts 30–90 s tras despertar o cambiar adaptador. | `watchdog.ps1` sincroniza `bind_hosts` solo para `Wi-Fi` / `Ethernet`, y sockets HTTP/2/SOCKS5 quedan colgados. Reinicia `tor`, `AdGuardHome_Fortress_DoHBridge` y ejecuta `Clear-DnsClientCache`. |
| **Puente DoH/Tor `5336` detenido o saturado** | `:53` escucha, pero dominios nuevos dan `SERVFAIL`. | Comprueba `Test-NetConnection 127.0.0.1 -Port 5336` y `doh-bridge.log`; ejecuta `fortress-analyzer.ps1 -Once` o reinicia `AdGuardHome_Fortress_DoHBridge`. |
| **Ventana de 2 min tras caída manual de `AdGuardHome`** | Corte súbito al parar AdGuard manualmente. | Reglas `AdGuard_Block_Outbound_DNS_*` activas hasta que corra `failsafe-dns.ps1`. Arranca `AdGuardHome` o ejecuta `failsafe-dns.ps1 -Trace`. |
| **Incompatibilidad `GoodbyeDPI` con EDR / Anticheat / DPI** | DNS resuelve (`127.0.0.1`), pero HTTPS da `ERR_CONNECTION_RESET`. | Detén solo `Stop-Service GoodbyeDPI -Force`; el túnel DNS sobre Tor sigue protegido. |
| **Falso bloqueo selectivo (`ERR_ADDRESS_INVALID` / `HaGeZi` / IA)** | Fallan sitios o CDNs concretos pareciendo caída de red. | Revisa *Registro de consultas* en `http://127.0.0.1:3000` (`blocked_services` o cuarentena de `ai_dns_guard.js`), desbloquea y ejecuta `Clear-DnsClientCache`. |
| **Entry Guard Tor caído o estrangulamiento del ISP** | `tor` `Running` en `9050`, pero `check.torproject.org` falla. | Activa puentes con `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Consulta también el detalle completo en [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
