# prak14routevlan

[Packet Tracer file](../../labs/switching/inter-vlan-campus/prak14routevlan.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 64 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| Laptop0 | Laptop | Laptop-PT |
| Laptop1 | Laptop | Laptop-PT |
| Laptop2 | Laptop | Laptop-PT |
| Laptop3 | Laptop | Laptop-PT |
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
| PC15 | PC | PC-PT |
| PC16 | PC | PC-PT |
| PC17 | PC | PC-PT |
| PC18 | PC | PC-PT |
| PC19 | PC | PC-PT |
| PC20 | PC | PC-PT |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| R4 | Router | Router-PT |
| R5 | Router | Router-PT |
| R6 | Router | Router-PT |
| R7 | Router | Router-PT |
| R8 | Router | Router-PT |
| R9 | Router | Router-PT |
| R10 | Router | Router-PT |
| R11 | Router | Router-PT |
| R12 | Router | Router-PT |
| R13 | Router | Router-PT |
| R14 | Router | Router-PT |
| Router0 | Router | Router-PT |
| Server0 | Server | Server-PT |
| Server1 | Server | Server-PT |
| Server2 | Server | Server-PT |
| Server3 | Server | Server-PT |
| Server4 | Server | Server-PT |
| Server5 | Server | Server-PT |
| Switch0 | Switch | 2960-24TT |
| Switch1 | Switch | 2960-24TT |
| Switch2 | Switch | 2960-24TT |
| Switch3 | Switch | 2960-24TT |
| Switch4 | Switch | 2960-24TT |
| Switch5 | Switch | 2960-24TT |
| Switch6 | Switch | Switch-PT |
| Switch7 | Switch | 2960-24TT |
| Switch9 | Switch | 2960-24TT |
| Switch10 | Switch | 2960-24TT |
| Switch11 | Switch | 2960-24TT |
| Switch12 | Switch | 2960-24TT |
| Switch13 | Switch | 2960-24TT |
| Switch14 | Switch | 2960-24TT |
| Switch15 | Switch | Switch-PT |
| Switch16 | Switch | Switch-PT |
| Switch17 | Switch | Switch-PT |
| Switch18 | Switch | Switch-PT |
| Wireless Router0 | Wireless router | Linksys-WRT300N |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | Switch4 | FastEthernet0/1 | Copper | Straight-through |
| R1 | Serial2/0 | R2 | Serial2/0 | Serial | — |
| R1 | Serial3/0 | R3 | Serial2/0 | Serial | — |
| R1 | Serial6/0 | R4 | Serial2/0 | Serial | — |
| R2 | FastEthernet0/0 | Switch5 | FastEthernet0/1 | Copper | Straight-through |
| R2 | FastEthernet1/0 | Switch6 | FastEthernet0/1 | Copper | Straight-through |
| R2 | Serial6/0 | R8 | Serial2/0 | Serial | — |
| R2 | Serial7/0 | R7 | Serial2/0 | Serial | — |
| R2 | Serial9/0 | R9 | Serial2/0 | Serial | — |
| R3 | FastEthernet0/0 | Switch3 | FastEthernet0/1 | Copper | Straight-through |
| R3 | Serial3/0 | R2 | Serial3/0 | Serial | — |
| R4 | FastEthernet0/0 | Switch2 | FastEthernet0/1 | Copper | Straight-through |
| R4 | Serial3/0 | R2 | Serial8/0 | Serial | — |
| R5 | FastEthernet0/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| R5 | Serial2/0 | R1 | Serial7/0 | Serial | — |
| R6 | FastEthernet0/0 | Switch1 | FastEthernet0/1 | Copper | Straight-through |
| R6 | Serial2/0 | R1 | Serial8/0 | Serial | — |
| R7 | FastEthernet0/0 | Switch9 | FastEthernet0/1 | Copper | Straight-through |
| R7 | Serial3/0 | R10 | Serial2/0 | Serial | — |
| R8 | FastEthernet0/0 | Switch10 | FastEthernet0/1 | Copper | Straight-through |
| R8 | Serial3/0 | R11 | Serial2/0 | Serial | — |
| R9 | FastEthernet0/0 | Switch11 | FastEthernet0/1 | Copper | Straight-through |
| R9 | FastEthernet1/0 | Switch12 | FastEthernet0/1 | Copper | Straight-through |
| R9 | Serial3/0 | R10 | Serial3/0 | Serial | — |
| R9 | Serial6/0 | R11 | Serial3/0 | Serial | — |
| R9 | Serial7/0 | R12 | Serial2/0 | Serial | — |
| R10 | FastEthernet0/0 | Switch14 | FastEthernet0/1 | Copper | Straight-through |
| R11 | FastEthernet0/0 | Switch13 | FastEthernet0/1 | Copper | Straight-through |
| R12 | FastEthernet0/0 | Switch15 | FastEthernet0/1 | Copper | Straight-through |
| R12 | FastEthernet1/0 | Switch18 | FastEthernet0/1 | Copper | Straight-through |
| R12 | Serial3/0 | R13 | Serial2/0 | Serial | — |
| R12 | Serial9/0 | R14 | Serial2/0 | Serial | — |
| R13 | FastEthernet0/0 | Switch16 | FastEthernet0/1 | Copper | Straight-through |
| R13 | Serial3/0 | Router0 | Serial2/0 | Serial | — |
| R14 | FastEthernet0/0 | Switch17 | FastEthernet0/1 | Copper | Straight-through |
| Router0 | FastEthernet0/0 | Switch7 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/2 | PC8 | FastEthernet0 | Copper | Straight-through |
| Switch0 | FastEthernet0/3 | PC9 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/2 | PC1 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/3 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/2 | PC2 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/3 | PC3 | FastEthernet0 | Copper | Straight-through |
| Switch3 | FastEthernet0/2 | PC10 | FastEthernet0 | Copper | Straight-through |
| Switch3 | FastEthernet0/3 | PC11 | FastEthernet0 | Copper | Straight-through |
| Switch4 | FastEthernet0/2 | Server5 | FastEthernet0 | Copper | Straight-through |
| Switch5 | FastEthernet0/2 | Wireless Router0 | Ethernet 1 | Copper | Straight-through |
| Switch6 | FastEthernet1/1 | PC16 | FastEthernet0 | Copper | Straight-through |
| Switch6 | FastEthernet2/1 | PC17 | FastEthernet0 | Copper | Straight-through |
| Switch7 | FastEthernet0/2 | PC19 | FastEthernet0 | Copper | Straight-through |
| Switch7 | FastEthernet0/3 | PC20 | FastEthernet0 | Copper | Straight-through |
| Switch9 | FastEthernet0/2 | PC12 | FastEthernet0 | Copper | Straight-through |
| Switch9 | FastEthernet0/3 | PC13 | FastEthernet0 | Copper | Straight-through |
| Switch10 | FastEthernet0/2 | PC4 | FastEthernet0 | Copper | Straight-through |
| Switch10 | FastEthernet0/3 | PC5 | FastEthernet0 | Copper | Straight-through |
| Switch11 | FastEthernet0/2 | Server0 | FastEthernet0 | Copper | Straight-through |
| Switch12 | FastEthernet0/2 | Server1 | FastEthernet0 | Copper | Straight-through |
| Switch13 | FastEthernet0/2 | PC6 | FastEthernet0 | Copper | Straight-through |
| Switch13 | FastEthernet0/3 | PC7 | FastEthernet0 | Copper | Straight-through |
| Switch14 | FastEthernet0/2 | PC14 | FastEthernet0 | Copper | Straight-through |
| Switch14 | FastEthernet0/3 | PC15 | FastEthernet0 | Copper | Straight-through |
| Switch15 | FastEthernet1/1 | PC18 | FastEthernet0 | Copper | Straight-through |
| Switch16 | FastEthernet1/1 | Server2 | FastEthernet0 | Copper | Straight-through |
| Switch17 | FastEthernet1/1 | Server3 | FastEthernet0 | Copper | Straight-through |
| Switch18 | FastEthernet1/1 | Server4 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| R1 | Serial6/0 | 14.14.14.1/30 | 14.14.14.0/30 | — | IOS running-config |
| R1 | Serial7/0 | 15.15.15.1/30 | 15.15.15.0/30 | — | IOS running-config |
| R1 | Serial8/0 | 16.16.16.1/30 | 16.16.16.0/30 | — | IOS running-config |
| R2 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| R2 | FastEthernet1/0 | 192.168.20.1/24 | 192.168.20.0/24 | — | IOS running-config |
| R2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R2 | Serial6/0 | 28.28.28.1/30 | 28.28.28.0/30 | — | IOS running-config |
| R2 | Serial7/0 | 27.27.27.1/30 | 27.27.27.0/30 | — | IOS running-config |
| R2 | Serial8/0 | 24.24.24.1/30 | 24.24.24.0/30 | — | IOS running-config |
| R2 | Serial9/0 | 29.29.29.1/30 | 29.29.29.0/30 | — | IOS running-config |
| R3 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| R3 | Serial2/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| R4 | FastEthernet0/0 | 192.168.13.1/24 | 192.168.13.0/24 | — | IOS running-config |
| R4 | Serial2/0 | 14.14.14.2/30 | 14.14.14.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 24.24.24.2/30 | 24.24.24.0/30 | — | IOS running-config |
| R5 | FastEthernet0/0 | 192.168.14.1/24 | 192.168.14.0/24 | — | IOS running-config |
| R5 | Serial2/0 | 15.15.15.2/30 | 15.15.15.0/30 | — | IOS running-config |
| R6 | FastEthernet0/0 | 192.168.15.1/24 | 192.168.15.0/24 | — | IOS running-config |
| R6 | Serial2/0 | 16.16.16.2/30 | 16.16.16.0/30 | — | IOS running-config |
| R7 | FastEthernet0/0 | 192.168.16.1/24 | 192.168.16.0/24 | — | IOS running-config |
| R7 | Serial2/0 | 27.27.27.2/30 | 27.27.27.0/30 | — | IOS running-config |
| R7 | Serial3/0 | 70.70.70.1/30 | 70.70.70.0/30 | — | IOS running-config |
| R8 | FastEthernet0/0 | 192.168.17.1/24 | 192.168.17.0/24 | — | IOS running-config |
| R8 | Serial2/0 | 28.28.28.2/30 | 28.28.28.0/30 | — | IOS running-config |
| R8 | Serial3/0 | 81.81.81.1/30 | 81.81.81.0/30 | — | IOS running-config |
| R9 | FastEthernet0/0 | 192.168.18.1/24 | 192.168.18.0/24 | — | IOS running-config |
| R9 | FastEthernet1/0 | 192.168.19.1/24 | 192.168.19.0/24 | — | IOS running-config |
| R9 | Serial2/0 | 29.29.29.2/30 | 29.29.29.0/30 | — | IOS running-config |
| R9 | Serial3/0 | 90.90.90.1/30 | 90.90.90.0/30 | — | IOS running-config |
| R9 | Serial6/0 | 91.91.91.1/30 | 91.91.91.0/30 | — | IOS running-config |
| R9 | Serial7/0 | 92.92.92.1/30 | 92.92.92.0/30 | — | IOS running-config |
| R10 | FastEthernet0/0 | 192.168.21.1/24 | 192.168.21.0/24 | — | IOS running-config |
| R10 | Serial2/0 | 70.70.70.2/30 | 70.70.70.0/30 | — | IOS running-config |
| R10 | Serial3/0 | 90.90.90.2/30 | 90.90.90.0/30 | — | IOS running-config |
| R11 | FastEthernet0/0 | 192.168.22.1/24 | 192.168.22.0/24 | — | IOS running-config |
| R11 | Serial2/0 | 81.81.81.2/30 | 81.81.81.0/30 | — | IOS running-config |
| R11 | Serial3/0 | 91.91.91.2/30 | 91.91.91.0/30 | — | IOS running-config |
| R12 | FastEthernet0/0 | 192.168.23.1/24 | 192.168.23.0/24 | — | IOS running-config |
| R12 | FastEthernet1/0 | 192.168.24.1/24 | 192.168.24.0/24 | — | IOS running-config |
| R12 | Serial2/0 | 92.92.92.2/30 | 92.92.92.0/30 | — | IOS running-config |
| R12 | Serial3/0 | 31.31.31.1/30 | 31.31.31.0/30 | — | IOS running-config |
| R12 | Serial9/0 | 32.32.32.1/30 | 32.32.32.0/30 | — | IOS running-config |
| R13 | FastEthernet0/0 | 192.168.25.1/24 | 192.168.25.0/24 | — | IOS running-config |
| R13 | Serial2/0 | 31.31.31.2/30 | 31.31.31.0/30 | — | IOS running-config |
| R13 | Serial3/0 | 30.30.30.1/30 | 30.30.30.0/30 | — | IOS running-config |
| R14 | FastEthernet0/0 | 192.168.26.1/24 | 192.168.26.0/24 | — | IOS running-config |
| R14 | Serial2/0 | 32.32.32.2/30 | 32.32.32.0/30 | — | IOS running-config |
| Router0 | FastEthernet0/0.10 | 192.168.40.1/24 | 192.168.40.0/24 | — | IOS running-config / 802.1Q VLAN 10 |
| Router0 | FastEthernet0/0.20 | 192.168.50.1/24 | 192.168.50.0/24 | — | IOS running-config / 802.1Q VLAN 20 |
| Router0 | Serial2/0 | 30.30.30.2/30 | 30.30.30.0/30 | — | IOS running-config |
| Wireless Router0 | LAN | 192.168.11.2/24 | 192.168.11.0/24 | — | Saved device settings |

### DHCP clients with no saved lease

| Device | Port type or interface | Saved gateway field |
| --- | --- | --- |
| Laptop0 | Wireless adapter | 192.168.11.1 |
| Laptop1 | Wireless adapter | 192.168.11.1 |
| PC0 | FastEthernet0 | 192.168.15.1 |
| PC1 | FastEthernet0 | 192.168.15.1 |
| PC2 | FastEthernet0 | 192.168.13.1 |
| PC3 | FastEthernet0 | 192.168.13.1 |
| PC4 | FastEthernet0 | 192.168.17.1 |
| PC5 | FastEthernet0 | 192.168.17.1 |
| PC6 | FastEthernet0 | 192.168.22.1 |
| PC7 | FastEthernet0 | 192.168.22.1 |
| PC8 | FastEthernet0 | 192.168.14.1 |
| PC9 | FastEthernet0 | 192.168.14.1 |
| PC10 | FastEthernet0 | 192.168.12.1 |
| PC11 | FastEthernet0 | 192.168.12.1 |
| PC12 | FastEthernet0 | 192.168.16.1 |
| PC13 | FastEthernet0 | 192.168.16.1 |
| PC14 | FastEthernet0 | 192.168.21.1 |
| PC15 | FastEthernet0 | 192.168.21.1 |
| PC16 | FastEthernet0 | 192.168.20.1 |
| PC17 | FastEthernet0 | 192.168.20.1 |
| PC18 | FastEthernet0 | 192.168.23.1 |
| PC19 | FastEthernet0 | 192.168.40.1 |
| PC20 | FastEthernet0 | 192.168.50.1 |
| Server0 | FastEthernet0 | 192.168.18.1 |
| Server1 | FastEthernet0 | 192.168.19.1 |
| Server2 | FastEthernet0 | 192.168.25.1 |
| Server3 | FastEthernet0 | 192.168.26.1 |
| Server4 | FastEthernet0 | 192.168.24.1 |
| Server5 | FastEthernet0 | 192.168.10.1 |
| Wireless Router0 | Ethernet 1 | — |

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
| R2 | 1 | — | 24.24.4.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 27.27.27.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 28.28.28.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 12.12.12.0 | 0.0.0.3 | 0 |
| R2 | 1 | — | 29.29.29.0 | 0.0.0.3 | 0 |
| R3 | 1 | — | 192.168.12.0 | 0.0.0.255 | 0 |
| R3 | 1 | — | 13.13.13.0 | 0.0.0.3 | 0 |
| R3 | 1 | — | 23.23.23.0 | 0.0.0.3 | 0 |
| R4 | 1 | — | 192.168.13.0 | 0.0.0.255 | 0 |
| R4 | 1 | — | 14.14.14.0 | 0.0.0.3 | 0 |
| R4 | 1 | — | 24.24.24.0 | 0.0.0.3 | 0 |
| R5 | 1 | — | 192.168.14.0 | 0.0.0.255 | 0 |
| R5 | 1 | — | 15.15.15.0 | 0.0.0.3 | 0 |
| R6 | 1 | — | 192.168.15.0 | 0.0.0.255 | 0 |
| R6 | 1 | — | 16.16.16.0 | 0.0.0.3 | 0 |
| R7 | 1 | — | 192.168.16.0 | 0.0.0.255 | 0 |
| R7 | 1 | — | 27.27.27.0 | 0.0.0.3 | 0 |
| R7 | 1 | — | 70.70.70.0 | 0.0.0.3 | 0 |
| R8 | 1 | — | 192.168.17.0 | 0.0.0.255 | 0 |
| R8 | 1 | — | 28.28.28.0 | 0.0.0.3 | 0 |
| R8 | 1 | — | 81.81.81.0 | 0.0.0.3 | 0 |
| R9 | 1 | — | 192.168.18.0 | 0.0.0.255 | 0 |
| R9 | 1 | — | 192.168.19.0 | 0.0.0.255 | 0 |
| R9 | 1 | — | 29.29.29.0 | 0.0.0.3 | 0 |
| R9 | 1 | — | 91.91.91.0 | 0.0.0.3 | 0 |
| R9 | 1 | — | 90.90.90.0 | 0.0.0.3 | 0 |
| R9 | 1 | — | 92.92.92.0 | 0.0.0.3 | 0 |
| R10 | 1 | — | 192.168.21.0 | 0.0.0.255 | 0 |
| R10 | 1 | — | 70.70.70.0 | 0.0.0.3 | 0 |
| R10 | 1 | — | 90.90.90.0 | 0.0.0.3 | 0 |
| R11 | 1 | — | 192.168.22.0 | 0.0.0.255 | 0 |
| R11 | 1 | — | 81.81.81.0 | 0.0.0.3 | 0 |
| R11 | 1 | — | 91.91.91.0 | 0.0.0.3 | 0 |
| R12 | 1 | — | 192.168.23.0 | 0.0.0.255 | 0 |
| R12 | 1 | — | 92.92.92.0 | 0.0.0.3 | 0 |
| R12 | 1 | — | 31.31.31.0 | 0.0.0.3 | 0 |
| R12 | 1 | — | 32.32.32.0 | 0.0.0.3 | 0 |
| R13 | 1 | — | 192.168.25.0 | 0.0.0.255 | 0 |
| R13 | 1 | — | 31.31.31.0 | 0.0.0.3 | 0 |
| R13 | 1 | — | 30.30.30.0 | 0.0.0.3 | 0 |
| R14 | 1 | — | 192.168.26.0 | 0.0.0.255 | 0 |
| R14 | 1 | — | 32.32.32.0 | 0.0.0.3 | 0 |
| Router0 | 1 | — | 192.168.40.0 | 0.0.0.255 | 0 |
| Router0 | 1 | — | 192.168.50.0 | 0.0.0.255 | 0 |
| Router0 | 1 | — | 30.30.30.0 | 0.0.0.3 | 0 |

## VLAN and trunk plan

| VLAN | Saved name | Switch database | Configured access ports | Router subinterface / IP |
| --- | --- | --- | --- | --- |
| 10 | STAFF | Switch7 | Switch7: FastEthernet0/2 | Router0 FastEthernet0/0.10 (192.168.40.1/24) |
| 20 | GUEST | Switch7 | Switch7: FastEthernet0/3 | Router0 FastEthernet0/0.20 (192.168.50.1/24) |

### Explicit trunk ports

| Device | Port | Allowed VLAN configuration | Native VLAN setting | Channel group |
| --- | --- | --- | --- | --- |
| Switch7 | FastEthernet0/1 | Platform default | Platform default | — |
