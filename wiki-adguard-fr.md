# 🛡️ Manuel principal de la forteresse DNS: AdGuard Home + Tor + Anti-DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Mise à jour v2.2.10 (2026-12-18):** installateur vérifié SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` fermé par Tor, toléré Failsecure avec véritable sonde UDP, 55 règles Snort + `GESTOR_SNORT.cmd`, secrets sans CLI et 12 langues. · Langues [Langues](Idiomas-fr) · [Guide d'installation](Guia-de-Instalacion-fr)


> **Technical Reference and Operation Guide**
> **Projet:** `adguardhome-tor-dns-fortress`
> **Auteur:** [Jpscalero](https://github.com/jpscalero)
> **Environnement de référence:** Windows 11 / 10 Pro / Entreprise (x64)
> **Licence:** MIT

---

## 📑 Table des matières
1. [Vision générale et philosophie du design](#1-vision-générale-et-philosophie-du-design)
2. [Atténuation de la menace et du modèle vectoriel](#2-modèle-de-menace-atténuée-et-de-vecteur)
3. [Méthodologie et diagramme d'architecture multicouche](#3-méthodologie-et-diagramme-de-larchitecture-multicapa)
4. [Analyse approfondie des composants](#4-analyse-approfondie-des-composants)
   * 4.1. Moteur de base AdGuard Home
   * 4.2. Toro doigt (SOCKS5 + DNS.ion)
   * 4.3. Moteur anti-Evasion DPI (GoodbyeDPI / WinDivert)
   * 4.4. Rye (`ai_dns_guard.js`)
   * 4.5. Générateur de bruit (`decoy_dns.js`)
   * 4.6. Surveillant autoréparateur (`watchdog.ps1`)
   * 4.7. IRS Passif et alertes de sécurité (`Snort 2.9.x Win64 + Npcap`)
5. [La solution pour le détournement de port 53 sur Windows 11 (`ipnathlp.dll`)](#5-la-retraite-du-port-53-à-windows-11-ipnathlpdll)
6. [Guide de déploiement et d'installation étape par étape](#6-guide-de-déploiement-et-dinstallation-étape-par-étape)
7. [Customer and Navigation Setup (Brave, Chrome, Firefox)](#7-configuration-client-et-navigation-brave-chrome-firefox)
8. [Performance et Caché Optimiste](#8-performance-et-optimisation-caché-optimist)
9. [Vivo Vérification et diagnostic Suite](#9-suite-de-vérification-et-de-diagnostic-de-vire)
10. [Entretien, copies de sécurité et récupération](#10-copies-de-maintenance-de-sécurité-et-de-récupération)
11. [Matrice de résolution de problèmes (croyage)](#11-matrice-de-résolution-des-problèmes-troublehooting)

---

## 1. Vision générale et philosophie du design

Le système **AdGuard Home + Tor DNS Privacy Fortress**est une station de défense périmérale locale conçue pour transformer n'importe quel poste de travail Windows en un nœud avec l'immunité**de la surveillance de masse**,**télémétrie zéro fuite**,**Remplissage de la censure totale par IAPA**et**protection proactive contre les menaces par l'intelligence artificielle**.

Contrairement aux paramètres DNS traditionnels où les demandes sont aveuglément déléguées aux décideurs publics des grandes sociétés (Cloudflare, Google) ou à l'opérateur de télécommunications lui-même (IAPA):
* **Zero Trust chez l'opérateur:** L'IAPA ne regarde que le trafic TCP / UDP indistinguable et chiffré sur le réseau Tor. Impossible de lire les consultations sur les noms de domaine, l'heure et la fréquence.
* **Zéro installé par Resolver en amont: Les serveurs finals DNS de** (Quad9, résolution Cloudfrare ou récursive avec Unbound) obtiennent des requêtes qui émergent de nœuds de sortie Tor isolés ou à distance. Personne ne connaît votre adresse IP.
* **Zéro Fugas par méthates (ECS):** L'en-tête *EDNS Customer Subnet* (ECS) est complètement mutilé. Votre sous-réseau n'a jamais été inclus dans la consultation.
* **Résistance extrême en 0 ms:** Grâce à un cache optimiste en mémoire RAM (32 Mo / > 100 000 logs), les utilisateurs naviguent à vitesse instantanée (0 ms) lors de consultations répétées tandis que la forteresse met à jour les logs en arrière-plan.

---

## 2. Modèle de menace atténuée et de vecteur

| Vecteur de menace | Mécanisme d'attaque traditionnel | Atténuation mise en œuvre au fort |
| :--- | :--- | :--- |
| **IAPA Spieling /**Conservation des données | Enregistrement passif des consultations du DNS UDP texte plat (port 53) et métadonnées de navigation. | Tunnel**Tor SOCKS5**: Les consultations DoH passent par trois sauts ionisés. Pour l'IAPA, le trafic DNS local n'existe pas. |
| **Inspection des colis profonds (DPI)** | L'état ou l'analyse ISP de SNI (*Server Name Indication*) et de détournement RST. | **GoodbyeDPI + WinDivert**: fragmentation TCP au niveau du noyau, basculement des paquets SYN / ACK et falsification de l'en-tête de l'hôte. |
| **monté par Corrélation de trafic**| Modèles statistiques de synchronisation qui associent l'activité du réseau à une identité personnelle. |**Decoy DNS Blanchiment**: Production continue asymptomatique de bruit DNS à des sources académiques avec *jitter* randomisé de 20 à 55 secondes. |
| **Malware DGA et mauvais DNS Tunes**| Troyans qui génèrent des domaines aléatoires de haut ordre pour sauter les listes noires. |**Sentinel AI (Entropie de Shannon)**: Détection heuristique des domaines DGA avec $H (X) > 3,8 $ et interdiction préventive instantanée avec `NXDOMAIN`. |
| **Balizas C2 (commande et contrôle)** | implants malveillants émettant des balises *régulièrement* à intervalles réguliers. | **Sentinelle AI (analyse des écarts temporaires)**: Calcul de l'écart type ($\ sigma < 400\ text {ms} $) à intervalles de consultation. |
| Port **53 détournement par Windows 11**| Le service `SharedAccess` (ICS / Hyper-V) bloque le port 53 pour AdGuard Home. |**Injection dans `IcsDnsEnabled = 0`** Enregistrement: Désactivation du proxy DNS à `ipnathlp.dll` et attribution explicite de socket. |
| **Faking et Faking**| Réponses frauduleuses du DNS (DNS Spoofing / homme dans le Middle). |**DNSSEC Fermé + Parallel DoH**: Validation cryptographique de RRSIG et résolution de concurrence multigouvernementale |

---

## 3. Méthodologie et diagramme de l'architecture multicapa

```mermaid
flowchart TD
    subgraph Host ["💻 Hôte local (Windows 11)"]
        Browser["🌐 Navigateur (Brave / Chrome / Firefox)"]
        Decoy["🎲 Bruit DNS leurre (decoy_dns.js)"]
        Apps["📦 Applications système"]

        Browser -->|Requête UDP/TCP 0 ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Jitter du trafic leurre 20-55 s| AGH
        Apps -->|Requête UDP/TCP 0 ms| AGH

        subgraph LocalDefense ["🧠 Modules de défense locale"]
            Centinela["🤖 Sentinelle IA (ai_dns_guard.js)<br/>• Entropie DGA de Shannon<br/>• Détection de balises C2<br/>• Injection de règles NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Scans Nmap, SSH, RDP<br/>• Fuites DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Watchdog auto-réparant (watchdog.ps1)<br/>• Surveillance des services (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitrage du port 53"]
            Cache["⚡ Cache RAM optimiste<br/>• 32 Mo de RAM (~100k entrées)<br/>• TTL optimiste 1 min - 24 h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Surveille et répare automatiquement| AGH
        Watchdog -.->|Surveille et répare automatiquement| TorProxy
        Watchdog -.->|Surveille et répare automatiquement| GDPI
        Watchdog -.->|Surveille et répare automatiquement| Snort
        Snort -->|Alertes DPAPI via SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Couche anti-inspection (espace noyau)"]
        GDPI["⚡ GoodbyeDPI (WinDivert64.sys)<br/>• Segmentation TCP des paquets SNI<br/>• En-tête Host factice<br/>• Obfuscation SNI"]
    end

    subgraph AnonymityLayer ["🧅 Couche d'anonymisation (réseau Tor)"]
        DoHBridge["🔌 Pont DoH/Tor (127.0.0.1:5336)"]
        TorProxy["🧅 Passerelle Tor SOCKS5 (127.0.0.1:9050)"]
        OnionDNS["🧅 Résolveur DNS natif Tor (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Réseau externe (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 principal + Cloudflare secours via Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare)<br/>• EDNS0 Padding + DNSSEC validé"]
        OnionNet["🧅 Réseau Tor (services cachés .onion)"]
    end

    AGH -->|Boucle DNS 5336| DoHBridge
    DoHBridge -->|SOCKS5 9050| TorProxy
    AGH -->|Requêtes .onion| OnionDNS
    TorProxy -->|Tunnel chiffré à 3 sauts| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Analyse approfondie des composants

### 4.1. Moteur de base AdGuard Home
AdGuard Home agit comme le cerveau de coordination de l'architecture:
* Profil par défaut **(`tor`) + Profils commutables:** AdGuard Home résout contre le pont local `127.0.0.1:5336` (`doh-tor-bridge.js`, HTTP / 2 ci-dessus Tor SOCKS5 vers Primary Quad9 et CloudFlare sauvegarde avec *EDNS0 pilonnant* RFC 8467 et DNSSEC validation). En option, `scripts/apply-dns-profile.ps1 -Profile privacy` change son propre récurseur **Unbound** (`127.0.0.1:5335`).
* **Méthode de fraisage EDNS:** avec `edns_client_subnet.enabled = false`, l'information géographique de l'utilisateur ne se déplace jamais en amont.
* Blockage actif de **AAAA (`aaaa_disabled: true`):** Dans les systèmes où la connectivité IPv6 est exécutée de manière incohérente par l'IAPA ou le VPN, désactiver les réponses AAAA neutralise les fuites DNS sur IPv6 (*IPv6 Leak*).
* **Blocage des TLD à haut risque:** Ils sont automatiquement refusés par les domaines `$deny` complétés à `.zip` et `.mov` pour empêcher *autographe phishing* et l'exécution de fichiers malveillants.

### 4.2. Pont DoH au-dessus de Tor (SOCKS5 + DNS.ion)
*  **Pourquoi pas? `http_proxy` directement pour DNS:**Dans AdGuard Home `http_proxy: socks5://127.0.0.1:9050` couvrir uniquement le client de gestion HTTP (téléchargement des listes / mises à jour); `dnsproxy` Je ne supporte pas. `socks5://` comme DNS en amont. C'est pourquoi toutes les requêtes standard voyagent par**`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** avec rotation `IsolateSOCKSAuth`.
* **Résolution du domaine autochtone `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Toute tentative de résolution de service cachée `.onion` est directement et exclusivement dirigée vers la solution interne de Tor au port `5350`, permettant un accès transparent aux services de réseau ionique à partir d'applications prises en charge.

### 4.3. Moteur anti-Evasion DPI (GoodbyeDPI / WinDivert)
GoodbyeDPI fonctionne au niveau du noyau en utilisant le contrôleur `WinDivert.sys`. Il vise à intercepter et modifier le trafic sortant avant de toucher la carte réseau physique:
1. **SSI Segmentation des paquets:** Divisez le paquet TLS Clientello initial en deux parties à la limite exacte où commence l'en-tête d'indication du nom du serveur. Les pare-feu de surveillance profonds (DPI) espèrent voir le nom de domaine dans un seul paquet contigu. Lorsqu'ils sont fragmentés, les analystes passifs ne parviennent pas à reconstruire le flux et permettent à la connexion de passer sans les bloquer.
2. **Injection de la fausse tête de l'hôte à plat HTTP:** ajoute un en-tête avec un espace supplémentaire qui indique les listes de blocage des fournisseurs Internet.

### 4.4. Rye (`ai_dns_guard.js`)
Un agent indépendant de renseignement et de réponse écrit à Node.js qui surveille l'enregistrement des événements en temps réel:
* **Détection d'algorithmes de la génération du Domain à l'aide de l'entropie de Shannon:**
Calcule le niveau d'incertitude de l'information du nom de domaine:
$H (X) = -\ somme   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $
Où $P (x   i) $est la fréquence de caractères de $x   i $sur l'étiquette du domaine. Si l'entropie dépasse le seuil critique (H (X) > 3,8 $) et que la longueur est supérieure à 12 caractères (typique des familles Ransomware comme Locky, CryptoLocker ou Necurs), le Sentinel injecte immédiatement une règle de blocage dynamique:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Détection des feux périodiques C2:**
Suivre les 10 derniers timbres pour chaque domaine. Si un domaine a une plage moyenne de $\ bar {t} < 30\ text {s} $et un écart type de $\ sigma < 400\ text {ms} $, il classifie le motif comme une communication automatique de balise et coupe la connexion de 0 ms.

### 4.5. Générateur de bruit (`decoy_dns.js`)
* Il émet un trafic DNS synthétique et aléatoire dans plus de 40 domaines de haute réputation (universités internationales: MIT, Stanford, Oxford, Cambridge Dépôts scientifiques: Normes CERN, ArXiv, Wikipedia, Gutenberg et Internet: IETF, W3C, IANA, EFF).
* Il utilise un algorithme de **Jitter Dynamic Gaussian** qui va de 20 000 ms à 55 000 ms, détruisant toute possibilité qu'un observateur externe construise un graphique d'activité utilisateur ou en déduit lorsque l'utilisateur est actif ou absent de son ordinateur.

### 4.6. Surveillant autoréparateur (`watchdog.ps1`)
Un processus de surveillance en boucle continue sous le compte `NT AUTHORITY\SYSTEM`:
1. Vérifiez toutes les 15 secondes la réceptivité du port SOCKS5 de Tor (`127.0.0.1:9050`). Si 2 jugements consécutifs sont trouvés, redémarrez le service `tor` avec force.
2. Il mène une consultation d'essai vivante avec AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Si vous n'obtenez aucune réponse, réinitialisez `AdGuardHome`.
3. Surveillance active du port `53 UDP`. Si vous remarquez que `svchost.exe` ou un autre processus système a essayé de prendre le port 53, neutralise le processus d'infran et relance la socket pour AdGuard Home.
4. Il maintient les `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` et, si Snort est installé, surveille le service NSSM `SnortIDS`, la croissance / existence de `C:\Snort\log\alert.ids` et la montre `Snort_Notify_Watcher`.

### 4.7. IRS Passif et alertes de sécurité (`Snort 2.9.x Win64 + Npcap`)
* **Partenariat autochtone:**`scripts/setup-snort.ps1` déploie**Snort 2.9.x Win64**en mode passif sur l'adaptateur physique LAN par**Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), coexistant sans conflit avec `WinDivert64.sys` (`GoodbyeDPI`) et avec une déviation automatique de Winpchap x86 à `legacy-x86-winpcap-bak\`.
* **55 règles locales (`config/local.rules`):** Ils détectent l'accès aux domaines surveillés, les pings CRI au LAN, les scans Nmap (SYN / FIN / XMAS / NULL / Payload), les tentatives SSH (`:22`) et RDP (`:3389`), les fuites DNS (`:53`) / DoT (`:853`), le trafic `mDNS` / `LLMNR` / `NBT-NS` et attaque `WPAD`.
* Notifications **`ntfy` DPAPI via Tor (`scripts/snort-notify.ps1`) et rotation (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` sous les privilèges minimums (`S-1-5-19`), figure l'URL / sujet avec DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), désinfecte les ips internes et tourne la connexion compressée à `C:\Snort\log\archive\`. Un guide complet pour [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-fr).

---

## 5. La retraite du port 53 à Windows 11 (`ipnathlp.dll`)

### Diagnostic médico-légal
Sous Windows 11 et Windows 10, tout en permettant des composants tels que **Hyper-V**,**WSL2**et**Mobile Wireless Coverage Zone (Hotspot)**, le système d'exploitation génère des adaptateurs réseau virtuels (comme `vEthernet (Default Switch)`).

Pour fournir une connectivité à ces adaptateurs virtuels, Windows démarre le service **`SharedAccess` (**). La bibliothèque responsable (`C:\Windows\System32\ipnathlp.dll`) contient un serveur proxy DNS archaïque qui se connecte à `0.0.0.0:53 UDP` en utilisant le drapeau de socket `SO_EXCLUSIVEADDRUSE`.

Cela crée deux problèmes catastrophiques pour tout serveur DNS local:
1. Bloc de liaison **pour AdGuard Home:** AdGuard Home ne peut pas ouvrir `127.0.0.1:53` et `0.0.0.0:53` parce que Windows leur refuse l'accès (`WSAEACCES` / Erreur 10013). AdGuard Home reste relégué à l'écoute uniquement à IPv6 (`[::]:53`).
2. **Navigation Falling (`DNS_PROBE_POSSIBLE`):** Lorsque le navigateur (Brave, Chrome) envoie des requêtes IPv4, ils tombent dans le proxy DNS de `SharedAccess`. Comme ce composant de Windows ne comprend pas la résolution asynchrone de `HTTPS` (Type 65) et Chrome, les requêtes sont suspendues tranquillement, ce qui entraîne une erreur `DNS_PROBE_POSSIBLE`.

### La solution Secure Without Touch Windows binaires (`ipnathlp.dll`)
En utilisant l'analyse des chaînes binaires `ipnathlp.dll`, la clé d'enregistrement native Windows 11 a été identifiée: **`IcsDnsEnabled`**. `ServiceDll` n'est ni modifié ni renommé.

Lors de l'application des commandes suivantes à haute PowerShell, le DNS mandataire de Windows sera désactivé en permanence sans affecter les fichiers protégés du système:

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

Après avoir appliqué cela, le port 53 est libre à 100% de sorte que AdGuard Home sera relié exclusivement à:
* `127.0.0.1:53` (UDP et TCP)
* `::1:53` (UDP et TCP)

---

## 6. Guide de déploiement et d'installation étape par étape

### Étape 1: Dépôt de clonage
Ouvrir PowerShell en tant que **Administrateur** et projet clone:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Étape 2: Exécuter l'installation automatisée
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
L'installateur doit fonctionner en conséquence:
1. Neutralisation de `SharedAccess` dans l'enregistrement (sans modification de `ServiceDll`).
2. Copie d'une configuration blindée `C:\AdGuardHome\AdGuardHome.yaml`.
3. Déploiement des scripts `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` et `decoy_dns.js`.
4. Lien entre les adaptateurs non loopback activés et `127.0.0.1` (`::1` seulement si IPv6 est activé) et chiffre DPAPI de `config\.env`.
5. Enregistrement des tâches programmées (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) et, si `-IncludeSnort` indique, intégration complète de **Snort ids** (`scripts\setup-snort.ps1`).
6. Système acheté DNS cache (`Clear-DnsClientCache`) et exécution de **28** vérifications.

---

## 7. Configuration client et navigation (Brave, Chrome, Firefox)

### Pour les navigateurs Chrome (Brave, Google Chrome, Microsoft Edge)
1. **Évitez DoH interne forcé sur IPS numérique:**
Le chrome valide strictement les certificats SSL lors de l'utilisation directe du DNS-Over-HTTPS. Pour utiliser au mieux le pipeline Tor de la forteresse à 0 ms:
   * Allez à: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * Dans **en utilisant la section DNS sécurisée**, sélectionnez**"avec votre fournisseur de services actuel"** (ou supprimez-le pour une utilisation claire de `127.0.0.1` OS).
2. Client chiffré **Bonjour (ECH):**
Brave et Chrome ont ECH support. Suite à la résolution par AdGuard Home des requêtes HTTPS (Type 65) avec les paramètres du serveur en amont, le navigateur négociera automatiquement ECH avec les sites pris en charge (comme CloudFlare et GitHub), chiffrer le SNI dans la poignée de main TLS.
3. **Relance du navigateur:**
Après l'installation de la forteresse, c'est **fondamental** pour réinitialiser l'ensemble du processus du navigateur (`brave://restart` ou `chrome://restart`) pour vider les outils des sockets à clic mémoire.

---

## 8. Performance et optimisation Caché Optimist

La latence (150 ms - 400 ms par circuit à 3 sauts) est une préoccupation commune aux consultations DNS dans l'ensemble du réseau Tor. Cette architecture résout l'impact sur la navigation en utilisant une stratégie de cache **à deux niveaux**:

1. **Cache généreuse Taille:** `cache_size: 33554432` (32 mégaoctets en RAM, suffisant pour conserver plus de 100 000 noms de domaine).
2. **Caché Optimma (`cache_optimistic: true`):**
Lorsque le TTL expire d'un domaine déjà consulté, AdGuard Home **livre la réponse instantanée à 0 m** au navigateur depuis la mémoire et, en arrière-plan, envoie la requête par l'intermédiaire de Tor pour renouveler le registre. L'utilisateur ne perçoit jamais le retard du circuit Tor.
3. **TTL Force minimale (`cache_ttl_min: 300`):**
Il empêche les TT microscopiques (30 secondes) de forcer des résolutions répétées inutiles.

---

## 9. Suite de vérification et de diagnostic de Vire

Le dépôt comprend un outil de surveillance `scripts\test_fortress.ps1` intégral. Faites-le à tout moment:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Résultats des essais de référence:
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

Pour valider indépendamment qu'il n'y a pas de fuite, cache trompeur ou de services arrêtés (négatif anti- `8.8.8.8` / `853`, `dnssec-failed.org`, réel IP Tor, croissance en octets de `alert.ids`, récupération destructrice `Stop-Service` et intégrité **[Vérifie](Verificacion-Cero-Confianza-y-Auditorias-fr)**.

---

## 10. Copies de maintenance, de sécurité et de récupération

### Copie de sécurité rapide
Exécutez avec PowerShell pour sauvegarder la configuration et les règles:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Vérification des registres en temps réel
* Registre **du chien de garde:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log of Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log de la circulation des sièges:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* Alertes de poussée **Security et Watcher:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Matrice de résolution des problèmes (Troubleshooting)

| Symptômes observés | cause racinaire probable | Solution immédiate |
| :--- | :--- | :--- |
| Le navigateur affiche `DNS_PROBE_POSSIBLE` tout en ouvrant n'importe quel web. | Le navigateur a ouvert les sockets résiduels ou `SharedAccess` a pris le port 53. | 1. Lancez `scripts\test_fortress.ps1`. <br/> 2. Redémarrez le navigateur avec `brave://restart`. <br/> 3. Purge le cache Windows avec `Clear-DnsClientCache`. |
| Le port SOCKS5 `9050` donne une erreur de connexion. | Le service de Tor a été ou est actuellement mis à niveau pour atteindre le consensus sur son réseau. | Exécutez `Restart-Service tor -Force` et attendez 5 secondes pour régler les 3 sauts. |
| AdGuard Home ne commence pas par "port en cours d'utilisation". | Un autre processus ou service Windows a essayé d'ouvrir le port 53. | Exécuter l'étape 1 de `scripts\install_fortress.ps1` pour attribuer le port exclusivement à AdGuard Home. |
| Les pages se chargent lentement au premier accès après avoir activé le PC. | La cache de AdGuard Home est froide et Tor négocie ses premiers circuits DoH. | Normal pendant les 60 premières secondes après le départ. Une fois le cache optimiste rempli, les réponses sont livrées en 0 ms. |
| Le navigateur affiche `ERR_ADDRESS_INVALID` dans un service dédié (p. 3) e. g `netflix.com`). | Snort est passif et ne bloque pas le trafic. AdGuard Home retourne `0.0.0.0` en utilisant `filtering.blocked_services.ids` ou une règle locale. | Vérifiez `filtering.blocked_services.ids` à `C:\AdGuardHome\AdGuardHome.yaml` (ou panneau web) et exécutez `Clear-DnsClientCache`. |
| `snort.exe -V` ou `SnortIDS` ont échoué par DLLs Winpchap x86 ou Driver Npcap. | L'installateur Snort Win64 quitte les DLLs x86 à `C:\Snort\bin\`. | Il exécute `scripts\setup-snort.ps1` (à distance DLS x86 et défie `C:\Windows\System32\Npcap` à `PATH` sans toucher `WinDivert`) et valide avec `COMPROBAR_SNORT.cmd`. |
| Sans Internet à l'université / portail captif ou à la lumière d'un VPN. | `failsafe-dns.ps1` voit `127.0.0.1:53` vivant (non-urgence), écrase VPN DNS ou bloque `:53` / NRPT ou `HaGeZi filter_52` / `GoodbyeDPI` / Tor affrontement avec le réseau. | Appliquer la coexistence (`-Profile censorship` + `tor-bridges.ps1` + exception VPN) ou une pause claire des tâches de surveillance + `failsafe-dns.ps1 -Restore`. Voir [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-fr). |
| Tous les DNS externes donnent `SERVFAIL` après le début ou le changement de montre / hibernation. | Horloge système rapide (invalide DNSSEC / Tor), profil `privacy` avec UDP `:53` pris ou vieilles prises après Dock / hibernation. | Heure synchronisée (`w32tm /resync /force`), retour à `-Profile tor` si vous êtes un réseau public, ou remise à zéro `tor` et `AdGuardHome_Fortress_DoHBridge`. |

---

Manuel *préparé et entretenu par [Jpscalero](https://github.com/jpscalero). Projet protégé sous licence open source MIT.*
