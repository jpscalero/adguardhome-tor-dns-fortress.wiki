# 🛡️ الدليل الرئيسي لمؤسسة DNS Fortress: AdGuard Home + Tor + Anti-DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Updated v2.2.10 (2026-12-18):** متحقق منه Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` حجبت عن طريق تور، وسمحت بعدم الأمان مع موكب شرطة أوروبية حقيقي، و55 سونت + `GESTOR_SNORT.cmd` القواعد، الأسرار الخالية من الـ (كيلي) و 12 لغة · [اللغات](Idiomas-ar) · [دليل التركيب](Guia-de-Instalacion-ar)


> **المراجع التقنية والدليل العملي**
> **المشروع:** `adguardhome-tor-dns-fortress`
> **صاحب البلاغ:** [Jpscalero](https://github.com/jpscalero)
> **البيئة المرجعية:** Windows 11 / 10 Pro / Enterprise (x64)
> **الرخصة:** MIT

---

## 📑 جدول المحتويات
1. [General Vision and Philosophy of Design](#1-رؤية-عامة-وفلسفة-التصميم)
2. [Threat and Vector Model Mitigation](#2-mitigated-threat-and-vector-model)
3. [Methodology and Multilayer Architecture Diagram](#3-المنهجية-ورسم-الخرائط)
4. [التحليل العميق](#4-التحليل-العميق-للعناصر) المكونات
   * 4-1. AdGuard Home Core Engine
   * 4-2 فنجر تورSOCKS5 + DNS.ion)
   * 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
   * 4.4. ري)ري(`ai_dns_guard.js`)
   * 4.5. مولدات الصوت`decoy_dns.js`)
   * 4.6. نظام مراقبة الاسترداد الذاتي`watchdog.ps1`)
   * 4.7. IRS Liabilities and Security alerts (`Snort 2.9.x Win64 + Npcap`)
5. [الحل لسرقة الميناء 53 على النافذة 11`ipnathlp.dll`)](#5-the-retirement-of-port-53-at-windows-11-ipnathlpdll)
6. [Deployment and Installation Guide step by step](#6-دليل-النشر-والتركيب-خطوة-بخطوة)
7. [Customer and Navigation Setup (Brave, Chrome, Firefox)](#7-مجموعة-الزبائن-والملاحة-بريف-كروم-فايفوكس)
8. [Performance and Caché Optimist](#8-الأداء-والتحسين-الأمثل-للمحاسبة)
9. [Vivo Verification and Diagnosis Suite](#9-موقع-التحقق-والتشخيص)
10. [maintenance, Security Copies and Recovery](#10-لوازم-الصيانة-والأمن-والإنعاش)
11. [Problem Resolution Matrix (Troublehooting)](#11-مشكلة-مصفوفة-القرار-الضرب-الرهيب)

---

## 1 رؤية عامة وفلسفة التصميم

النظام **AdGuard Home + Tor DNS Privacy Fortress** هو محطة دفاعية محلية مصممة لتحويل أي محطة عمل من طراز Windows إلى عقد مع **الحصانة من المراقبة الجماعية**, **عدم تسرب أي قياس عن بعد**, **ملء الرقابة الكلية من قبل الرابطة** و **الحماية الاستباقية من التهديدات من خلال الاستخبارات الاصطناعية**.

وخلافاً للأوضاع التقليدية لنظم الأمن السلبية التي تفوض فيها الطلبات بشكل أعمى إلى صانعي القرارات العامة من الشركات الكبرى (كلودفلور، غوغل) أو إلى مشغل الاتصالات السلكية واللاسلكية نفسه:
* **الصندوق الصفري للمشغل:** The IAPA only looks at TCP / UDP traffic indistinguishable and encrypted to the Tor network. لا أستطيع قراءة ما هي مشاورات أسماء النطاقات، أي وقت وكم مرة.
* **صفر محجوزة من قبل الموصل الأعلى:** الخواديم النهائية لدائرة الأمن الوطني (الكواد 9، كلودفوري أو استجمامي) Unboundالحصول على الطلبات التي تظهر من مواصفات الإنتاج عن بعد أو عن طريق الدائرة. لا أحد يعرف عنوانك الحقيقي
* **Zero Fugas by Methates (ECS):** The *EDNS Customer Subnet* الرأس مشوه بالكامل شبكتك الفرعية لم تُدرج في المشاورة
* **Extreme Resiliency in 0 ms:** thanks to an optimistic cache in RAM memory (32 MB /. 100,000 logs), users navigate at immediately speed (0 ms) at repeated consultations while the fortress updates the logs at background.

---

## 2. Mitigated threat and Vector Model

| مصدر التهديد | آلية الهجوم التقليدي | Mitigation implemented at the fort |
| :--- | :--- | :--- |
| **IAPA Spieling /** الاحتفاظ بالبيانات | (د) التسجيل السلبي للمشاورات المتعلقة بالآلية العالمية لسواتل الملاحة (الوارد 53) والبيانات الفوقية للملاحة. | **Tunnel Tor SOCKS5**: The DoH consultations travel through 3 Ionized leaps. بالنسبة لوكالة الشرطة الدولية، لا وجود لحركة المرور المحلية لدائرة الأمن الوطني. |
| **Deep Package Inspection (DPI)** | State or ISP analysis of SNI*اسم الموظف*وسرقة سيارة (آر إس) | **GoodbyeDPI + WinDivert**: TCP fragmentation at kernel level, tipping of SYN / ACKpackets and host headgery. |
| **Fitted by** Traffic Correlation | نماذج إحصائية للتوقيت التي تربط نشاط الشبكة بالهوية الشخصية. | **Decoy DNS Whitewashing**: Asymptomatic continuous DNS noise generation to academic sources with *jitter* randomized from 20 to 55 seconds. |
| **Malware DGA and bad DNS Tunes** | طروادة تولد مناطق عشوائية عالية الطلب لقفز قوائم سوداء. | **سيد (شانون)**: الكشف الدوري لمجالات الـ ديغا بـ 3.8 دولار ووقف فوري للوقاية `NXDOMAIN`. |
| **Balizas C2 (Command)** | برمجيات البرمجيات الخبيثة *المنارات العادية* في فترات منتظمة | **Sentinel AI (Temporary Variance Analysis)**: (ب) حساب الانحراف المعياري (بدولارات الولايات المتحدة) |
| **Port 53 hijacking by Windows 11** | The `SharedAccess` service (ICS / Hyper-V) blocks port 53 for AdGuard Home. | **Injection into `IcsDnsEnabled = 0`** Record: DNS proxy deactivation at `ipnathlp.dll` and explicit socket assignment. |
| **Faking and Faking** | Fraudulent DNS responses (DNS Spoofing / man-in-Middle). | **DNSSEC مغلقة + Parallel DoH**: Cryptographic Validation of RRSIG and Multijurisdictional Competitive Resolution |

---

## 3 المنهجية ورسم الخرائط

```mermaid
flowchart TD
    subgraph Host ["💻 Host Local (Windows 11)"]
        Browser["🌐 Navegador (Brave / Chrome / Firefox)"]
        Decoy["🎲 Decoy DNS Noise (decoy_dns.js)"]
        Apps["📦 Aplicaciones del Sistema Operativo"]
        
        Browser -->|Petición UDP/TCP 0ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Tráfico Señuelo Jitter 20-55s| AGH
        Apps -->|Petición UDP/TCP 0ms| AGH

        subgraph LocalDefense ["🧠 Módulos de Defensa Local"]
            Centinela["🤖 Centinela AI (ai_dns_guard.js)<br/>• Entropía de Shannon DGA<br/>• Detección de Balizas C2<br/>• Inyección de Reglas NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Escaneos Nmap, SSH, RDP<br/>• Fugas DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Self-Healing Watchdog (watchdog.ps1)<br/>• Monitor de Servicios (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitraje Puerto 53"]
            Cache["⚡ RAM Optimistic Cache<br/>• 32 MB de RAM (~100k registros)<br/>• TTL Optimista 1m - 24h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Supervisa y Auto-Repara| AGH
        Watchdog -.->|Supervisa y Auto-Repara| TorProxy
        Watchdog -.->|Supervisa y Auto-Repara| GDPI
        Watchdog -.->|Supervisa y Auto-Repara| Snort
        Snort -->|Alertas DPAPI vía SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Capa Anti-Inspección (Kernel Space)"]
        GDPI["⚡ GoodbyeDPI (WinDivert.sys)<br/>• Segmentación TCP de paquetes SNI<br/>• Inyección de cabeceras HTTP desfasadas<br/>• Evasión de Bloqueos Regionales"]
    end

    subgraph AnonymityLayer ["🧅 Capa de Anonimización (Tor Network)"]
        TorProxy["🧅 Tor SOCKS5 Gateway (127.0.0.1:9050)"]
        OnionDNS["🧅 Tor Native DNS Resolver (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Red Externa (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primario + Cloudflare respaldo vía Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare fallback)<br/>• EDNS0 Padding + DNSSEC validado"]
        OnionNet["🧅 Servicios Ocultos (.onion Hidden Services)"]
    end

    AGH -->|Puente local 5336| TorProxy
    AGH -->|Consultas específicas .onion| OnionDNS
    TorProxy --> GDPI
    GDPI -->|Circuito Criptográfico 3 Saltos| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. التحليل العميق للعناصر

### 4-1. AdGuard Home Core Engine
يعمل AdGuard Home كدماغ تنسيق للهيكل:
* **Default Profile (`tor`) + Switchable profiles:** AdGuard Home resolves against local `127.0.0.1:5336` bridge (`doh-tor-bridge.js`, HTTP / 2 above Tor SOCKS5 to Primary Quad9 and CloudFlare support with *EDNS0 pounding* RFC 8467 and DNSSEC validation). اختيارياً، غيّرت شركة `scripts/apply-dns-profile.ps1 -Profile privacy` محلها الخاص **Unbound** (`127.0.0.1:5335`).
* **Methodates Milling EDNS:** مع `edns_client_subnet.enabled = false`المعلومات الجغرافية للمستعمل لا تسافر أبداً إلى أعلى المجرى
* **Active AAAAAAA (`aaaa_disabled: true`) blockade:** In systems where IPv6 connectivity is run inconsistently by the IAPA or VPN, disabling AAA responses neutralizes DNS leaks onto IPv6 (*IPv6 Leak*).
* **High risk TLDS blocking:** they are automatically refused by `$deny` domains completed at `.zip` and `.mov` to prevent *autograph phishing* and performing malicious files.

### 4-2 جسر DoH فوق تور (SOCKS5 + DNS.ion)
*  **لم لا؟ `http_proxy` مباشرة لـ DNS:** In AdGuard Home `http_proxy: socks5://127.0.0.1:9050` (أ) لا يشمل سوى عميل إدارة برنامج نقل الأسلحة البشرية (التحميل التدريجي للقوائم/التحديثات)؛ `dnsproxy` لا يمكن الوقوف `socks5://` كـ "دي إن إس" هذا هو السبب في كل الاستفسارات القياسية السفر من قبل **`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** مع التناوب `IsolateSOCKSAuth`.
* **Native Domain Resolution `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
أي شيء `.onion` محاولة تسوية الخدمة الخفية موجهة بشكل مباشر و حصري إلى حل (تور) الداخلي `5350` Port, enabling transparent access to ion network services from supported applications.

### 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
GoodbyeDPI تشغيل على مستوى الكينل باستخدام `WinDivert.sys` متحكم ويهدف إلى اعتراض حركة المرور الخارجية وتعديلها قبل أن تلمس بطاقة الشبكة المادية:
1. **SSI Package Segmentation:** غطّي حزمة (تي إل إس) الأولى إلى جزأين في الحدّ الدقيق الذي يبدأ فيه رئيس مؤشر اسم السيرفر. وتأمل جدران الحماية العميقة للرصد في رؤية اسم النطاق في حزمة واحدة متقاربة. عندما يُصبحونَ مجزّئينَ، المحللون السلبيون يَخْفقونَ في إعادة بناء التدفقِ ويَسْمحونَ للارتباطِ بدون كبحهم.
2. **Injection of Host False Head at flat HTTP: وتضيف شركة** رأساً له حيز إضافي يشير إلى قوائم الحجب الخاصة بمقدمي خدمات الإنترنت.

### 4.4. ري)ري(`ai_dns_guard.js`)
An independent intelligence and response agent written at Node.js that monitors the registration of events in real time:
* **كشف (دي جي) (الجيل الرئيسي) باستخدام نسخة (شانون)**
حساب مستوى عدم التيقن من المعلومات
h (X) = -/ sum   {i = 1} {n} P (x   i)/ log   2 P (x i) $
عندما يكون سعر الصرف (xx) &apos; 1` هو تواتر الحرف (xx) دولار - أي على علامة النطاق. وإذا تجاوز النسيج العتبة الحرجة (H(X) > $3.8) وطولها أكثر من 12 شخصية (مثالية أسر الفدية مثل لوكي أو كريبتو لوكر أو نيوكورز)، فإن البرلمان يشرع على الفور في تطبيق قاعدة حجب دينامية:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Detection of periodic lights C2:**
تعقب آخر 10 طوابع لكل مجال If a domain has an average range of $/ bar {t} {t}the 30] text {s}s}s}s} and a standard deviation of $/ sigma 400/ text {ms}$, it classifies the pattern as an automated becon communication and cuts the connection by 0 ms.

### 4.5. مولدات الصوت`decoy_dns.js`)
* It emits synthetic and randomized DNS traffic to more than 40 high reputation domains (international universities: MIT, Stanford, Oxford, Cambridge Science repositories: CERN, ArXiv, Wikipedia, Gutenberg and Internet standards: IETF, W3C, IANA, EFF.
* إنها تستخدم خوارزمية **Jitter Dynamic Gaussian** ويتراوح ذلك بين 000 20 متر و 000 55 متر، مما يدمر أي احتمال بأن يقوم مراقب خارجي ببناء رسم بياني للنشاط المستخدم أو يستنتج عندما يكون المستخدم نشطا أو متغيبا عن حاسوبه.

### 4.6. نظام مراقبة الاسترداد الذاتي`watchdog.ps1`)
إجراء عملية رصد مستمرة للحلقات في إطار `NT AUTHORITY\SYSTEM` الحساب:
1. تحقق كل 15 ثانية إستقبال (تور) SOCKS5 الميناء`127.0.0.1:9050`)د(إذا وُجد حكمان متتاليان، يعاد النظر فيهما `tor` الخدمة بالقوة
2. هو يدير مشاورة تجريبية مع AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`إذا لم تحصل على أي رد `AdGuardHome`.
3. الرصد النشط `53 UDP` لو لاحظت ذلك `svchost.exe` أو عملية نظامية أخرى كانت تحاول أخذ المرفأ 53، وتحييد عملية الإنفجار، واستعادة جدول الجورب AdGuard Home.
4. إنها تبقي `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` و، إذا تم تركيب (سنورت)، يُراقب الأمن القومي `SnortIDS` الخدمة `C:\Snort\log\alert.ids`النمو/الوجود `Snort_Notify_Watcher`الساعة

### 4.7. IRS Liabilities and Security alerts (`Snort 2.9.x Win64 + Npcap`)
*  **الشراكة الوطنية:** `scripts/setup-snort.ps1` النشرات **Snort 2.9.x Win64** في وضع سلبي حول المكيّف المادي للشبكة المحلية **Npcap** (`LoopbackSupport=1`, `checksum_mode: none` تتعايش بدون تعارض `WinDivert64.sys` (`GoodbyeDPI` وبانحراف تلقائي من وينبشاب X86 إلى `legacy-x86-winpcap-bak\`.
*  **55 قاعدة محلية `config/local.rules`):** They detect access to monitored domains, CRI pings at LAN, Nmap scans (SYN / FIN / XMAS / NUL / Payload), SSH attempts (SSH `:22` and RDP (`:3389` - تسرب الحمض النووي (DNS) `:53`) / DoT (`:853` المرور `mDNS` / `LLMNR` / `NBT-NS` والهجمات `WPAD`.
* **الإخطارات `ntfy` DPAPI عن طريق البر`scripts/snort-notify.ps1`والتناوب ()`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` بموجب الحد الأدنى من الامتيازات`S-1-5-19`() الرقم /الموضوع مع DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`يُحرّكُ الأصابع الداخلية ويُدوّنُ الشعارَ المُضغّلَ في `C:\Snort\log\archive\`. دليل كامل [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-ar).

---

## 5 The Retirement of Port 53 at Windows 11 (`ipnathlp.dll`)

### التشخيص الشرعي
On Windows 11 and Windows 10, while enabling components such as **Hyper-V**, **WSL2** و **منطقة التغطية المتنقلة اللاسلكية**:: يولد نظام التشغيل مكيفات شبكية افتراضية (مثلاً `vEthernet (Default Switch)`).

لربط هذه المكيفات الافتراضية، ويندوز تبدأ **`SharedAccess` (**الخدمة - المكتبة المسؤولة)`C:\Windows\System32\ipnathlp.dll`"يحتوي على خادم "دي إن إس" المحترف الذي يربط `0.0.0.0:53 UDP` استخدام `SO_EXCLUSIVEADDRUSE` علم الجوارب

ويخلق ذلك مشكلتين كارثيتين لأي خادم محلي للنظم الرقمية:
1. **لبنة الاتصال AdGuard Home:** AdGuard Home لا يمكن فتحه `127.0.0.1:53` و `0.0.0.0:53` لأن (ويندوز) يحرمهم من الدخول`WSAEACCES` / Error 10013. AdGuard Home لا يزال يحال إلى الاستماع فقط في IPv6`[::]:53`).
2. **سقوط الملاحة`DNS_PROBE_POSSIBLE`):** عندما يرسل المتجول (بريف، كروم) الاستفسارات من IPv4، تقع في `SharedAccess`مُحققة لـ دي إن إس بما أن هذا العنصر من ويندوز لا يفهم العصر الحديث `HTTPS` (Type 65) وقرار الكروم المدهش، الطلبات معلقة بهدوء، مما يؤدي إلى `DNS_PROBE_POSSIBLE` خطأ

### الحل الآمن بدون اللمس`ipnathlp.dll`)
استخدام `ipnathlp.dll` وتم تحديد تحليل السلاسل الثنائية، ومفتاح تسجيل النافذة الأصلية وهو 11 مفتاحا: **`IcsDnsEnabled`**. `ServiceDll` غير معدّل أو غير معدّل

عند تطبيق الأوامر التالية على مستوى عال PowerShell(ويندوز) العميل (دي إن إس) سيكون معاقاً بشكل دائم بدون التأثير على ملفات النظام المحمية

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

بعد تطبيق هذا، الميناء 53 حر إلى 100٪ حتى AdGuard Home وسيربط حصرا بما يلي:
* `127.0.0.1:53` (UDP and TCP)
* `::1:53` (UDP and TCP)

---

## 6 دليل النشر والتركيب خطوة بخطوة

### الخطوة 1: مستودع الاستنساخ
مفتوح PowerShell as **مدير البرنامج** مشروع مستنسخ:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### الخطوة 2: التشغيل الآلي
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
ويدير الحاجز بناء على ذلك:
1. الحياد `SharedAccess` التسجيل (دون تغيير `ServiceDll`).
2. نسخة من مدرعة `C:\AdGuardHome\AdGuardHome.yaml` تشكيلة
3. Deployment of `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` and `decoy_dns.js` scripts.
4. الربط بين المكيفين غير المتكررين المنشطين `127.0.0.1` (`::1` فقط إذا تم تفعيل IPv6 و DPAPI of of `config\.env`.
5. تسجيل المهام المقررة`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`و إذا `-IncludeSnort` يشير إلى التكامل الكامل **Snort ids** (`scripts\setup-snort.ps1`).
6. النظام المشترى`Clear-DnsClientCache`وهرب **28** شيكات

---

## 7. مجموعة الزبائن والملاحة (بريف، كروم، فايفوكس)

### For Chromium Navigators (Brave, Google Chrome, Microsoft Edge)
1. **Avoid DoH Internal Forced onto Numeric IPS:**
ويصدق الكروم بصرامة على شهادات SSL عند استخدام DNS-Over-HTTPS مباشرة. لإستعمال أفضل خط أنابيب القلعة عند 0 ms:
   * الذهاب إلى: `Configuración`. `Privacidad y Seguridad`. `Seguridad`.
   * In **using** secure DNS Section, select **"with your current service provider"** (or remove it for clear use of `127.0.0.1` OS).
2. **Encrypted Customerello (ECH):**
شجاعة و كروم لديهم دعم كيميائي ما يلي: AdGuard Homeحلّ طلبات (HTTPS) (Type 65) مع بارامترات الخادم في أعلى المجرى، سيتفاوض المصفح تلقائياً مع (ECH) مع المواقع المدعومة (مثل (كلاود فلار وجيت هوب)
3. **إعادة إطلاق الحشد:**
بعد تركيب الحصن **أساسية** إعادة تنظيم عملية بروزر بأكملها`brave://restart` أو `chrome://restart`لتخليص أدوات الجوارب التي تلعق الذاكرة

---

## 8 الأداء والتحسين الأمثل للمحاسبة

ومن الشواغل المشتركة مع المشاورات التي تجريها إدارة الأمن الوطني في جميع أنحاء شبكة Tor عدم الارتياح (150 ms - 400 ms per 3 leapt circuit) وهذا الهيكل يحل الأثر على الملاحة باستخدام **استراتيجية الكيتش على مستويين**:

1. **حجم الخوخ** `cache_size: 33554432` (32 Megabytes in RAM, sufficient to retain more than 100,000 domain names).
2. **Caché Optimma (`cache_optimistic: true`):**
عندما تنتهي TTL من مجال سبق استشارته، AdGuard Home **يقدم الرد الفوري عند صفر متر** إلى المصفح من الذاكرة، وفي الخلفية، يرسل الاستفسار عبر (تور) لتجديد السجل. المستعمل لا يتصور أبدا تأخير دائرة تور.
3. **TTL Minimum Forced`cache_ttl_min: 300`):**
It prevents microscopic TTs (30 seconds) from forcing unnecessary repeated resolutions.

---

## 9. موقع التحقق والتشخيص

المستودع يحتوي على جزء لا يتجزأ `scripts\test_fortress.ps1` أداة الرصد، القيام بذلك في أي وقت:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### نتائج الاختبار المرجعي:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

التحقق بشكل مستقل من عدم وجود أي مخبأ أو مضلل أو خدمات متوقفة (أدوية مضادة للتسرب) `8.8.8.8` / `853`, `dnssec-failed.org` "الـ "آي بي تور" الفعلي، نمو بطن `alert.ids` التعافي المدمر `Stop-Service` والنزاهة **[الشيكات](Verificacion-Cero-Confianza-y-Auditorias-ar)**.

---

## 10 لوازم الصيانة والأمن والإنعاش

### نسخة الأمن السريع
أركض PowerShell لدعم التشكيلة والقواعد:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### التحقق من اللوغات في الوقت الحقيقي
* مشاهدة الكلب **لوغ:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log of Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log from Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **تنبيهات الأمن والمراقب:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11 مشكلة مصفوفة القرار (الضرب الرهيب)

| الأعراض الملاحظة | السبب الجذري المحتمل | الحل الفوري |
| :--- | :--- | :--- |
| عرض المصفح `DNS_PROBE_POSSIBLE` بينما تفتح أي شبكة | المتجول لديه جوارب متبقية مفتوحة أو `SharedAccess` أخذت المرفأ 53 | 1 اركض `scripts\test_fortress.ps1`. <br/> 2. إعادة تشغيل المصفح مع `brave://restart`. <br/> 3 مخبأ ويندو `Clear-DnsClientCache`. |
| الميناء SOCKS5 `9050` تعطي خطأ في الاتصال. | خدمة (تور) كانت أو هي حالياً تمر بمرحلة تحديث لتوافق الشبكة | اركض `Restart-Service tor -Force` وانتظري 5 ثواني لتبدأي القفزات الثلاث |
| AdGuard Home "لا تبدأ بـ "بورت مستعمل | وهناك عملية أو خدمة أخرى من طراز Windows تحاول فتح ميناء 53. | الخطوة الأولى `scripts\install_fortress.ps1` to assign port exclusively to AdGuard Home. |
| تُحمّل الصفحات ببطئ في أول وصول بعد أن تتحول إلى "بي سي" | AdGuard Home(تشي) بارد و (تور) يتفاوض على أول DoH دوائر | طبيعي للـ 60 ثانية الأولى بعد البداية بمجرد أن يملأ المخبأ التفاؤل، يتم تسليم الأجوبة في صفر متر. |
| عرض المصفح `ERR_ADDRESS_INVALID` في خدمة مخصصة (الصفحة 3)(ز) `netflix.com`). | الشخير سلبي ولا يمنع المرور AdGuard Home returns `0.0.0.0` using `filtering.blocked_services.ids` or a local rule. | تحقق من موقع `filtering.blocked_services.ids` في `C:\AdGuardHome\AdGuardHome.yaml` (أو على شبكة الإنترنت) وإدارة `Clear-DnsClientCache`. |
| `snort.exe -V` or `SnortIDS` Failed by DLs Winpchap x86 or driverr Npcap. | الشخير Win64 Installer leaves DLLS x86 at `C:\Snort\bin\`. | It runs `scripts\setup-snort.ps1` (remote DLS x86 and challenges `C:\Windows\System32\Npcap` at `PATH` without touching `WinDivert`) and valids with `COMPROBAR_SNORT.cmd`. |
| بدون شبكة الإنترنت في الجامعة/المدخل الأسري أو في ضوء شبكة البرامج المواضيعية. | `failsafe-dns.ps1` انظر `127.0.0.1:53` حية (غير طارئ)، تطغى على شبكة الإنترنت `:53` / NRPT أو `HaGeZi filter_52` / `GoodbyeDPI` (تور) يصطدم بالشبكة | تطبيق التعايش`-Profile censorship` + `tor-bridges.ps1` + استثناء شبكة البرامج المواضيعية أو وقف واضح لمهام الرصد + `failsafe-dns.ps1 -Restore`انظر [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-ar). |
| جميع الـ دي إن أي `SERVFAIL` بعد بدء أو تغيير الساعة/العطلة | ساعة النظام السريع (الثابتة) DNSSEC) `privacy` Prof with UDP `:53` محاصرة أو جوارب قديمة بعد رصيف الميناء | الساعة المتزامنة`w32tm /resync /force`العودة إلى `-Profile tor` إذا كنت شبكة عامة، أو إعادة تشكيل `tor` و `AdGuardHome_Fortress_DoHBridge`. |

---

*Manual prepared and maintained by [Jpscalero](https://github.com/jpscalero). Project protected under an open source license MIT.*
