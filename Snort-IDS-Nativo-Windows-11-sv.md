# 🔎 Snort 2.9.x IDS Native till Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Uppdaterad till **v2.2.10** · [språk](Idiomas-sv)

> **Passiv realtid Perimetral Detection Cap (`Snort 2.9.20-WIN64 GRE` + `Npcap`), samexisterar utan konflikt med `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) och `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Varför Snort 2.9.x Win64 i passivt läge (och inte Snort 3)?

På Windows 11 har **Snort 3 inte stabilt** stöd utanför WSL / Linux. **Snort 2.9.x Win64** gren (verifierad om `2.9.20-WIN64 GRE Build 82`) erbjuder infödda fångar med **Npcap** utan virtualisering eller nätverksöverbelastning och körs som Windows (`SnortIDS`) tjänst med minskad RAM-förbrukning.

| Tekniskt beslut | Implementering vid fästningen | Reason |
| :--- | :--- | :--- |
| **IDS Motor** | `Snort 2.9.20-WIN64` på `C:\Snort\bin\snort.exe` | Naturlig stabilitet x64 med `sf_engine.dll` / `sf_*.dll` preprocessorer |
| **Driver fånga** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Orörd NDIS LWF samexisterar med `WinDivert64.sys` (`GoodbyeDPI`) |
| **Operating Mode** | passiva id (`-A fast` till `C:\Snort\log\alert.ids`) | Noll risk för blockering av `53`-port eller nedbrytning av DNS-latens |
| **Säker meddelande** | `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**misslyckades - stängd**) | Utan tyst återgång till `https-direct` endast opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` grupp anti-spam brister |

---

## 2. Arkitektur och integration med fästningen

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

## 3. Automatiserad distribution

[`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (eller masterinstallatör med `-IncludeSnort`) automatiserar fullständig integration i Windows 11/10:

1. **Pre-flight utan konflikt:** Verifierar `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` på `53`-porten och autodetekterar det faktiska LAN-undernätverket, länkdörren och aktiverat `\Device\NPF_{GUID}`-gränssnittet.
2. **DLS Mitigation x86:** Den officiella Snort 2.9.20 Win64 installer kopierar 32-bitars DLS Winpchap (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) på `C:\Snort\bin\`. Integratorn tar automatiskt bort dem till `C:\Snort\bin\legacy-x86-winpcap-bak\` och utmanar `C:\Windows\System32\Npcap` på `PATH` och `AppEnvironmentExtra`.
3. **Validated Configure:** genererar `C:\Snort\etc\snort.conf` från `config/snort.conf.template` (med `config checksum_mode: none` för att tolerera *TCP checksum offload*) och installerar `config/local.rules` (55 regler). Giltigt med `snort.exe -T -c C:\Snort\etc\snort.conf`.
4.  **Service och uppgifter:** Registrering `SnortIDS` spår **NSSM** (`AppDirectory=C:\Snort\bin` Enhet `npcap`), uppgifter `Snort_Notify_Watcher` (minsta privilegier) `S-1-5-19`), `Snort_LogRotate` och `Snort_Health` (var 5 min, mutex aktie) `Global\\FortressSnortService` med vakthund), fixerad Npcap `AdminOnly=1` och uppdateringar `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` och `snort-manager.ps1` sammanfaller med förvaringsbror `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. De 55 lokala reglerna (`config/local.rules`)

Alla regler använder dynamiska variabler (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), linjeformat och intervall `SID 1000001` - `1000112`:

| SID range | Kategori | Vad är hon plocka upp? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Monitoring Domains** | HTTP / SNI / DNS tillgång till `facebook`, `instagram`, `tiktok` och `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / Extern** | `echo-request` mellan `$HOME_NET` (`"Haciendo ping entre equipos de la red"`och externa pings |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NULL och payload omröstningar `Nmap` till `:53` / `:80` av `$LOCAL_IP` och svepande `$HOME_NET` |
| `1000030` | **Access SSH** | TCP försöker portera `22` av den skyddade maskinen |
| `1000040` | **RDP Access** | TCP-försök på `3389`-port på `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | UDP / TCP-trafikport `53` från `$HOME_NET` till andra servrar än `127.0.0.1`, `$GATEWAY_IP` och `$LOCAL_IP` |
| `1000060`–`1000062` | **Lokal upptäckt** | Multicast trafik / sänd `mDNS` (`5353`), `LLMNR` (`5355`) och `NBT-NS` (`137` / `138`) i LAN |
| `1000070`–`1000071` | **Attack WPAD** | HTTP / DNS-konsultationer eller förfrågningar med `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Ports Fortress** | DoT (`853`) utgående och externa försök till interna hamnar (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **utökade regler (2.2.7 +)** | SSH / RDP bruttokraft, ICMP-skanningar och mat, fjärr externa åtkomster, Telnet / FTP / SMB / RDP / VNC / SSDP till Internet, bakdörrar, ICMP exfiltration (`1000103` nu `dsize:>512` rev: 2) och misstänkta användare |
| `1000110`–`1000112` | **Ladda ner HTTP** | `.exe`, `.ps1` och `.bat` i slutet av URI med `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) utan falsk `.battery` eller `/exec` |

---

