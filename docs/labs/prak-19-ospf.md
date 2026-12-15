# prak 19 ospf

[Packet Tracer file](../../labs/routing/ospf-single-area/prak%2019%20ospf.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 15 physical links.

## Topology

### Focused topology

```mermaid
flowchart TB
    N1["R1"]
    N2["R2"]
    N3["R3"]
    N4["R4"]
    N5["R5"]
    N1 ---|"12.12.12.0/30"| N2
    N2 ---|"24.24.24.0/30"| N4
    N2 ---|"23.23.23.0/30"| N3
    N3 ---|"35.35.35.0/30"| N5
    N3 ---|"34.34.34.0/30"| N4
```

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| PC0 | PC | PC-PT |
| PC1 | PC | PC-PT |
| PC2 | PC | PC-PT |
| PC3 | PC | PC-PT |
| PC4 | PC | PC-PT |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| R4 | Router | Router-PT |
| R5 | Router | Router-PT |
| Switch0 | Switch | 2960-24TT |
| Switch1 | Switch | 2960-24TT |
| Switch2 | Switch | 2960-24TT |
| Switch3 | Switch | 2960-24TT |
| Switch4 | Switch | 2960-24TT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| R1 | FastEthernet0/0 | Switch0 | FastEthernet0/1 | Copper | Straight-through |
| R1 | Serial2/0 | R2 | Serial2/0 | Serial | — |
| R2 | FastEthernet0/0 | Switch3 | FastEthernet0/1 | Copper | Straight-through |
| R2 | Serial3/0 | R4 | Serial2/0 | Serial | — |
| R3 | FastEthernet0/0 | Switch4 | FastEthernet0/1 | Copper | Straight-through |
| R3 | Serial3/0 | R2 | Serial6/0 | Serial | — |
| R3 | Serial6/0 | R5 | Serial2/0 | Serial | — |
| R4 | FastEthernet0/0 | Switch1 | FastEthernet0/1 | Copper | Straight-through |
| R4 | Serial3/0 | R3 | Serial2/0 | Serial | — |
| R5 | FastEthernet0/0 | Switch2 | FastEthernet0/1 | Copper | Straight-through |
| Switch0 | FastEthernet0/2 | PC0 | FastEthernet0 | Copper | Straight-through |
| Switch1 | FastEthernet0/2 | PC3 | FastEthernet0 | Copper | Straight-through |
| Switch2 | FastEthernet0/2 | PC4 | FastEthernet0 | Copper | Straight-through |
| Switch3 | FastEthernet0/2 | PC1 | FastEthernet0 | Copper | Straight-through |
| Switch4 | FastEthernet0/2 | PC2 | FastEthernet0 | Copper | Straight-through |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.11.2/24 | 192.168.11.0/24 | 192.168.11.1 | Saved device port / Static |
| PC1 | FastEthernet0 | 192.168.12.2/24 | 192.168.12.0/24 | 192.168.12.1 | Saved device port / Static |
| PC2 | FastEthernet0 | 192.168.13.2/24 | 192.168.13.0/24 | 192.168.13.1 | Saved device port / Static |
| PC3 | FastEthernet0 | 192.168.14.2/24 | 192.168.14.0/24 | 192.168.14.1 | Saved device port / Static |
| PC4 | FastEthernet0 | 192.168.15.2/24 | 192.168.15.0/24 | 192.168.15.1 | Saved device port / Static |
| R1 | FastEthernet0/0 | 192.168.11.1/24 | 192.168.11.0/24 | — | IOS running-config |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | FastEthernet0/0 | 192.168.12.1/24 | 192.168.12.0/24 | — | IOS running-config |
| R2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 24.24.24.1/30 | 24.24.24.0/30 | — | IOS running-config |
| R2 | Serial6/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | FastEthernet0/0 | 192.168.13.1/24 | 192.168.13.0/24 | — | IOS running-config |
| R3 | Serial2/0 | 34.34.34.1/30 | 34.34.34.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | Serial6/0 | 35.35.35.1/30 | 35.35.35.0/30 | — | IOS running-config |
| R4 | FastEthernet0/0 | 192.168.14.1/24 | 192.168.14.0/24 | — | IOS running-config |
| R4 | Serial2/0 | 24.24.24.2/30 | 24.24.24.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 34.34.34.2/30 | 34.34.34.0/30 | — | IOS running-config |
| R5 | FastEthernet0/0 | 192.168.15.1/24 | 192.168.15.0/24 | — | IOS running-config |
| R5 | Serial2/0 | 35.35.35.1/30 | 35.35.35.0/30 | — | IOS running-config |

### OSPF network statements

| Router | Process | Router ID | Network selector | Wildcard | Area |
| --- | --- | --- | --- | --- | --- |
| R1 | 1 | 1.1.1.1 | 192.168.11.0 | 0.0.0.255 | 0 |
| R1 | 1 | 1.1.1.1 | 12.12.12.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 192.168.12.0 | 0.0.0.255 | 0 |
| R2 | 1 | 2.2.2.2 | 12.12.12.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 23.23.23.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 24.24.24.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 192.168.13.0 | 0.0.0.255 | 0 |
| R3 | 1 | 3.3.3.3 | 23.23.23.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 34.34.34.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 35.35.35.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 192.168.14.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 24.24.24.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 192.168.14.0 | 0.0.0.255 | 0 |
| R4 | 1 | 4.4.4.4 | 34.34.34.0 | 0.0.0.3 | 0 |
| R5 | 1 | 5.5.5.5 | 192.168.15.0 | 0.0.0.255 | 0 |
| R5 | 1 | 5.5.5.5 | 35.35.35.0 | 0.0.0.3 | 0 |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.

## Configuration observations

- R3 Serial6/0 and R5 Serial2/0 share 35.35.35.1/30 on the same serial link.
- The five routers have empty startup configuration sections in this snapshot.
