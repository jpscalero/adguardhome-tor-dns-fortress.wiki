# Integração 📡 com roteador e dispositivos móveis (toda a rede)

[Español](Integracion-en-Router-y-Dispositivos-Moviles) · [English](Integracion-en-Router-y-Dispositivos-Moviles-en) · [Français](Integracion-en-Router-y-Dispositivos-Moviles-fr) · [Deutsch](Integracion-en-Router-y-Dispositivos-Moviles-de) · [Português](Integracion-en-Router-y-Dispositivos-Moviles-pt) · [Italiano](Integracion-en-Router-y-Dispositivos-Moviles-it) · [Polski](Integracion-en-Router-y-Dispositivos-Moviles-pl) · [Русский](Integracion-en-Router-y-Dispositivos-Moviles-ru) · [中文](Integracion-en-Router-y-Dispositivos-Moviles-zh) · [العربية](Integracion-en-Router-y-Dispositivos-Moviles-ar) · [Ελληνικά](Integracion-en-Router-y-Dispositivos-Moviles-el) · [Svenska](Integracion-en-Router-y-Dispositivos-Moviles-sv)

> **Actualizado v2.2.10 (2026-12-18): Documentação** alinhada com v2.2.10 (instalador verificado, 12 idiomas e guia de solução de problemas atualizado). [Línguas](Idiomas-pt) [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


Mesmo que a fortaleza esteja instalada com sua equipe principal do Windows 11 (`192.168.1.50`), você pode estender sua proteção perimetral, Tor e Sentinel AI túnel para **todos os dispositivos de sua casa ou pequeno escritório** (smartphones Android / iOS, Smart TVs, consoles de jogos de vídeo e dispositivos IoT).

---

## 🏠 1. Configuração do nível do roteador (Rede inteira)

Ao configurar o IP da máquina onde a fortaleza reside como o servidor DNS primário no servidor DHCP do roteador, qualquer dispositivo que se conecte à rede Wi-Fi ou Ethernet herdará automaticamente proteção sem instalar software adicional.

### Passos gerais:
1. Acesse a interface web do seu roteador (geralmente `http://192.168.1.1` ou gateway da rede local).
2. Para o **Local Network Setup Section (LAN)**>**DHCP** Server.
3. Localiza servidores **DNS**:
   * **DNS Primário:** Digite o endereço IP local do seu computador com a fortaleza (exemplo: `192.168.1.50`).
   * **DNS Secundário:** **DIJALO EM BLANCO** ou colocar o mesmo IP (`192.168.1.50`).
   > [!CAUTION]
   > **Nunca introduza um DNS público secundário (como 8.8.8.8 ou 1.1.1.1)**. Sistemas operacionais modernos enviam perguntas para ambos os servidores simultaneamente ou alternativamente, levando a algumas de suas perguntas vazando do túnel Tor sem proteção ou filtragem.
4. Salvar as alterações e redefinir o roteador para renovar as concessões (*DHCP arrenda*).

---

## 🔒 2. Anti-bypass no Router (Firewall Avançado)

Muitos dispositivos IoT (como o Google Chromecast, Samsung / LG Smart TV ou Roku) fixam endereços DNS codificados em seu firmware (como `8.8.8.8` ou `8.8.4.4`), ignorando opções de servidor DHCP.

Se você estiver usando um roteador avançado (**OpenWt**,**pfSense**,**OPNsense**,**MikroTik**ou firmware**Assuchrt-Merlin**), você pode forçar o roteamento por meio de regras de firewall:

### Artigo 1.o Porto 53 (NAT Port Forwarding)
Capturar qualquer pedido DNS que tenta sair para a Internet e enviá-los de volta para AdGuard Home:
* **Protocolo:** UDP e TCP
* **Porto de origem:** Qualquer porta
* **Porto de Destino:** `53`
* **Redirection Destination:** `192.168.1.50:53`

> [!TIP]
> Se você tiver sido ativado **Snort 2.9.x IDS** (`scripts/setup-snort.ps1`), DNS (`SID 1000050` – `1000051`) e descoberta (`SID 1000060` – `1000062`) imediatamente detecta dispositivos IoT que procuram consultar servidores DNS externos (`8.8.8.8`) ou anunciar `mDNS` / `LLMNR` rede local.

### Regra 2: Expandir DNS (DoT)
Impede dispositivos usando DoT na porta 853 para pular filtros locais:
* **Acção:** `REJECT` ou `DROP`
* **Protocolo:** TCP
* **Porto de Destino:** `853`

---

## 📱 3. Configuração dos Dispositivos Móveis

### Android (ligado à rede Wi-Fi local)
1. Aceda a **Definições** > **Rede e Internet** > **Wi-Fi**.
2. Prima sem soltar a sua rede Wi-Fi e selecione **Modificar rede** (ou o ícone de engrenagem).
3. Expanda **Opções avançadas** > **Definições de IP** > Altere de *DHCP* para **Estático**.
4. Introduza:
   * **DNS 1:** `192.168.1.50` (IP do seu servidor AdGuard Home).
   * **DNS 2:** `192.168.1.50`.

### Apple iOS / iPadOS
1. Aceda a **Definições** > **Wi-Fi**.
2. Toque no botão de informação **(i)** junto à sua rede Wi-Fi ligada.
3. Deslize para baixo e selecione **Configurar DNS** > Mude para **Manual**.
4. Remova qualquer servidor existente e adicione apenas:
   * `192.168.1.50`

---

## 🌍 4. Proteção Fora de Casa (VPN RoadWarrior com WireGuard / Tailscale)

Para desfrutar da fortaleza (AdGuard Home + Tor) enquanto utiliza dados móveis ou redes Wi-Fi públicas fora da sua casa:

```mermaid
flowchart LR
    Mobile["📱 Telemóvel em 4G/5G / rede Wi-Fi pública"] -->|Túnel encriptado WireGuard/Tailscale| HomeHost["💻 Servidor Fortaleza (192.168.1.50)"]
    HomeHost --> AGH["🛡️ AdGuard Home (porta 53)"]
    AGH --> Tor["🧅 Circuito Tor SOCKS5"]
    Tor --> Internet["🌍 DoH neutro / Unbound"]
```

1. Instale **Tailscale**ou**WireGuard** em sua máquina fortaleza.
2. Configure AdGuard Home para ouvir a interface virtual da VPN (adicionando IP dedicado da Tailscale para `bind_hosts` no `AdGuardHome.yaml`).
3. No aplicativo móvel da Tailscale, selecione a máquina fortaleza como seu **Global Nameserer**e ative**local Override DNS**.
4. **Resultado:** Todo o seu tráfego DNS móvel fora de casa irá viajar cifra para o seu PC e irá sair através da rede Tor através do AdGuard Home.

---
*Updated documentation at v2.2.10 Check [Languages](Idiomas-pt) for the 12 gates and traduzed repository documents.*
