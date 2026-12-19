# Sieci uniwersyteckie 🏫, VPN i Internet Connection Cortes

[Español](Redes-Universitarias-VPN-y-Cortes-de-Red) · [English](Redes-Universitarias-VPN-y-Cortes-de-Red-en) · [Français](Redes-Universitarias-VPN-y-Cortes-de-Red-fr) · [Deutsch](Redes-Universitarias-VPN-y-Cortes-de-Red-de) · [Português](Redes-Universitarias-VPN-y-Cortes-de-Red-pt) · [Italiano](Redes-Universitarias-VPN-y-Cortes-de-Red-it) · [Polski](Redes-Universitarias-VPN-y-Cortes-de-Red-pl) · [Русский](Redes-Universitarias-VPN-y-Cortes-de-Red-ru) · [中文](Redes-Universitarias-VPN-y-Cortes-de-Red-zh) · [العربية](Redes-Universitarias-VPN-y-Cortes-de-Red-ar) · [Ελληνικά](Redes-Universitarias-VPN-y-Cortes-de-Red-el) · [Svenska](Redes-Universitarias-VPN-y-Cortes-de-Red-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** Equisafe DNS nie wchodzi już w stan awaryjny z powolnym obwodem Tor: rzeczywista sonda UDP z 6,5 s timeout, kilka rund (`ProbeAttempts` / `ProbeDelaySeconds`) i dodatkowa runda, jeśli usługa jest uruchomiona z Socks 9050 otwarte. wyraźna odbudowa za pomocą `scripts\failsafe-dns.ps1 -Restore`. · [Languages](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **cape- by- peleryna analiza techniczna, dlaczego Internet można wyciąć na uniwersytecie, centrum pracy lub sieci publicznej - zarówno za pomocą DNS Fortress i łącząc z VPN - ze wszystkimi innymi potencjalnymi scenariuszami upadku i jak je rozwiązać.**

---

## 1. Mapa nieudanej instytucji i z VPN

```mermaid
flowchart TD
    Red["🏫 Sieć uniwersytecka / VPN"] --> Gate{"Portal przechwytujący czy blokada Tor/53?"}
    Gate -->|"Portal przechwytujący / brak wcześniejszego Internetu"| Fail1["⚠️ Failsafe widzi aktywny 127.0.0.1:53 TCP<br/>Nie przechodzi w EMERGENCY; firewall blokuje :53 DHCP"]
    Gate -->|"Firewall NGFW blokuje Tor lub UDP :53"| Fail2["⚠️ Tor 9050 lub Unbound 5335 zablokowany<br/>Most 5336 zwraca SERVFAIL"]
    Gate -->|"VPN split-DNS lub aktywny kill-switch"| Fail3["⚠️ failsafe/analyzer wymuszają 127.0.0.1 na karcie VPN<br/>Blokada :53/NRPT psuje intranet lub kill-switch"]
    Gate -->|"Filtr HaGeZi + MTU GoodbyeDPI"| Fail4["⚠️ filter_52 blokuje host VPN lub WinDivert fragmentuje pakiety przy niskim MTU"]
```

---

## 2. Sprawa A: Cięcie za pomocą TYLKO DNS Fortecy na Uniwersytecie lub Centrum

Nawet bez włączania VPN, połączenie z WiFi (*eduran*, sieć gości) lub Ethernet z centrum może odciąć połączenie z pięciu prawdziwych powodów architektury:

1. Portal wewnętrzny **dołączony do pętli zamkniętej (`Test-AdGuard53`)**:
   - `scripts/failsafe-dns.ps1` sprawdza, czy AdGuard odpowiedział otwierając gniazdo TCP na `127.0.0.1:53` (`Test-AdGuard53`), bez konsultacji z Internetem (aby uniknąć sytuacji awaryjnej, jeśli tylko upgrade zawiedzie).
   - Ponieważ `AdGuardHome.exe` pozostaje lokalnie aktywny, **nie wchodzi do `MODO EMERGENCIA`**: utrzymuje `127.0.0.1` w adapterze Wi- Fi i aktywuje `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`).
   - Ruter kampusu wymaga używania swojego wewnętrznego DNS DHCP (`10.x.x.x` / `172.16.x.x`) rozwiązanie wewnętrznego portalu uwierzytelniania i zablokowanie poprzedniego ruchu zewnętrznego. Wynik: Tor (`9050`) nie jest kompletny *bootstrap* -> `doh-tor-bridge.js` (`5336`) zwraca `SERVFAIL` - > Windows również nie rozwiązuje portalu przez UDP `:53` Bo firewall go blokuje.
2. Zapory zapory Uniwersytetu **blokujące Tor bezpośrednio lub DoH publiczne węzły**:
   - Wiele kempingów wykorzystuje zapory NGFW / IPS, które blokują porty Tor (`9001`, `9030`), druki TLS Tor i znane publicznie DoH IPS.
   - `127.0.0.1:53` słucha na szczeblu lokalnym, ale konsultacje bez żadnych zmian wygasają (`upstream_timeout: 5s` w `AdGuardHome.yaml` leapt przed `12s` na moście `doh-tor-bridge.js`). roztwór: mosty (`snowflake` lub `obfs4`) oraz profil `censorship`.
3. **Inspection TLS (institutional proxy MITM) lub WPAD / PAC**:
   - `doh-tor-bridge.js` ściśle potwierdza zdalne zaświadczenie TLS przeciwko `dns.quad9.net` i `cloudflare-dns.com` za pomocą stałych ipów na SOCKS5. Proxy firmy HTTPS z własnym certyfikatem łamie walidację, jeśli Tor nie obejdzie się z mostem.
   - Ponadto `scripts/harden-network-protocols.ps1` ustawia `AutoDetect = 0` i `DisableWpad = 1`, usuwając autodetekcję WPAD / PAC, jeżeli sieć centrum wymaga, aby zostały one wprowadzone do Internetu.
4. **Stosowanie `privacy` (Unbound rekursywne `:5335`)** profil:
   - Unbound wydaje się jasne przez `53/UDP` do root i autorytatywne serwery Prawie wszystkie sieci uniwersyteckie blokują wszelkie zewnętrzne `:53` UDP, które nie idą do lokalnych DNS (`SERVFAIL` instant).
5. **`GoodbyeDPI` (`WinDivert64.sys`) interferencja z NAC 802.1X lub OSP ściśle**:
   - NEC 802.1X steruje lub pola *middlebox* odrzucona rozdrobnienie TCP `ClientHello` pozostawić HTTPS stron internetowych powieszony z `ERR_CONNECTION_TIMED_OUT` lub `ERR_CONNECTION_RESET` Chociaż DNS rozwiązuje.

---

## 3. Sprawa B: Sąd za pomocą VPN + The Fortress 's DNS na Uniwersytecie lub Firma

Po uruchomieniu **VPN** (uniwersytet jako *Cisco AnyConnect*, *GlobalProtect*, *FortiClient*, *OpenVPN*, *WireGuard* lub handlowych jako *Mullvad Przewodniczący*, *ProtonVPN*, *Skala*) powyżej **Forteca**interakcja**7 równoczesnych przypadków** To wyciąć zarówno intranet i Internet:

1. **VPN wirtualny adapter porwania przez `failsafe-dns.ps1` oraz `fortress-analyzer.ps1`**:
   - Zarówno `Get-TargetAdapters` (`failsafe-dns.ps1`) jak `Get-FortressAdapters` (`fortress-analyzer.ps1`) wybierz **wszystkie adaptery** (`Get-NetAdapter -IncludeHidden`) z IP, które nie zawiera `*Loopback*`, rejestrując wirtualne karty VPN (`Wintun`, `TAP-Windows`, `WireGuard`, `AnyConnect`, `FortiSSL`, `Tailscale`).
   - Każdy `1–2 minutos` nadpisuje DNS z karty VPN na `127.0.0.1` (i `::1`) i reaktywuje `AdGuard_Block_Outbound_DNS_UDP/TCP`.
2. **Split- DNS Rupture, Intranet Universitaria i NRPT tabeli z Windows**:
   - Centrum VPN przypisuje wewnętrzne standardy DNS (`10.x.x.x` / `172.16.x.x`) i **NRPT** (`Get-DnsClientNrptPolicy`) dla wewnętrznych domen (`*.uni.local`, wirtualny kampus, biblioteki).
   - Wymuszając `127.0.0.1`, AdGuard wysyła swoje prywatne nazwiska Tor do Quad9 / Cloudflare (`NXDOMAIN`). Jeśli Windows próbuje korzystać z tabeli NRPT do VPN DNS przez `:53`, `AdGuard_Block_Outbound_DNS_UDP/TCP` (`Program=Any`) po cichu wyrzucić go. Wielu klientów VPN wykrywa tę niespójność i **obala połączenie VPN lub zablokuje cały ruch**.
3. **Kolizja z *Kill- Switch* / anty-WFP wyciek z VPN Full- Tunnel**:
   - Commercial VPN blokuje lokalne konsultacje z `127.0.0.1:53` na zewnątrz tunelu, podczas gdy The Fortress blokuje `:53`, `853` i Ips DoH z tunelu VPN (`AdGuard_Block_Outbound_*`). Obie firewalle się blokują: **wyjście zerowe DNS** (`DNS_PROBE_FINISHED_NO_INTERNET`).
4. **Zamknięty serwer VPN `HaGeZi filter_52`** lista:
   - `config/AdGuardHome.template.yaml` zawiera aktywowany **`HaGeZi Encrypted DNS/VPN/TOR/Proxy Bypass` (`filter_52`)**, który może zwrócić `0.0.0.0` / `NXDOMAIN` do domeny uniwersyteckiej lub komercyjnej drogi startowej VPN przed założeniem tunelu.
5. **Tor- over- VPN i `5s` vs. `12s`** reset obwodu:
   - Podłączanie VPN zmienia domyślne drzwi łącza systemu Windows Obwody `tor.exe` (`9050`) są osierocone i muszą być przebudowane na 3 skoki *wewnątrz* z tunelu (10- 30 s). Z dużym opóźnieniem, `upstream_timeout: 5s` w AdGuard zmniejsza żądania przed `12s` z mostu `doh-tor-bridge.js`.
6. **Podwójne rozdrobnienie przez `GoodbyeDPI` + MTU zredukowane z VPN**:
   - WireGuard (`MTU ~1420`) i OpenVPN/IPsec (`MTU 1280–1380`) kolidują z pakietami fragmentowanymi/zmienianymi przez `WinDivert`, blokując *handshake* TLS.
7. **`VirtualAddrNetworkIPv4 10.192.0.0/10` zderzenie z Tor**:
   - W `config/torrc.template`, `.onion` jest mapowana na `10.192.0.0/10`. Jeśli sieć uniwersytecka lub pula VPN przypisuje adresy na adres `10.192.0.0` - `10.255.255.255`, trasy lokalne i Tor pokrywają się.

---

## 4. Tryby diagnostyki i rozliczeń

### Rapid Medical Command (Administrator PowerShell)

```powershell
# Ver DNS en cada adaptador (incluidas tarjetas virtuales VPN y ocultas)
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 |
  Where-Object { $_.ServerAddresses } |
  Select-Object InterfaceAlias, AddressFamily, ServerAddresses

# Ver reglas NRPT y rutas por defecto
Get-DnsClientNrptPolicy -ErrorAction SilentlyContinue
Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
  Select-Object InterfaceAlias, NextHop, RouteMetric

# Logs clave y aislamiento Tor vs DNS vs HTTPS
Get-Content C:\AdGuardHome\failsafe.log -Tail 20
Get-Content C:\AdGuardHome\analyzer.log -Tail 20
Get-Content C:\AdGuardHome\doh-bridge.log -Tail 20
Resolve-DnsName example.com -Server 127.0.0.1 -DnsOnly
curl.exe --socks5-hostname 127.0.0.1:9050 -I --max-time 12 https://check.torproject.org/
```

### Opcja A - Życie z AdGuard + Tor (Split- DNS lub kampus filtrujący Tor)

1. Dodaj wyjątek priorytetowy do filtrów AdGuard (*- >*) dla domeny VPN w porównaniu z `filter_52`: `@@||vpn.tu-universidad.edu^$important`.
2. Przełącz na profil **`censorship`** (`upstream_timeout: 10s`) i aktywuj mosty `snowflake`, jeśli kampus filtruje bezpośrednio Tor:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\apply-dns-profile.ps1 -Profile censorship -Restart
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
   powershell -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Apply snowflake -Restart
   ```
3. Jeśli strony internetowe TLS przegapią MTU / NEC po rozwiązaniu DNS, tymczasowo wstrzymaj `GoodbyeDPI`: `Stop-Service GoodbyeDPI -Force`.
4. Jeśli intranet / VPN używa `10.192.0.0/10`, zmień `VirtualAddrNetworkIPv4` w `torrc` a `172.16.0.0/12` i zresetuj `tor`.

### Opcja B - Czysty zakres czasowy (wewnętrzne portale, wymagane WPAD lub VPN Full- Tunnel z Kill- Switch)

> [!IMPORTANT]
> Uruchomienie tylko `failsafe-dns.ps1 -Restore` nie jest wystarczające, ponieważ `Analyzer` (1 min), `Failsafe` (2 min), `Watchdog` (5 min) i `Guard` (10 min) automatycznie przywracają `127.0.0.1` i firewall rules.

```powershell
# 1. PAUSAR tareas supervisoras y restaurar DNS DHCP + apagar reglas anti-fuga
$fortressTasks = @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)
foreach ($t in $fortressTasks) {
  Stop-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
  Disable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
}
Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
  Where-Object { $_.CommandLine -like '*watchdog.ps1*' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Restore
# Solo si el centro obliga WPAD/PAC: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -Undo
```

```powershell
# 2. REACTIVAR toda la fortaleza tras iniciar sesion en el portal o desconectar la VPN
foreach ($t in @(
  'AdGuardHome_Fortress_Watchdog',
  'AdGuardHome_Fortress_Guard',
  'AdGuardHome_Fortress_Failsafe',
  'AdGuardHome_Fortress_Analyzer'
)) {
  Enable-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue | Out-Null
  Start-ScheduledTask -TaskName $t -ErrorAction SilentlyContinue
}
# Si hiciste -Undo antes: powershell -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1 -TargetDir C:\AdGuardHome
powershell -ExecutionPolicy Bypass -File C:\AdGuardHome\failsafe-dns.ps1 -Trace
powershell -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

## 5. Dodatkowy katalog Internet Connection Cortes

| Przyczyna | Objawy | Przyczyna / roztwór techniczny |
|---|---|---|
| **portal wewnętrzny (hotel / lotnisko / pociąg)**| "Połączony bez Internetu" nie otwiera portalu internetowego. | `failsafe-dns.ps1` widzi `:53` TCP żyje i blokuje DHCP `:53` UDP. Tymczasowo wykorzystuje**Wariant B** i reaktywuje poprzez uwierzytelnianie. |
| **Szybki zegar systemowy (NTP / CMOS / dual- boot)** | Prawie każda dziedzina daje `SERVFAIL` i Tor chybia bootstrap. | Tor odrzuca popołudniowy konsensus, a DNSSEC (`enable_dnssec: true`) unieważnia `RRSIG`. Godzina Synonyza (`w32tm /resync /force`) i zresetować `tor` + `AdGuardHome`. |
| **Profil `privacy` zablokowany przy UDP `:53` wychodzącym** | To tnie wszystko po przejściu do `-Profile privacy` Wrócił. `tor`. | Unbound `5335` powinno być jasne co do `53/UDP` Wiele sieci go blokuje. Wracaj do `apply-dns-profile.ps1 -Profile tor -Restart`. |
| **Network IPv6- lub RDNSS `fec0:...` vs. `aaaa_disabled: true`** | Podłączenie tylko IPv6 lub DNS IPv6 od operatora bez wyjścia IPv4. | Sprawdź `Get-DnsClientServerAddress`, `ClientUseIPv6` w `torrc` i `aaaa_disabled` w `AdGuardHome.yaml` lub skorzystaj z opcji B. |
| **Hibernacja / zmiana WiFi <-> USB Dock (`Ethernet 2`)** | Czas 30 - 90 s po przebudzeniu lub zmianie adaptera. | `watchdog.ps1` synchronizuje `bind_hosts` tylko dla gniazd `Wi-Fi` / `Ethernet` i HTTP / 2 / SOCKS5. Reboot `tor`, `AdGuardHome_Fortress_DoHBridge` i uruchom `Clear-DnsClientCache`. |
| **Most DoH / Tor `5336` zatrzymane lub nasycone** | `:53` słuchać, ale nowe domeny dać `SERVFAIL`. | Test `Test-NetConnection 127.0.0.1 -Port 5336` i `doh-bridge.log` uruchomić `fortress-analyzer.ps1 -Once` lub zresetować `AdGuardHome_Fortress_DoHBridge`. |
| **okno 2 min po ręcznym upadku `AdGuardHome`** | Nagłe cięcie, gdy AdGuard zatrzymuje się ręcznie. | Aktywne `AdGuard_Block_Outbound_DNS_*` zasady do `failsafe-dns.ps1` Biegi. Start `AdGuardHome` lub uruchomić `failsafe-dns.ps1 -Trace`. |
|  **Niezgodność `GoodbyeDPI` z EDR / Anticheat / DPI**  | DNS rozwiązuje (`127.0.0.1`), ale HTTPS daje `ERR_CONNECTION_RESET`. | Przestań. `Stop-Service GoodbyeDPI -Force` Tunel DNS o Tor pozostaje chroniony. |
| **Fałszywa blokada selektywna (`ERR_ADDRESS_INVALID` / `HaGeZi` / AI)** | Konkretne witryny lub CDN nie działają i wyglądają na awarię sieci. | Sprawdź *Dziennik zapytań* pod `http://127.0.0.1:3000` (`blocked_services` lub kwarantanna `ai_dns_guard.js`), odblokuj i uruchom `Clear-DnsClientCache`. |
| **Strażnik wejścia Tor spada lub dusi** | `tor` `Running` at `9050` ale `check.torproject.org` nie udaje. | Aktywuje mosty za pomocą `scripts\tor-bridges.ps1 -Apply snowflake -Restart`. |

Sprawdź także wszystkie szczegóły w [docs/TROUBLESHOOTING.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/TROUBLESHOOTING.md).

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
