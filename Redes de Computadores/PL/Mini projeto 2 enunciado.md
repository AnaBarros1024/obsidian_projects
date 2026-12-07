# Dúvidas
1. como eh suposto a comunicação de VLANs funcionar?
	1. GESTAO tem de conseguir acessar tanto um router quanto outro?
		1. nao sabemos como fazer isso sem overlap de redes de R1 e R2, logo nao vamos fazer :)
	2. UTILIZADORES da sede/filial devem conseguir acessar os UTILIZADORES do outro router?
2. só a sede deve ter servidores? ou então usar 2 servidores um como backup do outro?? ou isso eh mto complicado??
3. "a disponibilização de serviços internos"?? -> pelo menos 1 aka HTTP aka ficha 10
4. "Registar pressupostos e limitações, incluindo limitações do equipamento disponível"???
5. virtualbox onde???
6. VLANs eh para ser com IPv6 tambem??
# Material
material para arranjar para as proximas aulas:
1. 3 cabos de redes
2. extensao
3. 2 PCs com rj45 (ethernet)

software para ter instalado:
1. RouterOS/WinBox;
2. VirtualBox;
3. Ubuntu Server;
4. Wireshark;
5. draw.io

usar microtik:
1. colocar reset com caneta
2. ligar alimentacao
3. quando piscar (USR) 1 vez -> pode tirar a caneta

como remover ip address pelo winbox:
```
/ip address remove numbers=1
```

# Enunciado
inclui uso de IA
![[Pasted image 20261124230316.png]]
## 1. Enquadramento e desafio
empresa com:
1. sede/acesso a internet - MikroTik R1
2. segunda instalação/filial - MikroTik R2

para modernizar pretende-se manter/implementar:
1. ligação entre as duas instalações,
2. o acesso à Internet,
3. a disponibilização de serviços internos
4. (segurança) a separação segura dos diferentes tipos de utilizadores e equipamentos

demonstrar, através de testes e evidências, que a infraestrutura responde às necessidades identificadas. -> aka prints
## 2. Objetivos de aprendizagem
1. identificar requisitos:
	1. funcionais,
	2. técnicos
	3. de segurança de uma infraestrutura de redes.
2. justificar (arquitetura que integre duas instalações):
	1. arquitetura lógica
	2. arquitetura física
3. endereçamento:
	1. ipv4
	2. ipv6
	3. segmentação por VLAN
	4. encaminhamento entre redes
4. Configurar serviços essenciais de rede
	1. DHCP
	2. DNS
	3. pelo menos um serviço de aplicação
5. Implementar:
	1. acesso à Internet (default gateways)
	2. [[NAT]] (para o ipv4)
	3. políticas de firewall
6. Configurar e proteger a administração dos equipamentos de rede
	1. passwords
	2. [[SSH]]
	3. disabilitar as interfaces que nao vao ser utilizadas
	4. fazer passive interface com ipv6 para as interfaces dos routers que vão para LAN's dos end users (lembrar qual a ficha que mostra os comandos)
7. Analisar tráfego real com Wireshark (ver funcionamento dos protocolos e as decisões de segurança)
8. executar e interpretar testes
9. resolver problemas de conectividade, encaminhamento, serviços e segurança através de um processo estruturado
	1. ping
	2. tracert
10. Explicar, modificar e adaptar individualmente qualquer componente relevante da arquitetura (defesa oral)

## 3. Cenário e requisitos da organização
mesma cena que o ponto 2 ig

## 4. Metodologia de desenvolvimento
### 4.1. Fase A – Análise do problema e requisitos
1. Identificar as necessidades da empresa e traduzi-las em requisitos verificáveis
	1. ??
2. Identificar utilizadores, equipamentos, serviços e fluxos de comunicação necessários
	1. utilizadores: admin de sistema (VLAN GESTAO), funcionario (VLAN UTILIZADORES), serviço? (VLAN SERVIDORES), convidados (VLAN CONVIDADOS/WIFI)
	2. equipamentos: end devices (PCs), servers, switches?, routers (microtiks)
	3. serviços: DHCP, DNS, serviço de aplicação: HTTPS por exemplo, mas pode ser outro/s
	4. fluxos de comunicação: entre routers, entre PCs dentro da mesma VLAN, entre PCs na VLAN de administração (ver ficha 9 ou 10 acho eu)
3. Definir quais as comunicações que devem ser permitidas, restringidas ou bloqueadas
	1. comunicação entre VLANs normais e sem permissao de administrar o [[Router]]
	2. comunicação entre VLAN administrativa e com permissao de administrar o [[Router]]
	3. firewall para bloquear pedidos ao server que nao sejam da empresa
	4. oq mais?? "Nem todas as redes têm obrigatoriamente de existir fisicamente em ambos os routers"
