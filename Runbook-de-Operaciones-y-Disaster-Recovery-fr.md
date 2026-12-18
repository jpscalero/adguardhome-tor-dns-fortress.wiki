# 🚨 Runbook des opérations et de la reprise après sinistre (DR)

[Español](Runbook-de-Operaciones-y-Disaster-Recovery) · [English](Runbook-de-Operaciones-y-Disaster-Recovery-en) · [Français](Runbook-de-Operaciones-y-Disaster-Recovery-fr) · [Deutsch](Runbook-de-Operaciones-y-Disaster-Recovery-de) · [Português](Runbook-de-Operaciones-y-Disaster-Recovery-pt) · [Italiano](Runbook-de-Operaciones-y-Disaster-Recovery-it) · [Polski](Runbook-de-Operaciones-y-Disaster-Recovery-pl) · [Русский](Runbook-de-Operaciones-y-Disaster-Recovery-ru) · [中文](Runbook-de-Operaciones-y-Disaster-Recovery-zh) · [العربية](Runbook-de-Operaciones-y-Disaster-Recovery-ar) · [Ελληνικά](Runbook-de-Operaciones-y-Disaster-Recovery-el) · [Svenska](Runbook-de-Operaciones-y-Disaster-Recovery-sv)

> **Mise à jour v2.2.10 (2026-12-18):** `snort-notify` a échoué (cocher `[WARN]` à `C:\Snort\log\notify\snort-notify.log`), tolérant Failsecure (`scripts\failsafe-dns.ps1 -DryRun -Trace`, `-Restore`), `verify_snort.ps1`, `GESTOR_SNORT.cmd` (12 options), `integrity-check.ps1 -Create/-Verify` et sauvegardes externes avant de jouer `C:\AdGuardHome` ou `C:\Snort`. · Langues [](Idiomas-fr) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Le document décrit les procédures opérationnelles normalisées (SOP) pour la maintenance quotidienne, la rotation cryptographique, la mise à jour binaire et la reprise après sinistre du fort.

---

## 🔄 1. Mise à jour de base sécurisée de AdGuard Home

Pour mettre à jour la version moteur AdGuard Home sans perdre vos listes, paramètres et bases de données statistiques:

### Procédure automatisée (PowerShell en tant qu'administrateur):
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

## 🧅 2. Tor (nouvel identifiant de départ)

Si un noeud de sortie Tor éprouve lent ou un site web dédié a un CAPTCHA répétitif, vous pouvez forcer une nouvelle identité et un nouveau circuit 3-leap:

### Méthode rapide (réouverture du service propre):
```powershell
Restart-Service tor -Force
Start-Sleep -Seconds 3
Write-Host "✅ Circuito Tor renovado con nuevos nodos de entrada, intermedios y de salida." -ForegroundColor Green
```

---

## 🧹 3. Maintenance des bases de données et Compact

Au fil des mois, les fichiers SQLite `stats.db` et `sessions.db` peuvent accumuler la fragmentation. Pour maintenir la latence à 0 ms:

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

## 🛠️ 4. Lignes directrices pour la reprise après sinistre (Playbooks)

### Scénario A: Erreur YAML fiscale ou corrompue
Symptômes de **:** AdGuard Home ne démarre pas et le service donne de mauvais temps d'attente.
Diagnostic **:**
```powershell
& "C:\AdGuardHome\AdGuardHome.exe" --check-config -c "C:\AdGuardHome\AdGuardHome.yaml"
```
Récupération de **:**
Réforme le modèle original ou la dernière sauvegarde:
```powershell
Copy-Item "C:\AdGuardHome\AdGuardHome.yaml.bak" "C:\AdGuardHome\AdGuardHome.yaml" -Force
Restart-Service AdGuardHome -Force
```

---

