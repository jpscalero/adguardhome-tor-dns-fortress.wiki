# 🎯 Negra Listes et flux de cyberintelligence

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Mise à jour v2.2.10 (2026-12-18):** documentation à jour à la v2.2.10 et couverture en 12 langues Les règles élargies Snort (55) renforcent la détection des téléchargements et C2. Langues [Langues](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Le fort comprend une sélection incurvée de filtres de blocs qui combinent protection contre la publicité intrusive, traceurs biométriques / télémétrie et, principalement, **Active Threat Intelligence Fees** (malware, phying, botnets C2).

---

## 📋 1. Répertoire des listes intégrées dans la plantation

| Liste / Alimentation | Fournisseur / Mainteneur | Approche de sécurité | Quantité de prox. administratives et budgétaires |
| :--- | :--- | :--- | :---: |
| **AdGuard Filtre DNS** | Équipe AdGuard | Annonces, bannières de télémétrie et analyse web globale. | ~60.000 |
| **Liste de blocs par défaut AdWay** | Communauté Source ouverte | Domaines de publicité et de télémétrie spécifiques aux écosystèmes mobiles et aux applications. | ~15.000 |
| **Blocklist OISD Petite**| Stephan Schilders (OISD) | Liste de retrait avec**zéro faux** positif. Il bloque la voie sans briser la navigation légitime. | ~45.000 |
| **Le grand blocklist** | Épouvantable | Consolidation complète des serveurs métriques, télémétriques et publicitaires envahissants. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Adresses et domaines avec une activité confirmée de distribution des exploits et Trojan. | ~1.500 |
| **Armée de Phying** | Projet de l'Armée de terre de Phying | Campagnes actives avec le vol de crédit, la transplantation bancaire et les logiciels malveillants bancaires. | ~35.000 |
| Liste des blocs de numérisation  | Dandelion Sprout | Fraudes de soutien technique faked, générateurs illégitimes et portails frauduleux. | ~12.000 |
| **WindowsSpyBlocker (Règles espionnes)** | Fou | Télémétries, diagnostic de fond et serveurs de diagnostic de Microsoft Windows. | ~800 |

---

## 🛠️ 2. AdGuard Home Guide de la syntaxe de filtrage avancé

Vous pouvez ajouter des règles personnalisées à `C:\AdGuardHome\AdGuardHome.yaml` sous la Section `user_rules:` ou directement sur l'interface web (`Filtros` > `Reglas personalizadas`):

### A. Domaine de base et sous-domaine
```adblock
||tracker.ejemplo.com^
```
* Il bloque `tracker.ejemplo.com` et tout sous-domaine comme `sub.tracker.ejemplo.com`.
* Le caractère `^` agit comme un nom final ou un délimiteur de port.

### B. Réécrire à NXDOMAGNE
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Renvoie un code standard de « domaine non existant » plutôt que de répondre avec `0.0.0.0`. Idéal pour les canaris DoH (comme avec Firefox) pour forcer le système DNS.

### C Barrage complet des TLDS (déni)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Refuse la résolution de tout domaine sous de nouveaux domaines de haut niveau (TLD) souvent utilisés pour la correspondance avec les archives jointes.

### D. Exemption et liste blanche (liste blanche)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* Le préfixe `@@` définit une règle d'exclusion.
* Le modificateur `$important` donne une priorité élevée à la règle et ignore toute liste noire communautaire qui inclut par erreur le domaine.

### E. Blocage de résolution cachée (Apple Parent privé / Masque iCloud)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Il empêche les appareils Apple dans le réseau de conduire le trafic au proxy d'iCloud, assurant que toutes les requêtes passent par la surveillance et le chiffrement de la forteresse.

---

## 🌐 3. Intégration des flux de cyberintelligence en temps réel

Pour les environnements d'entreprise ou de haute sécurité, vous pouvez vous abonner à AdGuard Home pour des flux dynamiques de renseignements sur les menaces:

### Aliments recommandés:
1. URLhaus **(Abuse.ch):**
Distribution active de logiciels malveillants et URL de téléchargement malveillant:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **MenaceFox (Abuse.ch):**
IoCs et botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (échange ouvert de menaces):**
Exportation d'impulsions de menace en format liste d'hôte.

### Comment les ajouter:
1. Entrez le panneau AdGuard Home à `http://127.0.0.1`.
2. Allez dans **Filtres** > **Listes de blocage DNS**.
3. Cliquez sur **Ajouter**>**Ajouter une liste personnalisée de**.
4. Saisissez le nom et l'URL du flux. AdGuard Home téléchargera et compilera la liste automatiquement dans la mémoire RAM et la mettra à jour à intervalles réguliers.

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
