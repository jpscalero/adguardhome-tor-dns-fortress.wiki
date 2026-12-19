# 🌐 Sistema avançado de endurecimento e operação de navegação

[Español](Hardening-Navegadores-y-Sistemas) · [English](Hardening-Navegadores-y-Sistemas-en) · [Français](Hardening-Navegadores-y-Sistemas-fr) · [Deutsch](Hardening-Navegadores-y-Sistemas-de) · [Português](Hardening-Navegadores-y-Sistemas-pt) · [Italiano](Hardening-Navegadores-y-Sistemas-it) · [Polski](Hardening-Navegadores-y-Sistemas-pl) · [Русский](Hardening-Navegadores-y-Sistemas-ru) · [中文](Hardening-Navegadores-y-Sistemas-zh) · [العربية](Hardening-Navegadores-y-Sistemas-ar) · [Ελληνικά](Hardening-Navegadores-y-Sistemas-el) · [Svenska](Hardening-Navegadores-y-Sistemas-sv)

> **Actualizado v2.2.10 (2026-12-18):** O endurecimento da rede do host é verificado: `EnableMulticast=0` (LLMNR), `AutoDetect=0` / WPAD e `NetbiosOptions=2` em adaptadores ativos; Alertas de snort `1000060` – `1000062` / `1000070` vêm de `verify_snort.ps1` sintético e mDNS de outros equipamentos LAN, eles são mostrados não ocultos e têm filtro `threshold.conf` (300 s / 120 s). · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Para uma arquitetura DNS como **AdGuard Home + Tor** para alcançar seu potencial máximo de privacidade e segurança, os clientes locais (o sistema operacional e navegadores web) são necessários para ser devidamente configurado para evitar canais de escape secundários (*vazamentos de canal lateral*).

---

## 1. Remoção de ventiladores no Windows a nível do sistema

Por padrão, o Windows incorpora protocolos de resolução de nomes legados projetados para redes de escritórios locais na década de 1990. Estes protocolos podem filtrar solicitações fora do túnel DNS local:

### A. LLMNR Desativação (Resolução Multiastro-Link)
LLMNR é um vetor crítico de envenenamento em redes locais (*-tipo ataques Respondedor* / NetNTLM hash captura).
Abra o PowerShell como administrador e execute:
```powershell
$llmnrPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
if (-not (Test-Path $llmnrPath)) { New-Item -Path $llmnrPath -Force | Out-Null }
Set-ItemProperty -Path $llmnrPath -Name "EnableMulticast" -Value 0 -Type DWord -Force
Write-Host "✅ LLMNR desactivado en el Registro." -ForegroundColor Green
```

### B. Desativação NetBIOS em TCP / IP
NetBIOS transmite transmissões periódicas (*transmitir*) que relatam o nome do equipamento e domínios internos.
```powershell
$adapters = Get-CimInstance Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled -eq $true }
foreach ($adapter in $adapters) {
    # 2 = Deshabilitar NetBIOS sobre TCP/IP
    $adapter.SetTcpipNetbios(2) | Out-Null
}
Write-Host "✅ NetBIOS sobre TCP/IP deshabilitado en todos los adaptadores activos." -ForegroundColor Green
```

### C Neutralização definitiva do WPAD (descoberta automática do Web Proxy)
WPAD procura ativamente `wpad.<tudominio>` host para baixar pinheiros proxy. Se um atacante ou seu IPS injetar um registro WPAD, você pode redirecionar todo o seu tráfego web.
```powershell
# Desactivar autodetección de proxy en Internet Settings
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0 -Type DWord -Force
# En AdGuard Home ya está bloqueado con: ||wpad.*^=NXDOMAIN
Write-Host "✅ Autodetección WPAD desactivada en el cliente Windows." -ForegroundColor Green
```

### D. Purgado de Caché del Resolvador Stub de Windows
Para garantir que o Windows não reutilize o roteador antigo ou as respostas do ISP:
```powershell
Clear-DnsClientCache
```

---

## 2. Endurecimento para navegação por cromo (Brave, Google Chrome, Microsoft Edge)

Navegadores baseados em crómio têm uma pilha de rede assíncrona avançada (`BuiltInDnsClient`) para coordenar com fortaleza local.

### A. Configuração otimizada do DNS seguro no navegador
* Ir para: Configuração  (`brave://settings/security` ou `chrome://settings/security`).
* Na secção **Utilizar** seguro DNS:
  * **Opção recomendada:**Selecione**"com seu provedor de serviços atual"**.
