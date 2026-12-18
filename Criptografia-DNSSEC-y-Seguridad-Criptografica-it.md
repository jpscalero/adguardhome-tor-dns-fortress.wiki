# 🔒 Riptografia DNSSEC e sicurezza Rptographic

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Aggiornato v2.2.10 (2026-12-18): Monitoraggio crittografico** dell'installatore (SHA-256 e Authenticode `AdGuardHome.exe`), collettore di integrità SHA-256 di 49 file nella generazione `C:\AdGuardHome` e DPAPI dell'argomento ntfy. [Lingue](Idiomas-it) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Nell'architettura della fortezza, la crittografia del canale di trasporto (DoH su Tor) risolve **riservatezza** e **anonimità** ma il **autenticità** informazioni alla sua fonte. 

Per garantire che nessuno possa adulterare la risposta DNS, il sistema implementa **DNSSEC (Domain Name System Security Extensions)** e un modulo di rilevamento **Bugus NXDOMAIN**.

---

## 1. Catena di fiducia criptografica DNSSEC

DNSSEC aggiunge firme digitali ai registri DNS basate sulla crittografia asimmetrica (ECDSA / RSA-SHA256).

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

### Registrazioni coinvolte
1. **RRSIG (Resource Record Signature):** Contiene firma digitale computerizzata su un insieme di log (RRset) utilizzando la chiave privata dell'area.
2. **DNSKEY:** contiene la chiave pubblica utilizzata da AdGuard Home per convalidare la firma `RRSIG`.
3. **DS (Delegation Signer):** La chiave crittografica *Hash* `DNSKEY` pubblicata nell'area padre (e. g. in `.com` per il dominio `ejemplo.com`), creando una catena ininterrotta fino alla chiave principale di ICANN.
4. **NSEC / NSEC3 (Next Secure Record):** dimostrazione crittografica intrusa che un dominio **non esiste**, impedendo agli intermediari di inventare risposte o abolire domini legittimi.

---

## 2. Minacce Mitigate da DNSSEC al forte

| Attacco Mitigado | Meccanismo di attacco | Come DNSSEC Stretch |
| :--- | :--- | :--- |
| **Caché (Kaminsky Attack)** | Iniezione di pacchetti UDP contraffatti con ID di transazione divestiti per associare una panca ad un IP dannoso. | L'aggressore non ha la chiave privata per generare un registro di sistema `RRSIG` matematicamente coerente. AdGuard Home scarta la risposta corrotta. |
| **BGP Rite Abduction (BGP Hijacking)** | Annuncio di rotte fraudolente da parte di AS dannoso per intercettare il traffico ai server DNS pubblici. | Anche se il traffico cade su un server DNS impostore, qualsiasi risposta alterata non avrà alcuna firma valida e verrà rifiutata. |
| **Ritiro dei domini da IAPA** | Operatori che reindirizzano siti censurati a cancelli bloccati dal governo. | La firma del sito legittimo non corrisponderà all'IP del portale di blocco IAPA, portando ad un rifiuto immediato. |

---

## 3. Difesa contro il rapimento "Bogus NXDOMAIN"

### La pratica di abuso dell'IAPA
Quando un utente digita un dominio non esistente (ad es. `web-que-no-existe-12345.com`), lo standard DNS si stabilisce per restituire un **`NXDOMAIN`** (Dominio non esistente) codice di risposta.

Tuttavia, numerosi provider di Internet (Movistar / Telefónica, Vodafone, Orange, Comcast e Verizon) intercettano query che dovrebbero essere restituiti `NXDOMAIN` e rispondono con un indirizzo IP falso **** con i propri server pubblicitari:
* Reindirizza il browser a portali con annunci, link sponsorizzati e pixel di traccia.
* Interrompere le applicazioni che dipendono dalla ricezione di una `NXDOMAIN` legittima per convalidare i nomi o rilevare la disponibilità del servizio.

### L'elenco NXDOMAIN a `AdGuardHome.yaml`
Al forte, abbiamo istituito la direttiva `bogus_nxdomain` con le foto più diffuse dirottamento:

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

Meccanismo di azione **:** Se un server a monte restituisce un indirizzo IP elencato in `bogus_nxdomain`, AdGuard Home rileva il dirottamento commerciale, scarta l'IP e dà al client il codice `NXDOMAIN` standard chiaro.

---

## 4. Proprietario Confronto della privacy Matrix

| Protocollo | Riempimento in transito | Autenticazione dei dati | Nascondi IP a Solvent | Irrigazione delle IPR all'IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ No | ❌ No | ❌ No (IP esposto a IPS e server) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Solo se ci sono DNSSEC | ❌ No (IP esposto al server) | ⚠️ Povero (porta 853 facilmente bloccata) |
| **DNS-Over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Solo se ci sono DNSSEC | ❌ No (IP esposto al server) | 🟡 Media (mixed con 443 traffico web) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Torta | ✅ **Riptografia DNSSEC** | ✅ **100% Anonimo (Tor Node IP)** | ✅ **Massimo (WinDivert frammentazione TCP)** |

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
