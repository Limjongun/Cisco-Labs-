# prak 26 etherchannel

[Packet Tracer file](../../labs/switching/etherchannel/prak%2026%20etherchannel.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 8 physical links.

## Topology

### Focused topology

```mermaid
flowchart TB
    N1["Switch 1"]
    N2["Switch 2"]
    N3["Switch 3"]
    N4["Switch 4"]
    N1 ---|"2 Ethernet links"| N2
    N1 ---|"2 Ethernet links"| N3
    N2 ---|"2 Ethernet links"| N4
    N3 ---|"2 Ethernet links"| N4
```

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| 1 | Switch | 2960-24TT |
| 2 | Switch | 2960-24TT |
| 3 | Switch | 2960-24TT |
| 4 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| 1 | FastEthernet0/1 | 2 | FastEthernet0/1 | Copper | Straight-through |
| 1 | FastEthernet0/2 | 2 | FastEthernet0/2 | Copper | Straight-through |
| 1 | FastEthernet0/3 | 3 | FastEthernet0/1 | Copper | Straight-through |
| 1 | FastEthernet0/4 | 3 | FastEthernet0/2 | Copper | Straight-through |
| 2 | FastEthernet0/3 | 4 | FastEthernet0/1 | Copper | Straight-through |
| 2 | FastEthernet0/4 | 4 | FastEthernet0/2 | Copper | Straight-through |
| 3 | FastEthernet0/3 | 4 | FastEthernet0/3 | Copper | Straight-through |
| 3 | FastEthernet0/4 | 4 | FastEthernet0/4 | Copper | Straight-through |

## IPv4 address plan

The inspected settings contain zero populated interface IPv4 addresses.

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.

### Explicit trunk ports

| Device | Port | Allowed VLAN configuration | Native VLAN setting | Channel group |
| --- | --- | --- | --- | --- |
| 1 | Port-channel1 | Platform default | Platform default | — |
| 1 | Port-channel2 | Platform default | Platform default | — |
| 1 | FastEthernet0/1 | Platform default | Platform default | 1 mode active |
| 1 | FastEthernet0/2 | Platform default | Platform default | 1 mode active |
| 1 | FastEthernet0/3 | Platform default | Platform default | 2 mode active |
| 1 | FastEthernet0/4 | Platform default | Platform default | 2 mode active |
| 2 | Port-channel1 | Platform default | Platform default | — |
| 2 | Port-channel3 | Platform default | Platform default | — |
| 2 | FastEthernet0/1 | Platform default | Platform default | 1 mode active |
| 2 | FastEthernet0/2 | Platform default | Platform default | 1 mode active |
| 2 | FastEthernet0/3 | Platform default | Platform default | 3 mode active |
| 2 | FastEthernet0/4 | Platform default | Platform default | 3 mode active |
| 3 | Port-channel2 | Platform default | Platform default | — |
| 3 | Port-channel4 | Platform default | Platform default | — |
| 3 | FastEthernet0/1 | Platform default | Platform default | 2 mode active |
| 3 | FastEthernet0/2 | Platform default | Platform default | 2 mode active |
| 3 | FastEthernet0/3 | Platform default | Platform default | 4 mode active |
| 3 | FastEthernet0/4 | Platform default | Platform default | 4 mode active |
| 4 | Port-channel3 | Platform default | Platform default | — |
| 4 | Port-channel4 | Platform default | Platform default | — |
| 4 | FastEthernet0/1 | Platform default | Platform default | 3 mode active |
| 4 | FastEthernet0/2 | Platform default | Platform default | 3 mode active |
| 4 | FastEthernet0/3 | Platform default | Platform default | 4 mode active |
| 4 | FastEthernet0/4 | Platform default | Platform default | 4 mode active |
