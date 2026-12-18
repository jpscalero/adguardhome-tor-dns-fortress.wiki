# 🌐 Advanced Navigation Hardening and Operating System

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Updated v2.2.10 (2026-12-18):** تم التحقق من شبكة المضيف `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD و `NetbiosOptions=2` (أ) في المكيفين النشطين؛ إنذارات شخيرة `1000060` – `1000062` / `1000070` تأتي من الاصطناعية `verify_snort.ps1` و mDNS مِنْ معداتِ الشبكةِ المحليةِ الأخرى، هم يُظْهَرونَ بدون قيود ويَكُونُ عِنْدَهُم تصفية `threshold.conf` (300 s/120 s). · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


For a DNS structure such as **AdGuard Home + Tor** ومن أجل تحقيق أقصى قدر ممكن من الخصوصية والأمن، يُطلب من العملاء المحليين (نظام التشغيل والمصفوفين الشبكيين) أن يُشكلوا على النحو المناسب لتجنب قنوات الهروب الثانوية (النظام التشغيلي والشبكة الإلكترونية).*تسربات القناة الجانبية*).

---

## 1 Fan Removal in Windows at System Level

ومن خلال التقصير، تدمج منظمة &quot; ويندوز &quot; بروتوكولات لتسوية الأسماء القديمة مصممة لشبكات المكاتب المحلية في التسعينات. ويمكن لهذه البروتوكولات أن ترشّح طلبات خارج النفق المحلي للدائرة:

### A. LLMNR التعطيل (قرار الأسماء المتعددة الألياف غير المحلية)
LLMNR is a critical vector of poisoning in local networks (*-type attacks Responder* / NetNTLM hash capture).
مفتوح PowerShell مديرة ومديرة:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. NetBIOS deactivation on TCP / IP
NetBIOS transmits periodic (*البث الإذاعي*)يرسل هذا التقرير اسم المعدات والمجالات الداخلية.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### جيم - التحديد النهائي للحياد WPAD (ويب Proxy Auto- Discovery)
WPAD البحث النشط عن `wpad.<tudominio>` مضيف لتحميل الدبابير إذا هاجم أو جهاز تحديد المواقع الخاص بك حقن WPAD سجل، يمكنك إعادة توجيه كامل حركة المرور على الإنترنت.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
To ensure that Windows does not re-use old router or ISP frted responses:
```powershell
Clear-DnsClientCache
```

---

## 2. هدر لشبكة الكروم (بريف، جوجل كروم، ميكروسوفت إدج)

المصفوفون الموجودون على أساس الكروم لديهم كومة شبكة متطورة من المفارقات`BuiltInDnsClient`للتنسيق مع الحصن المحلي

### A. تأمين المُنشأة البديلة لـ دي إن إس في بروزر
* الذهاب إلى: **** (`brave://settings/security` or `chrome://settings/security`).
* في القسم **Use DNS secure**:
  * **الخيار الموصى به:** مختارة **"مع مقدم الخدمات الحالي"**.
*لماذا؟* أن يفوض هذا القرار إلى نظام التشغيل (`127.0.0.1:53`)، باستخدام AdGuard Homeذاكرة (رام) المتفائلة، ونفق (تور) و(آي سنتينيل)
  * **EVITAR:** الغش اليدوي `https://127.0.0.1/dns-query` In the browser unless a local SSL certificate with an extension SAN specific to the `127.0.0.1` IP has been issued and imported. Fold DoH إلى آي بي رقمي بدون إس يُثبتُ سببَ `DNS_PROBE_POSSIBLE` حصار

### B. Encrypt Clientello (ECH)
ECH figure the domain name (SNI) during the *مصافحة يدوية* "أولاً "تي إل إس 1.3 منع الوسطاء من معرفة الخادم الذي تتصل به
* لتفقد إذا كان مركبك مصاباً بـ "إي سي" `https://crypto.cloudflare.com/cdn-cgi/trace` ويحصل على `sni=encrypted` الخط
* في الحصن AdGuard Home تصميمات النظم الوطنية لسواتل الملاحة وتقديمها **النوع 65 (HTTPS / SVCB)** (ب) مطلوبة للتفاوض بشأن تكنولوجيا المعلومات دون التدخل في التشفير.

### C WebRTC Fugas Mitigation (IP Leakage)
ويمكن للشبكة أن تحاول التغاضي عن العملاء والأنفاق بإرسال حزمة من طراز STON/TURN إلى UDP.
In Brave:
* الذهاب إلى: `Configuración`. `Privacidad y Seguridad`. `WebRTC`.
* اختيار: **" To disabled UDP without proxy"** (*Unable non-proxy UDP*).

---

## 3 هدر موزيلا فايفوكس

ويستخدم فوكس كومة شبكة مستقلة (نيككو) مع توافر خيارات أمنية متقدمة في `about:config`:

| البارامترات `about:config` | القيمة الموصى بها | الغرض |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (disabled) or `5` (default) | وهو يستخدم مصمم النظام المحلي (`127.0.0.1:53`) الذي توجهه شركة AdGuard Home + Tor بدلاً من تفويضه إلى كلود فلار/TheDNS من موزيلا. |
| `network.dns.echconfig.enabled` | `true` | Enabling SNI encryption using Encrypted Clientello on TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | It enables the use of DNS HTTPS logs to accelerate HTTP / 3 and ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | إنه يحجب قائمة الوصلات البينية للشبكة المحلية من خلال شبكة الإنترنيت |
| `network.prefetch-next` | `false` | فكّر في التحفّل المتوقّع للوصلات غير الملتمسة. |
| `network.dns.disablePrefetch` | `true` | منع فايفوكس من حل أسماء النطاقات قبل أن ينقر المستخدمون |

---

## 4. زيادة التلقائية ومراجعة الحسابات السلبية

يقوم القلعة بتشريح كل هذه التدابير دون تطبيق تغييرات يدوية واحدة تلو الأخرى

*  `scripts\harden-network-protocols.ps1`: تم تعطيلها **LLMNR**, **TCP / IP NetBIOS**, **WPAD** (`AutoDetect = 0` + `DisableWpad = 1` و **SMBv1** على جميع الوصلات البينية النشطة
*  `scripts\harden-browser-doh.ps1`: مع سياسات DoH و **الكروم**, **Edge** و **الشجاعة** منع *التجاوز* of of AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: التطبيع *بصمات أصابع*سياسات القياس عن بعد والعزلة في المستنقعات
* **passive network audit with Snort 2.9.x ids (`config/local.rules`):** Even if the host has LLMNR / NBT-NS / WPAD disabled, other LAN devices can issue `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) or `wpad` polls. Snort records these events at `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) to confirm in real time that there are no leaks or active suplantations on the local network.

إذا كنت تفضل أن تطبق فقط تشديد بروتوكولات ويندوز من PowerShell مدير:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
