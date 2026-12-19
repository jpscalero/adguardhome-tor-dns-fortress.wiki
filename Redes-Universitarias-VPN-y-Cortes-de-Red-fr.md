# 🏫 Réseaux universitaires, VPN et Connexion Internet Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Mise à jour v2.2.10 (2026-12-18):** Failsafe DNS n'entre plus en urgence avec un circuit Tor lent: sonde UDP réelle avec 6,5 s de délai, plusieurs tours (`ProbeAttempts` / `ProbeDelaySeconds`) et ronde supplémentaire si le service est en cours avec des chaussettes 9050 ouvert. restauration explicite avec `scripts\failsafe-dns.ps1 -Restore`. · Langues [Langues](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **cape-by-cape analyse technique des raisons pour lesquelles Internet peut être coupé dans une université, un centre de travail ou un réseau public - à la fois en utilisant uniquement le DNS de la Forteresse et en combinant avec un VPN - avec tous les autres scénarios potentiels de chute et comment les résoudre.**

---

## 1. Carte de l'échec institutionnel et avec VPN

```mermaid
flowchart TD
    Red["🏫 Réseau universitaire / VPN"] --> Gate{"Portail captif ou blocage Tor/53 ?"}
    Gate -->|"Portail captif / pas d'Internet préalable"| Fail1["⚠️ Le failsafe voit 127.0.0.1:53 TCP actif<br/>Ne passe pas en URGENCE ; le pare-feu bloque :53 DHCP"]
    Gate -->|"Le pare-feu NGFW bloque Tor ou UDP :53"| Fail2["⚠️ Tor 9050 ou Unbound 5335 bloqué<br/>Le pont 5336 renvoie SERVFAIL"]
    Gate -->|"VPN split-DNS ou kill-switch actif"| Fail3["⚠️ failsafe/analyzer forcent 127.0.0.1 sur la carte VPN<br/>Le blocage :53/NRPT casse l'intranet ou le kill-switch"]
    Gate -->|"Filtre HaGeZi + MTU GoodbyeDPI"| Fail4["⚠️ filter_52 bloque l'hôte VPN ou WinDivert fragmente les paquets à faible MTU"]
```

---

## 2. Décision A: Couper en utilisant uniquement le DNS de la forteresse dans une université ou un centre

Même sans activer un VPN, la connexion au WiFi (*eduroan*, réseau invité) ou Ethernet depuis un centre peut couper la connexion pour cinq vraies raisons d'architecture:

1. Portail captif **attaché à une boucle fermée (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` vérifie si AdGuard a répondu en ouvrant une socket TCP à `127.0.0.1:53` (`Test-AdGuard53`), sans consulter Internet (pour éviter une urgence si seule une mise à niveau échoue).
   - Puisque `AdGuardHome.exe` reste actif localement, **n'entre pas dans `MODO EMERGENCIA`**: maintient `127.0.0.1` dans l'adaptateur Wi-Fi et maintient `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) activé.
   - Le routeur du campus doit utiliser son DNS interne DHCP (`10.x.x.x` / `172.16.x.x`) pour résoudre le portail d'authentification captive et bloquer le trafic externe précédent. Résultat: Tor (`9050`) ne remplit pas *bootstrap* -> `doh-tor-bridge.js` (`5336`) retourne `SERVFAIL` - > Windows ne résout pas non plus le portail par UDP `:53` Parce que le pare-feu le bloque.
2. **Pare-feu universitaire bloquant Tor directement ou DoH publique** noeuds & #160;:
   - De nombreux campus utilisent des pare-feu NGFW / IPS qui bloquent Tor (`9001`, `9030`) ports, tirages Tor TLS et public connu DoH IPS.
   - `127.0.0.1:53` écoute au niveau local mais les consultations non crêpées expirent (`upstream_timeout: 5s` à `AdGuardHome.yaml` saute avant `12s` à `doh-tor-bridge.js` pont). solution: permettant des ponts (`snowflake` ou `obfs4`) et le profil `censorship`.
3. **Inspection TLS (proxy institutionnel MITM) ou WPAD / PAC**:
   - `doh-tor-bridge.js` valide strictement l'attestation TLS à distance contre `dns.quad9.net` et `cloudflare-dns.com` en utilisant des ipes fixes sur SOCKS5. Un proxy HTTPS d'entreprise avec son propre certificat rompt la validation si Tor ne se déplace pas avec un pont.
   - En outre, `scripts/harden-network-protocols.ps1` définit `AutoDetect = 0` et `DisableWpad = 1`, annulant la détection automatique WPAD / PAC si le réseau du centre les oblige à accéder à Internet.
