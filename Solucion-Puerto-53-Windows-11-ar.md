# 🛠️ القرار 53 بشأن النوافذ 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Updated v2.2.10 (2026-12-18):** الوثائق المتوافقة مع المادة 2.2.10: تعزز عمليات التحقق من سلامة وسلامة المرفأ `ServiceDll`. · [اللغات](Idiomas-ar) · [التغيير](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


وتوثق هذه المادة الإجراء التقني المنخفض المستوى لحل التصادم بين `SharedAccess` الخدمة (ICS / Hyper-V) والخدمة المحلية للدائرة **AdGuard Home**.

---

## 🔍 Problem description

على النافذة 11 `SharedAccess` (المشاركة في شبكة الإنترنت) **دائرة الشبكات المضيفة`hns`)** أو من قبل **ممسحة من هايبر في** (`vEthernet (Default Switch)`).

The `C:\Windows\System32\ipnathlp.dll` المكتبة تبدأ خادم "دي إن" محترف `0.0.0.0:53 UDP` مع `SO_EXCLUSIVEADDRUSE` التوجيه

### الأثر
1. AdGuard Home cannot open the `53 UDP` port at IPv4 (`127.0.0.1` or `0.0.0.0`) with the `WSAEACCES (10013)` mistake.
2. AdGuard Home فقط يحصل على الاستماع في IPv6 (`[::]:53`).
3. DNS requests from browsers (Brave, Chrome) fall into `SharedAccess` الوكيل، الذي لا يدعم الاستفسارات أو الاستفسارات غير الدقيقة `HTTPS` (Type 65) logs, leading to a blocking status:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 الإجراء الدائم لجبر الضرر

أديروا الأوامر التالية **PowerShell Conole as** المدير:

### 1 Retiring Internal Proxy DNS in the Register
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. تحييد الخدمة غير المأهولة
*(ملاحظة: ولا تزال `ServiceDll` دون تغيير. If an earlier version moved to `ipnathlp.dll.disabled`, restore with `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3 إكمال عمليات النزاع
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4 (لينك) `AdGuardHome.yaml`
Edit `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

خدمات إعادة التشغيل:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ رصد النتائج

اركض PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

الناتج المتوقع:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
الميناء `53` لا يزال 100 في المائة أحرارا ويخضعون لرقابة حصرية AdGuard Home.

---
*Updated documentation at v2.2.10 check [Languages](Idiomas-ar) for the 12 gates and translated repository documents.*
