# 🤖 Sentinelle AI et moteur de ventilateur

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Mise à jour v2.2.10 (2026-12-18):** Harden Secret Management (sans mots de passe / jetons en ligne de commande, fichiers éphémères avec ACL exclusif, `.env` protégé) et la transparence `AI_MODE=off` quand il n'y a pas de configuration Gemini / Olama. Langues [Langues](Idiomas-fr) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La forteresse intègre deux modules autonomes conçus pour fournir une défense active intelligente avec l'intelligence artificielle et l'effusation statistique de navigation.

---

## 🛡️ 1. Rye (`ai_dns_guard.js` v2.1)

L'IA Sentinel est un démon proactif qui surveille en temps réel la requêtelog *(*) de AdGuard Home via son API interne REST. Il combine les mathématiques de l'information, l'analyse des modèles temporaires et l'intelligence artificielle génératrice.

### A. DGA Algorithme de détection à Raiz Domination (Entropie de Shannon)
Les logiciels malveillants modernes utilisent des algorithmes de génération de domaines (*Domain Generation Algalities* ou DGA) pour contacter ses serveurs de commande et de contrôle (C2) en évitant les listes noires statiques.

L'Entropie de Shannon mesure le taux de hasard ou de trouble de l'information dans une séquence de caractères:

$H (X) = -\ somme   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $

* **Domaines juridiques humains:** a des structures lexiques lisibles (e. G. `wikipedia.org`, `github.com`) avec une entropie typique entre 2,1 $ et 3,2 $.
* **Domaines DGA / Malware: Chaînes pseudo-randomatoires** (e. G. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) avec une entropie généralement supérieure à 3,85 $.
* **Extraction intelligente du domaine Apex (`extractApexLabel`):** Contrairement aux algorithmes ingénieux qui inspectent le premier sous-domaine (qui conduisent à de fausses plates-formes cloud positives telles que Cloud Run, AWS ou Azure qui assignent des ids hash aux conteneurs), le Sentinel supprime le domaine racine réel (SLD) en considérant les ccTLD (`.co.uk`, `.com.es`, etc.).

### B. Analyse heuristique de la balise périodique c2 (Beaconing)
De nombreux implants d'intrusion avancés (Cobalt Strike, Havoc Demon, Empire et Bank Trojanes) émettent régulièrement des impulsions de balise à leur infrastructure C2 toutes les $N $secondes.

Le Sentinel enregistre les scellements temporels de chaque domaine non bénin dans un enregistrement de mémoire temporelle:
1. Il mesure les intervalles entre les consultations consécutives ($\ Delta t   i = t   i - t   {i-1} $).
2. Si les consultations se déroulent dans la plage de balises (entre 1 $ de texte {s} $ et 300 $\ de texte {s} $), calcule l'écart type **($\ signe $)** retard (*jitter*):
$$\ sigma =\ squrt {\ frac {1} {N}\ sum   {i = 1} {N} (\ Delta t   i -\ bar {t}) {2} $
3. Un écart-type faible ($\ sigma < 4.↓ text {s} $) indique une cadence mécanique générée par la machine, déclenchant une alarme de balise C2.

### C Arbitrage contextuel avec Gemini AI
Lorsqu'un domaine est répertorié comme suspecté par une entropie élevée ou une balise périodique:
1. **Débloqué**: Le domaine et ses paramètres sont envoyés à l'API**Gemini AI** (par l'intermédiaire de Tor SOCKS5 lorsque `AI_USE_TOR=1` avec l'API DPAPI de clé de chiffrement `config/.env`) en utilisant une demande d'analyse médico-légale de menace.
2. **Conscience de l'infrastructure nuageuse**: Le modèle fait la distinction entre les zones de cloud légitimes (Cloud Run, Azure, AWS, CDN) et les domaines logiciels malveillants réels.
3. **blocus chirurgical**: Seulement si le modèle confirme le verdict comme `MALICIOUS`, la règle du blocage à chaud (`||dominio^`) sera injecté dans AdGuard Home utilisant son API.
4. **Tor rouge (`.onion`) exclusion**: Les domaines Tor v3 (56 caractères au hasard) sont omis par la conception pour éviter les faux positifs tout en parcourant le Dark Web.

---

## 🎲 2. Moteur de circulation des sièges (`decoy_dns.js`)

Même en utilisant le DNS chiffré sur Tor, un observateur réseau ayant accès aux télécommunications peut essayer de mener des attaques d'analyse du trafic (*calibrage attaques*) en examinant:
* Les éclats exacts et les moments du jour les demandes DNS sont initiés.
* Le rapport de temps de volume et de session est activé.

### Comment il opère la déco
1. **Catalogue des domaines bénins:** Contient plus de 50 destinations respectées et les mieux réputées (universités internationales, projets de logiciels libres, agences spatiales telles que NASA / ESA, musées et consortiums standards tels que IETF et W3C).
2. **Jitter Anti-doigt dynamique:**Les demandes de renseignements ne sont pas diffusées à intervalles réguliers. Chaque demande programme ce qui suit avec un délai randomisé cohérent entre**20 et 55 secondes**.
3. **Gain de présence:** Le bruit synthétique s'intermine avec des requêtes réelles et les empêche de naviguer et de les empêcher d'inférer dès qu'ils font face à l'ordinateur.

---

## 🧪 Résumé de la vérification et du diagnostic

Les deux modules sont surveillés en permanence par **Watchdog of Self Reparation** (`watchdog.ps1`), qui:
* Vérifiez que les processus `node.exe` et `ai_dns_guard.js` et `decoy_dns.js` restent actifs.
* Réforme-les avec un arrière-plan invisible s'ils sont complets.
* Il supprime automatiquement toute instance dupliquée pour optimiser les ressources du système.

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