4. Registar pressupostos e limitações, incluindo limitações do equipamento disponível
	1. como assim pressupostos e limitações??

#### mínimos
5- Topologia e segmentação mínimas

![[Pasted image 20261202092215.png]]

7- VLAN e encaminhamento (no RouterOS/MikroTik)
1. Utilizar interfaces access e trunk quando adequado.
2. Implementar uma rede/VLAN de gestão.
3. Configurar o encaminhamento entre redes/VLAN apenas quando autorizado.
4. Garantir a comunicação entre os dois routers e justificar o mecanismo de encaminhamento utilizado.
5. demonstrar como verifica a tabela de encaminhamento. ` ip route print` e `ip address print`

8.1. DHCP
configurados e justificados:
1. network,
2. gateway,
3. pool,
4. DNS
5. leases

8.2. DNS
"A rede deverá possuir acesso a um serviço DNS, utilizando o serviço disponível no MikroTik e/ou um serviço implementado no Ubuntu Server. demonstrar a resolução de nomes e explicar o percurso do pedido."

8.3. Servidor Ubuntu
"Deverá existir pelo menos uma máquina Ubuntu Server, preferencialmente executada no VirtualBox. O servidor deverá disponibilizar pelo menos um serviço de aplicação, por exemplo servidor Web, DNS ou outro serviço aprovado pelos docentes. Deverá possuir endereço previsível/fixo e estar localizado numa rede adequada à sua função."

9- Acesso à Internet e NAT
Configurar:
1. default route
2. DNS nos equipamentos/hosts relevantes (end users prolly)
3. NAT/masquerade quando necessário (para os end users prolly)
Garantir acesso à Internet apenas às redes autorizadas -> firewalls prolly (aka ponto 11)

10- Rede sem fios
pelo menos 1 WLAN SE O EQUIPAMENTO PERMITIR -> se nao permitir eh so anotar no relatorio q n dá pra fazer e mostrar a integração "prevista" no desenho (ficha 10):
1. SSID
2. segurança adequada;
3. autenticação; 
4. associação à rede/VLAN apropriada;
5. separação preferencial da WLAN de convidados relativamente à rede interna.

11.1. Administração dos equipamentos
11.2. Firewall e política de comunicação
12- Wireshark e análise de protocolos
### 4.2. Fase B – Conceção e justificação da arquitetura MEIO Q IGUAL A FASE A mas eh fazer em papel ig
1. Desenhar a topologia física e lógica no draw.io
2. Definir:
	1. as redes/VLAN
	2. plano IPv4/IPv6
	3. o encaminhamento
	4. a localização dos serviços.
3. Definir a política de segurança e os fluxos de comunicação entre redes
	1. firewalls?? ig
4. Comparar, quando pertinente, pelo menos uma alternativa de arquitetura ou configuração e justificar a opção selecionada
	1. VLANs, considerar se nao particionarmos a rede em diferentes VLANs ou nao
	2. NAT -> problemas de conexão direta
5. Identificar riscos, dependências e possíveis pontos únicos de falha
	1. tentar fazer redundância nos routers??
	2. oq mais??

Antes da implementação, o grupo deverá ter uma versão inicial do diagrama, do plano de endereçamento e da política de comunicação. Estes elementos poderão ser atualizados durante o projeto, mas as alterações deverão ser justificadas.
### 4.3. Fase C – Implementação
"A implementação deverá respeitar o desenho aprovado pelo grupo. As diferenças entre o desenho e a solução efetivamente implementada devem ser documentadas."

### 4.4. Fase D – Testes e validação
"Não é suficiente apresentar comandos ou capturas de configuração: é necessário demonstrar o comportamento da rede."?? ou seja, prints no modo simulacao a ver os pacotes a serem encaminhados??

### 4.5. Fase E – Diagnóstico e melhoria
"Registar os problemas relevantes encontrados, as hipóteses consideradas, os testes realizados, a causa identificada e a correção aplicada. O grupo deverá ainda avaliar limitações da solução e propor melhorias realistas."

-> meio que é um seguimento do 4.4. Fase D – Testes e validação

## 16. Elementos a entregar
### 16.1. Relatório técnico
"O relatório deverá ser objetivo e predominantemente técnico, evitando explicações teóricas extensas"

### 16.2. Ficheiros de configuração e evidências
1. Export das configurações dos MikroTik, sem credenciais ou segredos.
2. Ficheiros de configuração relevantes do Ubuntu Server e de outros serviços.
3. Ficheiro editável do diagrama draw.io.
4. Capturas Wireshark selecionadas e, quando solicitado, ficheiros de captura.
5. Ficheiros ou scripts necessários para reproduzir testes relevantes.
6. outros?? ig not