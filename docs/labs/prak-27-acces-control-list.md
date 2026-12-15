# prak 27 Access control list

[Packet Tracer file](../../labs/security/acl/prak%2027%20Acces%20control%20list.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 7 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC3 | PC | PC-PT |
| Router0 | Router | Router-PT |
| Router1 | Router | Router-PT |
| Switch0 | Switch | 2960-24TT |
| Switch1 | Switch | 2960-24TT |
| Switch3 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| Router0 | FastEthernet0/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| Router0 | FastEthernet1/0 | Switch1 | FastEthernet0/1 | Copper | Straight-through |
| Router0 | Serial2/0 | Router1 | Serial2/0 | Serial | — |
| Router1 | FastEthernet0/0 | Switch3 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/2 | PC1 | FastEthernet0 | Copper | Straight-through |
| Switch3 | FastEthernet0/2 | PC3 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.11.2/24 | 192.168.11.0/24 | 192.168.11.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.12.2/24 | 192.168.12.0/24 | 192.168.12.1 | Saved device port / Static |
| PC3 | FastEthernet0 | 192.168.13.2/24 | 192.168.13.0/24 | 192.168.13.1 | Saved device port / Static |
| Router0 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| Router0 | FastEthernet1/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| Router0 | Serial2/0 | 10.10.10.1/30 | 10.10.10.0/30 | — | IOS running-config |
| Router1 | FastEthernet0/0 | 192.168.13.1/24 | 192.168.13.0/24 | — | IOS running-config |
| Router1 | Serial2/0 | 10.10.10.2/30 | 10.10.10.0/30 | — | IOS running-config |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
