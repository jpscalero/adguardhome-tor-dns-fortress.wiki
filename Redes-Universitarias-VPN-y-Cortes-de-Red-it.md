# 🏫 Università Reti, VPN e connessione a Internet Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Aggiornato v2.2.10 (2026-12-18):** Failsafe DNS non entra più in emergenza con un circuito Tor lento: Sonda UDP reale con 6,5 s di timeout, diversi giri (`ProbeAttempts` / `ProbeDelaySeconds`) e extra round se il servizio è in esecuzione con calzini 9050 aperto. restauro esplicito con `scripts\failsafe-dns.ps1 -Restore`. · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **cape-by-cape analisi tecnica del motivo per cui Internet può essere tagliato a un'università, un centro di lavoro o una rete pubblica - sia utilizzando solo il DNS di The Fortress e combinando con una VPN - con tutti gli altri potenziali scenari di caduta e come risolverli.**

---

## 1. Mappa di Non riuscita Istituzionale e con VPN

```mermaid
flowchart TD
    Red["🏫 Rete universitaria / VPN"] --> Gate{"Portale captive o blocco Tor/53?"}
    Gate -->|"Portale captive / nessuna Internet precedente"| Fail1["⚠️ Il failsafe vede 127.0.0.1:53 TCP attivo<br/>Non entra in EMERGENZA; firewall blocca :53 DHCP"]
    Gate -->|"Firewall NGFW blocca Tor o UDP :53"| Fail2["⚠️ Tor 9050 o Unbound 5335 bloccati<br/>Ponte 5336 restituisce SERVFAIL"]
    Gate -->|"VPN split-DNS o kill-switch attivo"| Fail3["⚠️ failsafe/analyzer forzano 127.0.0.1 sulla NIC VPN<br/>Blocco :53/NRPT rompe intranet o kill-switch"]
    Gate -->|"Filtro HaGeZi + MTU GoodbyeDPI"| Fail4["⚠️ filter_52 blocca host VPN o WinDivert frammenta pacchetti con MTU basso"]
```

---

## 2. Caso A: Tagliare utilizzando SOLO il DNS della fortezza presso un'università o un centro

Anche senza accendere una VPN, connettersi al WiFi (*eduroan*, rete guest) o Ethernet da un centro può tagliare la connessione per cinque motivi di architettura reale:

