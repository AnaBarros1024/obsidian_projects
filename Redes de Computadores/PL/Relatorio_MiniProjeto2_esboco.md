# Mini-Projeto 2 – Planeamento e Implementação de uma Rede Empresarial Segura com MikroTik

**Unidade Curricular:** Redes de Computadores — Licenciatura em Engenharia Informática
**Ano letivo:** 2026/2027
**Estudantes:** Nome 1 (nº) · Nome 2 (nº)
**Data de entrega:** DD/MM/AAAA

---

## 1. Introdução e descrição do cenário
> Máx. 1/2 página. Empresa fictícia, sede (R1) e filial (R2), objetivo do projeto, equipamento usado (modelos dos routers, versão RouterOS, VirtualBox, Ubuntu Server X.Y).

## 2. Requisitos
### 2.1 Requisitos funcionais
| ID | Requisito | Verificável como? |
|----|-----------|-------------------|
| RF1 | Ligação entre sede e filial | ping/traceroute R1↔R2 |
| RF2 | DHCP na rede de utilizadores | novo host recebe IP/GW/DNS |
| RF3 | DNS interno | `nslookup www.empresa.local` |
| RF4 | Serviço web no Ubuntu | `curl` / browser |
| RF5 | Internet só para redes autorizadas | teste por VLAN |
| RF6 | WLAN de convidados | associação + isolamento |

### 2.2 Requisitos de segurança
| ID | Requisito | Verificável como? |
|----|-----------|-------------------|
| RS1 | Administração só a partir da GESTÃO | tentativa SSH/WinBox de outra VLAN |
| RS2 | Convidados sem acesso a redes internas | ping/ssh bloqueados |
| RS3 | Utilizadores só acedem a HTTP/HTTPS do servidor | portas testadas |
| RS4 | Serviços desnecessários desativados | `/ip service print` |
| RS5 | Respostas a ligações legítimas permitidas | regra established/related |

### 2.3 Pressupostos e limitações
- (ex.: sem switch gerível, VLANs transportadas por …)
- (ex.: ISP sem IPv6 global → uso de ULA, sem NAT66)
- (ex.: limitações de wireless do modelo)

## 3. Arquitetura
### 3.1 Diagrama físico e lógico
![Topologia](diagramas/topologia.png)
*Ficheiro editável: `diagramas/topologia.drawio`*

### 3.2 Justificação das decisões
| Decisão | Opção escolhida | Alternativa considerada | Porquê |
|---------|-----------------|-------------------------|--------|
| Ligação R1–R2 | /30 routed | trunk VLAN | |
| Encaminhamento | rotas estáticas | OSPF | |
| DNS | MikroTik (cache + estáticos) | bind9 no Ubuntu | |
| Isolamento de convidados | firewall em R2 (e R1) | só em R1 | |
| Segurança WLAN | WPA2/WPA3-PSK | aberta + portal | |

### 3.3 Riscos e pontos únicos de falha
- R1 é ponto único de falha para Internet, DNS e servidores.
- Link R1–R2 único.
- (…)

## 4. Plano de endereçamento IPv4/IPv6
| Equipamento/Rede | Interface | VLAN | IPv4 | Prefixo IPv4 | IPv6 | Prefixo IPv6 |
|------------------|-----------|------|------|--------------|------|--------------|
| R1 – GESTÃO | vlan10-gestao | 10 | 10.10.10.1 | /24 | fd12:3456:789a:10::1 | /64 |
| R1 – SERVIDORES | vlan30-servidores | 30 | 10.10.30.1 | /24 | fd12:3456:789a:30::1 | /64 |
| R1 – Link R2 | ether2 | – | 10.10.100.1 | /30 | fd12:3456:789a:100::1 | /64 |
| R2 – Link R1 | ether2 | – | 10.10.100.2 | /30 | fd12:3456:789a:100::2 | /64 |
| R2 – UTILIZADORES | vlan20-users | 20 | 10.10.20.1 | /24 | fd12:3456:789a:20::1 | /64 |
| R2 – CONVIDADOS | vlan40-guests | 40 | 10.10.40.1 | /24 | fd12:3456:789a:40::1 | /64 |
| Ubuntu Server | enp0s3 | 30 | 10.10.30.10 | /24 | fd12:3456:789a:30::10 | /64 |

**Justificação:** dimensão das sub-redes (/24 vs /26), endereços reservados (.1 gateway, .2–.9 infraestrutura, .10–.99 servidores/estáticos, .100–.200 pool DHCP), terceiro octeto = nº da VLAN.

## 5. VLAN e políticas de comunicação
### 5.1 VLAN
| VLAN | Nome | Finalidade | Router | Portas (access/trunk) |
|------|------|------------|--------|-----------------------|

### 5.2 Matriz de comunicação (origem → destino)
| Origem \ Destino | GESTÃO | UTILIZADORES | SERVIDORES | CONVIDADOS | Internet | Routers (input) |
|------------------|--------|--------------|------------|------------|----------|-----------------|
| GESTÃO | – | ✔ | ✔ | ✔ | ✔/✘ | SSH/WinBox |
| UTILIZADORES | ✘ | – | HTTP/HTTPS/ICMP | ✘ | ✔ | DNS, ICMP |
| SERVIDORES | ✘ | só resposta | – | ✘ | ✘/atualizações | ✘ |
| CONVIDADOS | ✘ | ✘ | ✘ | – | ✔ | DNS |

