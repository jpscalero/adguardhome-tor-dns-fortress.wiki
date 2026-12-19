# 🌐 Advanced Navigation Hardening и операционная система

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Updated v2.2.10 (2026-12-18):** Проверяется сеть хоста Hardening: `EnableMulticast=0` (LLMNR), `AutoDetect=0`/WPAD и `NetbiosOptions=2` в активных адаптерах; Snort оповещает `1000060` - `1000062` / `1000070` поступают из синтетических `verify_snort.ps1` и mDNS из другого оборудования LAN, они показаны нескрытыми и имеют фильтр `threshold.conf` (300 с / 120 с). Языки [Языки](Idiomas-ru) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Для архитектуры DNS, такой как **AdGuard Home + Tor** для достижения максимального потенциала конфиденциальности и безопасности, местные клиенты (операционная система и веб-браузеры) должны быть правильно настроены, чтобы избежать вторичных каналов выхода (побочные каналы *утечка*).

---

## 1. Удаление фанатов в Windows на системном уровне

По умолчанию Windows включает в себя устаревшие протоколы разрешения имен, разработанные для локальных офисных сетей в 1990-х годах. Эти протоколы могут фильтровать запросы за пределами локального туннеля DNS:

### А. LLMNR деактивация (Link-Local Multiast Name Resolution)
LLMNR является критическим вектором отравления в локальных сетях (*-тип атаки Responder*/NetNTLM хэш-захват).
Откройте PowerShell в качестве администратора и запустите:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### Б. Деактивация NetBIOS на TCP/IP
NetBIOS передает периодические (*транслирует*) передачи, которые сообщают название оборудования и внутренние домены.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### Окончательная нейтрализация WPAD (Web Proxy Auto- Discovery)
WPAD активно ищет хост `wpad.<tudominio>` для загрузки прокси-сосен. Если злоумышленник или ваш IPS введут реестр WPAD, вы можете перенаправить весь свой веб-трафик.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### Ди. Purgado de Caché del Resolvador Stub de Windows
Чтобы гарантировать, что Windows не будет повторно использовать старый маршрутизатор или ISP-ответы:
```powershell
Clear-DnsClientCache
```

---

## 2. Закаливание для Chromium Navigation (Brave, Google Chrome, Microsoft Edge)

Браузеры на основе хрома имеют расширенную асинхронную сеть (`BuiltInDnsClient`) для координации с локальной крепостью.

### А. Безопасная оптимальная настройка DNS в браузере
* Перейти к:  **конфигурация**`brave://settings/security` или `chrome://settings/security`).
* В разделе **используйте DNS Secure**:
  * **Рекомендуемый вариант:**Выберите**«с вашим текущим поставщиком услуг»**.
*Почему?*, который делегирует разрешение операционной системе (`127.0.0.1:53`), используя AdGuard Home, оптимистичную оперативную память (0 мс), туннель Tor и AI Sentinel.
  * **EVITAR:** вручную настраивает `https://127.0.0.1/dns-query` в браузере, если не был выдан и импортирован локальный SSL-сертификат с расширением SAN, характерным для IP-адреса `127.0.0.1`. Сложите DoH в числовой IP без заверения SAN, чтобы вызвать блокаду `DNS_PROBE_POSSIBLE`.

### Б. Зашифровать клиент Hello (ECH)
ECH шифрует имя домена (SNI) во время начального *рукопожатия* TLS 1.3, не позволяя посредникам в физической сети узнать, к какому серверу вы подключаетесь.
* Чтобы проверить, есть ли у вашего браузера активный ECH: Перейдите в `https://crypto.cloudflare.com/cdn-cgi/trace` и получите линию `sni=encrypted`.
* В крепости AdGuard Home разрешает и доставляет DNS **Type 65 (HTTPS / SVCB)**, необходимый для переговоров ECH без вмешательства в шифрование.

### C WebRTC Fugas Mitigation (IP-утечка)
WebRTC может попытаться пропустить прокси и туннели, отправив пакеты STON / TURN на UDP.
В храбром:
* Перейти к: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Выберите: **«Отключить UDP без прокси»** (*Unable non-proxy UDP*).

---

## 3. Обсуждение Mozilla Firefox

Firefox использует независимую сеть (Necko) с расширенными возможностями безопасности, доступными в `about:config`:

| Параметры `about:config` | Рекомендуемая стоимость | Цель |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (инвалид) или `5` (по умолчанию) | Он использует локальный системный решатель (`127.0.0.1:53`), управляемый AdGuard Home + Tor, вместо делегирования в CloudFlare / NextDNS от Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Включение шифрования SNI с использованием зашифрованного клиента Hello на TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Это позволяет использовать DNS HTTPS журналы для ускорения HTTP / 3 и ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Он блокирует список локальных сетевых интерфейсов через WebRTC. |
| `network.prefetch-next` | `false` | Удалить предсказательную предустановку нежелательных ссылок. |
| `network.dns.disablePrefetch` | `true` | Не позволяйте Firefox решать доменные имена до того, как пользователи нажмут. |

---

## 4. Автоматизация и пассивный аудит (Snort IDS)

Установщик форта автоматизирует все эти меры без применения ручных изменений по одному:

* `scripts\harden-network-protocols.ps1`: отключает **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) и **SMBv1** на всех активных интерфейсах.
* `scripts\harden-browser-doh.ps1`: блокирует встроенный DoH в **Chrome**, **Edge** и **Brave** политиками реестра, чтобы предотвратить обход AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: нормализует *fingerprinting*, телеметрию и политики изоляции в браузерах.
* **пассивный сетевой аудит с использованием идентификаторов Snort 2.9.x`config/local.rules`):** Даже если хозяин имеет LLMNR / NBT-NS / WPAD отключены, другие устройства LAN могут `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`или `wpad` Снорт записывает эти события на `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) подтвердить в режиме реального времени, что в локальной сети отсутствуют утечки или активные суплантации.

Если вы предпочитаете повторно использовать только ужесточение протоколов Windows от PowerShell в качестве Администратора:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
