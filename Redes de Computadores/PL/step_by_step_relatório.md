Vou criar primeiro o esboço do relatório em Markdown e depois explico as etapas.

O esboço do relatório está em **Relatorio_MiniProjeto2_esboco.md**, com as 14 secções pedidas no enunciado e tabelas por preencher. Abaixo está o guia de implementação.

Os comandos são para **RouterOS v7**. Confirmem a versão com `/system package print` e adaptem os nomes das portas ao vosso modelo. O enunciado (secção 15) obriga a validar tudo antes de aplicar, por isso usem isto como base e testem cada passo.

---

## Arquitetura que proponho

| Rede | VLAN | IPv4 | IPv6 (ULA) | Router |
|---|---|---|---|---|
| GESTÃO | 10 | 10.10.10.0/24 | fd12:3456:789a:10::/64 | R1 |
| UTILIZADORES | 20 | 10.10.20.0/24 | …:20::/64 | R2 |
| SERVIDORES | 30 | 10.10.30.0/24 | …:30::/64 | R1 |
| CONVIDADOS/WiFi | 40 | 10.10.40.0/24 | …:40::/64 | R2 |
| Link R1–R2 | – | 10.10.100.0/30 | …:100::/64 | ambos |

R1 fica na sede (Internet, gestão, servidor Ubuntu) e R2 na filial (utilizadores e WiFi de convidados). Assim, o tráfego utilizador→servidor tem de atravessar o link entre routers, o que dá boa matéria para explicar o percurso de um pacote. Escolham o vosso próprio prefixo ULA.

---

## Etapa 0 – Preparação
**O quê:** ler o enunciado, dividir tarefas (mas ambos têm de saber tudo), verificar versão do RouterOS e modelo.
**Porquê:** a defesa é individual, e o docente pode pedir a qualquer um que altere qualquer parte.

```
/system resource print
/system package print
/system identity set name=R1        # R2 no outro
```
Se partirem de uma config antiga: `/system reset-configuration no-defaults=yes skip-backup=yes`. Isto apaga tudo, e perdem o acesso por IP.

**Analogia:** é como ler a planta do prédio antes de pedir o primeiro tijolo.

---

## Etapa 1 – Requisitos e política de comunicação (Fase A)
**O quê:** transformar o texto em requisitos testáveis (RF1…, RS1…) e preencher a matriz "quem fala com quem".
**Porquê:** as regras de firewall são a tradução direta desta matriz; sem ela, as regras ficam arbitrárias.

Política sugerida:
- GESTÃO acede a tudo (administração).
- UTILIZADORES acedem ao servidor só por HTTP/HTTPS/ICMP, não à GESTÃO, e saem para a Internet.
- CONVIDADOS só têm Internet.
- SERVIDORES só respondem (não iniciam ligações para dentro).

---

## Etapa 2 – Desenho e endereçamento (Fase B)
**O quê:** diagrama no draw.io (físico e lógico) e tabela de endereçamento (já preenchida acima e no ficheiro).
**Porquê:** o enunciado exige uma versão inicial *antes* de configurar.

Decisões a comparar no relatório:

| Decisão | Opção A | Opção B |
|---|---|---|
| **Link R1–R2** | **/30 routed** (+) simples, sem broadcast entre sites, fácil de depurar (−) gasta uma porta | Trunk VLAN (+) estende VLANs entre sites (−) mais complexo, domínio L2 único |
| **Encaminhamento** | **Estático** (+) previsível, fácil de explicar (−) manual, não se adapta a falhas | OSPF (+) automático (−) overkill para 2 routers |
| **IPv6** | **ULA fd00::/8** (+) funciona sem ISP (−) sem Internet IPv6 e sem NAT66 | GUA do ISP (+) Internet real (−) depende do ISP, exige firewall IPv6 sério |

**Analogia:** o plano de endereçamento é a numeração de um bairro. Terceiro octeto = número da VLAN, para saberes a função só de olhar.

---

