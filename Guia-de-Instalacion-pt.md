# Guia de instalação rápida 🚀 (1 clique)

[Español](Guia-de-Instalacion) · [English](Guia-de-Instalacion-en) · [Français](Guia-de-Instalacion-fr) · [Deutsch](Guia-de-Instalacion-de) · [Português](Guia-de-Instalacion-pt) · [Italiano](Guia-de-Instalacion-it) · [Polski](Guia-de-Instalacion-pl) · [Русский](Guia-de-Instalacion-ru) · [中文](Guia-de-Instalacion-zh) · [العربية](Guia-de-Instalacion-ar) · [Ελληνικά](Guia-de-Instalacion-el) · [Svenska](Guia-de-Instalacion-sv)

> Atualizado para **v2.2.10** · [Línguas](Idiomas-pt) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)

Esse guia descreve o procedimento para implantar a fortaleza DNS em uma estação Windows 11 ou Windows 10 do zero.

---

## 📋 Requisitos anteriores

1. **Sistema operacional:** Windows 11 ou 10 (64 bits).
2. **PowerShell:** Versão 5.1 (Windows) ou PowerShell 7 +.
3. **Software de base recomendado:**
   * **[AdGuard Home](https://github.com/AdguardTeam/AdguardHome/releases):** Extract into `C:\AdGuardHome` (automaticamente baixado e verificado (SHA-256 + Authenticode) por `INSTALAR-TODO.cmd` se faltando).
   * **[Tor Expert Bundle](https://www.torproject.org/download/tor/):** Para instalar como serviço (`tor.exe --service install`).
   * **[GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI):** Para instalar como serviço (`WinDivert64.sys`).
   * **[Node.js](https://nodejs.org/):** Para a ponte DoH / Tor (`5336`), Rye AI e Fancy Traffic.
   * **Opcional (ids passivos):** **[Npcap](https://npcap.com/)** (com *Loopback Support*) + **Snort 2.9.x Win64** em `C:\Snort` para ativar a rede local e vazar com [`Snort-IDS-Nativo-Windows-11`](Snort-IDS-Nativo-Windows-11-pt).

---

## Instalação automatizada ⚡

### Opção A - Instalação em uma etapa (Novo equipamento, recomendado v2.2.10)
Faça duplo clique em **`INSTALAR-TODO.cmd`** na raiz do repositório: eleva privilégios, transfere **AdGuard Home v1.0.2**, **Tor Expert Bundle 16.0.4** e **GoodbyeDPI 0.2.2** com **SHA-256 fixado e Authenticode** verificado (aborta com o código 1 se não coincidirem), conclui o assistente do AdGuard Home por API sem abrir o navegador e sem passar palavras-passe pela linha de comandos (ficheiro efémero com ACL `SYSTEM`/`Administradores`), aplica a fortaleza e verifica o resultado. O Snort é opcional e é perguntado no final.

> Notícias de segurança **v2.2.10:** `asistente-adguard.ps1` escreve a senha real (`$panelSecret`) em `PANEL-CREDENCIALES.txt` com ACL blindado e remove a variável memória. `snort-notify.ps1` cria um `.curlcfg` vazio, Valida ACL com ASIs reais e `$LASTEXITCODE` e só então escreve credenciais. Hashes SHA-256 idêntico repo ↔ `C:\Snort` (CRLF) e `VER_SNORT.exe` sem o sinal retirado `failsafe-dns.ps1` usa a sonda UDP real com 6,5 s de tempo limite e reattenta `test_fortress.ps1` suporta `-Pause` A variedade SHA-256 recupera no final. O manual com `INSTALAR.cmd` permanece disponível como Opção B.

### Opção B - PowerShell avançado (instalação manual)
1. Abra **PowerShell como Administrador** (clique com o botão direito no menu Home >) *Terminal (Administrador)* ou *Windows PowerShell (Administrador)*).
2. Clonar o repositório oficial:
   ```powershell
   git clone https://github.com/jpscalero/adguardhome-tor-dns-fortress.git C:\adguardhome-tor-dns-fortress
   cd C:\adguardhome-tor-dns-fortress
   ```
3. Execute o script do instalador (adicionar `-IncludeSnort` se você tiver Npcap / Snort e você deseja integrar os IDs na mesma passagem):
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File scripts\install_fortress.ps1
   ```

O script irá se preocupar automaticamente com:
* Aplicar correção de registro `IcsDnsEnabled` na porta 53 (sem alterar `ServiceDll`).
* Partida da ponte `AdGuardHome.template.yaml`, DoH / Tor (`5336`), Rye AI, Decoy, Watchdog e `fortress-analyzer.ps1`.
* Configurar todos os adaptadores ativos não-loopback ao alvo `127.0.0.1` (`::1` somente se IPv6 for ativado) e apertar protocolos (`LLMNR`, `NetBIOS`, `WPAD`, `SMBv1`).
* Para descobrir os segredos de `config\.env` com **DPAPI** (`protect-env-secrets.ps1`), protegidos ACLs / SHA-256 (`protect-fortress.ps1`) e aplicar regras anti-leaking firewall (`853/TCP`, `853/UDP`, `5353`, DoH `443`).
* Para criar tarefas programadas (`Watchdog`, `Analyzer`, `Watchdog_Guard`, `Failsafe`, rotação opt-in) e integrar opcionalmente **Snort ids** (`scripts\setup-snort.ps1`).
* Para lançar o conjunto de diagnóstico `test_fortress.ps1` (cheques **28**).

### Opção C - Adicionar ou atualizar Snort 2.9.x IDS (55 regras) de forma independente
Se a Fortaleza já estiver instalada e desejar adicionar a capa passiva:
```powershell
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1 -DryRun
powershell.exe -ExecutionPolicy Bypass -File scripts\setup-snort.ps1
```

---

## Verificação do Estado 🧪

* **completa fortaleza DNS (28 / 28 verificações):**Clique duas vezes em**`COMPROBAR.cmd`** ou execute:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\scripts\test_fortress.ps1
  ```
* **Snort 2.9.x IDS + fortaleza de 1 clique:**Duplo clique**`COMPROBAR_SNORT.cmd`** (ou `GESTOR_SNORT.cmd` para as 12 opções de gestão) ou execute:
  ```powershell
  powershell.exe -ExecutionPolicy Bypass -File C:\adguardhome-tor-dns-fortress\verify_snort.ps1
  ```
Se todos os testes marcarem `OK`, seu equipamento está 100% blindado. Para reverter apenas Snort sem tocar AdGuard, Tor e GoodbyeDPI, execute `.\revert_snort.ps1`.
