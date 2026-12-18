# 🤖 Sentinel AI e Fan Engine

[Español](Centinela-AI-y-Trafico-Senuelo) · [English](Centinela-AI-y-Trafico-Senuelo-en) · [Français](Centinela-AI-y-Trafico-Senuelo-fr) · [Deutsch](Centinela-AI-y-Trafico-Senuelo-de) · [Português](Centinela-AI-y-Trafico-Senuelo-pt) · [Italiano](Centinela-AI-y-Trafico-Senuelo-it) · [Polski](Centinela-AI-y-Trafico-Senuelo-pl) · [Русский](Centinela-AI-y-Trafico-Senuelo-ru) · [中文](Centinela-AI-y-Trafico-Senuelo-zh) · [العربية](Centinela-AI-y-Trafico-Senuelo-ar) · [Ελληνικά](Centinela-AI-y-Trafico-Senuelo-el) · [Svenska](Centinela-AI-y-Trafico-Senuelo-sv)

> **Actualizado v2.2.10 (2026-12-18):** Harden Secret Management (sem senhas / fichas em linha de comando, arquivos efêmeros com ACL exclusivo, `.env` protegido) e `AI_MODE=off` transparência quando não há Gemini / Olama configurado. [Línguas](Idiomas-pt) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


A fortaleza incorpora dois módulos autônomos projetados para fornecer uma defesa ativa inteligente com inteligência artificial e efusão de navegação estatística.

---

## 🛡️ 1. Centeio (`ai_dns_guard.js` v2.1)

A IA Sentinel é um demónio de fundo proactivo que monitoriza o *pesquiselog (*) de AdGuard Home através de sua API interna REST em tempo real. Combina matemática da informação, análise de padrões temporários e inteligência artificial gerativa.

### A. Algoritmo de detecção DGA na Dominação de Raiz (Entropia de Shannon)
O malware moderno usa algoritmos de geração de domínio (*Domain Generation Algalities* ou DGA) para contatar seus servidores de comando e controle (C2) evitando listas negras estáticas.

Entropia de Shannon mede a taxa de aleatoriedade ou transtorno de informação em uma sequência de caracteres:

$H (X) = -\ soma   {i = 1} ^ {n} P (x   i)\ log   2 P (x   i) $

* Domínios Humanos Legais **:** tem estruturas lexicais legíveis (e. g. `wikipedia.org`, `github.com`) com uma entropia típica entre $2.1 e $3.2.
* Domínios **DGA / Malware:** pseudo- cadeias aleatórias (e. g. `x7k9p2mqz1b4.com`, `a99fd83b2c1.biz`) com uma entropia tipicamente acima de $3,85.
* Extração de domínio inteligente do Apex do **(`extractApexLabel`):** Ao contrário de algoritmos ingênuos que inspecionam o primeiro subdomínio (liderando a plataformas de nuvem falsas positivas, como Cloud Run, AWS ou Azure que atribuem hash ids aos containers), o Sentinel remove o domínio raiz registrável real (SLD) considerando ccTLDs (`.co.uk`, `.com.es`, etc).

### B. Análise heurística do farol periódico c2 (Beaconing)
Muitos implantes avançados de intrusão (Cobalt Strike, Havoc Demon, Empire e Bank Trojanes) emitem pulsos de farol regulares para sua infraestrutura C2 a cada $N $segundos.

O Sentinel registra os selos de tempo de cada domínio não-benign em um registro de memória de tempo:
1. Mede intervalos entre consultas consecutivas ($\ Delta t   i = t   i - t   {i-1} $).
2. Se as consultas ocorrerem dentro do intervalo do farol (entre $10\ texto {s} $ e $300\ texto {s} $), calcula o desvio padrão **($\ sinal $)** retardado (*jitter*):
$$\ sigma =\ sqrt (# frac {1} {N}\ soma   {i = 1} {N} (\ Delta t   i -\ bar {t}) {2} $
3. Um desvio padrão baixo ($\ sigma < 4,0\ text {s} $) indica uma cadência mecânica gerada por máquina, disparando um alarme de farol C2.

### C Arbitragem contextual com AI Gemini
Quando um domínio é listado como suspeito de alta entropia ou baliza periódica:
1. **** desbloqueado: O domínio e suas métricas são enviados para a API **Gemini AI** (roteada através de Tor SOCKS5 quando `AI_USE_TOR=1` com DPAPI chave de criptografia API `config/.env`) usando um alerta analista forense ameaça.
2. **Cloud Infrastructure Consciousness**: O modelo distingue os legítimos poços de nuvem (Cloud Run, Azure, AWS, CDNs) e os domínios de malware genuínos.
3. **Bloqueio cirúrgico**: Somente se o modelo confirmar o veredicto como `MALICIOUS`, a regra de bloqueio quente (`||dominio^`) será injetada no AdGuard Home usando sua API.
4. **Red Tor (`.onion`)** exclusão: Os domínios Tor v3 (56 poços aleatórios de caracteres) são omitidos pelo design para evitar falsos positivos ao navegar na Dark Web.

---

## 🎲 2. Motor de tráfego de lugares (`decoy_dns.js`)

Mesmo usando DNS criptografado em Tor, um observador de rede com acesso a telecomunicações pode tentar conduzir ataques de análise de tráfego (*timing attacks*) examinando:
* As rajadas exatas e os momentos do dia em que as solicitações de DNS são iniciadas.
* A relação volume e tempo de sessão ativada.

### Como ele opera a isca
1. Catálogo **de Domínios Benignes:** contém mais de 50 destinos respeitados e de melhor reputação (universidades internacionais, projetos de software livre, agências espaciais como NASA / ESA, museus e consórcios padrão como IETF e W3C).
2. **Jitter Dynamic Anti- Finger: Os inquéritos** não são transmitidos em intervalos regulares. Cada programa de solicitação segue o seguinte com um atraso aleatório consistente entre **20 e 55 segundos**.
3. Ganho de presença do **:** O ruído sintético termina com pedidos reais e os impede de navegar e impedi-los de inferir assim que enfrentam o computador.

---

## Resumo da Verificação e Diagnóstico de 🧪

Ambos os módulos são continuamente monitorados pelo **Watchdog of Self Reparation** (`watchdog.ps1`), que:
* Verifique se os processos `node.exe` e `ai_dns_guard.js` e `decoy_dns.js` permanecem ativos.
* Reforma-os com um fundo invisível se estiverem completos.
* Ele remove automaticamente qualquer instância duplicada para otimizar os recursos do sistema.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
