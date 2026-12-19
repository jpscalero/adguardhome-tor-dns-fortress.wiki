# 🚨 Runbook of Operations and Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Updated v2.2.10 (2026-12-18):** `snort-notify` فشلت (مراجعة) `[WARN]` في الساعة `C:\Snort\log\notify\snort-notify.log`- عدم الأمان المتسامح`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 خيارا) `integrity-check.ps1 -Create/-Verify` والدعم الخارجي قبل اللعب `C:\AdGuardHome` أو `C:\Snort`. · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


وتصف الوثيقة إجراءات التشغيل الموحدة للصيانة اليومية، والتناوب البدائي، والتحديث الثنائي، واستعادة القدرة على العمل بعد الكوارث.

---

## 🔄 1. تأمين AdGuard Home

To update the AdGuard Home نسخة محركات بدون فقدان قوائمكم، والإطارات وقواعد البيانات الإحصائية:

### الإجراء الآليPowerShell مدير البرنامج:
```powershell
# 1. Detener el servicio temporalmente
Stop-Service AdGuardHome -Force

# 2. Realizar copia de seguridad inmediata de la configuración
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.pre-update.yaml" -Force

# 3. Ejecutar comando de auto-actualización del binario
& "C:\AdGuardHome\AdGuardHome.exe" -s restart -c "C:\AdGuardHome\AdGuardHome.yaml"

# 4. Verificar versión y estado
Get-Service AdGuardHome
& "C:\AdGuardHome\AdGuardHome.exe" --version
```

---

## 🧅 2. Tor (New Departure Identifier)

إذا تَجاربَ a مخرجِ تَرْك بطيئة أَو موقع شبكي مُخصّص عِنْدَهُ a مُتكرر CAPHA، أنت يُمْكِنُ أَنْ تَضْغطَ a هوية ودائرة جديدة ثلاثية الأبعاد:

### Rapid Method (Clean Service Reinitiation):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. صيانة قاعدة البيانات والاتفاق عليها

خلال الأشهر، SQLite `stats.db` و `sessions.db` يمكن للملفات أن تتراكم التجزؤ للحفاظ على الرطوبة عند صفر متر

```powershell
# Detener el servicio
Stop-Service AdGuardHome -Force

# Truncar logs antiguos si superan 50 MB
$queryLog = "C:\AdGuardHome\data\querylog.json"
if ((Test-Path $queryLog) -and ((Get-Item $queryLog).Length -gt 50MB)) {
    Remove-Item $queryLog -Force
    Write-Host "🧹 QueryLog antiguo purgado." -ForegroundColor Cyan
}

# Reiniciar servicio
Start-Service AdGuardHome
```

---

## 🛠️ 4. المبادئ التوجيهية لاسترداد الكوارث (الكتب)

### السيناريو ألف: خطأ فادح أو فاسد
**الرمز:** AdGuard Home لا تبدأ الخدمة تعطي وقت إنتظار سيء
**التشخيص:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Recovery:**
إصلاح النموذج الأصلي أو آخر دعم:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### السيناريو باء: تحديث للنوافذ `SharedAccess` في الميناء 53
**الرمز:** في أعقاب عملية التكديس أو إعادة تحديث (ويندوز) `DNS_PROBE_POSSIBLE`.
**التشخيص:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
إذا `svchost.exe` يظهر بدلاً من `AdGuardHome.exe`:
**immediate Recovery (non-destructive) never modifies `ServiceDll`:**
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
sc.exe config SharedAccess start= disabled

# Restaura ServiceDll original si una version antigua lo altero
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'ServiceDll' -Value '%SystemRoot%\System32\ipnathlp.dll' -Type ExpandString -Force

Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($p -and $p.ProcessName -eq "svchost") { Stop-Process -Id $p.Id -Force }
}

Restart-Service AdGuardHome -Force
Clear-DnsClientCache
```

---

### السيناريو جيم: تور SOCKS5 مغلقة أو رقابة أو إثارتها
**العَرَض:** AdGuard Home نشط لكن الاستعلامات لا تُحلّ (`SERVFAIL` مستمر) أو أن Tor لا يتمكن من الخروج.
**Recovery:**
The Watchdog ()`watchdog.ps1`و `fortress-analyzer.ps1` إعادة بدء الخدمات والانتقال إلى الخريف المشكل إذا لزم الأمر، من أجل التدخل اليدوي:
```powershell
# تشخيص خروج Tor وتفعيل جسور obfs4/snowflake بمساعدة عند حجب المزود لـ Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Scenario D: The Browser Samples `ERR_ADDRESS_INVALID` في موقع مشروعي (الصفحة 3) (g Netflix)
**الرمز:** `ERR_ADDRESS_INVALID` يظهر في حين أن مواقع أخرى تحمل عادة `SnortIDS` تم تفعيل الخدمة
**التشخيص والحل:**
**(سنوت) يعمل بشكل سلبي في نظام تحديد الهوية ولا يحجب حركة المرور على الشبكة** هذا الخطأ يحدث عندما AdGuard Home الردود `0.0.0.0` لأن الخدمة مغلقة `filtering.blocked_services.ids` أو عادة `C:\AdGuardHome\AdGuardHome.yaml` القاعدة:
1. تحقق `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`أو `http://127.0.0.1` على شبكة الإنترنت **الأفلام**>**خدمات مغلقة**.
2. بيع الخدمة أو إضافة استثناء **القواعد العرفية** وهرب `Clear-DnsClientCache`.

---

### السيناريو هاء: مقاصة على شبكة الإنترنت في الجامعة أو في بوابة كاسينغ أو باستخدام شبكة البرامج المواضيعية + DNS
إذا خسر الحاسوب المحمول شبكته في الجامعة *eduroam* - بوابة أسرية، جدران نارية تحجب تور، أو في الوقت الذي تنشط فيه شبكة البرامج المواضيعية (VPN) *Cisco AnyConnect*, *الحماية العالمية*, *WireGuard*, *ProtonVPN*, *مولفاد*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` القوة `127.0.0.1` في واجهة شبكة البرامج المواضيعية ومبنى قواعد برنامج الأغذية العالمي `:53` / NRPT أو `HaGeZi filter_52` حجب خادم الشبكة، تحقق من كتاب اللعب الكامل للتعايش وتوقف الوقت الواضح **[Rees-Universitary-VPN-and-Course-from-Red](Redes-Universitarias-VPN-y-Cortes-de-Red-ar)**.

---

## 🔎 4. Snort's Runbook 2.9.x ids (`C:\Snort`)

### 1 Clic and Service Status
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### ضمان إدارة أوراق الدفع`ntfy` + DPAPI بئر
```powershell
# Ver URL/topic privado actual (requiere Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente (128 bits) y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar alerta manual de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

### `alert.ids` التناوب اليدوي والتحويل الأكثر أمانا
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. عدم التحقق من الثقة

للتحقق من خارج المجموعات الداخلية من أن كل شيء يحجب ويخفي الهوية ويكتشف في `alert.ids` ويستعيد نفسه بعد الأعطال الحقيقية، راجع الاختبارات التجريبية والتدميرية الثمانية في **[التحقق من انعدام الثقة والتدقيق](Verificacion-Cero-Confianza-y-Auditorias-ar)**.

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
