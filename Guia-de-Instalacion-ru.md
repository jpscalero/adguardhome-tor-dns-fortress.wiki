# Руководство по быстрой установке 🚀 (1 клик)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Обновлено для **v2.2.10** · [Языки](Idiomas-ru) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

В этом руководстве описывается процедура развертывания крепости DNS на станции Windows 11 или Windows 10 с нуля.

---

## 📋 Предыдущие требования

1. **Операционная система:** Windows 11 или 10 (64 бит).
2. **PowerShell:** версии 5.1 (Windows) или PowerShell 7+.
3. **Рекомендуется базовое программное обеспечение:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases): Экстракт** в `C:\AdGuardHome` (автоматически загружается и проверяется (SHA-256 + Authenticode) `INSTALAR-TODO.cmd`, если отсутствует).
   * **[Tor Экспертная группа](https://www.torproject.org/download/tor/):** для установки в качестве сервиса (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** для установки в качестве сервиса (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** для моста DoH / Tor (`5336`), Rye AI и Fancy Traffic.
   *  **Необязательно (пассивные идентификаторы):** **[Npcap](https://npcap.com/)** (с) *Поддержка Loopback*) + **Snort 2.9.x Win64** в `C:\Snort` активировать локальную сеть и утечку [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-ru).

---

## Автоматическая установка ⚡

### Вариант А - Установка на этапе (Новое оборудование, рекомендовано v2.2.10)
Дважды щёлкните **`INSTALAR-TODO.cmd`** в корне репозитория: он повышает привилегии, загружает **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** и **GoodbyeDPI 0.2.2** с проверенными **закреплённым SHA-256 и Authenticode** (прерывается с кодом 1 при несовпадении), завершает мастер AdGuard Home через API без открытия браузера и без передачи паролей через командную строку (временный файл с ACL `SYSTEM`/`Administradores`), применяет крепость и проверяет результат. Snort необязателен, и вопрос о нём задаётся в конце.

> Новости безопасности **v2.2.10:** `asistente-adguard.ps1` записывает фактический пароль (`$panelSecret`) в `PANEL-CREDENCIALES.txt` с бронированным ACL и удаляет переменную памяти. `snort-notify.ps1` создает пустые `.curlcfg`, Valids ACL с реальными ASI и `$LASTEXITCODE` и только после этого пишет учетные данные. Hashes SHA-256 идентичная репо ↔ `C:\Snort` (CRLF) и `VER_SNORT.exe` без отозванного знака `failsafe-dns.ps1` использует фактический зонд UDP с 6,5 с тайм-аутом и повторными попытками `test_fortress.ps1` поддерживает `-Pause` Многообразие SHA-256 восстанавливается в конце. Руководство с `INSTALAR.cmd` остается доступным в качестве опции B.

### Опция B - продвинутый PowerShell (ручная установка)
1. Откройте **PowerShell как Администратор** (справа нажмите Домой > меню) *Терминал (Администратор)* или *Windows PowerShell (Администратор)*.
2. Клон официального хранилища:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Запустите скрипт установщика (добавьте `-IncludeSnort`, если у вас есть Npcap / Snort, и вы хотите интегрировать идентификаторы в один проход):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Сценарий будет автоматически заботиться о:
* Применить исправление регистрации `IcsDnsEnabled` к порту 53 (без изменения `ServiceDll`).
* Вылет `AdGuardHome.template.yaml`, DoH/Tor Bridge (`5336`), Rye AI, Decoy, Watchdog и `fortress-analyzer.ps1`.
* Настройте все активные адаптеры non-loopback для таргетинга `127.0.0.1` (`::1` только при активации IPv6) и ужесточите протоколы (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Чтобы узнать секреты `config\.env` с **DPAPI** (`protect-env-secrets.ps1`), экранированные ACL/SHA-256 (`protect-fortress.ps1`) и применять правила противоутечки брандмауэра (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Для создания плановых задач (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, opt-in ротация) и опционально интегрировать **Snort ids** (`scripts\setup-snort.ps1`).
* Для запуска набора диагностики `test_fortress.ps1` (проверка **28**).

### Вариант C - Добавить или обновить Snort 2.9.x IDS (55 правил) самостоятельно
Если Крепость уже установлена и вы хотите добавить пассивный плащ:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 Государственный контроль

* **Полная крепость DNS (28/28 чеков):**двойной щелчок**`COMPROBAR.cmd`** или бежать:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
*  **Snort 2.9.x IDS + крепость 1 клик:**Двойной щелчок**`COMPROBAR_SNORT.cmd`** (или) `GESTOR_SNORT.cmd` 12 вариантов управления) или запустить:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Если все тесты помечают `OK`, ваше оборудование на 100% бронировано. Чтобы обратить вспять только Snort, не касаясь AdGuard, Tor и GoodbyeDPI, запустите `.\revert_snort.ps1`.
