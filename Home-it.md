# 🛡️ Benvenuti a AdGuard Home's Wiki + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Versione documentata: v2.2.10 (2026-12-18)** · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Guida all'installazione](Guia-de-Instalacion-it)

Benvenuti nella documentazione ufficiale e completa del progetto **`adguardhome-tor-dns-fortress`**, un'architettura con elevata privacy, censura elusione, mitigazione anti-leaking e schermatura perimetrale per Windows 11 e 10 workstation e reti.

---

## Indice tematico della documentazione 📚

### 📖 [Manuale principale della fortezza (wiki- adcare)](wiki-adguard-it)
Il principale documento enciclopedico che si consolida in un unico articolo: filosofia di progettazione, modello di minaccia, diagrammi di topologia, formule matematiche di rilevamento DGA, ottimizzazione della cache, installazione e matrice di monitoraggio.

---

### 🏛️ Architettura e sicurezza
* **[Architettura e flusso dati](Arquitectura-y-Flujo-de-Datos-it):** Schema di sequenza temporanea (Sirena) con percorso di pacchetto dall'applicazione al ponte DoH / Tor, Unbound fase ricorsiva e passiva Snort ids.
* **[Snort 2.9.x IDS Nativo di Windows 11](Snort-IDS-Nativo-Windows-11-it):** Integrazione passiva con **Npcap** coesistenza con `WinDivert` (GoodbyeDPI), 55 regole locali (`config/local.rules`), `ntfy` DPAPI avvisi via Tor e reversione pulita (`revert_snort.ps1`).
* **[Riptografia DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-it):** catena di fiducia crittografica (KSK, ZSK, RRSIG) e neutralizzazione del dirottamento commerciale di domini inesistenti da parte degli ISP.
* **[Final Port 53 soluzione su Windows 11](Solucion-Puerto-53-Windows-11-it):** procedura forense di basso livello e ingegneria inversa di `ipnathlp.dll` per risolvere il dirottamento di `SharedAccess` (ICS / Hyper-V).

---

### Intelligenza e filtraggio 🧠
* **[Sentinel AI e Seat Traffic](Centinela-AI-y-Trafico-Senuelo-it):** spiegazione matematica del calcolo Entropy di Shannon per il malware DGA e il sistema di rumore fai da te con jitter dinamico (20-55s).
* **[Liste nere e](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) Threat Feed:** Active Filter Directory, AdGuard Home sintassi avanzata delle regole e sottoscrizioni dei feed di intelligenza (URLhaus, ThreatFox).

---

### 🚀 Distribuzione e indurimento
* **[Guida all'installazione rapida (1-Click)](Guia-de-Instalacion-it):** Deployment 1-Click con **`INSTALAR-TODO.cmd`** (SHA-256 / Authenticode check, AdGuard Home assist senza browser e password alla riga di comando, profili DNS, Snort opzionale e 28 check suite).
* **[Hardening Sailors e](Hardening-Navegadores-y-Sistemas-it) Systems:** Configurazione ottimale del client crittografato Brave, Chrome, Edge e Firefox Ciao (ECH) Disattivazione automatica di LLMNR, NetBIOS e WPAD con Windows.
* Integrazione **[nei dispositivi mobili Router e](Integracion-en-Router-y-Dispositivos-Moviles-it):** Come proteggere l'intera rete domestica (Smart TV, console, Android mobile e iOS) e la configurazione del tunnel mobile con WireGuard / Tailscale.

---

### 📊 Operazioni e Metriche
* **[Benchmarks e test di latenza](Benchmarks-y-Pruebas-de-Rendimiento-it):** misura tempo di risposta empirica (0 ms in RAM cache), impatto della memoria (± 180 MB per l'intera suite) e script di login automatizzato.
* **[Operativo e Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery-it): Procedure operative standard** (SOP), aggiornamento senza dati, rotazione del circuito di Tor e giochi di recupero di incidente.
* **[University Networks, VPN e](Redes-Universitarias-VPN-y-Cortes-de-Red-it) Connecting Cortes:** diagnosi completa del campus (*eduroma*), portali prigionieri, VPN *Split-DNS* / *Kill-Switch* con dNS fortezza e altri tagli Internet.
* **[Verifica della fiducia zero (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-it):** 8 test empirici esterni e distruttivi (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) per verificare che nulla sia simulato.

---

## ⚡ Link e risorse esterne
* Repositore ufficiale 📂 [a GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Suite Diagnostica Vivente (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Profilo dell'autore (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (chiusura dell'audit)

* Assistente Credenziali **:** `asistente-adguard.ps1` scrive la password del pannello effettivo (`$panelSecret`) a `PANEL-CREDENCIALES.txt` dopo aver schermato ACL, pulisce la variabile di memoria e verifica `$LASTEXITCODE`.
* **ACL non riuscito-chiuso nelle notifiche:** `snort-notify.ps1` crea un `.curlcfg` vuoto, applicando `icacls` con ASids validi (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), controlla `$LASTEXITCODE` e solo poi scrive le credenziali. Se ti manca il ritorno `acl-failed-<código>`.
* **Parità e pulizia a `C:\Snort`:** EOL CRLF impostato su `.gitattributes`, identico SHA-256 hashes su 9 file condivisi, `VER_SNORT.exe` (senza segno) rimosso e supportato e `AdGuardHome.exe` v1.0.2 firmato documentato contro pin v1.0.0.
* **UX e lint:** `test_fortress.ps1` aggiunge i blocchi `-Pause` e interattivo / PSSA esclude `.git`, `node_modules` e `dist` `tools/check-i18n.py`, richiede sezioni parity ≥ 80% e versione attuale. traduzione completa in 12 lingue Repository e Wiki.

### v2.2.9 - base ereditata (audit precedente)

* **Protezione della privacy:** `snort-notify.ps1` non ha un Fallback silenzioso a `https-direct` con Active Tor. solo con `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Ritiro puntato, credenziali rotative SOCKS, backoff 60 s e sempre registrato `[WARN]`.
* Installatore di controllo **:** `descargar-componentes.ps1` risolve la versione e SHA-256 (AdGuard Home v1.0.0, Tor 16.0.4, GoodbyeDPI 0.2.2) e Authenticode validi da `AdGuardHome.exe` Abort con il codice 1 se qualcosa non corrisponde.
* **Segreti protetti: password** per file effimeri con ACL esclusivo e ACL immediato con `PANEL-CREDENCIALES.txt` e `.env` Senza `-SkipEnvAcl`.
* Tollerante di sicurezza **:** sonda DNS UDP reale con `TimeoutMs=6500`, reattempts e controllo di servizio / SOCKS 9050 prima di attivare l'emergenza.
* Unified **Snort:** 55 regole sintonizzate (`1000103` e `1000110` - `1000112` rev.2), rotazione del registro NSSM, mutex watch dog / `Snort_Health`, `verify_snort.ps1` e `snort-manager.ps1` allineati con `jpscalero/snort-fortress` v1.1.g.
* Qualità **e 12 lingue:** CI con BOM universale, blocco PSSA, validatore di versione, collegamenti e i18N. documentazione in 12 lingue nel repository e coprire per lingua in questo Wiki ([](Idiomas-it) languages).
