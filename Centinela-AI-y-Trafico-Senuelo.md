# 🤖 Centinela AI y Motor de Tráfico Señuelo

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Actualizado v2.2.10 (2026-12-18):** gestión de secretos endurecida (sin contraseñas/tokens en la línea de comandos, ficheros efímeros con ACL exclusiva, `.env` protegido) y transparencia de `AI_MODE=off` cuando no hay Gemini/Ollama configurado. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La fortaleza incorpora dos módulos autónomos diseñados para proporcionar defensa activa inteligente mediante Inteligencia Artificial y ofuscación estadística de navegación.

---

## 🛡️ 1. Centinela AI (`ai_dns_guard.js` v2.1)

El Centinela AI es un demonio proactivo en segundo plano que monitorea en tiempo real el registro de consultas (*querylog*) de AdGuard Home a través de su API REST interna. Combina matemáticas de información, análisis de patrones temporales e Inteligencia Artificial generativa.

### A. Algoritmo de Detección DGA en Dominio Raíz (Entropía de Shannon)
El malware moderno emplea algoritmos de generación de dominios (*Domain Generation Algorithms* o DGA) para contactar con sus servidores de mando y control (C2) evitando listas negras estáticas.

La Entropía de Shannon mide la tasa de aleatoriedad o desorden informativo en una secuencia de caracteres:

$$H(X) = -\sum_{i=1}^{n} P(x_i) \log_2 P(x_i)$$

* **Dominios Humanos Legítimos:** Presentan estructuras léxicas legibles (ej. `wikipedia.org`, `github.com`), con una entropía típica entre $2.1$ y $3.2$.
* **Dominios DGA / Malware:** Cadenas pseudoaleatorias (ej. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`), con entropía típicamente superior a $3.85$.
* **Extracción Inteligente del Apex Domain (`extractApexLabel`):** A diferencia de algoritmos ingenuos que inspeccionan el primer subdominio (lo que provocaría falsos positivos en plataformas cloud como Cloud Run, AWS o Azure que asignan IDs hash a los contenedores), el Centinela extrae el dominio raíz registrable real (SLD) teniendo en cuenta ccTLDs compuestos (`.co.uk`, `.com.es`, etc.).

### B. Análisis Heurístico de Balizamiento Periódico C2 (Beaconing)
Muchos implantes de intrusión avanzada (Cobalt Strike, Havoc Demon, Empire, troyanos bancarios) emiten pulsos periódicos de baliza hacia su infraestructura C2 cada $N$ segundos.

El Centinela registra los sellos de tiempo de cada dominio no benigno en un historial temporal en memoria:
1. Mide los intervalos entre consultas consecutivas ($\Delta t_i = t_i - t_{i-1}$).
2. Si las consultas ocurren dentro del rango de baliza (entre $10\text{ s}$ y $300\text{ s}$), calcula la **Desviación Estándar ($\sigma$)** del retardo (*jitter*):
   $$\sigma = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (\Delta t_i - \bar{t})^2}$$
3. Una desviación estándar baja ($\sigma < 4.0\text{ s}$) indica una cadencia mecánica generada por máquina, disparando una alarma de balizamiento C2.

### C. Arbitraje Contextual con Gemini AI
Cuando un dominio es catalogado como sospechoso por alta entropía o balizamiento periódico:
1. **No se bloquea a ciegas**: El dominio se envía junto con sus métricas a la API de **Gemini AI** (enrutada a través de Tor SOCKS5 cuando `AI_USE_TOR=1`, con API key cifrable vía DPAPI en `config/.env`) usando un prompt de analista forense de amenazas.
2. **Consciencia de Infraestructura Cloud**: El modelo distingue entre hashes legítimos de despliegue en la nube (Cloud Run, Azure, AWS, CDNs) y dominios genuinos de malware.
3. **Bloqueo Quirúrgico**: Únicamente si el modelo confirma el veredicto como `MALICIOUS`, se inyecta la regla de bloqueo en caliente (`||dominio^`) en AdGuard Home mediante su API.
4. **Exclusión de Red Tor (`.onion`)**: Los dominios Tor v3 (hashes aleatorios de 56 caracteres) son omitidos por diseño para evitar falsos positivos al navegar por la Dark Web.

---

## 🎲 2. Motor de Tráfico Señuelo (`decoy_dns.js`)

Incluso utilizando DNS cifrado sobre Tor, un observador de red con acceso a telecomunicaciones puede intentar realizar ataques de análisis de tráfico (*timing attacks*) examinando:
* Las ráfagas y momentos exactos del día en que se inician peticiones DNS.
* La correlación de volumen y tiempo de sesión activa.

### Cómo Opera el Decoy
1. **Catálogo de Dominios Benignos:** Contiene más de 50 destinos respetados y de máxima reputación (universidades internacionales, proyectos de software libre, agencias espaciales como NASA/ESA, museos y consorcios de estándares como IETF y W3C).
2. **Jitter Dinámico Anti-Huella:** Las consultas no se emiten a intervalos regulares. Cada petición programa la siguiente con un retardo aleatorio uniforme entre **20 y 55 segundos**.
3. **Ofuscación de Presencia:** El ruido sintético se mezcla de forma continua e indistinguible con las peticiones reales, ocultando los patrones de navegación y evitando que se pueda inferir cuándo el usuario está frente al equipo.

---

## 🧪 Resumen de Verificación y Diagnóstico

Ambos módulos son supervisados continuamente por el **Watchdog de Autorreparación** (`watchdog.ps1`), el cual:
* Comprueba que los procesos `node.exe` correspondientes a `ai_dns_guard.js` y `decoy_dns.js` permanezcan activos.
* Los relanza de forma invisible en segundo plano si son terminados.
* Elimina automáticamente cualquier instancia duplicada para optimizar los recursos del sistema.

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
