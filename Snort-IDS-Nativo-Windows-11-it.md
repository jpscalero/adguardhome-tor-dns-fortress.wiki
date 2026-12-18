# 🔎 Snort 2.9.x IDS Nativo di Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Aggiornato a **v2.2.10** · [Lingue](Idiomas-it)

> **Cap di rilevamento passivo in tempo reale perimetrale (`Snort 2.9.20-WIN64 GRE` + `Npcap`), coesistenza senza conflitti `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) e `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Perché Snort 2.9.x Win64 in modalità passiva (e non Snort 3)?

Su Windows 11, **Snort 3 non ha un supporto** nativo stabile al di fuori di WSL / Linux. Il ramo **Snort 2.9.x Win64** (verified about `2.9.20-WIN64 GRE Build 82`) offre la cattura nativa utilizzando **Npcap** senza virtualizzazione o sovraccarico di rete ed eseguire come servizio Windows (`SnortIDS`) con ridotto consumo di RAM.

| Decisione tecnica | Attuazione alla fortezza | Motivazione |
| :--- | :--- | :--- |
| **IDS Engine** | `Snort 2.9.20-WIN64` a `C:\Snort\bin\snort.exe` | Stabilità naturale x64 con preprocessori `sf_engine.dll` / `sf_*.dll` |
| **Driver cattura** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Coesiste NDIS LWF con `WinDivert64.sys` (`GoodbyeDPI`) |
| **Modalità di funzionamento** | ids passivi (`-A fast` a `C:\Snort\log\alert.ids`) | Rischio zero di bloccare la porta `53` o il degrado della latenza DNS |
| **Notifica sicura** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**fallito - chiuso**) | Senza fallback silenzioso a `https-direct` solo opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` gruppo anti-spam scoppia |

---

## 2. Architettura e integrazione con la fortezza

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

## 3. Distribuzione automatizzata

Lo script [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (o master installer con `-IncludeSnort`) automatizza l'integrazione completa in Windows 11 / 10:

1. **Pre-flight senza conflitto:** verifica `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` alla porta `53` e automatizza l'attuale subnetwork LAN, la porta di collegamento e l'interfaccia `\Device\NPF_{GUID}` attivata.
2. **DLS Mitigation x86:** L'installatore ufficiale Snort 2.9.20 Win64 copia 32-bit DLS Winpchap (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) a `C:\Snort\bin\`. L'integratore li rimuove automaticamente a `C:\Snort\bin\legacy-x86-winpcap-bak\` e sfida `C:\Windows\System32\Npcap` a `PATH` e `AppEnvironmentExtra`.
3. Configurazione convalidata **:** Genera `C:\Snort\etc\snort.conf` da `config/snort.conf.template` (con `config checksum_mode: none` per tollerare *TCP checksum offload*) e installa `config/local.rules` (55 regole). Valido con `snort.exe -T -c C:\Snort\etc\snort.conf`.
4.  **Servizio e attività:** Registrazione `SnortIDS` traccia **NSSM** (`AppDirectory=C:\Snort\bin` Unità `npcap`), compiti `Snort_Notify_Watcher` (minimo privilegi) `S-1-5-19`), `Snort_LogRotate` e `Snort_Health` (ogni 5 min, mutex) `Global\\FortressSnortService` con watchdog), fisso Npcap `AdminOnly=1` e aggiornamenti `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` e `snort-manager.ps1` coincidere con il fratello del repository `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. Le 55 regole locali (`config/local.rules`)

Tutte le regole utilizzano variabili dinamiche (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), formato linea e gamma `SID 1000001` - `1000112`:

