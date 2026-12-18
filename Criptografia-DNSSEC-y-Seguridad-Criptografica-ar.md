# 🔒 Riptography DNSSEC and Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Updated v2.2.10 (2026-12-18):** الرصد التشفيري للغير (SHA-256) Authenticode `AdGuardHome.exe`SHA-256 نزاهة ملف 49 في `C:\AdGuardHome` و DPAPI جيل ntfy موضوع [اللغات](Idiomas-ar) [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


In the structure of the fortress, the encryption of the transport channel (DoH (حول (تور **السرية** و **الهوية** لكن **الحجية** معلومات من مصدرها. 

To ensure that nobody can adulterate the DNS response, the system implements **DNSSEC (نظام الأسماء الرئيسية)** and a **Bugus NXDOMAIN** وحدة كشف

---

## 1. DNSSEC Cryptographic Trust Chain

DNSSEC adds digital signatures to DNS registries based on asymmetric key cryptography (ECDSA / RSA-SHA256).

```mermaid
graph TD
    Root["🔑 Zona Raíz (.)<br/>Clave KSK Raíz (ICANN)"] -->|Firma DS| TLD["🔑 Zona TLD (.org / .com)<br/>Clave ZSK / KSK de Zona"]
    TLD -->|Firma DS| Domain["🔑 Zona de Dominio (github.com)<br/>Clave Pública del Dominio"]
    Domain -->|Firma RRSIG| Record["📄 Registros A / AAAA / HTTPS<br/>(Datos Verificados)"]
    
    subgraph ValidacionLocal ["🛡️ Validación Criptográfica en AdGuard Home"]
        Record -.->|Comprobación RRSIG| Validator["Cálculo Criptográfico Local<br/>(enable_dnssec: true)"]
        Validator -->|Firma Válida| Trust["✅ Auténtico y No Modificado"]
        Validator -->|Firma Inválida / Tamper| Drop["🚨 SERVFAIL (Ataque Bloqueado)"]
    end
```

### الوثائق المتضمنة
1. **التوقيع:** يحتوي على توقيع رقمي محوسب على مجموعة من السجلات باستخدام مفتاح المنطقة الخاص
2. **DNSKEY:** يحتوي على المفتاح العام الذي يستخدمه AdGuard Home التصديق على `RRSIG` توقيع
3.  **DS (Delegation signer):** The *Hash* مفتاح التبريد `DNSKEY` نُشر في مجال الأب (هـ) (ز) في `.com` للمجال `ejemplo.com` خلق سلسلة غير متقطعة حتى المفتاح الجذري للشبكة
4. **NSEC / NSEC3 (Next Secure Record):** Intruded cryptographic demonstration that a **domain does not exist**, preventing intermediaries from inventing responses or abolishing legitimate domains.

---

## 2. التهديدات الناجمة عن DNSSEC في الحصن

| Mitigado Attack | آلية الهجوم | كيف DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (Kaminsky Attack)** | Injection of counterfeit UDP packages with divestified transaction IDs to associate a bench with a malicious IP. | المهاجم ليس لديه المفتاح الخاص لتوليد الرياضيات `RRSIG` سجل AdGuard Home نبذ الرد الفاسد. |
| **BGP Rite Abduction (BGP Hijacking)** | Announcement of fraudulent routes by malicious AS to intercept traffic to public DNS servers. | وحتى إذا وقعت حركة المرور على خادم الـ دي إن إس، فإن أي رد معدّل لن يكون له توقيع صحيح وسيرفض. |
| **Retirement of Domains by IAPA** | المشغلون الذين يعيدون توجيه المواقع الخاضعة للرقابة إلى بوابات الحصار الحكومية | The signature of the legitimate site will not match the IP of the IAPA blocking gate, leading to an immediate rejection. |

---

## 3 الدفاع ضد الإختطاف "بوغوس نكسدومين"

### (ممارسة (آي بي أي
عندما يصنف المستخدم نطاقاً غير موجود (مثلاً) `web-que-no-existe-12345.com`معيار الـ دي إن إس يَرْكضُ للعَودة **`NXDOMAIN`** رمز الاستجابة

Nevertheless, numerous Internet providers (Movistar / Telefónica, Vodafone, Orange, Comcast and Verizon) intercept queries that should be returned `NXDOMAIN` and responded with a **fake IP address** with its own advertising servers:
* إعادة توجيه المصفح إلى البوابات مع الإعلانات، ورعاية الوصلات وتتبع البيكسلزات.
* تطبيقات الإفطار التي تعتمد على تلقي مشروع `NXDOMAIN` التحقق من الأسماء أو الكشف عن مدى توافر الخدمات.

### قائمة NXDOMAIN في `AdGuardHome.yaml`
في الحصن، قمنا بإعداد `bogus_nxdomain` التوجيه بأوسع صور الاختطاف انتشاراً:

```yaml
dns:
  bogus_nxdomain:
    - 92.242.140.21       # Barefruit ISP Hijack
    - 92.242.132.16       # Barefruit ISP Hijack
    - 92.242.132.24       # Barefruit ISP Hijack
    - 212.166.190.241     # Telefónica / Movistar España DNS Redirector
    - 212.166.190.242     # Telefónica / Movistar España DNS Redirector
    - 80.58.61.250        # Terra Networks / Telefónica Ads
    - 80.58.61.254        # Terra Networks / Telefónica Ads
    - 62.36.225.150       # Vodafone España Redirector
    - 146.112.61.106      # OpenDNS Block/Search Guide
    - 8.15.7.117          # Level 3 Search Hijack
    - 8.15.7.118          # Level 3 Search Hijack
    - 63.251.179.17       # Qwest / CenturyLink Hijack
```

**آلية العمل:** إذا أي خادم في أعلى النهر يعود عنوان IP مدرج في `bogus_nxdomain`, AdGuard Home الكشف عن عمليات الاختطاف التجارية، والتخلص من IP، ومنح العميل المعيار الواضح `NXDOMAIN` رمز.

---

## 4. Comparison Matrix

| البروتوكول | التعبئة في مجال النقل العابر | البيانات | IP Hide to Solvent | Irrigation of IPR at IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ No | ❌ No | ❌ No (IP exposed to IPS and server) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Only if there are DNSSEC | ❌ No (IP exposed to server) | ⚠️ Poor (port 853 easily blocked) |
| **DNS-Over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Only if there are DNSSEC | ❌ No (IP exposed to server) | 🟡 Media (mixed with 443 web traffic) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Tor | ✅ **التشريح DNSSEC** | ✅ **100% Anonymous (Tor Departure Node IP)** | ✅ **Maximum (WinDivert fragmentation TCP)** |

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
