# prak13vlan

[Packet Tracer file](../../labs/switching/vlan-basics/prak13vlan.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 3 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| Router0 | Router | Router-PT |
| Switch0 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| Router0 | FastEthernet0/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch0 | FastEthernet0/3 | PC1 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.10.2/24 | 192.168.10.0/24 | 192.168.10.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.20.2/24 | 192.168.20.0/24 | 192.168.20.1 | Saved device port / Static |
| Router0 | FastEthernet0/0.10 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config / 802.1Q VLAN 10 |
| Router0 | FastEthernet0/0.20 | 192.168.20.1/24 | 192.168.20.0/24 | — | IOS running-config / 802.1Q VLAN 20 |

## VLAN and trunk plan

| VLAN | Saved name | Switch database | Configured access ports | Router subinterface / IP |
| --- | --- | --- | --- | --- |
| 10 | STAFF | Switch0 | Switch0: FastEthernet0/1, FastEthernet0/2 | Router0 FastEthernet0/0.10 (192.168.10.1/24) |
| 20 | GUEST | Switch0 | Switch0: FastEthernet0/3 | Router0 FastEthernet0/0.20 (192.168.20.1/24) |

### Explicit trunk ports

| Device | Port | Allowed VLAN configuration | Native VLAN setting | Channel group |
| --- | --- | --- | --- | --- |
| Switch0 | FastEthernet0/1 | Platform default | Platform default | — |
| Switch0 | FastEthernet0/24 | Platform default | Platform default | — |
