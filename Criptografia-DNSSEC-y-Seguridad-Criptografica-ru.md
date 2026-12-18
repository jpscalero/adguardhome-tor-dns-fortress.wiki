# 🔒 Riptography DNSSEC и Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Обновленный v2.2.10 (2026-12-18):** Криптографический мониторинг установщика (SHA-256) Authenticode `AdGuardHome.exe`), SHA-256 многообразие целостности 49 файлов в `C:\AdGuardHome` и DPAPI поколение ntfy Тема. [Языки](Idiomas-ru) [Изменить](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


В архитектуре крепости шифрование транспортного канала (DoH о Tor) разрешает **конфиденциальность** и **анонимность** но аутентичность **информация** у его источника.

Чтобы гарантировать, что никто не сможет изменить ответ DNS, система реализует **DNSSEC (расширение систем безопасности доменных имен)** и **Bugus NXDOMAIN** Модуль обнаружения.

---

## 1. Криптографическая цепочка доверия DNSSEC

DNSSEC добавляет цифровые подписи в реестры DNS на основе асимметричной криптографии ключей (ECDSA / RSA-SHA256).

```mermaid
graph TD
    Root["🔑 Zona Raíz (.)<br/>Clave KSK Raíz (ICANN)"] -->|Firma DS| TLD["🔑 Zona TLD (.org / .com)<br/>Clave ZSK / KSK de Zona"]
    TLD -->|Firma DS| Domain["🔑 Zona de Dominio (github.com)<br/>Clave Pública del Dominio"]
    Domain -->|Firma RRSIG| Record["📄 Registros A / AAAA / HTTPS<br/>(Datos Verificados)"]
    
    subgraph ValidacionLocal ["🛡️ Validación Criptográfica en AdGuard Home"]
        Record -.->|Comprobación RRSIG| Validator["Cálculo Criptográfico Local<br/>(enable_dnssec: true)"]
        Validator -->|Firma Válida| Trust["✅ Auténtico y No Modificado"]
        Validator -->|Firma Inválida / Tamper| Drop["🚨 SERVFAIL (Ataque Bloqueado)"]
    end
```

### Вовлеченные записи
1. **RRSIG (Ресурсная запись):** Содержит вычисленную цифровую подпись на наборе журналов (RRset) с использованием закрытого ключа области.
2. **DNSKEY:** содержит открытый ключ, используемый AdGuard Home для проверки подписи `RRSIG`.
3.  **DS (подписывающий делегацию):** The *хэш* криптографический ключ `DNSKEY` опубликовано в районе отца (например, в `.com` для домена `ejemplo.com`), создание непрерывной цепи вплоть до корневого ключа ICANN.
4. **NSEC/NSEC3 (Next Secure Record):** Криптографическая демонстрация того, что **домена не существует**, не позволяя посредникам придумывать ответы или отменять законные домены.

---

## 2. Угрозы, смягченные DNSSEC в форте

| Атака на Митигадо | Механизм атаки | Как растягивается DNSSEC |
| :--- | :--- | :--- |
| **Каше (атака Камински)** | Впрыскивание поддельных пакетов UDP с дистифицированными идентификаторами транзакций для связи скамейки со вредоносным IP. | У злоумышленника нет закрытого ключа для создания математически последовательного реестра `RRSIG`. AdGuard Home отвергает коррупционную реакцию. |
| **Похищение BGP (BGP Hijacking)** | Объявление мошеннических маршрутов вредоносной AS для перехвата трафика на публичные DNS-серверы. | Даже если трафик попадает на DNS-сервер, любой измененный ответ не будет иметь действительной подписи и будет отклонен. |
| **выходит на пенсию по доменам от IAPA** | Операторы, которые перенаправляют цензурированные сайты в правительственные ворота блокады. | Подпись легитимного сайта не будет соответствовать IP-адресу блокирующего портала IAPA, что приведет к немедленному отказу. |

---

## 3. Защита от похищений «Bogus NXDOMAIN»

### Практика злоупотребления IAPA
Когда пользователь вводит несуществующий домен (например, `web-que-no-existe-12345.com`, стандарт DNS, предназначен для возврата кода ответа **`NXDOMAIN`** (Несуществующий домен).

Тем не менее, многие интернет-провайдеры (Movistar / Telefónica, Vodafone, Orange, Comcast и Verizon) перехватывают запросы, которые должны быть возвращены. `NXDOMAIN` и ответили на него **поддельный IP адрес** С собственными рекламными серверами:
* Перенаправьте браузер на порталы с рекламой, спонсируемыми ссылками и пикселями отслеживания.
* Разбивайте приложения, которые зависят от получения законного `NXDOMAIN` для проверки имен или обнаружения доступности услуг.

### Список NXDOMAIN в `AdGuardHome.yaml`
В форте мы установили директиву `bogus_nxdomain` с наиболее распространенными угоняющими фотографиями:

```yaml
dns:
  bogus_nxdomain:
    - 92.242.140.21       # Barefruit ISP Hijack
    - 92.242.132.16       # Barefruit ISP Hijack
    - 92.242.132.24       # Barefruit ISP Hijack
    - 212.166.190.241     # Telefónica / Movistar España DNS Redirector
    - 212.166.190.242     # Telefónica / Movistar España DNS Redirector
    - 80.58.61.250        # Terra Networks / Telefónica Ads
    - 80.58.61.254        # Terra Networks / Telefónica Ads
    - 62.36.225.150       # Vodafone España Redirector
    - 146.112.61.106      # OpenDNS Block/Search Guide
    - 8.15.7.117          # Level 3 Search Hijack
    - 8.15.7.118          # Level 3 Search Hijack
    - 63.251.179.17       # Qwest / CenturyLink Hijack
```

**Механизм действия:** Если какой-либо вышестоящий сервер возвращает IP-адрес, указанный в `bogus_nxdomain`, AdGuard Home обнаруживает коммерческий угон, отбрасывает IP и дает клиенту четкий стандарт `NXDOMAIN` Код.

---

## 4. Матрица сравнения конфиденциальности

| Протокол | Заполнение в транзите | Аутентичность данных | IP прячется в растворителе | Ирригация ПИС в ИПС |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ | ❌ | ❌ No (IP для IPS и сервера) | ❌ Нула |
| **DNS-over-TLSDoT 853)** | ✅ TLS | ⚠️, если есть DNSSEC | ❌ No (IP для сервера) | ⚠️ Poor (порт 853 легко блокируется) |
| **DNS-Over-HTTPSDoH 443)**| ✅ TLS | ⚠️, если есть DNSSEC | ❌ No (IP для сервера) | 🟡 Media (в сочетании с 443 веб-трафиком) |
| **ФорталезаDoH + Тор + DNSSEC + ВВПI** | ✅ TLS + Tor | ✅ **Рипография DNSSEC** | ✅ **100% Anonymous (Tor Departure Node IP)** | ✅ **МаксимальноWinDivert Фрагментация TCP** |

---
*Обновленная документация по адресу v2.2.10 Check [Языки](Idiomas-ru) для 12 ворот и переведенных документов хранилища.*