### Scénario B: Une mise à jour Windows Reanudó `SharedAccess` au port 53
Symptômes de **:** Après un patch d'accumulation ou une réinitialisation Windows Update, le navigateur lance `DNS_PROBE_POSSIBLE`.
Diagnostic **:**
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Format-Table
```
Si `svchost.exe` apparaît au lieu de `AdGuardHome.exe`:
**Le rétablissement immédiat (non destructif) ne modifie jamais `ServiceDll`:**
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

### Scénario C: Tor SOCKS5 Fermé, Censure ou Épuisement de la prise
Symptômes de **:** AdGuard Home est actif mais les consultations ne résolvent pas (`SERVFAIL` continu) ou Tor n'a pas de fin.
Récupération de **:**
Le Watchdog (`watchdog.ps1`) et `fortress-analyzer.ps1` redémarrent les services et se déplacent vers le repli configuré si nécessaire. Pour une intervention manuelle:
```powershell
# Diagnóstico de salida Tor y activación asistida de puentes obfs4/snowflake si el ISP bloquea Tor
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -Check
powershell.exe -ExecutionPolicy Bypass -File scripts\tor-bridges.ps1 -VerifyConfig

Restart-Service tor -Force
Restart-Service AdGuardHome -Force
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
```

---

### Scénario D: Le navigateur échantillonne `ERR_ADDRESS_INVALID` sur un site légitime (p. 3) e. g Netflix)
Symptômes de **:** `ERR_ADDRESS_INVALID` apparaît alors que d'autres sites chargent normalement et que le service `SnortIDS` est activé.
**Diagnostic et solution:**
**Snort fonctionne en mode passif IDS et ne bloque jamais le trafic web.** Cette erreur se produit lorsque AdGuard Home répond `0.0.0.0` parce que le service est bloqué dans `filtering.blocked_services.ids` ou une règle `C:\AdGuardHome\AdGuardHome.yaml` personnalisée:
1. Vérifiez `C:\AdGuardHome\AdGuardHome.yaml` (`filtering.blocked_services.ids`) ou `http://127.0.0.1` panneau web > **Filtres** > **Services fermés**.
2. Plier le service ou ajouter une exception aux règles personnalisées **** et exécuter `Clear-DnsClientCache`.

---

### Scénario E: Cut Internet à l'Université, Portal de Causage ou en utilisant VPN + DNS
Si l'ordinateur portable perd son réseau dans une université (*eduroam*, portail captif, pare-feu bloquant Tor) ou en activant un VPN (*Cisco AnyConnect*, *GlobalProtect*, *WireGuard*, *PrononVPN*, *Mullvad*) `failsafe-dns.ps1` / `fortress-analyzer.ps1` force `127.0.0.1` à l'interface VPN et le bloc de règles du PAM `:53` / NRPT ou `HaGeZi filter_52` bloquent le serveur VPN, consultez le playbook complet de coexistence et de pause-temps clair à **[Rees-Universitary-VPN- et -Course-from -Red](Redes-Universitarias-VPN-y-Cortes-de-Red-fr)**.

---

## 🔎 4. Runbook de Snort 2.9.x ids (`C:\Snort`)

### Vérifier 1 clic et état du service
```powershell
# Verificación completa 28/28 de The Fortress + SnortIDS + Npcap + alert.ids + Watcher
.\COMPROBAR_SNORT.cmd

# Validar sintaxis de C:\Snort\etc\snort.conf y sus 55 reglas locales
C:\Snort\bin\snort.exe -T -c C:\Snort\etc\snort.conf
```

### Gestion sécurisée des avis de poussée (`ntfy` + DPAPI via Tor)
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

### Rotation manuelle `alert.ids` et réversion du snort plus sûr
```powershell
# Forzar rotación y compresión en C:\Snort\log\archive\alert-*.ids.zip
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-logrotate.ps1 -Force

# Retirar solo Snort (SnortIDS, tareas, PATH, C:\Snort) manteniendo AdGuard Home, Tor y GoodbyeDPI intactos
powershell.exe -ExecutionPolicy Bypass -File .\revert_snort.ps1
```

---

## 🔍 5. zéro vérification de confiance (vérifier que rien n'est faux)

Pour valider de l'extérieur des suites internes que chaque bloc, anonymiza, détecte à `alert.ids` et autorectimate avec des dysfonctionnements réels, vérifiez avec les 8 tests empiriques et destructeurs à **[Verificaciones -Jero-Consuanza -et -](Verificacion-Cero-Confianza-y-Auditorias-fr)** Audits.

---
*Documentation mise à jour à v2.2.10 Vérifier les langues [](Idiomas-fr) pour les 12 portes et les documents de dépôt traduits.*
