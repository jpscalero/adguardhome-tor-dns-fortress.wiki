# 🛡️ Bienvenido a la Wiki de AdGuard Home + Tor DNS Privacy Fortress

Bienvenido a la documentación oficial y completa del proyecto **`adguardhome-tor-dns-fortress`**, una arquitectura de máxima privacidad, elusión de censura, mitigación anti-fugas y blindaje perimetral para estaciones de trabajo y redes Windows 11 y 10.

---

## 📚 Índice Temático de la Documentación

### 📖 [Manual Maestro de la Fortaleza (wiki-adguard)](wiki-adguard)
El documento encyclopédico principal que consolida en un solo artículo: filosofía de diseño, modelo de amenazas, diagramas de topología, fórmulas matemáticas de detección DGA, optimización de caché, instalación y matriz de troubleshooting.

---

### 🏛️ Arquitectura y Seguridad
* **[Arquitectura y Flujo de Datos](Arquitectura-y-Flujo-de-Datos):** Diagrama de secuencia temporal (Mermaid) con el recorrido del paquete desde la aplicación hasta el circuito Tor en 3 saltos y los servidores DoH neutrales.
* **[Criptografía DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica):** Cadena de confianza criptográfica (KSK, ZSK, RRSIG) y neutralización del secuestro comercial de dominios inexistentes por parte de ISPs.
* **[Solución Definitiva al Puerto 53 en Windows 11](Solucion-Puerto-53-Windows-11):** Procedimiento forense de bajo nivel e ingeniería inversa de `ipnathlp.dll` para resolver el secuestro de `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Inteligencia y Filtrado
* **[Centinela AI y Tráfico Señuelo](Centinela-AI-y-Trafico-Senuelo):** Explicación matemática del cálculo de Entropía de Shannon para malware DGA y el sistema de ruido señuelo con jitter dinámico (20-55s).
* **[Listas Negras y Feeds de Amenazas](Listas-Negras-y-Feeds-de-Ciberinteligencia):** Directorio de filtros activos, sintaxis de reglas avanzadas de AdGuard Home y suscripción a feeds de inteligencia (URLhaus, ThreatFox).

---

### 🚀 Despliegue y Hardening
* **[Guía de Instalación Rápida (1-Click)](Guia-de-Instalacion):** Despliegue en 3 pasos con `install_fortress.ps1`.
* **[Hardening de Navegadores y Sistemas](Hardening-Navegadores-y-Sistemas):** Configuración óptima de Brave, Chrome, Edge y Firefox; Encrypted Client Hello (ECH); desactivación de LLMNR, NetBIOS y WPAD en Windows.
* **[Integración en Router y Dispositivos Móviles](Integracion-en-Router-y-Dispositivos-Moviles):** Cómo proteger toda tu red doméstica (Smart TVs, consolas, móviles Android e iOS) y configuración de túneles móviles con WireGuard/Tailscale.

---

### 📊 Operaciones y Métricas
* **[Benchmarks y Pruebas de Latencia](Benchmarks-y-Pruebas-de-Rendimiento):** Mediciones empíricas de tiempo de respuesta (0 ms en caché RAM), impacto en memoria (< 180 MB para toda la suite) y script de benchmark automatizado.
* **[Runbook de Operaciones y Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery):** Procedimientos operativos estándar (SOP), actualización sin pérdida de datos, rotación de circuitos Tor y playbooks de recuperación ante incidentes.

---

## ⚡ Enlaces y Recursos Externos
* 📂 [Repositorio Oficial en GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Suite de Diagnósticos en Vivo (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Perfil del Autor (@jpscalero)](https://github.com/jpscalero)
