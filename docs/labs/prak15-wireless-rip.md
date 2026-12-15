# prak15 wireless rip

[Packet Tracer file](../../labs/routing/wireless-rip/prak15%20wireless%20rip.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 19 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| Laptop0 | Laptop | Laptop-PT |
| Laptop1 | Laptop | Laptop-PT |
| Laptop2 | Laptop | Laptop-PT |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| R4 | Router | Router-PT |
| R5 | Router | Router-PT |
| R6 | Router | Router-PT |
| Switch2 | Switch | 2960-24TT |
| Switch3 | Switch | 2960-24TT |
| Switch4 | Switch | 2960-24TT |
| Switch5 | Switch | 2960-24TT |
| Switch6 | Switch | 2960-24TT |
| Switch7 | Switch | 2960-24TT |
| Wireless Router0 | Wireless router | Linksys-WRT300N |
| Wireless Router1 | Wireless router | Linksys-WRT300N |
| Wireless Router2 | Wireless router | Linksys-WRT300N |
| Wireless Router3 | Wireless router | Linksys-WRT300N |
| Wireless Router4 | Wireless router | Linksys-WRT300N |
| Wireless Router5 | Wireless router | Linksys-WRT300N |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | Switch2 | FastEthernet0/1 | Copper | Straight-through |
| R1 | Serial2/0 | R2 | Serial6/0 | Serial | — |
| R1 | Serial3/0 | R3 | Serial2/0 | Serial | — |
| R2 | FastEthernet0/0 | Switch7 | FastEthernet0/1 | Copper | Straight-through |
| R2 | Serial2/0 | R4 | Serial2/0 | Serial | — |
| R2 | Serial3/0 | R5 | Serial2/0 | Serial | — |
| R3 | FastEthernet0/0 | Switch3 | FastEthernet0/1 | Copper | Straight-through |
| R3 | Serial3/0 | R2 | Serial7/0 | Serial | — |
| R4 | FastEthernet0/0 | Switch4 | FastEthernet0/1 | Copper | Straight-through |
| R4 | Serial6/0 | R6 | Serial2/0 | Serial | — |
| R5 | FastEthernet0/0 | Switch6 | FastEthernet0/1 | Copper | Straight-through |
| R5 | Serial3/0 | R4 | Serial3/0 | Serial | — |
| R6 | FastEthernet0/0 | Switch5 | FastEthernet0/1 | Copper | Straight-through |
| Switch2 | FastEthernet0/2 | Wireless Router0 | Ethernet 1 | Copper | Straight-through |
| Switch3 | FastEthernet0/2 | Wireless Router1 | Ethernet 1 | Copper | Straight-through |
| Switch4 | FastEthernet0/2 | Wireless Router2 | Ethernet 1 | Copper | Straight-through |
| Switch5 | FastEthernet0/2 | Wireless Router3 | Ethernet 1 | Copper | Straight-through |
| Switch6 | FastEthernet0/2 | Wireless Router4 | Ethernet 1 | Copper | Straight-through |
| Switch7 | FastEthernet0/2 | Wireless Router5 | Ethernet 1 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| R2 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| R2 | Serial2/0 | 24.24.24.1/30 | 24.24.24.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 25.25.25.1/30 | 25.25.25.0/30 | — | IOS running-config |
| R2 | Serial6/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial7/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| R3 | Serial2/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| R4 | FastEthernet0/0 | 192.168.13.1/24 | 192.168.13.0/24 | — | IOS running-config |
| R4 | Serial2/0 | 24.24.24.2/30 | 24.24.24.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 45.45.45.2/30 | 45.45.45.0/30 | — | IOS running-config |
| R4 | Serial6/0 | 46.46.46.1/30 | 46.46.46.0/30 | — | IOS running-config |
| R5 | FastEthernet0/0 | 192.168.14.1/24 | 192.168.14.0/24 | — | IOS running-config |
| R5 | Serial2/0 | 25.25.25.2/30 | 25.25.25.0/30 | — | IOS running-config |
| R5 | Serial3/0 | 45.45.45.2/30 | 45.45.45.0/30 | — | IOS running-config |
| R6 | FastEthernet0/0 | 192.168.15.1/24 | 192.168.15.0/24 | — | IOS running-config |
| R6 | Serial2/0 | 46.46.46.2/30 | 46.46.46.0/30 | — | IOS running-config |
| Wireless Router0 | LAN | 192.168.10.2/24 | 192.168.10.0/24 | — | Saved device settings |
| Wireless Router1 | LAN | 192.168.12.2/24 | 192.168.12.0/24 | — | Saved device settings |
| Wireless Router2 | LAN | 192.168.13.2/24 | 192.168.13.0/24 | — | Saved device settings |
| Wireless Router3 | LAN | 192.168.15.2/24 | 192.168.15.0/24 | — | Saved device settings |
| Wireless Router4 | LAN | 192.168.14.2/24 | 192.168.14.0/24 | — | Saved device settings |
| Wireless Router5 | LAN | 192.168.11.2/24 | 192.168.11.0/24 | — | Saved device settings |

### DHCP clients with no saved lease

| Device | Port type or interface | Saved gateway field |
| --- | --- | --- |
| Laptop0 | Wireless adapter | 192.168.10.1 |
| Laptop1 | Wireless adapter | 192.168.12.1 |
| Laptop2 | Wireless adapter | 192.168.11.1 |
| Wireless Router0 | Ethernet 1 | — |
| Wireless Router1 | Ethernet 1 | — |
| Wireless Router2 | Ethernet 1 | — |
| Wireless Router3 | Ethernet 1 | — |
| Wireless Router4 | Ethernet 1 | — |
| Wireless Router5 | Ethernet 1 | — |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.

## Configuration observations

- R5 Serial3/0 and R4 Serial3/0 share 45.45.45.2/30 on the same serial link.