## 5. Secure Push Alerts (`snort-notify.ps1`), Rotation och Watchdog

* **Topic High Entropy kryptering med DPAPI:** När den distribueras, en 128-bitars (`fortress-snort-<32 hex>`) randomiserade ämne med `DPAPI LocalMachine` på `C:\Snort\etc\notify.env` (`ACL` begränsad till `SYSTEM`, `Administradores` och `SERVICIO LOCAL` / `S-1-5-19`) genereras.
* **Misslyckad integritet (v2.2.10):** med `SNORT_NTFY_VIA_TOR=1` (kombination) **har ingen automatisk Fallback till `https-direct`**. Direktsändning är endast tillåten med `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (explicit opt-in som avslöjar den faktiska IP) eller oberoende utan Tor. Varje försök använder `--max-time 8` med 2 försök och en ephemeral SOCKS5 referens (`--proxy-user`) för att tvinga en annan krets. Om Tor misslyckas kommer du att registrera `[WARN]` med fel och enastående händelser med backoff på 60 s för att undvika att blockera läsning av `alert.ids`. URL / ämne och token överförs aldrig på kommandoraden (tidsfil med begränsad ACL raderad från `finally`).
* **Fyllning v2.2.10:** tid filen `.curlcfg` skapas tom, blandar med `icacls` med faktiska ASids (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) och endast kopior skrivs om `$LASTEXITCODE` är 0 (om du missar: `acl-failed-<código>`) `VER_SNORT.exe` (Unsigned WinForms Visor, `FileVersion 0.0.0.0`) drogs tillbaka från `C:\Snort` och bevarades som en extern ryggstöd. Använd `COMPROBAR_SNORT.cmd` eller `GESTOR_SNORT.cmd`.
* **Antispam och integritet:** Grape alert bursts (DIY förtryck av allmän `20 s` / `60 s` på LAN upptäckt och toppen av 6 transporter varje `15 s`) och döljer interna okteter (`LAN(.xxx)`, `LAN-IPv6`).
* **Full rotation:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) dagligen `03:30` och varje `6 horas`: komprimera `alert.ids` medan du passerar `10 MB` i `C:\Snort\log\archive\alert-*.ids.zip` (behåller 14), rensar fångar `snort.log.*` mer än 24 h, **bevarar den senaste 10 NSSM inloggning** (`snort-service.stderr-*` / `stdout-*`) och brutna `notify\snort-notify.log` en `.old` om mer än 1 MB.
* **Watchdog (`watchdog.ps1`) och `Snort_Health`:** båda titta på `SnortIDS`, `snort.exe`, `alert.ids` och `Snort_Notify_Watcher`. dela `Global\\FortressSnortService` mutex för att undvika att återinitiera tjänsten samtidigt. Klockhunden startar också Tor om dess utgång misslyckas.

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

## 6. NPF-gränssnitt och begränsningar på Windows 11

| NPF-gränssnitt | Använd på fästningen | Anteckningar och begränsningar |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **kontinuerlig service `SnortIDS`** | Fånga LAN-trafik, läckage och multicast / sändning av trafik från tredje part (p. 3) e. g mDNS). I Wi-Fi *och* (`Dot11Support=0`) adaptrar, firmware 802.11 kasta unicast avsedd uteslutande för andra LAN MTS |
| `\Device\NPF_Loopback` | **Tidsrevision under efterfrågan** | Fånga `127.0.0.1` och lokala anslutningar till din egen IP. Det är uteslutet från kontinuerlig service för att undvika konstant buller från `decoy_dns.js` och `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` I webbläsaren kommer inte från Snort:** Snort fungerar i passivt läge och blockerar inte anslutningar. Om en legitim domän (till exempel `netflix.com`) visar `ERR_ADDRESS_INVALID`, AdGuard Home återvänder `0.0.0.0` Använda `filtering.blocked_services.ids` eller en anpassad regel vid `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Validering vid 1 Clic och Cleaner Reversion

*  **Omfattande kontroll:** Dubbelklick **`COMPROBAR_SNORT.cmd`** (eller springa) `verify_snort.ps1`), som kontrollerar hela sviten **28/28** från fästningen (fästningen) `test_fortress.ps1`), status för `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 regler, läsning/rotation av `alert.ids` Homework `Snort_Notify_Watcher`, push ntfy Tor och manifest SHA-256. **`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) erbjuder 12 alternativ: status, varningar, regler, konfiguration, verifiering, service, rotation, meddelanden, integritet, rapport, uppgifter och hjälp.
* **Fullständig och icke-destruktiv omvandling:** För att helt ta bort Snort (`SnortIDS` uppgifter, `C:\Snort` och lägga till ingångar till `PATH`) återställa `watchdog.ps1` och `fortress.manifest.json` original **orörd `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` och `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Se även referensrapporten [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **förhållande med `jpscalero/snort-fortress`:** Snort-ids publiceras också som ett oberoende lager och release (`jpscalero/snort-fortress` v1.1.0). Vid detta lager är `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` och `snort-logrotate.ps1` identiska med den versionen. `scripts/setup-snort.ps1` är det kanoniska genomförandet och `extras/snort/*.ps1` är kompatibilitetsutbrott.
