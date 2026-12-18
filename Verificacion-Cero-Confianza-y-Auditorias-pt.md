# Verificação de confiança 🔍 Zero: Para verificar que nada é falso

[Español](Verificacion-Cero-Confianza-y-Auditorias) · [English](Verificacion-Cero-Confianza-y-Auditorias-en) · [Français](Verificacion-Cero-Confianza-y-Auditorias-fr) · [Deutsch](Verificacion-Cero-Confianza-y-Auditorias-de) · [Português](Verificacion-Cero-Confianza-y-Auditorias-pt) · [Italiano](Verificacion-Cero-Confianza-y-Auditorias-it) · [Polski](Verificacion-Cero-Confianza-y-Auditorias-pl) · [Русский](Verificacion-Cero-Confianza-y-Auditorias-ru) · [中文](Verificacion-Cero-Confianza-y-Auditorias-zh) · [العربية](Verificacion-Cero-Confianza-y-Auditorias-ar) · [Ελληνικά](Verificacion-Cero-Confianza-y-Auditorias-el) · [Svenska](Verificacion-Cero-Confianza-y-Auditorias-sv)

> **Actualizado v2.2.10 (2026-12-18):** `npm test` (35 Teste unitário sem rede), BOM / AST dos 47 `.ps1`, PSSA com 0 avisos de bloqueio, validador de link (0 quebrado), i18N (21 / 21 famílias em 12 idiomas), versão consistente 2.2.10, `test_fortress.ps1` 28 / 28, `integrity-check.ps1 -Verify` 49 / 49, `snort -T` OK e `verify_snort.ps1` 28 OK / 0 erros. [Línguas](Idiomas-pt) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


> **Como provar com testes externos, negativos e destrutivos que cada camada da Fortaleza protege pacotes reais e não retorna falso "OK."**

---

## 0. Suites automatizadas + simulação de queda real

Primeiro execute as suítes do resort, passando `-TestRecovery` para parar `SnortIDS` por propósito e verifique que `watchdog.ps1` o ressuscita:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\test_fortress.ps1
powershell.exe -ExecutionPolicy Bypass -File verify_snort.ps1 -TestRecovery
```

Em seguida, verifique cada capa **de fora** seguindo estes testes **8** reais:

---

## 1. Teste de firewall negativo: forçando um vazamento de DNS (tem que falhar)

```powershell
# 1) Consulta UDP directa saltandose AdGuard -> DEBE agotar tiempo o fallar
Resolve-DnsName example.com -Server 8.8.8.8 -DnsOnly

# 2) DoT puerto 853 TCP -> TcpTestSucceeded DEBE ser False
Test-NetConnection -ComputerName 1.1.1.1 -Port 853

# 3) DoH directo a IP publica (443) -> DEBE fallar / expirar
curl.exe -I --max-time 5 https://1.1.1.1/dns-query
```

* Confirma que o `AdGuard_Block_Outbound_DNS_UDP`, o `AdGuard_Block_Outbound_DOT_853` e o `AdGuard_Block_Outbound_DOH_IPs_TCP` cortam qualquer fuga de informação fora do AdGuard.

---

## 2. Propriedade de porta exclusiva 53 e zero conexões externas diretas do AdGuard

```powershell
Get-NetUDPEndpoint -LocalPort 53 |
  Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Proc';E={(Get-Process -Id $_.OwningProcess).ProcessName}}

$aghPid = (Get-Process -Name AdGuardHome).Id
Get-NetTCPConnection -OwningProcess $aghPid -State Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort
```

* Apenas `AdGuardHome` deve ouvir `:53` (`127.0.0.1` / `::1`) e **no** deve manter conexões TCP estabelecidas com ipes externos nas portas `53`, `443` e `853`.

---

## 3. Tor, `.onion` real e ausência de DNS IPS

```powershell
curl.exe -s https://api.ipify.org
curl.exe -s --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
Resolve-DnsName 2gzyxa5ihm7nsggfxnu52r2g264425uzqm32my2tko6sqpnxuvjpageyd.onion -Server 127.0.0.1 -DnsOnly
```

* `check.torproject.org` deve confirmar `"IsTor":true` com um IP diferente do da sua IAPA. O domínio `.onion` deve ser mapeado para `10.192.x.x`; e em **`https://dnsleaktest.com`** (*Extended* Test) ou **`https://ipleak.net`** o seu operador doméstico nunca deve aparecer.

---

## 4. Sem cache RAM, validação DNSSEC real e bloqueio ativo

```powershell
# 1) Firma DNSSEC rota -> DEBE fallar (SERVFAIL, sin IP)
Resolve-DnsName dnssec-failed.org -Server 127.0.0.1 -DnsOnly

# 2) Canario DoH -> DEBE devolver NXDOMAIN
Resolve-DnsName use-application-dns.net -Server 127.0.0.1 -DnsOnly

# 3) Subdominio aleatorio inedito (imposible en cache)
Resolve-DnsName ("test-" + (Get-Random) + ".example.org") -Server 127.0.0.1 -DnsOnly
```

* Verifique `http://127.0.0.1:3000` (*Consulta Record*) que o domínio aleatório foi resolvido ao vivo pelo `127.0.0.1:5336`.

---

## 5. Verifique se o navegador não salta com seu próprio DoH

* Abrir **`chrome://policy`**, **`edge://policy`** ou **`brave://policy`** -> `DnsOverHttpsMode = off`.
* No Firefox (`about:config`): `network.trr.mode` em `0` ou `5`.

---

## 6. Processos de Nó Vivo, drivers paralelos (`Npcap` + `WinDivert`) e login ativo

```powershell
Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine
Get-CimInstance Win32_SystemDriver | Where-Object { $_.Name -in @('npcap', 'WinDivert') } | Select-Object Name, State, Status
Get-Content C:\AdGuardHome\logs\decoy.log -Tail 5
Get-Content C:\AdGuardHome\logs\ai_guard.log -Tail 5
Get-Item C:\AdGuardHome\watchdog.heartbeat | Select-Object LastWriteTime
```

---

## 7. Captura Reactual de Snort IRS, crescimento `alert.ids` e alerta DPAPI via Tor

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

* Confirma um aumento de bytes em `alert.ids`, criptografia `DPAPI:` em `notify.env` e chegada de notificação móvel por Tor SOCKS5.

---

## 8. Um teste destrutivo de auto-recuperação e integridade

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\AdGuardHome\integrity-check.ps1 -Verify -TargetDir C:\AdGuardHome
(Get-FileHash C:\AdGuardHome\AdGuardHome.exe -Algorithm SHA256).Hash
Get-Content C:\AdGuardHome\data\adguard-home.sha256

Stop-Service SnortIDS -Force
Get-Content C:\AdGuardHome\watchdog.log -Tail 10 -Wait
```

* Em menos de **30-40 segundos**, `watchdog.log` deve refletir uma reinicialização automática (`SNORT_RESTART`) sem intervenção humana (`Ctrl+C` para deixar `-Wait`). Ver também [docs/VERIFICACION-CERO-CONFIANZA.md](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/docs/VERIFICACION-CERO-CONFIANZA.md).

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
