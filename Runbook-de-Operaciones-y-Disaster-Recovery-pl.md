# 🚨 Runbook of Operations and Disaster Recovery (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** `snort-notify` nie powiodło się (sprawdź `[WARN]` w `C:\Snort\log\notify\snort-notify.log`), tolerancyjne support (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 opcji), `integrity-check.ps1 -Create/-Verify` i zewnętrzne kopie zapasowe przed graniem `C:\AdGuardHome` lub `C:\Snort`. · [Languages](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Dokument opisuje standardowe procedury operacyjne (SOP) w zakresie codziennej konserwacji, rotacji kryptograficznej, aktualizacji binarnej i odzyskiwania awarii fort.

---

## 🔄 1. Bezpieczne AdGuard Home Podstawowe aktualizacje

Aby zaktualizować AdGuard Home wersja silnika bez utraty list, ustawień i baz danych statystycznych:

### Procedura automatyczna (PowerShell jako administrator):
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

## 🧅 2. Tor (nowy identyfikator odlotu)

Jeśli węzeł wyjściowy Tor odczuwa spowolnienie lub dedykowana strona internetowa posiada powtarzalny CAPTCHA, możesz wymusić nową tożsamość i obwód 3- leapt:

### Szybka metoda (ponowne uruchomienie usługi czystej):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Konserwacja i kompaktowa baza danych

Na przestrzeni miesięcy pliki SQLite `stats.db` i `sessions.db` mogą gromadzić fragmentację. Aby utrzymać opóźnienie 0 ms:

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

## 🛠️ 4. Wytyczne dotyczące odzyskiwania szkód (podręczniki)

### Scenariusz A: Intax lub uszkodzony błąd YAML
**Objawy:** AdGuard Home nie zaczyna i serwis daje zły czas oczekiwania.
**Diagnoza:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**Odzysk:**
Reformuje oryginalny szablon lub ostatni kopię zapasową:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Scenariusz B: Aktualizacja systemu Windows Reanudó `SharedAccess` w porcie 53
**Objawy:** Po nagromadzeniu patch lub Windows Update reset, przeglądarka rzuca `DNS_PROBE_POSSIBLE`.
**Diagnoza:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Jeśli pojawi się `svchost.exe` zamiast `AdGuardHome.exe`:
**Natychmiastowy odzysk (nieniszczący) nigdy nie zmienia `ServiceDll`):**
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

### Scenariusz C: Tor SOCKS5 Zamknięte, Cenzura lub Wyczerpanie Socket
**Objawy:** AdGuard Home jest aktywny, ale konsultacje nie rozwiązują (`SERVFAIL` ciągła) lub Tor nie ma końca.
**Odzysk:**
Watchdog (`watchdog.ps1`) i `fortress-analyzer.ps1` ponownie uruchomić usługi i przejść do skonfigurowanego awaryjnego w razie potrzeby. Do ręcznej interwencji:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Scenariusz D: Przeglądarka próbek `ERR_ADDRESS_INVALID` na stronie Legitimer (p. 3) e. g Netflix)
**Objawy:** `ERR_ADDRESS_INVALID` pojawia się podczas innych miejsc zwykle ładować i `SnortIDS` usługa jest aktywowana.
**Diagnoza i roztwór:**
**Snort działa w trybie pasywnego IDS i nigdy nie blokuje ruchu sieciowego.** Ten błąd zdarza się, gdy AdGuard Home odpowiada `0.0.0.0` ponieważ usługa jest zablokowana w `filtering.blocked_services.ids` lub niestandardowa reguła `C:\AdGuardHome\AdGuardHome.yaml`:
1. Sprawdź `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) lub panel `http://127.0.0.1` > **Filters** > **Zamknięte usługi**.
2. Fold the service or add exception to **custom rules** and run `Clear-DnsClientCache`.

---

### Scenariusz E: Internetowe cięcia na Uniwersytecie, Powodując Portal lub za pomocą VPN + DNS
Jeśli laptop straci swoją sieć na uniwersytecie (*eduroam*, wewnętrzny portal, firewall blokowanie Tor) lub podczas aktywacji VPN (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad Przewodniczący*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` siła `127.0.0.1` w przypadku interfejsu VPN i bloku zasad WFP `:53` NRPT lub `HaGeZi filter_52` zablokowanie serwera VPN, sprawdzenie kompletnego podręcznika współistnienia i wyraźnej przerwy w czasie na **[Rees- Universitar- VPN- i -Course- from -Red](Redes-Universitarias-VPN-y-Cortes-de-Red-pl)**.

---

## 🔎 4. Snort 's Runbook 2.9.x id (`C:\Snort`)

### Sprawdź 1 Stan kliki i usługi
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Bezpieczne zarządzanie powiadomieniami Push (`ntfy` + DPAPI poprzez Tor)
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

### `alert.ids` Ręczne obracanie i bezpieczne odwrócenie zasysania
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. zerowa kontrola zaufania (sprawdź czy nic nie jest fałszywe)

Aby potwierdzić z zewnątrz wewnętrznych apartamentów, że każdy blok, anonimiza, wykrywa w `alert.ids` i autorektates z rzeczywistych wad, sprawdź z 8 empirycznych i destrukcyjnych testów w **[Verificaciones -Jero- Consuanza - i -](Verificacion-Cero-Confianza-y-Auditorias-pl)** Audits.

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
