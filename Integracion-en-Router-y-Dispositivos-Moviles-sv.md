# 📡 Integration med router och mobila enheter (allt nätverk)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **uppdaterad v2.2.10 (2026-12-18):**-dokumentation anpassad till v2.2.10 (verifierad installatör, 12 språk och uppdaterad problemlösningsguide). [språk](Idiomas-sv) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Även om fästningen är installerad med ditt Windows 11 (`192.168.1.50`) huvudteam, kan du utöka sitt perimetrala skydd, Tor och Sentinel AI tunnel till **alla enheter i ditt hem eller små kontor** (Android / iOS smartphones, smarta TV-apparater, videospel konsoler och IoT-enheter).

---

## 🏠 1. Routernivåkonfiguration (Whole Network)

När du ställer in IP på maskinen där fästningen ligger som den primära DNS-servern på routerns DHCP-server, kommer alla enheter som ansluter till Wi-Fi- eller Ethernet-nätverket automatiskt att ärva skydd utan att installera ytterligare programvara.

### Allmänna steg:
1. Få tillgång till routerns webbgränssnitt (vanligtvis `http://192.168.1.1` eller lokala nätverkets gateway).
2. Till **Local Network Setup Section (LAN)** > **DHCP** Server.
3. Lokaliserar **DNS-servrar**:
   * **DNS Primär:** Ange din dators lokala IP-adress med fästningen (exempel: `192.168.1.50`).
   * **DNS Sekundär:** **DIJALO I BLANCO** eller sätta samma IP (`192.168.1.50`).
   > [!CAUTION]
   > **introducerar aldrig en sekundär offentlig DNS (som 8.8.8.8 eller 1.1.1.1)**. Moderna operativsystem skickar förfrågningar till båda servrarna samtidigt eller alternativt, vilket leder till att några av dina förfrågningar läcker ut ur Tor-tunneln utan skydd eller filtrering.
4. Spara ändringarna och återställa routern för att förnya eftergifterna (*DHCP hyr*).

---

## 🔒 2. Anti-Bypass på Router (Avancerad brandvägg)

Många IoT-enheter (till exempel Google Chromecast, Samsung / LG Smart TV eller Roku) har fasta DNS-adresser kodade i sin firmware (till exempel `8.8.8.8` eller `8.8.4.4`), ignorerar DHCP-serveralternativ.

Om du använder en avancerad router (**OpenWt**, **pfSense**, **OPNsense**, **MikroTik** eller firmware **Assuchrt-Merlin**), kan du tvinga routing med hjälp av brandväggsregler:

### Regel 1: Port 53 (NAT Port Forwarding)
Fånga någon DNS-begäran som försöker komma ut på Internet och skicka dem tillbaka till AdGuard Home:
* **Protocol:** UDP och TCP
* **Port of Origin:** Alla portar
* **Port of Destination:** `53`
* **omdirigeringsdestination:** `192.168.1.50:53`

> [!TIP]
> Om du har aktiverats **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` - `1000051`) och upptäckt (`SID 1000060` - `1000062`) upptäcker omedelbart IoT-enheter som försöker konsultera externa DNS-servrar (`8.8.8.8`) eller att meddela `mDNS` / `LLMNR` lokalt nätverk.

### Regel 2: Expandera DNS (DoT)
Det förhindrar enheter som använder DoT i port 853 för att hoppa över lokala filter:
* **Åtgärd:** `REJECT` eller `DROP`
* **Protocol:** TCP
* **Port of Destination:** `853`

---

## 📱 3. Mobile Devices Setup

### Android (ansluten till lokalt trådlöst nätverk)
1. Gå till **** Justeringar > **Red och Internet** > **Wi-Fi**.
2. Håll ditt Wi-Fi och välj **för att ändra** (eller Gear Icon).
3. Utveckla **Avancerade alternativ** > **IP-justeringar** > Ändra *DHCP* en **Static**.
4. Enter:
   * **DNS 1:** `192.168.1.50` (IP från din AdGuard Home-server).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / ipadOS
1. Gå till **** Justeringar > **Wi-Fi**.
2. Rör informationsknappen **(i)** med ditt anslutna WiFi-nätverk.
3. Vik ner och välj **Configure** DNS > Byt till **Manual**.
4. Eliminerar någon befintlig server och lägger bara till:
   * `192.168.1.50`

---

## 🌍 4. Skydd av hus (VPN RoadWarrior med WireGuard / Tailscale)

För att njuta av fästningen (AdGuard Home + Tor) när du använder mobildata eller offentliga WiFi-nät utanför ditt hem:

```mermaid
flowchart LR
    Mobile["📱 Móvil en 4G/5G / Red Wi-Fi Pública"] -->|Túnel Cifrado WireGuard/Tailscale| HomeHost["💻 Servidor Fortaleza (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (Puerto 53)"]
    AGH --> Tor["🧅 Circuito Tor SOCKS5"]
    Tor --> Internet["🌍 DoH Neutral / Unbound"]
```

1. Installera **Tailscale** eller **WireGuard** på din fästningsmaskin.
2. Konfigurera AdGuard Home för att lyssna på VPN: s virtuella gränssnitt (lägga till Tailscales dedikerade IP till `bind_hosts` på `AdGuardHome.yaml`).
3. I Tailscales mobilapp väljer du fästningsmaskinen som din **Global Nameserer** och aktiverar lokal **Override DNS**.
4. **Resultat:** All din mobila DNS-trafik hemifrån kommer att resa chiffer till din dator och kommer att lämna via Tor-nätverket genom AdGuard Home.

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
