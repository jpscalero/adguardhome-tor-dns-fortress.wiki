# 🏛️ Architecture and Data Flow

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Updated v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail- closed via Tor, Failsecure with actual tolerated UDP probe (6.5 s + reattempts), 55 Snort rules, mutex watch dog) `Snort_Health` و دفاع معمق مع SHA-256 تحقق عند المقاتل. [اللغات](Idiomas-ar) [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


القسم ينوّه بعناية دورة حياة مشاورة الـ دي إن إس و كيف أن مجموعات الشبكة تعبر كل طبقة من طبقات القلعة الدفاعية

---

## 🔄 A DNS Request Life cycle

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Aplicación / Navegador
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ RAM Optimistic Cache
    participant AI as 🤖 Centinela AI (Gemini vía Tor)
    participant Bridge as 🔐 Puente DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Nodos de Salida Tor
    participant Upstream as 🌍 DoH Neutrales (Quad9 / Cloudflare)

    App->>AGH: Consulta DNS UDP (ej. github.com o servicio.onion)
    alt Dominio .onion (Servicio Oculto Dark Web)
        AGH->>TorDNS: Enruta consulta hacia 127.0.0.1:5350
        TorDNS-->>AGH: Devuelve IP virtual sintética (10.192.0.0/10)
        AGH-->>App: Entrega IP virtual mapeada para navegación anónima
    else Dominio en Caché RAM
        AGH->>Cache: Búsqueda en memoria
        Cache-->>AGH: Registro A/HTTPS válido
        AGH-->>App: Respuesta Instantánea (0 ms)
        Note over AGH,Upstream: Si el TTL expiró, refresca en segundo plano vía Tor
    else Dominio Nuevo (Sin Caché)
        AGH->>AI: Inspección heurística y filtrado por listas negras
        alt Dominio Malicioso / DGA / Telemetría
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Bloqueado)
        else Dominio Legítimo
            AGH->>Bridge: Consulta DoH local o Unbound recursivo (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Flujo TCP local hacia Guard Nodes de Tor
            GDPI->>TorExit: Evasión de DPI en kernel (fragmentación SNI / TCP)
            TorExit->>Upstream: Entrega consulta cifrada DoH
            Upstream-->>TorExit: Respuesta DoH con firma DNSSEC
            TorExit-->>TorSocks: Retorna por el circuito de 3 saltos
            TorSocks-->>Bridge: Respuesta verificada
            Bridge-->>AGH: Devuelve respuesta limpia
            AGH->>Cache: Almacena en RAM (32 MB / TTL optimista)
            AGH-->>App: Entrega dirección IP verificada al cliente
        end
    end

    Note over GDPI,Snort: Capa pasiva Npcap (sin interferir con WinDivert ni puerto 53)
    Snort-->>Snort: Detecta escaneos Nmap, SSH/RDP, WPAD y fugas :53/:853
    Snort->>TorSocks: Envía alertas ntfy DPAPI sanitizadas (snort-notify.ps1)
```

---

## 🛡️ Defensive and Purpose Capes

### 1 وحدة الاستقبال المحلية
* **جداول:** `127.0.0.1:53` و `::1:53` (UDP and TCP) plus local IPv4 of the active interface.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (Rast)`edns_client_subnet.enabled: false`) لا توجد بيانات عن موقع العميل الجغرافي أو الشبكة الفرعية يتم حقنها في المشاورة
* **حصار AAAAA:** يمنع تسرب حركة المرور عبر أنفاق غير مشفرة من طراز IPv6.
* **الشبكة الديناميكية:** The Watchdog automatically detects IP changes at WiFi or DHCP and reconfigure the link ports to ensure continuous availability.

### 2. Heuristic and IA Inspection Layer (`ai_dns_guard.js`)
* الرصد في الوقت الحقيقي باستخدام `ai_dns_guard.js`.
* (ج) تحليل مؤقت للفروق من أجل الكشف عن منارات طروادة (C2 Beatoning).
* الكشف عن النسخ في المجال المسجل*Apex Domain*لتحييد "دي جي" بدون ايجابية زائفة في منابر السحاب
* Context Validation using phone calls to Google's Gemini API routed by Tor SOCKS5 (`AI_USE_TOR=1`, *failed- closed*).

### 3 Kernel Level Evasion LayerGoodbyeDPI)
* استخدام `WinDivert.sys` أيها السائق، إختار حزمة (تي سي) القديمة إلى (تور) *الحرس نوديس* (*الاسم*).
* The passive IPS censorship systems of the IPS are unable to rebuild the fragmented package and allow the connection.

### 4 افلام، وإخلاء، وملاوير النقل مجهولة الهوية`doh-tor-bridge.js`, Unbound and Tor)
* أي طلب مسبق يسافر بالخطأ عبر الجسر المحلي **DoH / Tor (`127.0.0.1:5336`)** إلى `socks5://127.0.0.1:9050`بدون فريد `User-Agent`مع **EDNS0 pounding RFC 8467**)128 وحدة فرعية(SOCKS5 تناوب وثائق التفويض كل 10 دقائق`IsolateSOCKSAuth`- الاختياري، `privacy` التفويض بالمنتجع **Unbound (`127.0.0.1:5335`)**.
* **Flow and Control Isolation authenticated:** مع `IsolateDestAddr IsolateDestPort` و `CookieAuthentication 1` في الساعة `ControlPort 9051`كل واحد DoH ويستخدم المصمم دائرة مستقلة للطيران، وتقييد المشاورات المحلية للرصد.
* **Native Hidden Services Resolution:** الاستفسارات `.onion` إعادة توجيه المجالات إلى `127.0.0.1:5350`حيث تولّد (تور) ديناميكياً رسماً افتراضياً لرسم الخرائط `10.192.0.0/10` الشبكة الفرعية `AutomapHostsOnResolve 1`.
* **صفر من الكتابات:** The `AvoidDiskWrites 1` ويمنع التوجيه تور من تسجيل نشاط الأقراص، مما يزيد إلى أقصى حد من مقاومة تحليل الطب الشرعي.

### 5 غطاء دفع مناسب وآمن`Snort 2.9.x Win64`)
* NSSM `SnortIDS` الخدمة التي لها نمط سلبي ومع **Npcap** (`checksum_mode: none`مع `WinDivert64.sys` دون التدخل `53` الميناء
* Evalúa **55 قاعدة محلية** (`config/local.rules`, `SID 1000001` – `1000112`: Monitoring domains, ICMP LAN pings, Nmap scans, SSH `:22` RDP `:3389` DNS leaking `:53` / DoT `:853`, mDNS / LLMNR / NBT-NS والهجمات WPAD).
* `scripts/snort-notify.ps1` المراقبون `C:\Snort\log\alert.ids` تحت بند `SERVICIO LOCAL` (`S-1-5-19`الحساب، الرقم العالي الانتظام/الموضوع `ntfy` مع **DPAPI (`LocalMachine`)**&quot; Sanitiza &quot; الداخلية والإخطارات المحدودة السعر عن طريق تور SOCKS5.

### 6 Anti-Tampering, Watchdog and Analyzer (`v2.2.x`رداء
* **السرية DPAPI ورجل:** `protect-env-secrets.ps1` الرقم المفاتيح الحساسة `config/.env` `integrity-check.ps1` SHA-256 and Authenticode التوقيعات
* **الرصد المتعدد المستويات:** `watchdog.ps1`, `watchdog-guard.ps1` و `fortress-analyzer.ps1` (دورة 1 دقيقة مع التناوب الآلي والتحقق من `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP / Firewall:** explicit blockade of DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) and public Ips DoH (`443`), coordinated with Linux `nftables-fortress.sh`.

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
