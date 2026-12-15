# prak 18 EIGRP

[Packet Tracer file](../../labs/routing/eigrp/prak%2018%20EIGRP.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 9 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| Switch0 | Switch | 2960-24TT |
| Switch1 | Switch | 2960-24TT |
| Switch2 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| R1 | Serial2/0 | R2 | Serial2/0 | Serial | — |
| R1 | Serial3/0 | R3 | Serial2/0 | Serial | — |
| R2 | FastEthernet0/0 | Switch2 | FastEthernet0/1 | Copper | Straight-through |
| R2 | Serial3/0 | R3 | Serial3/0 | Serial | — |
| R3 | FastEthernet0/0 | Switch1 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/1 | R1 | FastEthernet0/0 | Copper | Straight-through |
| Switch0 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/2 | PC2 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/2 | PC1 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.10.2/24 | 192.168.10.0/24 | 192.168.10.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.11.2/24 | 192.168.11.0/24 | 192.168.11.1 | Saved device port / Static |
| PC2 | FastEthernet0 | 192.168.12.2/24 | 192.168.12.0/24 | 192.168.12.1 | Saved device port / Static |
| R1 | FastEthernet0/0 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| R2 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| R2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| R3 | Serial2/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
