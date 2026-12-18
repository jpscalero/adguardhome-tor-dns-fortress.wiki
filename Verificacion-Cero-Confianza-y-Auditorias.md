# 🔍 Comprobación Cero Confianza: Verificar que Nada es Falso

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Actualizado v2.2.10 (2026-12-18):** `npm test` (35 pruebas unitarias sin red), BOM/AST de los 47 `.ps1`, PSSA con 0 avisos bloqueantes, validador de enlaces (0 rotos), i18n (21/21 familias en 12 idiomas), versión coherente 2.2.10, `test_fortress.ps1` 28/28, `integrity-check.ps1 -Verify` 49/49, `snort -T` OK y `verify_snort.ps1` 28 OK / 0 fallos. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Cómo demostrar con pruebas externas, negativas y destructivas que cada capa de The Fortress protege paquetes reales y no devuelve falsos «OK».**

---

## 0. Suites automatizadas + simulación real de caída

Ejecuta primero las suites del repositorio, pasando `-TestRecovery` para detener `SnortIDS` a propósito y comprobar que `watchdog.ps1` lo resucita:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Después, verifica cada capa **desde fuera** siguiendo estas **8 pruebas reales**:

---

## 1. Prueba negativa de firewall: forzar una fuga DNS (debe fallar)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Confirma que `AdGuard_Block_Outbound_DNS_UDP`, `AdGuard_Block_Outbound_DOT_853` y `AdGuard_Block_Outbound_DOH_IPs_TCP` cortan cualquier fuga fuera de AdGuard.

---

## 2. Propiedad exclusiva del puerto 53 y cero conexiones externas directas de AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Solo `AdGuardHome` debe escuchar en `:53` (`127.0.0.1` / `::1`) y **no** debe mantener conexiones TCP establecidas hacia IPs externas en puertos `53`, `443` ni `853`.

---

## 3. Prueba ciega de salida por Tor, `.onion` real y ausencia de DNS del ISP

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` debe confirmar `"IsTor":true` con otra IP distinta a la de tu ISP; el dominio `.onion` debe mapearse a `10.192.x.x`; y en **`https://dnsleaktest.com`** (*Extended test*) o **`https://ipleak.net`** nunca debe aparecer tu operador doméstico.

---

## 4. Sin caché RAM, validación DNSSEC real y bloqueo activo

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Comprueba en `http://127.0.0.1:3000` (*Registro de consultas*) que el dominio aleatorio se ha resuelto en vivo por `127.0.0.1:5336`.

---

## 5. Verificar que el navegador no salta el sistema con DoH propio

* Abre **`chrome://policy`**, **`edge://policy`** o **`brave://policy`** -> `DnsOverHttpsMode = off`.
* En Firefox (`about:config`): `network.trr.mode` en `0` o `5`.

---

## 6. Procesos Node vivos, drivers paralelos (`Npcap` + `WinDivert`) y logs activos

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Captura real de Snort IDS, crecimiento de `alert.ids` y alerta DPAPI vía Tor

```powershell
$log = 'C:\Snort\log\alert.ids'
$antes = (Get-Item $log).Length
$gw = (Get-NetRoute -DestinationPrefix '0.0.0.0/0' | Sort-Object RouteMetric | Select-Object -First 1).NextHop
ping.exe -n 2 $gw | Out-Null
Start-Sleep -Seconds 2
Write-Host "alert.ids: $antes -> $((Get-Item $log).Length) bytes"
Get-Content $log -Tail 5
Get-Content C:\Snort\etc\notify.env
powershell.exe -ExecutionPolicy Bypass -File C:\Snort\snort-notify.ps1 -Test
```

* Confirma aumento en bytes en `alert.ids`, cifrado `DPAPI:` en `notify.env` y llegada de la notificación al móvil por Tor SOCKS5.

---

## 8. Prueba destructiva de autorrecuperación e integridad SHA-256

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* En menos de **30–40 segundos**, `watchdog.log` debe reflejar el reinicio automático (`SNORT_RESTART`) sin intervención humana (`Ctrl+C` para salir de `-Wait`). Consulta también [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
