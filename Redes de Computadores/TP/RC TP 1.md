2026-09-21

Number: 1

Status: #todo

Tags: [[RC]] [[TP]]

# Material
ppt apresentacao da UC (tem info sobre o curso cisco extra 1,5 val)
ppt RC_TP_01
# TPC
- [x] ver sobre 1,5 valores extra curso cisco
- [ ] fazer modulos do curso cisco
- [x] rever modelo OSI
- [x] fazer glossario
# Dúvidas
1. diferença entre [[DSL]] e dial-up telephone (slide 22 ppt RC_TP_00)?
	1. os dois sao cabo de cobre com 2 fios, mais simples do que por exemplo ethernet que tem 8 fios de cobre. O que distingue Digital Subscriber Line de dial-up telephone eh a largura de banda: [[DSL]] tem muito mais largura de banda (na ordem dos Mega acho eu) do que dial-up telephone (na ordem dos kilo)
2. router == layer 3 switch?? why
	1. actually eh diferente, da para fazer um switch atuar na layer 3 (aka entre networks distintas) mas só switches mais caros, switches normais mexem so com MAC
# RC TP 1
### pre-lecture
fault tolerance -> redundancy

### lecture
revisao de bases numericas

hex -> [IPv6](IP.md#IPv4%20and%20IPv6) (32 hex values) and [[MAC]]

hextet: Each four hexadecimal character group is referred to as a hextet.

[[PDU]]: protocol data unit

[[IP]]: conectionless relacionado com best effort, media independent (cabos, fibra ou waves)

[[ARP]]: address resolution protocol (entre [[IP]] e [[MAC]], usado para descobrir MACs)
route/end to end: [[IP]]
hop to : [[MAC]]

segment, packet, frame -> binary code over cable/fiber/waves

[[MTU]]: maximum transmission unit
[[TTL]]: time to live

![[Pasted image 20260921114936.png]]

[[NAT]] causes latency and troubleshooting issues.

[IPv6](IP.md#IPv4%20and%20IPv6) improvements over [IPv4](IP.md#IPv4%20and%20IPv6): increased address space obv, simples header (fewer fileds), nao precisa de [[NAT]]

EH: extension headers ([IPv6](IP.md#IPv4%20and%20IPv6) only)

Note: Unlike [IPv4](IP.md#IPv4%20and%20IPv6), routers do not fragment [IPv6](IP.md#IPv4%20and%20IPv6) packets.

[[DGW]]: default gateway

[[DHCP]]: dynamic host configuration protocol

[[SSID]]: service set identifier

On Windows, ```route print``` or ```netstat -r``` to display the PC routing table

0.0.0.0 rota por omissao aka "internet"

[[OSPF]]: open shortest path first

[[EIGRP]]: Enhanced Interior Gateway Routing Protocol

[[RIP]]: routing information protocol

![[Pasted image 20260921121630.png]]

ANDing: The actual process used to identify the network and host portions is called ANDing (as in the bitwise operation AND done with the IP and the mask); example below

![[Pasted image 20260921121907.png]]

[[Unicast]] vs [[Broadcast]] vs [[Multicast]]

acabamos no slide 75 ppt RC_TP_01

### cool stuff
[a whole bunch of application layer protocols](https://www.geeksforgeeks.org/computer-networks/protocols-application-layer/)

[[OSI model]] review (gotta review)