## Etapa 3 – Ligações físicas
- R1 `ether1` → Internet (WAN)
- R1 `ether2` ↔ R2 `ether2` (link /30)
- R1 `ether3` → PC de administração (VLAN 10)
- R1 `ether4` → PC que corre o VirtualBox com o Ubuntu (VLAN 30, adaptador em **Bridge**)
- R2 `ether3` → PC utilizador (VLAN 20)
- R2 `wifi1`/`wlan1` → convidados (VLAN 40)

**Dica:** configurem sempre a partir de uma porta que **não** vai entrar no bridge com VLAN filtering, ou usem **Safe Mode** (Ctrl+X no terminal, ou botão no WinBox). Se algo correr mal, o router reverte sozinho em vez de ficarem trancados fora.

---

## Etapa 4 – VLANs (bridge VLAN filtering)
**O quê:** criar um bridge, atribuir portas às VLANs e criar interfaces VLAN para o router ter IP em cada uma.
**Porquê:** é assim que se segmenta a rede, e o router passa a ser o gateway de cada VLAN.

**R1:**
```
/interface bridge add name=bridge1 vlan-filtering=no
/interface bridge port add bridge=bridge1 interface=ether3 pvid=10
/interface bridge port add bridge=bridge1 interface=ether4 pvid=30
/interface bridge vlan add bridge=bridge1 vlan-ids=10 tagged=bridge1 untagged=ether3
/interface bridge vlan add bridge=bridge1 vlan-ids=30 tagged=bridge1 untagged=ether4
/interface vlan add name=vlan10-gestao interface=bridge1 vlan-id=10
/interface vlan add name=vlan30-servidores interface=bridge1 vlan-id=30
/interface bridge set bridge1 vlan-filtering=yes     # SEMPRE o último passo
```
**R2** (mesma lógica):
```
/interface bridge add name=bridge1 vlan-filtering=no
/interface bridge port add bridge=bridge1 interface=ether3 pvid=20
/interface bridge vlan add bridge=bridge1 vlan-ids=20 tagged=bridge1 untagged=ether3
/interface bridge vlan add bridge=bridge1 vlan-ids=40 tagged=bridge1      # WiFi entra tagged (etapa 9)
/interface vlan add name=vlan20-users interface=bridge1 vlan-id=20
/interface vlan add name=vlan40-guests interface=bridge1 vlan-id=40
/interface bridge set bridge1 vlan-filtering=yes
```

**Comparação de abordagens:**

| | Bridge VLAN filtering (recomendado) | Uma interface física por rede |
|---|---|---|
| Prós | Escala, é o método atual, usa hardware offload | Muito simples |
| Contras | Mais fácil de errar e ficar sem acesso | Gasta portas, não permite trunks |

**Analogia:** o bridge é um prédio, cada VLAN é um andar, e a porta *access* é uma chave que só abre um andar. O *trunk* é o elevador que serve vários.

---

## Etapa 5 – Endereços IP e IPv4/IPv6
**O quê:** IP em cada interface VLAN e no link.
**Porquê:** o router só encaminha entre redes onde tem um IP.

**R1:**
```
/ip address add address=10.10.10.1/24 interface=vlan10-gestao
/ip address add address=10.10.30.1/24 interface=vlan30-servidores
/ip address add address=10.10.100.1/30 interface=ether2
/ipv6 address add address=fd12:3456:789a:10::1/64 interface=vlan10-gestao advertise=yes
/ipv6 address add address=fd12:3456:789a:30::1/64 interface=vlan30-servidores advertise=yes
/ipv6 address add address=fd12:3456:789a:100::1/64 interface=ether2 advertise=no
/ip dhcp-client add interface=ether1 add-default-route=yes     # WAN, se o ISP der DHCP
```
**R2:**
```
/ip address add address=10.10.20.1/24 interface=vlan20-users
/ip address add address=10.10.40.1/24 interface=vlan40-guests
/ip address add address=10.10.100.2/30 interface=ether2
/ipv6 address add address=fd12:3456:789a:20::1/64 interface=vlan20-users advertise=yes
/ipv6 address add address=fd12:3456:789a:40::1/64 interface=vlan40-guests advertise=yes
/ipv6 address add address=fd12:3456:789a:100::2/64 interface=ether2 advertise=no
```
Os hosts IPv6 configuram-se por SLAAC (`advertise=yes` envia Router Advertisements).

