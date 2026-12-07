2026-10-09

Number: 4

Status: #todo

Tags: [[RC]] [[PL]]

# Material
1. ficha 3 pl
2. https://youtu.be/X9jMFufqMgY?si=TnLnV9MAdDV_vD9I vid sobre magic number
# [[TPC]]
- [ ] do it
# Dúvidas
1. porque a mascara /32 para as interfaces do router?? eh para representar que é uma LAN??
# RC PL 4
internet -> 0.0.0.0 /0 todos os bits de host


porque a mascara /32 para as interfaces do router??
```
R1#show ip route 
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.50.0/24 is variably subnetted, 4 subnets, 3 masks
C       192.168.50.0/26 is directly connected, GigabitEthernet0/0
L       192.168.50.62/32 is directly connected, GigabitEthernet0/0
C       192.168.50.64/27 is directly connected, GigabitEthernet0/1
L       192.168.50.94/32 is directly connected, GigabitEthernet0/1
```

pergunta de teste: como fazer subnetting vlsm
para praticar: https://vlsmcalc.vercel.app