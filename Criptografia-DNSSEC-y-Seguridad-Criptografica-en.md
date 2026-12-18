# 🔒 Riptography DNSSEC and Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Updated v2.2.10 (2026-12-18):** cryptographic monitoring of the installer (SHA-256 and Authenticode `AdGuardHome.exe`), SHA-256 integrity manifold of 49 files in `C:\AdGuardHome` and DPAPI generation of ntfy topic. [Languages](Idiomas-en) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


In the architecture of the fortress, the encryption of the transport channel (DoH about Tor) resolves **confidentiality** and **anonymity** but the **authenticity** information at its source. 

To ensure that nobody can adulterate the DNS response, the system implements **DNSSEC (Domain Name System Security Extensions)** and a **Bugus NXDOMAIN** detection module.

---

## 1. DNSSEC Cryptographic Trust Chain

DNSSEC adds digital signatures to DNS registries based on asymmetric key cryptography (ECDSA / RSA-SHA256).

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
1. **RRSIG (Resource Record Signature):** Contains computed digital signature onto a set of logs (RRset) using the area's private key.
2. **DNSKEY:** contains the public key used by AdGuard Home to validate the `RRSIG` signature.
3.  **DS (Delegation signer):** The *Hash* cryptographic key `DNSKEY` published in the father area (e. g. in `.com` for domain `ejemplo.com`), creating an uninterrupted chain up to the root key of ICANN.
4. **NSEC / NSEC3 (Next Secure Record):** Intruded cryptographic demonstration that a **domain does not exist**, preventing intermediaries from inventing responses or abolishing legitimate domains.

---

## 2. Threats Mitigated by DNSSEC at the fort

| Mitigado Attack | Attack Mechanism | How DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (Kaminsky Attack)** | Injection of counterfeit UDP packages with divestified transaction IDs to associate a bench with a malicious IP. | The attacker does not have the private key to generating a mathematically consistent `RRSIG` registry. AdGuard Home discard the corrupt response. |
| **BGP Rite Abduction (BGP Hijacking)** | Announcement of fraudulent routes by malicious AS to intercept traffic to public DNS servers. | Even if traffic falls onto an imposter DNS server, any altered response will have no valid signature and will be rejected. |
| **Retirement of Domains by IAPA** | Operators that redirect censored sites to government blockade gates. | The signature of the legitimate site will not match the IP of the IAPA blocking portal, leading to an immediate rejection. |

---

## 3. Defense Against Abduction "Bogus NXDOMAIN"

### The IAPA's Abusing Practice
When a user type an nonexistent domain (e.g. `web-que-no-existe-12345.com`), the DNS standard lays down to return a **`NXDOMAIN`** (Non-Existing Domain) response code.

Nevertheless, numerous Internet providers (Movistar / Telefónica, Vodafone, Orange, Comcast and Verizon) intercept queries that should be returned `NXDOMAIN` and responded with a **fake IP address** with its own advertising servers:
* Redirect the browser to portals with ads, sponsored links and track pixels.
* Break applications that depend on receiving a legitimate `NXDOMAIN` to validate names or detect service availability.

### The NXDOMAIN list at `AdGuardHome.yaml`
At the fort, we set up the `bogus_nxdomain` directive with the most widespread hijacking pics:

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

**Mechanism of Action:** If any upstream server returns an IP address listed in `bogus_nxdomain`, AdGuard Home detects commercial hijacking, discard IP and give the client the clear standard `NXDOMAIN` code.

---

## 4. Proprietary Privacy Comparison Matrix

| Protocol | Filling in Transit | Data Authenticity | IP Hide to Solvent | Irrigation of IPR at IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ No | ❌ No | ❌ No (IP exposed to IPS and server) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Only if there are DNSSEC | ❌ No (IP exposed to server) | ⚠️ Poor (port 853 easily blocked) |
| **DNS-Over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Only if there are DNSSEC | ❌ No (IP exposed to server) | 🟡 Media (mixed with 443 web traffic) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Tor | ✅ **Riptography DNSSEC** | ✅ **100% Anonymous (Tor Departure Node IP)** | ✅ **Maximum (WinDivert fragmentation TCP)** |

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
