# 🏫 University Networks, VPN and Internet Connection Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Updated v2.2.10 (2026-12-18):** الفشل لم يعد يحدث في حالة طوارئ مع دائرة البطيئة للتور: إجراء الفحص الفعلي للمبادرة مع 6.5 فترة انقطاع، بعدة جولات `ProbeAttempts` / `ProbeDelaySeconds` و جولة إضافية إذا كانت الخدمة تعمل مع جوكس 9050 مفتوحة الاستعادة الصريحة `scripts\failsafe-dns.ps1 -Restore`. · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) 


> **تحليل تقني سريع للسبب الذي يجعل الإنترنت يمكن أن تقطع في جامعة أو مركز عمل أو شبكة عامة** 

---

## 1 Map of Failed Institutional and with VPN

```mermaid
flowchart TD
    Red["🏫 Red Universitaria / VPN"] --> Gate{"¿Portal cautivo o bloqueo Tor/53?"}
    Gate -->|"Portal cautivo / Sin internet previo"| Fail1["⚠️ Failsafe ve 127.0.0.1:53 TCP vivo<br/>No pasa a EMERGENCIA; Firewall bloquea :53 DHCP"]
    Gate -->|"Firewall NGFW bloquea Tor o UDP :53"| Fail2["⚠️ Tor 9050 o Unbound 5335 bloqueados<br/>Puente 5336 devuelve SERVFAIL"]
    Gate -->|"VPN Split-DNS o Kill-Switch activa"| Fail3["⚠️ failsafe/analyzer fuerzan 127.0.0.1 en NIC VPN<br/>Bloqueo :53/NRPT rompe intranet o Kill-Switch"]
    Gate -->|"Filtro HaGeZi + GoodbyeDPI MTU"| Fail4["⚠️ filter_52 bloquea host VPN o WinDivert<br/>fragmenta paquetes con MTU bajo"]
```

---

## 2. القضية ألف: مقطعة بإستخدام وحدة تحليل الحمض النووي في جامعة أو مركز

حتى بدون تشغيل شبكة تلفزيونية، تتواصل مع شبكة ويفي (واي فاي)*eduroan*أو شبكة الضيوف أو Ethernet من المركز يمكن أن يقطع الاتصال لخمسة أسباب حقيقية للهيكل:

