# 🔒 Riptography DNSSEC und Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** kryptographische Überwachung des Installationsprogramms (SHA-256 und Authenticode `AdGuardHome.exe`), SHA-256 Integrität Mannigfaltigkeit von 49 Dateien in `C:\AdGuardHome` und DPAPI Generation von ntfy Thema. [Sprachen](Idiomas-de) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


In der Architektur der Festung löst die Verschlüsselung des Transportkanals (DoH über Tor) **Vertraulichkeit** und **Anonymität**, aber die **Authentizität** Informationen an seiner Quelle.

Um sicherzustellen, dass niemand die DNS-Antwort verfälschen kann, implementiert das System **DNSSEC (Domain Name System Security Extensions)** und ein **Bugus NXDOMAIN** Erkennungsmodul.

---

## 1. DNSSEC Cryptographic Trust Chain

DNSSEC fügt DNS-Registern digitale Signaturen hinzu, die auf asymmetrischer Schlüsselkryptographie (ECDSA / RSA-SHA256) basieren.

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

### Beteiligte Aufzeichnungen
1. **RRSIG (Resource Record Signatur):** Enthält eine berechnete digitale Signatur in einem Satz von Protokollen (RRset) unter Verwendung des privaten Schlüssels des Bereichs.
2. **DNSKEY:** enthält den öffentlichen Schlüssel, der von AdGuard Home zur Validierung der `RRSIG`-Signatur verwendet wird.
3. **DS (Unterzeichner der Delegation):** Der *Hash* kryptographische Schlüssel `DNSKEY` veröffentlicht im Vaterbereich (e). g. in `.com` für Domäne `ejemplo.com`), Erstellen einer ununterbrochenen Kette bis zum Wurzelschlüssel von ICANN.
4. **NSEC / NSEC3 (Nächster Secure Record):** Eingedrungene kryptographische Demonstration, dass eine **-Domäne nicht existiert**, was Intermediäre daran hindert, Antworten zu erfinden oder legitime Domänen abzuschaffen.

---

## 2. Bedrohungen durch DNSSEC im Fort

| Mitigado-Angriff | Angriffsmechanismus | Wie DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (Kaminsky Attack)** | Injektion von gefälschten UDP-Paketen mit veräusserten Transaktions-IDs, um eine Bank mit einer bösartigen IP zu verknüpfen. | Der Angreifer hat nicht den privaten Schlüssel zum Generieren einer mathematisch konsistenten `RRSIG`-Registrierung. AdGuard Home verwerfen die korrupte Antwort. |
| **BGP Rite Abduction (BGP Hijacking)** | Ankündigung betrügerischer Routen durch bösartige AS, um den Datenverkehr zu öffentlichen DNS-Servern abzufangen. | Selbst wenn der Datenverkehr auf einen Betrüger-DNS-Server fällt, hat jede geänderte Antwort keine gültige Signatur und wird abgelehnt. |
| **Retirement von Domains durch IAPA** | Betreiber, die zensierte Websites zu Regierungsblockaden umleiten. | Die Signatur der legitimen Website entspricht nicht der IP des IAPA-Blockierportals, was zu einer sofortigen Ablehnung führt. |

---

## 3. Verteidigung gegen Entführung "Bogus NXDOMAIN"

### Missbrauchspraxis der IAPA
Wenn ein Benutzer eine nicht vorhandene Domain eingibt (z.B. `web-que-no-existe-12345.com`), der DNS-Standard legt fest, einen **`NXDOMAIN`** (Non-Existing Domain) Antwortcode zurückzugeben.

Dennoch fangen zahlreiche Internetprovider (Movistar / Telefónica, Vodafone, Orange, Comcast und Verizon) Anfragen ab, die `NXDOMAIN` zurückgegeben und mit einer **gefälschten IP-Adresse** mit eigenen Werbeservern beantwortet werden sollten:
* Leiten Sie den Browser zu Portalen mit Anzeigen, gesponserten Links und verfolgen Sie Pixel.
* Unterbrechen Sie Anwendungen, die vom Erhalt eines legitimen `NXDOMAIN` abhängen, um Namen zu validieren oder die Verfügbarkeit von Diensten zu erkennen.

### Die NXDOMAIN-Liste bei `AdGuardHome.yaml`
In der Festung haben wir die `bogus_nxdomain`-Richtlinie mit den am weitesten verbreiteten Hijacking-Bildern eingerichtet:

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

**Wirkungsmechanismus:** Wenn ein Upstream-Server eine in `bogus_nxdomain` aufgeführte IP-Adresse zurückgibt, erkennt AdGuard Home kommerzielles Hijacking, verwirft IP und gibt dem Client den eindeutigen Standard-`NXDOMAIN`-Code.

---

## 4. Proprietäre Datenschutzvergleichsmatrix

| Protokoll | Ausfüllen im Transit | Authentizität der Daten | IP versteckt sich vor Lösungsmitteln | Bewässerung von IPR bei IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ Nr. | ❌ Nr. | ❌ No (IP ausgesetzt IPS und Server) | ❌ |
| **DNS-over-TLS (DoT 853)** | ✅ | ⚠️ Nur wenn es DNSSEC gibt | ❌-Nr. (IP ausgesetzt Server) | ⚠️ Arm (Port 853 leicht blockiert) |
| **DNS-Over-HTTPSDoH 443)**| ✅ | ⚠️ Nur wenn es DNSSEC gibt | ❌-Nr. (IP ausgesetzt Server) | 🟡 Media (gemischt mit 443 Web-Traffic) |
| **FortalezaDoH + Tor + DNSSEC + BIPI** | ✅ TLS + Tor | ✅ **Riptographie DNSSEC** | ✅ **100% Anonym (Tor Departure Node IP)** | ✅ **HöchstwertWinDivert Fragmentierung TCP** |

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
