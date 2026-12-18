# 🔒 Riptographic DNSSEC and Rptographic Security

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Actualizado v2.2.10 (2026-12-18): Monitoramento criptográfico** do instalador (SHA-256 e Authenticode `AdGuardHome.exe`), variedade de integridade SHA-256 de 49 arquivos na geração `C:\AdGuardHome` e DPAPI do tópico ntfy. [Línguas](Idiomas-pt) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Na arquitetura da fortaleza, a criptografia do canal de transporte (DoH about Tor) resolve a confidencialidade **** e o anonimato **** mas a autenticidade **** informações em sua fonte.

Para garantir que ninguém possa adulterar a resposta DNS, o sistema implementa **DNSSEC (Extensões de Segurança do Sistema de Nome de Domínio)** e um módulo de detecção **Bugus NXDOMAIN**.

---

## 1. Cadeia de confiança criptográfica DNSSEC

DNSSEC adiciona assinaturas digitais aos registros DNS baseados em criptografia de chave assimétrica (ECDSA / RSA-SHA256).

```mermaid
graph TD
    Root["🔑 Zona Raíz (.)<br/>Clave KSK Raíz (ICANN)"] -->|Firma DS| TLD["🔑 Zona TLD (.org / .com)<br/>Clave ZSK / KSK de Zona"]
    TLD -->|Firma DS| Domain["🔑 Zona de Dominio (github.com)<br/>Clave Pública del Dominio"]
    Domain -->|Firma RRSIG| Record["📄 Registros A / AAAA / HTTPS<br/>(Datos Verificados)"]
    
    subgraph ValidacionLocal ["🛡️ Validación Criptográfica en AdGuard Home"]
        Record -.->|Comprobación RRSIG| Validator["Cálculo Criptográfico Local<br/>(enable_dnssec: true)"]
        Validator -->|Firma Válida| Trust["✅ Auténtico y No Modificado"]
        Validator -->|Firma Inválida / Tamper| Drop["🚨 SERVFAIL (Ataque Bloqueado)"]
    end
```

### Registos envolvidos
1. **RRSIG (assinatura do registo de recursos):** contém assinatura digital computadorizada em um conjunto de logs (RRset) usando a chave privada da área.
2. **DNSKEY:** contém a chave pública usada pelo AdGuard Home para validar a assinatura do `RRSIG`.
3. **DS (assinador de delegação):** A chave criptográfica *Hash* `DNSKEY` publicada na área paterna (e. g. no `.com` para domínio `ejemplo.com`), criando uma cadeia ininterrupta até a chave raiz do ICANN.
4. **NSEC / NSEC3 (próximo registo seguro):** Intruded demonstração criptográfica de que um domínio **não existe**, impedindo intermediários de inventar respostas ou abolir domínios legítimos.

---

## 2. Ameaças atenuadas por DNSSEC no forte

| Ataque Mitigado | Mecanismo de ataque | Como esticar DNSSEC |
| :--- | :--- | :--- |
| **Caché (Ataque Kaminsky)** | Injecção de pacotes UDP falsificados com IDs de transação descentralizados para associar um banco com um IP malicioso. | O atacante não tem a chave privada para gerar um registro `RRSIG` matematicamente consistente. AdGuard Home descarta a resposta corrupta. |
| **BGP Rite Rapto (BGP Hijacking)** | Anúncio de rotas fraudulentas por AS malicioso para interceptar tráfego para servidores DNS públicos. | Mesmo que o tráfego caia em um servidor de DNS impostor, qualquer resposta alterada não terá assinatura válida e será rejeitada. |
| **Aposentadoria de Domínios pela IAPA** | Operadores que redirecionam sites censurados para portões de bloqueio do governo. | A assinatura do site legítimo não corresponderá ao IP do portal de bloqueio da IAPA, levando a uma rejeição imediata. |

---

## 3. Defesa contra o rapto "Bogus NXDOMAIN"

### Prática de Abuso da SIP
Quando um usuário digita um domínio inexistente (e.g. `web-que-no-existe-12345.com`), o padrão DNS estabelece para devolver um código de resposta **`NXDOMAIN`** (domínio não existente).

No entanto, numerosos provedores de Internet (Movistar / Telefónica, Vodafone, Orange, Comcast e Verizon) interceptam consultas que devem ser devolvidas `NXDOMAIN` e responderam com um endereço IP falso **** com seus próprios servidores de publicidade:
* Redirecionar o navegador para portais com anúncios, links patrocinados e pixels de trilha.
* Quebrar aplicativos que dependem de receber um `NXDOMAIN` legítimo para validar nomes ou detectar disponibilidade de serviço.

### A lista NXDOMAIN em `AdGuardHome.yaml`
No forte, estabelecemos a directiva `bogus_nxdomain` com as fotos mais difundidas:

```yaml
dns:
  bogus_nxdomain:
    - 92.242.140.21       # Barefruit ISP Hijack
    - 92.242.132.16       # Barefruit ISP Hijack
    - 92.242.132.24       # Barefruit ISP Hijack
    - 212.166.190.241     # Telefónica / Movistar España DNS Redirector
    - 212.166.190.242     # Telefónica / Movistar España DNS Redirector
    - 80.58.61.250        # Terra Networks / Telefónica Ads
    - 80.58.61.254        # Terra Networks / Telefónica Ads
    - 62.36.225.150       # Vodafone España Redirector
    - 146.112.61.106      # OpenDNS Block/Search Guide
    - 8.15.7.117          # Level 3 Search Hijack
    - 8.15.7.118          # Level 3 Search Hijack
    - 63.251.179.17       # Qwest / CenturyLink Hijack
```

Mecanismo de acção **:** Se algum servidor upstream retorna um endereço IP listado no `bogus_nxdomain`, AdGuard Home detecta sequestro comercial, descartar IP e dar ao cliente o código `NXDOMAIN` padrão claro.

---

## 4. Matriz de Comparação de Privacidade Proprietária

| Protocolo | Preencher o Trânsito | Autenticidade dos Dados | Ocultar IP para Solvente | Irrigação de DPI no SIP |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ N.o | ❌ N.o | ❌ No (IP exposto a IPS e servidor) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Só se houver DNSSEC | ❌ No (IP exposto ao servidor) | ⚠️ Pobre (porta 853 facilmente bloqueada) |
| **DNS-Over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Só se houver DNSSEC | ❌ No (IP exposto ao servidor) | 🟡 Media (misturado com 443 tráfego web) |
| **Fortaleza (DoH + Tor + DNSSEC + PIBI)** | ✅ TLS + Tor | ✅ **Riptografia DNSSEC** | ✅ **100% Anónimo (Tor Partida Node IP)** | ✅ **Máximo (fragmentação WinDivert TCP)** |

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
