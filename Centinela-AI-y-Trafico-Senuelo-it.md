# 🤖 Sentinel AI e Fan Engine

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Aggiornato v2.2.10 (2026-12-18):** Harden Secret Management (senza password / gettoni in linea di comando, file effimeri con ACL esclusivo, `.env` protetto) e `AI_MODE=off` trasparenza quando non c'è Gemini / Olama impostato. [Lingue](Idiomas-it) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


La fortezza incorpora due moduli autonomi progettati per fornire una difesa attiva intelligente con intelligenza artificiale e effusazione statistica di navigazione.

---

## 🛡️ 1. Rye (`ai_dns_guard.js` v2.1)

L'AI Sentinel è un demone di sfondo proattivo che monitora il querylog *(*) di AdGuard Home attraverso la sua API REST interna in tempo reale. Combina matematica dell'informazione, analisi di modelli temporanei e intelligenza artificiale generativa.

### A. Algoritmo di rilevamento DGA a Raiz Domination (Shannon's Entropy)
Il malware moderno utilizza algoritmi di generazione di dominio (*Domain Generation Algalities* o DGA) per contattare i propri server di comando e controllo (C2) evitando le liste nere statiche.

Entropy di Shannon misura il tasso di casualità o disturbo dell'informazione in una sequenza di caratteri:

$H (X) = -\ somma   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $

* Domini umani legali **:** ha strutture lessiche leggibili (e. g. `wikipedia.org`, `github.com`) con una tipica entropia tra $2.1 e $3.2.
* Domini **DGA / Malware: Catene pseudo-randomatori** (e. g. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) con un'entropia tipicamente superiore a $3.85.
* **Estrazione intelligente del dominio Apex (`extractApexLabel`):** A differenza di algoritmi ingenui che ispezionano il primo sottodominio (che conduce a piattaforme cloud positive false come Cloud Run, AWS o Azure che assegnano hash ids ai contenitori), il Sentinel rimuove il dominio radice registrabile effettivo (SLD) considerando ccTLDs (`.co.uk`, `.com.es`, ecc).

### B. Analisi euristica del faro periodico c2 (Beaconing)
Molti impianti di intrusione avanzata (Cobalt Strike, Havoc Demon, Empire e Bank Trojans) emette impulsi di beacon regolari alla loro infrastruttura C2 ogni $N $seconds.

Il Sentinel registra i sigilli temporali di ogni dominio non benigno in un record di memoria temporale:
1. Misura gli intervalli tra consultazioni consecutive ($\ Delta t   i = t   i - t   {i-1} $).
2. Se le consultazioni si verificano all'interno della gamma beacon (tra $10\ text {s} $300\ text {s} $), calcola la deviazione standard **($\ sign $)** retard (*jitter*):
$$\ sigma =\ sqrt {\ frac {1} {N}\ somma   {i = 1} {N} (\ Delta t   i -\ bar {t}) {2} $
3. Una bassa deviazione standard ($\ sigma < 4.0\ text {s} $) indica una cadenza meccanica generata dalla macchina, attivando un allarme per il beacon C2.

### C arbitrato contestuale con Gemini AI
Quando un dominio è elencato come sospettato dall'alta entropia o dal faro periodico:
1. **sbloccato**: Il dominio e le sue metriche vengono inviate all'API **Gemini AI** (routed through Tor SOCKS5 quando `AI_USE_TOR=1` con l'API di crittografia `config/.env` di DPAPI) utilizzando un prompt degli analisti forensi di minaccia.
2. **Cloud Infrastructure Consciousness**: Il modello distingue tra i legittimi cloud pit (Cloud Run, Azure, AWS, CDNs) e i veri domini malware.
3. **Blocco chirurgico**: Solo se il modello conferma il verdetto come `MALICIOUS`, la regola di blocco a caldo (`||dominio^`) verrà iniettata in AdGuard Home utilizzando la sua API.
4. **Red Tor (`.onion`)** esclusione: I domini Tor v3 (56 pit casuali di carattere) sono omessi dal design per evitare falsi positivi durante la navigazione sul Web scuro.

---

## 🎲 2. Sedile traffico motore (`decoy_dns.js`)

Anche utilizzando DNS crittografato su Tor, un osservatore di rete con accesso alle telecomunicazioni può provare a condurre attacchi di analisi del traffico (*attacchi di temporizzazione*) esaminando:
* Vengono avviati i momenti esatti delle richieste DNS del giorno.
* Il volume e il rapporto di tempo di sessione attivati.

### Come funziona Decoy
1. **Catalogo dei domini benigni:** Contiene oltre 50 destinazioni rispettate e migliori (università internazionale, progetti di software libero, agenzie spaziali come NASA / ESA, musei e consorzi standard come IETF e W3C).
2. **Jitter Dynamic Anti-Finger: Le richieste** non vengono trasmesse a intervalli regolari. Ogni richiesta programma il seguente con un ritardo randomizzato costante tra **20 e 55 secondi**.
3. **Presence gain:** Il rumore sintetico intermina con richieste reali e li tiene dalla navigazione e impedisce loro di fare riferimento non appena affrontano il computer.

---

## 🧪 Sintesi della verifica e della diagnosi

Entrambi i moduli sono continuamente monitorati da **Watchdog di Self Reparation** (`watchdog.ps1`), che:
* Controlla che i processi `node.exe` e `ai_dns_guard.js` e `decoy_dns.js` rimangano attivi.
* Li riforma con uno sfondo invisibile se sono completi.
* Rimuove automaticamente qualsiasi istanza duplicata per ottimizzare le risorse di sistema.

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
