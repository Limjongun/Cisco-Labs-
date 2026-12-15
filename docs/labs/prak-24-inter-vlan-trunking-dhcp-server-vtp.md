# prak 24 inter vlan trunking DHCP server (VTP)

[Packet Tracer file](../../labs/switching/inter-vlan-routing/prak%2024%20inter%20vlan%20trunking%20DHCP%20server%20%28VTP%29%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 8 physical links.

## Topology

### Focused topology

```mermaid
flowchart TB
    N1["Router0"]
    N2["SW1"]
    N3["SW2"]
    N4["SW3"]
    N5["Server0"]
    N1 ---|"Ethernet"| N2
    N5 ---|"Ethernet"| N4
    N2 ---|"Ethernet"| N4
    N2 ---|"Ethernet"| N3
```

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| PC3 | PC | PC-PT |
| Router0 | Router | Router-PT |
| Server0 | Server | Server-PT |
| SW1 | Switch | 2960-24TT |
| SW2 | Switch | 2960-24TT |
| SW3 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | SW2 | FastEthernet0/3 | Copper | Straight-through |
| PC1 | FastEthernet0 | SW2 | FastEthernet0/9 | Copper | Straight-through |
| PC2 | FastEthernet0 | SW1 | FastEthernet0/8 | Copper | Straight-through |
| PC3 | FastEthernet0 | SW1 | FastEthernet0/2 | Copper | Straight-through |
| Router0 | FastEthernet0/0 | SW1 | FastEthernet0/24 | Copper | Straight-through |
| Server0 | FastEthernet0 | SW3 | FastEthernet0/2 | Copper | Straight-through |
| SW1 | FastEthernet0/22 | SW3 | FastEthernet0/1 | Copper | Straight-through |
| SW1 | FastEthernet0/23 | SW2 | FastEthernet0/1 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| Router0 | FastEthernet0/0.10 | 192.168.10.1/24 | 192.168.10.0/24 | — | IOS running-config / 802.1Q VLAN 10 |
| Router0 | FastEthernet0/0.20 | 192.168.20.1/24 | 192.168.20.0/24 | — | IOS running-config / 802.1Q VLAN 20 |
| Server0 | FastEthernet0 | 192.168.10.2/24 | 192.168.10.0/24 | 192.168.10.1 | Saved device port / Static |

### DHCP clients with no saved lease

| Device | Port type or interface | Saved gateway field |
| --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.20.1 |
| PC2 | FastEthernet0 | 192.168.20.1 |
| PC3 | FastEthernet0 | 192.168.10.1 |

## VLAN and trunk plan

| VLAN | Saved name | Switch database | Configured access ports | Router subinterface / IP |
| --- | --- | --- | --- | --- |
| 10 | HRD, VLAN0010 | SW1, SW2, SW3 | SW1: FastEthernet0/1, FastEthernet0/2, FastEthernet0/3, FastEthernet0/4, FastEthernet0/5; SW2: FastEthernet0/2, FastEthernet0/3, FastEthernet0/4, FastEthernet0/5, FastEthernet0/6; SW3: FastEthernet0/2 | Router0 FastEthernet0/0.10 (192.168.10.1/24) |
| 20 | IT, VLAN0020 | SW1, SW2, SW3 | SW1: FastEthernet0/6, FastEthernet0/7, FastEthernet0/8, FastEthernet0/9, FastEthernet0/10; SW2: FastEthernet0/7, FastEthernet0/8, FastEthernet0/9, FastEthernet0/10, FastEthernet0/11 | Router0 FastEthernet0/0.20 (192.168.20.1/24) |

### Explicit trunk ports

| Device | Port | Allowed VLAN configuration | Native VLAN setting | Channel group |
| --- | --- | --- | --- | --- |
| SW1 | FastEthernet0/22 | Platform default | Platform default | — |
| SW1 | FastEthernet0/23 | Platform default | Platform default | — |
| SW1 | FastEthernet0/24 | Platform default | Platform default | — |
| SW2 | FastEthernet0/1 | Platform default | Platform default | — |
| SW3 | FastEthernet0/1 | Platform default | Platform default | — |

## Configuration observations

- The saved VTP domain fields are blank. The tables describe the local VLAN database and switchport configuration.