1. **captive gate attached to closed cycle (`Test-AdGuard53`)**:
   - وتتحقق شركة `scripts/failsafe-dns.ps1` إذا ردت شركة AdGuard بفتح قبو من طراز TCP إلى شركة `127.0.0.1:53` (`Test-AdGuard53`)، دون استشارة شبكة الإنترنت (لتجنب حدوث حالة طوارئ إذا لم يتم رفع المستوى).
   - منذ `AdGuardHome.exe` لا يزال نشطا محليا **لا تدخل `MODO EMERGENCIA`**: `127.0.0.1` في مكيف الواي فاي ويواصل `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`تم تفعيلها
   - جهاز التحكم في الحرم الجامعي يتطلب استخدام جهازه الداخلي `10.x.x.x` / `172.16.x.x` (ب) حل بوابة التوثيق الأسري ومنع حركة المرور الخارجية السابقة. `9050` لا تكتمل *الأحذية* -> `doh-tor-bridge.js` (`5336` العائدات `SERVFAIL` - Win Windows أيضا لا يحل البوابة من قبل UDP `:53` لأن الجدار الناري يحجبه
2. **University firewalls blocking Tor directly or DoH public** nodes:
   - ويستخدم العديد من المعسكرات هذه الجدران النارية التي تحجب تور`9001`, `9030`موانئ ومطبوعات من طراز TLS وعلنية DoH IPS.
   - وتستمع شركة `127.0.0.1:53` على الصعيد المحلي، غير أن المشاورات غير المأجورة تنتهي (`upstream_timeout: 5s` at `AdGuardHome.yaml` leapt before `12s` at `doh-tor-bridge.js` bridge). الحل:)ب(الجسور التمكينية)`snowflake` أو `obfs4`(وموجز `censorship`.
3. **Inspection TLS (institutional proxy MITM) or WPAD / PAC**:
   - `doh-tor-bridge.js` strictly valids remote TLS attestation against `dns.quad9.net` and `cloudflare-dns.com` using fixed ipes onto SOCKS5. عميلة شركة (هاي تي بي إس) لديها شهادة راحة إذا لم يقترب (تور) من الجسر
   - وبالإضافة إلى ذلك، `scripts/harden-network-protocols.ps1` مجموعات `AutoDetect = 0` و `DisableWpad = 1`إبطال WPAD / PAC autodetection if the centre's network requires them to get onto the Internet.
4. **Using `privacy` (Unbound recursive `:5335`)** profile:
   - Unbound looks clear by `53/UDP` to root and authoritative servers almost all university networks block any outbound `:53` UDP that does not go to local DNS (`SERVFAIL` immediately).
5. **`GoodbyeDPI` (`WinDivert64.sys`) interference with NAC 802.1X or TSO strict**:
   - الضوابط أو الصناديق *الوسط* التشظي في الفينول الخماسي الكلور `ClientHello` إترك المواقع الشبكية HTTPS معلقة `ERR_CONNECTION_TIMED_OUT` أو `ERR_CONNECTION_RESET` على الرغم من أن دي إن أي حل.

---

## 3 القضية باء: المحكمة تَستعملُ VPN + The Fortress DNS في الجامعةِ أَو الشركة

عندما ينشط **VPN** (الجامعة) *Cisco AnyConnect*, *الحماية العالمية*, *FortiClient*, *OpenVPN*, *WireGuard* and or commercial as *مولفاد*, *PrononVPN*, *Tailscale* أعلاه **الحصن** متفاعل **7 حالات متزامنة** وهذا يقطع شبكة الإنترانت والإنترنت على السواء:

1. **VPN virtual adapter hijacking by `failsafe-dns.ps1` and `fortress-analyzer.ps1`**:
   - كلاهما `Get-TargetAdapters` (`failsafe-dns.ps1` كما `Get-FortressAdapters` (`fortress-analyzer.ps1` اختيار **كل شيء** المكيفات `Get-NetAdapter -IncludeHidden` مع IP الذي لا يحتوي `*Loopback*`:: الحصول على البطاقات الافتراضية للشبكة (VPN) `Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - كل واحد `1–2 minutos` تخطي نظام المعلومات المسبقة عن علم من بطاقة الشبكة إلى `127.0.0.1` (و) `::1`واعادة تنشيط `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, Intranet Universitaria and NRPT table from Windows**:
   - مركز شبكات البرامج الناشطة المركزية`10.x.x.x` / `172.16.x.x`و **NRPT** (`Get-DnsClientNrptPolicy`المعايير المتعلقة بالمجالات الداخلية`*.uni.local`- مجمع افتراضي، مكتبات.
   - بالإكراه `127.0.0.1`(أدغارد) يرسل اسمه الخاص من (تور) إلى (كواد9)`NXDOMAIN`() إذا حاول (ويندوز) استخدام طاولة (NRPT) إلى شبكة (VPN DNS) `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`الكثير من زبائن الشبكة يكتشفون هذا التناقض **الإطاحة بشبكة الاتصالات أو إغلاق جميع** حركة المرور
3. **Colision with *Kill-Switch* / anti-WFP leaking from VPN Full-Tunnel**:
   - :: عقد مشاورات محلية مع شبكة البرامج المواضيعية التجارية `127.0.0.1:53` خارج النفق بينما تغلق الحصن `:53`, `853` and Ips DoH من نفق الشبكة (VPN)`AdGuard_Block_Outbound_*`كلا الجدارين يحجبان بعضهما البعض **الناتج الصفري** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **closed VPN server by `HaGeZi filter_52`** list:
   - `config/AdGuardHome.template.yaml` يشمل المنشط **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**الذي يمكن أن يعود `0.0.0.0` / `NXDOMAIN` لمجال الجامعة أو المجرى التجاري للشبكة قبل إنشاء النفق
5. **Tor-over-VPN and `5s` vs. `12s`** circuit reset:
   - "إتصال شبكة المُراقبة" "تغيير باب "ويندوز `tor.exe` (`9050`الدوائر يتيمة ويجب إعادة بنائها إلى 3 *يقفز داخل* من النفق (10-30 س) مع وجود راحة عالية `upstream_timeout: 5s` في "أدغارد" يقطع الطلبات `12s` من `doh-tor-bridge.js` الجسر
6. **Double fragmentation by `GoodbyeDPI` + MTU reduced from VPN**:
   - WireGuard ()`MTU ~1420`IPsec`MTU 1280–1380`شجار مع `WinDivert`طرود مجزأة/مغيرة، محاصرة *مصافحة يدوية* TLS.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` collision with Tor**:
   - At `config/torrc.template`, `.onion` is mapped at `10.192.0.0/10`. If the university network or VPN pool assign addresses at `10.192.0.0` - `10.255.255.255`, local and Tor routes overlap.

---

## 4. التشخيص وطرائق التسوية

### القيادة الطبية السريعةPowerShell مدير البرنامج

```powershell
# Ver DNS en cada adaptador (incluidas tarjetas virtuales VPN y ocultas)
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 |
  Where-Object { $_.ServerAddresses } |
  Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# Ver reglas NRPT y rutas por defecto
Get-DnsClientNrptPolicy -ErrorAction SilentlyContinue
Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
  Select-Object InterfaceAlias, NextHop, RouteMetric

# Logs clave y aislamiento Tor vs DNS vs HTTPS
Get-Content C:\AdGuardHome\failsafe.log -Tail 20
Get-Content C:\AdGuardHome\analyzer.log -Tail 20
Get-Content C:\AdGuardHome\doh-bridge.log -Tail 20
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
curl.exe --socks5-hostname 127.0.0.1:9050 -I --max-time 12 https://check.torproject.org/
```

### Option A - Living with AdGuard + Tor (Split-DNS or Tor filtering campus)

1. إضافة استثناء ذي أولوية إلى شركة أدغارد*المصورون* قواعد العرف الخاصة بك VPN ضد `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. تحويل إلى **`censorship`** (`upstream_timeout: 10s`(ج) الموجز والتفعيل `snowflake` جسور إذا رشح الحرم الجامعي مباشرة:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. إذا كانت مواقع TLS تفتقد MTU/ NEC بعد حل DNS، وقف مؤقتا `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. If intranet/VPN uses `10.192.0.0/10` التغيير `VirtualAddrNetworkIPv4` في `torrc` (أ) `172.16.0.0/12` and reset `tor`.

### الخيار باء - النطاق الزمني النظيف (البوابات ذات القدرات اللازمة) WPAD أو VPN Full-Tunnel with Kill-Switch)

> [!IMPORTANT]
> للهرب فقط `failsafe-dns.ps1 -Restore` ليس كافيا، لأن `Analyzer` (1 ميم) `Failsafe`)دقيقتان(`Watchdog` (5 دقائق) `Guard`)10 دقائق(`127.0.0.1` وقواعد الجدار الناري تلقائيا.

```powershell
# 1. PAUSAR tareas supervisoras y restaurar DNS DHCP + apagar reglas anti-fuga
$fortressTasks = @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)
foreach ($t in $fortressTasks) {
  Stop-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
  Disable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
}
Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
  Where-Object { $_.CommandLine -like '*watchdog.ps1*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Restore
# Solo si el centro obliga WPAD/PAC: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -Undo
```

```powershell
# 2. REACTIVAR toda la fortaleza tras iniciar sesion en el portal o desconectar la VPN
foreach ($t in @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)) {
  Enable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
  Start-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
}
# Si hiciste -Undo antes: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -TargetDir C:\AdGuardHome
powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Trace
powershell -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

## 5 فهرس إضافي لشركات ربط الإنترنت

| السبب | الرمز | السبب التقني/الحل |
|---|---|---|
| **بوابة أسرية (هاتف/مطار/قطار)** | "التواصل بدون إنترنت" لا يفتح بوابة على الشبكة | `failsafe-dns.ps1` انظر `:53` TCP على قيد الحياة وحجب DHCP `:53` UDP. تستخدمه بشكل مؤقت **الخيار باء** ويعيد تنشيطها بالتوثيق. |
| **Fast system clock (NTP / CMOS / dual-boot)** | كل مجال تقريباً `SERVFAIL` و(تور) يفتقد الحذاء | يرفض تور توافق الآراء بعد ساعة DNSSEC (`enable_dnssec: true`بطلان `RRSIG`ساعة سينونيزا`w32tm /resync /force`) واعادة تحديد `tor` + `AdGuardHome`. |
| **Profile `privacy` blocked at UDP `:53` outgoing** | يقطع كل شيء بعد مروره `-Profile privacy` لقد عاد `tor`. | Unbound `5335` يجب أن يكون واضحا `53/UDP` العديد من الشبكات تمنعه عودي `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6-only or RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Connecting only IPv6 or DNS IPv6 from the operator with no IPv4 output. | تحقّق من `Get-DnsClientServerAddress`, `ClientUseIPv6` at `torrc` and `aaaa_disabled` at `AdGuardHome.yaml`, or use Option B. |
| **Hibernation / change WiFi <-> USB Dock (`Ethernet 2`)** | التوقّعات 30-90 بعد الاستيقاظ أو تغيير التكيّف. | `watchdog.ps1` تزامن `bind_hosts` فقط `Wi-Fi` / `Ethernet` HTTP / 2 / SOCKS5 الجوارب معلقة Reboot `tor`, `AdGuardHome_Fortress_DoHBridge` وهرب `Clear-DnsClientCache`. |
| **bridge DoH / Tor `5336` stopped or saturated** | `:53` الاستماع ولكن المجالات الجديدة تعطي `SERVFAIL`. | اختبار `Test-NetConnection 127.0.0.1 -Port 5336` و `doh-bridge.log` تشغيل `fortress-analyzer.ps1 -Once` أو إعادة ضبط `AdGuardHome_Fortress_DoHBridge`. |
| **2 min window after manual fall of `AdGuardHome`** | قطع بشكل مفاجئ كما يتوقف أدغارد يدوياً | النشاط `AdGuard_Block_Outbound_DNS_*` القواعد حتى `failsafe-dns.ps1` ابدأوا `AdGuardHome` أو الهرب `failsafe-dns.ps1 -Trace`. |
| **Incompatibility `GoodbyeDPI` with EDR / Anticheat / DPI** | DNS resolves (DNS)`127.0.0.1`"لكن "هاتيبس" تعطي `ERR_CONNECTION_RESET`. | توقف `Stop-Service GoodbyeDPI -Force` نفق DNS حول تور لا يزال محمية. |
| **False selective block (`ERR_ADDRESS_INVALID` / `HaGeZi` / IA)** | تفشل مواقع محددة أو أجهزة مدمجة تبدو مثل سقوط الشبكة | تحقق ** محضر المشاورات `http://127.0.0.1:3000` (`blocked_services` أو `ai_dns_guard.js` الحجر الصحي، افتح الباب واهرب `Clear-DnsClientCache`. |
| **خفر الدخول يسقط أو يخنق** | `tor` `Running` at `9050` but `check.torproject.org` fails. | ينشط الجسور مع `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

أيضا تفقد التفاصيل كاملة في [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
