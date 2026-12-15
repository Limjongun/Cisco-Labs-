# prak16 wireless rip

[Packet Tracer file](../../labs/routing/wireless-rip/prak16%20wireless%20rip.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 34 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| Laptop0 | Laptop | Laptop-PT |
| Laptop1 | Laptop | Laptop-PT |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| PC3 | PC | PC-PT |
| PC4 | PC | PC-PT |
| PC6 | PC | PC-PT |
| PC7 | PC | PC-PT |
| PC8 | PC | PC-PT |
| PC9 | PC | PC-PT |
| PC10 | PC | PC-PT |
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
| Switch6 | Switch | 2960-24TT |
| Switch7 | Switch | 2960-24TT |
| Switch9 | Switch | 2960-24TT |
| Switch10 | Switch | 2960-24TT |
| Switch11 | Switch | 2960-24TT |
| Switch12 | Switch | 2960-24TT |
| Switch13 | Switch | 2960-24TT |
| Switch14 | Switch | 2960-24TT |
| Switch15 | Switch | 2960-24TT |
| Wireless Router0 | Wireless router | Linksys-WRT300N |
| Wireless Router1 | Wireless router | Linksys-WRT300N |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/3 | Copper | Straight-through |
| PC1 | FastEthernet0 | Switch0 | FastEthernet0/2 | Copper | Straight-through |
| PC10 | FastEthernet0 | Switch7 | FastEthernet0/2 | Copper | Straight-through |
| R1 | FastEthernet1/0 | Switch15 | FastEthernet0/1 | Copper | Straight-through |
| R1 | Serial3/0 | R2 | Serial2/0 | Serial | — |
| R2 | FastEthernet0/0 | Switch6 | FastEthernet0/1 | Copper | Straight-through |
| R2 | Serial3/0 | R4 | Serial2/0 | Serial | — |
| R3 | FastEthernet0/0 | Switch7 | FastEthernet0/1 | Copper | Straight-through |
| R3 | Serial2/0 | R1 | Serial2/0 | Serial | — |
| R3 | Serial3/0 | R4 | Serial3/0 | Serial | — |
| R3 | Serial6/0 | R5 | Serial6/0 | Serial | — |
| R4 | FastEthernet0/0 | Switch9 | FastEthernet0/1 | Copper | Straight-through |
| R4 | FastEthernet1/0 | Switch10 | FastEthernet0/1 | Copper | Straight-through |
| R4 | Serial6/0 | R7 | Serial2/0 | Serial | — |
| R4 | Serial8/0 | R6 | Serial2/0 | Serial | — |
| R5 | FastEthernet0/0 | Switch11 | FastEthernet0/1 | Copper | Straight-through |
| R5 | Serial3/0 | R7 | Serial3/0 | Serial | — |
| R6 | FastEthernet0/0 | Switch12 | FastEthernet0/1 | Copper | Straight-through |
| R6 | Serial3/0 | R8 | Serial2/0 | Serial | — |
| R7 | FastEthernet0/0 | Switch13 | FastEthernet0/1 | Copper | Straight-through |
| R7 | Serial6/0 | R8 | Serial3/0 | Serial | — |
| R8 | FastEthernet0/0 | Switch14 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/1 | R1 | FastEthernet0/0 | Copper | Straight-through |
| Switch6 | FastEthernet0/2 | PC3 | FastEthernet0 | Copper | Straight-through |
| Switch6 | FastEthernet0/3 | PC4 | FastEthernet0 | Copper | Straight-through |
| Switch9 | FastEthernet0/2 | Server0 | FastEthernet0 | Copper | Straight-through |
| Switch10 | FastEthernet0/2 | Server1 | FastEthernet0 | Copper | Straight-through |
| Switch11 | FastEthernet0/2 | PC8 | FastEthernet0 | Copper | Straight-through |
| Switch11 | FastEthernet0/3 | PC9 | FastEthernet0 | Copper | Straight-through |
| Switch12 | FastEthernet0/2 | PC6 | FastEthernet0 | Copper | Straight-through |
| Switch12 | FastEthernet0/3 | PC7 | FastEthernet0 | Copper | Straight-through |
| Switch13 | FastEthernet0/2 | Wireless Router1 | Ethernet 1 | Copper | Straight-through |
| Switch14 | FastEthernet0/2 | Wireless Router0 | Ethernet 1 | Copper | Straight-through |
| Switch15 | FastEthernet0/2 | PC2 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config |
| R1 | FastEthernet1/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| R1 | Serial2/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| R2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 24.24.24.1/30 | 24.24.24.0/30 | — | IOS running-config |
| R3 | FastEthernet0/0 | 192.168.13.1/24 | 192.168.13.0/24 | — | IOS running-config |
| R3 | Serial2/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 34.34.34.1/30 | 34.34.34.0/30 | — | IOS running-config |
| R3 | Serial6/0 | 35.35.35.1/30 | 35.35.35.0/30 | — | IOS running-config |
| R4 | FastEthernet0/0 | 192.168.14.1/24 | 192.168.14.0/24 | — | IOS running-config |
| R4 | FastEthernet1/0 | 192.168.15.1/24 | 192.168.15.0/24 | — | IOS running-config |
| R4 | Serial2/0 | 24.24.24.2/30 | 24.24.24.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 34.34.34.2/30 | 34.34.34.0/30 | — | IOS running-config |
| R4 | Serial6/0 | 47.47.47.1/30 | 47.47.47.0/30 | — | IOS running-config |
| R4 | Serial8/0 | 46.46.46.1/30 | 46.46.46.0/30 | — | IOS running-config |
| R5 | FastEthernet0/0 | 192.168.16.1/24 | 192.168.16.0/24 | — | IOS running-config |
| R5 | Serial3/0 | 57.57.57.1/30 | 57.57.57.0/30 | — | IOS running-config |
| R5 | Serial6/0 | 35.35.35.2/30 | 35.35.35.0/30 | — | IOS running-config |
| R6 | FastEthernet0/0 | 192.168.17.1/24 | 192.168.17.0/24 | — | IOS running-config |
| R6 | Serial2/0 | 46.46.46.2/30 | 46.46.46.0/30 | — | IOS running-config |
| R6 | Serial3/0 | 68.68.68.1/30 | 68.68.68.0/30 | — | IOS running-config |
| R7 | FastEthernet0/0 | 192.168.18.1/24 | 192.168.18.0/24 | — | IOS running-config |
| R7 | Serial2/0 | 47.47.47.2/30 | 47.47.47.0/30 | — | IOS running-config |
| R7 | Serial3/0 | 57.57.57.2/30 | 57.57.57.0/30 | — | IOS running-config |
| R7 | Serial6/0 | 78.78.78.1/30 | 78.78.78.0/30 | — | IOS running-config |
| R8 | FastEthernet0/0 | 192.168.19.1/24 | 192.168.19.0/24 | — | IOS running-config |
| R8 | Serial2/0 | 68.68.68.2/30 | 68.68.68.0/30 | — | IOS running-config |
| R8 | Serial3/0 | 78.78.78.2/30 | 78.78.78.0/30 | — | IOS running-config |
| Wireless Router0 | LAN | 192.168.19.2/24 | 192.168.19.0/24 | — | Saved device settings |
| Wireless Router1 | LAN | 192.168.18.2/24 | 192.168.18.0/24 | — | Saved device settings |

### DHCP clients with no saved lease

| Device | Port type or interface | Saved gateway field |
| --- | --- | --- |
| Laptop0 | Wireless adapter | 192.168.18.1 |
| Laptop1 | Wireless adapter | 192.168.19.1 |
| PC0 | FastEthernet0 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.11.1 |
| PC3 | FastEthernet0 | 192.168.12.1 |
| PC4 | FastEthernet0 | 192.168.12.1 |
| PC6 | FastEthernet0 | 192.168.17.1 |
| PC7 | FastEthernet0 | 192.168.17.1 |
| PC8 | FastEthernet0 | 192.168.16.1 |
| PC9 | FastEthernet0 | 192.168.16.1 |
| PC10 | FastEthernet0 | 192.168.13.1 |
| Server0 | FastEthernet0 | 192.168.14.1 |
| Server1 | FastEthernet0 | 192.168.15.1 |
| Wireless Router0 | Ethernet 1 | — |
| Wireless Router1 | Ethernet 1 | — |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
