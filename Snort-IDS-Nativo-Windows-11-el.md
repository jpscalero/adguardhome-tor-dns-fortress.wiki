# 🔎 Snort 2.9.x IDS ιθαγενής στα Windows 11

[Español](Snort-IDS-Nativo-Windows-11) · [English](Snort-IDS-Nativo-Windows-11-en) · [Français](Snort-IDS-Nativo-Windows-11-fr) · [Deutsch](Snort-IDS-Nativo-Windows-11-de) · [Português](Snort-IDS-Nativo-Windows-11-pt) · [Italiano](Snort-IDS-Nativo-Windows-11-it) · [Polski](Snort-IDS-Nativo-Windows-11-pl) · [Русский](Snort-IDS-Nativo-Windows-11-ru) · [中文](Snort-IDS-Nativo-Windows-11-zh) · [العربية](Snort-IDS-Nativo-Windows-11-ar) · [Ελληνικά](Snort-IDS-Nativo-Windows-11-el) · [Svenska](Snort-IDS-Nativo-Windows-11-sv)

> Ενημέρωση σε **v2.2.10** · [Γλώσσες](Idiomas-el)

> **Παθητικό καπάκι ανίχνευσης σε πραγματικό χρόνο (`Snort 2.9.20-WIN64 GRE` + `Npcap`), συνυπάρχουν χωρίς σύγκρουση με `AdGuard Home` (`127.0.0.1:53` / `::1:53`), `Tor SOCKS5` (`127.0.0.1:9050`) και `GoodbyeDPI` (`WinDivert64.sys`).**

---

## 1. Γιατί Snort 2.9.x Win64 σε παθητική λειτουργία (και όχι Snort 3);

Στα Windows 11, το **Snort 3 δεν έχει σταθερή μητρική υποστήριξη**εκτός WSL / Linux. Το**Snort 2.9.x Win64**υποκατάστημα (επιβεβαιωμένο για `2.9.20-WIN64 GRE Build 82`) προσφέρει εγγενή σύλληψη χρησιμοποιώντας**Npcap** χωρίς εικονικοποίηση ή υπερφόρτωση δικτύου και λειτουργία ως υπηρεσία Windows (`SnortIDS`) με μειωμένη κατανάλωση RAM.

| Τεχνική απόφαση | Εφαρμογή στο Φρούριο | Αιτιολογία |
| :--- | :--- | :--- |
| **IDS κινητήρα** | `Snort 2.9.20-WIN64` στο `C:\Snort\bin\snort.exe` | Φυσική σταθερότητα x64 με προεπεξεργαστές `sf_engine.dll` / `sf_*.dll` |
| Σύλληψη οδηγού  | `Npcap` (`LoopbackSupport=1`, `WinPcapCompatible=0`) | Το NDIS LWF συνυπάρχει με το `WinDivert64.sys` (`GoodbyeDPI`) |
| Λειτουργία  | παθητικά στοιχεία (`-A fast` έως `C:\Snort\log\alert.ids`) | Μηδενικός κίνδυνος παρεμπόδισης της θύρας `53` ή υποβάθμισης της λανθάνουσας λειτουργίας DNS |
| **Ασφαλής ειδοποίηση**| `scripts/snort-notify.ps1` + DPAPI + Tor SOCKS5 (**απέτυχε - έκλεισε**) | Χωρίς σιωπηλή επιστροφή στο `https-direct` μόνο opt-in `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` ομάδες αντισπαμίες |

---

## 2. Αρχιτεκτονική και Ενσωμάτωση με το Φρούριο

```mermaid
flowchart LR
    LAN["🌐 Φυσικός προσαρμογέας LAN / Wi-Fi"] -->|"Παθητικό αντίγραφο L2 (Npcap)"| Snort["🔎 Snort 2.9.x IDS (SnortIDS / NSSM)"]
    GDPI["⚡ GoodbyeDPI (WinDivert64.sys)"] -.->|"Συνύπαρξη χωρίς παρεμβολές"| LAN
    Snort -->|"Γράφει ειδοποιήσεις (-A fast)"| AlertLog["📄 C:/Snort/log/alert.ids"]
    AlertLog -->|"FileShare.ReadWrite / Rate-Limit"| Notify["🔔 snort-notify.ps1 (ΤΟΠΙΚΗ ΥΠΗΡΕΣΙΑ)"]
    Notify -->|"Διαβάζει κρυπτογραφημένο URL DPAPI"| EnvFile["🔐 C:/Snort/etc/notify.env"]
    Notify -->|"TLS fail-closed μέσω SOCKS5 (127.0.0.1:9050)"| Tor["🧅 Δίκτυο Tor"]
    Tor --> Ntfy["📱 Ιδιωτικό θέμα ntfy"]
    Watchdog["🐕 watchdog.ps1"] -.->|"Παρακολουθεί SnortIDS, alert.ids και Watcher"| Snort
    LogRotate["🗜️ snort-logrotate.ps1"] -->|"Συμπιέζει > 10 MB / διατηρεί 14 αρχεία .zip"| AlertLog
```

