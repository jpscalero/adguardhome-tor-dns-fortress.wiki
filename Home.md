# 🛡️ Bienvenido a la Wiki de AdGuard Home + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Versión documentada: v2.2.10 (2026-12-18)** · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Guía de instalación](Guia-de-Instalacion)

Bienvenido a la documentación oficial y completa del proyecto **`adguardhome-tor-dns-fortress`**, una arquitectura de máxima privacidad, elusión de censura, mitigación anti-fugas y blindaje perimetral para estaciones de trabajo y redes Windows 11 y 10.

---

## 📚 Índice Temático de la Documentación

### 📖 [Manual Maestro de la Fortaleza (wiki-adguard)](wiki-adguard)
El documento enciclopédico principal que consolida en un solo artículo: filosofía de diseño, modelo de amenazas, diagramas de topología, fórmulas matemáticas de detección DGA, optimización de caché, instalación y matriz de troubleshooting.

---

### 🏛️ Arquitectura y Seguridad
* **[Arquitectura y Flujo de Datos](Arquitectura-y-Flujo-de-Datos):** Diagrama de secuencia temporal (Mermaid) con el recorrido del paquete desde la aplicación hasta el puente DoH/Tor, Unbound recursivo y la capa pasiva Snort IDS.
* **[Snort 2.9.x IDS Nativo en Windows 11](Snort-IDS-Nativo-Windows-11):** Integración pasiva con **Npcap** coexistiendo con `WinDivert` (GoodbyeDPI), 55 reglas locales (`config/local.rules`), alertas `ntfy` DPAPI vía Tor y reversión limpia (`revert_snort.ps1`).
* **[Criptografía DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica):** Cadena de confianza criptográfica (KSK, ZSK, RRSIG) y neutralización del secuestro comercial de dominios inexistentes por parte de ISPs.
* **[Solución Definitiva al Puerto 53 en Windows 11](Solucion-Puerto-53-Windows-11):** Procedimiento forense de bajo nivel e ingeniería inversa de `ipnathlp.dll` para resolver el secuestro de `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Inteligencia y Filtrado
* **[Centinela AI y Tráfico Señuelo](Centinela-AI-y-Trafico-Senuelo):** Explicación matemática del cálculo de Entropía de Shannon para malware DGA y el sistema de ruido señuelo con jitter dinámico (20-55s).
* **[Listas Negras y Feeds de Amenazas](Listas-Negras-y-Feeds-de-Ciberinteligencia):** Directorio de filtros activos, sintaxis de reglas avanzadas de AdGuard Home y suscripción a feeds de inteligencia (URLhaus, ThreatFox).

---

### 🚀 Despliegue y Hardening
* **[Guía de Instalación Rápida (1-Click)](Guia-de-Instalacion):** Despliegue 1-Click con **`INSTALAR-TODO.cmd`** (verificación SHA-256/Authenticode, asistente de AdGuard Home sin navegador y sin contraseñas en la línea de comandos, perfiles DNS, Snort opcional y suite de 28 comprobaciones).
* **[Hardening de Navegadores y Sistemas](Hardening-Navegadores-y-Sistemas):** Configuración óptima de Brave, Chrome, Edge y Firefox; Encrypted Client Hello (ECH); desactivación automatizada de LLMNR, NetBIOS y WPAD en Windows.
* **[Integración en Router y Dispositivos Móviles](Integracion-en-Router-y-Dispositivos-Moviles):** Cómo proteger toda tu red doméstica (Smart TVs, consolas, móviles Android e iOS) y configuración de túneles móviles con WireGuard/Tailscale.

---

### 📊 Operaciones y Métricas
* **[Benchmarks y Pruebas de Latencia](Benchmarks-y-Pruebas-de-Rendimiento):** Mediciones empíricas de tiempo de respuesta (0 ms en caché RAM), impacto en memoria (< 180 MB para toda la suite) y script de benchmark automatizado.
* **[Runbook de Operaciones y Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery):** Procedimientos operativos estándar (SOP), actualización sin pérdida de datos, rotación de circuitos Tor y playbooks de recuperación ante incidentes.
* **[Redes Universitarias, VPN y Cortes de Conexión](Redes-Universitarias-VPN-y-Cortes-de-Red):** Diagnóstico completo en campus (*eduroam*), portales cautivos, choque de VPN *Split-DNS*/*Kill-Switch* con el DNS de la fortaleza y otros cortes de Internet.
* **[Verificación Cero Confianza (Cero Fe)](Verificacion-Cero-Confianza-y-Auditorias):** 8 pruebas empíricas externas y destructivas (`8.8.8.8`/`853`, `dnssec-failed.org`, salida Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) para comprobar que nada es simulado.

---

## ⚡ Enlaces y Recursos Externos
* 📂 [Repositorio Oficial en GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Suite de Diagnósticos en Vivo (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Perfil del Autor (@jpscalero)](https://github.com/jpscalero)

---

## 🆕 Novedades v2.2.10 (cierre de auditoría)

* **Asistente de credenciales:** `asistente-adguard.ps1` escribe la contraseña real del panel (`$panelSecret`) en `PANEL-CREDENCIALES.txt` tras blindar la ACL, limpia la variable de memoria y verifica `$LASTEXITCODE`.
* **ACL fail-closed en notificaciones:** `snort-notify.ps1` crea el `.curlcfg` vacío, aplica `icacls` con SIDs válidos (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), comprueba `$LASTEXITCODE` y solo entonces escribe credenciales; si falla devuelve `acl-failed-<código>`.
* **Paridad y limpieza en `C:\Snort`:** EOL CRLF fijado en `.gitattributes`, hashes SHA-256 idénticos en los 9 ficheros compartidos, `VER_SNORT.exe` (visor sin firma) retirado y respaldado, y `AdGuardHome.exe` v1.0.2 firmado documentado frente al pin v1.0.2.
* **UX y lint:** `test_fortress.ps1` añade `-Pause` y pausa interactiva; lint/PSSA excluyen `.git`, `node_modules` y `dist`; `tools/check-i18n.py` bloquea stubs, exige paridad ≥80 % de secciones y versión actual; traducción completa en 12 idiomas del repositorio y de la Wiki.

### v2.2.9 — base heredada (auditoría anterior)

* **Privacidad fail-closed:** `snort-notify.ps1` no hace fallback silencioso a `https-direct` con Tor activo; solo con `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Reintento acotado, credencial SOCKS rotativa, backoff de 60 s y `[WARN]` siempre registrado.
* **Instalador verificado:** `descargar-componentes.ps1` fija versión y SHA-256 (AdGuard Home v1.0.2, Tor 16.0.4, GoodbyeDPI 0.2.2) y valida Authenticode de `AdGuardHome.exe`; aborta con código 1 si algo no coincide.
* **Secretos protegidos:** contraseñas por fichero efímero con ACL exclusiva y ACL inmediata en `PANEL-CREDENCIALES.txt` y `.env`; sin `-SkipEnvAcl`.
* **Failsafe tolerante:** sonda UDP DNS real con `TimeoutMs=6500`, reintentos y comprobación de servicio/SOCKS 9050 antes de activar la emergencia.
* **Snort unificado:** 55 reglas afinadas (`1000103` y `1000110`–`1000112` rev:2), rotación de logs NSSM, mutex watchdog/`Snort_Health`, `verify_snort.ps1` y `snort-manager.ps1` alineados con `jpscalero/snort-fortress` v1.1.0.
* **Calidad y 12 idiomas:** CI con BOM universal, PSSA bloqueante, validador de versión, enlaces e i18n; documentación en 12 idiomas en el repositorio y portadas por idioma en esta Wiki ([Idiomas](Idiomas)).
