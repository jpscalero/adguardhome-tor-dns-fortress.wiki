# 🛠️ Final Port Conflict Resolution 53 auf Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** Dokumentation in Übereinstimmung mit v2.2.10 Die echten UDP Failsafe- und Integritätsprüfungen stärken die Wiederherstellung von Port 53 ohne Berührung `ServiceDll`. · [Sprachen](Idiomas-de) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Dieser Artikel dokumentiert das technische Verfahren auf niedriger Ebene, um die Kollision zwischen dem `SharedAccess`-Dienst (ICS / Hyper-V) und lokalen DNS-Servern als **AdGuard Home** zu lösen.

---

## 🔍 Problembeschreibung

Unter Windows 11 wird der `SharedAccess` (Internet Sharing) Systemdienst konsequent durch den **Host Network Service (`hns`)** oder durch den **Default Switch von Hyper-V** (`vEthernet (Default Switch)`) initiiert.

Die `C:\Windows\System32\ipnathlp.dll` Bibliothek startet einen Proxy DNS Server bei `0.0.0.0:53 UDP` mit der `SO_EXCLUSIVEADDRUSE` Direktive.

### Auswirkungen
1. AdGuard Home kann den `53 UDP`-Port bei IPv4 (`127.0.0.1` oder `0.0.0.0`) nicht mit dem `WSAEACCES (10013)`-Fehler öffnen.
2. AdGuard Home hört nur auf IPv6 (`[::]:53`).
3. DNS-Anfragen von Browsern (Brave, Chrome) fallen in den `SharedAccess`-Proxy, der keine asynchronen Abfragen oder `HTTPS`-Protokolle (Typ 65) unterstützt, was zu einem Sperrstatus führt:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 Permanent Reparation

Führen Sie die folgenden Befehle mit einer **PowerShell-Konsole als**-Manager aus:

### 1. Internes Proxy-DNS im Register zurückziehen
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralisierung des unbeschädigten Dienstes
*(Anmerkung: `ServiceDll` bleibt unverändert. Wenn eine frühere Version in `ipnathlp.dll.disabled` verschoben wurde, stellen Sie mit `%SystemRoot%\System32\ipnathlp.dll`* wieder her:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Abschluss von Konfliktprozessen
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Link Explizit in `AdGuardHome.yaml`
Edit `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Reboot-Service:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ Ergebnisüberwachung

Lauf bei PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Erwartete Leistung:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
Der Port `53` bleibt 100% frei und wird ausschließlich von AdGuard Home kontrolliert.

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
