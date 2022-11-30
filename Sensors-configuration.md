## 3.5.1 Cisco routers

### Cisco netflow v5
```
!
ip flow-cache timeout active 1
ip flow-export source Loopback0
ip flow-export version 5
ip flow-export destination xxx.xxx.xxx.xxx 9998
!
interface GigabitEthernet0/x
 ip flow ingress
 ip flow egress
!
```

### Cisco netflow v9
```
!
ip flow-cache timeout active 1
ip flow-export source Loopback0
ip flow-export version 9
ip flow-export destination xxx.xxx.xxx.xxx 9998
!
interface GigabitEthernet0/x
 ip flow ingress
 ip flow egress
!
```
### Cisco netflow v9 flexible
```
!
flow record ipv4flow
 match ipv4 source address
 match ipv4 destination address
 match ipv4 protocol
 collect timestamp sys-uptime first
 collect timestamp sys-uptime last
 collect routing next-hop address ipv4
 collect interface input snmp
 collect interface output snmp
 collect counter bytes
 collect counter packets
 collect transport source-port
 collect transport destination-port
 collect transport tcp flags
 collect ipv4 tos
 collect routing source as
 collect routing destination as
 collect ipv4 source mask
 collect ipv4 destination mask
!
flow exporter ipv4exp1
 destination xxx.xxx.xxx.xxx
 source Loopback0
 transport udp 9998
!
flow monitor ipv4mon
 exporter ipv4exp1
 cache timeout active 60
 record ipv4flow
!
sampler ipv4sampler
 mode random 1 out-of 100
!
interface GigabitEthernet0/x
 ip flow monitor ipv4mon sampler ipv4sampler input
 ip flow monitor ipv4mon sampler ipv4sampler output
!
```
*Note: This is the example with using sampling rate! Don't forget to apply same rate in the web-interface->v9templates tab!*

## 3.5.2 Juniper jflow v5
```
set forwarding-options sampling input rate 100
set forwarding-options sampling family inet output flow-server 10.10.10.10 port 9998
set forwarding-options sampling family inet output flow-server 10.10.10.10 source-address 20.20.20.20
set interfaces reth2 unit 0 family inet sampling input
set interfaces reth2 unit 0 family inet sampling output
set interfaces ge-0/0/3 unit 0 family inet sampling input
set interfaces ge-0/0/3 unit 0 family inet sampling output
set interfaces ge-0/0/5 unit 0 family inet sampling input
set interfaces ge-0/0/5 unit 0 family inet sampling output
```
*Instead of Cisco routers you have to set sampling input/output on all interfaces.
Also there are problems with sending OIF information because of internal routing engine mechanic in juniper routers. So it's better do not use OIF filters on dashboard.*