4. **Utilisation du profil `privacy` (Unbound récursif `:5335`)**:
   - Unbound semble clair par `53/UDP` vers des serveurs root et faisant autorité Presque tous les réseaux universitaires bloquent toute sortie `:53` UDP qui ne va pas à la DNS locale (`SERVFAIL` instant).
5. **`GoodbyeDPI` (`WinDivert64.sys`) interférence avec NAC 802.1X ou TSO strict**:
   - NEC 802.1X commandes ou boîtes *intermediabox* Rejeté fragmentation TCP `ClientHello` laisser HTTPS sites Web accrochés avec `ERR_CONNECTION_TIMED_OUT` ou `ERR_CONNECTION_RESET` Bien que DNS ne résolve.

---

## 3. Décision B: Cour utilisant VPN + DNS de la Forteresse à l'Université ou à la Société

Lors de l'activation d'un VPN  (université comme *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *WireGuard* et ou commercial comme *Mullvad*, *ProtonVPN*, *Tailscale*) au-dessus de **La Forteresse**interagit**7 cas simultanés** Qui coupe à la fois intranet et Internet:

1. Le détournement d'adaptateur virtuel VPN **par `failsafe-dns.ps1` et `fortress-analyzer.ps1`**:
   - `Get-TargetAdapters` (`failsafe-dns.ps1`) comme `Get-FortressAdapters` (`fortress-analyzer.ps1`) sélectionnez **tous les adaptateurs** (`Get-NetAdapter -IncludeHidden`) avec une IP qui ne contient pas `*Loopback*`, capture des cartes virtuelles VPN (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Chaque `1–2 minutos` écrase le DNS de la carte VPN vers `127.0.0.1` (et `::1`) et réactive `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria et table NRPT de Windows**:
   - Les VPN du centre attribuent des normes internes DNS (`10.x.x.x` / `172.16.x.x`) et **NRPT** (`Get-DnsClientNrptPolicy`) pour les domaines internes (`*.uni.local`, campus virtuel, bibliothèques).
   - En forçant `127.0.0.1`, AdGuard envoie ses noms privés par Tor au Quad9 / Cloudflare (`NXDOMAIN`). Si Windows essaie d'utiliser la table NRPT sur le VPN DNS par `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) la rejette discrètement. De nombreux clients VPN détectent cette incohérence et **renverser la connexion VPN ou bloquer tout le trafic**.
3. **Colision avec *Kill-Switch* / anti-PAM fuite de VPN Full-Tunnel**:
   - Le VPN commercial bloque les consultations locales avec `127.0.0.1:53` en dehors du tunnel tandis que la forteresse bloque `:53`, `853` et Ips DoH depuis le tunnel VPN (`AdGuard_Block_Outbound_*`). Les deux pare-feu se bloquent: **sortie zéro DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Serveur VPN fermé par `HaGeZi filter_52` Liste**:
   - `config/AdGuardHome.template.yaml` comprend **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, qui peut renvoyer `0.0.0.0` / `NXDOMAIN` au domaine de la piste VPN universitaire ou commerciale avant de configurer le tunnel.
5. **Tor-over-VPN et `5s` vs. Réinitialisation du circuit `12s`**:
   - Connecter le VPN change la porte de liaison par défaut de Windows Les circuits `tor.exe` (`9050`) sont orphelins et doivent être reconstruits en 3 sauts *dans* depuis le tunnel (10-30 s). Avec une latence élevée, `upstream_timeout: 5s` à AdGuard coupe les demandes avant `12s` du pont `doh-tor-bridge.js`.
6. **Double fragmentation par `GoodbyeDPI` + MTU réduite à partir du VPN**:
   - WireGuard (`MTU ~1420`) et OpenVPN/IPsec (`MTU 1280–1380`) entrent en conflit avec les paquets fragmentés/altérés par `WinDivert`, bloquant la *poignée de main* TLS.
7. collision **`VirtualAddrNetworkIPv4 10.192.0.0/10` avec Tor**:
   - À `config/torrc.template`, `.onion` est cartographié à `10.192.0.0/10`. Si le réseau universitaire ou le pool VPN attribuent des adresses à `10.192.0.0` - `10.255.255.255`, les routes locales et Tor se chevauchent.

---

## 4. Diagnostic et modes de règlement

### Commandement médical rapide (administrateur de PowerShell)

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

### Option A - Vivre avec AdGuard + Tor (Split-DNS ou campus de filtrage Tor)