---

## Etapa 6 – Encaminhamento entre routers
**O quê:** cada router tem de saber chegar às redes do outro, e R2 usa R1 como saída.
**Porquê:** sem rotas, o pacote chega ao router e é descartado ("não sei para onde ir").

**R1:**
```
/ip route add dst-address=10.10.20.0/24 gateway=10.10.100.2
/ip route add dst-address=10.10.40.0/24 gateway=10.10.100.2
/ipv6 route add dst-address=fd12:3456:789a:20::/64 gateway=fd12:3456:789a:100::2
/ipv6 route add dst-address=fd12:3456:789a:40::/64 gateway=fd12:3456:789a:100::2
```
**R2:**
```
/ip route add dst-address=0.0.0.0/0 gateway=10.10.100.1
/ipv6 route add dst-address=::/0 gateway=fd12:3456:789a:100::1
```
**Verificação (pedida no enunciado):**
```
/ip route print
/ipv6 route print
/tool traceroute 10.10.30.10
```
**Analogia:** a tabela de rotas é a sinalização das estradas. A rota por omissão é o "todas as outras direções" (a placa que diz "autoestrada").

---

## Etapa 7 – NAT e acesso à Internet
**O quê:** masquerade apenas em R1, na saída WAN.
**Porquê:** os IPs 10.x são privados e não circulam na Internet. O NAT troca-os pelo IP público do R1 e guarda a correspondência para devolver as respostas.

```
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade comment="NAT saida internet"
/ip dns set servers=1.1.1.1,9.9.9.9 allow-remote-requests=yes     # em R1
```
Evidência: `/ip firewall connection print where dst-address~"1.1.1.1"`, que mostra os endereços original e traduzido.

**Analogia:** o NAT é a receção de um hotel. Os quartos (IPs privados) têm extensões internas, e para o exterior só existe um número de telefone (IP público). A receção sabe quem fez cada chamada.

Limitação a registar: em IPv6 com ULA não há NAT nem Internet IPv6. Se o ISP der prefixo global, aplica-se `/ipv6 dhcp-client`.

---

## Etapa 8 – DHCP e DNS
**DHCP em R2 (utilizadores):**
```
/ip pool add name=pool-users ranges=10.10.20.100-10.10.20.200
/ip dhcp-server add name=dhcp-users interface=vlan20-users address-pool=pool-users lease-time=1h disabled=no
/ip dhcp-server network add address=10.10.20.0/24 gateway=10.10.20.1 dns-server=10.10.20.1 domain=empresa.local
# convidados
/ip pool add name=pool-guests ranges=10.10.40.100-10.10.40.200
/ip dhcp-server add name=dhcp-guests interface=vlan40-guests address-pool=pool-guests lease-time=30m disabled=no
/ip dhcp-server network add address=10.10.40.0/24 gateway=10.10.40.1 dns-server=10.10.40.1
# lease fixa de exemplo (útil para a defesa)
/ip dhcp-server lease add address=10.10.20.50 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-users
```
A justificação do pool é deixar `.2–.99` livre para endereços fixos (infraestrutura e impressoras).

**DNS:**
```
# R2: faz cache e reencaminha para R1
/ip dns set servers=10.10.100.1 allow-remote-requests=yes
# R1: registos internos
/ip dns static add name=www.empresa.local address=10.10.30.10
/ip dns static add name=r1.empresa.local address=10.10.10.1
```
Percurso do pedido: PC → R2 (cache) → R1 (estático ou 1.1.1.1) → resposta.

| | DNS no MikroTik | DNS no Ubuntu (bind9/dnsmasq) |
|---|---|---|
| Prós | Zero instalação, rápido de configurar | Mais realista, zonas completas, dá um 2.º serviço |
| Contras | Poucas funcionalidades | Mais trabalho e mais regras de firewall |

