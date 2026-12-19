# Integracja 📡 z urządzeniami Router i Mobile (All Network)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18): Dokumentacja** zgodna z v2.2.10 (zweryfikowany instalator, 12 języków i zaktualizowany poradnik rozwiązania problemu). [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Nawet jeśli twierdza jest zainstalowana z głównym zespołem Windows 11 (`192.168.1.50`), można rozszerzyć ochronę perymetralną, Tor i Sentinel AI tunelu do **wszystkie urządzenia domu lub małego biura** (smartfony Android / iOS, inteligentne telewizory, konsole gier wideo i urządzenia IoT).

---

## 🏠 1. Konfiguracja poziomu routera (cała sieć)

Podczas konfiguracji IP maszyny, w której forteca znajduje się jako główny serwer DNS na serwerze DHCP routera, każde urządzenie podłączone do sieci Wi- Fi lub Ethernet automatycznie odziedziczy ochronę bez instalowania dodatkowego oprogramowania.

### Działania ogólne:
1. Dostęp do interfejsu internetowego routera (zazwyczaj `http://192.168.1.1` lub bramy sieci lokalnej).
2. Do **Lokalna sekcja konfiguracji sieci (LAN)**>**DHCP** Serwer.
3. Lokalizuje serwery **DNS**:
   * **DNS Primary:** Wpisz lokalny adres IP komputera z fortecą (przykład: `192.168.1.50`).
   * **DNS Secondary:** **DIJALO IN BLANCO** lub umieścić ten sam OD (`192.168.1.50`).
   > [!CAUTION]
   > **Nigdy nie wprowadza wtórnego publicznego DNS (jako 8.8.8.8 lub 1.1.1.1)**. Nowoczesne systemy operacyjne wysyłają zapytania na oba serwery jednocześnie lub alternatywnie, co prowadzi do wycieku niektórych zapytań z tunelu Tor bez ochrony lub filtrowania.
4. Zapisz zmiany i zresetuj router, aby odnowić koncesje (*DHCP leasingu*).

---

## 🔒 2. Przeciw-Bypass na Router (Zaawansowana Firewall)

Wiele urządzeń IoT (takich jak Google Chromecast, Samsung / LG Smart TV lub Roku) ma stałe adresy DNS zakodowane w ich firmware (takich jak `8.8.8.8` lub `8.8.4.4`), ignorując opcje serwera DHCP.

Jeśli używasz zaawansowanego routera (**OpenWt**,**pfSense**,**OPNsense**,**MikroTik**lub firmware**Assuchhrt- Merlin**), możesz wymusić routing za pomocą zasad firewall:

### Zasada 1: Port 53 (Przekazywanie portów NAT)
Uchwyć każdy wniosek DNS, który próbuje dostać się do Internetu i wysłać je z powrotem do AdGuard Home:
* **Protokół:** UDP i TCP
* **Port pochodzenia:** Każdy port
* **Port przeznaczenia:** `53`
* **Przekierowanie miejsca przeznaczenia:** `192.168.1.50:53`

> [!TIP]
> Jeśli użytkownik został aktywowany **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` - `1000051`) i odkrycie (`SID 1000060` - `1000062`) natychmiast wykrywa urządzenia IoT, które chcą skonsultować się z zewnętrznymi serwerami DNS (`8.8.8.8`) lub ogłosić sieć lokalną `mDNS` / `LLMNR`.

### Zasada 2: Expand DNS (DoT)
Uniemożliwia to omijanie lokalnych filtrów przy użyciu urządzeń DoT w porcie 853:
* **Działanie:** `REJECT` lub `DROP`
* **Protokół:** TCP
* **Port przeznaczenia:** `853`

---

## 📱 3. Ustawienia urządzeń mobilnych

### Android (połączony z lokalną siecią Wi-Fi)
1. Przejdź do **Ustawienia** > **Sieć i internet** > **Wi-Fi**.
2. Przytrzymaj swoją sieć Wi-Fi i wybierz **Modyfikuj sieć** (lub ikonę koła zębatego).
3. Rozwiń **Opcje zaawansowane** > **Ustawienia IP** > Zmień z *DHCP* na **Statyczne**.
4. Wprowadź:
   * **DNS 1:** `192.168.1.50` (adres IP serwera AdGuard Home).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. Przejdź do **Ustawienia** > **Wi-Fi**.
2. Dotknij przycisku informacji **(i)** obok połączonej sieci Wi-Fi.
3. Przewiń w dół i wybierz **Konfiguruj DNS** > Zmień na **Ręcznie**.
4. Usuń istniejące serwery i dodaj wyłącznie:
   * `192.168.1.50`

---

## 🌍 4. Ochrona poza domem (VPN RoadWarrior with WireGuard / Tailscale)

Aby cieszyć się twierdzą (AdGuard Home + Tor) podczas korzystania z danych mobilnych lub publicznych sieci WiFi poza domem:

```mermaid
flowchart LR
    Mobile["📱 Telefon 4G/5G / publiczna sieć Wi-Fi"] -->|Zaszyfrowany tunel WireGuard/Tailscale| HomeHost["💻 Serwer Forteca (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (port 53)"]
    AGH --> Tor["🧅 Obwód Tor SOCKS5"]
    Tor --> Internet["🌍 Neutralny DoH / Unbound"]
```

1. Instalacja **Skala**lub**WireGuard** na maszynie fortecy.
2. Konfiguracja AdGuard Home do wysłuchania wirtualnego interfejsu VPN (dodanie dedykowanego IP Tailscale do `bind_hosts` w `AdGuardHome.yaml`).
3. W aplikacji mobilnej Tailscale wybierz maszynę fortecy **Global Nameserer**i aktywować lokalne**Nadwyżka DNS**.
4. **Wynik:** Wszystkie Twoje mobilne DNS ruchu poza domem będzie podróżować szyfr do komputera i wyjdzie przez sieć Tor przez AdGuard Home.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
