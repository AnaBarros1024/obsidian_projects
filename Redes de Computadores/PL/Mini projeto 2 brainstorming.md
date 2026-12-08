links uteis:
1. https://www.drawio.com
2. testando para ver se o sync funciona

servidores:
1. tem de ter endereço fixo -> para DNS funcionar
2. ubuntu server yay com cenas de DNS ("A rede deverá possuir acesso a um serviço DNS, utilizando o serviço disponível no MikroTik e/ou um serviço implementado no Ubuntu Server")

microtiks - routers:
1. VLANs aka segunrança ish + configs de segurança (firewalls ig aka ficha 11)
2. R1 tem acesso a internet aka R2 tem rota estatica (default gateway) para R1
3. ligação entre as duas instalações -> fibra otica bc yes bc good
4. DHCP, DNS, domain para server ubuntu (ficha 10)
5. NAT (ficha 10)
6. SSH para vlan de GESTAO
7. disabilitar as interfaces que nao vao ser utilizadas
8. fazer passive interface com ipv6 para as interfaces dos routers que vão para LAN's dos end users (lembrar qual a ficha que mostra os comandos)
