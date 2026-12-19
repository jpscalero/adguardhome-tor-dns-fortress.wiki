# 🛠️ Final Port Conflict Resolution 53 для Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Updated v2.2.10 (2026-12-18): Документация** приведена в соответствие с v2.2.10 Настоящие проверки UDP Failsafe и целостности усиливают восстановление порта 53, не касаясь `ServiceDll`. Языки [Языки](Idiomas-ru) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


В этой статье документируется низкоуровневая техническая процедура решения столкновения между сервисом `SharedAccess` (ICS / Hyper-V) и локальными DNS-серверами **AdGuard Home**.

---

## Описание проблемы 🔍

В Windows 11 системный сервис `SharedAccess` (Internet Sharing) последовательно инициируется **Host Network Service (`hns`)**или**Default Switch от Hyper-V** (`vEthernet (Default Switch)`).

Библиотека `C:\Windows\System32\ipnathlp.dll` запускает прокси-сервер DNS в `0.0.0.0:53 UDP` с директивой `SO_EXCLUSIVEADDRUSE`.

### Воздействие
1. AdGuard Home не может открыть порт `53 UDP` в IPv4 (`127.0.0.1` или `0.0.0.0`) с ошибкой `WSAEACCES (10013)`.
2. AdGuard Home может слушать только на IPv6 (`[::]:53`).
3. DNS-запросы из браузеров (Brave, Chrome) попадают в прокси-сервер `SharedAccess`, который не поддерживает асинхронные запросы или журналы `HTTPS` (Type 65), что приводит к статусу блокировки:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## Постоянная процедура возмещения 💻

Запустите следующие команды с консолью **PowerShell в качестве менеджера**:

### 1. Отказ от внутреннего прокси DNS в реестре
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Нейтрализация неповрежденной службы
*(Примечание: `ServiceDll` остается неизменным. Если более ранняя версия перешла в `ipnathlp.dll.disabled`, восстановите с помощью `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Завершение конфликтных процессов
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Ссылка открыта на `AdGuardHome.yaml`
Редактировать `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Сервис перезагрузки:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ Результаты мониторинга

Бег в PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Ожидаемый результат:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
Порт `53` остается на 100% свободным и контролируется исключительно AdGuard Home.

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
