### Topologia
configuração dos routers que quisermos
trianguluzinho para haver redundancia no caso de falha de uma interface
### Subnets IPv4
10.x.0.0
x = numero de grupo aka 16
10.16.0.0
mascara = maior mascara possivel (em questao numerica, nao em numero de hosts) para cumprir com todas as nedessidades de endereçamento
big ahh mascara eh /24 para toodas as subnets
### Subnets IPv6
mascara /64
2001:0db8:0016::/64

subnets: 2001:0db8:0016:0000::/64 primeira subnet
2001:0db8:0016:0006::/64 setima subnet

ver se a norma de endereçamento de routers esta bem no ipv6 -> aka em LANs de routers o endereço eh o numero do router e em LANs com PCs o endereço eh o ff
### Tabela de endereçamento
ngl dunno what that is, lowkey so tipo quais end vaos para as interfaces dos routers e quais ends vao para os PCs??
### Descrição encaminhamento
### Prints das evidências do pck tracer aka ponto 8
- [x] conectividade hosts na mesma LAN
- [x] conectividade host e DG
- [x] conectividade IPv4 entre todas as LANs
- [x] conectividade IPv6 entre todas as LANs
- [x] conectividade com o servidor
      tem de se fazer algo de diferente de conectividade para um host normal??
- [x] verificacao das tabelas de encaminhamento
      show ip route
      show ipv6 route
- [x] verificacao percurso com tracert
      so para ipv4 ou para ipv6 tambem??
- [x] teste perante falha de um router
- [x] fazer RIPv2 network para as subredes dos routers
- [ ] default route info?? SIM
### Duvidas
- [x] usar vlan (de switch) para poder fazer routers em triangulo?
      nao
- [x] service password-encryption eh suporto ativar? e meter passee na console e nas vty lines?? SIM
- [x] temos de colocar um banner motd para avisar sobre acesso nao autorizado?
- [x] rotas para 172.x.x.x como apagar das routing tables??
      eh so colocar o 'no' antes e repetir o comando
- [ ] temos de saber explicar o porque da ligacao com a interface extra (modular)? NAO
- [ ] podemos ter problemas com half duplex e full duplex entre routers e switches?? (problema da anto) NAO
- [ ] precisamos criar um cenario? por exemplo, dizer que fizemos uma solução de conectividade entre empresas?? SIM
- [x] prefixo das subnets eh /48 certo?? usamos 16bits para dividir em subnets
- [x] quantas prints sao suficientes para provar conectividade entre as LANs??
- [x] conectividade com o servidor
      tem de se fazer algo de diferente de conectividade para um host normal??
- [x] teste perante falha eh so para o IPv4 correto? pois IPv6 tem rotas estaticas apenas
- [x] verificacao percurso com tracert
      so para ipv4 ou para ipv6 tambem??
- [x] mater os cabinhos azuis ou nao??
- [x] rip com network 10.0.0.0 ta certo????
- [x] router R3 tem/pode saber sobre a rota entre R1 e R2 SIM
- [ ] default route?? IPv4 e IPv6?? SIM
- [ ] redistribute NAO FAZ SENTIDO USAR