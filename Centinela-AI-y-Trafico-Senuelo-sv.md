# 🤖 Sentinel AI och Fan Engine

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **uppdaterad v2.2.10 (2026-12-18):** Harden Secret Management (med inga lösenord / tokens i kommandoraden, ephemerala filer med exklusiv ACL, skyddad `.env`) och `AI_MODE=off` öppenhet när det inte finns någon Gemini / Olama inrättad. [språk](Idiomas-sv) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Fästningen innehåller två autonoma moduler som är utformade för att ge ett intelligent aktivt försvar med artificiell intelligens och statistisk navigationseffekt.

---

## 🛡️ 1. Rye (`ai_dns_guard.js` v2.1)

AI Sentinel är en proaktiv bakgrund demon som övervakar *querylog (*) av AdGuard Home genom sin interna REST API i realtid. Den kombinerar informationsmatematik, analys av tillfälliga mönster och generativ artificiell intelligens.

### A. DGA Detection algoritm vid Raiz Domination (Shannons Entropy)
Modern malware använder domängenereringsalgoritmer (*Domain Generation Algalities* eller DGA) för att kontakta sina kommando- och kontrollservrar (C2) genom att undvika statiska svartlistor.

Shannons Entropy mäter graden av slumpmässighet eller informationsstörning i en sekvens av tecken:

$H (X) = -\ sum   {i = 1} ^ {n} P (x   i)\ log  2 P (x   i) $

* **juridiska mänskliga domäner:** har läsbara lexiska strukturer (e. g. `wikipedia.org`, `github.com`) med en typisk entropi mellan $ 2,1 och $ 3,2.
* **domäner DGA / Malware:** pseudo-randomatoriska kedjor (e. g. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) med en entropi vanligtvis över $ 3,85.
* **Intelligent Apex Domain Extraction (`extractApexLabel`):** Till skillnad från uppfinningsrika algoritmer som inspekterar den första underdomänen (som leder till falska positiva molnplattformar som Cloud Run, AWS eller Azure som tilldelar ids hash till behållare), tar Sentinel bort den faktiska registrerbara rotdomänen (SLD) medan man överväger ccTLDs (`.co.uk`, `.com.es`, etc).

### B. Heuristisk analys av periodisk beacon c2 (Beaconing)
Många avancerade intrång implantat (Cobalt Strike, Havoc Demon, Empire och Bank Trojanes) avger regelbundna beacon pulser till deras C2 infrastruktur varje $N $ sekunder.

Sentinel registrerar tidsförseglingarna för varje icke-benign domän i ett tidsminnesrekord:
1. Det mäter intervall mellan på varandra följande konsultationer ($\ Delta t   i = t   i-t  {i-1} $).
2. Om konsultationerna sker inom beacon-sortimentet (mellan $ 10\ text {s} $ och $ 300\ text {s} $), beräknar **Standardavvikelsen ($\ sign $)** retard (*jitter*):
$$\ sigma aught sqrt {\ frac {1} {Nß sum   {i = 1} {N} (\ Delta t   i -\ bar {t}) {2} $
3. En låg standardavvikelse ($\ sigma < 4.0\ text {s} $) indikerar en maskingenererad mekanisk kadens, vilket utlöser ett C2-beacon-larm.

### C Contextual Arbitration med Gemini AI
När en domän listas som misstänkt av hög entropi eller periodisk beacon:
1. **Unblocked**: Domänen och dess mätvärden skickas till **Gemini AI** API (routed through Tor SOCKS5 when `AI_USE_TOR=1` with DPAPI's `config/.env` krypteringsnyckel API) med hjälp av ett hot forensic analytiker snabb.
2. **Cloud Infrastructure Consciousness**: Modellen skiljer mellan legitima moln gropar (Cloud Run, Azure, AWS, CDN) och äkta malware domäner.
3. **Kirurgisk blockad**: Endast om modellen bekräftar domen som `MALICIOUS`, kommer den heta blockeringsregeln (`||dominio^`) att injiceras i AdGuard Home med dess API.
4. **Red Tor (`.onion`)**-uteslutning: Tor v3-domänerna (56-karaktärs slumpmässiga gropar) utelämnas av design för att undvika falskt positivt medan du surfar på den mörka webben.

---

## 🎲 2. Seat Traffic Engine (`decoy_dns.js`)

Även med DNS-krypterad på Tor kan en nätverksobservatör med tillgång till telekommunikation försöka genomföra trafikanalysattacker (*-timingattacker*) genom att undersöka:
* De exakta bristerna och ögonblicken på dagens DNS-förfrågningar initieras.
* Volymen och sessionstidsförhållandet aktiveras.

### Hur han driver Decoy
1. **Catalogue från Benign Domains:** innehåller mer än 50 respekterade och bästa ansedda destinationer (internationella universitet, fria programvaruprojekt, rymdorganisationer som NASA / ESA, museer och standardkonsortier som IETF och W3C).
2. **Jitter Dynamic Anti-Finger:** Förfrågningar sänds inte regelbundet. Varje förfrågan program följande med en konsekvent randomiserad fördröjning mellan **20 och 55 sekunder**.
3. **närvaro vinst:** Det syntetiska ljudet påverkar faktiska förfrågningar och hindrar dem från att bläddra så snart de möter datorn.

---

## 🧪 Sammanfattning av verifiering och diagnos

Båda modulerna övervakas kontinuerligt av **Watchdog of Self Reparation** (`watchdog.ps1`), som:
* Kontrollera att processer `node.exe` och `ai_dns_guard.js` och `decoy_dns.js` är aktiva.
* Reformerar dem med en osynlig bakgrund om de är kompletta.
* Det tar automatiskt bort alla duplicerade instanser för att optimera systemresurser.

---
*Uppdaterad dokumentation på v2.2.10 Kontrollera [-språk](Idiomas-sv) för de 12 portarna och översatta lagringsdokumenten.*
