# 🔎 Snort 2.9.x IDS Native to Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Updated to **v2.2.10**; [Languages](Idiomas-ar)

> **Passive Real-time Perimetral Detection Cap (`Snort 2.9.20-WIN64 GRE` + `Npcap`), co-existing without conflict with `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) and `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1 لماذا الشخير 2.9 Win64 في حالة سلبية (وليس الشخير 3) ؟

على النافذة 11 **الشخير 3 ليس لديه مواطن مستقر** دعم خارج WSL/ Linux. **Snort 2.9.x Win64** الفرع (تحقق من ذلك) `2.9.20-WIN64 GRE Build 82`عروض الأسر المحلية باستخدام **Npcap** دون فرضية أو زيادة في حجم الشبكة وتشغيلها في ويندو`SnortIDS`- خدمة مع انخفاض استهلاك حركة RAM.

| المقرر التقني | التنفيذ في الحصن | السبب |
| :--- | :--- | :--- |
| **مهندس** | `Snort 2.9.20-WIN64` at `C:\Snort\bin\snort.exe` | الاستقرار الطبيعي x64 `sf_engine.dll` / `sf_*.dll` المعالجات الأولية |
| **القبض على السائق** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Untouched NDIS LWF coexists with `WinDivert64.sys` (`GoodbyeDPI`) |
| **أسلوب التشغيل** | ids`-A fast` إلى `C:\Snort\log\alert.ids`) | عدم وجود أي خطر بعرقلة ميناء `53` |
| **الإخطار المضمون** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**failed - closed**) | بدون صمت `https-direct` فقط إختاري `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` انفجارات جماعية مضادة للحشرات |

---

## 2. الهندسة المعمارية والتكامل مع القلعة

```mermaid
flowchart LR
    LAN["🌐 Adaptador Físico LAN / Wi-Fi"] -->|"Copia pasiva L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Coexistencia sin interferencia"| LAN
    Snort -->|"Escribe alertas (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (SERVICIO LOCAL)"]
    Notify -->|"Lee URL cifrada DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed vía SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Red Tor"]
    Tor --> Ntfy["📱 Topic Privado ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Monitoriza SnortIDS, alert.ids y Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Comprime > 10 MB / Retiene 14 .zip"| AlertLog
```

---

## 3 النشر الآلي

