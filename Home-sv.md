# 🛡️ Välkommen till AdGuard Homes Wiki + Tor DNS Privacy Fortress

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Dokumenterad version: v2.2.10 (2026-12-18)** · [Languages](Idiomas-sv) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Installationsguide](Guia-de-Instalacion-sv)

Välkommen till den officiella och fullständiga dokumentationen av **`adguardhome-tor-dns-fortress`** projekt, en arkitektur med hög integritet, censur elusion, anti-leaking mitigation och perimetral shielding för Windows 11 och 10 arbetsstationer och nätverk.

---

## 📚 Dokumentation Tematisk Index

### 📖 [Master Manual of Fortress (wiki-adcare)](wiki-adguard-sv)
Det huvudsakliga encyklopediska dokumentet som konsoliderar till en enda artikel: designfilosofi, hotmodell, topologidiagram, DGA detektering matematiska formler, cache optimering, installation och övervakning av matris.

---

### 🏛️ Arkitektur och säkerhet
* **[Arkitektur och dataflöde](Arquitectura-y-Flujo-de-Datos-sv):** Temporär sekvensdiagram (Mermaid) med paketväg från applicering till DoH / Tor bridge, Unbound rekursiv och passiv fas Snort ids.
* **[Snort 2.9.x IDS Native till Windows 11](Snort-IDS-Nativo-Windows-11-sv):** Passiv integration med **Npcap** samexisterar med `WinDivert` (GoodbyeDPI), 55 lokala regler (`config/local.rules`), `ntfy` DPAPI varningar via Tor och ren omvandling (`revert_snort.ps1`).
* **[Riptography DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv):** Kryptografisk förtroendekedja (KSK, ZSK, RRSIG) och neutralisering av kommersiell kapning av obefintliga domäner av Internetleverantörer.
* **[Final Port 53 lösning på Windows 11](Solucion-Puerto-53-Windows-11-sv):** lågnivå rättsmedicinsk procedur och invers teknik av `ipnathlp.dll` för att lösa kapningen av `SharedAccess` (ICS / Hyper-V).

---

### 🧠 Intelligence och filtrering
* **[Sentinel AI och Seat Traffic](Centinela-AI-y-Trafico-Senuelo-sv):** Matematisk förklaring av Shannons Entropy beräkning för DGA malware och DIY ljudsystem med dynamisk jitter (20-55s).
* **[svarta listor och](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv) hotmatningar:** Active Filter Directory, AdGuard Home avancerad regelsyntax och underrättelseflöde som prenumererar (URLhaus, ThreatFox).

---

### 🚀 Utplacering och härdning
* **[Rapid Installationsguide (1-Click)](Guia-de-Instalacion-sv):** Deployment 1-Click med **`INSTALAR-TODO.cmd`** (SHA-256 / Authenticode check, AdGuard Home assist utan webbläsare och lösenord på kommandoraden, DNS profiler, valfri Snort och 28 check svit).
* **[Hardening Sailors och](Hardening-Navegadores-y-Sistemas-sv) Systems:** Optimal konfiguration av Brave, Chrome, Edge och Firefox Encrypted Client Hello (ECH) Automatisk deaktivering av LLMNR, NetBIOS och WPAD med Windows.
* **[Integration till Router och](Integracion-en-Router-y-Dispositivos-Moviles-sv) Mobile Devices:** Hur man skyddar hela ditt inhemska nätverk (Smart TV, konsoler, Android mobil och iOS) och mobil tunnel konfiguration med WireGuard / Tailscale.

---

### 📊 Operations och Métrics
* **[Benchmarks och](Benchmarks-y-Pruebas-de-Rendimiento-sv) Latency Tests:** empiriska svarstidsmätningar (0 ms i RAM cache), minnespåverkan (< 180 MB för hela sviten) och automatiserat inloggningsskript.
* **[Operating and Disaster Recovery](Runbook-de-Operaciones-y-Disaster-Recovery-sv):** Standard Operating Procedures (SOP), datafri uppdatering, Tor-kretsrotation och incidentåterställningsspelböcker.
* **[University Networks, VPN och](Redes-Universitarias-VPN-y-Cortes-de-Red-sv) Connecting Cortes:** komplett campus diagnos (*eduroma*), fångna portaler, VPN *Split-DNS* / *Kill-Switch* med fästning dNS och andra Internet nedskärningar.
* **[Zero Trust Verification (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-sv):** 8 externa och destruktiva empiriska tester (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) för att kontrollera att ingenting simuleras.

---

## ⚡-länkar och externa resurser
* 📂 [Officiell Repository på GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Living Diagnostics Suite (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Författarens profil (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (audit stängning)

* **Credentials Assistant:** `asistente-adguard.ps1` skriver det faktiska panellösenordet (`$panelSecret`) till `PANEL-CREDENCIALES.txt` efter att ha sköljt ACL, rensar minnesvariabeln och verifierar `$LASTEXITCODE`.
* **ACL avstängd i meddelanden:** `snort-notify.ps1` skapar en tom `.curlcfg`, tillämpar `icacls` med giltiga ASids (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), kontrollerar `$LASTEXITCODE` och först sedan skriver referenser. Om du saknar returnera `acl-failed-<código>`.
* **Parity och rengöring på `C:\Snort`:** EOL CRLF inställd på `.gitattributes`, identiska SHA-256 hashes på 9 delade filer, `VER_SNORT.exe` (utan tecken) bort och stöds och `AdGuardHome.exe` v1.0.2 signerade dokumenterade kontra pin v1.0.0.0.
* **UX och lint:** `test_fortress.ps1` lägger till `-Pause` och interaktiv pausfodral / PSSA exkluderar `.git`, `node_modules` och `dist` `tools/check-i18n.py` blockerar stubbar, kräver paritet ≥ 80% sektioner och aktuell version. fullständig översättning till 12 Repository och Wiki-språk.

### v2.2.9 - ärftlig grund (föregående revision)

* **Fail-closed integritet:** `snort-notify.ps1` har inte en tyst Fallback till `https-direct` med Active Tor. endast med `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Pensionering tiptoked, credential rotary SOCKS, backoff 60 s och alltid registrerad `[WARN]`.
* **Kontrollerad installatör:** `descargar-componentes.ps1` fixar version och SHA-256 (AdGuard Home v1.0.0, Tor 16.0.4, GoodbyeDPI 0.2.2) och Authenticode giltigt `AdGuardHome.exe` Abort med kod 1 om något inte matchar.
* **skyddade hemligheter:** lösenord med ephemeral fil med exklusiv ACL och omedelbar ACL med `PANEL-CREDENCIALES.txt` och `.env` utan `-SkipEnvAcl`.
* **Failsafe tolerant:** faktiska UDP DNS-sond med `TimeoutMs=6500`, reattempts och service check / SOCKS 9050 innan du möjliggör nödsituation.
* Unified **Snort:** 55 regler tuned (`1000103` och `1000110` - `1000112` rev.2), NSSM log rotation, mutex klocka hund / `Snort_Health`, `verify_snort.ps1` och `snort-manager.ps1` i linje med `jpscalero/snort-fortress` v1.1.1.1.g.
* **Kvalitet och 12 språk:** CI med universell BOM, PSSA blockering, version validator, länkar och i18N. dokumentation på 12 språk i förvaret och täckningen på detta språk ([](Idiomas-sv) språk).
