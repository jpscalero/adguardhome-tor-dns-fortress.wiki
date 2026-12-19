# 🎯 Negra Lists and Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Updated v2.2.10 (2026-12-18):** up-to-date documentation to v2.2.10 and coverage in 12 languages The enlarged Snort (55) rules strengthen the detection of downloads and C2. [Languages](Idiomas-en) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


The fort includes a curved selection of block filters that combine protection from intrusive advertising, biometric trackers / telemetry and, mainly, **Active Threat Intelligence Fees** (malware, phying, botnets C2).

---

## 📋 1. Directory of Lists integrated into the Plantation

| List / Feed | Supplier / Maintainer | Security Approach | Aprox quantity. and Budgetary Questions |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | AdGuard Team | Ads, telemetry banners and global web analytics. | ~60.000 |
| **AdWay Default Blocklist** | Community Open Source | Advertising and telemetry domains specific to mobile and applications ecosystems. | ~15.000 |
| **OISD Blocklist Small**| Stephan Schilders (OISD) | Retiring list with**zero false** positive. It blocks track without breaking legitimate navigation. | ~45.000 |
| **The Big Blocklist** | Dreadwing | Comprehensive consolidation of metric, telemetry and invasive advertising servers. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Addresses and domains with confirmed activity of distribution of exploits and Trojan. | ~1.500 |
| **Phying Army** | Phying Army Project | Active campaigns with credit theft, banking suplantation and banking malware. | ~35.000 |
| **Scan Blocklist** | Dandelion Sprout | Faked technical support scams, illegitimate generators and fraudulent portals. | ~12.000 |
| **WindowsSpyBlocker (Spy Rules)** | Crazy | Telemetries, background diagnosis and diagnosis servers from Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Advanced Filtering Syntax Guide

You can add custom rules to `C:\AdGuardHome\AdGuardHome.yaml` under the `user_rules:` Section or directly onto the web interface (`Filtros` > `Reglas personalizadas`):

### A. Basic Domain and Subdomain blockade
```adblock
||tracker.ejemplo.com^
```
* It blocks `tracker.ejemplo.com` and any subdomain as `sub.tracker.ejemplo.com`.
* The `^` character acts as an end name or port delimiter.

### B. Rewrite to NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Returns a standard code of "Non-existent domain" rather than responding with `0.0.0.0`. Ideal for DoH canaries (as with Firefox) to force system DNS.

### C Complete TLDS blockade ($deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Denies resolution of any domain under new high level domains (TLD) often used for matching with attached archives.

### D. Exemption and White List (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* The `@@` prefix defines an exclusion rule.
* The `$important` modifier gives high precedence to the rule and ignores any Community blacklist that by mistake includes the domain.

### E. Hidden Resolution Blockage (Apple Private relative / iCloud Mask)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* It prevents Apple devices in the network from leading traffic to iCloud's proxy, ensuring that all queries pass through the monitoring and encryption of the fortress.

---

## 🌐 3. Integration of Cyberintelligence Feeds into Real Time

For corporate or high-security environments, you can subscribe AdGuard Home to dynamic open threat intelligence feeds:

### Recommended Feeds:
1. **URLhaus (Abuse.ch):**
Active distribution of malware and malicious download URLs:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**
IoCs and botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**
Export of threat pulses in host list format.

### How to add them:
1. Enter the AdGuard Home Panel at `http://127.0.0.1`.
2. Go to **Filters** > **DNS blocklists**.
3. Click **Add**>**To Add a custom** list.
4. Enter the name and URL of the feed. AdGuard Home will download and compile the list automatically into RAM memory and update it at scheduled intervals.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
