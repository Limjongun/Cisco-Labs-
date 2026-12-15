# prak 20 metric ospf

[Packet Tracer file](../../labs/routing/ospf-cost/prak%2020%20metric%20ospf.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 4 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| R4 | Router | Router-PT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| R1 | Serial2/0 | R2 | Serial2/0 | Serial | — |
| R1 | Serial3/0 | R4 | Serial2/0 | Serial | — |
| R2 | Serial3/0 | R3 | Serial2/0 | Serial | — |
| R4 | Serial3/0 | R3 | Serial3/0 | Serial | — |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 14.14.14.1/30 | 14.14.14.0/30 | — | IOS running-config |
| R2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | Serial2/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 34.34.34.1/30 | 34.34.34.0/30 | — | IOS running-config |
| R4 | Serial2/0 | 14.14.14.2/30 | 14.14.14.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 34.34.34.2/30 | 34.34.34.0/30 | — | IOS running-config |

### OSPF network statements

| Router | Process | Router ID | Network selector | Wildcard | Area |
| --- | --- | --- | --- | --- | --- |
| R1 | 1 | 1.1.1.1 | 12.12.12.0 | 0.0.0.3 | 0 |
| R1 | 1 | 1.1.1.1 | 14.14.14.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 12.12.12.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 23.23.23.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 23.23.23.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 34.34.34.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 14.14.14.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 34.34.34.0 | 0.0.0.3 | 0 |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
