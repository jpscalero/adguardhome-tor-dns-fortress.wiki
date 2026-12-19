# 🎯 Negra Lists and Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Обновленный v2.2.10 (2026-12-18):** Обновленная документация по адресу v2.2.10 и охват на 12 языках Правила расширенного Snort (55) усиливают обнаружение загрузок и C2. [Языки](Idiomas-ru) [Изменить](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Форт включает в себя изогнутый выбор блочных фильтров, сочетающих в себе защиту от навязчивой рекламы, биометрических трекеров/телеметрии и, в основном, **Active Threat Intelligence Fees** (вредоносное ПО, фининг, ботнеты C2).

---

## 📋 1. Справочник списков, интегрированных в плантацию

| Список / Feed | Поставщик / Maintainer | Подход к безопасности | Количество Aprox. и бюджетные вопросы |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS фильтр** | Команда AdGuard | Реклама, телеметрические баннеры и глобальная веб-аналитика. | ~60.000 |
| **Обсуждение AdWay Default Blocklist** | Открытый исходный код сообщества | Рекламные и телеметрические домены, характерные для мобильных и прикладных экосистем. | ~15.000 |
| Блок-лист **OISD Small**| Стефан Шилдерс (OISD) | Уходящий список с**ноль ложный** положительный. Он блокирует маршрут без нарушения законной навигации. | ~45.000 |
| **- большой блок-лист** | дребедень | Комплексная консолидация метрических, телеметрических и инвазивных рекламных серверов. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Адреса и домены с подтвержденной активностью распространения эксплойтов и троянов. | ~1.500 |
| **Фишинговая армия** | Проект Phying Army | Активные кампании с кредитной кражей, банковским саплантацией и банковским вредоносным ПО. | ~35.000 |
| **сканирует блок-лист** | Одуванчик Спрут | Мошенничество с технической поддержкой, нелегитимные генераторы и мошеннические порталы. | ~12.000 |
| **WindowsSpyBlocker (Правила шпионажа)** | Сумасшедший | Телеметрия, фоновая диагностика и диагностические серверы от Microsoft Windows. | ~800 |

---

## 🛠️ 2. Оригинальное название: AdGuard Home Advanced Filtering Syntax Guide

Вы можете добавить пользовательские правила в `C:\AdGuardHome\AdGuardHome.yaml` в разделе `user_rules:` или непосредственно в веб-интерфейс (`Filtros` > `Reglas personalizadas`):

### А. Базовая блокада доменов и поддоменов
```adblock
||tracker.ejemplo.com^
```
* Он блокирует `tracker.ejemplo.com` и любой поддомен как `sub.tracker.ejemplo.com`.
* Персонаж `^` выступает в качестве конечного имени или разграничителя портов.

### Б. Переписать на NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Возвращает стандартный код «Несуществующего домена», а не отвечает `0.0.0.0`. Идеально подходит для канарейки DoH (как в Firefox) для форсирования системы DNS.

### C Полная блокада TLDS (отрицание)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Отрицает разрешение любого домена под новыми доменами высокого уровня (TLD), часто используемыми для сопоставления с прилагаемыми архивами.

### Ди. Исключение и белый список (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* Префикс `@@` определяет правило исключения.
* Модификатор `$important` дает высокий приоритет правилу и игнорирует любой черный список сообщества, который по ошибке включает домен.

### Е. Скрытая блокировка разрешения (Частный родственник Apple / маска iCloud)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Он не позволяет устройствам Apple в сети вести трафик на прокси iCloud, обеспечивая прохождение всех запросов через мониторинг и шифрование крепости.

---

## 🌐 3. Интеграция кормов для киберинтеллекта в реальном времени

Для корпоративных или высокозащищенных сред вы можете подписаться на AdGuard Home на динамические каналы с открытыми угрозами:

### Рекомендуемые корма:
1. **URLhaus (Abuse.ch):**
Активное распространение вредоносных программ и вредоносных URL-адресов загрузки:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**
IoC и ботнеты:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (обмен открытыми угрозами)**
Экспорт импульсов угроз в формате списка хостов.

### Как их добавить:
1. Введите панель AdGuard Home в `http://127.0.0.1`.
2. Перейдите в **Фильтры** > **DNS-блок-листы**.
3. Нажмите **Добавить**>**Добавить пользовательский список**.
4. Введите имя и URL канала. AdGuard Home автоматически загружает и компилирует список в память оперативной памяти и обновляет его через запланированные промежутки времени.

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