1. Ajoutez une exception prioritaire à AdGuard (*Filters - > Règles personnalisées*) pour votre domaine VPN versus `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Passez au profil **`censorship`** (`upstream_timeout: 10s`) et activez les ponts `snowflake` si le campus filtre directement Tor:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Si les sites TLS manquent MTU / NEC après avoir résolu DNS, arrêtez temporairement `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Si intranet / VPN utilise `10.192.0.0/10`, changez `VirtualAddrNetworkIPv4` dans `torrc` un `172.16.0.0/12` et réinitialisez `tor`.

### Option B - Gamme de temps propre (portails captifs, WPAD ou VPN requis)

> [!IMPORTANT]
> Pour exécuter seulement `failsafe-dns.ps1 -Restore` ne suffit pas, car `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) et `Guard` (10 min) restaureront automatiquement `127.0.0.1` et les règles de pare-feu.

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

## 5. Catalogue supplémentaire de Cortes Connexion Internet

| Cause | Symptômes | Cause technique / solution |
|---|---|---|
| Portail captif **(hôtel / aéroport / train)**| « Connecté sans Internet » n'ouvre pas de portail Web. | `failsafe-dns.ps1` voit `:53` TCP vivant et bloque le `:53` UDP de DHCP. Il utilise temporairement**Option B** et se réactive par authentification. |
| **Horloge système rapide (NTP / CMOS / bi-boot)** | Presque chaque domaine donne `SERVFAIL` et Tor miss bootstrap. | Tor rejette le consensus après l'heure et DNSSEC (`enable_dnssec: true`) invalide `RRSIG`. Synonyza heure (`w32tm /resync /force`) et réinitialiser `tor` + `AdGuardHome`. |
| Profil **`privacy` bloqué à UDP `:53` sortant** | Il coupe tout après avoir passé à `-Profile privacy` Il est de retour à `tor`. | Unbound `5335` devrait être clair sur `53/UDP` De nombreux réseaux le bloquent. Retournez à `apply-dns-profile.ps1 -Profile tor -Restart`. |
| Réseau **IPv6 seulement ou RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Connexion uniquement IPv6 ou DNS IPv6 de l'opérateur sans sortie IPv4. | Vérifiez `Get-DnsClientServerAddress`, `ClientUseIPv6` à `torrc` et `aaaa_disabled` à `AdGuardHome.yaml`, ou utilisez l'option B. |
| **Hibernation / changement WiFi <-> USB Dock (`Ethernet 2`)** | Délais de 30 à 90 s après le réveil ou le changement d'adaptateur. | `watchdog.ps1` synchronise `bind_hosts` uniquement pour les sockets `Wi-Fi` / `Ethernet` et HTTP / 2 / SOCKS5 sont accrochés. Redémarrer `tor`, `AdGuardHome_Fortress_DoHBridge` et exécuter `Clear-DnsClientCache`. |
| **Pont DoH / Tor `5336` arrêté ou saturé** | `:53` écoute mais de nouveaux domaines donnent `SERVFAIL`. | Tester `Test-NetConnection 127.0.0.1 -Port 5336` et `doh-bridge.log` exécuter `fortress-analyzer.ps1 -Once` ou réinitialiser `AdGuardHome_Fortress_DoHBridge`. |
| **Fenêtre de 2 min après la chute manuelle de `AdGuardHome`** | Coupe abrupte lorsque AdGuard s'arrête manuellement. | Les règles actives de `AdGuard_Block_Outbound_DNS_*` jusqu'à ce que `failsafe-dns.ps1` fonctionne. Démarrez `AdGuardHome` ou lancez `failsafe-dns.ps1 -Trace`. |
| **Incompatibilité `GoodbyeDPI` avec EDR / Antichalet / DPI** | DNS résout (`127.0.0.1`) mais HTTPS donne `ERR_CONNECTION_RESET`. | Il suffit d'arrêter le tunnel DNS `Stop-Service GoodbyeDPI -Force` autour de Tor reste protégé. |
| **Faux blocage sélectif (`ERR_ADDRESS_INVALID` / `HaGeZi` / IA)** | Des sites ou CDN précis échouent et ressemblent à une panne réseau. | Consultez le *Journal des requêtes* sur `http://127.0.0.1:3000` (`blocked_services` ou quarantaine `ai_dns_guard.js`), débloquez puis exécutez `Clear-DnsClientCache`. |
| **Garde d'entrée Tor tombant ou étranglant de** | `tor` `Running` à `9050` mais `check.torproject.org` échoue. | Il active les ponts avec `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Consultez également les détails complets à [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
