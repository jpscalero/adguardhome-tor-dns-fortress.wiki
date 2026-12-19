# 🔒 Riptographie DNSSEC et sécurité Rptographique

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Mise à jour v2.2.10 (2026-12-18): Surveillance cryptographique** de l'installateur (SHA-256 et Authenticode `AdGuardHome.exe`), collecteur d'intégrité SHA-256 de 49 fichiers dans `C:\AdGuardHome` et DPAPI génération de sujet ntfy. Langues [Langues](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Dans l'architecture de la forteresse, le chiffrement du canal de transport (DoH sur Tor) résout la confidentialité  et **anonymat**mais l'authenticité**informations** à sa source.

Pour s'assurer que personne ne peut adultère la réponse DNS, le système implémente **DNSSEC (Domain Name System Security Extensions)**et un module de détection**Bugus NXDOMAIN**.

---

## 1. Chaîne de confiance cryptographique DNSSEC

DNSSEC ajoute des signatures numériques aux registres DNS en fonction de la cryptographie à clé asymétrique (ECDSA / RSA-SHA256).

```mermaid
graph TD
    Root["🔑 Zone racine (.) / clé KSK racine (ICANN)"] -->|Signature DS| TLD["🔑 Zone TLD (.org / .com) / clé ZSK / KSK de zone"]
    TLD -->|Signature DS| Domain["🔑 Zone de domaine (github.com) / clé publique du domaine"]
    Domain -->|Signature RRSIG| Record["📄 Enregistrements A / AAAA / HTTPS (données vérifiées)"]

    subgraph ValidacionLocal ["🛡️ Validation cryptographique dans AdGuard Home"]
        Record -.->|Vérification RRSIG| Validator["Calcul cryptographique local (enable_dnssec: true)"]
        Validator -->|Signature valide| Trust["✅ Authentique et non modifié"]
        Validator -->|Signature invalide / altération| Drop["🚨 SERVFAIL (attaque bloquée)"]
    end
```

### Dossiers concernés
1. **RRSIG (Signature du dossier des ressources):** Contient une signature numérique calculée sur un ensemble de journaux (RRset) en utilisant la clé privée de la zone.
2. **DNSKEY:** contient la clé publique utilisée par AdGuard Home pour valider la signature `RRSIG`.
3. **DS (Signateur de délégation):** La clé cryptographique *Hash* `DNSKEY` publiée dans la région paternelle (e. G. dans `.com` pour le domaine `ejemplo.com`), créant une chaîne ininterrompue jusqu'à la clé racine de l'ICANN.
4. **NSEC / NSEC3 (Prochain dossier sécurisé):**Démonstration cryptographique intrusive qu'un domaine**n'existe pas**, empêchant les intermédiaires d'inventer des réponses ou d'abolir des domaines légitimes.

---

## 2. Menaces atténuées par DNSSEC au fort

| Attaque de Mitigado | Mécanisme d'attaque | Comment DNSSEC stretch |
| :--- | :--- | :--- |
| **Caché (attaque de Kaminsky)** | Injection de paquets contrefaits UDP avec des identifiants de transaction cédés pour associer un banc à une IP malveillante. | L'attaquant n'a pas la clé privée pour générer un registre `RRSIG` mathématiquement cohérent. AdGuard Home rejette la réponse corrompue. |
| Enlèvement de rite de **BGP (détournement de BGP)** | Annonce d'itinéraires frauduleux par un AS malveillant pour intercepter le trafic vers les serveurs DNS publics. | Même si le trafic tombe sur un serveur DNS imposteur, toute réponse modifiée n'aura aucune signature valide et sera rejetée. |
| **Retraite de domaines par l'IAPA** | Opérateurs qui redirigent les sites censurés vers les portes du blocus gouvernemental. | La signature du site légitime ne correspondra pas à l'IP du portail de blocage de l'IAPA, conduisant à un rejet immédiat. |

---

## 3. Défense contre l'enlèvement "Bogus NXDOMAIN"

### Pratique d'abus de l'IAPA
Lorsqu'un utilisateur tape un domaine inexistant (p. ex. `web-que-no-existe-12345.com`), la norme DNS prévoit de renvoyer un code de réponse **`NXDOMAIN`** (domaine non existant).

Néanmoins, de nombreux fournisseurs Internet (Movistar / Telefónica, Vodafone, Orange, Comcast et Verizon) interceptent les requêtes qui doivent être retournées `NXDOMAIN` et a répondu **fausse adresse IP** avec ses propres serveurs publicitaires:
* Rediriger le navigateur vers des portails avec des annonces, des liens sponsorisés et des pixels de piste.
* Break applications qui dépendent de recevoir un `NXDOMAIN` légitime pour valider les noms ou détecter la disponibilité du service.

### La liste NXDOMAIN à `AdGuardHome.yaml`
Au fort, nous avons mis en place la directive `bogus_nxdomain` avec les photos de détournement les plus répandues:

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

**Mécanisme d'action:** Si un serveur en amont renvoie une adresse IP répertoriée dans `bogus_nxdomain`, AdGuard Home détecte les détournements commerciaux, rejette l'IP et donne au client le code `NXDOMAIN` standard clair.

---

## 4. Matrice de comparaison de la protection des renseignements personnels

| Protocole | Remplissage en transit | Authenticité des données | IP Cacher au solvant | Irrigation des DPI chez IPS |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | Numéro ❌ | Numéro ❌ | ❌ No (IP exposé à IPS et serveur) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Seulement s'il y a DNSSEC | ❌ No (IP exposé au serveur) | ⚠️ Faible (port 853 facilement bloqué) |
| **DNS-over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Seulement s'il y a DNSSEC | ❌ No (IP exposé au serveur) | 🟡 Media (mélangé avec 443 trafic web) |
| **Fortaleza (DoH + Tor + DNSSEC + PIBI)**| ✅ TLS + Tor | ✅**Riptographie DNSSEC**| ✅**100% Anonyme (Node de départ IP)**| ✅**Maximum (fragmentation WinDivert TCP)** |

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
