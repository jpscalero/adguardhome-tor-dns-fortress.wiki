# 🚨 Runbook επιχειρήσεων και ανάκτησης καταστροφών (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Ενημέρωση v2.2.10 (2026-12-18): Το** `snort-notify` απέτυχε (ελέγξτε το `[WARN]` στο `C:\Snort\log\notify\snort-notify.log`), το ανεκτικό Failsecure (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), το `verify_snort.ps1`, το `GESTOR_SNORT.cmd` (12 επιλογές), το `integrity-check.ps1 -Create/-Verify` και τα εξωτερικά αντίγραφα ασφαλείας πριν παίξει `C:\AdGuardHome` ή `C:\Snort`. · [Γλώσσες](Idiomas-el) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Το έγγραφο περιγράφει τις τυποποιημένες διαδικασίες λειτουργίας (SOP) για καθημερινή συντήρηση, κρυπτογραφική περιστροφή, δυαδική ενημέρωση και ανάκτηση οχυρών καταστροφών.

---

## 🔄 1. Ασφαλής αναβάθμιση πυρήνα AdGuard Home

Για να ενημερώσετε την έκδοση του κινητήρα AdGuard Home χωρίς να χάσετε τις λίστες, τις ρυθμίσεις και τις στατιστικές βάσεις δεδομένων σας:

### Αυτοματοποιημένη διαδικασία (PowerShell ως διαχειριστής):
```powershell
# 1. Detener el servicio temporalmente
Stop-Service AdGuardHome -Force

# 2. Realizar copia de seguridad inmediata de la configuración
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml" "C:\AdGuardHome\AdGuardHome.pre-update.yaml" -Force

# 3. Ejecutar comando de auto-actualización del binario
& "C:\AdGuardHome\AdGuardHome.exe" -s restart -c "C:\AdGuardHome\AdGuardHome.yaml"

# 4. Verificar versión y estado
Get-Service AdGuardHome
& "C:\AdGuardHome\AdGuardHome.exe" --version
```

---

## 🧅 2. Tor (Νέο αναγνωριστικό αναχώρησης)

Εάν ένας κόμβος εξόδου Tor βιώσει αργή ή μια ειδική ιστοσελίδα έχει ένα επαναλαμβανόμενο CAPTCHA, μπορείτε να πιέσετε ένα νέο 3-lept ταυτότητα και κύκλωμα:

### Ταχεία μέθοδος (Επαναφορά καθαρής υπηρεσίας):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Συντήρηση βάσεων δεδομένων και συμπαγές

Κατά τη διάρκεια των μηνών, τα αρχεία SQLite `stats.db` και `sessions.db` μπορούν να συσσωρεύσουν κατακερματισμό. Για να διατηρήσετε το κενό στα 0 ms:

```powershell
# Detener el servicio
Stop-Service AdGuardHome -Force

# Truncar logs antiguos si superan 50 MB
$queryLog = "C:\AdGuardHome\data\querylog.json"
if ((Test-Path $queryLog) -and ((Get-Item $queryLog).Length -gt 50MB)) {
    Remove-Item $queryLog -Force
    Write-Host "🧹 QueryLog antiguo purgado." -ForegroundColor Cyan
}

# Reiniciar servicio
Start-Service AdGuardHome
```

---

## 🛠️ 4. Οδηγίες για την ανάκτηση καταστροφών (Playbooks)

### Σενάριο Α: Φορολογικό ή διεφθαρμένο σφάλμα YAML
**Συμπτώματα:** AdGuard Home δεν ξεκινά και η υπηρεσία δίνει κακό χρόνο αναμονής.
**Διάγνωση:** (στα Αγγλικά)
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
**ανάκτηση:** (στα Αγγλικά)
Μεταρρυθμίζει το αρχικό πρότυπο ή τελευταία αντιγράφων ασφαλείας:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Σενάριο Β: Ένα Windows Updating Reanudó `SharedAccess` στη θύρα 53
**Συμπτώματα:** Μετά από ένα έμπλαστρο συσσώρευσης ή την επαναφορά ενημέρωσης των Windows, το πρόγραμμα περιήγησης ρίχνει `DNS_PROBE_POSSIBLE`.
**Διάγνωση:** (στα Αγγλικά)
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Εάν το `svchost.exe` εμφανιστεί αντί του `AdGuardHome.exe`:
**Άμεση ανάκτηση (μη καταστροφική) δεν τροποποιεί ποτέ `ServiceDll`):**
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
sc.exe config SharedAccess start= disabled

# Restaura ServiceDll original si una version antigua lo altero
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'ServiceDll' -Value '%SystemRoot%\System32\ipnathlp.dll' -Type ExpandString -Force

Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($p -and $p.ProcessName -eq "svchost") { Stop-Process -Id $p.Id -Force }
}

