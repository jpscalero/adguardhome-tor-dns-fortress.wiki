# 🚀 Rapid Installation Guide (1-Click)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> مستجدات **v2.2.10** · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

ويصف ذلك الدليل إجراءات نشر قلعة الـ دي إن إس في ويندوز 11 أو محطة ويندوز 10 من الصفر.

---

## 📋 الاحتياجات السابقة

1. **نظام التشغيل:** النافذة 11 أو 10 (64 قطعة).
2. **PowerShell:** Version 5.1 (Windows) or PowerShell 7 +.
3. **برمجيات القاعدة الموصى بها:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extract into `C:\AdGuardHome` (autotomatically downloaded and verified (SHA-256 + Authenticode) by `INSTALAR-TODO.cmd` if missing).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** To install as service (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** To install as service (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** For the DoH / Tor bridge (`5336`), Rye AI and Fancy Traffic.
   *  **اختياري (عدادات سلبية):** **[Npcap](https://npcap.com/)**)مع(*الدعم*) + **Snort 2.9.x Win64** في `C:\Snort` لتفعيل الشبكة المحلية والتسرب [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-ar).

---

## ⚡ التركيب الآلي

### الخيار ألف - التركيب في خطوة (المعدات الجديدة الموصى بها
انقر نقرًا مزدوجًا على **`INSTALAR-TODO.cmd`** في جذر المستودع: يرفع الامتيازات، وينزّل **AdGuard Home v1.0.2** و**Tor Expert Bundle 16.0.4** و**GoodbyeDPI 0.2.2** مع التحقق من **SHA-256 المثبّت وAuthenticode** (يتوقف بالرمز 1 عند عدم التطابق)، ثم يكمل معالج AdGuard Home عبر API دون فتح المتصفح ودون تمرير كلمات المرور عبر سطر الأوامر (ملف مؤقت بصلاحيات ACL `SYSTEM`/`Administradores`)، ويطبّق إعدادات الحصن ويتحقق من النتيجة. Snort اختياري ويُسأل عنه في النهاية.

> **الأخبار الأمنية ضد 2.2.10:** `asistente-adguard.ps1` يكتب كلمة السر الفعلية`$panelSecret`في `PANEL-CREDENCIALES.txt` مع ACL مدرعة ويزيل متغير الذاكرة. `snort-notify.ps1` يخلق فارغا `.curlcfg`, Valids ACL with real ASIs and `$LASTEXITCODE` وبعد ذلك فقط يكتب وثائق التفويض. Hashes SHA-256 ↔ `C:\Snort` (CRLF) و `VER_SNORT.exe` بدون علامة `failsafe-dns.ps1` Use actual UDP probe with 6.5 s of timeout and reattempts `test_fortress.ps1` الدعم `-Pause` The SHA-256 manifold regains at the end. الدليل مع `INSTALAR.cmd` يظل متاحاً كخيار باء.

### الخيار باء - مقدم PowerShell (تركيب الموظفين)
1. افتح **PowerShell مدير البرنامج** (نقر الحق البيت) قائمة) *المصطلحات (المدير)* أو *النوافذ PowerShell (مدير)*).
2. اسحب المستودع الرسمي:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. أدير نصّ (إد) `-IncludeSnort` إذا كان لديك Npcap / Snort and you wish to integrate the ids into the same passing:
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

The script will automatically care about:
* التطبيق `IcsDnsEnabled` إصلاح التسجيل في الميناء 53 (دون تغييره) `ServiceDll`).
* Departure `AdGuardHome.template.yaml`, DoH / Tor bridge (`5336`), Rye AI, Decoy, Watchdog and `fortress-analyzer.ps1`.
* اضبط جميع المحوّلات النشطة غير المحلية (non-loopback) لتشير إلى `127.0.0.1` (`::1` فقط عند تفعيل IPv6)، وشدّد البروتوكولات (`LLMNR`، `NetBIOS`، `WPAD`، `SMBv1`).
* لمعرفة أسرار `config\.env` مع **DPAPI** (`protect-env-secrets.ps1` SHA-256 (SHA-256) `protect-fortress.ps1` () وتطبيق قواعد الحماية المضادة لإطلاق النار (و) `853/TCP`, `853/UDP`, `5353`, DoH `443`).
* إنشاء مهام مقررة`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`التناوب والاختيار **Snort ids** (`scripts\setup-snort.ps1`).
* لإطلاق `test_fortress.ps1` جناح التشخيص**28** شيكات.

### الخيار جيم - إضافة أو تحديث الشخير 2.9.x IDS (55 قاعدة) بصورة مستقلة
إذا تم تركيب القلعة بالفعل وتريد أن تضيف رداء المسح الضوئي
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 State check

* **الحصن الكامل لدائرة الأمن الوطني (28/28 شيك):**رقيق مزدوج**`COMPROBAR.cmd`** أو تشغيل:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
*  **Snort 2.9.x IDS + 1-click fortress:**النقر المزدوج**`COMPROBAR_SNORT.cmd`** (أو) `GESTOR_SNORT.cmd` فيما يتعلق بخيارات الإدارة الـ 12) أو تشغيلها:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
إذا كانت جميع الاختبارات علامة `OK`معداتك مصفحة بنسبة 100% لعكس الشخير فقط بدون لمس (أدغارد) و(تور) GoodbyeDPIاركض `.\revert_snort.ps1`.
