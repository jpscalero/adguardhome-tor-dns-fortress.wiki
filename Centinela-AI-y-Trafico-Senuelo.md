# 🤖 Centinela AI y Motor de Tráfico Señuelo

La fortaleza incorpora dos módulos autónomos diseñados para proporcionar defensa activa y ofuscación estadística de navegación.

---

## 🛡️ 1. Centinela AI (`ai_dns_guard.js`)

El Centinela AI es un proceso de supervisión que analiza las consultas DNS del registro de AdGuard Home en intervalos de 5 segundos.

### A. Algoritmo de Detección DGA (Entropía de Shannon)
El malware moderno utiliza algoritmos de generación de dominios (*Domain Generation Algorithms*) para comunicarse con su infraestructura de comando y control sin depender de dominios fijos que puedan ser bloqueados fácilmente.

La Entropía de Shannon mide la cantidad promedio de información o aleatoriedad contenida en una cadena de caracteres:

$$H(X) = -\sum_{i=1}^{n} P(x_i) \log_2 P(x_i)$$

* **Dominios Humanos Legítimos:** Presentan patrones vocálicos y consonánticos estructurados (ej. `wikipedia.org`, `github.com`), con una entropía típica entre $2.1$ y $3.2$.
* **Dominios DGA / Malware:** Cadenas pseudoaleatorias (ej. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`), con una entropía superior a $3.8$.

Cuando el Centinela detecta una etiqueta con $H(X) > 3.8$ y una longitud mayor a 12 caracteres:
1. Emite una alerta de seguridad en `ai_guard.log`.
2. Llama a la API REST de AdGuard Home (`/control/filtering/set_rules`).
3. Inyecta una regla de baneo instantáneo:
   ```text
   ||dominio-detectado.com^$dnsrewrite=NXDOMAIN
   ```

### B. Detección de Balizas Periódicas C2
Muchos agentes de malware (como Cobalt Strike, Havoc, Empire o troyanos de acceso remoto) envían señales de control cada $N$ segundos exactos.

El Centinela almacena un historial móvil de los últimos 10 sellos de tiempo para cada dominio consultado:
1. Calcula la diferencia temporal entre cada consulta sucesiva ($\Delta t_i = t_i - t_{i-1}$).
2. Calcula la media de los intervalos ($\bar{t}$) y su **Desviación Estándar ($\sigma$)**:
   $$\sigma = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (\Delta t_i - \bar{t})^2}$$
3. Si un dominio no perteneciente a la lista blanca benigna presenta consultas frecuentes ($\bar{t} < 30\text{ s}$) con una desviación estándar extremadamente baja ($\sigma < 400\text{ ms}$), el algoritmo concluye que se trata de un proceso automatizado (baliza C2) y bloquea el dominio de inmediato.

---

## 🎲 2. Motor de Tráfico Señuelo (`decoy_dns.js`)

Incluso con DNS cifrado a través de Tor, un adversario con capacidades avanzadas de observación de tráfico (como agencias o proveedores de telecomunicaciones) podría intentar inferir tus hábitos analizando:
* Los momentos exactos del día en que se inician ráfagas de consultas DNS.
* El volumen y la cadencia de la navegación.

### Cómo Opera el Decoy
1. **Banco de Dominios Inocuos:** Contiene más de 40 dominios de alta reputación (universidades, librerías públicas, archivos científicos, organizaciones de estándares como W3C o IETF).
2. **Jitter Aleatorio Dinámico:** No envía consultas a intervalos fijos. Cada consulta se programa con un retraso aleatorio uniforme entre **20 y 55 segundos**.
3. **Ofuscación Temporal:** El tráfico señuelo se mezcla de forma indistinguible con las consultas reales del usuario, impidiendo que observadores externos distingan si el usuario está físicamente presente frente a la pantalla o si el tráfico corresponde a procesos de fondo.
