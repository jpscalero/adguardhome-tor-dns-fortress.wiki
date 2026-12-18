# 📡 Integración en Router y Dispositivos Móviles (Toda la Red)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Actualizado v2.2.10 (2026-12-18):** documentación alineada con v2.2.10 (instalador verificado, 12 idiomas y guía de solución de problemas actualizada). · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Aunque la fortaleza esté instalada en tu equipo principal Windows 11 (`192.168.1.50`), puedes extender su protección perimetral, túnel Tor y Centinela AI a **todos los dispositivos de tu hogar o pequeña oficina** (smartphones Android/iOS, televisores inteligentes, consolas de videojuegos y dispositivos IoT).

---

## 🏠 1. Configuración a Nivel de Router (Toda la Red)

Al configurar la IP de la máquina donde reside la fortaleza como el servidor DNS primario en el servidor DHCP del router, cualquier dispositivo que se conecte a la red Wi-Fi o Ethernet heredará automáticamente la protección sin necesidad de instalar software adicional.

### Pasos Generales:
1. Accede a la interfaz web de tu router (habitualmente `http://192.168.1.1` o la puerta de enlace de tu red local).
2. Dirígete a la sección de **Configuración de Red Local (LAN)** > **Servidor DHCP**.
3. Localiza los campos de **Servidores DNS**:
   * **DNS Primario:** Introduce la dirección IP local de tu equipo con la fortaleza (ejemplo: `192.168.1.50`).
   * **DNS Secundario:** **DÉJALO EN BLANCO** o pon la misma IP (`192.168.1.50`).
   > [!CAUTION]
   > **Nunca introduzcas un DNS público secundario (como 8.8.8.8 o 1.1.1.1)**. Los sistemas operativos modernos envían consultas a ambos servidores simultáneamente o de forma alternada, lo que provocaría que parte de tus consultas se fugaran fuera del túnel Tor sin protección ni filtrado.
4. Guarda los cambios y reinicia el router para renovar las concesiones (*DHCP leases*).

---

## 🔒 2. Blindaje Anti-Bypass en el Router (Firewall Avanzado)

Muchos dispositivos IoT (como Google Chromecast, televisores Smart TV de Samsung/LG, o dispositivos Roku) tienen direcciones DNS fijas codificadas en su firmware (como `8.8.8.8` o `8.8.4.4`), ignorando las opciones del servidor DHCP.

Si utilizas un router avanzado (**OpenWrt**, **pfSense**, **OPNsense**, **MikroTik** o firmware **Asuswrt-Merlin**), puedes forzar el enrutamiento mediante reglas de cortafuegos:

### Regla 1: Redirección Forzada de Puerto 53 (NAT Port Forwarding)
Captura cualquier petición DNS que intente salir hacia internet y reenvíala a AdGuard Home:
* **Protocolo:** UDP y TCP
* **Puerto de Origen:** Cualquier puerto
* **Puerto de Destino:** `53`
* **Destino de Redirección:** `192.168.1.50:53`

> [!TIP]
> Si además tienes activado **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), las reglas de fuga DNS (`SID 1000050`–`1000051`) y descubrimiento (`SID 1000060`–`1000062`) detectan de inmediato dispositivos IoT que intenten consultar servidores DNS externos (`8.8.8.8`) o anunciar `mDNS`/`LLMNR` en la red local.

### Regla 2: Bloqueo de DNS-over-TLS Saliente (DoT)
Impide que dispositivos utilicen DoT en el puerto 853 para saltarse los filtros locales:
* **Acción:** `REJECT` o `DROP`
* **Protocolo:** TCP
* **Puerto de Destino:** `853`

---

## 📱 3. Configuración en Dispositivos Móviles

### Android (Conectado a la Red Local Wi-Fi)
1. Ve a **Ajustes** > **Red e Internet** > **Wi-Fi**.
2. Mantén pulsada tu red Wi-Fi y selecciona **Modificar red** (o el icono de engranaje).
3. Despliega **Opciones avanzadas** > **Ajustes de IP** > Cambia de *DHCP* a **Estática**.
4. Introduce:
   * **DNS 1:** `192.168.1.50` (IP de tu servidor AdGuard Home).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. Ve a **Ajustes** > **Wi-Fi**.
2. Toca el botón de información **(i)** junto a tu red Wi-Fi conectada.
3. Desplázate hacia abajo y selecciona **Configurar DNS** > Cambia a **Manual**.
4. Elimina cualquier servidor existente y añade únicamente:
   * `192.168.1.50`

---

## 🌍 4. Protección Fuera de Casa (VPN Roadwarrior con WireGuard / Tailscale)

Para disfrutar de la fortaleza (AdGuard Home + Tor) mientras utilizas datos móviles o redes Wi-Fi públicas fuera de tu hogar:

```mermaid
flowchart LR
    Mobile["📱 Móvil en 4G/5G / Red Wi-Fi Pública"] -->|Túnel Cifrado WireGuard/Tailscale| HomeHost["💻 Servidor Fortaleza (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (Puerto 53)"]
    AGH --> Tor["🧅 Circuito Tor SOCKS5"]
    Tor --> Internet["🌍 DoH Neutral / Unbound"]
```

1. Instala **Tailscale** o **WireGuard** en tu máquina de la fortaleza.
2. Configura AdGuard Home para que escuche en la interfaz virtual de la VPN (añadiendo la IP asignada por Tailscale a `bind_hosts` en `AdGuardHome.yaml`).
3. En la app móvil de Tailscale, selecciona la máquina de la fortaleza como tu **Global Nameserver** y activa la opción **Override local DNS**.
4. **Resultado:** Todo tu tráfico DNS móvil fuera de casa viajará cifrado hasta tu PC y saldrá por la red Tor a través de AdGuard Home.

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
