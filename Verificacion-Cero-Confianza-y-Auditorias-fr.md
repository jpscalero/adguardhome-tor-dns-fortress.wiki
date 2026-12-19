# 🔍 Contrôle de confiance zéro: Pour vérifier que rien n'est faux

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Mise à jour v2.2.10 (2026-12-18):** `npm test` (35 tests unitaires sans réseau), BOM / AST du 47 `.ps1`, PSSA avec 0 avis de blocage, validateur de lien (0 cassé), i18N (21 / 21 familles en 12 langues), version cohérente 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK et `verify_snort.ps1` 28 OK / 0 erreurs. Langues [Langues](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Comment prouver avec des tests externes, négatifs et destructeurs que chaque couche de La Forteresse protège les paquets réels et ne renvoie pas faux "OK."**

---

## 0. Suites automatisées + simulation réelle d'automne

Dirigez d'abord les suites de la station, passant par `-TestRecovery` pour arrêter `SnortIDS` par but et vérifier que `watchdog.ps1` le ressuscite:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Ensuite, vérifiez chaque cape **de l'extérieur**après ces tests**8 réels**:

---

## 1. Essai négatif du pare-feu: forcer une fuite DNS (doivent manquer)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Il confirme que `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` et `AdGuard_Block_Outbound_DOH_IPs_TCP` ont coupé toute fuite à l'extérieur d'AdGuard.

---

## 2. Propriété portuaire exclusive 53 et zéro Connexions externes directes d'AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Seul `AdGuardHome` devrait écouter `:53` (`127.0.0.1` / `::1`) et **aucun** ne devrait maintenir des connexions TCP établies aux ports `53`, `443` et `853`.

---

## 3. Tor, `.onion` réel et absence de DNS IPS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` doit confirmer `"IsTor":true` avec une IP autre que celle de votre IAPA. Le domaine `.onion` doit être cartographié vers `10.192.x.x`; et à **`https://dnsleaktest.com`** (*Extended* Test) ou **`https://ipleak.net`** votre exploitant national ne devrait jamais apparaître.

---

## 4. Pas de cache RAM, validation réelle DNSSEC et blocage actif

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Vérifier `http://127.0.0.1:3000` (*Dossier de consultation*) que le domaine aléatoire a été résolu en direct par `127.0.0.1:5336`.

---

## 5. Vérifiez que le navigateur ne saute pas avec son propre DoH

* Ouvrez **`chrome://policy`**,**`edge://policy`**ou**`brave://policy`** -> `DnsOverHttpsMode = off`.
* Dans Firefox (`about:config`): `network.trr.mode` à `0` ou `5`.

---

## 6. Processus de nœuds vivants, pilotes parallèles (`Npcap` + `WinDivert`) et connexion active

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Capture réelle de Snort IRS, croissance de `alert.ids` et alerte DPAPI via Tor

```powershell
$log = 'C:\Snort\log\alert.ids'
$antes = (Get-Item $log).Length
$gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' | Sort-Object RouteMetric | Select-Object -First 1).NextHop
ping.exe -n 2 $gw | Out-Null
Start-Sleep -Seconds 2
Write-Host "alert.ids: $antes -> $((Get-Item $log).Length) bytes"
Get-Content $log -Tail 5
Get-Content C:\Snort\etc\notify.env
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

* Confirme une augmentation des octets à `alert.ids`, le chiffrement `DPAPI:` à `notify.env` et l'arrivée de la notification mobile par Tor SOCKS5.

---

## 8. Un test destructeur d'auto-récupération et d'intégrité

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* En moins de **30-40 secondes**, `watchdog.log` devrait refléter une réinitialisation automatique (`SNORT_RESTART`) sans intervention humaine (`Ctrl+C` pour quitter `-Wait`). Voir également [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