Restart-Service AdGuardHome -Force
Clear-DnsClientCache
```

---

### Σενάριο Γ: Tor SOCKS5 Κλειστό, Λογοκρισία ή Εξάντληση υποδοχής
**Συμπτώματα:** AdGuard Home είναι ενεργή, αλλά οι διαβουλεύσεις δεν λύνουν (`SERVFAIL` συνεχής) ή Tor δεν παίρνει ένα τέλος.
**ανάκτηση:** (στα Αγγλικά)
Το Watchdog (`watchdog.ps1`) και `fortress-analyzer.ps1` re-start υπηρεσίες και μετατόπιση στη ρυθμισμένη επιστροφή αν είναι απαραίτητο. Για χειροκίνητη παρέμβαση:
```powershell
# Διάγνωση εξόδου Tor και υποβοηθούμενη ενεργοποίηση γεφυρών obfs4/snowflake όταν ο ISP μπλοκάρει το Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Σενάριο Δ: Ο Browser Δείγματα `ERR_ADDRESS_INVALID` σε ένα Legitimer Site (p. 3) ε. g Netflix)
**Συμπτώματα:** `ERR_ADDRESS_INVALID` εμφανίζεται ενώ άλλες τοποθεσίες κανονικά φορτώνουν και η υπηρεσία `SnortIDS` ενεργοποιείται.
**Διάγνωση και λύση:** (στα Αγγλικά)
Το **Snort λειτουργεί σε παθητική λειτουργία IDS και ποτέ δεν εμποδίζει την κυκλοφορία ιστού.** Αυτό το σφάλμα συμβαίνει όταν AdGuard Home ανταποκρίνεται `0.0.0.0` επειδή η υπηρεσία είναι μπλοκαρισμένη σε `filtering.blocked_services.ids` ή έναν προσαρμοσμένο κανόνα `C:\AdGuardHome\AdGuardHome.yaml`:
1. Ελέγξτε `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) ή `http://127.0.0.1` web panel > **Filters**>**Κλειστές Υπηρεσίες**.
2. Διπλώστε την υπηρεσία ή προσθέστε εξαίρεση σε **προσαρμοσμένους κανόνες** και εκτελέστε `Clear-DnsClientCache`.

---

### Σενάριο Ε: Διακοπή στο Internet στο Πανεπιστήμιο, αιτιώδης πύλη ή χρήση VPN + DNS
Εάν το laptop χάσει το δίκτυό του σε ένα πανεπιστήμιο (*εδουρουάμη*, αιχμάλωτη πύλη, φραγμός τείχους προστασίας Tor) ή ενώ ενεργοποιεί ένα VPN (*Cisco οποιοδήποτε πλαίσιο*, *Παγκόσμια προστασία*, *Καλώδιο Guard*, *ΠρόνονVPN*, *Μαλβάδα*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` δύναμη `127.0.0.1` στη διεπαφή VPN και το μπλοκ κανόνων WFP `:53` / NRPT ή `HaGeZi filter_52` Αποκλεισμός του εξυπηρετητή VPN, έλεγχος του πλήρους βιβλίου αναπαραγωγής της συνύπαρξης και σαφής παύση του χρόνου στο **[Αντί-Πανεπιστήμιο-VPN-και-Course-από-Κόκκινο](Redes-Universitarias-VPN-y-Cortes-de-Red-el)**.

---

## 🔎 4. Snort's Runbook 2.9.x ids (`C:\Snort`) (στα Αγγλικά).

### Έλεγχος 1 Clic και κατάσταση υπηρεσίας
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Ασφαλής διαχείριση των σημείων ώθησης (`ntfy` + DPAPI μέσω Tor)
```powershell
# Ver URL/topic privado actual (requiere Administrador)
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -ShowTopic

# Rotar el topic criptográficamente (128 bits) y reiniciar el watcher
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -RotateTopic
Stop-ScheduledTask -TaskName Snort_Notify_Watcher
Start-ScheduledTask -TaskName Snort_Notify_Watcher

# Enviar alerta manual de prueba
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

### `alert.ids` χειροκίνητη περιστροφή και ασφαλέστερη αναστροφή Snort
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. μηδενικός έλεγχος εμπιστοσύνης (έλεγχος ότι τίποτα δεν είναι ψευδές)

Για να επικυρώσετε εκτός των εσωτερικών δοκιμών ότι όλα μπλοκάρονται, ανωνυμοποιούνται, εντοπίζονται στο `alert.ids` και αυτοαποκαθίστανται μετά από πραγματικές αστοχίες, δείτε τις 8 εμπειρικές και καταστροφικές δοκιμές στην **[Επαλήθευση Zero Trust και έλεγχοι](Verificacion-Cero-Confianza-y-Auditorias-el)**.

---
*Ενημέρωση τεκμηρίωσης στο v2.2.10 Ελέγξτε [Γλώσσες](Idiomas-el) για τις 12 πύλες και μεταφράζονται έγγραφα αποθετηρίου.*