## 6. Serviços implementados
| Serviço | Onde | Configuração principal | Justificação |
|---------|------|------------------------|--------------|
| DHCP utilizadores | R2 | pool, gateway, DNS, lease | |
| DHCP convidados | R2 | | |
| DNS | R1/R2 (e/ou Ubuntu) | cache + registos estáticos | |
| Web (nginx/apache) | Ubuntu | IP fixo, portas 80/443 | |
| WLAN convidados | R2 | SSID, WPA2/3, VLAN 40 | |

## 7. Encaminhamento e NAT
- Tabelas de rotas IPv4/IPv6 (`/ip route print`, `/ipv6 route print`).
- **Percurso de um pacote** (ex.: PC utilizador → servidor web): ARP → gateway R2 → rota estática → R1 → VLAN 30 → servidor; indicar TTL e MACs em cada salto.
- NAT: regra masquerade em R1; diferença privado/público; evidência da tradução (`/ip firewall connection print`).

## 8. Segurança
### 8.1 Administração
Utilizadores, serviços ativos/desativados, restrição por endereço, SSH strong-crypto.

### 8.2 Firewall
| # | Chain | Regra | Finalidade | Posição/ordem (porquê aqui) |
|---|-------|-------|------------|------------------------------|
| 1 | input | accept established,related | respostas legítimas | primeiro: mais frequente |
| 2 | input | drop invalid | | |
| … | | | | |

Explicação da ordem (de cima para baixo, primeira correspondência vence; específicas antes de gerais; `drop all` no fim).

## 9. Matriz de testes e validação
| ID | Requisito | Procedimento | Resultado esperado | Resultado observado | Evidência |
|----|-----------|--------------|--------------------|---------------------|-----------|
| T1 | Router↔Router | `ping 10.10.100.2` de R1 | Resposta | | fig. X |
| T2 | DHCP | Ligar novo PC | IP 10.10.20.x, GW, DNS, lease | | fig. X |
| T3 | DNS | `nslookup www.empresa.local` | 10.10.30.10 | | fig. X |
| T4 | Servidor | `curl http://www.empresa.local` | HTTP 200 | | fig. X |
| T5 | NAT | `ping 1.1.1.1` de PC utilizador | Resposta + conn. em `/ip firewall connection` | | fig. X |
| T6 | Firewall | Convidado → `ping 10.10.10.1` | Bloqueado (contador da regra sobe) | | fig. X |
| T7 | Admin | SSH ao router a partir de UTILIZADORES | Timeout | | fig. X |
| T8 | IPv6 | `ping6` entre utilizadores e servidor | Resposta | | fig. X |
| T9 | WLAN | Associar telemóvel ao SSID convidados | IP 10.10.40.x, sem acesso a internos | | fig. X |

## 10. Análise de tráfego com Wireshark
Para cada captura: **contexto · filtro · campos relevantes · conclusão**.

| Captura | Filtro | Campos a destacar | Conclusão |
|---------|--------|-------------------|-----------|
| ARP | `arp` | who-has/is-at, MACs | resolução gateway |
| ICMP | `icmp` | type 8/0, TTL | |
| DHCP | `bootp` / `dhcp` | DORA, opção 3, 6, 51 | |
| DNS | `dns` | query/response, ID | |
| TCP | `tcp.flags.syn==1` | 3-way handshake | |
| HTTP vs HTTPS | `http` / `tls` | conteúdo legível vs cifrado | decisão de usar HTTPS |
| Telnet/HTTP vs SSH | `ssh` | cifrado | decisão de usar SSH |

## 11. Problemas encontrados e diagnóstico
| # | Sintoma | Hipóteses | Testes realizados | Causa | Correção |
|---|---------|-----------|-------------------|-------|----------|

## 12. Limitações e melhorias
- (VRRP / 2.º link para redundância, OSPF, RADIUS/WPA-Enterprise, syslog, backups automáticos, VPN site-to-site, IPv6 global, HTTPS com CA interna, …)

## 13. Registo crítico da utilização de IA
**Ferramentas usadas:** (nome/versão) · **Tarefas:** (ex.: rascunho de regras de firewall, revisão do plano de endereçamento)

| Exemplo | Sugestão da IA | Decisão (aceite/adaptada/rejeitada) | Como foi validada |
|---------|----------------|--------------------------------------|-------------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

> Nenhuma credencial/password foi introduzida em ferramentas externas.

## 14. Conclusão
Resumo do que foi alcançado, cumprimento dos 15 critérios de aceitação, lições aprendidas.

## Anexos
- A. Export R1 e R2 (`/export hide-sensitive file=R1`)
- B. Configuração Ubuntu (netplan, nginx/dnsmasq)
- C. Ficheiro `.drawio`
- D. Capturas `.pcapng`
- E. Scripts de teste
