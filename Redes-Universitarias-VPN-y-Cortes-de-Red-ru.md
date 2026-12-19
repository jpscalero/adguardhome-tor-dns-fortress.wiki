# Университетские сети 🏫, VPN и интернет-кортесы

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Updated v2.2.10 (2026-12-18):** Failsafe DNS больше не входит в аварийную ситуацию с медленной цепью Tor Фактический зонд UDP с 6,5 секундами тайм-аута, несколькими раундами (`ProbeAttempts` / `ProbeDelaySeconds`) и дополнительным раундом, если служба работает с открытыми носками 9050. Реставрация с помощью `scripts\failsafe-dns.ps1 -Restore`. • [Языки](Idiomas-ru) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Технический анализ того, почему Интернет может быть сокращен в университете, рабочем центре или общественной сети - как с использованием только DNS Крепости, так и в сочетании с VPN - со всеми другими потенциальными сценариями падения и как их решить.** 

---

## 1. Карта неудачных институций и VPN

```mermaid
flowchart TD
    Red["🏫 Университетская сеть / VPN"] --> Gate{"Captive portal или блокировка Tor/53?"}
    Gate -->|"Captive portal / нет доступа в интернет"| Fail1["⚠️ Failsafe видит активный 127.0.0.1:53 TCP<br/>Не переходит в EMERGENCY; межсетевой экран блокирует :53 DHCP"]
    Gate -->|"Межсетевой экран NGFW блокирует Tor или UDP :53"| Fail2["⚠️ Tor 9050 или Unbound 5335 заблокирован<br/>Мост 5336 возвращает SERVFAIL"]
    Gate -->|"Split-DNS VPN или активен kill-switch"| Fail3["⚠️ failsafe/analyzer принудительно ставят 127.0.0.1 на VPN-адаптере<br/>Блокировка :53/NRPT ломает интрасеть или kill-switch"]
    Gate -->|"Фильтр HaGeZi + MTU GoodbyeDPI"| Fail4["⚠️ filter_52 блокирует VPN-хост или WinDivert фрагментирует пакеты при низком MTU"]
```

---

## 2. Дело А: Разрежьте только DNS крепости в университете или центре

Даже без включения VPN подключение к Wi-Fi (*eduroan*, гостевая сеть) или Ethernet из центра может прервать соединение по пяти причинам:

1. Закрытый портал **, прикрепленный к замкнутому циклу (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` проверяет, ответил ли AdGuard, открыв сокет TCP в `127.0.0.1:53` (`Test-AdGuard53`), не посоветовавшись с Интернетом (чтобы избежать чрезвычайной ситуации, если обновление не удается).
   - С тех пор `AdGuardHome.exe` остается локально активным, **не входит `MODO EMERGENCIA`**Сохранить `127.0.0.1` в адаптере Wi-Fi и сохраняет `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) активирована.
   - Маршрутизатор кампуса требует использования своего внутреннего DNS DHCP (`10.x.x.x` / `172.16.x.x`) для решения скрытого портала аутентификации и блокировки предыдущего внешнего трафика. Итог: Tor (`9050`) не завершает *bootstrap* -> `doh-tor-bridge.js` (`5336`) возвращает `SERVFAIL` -> Windows также не решает портал UDP `:53` Потому что брандмауэр блокирует его.
2. **Университетские брандмауэры, блокирующие Tor напрямую DoH публичный** узлы:
   - Во многих кампусах используются брандмауэры NGFW / IPS, которые блокируют порты Tor (`9001`, `9030`), отпечатки TLS Tor и общедоступные известные IPS DoH.
   - `127.0.0.1:53` слушает на местном уровне, но консультации, не связанные с кексами, истекают (`upstream_timeout: 5s` на `AdGuardHome.yaml` прыгнул перед `12s` на мосту `doh-tor-bridge.js`). решение: Мосты (`snowflake` или `obfs4`) и профиль `censorship`.
3. **Inspection TLS (институциональный прокси MITM) или WPAD / PAC**:
   - `doh-tor-bridge.js` строго подтверждает удаленную аттестацию TLS против `dns.quad9.net` и `cloudflare-dns.com` с использованием фиксированных ipes на SOCKS5. Корпоративный HTTPS-прокси с собственным сертификатом прерывает проверку, если Tor не работает с мостом.
   - Кроме того, `scripts/harden-network-protocols.ps1` устанавливает `AutoDetect = 0` и `DisableWpad = 1`, аннулируя автоопределение WPAD / PAC, если сеть центра требует их доступа в Интернет.
4. **Используя `privacy` (Unbound рекурсивный `:5335`) профиль**:
   - Unbound выглядит ясным `53/UDP` Корневые и авторитетные серверы Почти все университетские сети блокируют любые исходящие `:53` UDP, который не переходит в локальный DNS`SERVFAIL` мгновенно.
