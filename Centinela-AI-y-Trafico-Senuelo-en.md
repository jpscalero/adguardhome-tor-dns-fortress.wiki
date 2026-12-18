# 🤖 Sentinel AI and Fan Engine

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Updated v2.2.10 (2026-12-18):** Harden Secret Management (with no passwords / tokens in command line, ephemeral files with exclusive ACL, protected `.env`) and `AI_MODE=off` transparency when there's no Gemini / Olama set up. [Languages](Idiomas-en) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


The fortress incorporates two autonomous modules designed to provide an intelligent active defence with artificial intelligence and statistical navigation effusation.

---

## 🛡️ 1. Rye (`ai_dns_guard.js` v2.1)

The AI Sentinel is a proactive background demon that monitoring the *querylog (*) of AdGuard Home through its internal REST API in real time. It combines information mathematics, analysis of temporary patterns and generative artificial intelligence.

### A. DGA Detection algorithm at Raiz Domination (Shannon's Entropy)
Modern malware uses domain generation algorithms (*Domain Generation Algalities* or DGA) to contact its command and control servers (C2) by avoiding static blacklists.

Shannon's Entropy measures the rate of randomness or information disorder in a sequence of characters:

$H (X) = -\ sum _ {i = 1} ^ {n} P (x _ i)\ log _ 2 P (x _ i) $

* **Legal Human Domains:** have legible lexic structures (e. g. `wikipedia.org`, `github.com`) with a typical entropy between $2.1 and $3.2.
* **Domains DGA / Malware:** pseudo-randomatory chains (e. g. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) with an entropy typically above $3.85.
* **Intelligent Apex Domain Extraction (`extractApexLabel`):** Unlike ingenuous algorithms that inspect the first subdomain (leading to false positive cloud platforms such as Cloud Run, AWS or Azure that assign ids hash to containers), the Sentinel removes the actual registrable root domain (SLD) while considering ccTLDs (`.co.uk`, `.com.es`, etc).

### B. Heuristic analysis of periodic beacon c2 (Beaconing)
Many advanced intrusion implants (Cobalt Strike, Havoc Demon, Empire, and Bank Trojanes) emits regular beacon pulses to their C2 infrastructure every $N $seconds.

The Sentinel records the time seals of each non-benign domain in a time memory record:
1. It measures intervals between consecutive consultations ($\ Delta t _ i = t _ i - t _ {i-1} $).
2. If the consultations occur within the beacon range (between $10\ text {s} $and $300\ text {s} $), computes the **Standard deviation ($\ sign $)** retard (*jitter*):
$$\ sigma =\ sqrt {\ frac {1} {N}\ sum _ {i = 1} {N} (\ Delta t _ i -\ bar {t}) {2} $
3. A low standard deviation ($\ sigma < 4.0\ text {s} $) indicates a machine-generated mechanical cadence, triggering a C2 beacon alarm.

### C Contextual Arbitration with Gemini AI
When a domain is listed as suspected by high entropy or periodic beacon:
1. **Unblocked**: The domain and its metrics are sent to the **Gemini AI** API (routed through Tor SOCKS5 when `AI_USE_TOR=1` with DPAPI's `config/.env` encryption key API) using a threat forensic analyst prompt.
2. **Cloud Infrastructure Consciousness**: The model distinguishes between legitimate cloud pits (Cloud Run, Azure, AWS, CDNs) and genuine malware domains.
3. **Surgical blockade**: Only if the model confirms the verdict as `MALICIOUS`, the hot blocking rule (`||dominio^`) will be injected into AdGuard Home using its API.
4. **Red Tor (`.onion`)** exclusion: The Tor v3 domains (56 character random pits) are omitted by design to avoid false positive while browsing the Dark Web.

---

## 🎲 2. Seat Traffic Engine (`decoy_dns.js`)

Even using DNS encrypted onto Tor, a network observer with access to telecommunications can try to conduct traffic analysis attacks (*timing attacks*) by examining:
* The exact bursts and moments of the day DNS requests are initiated.
* The volume and session time ratio activated.

### How He Operates Decoy
1. **Catalogue of Benign Domains:** Contains more than 50 respected and best reputable destinations (international universities, free software projects, space agencies such as NASA / ESA, museums and standard consortia such as IETF and W3C).
2. **Jitter Dynamic Anti-Finger:** Inquiries are not broadcast at regular intervals. Each request program the following with a consistent randomized delay between **20 and 55 seconds**.
3. **Presence gain:** The synthetic noise interminates with actual requests and keeps them from browsing and preventing them from inferring as soon as they face the computer.

---

## 🧪 Summary of Verification and Diagnosis

Both modules are continuously monitored by **Watchdog of Self Reparation** (`watchdog.ps1`), which:
* Check that processes `node.exe` and `ai_dns_guard.js` and `decoy_dns.js` stay active.
* Reforms them with an invisible background if they are complete.
* It automatically removes any duplicated instance to optimize system resources.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-en) for the 12 gates and translated repository documents.*
