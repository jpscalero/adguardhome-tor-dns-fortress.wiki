# 🛠️ Τελική απόφαση σύγκρουσης λιμένων 53 στα Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Ενημέρωση v2.2.10 (2026-12-18):** τεκμηρίωση ευθυγραμμισμένη με v2.2.10 Η πραγματική UDP Failsafe και οι έλεγχοι ακεραιότητας ενισχύουν τη θύρα 53 ανάκτηση χωρίς να αγγίζουν `ServiceDll`. · [Γλώσσες](Idiomas-el) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Αυτό το άρθρο τεκμηριώνει την τεχνική διαδικασία χαμηλού επιπέδου για την επίλυση της σύγκρουσης μεταξύ της υπηρεσίας `SharedAccess` (ICS / Hyper-V) και των τοπικών διακομιστών DNS ως **AdGuard Home**.

---

## Περιγραφή προβλήματος 🔍

Στα Windows 11, η υπηρεσία `SharedAccess` (Internet Sharing) ενεργοποιείται με συνέπεια από την **Host Network Service (`hns`)** ή από το **Default Switch από το Hyper-V** (`vEthernet (Default Switch)`).

Η βιβλιοθήκη `C:\Windows\System32\ipnathlp.dll` ξεκινά έναν διακομιστή DNS μεσολάβησης στο `0.0.0.0:53 UDP` με την οδηγία `SO_EXCLUSIVEADDRUSE`.

### Επιπτώσεις
1. Το AdGuard Home δεν μπορεί να ανοίξει τη θύρα `53 UDP` στο IPv4 (`127.0.0.1` ή `0.0.0.0`) με το σφάλμα `WSAEACCES (10013)`.
2. Το AdGuard Home ακούει μόνο στο IPv6 (`[::]:53`).
3. Τα αιτήματα DNS από περιηγητές (Brave, Chrome) εμπίπτουν στον διαμεσολαβητή `SharedAccess`, ο οποίος δεν υποστηρίζει ασύγχρονα ερωτήματα ή αρχεία καταγραφής `HTTPS` (Type 65), οδηγώντας σε κατάσταση αποκλεισμού:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## Διαδικασία μόνιμης αναπροσαρμογής 💻

Εκτέλεση των ακόλουθων εντολών με μια κονσόλα **PowerShell ως** Manager:

### 1. Αποσύροντας τον εσωτερικό διαμεσολαβητή DNS στο μητρώο
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Εξουδετέρωση της Άθικτης Υπηρεσίας
*(Σημείωση: Το `ServiceDll` παραμένει αμετάβλητο. Εάν μια προηγούμενη έκδοση μετακινηθεί στο `ipnathlp.dll.disabled`, επαναφέρετε με `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Ολοκλήρωση των διαδικασιών σύγκρουσης
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Επεξήγηση δεσμού σε `AdGuardHome.yaml`
Επεξεργασία `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Υπηρεσία επανεκκίνησης:
```powershell
Restart-Service AdGuardHome -Force
```

---

## Παρακολούθηση αποτελεσμάτων ✅

Εκτέλεση στο PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Αναμενόμενη έξοδος:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
Το λιμάνι `53` παραμένει 100% ελεύθερο και ελέγχεται αποκλειστικά από το AdGuard Home.

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
