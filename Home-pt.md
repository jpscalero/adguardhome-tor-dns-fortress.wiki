# 🛡️ Bem-vindo a AdGuard HomeWiki + Tor DNS Fortaleza de Privacidade

[Español](Home) · [English](Home-en) · [Français](Home-fr) · [Deutsch](Home-de) · [Português](Home-pt) · [Italiano](Home-it) · [Polski](Home-pl) · [Русский](Home-ru) · [中文](Home-zh) · [العربية](Home-ar) · [Ελληνικά](Home-el) · [Svenska](Home-sv)

> **Versão documentada: v2.2.10 (2026-12-18)** · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md) · [Guia de instalação](Guia-de-Instalacion-pt)

Bem-vindo à documentação oficial e completa do projeto **`adguardhome-tor-dns-fortress`**, uma arquitetura com alta privacidade, esquiva de censura, mitigação anti-fuga e blindagem perimetral para Windows 11 e 10 estações de trabalho e redes.

---

## 📚 Documentação Índice Temático

### 📖 [Manual Mestre da Fortaleza (wiki- adcare)](wiki-adguard-pt)
O principal documento enciclopédico que se consolida em um único artigo: filosofia de design, modelo de ameaça, diagramas topológicos, fórmulas matemáticas de detecção DGA, otimização de cache, instalação e matriz de monitoramento.

---

### 🏛️ Arquitetura e Segurança
* **[Arquitetura e Fluxo de Dados](Arquitectura-y-Flujo-de-Datos-pt):** Diagrama de sequência temporária (Mermaid) com caminho de pacote da aplicação para DoH / Tor bridge, Unbound recursivo e passivo fase Snort IDs.
* **[Snort 2.9.x IDS Nativo do Windows 11](Snort-IDS-Nativo-Windows-11-pt):** Integração passiva com **Npcap** coexistente com `WinDivert` (GoodbyeDPI), 55 regras locais (`config/local.rules`), `ntfy` DPAPI alertas via Tor e reversão limpa (`revert_snort.ps1`).
* **[Riptography DNSSEC & Bogus NXDOMAIN](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt):** Cadeia de confiança criptográfica (KSK, ZSK, RRSIG) e neutralização do sequestro comercial de domínios inexistentes pelos ISPs.
* Solução **[Final Port 53 no Windows 11](Solucion-Puerto-53-Windows-11-pt):** procedimento forense de baixo nível e engenharia inversa de `ipnathlp.dll` para resolver o sequestro de `SharedAccess` (ICS / Hyper-V).

---

### Inteligência e filtragem 🧠
* **[Sentinel IA e Seat Traffic](Centinela-AI-y-Trafico-Senuelo-pt):** Explicação matemática do cálculo de Entropia de Shannon para malware DGA e sistema de ruído DIY com jitter dinâmico (20-55s).
* Listas Negras **[e Alimentos para Animais de Ameaça](Listas-Negras-y-Feeds-de-Ciberinteligencia-pt):** Active Filter Directory, AdGuard Home avançado sintaxe de regras e inteligência alimentação subscrevendo (URLhaus, ThreatFox).

---

### 🚀 Implantação e endurecimento
* Guia de instalação rápida **[(1 clique)](Guia-de-Instalacion-pt):** Implantação 1-Clique com **`INSTALAR-TODO.cmd`** (SHA-256 / verificação Authenticode, assistência AdGuard Home sem navegador e senhas na linha de comando, perfis DNS, Snort opcional e suíte de verificação 28).
* **[Sailors e sistemas](Hardening-Navegadores-y-Sistemas-pt):** Configuração ideal do cliente corajoso, Chrome, Edge e Firefox Criptografado Olá (ECH) Desativação automática do LLMNR, NetBIOS e WPAD com Windows.
* Integração **[em dispositivos móveis Router e](Integracion-en-Router-y-Dispositivos-Moviles-pt):** Como proteger toda a sua rede doméstica (TVS inteligentes, consoles, Android móvel e iOS) e configuração de túnel móvel com WireGuard / Tailscale.

---