The [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (أو السيد (سالتر `-IncludeSnort`)أ(أن يُدمج تلقائياً إدماجاً كاملاً في ويندوز 11/01:

1. **Pre-flight without conflict:** Verifies `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` at `53` port and autodetects the actual LAN subnetwork, link door and activated `\Device\NPF_{GUID}` interface.
2. **DLS Mitigation x86:** The official Snort 2.9.20 Win64 نُسخ مطلِقة من طراز Installer 32bit DLS Winpchap`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`في `C:\Snort\bin\`. المدمج يزيلها تلقائياً `C:\Snort\bin\legacy-x86-winpcap-bak\` التحديات `C:\Windows\System32\Npcap` في الساعة `PATH` و `AppEnvironmentExtra`.
3. **الثقة المقيدة:** الأجيال `C:\Snort\etc\snort.conf` من `config/snort.conf.template`)مع(`config checksum_mode: none` للتسامح *تفريغ مركب TCP*والتركيبات `config/local.rules` (55 قاعدة). "فاليد" `snort.exe -T -c C:\Snort\etc\snort.conf`.
4.  **الخدمات والمهام:** التسجيل `SnortIDS` المسار **NSSM** (`AppDirectory=C:\Snort\bin` الوحدة `npcap` المهام `Snort_Notify_Watcher` (الامتيازات الدنيا) `S-1-5-19`), `Snort_LogRotate` و `Snort_Health` (كل 5 دقائق، حصة المتحولين) `Global\\FortressSnortService` مع المراقبة، ثابتة Npcap `AdminOnly=1` and updates `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` و `snort-manager.ps1` تزامن مع الأخ المستودع `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. The 55 Local Rules (`config/local.rules`)

تستخدم جميع القواعد متغيرات دينامية (المتغيرات الدينامية)`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`الشكل والنطاق `SID 1000001` - `1000112`:

| SID range | الفئة | ماذا تجيب؟ |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Monitoring Domains** | HTTP / SNI / DNS access to `facebook`, `instagram`, `tiktok` and `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN/ External** | `echo-request` between `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) and external pings |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NUL and payload polls `Nmap` to `:53` / `:80` of `$LOCAL_IP` and sweeping `$HOME_NET` |
| `1000030` | **Access SSH** | TCP attempts to port `22` للآلة المحمية |
| `1000040` | **RDP Access** | TCP attempts at `3389` port at `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | UDP/ TCP traffic port `53` من `$HOME_NET` للخوادم الأخرى `127.0.0.1`, `$GATEWAY_IP` و `$LOCAL_IP` |
| `1000060`–`1000062` | **Local discovery** | Multicast traffic / broadcast `mDNS` (`5353`), `LLMNR` (`5355`) and `NBT-NS` (`137` / `138`) in LAN |
| `1000070`–`1000071` | **Attack WPAD** | HTTP/ DNS consultations or requests with `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT &apos; Ports Fortress** | DoT (`853`) outbound and outside attempts to internal ports (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **القواعد الموسعة (2.2.7 +)** | SSH / RDP gross force, ICMP scans and Food, remote external accesses, Telnet / FTP / SMB / RDP / VNC / SSDP to the Internet, backdoor ports, ICMP exfiltration (`1000103` الآن `dsize:>512` الإلغاء: 2) والمستعملون المشتبه بهم |
| `1000110`–`1000112` | **تحميل HTTP** | `.exe`, `.ps1` و `.bat` في النهاية الفعلية للأشعة فوق البنفسجية `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) بدون زور `.battery` أو `/exec` |

---

## 5 تنبيهات مأمونة بالدفع`snort-notify.ps1`)، التناوب والمراقبة(

* **التشفير العالي DPAPI:** عند نشرها`fortress-snort-<32 hex>`الموضوع عشوائي مع `DPAPI LocalMachine` في الساعة `C:\Snort\etc\notify.env` (`ACL` مقصورة على `SYSTEM`, `Administradores` و `SERVICIO LOCAL` / `S-1-5-19`متولدة
* **الخصوصية المغلقة (v2.2.10):** مع `SNORT_NTFY_VIA_TOR=1` (الجمع) **ليس لديه أيّ إخفاق تلقائي `https-direct`**. إرسال مباشر مسموح به فقط `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (يرجى اختيار في الذي يفضح IP الفعلي) أو بشكل مستقل بدون تور. كل محاولة تستخدم `--max-time 8` مع محاولتين و نصف SOCKS5 الإبداع`--proxy-user`لإجبار دائرة أخرى إذا فشل (تور) ستسجل `[WARN]` مع البقّة والأحداث المُعلّقة مع التراجع عن الـ60 درجة لتجنب حجب القراءة `alert.ids`. The URL / topic and token are never passed into the command line (time file with restricted ACL removed from `finally`).
* **Filling v2.2.10:** the `.curlcfg` الملف الزمني يُنشأ فارغاً، مختلطاً `icacls` (ب) استخدام النظام الآلي الفعلي`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`ونسخ فقط مكتوبة إذا `$LASTEXITCODE` هو صفر (إذا فوت: `acl-failed-<código>`) `VER_SNORT.exe` (توقيع وين فورمز فيسور) `FileVersion 0.0.0.0`تم سحبها من `C:\Snort` وحُفظ على أنه خلفي خارجي الاستخدام `COMPROBAR_SNORT.cmd` أو `GESTOR_SNORT.cmd`.
* **Antispam and privacy:** انفجارات إنذارات خطية (قمع النظام العام) `20 s` / `60 s` في اكتشاف الشبكة المحلية وفوق 6 شحنات `15 s`و يخفي الأشغال الداخلية`LAN(.xxx)`, `LAN-IPv6`).
*  **التناوب الكامل:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1` يوميا `03:30` وكل `6 horas`: الضغط `alert.ids` بينما تمر `10 MB` في `C:\Snort\log\archive\alert-*.ids.zip` (يحتل 14) `snort.log.*` أكثر من 24 ساعة **تحتفظ بآخر 10 لوحات من طراز NSSM** (`snort-service.stderr-*` / `stdout-*` و مكسور `notify\snort-notify.log` (أ) `.old` إذا أكثر من 1 MB.
* **Watchdog`watchdog.ps1`و `Snort_Health`:** كلاهما `SnortIDS`, `snort.exe`, `alert.ids` و `Snort_Notify_Watcher`. الحصة `Global\\FortressSnortService` المتحولون من أجل تجنب إعادة بدء الخدمة في آن واحد. وكلبة المراقبة تعيد أيضاً تشغيل تور إذا فشل ناتجها.

```powershell
# Consultar la URL/topic actual para suscribir el móvil en ntfy (Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar notificación de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

---

## 6 واجهات وقيود الجبهة الوطنية القومية الوطنية القومية على النوافذ

| واجهة الصندوق | استخدام في الحصن | الحواشي والمعوقات |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **الخدمة المستمرة `SnortIDS`** | Capture of LAN traffic, leaking and multicast / broadcast traffic from third parties (p. (3) e. (ز) mDNS. In Wi-Fi *and* (`Dot11Support=0`) adaptors, firmware 802.11 discard unicast intended exclusively for other LAN MTS |
| `\Device\NPF_Loopback` | **Timely audit under demand** | Capture `127.0.0.1` ووصلات محلية لشركتك الشخصية مستبعدة من الخدمة المستمرة لتجنب الضجيج المستمر `decoy_dns.js` و `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` في المسبح لا يأتي من سنورت:** الشخير يعمل بطريقة سلبية ولا يحجب الإتصالات إذا كان مجالا مشروعا (مثلا) `netflix.com`عروض `ERR_ADDRESS_INVALID`, AdGuard Home العودة `0.0.0.0` استخدام `filtering.blocked_services.ids` أو قاعدة عرفية `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. القيمة في 1 Clic and Cleaner Reversion

*  **التحقق الشامل:** رقيق مزدوج **`COMPROBAR_SNORT.cmd`** (أو تشغيل) `verify_snort.ps1` هذا يفحص الجناح الكامل **28/28** من الحصن `test_fortress.ps1`)، حالة `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 قاعدة، قراءة/تناوب `alert.ids` العمل المنزلي `Snort_Notify_Watcher` ادفع ntfy من قبل تور وبيانو SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1` يقدم 12 خيارا: الحالة، والتنبيهات، والقواعد، والتشكيل، والتحقق، والخدمة، والتناوب، والإخطارات، والنزاهة، والإبلاغ، والمهام، والمساعدة.
*  **التصحيح الكامل وغير التدميري:** لإزالة الشخير بالكامل `SnortIDS` المهام `C:\Snort` والمدخلات الإضافية `PATH` إعادة `watchdog.ps1` و `fortress.manifest.json` الأصلية **Untouched `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` و `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

انظر أيضا التقرير المرجعي [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **العلاقة مع `jpscalero/snort-fortress`:** Snort ids is also published as an independent repository and release ()`jpscalero/snort-fortress` v1.1.0. في هذا المستودع `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` و `snort-logrotate.ps1` متطابقة مع تلك النسخة `scripts/setup-snort.ps1` هو التنفيذ الكانتوني `extras/snort/*.ps1` هي ملفوفات التوافق.
