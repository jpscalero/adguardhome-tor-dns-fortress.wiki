# 🎯 Negra Liste e Cyberintelligence Feed

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Aggiornato v2.2.10 (2026-12-18): Documentazione aggiornata di** a v2.2.10 e copertura in 12 lingue Le regole Snort allargate (55) rafforzano il rilevamento dei download e C2. [Lingue](Idiomas-it) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Il forte include una selezione curva di filtri di blocco che combinano la protezione da pubblicità intrusiva, tracker biometrici / telemetria e, soprattutto, **Active Threat Intelligence Fees** (malware, phying, botnets C2).

---

## 📋 1. Elenco delle liste integrate nella piantagione

| Lista / Alimentazione | Fornitore / Maintainer | Approccio di sicurezza | Quantità di aprox. e domande di bilancio |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | Team AdGuard | Ads, banner di telemetria e analisi web globale. | ~60.000 |
| **AdWay Blocklist predefinito** | Fonte aperta della Comunità | Domini pubblicitari e telemetria specifici per gli ecosistemi mobili e applicativi. | ~15.000 |
| **OISD Blocklist Piccolo**| Stephan Schilders (OISD) | Elenco di pensionamento con**zero falso** positivo. Blocca la traccia senza rompere la navigazione legittima. | ~45.000 |
| **Il Big Blocklist** | Dreadwing | Consolidamento globale di server pubblicitari metrici, telemetriche e invasivi. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Indirizzi e domini con attività confermata di distribuzione di exploit e Trojan. | ~1.500 |
| **Phying Army** | Progetto dell'esercito di Phying | Campagne attive con furto di credito, suplantazione bancaria e malware bancari. | ~35.000 |
| **Blocco di scansione** | Sproto di Dandelion | Fatte truffe di supporto tecnico, generatori illegittimi e portali fraudolenti. | ~12.000 |
| **WindowsSpyBlocker (Spy Rules)** | Pazzo | Telemetrie, diagnosi di sfondo e server di diagnosi da Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Guida di filtraggio avanzato della sintassi

È possibile aggiungere regole personalizzate a `C:\AdGuardHome\AdGuardHome.yaml` sotto la sezione `user_rules:` o direttamente sull'interfaccia web (`Filtros` > `Reglas personalizadas`):

### A. Blocco di dominio e sottodominio di base
```adblock
||tracker.ejemplo.com^
```
* Blocca `tracker.ejemplo.com` e qualsiasi sottodominio come `sub.tracker.ejemplo.com`.
* Il carattere `^` agisce come un nome finale o un delimitatore di porta.

### B. Riscrivere a NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Restituisce un codice standard di "dominio non esistente" piuttosto che rispondere con `0.0.0.0`. Ideale per i canari DoH (come con Firefox) per forzare il sistema DNS.

### C blocco TLDS completo ($deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Nega la risoluzione di qualsiasi dominio sotto nuovi domini di alto livello (TLD) spesso utilizzati per abbinare con archivi allegati.

### D. Esenzione e Lista Bianca (Whitelist)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* Il prefisso `@@` definisce una regola di esclusione.
* Il modificatore `$important` dà un'alta priorità alla regola e ignora qualsiasi lista nera comunitaria che per errore include il dominio.

### E. Blocco di risoluzione nascosta (Apple privato relativo / maschera di iCloud)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Previene che i dispositivi Apple nella rete portino il traffico al proxy di iCloud, assicurando che tutte le domande passino attraverso il monitoraggio e la crittografia della fortezza.

---

## 🌐 3. Integrazione di Cyberintelligence Feed in tempo reale

Per gli ambienti aziendali o di alta sicurezza, è possibile sottoscrivere AdGuard Home ai feed di intelligenza di minaccia aperta dinamica:

### Feed consigliati:
1. **URLhaus (Abuse.ch):**
Distribuzione attiva di malware e URL di download dannosi:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**
IoC e botnet:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (Open Threat Exchange):**
Esportazione di impulsi di minaccia in formato elenco host.

### Come aggiungere:
1. Inserisci il pannello AdGuard Home a `http://127.0.0.1`.
2. Vai su **Filtri** > **Liste di blocco DNS**.
3. Fare clic su **Aggiungi**>**Per aggiungere un elenco personalizzato**.
4. Inserisci il nome e l'URL del feed. AdGuard Home scaricherà e compila l'elenco automaticamente nella memoria RAM e lo aggiornerà a intervalli programmati.

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