---

## 3. Αυτοματοποιημένη ανάπτυξη

Το σενάριο [`scripts/setup-snort.ps1`](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/setup-snort.ps1) (ή κύριος εγκαταστάτης με `-IncludeSnort`) αυτοματοποιεί την πλήρη ενσωμάτωση στα Windows 11 / 10:

1. **Προ πτήσης χωρίς σύγκρουση:** Επαληθεύει `Npcap`, `WinDivert` / `GoodbyeDPI`, `AdGuardHome` στη θύρα `53` και ανιχνεύει αυτόματα το πραγματικό υποδίκτυο LAN, πόρτα σύνδεσης και ενεργοποιημένη διεπαφή `\Device\NPF_{GUID}`.
2. **DLS Mitigation x86:** Ο επίσημος εγκαταστάτης Snort 2.9.20 Win64 αντίγραφα 32-bit DLS Winpchap (`wpcap.dll`, `Packet.dll`, `WanPacket.dll`, `npptools.dll`) στο `C:\Snort\bin\`. Ο ολοκληρωτής τους αφαιρεί αυτόματα σε `C:\Snort\bin\legacy-x86-winpcap-bak\` και προκαλεί `C:\Windows\System32\Npcap` σε `PATH` και `AppEnvironmentExtra`.
3. **Επικυρωμένη ρύθμιση:** Δημιουργεί `C:\Snort\etc\snort.conf` από `config/snort.conf.template` (με `config checksum_mode: none` για να ανεχθεί *TCP checksum offload*) και εγκαθιστά `config/local.rules` (55 κανόνες). Ισχύει με `snort.exe -T -c C:\Snort\etc\snort.conf`.
4.  **Υπηρεσία και καθήκοντα:**Καταχώριση `SnortIDS` τροχιά**ΕΣΜ** (`AppDirectory=C:\Snort\bin` Μονάδα `npcap`), καθήκοντα `Snort_Notify_Watcher` (ελάχιστα προνόμια) `S-1-5-19`), `Snort_LogRotate` και `Snort_Health` (κάθε 5 λεπτά, μερίδιο mutex) `Global\\FortressSnortService` με φύλακα), σταθερό Npcap `AdminOnly=1` και ενημερώσεις `C:\AdGuardHome\watchdog.ps1` + `fortress.manifest.json`. `verify_snort.ps1` και `snort-manager.ps1` συμπίπτουν με τον αδελφό αποθετήριο `jpscalero/snort-fortress` v1.1.0.

```powershell
# Simular sin cambios (Administrador)
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun

# Despliegue real de Snort + integración Watchdog + alertas DPAPI
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## 4. Οι 55 τοπικοί κανόνες (`config/local.rules`)

Όλοι οι κανόνες χρησιμοποιούν δυναμικές μεταβλητές (`$HOME_NET`, `$LOCAL_IP`, `$GATEWAY_IP`), μορφή γραμμής και εύρος `SID 1000001` - `1000112`:

| Εύρος SID | Κατηγορία | Τι παίρνει; |
| :--- | :--- | :--- |
| `1000001`–`1000005` | **τομείς παρακολούθησης** | HTTP / SNI / DNS πρόσβαση σε `facebook`, `instagram`, `tiktok` και `pastebin.com` |
| `1000010`–`1000011` | **ICMP LAN / Εξωτερικό** | `echo-request` μεταξύ `$HOME_NET` (`"Haciendo ping entre equipos de la red"`) και εξωτερικών pings |
| `1000020`–`1000028` | **Σκάνεος Nmap** | SYN, FIN, XMAS, NULL και payload δημοσκοπήσεις `Nmap` Σε `:53` / `:80` του `$LOCAL_IP` και σαρώνοντας `$HOME_NET` |
| `1000030` | **Πρόσβαση SSH** | TCP επιχειρεί να μεταφέρει `22` της προστατευόμενης μηχανής |
| `1000040` | **RDP Πρόσβαση** | Το TCP επιχειρεί στη θύρα `3389` στο `$HOME_NET` |
| `1000050`–`1000051` | **Fga DNS (:: ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga ga 53)** | UDP / TCP θύρα κυκλοφορίας `53` από `$HOME_NET` σε εξυπηρετητές εκτός `127.0.0.1`, `$GATEWAY_IP` και `$LOCAL_IP` |
| `1000060`–`1000062` | **Τοπική ανακάλυψη** | Multicast κυκλοφορία / εκπομπή `mDNS` (`5353`), `LLMNR` (`5355`) και `NBT-NS` (`137` / `138`) στο LAN |
| `1000070`–`1000071` | Επίθεση **WPAD** | HTTP / DNS διαβουλεύσεις ή αιτήματα με `content:"wpad"; nocase;` |
| `1000080`–`1000081` | **Fuga DoT & Φρούριο λιμένων** | DoT (`853`) έξοδος και εξωτερικές προσπάθειες για εσωτερική λιμάνια (`3000,5335,5336,5350,9050,9051`) |
| `1000090`–`1000105` | **Εκτεταμένοι κανόνες (2.2.7 +)** | SSH / RDP ακαθάριστη δύναμη, ICMP σαρώσεις και τρόφιμα, απομακρυσμένες εξωτερικές προσβάσεις, Telnet / FTP / SMB / RDP / VNC / SSDP στο Διαδίκτυο, πίσω θύρες πόρτας, ICMP διείσδυση (`1000103` τώρα `dsize:>512` rev: 2) και ύποπτοι χρήστες |
| `1000110`–`1000112` | **Κατεβάστε το HTTP** | `.exe`, `.ps1` και `.bat` στο πραγματικό τέλος του URI χρησιμοποιώντας `pcre:"/\.ext([?#]|$)/iU"` (αναθ.: 2) χωρίς ψευδή `.battery` ή `/exec` |

