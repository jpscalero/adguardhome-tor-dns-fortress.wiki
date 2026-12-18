# 🔒 Riptography DNSSEC and Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** monitoring kryptograficzny instalatora (SHA- 256 i Authenticode `AdGuardHome.exe`), kolektor integralności SHA- 256 zawierający 49 plików w `C:\AdGuardHome` i DPAPI generacji tematu ntfy. [Języki](Idiomas-pl) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


W architekturze twierdzy, szyfrowanie kanału transportowego (DoH o Tor) rozwiązuje **poufność** i **anonimowość** ale **autentyczność** informacje u źródła.

Aby zapewnić, że nikt nie może sfałszować odpowiedzi DNS, system implementuje **DNSSEC (Domain Name System Security Extensions)** i moduł wykrywania **Bugus NXDOMAIN**.

---

## 1. DNSSEC Kryptograficzny łańcuch zaufania

DNSSEC dodaje do rejestrów DNS podpisy cyfrowe oparte na asymetrycznej kryptografii klucza (ECDSA / RSA- SHA256).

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

### Zaangażowane rekordy
1. **RRSIG (Podpis rejestru zasobów):** zawiera cyfrową sygnaturę na zestawie dzienników (RRset) przy użyciu klucza prywatnego obszaru.
2. **/** zawiera klucz publiczny używany przez AdGuard Home w celu zatwierdzenia `RRSIG` podpis.
3.  **DS (podpis delegacji):** W *Hash* klucz kryptograficzny `DNSKEY` opublikowane w obszarze ojca (e. "Oprogramowanie" specjalnie zaprojektowane lub zmodyfikowane do "użytkowania" urządzeń wyszczególnionych w pozycji 1C001.b.2. w `.com` dla domeny `ejemplo.com`), tworząc nieprzerwany łańcuch aż do klucza głównego ICANN.
4. **NSEC / NSEC3 (Next Secure Record):** Intruz kryptograficzna demonstracja, że **domena nie istnieje**, uniemożliwiając pośrednikom wynalezienie odpowiedzi lub zniesienie legalnych dziedzin.

---

## 2. Zagrożenia DNSSEC w forcie

| Mitigado Attack | Mechanizm ataku | Jak DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (Kaminsky Attack)** | Wtrysk podrobionych pakietów UDP z wydzielonymi identyfikatorami transakcji w celu powiązania ławki z złośliwym IP. | Atakujący nie ma prywatnego klucza do generowania matematycznie spójnego rejestru `RRSIG`. AdGuard Home odrzuca skorumpowaną odpowiedź. |
| **BGP Rite Abduction (porwanie BGP)** | Ogłoszenie o oszukańczych trasach przez złośliwe AS w celu przechwycenia ruchu na publicznych serwerach DNS. | Nawet jeśli ruch spadnie na serwer DNS, każda zmieniona odpowiedź nie będzie miała ważnego podpisu i zostanie odrzucona. |
| **Retirement of Domeny by IAPA** | Operatorzy, którzy przekierowują cenzury do rządowych bram blokujących. | Podpis uzasadnionej strony nie będzie odpowiadał IP portalu blokującego IAPA, co doprowadzi do natychmiastowego odrzucenia. |

---

## 3. Obrona przed porwaniem "Bogus NXDOMAIN"

### Praktyka Abusy IAPA
Gdy użytkownik wpisuje nieistniejącą domenę (np. `web-que-no-existe-12345.com`), standard DNS ustanawia się, aby zwrócić kod odpowiedzi **`NXDOMAIN`** (nieistniejący domen).

Niemniej jednak, wielu dostawców Internetu (Movistar / Telefónica, Vodafone, Orange, Comcast i Verizon) przechwytywania zapytań, które należy zwrócić `NXDOMAIN` i odpowiedział **fałszywy adres IP** z własnymi serwerami reklamowymi:
* Przekierować przeglądarkę do portali z reklamami, sponsorowanymi linkami i pikselami utworów.
* Przerwa aplikacji, które zależą od otrzymania legalnego `NXDOMAIN` w celu weryfikacji nazw lub wykrywania dostępności usług.

### Lista NXDOMAIN w `AdGuardHome.yaml`
W forcie założyliśmy `bogus_nxdomain` dyrektywa z najbardziej rozpowszechnionymi zdjęciami porwań:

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

Mechanizm działania **:** Jeśli jakiś serwer na górze zwraca adres IP wymieniony w `bogus_nxdomain`, AdGuard Home wykrywa komercyjne porwanie, odrzuca IP i daje klientowi jasny standardowy kod `NXDOMAIN`.

---

## 4. Proprietary Prywatność Porównanie Matrix

| Protokół | Wypełnianie w tranzycie | Autentyczność danych | IP Ukryj do rozpuszczalnika | Nawadnianie praw własności intelektualnej w IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ Nie. | ❌ Nie. | Nr ❌ (IP narażone na działanie IPS i serwera) | ❌ Nula |
| **DNS- over-TLS (DoT 853)** | ✅ TLS | ⚠️ Tylko jeśli są DNSSEC | Nr ❌ (IP narażone na działanie serwera) | ⚠️ Poor (port 853 łatwo zablokowany) |
| **DNS- Over- HTTPS (DoH 443)**| ✅ TLS | ⚠️ Tylko jeśli są DNSSEC | Nr ❌ (IP narażone na działanie serwera) | 🟡 Media (mieszane z 443 ruchem sieciowym) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Tor | ✅ **Ryptografia DNSSEC** | ✅ **100% Anonymous (Tor Departure Node IP)** | ✅ **maximum (WinDivert fragmentacja TCP)** |

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
