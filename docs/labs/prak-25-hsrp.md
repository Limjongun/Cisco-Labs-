# prak 25 HSRP

[Packet Tracer file](../../labs/redundancy/hsrp/prak%2025%20HSRP%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 4 physical links.

## Topology

### Focused topology

```mermaid
flowchart TB
    N1["Router0"]
    N2["Router1"]
    N3["Switch0"]
    N4["PC0"]
    N5["PC1"]
    N1 ---|"Ethernet"| N3
    N2 ---|"Ethernet"| N3
    N4 ---|"Ethernet"| N3
    N5 ---|"Ethernet"| N3
```

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| Router0 | Router | Router-PT |
| Router1 | Router | Router-PT |
| Switch0 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| Router0 | FastEthernet0/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| Router1 | FastEthernet0/0 | Switch0 | FastEthernet0/2 | Copper | Straight-through |
| Switch0 | FastEthernet0/3 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch0 | FastEthernet0/4 | PC1 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.1.10/24 | 192.168.1.0/24 | 192.168.1.254 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.1.20/24 | 192.168.1.0/24 | 192.168.1.254 | Saved device port / Static |
| Router0 | FastEthernet0/0 | 192.168.1.1/24 | 192.168.1.0/24 | — | IOS running-config |
| Router0 | FastEthernet0/0 | 192.168.1.254/24 | 192.168.1.0/24 | — | IOS running-config / HSRP virtual IP |
| Router1 | FastEthernet0/0 | 192.168.1.2/24 | 192.168.1.0/24 | — | IOS running-config |
| Router1 | FastEthernet0/0 | 192.168.1.254/24 | 192.168.1.0/24 | — | IOS running-config / HSRP virtual IP |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