---

## 5. Ασφαλείς ειδοποιήσεις ώθησης (`snort-notify.ps1`), περιστροφή και Watchdog

* **Υψηλή κρυπτογράφηση εντροπίας με DPAPI:** Όταν αναπτυχθεί, δημιουργείται ένα τυχαιοποιημένο θέμα 128-bit (`fortress-snort-<32 hex>`) με `DPAPI LocalMachine` στο `C:\Snort\etc\notify.env` (`ACL` που περιορίζεται σε `SYSTEM`, `Administradores` και `SERVICIO LOCAL` / `S-1-5-19`).
* **Αποτυχία κλειστού απορρήτου (v2.10):**με `SNORT_NTFY_VIA_TOR=1` (συνδυασμός)**δεν έχουν αυτόματο Fallback σε `https-direct`**. Η άμεση αποστολή επιτρέπεται μόνο με `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1` (explicit opt-in που εκθέτει την πραγματική IP) ή ανεξάρτητα χωρίς Tor. Κάθε προσπάθεια χρησιμοποιεί το `--max-time 8` με 2 προσπάθειες και ένα εφήμερο SOCKS5 credential (`--proxy-user`) για να αναγκάσει ένα άλλο κύκλωμα. Αν η Tor αποτύχει θα εγγραφείτε `[WARN]` με το σφάλμα και τα εκκρεμή γεγονότα με αντιγράφων ασφαλείας των 60 s για να αποφευχθεί το μπλοκάρισμα της ανάγνωσης του `alert.ids`. Το URL / θέμα και το σημείο δεν περνούν ποτέ στη γραμμή εντολών (αρχείο χρόνου με περιορισμένη ACL διαγραφεί από `finally`).
* **Συμπλήρωση v2.2.10:** το αρχείο ώρας `.curlcfg` δημιουργείται κενό, αναμειγνύεται με `icacls` χρησιμοποιώντας πραγματικές ASids (`*S-1-5-18:F`, `*S-1-5-32-544:F`, `*S-1-5-19:R`) και μόνο αντίγραφα γράφονται εάν `$LASTEXITCODE` είναι 0 (αν χάσετε: `acl-failed-<código>`) Το `VER_SNORT.exe` (Unsigned WinForms Visor, `FileVersion 0.0.0.0`) αποσύρθηκε από το `C:\Snort` και διατηρήθηκε ως εξωτερικό πίσω μέρος. χρήση `COMPROBAR_SNORT.cmd` ή `GESTOR_SNORT.cmd`.
* **Antispam και ιδιωτικότητα:** Συναγερμός σταφυλών εκρήγνυται (καταστολή DIY του γενικού `20 s` / `60 s` στην ανακάλυψη LAN και κορυφή 6 αποστολών κάθε `15 s`) και κρύβει εσωτερικά οκτέτα (`LAN(.xxx)`, `LAN-IPv6`).
* **Πλήρης περιστροφή:** `Snort_LogRotate` (`scripts/snort-logrotate.ps1`) καθημερινά `03:30` και κάθε `6 horas`: Συμπιέστε `alert.ids` ενώ περνά `10 MB` σε `C:\Snort\log\archive\alert-*.ids.zip` (περιέχει 14), εκκαθαριστικά αλιεύματα `snort.log.*` περισσότερο από 24 ώρες, **διατηρεί τα τελευταία 10 NSSM σύνδεση** (`snort-service.stderr-*` / `stdout-*`) και έσπασε `notify\snort-notify.log` ένα `.old` αν περισσότερα από 1 MB.
* **Watchdog (`watchdog.ps1`) και `Snort_Health`:** τόσο ρολόι `SnortIDS`, `snort.exe`, `alert.ids` και `Snort_Notify_Watcher`. μοιράζονται το `Global\\FortressSnortService` mutex έτσι ώστε να αποφευχθεί η επανέναρξη της υπηρεσίας αμέσως. Ο σκύλος ρολόι επανεκκινεί επίσης Tor αν η παραγωγή του αποτύχει.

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

