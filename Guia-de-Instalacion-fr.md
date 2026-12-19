# 🚀 Guide d'installation rapide (1 clic)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Mise à jour pour **v2.2.10** · [Langues](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Ce guide décrit la procédure de déploiement de la forteresse DNS à une station Windows 11 ou Windows 10 à partir de zéro.

---

## 📋 Exigences antérieures

1. **Système d'exploitation:** Windows 11 ou 10 (64 bits).
2. **PowerShell:** Version 5.1 (Windows) ou PowerShell 7 +.
3. **Logiciel de base recommandé:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extraire dans `C:\AdGuardHome` (déchargement et vérification automatiques (SHA-256 + Authenticode) par `INSTALAR-TODO.cmd` s'il manque).
   * **[Tor Expert Groupe](https://www.torproject.org/download/tor/):** Pour installer comme service (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Pour installer comme service (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Pour le pont DoH / Tor (`5336`), Rye AI et Fancy Traffic.
   * **Facultatif (ids passifs):** **[Npcap](https://npcap.com/)** (avec *Loopback Support*) + **Snort 2.9.x Win64** dans `C:\Snort` pour activer le réseau local et fuir avec [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-fr).

---

## Installation automatisée ⚡

### Option A - Installation à une étape (Nouveaux équipements, recommandation v2.2.110)
Double-cliquez sur **`INSTALAR-TODO.cmd`** à la racine du dépôt : il élève les privilèges, télécharge **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** et **GoodbyeDPI 0.2.2** avec **SHA-256 épinglé et Authenticode** vérifié (abandonne avec le code 1 en cas de non-concordance), termine l’assistant AdGuard Home via l’API sans ouvrir le navigateur et sans transmettre les mots de passe en ligne de commande (fichier éphémère avec ACL `SYSTEM`/`Administradores`), applique la forteresse et vérifie le résultat. Snort est facultatif et proposé à la fin.

> **Security news v2.2.10:** `asistente-adguard.ps1` écrit le mot de passe réel (`$panelSecret`) dans `PANEL-CREDENCIALES.txt` avec ACL blindé et supprime la variable mémoire. `snort-notify.ps1` crée un `.curlcfg` vide, valide l'ACL avec de vrais ASI et `$LASTEXITCODE` et écrit des identifiants. Hashes SHA-256 identique repo ↔ `C:\Snort` (CRLF) et `VER_SNORT.exe` sans signe retiré `failsafe-dns.ps1` utilise la sonde UDP réelle avec 6,5 s de délai et réattente `test_fortress.ps1` supporte `-Pause` Le collecteur SHA-256 reprend à la fin. Le manuel avec `INSTALAR.cmd` reste disponible en option B.

### Option B - PowerShell avancé (installation manuelle)
1. Ouvrez **PowerShell en tant qu'administrateur** (cliquez à droite sur Accueil > menu) *Terminal (administrateur)* ou *Windows PowerShell (administrateur)*.
2. Clone le dépôt officiel:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Exécutez le script d'installation (ajouter `-IncludeSnort` si vous avez Npcap / Snort et que vous souhaitez intégrer les ids dans le même passage):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Le script se souciera automatiquement de:
* Appliquer la correction d'enregistrement `IcsDnsEnabled` au port 53 (sans changer `ServiceDll`).
* Départ `AdGuardHome.template.yaml`, DoH / Tor pont (`5336`), Rye AI, Decoy, Watchdog et `fortress-analyzer.ps1`.
* Configurer tous les adaptateurs actifs non loopback pour cibler `127.0.0.1` (`::1` seulement si IPv6 est activé) et resserrer les protocoles (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Pour comprendre les secrets de `config\.env` avec **DPAPI** (`protect-env-secrets.ps1`), des ACL blindés / SHA-256 (`protect-fortress.ps1`) et appliquer des règles anti-feu (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Pour créer des tâches programmées (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, rotation opt-in) et intégrer optionnellement **Snort ids** (`scripts\setup-snort.ps1`).
* Lancement de la suite de diagnostic `test_fortress.ps1` (contrôles **28**).

### Option C - Ajouter ou mettre à jour Snort 2.9.x IDS (55 règles) indépendamment
Si La Forteresse est déjà installée et que vous souhaitez ajouter la cape passive:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 🧪 Contrôle d'état

* **forteresse complète DNS (28 / 28 contrôles):**Double-cliquez sur**`COMPROBAR.cmd`** ou exécutez:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + forteresse à 1 clic:**Double clic**`COMPROBAR_SNORT.cmd`** (ou `GESTOR_SNORT.cmd` pour les 12 options de gestion) ou exécuter:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Si tous les tests marquent `OK`, votre équipement est 100% blindé. Pour inverser seulement Snort sans toucher AdGuard, Tor et GoodbyeDPI, lancez `.\revert_snort.ps1`.
