# Snort 🔎 2.9.x IDS Natif de Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Mise à jour vers **v2.2.10** · [Langues](Idiomas-fr)

> **Cap de détection périmétral passif en temps réel (`Snort 2.9.20-WIN64 GRE` + `Npcap`), coexistant sans conflit avec `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) et `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Pourquoi Snort 2.9.x Win64 en mode passif (et non Snort 3)?

Sous Windows 11, **Snort 3 n'a pas de support stable natif** en dehors de WSL / Linux. La branche **Snort 2.9.x Win64** (vérifiée à propos de `2.9.20-WIN64 GRE Build 82`) offre la capture native en utilisant **Npcap** sans virtualisation ou surcharge réseau et fonctionne sous Windows (`SnortIDS`) avec une consommation de RAM réduite.

| Décision technique | Mise en œuvre à la Forteresse | Motifs |
| :--- | :--- | :--- |
| Moteur **IDS** | `Snort 2.9.20-WIN64` à `C:\Snort\bin\snort.exe` | Stabilité naturelle x64 avec préprocesseurs `sf_engine.dll` / `sf_*.dll` |
| **Capture du conducteur** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Le NDIS LWF coexiste avec `WinDivert64.sys` (`GoodbyeDPI`) |
| Mode d'exploitation **** | ids passifs (`-A fast` à `C:\Snort\log\alert.ids`) | Risque zéro de blocage du port `53` ou de dégradation de la latence DNS |
| **Notification sécurisée** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**échoué -** fermé) | Sans repli silencieux sur `https-direct` seulement opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` groupe anti-spam éclats |

---

## 2. Architecture et intégration avec la Forteresse

```mermaid
flowchart LR
    LAN["🌐 Adaptador Físico LAN / Wi-Fi"] -->|"Copia pasiva L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Coexistencia sin interferencia"| LAN
    Snort -->|"Escribe alertas (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (SERVICIO LOCAL)"]
    Notify -->|"Lee URL cifrada DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed vía SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Red Tor"]
    Tor --> Ntfy["📱 Topic Privado ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Monitoriza SnortIDS, alert.ids y Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Comprime > 10 MB / Retiene 14 .zip"| AlertLog
```

---

## 3. Déploiement automatisé

Le script [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (ou installateur maître avec `-IncludeSnort`) automatise l'intégration complète dans Windows 11 / 10:

1. **Pré-vol sans conflit:** vérifie `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` au port `53` et détecte automatiquement le sous-réseau LAN, la porte de liaison et l'interface `\Device\NPF_{GUID}` activée.
2. **DLS Atténuation x86:** L'installateur officiel de Snort 2.9.20 Win64 copie le DLS Winpchap 32 bits (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) à `C:\Snort\bin\`. L'intégrateur les supprime automatiquement vers `C:\Snort\bin\legacy-x86-winpcap-bak\` et défie `C:\Windows\System32\Npcap` à `PATH` et `AppEnvironmentExtra`.
3. Configuration validée par **:** génère `C:\Snort\etc\snort.conf` à partir de `config/snort.conf.template` (avec `config checksum_mode: none` pour tolérer *TCP déchargez*) et installe `config/local.rules` (55 règles). Valable avec `snort.exe -T -c C:\Snort\etc\snort.conf`.
4. **Service et tâches:** Enregistrement `SnortIDS` piste **NSSM** (`AppDirectory=C:\Snort\bin` Unité `npcap`), tâches `Snort_Notify_Watcher` (privilèges minimums) `S-1-5-19`), `Snort_LogRotate` et `Snort_Health` (toutes les 5 min, mutex partage) `Global\\FortressSnortService` avec chien de garde), Npcap `AdminOnly=1` fixe et met à jour `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` et `snort-manager.ps1` coïncident avec le frère du dépôt `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. Les 55 Règles locales (`config/local.rules`)

Toutes les règles utilisent des variables dynamiques (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), le format de ligne et la plage `SID 1000001` - `1000112`:

| Plage SID | Catégorie | Qu'est-ce qu'elle prend? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Domaines de surveillance** | Accès HTTP / SNI / DNS à `facebook`, `instagram`, `tiktok` et `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN /** externe | `echo-request` entre `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) et pings externes |
| `1000020`–`1000028` | **Scanéos Nmap** | SYN, FIN, XMAS, NULL et les sondages de charge utile `Nmap` À `:53` / `:80` de `$LOCAL_IP` et balayant `$HOME_NET` |
| `1000030` | Accès **SSH** | TCP tente de porter `22` de la machine protégée |
| `1000040` | **Accès RDP** | TCP tentatives au port de `3389` à `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | Port de trafic UDP / TCP `53` depuis `$HOME_NET` vers des serveurs autres que `127.0.0.1`, `$GATEWAY_IP` et `$LOCAL_IP` |
| `1000060`–`1000062` | **Découverte locale** | Trafic multicast / diffusion de `mDNS` (`5353`), `LLMNR` (`5355`) et `NBT-NS` (`137` / `138`) en réseau local |
| `1000070`–`1000071` | **Attaque WPAD** | Consultations ou demandes HTTP / DNS avec `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Ports Forteresse** | DoT (`853`) à destination et à l'extérieur des ports internes (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Règles étendues (2.2.7 +)** | SSH / RDP force brute, ICMP scans et Food, accès externes à distance, Telnet / FTP / SMB / RDP / VNC / SSDP sur Internet, ports de porte arrière, infiltration ICMP (`1000103` maintenant `dsize:>512` rev: 2) et les utilisateurs présumés |
| `1000110`–`1000112` | **Télécharger HTTP** | `.exe`, `.ps1` et `.bat` à la fin réelle de l'URI en utilisant `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) sans faux `.battery` ou `/exec` |

