# prak 24 inter vlan

[Packet Tracer file](../../labs/switching/inter-vlan-routing/prak%2024%20inter%20vlan%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 5 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PCAKUNTASI | PC | PC-PT |
| PCHR | PC | PC-PT |
| PCIT | PC | PC-PT |
| PCSALES | PC | PC-PT |
| Router0 | Router | Router-PT |
| Switch0 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| PCAKUNTASI | FastEthernet0 | Switch0 | FastEthernet0/4 | Copper | Straight-through |
| PCHR | FastEthernet0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| PCIT | FastEthernet0 | Switch0 | FastEthernet0/2 | Copper | Straight-through |
| PCSALES | FastEthernet0 | Switch0 | FastEthernet0/3 | Copper | Straight-through |
| Router0 | FastEthernet0/0 | Switch0 | FastEthernet0/24 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PCAKUNTASI | FastEthernet0 | 192.168.40.2/24 | 192.168.40.0/24 | 192.168.40.1 | Saved device port / Static |
| PCHR | FastEthernet0 | 192.168.10.2/24 | 192.168.10.0/24 | 192.168.10.1 | Saved device port / Static |
| PCIT | FastEthernet0 | 192.168.20.2/24 | 192.168.20.0/24 | 192.168.20.1 | Saved device port / Static |
| PCSALES | FastEthernet0 | 192.168.30.2/24 | 192.168.30.0/24 | 192.168.30.1 | Saved device port / Static |
| Router0 | FastEthernet0/0.10 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config / 802.1Q VLAN 10 |
| Router0 | FastEthernet0/0.20 | 192.168.20.1/24 | 192.168.20.0/24 | — | IOS running-config / 802.1Q VLAN 20 |
| Router0 | FastEthernet0/0.30 | 192.168.30.1/24 | 192.168.30.0/24 | — | IOS running-config / 802.1Q VLAN 30 |
| Router0 | FastEthernet0/0.40 | 192.168.40.1/24 | 192.168.40.0/24 | — | IOS running-config / 802.1Q VLAN 40 |

## VLAN and trunk plan

| VLAN | Saved name | Switch database | Configured access ports | Router subinterface / IP |
| --- | --- | --- | --- | --- |
| 10 | HRD | Switch0 | Switch0: FastEthernet0/1 | Router0 FastEthernet0/0.10 (192.168.10.1/24) |
| 20 | IT | Switch0 | Switch0: FastEthernet0/2 | Router0 FastEthernet0/0.20 (192.168.20.1/24) |
| 30 | SALES | Switch0 | Switch0: FastEthernet0/3 | Router0 FastEthernet0/0.30 (192.168.30.1/24) |
| 40 | AKUNTASI | Switch0 | Switch0: FastEthernet0/4 | Router0 FastEthernet0/0.40 (192.168.40.1/24) |

### Explicit trunk ports

| Device | Port | Allowed VLAN configuration | Native VLAN setting | Channel group |
| --- | --- | --- | --- | --- |
| Switch0 | FastEthernet0/24 | Platform default | Platform default | — |