1. Portale prigioniero **allegato al loop chiuso (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` controlla se AdGuard ha risposto aprendo una presa TCP a `127.0.0.1:53` (`Test-AdGuard53`), senza consultare Internet (per evitare un'emergenza se solo un aggiornamento fallisce).
   - Dal momento che `AdGuardHome.exe` rimane attivo localmente, **non entra in `MODO EMERGENCIA`**: mantiene `127.0.0.1` nell'adattatore Wi-Fi e mantiene attivato `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`).
   - Il router del campus richiede l'utilizzo del suo DHCP DNS interno (`10.x.x.x` / `172.16.x.x`) per risolvere il portale di autenticazione in cattività e bloccare il traffico esterno precedente. Risultati: Tor (`9050`) non completa *bootstrap* -> `doh-tor-bridge.js` (`5336`) restituisce `SERVFAIL` - > Windows anche non risolve il portale da UDP `:53` Perché il firewall lo blocca.
2. I firewall dell'Università **bloccano i nodi di Tor direttamente o DoH pubblici**:
   - Molti campus utilizzano firewall NGFW / IPS che bloccano le porte Tor (`9001`, `9030`), le stampe TLS Tor e gli IPS DoH.
   - `127.0.0.1:53` ascolta a livello locale ma le consultazioni non registrate scadono (`upstream_timeout: 5s` a `AdGuardHome.yaml` salta prima di `12s` al ponte `doh-tor-bridge.js`). soluzione: consentendo ponti (`snowflake` o `obfs4`) e il profilo `censorship`.
3. **Ispezione TLS (delega istituzionale MITM) o WPAD / PAC**:
   - `doh-tor-bridge.js` valida rigorosamente l'attestazione TLS remota contro `dns.quad9.net` e `cloudflare-dns.com` utilizzando ipes fissi su SOCKS5. Un proxy HTTPS aziendale con il proprio certificato interrompe la validazione se Tor non va in giro con un ponte.
   - Inoltre, `scripts/harden-network-protocols.ps1` imposta `AutoDetect = 0` e `DisableWpad = 1`, annullando l'autodetezione WPAD / PAC se la rete del centro richiede loro di accedere a Internet.
4. **Utilizzando il profilo `privacy` (Unbound `:5335`)**:
   - Unbound sembra chiaro da `53/UDP` a server root e autorevoli Quasi tutte le reti universitarie bloccano qualsiasi UDP `:53` in uscita che non va a DNS locale (`SERVFAIL` instant).
5. **`GoodbyeDPI` (`WinDivert64.sys`) interferenza con NAC 802.1X o TSO rigorosa**:
   - I controlli NEC 802.1X o le caselle *middlebox* Rejected TCP frammentazione `ClientHello` lasciano i siti HTTPS appesi a `ERR_CONNECTION_TIMED_OUT` o `ERR_CONNECTION_RESET` Anche se DNS risolve.

---

## 3. Caso B: Corte usando VPN + Il DNS della fortezza all'università o alla società

Quando si attiva un **VPN** (università come *Cisco QualsiasiConnessione*, *GlobalProtect*, *FortiCliente*, *OpenVPN*, *WireGuard* e o commerciale come *Mullvad*, *ProtonVPN*, *Tailscale*) sopra **La fortezza**interagito**7 casi simultanei** Quel taglio sia intranet che Internet:

1. **Dirottamento dell'adattatore virtuale VPN `failsafe-dns.ps1` e `fortress-analyzer.ps1`**:
   - Entrambi `Get-TargetAdapters` (`failsafe-dns.ps1`) `Get-FortressAdapters` (`fortress-analyzer.ps1`) selezionare **Tutto** adattatori (`Get-NetAdapter -IncludeHidden`) con un IP che non contiene `*Loopback*`, cattura di schede virtuali VPN (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Ogni `1–2 minutos` sovrascrive il DNS dalla scheda VPN a `127.0.0.1` (e `::1`) e riattiva `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria e tabella NRPT da Windows**:
   - Le VPN centrali assegnano gli standard DNS interni (`10.x.x.x` / `172.16.x.x`) e **NRPT** (`Get-DnsClientNrptPolicy`) per i domini interni (`*.uni.local`, campus virtuale, biblioteche).
   - Forcingando `127.0.0.1`, AdGuard invia i suoi nomi privati da Tor a Quad9 / Cloudflare (`NXDOMAIN`). Se Windows tenta di utilizzare la tabella NRPT al DNS VPN di `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) tranquillamente scartarla. Molti clienti VPN rilevano questa inconsistenza e **rovesciano la connessione VPN o bloccano tutto il traffico**.
3. **Colisione con *Kill-Switch* / perdite anti-WFP da VPN Full-Tunnel**:
   - La VPN commerciale blocca le consultazioni locali con `127.0.0.1:53` al di fuori del tunnel mentre la fortezza blocca `:53`, `853` e Ips DoH dal tunnel VPN (`AdGuard_Block_Outbound_*`). Entrambi i firewall si bloccano a vicenda: **uscita zero DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. Server VPN chiuso **dall'elenco `HaGeZi filter_52`**:
   - `config/AdGuardHome.template.yaml` include **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` attivato (`filter_52`)**, che può restituire `0.0.0.0` / `NXDOMAIN` al dominio della pista VPN universitaria o commerciale prima di impostare il tunnel.
5. **Tor-over-VPN e `5s` vs. Ripristino del circuito `12s`**:
   - Collegare la VPN cambia la porta di collegamento predefinita di Windows I circuiti `tor.exe` (`9050`) sono orfani e devono essere ricostruiti in 3 salti *all'interno di* dal tunnel (10-30 s). Con alta latenza, `upstream_timeout: 5s` ad AdGuard taglia le richieste prima di `12s` dal ponte `doh-tor-bridge.js`.
6. **Doppia frammentazione di `GoodbyeDPI` + MTU ridotta da VPN**:
   - WireGuard (`MTU ~1420`) e OpenVPN/IPsec (`MTU 1280–1380`) entrano in conflitto con i pacchetti frammentati/alterati da `WinDivert`, bloccando l'*handshake* TLS.
7. collisione **`VirtualAddrNetworkIPv4 10.192.0.0/10` con Tor**:
   - A `config/torrc.template`, `.onion` è mappato a `10.192.0.0/10`. Se la rete universitaria o la piscina VPN assegnano indirizzi a `10.192.0.0` - `10.255.255.255`, le rotte locali e Tor si sovrappongono.

---

## 4. Diagnosi e modalità di regolazione

### Comando medico rapido (amministratore PowerShell)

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

### Opzione A - Vivere con AdGuard + Tor (Split-DNS o Tor filtering campus)

1. Aggiungi un'eccezione prioritaria a AdGuard (*Filters - >* regole personalizzate) per il tuo dominio VPN rispetto a `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Passare al profilo **`censorship`** (`upstream_timeout: 10s`) e attivare i ponti `snowflake` se il campus filtra direttamente Tor:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Se i siti web TLS mancano di MTU / NEC dopo aver risolto DNS, ferma temporaneamente `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Se intranet / VPN utilizza `10.192.0.0/10`, cambiare `VirtualAddrNetworkIPv4` in `torrc` a `172.16.0.0/12` e ripristinare `tor`.

### Opzione B - Intervallo orario pulito (portali di accesso, richiesto WPAD o VPN Full-Tunnel con Kill-Switch)

> [!IMPORTANT]
> Per eseguire solo `failsafe-dns.ps1 -Restore` non è sufficiente, perché `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) e `Guard` (10 min) ripristina automaticamente le regole `127.0.0.1` e firewall.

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

## 5. Catalogo aggiuntivo di Connessione Internet Cortes

| Causa | Sintomi | Causa tecnica / soluzione |
|---|---|---|
| **(hotel / aeroporto / treno)**| "Connesso senza Internet" non apre il portale web. | `failsafe-dns.ps1` vede `:53` TCP vivo e blocca `:53` UDP di DHCP. Utilizza temporaneamente**Option B** e reagisce con l'autenticazione. |
| **Orologio di sistema rapido (NTP / CMOS / dual-boot)** | Quasi ogni dominio dà `SERVFAIL` e Tor manca bootstrap. | Tor rifiuta il consenso dopo l'ora e DNSSEC (`enable_dnssec: true`) invalida `RRSIG`. Synonyza ora (`w32tm /resync /force`) e reset `tor` + `AdGuardHome`. |
| **Profilo `privacy` bloccato a UDP `:53` in uscita** | Taglia tutto dopo essere passato a `-Profile privacy` e' tornato a `tor`. | Unbound `5335` dovrebbe essere chiaro su `53/UDP` Molte reti lo bloccano. Torna a `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6-only o RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Collegare solo IPv6 o IPv6 DNS dall'operatore senza uscita IPv4. | Controllare `Get-DnsClientServerAddress`, `ClientUseIPv6` a `torrc` e `aaaa_disabled` a `AdGuardHome.yaml`, o utilizzare Option B. |
| **Ibernazione / cambiamento WiFi <-> USB Dock (`Ethernet 2`)** | Timeouts 30-90 s dopo il risveglio o cambiare adattatore. | `watchdog.ps1` sincronizza `bind_hosts` solo per le prese `Wi-Fi` / `Ethernet` e HTTP / 2 / SOCKS5 sono appese. Riavviare `tor`, `AdGuardHome_Fortress_DoHBridge` e eseguire `Clear-DnsClientCache`. |
| **Bridge DoH / Tor `5336` fermato o saturato** | `:53` ascolta ma i nuovi domini danno `SERVFAIL`. | Test `Test-NetConnection 127.0.0.1 -Port 5336` e `doh-bridge.log` eseguire `fortress-analyzer.ps1 -Once` o ripristinare `AdGuardHome_Fortress_DoHBridge`. |
| **2 min finestra dopo caduta manuale di `AdGuardHome`** | Abrupt taglio come AdGuard si ferma manualmente. | Regole `AdGuard_Block_Outbound_DNS_*` attive fino a quando non funziona `failsafe-dns.ps1`. Avviare `AdGuardHome` o eseguire `failsafe-dns.ps1 -Trace`. |
| **Incompatibilità `GoodbyeDPI` con EDR / Anticheat / DPI** | DNS risolve (`127.0.0.1`) ma HTTPS dà `ERR_CONNECTION_RESET`. | Basta fermare `Stop-Service GoodbyeDPI -Force` tunnel DNS su Tor rimane protetto. |
| **Falso blocco selettivo (`ERR_ADDRESS_INVALID` / `HaGeZi` / IA)** | Siti o CDN specifici non funzionano e sembrano un'interruzione di rete. | Controlla il *Registro query* su `http://127.0.0.1:3000` (`blocked_services` o quarantena di `ai_dns_guard.js`), sblocca ed esegui `Clear-DnsClientCache`. |
| **Guardia d'ingresso Tor caduta o strangling di** | `tor` `Running` a `9050` ma `check.torproject.org` fallisce. | Attiva ponti con `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Controlla anche i dettagli completi su [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
