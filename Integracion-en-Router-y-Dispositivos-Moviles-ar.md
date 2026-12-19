# 📡 Integration with Router and Mobile Devices (All Network)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Updated v2.2.10 (2026-12-18):** وثائق متوائمة مع المادة 2.2.10 (السلّال المتحقق، و 12 لغة، ودليل حل المشاكل المحدّث). [اللغات](Idiomas-ar) [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


حتى إذا كان الحصن مثبتًا على جهازك الرئيسي بنظام Windows 11 (`192.168.1.50`)، يمكنك توسيع حمايته المحيطية ونفق Tor وحارس AI إلى **جميع أجهزة منزلك أو مكتبك الصغير** (هواتف Android/iOS الذكية، وأجهزة التلفاز الذكية، وأجهزة ألعاب الفيديو، وأجهزة IoT).

---

## 🏠 1. تشكيلة المستوى المتدرج (شبكة الحفر)

وعند إنشاء IP للآلة التي تقيم فيها القلعة كخادم رئيسي لدائرة الأمن الوطني في خادم الحاسب الآلي للجهاز، فإن أي جهاز يربط شبكة الواي فاي أو Ethernet سوف يرث الحماية تلقائيا دون تركيب برمجيات إضافية.

### الخطوات العامة:
1. الوصول إلى الوصلة الشبكية الخاص بك (عادة) `http://192.168.1.1` أو بوابة الشبكة المحلية
2. إلى **قسم إقامة الشبكات المحلية**>**DHCP** سيرفر
3. أماكن العمل **خواديم DNS**:
   * **DNS Primary:** أدخل عنوان حاسوبك المحلي مع الحصن `192.168.1.50`).
   * **DNS Secondary:** **في بلانكو** أو وضع نفس IP (IP)`192.168.1.50`).
   > [!CAUTION]
   > **لا تُدخل أبدًا DNS عامًا ثانويًا (مثل 8.8.8.8 أو 1.1.1.1)**. ترسل أنظمة التشغيل الحديثة الاستعلامات إلى الخادمين معًا أو بالتناوب، ما قد يؤدي إلى تسرّب بعض استعلاماتك خارج نفق Tor دون حماية أو تصفية.
4. وفّر التغييرات وأعيد توجيه الموصل إلى تجديد الامتيازات (التنازلات)*إيجارات الفينول الخماسي الكلور*).

---

## 🔒 2. Anti-Bypass at Router (Advanced Firewall)

Many IoT devices (such as Google Chromecast, Samsung / LG Smart TV or Roku) have fixed DNS addresses encoded in their firmware (such as such as their `8.8.8.8` أو `8.8.4.4`تجاهل خيارات الخادم

إذا كنت تستخدم جهاز توجيه متقدم**OpenWt**,**الدفاع**,**حظر التفجير**,**MikroTik**أو مؤسسة**Assuchrt-Merlin**يمكنك أن تضغط على قواعد الجدار الناري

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

### Android (متصل بشبكة Wi-Fi المحلية)
1. انتقل إلى **الإعدادات** > **الشبكة والإنترنت** > **Wi-Fi**.
2. اضغط مطولاً على شبكة Wi-Fi واختر **تعديل الشبكة** (أو أيقونة الترس).
3. وسّع **خيارات متقدمة** > **إعدادات IP** > غيّر من *DHCP* إلى **ثابت**.
4. أدخل:
   * **DNS 1:** `192.168.1.50` (عنوان IP لخادم AdGuard Home).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. انتقل إلى **الإعدادات** > **Wi-Fi**.
2. المس زر المعلومات **(i)** بجوار شبكة Wi-Fi المتصلة.
3. مرّر لأسفل واختر **تكوين DNS** > غيّر إلى **يدوي**.
4. احذف أي خادم موجود وأضف فقط:
   * `192.168.1.50`

---

## 🌍 4. Protection Out of House (VPN RoadWarrior with WireGuard / Tailscale)

للتمتع بالحصنAdGuard Home (+ Tor) while using mobile data or public WiFi networks outside your home:

```mermaid
flowchart LR
    Mobile["📱 هاتف على 4G/5G / شبكة Wi-Fi عامة"] -->|نفق مشفر WireGuard/Tailscale| HomeHost["💻 خادم Fortress (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (المنفذ 53)"]
    AGH --> Tor["🧅 دائرة Tor SOCKS5"]
    Tor --> Internet["🌍 DoH محايد / Unbound"]
```

1. Install **Tailscale**أو**WireGuard** على آلة الحصن الخاصة بك.
2. الثقة AdGuard Home للاستماع إلى الواجهة الافتراضية للشبكة `bind_hosts` في الساعة `AdGuardHome.yaml`).
3. في تطبيق (تيلك) المتنقل، إختار آلة الحصن **Global Nameser**وتفعيلها محليا**Override DNS**.
4. **النتيجة:** كل حركة المرور الخاصة بك المحمولة خارج المنزل سوف السفر شفرة إلى PC الخاص بك وسوف تغادر من خلال شبكة تور من خلال AdGuard Home.

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
