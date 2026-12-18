# 🛠️ Ostateczna rezolucja konfliktu portów 53 na Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18): Dokumentacja** zgodna z v2.2.10 Prawdziwe kontrole UDP Bezpieczne i integralności wzmacniają odzysk portu 53 bez dotykania `ServiceDll`. · [Languages](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Artykuł ten dokumentuje procedurę techniczną niskiego poziomu w celu rozwiązania kolizji pomiędzy usługą `SharedAccess` (ICS / Hyper- V) i lokalnymi serwerami DNS jako **AdGuard Home**.

---

## Opis problemu 🔍

W systemie Windows 11 usługa systemowa `SharedAccess` (Internet Sharing) jest konsekwentnie inicjowana przez **Host Network Service (`hns`)** lub przez **Domyślny Przełącznik z Hyper- V** (`vEthernet (Default Switch)`).

W `C:\Windows\System32\ipnathlp.dll` biblioteka uruchamia serwer proxy DNS w `0.0.0.0:53 UDP` z `SO_EXCLUSIVEADDRUSE` dyrektywy.

### Wpływ
1. AdGuard Home nie może otworzyć portu `53 UDP` w IPv4 (`127.0.0.1` lub `0.0.0.0`) przy pomocy błędu `WSAEACCES (10013)`.
2. AdGuard Home może słuchać tylko w IPv6 (`[::]:53`).
3. Żądania DNS z przeglądarek (Brave, Chrome) należą do proxy `SharedAccess`, który nie obsługuje asynchronicznych zapytań lub logów `HTTPS` (Typ 65), co prowadzi do stanu blokującego:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## Stała procedura naprawcza 💻

Uruchom następujące polecenia za pomocą konsoli **PowerShell jako menedżer**:

### 1. Retygowanie wewnętrznych DNS Proxy w rejestrze
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralizacja usługi nieuszkodzonej
*(Uwaga: `ServiceDll` pozostaje niezmieniony. Jeśli wcześniejsza wersja została przeniesiona do `ipnathlp.dll.disabled`, przywróć `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Zakończenie procesów konfliktu
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Link Explicit in `AdGuardHome.yaml`
Edycja `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Usługa restartu:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ Monitorowanie wyników

Uruchom PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Oczekiwane wyjście:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
Port `53` pozostaje w 100% wolny i wyłącznie pod kontrolą AdGuard Home.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
