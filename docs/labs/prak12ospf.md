# prak12OSPF

[Packet Tracer file](../../labs/routing/ospf-campus/prak12OSPF.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 42 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| Laptop0 | Laptop | Laptop-PT |
| Laptop1 | Laptop | Laptop-PT |
| Laptop2 | Laptop | Laptop-PT |
| Laptop3 | Laptop | Laptop-PT |
| Laptop4 | Laptop | Laptop-PT |
| Laptop5 | Laptop | Laptop-PT |
| Laptop6 | Laptop | Laptop-PT |
| Laptop7 | Laptop | Laptop-PT |
| Laptop8 | Laptop | Laptop-PT |
| Laptop9 | Laptop | Laptop-PT |
| Laptop10 | Laptop | Laptop-PT |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| PC3 | PC | PC-PT |
| PC4 | PC | PC-PT |
| PC5 | PC | PC-PT |
| PC6 | PC | PC-PT |
| PC7 | PC | PC-PT |
| PC8 | PC | PC-PT |
| PC9 | PC | PC-PT |
| PC10 | PC | PC-PT |
| PC11 | PC | PC-PT |
| PC12 | PC | PC-PT |
| PC13 | PC | PC-PT |
| PC14 | PC | PC-PT |
| Printer0 | Printer | Printer-PT |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| R4 | Router | Router-PT |
| R5 | Router | Router-PT |
| R6 | Router | Router-PT |
| R7 | Router | Router-PT |
| R8 | Router | Router-PT |
| Server0 | Server | Server-PT |
| Server1 | Server | Server-PT |
| Switch0 | Switch | 2960-24TT |
| Switch1 | Switch | 2960-24TT |
| Switch2 | Switch | Switch-PT |
| Switch3 | Switch | Switch-PT |
| Switch4 | Switch | Switch-PT |
| Switch5 | Switch | Switch-PT |
| Switch6 | Switch | Switch-PT |
| Switch7 | Switch | Switch-PT |
| Switch8 | Switch | Switch-PT |
| Switch9 | Switch | Switch-PT |
| Switch10 | Switch | 2960-24TT |
| Switch11 | Switch | 2960-24TT |
| Wireless Router0 | Wireless router | Linksys-WRT300N |
| Wireless Router1 | Wireless router | Linksys-WRT300N |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| Laptop8 | FastEthernet0 | Switch3 | FastEthernet2/1 | Copper | Straight-through |
| PC13 | FastEthernet0 | Switch6 | FastEthernet2/1 | Copper | Straight-through |
| PC14 | FastEthernet0 | Switch6 | FastEthernet3/1 | Copper | Straight-through |
| Printer0 | FastEthernet0 | Switch5 | FastEthernet3/1 | Copper | Straight-through |
| R1 | FastEthernet0/0 | Switch9 | FastEthernet0/1 | Copper | Straight-through |
| R1 | Serial2/0 | R2 | Serial2/0 | Serial | — |
| R1 | Serial3/0 | R3 | Serial2/0 | Serial | — |
| R1 | Serial6/0 | R4 | Serial2/0 | Serial | — |
| R2 | FastEthernet0/0 | Switch8 | FastEthernet0/1 | Copper | Straight-through |
| R2 | Serial3/0 | R3 | Serial3/0 | Serial | — |
| R3 | FastEthernet0/0 | Switch6 | FastEthernet0/1 | Copper | Straight-through |
| R3 | FastEthernet1/0 | Switch10 | FastEthernet0/1 | Copper | Straight-through |
| R4 | FastEthernet0/0 | Switch7 | FastEthernet0/1 | Copper | Straight-through |
| R4 | FastEthernet1/0 | Switch11 | FastEthernet0/1 | Copper | Straight-through |
| R4 | Serial3/0 | R2 | Serial6/0 | Serial | — |
| R5 | FastEthernet0/0 | Switch1 | FastEthernet0/1 | Copper | Straight-through |
| R5 | FastEthernet1/0 | Switch3 | FastEthernet0/1 | Copper | Straight-through |
| R5 | Serial2/0 | R1 | Serial7/0 | Serial | — |
| R6 | FastEthernet0/0 | Switch2 | FastEthernet0/1 | Copper | Straight-through |
| R6 | FastEthernet1/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| R6 | Serial2/0 | R1 | Serial8/0 | Serial | — |
| R7 | FastEthernet0/0 | Switch4 | FastEthernet0/1 | Copper | Straight-through |
| R7 | Serial2/0 | R2 | Serial7/0 | Serial | — |
| R8 | FastEthernet0/0 | Switch5 | FastEthernet0/1 | Copper | Straight-through |
| R8 | Serial2/0 | R2 | Serial8/0 | Serial | — |
| Switch0 | FastEthernet0/2 | PC3 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet1/1 | PC2 | FastEthernet0 | Copper | Straight-through |
| Switch3 | FastEthernet1/1 | PC1 | FastEthernet0 | Copper | Straight-through |
| Switch4 | FastEthernet1/1 | PC4 | FastEthernet0 | Copper | Straight-through |
| Switch4 | FastEthernet2/1 | PC5 | FastEthernet0 | Copper | Straight-through |
| Switch5 | FastEthernet1/1 | PC6 | FastEthernet0 | Copper | Straight-through |
| Switch5 | FastEthernet2/1 | PC7 | FastEthernet0 | Copper | Straight-through |
| Switch6 | FastEthernet1/1 | PC8 | FastEthernet0 | Copper | Straight-through |
| Switch7 | FastEthernet1/1 | PC10 | FastEthernet0 | Copper | Straight-through |
| Switch7 | FastEthernet2/1 | PC11 | FastEthernet0 | Copper | Straight-through |
| Switch7 | FastEthernet3/1 | PC12 | FastEthernet0 | Copper | Straight-through |
| Switch8 | FastEthernet1/1 | Server1 | FastEthernet0 | Copper | Straight-through |
| Switch9 | FastEthernet1/1 | Server0 | FastEthernet0 | Copper | Straight-through |
| Switch10 | FastEthernet0/2 | Wireless Router0 | Ethernet 1 | Copper | Straight-through |
| Switch10 | FastEthernet0/3 | PC9 | FastEthernet0 | Copper | Straight-through |
| Wireless Router1 | Ethernet 1 | Switch11 | FastEthernet0/2 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| Laptop0 | Wireless adapter | 169.254.213.21/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop1 | Wireless adapter | 169.254.21.204/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop2 | Wireless adapter | 169.254.218.202/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop3 | Wireless adapter | 169.254.153.180/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop4 | Wireless adapter | 169.254.98.39/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop5 | Wireless adapter | 169.254.113.192/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop6 | Wireless adapter | 169.254.9.214/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop7 | Wireless adapter | 169.254.107.110/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop8 | FastEthernet0 | 169.254.40.184/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop9 | Wireless adapter | 169.254.220.129/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Laptop10 | Wireless adapter | 169.254.140.48/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC0 | FastEthernet0 | 169.254.26.73/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC1 | FastEthernet0 | 169.254.230.9/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC2 | FastEthernet0 | 169.254.185.229/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC3 | FastEthernet0 | 169.254.134.6/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC4 | FastEthernet0 | 169.254.167.73/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC5 | FastEthernet0 | 169.254.237.90/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC6 | FastEthernet0 | 169.254.190.60/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC7 | FastEthernet0 | 169.254.25.130/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC8 | FastEthernet0 | 169.254.206.224/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC9 | FastEthernet0 | 169.254.220.21/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC10 | FastEthernet0 | 169.254.26.1/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC11 | FastEthernet0 | 169.254.126.61/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC12 | FastEthernet0 | 169.254.83.44/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC13 | FastEthernet0 | 169.254.211.93/16 | 169.254.0.0/16 | — | Saved device port / Static |
| PC14 | FastEthernet0 | 169.254.179.94/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Printer0 | FastEthernet0 | 169.254.212.220/16 | 169.254.0.0/16 | — | Saved device port / Static |
| R1 | FastEthernet0/0 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| R1 | Serial6/0 | 14.14.14.1/30 | 14.14.14.0/30 | — | IOS running-config |
| R1 | Serial7/0 | 15.15.15.1/30 | 15.15.15.0/30 | — | IOS running-config |
| R1 | Serial8/0 | 16.16.16.1/30 | 16.16.16.0/30 | — | IOS running-config |
| R2 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| R2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R2 | Serial6/0 | 24.24.24.1/30 | 24.24.24.0/30 | — | IOS running-config |
| R2 | Serial7/0 | 27.27.27.1/30 | 27.27.27.0/30 | — | IOS running-config |
| R2 | Serial8/0 | 28.28.28.1/30 | 28.28.28.0/30 | — | IOS running-config |
| R3 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| R3 | FastEthernet1/0 | 192.168.21.1/24 | 192.168.21.0/24 | — | IOS running-config |
| R3 | Serial2/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| R4 | FastEthernet0/0 | 192.168.14.1/24 | 192.168.14.0/24 | — | IOS running-config |
| R4 | FastEthernet1/0 | 192.168.24.1/24 | 192.168.24.0/24 | — | IOS running-config |
| R4 | Serial2/0 | 14.14.14.2/30 | 14.14.14.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 24.24.24.2/30 | 24.24.24.0/30 | — | IOS running-config |
| R5 | FastEthernet0/0 | 192.168.15.1/24 | 192.168.15.0/24 | — | IOS running-config |
| R5 | FastEthernet1/0 | 192.168.16.1/24 | 192.168.16.0/24 | — | IOS running-config |
| R5 | Serial2/0 | 15.15.15.2/30 | 15.15.15.0/30 | — | IOS running-config |
| R6 | FastEthernet0/0 | 192.168.17.1/24 | 192.168.17.0/24 | — | IOS running-config |
| R6 | FastEthernet1/0 | 192.168.18.1/24 | 192.168.18.0/24 | — | IOS running-config |
| R6 | Serial2/0 | 16.16.16.2/30 | 16.16.16.0/30 | — | IOS running-config |
| R7 | FastEthernet0/0 | 192.168.19.1/24 | 192.168.19.0/24 | — | IOS running-config |
| R7 | Serial2/0 | 27.27.27.2/30 | 27.27.27.0/30 | — | IOS running-config |
| R8 | FastEthernet0/0 | 192.168.20.1/24 | 192.168.20.0/24 | — | IOS running-config |
| R8 | Serial2/0 | 28.28.28.2/30 | 28.28.28.0/30 | — | IOS running-config |
| Server0 | FastEthernet0 | 169.254.12.69/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Server1 | FastEthernet0 | 169.254.103.93/16 | 169.254.0.0/16 | — | Saved device port / Static |
| Wireless Router0 | LAN | 192.168.21.2/24 | 192.168.21.0/24 | — | Saved device settings |
| Wireless Router1 | LAN | 192.168.24.2/24 | 192.168.24.0/24 | — | Saved device settings |

### DHCP clients with no saved lease

| Device | Port type or interface | Saved gateway field |
| --- | --- | --- |
| Wireless Router0 | Ethernet 1 | — |
| Wireless Router1 | Ethernet 1 | — |

### OSPF network statements

| Router | Process | Router ID | Network selector | Wildcard | Area |
| --- | --- | --- | --- | --- | --- |
| R1 | 1 | — | 192.168.10.0 | 0.0.0.255 | 0 |
| R1 | 1 | — | 12.12.12.0 | 0.0.0.3 | 0 |
| R1 | 1 | — | 13.13.13.0 | 0.0.0.3 | 0 |
| R1 | 1 | — | 14.14.14.0 | 0.0.0.3 | 0 |
| R1 | 1 | — | 15.15.15.0 | 0.0.0.3 | 0 |
| R1 | 1 | — | 16.16.16.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 192.168.11.0 | 0.0.0.255 | 0 |
| R2 | 1 | — | 23.23.23.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 24.24.24.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 12.12.12.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 27.27.27.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 28.28.28.0 | 0.0.0.3 | 0 |
| R3 | 1 | — | 192.168.12.0 | 0.0.0.255 | 0 |
| R3 | 1 | — | 23.23.23.0 | 0.0.0.3 | 0 |
| R3 | 1 | — | 13.13.13.0 | 0.0.0.3 | 0 |
| R3 | 1 | — | 192.168.21.0 | 0.0.0.255 | 0 |
| R4 | 1 | — | 192.168.14.0 | 0.0.0.255 | 0 |
| R4 | 1 | — | 24.24.24.0 | 0.0.0.3 | 0 |
| R4 | 1 | — | 14.14.14.0 | 0.0.0.3 | 0 |
| R4 | 1 | — | 192.168.24.0 | 0.0.0.255 | 0 |
| R5 | 1 | — | 192.168.15.0 | 0.0.0.255 | 0 |
| R5 | 1 | — | 192.168.16.0 | 0.0.0.255 | 0 |
| R5 | 1 | — | 14.14.14.0 | 0.0.0.3 | 0 |
| R5 | 1 | — | 15.15.15.0 | 0.0.0.3 | 0 |
| R6 | 1 | — | 192.168.17.0 | 0.0.0.255 | 0 |
| R6 | 1 | — | 192.168.18.0 | 0.0.0.255 | 0 |
| R6 | 1 | — | 16.16.16.0 | 0.0.0.3 | 0 |
| R7 | 1 | — | 192.168.19.0 | 0.0.0.255 | 0 |
| R7 | 1 | — | 27.27.27.0 | 0.0.0.3 | 0 |
| R8 | 1 | — | 192.168.20.0 | 0.0.0.255 | 0 |
| R8 | 1 | — | 28.28.28.0 | 0.0.0.3 | 0 |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