*Porquê?* Que delegam a resolução no sistema operacional (`127.0.0.1:53`), usando AdGuard Home, a memória RAM otimista (0 ms), o túnel Tor e o AI Sentinel.
  * **EVITAR:** configura manualmente `https://127.0.0.1/dns-query` no navegador, a menos que tenha sido emitido e importado um certificado SSL local com uma extensão SAN específica para o IP `127.0.0.1`. Dobre DoH em um IP numérico sem SAN atestado causa bloqueio `DNS_PROBE_POSSIBLE`.

### B. Cifrar cliente Olá (ECH)
O ECH cifra o nome de domínio (SNI) durante o *handshake* inicial TLS 1.3, impedindo que intermediários na rede física saibam a que servidor se liga.
* Para verificar se seu navegador tem uma ECH ativa: Navegue até `https://crypto.cloudflare.com/cdn-cgi/trace` e obtenha a linha `sni=encrypted`.
* Na fortaleza, AdGuard Home resolve e entrega DNS **Type 65 (HTTPS / SVCB)** necessário para a negociação de ECH sem interferir com criptografia.

### C WebRTC Mitigação de fugas (fuga IP)
WebRTC pode tentar pular proxies e túneis enviando pacotes STON / TURN para UDP.
Em Bravo:
* Ir para: `Configuración` > `Privacidad y Seguridad` > `WebRTC`.
* Selecionar: **"Para desabilitar UDP sem proxy"** (*Unable non-proxy UDP*).

---

## 3. Endurecimento para Mozilla Firefox

Firefox usa uma pilha de rede independente (Necko) com opções de segurança avançadas disponíveis no `about:config`:

| Parâmetro em `about:config` | Valor recomendado | Objecto |
| :--- | :--- | :--- |
| `network.trr.mode` | `0` (desactivado) ou `5` (padrão) | Ele usa resolvedor de sistema local (`127.0.0.1:53`) canalizado por AdGuard Home + Tor em vez de delegado para CloudFlare / NextDNS da Mozilla. |
| `network.dns.echconfig.enabled` | `true` | Habilitando criptografia SNI usando cliente criptografado Olá no TLS 1.3. |
| `network.dns.use_https_rr_as_alpn` | `true` | Ele permite o uso de registros HTTPS DNS para acelerar HTTP / 3 e ECH. |
| `media.peerconnection.ice.default_address_only` | `true` | Bloqueia a lista de interfaces de rede locais através do WebRTC. |
| `network.prefetch-next` | `false` | Incansável a pré-carga preditiva de ligações não solicitadas. |
| `network.dns.disablePrefetch` | `true` | Evite o Firefox de resolver nomes de domínio antes que os usuários cliquem. |

---

## 4. Automação de endurecimento e auditoria passiva (Snort IDS)

O instalador do forte automatiza todas estas medidas sem aplicar alterações manuais uma a uma:

* `scripts\harden-network-protocols.ps1`: desativa **LLMNR**, **NetBIOS over TCP/IP**, **WPAD** (`AutoDetect=0` + `DisableWpad=1`) e **SMBv1** em todas as interfaces ativas.
* `scripts\harden-browser-doh.ps1`: bloqueia o DoH integrado do **Chrome**, **Edge** e **Brave** através de políticas de Registo para impedir o contorno do AdGuard Home + Tor.
* `scripts\harden-browser-privacy.ps1`: normaliza *fingerprinting*, telemetria e políticas de isolamento nos navegadores.
* Auditoria passiva da rede **com Snort 2.9.x ids (`config/local.rules`):** Mesmo que o host tenha LLMNR / NBT-NS / WPAD desativado, outros dispositivos LAN podem emitir `mDNS` (`5353`), `LLMNR` (`5355`), `NBT-NS` (`137` / `138`) ou `wpad` pesquisas. Snort registra esses eventos no `C:\Snort\log\alert.ids` (`SID 1000060` - `1000071`) para confirmar em tempo real que não há vazamentos ou suplantações ativas na rede local.

Se você preferir re-aplicar apenas o aperto dos protocolos do Windows de PowerShell como Administrador:

```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-network-protocols.ps1
powershell.exe -ExecutionPolicy Bypass -File scripts\harden-browser-doh.ps1
```

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
