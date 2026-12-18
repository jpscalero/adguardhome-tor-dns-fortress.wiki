# Мастер-руководство 🛡️ по крепости DNS: AdGuard Home + Tor + Anti-DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Обновленный v2.2.10 (2026-12-18):** Проверенный установщик SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` неисправно закрытый через Tor, переносимый Failsecure с реальным зондом UDP, 55 Snort + `GESTOR_SNORT.cmd` Правила, секреты без CLI и 12 языков [Языки](Idiomas-ru) · [Руководство по установке](Guia-de-Instalacion-ru)


> **Технический справочник и руководство по эксплуатации**
> **Проект:** `adguardhome-tor-dns-fortress`
> **Автор:** [Jpscalero](https://github.com/jpscalero)
> Справочная среда **:** Windows 11 / 10 Pro / Enterprise (x64)
> Лицензия **:** MIT

---

## 📑 Таблица содержимого
1. [Общее видение и философия дизайна](#1-общее-видение-и-философия-дизайна)
2. [Угроза и векторная модель смягчения](#2-смягченная-угроза-и-векторная-модель)
3. [Методология и многослойная архитектура Диаграмма](#3-методология-и-схема-архитектуры-multicapa)
4. [Глубокий анализ](#4-глубокий-анализ-компонентов) компоненты
   * 4.1. Базовый двигатель AdGuard Home
   * 4.2. Finger Tor (SOCKS5 + DNS.ion)
   * 4.3. Анти-DPI Evasion Engine (GoodbyeDPI/WinDivert)
   * 4.4. Ри (`ai_dns_guard.js`)
   * 4.5. Шумовой генератор (`decoy_dns.js`)
   * 4.6. Репарационный сторожевой пёс (`watchdog.ps1`)
   * 4.7. Обязательства IRS и предупреждения безопасности (`Snort 2.9.x Win64 + Npcap`)
5. [Решение для захвата порта 53 в Windows 11`ipnathlp.dll`)](#5-выход-на-пенсию-port-53-в-windows-11-ipnathlpdll)
6. [Руководство по развертыванию и установке шаг за шагом](#6-руководство-по-развертыванию-и-установке-шаг-за-шагом)
7. [Настройка клиента и навигации (Brave, Chrome, Firefox)](#7-настройка-клиента-и-навигации-brave-chrome-firefox)
8. [Производительность и Caché Optimist](#8-производительность-и-оптимизация-caché-optimist)
9. [Vivo Верификация и диагностика Suite](#9-vire-verification-и-набор-для-диагностики)
10. [Обслуживание, копии безопасности и восстановление](#10-копии-обслуживания-безопасности-и-восстановления)
11. [Матрица разрешения проблем (Troublehooting)](#11-матрица-разрешения-проблем-troublehooting)

---

## 1. Общее видение и философия дизайна

Система **AdGuard Home + Tor DNS Privacy Fortress** представляет собой локальную станцию периметрической защиты, предназначенную для преобразования любой рабочей станции Windows в узел с иммунитетом **от массового наблюдения**, **нулевой телеметрии, просочившейся**, **Заполнение полной цензуры IAPA** и **проактивной защиты от угроз с помощью искусственного интеллекта**.

В отличие от традиционных настроек DNS, где запросы слепо делегируются государственным лицам, принимающим решения от крупных корпораций (Cloudflare, Google) или самому оператору связи (IAPA):
* **Zero Trust для оператора:** IAPA рассматривает только трафик TCP / UDP, неразличимый и зашифрованный в сети Tor. Не могу прочитать, какие консультации по доменным именам, в какое время и как часто.
* **Zero от Upstream Resolver: Заключительные DNS-серверы** (Quad9, Cloudfrare или рекурсивное разрешение с использованием Unbound) получают запросы, которые возникают из удаленных или изолированных по схеме выходных узлов Tor. Никто не знает ваш реальный IP-адрес.
* **Zero Fugas by Methates (ECS):** The *Клиентская подсеть EDNS* Ваша подсеть никогда не была включена в консультацию.
* Экстремальная устойчивость **в 0 мс:** Благодаря оптимистичному кэшу в оперативной памяти (32 МБ / > 100 000 журналов) пользователи перемещаются с мгновенной скоростью (0 мс) при повторных консультациях, в то время как крепость обновляет журналы в фоновом режиме.

---

## 2. Смягченная угроза и векторная модель

| Вектор угрозы | Традиционный механизм атаки | Смягчение, осуществленное в форте |
| :--- | :--- | :--- |
| **IAPA Spieling / Сохранение данных** | Пассивная регистрация консультаций DNS UDP с плоским текстом (порт 53) и навигационными метаданными. | Туннель **Tor SOCKS5** Консультации DoH проходят через 3 ионизированных прыжка. Для IAPA не существует локального трафика DNS. |
| **Глубокая проверка пакетов (DPI)** | Анализ состояния или ISP SNI (*Server Name Indication*) и угон RST. | **GoodbyeDPI + WinDivert** Фрагментация TCP на уровне ядра, опрокидывание пакетов SYN / ACK и подделка заголовка хоста. |
| **- Корреляция трафика** | Статистические модели времени, которые связывают сетевую активность с личностью. | **Decoy DNS Whitewashing**: Бессимптомная непрерывная генерация шума DNS академическим источникам с *jitter* рандомизирована от 20 до 55 секунд. |
| **Malware DGA и DNS Tunes** | Троянцы, которые генерируют случайные домены высокого порядка, чтобы перейти в черные списки. | **Sentinel AI (Энтропия Шеннона)**Эвристическое обнаружение доменов DGA с $H (X) > $3,8 и мгновенное профилактическое изгнание с помощью `NXDOMAIN`. |
| **Balizas C2 (Командование и управление)** | Вредоносные имплантаты, излучающие *-маяки, регулярно* через регулярные промежутки времени. | **Sentinel AI (временный анализ вариаций)**: Расчет стандартного отклонения ($\sigma < 400\ text {ms} $) с интервалами консультаций. |
| **Port 53 угон Windows 11** | Служба `SharedAccess` (ICS/Hyper-V) блокирует порт 53 для AdGuard Home. | Инъекция **в `IcsDnsEnabled = 0`** Record: Деактивация прокси-сервера DNS в `ipnathlp.dll` и явное назначение сокетов. |
| Фальшивый **/ Faking** | Мошеннические ответы DNS (DNS Spoofing / man-in-the-Middle). | **DNSSEC Закрыто + Параллельный DoH**: Криптографическая валидация RRSIG и многоюрисдикционное конкурентное разрешение |

---

## 3. Методология и схема архитектуры Multicapa

```mermaid
flowchart TD
    subgraph Host ["💻 Host Local (Windows 11)"]
        Browser["🌐 Navegador (Brave / Chrome / Firefox)"]
        Decoy["🎲 Decoy DNS Noise (decoy_dns.js)"]
        Apps["📦 Aplicaciones del Sistema Operativo"]
        
        Browser -->|Petición UDP/TCP 0ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Tráfico Señuelo Jitter 20-55s| AGH
        Apps -->|Petición UDP/TCP 0ms| AGH

        subgraph LocalDefense ["🧠 Módulos de Defensa Local"]
            Centinela["🤖 Centinela AI (ai_dns_guard.js)<br/>• Entropía de Shannon DGA<br/>• Detección de Balizas C2<br/>• Inyección de Reglas NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Escaneos Nmap, SSH, RDP<br/>• Fugas DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Self-Healing Watchdog (watchdog.ps1)<br/>• Monitor de Servicios (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitraje Puerto 53"]
            Cache["⚡ RAM Optimistic Cache<br/>• 32 MB de RAM (~100k registros)<br/>• TTL Optimista 1m - 24h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Supervisa y Auto-Repara| AGH
        Watchdog -.->|Supervisa y Auto-Repara| TorProxy
        Watchdog -.->|Supervisa y Auto-Repara| GDPI
        Watchdog -.->|Supervisa y Auto-Repara| Snort
        Snort -->|Alertas DPAPI vía SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Capa Anti-Inspección (Kernel Space)"]
        GDPI["⚡ GoodbyeDPI (WinDivert.sys)<br/>• Segmentación TCP de paquetes SNI<br/>• Inyección de cabeceras HTTP desfasadas<br/>• Evasión de Bloqueos Regionales"]
    end

    subgraph AnonymityLayer ["🧅 Capa de Anonimización (Tor Network)"]
        TorProxy["🧅 Tor SOCKS5 Gateway (127.0.0.1:9050)"]
        OnionDNS["🧅 Tor Native DNS Resolver (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Red Externa (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primario + Cloudflare respaldo vía Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare fallback)<br/>• EDNS0 Padding + DNSSEC validado"]
        OnionNet["🧅 Servicios Ocultos (.onion Hidden Services)"]
    end

    AGH -->|Puente local 5336| TorProxy
    AGH -->|Consultas específicas .onion| OnionDNS
    TorProxy --> GDPI
    GDPI -->|Circuito Criptográfico 3 Saltos| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Глубокий анализ компонентов

### 4.1. Базовый двигатель AdGuard Home
AdGuard Home является координационным мозгом архитектуры.
* Профиль по умолчанию **(`tor`) + Переключаемые профили:** AdGuard Home решает проблемы с локальным мостом `127.0.0.1:5336` (`doh-tor-bridge.js`, HTTP / 2 выше Tor SOCKS5 до Primary Quad9 и CloudFlare с резервной копией *EDNS0, валидация* RFC 8467 и DNSSEC). По желанию `scripts/apply-dns-profile.ps1 -Profile privacy` меняет собственный рекурсор **Unbound** (`127.0.0.1:5335`).
* **Методы обработки EDNS:** с `edns_client_subnet.enabled = false`, географическая информация пользователя никогда не перемещается вверх по течению.
* Блокада **Active AAAA (`aaaa_disabled: true`):** В системах, где подключение IPv6 выполняется непоследовательно IAPA или VPN, отключение ответов AAAA нейтрализует утечки DNS на IPv6 (*IPv6 Leak*).
*  **Блокировка TLDS высокого риска:** В них автоматически отказывают `$deny` домены завершены в `.zip` и `.mov` предотвращать *автограф фишинг* Выполнение вредоносных файлов.

### 4.2. Мост DoH через Tor (SOCKS5 + DNS.ion)
* **Почему бы и нет? `http_proxy` для DNS:** В AdGuard Home `http_proxy: socks5://127.0.0.1:9050` покрывается только клиент управления HTTP (загрузка списков/обновлений); `dnsproxy` не может терпеть `socks5://` как восходящий DNS. Именно поэтому все стандартные запросы путешествуют по **`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** с ротацией `IsolateSOCKSAuth`.
* **Разрешение коренных доменов `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Любая попытка разрешения скрытого сервиса `.onion` напрямую и исключительно направлена на внутреннее решение Tor в порту `5350`, обеспечивая прозрачный доступ к службам ионной сети из поддерживаемых приложений.

### 4.3. Анти-DPI Evasion Engine (GoodbyeDPI/WinDivert)
GoodbyeDPI работает на уровне ядра с помощью контроллера `WinDivert.sys`. Он предназначен для перехвата и изменения исходящего трафика, прежде чем они коснутся физической сетевой карты.
1. Сегментация пакетов **:** Разделите первоначальный пакет TLS Clientello на две части в точном пределе, где начинается заголовок «Имя сервера». Глубокие брандмауэры мониторинга (DPI) надеются увидеть доменное имя в одном смежном пакете. Когда они фрагментируются, пассивные аналитики не могут восстановить поток и позволить соединению пройти, не блокируя их.
2. **Инъекция хоста False Head в плоский HTTP** добавляет заголовок с дополнительным пространством, которое обозначает блокирующие списки интернет-провайдеров.

### 4.4. Ри (`ai_dns_guard.js`)
Независимый агент разведки и реагирования, написанный на Node.js, который отслеживает регистрацию событий в режиме реального времени:
* **Обнаружение алгоритмов генерации доменов с использованием энтропии Шеннона:**
Расчет уровня информационной неопределенности доменного имени:
$H (X) = -\ sum   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $
Где $P (x   i) $ - частота символов $x   i $ на доменной ярлыке. Если энтропия превышает критический порог ($H (X) > $3,8) и длина более 12 символов (типичные для семейств Ransomware, таких как Locky, CryptoLocker или Necurs), Sentinel немедленно вводит правило динамической блокировки:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Определение периодических огней С2:**
Отслеживайте последние 10 меток времени для каждого домена. Если домен имеет средний диапазон $\бар {t} < 30\ text {s} $ и стандартное отклонение $\sigma < 400\ text {ms} $, он классифицирует шаблон как автоматизированную связь маяков и сокращает соединение на 0 мс.

### 4.5. Шумовой генератор (`decoy_dns.js`)
* Он излучает синтетический и рандомизированный DNS-трафик в более чем 40 доменов с высокой репутацией (международные университеты): MIT, Стэнфорд, Оксфорд, Кембриджские научные хранилища: CERN, ArXiv, Wikipedia, Gutenberg и стандарты Интернета: IETF, W3C, IANA, EFF.
* Он использует алгоритм **Jitter Dynamic Gaussian**, который колеблется от 20 000 до 55 000 мс, уничтожая любую возможность того, что внешний наблюдатель будет строить график активности пользователя или делать выводы, когда пользователь активен или отсутствует на своем компьютере.

### 4.6. Репарационный сторожевой пёс (`watchdog.ps1`)
Процесс непрерывного мониторинга цикла, выполняемый под учетной записью `NT AUTHORITY\SYSTEM`:
1. Каждые 15 секунд проверяйте восприимчивость порта SOCKS5 (`127.0.0.1:9050`). Если будут найдены 2 последовательных решения, возобновите службу `tor` с силой.
2. Он проводит живые консультации с AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Если вы не получили ответа, сбросьте `AdGuardHome`.
3. Активный мониторинг порта `53 UDP`. Если вы заметили, что `svchost.exe` или другой системный процесс пытается взять порт 53, нейтрализует процесс infran и восстанавливает разъем для AdGuard Home.
4. Он поддерживает `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` и, если Snort установлен, контролирует службу NSSM `SnortIDS`, рост / существование `C:\Snort\log\alert.ids` и часы `Snort_Notify_Watcher`.

### 4.7. Обязательства IRS и предупреждения безопасности (`Snort 2.9.x Win64 + Npcap`)
* Партнерство **Native:** `scripts/setup-snort.ps1` развертывает **Snort 2.9.x Win64** в пассивном режиме о физическом адаптере LAN **Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), сосуществующем без конфликта с `WinDivert64.sys` (`GoodbyeDPI`) и с автоматическим отклонением от Winpchap x86 до `legacy-x86-winpcap-bak\`.
* Правила **55 (`config/local.rules`):** Они обнаруживают доступ к контролируемым доменам, CRI-pings в LAN, Nmap-сканирование (SYN / FIN / XMAS / NULL / Payload), попытки SSH (`:22`) и RDP (`:3389`), утечку DNS (`:53`) / DoT (`:853`), трафик `mDNS` / `LLMNR` / `NBT-NS` и атаки `WPAD`.
* **Уведомления `ntfy` DPAPI Через Тор (Tor)`scripts/snort-notify.ps1`) и вращение (`scripts/snort-logrotate.ps1`):** Вигила `alert.ids` Минимальные привилегии (...)`S-1-5-19`), сформулировать URL/тему DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), дезинфицирует внутренние ips и вращает сжатый логин на `C:\Snort\log\archive\`Полное руководство по [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-ru).

---

## 5. Выход на пенсию Port 53 в Windows 11 (`ipnathlp.dll`)

### Судебная диагностика
В Windows 11 и Windows 10, включая такие компоненты, как **Hyper-V**, **WSL2** и **Mobile Wireless Coverage Zone (Hotspot)**, операционная система генерирует виртуальные сетевые адаптеры (такие как `vEthernet (Default Switch)`).

Чтобы обеспечить подключение к этим виртуальным адаптерам, Windows запускает службу **`SharedAccess` (**). Ответственная библиотека (`C:\Windows\System32\ipnathlp.dll`) содержит архаичный прокси-сервер DNS, который ссылается на `0.0.0.0:53 UDP` с помощью флага сокета `SO_EXCLUSIVEADDRUSE`.

Это создает две катастрофические проблемы для любого локального DNS-сервера:
1. **Блок для ссылок AdGuard Home:** AdGuard Home нельзя открыть `127.0.0.1:53` и `0.0.0.0:53` Windows отказывает им в доступе`WSAEACCES` Ошибка 10013. AdGuard Home Остается только слушать на IPv6 (`[::]:53`).
2. **Падение навигации ()`DNS_PROBE_POSSIBLE`):** Когда браузер (Brave, Chrome) отправляет запросы IPv4, они попадают в `SharedAccess`DNS-прокси. Так как этот компонент Windows не понимает современного `HTTPS` (Тип 65) и асинхронное разрешение Хрома, запросы висят тихо, что приводит к `DNS_PROBE_POSSIBLE` ошибка.

### Решение Secure Without Touch для Windows (`ipnathlp.dll`)
Используя анализ бинарных строк `ipnathlp.dll`, был идентифицирован родной регистрационный ключ Windows 11: **`IcsDnsEnabled`**. `ServiceDll` не является модифицированной или реномбра.

При использовании следующих команд в высоком PowerShell прокси-сервер DNS Windows будет постоянно отключен, не влияя на защищенные системными файлами:

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

После этого порт 53 является бесплатным до 100%, поэтому AdGuard Home будет ссылаться исключительно на:
* `127.0.0.1:53` (UDP и TCP)
* `::1:53` (UDP и TCP)

---

## 6. Руководство по развертыванию и установке шаг за шагом

### Шаг 1: Репозиторий клонирования
Открыть PowerShell как **Администратор** Проект клонов:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Шаг 2: Запустите автоматическую установку
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
Установщик должен работать соответственно:
1. Нейтрализация `SharedAccess` при регистрации (без изменения `ServiceDll`).
2. Копия бронированной конфигурации `C:\AdGuardHome\AdGuardHome.yaml`.
3. Развертывание сценариев `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` и `decoy_dns.js`.
4. Связь активированных адаптеров без петли с `127.0.0.1` (`::1` только при активации IPv6) и шифрование DPAPI `config\.env`.
5. Регистрация плановых задач (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) и, если указывает `-IncludeSnort`, полная интеграция **Snort ids** (`scripts\setup-snort.ps1`).
6. Покупка системы DNS кэша (`Clear-DnsClientCache`) и запуск **28** чеков.

---

## 7. Настройка клиента и навигации (Brave, Chrome, Firefox)

### Для Chromium Navigators (Храбрый, Google Chrome, Microsoft Edge)
1. **избегать DoH Внутреннее принуждение к числовым IPS:**
Chromium строго проверяет SSL-сертификаты при использовании DNS-Over-HTTPS напрямую. Чтобы наилучшим образом использовать трубопровод Tor крепости в 0 мс:
   * Перейти к: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * В **, используя защищенный DNS-раздел**, выберите **«с вашим текущим поставщиком услуг»** (или удалите его для четкого использования ОС `127.0.0.1`).
2. **Зашифрованный клиент Hello (ECH):**
Chrome и Brave поддерживают ECH. После разрешения AdGuard Home запросов HTTPS (Type 65) с параметрами вышестоящего сервера браузер автоматически согласовывает ECH с поддерживаемыми сайтами (такими как CloudFlare и GitHub), шифрует SNI в рукопожатии TLS.
3. **Перезапуск браузера:**
После установки крепости, это **фундаментальный**, чтобы сбросить весь процесс браузера (`brave://restart` или `chrome://restart`), чтобы опустошить инструменты сокетов, нажатых на память.

---

## 8. Производительность и оптимизация Caché Optimist

Общей проблемой с консультациями DNS по сети Tor является задержка (150 мс - 400 мс на 3 прыжковую цепь). **Стратегия кэша на двух уровнях**:

1. Размер кэша **Generous:** `cache_size: 33554432` (32 Мегабайт в оперативной памяти, достаточно для сохранения более 100 000 доменных имен).
2. **Каше Оптимма`cache_optimistic: true`):**
Когда TTL истекает из уже проверенного домена, AdGuard Home **доставляет мгновенный ответ на 0 м** в браузер из памяти и на заднем плане отправляет запрос через Tor для обновления реестра. Пользователь никогда не воспринимает задержку схемы Tor.
3. **Минимальный принудительный ТТЛ (`cache_ttl_min: 300`):**
Это предотвращает микроскопические ТТ (30 секунд) от вынужденного повторного разрешения.

---

## 9. Vire Verification и набор для диагностики

Репозиторий включает в себя интегральный инструмент мониторинга `scripts\test_fortress.ps1`. Сделайте это в любое время:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Результаты контрольных испытаний:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

Чтобы независимо подтвердить, что нет утечки, вводящего в заблуждение кэша или остановленных сервисов (отрицательный анти-`8.8.8.8` / `853`, `dnssec-failed.org`, фактический IP Tor, рост байтов `alert.ids`, разрушительное восстановление `Stop-Service` и целостность **[Checks](Verificacion-Cero-Confianza-y-Auditorias-ru)**).

---

## 10. Копии обслуживания, безопасности и восстановления

### Быстрая копия безопасности
Запустите PowerShell для резервного копирования конфигурации и правил:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Проверка журналов реального времени
* Сторожевая собака **Лог:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Оригинальное название: Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Источник: Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Оповещения безопасности и Watcher push:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Матрица разрешения проблем (Troublehooting)

| Наблюдаемые симптомы | вероятная первопричина | Немедленное решение |
| :--- | :--- | :--- |
| Браузер отображает `DNS_PROBE_POSSIBLE` при открытии любого веб-сайта. | Браузер имеет открытые остаточные розетки или `SharedAccess` взял порт 53. | 1. Запустите `scripts\test_fortress.ps1`. <br/> 2. Перезагрузите браузер с помощью `brave://restart`. <br/> 3. Очистите кэш Windows с помощью `Clear-DnsClientCache`. |
| Порт SOCKS5 `9050` дает ошибку соединения. | Сервис Tor был или в настоящее время проходит обновление до сетевого консенсуса. | Запустите `Restart-Service tor -Force` и подождите 5 секунд, чтобы установить все 3 прыжка. |
| AdGuard Home не начинается с «порта в использовании». | Другой процесс или служба Windows пытается открыть порт 53. | Запустите шаг 1 `scripts\install_fortress.ps1`, чтобы назначить порт исключительно AdGuard Home. |
| Страницы загружаются медленно при первом доступе после включения ПК. | Кэш AdGuard Home холодный, а Тор ведет переговоры о своих первых цепях DoH. | Нормально для первых 60 секунд после старта. Как только оптимистичный кэш заполнен, ответы доставляются в 0 мс. |
| Браузер отображает `ERR_ADDRESS_INVALID` в выделенном сервисе (p). 3) е. g `netflix.com`). | Снорт пассивна и не блокирует трафик. AdGuard Home возвращает `0.0.0.0`, используя `filtering.blocked_services.ids` или местное правило. | Проверьте `filtering.blocked_services.ids` на `C:\AdGuardHome\AdGuardHome.yaml` (или веб-панели) и запустите `Clear-DnsClientCache`. |
| `snort.exe -V` или `SnortIDS` провалились DLLs Winpchap x86 или Driver Npcap. | Установщик Snort Win64 оставляет DLL x86 в `C:\Snort\bin\`. | Он запускает `scripts\setup-snort.ps1` (удаленный DLS x86 и бросает вызов `C:\Windows\System32\Npcap` в `PATH`, не касаясь `WinDivert`) и валидирует с `COMPROBAR_SNORT.cmd`. |
| Без интернета в университете/пленном портале или при освещении VPN. | `failsafe-dns.ps1` видит `127.0.0.1:53` живым (не экстренным), перезаписывает VPN DNS или блокирует `:53` / NRPT или `HaGeZi filter_52` / `GoodbyeDPI` / Tor столкновение с сетью. | Применять сосуществование (`-Profile censorship` + `tor-bridges.ps1` + исключительный VPN) или четкую паузу задач мониторинга + `failsafe-dns.ps1 -Restore`. См. [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-ru). |
| Все внешние DNS выдают `SERVFAIL` после запуска или смены часов / спячки. | Быстрые системные часы (инвалид DNSSEC/Tor), профиль `privacy` с UDP `:53` уловили или старые розетки после Dock/гибернации. | Синхронизированный час (`w32tm /resync /force`), возврат в `-Profile tor`, если вы являетесь общедоступной сетью, или сброс `tor` и `AdGuardHome_Fortress_DoHBridge`. |

---

Руководство *подготовлено и поддерживается [Jpscalero](https://github.com/jpscalero). Проект защищен по лицензии с открытым исходным кодом MIT.*Z
