# 🛠️ Final Port Conflict Resolution 53 på Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **uppdaterad v2.2.10 (2026-12-18):** dokumentation i linje med v2.2.10 Den verkliga UDP Failsafe och integritetskontroller stärker hamn 53 återhämtning utan att röra `ServiceDll`. [språk](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Den artikeln dokumenterar det låga tekniska förfarandet för att lösa kollisionen mellan `SharedAccess`-tjänsten (ICS / Hyper-V) och lokala DNS-servrar som **AdGuard Home**.

---

## 🔍 Problem beskrivning

På Windows 11 initieras `SharedAccess` (Internet Sharing) systemtjänsten konsekvent av **Host Network Service (`hns`)** eller av **Default Switch från Hyper-V** (`vEthernet (Default Switch)`).

`C:\Windows\System32\ipnathlp.dll`-biblioteket startar en proxy DNS-server på `0.0.0.0:53 UDP` med `SO_EXCLUSIVEADDRUSE`-direktivet.

### Impact
1. AdGuard Home kan inte öppna `53 UDP`-porten vid IPv4 (`127.0.0.1` eller `0.0.0.0`) med `WSAEACCES (10013)`-fel.
2. AdGuard Home får bara lyssna på IPv6 (`[::]:53`).
3. DNS-förfrågningar från webbläsare (Brave, Chrome) faller i `SharedAccess` proxy, som inte stöder asynkrona frågor eller `HTTPS` (Type 65) loggar, vilket leder till en blockeringsstatus:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 Permanent Reparation Procedure

Kör följande kommandon med en **PowerShell-konsol som** Manager:

### 1. Avgå inre proxy DNS i registret
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralisering av den oskadade tjänsten
*(Obs: `ServiceDll` är oförändrad. Om en tidigare version flyttade till `ipnathlp.dll.disabled`, återställ `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Slutförande av konfliktprocesser
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Link Explicit i `AdGuardHome.yaml`
Redigera `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Reboot service:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ Resultat övervakning

Kör på PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Förväntad produktion:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
Port `53` förblir 100% gratis och exklusivt kontrollerad av AdGuard Home.

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
