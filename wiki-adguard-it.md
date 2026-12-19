# 🛡️ Manuale principale della fortezza DNS: AdGuard Home + Tor + Anti-DPI + Rye A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Aggiornato v2.2.10 (2026-12-18):** installatore verificato SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` non chiuso via Tor, tollerato Failsecure con vera sonda UDP, 55 regole Snort + `GESTOR_SNORT.cmd`, segreti CLI-free e 12 lingue. · [Lingue](Idiomas-it) · Guida all'installazione [Installation guide](Guia-de-Instalacion-it)


> **Guida di riferimento tecnico e operativo**
> **Progetto:** `adguardhome-tor-dns-fortress`
> **Autore:** [Jpscalero](https://github.com/jpscalero)
> **Ambiente di riferimento:** Windows 11 / 10 Pro / Enterprise (x64)
> **Licenza: MIT**

---

## 📑 Tabella dei contenuti
1. [Visione generale e filosofia del design](#1-visione-generale-e-filosofia-del-design)
2. [Minaccia e modello vettoriale Mitigazione](#2-mitigated-threat-and-vector-model)
3. Metodologia [e Diagramma di Architettura Multistrato](#3-metodologia-e-diagramma-di-architettura-multicapa)
4. [Analisi profonda di](#4-analisi-approfondita-dei-componenti) componenti
   * 4.1. Motore di base AdGuard Home
   * 4.2. Finger Tor (SOCKS5 + DNS.ion)
   * 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
   * 4.4. Rye (`ai_dns_guard.js`)
   * 4.5. Generatore di rumore (`decoy_dns.js`)
   * 4. Self-Reparation Watchdog (`watchdog.ps1`)
   * 4.7. IRS Liabilities and Security alerts (`Snort 2.9.x Win64 + Npcap`)
5. [La soluzione per il dirottamento della porta 53 su Windows 11 (`ipnathlp.dll`)](#5-il-pensionamento-della-porta-53-a-windows-11-ipnathlpdll)
6. [Guida alla distribuzione e all'installazione passo passo passo](#6-guida-alla-distribuzione-e-allinstallazione-passo-dopo-passo)
7. [Impostazione clienti e navigazione (Brave, Chrome, Firefox)](#7-impostazione-clienti-e-navigazione-brave-chrome-firefox)
8. [Performance e Caché Optimist](#8-ottimizzazione-ottimale-delle-prestazioni-e-dei-caché)
9. [Vivo Verificazione e Diagnosi Suite](#9-suite-di-verifica-e-diagnosi)
10. [Manutenzione, Copie di Sicurezza e Recupero](#dieci-copie-di-manutenzione-sicurezza-e-recupero)
11. [Risoluzione dei problemi Matrix (Troubleshooting)](#11-risoluzione-dei-problemi-matrix-troublehooting)

---

## 1. Visione generale e filosofia del design

Il sistema **AdGuard Home + Tor DNS Fortezza della privacy**è una stazione di difesa locale perimetrale progettata per trasformare qualsiasi workstation Windows in un nodo con**immunità dalla sorveglianza di massa**,**zero telemetria trapelata**,**Riempimento della censura totale da IAPA**e**protezione proattiva dalle minacce attraverso l'intelligenza artificiale**.

A differenza delle tradizionali impostazioni DNS, dove le richieste sono delegate ciecamente ai decisori pubblici di grandi società (Cloudflare, Google) o all'operatore di telecomunicazioni stesso (IAPA):
* **Zero Trust at Operator:** L'IAPA guarda solo il traffico TCP / UDP indistinguibile e crittografato alla rete Tor. Non riesco a leggere quali nomi di dominio consultazioni, che ora e quanto spesso.
* **Zero Fitted by Upstream Resolver: I server DNS finali** (Quad9, Cloudfrare o risoluzione ricorsiva utilizzando Unbound) ottengono richieste che emergono da nodi di uscita Tor isolati o remoti. Nessuno conosce il tuo vero indirizzo IP.
* **Zero Fugas di Methates (ECS):** L'intestazione *EDNS Customer Subnet* (ECS) è completamente mutilata. La tua subnet non e' mai stata inclusa nella consultazione.
* **Extreme Resiliency in 0 ms:** Grazie a una cache ottimistica nella memoria RAM (32 MB / > 100.000 logs), gli utenti navigano a velocità istantanea (0 ms) a consultazioni ripetute mentre la fortezza aggiorna i registri in background.

---

## 2. Mitigated Threat and Vector Model

| Vettore di minacce | Meccanismo di attacco tradizionale | Mitigazione Implementata al forte |
| :--- | :--- | :--- |
| **IAPA Spieling /**Data Retention | Registrazione passiva di consultazioni DNS UDP testo piatto (porta 53) e metadati di navigazione. |**Tunnel Tor SOCKS5**: Le consultazioni DoH viaggiano attraverso 3 salti ionizzati. Per IAPA, il traffico DNS locale non esiste. |
| Ispezione profonda del pacchetto **(DPI)** | Analisi di stato o ISP di SNI (*Server Name Indication*) e dirottamento RST. | **GoodbyeDPI + WinDivert**: frammentazione TCP a livello del kernel, ribaltamento di pacchetti SYN / ACK e falsificazione dell'intestazione host. |
| **Adattamento da**Correlazione del traffico | Modelli statistici di tempistica che associano l'attività di rete ad un'identità personale. |**Decoy DNS Whitewashing**: Asintomatic continua generazione di rumore DNS a fonti accademiche con *jitter* randomizzato da 20 a 55 secondi. |
| **Malware DGA e cattivo DNS Tunes**| Troyans che generano domini casuali di alto ordine per saltare le liste nere. |**Sentinel AI (Shannon Entropy)**: Rilevamento euristico di domini DGA con $H (X) > $3.8 e banditura preventiva istantanea con `NXDOMAIN`. |
| **Balizas C2 (Comando e Controllo)** | malware impianti emettendo *beacons regolare* a intervalli di tempo regolari. | **Sentinel AI (analisi delle variazioni temporali)**: Calcolo di deviazione standard ($\ sigma < 400\ testo {ms} $) a intervalli di consultazione. |
| **Port 53 dirottamento da Windows 11**| Il servizio `SharedAccess` (ICS / Hyper-V) blocca la porta 53 per AdGuard Home. |**Iniezione in `IcsDnsEnabled = 0`** Record: Disattivazione proxy DNS a `ipnathlp.dll` e assegnazione di socket esplicita. |
| **Faking e Faking**| Risposte DNS fraudolente (DNS Spoofing / man-in-the-Middle). |**DNSSEC Chiuso + Parallel DoH**: Convalida crittografica di RRSIG e Risoluzione Competitiva Multigiurisdizionale |

---

## 3. Metodologia e Diagramma di Architettura Multicapa

```mermaid
flowchart TD
    subgraph Host ["💻 Host locale (Windows 11)"]
        Browser["🌐 Browser (Brave / Chrome / Firefox)"]
        Decoy["🎲 Rumore DNS esca (decoy_dns.js)"]
        Apps["📦 Applicazioni di sistema"]

        Browser -->|Richiesta UDP/TCP 0 ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Jitter del traffico esca 20-55 s| AGH
        Apps -->|Richiesta UDP/TCP 0 ms| AGH

        subgraph LocalDefense ["🧠 Moduli di difesa locale"]
            Centinela["🤖 Sentinella IA (ai_dns_guard.js)<br/>• Entropia DGA di Shannon<br/>• Rilevamento beacon C2<br/>• Iniezione di regole NXDOMAIN"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Scansioni Nmap, SSH, RDP<br/>• Perdite DNS/DoT, WPAD, mDNS"]
            Watchdog["🐕 Watchdog auto-riparante (watchdog.ps1)<br/>• Monitoraggio servizi (Tor, AGH, GDPI, SnortIDS)<br/>• Arbitrato della porta 53"]
            Cache["⚡ Cache RAM ottimistica<br/>• 32 MB di RAM (~100k voci)<br/>• TTL ottimistico 1 min - 24 h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Monitora e ripara automaticamente| AGH
        Watchdog -.->|Monitora e ripara automaticamente| TorProxy
        Watchdog -.->|Monitora e ripara automaticamente| GDPI
        Watchdog -.->|Monitora e ripara automaticamente| Snort
        Snort -->|Avvisi DPAPI via SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Livello anti-ispezione (spazio kernel)"]
        GDPI["⚡ GoodbyeDPI (WinDivert64.sys)<br/>• Segmentazione TCP dei pacchetti SNI<br/>• Header Host falso<br/>• Offuscamento SNI"]
    end

    subgraph AnonymityLayer ["🧅 Livello di anonimizzazione (rete Tor)"]
        DoHBridge["🔌 Ponte DoH/Tor (127.0.0.1:5336)"]
        TorProxy["🧅 Gateway Tor SOCKS5 (127.0.0.1:9050)"]
        OnionDNS["🧅 Resolver DNS nativo Tor (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Rete esterna (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 principale + backup Cloudflare via Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare)<br/>• EDNS0 Padding + DNSSEC convalidato"]
        OnionNet["🧅 Rete Tor (servizi nascosti .onion)"]
    end

    AGH -->|Loopback DNS 5336| DoHBridge
    DoHBridge -->|SOCKS5 9050| TorProxy
    AGH -->|Richieste .onion| OnionDNS
    TorProxy -->|Tunnel cifrato a 3 salti| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Analisi approfondita dei componenti

### 4.1. Motore di base AdGuard Home
AdGuard Home agisce come il cervello coordinante dell'architettura:
* Profilo predefinito **(`tor`) + Profili commutabili:** AdGuard Home si risolve contro il ponte `127.0.0.1:5336` locale (`doh-tor-bridge.js`, HTTP / 2 sopra Tor SOCKS5 al backup Primary Quad9 e CloudFlare con *EDNS0 che batte* RFC 8467 e DNSSEC validazione). Opzionale, `scripts/apply-dns-profile.ps1 -Profile privacy` cambia il proprio ripetitore **Unbound** (`127.0.0.1:5335`).
* **metodi di fresatura EDNS:** con `edns_client_subnet.enabled = false`, le informazioni geografiche dell'utente non viaggiano mai a monte.
* blocco **Active AAAA (`aaaa_disabled: true`):** Nei sistemi in cui la connettività IPv6 viene eseguita in modo inconsistente dall'IAPA o dalla VPN, disabilitando le risposte AAAA neutralizza le perdite DNS su IPv6 (*IPv6 Leak*).
* **blocco TLDS ad alto rischio:** Sono automaticamente rifiutati dai domini `$deny` completati a `.zip` e `.mov` per prevenire *autograph phishing* ed eseguire file dannosi.

### 4.2. Ponte DoH su Tor (SOCKS5 + DNS.ion)
* **Perché no? `http_proxy` direttamente per DNS:**In AdGuard Home `http_proxy: socks5://127.0.0.1:9050` coprire solo il client di gestione HTTP (download di elenchi / aggiornamenti); `dnsproxy` Non può essere `socks5://` come DNS a monte. Ecco perché tutte le domande standard viaggiano da**`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** con rotazione `IsolateSOCKSAuth`.
* **Risoluzione del dominio nativo `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Qualsiasi tentativo di risoluzione di servizio nascosto `.onion` è diretto direttamente ed esclusivamente alla soluzione interna di Tor nella porta `5350`, consentendo l'accesso trasparente ai servizi di rete ioni da applicazioni supportate.

### 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
GoodbyeDPI funziona a livello del kernel utilizzando il controller `WinDivert.sys`. Esso mira a intercettare e modificare il traffico in uscita prima di toccare la scheda di rete fisica:
1. **Segmentazione del pacchetto SSI:** Dividere il pacchetto iniziale TLS Clientello in due parti al limite esatto in cui inizia l'intestazione Indicazione Nome server. I firewall di monitoraggio profondi (DPI) sperano di vedere il nome di dominio in un unico pacchetto contiguo. Quando vengono frammentati, analisti passivi non riescono a ricostruire il flusso e consentono la connessione a passare senza bloccarli.
2. **Iniezione di Host False Head a HTTP piatto:** aggiunge un intestazione con spazio aggiuntivo che denota le liste di blocco dei fornitori di Internet.

### 4.4. Rye (`ai_dns_guard.js`)
Un agente indipendente di intelligenza e risposta scritto a Node.js che monitora la registrazione degli eventi in tempo reale:
* **Detection of DGA (Domain Generation Algorithms) utilizzando Entropy di Shannon:**
Calcola il livello di incertezza dell'informazione del nome di dominio:
$H (X) = -\ somma   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $
Dove $P (x   i) $ è la frequenza di carattere di $x   i $on l'etichetta di dominio. Se entropia supera la soglia critica ($H (X) > $3.8) e la lunghezza è più di 12 caratteri (tipico delle famiglie ransomware come Locky, CryptoLocker o Necurs), il Sentinel inietta immediatamente una regola di blocco dinamica:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Rilevamento delle luci periodiche C2:**
Tracciare gli ultimi 10 timestamp per ogni dominio. Se un dominio ha una gamma media di $\ bar {t} < 30\ testo {s} $ e una deviazione standard di $\ sigma < 400\ testo {ms} $, classifica il modello come una comunicazione automatizzata del faro e taglia la connessione da 0 ms.

### 4.5. Generatore di rumore (`decoy_dns.js`)
* Emette traffico DNS sintetico e randomizzato a oltre 40 domini di alta reputazione (università internazionali: MIT, Stanford, Oxford, Cambridge Science repository: CERN, ArXiv, Wikipedia, Gutenberg e gli standard Internet: IETF, W3C, IANA, EFF).
* Utilizza un algoritmo di **Jitter Dynamic Gaussian** che varia da 20.000 ms a 55.000 ms, distruggendo qualsiasi possibilità che un osservatore esterno costruisca un grafo di attività dell'utente o deduca quando l'utente è attivo o assente dal suo computer.

### 4. Self-Reparation Watchdog (`watchdog.ps1`)
Un processo continuo di monitoraggio del loop viene eseguito sotto l'account `NT AUTHORITY\SYSTEM`:
1. Controllare ogni 15 secondi la ricettività della porta SOCKS5 di Tor (`127.0.0.1:9050`). Se vengono trovati 2 giudizi consecutivi, riavviare il servizio `tor` con la forza.
2. Esegue una consultazione di prova vivente con AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Se non hai risposta, resetta `AdGuardHome`.
3. Monitoraggio attivo della porta `53 UDP`. Se si nota che `svchost.exe` o un altro processo di sistema sta cercando di prendere il porto 53, neutralizza il processo di infran e resuscits la presa per AdGuard Home.
4. Mantiene `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` e, se Snort è installato, monitora il servizio NSSM `SnortIDS`, la crescita / esistenza di `C:\Snort\log\alert.ids` e l'orologio di `Snort_Notify_Watcher`.

### 4.7. IRS Liabilities and Security alerts (`Snort 2.9.x Win64 + Npcap`)
*  **Partner nativo:**`scripts/setup-snort.ps1` distribuzioni**Snort 2.9.x Win64**in modalità passiva sull'adattatore fisico LAN da**Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), coesistenza senza conflitto con `WinDivert64.sys` (`GoodbyeDPI`) e con una deviazione automatica da Winpchap x86 a `legacy-x86-winpcap-bak\`.
*  **55 regole locali (`config/local.rules`):** Essi rilevano l'accesso a domini monitorati, pings CRI a LAN, scansioni Nmap (SYN / FIN / XMAS / NULL / Payload), tentativi SSH (`:22`) e RDP (`:3389`), perdite DNS (`:53`) / DoT (`:853`), traffico `mDNS` / `LLMNR` / `NBT-NS` e attacchi `WPAD`.
* **Notifiche `ntfy` DPAPI tramite Tor (`scripts/snort-notify.ps1`) e Rotazione (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` sotto privilegi minimi (`S-1-5-19`), figura l'URL / argomento con DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`), igienizza gli ips interni e ruota il login compresso a `C:\Snort\log\archive\`. Una guida completa a [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-it).

---

## 5. Il pensionamento della porta 53 a Windows 11 (`ipnathlp.dll`)

### Diagnosi forense
Su Windows 11 e Windows 10, mentre consente componenti come **Hyper-V**,**WSL2**e**Mobile Wireless Coverage Zone (Hotspot)**, il sistema operativo genera adattatori di rete virtuali (come `vEthernet (Default Switch)`).

Per fornire connettività a questi adattatori virtuali, Windows avvia il servizio **`SharedAccess` (**). La libreria responsabile (`C:\Windows\System32\ipnathlp.dll`) contiene un server DNS proxy arcaico che si collega a `0.0.0.0:53 UDP` utilizzando la bandiera socket `SO_EXCLUSIVEADDRUSE`.

Questo crea due problemi catastrofici per qualsiasi server DNS locale:
1. Blocco di collegamento **per AdGuard Home:** AdGuard Home non può aprire `127.0.0.1:53` e `0.0.0.0:53` perché Windows nega loro l'accesso (`WSAEACCES` / Errore 10013). AdGuard Home rimane relegato ad ascoltare solo a IPv6 (`[::]:53`).
2. **Navigazione Caduta (`DNS_PROBE_POSSIBLE`):** Quando il browser (Brave, Chrome) invia domande IPv4, cadono nel proxy DNS di `SharedAccess`. Poiché questo componente di Windows non comprende la moderna `HTTPS` (Tipo 65) e la risoluzione asincrona di Chromium, le richieste sono appese tranquillamente, portando all'errore `DNS_PROBE_POSSIBLE`.

### I binari Windows della soluzione Secure Without Touch (`ipnathlp.dll`)
Utilizzando l'analisi binaria delle stringhe `ipnathlp.dll`, è stata identificata la chiave di registrazione nativa di Windows 11: **`IcsDnsEnabled`**. `ServiceDll` non è modificato o renombra.

Quando si applicano i seguenti comandi ad alta PowerShell, il DNS proxy di Windows sarà disattivato in modo permanente senza influire sui file protetti dal sistema:

```powershell
# 1. Desactivar el proxy DNS interno de SharedAccess (sin alterar ServiceDll)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force

# 2. Eliminar los desencadenadores RPC que reactivaban el servicio
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled

# 3. Finalizar cualquier proceso svchost (SharedAccess) que retenga el puerto 53 (nunca Dnscache)
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

Dopo aver applicato questo, la porta 53 è gratuita al 100% in modo che AdGuard Home si collegherà esclusivamente a:
* `127.0.0.1:53` (UDP e TCP)
* `::1:53` (UDP e TCP)

---

## 6. Guida alla distribuzione e all'installazione passo dopo passo

### Passo 1: Repositore di chiusura
Aprire PowerShell come **Amministratore** e progetto clone:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Fase 2: Eseguire l'installazione automatizzata
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
L'installatore deve essere eseguito di conseguenza:
1. Neutralizzazione di `SharedAccess` in registrazione (senza alterare `ServiceDll`).
2. Copia di una configurazione `C:\AdGuardHome\AdGuardHome.yaml` armata.
3. Distribuzione degli script `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` e `decoy_dns.js`.
4. Collegamento di adattatori non-loopback attivati a `127.0.0.1` (`::1` solo se è attivato IPv6) e cipher DPAPI di `config\.env`.
5. Registrazione delle attività programmate (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) e, se `-IncludeSnort` indica, integrazione completa di **Snort ids** (`scripts\setup-snort.ps1`).
6. Sistema acquistato cache DNS (`Clear-DnsClientCache`) ed esecuzione dei controlli **28**.

---

## 7. Impostazione clienti e navigazione (Brave, Chrome, Firefox)

### Per i navigatori di cromo (Brave, Google Chrome, Microsoft Edge)
1. **Evitare DoH forzato interna su IPS numerico:**
Il cromo convalida rigorosamente i certificati SSL quando si utilizza DNS-Over-HTTPS direttamente. Per sfruttare al meglio la pipeline Tor della fortezza a 0 ms:
   * Vai a: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * In **utilizzando**sezione DNS sicura, selezionare**"con il provider di servizi corrente"** (o rimuoverlo per un uso chiaro del sistema operativo `127.0.0.1`).
2. **ha crittografato il cliente Ciao (ECH):**
Brave e Chrome hanno supporto ECH. A seguito della risoluzione di HTTPS (Tipo 65) di AdGuard Home con i parametri del server a monte, il browser negozierà automaticamente ECH con i siti supportati (come CloudFlare e GitHub), cifrando la SNI nella stretta di mano TLS.
3. Rilancio **del Browser:**
Seguendo l'installazione della fortezza, è **fondamentale** per ripristinare l'intero processo del browser (`brave://restart` o `chrome://restart`) per svuotare gli strumenti delle prese di memoria.

---

## 8. Ottimizzazione ottimale delle prestazioni e dei Caché

Una preoccupazione comune per le consultazioni DNS in tutta la rete Tor è la latenza (150 ms - 400 ms per 3 circuiti di salto). Tale architettura risolve l'impatto sulla navigazione utilizzando una strategia di cache **a due livelli**:

1. **Cache Generoso Dimensioni:** `cache_size: 33554432` (32 Megabyte in RAM, sufficiente per mantenere più di 100.000 nomi di dominio).
2. **Caché Optimma (`cache_optimistic: true`):**
Quando il TTL scade da un dominio già consultato, AdGuard Home **offre la risposta immediata a 0 m** al browser dalla memoria e, allo sfondo, invia la query attraverso Tor per rinnovare il registro. L'utente non percepisce mai il ritardo del circuito Tor.
3. **TTL Minimo Forzato (`cache_ttl_min: 300`):**
Previene microscopiche TT (30 secondi) forzando inutili risoluzioni ripetute.

---

## 9. Suite di verifica e diagnosi

Il repository include uno strumento di monitoraggio `scripts\test_fortress.ps1` integrale. Fallo in qualsiasi momento:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Risultati del test di riferimento:
```text
==========================================================
   🛡️ FORTRESS HEALTH & SECURITY DIAGNOSTIC SUITE        
==========================================================

[1] Puerto 53 UDP vinculado exclusivamente a AdGuard Home... OK
[2] Túnel Tor SOCKS5 en escucha (127.0.0.1:9050)... OK
[3] Puerto DNS nativo de Tor en escucha (UDP 127.0.0.1:5350)... OK
[4] Resolución DNS local en 127.0.0.1:53 (github.com)... (159ms) OK
[5] Resolución nativa de dominios Tor .onion (Virtual IP 10.x.x.x)... OK
[6] Bloqueo activo de telemetría y dominios de riesgo (NXDOMAIN)... OK
[7] Servicio GoodbyeDPI (Anti-DPI / WinDivert)... OK
[8] Centinela AI de detección DGA/C2 (ai_dns_guard.js)... OK
[9] Generador de tráfico señuelo anti-fingerprinting (decoy_dns.js)... OK
[10] Neutralización de secuestro de puerto 53 (SharedAccess/ICS)... OK

La suite completa actual incluye **28 comprobaciones** (puente DoH `5336`, `CookieAuthentication`, bloqueo DoQ/DoH, ACL `.env`, integridad Authenticode, etc.):
==========================================================
   ✅ SUITE COMPLETADA (28/28): FORTALEZA 100% ACTIVA
==========================================================
```

Per convalidare in modo indipendente che non ci sono perdite, cache fuorviante o servizi interrotti (negativo anti- `8.8.8.8` / `853`, `dnssec-failed.org`, IP Tor effettivo, crescita in byte di `alert.ids`, recupero distruttivo `Stop-Service` e integrità **[Controlli](Verificacion-Cero-Confianza-y-Auditorias-it)**.

---

## Dieci. Copie di manutenzione, sicurezza e recupero

### Copia di sicurezza rapida
Eseguire con PowerShell per eseguire il backup della configurazione e delle regole:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Verifica dei registri in tempo reale
* Log **di Watchdog:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log di Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log da Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* Avvisi push **Sicurezza e Watcher:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Risoluzione dei problemi Matrix (Troubleshooting)

| Sintomi osservati | causa probabile radice | Soluzione immediata |
| :--- | :--- | :--- |
| Il browser visualizza `DNS_PROBE_POSSIBLE` durante l'apertura di qualsiasi web. | Il browser ha prese residue aperte o `SharedAccess` ha preso la porta 53. | 1. Eseguire `scripts\test_fortress.ps1`. <br/> 2. Riavviare il browser con `brave://restart`. <br/> 3. Purge cache di Windows con `Clear-DnsClientCache`. |
| La porta SOCKS5 `9050` dà un errore di connessione. | Il servizio di Tor è stato o sta attualmente subendo un aggiornamento al suo consenso di rete. | Eseguire `Restart-Service tor -Force` e attendere 5 secondi per impostare tutti i 3 salti. |
| AdGuard Home non inizia con "porta in uso". | Un altro processo o servizio di Windows sta cercando di aprire la porta 53. | Eseguire il passo 1 di `scripts\install_fortress.ps1` per assegnare la porta esclusivamente a AdGuard Home. |
| Le pagine caricano lentamente al primo accesso dopo aver acceso il PC. | La cache di AdGuard Home è fredda e Tor sta negoziando i suoi primi circuiti DoH. | Normale per i primi 60 secondi dopo l'inizio. Una volta riempita la cache ottimista, le risposte vengono consegnate a 0 ms. |
| Il browser visualizza `ERR_ADDRESS_INVALID` in un servizio dedicato (p. 3) e. g `netflix.com`). | Snort è passivo e non blocca il traffico. AdGuard Home restituisce `0.0.0.0` utilizzando `filtering.blocked_services.ids` o una regola locale. | Controllare `filtering.blocked_services.ids` a `C:\AdGuardHome\AdGuardHome.yaml` (o pannello web) e eseguire `Clear-DnsClientCache`. |
| `snort.exe -V` o `SnortIDS` Non riuscita da DLL Winpchap x86 o Driver Npcap. | L'installatore Snort Win64 lascia DLL x86 a `C:\Snort\bin\`. | Funziona `scripts\setup-snort.ps1` (rimozione DLS x86 e sfida `C:\Windows\System32\Npcap` a `PATH` senza toccare `WinDivert`) e valida con `COMPROBAR_SNORT.cmd`. |
| Senza Internet al portale universitario / cattività o alla luce di una VPN. | `failsafe-dns.ps1` vede `127.0.0.1:53` vivo (non emergenza), sovrascrive il DNS VPN o blocca lo scontro `:53` / NRPT o `HaGeZi filter_52` / `GoodbyeDPI` / Tor con la rete. | Applicare la coesistenza (`-Profile censorship` + `tor-bridges.ps1` + VPN eccezione) o una pausa chiara delle attività di monitoraggio + `failsafe-dns.ps1 -Restore`. Vedere [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-it). |
| Tutto il DNS esterno dà `SERVFAIL` dopo l'inizio o il cambiamento di orologio / ibernazione. | Orologio di sistema rapido (invalid DNSSEC / Tor), profilo `privacy` con UDP `:53` catturato o vecchie prese dopo Dock / ibernazione. | Ora sincronizzata (`w32tm /resync /force`), tornare a `-Profile tor` se sei rete pubblica, o ripristinare `tor` e `AdGuardHome_Fortress_DoHBridge`. |

---

*Manuale preparato e mantenuto da [Jpscalero](https://github.com/jpscalero). Progetto protetto con licenza open source MIT.*
