# 🔎 Snort 2.9.x IDS Native to Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Aktualizacja do **v2.2.10** · [Languages](Idiomas-pl)

> **Pasywny czas trwania detekcji perymetralnej (`Snort 2.9.20-WIN64 GRE` + `Npcap`), współistnienie bez konfliktu z `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) oraz `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Dlaczego Snort 2.9.x Win64 w trybie pasywnym (a nie Snort 3)?

W systemie Windows 11, **Snort 3 nie posiada stabilnego natywnego wsparcia**poza WSL / Linux. Oddział**Snort 2.9.x Win64**(zweryfikowany na temat `2.9.20-WIN64 GRE Build 82`) oferuje native capture przy użyciu**Npcap** bez wirtualizacji lub przeciążenia sieci i działa jako usługa Windows (`SnortIDS`) ze zmniejszoną konsumpcją RAM.

| Decyzja techniczna | Realizacja w Twierdzy | Uzasadnienie |
| :--- | :--- | :--- |
| Silnik **IDS** | `Snort 2.9.20-WIN64` w `C:\Snort\bin\snort.exe` | Stabilność naturalna x64 z preprocesorami `sf_engine.dll` / `sf_*.dll` |
| **uchwyt kierowcy** | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Nietknięty NDIS LWF współistnieje z `WinDivert64.sys` (`GoodbyeDPI`) |
| Tryb operacyjny  | pasywne identyfikatory (`-A fast` do `C:\Snort\log\alert.ids`) | Zero ryzyka zablokowania portu `53` lub pogorszenia opóźnienia DNS |
| **Bezpieczne zgłoszenie**| `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**nie powiodło się - zamknięte**) | Bez cichego spadku do `https-direct` tylko opt- w grupie `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` anty-spam wybuchy |

---

## 2. Architektura i integracja z Twierdzą

```mermaid
flowchart LR
    LAN["🌐 Fizyczny adapter LAN / Wi-Fi"] -->|"Pasywna kopia L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Współistnienie bez zakłóceń"| LAN
    Snort -->|"Zapisuje powiadomienia (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (USŁUGA LOKALNA)"]
    Notify -->|"Odczytuje zaszyfrowany URL DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed przez SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Sieć Tor"]
    Tor --> Ntfy["📱 Prywatny temat ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Monitoruje SnortIDS, alert.ids i Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Kompresuje > 10 MB / zachowuje 14 plików .zip"| AlertLog
```

---

## 3. Automatyczne wdrażanie

Skrypt [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (lub główny instalator z `-IncludeSnort`) automatyzuje pełną integrację z systemem Windows 11 / 10:

1. **Przed lotem bez konfliktu:** Weryfikuje `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` at `53` port i autowykrywa rzeczywistą podsieć LAN, drzwi łącza i aktywowane `\Device\NPF_{GUID}` interfejs.
2. **DLS Łagodzenie x86:** Urzędnik Snort 2.9.20 Win64 Instalator kopie 32- bit DLS Winphoud (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) at `C:\Snort\bin\`. Integrator automatycznie usuwa je do `C:\Snort\bin\legacy-x86-winpcap-bak\` i wyzwania `C:\Windows\System32\Npcap` at `PATH` oraz `AppEnvironmentExtra`.
3. **Konfiguracja potwierdzona:** generuje `C:\Snort\etc\snort.conf` z `config/snort.conf.template` (z `config checksum_mode: none` tolerować *TCP checksum offload*) i instaluje `config/local.rules` (55 zasad). Ważne z `snort.exe -T -c C:\Snort\etc\snort.conf`.
4. **Usługa i zadania:**Registration `SnortIDS` track**NSSM** (`AppDirectory=C:\Snort\bin` Unit `npcap`), zadania `Snort_Notify_Watcher` (minimalne przywileje) `S-1-5-19`), `Snort_LogRotate` i `Snort_Health` (co 5 minut, udział mutaksów) `Global\\FortressSnortService` z watchdogiem, stałe Npcap `AdminOnly=1` i aktualizacje `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` i `snort-manager.ps1` zbiegają się w czasie z bratem repozytorium `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. 55 lokalnych zasad (`config/local.rules`)

Wszystkie zasady wykorzystują zmienne dynamiczne (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), format linii i zakres `SID 1000001` - `1000112`:

| Zakres SID | Kategoria | Co odbiera? |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **Monitoring Domeny** | Dostęp HTTP / SNI / DNS do `facebook`, `instagram`, `tiktok` i `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / zewnętrzne** | `echo-request` między `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) a pleśniami zewnętrznymi |
| `1000020`–`1000028` | **Scaneos Nmap** | SYN, FIN, XMAS, NULL i sondaże ładunku `Nmap` `:53` / `:80` `$LOCAL_IP` i zamiatanie `$HOME_NET` |
| `1000030` | **Access SSH** | TCP próbuje przenieść `22` chronionej maszyny |
| `1000040` | **RDP Access** | Próby TCP w porcie `3389` w `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (: 53)** | Port UDP / TCP `53` z `$HOME_NET` na serwery inne niż `127.0.0.1`, `$GATEWAY_IP` i `$LOCAL_IP` |
| `1000060`–`1000062` | **Lokalne odkrycie** | Ruch multicast / transmisja `mDNS` (`5353`), `LLMNR` (`5355`) oraz `NBT-NS` (`137` / `138`) w LAN |
| `1000070`–`1000071` | **Atak WPAD** | HTTP / DNS konsultacje lub wnioski z `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Ports Fortress** | DoT (`853`) na zewnątrz i w kierunku portów wewnętrznych (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | Rozszerzone zasady **(2.2.7 +)** | Siła brutto SSH / RDP, skanowanie ICMP i pożywienie, zdalny dostęp zewnętrzny, Telnet / FTP / SMB / RDP / VNC / SSDP do Internetu, porty tylne, eksfiltracja ICMP (`1000103` teraz `dsize:>512` rev: 2) i podejrzanych użytkowników |
| `1000110`–`1000112` | **Pobierz HTTP** | `.exe`, `.ps1` i `.bat` na samym końcu URI przy użyciu `pcre:"/\.ext([?#]|$)/iU"` (rev: 2) bez fałszywych `.battery` lub `/exec` |

---

## 5. Bezpieczne alarmy (`snort-notify.ps1`), rotacja i Watchdog

* Wysokie szyfrowanie entropii **za pomocą DPAPI:** Po wdrożeniu, wygenerowany zostaje 128- bitowy (`fortress-snort-<32 hex>`) randomizowany temat z `DPAPI LocalMachine` w `C:\Snort\etc\notify.env` (`ACL` ograniczone do `SYSTEM`, `Administradores` i `SERVICIO LOCAL` / `S-1-5-19`).
* **Zamknięta prywatność (v2.2.10):**z `SNORT_NTFY_VIA_TOR=1` (kombinacja)**nie ma automatycznego Fallback do `https-direct`**. Bezpośrednie wysyłanie jest dozwolone tylko z `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (jawny opt-in, który ujawnia rzeczywisty IP) lub niezależnie bez Tor. Każda próba wykorzystuje `--max-time 8` z 2 próbami i efemerycznym SOCKS5 creditial (`--proxy-user`) do wymuszenia innego obwodu. Jeśli Tor zawiedzie, zarejestrujesz `[WARN]` za pomocą błędu i wybitnych zdarzeń z backuffem 60 s, aby uniknąć blokowania odczytu `alert.ids`. URL / temat i token nigdy nie są przekazywane do linii poleceń (plik czasu z zastrzeżonym ACL usunięty z `finally`).
* **Wypełnienie v2.2.10:** do `.curlcfg` plik czasu jest tworzony pusty, łączy się z `icacls` przy użyciu rzeczywistych ASID (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) i tylko kopie są napisane, jeśli `$LASTEXITCODE` 0 (jeśli nie trafisz: `acl-failed-<código>`) `VER_SNORT.exe` (Niepodpisany Wizor WinForms, `FileVersion 0.0.0.0`) został wycofany z `C:\Snort` i zachowany jako zewnętrzny oparcie. podanie `COMPROBAR_SNORT.cmd` lub `GESTOR_SNORT.cmd`.
* **Antyspam i prywatność:** Zagrożenia związane z ostrzeżeniem przed winogronami (tłumienie generalne `20 s` / `60 s` przy odkryciu sieci LAN i szczycie 6 przesyłek każdy `15 s`) i ukrywa wewnętrzne oktety (`LAN(.xxx)`, `LAN-IPv6`).
*  **Pełny obrót:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) codziennie `03:30` i co `6 horas`: kompres `alert.ids` podczas przejazdu `10 MB` w `C:\Snort\log\archive\alert-*.ids.zip` (zachowuje 14), połowy czystki `snort.log.*` więcej niż 24 h, **zachowuje najnowszy logowanie 10 NSSM** (`snort-service.stderr-*` / `stdout-*`) i złamane `notify\snort-notify.log` a `.old` jeżeli więcej niż 1 MB.
* **Strażnik (`watchdog.ps1`) oraz `Snort_Health`:** oba zegarki `SnortIDS`, `snort.exe`, `alert.ids` oraz `Snort_Notify_Watcher`. podziel się `Global\\FortressSnortService` mutax, aby uniknąć ponownego rozpoczęcia służby natychmiast. Zegarek pies ponownie uruchamia Tor, jeśli jego wyjście się nie powiedzie.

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

## 6. Interfejsy NPF i ograniczenia dotyczące systemu Windows 11

| Interfejs NPF | Użyj w Twierdzy | Uwagi i ograniczenia |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | Usługa ciągła **`SnortIDS`** | Przechwytywanie ruchu w sieci LAN, wyciek i ruch multicast / transmitowany przez osoby trzecie (p. 3) e. g mDNS). W Wi- Fi *oraz* (`Dot11Support=0`) adaptery, oprogramowanie firmowe 802.11, unikast do odrzutów przeznaczony wyłącznie do innych sieci LAN MTS |
| `\Device\NPF_Loopback` | **Terminy audytu na żądanie** | Uchwyt `127.0.0.1` i lokalnych połączeń do własnego IP. Jest wyłączona z ciągłej obsługi, aby uniknąć ciągłego hałasu z `decoy_dns.js` oraz `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` w przeglądarce nie pochodzi z Snort:** Snort działa w trybie pasywnym i nie blokuje połączeń. Jeśli legalna dziedzina (takie jak `netflix.com`) pokazuje `ERR_ADDRESS_INVALID`, AdGuard Home wraca `0.0.0.0` stosowanie `filtering.blocked_services.ids` lub reguły zwyczajowej w `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Walidacja przy 1 odwróceniu kolców i czystszych

* **Kompleksowa weryfikacja:**Double- click**`COMPROBAR_SNORT.cmd`**(lub run) `verify_snort.ps1`), który sprawdza kompletny apartament**28 / 28**z Fortecy (`test_fortress.ps1`), status `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 zasad, odczyt / obrót `alert.ids` zadań domowych `Snort_Notify_Watcher`, pchnięcie ntfy przez Tor i manifesto SHA- 256.**`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) oferuje 12 opcji: status, wpisy, zasady, konfigurację, weryfikację, obsługę, rotację, powiadomienia, integralność, sprawozdanie, zadania i pomoc.
*  **Kompletna i nieniszcząca rewersja:**Aby całkowicie usunąć Snort (`SnortIDS` zadania, `C:\Snort` oraz dodano dane wejściowe do `PATH`) przywrócenie `watchdog.ps1` oraz `fortress.manifest.json` oryginał**Nietknięty `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` oraz `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Zob. także sprawozdanie referencyjne [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Związek z `jpscalero/snort-fortress`:** Idy Snort są również publikowane jako niezależne repozytorium i wydanie (`jpscalero/snort-fortress` v1.1.0). W tym repozytorium, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` oraz `snort-logrotate.ps1` są identyczne z tą wersją. `scripts/setup-snort.ps1` jest wdrożenie kanoniczne oraz `extras/snort/*.ps1` są opakowania kompatybilności.
