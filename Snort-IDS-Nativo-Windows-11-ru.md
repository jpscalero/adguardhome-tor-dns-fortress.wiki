# 🔎 Snort 2.9.x IDS Native для Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Обновлено до **v2.2.10** · [Языки](Idiomas-ru)

> **Промежуточная промежуточная детектирующая шапка (Passive Real-time Perimetral Detection Cap)`Snort 2.9.20-WIN64 GRE` + `Npcap`Сосуществование без конфликта с `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) и `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Почему Snort 2.9.x Win64 в пассивном режиме (а не Snort 3)?

В Windows 11 **Snort 3 не имеет стабильной поддержки**за пределами WSL / Linux. Отделение**Snort 2.9.x Win64**(проверено о `2.9.20-WIN64 GRE Build 82`) предлагает нативный захват с использованием**Npcap** без виртуализации или перегрузки сети и работает как служба Windows (`SnortIDS`) с уменьшенным потреблением оперативной памяти.

| Техническое решение | Реализация в крепости | Причина |
| :--- | :--- | :--- |
| **Двигатель IDS** | `Snort 2.9.20-WIN64` в `C:\Snort\bin\snort.exe` | Природная стабильность x64 с препроцессорами `sf_engine.dll`/`sf_*.dll` |
| Водитель **захватывает** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Нетронутый NDIS LWF сосуществует с `WinDivert64.sys` (`GoodbyeDPI`) |
| **Операционный режим** | Пассивные идентификаторы (`-A fast`-`C:\Snort\log\alert.ids`) | Нулевой риск блокировки порта `53` или деградации задержки DNS |
| **Безопасный**| `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**не удалось - закрыт**) | Без молчаливого возврата к `https-direct` только опция в группе `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` антиспамовые всплески |

---

## 2. Архитектура и интеграция с крепостью

```mermaid
flowchart LR
    LAN["🌐 Физический адаптер LAN / Wi-Fi"] -->|"Пассивная копия L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Сосуществование без помех"| LAN
    Snort -->|"Записывает оповещения (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (ЛОКАЛЬНАЯ СЛУЖБА)"]
    Notify -->|"Читает зашифрованный DPAPI URL"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed через SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Сеть Tor"]
    Tor --> Ntfy["📱 Приватный топик ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Наблюдает за SnortIDS, alert.ids и Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Сжимает > 10 МБ / хранит 14 файлов .zip"| AlertLog
```

---

## 3. Автоматическое развертывание

Сценарий [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (или мастер-инсталлятор с `-IncludeSnort`) автоматизирует полную интеграцию в Windows 11/10:

1. **Предполет без конфликтов:** проверять `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` в `53` порт и автодетектирует фактическую подсеть локальной сети, дверь соединения и активируется `\Device\NPF_{GUID}` интерфейс.
2. **DLS Mitigation x86:** Официальный Snort 2.9.20 Win64 установщик копирует 32-разрядный DLS Winpchap`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) в `C:\Snort\bin\`Интегратор автоматически удаляет их `C:\Snort\bin\legacy-x86-winpcap-bak\` и вызовы `C:\Windows\System32\Npcap` в `PATH` и `AppEnvironmentExtra`.
3. **Проверенная конфигурация:** генерировать `C:\Snort\etc\snort.conf` из `config/snort.conf.template` (с) `config checksum_mode: none` терпеть *TCP Checksum скачать*) и установки `config/local.rules` (55 правил) Действует `snort.exe -T -c C:\Snort\etc\snort.conf`.
4. **Услуги и задачи:**Registration `SnortIDS` отслеживает**NSSM** (`AppDirectory=C:\Snort\bin` Unit `npcap`), задает задачи `Snort_Notify_Watcher` (минимальные привилегии) `S-1-5-19`, `Snort_LogRotate` и `Snort_Health` (каждые 5 минут, доля mutex) `Global\\FortressSnortService` со сторожевым псом), фиксирует Npcap `AdminOnly=1` и обновляет `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` и `snort-manager.ps1` совпадают с репозиторием брата `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. 55 местных правил (`config/local.rules`)

Все правила используют динамические переменные (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), линейный формат и диапазон `SID 1000001` - `1000112`:

| Диапазон SID | Категория | Что она забирает? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Мониторинг доменов** | HTTP / SNI / DNS доступ к `facebook`, `instagram`, `tiktok` и `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / Внешний** | `echo-request` между `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) и внешним пингом |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NULL и опросы полезной нагрузки `Nmap` To `:53` / `:80` из `$LOCAL_IP` и подметание `$HOME_NET`  |
| `1000030` | **Доступ к SSH** | TCP пытается портировать `22` защищенной машины |
| `1000040` | **RDP Доступ к** | TCP пытается `3389` порт в `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS: 53)** | UDP/TCP порт трафика `53` от `$HOME_NET` до серверов, отличных от `127.0.0.1`, `$GATEWAY_IP` и `$LOCAL_IP` |
| `1000060`–`1000062` | **Местное открытие** | Многоадресный трафик / трансляция `mDNS` (`5353`), `LLMNR` (`5355`) и `NBT-NS` (`137` / `138`) в LAN |
| `1000070`–`1000071` | **Нападение WPAD** | HTTP / DNS-консультации или запросы в `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT и крепость** | DoT (`853`выездные и внешние попытки внутренних портов`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Расширенные правила (2.2.7+)** | Грубая сила SSH / RDP, сканирование ICMP и Food, удаленный внешний доступ, Telnet / FTP / SMB / RDP / VNC / SSDP в Интернет, порты бэкдора, эксфильтрация ICMP (`1000103` теперь `dsize:>512` rev: 2) и подозреваемых пользователей |
| `1000110`–`1000112` | **Скачать HTTP** | `.exe`, `.ps1` и `.bat` в самом конце URI с использованием `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) без ложных `.battery` или `/exec` |

