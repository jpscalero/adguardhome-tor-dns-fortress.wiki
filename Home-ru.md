# 🛡️ Добро пожаловать в крепость конфиденциальности AdGuard Home Wiki + Tor DNS

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Документированная версия: v2.2.10 (2026-12-18)** · [Языки](Idiomas-ru) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Руководство по установке](Guia-de-Instalacion-ru)

Добро пожаловать в официальную и полную документацию проекта **`adguardhome-tor-dns-fortress`**, архитектуры с высокой конфиденциальностью, неуловимостью цензуры, смягчением последствий утечки и периметральным экранированием для рабочих станций и сетей Windows 11 и 10.

---

## Тематический индекс 📚

### 📖 [Мастер-руководство по крепости (wiki-adcare)](wiki-adguard-ru)
Основной энциклопедический документ, который объединяется в единую статью: философия проектирования, модель угроз, топологические диаграммы, математические формулы обнаружения DGA, оптимизация кэша, матрица установки и мониторинга.

---

### Архитектура и безопасность 🏛️
* **[Архитектура и поток данных](Arquitectura-y-Flujo-de-Datos-ru):** Временная схема последовательности (русалка) с пакетным путем от приложения к DoH / Мост Тор, Unbound Рекурсивная и пассивная фазы Snort ids.
* **[Snort 2.9.x IDS Native для Windows 11](Snort-IDS-Nativo-Windows-11-ru):** Пассивная интеграция с **Npcap** сосуществование с `WinDivert` (GoodbyeDPI), 55 местных правил (`config/local.rules`), `ntfy` DPAPI Оповещения через Tor и чистая реверсия`revert_snort.ps1`).
* **[Риптография DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru): Криптографическая цепочка доверия** (KSK, ZSK, RRSIG) и нейтрализация коммерческого угона несуществующих доменов провайдерами.
* Решение **[Final Port 53 для Windows 11](Solucion-Puerto-53-Windows-11-ru)** - низкоуровневая судебно-медицинская процедура и обратная инженерия `ipnathlp.dll` для разрешения угона `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Интеллект и фильтрация
* **[Sentinel AI и Seat Traffic](Centinela-AI-y-Trafico-Senuelo-ru):** Математическое объяснение расчета энтропии Шеннона для вредоносного ПО DGA и шумовой системы DIY с динамическим джиттером (20-55).
* **[Черные списки и](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) Угрозы кормов:** Active Filter Directory, AdGuard Home расширенный синтаксис правил и подписка на интеллектуальные каналы (URLhaus, ThreatFox).

---

### Развертывание и укрепление 🚀
* **[Руководство по быстрой установке (1 клик)](Guia-de-Instalacion-ru):** Развертывание 1-Click with **`INSTALAR-TODO.cmd`** (SHA-256) Authenticode проверить, AdGuard Home Помощь без браузера и паролей в командной строке, DNS-профили, дополнительный Snort и 28 контрольный пакет.
* **[Закаливание моряков и](Hardening-Navegadores-y-Sistemas-ru) Системы:** Оптимальная конфигурация Brave, Chrome, Edge и Firefox Encrypted Client Hello (ECH) LLMNRNetBIOS и WPAD С Windows.
* **[Интеграция в маршрутизатор и](Integracion-en-Router-y-Dispositivos-Moviles-ru) Мобильные устройства:** Как защитить всю домашнюю сеть (умные телевизоры, консоли, Android mobile и iOS) и конфигурацию мобильного туннеля с помощью WireGuard / Tailscale

---

### 📊 Операции и метрика
* **[Контрольные показатели и](Benchmarks-y-Pruebas-de-Rendimiento-ru) Латентный тест:** Эмпирические измерения времени отклика (0 мс в кэше ОЗУ), влияние на память (< 180 МБ для всего набора) и автоматический скрипт входа в систему.
* **[Операционное и аварийное восстановление](Runbook-de-Operaciones-y-Disaster-Recovery-ru): Стандартные операционные процедуры** (SOP), обновление без данных, ротация схемы Tor и сценарии восстановления инцидентов.
* **[Университетские сети, VPN и](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) Соединение кортесов:** Полная диагностика кампуса*эдурома*), закрытые порталы, VPN *Сплит-ДНС* / *Переключатель убийств* Крепость DNS и другие интернет-разрезы.
* **[Нулевая вера (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-ru):** 8 внешние и деструктивные эмпирические тесты`8.8.8.8` / `853`, `dnssec-failed.org`Тор, `alert.ids`, `Stop-Service` Сторожевой пёс, SHA-256), чтобы проверить, что ничего не смоделировано.

---

## Ссылки ⚡ и внешние ресурсы
* Репозиторий 📂 [в GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Комплект для живой диагностики (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Авторский профиль (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (закрытие аудита)

* **Credentials Assistant:** `asistente-adguard.ps1` записывает фактический пароль панели (`$panelSecret`) в `PANEL-CREDENCIALES.txt` после экранирования ACL, очищает переменную памяти и проверяет `$LASTEXITCODE`.
* **ACL не удалось закрыть в уведомлениях:** `snort-notify.ps1` создает пустой `.curlcfg`, применяя `icacls` с действительными ASids (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), проверяет `$LASTEXITCODE` и только после этого пишет учетные данные. Если вы пропустили возвращение `acl-failed-<código>`
* **Паритет и уборка в `C:\Snort`:** EOL CRLF установлен на `.gitattributes`, идентичные хэши SHA-256 на 9 общих файлах, `VER_SNORT.exe` (без знака) удалены и поддерживаются, а `AdGuardHome.exe` v1.0.2 подписан документированными против pin v1.0.0.
* **UX и Lint:** `test_fortress.ps1` добавляет `-Pause` и интерактивную паузу lint / PSSA исключают блоки `.git`, `node_modules` и `dist` `tools/check-i18n.py`, требуют четности ≥ 80% секций и текущей версии. Полный перевод на 12 языков репозитория и вики.

### v2.2.9 - унаследованная основа (предыдущий аудит)

* **Закрытая конфиденциальность:** `snort-notify.ps1` не имеет бесшумного Fallback к `https-direct` с Active Tor. Только с `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Пенсионные опрокидывания, учетные данные ротационных SOCKS, обратная связь 60 с и всегда зарегистрированный `[WARN]`.
* **Controlled Installer:** `descargar-componentes.ps1` исправляет версию и SHA-256 (AdGuard Home v1.0.0, Tor 16.0.4, GoodbyeDPI 0.2.2) и Authenticode, действительные от `AdGuardHome.exe` Abort с кодом 1, если что-то не совпадает.
* Защищенные секреты **: Пароли** по эфемерному файлу с эксклюзивным ACL и мгновенным ACL с `PANEL-CREDENCIALES.txt` и `.env` без `-SkipEnvAcl`.
* **Ненадежная толерантность:** фактический зонд UDP DNS с `TimeoutMs=6500`, повторные попытки и проверка обслуживания / SOCKS 9050 перед включением аварийной ситуации.
* Унифицированный **Snort: Настроенные правила** 55 (`1000103` и `1000110` - `1000112` rev.2), вращение журнала NSSM, mutex watch dog / `Snort_Health`, `verify_snort.ps1` и `snort-manager.ps1` выровнены с `jpscalero/snort-fortress` v1.1.1.1.g.
* **Качество и 12 языков:** CI с универсальной блокировкой BOM, PSSA, валидатором версий, ссылками и i18N. документация на 12 языках в репозитории и обложка по языку в этой Вики (языки [](Idiomas-ru)).
