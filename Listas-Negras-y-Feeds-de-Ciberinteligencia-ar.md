# 🎯 Negra Lists and Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Updated v2.2.10 (2026-12-18):**:: تعزيز قواعد الشخير الموسع (55) الكشف عن الحمولات وجيم-2. [اللغات](Idiomas-ar) [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


ويشمل الحصن اختياراً منحوناً لمرشحات المباني التي تجمع بين الحماية من الإعلانات الاقتحامية، ومتعقبي القياسات البيولوجية/المقياس عن بعد، وبصورة رئيسية، **Active Threat Intelligence Fees** (المياه، الفيزياء، الناموسيات C2).

---

## 📋 1. Directory of Lists integrated into the Plantation

| القائمة/التغذية | مورد/محافظ | النهج الأمني | كمية مكافئة لشؤون الإدارة والميزانية |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | فريق جوارد | Ads, telemetry banners and global web analytics. | ~60.000 |
| **AdWay Default Blocklist** | المصدر المفتوح | مجالات الإعلان والتقدير عن بعد الخاصة بالنظم الإيكولوجية المتنقلة والتطبيقية. | ~15.000 |
| **OISD Blocklist Small**| ستيفان شيلدون (OISD) | قائمة المتقاعدين**صفر** ايجابي، انه يحجب المسار دون كسر الملاحة المشروعة | ~45.000 |
| **The Big Blocklist** | الخياطة | توحيد شامل لخواديم الإعلانات المتخصصة والمتقاة من بُعد والتدفئة. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Addresses and domains with confirmed activity of distribution of exploits and Trojan. | ~1.500 |
| **Phying Army** | Phying Army Project | تنظيم حملات نشطة بسرقة الائتمان والزرع المصرفي والبرمجيات المصرفية. | ~35.000 |
| **Scan Blocklist** | Ddelion Sprout | احتيالات الدعم التقني، والمولدات غير المشروعة، والبوابات المزورة. | ~12.000 |
| **WindowsSpyBlocker (Spy Rules)** | مجنون | التليفزيون، تشخيص المعلومات الأساسية، خواديم التشخيص من ميكروسوفت وندوز. | ~800 |

---

## 🛠️ 2. AdGuard Home Advanced Filtering Syntax Guide

يمكنك إضافة قواعد عرفية `C:\AdGuardHome\AdGuardHome.yaml` تحت `user_rules:` القسم أو مباشرة على الوصلة البينية (الشبكة)`Filtros` > `Reglas personalizadas`):

### A. الحصار الأساسي المفروض على القاع والضواحي
```adblock
||tracker.ejemplo.com^
```
* إنه يحجب `tracker.ejemplo.com` وأي شوارع `sub.tracker.ejemplo.com`.
* The `^` ويتصرف الطابع كاسم نهائي أو تعيين حدود للميناء.

### B. Rewrite to NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* يُعيد رمزاً قياسياً لـ"مجال غير موجود" بدلاً من الرد عليه `0.0.0.0`مثالية DoH قنابل (كما هو الحال مع فايفوكس) لإجبار نظام د.

### جيم - الحصار الكامل للبلدان النامية غير الساحلية (الدين)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* وكثيراً ما يُستخدم حل أي مجال في إطار مجالات جديدة عالية المستوى لمطابقة المحفوظات المرفقة.

### D. الإعفاء والقائمة البيضاء (القائمة البيضاء)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* The `@@` ويحدد قانون الاستبعاد قاعدة الاستبعاد.
* The `$important` ويعطي التعديل أولوية عليا للقاعدة ويتجاهل أي قائمة مجتمعية سوداء تشمل المجال عن طريق الخطأ.

### E. حاجز القرار المخفي (ألبان قريب خاص/أيكلود ماسك)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* إنه يمنع أجهزة التفاح في الشبكة من قيادة حركة المرور لوكالة (آيكلود) لضمان مرور جميع الاستفسارات من خلال رصد وتشفير الحصن

---

## 🌐 3. دمج رسوم التبليغ في الزمن الحقيقي

لبيئة الشركات أو عالية الأمن، يمكنك الاشتراك AdGuard Home لتغذية المعلومات الاستخباراتية ذات التهديدات المفتوحة الدينامية:

### التغذية الموصى بها:
1. **URLhaus (Abuse.ch):**
(أ) التوزيع النشط للمصابين بمرض البرمجيات المضللة والمخدرات:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **التهديد:**
IoCs and botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**
Export of threat pulses in host list format.

### كيفية إضافتها:
1. أدخل AdGuard Home الفريق `http://127.0.0.1`.
2. انتقل إلى **عوامل التصفية** > **قوائم حظر DNS**.
3. Click **مضاف**>**لإضافة عادة** القائمة
4. أدخلي اسم و URL وسوف تقوم AdGuard Home بتحميل وتجميع القائمة آلياً في ذاكرة إدارة السجلات والمحفوظات وتحديثها على فترات زمنية محددة.

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
