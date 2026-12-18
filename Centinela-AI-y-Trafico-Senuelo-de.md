# 🤖 Sentinel AI und Fan Engine

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** Harden Secret Management (ohne Passwörter / Token in der Kommandozeile, ephemere Dateien mit exklusiver ACL, geschützte `.env`) und `AI_MODE=off` Transparenz, wenn keine Gemini / Olama eingerichtet sind. [Sprachen](Idiomas-de) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Die Festung umfasst zwei autonome Module, die eine intelligente aktive Verteidigung mit künstlicher Intelligenz und statistischer Navigationsauslöschung ermöglichen.

---

## 🛡️ 1. Roggen (`ai_dns_guard.js` v2.1)

Der AI Sentinel ist ein proaktiver Hintergrunddämon, der das *-Abfragelog (*) von AdGuard Home über seine interne REST-API in Echtzeit überwacht. Es kombiniert Informationsmathematik, Analyse temporärer Muster und generative künstliche Intelligenz.

### A. DGA Detection Algorithmus bei Raiz Domination (Shannons Entropie)
Moderne Malware verwendet Domänengenerierungsalgorithmen (*Domain Generation Algalities* oder DGA), um seine Kommando- und Kontrollserver (C2) zu kontaktieren, indem statische Blacklists vermieden werden.

Shannons Entropie misst die Rate der Zufälligkeit oder Informationsstörung in einer Abfolge von Zeichen:

$H (X) = -\ sum   {i = 1} ^ {n} P (x   i) \ log   2 P (x   i) $

* **Legal Human Domains:** haben lesbare lexikalische Strukturen (e). g. `wikipedia.org`, `github.com`) mit einer typischen Entropie zwischen 2,1 und 3,2 $.
* **Domains DGA / Malware:** pseudo-randomatorische Ketten (e). g. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) mit einer Entropie typischerweise über 3,85 $.
* **Intelligent Apex Domain Extraction (Deutsche Übersetzung)`extractApexLabel`):** Im Gegensatz zu genialen Algorithmen, die die erste Subdomain inspizieren (was zu falsch positiven Cloud-Plattformen wie Cloud Run, AWS oder Azure führt, die den Containern IDs-Hash zuweisen), entfernt der Sentinel die eigentliche registrierbare Root-Domain (SLD) unter Berücksichtigung von ccTLDs.`.co.uk`, `.com.es`, usw.

### B. Heuristische Analyse des periodischen Beacons c2 (Beaconing)
Viele fortgeschrittene Intrusionsimplantate (Cobalt Strike, Havoc Demon, Empire und Bank Trojanes) senden alle N $Sekunden regelmäßige Leuchtfeuerimpulse in ihre C2-Infrastruktur.

Der Sentinel zeichnet die Zeitsiegel jeder nicht gutartigen Domäne in einem Zeitspeicher auf:
1. Es misst Intervalle zwischen aufeinanderfolgenden Konsultationen ($\ Delta t   i = t   i - t   {i-1} $).
2. Wenn die Konsultationen innerhalb des Beacon-Bereichs (zwischen $10\ text {s} $ und $300\ text {s} $) stattfinden, berechnet die **Standardabweichung ($\ sign $)** retard (*jitter*):
$$\ sigma =\ sqrt {\ frac {1} {N}\ sum   {i = 1} {N} (\ Delta t   i -\ bar {t}) {2} $
3. Eine niedrige Standardabweichung ($\ sigma < 4,0\ text {s} $) zeigt eine maschinengenerierte mechanische Trittfrequenz an, die einen C2-Bacon-Alarm auslöst.

### C Kontextuelle Schlichtung mit Gemini AI
Wenn eine Domäne als durch hohe Entropie oder periodisches Leuchtfeuer vermutet aufgeführt ist:
1. **Entsperrt**: Die Domäne und ihre Metriken werden an die **Gemini AI** API gesendet (durch Tor SOCKS5 geleitet, wenn `AI_USE_TOR=1` mit DPAPIs `config/.env`-Verschlüsselungsschlüssel-API) unter Verwendung einer Bedrohungs-Forensik-Analystenaufforderung.
2. **Cloud Infrastructure Bewusstsein**: Das Modell unterscheidet zwischen legitimen Cloud-Pits (Cloud Run, Azure, AWS, CDNs) und echten Malware-Domänen.
3. **Chirurgische Blockade**: Nur wenn das Modell das Urteil als `MALICIOUS` bestätigt, wird die Hot Blocking Rule (`||dominio^`) über seine API in AdGuard Home injiziert.
4. **Red Tor (`.onion`)** Ausschluss: Die Tor v3-Domänen (56 Zeichen Zufallsgruben) werden vom Design weggelassen, um beim Surfen im Dark Web falsches Positiv zu vermeiden.

---

## 🎲 2. Seat Traffic Engine (`decoy_dns.js`)

Selbst mit DNS, das auf Tor verschlüsselt ist, kann ein Netzwerkbeobachter mit Zugang zur Telekommunikation versuchen, Verkehrsanalyseangriffe durchzuführen (*-Timing-Angriffe*), indem er Folgendes untersucht:
* Die genauen Bursts und Momente des Tages DNS-Anfragen werden initiiert.
* Das Volumen- und Sitzungszeitverhältnis wurde aktiviert.

### Wie er Decoy operiert
1. **Katalog der Benign Domains:** enthält mehr als 50 angesehene und renommierteste Reiseziele (internationale Universitäten, Freie-Software-Projekte, Raumfahrtagenturen wie NASA / ESA, Museen und Standardkonsortien wie IETF und W3C).
2. **Jitter Dynamic Anti-Finger:** Anfragen werden nicht in regelmäßigen Abständen gesendet. Jedes Anforderungsprogramm folgt mit einer konsistenten randomisierten Verzögerung zwischen **20 und 55 Sekunden**.
3. **Präsenzgewinn:** Das synthetische Rauschen endet mit tatsächlichen Anfragen und verhindert, dass sie surfen und schlussfolgern, sobald sie dem Computer gegenüberstehen.

---

## 🧪 Zusammenfassung der Überprüfung und Diagnose

Beide Module werden kontinuierlich vom **Watchdog of Self Reparation** (`watchdog.ps1`) überwacht, der:
* Prüfen Sie, ob die Prozesse `node.exe` und `ai_dns_guard.js` und `decoy_dns.js` aktiv bleiben.
* Reformiert sie mit einem unsichtbaren Hintergrund, wenn sie vollständig sind.
* Es entfernt automatisch jede duplizierte Instanz, um Systemressourcen zu optimieren.

---
*Aktualisierte Dokumentation unter v2.2.10 Check [Sprachen](Idiomas-de) für die 12 Gates und übersetzten Repository-Dokumente.*
