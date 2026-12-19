# 🎯 Negra Listen und Cyberintelligence Feeds

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** aktuelle Dokumentation zu v2.2.10 und Abdeckung in 12 Sprachen Die erweiterten Snort (55) Regeln stärken die Erkennung von Downloads und C2. [Sprachen](Idiomas-de) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Das Fort umfasst eine gebogene Auswahl an Blockfiltern, die Schutz vor aufdringlicher Werbung, biometrischen Trackern / Telemetrie und vor allem **Active Threat Intelligence Fees** (Malware, Phying, Botnets C2) kombinieren.

---

## 📋 1. Verzeichnis der in die Plantage integrierten Listen

| Liste/Futtermittel | Lieferant/Instandhalter | Sicherheitsansatz | ungefähre Menge. und Haushaltsfragen |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | AdGuard Team | Anzeigen, Telemetriebanner und globale Webanalysen. | ~60.000 |
| **AdWay Standard Blocklist** | Community Open Source | Werbe- und Telemetriedomänen, die für mobile Ökosysteme und Anwendungen spezifisch sind. | ~15.000 |
| **OISD Blocklist Kleines**| Stephan Schilders (OISD) | Ruhestandsliste mit**null falsch** positiv. Es blockiert die Spur, ohne die legitime Navigation zu unterbrechen. | ~45.000 |
| **Die große Blockliste** | Spurweite | Umfassende Konsolidierung von Metrik-, Telemetrie- und invasiven Werbeservern. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Adressen und Domains mit bestätigter Aktivität der Verteilung von Exploits und Trojaner. | ~1.500 |
| **Phying Armee** | Phying Army Projekt | Aktive Kampagnen mit Kreditdiebstahl, Banking Suplantation und Banking Malware. | ~35.000 |
| **Scan Blocklist** | Löwenzahn Sprosse | Gefälschte technische Unterstützung Betrügereien, illegitime Generatoren und betrügerische Portale. | ~12.000 |
| **WindowsSpyBlocker (Spy-Regeln)** | Verrückt | Telemetrie, Hintergrunddiagnose und Diagnoseserver von Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Advanced Filtering Syntax Guide

Sie können benutzerdefinierte Regeln zu `C:\AdGuardHome\AdGuardHome.yaml` unter dem Abschnitt `user_rules:` oder direkt auf der Weboberfläche hinzufügen (`Filtros` > `Reglas personalizadas`):

### A. Basic Domain und Subdomain Blockade
```adblock
||tracker.ejemplo.com^
```
* Es blockiert `tracker.ejemplo.com` und jede Subdomain als `sub.tracker.ejemplo.com`.
* Das `^`-Zeichen fungiert als Endname oder Portlimiter.

### B. Rewrite an NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Gibt einen Standardcode "Nicht vorhandene Domain" zurück, anstatt mit `0.0.0.0` zu antworten. Ideal für DoH Kanarienvögel (wie bei Firefox), um System-DNS zu erzwingen.

### C Komplette TLDS-Blockade ($ Deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Verweigert die Auflösung einer Domain unter neuen High Level Domains (TLD), die häufig für den Abgleich mit angehängten Archiven verwendet werden.

### D. Freistellung und White List (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* Das Präfix `@@` definiert eine Ausschlussregel.
* Der `$important`-Modifikator gibt der Regel hohe Priorität und ignoriert jede Community-Blacklist, die versehentlich die Domain enthält.

### E. Versteckte Auflösungsblockade (Apple Private relative / iCloud Mask)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Es verhindert, dass Apple-Geräte im Netzwerk den Datenverkehr zum iCloud-Proxy führen, und stellt sicher, dass alle Abfragen die Überwachung und Verschlüsselung der Festung durchlaufen.

---

## 🌐 3. Integration von Cyberintelligence Feeds in Echtzeit

Für Unternehmens- oder Hochsicherheitsumgebungen können Sie AdGuard Home für dynamische Open Threat Intelligence Feeds abonnieren:

### Empfohlene Feeds:
1. **URLhaus (Abuse.ch):**
Aktive Verbreitung von Malware und bösartigen Download-URLs:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**
IoCs und Botnetze:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**
Export von Bedrohungsimpulsen im Hostlistenformat.

### Wie man sie hinzufügt:
1. Betreten Sie das AdGuard Home Panel bei `http://127.0.0.1`.
2. Gehen Sie zu **Filter** > **DNS-Blocklisten**.
3. Klicken Sie auf **Hinzufügen von**>**Um eine benutzerdefinierte**-Liste hinzuzufügen.
4. Geben Sie den Namen und die URL des Feeds ein. AdGuard Home lädt und kompiliert die Liste automatisch in den RAM-Speicher und aktualisiert sie in geplanten Intervallen.

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
