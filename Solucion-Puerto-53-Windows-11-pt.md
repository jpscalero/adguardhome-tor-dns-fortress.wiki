# 🛠️ Resolução de Conflito de Porta Final 53 no Windows 11

[Español](Solucion-Puerto-53-Windows-11) · [English](Solucion-Puerto-53-Windows-11-en) · [Français](Solucion-Puerto-53-Windows-11-fr) · [Deutsch](Solucion-Puerto-53-Windows-11-de) · [Português](Solucion-Puerto-53-Windows-11-pt) · [Italiano](Solucion-Puerto-53-Windows-11-it) · [Polski](Solucion-Puerto-53-Windows-11-pl) · [Русский](Solucion-Puerto-53-Windows-11-ru) · [中文](Solucion-Puerto-53-Windows-11-zh) · [العربية](Solucion-Puerto-53-Windows-11-ar) · [Ελληνικά](Solucion-Puerto-53-Windows-11-el) · [Svenska](Solucion-Puerto-53-Windows-11-sv)

> **Actualizado v2.2.10 (2026-12-18): A documentação** alinhada com v2.2.10 A verificação de integridade e falha real do UDP fortalece a recuperação da porta 53 sem tocar no `ServiceDll`. · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Esse artigo documenta o procedimento técnico de baixo nível para resolver a colisão entre o serviço `SharedAccess` (ICS / Hyper-V) e os servidores DNS locais como **AdGuard Home**.

---

## Descrição do problema 🔍

No Windows 11, o serviço de sistema `SharedAccess` (Internet Sharing) é consistentemente iniciado pelo **Host Network Service (`hns`)** ou pelo **Default Switch de Hyper-V** (`vEthernet (Default Switch)`).

A biblioteca `C:\Windows\System32\ipnathlp.dll` inicia um servidor DNS proxy no `0.0.0.0:53 UDP` com a diretiva `SO_EXCLUSIVEADDRUSE`.

### Impacto
1. AdGuard Home não pode abrir a porta `53 UDP` no IPv4 (`127.0.0.1` ou `0.0.0.0`) com o erro `WSAEACCES (10013)`.
2. AdGuard Home só pode ouvir no IPv6 (`[::]:53`).
3. As solicitações DNS de navegadores (Brave, Chrome) caem no proxy `SharedAccess`, que não suporta consultas assíncronas ou registros `HTTPS` (Tipo 65), levando a um status de bloqueio:
   ```text
   DNS_PROBE_POSSIBLE
   ```

---

## Procedimento de reparação permanente 💻

Execute os seguintes comandos com uma consola **PowerShell como** Manager:

### 1. Reforma do DNS de Proxy Interno no Registo
```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'IcsDnsEnabled' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNS' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'EnableDNSMcast' -Value 0 -Type DWord -Force
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters' -Name 'DnsDoneNotification' -Value 1 -Type DWord -Force
```

### 2. Neutralização do serviço não danificado
*(Nota: `ServiceDll` permanece inalterado. Se uma versão anterior foi movida para `ipnathlp.dll.disabled`, restaure com `%SystemRoot%\System32\ipnathlp.dll`)*:
```powershell
sc.exe triggerinfo SharedAccess delete
sc.exe failure SharedAccess reset= 0 actions= ""
sc.exe config SharedAccess start= disabled
```

### 3. Conclusão dos processos de conflito
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Where-Object { $_.OwningProcess } | ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    if ($proc -and $proc.ProcessName -eq "svchost") {
        Stop-Process -Id $proc.Id -Force
    }
}
```

### 4. Link Explícito em `AdGuardHome.yaml`
Editar `C:\AdGuardHome\AdGuardHome.yaml`:
```yaml
dns:
  bind_hosts:
    - 127.0.0.1
    - '::1'
  port: 53
```

Serviço de reinicialização:
```powershell
Restart-Service AdGuardHome -Force
```

---

## Monitorização dos resultados do ✅

Executar em PowerShell:
```powershell
Get-NetUDPEndpoint -LocalPort 53 | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proceso'; E={(Get-Process -Id $_.OwningProcess).ProcessName}}
```

Resultado esperado:
```text
LocalAddress LocalPort OwningProcess Proceso
------------ --------- ------------- -------
127.0.0.1           53          3628 AdGuardHome
::1                 53          3628 AdGuardHome
```
A porta `53` permanece 100% livre e exclusivamente controlada pela AdGuard Home.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
