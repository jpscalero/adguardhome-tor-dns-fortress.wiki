# Listas 🎯 Negras e Fontes de Informação Cibernética

[Español](Listas-Negras-y-Feeds-de-Ciberinteligencia) · [English](Listas-Negras-y-Feeds-de-Ciberinteligencia-en) · [Français](Listas-Negras-y-Feeds-de-Ciberinteligencia-fr) · [Deutsch](Listas-Negras-y-Feeds-de-Ciberinteligencia-de) · [Português](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt) · [Italiano](Listas-Negras-y-Feeds-de-Ciberinteligencia-it) · [Polski](Listas-Negras-y-Feeds-de-Ciberinteligencia-pl) · [Русский](Listas-Negras-y-Feeds-de-Ciberinteligencia-ru) · [中文](Listas-Negras-y-Feeds-de-Ciberinteligencia-zh) · [العربية](Listas-Negras-y-Feeds-de-Ciberinteligencia-ar) · [Ελληνικά](Listas-Negras-y-Feeds-de-Ciberinteligencia-el) · [Svenska](Listas-Negras-y-Feeds-de-Ciberinteligencia-sv)

> **Actualizado v2.2.10 (2026-12-18):** documentação atualizada para v2.2.10 e cobertura em 12 idiomas As regras ampliadas do Snort (55) fortalecem a detecção de downloads e C2. [Línguas](Idiomas-pt) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


O forte inclui uma seleção curva de filtros de bloco que combinam proteção contra publicidade intrusiva, rastreadores biométricos/telemetria e, principalmente, **Active Threat Intelligence Fees** (malware, phying, botnets C2).

---

## 📋 1. Repertório das listas integradas na plantação

| Lista / Fonte | Fornecedor / Manutenção | Abordagem de segurança | Quantidade aproximada. e questões orçamentais |
| :--- | :--- | :--- | :---: |
| **AdGuard DNS Filter** | Equipe AdGuard | Anúncios, banners de telemetria e análises globais da web. | ~60.000 |
| **AdWay Blocklist padrão** | Código Aberto da Comunidade | Domínios de publicidade e telemetria específicos para ecossistemas móveis e aplicações. | ~15.000 |
| **OISD Blocklist Pequena**| Stephan Schilders (OISD) | Lista de aposentadoria com**zero falso** positivo. Bloqueia a pista sem quebrar a navegação legítima. | ~45.000 |
| **A Grande Lista de Blocos** | Dreadwing | Consolidação abrangente de servidores de métrica, telemetria e publicidade invasiva. | ~80.000 |
| **MalawereDomainList** | MalawereDomainList.com | Endereços e domínios com atividade confirmada de distribuição de proezas e Trojan. | ~1.500 |
| **Phying Army** | Projeto do Exército de Fiação | Campanhas ativas com roubo de crédito, suplantação bancária e malware bancário. | ~35.000 |
| **Scan Blocklist** | Dandelion Sprout | Falsos golpes de apoio técnico, geradores ilegítimos e portais fraudulentos. | ~12.000 |
| **WindowsSpyBlocker (Regras Espirais)** | Louco. | Telemetrias, diagnóstico de fundo e servidores de diagnóstico da Microsoft Windows. | ~800 |

---

## 🛠️ 2. Guia avançado de sintaxe de filtragem AdGuard Home

Você pode adicionar regras personalizadas ao `C:\AdGuardHome\AdGuardHome.yaml` sob a seção `user_rules:` ou diretamente na interface web (`Filtros` > `Reglas personalizadas`):

### A. Bloqueio básico de domínio e subdomínio
```adblock
||tracker.ejemplo.com^
```
* Bloqueia `tracker.ejemplo.com` e qualquer subdomínio como `sub.tracker.ejemplo.com`.
* O caractere `^` atua como um nome final ou delimitador de portas.

### B. Reescrever para NXDOMAIN
```adblock
||use-application-dns.net^$dnsrewrite=NXDOMAIN
```
* Retorna um código padrão de "domínio não existente" em vez de responder com `0.0.0.0`. Ideal para canários DoH (como no Firefox) para forçar o sistema DNS.

### C Bloqueio TLDS completo ($deny)
```adblock
||*.zip^$deny
||*.mov^$deny
```
* Nega a resolução de qualquer domínio sob novos domínios de alto nível (TLD) frequentemente usados para combinar com arquivos anexados.

### D. Isenção e lista branca (lista branca)
```adblock
@@||github.com^$important
@@||torproject.org^$important
```
* O prefixo `@@` define uma regra de exclusão.
* O modificador `$important` dá alta precedência à regra e ignora qualquer lista negra da Comunidade que por engano inclua o domínio.

### E. Bloqueio de Resolução Escondida (maçã parente privado / máscara iCloud)
```adblock
||mask.icloud.com^$dnsrewrite=NXDOMAIN
||mask-h2.icloud.com^$dnsrewrite=NXDOMAIN
```
* Impede que os dispositivos Apple na rede conduzam o tráfego ao proxy do iCloud, garantindo que todas as consultas passem pelo monitoramento e criptografia da fortaleza.

---

## 🌐 3. Integração de Inteligência Cibernética em Tempo Real

Para ambientes corporativos ou de alta segurança, você pode assinar o AdGuard Home para feeds dinâmicos de inteligência de ameaça aberta:

### Fontes recomendadas:
1. **URLhaus (Abuse.ch):**
Distribuição ativa de malware e URLs de download maliciosos:
   ```text
   https://urlhaus.abuse.ch/downloads/hostfile/
   ```
2. **ThreatFox (Abuse.ch):**
IoC e botnets:
   ```text
   https://threatfox.abuse.ch/downloads/hostfile/
   ```
3. **AlienVault OTX (troca de ameaças aberta):**
Exportação de impulsos de ameaça no formato da lista de máquinas.

### Como as adicionar:
1. Digite o Painel AdGuard Home em `http://127.0.0.1`.
2. Aceda a **Filtros** > **Listas de bloqueio de DNS**.
3. Clique em **Adicionar**>**Adicionar uma lista personalizada**.
4. Digite o nome e URL da fonte. AdGuard Home irá baixar e compilar a lista automaticamente na memória RAM e atualizá-la em intervalos agendados.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
