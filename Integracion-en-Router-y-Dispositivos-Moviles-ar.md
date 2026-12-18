# 📡 Integration with Router and Mobile Devices (All Network)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Updated v2.2.10 (2026-12-18):** وثائق متوائمة مع المادة 2.2.10 (السلّال المتحقق، و 12 لغة، ودليل حل المشاكل المحدّث). [اللغات](Idiomas-ar) [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


حتى لو تم تركيب الحصن مع النوافذ 11`192.168.1.50`الفريق الرئيسي، يمكنك توسيع نطاق حمايته الشخصية، نفق تور و سينتينيل آي **كل أجهزة منزلك أو مكتبك الصغير** فونت كولور = "# FA6745" (أندرويد / iOS الهواتف الذكية، التلفزيونات الذكية، أشرطة فيديو لعبة وأجهزة IoT).

---

## 🏠 1. تشكيلة المستوى المتدرج (شبكة الحفر)

وعند إنشاء IP للآلة التي تقيم فيها القلعة كخادم رئيسي لدائرة الأمن الوطني في خادم الحاسب الآلي للجهاز، فإن أي جهاز يربط شبكة الواي فاي أو Ethernet سوف يرث الحماية تلقائيا دون تركيب برمجيات إضافية.

### الخطوات العامة:
1. الوصول إلى الوصلة الشبكية الخاص بك (عادة) `http://192.168.1.1` أو بوابة الشبكة المحلية
2. إلى **قسم إقامة الشبكات المحلية** > **DHCP** سيرفر
3. أماكن العمل **خواديم DNS**:
   * **DNS Primary:** أدخل عنوان حاسوبك المحلي مع الحصن `192.168.1.50`).
   * **DNS Secondary:** **في بلانكو** أو وضع نفس IP (IP)`192.168.1.50`).
   > [!CAUTION]
   > **لا تقدم أبداً نظاماً عاماً ثانوياً (في 8.8.8 أو 1-1-1-1)**. أنظمة التشغيل الحديثة ترسل الاستفسارات لكلا الخواديم في وقت واحد أو بديل، مما يؤدي إلى بعض من تحقيقاتك تسرب من نفق تور دون حماية أو تصفية.
4. وفّر التغييرات وأعيد توجيه الموصل إلى تجديد الامتيازات (التنازلات)*إيجارات الفينول الخماسي الكلور*).

---

## 🔒 2. Anti-Bypass at Router (Advanced Firewall)

Many IoT devices (such as Google Chromecast, Samsung / LG Smart TV or Roku) have fixed DNS addresses encoded in their firmware (such as such as their `8.8.8.8` أو `8.8.4.4`تجاهل خيارات الخادم

إذا كنت تستخدم جهاز توجيه متقدم**OpenWt**, **الدفاع**, **حظر التفجير**, **MikroTik** أو مؤسسة **Assuchrt-Merlin**يمكنك أن تضغط على قواعد الجدار الناري

### القاعدة 1: Port 53 (NAT Port Forwarding)
التقط أي طلب من إدارة الأمن الوطني يحاول الخروج على الإنترنت وإعادتهم إلى AdGuard Home:
* **البروتوكول:** UDP and TCP
* **ميناء المنشأ:** أي ميناء
* **Port of Destination:** `53`
* **إعادة التوجيه** `192.168.1.50:53`

> [!TIP]
> إذا تم تفعيلك **Snort 2.9.x IDS** (`scripts/setup-snort.ps1` DNS (`SID 1000050` – `1000051` واكتشاف `SID 1000060` – `1000062`:: القيام على الفور بكشف الأجهزة المتفجرة المرتجلة التي تسعى إلى التشاور مع خواديم الـ دي إن إس (DNS) الخارجية `8.8.8.8` أو للإعلان `mDNS` / `LLMNR` شبكة محلية

### القاعدة 2: توسيع نطاق النظم العالمية لسواتل الملاحةDoT)
ويمنع استخدام الأجهزة DoT في الميناء 853 لتخطي مرشحين محليين:
* **الإجراء:** `REJECT` أو `DROP`
* **البروتوكول:** TCP
* **Port of Destination:** `853`

---

## 📱 3. أجهزة متنقلة

### أندرويد (تواصل مع الشبكة المحلية اللاسلكية)
1. اذهب **** التعديلات **الأحمر والإنترنت** > **Wi-Fi**.
2. حافظ على الواي فاي واختيار **to modify** (أو Gear Icon).
3. Unfold **Advanced options**. **IP adjustments**. Change *DHCP* a **Static**.
4. أدخل:
   * **DNS 1:** `192.168.1.50` (IP from your AdGuard Home server).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / ipadOS
1. اذهب **** التعديلات **Wi-Fi**.
2. إلمس زر المعلومات **&apos; 1`** مع شبكة الوي في
3. غرقوا و اختاروا **الثقة** بدلوا **الدليل**.
4. يلغي أي خادم موجود ويضيف فقط:
   * `192.168.1.50`

---

## 🌍 4. Protection Out of House (VPN RoadWarrior with WireGuard / Tailscale)

للتمتع بالحصنAdGuard Home (+ Tor) while using mobile data or public WiFi networks outside your home:

```mermaid
flowchart LR
    Mobile["📱 Móvil en 4G/5G / Red Wi-Fi Pública"] -->|Túnel Cifrado WireGuard/Tailscale| HomeHost["💻 Servidor Fortaleza (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (Puerto 53)"]
    AGH --> Tor["🧅 Circuito Tor SOCKS5"]
    Tor --> Internet["🌍 DoH Neutral / Unbound"]
```

1. Install **Tailscale** أو **WireGuard** على آلة الحصن الخاصة بك.
2. الثقة AdGuard Home للاستماع إلى الواجهة الافتراضية للشبكة `bind_hosts` في الساعة `AdGuardHome.yaml`).
3. في تطبيق (تيلك) المتنقل، إختار آلة الحصن **Global Nameser** وتفعيلها محليا **Override DNS**.
4. **النتيجة:** كل حركة المرور الخاصة بك المحمولة خارج المنزل سوف السفر شفرة إلى PC الخاص بك وسوف تغادر من خلال شبكة تور من خلال AdGuard Home.

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
