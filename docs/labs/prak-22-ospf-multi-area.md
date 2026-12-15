# prak 22 ospf multi area

[Packet Tracer file](../../labs/routing/ospf-multi-area/prak%2022%20ospf%20multi%20area%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 7 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| 1 | Router | Router-PT |
| 2 | Router | Router-PT |
| 3 | Router | Router-PT |
| 4 | Router | Router-PT |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| Switch0 | Switch | 2960-24TT |
| Switch1 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| 1 | FastEthernet0/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| 1 | Serial2/0 | 2 | Serial2/0 | Serial | — |
| 2 | Serial3/0 | 3 | Serial2/0 | Serial | — |
| 3 | Serial3/0 | 4 | Serial2/0 | Serial | — |
| 4 | FastEthernet0/0 | Switch1 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/2 | PC1 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| 1 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| 1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| 2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| 2 | Serial3/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| 3 | Serial2/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| 3 | Serial3/0 | 34.34.34.1/30 | 34.34.34.0/30 | — | IOS running-config |
| 4 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| 4 | Serial2/0 | 34.34.34.2/30 | 34.34.34.0/30 | — | IOS running-config |
| PC0 | FastEthernet0 | 192.168.11.2/24 | 192.168.11.0/24 | 192.168.11.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.12.2/24 | 192.168.12.0/24 | 192.168.12.1 | Saved device port / Static |

### OSPF network statements

| Router | Process | Router ID | Network selector | Wildcard | Area |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1.1.1.1 | 12.12.12.0 | 0.0.0.3 | 0 |
| 1 | 1 | 1.1.1.1 | 192.168.11.0 | 0.0.0.255 | 0 |
| 2 | 1 | 2.2.2.2 | 12.12.12.0 | 0.0.0.3 | 0 |
| 2 | 1 | 2.2.2.2 | 23.23.23.0 | 0.0.0.3 | 1 |
| 3 | 1 | 3.3.3.3 | 23.23.23.0 | 0.0.0.3 | 1 |
| 3 | 1 | 3.3.3.3 | 34.34.34.0 | 0.0.0.3 | 1 |
| 4 | 1 | 4.4.4.4 | 34.34.34.0 | 0.0.0.3 | 1 |
| 4 | 1 | 4.4.4.4 | 192.168.12.0 | 0.0.0.255 | 1 |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
