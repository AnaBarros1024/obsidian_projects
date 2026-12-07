2026-09-18

Number: 1

Status: #baby

Tags: [[RC]] [[PL]]

# Material
setup cisco e ficha 1 e ppt RC_TP_00
# TPC
* learn [packet tracer basics](https://www.netacad.com/catalogs/learn?search=packet+tracer+resources)
* fazer comparação de largura de banda com exemplo real para perceber melhor
* anotar diferentes tipos de IPs que estao no slide 12
# Dúvidas
1. diferença ponto de acesso e router
2. [[CGNAT]]
3. porque que a ligação entre routers eh feita através dos IPs privados 10.0.0.1 e 10.0.0.2 em vez dos IPs publicos (que estao sendo usados nos PCs tambem)?
# RC PL 1
packet tracer 900 eh diferente do 901 e pode dar erros de compatibilidade -> usar sempre o 900

dominio de colisao (delimitado por switch) vs dominio de broadcast (delimitado por router)

cabo lightning macqueen
cabo verde -> cabo de consola -> so para configurar equipamentos
cabo preto linha -> cabo direto/normal -> 2 pontas iguais -> liga equipamentos distintos
cabo preto pontilhado -> cabo cruzado -> pontas distintas -> liga equipamentos iguais

cabo direto e cabo cruzado tem nomes contraintuitivos lol

Ios sistema operativo especifico para o equipamento cisco

modo utilizador> vs modo privilegiado# (aka administrador) vs modo configuracao(config)#

endereço fisico (MAC) gravado no equipamento
endereço logico (IP) privado ou publico

ping e tracert/traceroute

192.168.10.10 /24 -> dos 32 bits, 24 representam a rede
primeiros 3bytes representam rede, 4to byte representa maquina na rede

gateway = router de saida da rede

ctrl + shift + 6 cancelar something

### FICHA 1

```?``` para ver comandos

user EXEC Router> ```disable```
priviledged EXEC Router# ```enable```
configuração global Router(config)# ```configure terminal```
configuração de interface Router(config-if)# ```interface gigabitEthernet 0/0```

ex3 - copy paste
comando ```show ip interface brief```

ir ao desktop - command prompt - ```tracert 192.168.20.10```

192.168.10.1 -> ip publico
10.0.0.1 -> ip privado