| Gamma SID | Categoria | Cosa sta raccogliendo? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | Domini di monitoraggio **** | HTTP / SNI / Accesso DNS a `facebook`, `instagram`, `tiktok` e `pastebin.com` |
| `1000010`–`1000011` | LAN ICMP **/** esterno | `echo-request` tra `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) e pings esterni |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NULL e payload sondaggi `Nmap` a `:53` / `:80` di `$LOCAL_IP` e spazzamento `$HOME_NET` |
| `1000030` | **Accesso SSH** | TCP tenta di portare `22` della macchina protetta |
| `1000040` | **Accesso RDP** | TCP tenta la porta `3389` a `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | Porta di traffico UDP / TCP `53` da `$HOME_NET` a server diversi da `127.0.0.1`, `$GATEWAY_IP` e `$LOCAL_IP` |
| `1000060`–`1000062` | **scoperta locale** | Traffico multicast / broadcast `mDNS` (`5353`), `LLMNR` (`5355`) e `NBT-NS` (`137` / `138`) in LAN |
| `1000070`–`1000071` | **Attacco WPAD** | Consultazioni HTTP / DNS o richieste con `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Ports Fortress** | DoT (`853`) tentativi in uscita e all'esterno di porte interne (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Regole estese (2.2.7 +)** | Forza lorda SSH / RDP, scansioni ICMP e Food, accessi esterni remoti, Telnet / FTP / SMB / RDP / VNC / SSDP a Internet, porte backdoor, esfiltrazione ICMP (`1000103` ora `dsize:>512` rev: 2) e utenti sospetti |
| `1000110`–`1000112` | **Scarica HTTP** | `.exe`, `.ps1` e `.bat` all'estremità effettiva dell'URI utilizzando `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) senza falso `.battery` o `/exec` |

---

## 5. Avvisi push sicuri (`snort-notify.ps1`), Rotazione e Watchdog

* **Crittografia epica ad alta entropia con DPAPI:** Quando viene distribuito, viene generato un argomento randomizzato a 128 bit (`fortress-snort-<32 hex>`) con `DPAPI LocalMachine` a `C:\Snort\etc\notify.env` (`ACL` limitato a `SYSTEM`, `Administradores` e `SERVICIO LOCAL` / `S-1-5-19`).
* **Protezione della privacy (v2.2.10):** con `SNORT_NTFY_VIA_TOR=1` (combinazione) **non ha un Fallback automatico a `https-direct`**. L'invio diretto è consentito solo con `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (opt-in esplicito che espone l'IP effettivo) o indipendentemente senza Tor. Ogni tentativo utilizza `--max-time 8` con 2 tentativi e una credenziali SOCKS5 (`--proxy-user`) per forzare un altro circuito. Se Tor non riesce si registra `[WARN]` con il bug e gli eventi eccezionali con backoff di 60 s per evitare di bloccare la lettura di `alert.ids`. L'URL / argomento e token non sono mai passati alla riga di comando (file di tempo con ACL ristretto cancellato da `finally`).
* **Riempimento v2.2.10:** il file di tempo `.curlcfg` è creato vuoto, si fonde con `icacls` utilizzando ASids attuali (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) e solo le copie sono scritte se `$LASTEXITCODE` è 0 (se si perde: `acl-failed-<código>`) `VER_SNORT.exe` (Unsigned WinForms Visor, `FileVersion 0.0.0.0`) è stato ritirato da `C:\Snort` e conservato come uno schienale esterno. utilizzare `COMPROBAR_SNORT.cmd` o `GESTOR_SNORT.cmd`.
* **Antispam e privacy:** lampi di allarme dell'uva (soppressione DY del generale `20 s` / `60 s` alla scoperta di LAN e superiore di 6 spedizioni ogni `15 s`) e nasconde otteti interni (`LAN(.xxx)`, `LAN-IPv6`).
* **rotazione completa:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) `03:30` e ogni `6 horas`: comprimere `alert.ids` mentre passa `10 MB` in `C:\Snort\log\archive\alert-*.ids.zip` (retiene 14), purge cattura `snort.log.*` più di 24 h, **conserva l'ultimo 10 NSSM login** (`snort-service.stderr-*` / `stdout-*`) e `notify\snort-notify.log` rotto a `.old` se più di 1 MB.
* **Watchdog (`watchdog.ps1`) e `Snort_Health`:** guarda entrambi `SnortIDS`, `snort.exe`, `alert.ids` e `Snort_Notify_Watcher`. condividere il mutex `Global\\FortressSnortService` in modo da evitare di riavviare il servizio contemporaneamente. Il cane da orologio riavvia anche Tor se la sua uscita non riesce.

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

## 6. Interfacce e vincoli NPF su Windows 11

| Interfaccia NPF | Utilizzare la fortezza | Note e vincoli |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **servizio continuo `SnortIDS`** | Cattura del traffico LAN, perdite e traffico multicast / broadcast da terzi (p. 3) e. g mDNS). In Wi-Fi *e* (`Dot11Support=0`) adattatori, firmware 802.11 scarto unicast destinato esclusivamente ad altri MTS LAN |
| `\Device\NPF_Loopback` | **Controllo tempestivo su richiesta** | Cattura `127.0.0.1` e connessioni locali al proprio IP. È escluso dal servizio continuo per evitare rumori costanti da `decoy_dns.js` e `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` nel browser non proviene da Snort:** Snort opera in modalità passiva e non blocca le connessioni. Se un dominio legittimo (come `netflix.com`) mostra `ERR_ADDRESS_INVALID`, AdGuard Home sta ritornando `0.0.0.0` utilizzando `filtering.blocked_services.ids` o una regola personalizzata a `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Validazione a 1 conversione Clic e Cleaner

*  **Verifica completa:** Doppio clic **`COMPROBAR_SNORT.cmd`** (o correre) `verify_snort.ps1`), che controlla la suite completa **28/28** da La Fortezza (`test_fortress.ps1`), stato di `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 regole, lettura / rotazione di `alert.ids` compiti `Snort_Notify_Watcher` ♪ ntfy di Tor e manifesto SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) offre 12 opzioni: stato, avvisi, regole, configurazione, verifica, servizio, rotazione, notifiche, integrità, report, attività e aiuto.
*  **Reversione completa e non distruttiva:** Per rimuovere completamente Snort (`SnortIDS` attività, `C:\Snort` e ingressi aggiunti a `PATH`) ripristino `watchdog.ps1` e `fortress.manifest.json` originale originale **Non toccato `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` e `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Vedi anche il rapporto di riferimento [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Rapporto con `jpscalero/snort-fortress`:** Snort ids è anche pubblicato come repository indipendente e rilascio (`jpscalero/snort-fortress` v1.1.0). In questo repository, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` e `snort-logrotate.ps1` sono identici a quella versione. `scripts/setup-snort.ps1` è l'implementazione canonica e `extras/snort/*.ps1` sono wrapper di compatibilità.
