# Zaawansowany system Hartowania i Operacji 🌐

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Aktualizacja v2.2.10 (2026- 12- 18):** Sieć hosta Hardening jest weryfikowana: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD i `NetbiosOptions=2` w aktywnych adapterach; Snort alerts `1000060` - `1000062` / `1000070` pochodzą z syntetycznego `verify_snort.ps1` i mDNS z innego sprzętu LAN, są one wyświetlane nieukryte i mają filtr `threshold.conf` (300 s / 120 s). · [Languages](Idiomas-pl) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Dla architektury DNS, takiej jak **AdGuard Home + Tor**, aby osiągnąć jej maksymalny potencjał prywatności i bezpieczeństwa, lokalni klienci (system operacyjny i przeglądarka internetowa) muszą być odpowiednio skonfigurowani, aby uniknąć wtórnych kanałów ucieczki (*boczny kanał przecieka*).

---

## 1. Usuwanie wentylatora w systemie Windows na poziomie systemu

Domyślnie system Windows zawiera dotychczasowe protokoły rozdzielczości nazw zaprojektowane dla lokalnych sieci biurowych w latach 90. Protokoły te mogą filtrować żądania poza lokalnym tunelem DNS:

### A. Dezaktywacja LLMNR (Rozdzielczość nazwy link- local multiast)
LLMNR jest krytycznym wektorem zatrucia w sieciach lokalnych (ataki typu *- Responder* / NettLM hash capture).
Otwórz PowerShell jako Administrator i uruchom:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. Dezaktywacja NetBIOS na TCP / IP
NetBIOS przekazuje okresowe (*transmisje*) transmisje, które zgłaszają nazwę sprzętu i domen wewnętrznych.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Ostateczna neutralizacja WPAD (Web Proxy Auto- Discovery)
WPAD aktywnie poszukuje hosta `wpad.<tudominio>` do pobierania proxy pines. Jeśli napastnik lub Twój IPS wstrzyknąć rejestr WPAD, można przekierować cały ruch internetowy.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resoludor Stub de Windows
Aby zapewnić, że system Windows nie będzie ponownie używać starego routera lub odpowiedzi ISP:
```powershell
Clear-DnsClientCache
```

---

## 2. Hardening for Chromium Navigation (Odważny, Google Chrome, Microsoft Edge)

Przeglądarki oparte na chromii posiadają zaawansowany asynchroniczny stos sieciowy (`BuiltInDnsClient`) do koordynacji z miejscową fortecą.

### A. Zabezpiecz optymalną konfigurację DNS w przeglądarce
* Przejdź do: Konfiguracja  (`brave://settings/security` lub `chrome://settings/security`).
* W sekcji **należy stosować bezpieczne DNS**:
  * **Zalecane rozwiązanie:**Wybierz**"z aktualnym dostawcą usług"**.
*Dlaczego?* Rezolucja została przekazana systemowi operacyjnemu (`127.0.0.1:53`), stosując AdGuard Home, optymistyczną pamięć RAM (0 ms), tunel Tor i AI Sentinel.
  * **UNIKAJ:** ręczne konfigurowanie `https://127.0.0.1/dns-query` w przeglądarce, chyba że lokalny certyfikat SSL z rozszerzeniem SAN specyficzne dla `127.0.0.1` IP zostało wydane i przywiezione. Fold DoH do liczbowego IP bez potwierdzonej przyczyny SAN `DNS_PROBE_POSSIBLE` Blokada.

### B. Name
ECH szyfruje nazwę domeny (SNI) podczas początkowego *handshake* TLS 1.3, uniemożliwiając pośrednikom w sieci fizycznej poznanie serwera, z którym się łączysz.
* Aby sprawdzić, czy Twoja przeglądarka posiada aktywny ECH: przejdź do `https://crypto.cloudflare.com/cdn-cgi/trace` i uzyskaj linię `sni=encrypted`.
* W twierdzy AdGuard Home rozwiązuje i dostarcza DNS **typ 65 (HTTPS / SVCB)** wymagane do negocjacji ECH bez ingerencji w szyfrowanie.

### C WebRTC Fugas Łagodzenie (wyciek IP)
WebRTC może próbować pominąć proxy i tunele wysyłając pakiety STON / TURN na UDP.
In Brave:
* Przejdź do: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Wybierz: **"To disabled UDP without proxy"** (*Unable non-proxy UDP*).

---

## 3. Hardening dla Mozilla Firefox

Firefox wykorzystuje niezależny stos sieciowy (Necko) z zaawansowanymi opcjami bezpieczeństwa dostępnymi w `about:config`:

| Parametr w `about:config` | Zalecana wartość | Cel |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (wyłączone) lub `5` (domyślnie) | Używa lokalnego resolvera systemu (`127.0.0.1:53`) kierowanego przez AdGuard Home + Tor zamiast delegowania do CloudFlare / NextDNS z Mozilli. |
| `network.dns.echconfig.enabled` | `true` | Włączenie szyfrowania SNI za pomocą szyfrowanego klienta Hello na TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Umożliwia użycie dzienników HTTPS DNS do przyspieszenia HTTP / 3 i ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Blokuje listę lokalnych interfejsów sieciowych poprzez WebRTC. |
| `network.prefetch-next` | `false` | Niestrudzenie predykcyjnego obciążenia niechcianych linków. |
| `network.dns.disablePrefetch` | `true` | Zapobiegać Firefox od rozwiązywania nazw domen przed kliknięciem użytkownika. |

---

## 4. Hardening Automation and Passive Audit (Snort IDS)

Instalator fort automatyzuje wszystkie te środki bez wprowadzania ręcznych zmian jeden po drugim:

* `scripts\harden-network-protocols.ps1`: wyłącza **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) oraz **SMBv1** na wszystkich aktywnych interfejsach.
* `scripts\harden-browser-doh.ps1`: blokuje wbudowane DoH **Chrome**, **Edge** i **Brave** za pomocą zasad rejestru, aby uniemożliwić obejście AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: normalizuje *fingerprinting*, telemetrię i zasady izolacji w przeglądarkach.
* bierny audyt sieci **z identyfikatorami Snort 2.9.x (`config/local.rules`):** Nawet jeśli host ma wyłączone LLMNR / NBT-NS / WPAD, inne urządzenia LAN mogą wydawać `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) lub sondaże `wpad`. Snort rejestruje te wydarzenia w `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`), aby potwierdzić w czasie rzeczywistym, że w sieci lokalnej nie ma przecieków ani aktywnych systemów.

Jeśli wolisz ponownie zastosować tylko dokręcanie protokołów Windows z PowerShell jako Administrator:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Aktualizacja dokumentacji na v2.2.10 Sprawdź [Języki](Idiomas-pl) dla 12 bramek i przetłumaczone dokumenty repozytorium.*
