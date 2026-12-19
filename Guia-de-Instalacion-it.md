# Guida all'installazione rapida 🚀 (1-Click)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Aggiornato per **v2.2.10** · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Questa guida descrive la procedura per la distribuzione della fortezza DNS in una stazione Windows 11 o Windows 10 da zero.

---

## 📋 Requisiti precedenti

1. **Sistema operativo:** Windows 11 o 10 (64 bit).
2. **PowerShell:** Versione 5.1 (Windows) o PowerShell 7 +.
3. **Il software di base raccomandato:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extract in `C:\AdGuardHome` (automaticamente scaricato e verificato (SHA-256 + Authenticode) da `INSTALAR-TODO.cmd` se mancante).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Per installare come servizio (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Per installare come servizio (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Per il ponte DoH / Tor (`5336`), Rye AI e Fancy Traffic.
   *  **Opzionale (ids passivi):** **[Npcap](https://npcap.com/)** (con *Supporto Loopback*) + **Snort 2.9.x Win64** in `C:\Snort` per attivare la rete locale e perdite con [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-it).

---

## Installazione automatica ⚡

### Opzione A - Installazione ad un passo (Nuova attrezzatura, consigliata v2.2.10)
Fai doppio clic su **`INSTALAR-TODO.cmd`** nella radice del repository: eleva i privilegi, scarica **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** e **GoodbyeDPI 0.2.2** con **SHA-256 fissato e Authenticode** verificato (interrompe con codice 1 se non coincidono), completa la procedura guidata di AdGuard Home via API senza aprire il browser e senza passare password da riga di comando (file effimero con ACL `SYSTEM`/`Administradores`), applica la fortezza e verifica il risultato. Snort è facoltativo e viene richiesto alla fine.

> **Notizie di sicurezza v2.2.10:** `asistente-adguard.ps1` scrive la password effettiva (`$panelSecret`) in `PANEL-CREDENCIALES.txt` con ACL corazzato e rimuove la variabile di memoria. `snort-notify.ps1` crea un `.curlcfg` vuoto, convalida ACL con ASI reali e `$LASTEXITCODE` e solo allora scrive le credenziali. Hashes SHA-256 identico repo ↔ `C:\Snort` (CRLF) e `VER_SNORT.exe` senza segno ritirato `failsafe-dns.ps1` utilizza la sonda UDP reale con 6.5 s di timeout e reattempts `test_fortress.ps1` supporta `-Pause` Il collettore SHA-256 riacquista alla fine. Il manuale con `INSTALAR.cmd` rimane disponibile come Option B.

### Opzione B - avanzato PowerShell (installazione manuale)
1. Apri. **PowerShell come amministratore** (a destra cliccare sul menu Home >) *Terminal (Amministratore)* o *Windows PowerShell (Administratore)*).
2. clonare il repository ufficiale:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Eseguire lo script di installazione (add `-IncludeSnort` se si dispone di Npcap / Snort e si desidera integrare gli id nello stesso passaggio):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

Lo script si occuperà automaticamente di:
* Applicare la registrazione `IcsDnsEnabled` fix alla porta 53 (senza cambiare `ServiceDll`).
* Partenza `AdGuardHome.template.yaml`, DoH / Tor bridge (`5336`), Rye AI, Decoy, Watchdog e `fortress-analyzer.ps1`.
* Configurare tutti gli adattatori attivi non-loopback al target `127.0.0.1` (`::1` solo se è attivato IPv6) e stringere protocolli (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Per capire i segreti di `config\.env` con **DPAPI** (`protect-env-secrets.ps1`), ACL schermati / SHA-256 (`protect-fortress.ps1`) e applicare regole firewall anti-leaking (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Per creare attività programmate (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, rotazione opt-in) e integrare in modo facoltativo **Snort ids** (`scripts\setup-snort.ps1`).
* Per lanciare la suite di diagnosi `test_fortress.ps1` (controlli **28**).

### Opzione C - Aggiungere o aggiornare Snort 2.9.x IDS (55 regole) indipendentemente
Se la Fortezza è già installata e si desidera aggiungere il mantello scant passivo:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## Controllo di stato 🧪

* **fortezza DNS completa (28 / 28 assegni):**Fare doppio clic su**`COMPROBAR.cmd`** o eseguire:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + 1-click fortezza:**Fare doppio clic su**`COMPROBAR_SNORT.cmd`** (o `GESTOR_SNORT.cmd` per le 12 opzioni di gestione) o eseguire:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Se tutti i test segnano `OK`, la vostra attrezzatura è 100% armata. Per invertire solo Snort senza toccare AdGuard, Tor e GoodbyeDPI, eseguire `.\revert_snort.ps1`.