## 6. Διεπαφές NPF και περιορισμοί στα Windows 11

| Διεπαφή NPF | Χρήση στο Φρούριο | Σημειώσεις και περιορισμοί |
| :--- | :--- | :--- |
| `\Device\NPF_{<INTERFACE_GUID>}` | **συνεχής υπηρεσία `SnortIDS`** | Σύλληψη της κυκλοφορίας LAN, διαρροή και multicast / μετάδοση κυκλοφορίας από τρίτους (p. 3) ε. ζ mDNS). Στους προσαρμογείς Wi-Fi *και* (`Dot11Support=0`), firmware 802.11 απορρίπτονται unicast που προορίζονται αποκλειστικά για άλλα LAN MTS |
| `\Device\NPF_Loopback` | **Χρονικός έλεγχος υπό ζήτηση** | Συλλάβετε `127.0.0.1` και τοπικές συνδέσεις με τη δική σας IP. Εξαιρείται από τη συνεχή εξυπηρέτηση για την αποφυγή συνεχούς θορύβου από `decoy_dns.js` και `doh-tor-bridge.js`: |

```powershell
# Inspección puntual de loopback en consola (CTRL+C para detener)
Push-Location C:\Snort\bin
.\snort.exe -c C:\Snort\etc\snort.conf -A console -i \Device\NPF_Loopback
Pop-Location
```

> [!NOTE]
> **`ERR_ADDRESS_INVALID` στο πρόγραμμα περιήγησης δεν προέρχεται από το Snort: Το** Snort λειτουργεί σε παθητική λειτουργία και δεν εμποδίζει τις συνδέσεις. Εάν ένας νόμιμος τομέας (όπως `netflix.com`) εμφανίζει `ERR_ADDRESS_INVALID`, AdGuard Home επιστρέφει `0.0.0.0` χρησιμοποιώντας `filtering.blocked_services.ids` ή έναν προσαρμοσμένο κανόνα στο `C:\AdGuardHome\AdGuardHome.yaml`.

---

## 7. Επικύρωση σε 1 Clic και καθαρότερη επαναφορά

*  **Συνολική επαλήθευση:**Διπλό κλικ**`COMPROBAR_SNORT.cmd`**(ή να τρέξει) `verify_snort.ps1`) που ελέγχει την πλήρη σουίτα**28/28**από το Φρούριο (`test_fortress.ps1`), κατάσταση `SnortIDS` + `npcap` + `WinDivert`, `snort -T` 55 κανόνες, ανάγνωση / περιστροφή `alert.ids` εργασίες `Snort_Notify_Watcher`, σπρώξε ntfy από Tor και μανιφέστο SHA-256.**`GESTOR_SNORT.cmd`** (`snort-manager.ps1`) προσφέρει 12 επιλογές: κατάσταση, καταχωρίσεις, κανόνες, διαμόρφωση, επαλήθευση, υπηρεσία, περιστροφή, ειδοποιήσεις, ακεραιότητα, έκθεση, καθήκοντα και βοήθεια.
* **Πλήρης και μη καταστροφική αναστροφή:**Για να αφαιρέσετε εντελώς το Snort (εργασίες `SnortIDS`, `C:\Snort` και να προσθέσετε τις εισόδους στο `PATH`) αποκαθιστώντας `watchdog.ps1` και `fortress.manifest.json` πρωτότυπο**Untoutched `AdGuardHome`, `tor`, `GoodbyeDPI`, `WinDivert` και `Npcap`**:

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

Βλέπε επίσης έκθεση αναφοράς [SNORT_WINDOWS_INTEGRATION.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/SNORT_WINDOWS_INTEGRATION.md).

> **Σχέση με `jpscalero/snort-fortress`:** Snort ids δημοσιεύεται επίσης ως ανεξάρτητο αποθετήριο και απελευθέρωση (`jpscalero/snort-fortress` v1.1.0). Σε αυτό το αποθετήριο, `verify_snort.ps1`, `snort-manager.ps1`, `snort-notify.ps1`, `snort-health.ps1` και `snort-logrotate.ps1` είναι πανομοιότυπα με αυτή την έκδοση. `scripts/setup-snort.ps1` είναι η κανονική εφαρμογή και `extras/snort/*.ps1` είναι περιτυλίγματα συμβατότητας.
