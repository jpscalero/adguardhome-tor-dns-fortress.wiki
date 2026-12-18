# Проверка 🔍 Zero: Чтобы проверить, что нет ничего ложного

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Обновленный v2.2.10 (2026-12-18):** `npm test` (35 Унитарный тест без сети), БОМ / АСТ 47 `.ps1`, PSSA с 0 блокирующими уведомлениями, валидатором ссылок (0 сломан), i18N (21/21 семейств на 12 языках), согласованная версия 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` Хорошо. `verify_snort.ps1` 28 ОК/0 ошибок. [Языки](Idiomas-ru) [Изменить](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Как доказать с помощью внешних, отрицательных и деструктивных тестов, что каждый слой Крепости защищает реальные пакеты и не возвращает ложные «ОК».**

---

## 0. Автоматизированные люксы + фактическое моделирование падения

Сначала управляйте курортными люксами, проходя `-TestRecovery`, чтобы остановить `SnortIDS` по назначению и проверить, что `watchdog.ps1` реанимирует его:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Проверьте каждый **плащ снаружи** После этих **8 Реальный** испытания:

---

## 1. Отрицательный тест брандмауэра: Утечка DNS (должна пропустить)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Это подтверждает, что `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` и `AdGuard_Block_Outbound_DOH_IPs_TCP` пресекают любые утечки за пределами AdGuard.

---

## 2. Эксклюзивное портовое свойство 53 и нулевые внешние соединения AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Только `AdGuardHome` должен слушать `:53` (`127.0.0.1` / `::1`) и **, а** не должен поддерживать установленные соединения TCP с внешними IP-адресами в портах `53`, `443` и `853`.

---

## 3. Tor, фактический `.onion` и отсутствие IPS DNS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` должен подтвердить `"IsTor":true` IP-адресом, отличным от вашего IAPA. Домен `.onion` должен быть отображен на `10.192.x.x`. и в **`https://dnsleaktest.com`** (*Extended* Test) или **`https://ipleak.net`** ваш домашний оператор никогда не должен появляться.

---

## 4. Отсутствие кэша оперативной памяти, фактическая проверка DNSSEC и активная блокада

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Проверьте `http://127.0.0.1:3000` (*Consultation Record*), что случайный домен был решен в прямом эфире `127.0.0.1:5336`.

---

## 5. Убедитесь, что браузер не прыгает с собственным DoH

* Откройте **`chrome://policy`**, **`edge://policy`** или **`brave://policy`** -> `DnsOverHttpsMode = off`.
* В Firefox ()`about:config`): `network.trr.mode` в `0` или `5`.

---

## 6. Процессы Living Node, параллельные драйверы (`Npcap` + `WinDivert`) и активный логин

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Реакционный захват Snort IRS, рост `alert.ids` и оповещение DPAPI через Tor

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

* Подтверждает увеличение байтов в `alert.ids`, шифрование `DPAPI:` в `notify.env` и прибытие мобильных уведомлений Tor SOCKS5.

---

## 8. Деструктивный тест на самооздоровление и целостность

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* менее чем **30-40 секунд**, `watchdog.log` должна отражать автоматический сброс (`SNORT_RESTART`) без вмешательства человека (`Ctrl+C` уходить `-Wait`См. также [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
