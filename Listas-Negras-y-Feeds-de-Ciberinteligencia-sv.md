# 🎯 Negra Lists och Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **uppdaterad v2.2.10 (2026-12-18):** uppdaterad dokumentation till v2.2.10 och täckning på 12 språk De förstorade Snort (55) reglerna stärker upptäckten av nedladdningar och C2. [språk](Idiomas-sv) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Fortet innehåller ett böjt urval av blockfilter som kombinerar skydd mot påträngande reklam, biometriska spårare / telemetri och främst **Active Threat Intelligence Fees** (malware, fying, botnets C2).

---

## 📋 1. Förteckning över listor integrerade i Plantationen

| Lista / Feed | Leverantör / Maintainer | Säkerhetsstrategi | Aprox kvantitet. och budgetfrågor |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | AdGuard Team | Annonser, telemetribanners och global webbanalys. | ~60.000 |
| **AdWay Default Blocklist** | Community Open Source | Reklam- och telemetridomäner som är specifika för ekosystem för mobila och applikationer. | ~15.000 |
| **OISD Blocklist Small**| Stephan Schilders (OISD) | Avgå lista med**noll falsk** positiv. Det blockerar spår utan att bryta legitim navigering. | ~45.000 |
| **Den stora blocklistan** | Dreadwing | Omfattande konsolidering av metriska, telemetri och invasiva reklamservrar. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Adresser och domäner med bekräftad aktivitet för distribution av exploateringar och Trojan. | ~1.500 |
| **Phying Army** | Fying Army Project | Aktiva kampanjer med kreditstöld, banksuplantation och bankmalware. | ~35.000 |
| **Scan Blocklist** | Dandelion Sprout | Falska tekniska supportbedrägerier, illegitima generatorer och bedrägliga portaler. | ~12.000 |
| **WindowsSpyBlocker (Spy Rules)** | Crazy | Telemetri, bakgrundsdiagnos och diagnosservrar från Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Advanced Filtering Syntax Guide

Du kan lägga till anpassade regler till `C:\AdGuardHome\AdGuardHome.yaml` under `user_rules:`-sektionen eller direkt på webbgränssnittet (`Filtros` > `Reglas personalizadas`):

### A. Basic Domain och Subdomain blockad
```adblock
||tracker.ejemplo.com^
```
* Det blockerar `tracker.ejemplo.com` och någon underdomän som `sub.tracker.ejemplo.com`.
* `^`-karaktären fungerar som ett slutnamn eller portavgränsare.

### B. Skriv till NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Returnerar en standardkod för "Non-existerande domän" snarare än att svara med `0.0.0.0`. Perfekt för DoH kanarier (som med Firefox) för att tvinga system DNS.

### C Complete TLDS blockad ($deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Förnekar upplösning av domäner under nya högnivådomäner (TLD) som ofta används för att matcha med bifogade arkiv.

### D. Undantag och vit lista (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* `@@`-prefixet definierar en uteslutningsregel.
* `$important`-modifieraren ger hög företräde till regeln och ignorerar alla gemenskapens svartlistor som av misstag inkluderar domänen.

### E. Dold Resolution Blockage (Apple Private relative / iCloud Mask)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Det förhindrar Apple-enheter i nätverket från att leda trafik till iClouds proxy, vilket säkerställer att alla frågor passerar genom övervakning och kryptering av fästningen.

---

## 🌐 3. Integration av Cyberintelligence Feeds in Real Time

För företags- eller högsäkerhetsmiljöer kan du prenumerera AdGuard Home på dynamiska öppna hotintelligensflöden:

### Rekommenderade flöden:
1. **URLhaus (Abuse.ch):**
Aktiv distribution av skadlig kod och skadliga nedladdningsadresser:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**
IoC och botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**
Export av hotpulser i värdlistaformat.

### Hur man lägger till dem:
1. Ange AdGuard Home-panelen på `http://127.0.0.1`.
2. Gå till **Filter** > **DNS-blocklistor**.
3. Klicka på **Lägg till**>**För att lägga till en anpassad**-lista.
4. Ange namn och URL av fodret. AdGuard Home kommer att ladda ner och sammanställa listan automatiskt till RAM-minne och uppdatera den med schemalagda intervall.

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
