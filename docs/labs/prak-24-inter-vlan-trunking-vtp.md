# prak 24 inter vlan trunking (VTP)

[Packet Tracer file](../../labs/switching/inter-vlan-routing/prak%2024%20inter%20vlan%20trunking%20%28VTP%29%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 8 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| PC3 | PC | PC-PT |
| PC4 | PC | PC-PT |
| PC5 | PC | PC-PT |
| Router0 | Router | Router-PT |
| Switch2 | Switch | 2960-24TT |
| Switch4 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| Router0 | FastEthernet0/0 | Switch2 | FastEthernet0/21 | Copper | Straight-through |
| Switch2 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/7 | PC1 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/12 | PC2 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/17 | PC3 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/22 | Switch4 | FastEthernet0/1 | Copper | Straight-through |
| Switch4 | FastEthernet0/4 | PC4 | FastEthernet0 | Copper | Straight-through |
| Switch4 | FastEthernet0/9 | PC5 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.10.2/24 | 192.168.10.0/24 | 192.168.10.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.20.2/24 | 192.168.20.0/24 | 192.168.20.1 | Saved device port / Static |
| PC2 | FastEthernet0 | 192.168.30.2/24 | 192.168.30.0/24 | 192.168.30.1 | Saved device port / Static |
| PC3 | FastEthernet0 | 192.168.40.2/24 | 192.168.40.0/24 | 192.168.40.1 | Saved device port / Static |
| PC4 | FastEthernet0 | 192.168.10.3/24 | 192.168.10.0/24 | 192.168.10.1 | Saved device port / Static |
| PC5 | FastEthernet0 | 192.168.20.3/24 | 192.168.20.0/24 | 192.168.20.1 | Saved device port / Static |
| Router0 | FastEthernet0/0.10 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config / 802.1Q VLAN 10 |
| Router0 | FastEthernet0/0.20 | 192.168.20.1/24 | 192.168.20.0/24 | — | IOS running-config / 802.1Q VLAN 20 |
| Router0 | FastEthernet0/0.30 | 192.168.30.1/24 | 192.168.30.0/24 | — | IOS running-config / 802.1Q VLAN 30 |
| Router0 | FastEthernet0/0.40 | 192.168.40.1/24 | 192.168.40.0/24 | — | IOS running-config / 802.1Q VLAN 40 |

## VLAN and trunk plan

| VLAN | Saved name | Switch database | Configured access ports | Router subinterface / IP |
| --- | --- | --- | --- | --- |
| 10 | HRD, VLAN0010 | Switch2, Switch4 | Switch2: FastEthernet0/1, FastEthernet0/2, FastEthernet0/3, FastEthernet0/4, FastEthernet0/5; Switch4: FastEthernet0/2, FastEthernet0/3, FastEthernet0/4, FastEthernet0/5, FastEthernet0/6 | Router0 FastEthernet0/0.10 (192.168.10.1/24) |
| 20 | IT, VLAN0020 | Switch2, Switch4 | Switch2: FastEthernet0/6, FastEthernet0/7, FastEthernet0/8, FastEthernet0/9, FastEthernet0/10; Switch4: FastEthernet0/7, FastEthernet0/8, FastEthernet0/9, FastEthernet0/10, FastEthernet0/11 | Router0 FastEthernet0/0.20 (192.168.20.1/24) |
| 29 | VLAN0029 | Switch4 | — | — |
| 30 | SALES, VLAN0030 | Switch2, Switch4 | Switch2: FastEthernet0/11, FastEthernet0/12, FastEthernet0/13, FastEthernet0/14, FastEthernet0/15 | Router0 FastEthernet0/0.30 (192.168.30.1/24) |
| 40 | VLAN0040, akuntasi | Switch2, Switch4 | Switch2: FastEthernet0/16, FastEthernet0/17, FastEthernet0/18, FastEthernet0/19, FastEthernet0/20 | Router0 FastEthernet0/0.40 (192.168.40.1/24) |

### Explicit trunk ports

| Device | Port | Allowed VLAN configuration | Native VLAN setting | Channel group |
| --- | --- | --- | --- | --- |
| Switch2 | FastEthernet0/21 | Platform default | Platform default | — |
| Switch2 | FastEthernet0/22 | Platform default | Platform default | — |
| Switch2 | FastEthernet0/23 | Platform default | Platform default | — |
| Switch2 | FastEthernet0/24 | Platform default | Platform default | — |
| Switch4 | FastEthernet0/1 | Platform default | Platform default | — |

## Configuration observations

- The saved VTP domain fields are blank. The tables describe the local VLAN database and switchport configuration.