5. Интерференция **`GoodbyeDPI` (`WinDivert64.sys`) с NAC 802.1X или TSO strict**:
   - NEC 802.1X элементы управления или коробки *middlebox* Отвергнутая фрагментация TCP `ClientHello` оставляют HTTPS-сайты зависшими с `ERR_CONNECTION_TIMED_OUT` или `ERR_CONNECTION_RESET` Хотя DNS действительно решает.

---

## 3. Случай Б: Суд использует VPN + DNS крепости в университете или компании

Если активировать а **VPN** (университет как *Cisco AnyConnect*, *Глобальная защита*, *FortiClient*, *OpenVPN*, *WireGuard* или коммерческим как *Маллвад*, *ПронВПН*, *Хвостовой масштаб*) выше **Крепость**взаимодействующий**7 одновременных случаев** Это сокращает как интранет, так и интернет:

1. **Виртуальный адаптер VPN угон `failsafe-dns.ps1` и `fortress-analyzer.ps1`**:
   - Оба `Get-TargetAdapters` (`failsafe-dns.ps1` как `Get-FortressAdapters` (`fortress-analyzer.ps1`) выбрать **все** адаптеры `Get-NetAdapter -IncludeHidden`) с IP, который не содержит `*Loopback*` Захват виртуальных карт VPN (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Каждый `1–2 minutos` перезаписывает DNS с VPN-карты на `127.0.0.1` (и `::1`) и активирует `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split-DNS Rupture, IntranetUniversitaria и NRPT таблица из Windows**:
   - Центр VPN присваивает внутренние стандарты DNS (`10.x.x.x` / `172.16.x.x`) и **NRPT** (`Get-DnsClientNrptPolicy`) для внутренних доменов (`*.uni.local`, виртуальный кампус, библиотеки).
   - Принуждая `127.0.0.1`, AdGuard отправляет свои личные имена на Quad9 / Cloudflare (`NXDOMAIN`). Если Windows пытается использовать таблицу NRPT для VPN DNS от `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) тихо отбрасывает ее. Многие клиенты VPN обнаруживают это несоответствие, и **блокирует весь трафик**.
3. **Colision с *Kill-Switch* / анти-WFP утечка из VPN Full-Tunnel**:
   - Коммерческий VPN блокирует локальные консультации с `127.0.0.1:53` за пределами туннеля, в то время как Fortress блокирует `:53`, `853` и Ips DoH из туннеля VPN (`AdGuard_Block_Outbound_*`). Оба брандмауэра блокируют друг друга: **нулевой выход DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Закрытый VPN-сервер по списку `HaGeZi filter_52`**:
   - `config/AdGuardHome.template.yaml` включает активированный **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, который может вернуть `0.0.0.0` / `NXDOMAIN` в домен университетской или коммерческой взлетно-посадочной полосы VPN перед настройкой туннеля.
5. **Tor-over-VPN и `5s` vs. Схема `12s`**:
   - Подключение VPN изменяет дверцу связи Windows по умолчанию Схемы `tor.exe` (`9050`) осиротели и должны быть перестроены в 3 прыжка *в* из туннеля (10-30 с). С высокой задержкой `upstream_timeout: 5s` в AdGuard сокращает запросы до `12s` с моста `doh-tor-bridge.js`.
6. **Двойная фрагментация `GoodbyeDPI` MTU уменьшается от VPN**:
   - WireGuard (`MTU ~1420`) и OpenVPN/IPsec (`MTU 1280–1380`) конфликтуют с фрагментированными/изменёнными пакетами `WinDivert`, блокируя TLS-*рукопожатие*.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` Столкновение с Tor**:
   - В `config/torrc.template` `.onion` отображается в `10.192.0.0/10`. Если университетская сеть или VPN-пул присваивают адреса в `10.192.0.0` - `10.255.255.255`, локальные и Tor-маршруты перекрываются.

---

## 4. Диагностика и способы поселения

### Быстрое медицинское командование (администратор PowerShell)

```powershell
# Ver DNS en cada adaptador (incluidas tarjetas virtuales VPN y ocultas)
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 |
  Where-Object { $_.ServerAddresses } |
  Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# Ver reglas NRPT y rutas por defecto
Get-DnsClientNrptPolicy -ErrorAction SilentlyContinue
Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
  Select-Object InterfaceAlias, NextHop, RouteMetric

