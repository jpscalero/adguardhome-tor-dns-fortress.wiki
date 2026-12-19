# 🛠️ Résolution finale de conflit de port 53 sur Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Mise à jour v2.2.10 (2026-12-18): La documentation** alignée sur v2.2.10 La véritable vérification de sécurité et d'intégrité UDP renforce la récupération du port 53 sans toucher `ServiceDll`. · Langues [Langues](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Cet article documente la procédure technique de bas niveau pour résoudre la collision entre le service `SharedAccess` (ICS / Hyper-V) et les serveurs DNS locaux comme **AdGuard Home**.

---

## 🔍 Description du problème

Sous Windows 11, le service système `SharedAccess` (Internet Sharing) est systématiquement initié par le **Host Network Service (`hns`)**ou par le commutateur par défaut**depuis Hyper-V** (`vEthernet (Default Switch)`).

La bibliothèque `C:\Windows\System32\ipnathlp.dll` lance un serveur DNS proxy à `0.0.0.0:53 UDP` avec la directive `SO_EXCLUSIVEADDRUSE`.

### Impact
1. AdGuard Home ne peut pas ouvrir le port `53 UDP` à IPv4 (`127.0.0.1` ou `0.0.0.0`) avec l'erreur `WSAEACCES (10013)`.
2. AdGuard Home n'écoute que sur IPv6 (`[::]:53`).
3. Les requêtes DNS des navigateurs (Brave, Chrome) tombent dans le proxy `SharedAccess`, qui ne prend pas en charge les requêtes asynchrones ou les journaux `HTTPS` (Type 65), menant à un statut de blocage:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## 💻 Procédure de réparation permanente

Exécutez les commandes suivantes avec une console **PowerShell en tant que gestionnaire**:

### 1. Retraite du DNS interne au registre
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralisation du service non endommagé
*(Note: `ServiceDll` reste inchangé. Si une version antérieure a été déplacée vers `ipnathlp.dll.disabled`, restaurer avec `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Achèvement des processus de conflit
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Lien explicite dans `AdGuardHome.yaml`
Modifier `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Service de redémarrage:
```powershell
Restart-Service AdGuardHome -Force
```

---

## ✅ Surveillance des résultats

Courir à PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Produit escompté:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
Le port `53` reste 100% libre et exclusivement contrôlé par AdGuard Home.

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [Langues](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
