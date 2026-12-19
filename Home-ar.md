# 🛡️ مرحبا بكم في AdGuard Home's Wiki + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **نسخة موثقة: v2.2.10 (2026-12-18)** · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [دليل التركيب](Guia-de-Instalacion-ar)

مرحبا بكم في الوثائق الرسمية والكاملة **`adguardhome-tor-dns-fortress`** Project, an structure with high privacy, censorship elusion, anti-leaking mitigation and perimetral shielding for Windows 11 and 10 workstations and networks.

---

## 📚 الدليل المواضيعي

### 📖 [Master Manual of Fortress (wiki- adcare)](wiki-adguard-ar)
The main encyclopedic document that consolidates into a single article::: الفلسفة التصميمية، ونموذج التهديد، والرسوم البيانية الطبوغرافية، والصيغ الرياضية للكشف عن الحمض النووي، والتحسين الأمثل للمخدّرات، والتركيب والرصد.

---

### 🏛️ Architecture and Security
* **[Architecture and Data Flow](Arquitectura-y-Flujo-de-Datos-ar):** Temporary sequence diagram (Mermaid) with package path from application to DoH / Tor bridge, Unbound recursive and passive phase Snort ids.
* **[Snort 2.9.x IDS Native to Windows 11](Snort-IDS-Nativo-Windows-11-ar):**الإدماج السلبي**Npcap** التعايش مع `WinDivert` (GoodbyeDPI55 قاعدة محلية`config/local.rules`), `ntfy` DPAPI تنبيهات عبر تور وإعادة التحويل النظيف`revert_snort.ps1`).
* **[Riptography DNSSEC &quot; Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar):** Cryptographic confidence chain (KSK, ZSK, RRSIG) and neutralisation of commercial hijacking of nonexistent domains by ISPs.
* **[الحل النهائي للميناء 53 بشأن النوافذ 11](Solucion-Puerto-53-Windows-11-ar):** إجراءات الطب الشرعي المنخفضة المستوى والهندسة العكسية `ipnathlp.dll` حل اختطاف `SharedAccess` (ICS / Hyper-V).

---

### 🧠 الاستخبارات والفرز
* **[Sentinel AI and Seat Traffic](Centinela-AI-y-Trafico-Senuelo-ar):** Mathematical explanation of Shannon's Entropy calculation for DGA malware and DIY noise system with dynamic jitter (20-55s).
* **[Black Lists and](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) Threat Feeds:** Active Filter Directory, AdGuard Home advanced rule syntax and intelligence feed subscribing (URLhaus, ThreatFox).

---

### 🚀 Deployment and Hardening
* **[دليل التركيب السريع (1-Click)](Guia-de-Instalacion-ar):**النشر 1-Click with**`INSTALAR-TODO.cmd`**)SHA-256(Authenticode تحقق AdGuard Home مساعدة بدون بروزر وكلمات سر في خط القيادة، وموجزات النظم الوطنية لسواتل الملاحة، والشخير الاختياري، و 28 جناحاً للتفتيش.
* **[Hardening Sailors and](Hardening-Navegadores-y-Sistemas-ar) Systems:** Optimal formation of Brave, Chrome, Edge and Firefox Encrypted Clientello (ECH) Automatic deactivation of LLMNR, NetBIOS and WPAD with Windows.
* **[Integration into Router and](Integracion-en-Router-y-Dispositivos-Moviles-ar) Mobile Devices:** How to protect your whole domestic network (Smart TVs, consoles, Android mobile and iOS) and mobile harmony formation with WireGuard / Tailscale.

---

### 📊 Operations and Métrics
* **[Benchmarks and](Benchmarks-y-Pruebas-de-Rendimiento-ar) Latency Tests:** empirical response time measurements (0 ms in RAM cache), memory impact (180 MB for the whole suite) and automated login script.
* **[Operating and Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery-ar):** Standard Operating Procedures (SOP), data-free update, Tor circuit rotation and incident recovery playbooks.
* **[University Networks, VPN and](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) Connecting Cortes:** complete campus diagnosis (*eduroma*), captive gates, VPN *Split-DNS* / *Kill-Switch* with fortress dNS and other Internet cuts.
* **[Zero Trust Verification (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-ar):** 8 external and destructive empirical tests (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) to check that nothing's simulated.

---

## ⚡ Links and External Resources
* 📂 [Official Repository at GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Living Diagnostics Suite (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [ملف المؤلف (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (audit closure)

* **مساعد لوثائق تفويض:** `asistente-adguard.ps1` writes the actual Panel Password (`$panelSecret`) to `PANEL-CREDENCIALES.txt` after shielding ACL, cleans the memory changing and verifies `$LASTEXITCODE`.
* **ACL failed-los in notifications:** `snort-notify.ps1` يخلق فارغا `.curlcfg`تطبيق `icacls` (ب) مصحوبة بملحقات سارية`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`شيكات `$LASTEXITCODE` وبعد ذلك فقط يكتب وثائق التفويض. إذا فوت العودة `acl-failed-<código>`.
* **Parity and clean at `C:\Snort`:** EOL CRLF set at `.gitattributes`, similar SHA-256 hashes on 9 shared files, `VER_SNORT.exe` (without sign) removed and supported and `AdGuardHome.exe` v1.0.2 signed documented versuspin v1.0.2.
* **UX and lint:** `test_fortress.ps1` إضافة `-Pause` ويستثنى من ذلك الاسترخاء التفاعلي للتصفيق/نظام تقييم الأداء `.git`, `node_modules` و `dist` `tools/check-i18n.py` وتقتضي اللبنات، تعادل 80 في المائة من الأبواب والصيغة الحالية. ترجمة كاملة إلى 12 لغة من لغات المستودعات والويكي.

### v2.2.9 — الأساس الموروث (تدقيق سابق)

* **السرية المغلقة:** `snort-notify.ps1` ليس لديه عوده صامته `https-direct` (مع (تور فقط `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. المتقاعدون يرتدون البقايا الدوارة الخلاقة `[WARN]`.
* **المثبّت المتحقق منه:** يثبّت `descargar-componentes.ps1` الإصدار وبصمة SHA-256 (AdGuard Home v1.0.2، Tor 16.0.4، GoodbyeDPI 0.2.2) ويتحقق من توقيع Authenticode لـ `AdGuardHome.exe`؛ ويتوقف بالرمز 1 عند عدم التطابق.
* **الأسرار المحمية:** كلمة سر بملف الغلاف الجوي مع شركة ACL الحصرية وشركة ACL الفورية `PANEL-CREDENCIALES.txt` و `.env` بدون `-SkipEnvAcl`.
* **متسامحة في الفشل:** التحقيق الفعلي لـ (أو دي إس) `TimeoutMs=6500`/ SOCKS 9050 قبل التمكين من الطوارئ.
* موحدة **شخير:** 55 قاعدة مطبقة`1000103` و `1000110` - `1000112` rev.2), NSSM log circulation, mutex watch dog /) `Snort_Health`, `verify_snort.ps1` و `snort-manager.ps1` تمت مواءمتها `jpscalero/snort-fortress` v1.1.1.1.1.g.
* **الجودة و 12 لغة:** CI with universal BOM, PSSA blocking, version validator, links and i18N. وثائق بـ 12 لغة في المستودع وتغطية بلغة في هذه الويكي (اللغة)[اللغات](Idiomas-ar) اللغات.
