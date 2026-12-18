# 🛡️ Bienvenue sur le Wiki de AdGuard Home + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Version documentée: v2.2.10 (2026-12-18)** · [Langues](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Guide d'installation](Guia-de-Instalacion-fr)

Bienvenue dans la documentation officielle et complète du projet **`adguardhome-tor-dns-fortress`**, une architecture avec une grande intimité, une élusion de censure, une atténuation anti-démarrage et un blindage périmétral pour Windows 11 et 10 postes de travail et réseaux.

---

## 📚 Documentation Index thématique

### 📖 [Master Manual of Fortress (wiki- adcare)](wiki-adguard-fr)
Le principal document encyclopédique qui regroupe en un seul article: philosophie de conception, modèle de menace, diagrammes de topologie, formules mathématiques de détection DGA, optimisation du cache, installation et matrice de surveillance.

---

### Architecture et sécurité 🏛️
* **Architecture [et flux de données](Arquitectura-y-Flujo-de-Datos-fr):** Diagramme de séquence temporaire (Mermaid) avec chemin de paquet de l'application à DoH / Tor pont, Unbound récursifs et passifs phase Snort ids.
* **[Snort 2.9.x IDS Native à Windows 11](Snort-IDS-Nativo-Windows-11-fr):** Intégration passive avec **Npcap** coexistant avec `WinDivert` (GoodbyeDPI), 55 règles locales (`config/local.rules`), `ntfy` DPAPI alertes via Tor et reversion propre (`revert_snort.ps1`).
* **[Riptographie DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr):** Chaîne de confiance cryptographique (KSK, ZSK, RRSIG) et neutralisation du détournement commercial de domaines inexistants par les FSI.
* Solution **[Final Port 53 sur Windows 11](Solucion-Puerto-53-Windows-11-fr):** procédure médico-légale de faible niveau et l'ingénierie inverse de `ipnathlp.dll` pour résoudre le détournement de `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Intelligence et filtrage
* **[Sentinelle AI et circulation des sièges](Centinela-AI-y-Trafico-Senuelo-fr):** Explication mathématique du calcul d'Entropy de Shannon pour les malwares DGA et le système de bricolage avec jitter dynamique (20-55s).
* **[Listes noires et](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) Nourriture de menace:** Active Filter Directory, AdGuard Home Advanced rule syntaxe and intelligence feed subscribe (URLhaus, ThreatFox).

---

### 🚀 Déploiement et durcissement
* **[Guide d'installation rapide (1-Cliquez)](Guia-de-Instalacion-fr):** Déploiement 1-Cliquez avec **`INSTALAR-TODO.cmd`** (vérification SHA-256 / Authenticode, aide AdGuard Home sans navigateur et mots de passe en ligne de commande, profils DNS, snort optionnel et 28 suite de vérification).
* **[Hardening Sailors and](Hardening-Navegadores-y-Sistemas-fr) Systems:** Configuration optimale de Brave, Chrome, Edge et Firefox Client chiffré Bonjour (ECH) Désactivation automatique de LLMNR, NetBIOS et WPAD avec Windows.
* Intégration **[dans les appareils mobiles Routeur et](Integracion-en-Router-y-Dispositivos-Moviles-fr):** Comment protéger tout votre réseau domestique (Smart TVs, consoles, Android mobile et iOS) et la configuration de tunnel mobile avec WireGuard / Tailscale.

---

### Opérations et statistiques de 📊
* **[Points de référence et essais de latence](Benchmarks-y-Pruebas-de-Rendimiento-fr):** mesures empiriques du temps de réponse (0 ms dans le cache RAM), impact de mémoire (< 180 Mo pour toute la suite) et script de connexion automatisé.
* **[Opérations et reprise après sinistre](Runbook-de-Operaciones-y-Disaster-Recovery-fr): Procédures d'exploitation standard** (SOP), mise à jour sans données, rotation du circuit Tor et les livres de lecture de récupération d'incidents.
* **Réseau universitaire [, VPN et](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) Connexion Cortes:** diagnostic de campus complet (*eduroma*), portails captifs, VPN *Split-DNS* / *Kill-Switch* avec forteresse dNS et autres coupures Internet.
* **[Zero Trust Verification (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-fr):** 8 tests empiriques externes et destructeurs (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) pour vérifier que rien n'est simulé.

---

## ⚡ Liens et ressources externes
* 📂 [Dépôt officiel à GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Suite de diagnostics vivants (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Profil de l'auteur (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (fin de la vérification)

* **Assistant de vérification des pouvoirs:** `asistente-adguard.ps1` écrit le mot de passe du panneau (`$panelSecret`) à `PANEL-CREDENCIALES.txt` après avoir blindé ACL, nettoie la variable mémoire et vérifie `$LASTEXITCODE`.
* **ACL a échoué-fermé dans les notifications:** `snort-notify.ps1` crée un `.curlcfg` vide, en appliquant `icacls` avec ASids valides (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), vérifie `$LASTEXITCODE` et écrit seulement les identifiants. Si vous manquez le retour `acl-failed-<código>`.
* **Parité et nettoyage à `C:\Snort`:** EOL CRLF réglé à `.gitattributes`, hachages SHA-256 identiques sur 9 fichiers partagés, `VER_SNORT.exe` (sans signe) enlevé et supporté et `AdGuardHome.exe` v1.0.2 signé documenté versus pin v1.0.0.
* **UX et peluche:** `test_fortress.ps1` ajoute `-Pause` et lint de pause interactive / PSSA exclut `.git`, `node_modules` et `dist` `tools/check-i18n.py` bloque les stubs, nécessite la parité ≥ 80% sections et la version actuelle. traduction complète en 12 langues Repository et Wiki.

### v2.2.9 - base héritée (vérification précédente)

* **Confidentialité fermée:** `snort-notify.ps1` n'a pas de repli silencieux sur `https-direct` avec le Tor actif. Seulement avec `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Tiptoked retraite, SOCKS rotatif de reconnaissance, backoff 60 s et toujours enregistré `[WARN]`.
* **Installateur contrôlé:** `descargar-componentes.ps1` corrige la version et SHA-256 (AdGuard Home v1.0.0, Tor 16.4.4, GoodbyeDPI 0.2.2) et Authenticode valides depuis `AdGuardHome.exe` Avorter avec le code 1 si quelque chose ne correspond pas.
* **Secrets protégés: Mots de passe** par fichier éphémère avec ACL exclusif et ACL immédiat avec `PANEL-CREDENCIALES.txt` et `.env` Sans `-SkipEnvAcl`.
* **Défaut de tolérance: Sonde réelle UDP DNS** avec `TimeoutMs=6500`, rétractations et contrôle de service / SOCKS 9050 avant de permettre l'urgence.
* Snort unifié **:** 55 règles alignées (`1000103` et `1000110` - `1000112` rev.2), rotation de log NSSM, chien de montre mutex / `Snort_Health`, `verify_snort.ps1` et `snort-manager.ps1` aligné sur `jpscalero/snort-fortress` v1.1.1.1.g.
* **Qualité et 12 langues:** CI avec BOM universel, blocage PSSA, validateur de version, liens et i18N. documentation en 12 langues dans le dépôt et couverture par langue dans ce Wiki (langues [](Idiomas-fr)).
