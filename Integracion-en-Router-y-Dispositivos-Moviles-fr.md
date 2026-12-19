# Intégration 📡 avec routeur et appareils mobiles (Tous réseaux)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Mise à jour v2.2.10 (2026-12-18): Documentation** alignée sur v2.2.10 (installateur vérifié, 12 langues et guide de solution de problème mis à jour). Langues [Langues](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Même si la forteresse est installée avec votre équipe principale Windows 11 (`192.168.1.50`), vous pouvez étendre sa protection périmétral, le tunnel Tor et Sentinel AI à **tous les appareils de votre maison ou petit bureau** (smartphones Android / iOS, téléviseurs intelligents, consoles de jeux vidéo et appareils IoT).

---

## 🏠 1. Configuration du niveau du routeur (Whole Network)

Lors de la configuration de l'IP de la machine où la forteresse réside comme serveur DNS primaire sur le serveur DHCP du routeur, tout périphérique qui se connecte au réseau Wi-Fi ou Ethernet héritera automatiquement de la protection sans installer de logiciel supplémentaire.

### Étapes générales:
1. Accédez à l'interface web de votre routeur (généralement `http://192.168.1.1` ou passerelle du réseau local).
2. Vers la section de configuration du réseau local **(LAN)**>**DHCP** Server.
3. **Localiser les serveurs DNS:**
   * **DNS Primaire:** Entrez l'adresse IP locale de votre ordinateur avec la forteresse (exemple: `192.168.1.50`).
   * **DNS Secondaire:** **DIJALO IN BLANCO** ou mettre le même IP (`192.168.1.50`).
   > [!CAUTION]
   > **Ne jamais introduire de DNS public secondaire (en 8.8.8.8 ou 1.1.1.1)**. Les systèmes d'exploitation modernes envoient des demandes de renseignements aux deux serveurs simultanément ou alternativement, ce qui entraîne certaines de vos demandes qui fuient le tunnel Tor sans protection ni filtrage.
4. Enregistrer les modifications et réinitialiser le routeur pour renouveler les concessions (*DHCP loue*).

---

## 🔒 2. Anti-dépassement au routeur (pare-feu avancé)

De nombreux appareils IoT (comme Google Chromecast, Samsung / LG Smart TV ou Roku) ont fixé des adresses DNS encodées dans leur firmware (comme `8.8.8.8` ou `8.8.4.4`), ignorant les options de serveur DHCP.

Si vous utilisez un routeur avancé (**OpenWt**,**pfSense**,**OPNsense**,**MikroTik**ou firmware**Assuchrt-Merlin**), vous pouvez forcer le routage au moyen de règles pare-feu:

### Règle 1: Port 53 (transfert de port NAT)
Saisir toute demande DNS qui tente de sortir sur Internet et de les renvoyer à AdGuard Home:
* **Protocole:** UDP et TCP
* **Port d'origine:** Tout port
* **Port de destination:** `53`
* **Redirection Destination:** `192.168.1.50:53`

> [!TIP]
> Si vous avez été activé **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` – `1000051`) et la découverte (`SID 1000060` – `1000062`) détecte immédiatement les périphériques IoT qui cherchent à consulter des serveurs DNS externes (`8.8.8.8`) ou à annoncer le réseau local `mDNS` / `LLMNR`.

### Règle 2: Expand DNS (DoT)
Il empêche les appareils utilisant DoT au port 853 de sauter les filtres locaux:
* **Action:** `REJECT` ou `DROP`
* **Protocole:** TCP
* **Port de destination:** `853`

---

## 📱 3. Configuration des appareils mobiles

### Android (connecté au réseau Wi-Fi local)
1. Allez dans **Paramètres** > **Réseau et Internet** > **Wi-Fi**.
2. Appuyez longuement sur votre réseau Wi-Fi et sélectionnez **Modifier le réseau** (ou l'icône d'engrenage).
3. Développez **Options avancées** > **Paramètres IP** > Passez de *DHCP* à **Statique**.
4. Saisissez :
   * **DNS 1 :** `192.168.1.50` (adresse IP de votre serveur AdGuard Home).
   * **DNS 2 :** `192.168.1.50`.

### Apple iOS / iPadOS
1. Allez dans **Réglages** > **Wi-Fi**.
2. Touchez le bouton d'information **(i)** à côté de votre réseau Wi-Fi connecté.
3. Faites défiler vers le bas et sélectionnez **Configurer le DNS** > Passez à **Manuel**.
4. Supprimez tout serveur existant et ajoutez uniquement :
   * `192.168.1.50`

---

## 🌍 4. Protection Out of House (VPN RoadWarrior avec WireGuard / Tailscale)

Pour profiter de la forteresse (AdGuard Home + Tor) tout en utilisant des données mobiles ou des réseaux WiFi publics en dehors de votre maison:

```mermaid
flowchart LR
    Mobile["📱 Mobile en 4G/5G / réseau Wi-Fi public"] -->|Tunnel chiffré WireGuard/Tailscale| HomeHost["💻 Serveur Forteresse (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (port 53)"]
    AGH --> Tor["🧅 Circuit Tor SOCKS5"]
    Tor --> Internet["🌍 DoH neutre / Unbound"]
```

1. Installez **Tailscale**ou**WireGuard** sur votre machine de forteresse.
2. Configurez AdGuard Home pour écouter l'interface virtuelle du VPN (ajout de l'IP dédié de Tailscale à `bind_hosts` à `AdGuardHome.yaml`).
3. Dans l'application mobile de Tailscale, sélectionnez la machine de forteresse comme votre **Global Nameser**et activez local**Override DNS**.
4. **Résultat:** Tout votre trafic DNS mobile à l'extérieur de la maison voyagera dans votre PC et quittera le réseau Tor via AdGuard Home.

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