### 📊 Operações e Métricas
* **[Benchmarks e](Benchmarks-y-Pruebas-de-Rendimiento-pt) Testes de latência:** medições empíricas do tempo de resposta (0 ms no cache RAM), impacto de memória (< 180 MB para todo o pacote) e script de login automatizado.
* **[Operação e Recuperação de Desastres](Runbook-de-Operaciones-y-Disaster-Recovery-pt):** Standard Operating Procedures (SOP), atualização sem dados, rotação do circuito de Tor e playbooks de recuperação incidente.
* **[Redes Universitárias, VPN e Cortes de Ligação](Redes-Universitarias-VPN-y-Cortes-de-Red-pt):** diagnóstico completo do campus (*eduroma*), portais cativos, VPN *Split-DNS* / *Kill-Switch* com fortaleza dNS e outros cortes na Internet.
* **[Zero Trust Verification (Zero Faith)](Verificacion-Cero-Confianza-y-Auditorias-pt):** 8 testes empíricos externos e destrutivos (`8.8.8.8` / `853`, `dnssec-failed.org`, Tor, `alert.ids`, `Stop-Service` Watchdog, SHA-256) para verificar se nada é simulado.

---

## Ligações ⚡ e Recursos Externos
* 📂 [Repositório Oficial no GitHub](https://github.com/jpscalero/adguardhome-tor-dns-fortress)
* 🧪 [Living Diagnostics Suite (`test_fortress.ps1`)](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/scripts/test_fortress.ps1)
* 👤 [Perfil do Autor (@ jpscalero)](https://github.com/jpscalero)

---

## 🆕 News v2.2.10 (encerramento da auditoria)

* Assistente de Credenciais **:** `asistente-adguard.ps1` escreve a senha real do painel (`$panelSecret`) para `PANEL-CREDENCIALES.txt` após blindagem ACL, limpa a variável de memória e verifica `$LASTEXITCODE`.
* **ACL falhou em notificações:** `snort-notify.ps1` cria um `.curlcfg` vazio, aplicando `icacls` com ASids válidos (`S-1-5-18`, `S-1-5-32-544`, `S-1-5-19`), verifica `$LASTEXITCODE` e só então escreve credenciais. Se você perder devolver `acl-failed-<código>`.
* **Paridade e limpeza em `C:\Snort`:** EOL CRLF definido em `.gitattributes`, SHA-256 hashes idênticos em 9 arquivos compartilhados, `VER_SNORT.exe` (sem sinal) removido e suportado e `AdGuardHome.exe` v1.0.2 assinado documentado versus pin v1.0.0.
* **UX e fio:** `test_fortress.ps1` adiciona `-Pause` e interactive pause lint / PSSA excluir `.git`, `node_modules` e `dist` `tools/check-i18n.py` blocos stubs, requer paridade ≥ 80% seções e versão atual. completa a tradução em 12 idiomas do Repositório e Wiki.

### v2.2.9 - base herdada (auditoria anterior)

* Privacidade fechada por falha do **:** `snort-notify.ps1` não tem um retorno silencioso para `https-direct` com Active Tor. Apenas com `SNORT_NTFY_ALLOW_DIRECT_FALLBACK=1`. Aposentado, credencial rotativo SOCKS, backoff 60 s e sempre registrado `[WARN]`.
* **Controlado:** `descargar-componentes.ps1` corrige a versão e SHA-256 (AdGuard Home v1.0.0, Tor 16.0.4, GoodbyeDPI 0.2.2) e Authenticode valid from `AdGuardHome.exe` Abortar com o código 1 se algo não corresponder.
* **Segredos protegidos: Senhas** por arquivo efêmero com ACL exclusivo e ACL imediato com `PANEL-CREDENCIALES.txt` e `.env` Sem `-SkipEnvAcl`.
* **Failsafe tolerante:** Sonda DNS UDP real com `TimeoutMs=6500`, tentativas e verificação de serviço / SOCKS 9050 antes de permitir a emergência.
* Snort **unificado:** 55 regras sintonizadas (`1000103` e `1000110` - `1000112` rev.2), rotação de log NSSM, cão de observação mutex / `Snort_Health`, `verify_snort.ps1` e `snort-manager.ps1` alinhados com `jpscalero/snort-fortress` v1.1.1.1.g.
* Qualidade **e 12 línguas:** CI com BOM universal, bloqueio PSSA, validador de versão, links e i18N. documentação em 12 idiomas no repositório e capa por idioma neste Wiki ([](Idiomas-pt) idiomas).
