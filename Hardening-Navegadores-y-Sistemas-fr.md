# Système avancé de durcissement et d'exploitation de la navigation 🌐

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Mise à jour v2.2.10 (2026-12-18):** Le réseau de l'hôte Hardening est vérifié: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD et `NetbiosOptions=2` dans les adaptateurs actifs; Les alertes de snort `1000060` – `1000062` / `1000070` proviennent de `verify_snort.ps1` synthétique et mDNS d'autres équipements LAN, elles sont montrées dégagées et ont un filtre `threshold.conf` (300 s / 120 s). · Langues [Langues](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Pour une architecture DNS telle que **AdGuard Home + Tor** afin d'atteindre son maximum de confidentialité et de sécurité, les clients locaux (le système d'exploitation et les navigateurs web) doivent être configurés correctement pour éviter les canaux d'échappement secondaires (le canal latéral *fuit*).

---

## 1. Suppression du ventilateur dans Windows au niveau du système

Par défaut, Windows intègre des protocoles de résolution de noms d'origine conçus pour les réseaux de bureaux locaux dans les années 1990. Ces protocoles peuvent filtrer les requêtes en dehors du tunnel DNS local:

### A. Désactivation de LLMNR (résolution des noms multiastes locaux-lien)
LLMNR est un vecteur critique d'empoisonnement dans les réseaux locaux (attaques de type *Responder* / NetNTLM hachage capture).
Ouvrez PowerShell en tant qu'administrateur et lancez:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. Désactivation NetBIOS sur TCP / IP
NetBIOS transmet périodiquement (*diffuse*) des transmissions qui signalent le nom de l'équipement et des domaines internes.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Neutralisation définitive de WPAD (Web Proxy Auto- Discovery)
WPAD recherche activement l'hôte `wpad.<tudominio>` pour télécharger des pins proxy. Si un attaquant ou votre IPS injecte un registre WPAD, vous pouvez rediriger tout votre trafic web.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
Pour s'assurer que Windows ne réutilise pas l'ancien routeur ou ISP pitted réponses:
```powershell
Clear-DnsClientCache
```

---

## 2. durcissement pour la navigation au chrome (Brave, Google Chrome, Microsoft Edge)

Les navigateurs à base de chrome ont un réseau asynchrone avancé (`BuiltInDnsClient`) pour coordonner avec la forteresse locale.

### A. Configuration optimale de DNS sécurisée au navigateur
* Allez à: Configuration  (`brave://settings/security` ou `chrome://settings/security`).
* Dans la section **Utiliser** sécurisé DNS:
  * **Option recommandée:**Sélectionnez**"avec votre fournisseur de services actuel"**.
*Pourquoi?* Déléguer la résolution au système d'exploitation (`127.0.0.1:53`), en utilisant AdGuard Home, la mémoire RAM optimiste (0 ms), le tunnel Tor et le Sentinel AI.
  * **EVITAR:** configure manuellement `https://127.0.0.1/dns-query` dans le navigateur sauf si un certificat SSL local avec une extension SAN spécifique à l'IP `127.0.0.1` a été émis et importé. Plier DoH dans une IP numérique sans SAN attesté cause de blocage `DNS_PROBE_POSSIBLE`.

### B. Chiffrer le client Bonjour (ECH)
ECH chiffre le nom de domaine (SNI) lors de la *poignée de main* initiale TLS 1.3, empêchant les intermédiaires du réseau physique de savoir à quel serveur vous vous connectez.
* Pour vérifier si votre navigateur a un ECH actif: naviguer jusqu'à `https://crypto.cloudflare.com/cdn-cgi/trace` et obtenir la ligne `sni=encrypted`.
* À la forteresse, AdGuard Home résout et livre DNS **Type 65 (HTTPS / SVCB)** requis pour les négociations ECH sans interférer avec le chiffrement.

### C WebRTC Atténuation des émissions de gaz à effet de serre
WebRTC peut essayer de sauter les procurations et les tunnels en envoyant des paquets STON / TURN sur UDP.
Dans Brave:
* Allez à: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Sélectionner & #160;: **"Pour désactivé UDP sans proxy"** (*Unable non-proxy UDP*).

---

## 3. durcissement pour Mozilla Firefox

Firefox utilise une pile réseau indépendante (Necko) avec des options de sécurité avancées disponibles à `about:config`:

| Paramètre à `about:config` | Valeur recommandée | Objet |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (désactivé) ou `5` (par défaut) | Il utilise le résolveur système local (`127.0.0.1:53`) canalisé par AdGuard Home + Tor au lieu de déléguer à CloudFlare / NextDNS de Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Activer le chiffrement SNI en utilisant le client chiffré Bonjour sur TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Il permet l'utilisation des journaux DNS HTTPS pour accélérer HTTP / 3 et ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Il bloque la liste des interfaces réseau locales via WebRTC. |
| `network.prefetch-next` | `false` | Détruit la précharge prédictive de liens non sollicités. |
| `network.dns.disablePrefetch` | `true` | Empêcher Firefox de résoudre les noms de domaine avant que les utilisateurs cliquez. |

---

## 4. Renforcement de l'automatisation et vérification passive (Snort IDS)

L'installateur de fort automatise toutes ces mesures sans appliquer de modifications manuelles une par une:

* `scripts\harden-network-protocols.ps1` : désactive **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) et **SMBv1** sur toutes les interfaces actives.
* `scripts\harden-browser-doh.ps1` : bloque le DoH intégré de **Chrome**, **Edge** et **Brave** via des stratégies de Registre pour empêcher le contournement d’AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1` : normalise le *fingerprinting*, la télémétrie et les politiques d’isolement dans les navigateurs.
* Audit passif du réseau **avec Snort 2.9.x ids (`config/local.rules`):** Même si l'hôte a désactivé LLMNR / NBT-NS / WPAD, d'autres périphériques LAN peuvent émettre `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) ou `wpad`. Snort enregistre ces événements à `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) pour confirmer en temps réel qu'il n'y a pas de fuites ou de suplantations actives sur le réseau local.

Si vous préférez re-appliquer seulement le resserrement des protocoles Windows de PowerShell en tant qu'administrateur:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