---

## 5. Alertes de poussée sécurisées (`snort-notify.ps1`), Rotation et chien de garde

* **Topic high entropy cryptage avec DPAPI:** Une fois déployé, un sujet randomisé de 128 bits (`fortress-snort-<32 hex>`) avec `DPAPI LocalMachine` à `C:\Snort\etc\notify.env` (`ACL` limité à `SYSTEM`, `Administradores` et `SERVICIO LOCAL` / `S-1-5-19`) est généré.
* **Confidentialité fermée (v2.2.10):** avec `SNORT_NTFY_VIA_TOR=1` (combinaison) **n'ont pas de Fallback automatique vers `https-direct`**. L'envoi direct n'est autorisé qu'avec `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (opt-in explicite qui expose l'IP réel) ou indépendamment sans Tor. Chaque tentative utilise `--max-time 8` avec 2 tentatives et un certificat éphémère SOCKS5 (`--proxy-user`) pour forcer un autre circuit. Si Tor échoue, vous enregistrerez `[WARN]` avec le bug et les événements en suspens avec backoff de 60 s pour éviter de bloquer la lecture de `alert.ids`. L'URL / sujet et le jeton ne sont jamais passés sur la ligne de commande (fichier horaire avec ACL restreint supprimé de `finally`).
* **Remplissage v2.2.10:** le fichier de temps `.curlcfg` est créé vide, se mélange avec `icacls` en utilisant des ASids réels (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) et seulement des copies sont écrites si `$LASTEXITCODE` est 0 (si vous manquez: `acl-failed-<código>`) `VER_SNORT.exe` (WinForms Visor, `FileVersion 0.0.0.0` non signé) a été retiré de `C:\Snort` et conservé comme dossier extérieur. utiliser `COMPROBAR_SNORT.cmd` ou `GESTOR_SNORT.cmd`.
* **Antispam et vie privée:** L'alerte de raisin éclate (la suppression de DIY du général `20 s` / `60 s` à la découverte du LAN et le top de 6 expéditions chaque `15 s`) et cache les octetes internes (`LAN(.xxx)`, `LAN-IPv6`).
* **Rotation complète:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) quotidien `03:30` et chaque `6 horas`: compresse `alert.ids` tout en passant `10 MB` dans `C:\Snort\log\archive\alert-*.ids.zip` (conserve 14), purge capture `snort.log.*` plus de 24 h, **conserve la dernière connexion 10 NSSM** (`snort-service.stderr-*` / `stdout-*`) et cassé `notify\snort-notify.log` un `.old` si plus de 1 MB.
* **Watchdog (`watchdog.ps1`) et `Snort_Health`:** montre `SnortIDS`, `snort.exe`, `alert.ids` et `Snort_Notify_Watcher`. partager le mutex `Global\\FortressSnortService` afin d'éviter de relancer le service à la fois. Le chien de montre redémarre également Tor si sa sortie échoue.

```powershell
# Consultar la URL/topic actual para suscribir el móvil en ntfy (Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar notificación de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

---

## 6. Interfaces NPF et contraintes sur Windows 11

| Interface NPF | Utilisation à la forteresse | Notes et contraintes |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **service continu `SnortIDS`** | Capture du trafic LAN, fuite et multidiffusion / diffusion du trafic de tiers (p. 3) e. g mDNS). Dans les adaptateurs Wi-Fi *et* (`Dot11Support=0`), firmware 802.11 jeter unicast destiné exclusivement à d'autres LAN MTS |
| `\Device\NPF_Loopback` | **Audit en temps opportun sous demande** | Capturez `127.0.0.1` et les connexions locales à votre propre IP. Il est exclu du service continu pour éviter le bruit constant de `decoy_dns.js` et `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` dans le navigateur ne vient pas de Snort:** Snort fonctionne en mode passif et ne bloque pas les connexions. Si un domaine légitime (comme `netflix.com`) affiche `ERR_ADDRESS_INVALID`, AdGuard Home retourne `0.0.0.0` en utilisant `filtering.blocked_services.ids` ou une règle personnalisée à `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Validation à 1 Clic et à 1 Cleaner Reversion

* **Vérification complète:** Double-cliquez **`COMPROBAR_SNORT.cmd`** (ou exécuter) `verify_snort.ps1`), qui vérifie la suite complète **28/28** de La Forteresse (`test_fortress.ps1`), statut de `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 règles, lecture / rotation des devoirs `alert.ids` `Snort_Notify_Watcher`, pousser ntfy par Tor et manifeste SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) offre 12 options: statut, alertes, règles, configuration, vérification, service, rotation, notifications, intégrité, rapport, tâches et aide.
* **Réversion complète et non destructive:** Pour supprimer complètement Snort (tâches `SnortIDS`, `C:\Snort` et entrées ajoutées à `PATH`) restaurer `watchdog.ps1` et `fortress.manifest.json` **`AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` et `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Voir également le rapport de référence [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Relation avec `jpscalero/snort-fortress`:** Snort ids est également publié en tant que dépôt et publication indépendant (`jpscalero/snort-fortress` v1.1.0). Dans ce dépôt, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` et `snort-logrotate.ps1` sont identiques à cette version. `scripts/setup-snort.ps1` est l'implémentation canonique et `extras/snort/*.ps1` sont des enveloppes de compatibilité.
