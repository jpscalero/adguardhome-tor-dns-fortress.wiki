# 📡 Integration with Router and Mobile Devices (All Network)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Updated v2.2.10 (2026-12-18):** documentation aligned with v2.2.10 (verified installer, 12 languages and updated problem solution guide). [Languages](Idiomas-en) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Even if the fortress is installed with your Windows 11 (`192.168.1.50`) main team, you can extend its perimetral protection, Tor and Sentinel AI tunnel to **all the devices of your home or small office** (Android / iOS smartphones, smart TVs, video game consoles and IoT devices).

---

## 🏠 1. Router level configuration (Whole Network)

When setting up the IP of the machine where the fortress resides as the primary DNS server on the DHCP server of the router, any device that connects to the Wi-Fi or Ethernet network will automatically inherit protection without installing additional software.

### General steps:
1. Access your router's web interface (usually `http://192.168.1.1` or local network's gateway).
2. To the **Local Network Setup Section (LAN)**>**DHCP** Server.
3. Locates **DNS servers**:
   * **DNS Primary:** Enter your computer's local IP address with the fortress (example: `192.168.1.50`).
   * **DNS Secondary:** **DIJALO IN BLANCO** or put the same IP (`192.168.1.50`).
   > [!CAUTION]
   > **Never introduce a secondary public DNS (as 8.8.8.8 or 1.1.1.1)**. Modern operating systems send inquiries to both servers simultaneously or alternatively, leading to some of your inquiries leaking out of the Tor tunnel without protection or filtering.
4. Save the changes and reset the router to renew the concessions (*DHCP leases*).

---

## 🔒 2. Anti-Bypass at Router (Advanced Firewall)

Many IoT devices (such as Google Chromecast, Samsung / LG Smart TV or Roku) have fixed DNS addresses encoded in their firmware (such as `8.8.8.8` or `8.8.4.4`), ignoring DHCP server options.

If you are using an advanced router (**OpenWt**,**pfSense**,**OPNsense**,**MikroTik**or firmware**Assuchrt-Merlin**), you can force routing by means of firewall rules:

### Rule 1: Port 53 (NAT Port Forwarding)
Capture any DNS request that tries to get out onto the Internet and send them back to AdGuard Home:
* **Protocol:** UDP and TCP
* **Port of Origin:** Any port
* **Port of Destination:** `53`
* **Redirection Destination:** `192.168.1.50:53`

> [!TIP]
> If you have been activated **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` – `1000051`) and discovery (`SID 1000060` – `1000062`) immediately detects IoT devices that seek to consult external DNS servers (`8.8.8.8`) or to announce `mDNS` / `LLMNR` local network.

### Rule 2: Expand DNS (DoT)
It prevents devices using DoT at port 853 to skip local filters:
* **Action:** `REJECT` or `DROP`
* **Protocol:** TCP
* **Port of Destination:** `853`

---

## 📱 3. Mobile Devices Setup

### Android (connected to the local Wi-Fi network)
1. Go to **Settings** > **Network & internet** > **Wi-Fi**.
2. Touch and hold your Wi-Fi network and select **Modify network** (or the gear icon).
3. Expand **Advanced options** > **IP settings** > Change from *DHCP* to **Static**.
4. Enter:
   * **DNS 1:** `192.168.1.50` (IP address of your AdGuard Home server).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. Go to **Settings** > **Wi-Fi**.
2. Tap the **(i)** information button next to your connected Wi-Fi network.
3. Scroll down and select **Configure DNS** > Change to **Manual**.
4. Remove any existing server and add only:
   * `192.168.1.50`

---

## 🌍 4. Protection Out of House (VPN RoadWarrior with WireGuard / Tailscale)

To enjoy the fortress (AdGuard Home + Tor) while using mobile data or public WiFi networks outside your home:

```mermaid
flowchart LR
    Mobile["📱 Mobile on 4G/5G / public Wi-Fi network"] -->|WireGuard/Tailscale encrypted tunnel| HomeHost["💻 Fortress server (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (port 53)"]
    AGH --> Tor["🧅 Tor SOCKS5 circuit"]
    Tor --> Internet["🌍 Neutral DoH / Unbound"]
```

1. Install **Tailscale**or**WireGuard** onto your fortress machine.
2. Configure AdGuard Home to listen to the VPN's virtual interface (adding Tailscale's dedicated IP to `bind_hosts` at `AdGuardHome.yaml`).
3. In Tailscale's mobile app, select the fortress machine as your **Global Nameserer**and activate local**Override DNS**.
4. **Result:** All your mobile DNS traffic out of home will travel cipher to your PC and will leave through the Tor network through AdGuard Home.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
