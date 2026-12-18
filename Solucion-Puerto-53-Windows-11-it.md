# Risoluzione dei conflitti del porto finale di 🛠️ 53 su Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Aggiornato v2.2.10 (2026-12-18): Documentazione** allineata con v2.2.10 I veri controlli UDP Failsafe e integrità rafforzano il recupero della porta 53 senza toccare `ServiceDll`. · [Lingue](Idiomas-it) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Tale articolo documenta la procedura tecnica di basso livello per risolvere la collisione tra il servizio `SharedAccess` (ICS / Hyper-V) e i server DNS locali come **AdGuard Home**.

---

## 🔍 Descrizione del problema

Su Windows 11, il servizio di sistema `SharedAccess` (Internet Sharing) viene costantemente avviato dal servizio di rete host **(`hns`)** o dal commutatore predefinito **da Hyper-V** (`vEthernet (Default Switch)`).

La libreria `C:\Windows\System32\ipnathlp.dll` avvia un server DNS proxy a `0.0.0.0:53 UDP` con la direttiva `SO_EXCLUSIVEADDRUSE`.

### Impatto
1. AdGuard Home non può aprire la porta `53 UDP` a IPv4 (`127.0.0.1` o `0.0.0.0`) con l'errore `WSAEACCES (10013)`.
2. AdGuard Home ottiene solo ascoltare IPv6 (`[::]:53`).
3. Le richieste DNS dai browser (Brave, Chrome) rientrano nel proxy `SharedAccess`, che non supporta le query asincroni o i log `HTTPS` (Tipo 65), portando ad uno stato di blocco:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## Procedura permanente di riparazione 💻

Eseguire i seguenti comandi con una console **PowerShell come** Manager:

### 1. Ritirare il proxy interno DNS nel registro
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralizzazione del Servizio Undamaged
*(Nota: `ServiceDll` rimane invariato. Se una versione precedente si è spostata a `ipnathlp.dll.disabled`, ripristinare con `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Completamento dei processi di conflitto
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Link Explicit in `AdGuardHome.yaml`
Modificare `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Servizio di riavvio:
```powershell
Restart-Service AdGuardHome -Force
```

---

## Monitoraggio dei risultati ✅

Corri a PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Uscita prevista:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
La porta `53` rimane al 100% gratuita ed esclusivamente controllata da AdGuard Home.

---
*Documentazione aggiornata a v2.2.10 Controlla [Lingue](Idiomas-it) per le 12 porte e documenti di repository tradotti.*
