# 🛠️ Final Port Conflict Resolution 53 on Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Updated v2.2.10 (2026-12-18):** documentation aligned with v2.2.10 The real UDP Failsafe and integrity checks strengthen port 53 recovery without touching `ServiceDll`. · [Languages](Idiomas-en) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


That article document the low-level technical procedure to solve the collision between the `SharedAccess` service (ICS / Hyper-V) and local DNS servers as **AdGuard Home**.

---

## 🔍 Problem description

On Windows 11, the `SharedAccess` (Internet Sharing) system service is consistently initiated by the **Host Network Service (`hns`)** or by the **Default Switch from Hyper-V** (`vEthernet (Default Switch)`).

The `C:\Windows\System32\ipnathlp.dll` library starts a proxy DNS server at `0.0.0.0:53 UDP` with the `SO_EXCLUSIVEADDRUSE` directive.

### Impact
1. AdGuard Home cannot open the `53 UDP` port at IPv4 (`127.0.0.1` or `0.0.0.0`) with the `WSAEACCES (10013)` error.
2. AdGuard Home only gets to listen at IPv6 (`[::]:53`).
3. DNS requests from browsers (Brave, Chrome) fall into `SharedAccess` proxy, which does not support asynchronous queries or `HTTPS` (Type 65) logs, leading to a blocking status:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 Permanent Reparation Procedure

Run the following commands with a **PowerShell console as** Manager:

### 1. Retiring Internal Proxy DNS in the Register
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralization of the Undamaged Service
*(Note: `ServiceDll` remains unchanged. If an earlier version moved to `ipnathlp.dll.disabled`, restore with `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Completion of conflict processes
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Link Explicit in `AdGuardHome.yaml`
Edit `C:\AdGuardHome\AdGuardHome.yaml`:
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

## ✅ Results monitoring

Run at PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Expected output:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
The port `53` remains 100% free and exclusively controlled by AdGuard Home.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
