# prak 23 ospf multi area 1 2 3

[Packet Tracer file](../../labs/routing/ospf-multi-area/prak%2023%20ospf%20multi%20area%201%202%203%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 15 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| 1 | Router | Router-PT |
| 2 | Router | Router-PT |
| 3 | Router | Router-PT |
| 4 | Router | Router-PT |
| 5 | Router | Router-PT |
| 6 | Router | Router-PT |
| 7 | Router | Router-PT |
| 8 | Router | Router-PT |
| 14 | Router | Router-PT |
| 15 | Router | Router-PT |
| Router10 | Router | Router-PT |
| Router11 | Router | Router-PT |
| Router12 | Router | Router-PT |
| Router13 | Router | Router-PT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| 1 | Serial6/0 | 2 | Serial2/0 | Serial | — |
| 1 | Serial7/0 | 6 | Serial2/0 | Serial | — |
| 2 | Serial3/0 | 7 | Serial3/0 | Serial | — |
| 3 | Serial3/0 | 1 | Serial2/0 | Serial | — |
| 4 | Serial3/0 | 1 | Serial3/0 | Serial | — |
| 4 | Serial6/0 | 14 | Serial2/0 | Serial | — |
| 5 | Serial2/0 | 1 | Serial8/0 | Serial | — |
| 5 | Serial3/0 | Router10 | Serial2/0 | Serial | — |
| 6 | Serial3/0 | 7 | Serial2/0 | Serial | — |
| 8 | Serial2/0 | 4 | Serial2/0 | Serial | — |
| 8 | Serial3/0 | 3 | Serial2/0 | Serial | — |
| 8 | Serial6/0 | Router13 | Serial2/0 | Serial | — |
| 8 | Serial7/0 | Router12 | Serial2/0 | Serial | — |
| 14 | Serial3/0 | 15 | Serial2/0 | Serial | — |
| Router10 | Serial3/0 | Router11 | Serial2/0 | Serial | — |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| 1 | Serial2/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| 1 | Serial3/0 | 14.14.14.1/30 | 14.14.14.0/30 | — | IOS running-config |
| 1 | Serial6/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| 1 | Serial7/0 | 16.16.16.1/30 | 16.16.16.0/30 | — | IOS running-config |
| 1 | Serial8/0 | 15.15.15.1/30 | 15.15.15.0/30 | — | IOS running-config |
| 2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| 2 | Serial3/0 | 27.27.27.1/30 | 27.27.27.0/30 | — | IOS running-config |
| 3 | Serial2/0 | 38.38.38.1/30 | 38.38.38.0/30 | — | IOS running-config |
| 3 | Serial3/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |
| 4 | Serial2/0 | 48.48.48.2/30 | 48.48.48.0/30 | — | IOS running-config |
| 4 | Serial3/0 | 14.14.14.2/30 | 14.14.14.0/30 | — | IOS running-config |
| 4 | Serial6/0 | 84.84.84.1/30 | 84.84.84.0/30 | — | IOS running-config |
| 5 | Serial2/0 | 15.15.15.2/30 | 15.15.15.0/30 | — | IOS running-config |
| 5 | Serial3/0 | 50.50.50.1/30 | 50.50.50.0/30 | — | IOS running-config |
| 6 | Serial2/0 | 16.16.16.2/30 | 16.16.16.0/30 | — | IOS running-config |
| 6 | Serial3/0 | 67.67.67.1/30 | 67.67.67.0/30 | — | IOS running-config |
| 7 | Serial2/0 | 67.67.67.2/30 | 67.67.67.0/30 | — | IOS running-config |
| 7 | Serial3/0 | 27.27.27.2/30 | 27.27.27.0/30 | — | IOS running-config |
| 8 | Serial2/0 | 48.48.48.1/30 | 48.48.48.0/30 | — | IOS running-config |
| 8 | Serial3/0 | 38.38.38.2/30 | 38.38.38.0/30 | — | IOS running-config |
| 8 | Serial6/0 | 83.83.83.2/30 | 83.83.83.0/30 | — | IOS running-config |
| 8 | Serial7/0 | 82.82.82.2/30 | 82.82.82.0/30 | — | IOS running-config |
| 14 | Serial2/0 | 84.84.84.2/30 | 84.84.84.0/30 | — | IOS running-config |
| 14 | Serial3/0 | 89.89.89.1/30 | 89.89.89.0/30 | — | IOS running-config |
| 15 | Serial2/0 | 89.89.89.2/30 | 89.89.89.0/30 | — | IOS running-config |
| Router10 | Serial2/0 | 50.50.50.2/30 | 50.50.50.0/30 | — | IOS running-config |
| Router10 | Serial3/0 | 11.11.11.1/30 | 11.11.11.0/30 | — | IOS running-config |
| Router11 | Serial2/0 | 11.11.11.2/30 | 11.11.11.0/30 | — | IOS running-config |
| Router12 | Serial2/0 | 82.82.82.1/30 | 82.82.82.0/30 | — | IOS running-config |
| Router13 | Serial2/0 | 83.83.83.1/30 | 83.83.83.0/30 | — | IOS running-config |

### OSPF network statements

| Router | Process | Router ID | Network selector | Wildcard | Area |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 1.1.1.1 | 12.12.12.0 | 0.0.0.3 | 0 |
| 1 | 1 | 1.1.1.1 | 14.14.14.0 | 0.0.0.3 | 0 |
| 1 | 1 | 1.1.1.1 | 15.15.15.0 | 0.0.0.3 | 0 |
| 1 | 1 | 1.1.1.1 | 16.16.16.0 | 0.0.0.3 | 0 |
| 1 | 1 | 1.1.1.1 | 13.13.13.0 | 0.0.0.3 | 0 |
| 2 | 1 | 2.2.2.2 | 12.12.12.0 | 0.0.0.3 | 0 |
| 2 | 1 | 2.2.2.2 | 27.27.27.0 | 0.0.0.3 | 0 |
| 3 | 1 | 3.3.3.3 | 13.13.13.0 | 0.0.0.3 | 0 |
| 3 | 1 | 3.3.3.3 | 38.38.38.0 | 0.0.0.3 | 0 |
| 4 | 1 | 4.4.4.4 | 14.14.14.0 | 0.0.0.3 | 0 |
| 4 | 1 | 4.4.4.4 | 48.48.48.0 | 0.0.0.3 | 0 |
| 4 | 1 | 4.4.4.4 | 84.84.84.0 | 0.0.0.3 | 3 |
| 5 | 1 | 5.5.5.5 | 15.15.15.0 | 0.0.0.3 | 0 |
| 5 | 1 | 5.5.5.5 | 50.50.50.0 | 0.0.0.3 | 1 |
| 6 | 1 | 6.6.6.6 | 16.16.16.0 | 0.0.0.3 | 0 |
| 6 | 1 | 6.6.6.6 | 67.67.67.0 | 0.0.0.3 | 0 |
| 7 | 1 | 7.7.7.7 | 27.27.27.0 | 0.0.0.3 | 0 |
| 7 | 1 | 7.7.7.7 | 67.67.67.0 | 0.0.0.3 | 0 |
| 8 | 1 | 8.8.8.8 | 38.38.38.0 | 0.0.0.3 | 0 |
| 8 | 1 | 8.8.8.8 | 48.48.48.0 | 0.0.0.3 | 0 |
| 8 | 1 | 8.8.8.8 | 82.82.82.0 | 0.0.0.3 | 2 |
| 8 | 1 | 8.8.8.8 | 83.83.83.0 | 0.0.0.3 | 2 |
| 14 | 1 | 14.14.14.14 | 84.84.84.0 | 0.0.0.3 | 3 |
| 14 | 1 | 14.14.14.14 | 89.89.89.0 | 0.0.0.3 | 3 |
| 15 | 1 | 15.15.15.15 | 89.89.89.0 | 0.0.0.3 | 3 |
| Router10 | 1 | 10.10.10.10 | 50.50.50.0 | 0.0.0.3 | 1 |
| Router10 | 1 | 10.10.10.10 | 11.11.11.0 | 0.0.0.3 | 1 |
| Router11 | 1 | 11.11.11.11 | 11.11.11.0 | 0.0.0.3 | 1 |
| Router12 | 1 | 12.12.12.12 | 82.82.82.0 | 0.0.0.3 | 2 |
| Router13 | 1 | 13.13.13.13 | 83.83.83.0 | 0.0.0.3 | 2 |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
