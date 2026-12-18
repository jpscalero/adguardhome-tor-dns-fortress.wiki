# 🔒 Riptography DNSSEC och Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **uppdaterad v2.2.10 (2026-12-18):** kryptografisk övervakning av installatören (SHA-256 och Authenticode `AdGuardHome.exe`), SHA-256 integritetsmanifold av 49 filer i `C:\AdGuardHome` och DPAPI generation av ntfy ämne. [språk](Idiomas-sv) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


I arkitekturen av fästningen löser kryptering av transportkanalen (DoH om Tor) **konfidentialitet** och **anonymitet** men **äkthet** information vid dess källa.

För att säkerställa att ingen kan föröka DNS-svaret implementerar systemet **DNSSEC (Domain Name System Security Extensions)** och en **Bugus NXDOMAIN**-detekteringsmodul.

---

## 1. DNSSEC Cryptographic Trust Chain

DNSSEC lägger till digitala signaturer i DNS-registren baserat på asymmetrisk nyckelkryptografi (ECDSA / RSA-SHA256).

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

### Involved Records
1. **RRSIG (Resource Record Signature):** innehåller datoriserad digital signatur på en uppsättning loggar (RRRset) med hjälp av områdets privata nyckel.
2. **DNSKEY:** innehåller den offentliga nyckeln som används av AdGuard Home för att validera `RRSIG`-signaturen.
3. **DS (delegationssignal):** *Hash* kryptografiska nyckel `DNSKEY` publicerad i faderområdet (t.ex. g. i `.com` för domän `ejemplo.com`), skapa en oavbruten kedja upp till rotnyckeln i ICANN.
4. **NSEC / NSEC3 (Nästa säkra rekord):** Intruderad kryptografisk demonstration att en **-domän inte existerar**, hindrar mellanhänder från att uppfinna svar eller avskaffa legitima domäner.

---

## 2. Hot Mitigated av DNSSEC vid fortet

| Mitigado attack | Attack Mechanism | Hur DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (Kaminsky Attack)** | Injektion av förfalskade UDP-paket med avyttrade transaktions-ID för att associera en bänk med en skadlig IP. | Angriparen har inte den privata nyckeln till att generera ett matematiskt konsekvent `RRSIG`-register. AdGuard Home kasserar det korrupta svaret. |
| **BGP Rite Abduction (BGP Hijacking)** | Tillkännagivande av bedrägliga rutter med skadliga AS för att avlyssna trafik till offentliga DNS-servrar. | Även om trafiken faller på en imposter DNS-server, kommer alla ändrade svar inte att ha någon giltig signatur och kommer att avvisas. |
| **Pensionering av domäner av IAPA** | Operatörer som omdirigerar censurerade platser till regeringen blockad grindar. | Signaturen på den legitima webbplatsen kommer inte att matcha IP för IAPA-blockeringsportalen, vilket leder till omedelbar avslag. |

---

## 3. Försvar mot bortförande "Bogus NXDOMAIN"

### IAPA: s missbrukspraxis
När en användare skriver en obefintlig domän (t.ex. `web-que-no-existe-12345.com`), DNS-standarden fastställs för att returnera en **`NXDOMAIN`** (Non-Existing Domain) svarskod.

Men många Internetleverantörer (Movistar / Telefónica, Vodafone, Orange, Comcast och Verizon) avlyssnar frågor som bör returneras `NXDOMAIN` och svarade med en **falsk IP-adress** med sina egna reklamservrar:
* Omdirigera webbläsaren till portaler med annonser, sponsrade länkar och spåra pixlar.
* Bryt applikationer som är beroende av att få en legitim `NXDOMAIN` för att validera namn eller upptäcka service tillgänglighet.

### NXDOMAIN-listan på `AdGuardHome.yaml`
Vid fortet satte vi upp `bogus_nxdomain`-direktivet med de mest utbredda kaparna:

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

**Handlingsmekanism:** Om någon uppströmsserver returnerar en IP-adress som anges i `bogus_nxdomain` upptäcker AdGuard Home kommersiell kapning, kasserar IP och ger kunden den tydliga standarden `NXDOMAIN`-koden.

---

## 4. Proprietär integritet jämförelse Matrix

| Protokoll | Fyllning i transit | Dataautentitet | IP döljer sig för lösningsmedel | Bevattning av IPR på IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ Nej | ❌ Nej | ❌ No (IP utsatt för IPS och server) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ endast om det finns DNSSEC | ❌ No (IP utsatt för server) | ⚠️ Poor (port 853 lätt blockerad) |
| **DNS-Over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ endast om det finns DNSSEC | ❌ No (IP utsatt för server) | 🟡 Media (blandad med 443 webbtrafik) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Tor | ✅ **Riptography DNSSEC** | ✅ **100% Anonym (Tor Departure Node IP)** | ✅ **Maximum (WinDivert fragmentering TCP)** |

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