# Logs clave y aislamiento Tor vs DNS vs HTTPS
Get-Content C:\AdGuardHome\failsafe.log -Tail 20
Get-Content C:\AdGuardHome\analyzer.log -Tail 20
Get-Content C:\AdGuardHome\doh-bridge.log -Tail 20
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
curl.exe --socks5-hostname 127.0.0.1:9050 -I --max-time 12 https://check.torproject.org/
```

### Вариант А - Жизнь с AdGuard + Tor (Split-DNS или Tor filtering campus)

1. Добавьте исключение из приоритета в AdGuard (Фильтры *-> пользовательские правила*) для вашего домена VPN по сравнению с `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Переключитесь на профиль **`censorship`** (`upstream_timeout: 10s`) и активируйте мосты `snowflake`, если кампус фильтрует Tor напрямую:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Если веб-сайты TLS пропускают MTU / NEC после решения DNS, временно приостановите `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Если интранет / VPN использует `10.192.0.0/10`, измените `VirtualAddrNetworkIPv4` в `torrc` a `172.16.0.0/12` и сбросите `tor`.

### Опция B - Чистый временной диапазон (необходимые WPAD или VPN Full-Tunnel с Kill-Switch)

> [!IMPORTANT]
> Для запуска только `failsafe-dns.ps1 -Restore` недостаточно, потому что `Analyzer` (1 мин), `Failsafe` (2 мин), `Watchdog` (5 мин) и `Guard` (10 мин) автоматически восстановят правила `127.0.0.1` и брандмауэра.

```powershell
# 1. PAUSAR tareas supervisoras y restaurar DNS DHCP + apagar reglas anti-fuga
$fortressTasks = @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)
foreach ($t in $fortressTasks) {
  Stop-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
  Disable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
}
Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
  Where-Object { $_.CommandLine -like '*watchdog.ps1*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Restore
# Solo si el centro obliga WPAD/PAC: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -Undo
```

```powershell
# 2. REACTIVAR toda la fortaleza tras iniciar sesion en el portal o desconectar la VPN
foreach ($t in @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)) {
  Enable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
  Start-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
}
# Si hiciste -Undo antes: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -TargetDir C:\AdGuardHome
powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Trace
powershell -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

## 5. Дополнительный каталог Кортесов подключения к Интернету

| Причина | Симптомы | Техническая причина/решение |
|---|---|---|
| **Портал в неволе (отель/аэропорт/поезд)**| «Связан без интернета» не открывает веб-портал. | `failsafe-dns.ps1` видит `:53` TCP живым и блокирует `:53` UDP DHCP. Он временно использует**Option B** и активируется путем аутентификации. |
| **Быстрые системные часы (NTP / CMOS / двойная загрузка)** | Почти каждый домен дает `SERVFAIL`, а Tor пропускает бутстрап. | Tor отвергает послечасовой консенсус, а DNSSEC (`enable_dnssec: true`) аннулирует `RRSIG`. Синониза-час (`w32tm /resync /force`) и сброс `tor` + `AdGuardHome`. |
| **профиль `privacy` заблокирован в UDP `:53` уходящий** | После перехода в `-Profile privacy` он вернулся в `tor`. | Unbound `5335` должен быть ясно о `53/UDP` Многие сети блокируют его. Вернитесь в `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6 или RDNSS `fec0:...` vs. `aaaa_disabled: true`**Z | Подключение только IPv6 или DNS IPv6 от оператора без выхода IPv4. | Проверьте `Get-DnsClientServerAddress`, `ClientUseIPv6` в `torrc` и `aaaa_disabled` в `AdGuardHome.yaml` или используйте опцию B. |
| **Спячка / изменение WiFi <-> USB Dock`Ethernet 2`)** | Тайм-ауты 30-90 с после пробуждения или смены адаптера. | `watchdog.ps1` синхронизирует `bind_hosts` только для `Wi-Fi` / `Ethernet` и HTTP / 2 / SOCKS5. Перезагрузите `tor`, `AdGuardHome_Fortress_DoHBridge` и запустите `Clear-DnsClientCache`. |
| **Мост DoH Тор `5336` остановленный или насыщенный** | `:53` слушает, но новые домены дают `SERVFAIL`. | Тесты `Test-NetConnection 127.0.0.1 -Port 5336` и `doh-bridge.log` запускают `fortress-analyzer.ps1 -Once` или сбрасывают `AdGuardHome_Fortress_DoHBridge`. |
| **2-минутное окно после ручного падения `AdGuardHome`** | Резкое сокращение, поскольку AdGuard останавливается вручную. | Активные правила `AdGuard_Block_Outbound_DNS_*` до запуска `failsafe-dns.ps1`. Запустите `AdGuardHome` или запустите `failsafe-dns.ps1 -Trace`. |
|  **несовместимость `GoodbyeDPI` EDR / Anticheat / DPI**  | DNS решает (`127.0.0.1`), но HTTPS дает `ERR_CONNECTION_RESET`. | Остановка туннеля `Stop-Service GoodbyeDPI -Force` DNS вокруг Tor остается защищенной. |
| **Ложная выборочная блокировка (`ERR_ADDRESS_INVALID` / `HaGeZi` / ИИ)** | Отдельные сайты или CDN не работают, что похоже на сбой сети. | Проверьте *Журнал запросов* на `http://127.0.0.1:3000` (`blocked_services` или карантин `ai_dns_guard.js`), разблокируйте и выполните `Clear-DnsClientCache`. |
| **Entry Guard Tor — падение или удушение** | `tor` `Running` в `9050`, но `check.torproject.org` терпит неудачу. | Он активирует мосты с `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Также ознакомьтесь с полной информацией в [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
