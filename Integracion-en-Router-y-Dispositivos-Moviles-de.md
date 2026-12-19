# 📡 Integration mit Router und mobilen Geräten (All Network)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Aktualisiert v2.2.10 (2026-12-18):**-Dokumentation nach v2.2.10 (verifiziertes Installationsprogramm, 12 Sprachen und aktualisiertes Problemlösungshandbuch). [Sprachen](Idiomas-de) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Selbst wenn die Festung mit Ihrem Windows 11-Hauptteam (`192.168.1.50`) installiert ist, können Sie den Perimetralschutz, den Tor- und Sentinel-KI-Tunnel auf **alle Geräte Ihres Hauses oder Ihres kleinen Büros** (Android / iOS-Smartphones, Smart-TVs, Videospielkonsolen und IoT-Geräte) erweitern.

---

## 🏠 1. Konfiguration der Routerebene (Whole Network)

Beim Einrichten der IP des Computers, auf dem sich die Festung als primärer DNS-Server auf dem DHCP-Server des Routers befindet, erbt jedes Gerät, das eine Verbindung zum WLAN- oder Ethernet-Netzwerk herstellt, automatisch Schutz, ohne zusätzliche Software zu installieren.

### Allgemeine Schritte:
1. Zugriff auf die Weboberfläche Ihres Routers (normalerweise `http://192.168.1.1` oder das Gateway des lokalen Netzwerks).
2. Zum **Local Network Setup Section (LAN)**>**DHCP** Server.
3. Sucht **DNS-Server**:
   * **DNS Primär:** Geben Sie die lokale IP-Adresse Ihres Computers mit der Festung ein (Beispiel: `192.168.1.50`.
   * **DNS Sekundär:** **DIJALO IN BLANCO** oder setzen Sie die gleiche IP (`192.168.1.50`).
   > [!CAUTION]
   > **Niemals ein sekundäres öffentliches DNS (wie 8.8.8.8 oder 1.1.1.1)** einführen. Moderne Betriebssysteme senden Anfragen an beide Server gleichzeitig oder alternativ, was dazu führt, dass einige Ihrer Anfragen ohne Schutz oder Filterung aus dem Tor-Tunnel austreten.
4. Speichern Sie die Änderungen und setzen Sie den Router zurück, um die Konzessionen zu erneuern (*DHCP leaset*).

---

## 🔒 2. Anti-Bypass am Router (Advanced Firewall)

Viele IoT-Geräte (wie Google Chromecast, Samsung / LG Smart TV oder Roku) haben feste DNS-Adressen, die in ihrer Firmware codiert sind (wie `8.8.8.8` oder `8.8.4.4`), und ignorieren DHCP-Serveroptionen.

Wenn Sie einen erweiterten Router (**OpenWt**,**pfSense**,**OPNsense**,**MikroTik**oder Firmware**Assuchrt-Merlin**) verwenden, können Sie das Routing mittels Firewall-Regeln erzwingen:

### Regel 1: Port 53 (NAT Port Forwarding)
Erfassen Sie jede DNS-Anfrage, die versucht, ins Internet zu gelangen, und senden Sie sie an AdGuard Home zurück:
* **Protokoll:** UDP und TCP
* **Herkunftshafen:** Jeder Port
* **Zielhafen:** `53`
* **Redirection Ziel:** `192.168.1.50:53`

> [!TIP]
> Wenn Sie **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` – `1000051`) und Discovery (`SID 1000060` – `1000062`) aktiviert wurden, werden sofort IoT-Geräte erkannt, die externe DNS-Server (`8.8.8.8`) konsultieren oder das lokale Netzwerk `mDNS` / `LLMNR` ankündigen möchten.

### Regel 2: DNS erweitern (DoT)
Es verhindert, dass Geräte, die DoT am Port 853 verwenden, lokale Filter überspringen:
* **Aktion:** `REJECT` oder `DROP`
* **Protokoll:**
* **Zielhafen:** `853`

---

## 📱 3. Einrichtung mobiler Geräte

### Android (mit dem lokalen WLAN verbunden)
1. Gehen Sie zu **Einstellungen** > **Netzwerk & Internet** > **Wi-Fi**.
2. Halten Sie Ihr WLAN-Netz gedrückt und wählen Sie **Netzwerk ändern** (oder das Zahnradsymbol).
3. Klappen Sie **Erweiterte Optionen** > **IP-Einstellungen** auf > Wechseln Sie von *DHCP* zu **Statisch**.
4. Geben Sie ein:
   * **DNS 1:** `192.168.1.50` (IP-Adresse Ihres AdGuard Home-Servers).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. Gehen Sie zu **Einstellungen** > **Wi-Fi**.
2. Tippen Sie neben Ihrem verbundenen WLAN-Netz auf die Schaltfläche **(i)**.
3. Scrollen Sie nach unten und wählen Sie **DNS konfigurieren** > Wechseln Sie zu **Manuell**.
4. Entfernen Sie vorhandene Server und fügen Sie nur hinzu:
   * `192.168.1.50`

---

## 🌍 4. Schutz außerhalb des Hauses (VPN RoadWarrior mit WireGuard / Tailscale)

Um die Festung (AdGuard Home + Tor) zu genießen, während Sie mobile Daten oder öffentliche WLAN-Netzwerke außerhalb Ihres Hauses nutzen:

```mermaid
flowchart LR
    Mobile["📱 Mobilfunk 4G/5G / öffentliches Wi-Fi-Netz"] -->|Verschlüsselter WireGuard/Tailscale-Tunnel| HomeHost["💻 Fortress-Server (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (Port 53)"]
    AGH --> Tor["🧅 Tor-SOCKS5-Schaltkreis"]
    Tor --> Internet["🌍 Neutrales DoH / Unbound"]
```

1. Installieren Sie **Tailscale**oder**WireGuard** auf Ihrer Festungsmaschine.
2. Konfigurieren Sie AdGuard Home, um die virtuelle Schnittstelle des VPN zu hören (das Hinzufügen der dedizierten IP von Tailscale zu `bind_hosts` bei `AdGuardHome.yaml`).
3. Wählen Sie in der mobilen App von Tailscale die Festungsmaschine als Ihren **Global Nameserer**aus und aktivieren Sie das lokale**Override DNS**.
4. **Ergebnis:** All Ihr mobiler DNS-Datenverkehr außerhalb Ihres Hauses führt zu Ihrem PC und wird über AdGuard Home über das Tor-Netzwerk verlassen.

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
