# prak 28 NAT

[Packet Tracer file](../../labs/services/nat/prak%2028%20NAT.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 8 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| EXT-S1 | Server | Server-PT |
| INT-S1 | Server | Server-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| R1 | Router | 2811 |
| SP1 | Router | 2811 |
| SW1 | Switch | 2960-24TT |
| SW2 | Switch | 2960-24TT |
| SW3 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| EXT-S1 | FastEthernet0 | SW3 | FastEthernet0/1 | Copper | Straight-through |
| INT-S1 | FastEthernet0 | SW1 | FastEthernet0/2 | Copper | Straight-through |
| PC1 | FastEthernet0 | SW2 | FastEthernet0/2 | Copper | Straight-through |
| PC2 | FastEthernet0 | SW2 | FastEthernet0/3 | Copper | Straight-through |
| R1 | FastEthernet0/1 | SW1 | FastEthernet0/1 | Copper | Straight-through |
| R1 | FastEthernet1/0 | SW2 | FastEthernet0/1 | Copper | Straight-through |
| SP1 | FastEthernet0/0 | R1 | FastEthernet0/0 | Copper | Straight-through |
| SW3 | FastEthernet0/2 | SP1 | FastEthernet0/1 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| EXT-S1 | FastEthernet0 | 203.0.113.20/28 | 203.0.113.16/28 | 203.0.113.17 | Saved device port / Static |
| INT-S1 | FastEthernet0 | 10.0.1.10/24 | 10.0.1.0/24 | 10.0.1.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 10.0.2.10/24 | 10.0.2.0/24 | 10.0.2.1 | Saved device port / Static |
| PC2 | FastEthernet0 | 10.0.2.11/24 | 10.0.2.0/24 | 10.0.2.1 | Saved device port / Static |
| R1 | FastEthernet0/0 | 203.0.113.2/28 | 203.0.113.0/28 | — | IOS running-config |
| R1 | FastEthernet0/1 | 10.0.1.1/24 | 10.0.1.0/24 | — | IOS running-config |
| R1 | FastEthernet1/0 | 10.0.2.1/24 | 10.0.2.0/24 | — | IOS running-config |
| SP1 | FastEthernet0/0 | 203.0.113.1/28 | 203.0.113.0/28 | — | IOS running-config |
| SP1 | FastEthernet0/1 | 203.0.113.17/28 | 203.0.113.16/28 | — | IOS running-config |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.

## Configuration observations

- This snapshot captures addressing and connectivity for NAT practice. Translation rules require separate verification.
