# Архитектура и поток данных 🏛️

[Español](Arquitectura-y-Flujo-de-Datos) · [English](Arquitectura-y-Flujo-de-Datos-en) · [Français](Arquitectura-y-Flujo-de-Datos-fr) · [Deutsch](Arquitectura-y-Flujo-de-Datos-de) · [Português](Arquitectura-y-Flujo-de-Datos-pt) · [Italiano](Arquitectura-y-Flujo-de-Datos-it) · [Polski](Arquitectura-y-Flujo-de-Datos-pl) · [Русский](Arquitectura-y-Flujo-de-Datos-ru) · [中文](Arquitectura-y-Flujo-de-Datos-zh) · [العربية](Arquitectura-y-Flujo-de-Datos-ar) · [Ελληνικά](Arquitectura-y-Flujo-de-Datos-el) · [Svenska](Arquitectura-y-Flujo-de-Datos-sv)

> **Обновленный v2.2.10 (2026-12-18):** `snort-notify.ps1` Fail-closed via Tor, Failsecure with actual tolerated UDP probe (6,5 с + повторные попытки), 55 Snort rules, mutex watch dog / `Snort_Health` Углубленная защита с проверкой SHA-256 на установщике. [Языки](Idiomas-ru) [Изменить](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


В разделе подробно описывается жизненный цикл DNS-консультации и то, как сетевые пакеты пересекают защитные слои крепости.

---

## 🔄 A DNS запрашивает жизненный цикл

```mermaid
sequenceDiagram
    autonumber
    participant App as 💻 Приложение / браузер
    participant AGH as 🛡️ AdGuard Home (127.0.0.1:53)
    participant Cache as ⚡ Оптимистичный кэш RAM
    participant AI as 🤖 ИИ-страж (Gemini через Tor)
    participant Bridge as 🔐 Мост DoH/Tor (:5336 / Unbound :5335)
    participant TorSocks as 🧅 Tor SOCKS5 (127.0.0.1:9050)
    participant TorDNS as 🧅 Tor DNSPort (127.0.0.1:5350)
    participant GDPI as ⚡ GoodbyeDPI (WinDivert64.sys)
    participant Snort as 🔎 Snort 2.9.x IDS (Npcap)
    participant TorExit as 🌐 Выходные узлы Tor
    participant Upstream as 🌍 Нейтральный DoH (Quad9 / Cloudflare)

    App->>AGH: UDP DNS-запрос (напр. github.com или service.onion)
    alt Домен .onion (скрытая служба Dark Web)
        AGH->>TorDNS: Направляет запрос на 127.0.0.1:5350
        TorDNS-->>AGH: Возвращает синтетический виртуальный IP (10.192.0.0/10)
        AGH-->>App: Возвращает сопоставленный виртуальный IP для анонимного просмотра
    else Домен в кэше RAM
        AGH->>Cache: Поиск в памяти
        Cache-->>AGH: Корректная запись A/HTTPS
        AGH-->>App: Мгновенный ответ (0 мс)
        Note over AGH,Upstream: Если TTL истёк, обновляет в фоне через Tor
    else Новый домен (нет в кэше)
        AGH->>AI: Эвристическая проверка и фильтрация по чёрным спискам
        alt Вредоносный / DGA / телеметрический домен
            AGH-->>App: NXDOMAIN / 0.0.0.0 (Заблокировано)
        else Легитимный домен
            AGH->>Bridge: Локальный DoH-запрос или рекурсивный Unbound (:5335)
            Bridge->>TorSocks: EDNS0 Padding RFC 8467 + IsolateSOCKSAuth
            TorSocks->>GDPI: Локальный TCP-поток к охранным узлам Tor
            GDPI->>TorExit: Обход DPI в ядре (фрагментация SNI / TCP)
            TorExit->>Upstream: Передаёт шифрованный DoH-запрос
            Upstream-->>TorExit: DoH-ответ с подписью DNSSEC
            TorExit-->>TorSocks: Возврат через цепочку из 3 прыжков
            TorSocks-->>Bridge: Проверенный ответ
            Bridge-->>AGH: Возвращает чистый ответ
            AGH->>Cache: Сохраняет в RAM (32 МБ / оптимистичный TTL)
            AGH-->>App: Передаёт проверенный IP-адрес устройству
        end
    end

    Note over GDPI,Snort: Пассивный уровень Npcap (без влияния на WinDivert и порт 53)
    Snort-->>Snort: Обнаруживает сканирование Nmap, SSH/RDP, WPAD и утечки :53/:853
    Snort->>TorSocks: Отправляет очищенные DPAPI-уведомления ntfy (snort-notify.ps1)
```

---

## Оборонительные и целеуказательные мысы 🛡️

### 1. Локальный приемный блок (Socket Binding Explicit)
* **Сокеты:** `127.0.0.1:53` и `::1:53` (UDP и TCP) плюс локальный IPv4 активного интерфейса.
* **Milling EDNS Customer Subnet (ECS):** Roast Fitted (`edns_client_subnet.enabled: false`). Никакие данные о географическом местоположении или подсети клиента не вводятся в консультацию.
* Блокада **AAAA:** предотвращает утечку трафика через незашифрованные туннели IPv6.
* **Динамическая синхронизация сети:** Watchdog автоматически обнаруживает изменения IP в WiFi или DHCP и перенастраивает порты связи для обеспечения непрерывной доступности.

### 2. Эвристический и инспекционный уровень ИА (`ai_dns_guard.js`)
* Мониторинг в режиме реального времени с использованием `ai_dns_guard.js`.
* Временный анализ дисперсии для обнаружения троянских маяков (C2 Beatoning).
* Обнаружение энтропии в зарегистрированном домене (*Apex Domain*) для нейтрализации DGA без ложноположительных результатов на облачных платформах.
* Проверка контекста с помощью телефонных звонков в Google Gemini API, маршрутизируемых Tor SOCKS5 (`AI_USE_TOR=1`, *,*).

### 3. Уровень уклонения ядра (GoodbyeDPI)
* Используя драйвер `WinDivert.sys`, выберите исходящие пакеты TCP в *Guard Nodes* (*Server Name*).
* Пассивные системы цензуры IPS не могут восстановить фрагментированный пакет и разрешить соединение.

### 4. Заполнение, уклонение и анонимный транспортный уровень (`doh-tor-bridge.js`, Unbound и Tor)
* Любой восходящий запрос проходит по умолчанию через локальный мост **DoH / Tor (`127.0.0.1:5336`)**на `socks5://127.0.0.1:9050`, без уникального `User-Agent`, с**EDNS0, колеблющимся RFC 8467**(128 байт-блоков) и вращением учетных данных SOCKS5 каждые 10 минут (`IsolateSOCKSAuth`). По желанию, профиль `privacy` делегирует курорт**Unbound (`127.0.0.1:5335`)**.
* Аутентификация **Flow and Control Isolation:** с `IsolateDestAddr IsolateDestPort` и `CookieAuthentication 1` в `ControlPort 9051`, каждый решатель DoH использует независимую схему Tor, и местные консультации по мониторингу ограничены.
* **Решение о скрытых услугах:** Запросы для `.onion` домены перенаправляются на `127.0.0.1:5350`где Tor динамически генерирует виртуальное IP-картирование `10.192.0.0/10` с подсетью с `AutomapHostsOnResolve 1`.
* **Нулевой диск пишет:** The `AvoidDiskWrites 1` Директива не позволяет Tor регистрировать активность диска, максимизируя сопротивление судебно-медицинскому анализу.

### 5. Пригодный и безопасный push cape (`Snort 2.9.x Win64`)
* Сервис NSSM `SnortIDS` с пассивным режимом и с **Npcap** (`checksum_mode: none`) и с `WinDivert64.sys` без вмешательства в порт `53`.
* Evalúa **55 местных правил** (`config/local.rules`, `SID 1000001` – `1000112`): мониторинг доменов, ICMP LAN pings, Nmap-сканирования, SSH `:22` RDP `:3389` DNS утечка `:53`/DoT `:853`, mDNS/LLMNR/NBT-NS и атаки WPAD.
* `scripts/snort-notify.ps1` отслеживает `C:\Snort\log\alert.ids` под учетной записью `SERVICIO LOCAL` (`S-1-5-19`), показывает высокий уровень энтропии URL / тема `ntfy` с **DPAPI (`LocalMachine`)**, внутренние ips и выдает уведомления с ограничением скорости через Tor SOCKS5.

### 6. Антитамперинг, сторожевой плащ и анализатор (`v2.2.x`)
* **Секретный DPAPI и многообразие: Цифра** `protect-env-secrets.ps1` показывает, что чувствительные ключи `config/.env` `integrity-check.ps1` проверяют подписи SHA-256 и Authenticode.
* **Многоуровневый мониторинг:** `watchdog.ps1`, `watchdog-guard.ps1` и `fortress-analyzer.ps1` (1-минутный цикл с автоматической ротацией и проверкой `SnortIDS` + `alert.ids`).
* **Anti-bypass WFP/Firewall: Явная блокада** DoT (`853/TCP`), DoQ (`853/UDP`), mDNS (`5353`) и публичных Ips DoH (`443`), согласованная с Linux `nftables-fortress.sh`.

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
