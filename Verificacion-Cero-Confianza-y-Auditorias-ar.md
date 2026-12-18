# 🔍 التحقق من عدم الثقة: للتأكد من أن لا شيء خاطئ

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Updated v2.2.10 (2026-12-18):** `npm test` (35 Unitary Test without Network), BOM / AST of the 47 `.ps1`- PSSA with 0 blocking notice, link validator (0 broken), i18N (21 / 21 families in 12 languages), consistent version 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` حسناً `verify_snort.ps1` 28 حسنا / لا أخطاء. [اللغات](Idiomas-ar) [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **كيف نثبت باختبارات خارجية وسلبية ومدمرة أن كل طبقة من طبقة القلعة تحمي الرزم الفعلية ولا ترد "OK" الكاذبة**

---

## 0 البدلات الآلية + محاكاة السقوط الفعلي

أولاً أديروا ملاجئكم `-TestRecovery` توقف `SnortIDS` وتحقق من ذلك `watchdog.ps1` يعيده:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

ثم تحقق من كل واحد **رداء من الخارج** التالي: **8 فعلية** اختبارات:

---

## 1 اختبار الجدار الناري السلبي: إكراه على تسرب الحمض النووي (يجب أن يفوت)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* انها تؤكد ان `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` و `AdGuard_Block_Outbound_DOH_IPs_TCP` قطع أي تسرب خارج أدغارد.

---

## 2. الملكية الحصرية للميناء 53 و صفر اتصالات (أدغارد) الخارجية المباشرة

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* فقط `AdGuardHome` يجب أن تستمع `:53` (`127.0.0.1` / `::1`و **لا** ينبغي أن يحافظ على الصلات القائمة بين الفينول الخماسي الكلور والأيوب الخارجية في `53`, `443` و `853` الموانئ

---

## 3 Tor, actual `.onion` and absence of IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` يجب أن يؤكد `"IsTor":true` مَع a IP ما عدا ذلك مِنْ IAPA. The `.onion` ينبغي تحديد نطاق العمل `10.192.x.x`; وفي **`https://dnsleaktest.com`** (*تمديد* أو **`https://ipleak.net`** مشغلك المحلي يجب ألا يظهر أبداً

---

## 4. No RAM cache, actual DNSSEC validation and active blockade

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* تحقق `http://127.0.0.1:3000` (*محضر المشاورات*أن المجال العشوائي تم حله `127.0.0.1:5336`.

---

## 5 تأكد من أن المصفح لا يقفز مع نفسه DoH

* افتح **`chrome://policy`**, **`edge://policy`** أو **`brave://policy`** -> `DnsOverHttpsMode = off`.
* في فايفوكس`about:config`): `network.trr.mode` في الساعة `0` أو `5`.

---

## 6 عمليات النويدات الحية، والسائقين المتوازيين (الذكور)`Npcap` + `WinDivert`and active login

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. (القبض على (سنورت `alert.ids` النمو DPAPI تنبيه عن طريق تور

```powershell
$log = 'C:\Snort\log\alert.ids'
$antes = (Get-Item $log).Length
$gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' | Sort-Object RouteMetric | Select-Object -First 1).NextHop
ping.exe -n 2 $gw | Out-Null
Start-Sleep -Seconds 2
Write-Host "alert.ids: $antes -> $((Get-Item $log).Length) bytes"
Get-Content $log -Tail 5
Get-Content C:\Snort\etc\notify.env
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

* تؤكد حدوث زيادة في المحركات `alert.ids`, `DPAPI:` التشفير `notify.env` ووصول الإخطار المتنقل من جانب شركة تور SOCKS5.

---

## 8 اختبار تدميري لاسترداد النفس والنزاهة

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* في أقل من **30-40 ثانية**, `watchdog.log` ينبغي أن يعكس إعادة ترتيب أوتوماتيكي (إعادة)`SNORT_RESTART`دون تدخل بشري`Ctrl+C` المغادرة `-Wait`)انظر أيضا([docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
