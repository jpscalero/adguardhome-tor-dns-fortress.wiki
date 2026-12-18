# 🎯 Listas Negras y Feeds de Ciberinteligencia

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Actualizado v2.2.10 (2026-12-18):** documentación actualizada a v2.2.10 y cobertura en 12 idiomas; las reglas Snort ampliadas (55) refuerzan la detección de descargas y C2. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La fortaleza incluye una selección curada de filtros de bloqueo que combinan protección contra publicidad intrusiva, rastreadores biométricos/telemetría y, fundamentalmente, **feeds de inteligencia de amenazas activas** (malware, phishing, botnets C2).

---

## 📋 1. Directorio de Listas Integradas en la Plantilla

| Lista / Feed | Proveedor / Mantenedor | Enfoque de Seguridad | Cantidad Aprox. de Reglas |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | AdGuard Team | Anuncios, banners de telemetría y contadores analíticos web globales. | ~60.000 |
| **AdAway Default Blocklist** | Comunidad Open Source | Dominios de publicidad y telemetría específicos de ecosistemas móviles y aplicaciones. | ~15.000 |
| **OISD Blocklist Small** | Stephan Schilders (OISD) | Lista curada con **cero falsos positivos**. Bloquea rastreo sin romper navegación legítima. | ~45.000 |
| **The Big Blocklist** | Dreadwing | Consolidación exhaustiva de servidores de métricas, telemetría y publicidad invasiva. | ~80.000 |
| **MalwareDomainList** | MalwareDomainList.com | Direcciones y dominios con actividad confirmada de distribución de exploits y troyanos. | ~1.500 |
| **Phishing Army** | Phishing Army Project | Campañas activas de robo de credenciales, suplantación bancaria y malware bancario. | ~35.000 |
| **Scam Blocklist** | Dandelion Sprout | Estafas de soporte técnico falso, generadores ilegítimos y portales fraudulentos. | ~12.000 |
| **WindowsSpyBlocker (Spy Rules)** | CrazyMax | Servidores de telemetría, diagnóstico y diagnóstico de fondo de Microsoft Windows. | ~800 |

---

## 🛠️ 2. Guía de Sintaxis de Filtrado Avanzado de AdGuard Home

Puedes agregar reglas personalizadas en `C:\AdGuardHome\AdGuardHome.yaml` bajo la sección `user_rules:` o directamente en la interfaz web (`Filtros` > `Reglas personalizadas`):

### A. Bloqueo Básico de Dominio y Subdominios
```adblock
||tracker.ejemplo.com^
```
* Bloquea `tracker.ejemplo.com` y cualquier subdominio como `sub.tracker.ejemplo.com`.
* El carácter `^` actúa como delimitador de fin de nombre o puerto.

### B. Bloqueo con Reescritura a NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Devuelve un código estándar de "Dominio Inexistente" en lugar de responder con `0.0.0.0`. Ideal para canarios DoH (como el de Firefox) para forzar el uso del DNS del sistema.

### C. Bloqueo de TLDs Completos ($deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Niega la resolución de cualquier dominio bajo los nuevos dominios de nivel superior (TLD) frecuentemente utilizados para engaños con archivos adjuntos.

### D. Reglas de Excepción y Lista Blanca (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* El prefijo `@@` define una regla de exclusión.
* El modificador `$important` otorga máxima precedencia a la regla, ignorando cualquier lista negra comunitaria que por error haya incluido el dominio.

### E. Bloqueo de Resolutores Ocultos (Apple Private Relay / iCloud Mask)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Impide que los dispositivos Apple en la red deriven el tráfico hacia el proxy de iCloud, garantizando que todas las consultas pasen por la auditoría y cifrado de la fortaleza.

---

## 🌐 3. Integración de Feeds de Ciberinteligencia en Tiempo Real

Para entornos corporativos o de alta seguridad, es posible suscribir AdGuard Home a feeds dinámicos de inteligencia de amenazas abiertos:

### Feeds Recomendados:
1. **URLhaus (Abuse.ch):**  
   Distribución activa de malware y URLs de descarga maliciosa:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**  
   Indicadores de Compromiso (IoCs) de infraestructura C2 y botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**  
   Exportación de pulsos de amenazas en formato lista de hosts.

### Cómo añadirlos:
1. Entra al panel de AdGuard Home en `http://127.0.0.1`.
2. Dirígete a **Filtros** > **Listas de bloqueo de DNS**.
3. Haz clic en **Añadir lista de bloqueo** > **Añadir una lista personalizada**.
4. Introduce el nombre y la URL del feed. AdGuard Home descargará y compilará la lista automáticamente en la memoria RAM, actualizándola en intervalos programados.

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