Podem combinar os dois: dnsmasq no Ubuntu para `empresa.local` e o MikroTik como forwarder.

**Analogia:** o DHCP é a receção a atribuir quartos temporários. O DNS é a lista telefónica: nome → número.

---

## Etapa 9 – Servidor Ubuntu e WiFi
**Ubuntu** (`/etc/netplan/00-static.yaml`, depois `sudo netplan apply`):
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses: [10.10.30.10/24, "fd12:3456:789a:30::10/64"]
      routes:
        - to: default
          via: 10.10.30.1
        - to: "::/0"
          via: "fd12:3456:789a:30::1"
      nameservers:
        addresses: [10.10.30.1]
```
```
sudo apt install nginx -y && systemctl status nginx
```
Para comparar protocolos no Wireshark, ativem também HTTPS (certificado autoassinado) além de HTTP.

**WiFi convidados** (RouterOS ≥7.13 com pacote `wifi`; se o vosso modelo usar `/interface wireless`, a sintaxe é outra, por isso confirmem):
```
/interface wifi security add name=sec-guest authentication-types=wpa2-psk,wpa3-psk passphrase="PASS_FORTE_AQUI"
/interface wifi configuration add name=cfg-guest ssid=Empresa-Guest security=sec-guest country=Portugal
/interface wifi set wifi1 configuration=cfg-guest datapath.bridge=bridge1 datapath.vlan-id=40 disabled=no
```
WPA2/WPA3-PSK é suficiente para este contexto. WPA-Enterprise (RADIUS) seria melhor, mas fica como melhoria futura.

---

## Etapa 10 – Segurança: administração e firewall
### 10.1 Administração (em ambos os routers)
```
/user add name=adminX password="PASS_FORTE" group=full
# só depois de testar o novo utilizador:
/user disable admin
/ip service disable telnet,ftp,www,api,api-ssl
/ip service set ssh address=10.10.10.0/24
/ip service set winbox address=10.10.10.0/24
/ip ssh set strong-crypto=yes
/ip neighbor discovery-settings set discover-interface-list=none
/tool mac-server set allowed-interface-list=none
/tool mac-server mac-winbox set allowed-interface-list=none
```
Deixem os `mac-server` para o fim, porque é a vossa rede de salvação se perderem o acesso por IP.

### 10.2 Firewall
**Lógica:** é um segurança que lê a lista de cima para baixo e obedece à primeira regra que corresponde. Por isso, as regras específicas vêm antes das gerais, e o `drop` final fecha tudo.

Primeiro, listas de endereços (reutilizáveis):
```
/ip firewall address-list add list=net-gestao  address=10.10.10.0/24
/ip firewall address-list add list=net-users   address=10.10.20.0/24
/ip firewall address-list add list=net-guests  address=10.10.40.0/24
/ip firewall address-list add list=net-servers address=10.10.30.0/24
```
**R1 – proteger o router (chain input):**
```
/ip firewall filter
add chain=input action=accept connection-state=established,related,untracked comment="respostas legitimas"
add chain=input action=drop connection-state=invalid
add chain=input action=accept protocol=icmp comment="ping"
add chain=input action=accept protocol=udp dst-port=53 src-address=10.10.100.2 comment="DNS vindo de R2"
add chain=input action=accept protocol=tcp dst-port=22,8291 src-address-list=net-gestao comment="admin so da GESTAO"
add chain=input action=drop comment="bloquear tudo o resto"
```
**R2 – tráfego que atravessa (chain forward), onde os convidados entram primeiro:**
```
add chain=forward action=accept connection-state=established,related
add chain=forward action=drop connection-state=invalid
add chain=forward action=drop src-address-list=net-guests dst-address=10.10.0.0/16 comment="convidados sem acesso interno"
add chain=forward action=accept src-address-list=net-users dst-address=10.10.30.10 protocol=tcp dst-port=80,443 comment="users -> web"
add chain=forward action=accept src-address-list=net-users dst-address=10.10.30.10 protocol=icmp
add chain=forward action=drop src-address-list=net-users dst-address=10.10.0.0/16 comment="users sem outras redes internas"
add chain=forward action=accept out-interface=ether2 src-address-list=net-users comment="users -> Internet"
add chain=forward action=accept out-interface=ether2 src-address-list=net-guests comment="guests -> Internet"
add chain=forward action=drop comment="default deny"
```
Em R2, o `input` é análogo ao de R1, com DNS permitido a partir de `net-users` e `net-guests`. Em R1, repliquem uma `forward` equivalente como defesa em profundidade. Isto é o que o enunciado pede em "impedir a administração a partir de redes não autorizadas".

**Importante:** como não há NAT66, o IPv6 está exposto se não houver firewall. Espelhem as regras em `/ipv6 firewall filter` (aceitar `icmpv6`, que o ND/SLAAC precisa, e estabelecidas, e depois `drop`).

| Onde bloquear convidados | Só em R1 | R2 (e R1) |
|---|---|---|
| Prós | Gestão centralizada | Corta o tráfego na origem e é defesa em profundidade |
| Contras | O tráfego atravessa o link antes de ser bloqueado | Regras duplicadas |

---

## Etapa 11 – Wireshark
Capturem sempre com um objetivo (a captura tem de provar um teste):

| Protocolo | Como gerar | Filtro | Ver |
|---|---|---|---|
| ARP | limpar cache e fazer ping ao gateway | `arp` | who-has / is-at |
| ICMP | `ping`, `traceroute` | `icmp` | type 8/0, TTL |
| DHCP | `dhclient -r && dhclient` | `bootp` | Discover/Offer/Request/Ack |
| DNS | `nslookup www.empresa.local` | `dns` | query/response |
| TCP | abrir página web | `tcp.flags.syn==1` | handshake de 3 vias |
| HTTP vs HTTPS | `curl` a :80 e :443 | `http` / `tls` | texto legível vs cifrado |
| SSH | ligar ao router | `ssh` | tudo cifrado |

A comparação **HTTP (legível) vs HTTPS/SSH (cifrado)** liga diretamente às vossas decisões de segurança.

---

## Etapa 12 – Testes (Fase D)
Para cada requisito: teste → esperado → observado → evidência. A tabela está pronta no ficheiro (T1–T9). Provas importantes são o **bloqueio** (`ping` do convidado ao router falha, e o contador da regra sobe em `/ip firewall filter print stats`) e o **SSH de uma VLAN não autorizada, que dá timeout**. Testem à medida que avançam, não no fim.

---

## Etapa 13 – Troubleshooting (Fase E e defesa)
Metodologia, de baixo para cima:
1. **Física:** `/interface print` (cabo ligado?)
2. **IP/máscara:** `/ip address print`, `ip a` no host
3. **Gateway e ARP:** `/ip arp print`
4. **Rota:** `/ip route print`, `traceroute`
5. **Firewall:** contadores das regras, ou `action=log` temporário
6. **NAT:** `/ip firewall connection print`
7. **DNS/DHCP:** `nslookup`, `/ip dhcp-server lease print`

Falhas típicas que o docente pode provocar:

| Sintoma | Causa provável |
|---|---|
| Há IP mas não pinga o gateway | VLAN/pvid errada |
| Pinga o gateway mas não a outra rede | rota em falta |
| Chega à Internet por IP mas não por nome | DNS |
| Um PC sai e outro não | regra de firewall ou NAT |
| Não obtém IP | DHCP desativado ou interface errada |

---

## Etapa 14 – Entrega
Exportem as configs com `/export hide-sensitive file=R1` (para não incluir segredos), juntem o `.drawio`, a config do Ubuntu e os `.pcapng`. Na secção de IA do relatório, escolham 2–3 exemplos reais, por exemplo "a IA sugeriu X, eu adaptei porque a versão do RouterOS usa Y". Aconselho a usarem-me (ou outra IA) para gerar rascunhos e depois contestarem as respostas com testes, que é exatamente o que o enunciado avalia.

Se quiserem, posso fazer a seguir a matriz de testes completa preenchida, a versão IPv6 das regras de firewall, ou preparar perguntas de treino para a defesa oral.