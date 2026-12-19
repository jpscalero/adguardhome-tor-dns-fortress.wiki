# 🛡️ Master Manual von DNS Fortress: AdGuard Home + Tor + Anti-DPI + Roggen A

[Español](wiki-adguard) · [English](wiki-adguard-en) · [Français](wiki-adguard-fr) · [Deutsch](wiki-adguard-de) · [Português](wiki-adguard-pt) · [Italiano](wiki-adguard-it) · [Polski](wiki-adguard-pl) · [Русский](wiki-adguard-ru) · [中文](wiki-adguard-zh) · [العربية](wiki-adguard-ar) · [Ελληνικά](wiki-adguard-el) · [Svenska](wiki-adguard-sv)

> **Aktualisiert v2.2.10 (2026-12-18):** verifiziert Installer SHA-256 / Authenticode, `INSTALAR-TODO.cmd`, `snort-notify.ps1` fehlgeschlagen-geschlossen über Tor, toleriert Failsecure mit echten UDP-Sonde, 55 Snort + `GESTOR_SNORT.cmd` Regeln, CLI-freie Geheimnisse und 12 Sprachen. · [Sprachen](Idiomas-de) · [Installationsanleitung](Guia-de-Instalacion-de)


> **Technische Referenz und Operations Guide**
> **Projekt:** `adguardhome-tor-dns-fortress`
> **Autor:** [Jpscalero](https://github.com/jpscalero)
> **Referenzumgebung:** Windows 11 / 10 Pro / Enterprise (x64)
> **Lizenz:** MIT

---

## 📑 Inhaltsverzeichnis
1. [Allgemeine Vision und Philosophie des Designs](#1-allgemeine-vision-und-philosophie-des-designs)
2. [Bedrohung und Vektormodellminderung](#2-minderung-von-bedrohung-und-vektormodell)
3. [Methodologie und Multilayer Architektur Diagramm](#3-methodik-und-diagramm-der-multicapa-architektur)
4. [Tiefe Analyse von](#4-tiefe-analyse-der-komponenten) Komponenten
   * 4.1. AdGuard Home Core Engine
   * 4.2. Fingertor (SOCKS5 + DNS.ion)
   * 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
   * 4.4. Roggen (`ai_dns_guard.js`)
   * 4.5. Lärmerzeuger (`decoy_dns.js`)
   * 4.6. Selbstreparatur-Watchdog (`watchdog.ps1`)
   * 4.7. IRS Verbindlichkeiten und Sicherheitswarnungen (`Snort 2.9.x Win64 + Npcap`)
5. [Die Lösung für die Entführung von Port 53 unter Windows 11 (`ipnathlp.dll`)](#5-der-ruhestand-von-port-53-bei-windows-11-ipnathlpdll)
6. [Deployment and Installation Guide Schritt für Schritt](#6-deployment-und-installation-guide-schritt-für-schritt)
7. [Kunden- und Navigations-Setup (Brave, Chrome, Firefox)](#7-kunden--und-navigations-setup-brave-chrome-firefox)
8. [Performance und Caché Optimist](#8-performance-und-caché-optimist-optimierung)
9. [Vivo Verifizierung und Diagnose Suite](#9-vire-verification-und-diagnose-suite)
10. [Wartung, Sicherheitskopien und Wiederherstellung](#10-wartungs--sicherheits--und-wiederherstellungskopien)
11. [Problemlösungsmatrix (Troubleshooting)](#11-problemlösungsmatrix-troublehooting)

---

## 1. Allgemeine Vision und Philosophie des Designs

Das System **AdGuard Home + Tor DNS Privacy Fortress**ist eine lokale perimetrale Verteidigungsstation, die entwickelt wurde, um jede Windows-Arbeitsstation in einen Knoten mit**Immunität vor Massenüberwachung**,**Null-Telemetrie durchgesickert**,**Füllung der totalen Zensur durch IAPA**und**proaktiven Schutz vor Bedrohungen durch künstliche Intelligenz** zu verwandeln.

Im Gegensatz zu herkömmlichen DNS-Einstellungen, bei denen Anfragen blind an öffentliche Entscheidungsträger von großen Unternehmen (Cloudflare, Google) oder an den Telekommunikationsbetreiber selbst (IAPA) delegiert werden:
* **Zero Trust beim Betreiber:** Die IAPA sieht nur TCP / UDP-Datenverkehr nicht unterscheidbar und verschlüsselt zum Tor-Netzwerk. Kann nicht lesen, welche Domainnamen Konsultationen, welche Zeit und wie oft.
* **Zero von Upstream Resolver:** Final DNS-Server (Quad9, Cloudfrare oder rekursive Auflösung mit Unbound) erhalten Anfragen, die von entfernten oder schaltungsisolierten Tor-Ausgabeknoten stammen. Niemand kennt Ihre echte IP-Adresse.
* **Zero Fugas von Methates (ECS):** Die *EDNS Kunden-Subnetz* (ECS) Header ist komplett verstümmelt. Ihr Subnetz wurde nie in die Konsultation einbezogen.
* **Extreme Resilienz in 0 ms:** Dank eines optimistischen Cache im RAM-Speicher (32 MB / > 100.000 Protokolle) navigieren die Benutzer bei wiederholten Konsultationen mit sofortiger Geschwindigkeit (0 ms), während die Festung die Protokolle im Hintergrund aktualisiert.

---

## 2. Minderung von Bedrohung und Vektormodell

| Bedrohungsvektor | Traditioneller Angriffsmechanismus | Mitigation im Fort implementiert |
| :--- | :--- | :--- |
| **IAPA-Spielen /**Datenspeicherung | Passive Registrierung von DNS UDP-Konsultationen Flachtext (Port 53) und Navigationsmetadaten. |**Tunnel Tor SOCKS5**: Die DoH-Beratungen durchlaufen 3 ionisierte Sprünge. Für IAPA existiert kein lokaler DNS-Datenverkehr. |
| **Deep Package Inspection (DPI)** | Zustand oder ISP-Analyse von SNI (*Server Name Indication*) und RST-Hijacking. | **GoodbyeDPI + WinDivert**: TCP-Fragmentierung auf Kernel-Ebene, Kippen von SYN / ACK-Paketen und Host-Header-Fälschung. |
| **Angepasst von**Traffic Correlation | Statistische Modelle des Timings, die Netzwerkaktivität mit einer persönlichen Identität verbinden. |**Decoy DNS Whitewashing**: Asymptomatische kontinuierliche DNS-Rauscherzeugung zu akademischen Quellen mit *-Jitter* randomisiert von 20 bis 55 Sekunden. |
| **Malware DGA und schlechte DNS Tunes**| Troyans, die zufällige Domains hoher Ordnung erzeugen, um Blacklists zu überspringen. |**Sentinel AI (Shannon's Entropy)**: Heuristische Erkennung von DGA-Domänen mit $ H (X) > $ 3,8 und sofortige präventive Verbannung mit `NXDOMAIN`. |
| **Balizas C2 (Befehl & Kontrolle)** | Malware-Implantate, die *Baken regelmäßig* in regelmäßigen Zeitabständen. | **Sentinel AI (Temporary Variance Analysis)**: Standardabweichungsberechnung ($\ sigma < 400\ text {ms} $) in Konsultationsintervallen. |
| **Port 53 Entführung von Windows 11**| Der `SharedAccess`-Dienst (ICS / Hyper-V) blockiert Port 53 für AdGuard Home. |**Injection in `IcsDnsEnabled = 0`** Record: DNS-Proxy-Deaktivierung bei `ipnathlp.dll` und explizite Socket-Zuweisung. |
| **Faking und Faking**| Betrügerische DNS-Antworten (DNS Spoofing / Man-in-the-Middle). |**DNSSEC Geschlossen + Parallel DoH**: Kryptografische Validierung von RRSIG und Multijurisdictional Competitive Resolution |

---

## 3. Methodik und Diagramm der Multicapa-Architektur

```mermaid
flowchart TD
    subgraph Host ["💻 Lokaler Host (Windows 11)"]
        Browser["🌐 Browser (Brave / Chrome / Firefox)"]
        Decoy["🎲 Decoy-DNS-Rauschen (decoy_dns.js)"]
        Apps["📦 Systemanwendungen"]

        Browser -->|UDP/TCP-Anfrage 0 ms| AGH["🛡️ AdGuard Home (127.0.0.1:53)"]
        Decoy -->|Jitter des Decoy-Datenverkehrs 20-55 s| AGH
        Apps -->|UDP/TCP-Anfrage 0 ms| AGH

        subgraph LocalDefense ["🧠 Lokale Verteidigungsmodule"]
            Centinela["🤖 KI-Wächter (ai_dns_guard.js)<br/>• Shannon-DGA-Entropie<br/>• C2-Beacon-Erkennung<br/>• NXDOMAIN-Regelinjektion"]
            Snort["🔎 Snort 2.9.x IDS (Npcap)<br/>• Nmap-, SSH-, RDP-Scans<br/>• DNS/DoT-Leaks, WPAD, mDNS"]
            Watchdog["🐕 Selbstheilender Watchdog (watchdog.ps1)<br/>• Dienstüberwachung (Tor, AGH, GDPI, SnortIDS)<br/>• Port-53-Arbitrierung"]
            Cache["⚡ Optimistischer RAM-Cache<br/>• 32 MB RAM (~100k Einträge)<br/>• Optimistisches TTL 1 min - 24 h"]
        end

        AGH <--> Centinela
        AGH <--> Cache
        Watchdog -.->|Überwacht und repariert automatisch| AGH
        Watchdog -.->|Überwacht und repariert automatisch| TorProxy
        Watchdog -.->|Überwacht und repariert automatisch| GDPI
        Watchdog -.->|Überwacht und repariert automatisch| Snort
        Snort -->|DPAPI-Warnmeldungen über SOCKS5| TorProxy
    end

    subgraph EvasionLayer ["🛡️ Anti-Inspektionsschicht (Kernel Space)"]
        GDPI["⚡ GoodbyeDPI (WinDivert64.sys)<br/>• TCP-Segmentierung von SNI-Paketen<br/>• Gefälschter Host-Header<br/>• SNI-Verschleierung"]
    end

    subgraph AnonymityLayer ["🧅 Anonymisierungsschicht (Tor-Netzwerk)"]
        DoHBridge["🔌 DoH/Tor-Brücke (127.0.0.1:5336)"]
        TorProxy["🧅 Tor-SOCKS5-Gateway (127.0.0.1:9050)"]
        OnionDNS["🧅 Nativer Tor-DNS-Resolver (127.0.0.1:5350)"]
    end

    subgraph Internet ["🌍 Externes Netzwerk (DNS-over-HTTPS)"]
        Resolvers["🔒 Quad9 primär + Cloudflare-Ersatz über Tor<br/>• 9.9.9.9 / 149.112.112.112 (Quad9)<br/>• 1.1.1.1 / 1.0.0.1 (Cloudflare)<br/>• EDNS0 Padding + validiertes DNSSEC"]
        OnionNet["🧅 Tor-Netzwerk (.onion-Hidden-Services)"]
    end

    AGH -->|DNS-Loopback 5336| DoHBridge
    DoHBridge -->|SOCKS5 9050| TorProxy
    AGH -->|.onion-Abfragen| OnionDNS
    TorProxy -->|Verschlüsselter 3-Hop-Tunnel| Resolvers
    OnionDNS --> OnionNet
```

---

## 4. Tiefe Analyse der Komponenten

### 4.1. AdGuard Home Core Engine
AdGuard Home fungiert als koordinierendes Gehirn der Architektur:
* **Default Profile (`tor`) + Schaltbare Profile:** AdGuard Home löst sich gegen die lokale `127.0.0.1:5336`-Brücke auf (`doh-tor-bridge.js`, HTTP / 2 über Tor SOCKS5 zu Primary Quad9 und CloudFlare-Backup mit *EDNS0, das* RFC 8467 und DNSSEC-Validierung schlägt). Optional wechselt `scripts/apply-dns-profile.ps1 -Profile privacy` seinen eigenen Rekursor **Unbound** (`127.0.0.1:5335`).
* **Methodiert Mahlen EDNS:** mit `edns_client_subnet.enabled = false`, die geographischen Informationen des Benutzers reisen niemals in den Upstream.
* **Aktive AAAA (`aaaa_disabled: true`) Blockade:** In Systemen, in denen die IPv6-Konnektivität inkonsistent vom IAPA oder VPN ausgeführt wird, neutralisiert das Deaktivieren von AAAA-Antworten DNS-Lecks auf IPv6 (*IPv6 Leak*).
* **Hochrisiko-TLDS-Blockierung:** Sie werden automatisch von `$deny`-Domänen abgelehnt, die unter `.zip` und `.mov` abgeschlossen wurden, um *Autogramm-Phishing* und das Ausführen bösartiger Dateien zu verhindern.

### 4.2. DoH Brücke über Tor (SOCKS5 + DNS.ion)
*  **Warum nicht? `http_proxy` direkt für DNS:**In AdGuard Home `http_proxy: socks5://127.0.0.1:9050` nur den HTTP-Management-Client abdecken (Download von Listen / Updates); `dnsproxy` Kann nicht stehen `socks5://` als Upstream-DNS. Deshalb reisen alle Standardanfragen durch**`doh-tor-bridge.js` (`127.0.0.1:5336` -> `127.0.0.1:9050`)** mit Rotation `IsolateSOCKSAuth`.
* **Native Domain Resolution `.onion`:**
  ```yaml
  - '[/onion/]127.0.0.1:5350'
  ```
Jeder `.onion`-Hidden-Service-Auflösungsversuch richtet sich direkt und ausschließlich an die interne Lösung von Tor am `5350`-Port und ermöglicht einen transparenten Zugriff auf Ionennetzwerkdienste aus unterstützten Anwendungen.

### 4.3. Anti-DPI Evasion Engine (GoodbyeDPI / WinDivert)
GoodbyeDPI läuft auf Kernelebene mit dem `WinDivert.sys`-Controller. Es zielt darauf ab, ausgehenden Datenverkehr abzufangen und zu ändern, bevor sie die physische Netzwerkkarte berühren:
1. **SSI Paketsegmentierung:** Teilen Sie das anfängliche TLS Clientello-Paket in zwei Teile genau an dem Limit, an dem der Server Name Indication-Header beginnt. Die tiefgreifenden Überwachungs-Firewalls (DPI) hoffen, den Domainnamen in einem einzigen zusammenhängenden Paket zu sehen. Wenn sie fragmentiert werden, scheitern passive Analysten daran, den Fluss wieder aufzubauen und die Verbindung passieren zu lassen, ohne sie zu blockieren.
2. **Injektion von Host False Head bei flachem HTTP:** fügt einen Header mit zusätzlichem Speicherplatz hinzu, der die Sperrlisten von Internetanbietern bezeichnet.

### 4.4. Roggen (`ai_dns_guard.js`)
Ein unabhängiger Geheimdienst- und Reaktionsagent, der auf Node.js geschrieben wurde und die Registrierung von Ereignissen in Echtzeit überwacht:
* **Erkennung von DGA (Domain Generation Algorithms) mit Shannons Entropie:**
Berechnet den Informationsunsicherheitsgrad des Domainnamens:
$H (X) = -\ sum   {i = 1} ^ {n} P (x   i) \ log   2 P (x   i) $
Wobei $P (x   i) $ die Zeichenhäufigkeit von $x   i $ auf dem Domainlabel ist. Wenn die Entropie den kritischen Schwellenwert ($ H (X) > 3,8) überschreitet und die Länge mehr als 12 Zeichen beträgt (typisch für Ransomware-Familien wie Locky, CryptoLocker oder Necurs), fügt der Sentinel sofort eine dynamische Blockierregel ein:
  ```text
  ||dominio-sospechoso.com^$dnsrewrite=NXDOMAIN
  ```
* **Detektion periodischer Lichter C2:**
Verfolgen Sie die letzten 10 Zeitstempel für jede Domain. Wenn eine Domain einen durchschnittlichen Bereich von $\ bar {t} < 30\ text {s} $ und eine Standardabweichung von $\ sigma < 400\ text {ms} $ hat, klassifiziert sie das Muster als automatisierte Beacon-Kommunikation und schneidet die Verbindung um 0 ms.

### 4.5. Lärmerzeuger (`decoy_dns.js`)
* Es sendet synthetischen und randomisierten DNS-Datenverkehr an mehr als 40 Domains mit hohem Ruf (internationale Universitäten: MIT, Stanford, Oxford, Cambridge Science Repositories: CERN, ArXiv, Wikipedia, Gutenberg und Internetstandards: IETF, W3C, IANA, EFF.
* Es verwendet einen Algorithmus von **Jitter Dynamic Gaussian**, der von 20.000 ms bis 55.000 ms reicht, wodurch jede Möglichkeit zerstört wird, dass ein externer Beobachter ein Benutzeraktivitätsdiagramm erstellt oder ableitet, wenn der Benutzer aktiv ist oder von seinem Computer abwesend ist.

### 4.6. Selbstreparatur-Watchdog (`watchdog.ps1`)
Ein kontinuierlicher Schleifenüberwachungsprozess, der unter dem `NT AUTHORITY\SYSTEM`-Konto ausgeführt wird:
1. Überprüfen Sie alle 15 Sekunden die Empfänglichkeit des SOCKS5-Ports von Tor (`127.0.0.1:9050`). Wenn zwei aufeinanderfolgende Urteile gefunden werden, starten Sie den `tor`-Service mit Gewalt neu.
2. Er führt eine lebende Probeberatung mit AdGuard Home (`Resolve-DnsName -Server 127.0.0.1`). Wenn Sie keine Antwort erhalten, setzen Sie `AdGuardHome` zurück.
3. Aktive Überwachung des `53 UDP`-Ports. Wenn Sie bemerken, dass `svchost.exe` oder ein anderer Systemprozess versucht hat, Port 53 zu übernehmen, neutralisiert der Infran-Prozess und belebt den Socket für AdGuard Home.
4. Es behält die `GoodbyeDPI`, `Centinela AI`, `Decoy Traffic` und überwacht, wenn Snort installiert ist, den NSSM `SnortIDS`-Service, das Wachstum / die Existenz von `C:\Snort\log\alert.ids` und die Uhr von `Snort_Notify_Watcher`.

### 4.7. IRS Verbindlichkeiten und Sicherheitswarnungen (`Snort 2.9.x Win64 + Npcap`)
* **Native Partnerschaft:**`scripts/setup-snort.ps1` setzt**Snort 2.9.x Win64**im passiven Modus über den LAN-physischen Adapter von**Npcap** (`LoopbackSupport=1`, `checksum_mode: none`), koexistierend ohne Konflikt mit `WinDivert64.sys` (`GoodbyeDPI`) und mit einer automatischen Abweichung von Winpchap x86 zu `legacy-x86-winpcap-bak\`.
* **55 lokale Regeln (`config/local.rules`):** Sie erkennen Zugriff auf überwachte Domains, CRI-Pings am LAN, Nmap-Scans (SYN / FIN / XMAS / NULL / Payload), SSH-Versuche (`:22`) und RDP (`:3389`), DNS-Lecks (`:53`) / DoT (`:853`), Verkehr `mDNS` / `LLMNR` / `NBT-NS` und Angriffe `WPAD`.
* **Benachrichtigungen `ntfy` DPAPI via Tor (`scripts/snort-notify.ps1`) und Rotation (`scripts/snort-logrotate.ps1`):** Vigila `alert.ids` unter Mindestprivilegien (`S-1-5-19`), stellen Sie die URL / das Thema mit DPAPI `LocalMachine` (`C:\Snort\etc\notify.env`) dar, reinigen Sie interne IPs und drehen Sie das komprimierte Login bei `C:\Snort\log\archive\`. Eine vollständige Anleitung zu [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-de).

---

## 5. Der Ruhestand von Port 53 bei Windows 11 (`ipnathlp.dll`)

### Forensische Diagnose
Unter Windows 11 und Windows 10, während Komponenten wie **Hyper-V**,**WSL2**und**Mobile Wireless Coverage Zone (Hotspot)** aktiviert werden, generiert das Betriebssystem virtuelle Netzwerkadapter (wie `vEthernet (Default Switch)`).

Um eine Verbindung zu diesen virtuellen Adaptern bereitzustellen, startet Windows den **`SharedAccess` (**) Dienst. Die zuständige Bibliothek (`C:\Windows\System32\ipnathlp.dll`) enthält einen archaischen Proxy-DNS-Server, der über das `SO_EXCLUSIVEADDRUSE`-Socket-Flag mit `0.0.0.0:53 UDP` verknüpft ist.

Das schafft zwei katastrophale Probleme für jeden lokalen DNS-Server:
1. **Link Block für AdGuard Home:** AdGuard Home kann `127.0.0.1:53` und `0.0.0.0:53` nicht öffnen, da Windows ihnen den Zugriff verweigert (`WSAEACCES` / Error 10013). AdGuard Home bleibt nur bei IPv6 (`[::]:53`) auf das Hören verbannt.
2. **Navigation Falling (`DNS_PROBE_POSSIBLE`):** Wenn der Browser (Brave, Chrome) IPv4-Abfragen sendet, fallen sie in den DNS-Proxy von `SharedAccess`. Da diese Komponente von Windows das moderne `HTTPS` (Type 65) und die asynchrone Auflösung von Chromium nicht versteht, werden Anforderungen leise aufgehängt, was zu einem `DNS_PROBE_POSSIBLE`-Fehler führt.

### Die Secure Without Touch Lösung Windows Binärdateien (`ipnathlp.dll`)
Mithilfe der `ipnathlp.dll`-Binärzeichenfolgenanalyse wurde der native Windows 11-Registrierungsschlüssel identifiziert: **`IcsDnsEnabled`**. `ServiceDll` ist nicht modifiziert oder renombra.

Wenn Sie die folgenden Befehle auf hohe PowerShell anwenden, wird der Proxy-DNS von Windows dauerhaft deaktiviert, ohne dass die systemgeschützten Dateien beeinträchtigt werden:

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

Nachdem Sie dies angewendet haben, ist Port 53 zu 100% frei, so dass AdGuard Home ausschließlich mit:
* `127.0.0.1:53` (UDP und TCP)
* `::1:53` (UDP und TCP)

---

## 6. Deployment und Installation Guide Schritt für Schritt

### Schritt 1: Klonrepository
Öffnen Sie PowerShell als **Administrator** und Klonprojekt:
```powershell
git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
cd C:\adguardhome-tor-dns-fortress
```

### Schritt 2: Automatisierte Installation ausführen
```powershell
# Instalación 1-Click para equipos nuevos: doble clic en INSTALAR-TODO.cmd
# O mediante PowerShell avanzado (añade -IncludeSnort para desplegar también Snort IDS):
powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
```
Der Installateur muss entsprechend arbeiten:
1. Neutralisierung von `SharedAccess` bei der Registrierung (ohne `ServiceDll` zu verändern).
2. Kopie einer gepanzerten `C:\AdGuardHome\AdGuardHome.yaml`-Konfiguration.
3. Bereitstellung von `watchdog.ps1`, `fortress-analyzer.ps1`, `doh-tor-bridge.js`, `ai_dns_guard.js` und `decoy_dns.js` Skripten.
4. Verknüpfung von aktivierten Non-Loopback-Adaptern mit `127.0.0.1` (`::1` nur, wenn IPv6 aktiviert ist) und Verschlüsselung DPAPI von `config\.env`.
5. Registrierung von geplanten Aufgaben (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`) und, falls `-IncludeSnort` dies anzeigt, vollständige Integration von **Snort ids** (`scripts\setup-snort.ps1`).
6. Erworbenes System DNS-Cache (`Clear-DnsClientCache`) und Ausführung von **28**-Prüfungen.

---

## 7. Kunden- und Navigations-Setup (Brave, Chrome, Firefox)

### Für Chrom-Navigatoren (Brave, Google Chrome, Microsoft Edge)
1. **Vermeiden DoH Interne Forced auf numerische IPS:**
Chromium validiert SSL-Zertifikate strikt, wenn es DNS-Over-HTTPS direkt verwendet. Um die Tor-Pipeline der Festung bei 0 ms optimal zu nutzen:
   * Gehen Sie zu: `Configuración` > `Privacidad y Seguridad` > `Seguridad`.
   * Wählen Sie in **mit**Secure DNS Section**"with your current service provider"** (oder entfernen Sie es für die eindeutige Verwendung von `127.0.0.1` OS).
2. **Encrypted Customer Hello (ECH):**
Brave und Chrome haben ECH-Unterstützung. Nach der Auflösung von HTTPS-Anfragen (Typ 65) durch AdGuard Home mit Upstream-Server-Parametern verhandelt der Browser automatisch ECH mit unterstützten Sites (wie CloudFlare und GitHub) und verschlüsselt den SNI im TLS-Handshake.
3. **Relaunch des Browsers:**
Nach der Installation der Festung ist es **fundamental**, den gesamten Browserprozess (`brave://restart` oder `chrome://restart`) zurückzusetzen, um die Werkzeuge von Speicher-geklickten Sockets zu leeren.

---

## 8. Performance und Caché Optimist Optimierung

Ein gemeinsames Anliegen bei DNS-Konsultationen im Tor-Netzwerk ist die Latenz (150 ms - 400 ms pro 3 Sprungschaltung). Diese Architektur löst die Auswirkungen auf die Navigation mit einer **-Cache-Strategie auf zwei Ebenen**:

1. **Großzügige Cachegröße:** `cache_size: 33554432` (32 Megabyte im RAM, ausreichend, um mehr als 100.000 Domainnamen zu behalten).
2. **Caché Optimma`cache_optimistic: true`):**
Wenn die TTL von einer bereits konsultierten Domain abläuft, liefert AdGuard Home **die sofortige Antwort bei 0 m** an den Browser aus dem Speicher und sendet im Hintergrund die Abfrage über Tor, um die Registrierung zu erneuern. Der Benutzer nimmt die Verzögerung der Tor-Schaltung nie wahr.
3. **TTL Minimum Forced (Minimum Forced)`cache_ttl_min: 300`):**
Es verhindert, dass mikroskopische TTs (30 Sekunden) unnötige wiederholte Auflösungen erzwingen.

---

## 9. Vire Verification und Diagnose Suite

Das Repository beinhaltet ein integriertes `scripts\test_fortress.ps1` Monitoring Tool. Tun Sie es jederzeit:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
```

### Referenzprüfergebnisse:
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

Um unabhängig zu validieren, dass es keinen undichten, irreführenden Cache oder gestoppte Dienste gibt (negative Anti-`8.8.8.8` / `853`, `dnssec-failed.org`, tatsächlicher IP-Tor, Wachstum in Bytes von `alert.ids`, destruktive Wiederherstellung `Stop-Service` und Integrität **[Prüft](Verificacion-Cero-Confianza-y-Auditorias-de)**).

---

## 10. Wartungs-, Sicherheits- und Wiederherstellungskopien

### Schnelle Sicherheitskopie
Führen Sie mit PowerShell aus, um die Konfiguration und die Regeln zu sichern:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.backup.$(Get-Date -Format 'yyyyMMdd_HHmmss').yaml"
```

### Überprüfung von Echtzeit-Logs
* Wachhunde **Log:**
  ```powershell
  Get-Content "C:\AdGuardHome\watchdog.log" -Tail 20 -Wait
  ```
* **Log von Rye AI:**
  ```powershell
  Get-Content "C:\AdGuardHome\ai_guard.log" -Tail 20 -Wait
  ```
* **Log von Seat Traffic:**
  ```powershell
  Get-Content "C:\AdGuardHome\decoy.log" -Tail 20 -Wait
  ```
* **Security und Watcher Push Alerts:**
  ```powershell
  Get-Content "C:\Snort\log\alert.ids" -Tail 20 -Wait
  Get-Content "C:\Snort\log\notify\snort-notify.log" -Tail 20
  ```

---

## 11. Problemlösungsmatrix (Troubleshooting)

| Beobachtete Symptome | Wahrscheinliche Ursache | Sofortige Lösung |
| :--- | :--- | :--- |
| Der Browser zeigt `DNS_PROBE_POSSIBLE` beim Öffnen eines beliebigen Webs an. | Der Browser hat offene Restsockets oder `SharedAccess` hat Port 53 übernommen. | 1. Führen Sie `scripts\test_fortress.ps1`. <br/> 2. Starten Sie den Browser mit `brave://restart` neu. <br/> 3. Reinigen Sie Windows-Cache mit `Clear-DnsClientCache`. |
| Der Port SOCKS5 `9050` gibt Verbindungsfehler. | Der Dienst von Tor wurde oder wird derzeit einem Upgrade seines Netzwerkkonsenses unterzogen. | Führen Sie `Restart-Service tor -Force` aus und warten Sie 5 Sekunden, um alle 3 Sprünge einzustellen. |
| AdGuard Home beginnt nicht mit "port in use". | Ein anderer Windows-Prozess oder -Dienst hat versucht, Port 53 zu öffnen. | Führen Sie Schritt 1 von `scripts\install_fortress.ps1` aus, um den Port ausschließlich AdGuard Home zuzuweisen. |
| Die Seiten laden beim ersten Zugriff nach dem Einschalten des PCs langsam. | AdGuard Homes Cache ist kalt und Tor verhandelt seine ersten DoH-Schaltungen. | Normal für die ersten 60 Sekunden nach dem Start. Sobald der optimistische Cache gefüllt ist, werden die Antworten in 0 ms geliefert. |
| Der Browser zeigt `ERR_ADDRESS_INVALID` in einem dedizierten Dienst an (S. 4). 3) e. g `netflix.com`. | Snort ist passiv und blockiert nicht den verkehr. AdGuard Home gibt `0.0.0.0` mit `filtering.blocked_services.ids` oder einer lokalen Regel zurück. | Überprüfen Sie `filtering.blocked_services.ids` bei `C:\AdGuardHome\AdGuardHome.yaml` (oder Web-Panel) und führen Sie `Clear-DnsClientCache` aus. |
| `snort.exe -V` oder `SnortIDS` fehlgeschlagen durch DLLs Winpchap x86 oder Driver Npcap. | Der Snort Win64 Installer lässt DLLs x86 bei `C:\Snort\bin\`. | Es läuft `scripts\setup-snort.ps1` (Remote DLS x86 und fordert `C:\Windows\System32\Npcap` bei `PATH` heraus, ohne `WinDivert` zu berühren) und ist mit `COMPROBAR_SNORT.cmd` gültig. |
| Ohne das Internet an der Universität / Captive Portal oder bei Licht ein VPN. | `failsafe-dns.ps1` sieht `127.0.0.1:53` lebendig (Nicht-Notfall), überschreibt VPN-DNS oder blockiert `:53` / NRPT oder `HaGeZi filter_52` / `GoodbyeDPI` / Tor mit dem Netzwerk. | Koexistenz (`-Profile censorship` + `tor-bridges.ps1` + Ausnahme VPN) oder klare Pause von Überwachungsaufgaben + `failsafe-dns.ps1 -Restore`. Siehe [`Redes-Universitarias-VPN-y-Cortes-de-Red`](Redes-Universitarias-VPN-y-Cortes-de-Red-de). |
| Alle externen DNS gibt `SERVFAIL` nach Start oder Änderung der Uhr / Ruhezustand. | Schnelle Systemuhr (ungültige DNSSEC / Tor), `privacy` Profil mit UDP `:53` gefangen oder alte Steckdosen nach Dock / Ruhezustand. | Synchronisierte Stunde (`w32tm /resync /force`), kehren Sie zu `-Profile tor` zurück, wenn Sie sich im öffentlichen Netzwerk befinden, oder setzen Sie `tor` und `AdGuardHome_Fortress_DoHBridge` zurück. |

---

*Handbuch erstellt und gepflegt von [Jpscalero](https://github.com/jpscalero). Projekt geschützt unter einer Open-Source-Lizenz MIT.*
