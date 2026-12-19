# Integrazione 📡 con Router e dispositivi mobili (Tutta la rete)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Aggiornato v2.2.10 (2026-12-18): Documentazione** allineata con v2.2.10 (installatore verificato, 12 lingue e aggiornamento della soluzione dei problemi). [Lingue](Idiomas-it) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Anche se la fortezza è installata con il vostro team principale di Windows 11 (`192.168.1.50`), è possibile estendere la sua protezione perimetrale, Tor e Sentinel AI tunnel a **tutti i dispositivi della vostra casa o piccolo ufficio** (Android / iOS smartphone, smart TV, console di videogiochi e dispositivi IoT).

---

## 🏠 1. Configurazione del livello Router (Rete Intera)

Quando si imposta l'IP della macchina in cui la fortezza risiede come server DNS principale sul server DHCP del router, qualsiasi dispositivo che si collega alla rete Wi-Fi o Ethernet eredita automaticamente la protezione senza installare software aggiuntivi.

### Passi generali:
1. Accedere all'interfaccia web del router (solitamente `http://192.168.1.1` o gateway della rete locale).
2. Alla sezione di configurazione di rete locale **(LAN)**>**DHCP** Server.
3. **Individua i server DNS:**
   * **DNS principale:** Inserisci l'indirizzo IP locale del tuo computer con la fortezza (esempio: `192.168.1.50`).
   * **DNS Secondary:** **DIJALO IN BLANCO** o mettere lo stesso IP (`192.168.1.50`).
   > [!CAUTION]
   > **Non introdurre mai un DNS pubblico secondario (come 8.8.8.8 o 1.1.1.1)**. I moderni sistemi operativi inviano richieste a entrambi i server simultaneamente o in alternativa, portando ad alcune delle vostre richieste che escono dal tunnel Tor senza protezione o filtraggio.
4. Salvare le modifiche e ripristinare il router per rinnovare le concessioni (*DHCP leasing*).

---

## 🔒 2. Anti-Bypass al Router (Advanced Firewall)

Molti dispositivi IoT (come Google Chromecast, Samsung / LG Smart TV o Roku) hanno indirizzi DNS fissi codificati nel loro firmware (come `8.8.8.8` o `8.8.4.4`), ignorando le opzioni del server DHCP.

Se si utilizza un router avanzato (**OpenWt**,**pfSense**,**OPNsense**,**MikroTik**o firmware**Assuchrt-Merlin**), è possibile forzare il routing del firewall:

### Articolo 1: Port 53 (NAT Port Forwarding)
Cattura qualsiasi richiesta DNS che cerca di uscire su Internet e inviarli a AdGuard Home:
* **Protocollo:** UDP e TCP
* **Port of Origin:** Qualsiasi porto
* **Port of Destination:** `53`
* **Redirection Destinazione:** `192.168.1.50:53`

> [!TIP]
> Se sei stato attivato **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` – `1000051`) e scoperta (`SID 1000060` – `1000062`) rileva immediatamente i dispositivi IoT che cercano di consultare server DNS esterni (`8.8.8.8`) o annunciare `mDNS` / `LLMNR` rete locale.

### Articolo 2: Expand DNS (DoT)
Previene i dispositivi che utilizzano DoT alla porta 853 per saltare i filtri locali:
* **Azione:** `REJECT` o `DROP`
* **Protocollo:** TCP
* **Port of Destination:** `853`

---

## 📱 3. Impostazione dispositivi mobili

### Android (connesso alla rete Wi-Fi locale)
1. Vai su **Impostazioni** > **Rete e Internet** > **Wi-Fi**.
2. Tieni premuta la rete Wi-Fi e seleziona **Modifica rete** (o l'icona a ingranaggio).
3. Espandi **Opzioni avanzate** > **Impostazioni IP** > Passa da *DHCP* a **Statico**.
4. Inserisci:
   * **DNS 1:** `192.168.1.50` (IP del tuo server AdGuard Home).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. Vai su **Impostazioni** > **Wi-Fi**.
2. Tocca il pulsante di informazioni **(i)** accanto alla rete Wi-Fi connessa.
3. Scorri verso il basso e seleziona **Configura DNS** > Passa a **Manuale**.
4. Rimuovi eventuali server esistenti e aggiungi solo:
   * `192.168.1.50`

---

## 🌍 4. Protezione fuori casa (VPN RoadWarrior con WireGuard / Tailscale)

Per godere della fortezza (AdGuard Home + Tor) utilizzando i dati mobili o reti WiFi pubbliche fuori casa:

```mermaid
flowchart LR
    Mobile["📱 Mobile in 4G/5G / rete Wi-Fi pubblica"] -->|Tunnel cifrato WireGuard/Tailscale| HomeHost["💻 Server Fortezza (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (porta 53)"]
    AGH --> Tor["🧅 Circuito Tor SOCKS5"]
    Tor --> Internet["🌍 DoH neutro / Unbound"]
```

1. Installare **Tailscale**o**WireGuard** sulla macchina della fortezza.
2. Configurare AdGuard Home per ascoltare l'interfaccia virtuale della VPN (aggiungere l'IP dedicato di Tailscale a `bind_hosts` a `AdGuardHome.yaml`).
3. Nell'app mobile di Tailscale, selezionare la macchina fortezza come il vostro **Global Nameserer**e attivare**locale Override DNS**.
4. **Risultato:** Tutto il traffico DNS mobile fuori casa si sposta cifrare al PC e partirà attraverso la rete Tor tramite AdGuard Home.

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