---

## 5. Secure Push Alerts (`snort-notify.ps1`), ротация и сторожевой пёс

* **Тема высокоэнтропийного шифрования DPAPI:** При развертывании 128-битный (`fortress-snort-<32 hex>`) рандомизированная тема `DPAPI LocalMachine` в `C:\Snort\etc\notify.env` (`ACL` ограниченный `SYSTEM`, `Administradores` и `SERVICIO LOCAL` / `S-1-5-19`) генерируется.
* **Закрытая конфиденциальность (v2.2.10):**с `SNORT_NTFY_VIA_TOR=1` (комбинация)**не имеют автоматического возврата к `https-direct`**. Прямая отправка разрешена только с помощью `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (явное согласие, которое раскрывает фактический IP) или независимо без Tor. Каждая попытка использует `--max-time 8` с 2 попытками и эфемерным учетным данным SOCKS5 (`--proxy-user`), чтобы заставить другую схему. Если Tor потерпит неудачу, вы зарегистрируете `[WARN]` с ошибкой и выдающимися событиями с обратной связью 60 с, чтобы избежать блокировки чтения `alert.ids`. URL/тема и токен никогда не передаются в командную строку (файл времени с ограниченным ACL удаляется из `finally`).
* **Заполнение v2.2.10:** тот `.curlcfg` файл времени создается пустым, смешивается с `icacls` с использованием фактических СПИДа (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) и пишутся только экземпляры, если `$LASTEXITCODE` 0 (если вы пропустите: `acl-failed-<código>`) `VER_SNORT.exe` (Неподписанный WinForms Visor, `FileVersion 0.0.0.0`) был изъят из `C:\Snort` и сохраняется как внешняя спинка. использовать `COMPROBAR_SNORT.cmd` или `GESTOR_SNORT.cmd`.
* **Антиспам и конфиденциальность:** Grape alert bursts (подавление DIY общего `20 s` / `60 s` при обнаружении LAN и верхней части 6 отправлений каждого `15 s`) и скрывает внутренние октеты (`LAN(.xxx)`, `LAN-IPv6`).
* **Полная ротация:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) ежедневно `03:30` и каждый `6 horas`: Сжимает `alert.ids` при прохождении `10 MB` в `C:\Snort\log\archive\alert-*.ids.zip` (сохраняет 14), чистка улавливает `snort.log.*` более 24 ч, **сохраняет последние 10 логинов NSSM** (`snort-service.stderr-*` / `stdout-*`) и нарушает `notify\snort-notify.log` a `.old` более 1 Мб.
* **Watchdog (`watchdog.ps1`) и `Snort_Health`:** смотрят `SnortIDS`, `snort.exe`, `alert.ids` и `Snort_Notify_Watcher`. Поделитесь `Global\\FortressSnortService` mutex, чтобы избежать повторного запуска сервиса. Часовая собака также перезапускает Tor, если ее выход выходит из строя.

```powershell
# Consultar la URL/topic actual para suscribir el móvil en ntfy (Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar notificación de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

---

## 6. NPF интерфейсы и ограничения для Windows 11

| Интерфейс NPF | Используйте в крепости | Примечания и ограничения |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **непрерывный сервис `SnortIDS`** | Захват трафика LAN, утечка и многоадресный / широковещательный трафик от третьих сторон (p). 3) е. g mDNS). В адаптерах Wi-Fi *и* (`Dot11Support=0`) прошивка 802.11 отбрасывает Unicast, предназначенную исключительно для других LAN MTS |
| `\Device\NPF_Loopback` | **Своевременный аудит по требованию** | Захват `127.0.0.1` и локальные подключения к собственному IP. Это исключается из непрерывного обслуживания, чтобы избежать постоянного шума от `decoy_dns.js` и `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` в браузере не приходит от Snort:** Snort работает в пассивном режиме и не блокирует соединения. Если законный домен (например, `netflix.com`) показывает `ERR_ADDRESS_INVALID`, AdGuard Home возвращает `0.0.0.0` с использованием `filtering.blocked_services.ids` или пользовательского правила в `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Проверка на 1 клик и чистая реверсия

*  **Комплексная проверка:**двойной щелчок**`COMPROBAR_SNORT.cmd`**(или бегать) `verify_snort.ps1`), который проверяет полный комплект**28/28**Крепость (The Fortress) `test_fortress.ps1`), статус `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 правил, чтение / ротация `alert.ids` домашняя работа `Snort_Notify_Watcher` толкать ntfy Тор и манифест SHA-256.**`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) предлагает 12 вариантов: статус, оповещения, правила, конфигурация, проверка, обслуживание, ротация, уведомления, целостность, отчет, задачи и помощь.
*  **Полный и неразрушающий возврат:**Полностью удалить Snort `SnortIDS` задания, `C:\Snort` и добавленные вклады в `PATH`) восстановление `watchdog.ps1` и `fortress.manifest.json` оригинальный**нетронутый `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` и `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

См. также справочный отчет [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> Отношения **с `jpscalero/snort-fortress`:** Snort ids также публикуется как независимый репозиторий и релиз (`jpscalero/snort-fortress` v1.1.0). В этом репозитории `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` и `snort-logrotate.ps1` идентичны этой версии. `scripts/setup-snort.ps1` — это каноническая реализация, а `extras/snort/*.ps1` — обертки совместимости.
