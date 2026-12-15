# prak 21 metric ospf multi area

[Packet Tracer file](../../labs/routing/ospf-multi-area/prak%2021%20metric%20ospf%20multi%20area%20.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 30 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| R1 | Router | Router-PT |
| R2 | Router | Router-PT |
| R3 | Router | Router-PT |
| R4 | Router | Router-PT |
| R5 | Router | Router-PT |
| R6 | Router | Router-PT |
| R7 | Router | Router-PT |
| R8 | Router | Router-PT |
| R9 | Router | Router-PT |
| R10 | Router | Router-PT |
| R12 | Router | Router-PT |
| R13 | Router | Router-PT |
| R14 | Router | Router-PT |
| R15 | Router | Router-PT |
| R16 | Router | Router-PT |
| R17 | Router | Router-PT |
| R18 | Router | Router-PT |
| R19 | Router | Router-PT |
| R20 | Router | Router-PT |
| R21 | Router | Router-PT |
| R22 | Router | Router-PT |
| R23 | Router | Router-PT |
| R24 | Router | Router-PT |
| R25 | Router | Router-PT |
| R26 | Router | Router-PT |
| Router11 | Router | Router-PT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| R1 | Serial2/0 | R2 | Serial3/0 | Serial | — |
| R1 | Serial6/0 | R25 | Serial2/0 | Serial | — |
| R2 | Serial2/0 | R5 | Serial2/0 | Serial | — |
| R2 | Serial6/0 | R3 | Serial2/0 | Serial | — |
| R3 | Serial6/0 | R16 | Serial2/0 | Serial | — |
| R4 | Serial2/0 | R1 | Serial3/0 | Serial | — |
| R4 | Serial3/0 | R3 | Serial3/0 | Serial | — |
| R4 | Serial6/0 | R21 | Serial2/0 | Serial | — |
| R4 | Serial7/0 | R19 | Serial2/0 | Serial | — |
| R4 | Serial8/0 | R20 | Serial2/0 | Serial | — |
| R5 | Serial3/0 | R6 | Serial2/0 | Serial | — |
| R5 | Serial6/0 | R7 | Serial2/0 | Serial | — |
| R6 | Serial3/0 | R8 | Serial2/0 | Serial | — |
| R6 | Serial6/0 | R26 | Serial2/0 | Serial | — |
| R7 | Serial3/0 | R8 | Serial3/0 | Serial | — |
| R7 | Serial6/0 | R9 | Serial2/0 | Serial | — |
| R8 | Serial6/0 | R12 | Serial2/0 | Serial | — |
| R8 | Serial7/0 | Router11 | Serial2/0 | Serial | — |
| R8 | Serial8/0 | R10 | Serial2/0 | Serial | — |
| R10 | Serial3/0 | R15 | Serial2/0 | Serial | — |
| R12 | Serial3/0 | R14 | Serial2/0 | Serial | — |
| R13 | Serial6/0 | R14 | Serial3/0 | Serial | — |
| R15 | Serial3/0 | R13 | Serial3/0 | Serial | — |
| R16 | Serial3/0 | R17 | Serial2/0 | Serial | — |
| R16 | Serial6/0 | R18 | Serial2/0 | Serial | — |
| R22 | Serial2/0 | R19 | Serial3/0 | Serial | — |
| R22 | Serial3/0 | R21 | Serial3/0 | Serial | — |
| R22 | Serial6/0 | R23 | Serial2/0 | Serial | — |
| R22 | Serial7/0 | R24 | Serial2/0 | Serial | — |
| Router11 | Serial3/0 | R13 | Serial2/0 | Serial | — |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| R1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| R1 | Serial3/0 | 14.14.14.1/30 | 14.14.14.0/30 | — | IOS running-config |
| R1 | Serial6/0 | 125.125.125.1/30 | 125.125.125.0/30 | — | IOS running-config |
| R2 | Serial2/0 | 25.25.25.1/30 | 25.25.25.0/30 | — | IOS running-config |
| R2 | Serial3/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| R2 | Serial6/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | Serial2/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| R3 | Serial3/0 | 34.34.34.1/30 | 34.34.34.0/30 | — | IOS running-config |
| R3 | Serial6/0 | 36.36.36.1/30 | 36.36.36.0/30 | — | IOS running-config |
| R4 | Serial2/0 | 14.14.14.2/30 | 14.14.14.0/30 | — | IOS running-config |
| R4 | Serial3/0 | 34.34.34.2/30 | 34.34.34.0/30 | — | IOS running-config |
| R4 | Serial6/0 | 41.41.41.1/30 | 41.41.41.0/30 | — | IOS running-config |
| R4 | Serial7/0 | 49.49.49.1/30 | 49.49.49.0/30 | — | IOS running-config |
| R4 | Serial8/0 | 40.40.40.1/30 | 40.40.40.0/30 | — | IOS running-config |
| R5 | Serial2/0 | 25.25.25.2/30 | 25.25.25.0/30 | — | IOS running-config |
| R5 | Serial3/0 | 56.56.56.1/30 | 56.56.56.0/30 | — | IOS running-config |
| R5 | Serial6/0 | 57.57.57.1/30 | 57.57.57.0/30 | — | IOS running-config |
| R6 | Serial2/0 | 56.56.56.2/30 | 56.56.56.0/30 | — | IOS running-config |
| R6 | Serial3/0 | 68.68.68.1/30 | 68.68.68.0/30 | — | IOS running-config |
| R6 | Serial6/0 | 66.66.66.1/30 | 66.66.66.0/30 | — | IOS running-config |
| R7 | Serial2/0 | 57.57.57.2/30 | 57.57.57.0/30 | — | IOS running-config |
| R7 | Serial3/0 | 78.78.78.1/30 | 78.78.78.0/30 | — | IOS running-config |
| R7 | Serial6/0 | 79.79.79.1/30 | 79.79.79.0/30 | — | IOS running-config |
| R8 | Serial2/0 | 68.68.68.2/30 | 68.68.68.0/30 | — | IOS running-config |
| R8 | Serial3/0 | 78.78.78.2/30 | 78.78.78.0/30 | — | IOS running-config |
| R8 | Serial6/0 | 82.82.82.1/30 | 82.82.82.0/30 | — | IOS running-config |
| R8 | Serial7/0 | 81.81.81.1/30 | 81.81.81.0/30 | — | IOS running-config |
| R8 | Serial8/0 | 80.80.80.1/30 | 80.80.80.0/30 | — | IOS running-config |
| R9 | Serial2/0 | 79.79.79.2/30 | 79.79.79.0/30 | — | IOS running-config |
| R10 | Serial2/0 | 80.80.80.1/30 | 80.80.80.0/30 | — | IOS running-config |
| R10 | Serial3/0 | 105.105.105.1/30 | 105.105.105.0/30 | — | IOS running-config |
| R12 | Serial2/0 | 82.82.82.2/30 | 82.82.82.0/30 | — | IOS running-config |
| R12 | Serial3/0 | 214.214.214.1/30 | 214.214.214.0/30 | — | IOS running-config |
| R13 | Serial2/0 | 113.113.113.2/30 | 113.113.113.0/30 | — | IOS running-config |
| R13 | Serial3/0 | 135.135.135.1/30 | 135.135.135.0/30 | — | IOS running-config |
| R13 | Serial6/0 | 27.27.27.1/30 | 27.27.27.0/30 | — | IOS running-config |
| R14 | Serial2/0 | 214.214.214.2/30 | 214.214.214.0/30 | — | IOS running-config |
| R14 | Serial3/0 | 27.27.27.2/30 | 27.27.27.0/30 | — | IOS running-config |
| R15 | Serial2/0 | 105.105.105.2/30 | 105.105.105.0/30 | — | IOS running-config |
| R15 | Serial3/0 | 135.135.135.2/30 | 135.135.135.0/30 | — | IOS running-config |
| R16 | Serial2/0 | 36.36.36.2/30 | 36.36.36.0/30 | — | IOS running-config |
| R16 | Serial3/0 | 67.67.67.1/30 | 67.67.67.0/30 | — | IOS running-config |
| R16 | Serial6/0 | 68.68.68.1/30 | 68.68.68.0/30 | — | IOS running-config |
| R17 | Serial2/0 | 67.67.67.2/8 | 67.0.0.0/8 | — | IOS running-config |
| R18 | Serial2/0 | 68.68.68.2/30 | 68.68.68.0/30 | — | IOS running-config |
| R19 | Serial2/0 | 49.49.49.2/30 | 49.49.49.0/30 | — | IOS running-config |
| R19 | Serial3/0 | 29.29.29.1/30 | 29.29.29.0/30 | — | IOS running-config |
| R20 | Serial2/0 | 40.40.40.2/30 | 40.40.40.0/30 | — | IOS running-config |
| R21 | Serial2/0 | 41.41.41.2/30 | 41.41.41.0/30 | — | IOS running-config |
| R21 | Serial3/0 | 212.212.212.1/30 | 212.212.212.0/30 | — | IOS running-config |
| R22 | Serial2/0 | 29.29.29.2/30 | 29.29.29.0/30 | — | IOS running-config |
| R22 | Serial3/0 | 212.212.212.2/30 | 212.212.212.0/30 | — | IOS running-config |
| R22 | Serial6/0 | 55.55.55.1/30 | 55.55.55.0/30 | — | IOS running-config |
| R22 | Serial7/0 | 46.46.46.1/30 | 46.46.46.0/30 | — | IOS running-config |
| R23 | Serial2/0 | 55.55.55.2/30 | 55.55.55.0/30 | — | IOS running-config |
| R24 | Serial2/0 | 46.46.46.2/30 | 46.46.46.0/30 | — | IOS running-config |
| R25 | Serial2/0 | 125.125.125.2/30 | 125.125.125.0/30 | — | IOS running-config |
| R26 | Serial2/0 | 66.66.66.2/30 | 66.66.66.0/30 | — | IOS running-config |
| Router11 | Serial2/0 | 81.81.81.2/30 | 81.81.81.0/30 | — | IOS running-config |
| Router11 | Serial3/0 | 113.113.113.1/30 | 113.113.113.0/30 | — | IOS running-config |

### OSPF network statements

| Router | Process | Router ID | Network selector | Wildcard | Area |
| --- | --- | --- | --- | --- | --- |
| R1 | 1 | 1.1.1.1 | 12.12.12.0 | 0.0.0.3 | 0 |
| R1 | 1 | 1.1.1.1 | 125.125.125.0 | 0.0.0.3 | 0 |
| R1 | 1 | 1.1.1.1 | 14.14.14.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 12.12.12.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 23.23.23.0 | 0.0.0.3 | 0 |
| R2 | 1 | 2.2.2.2 | 25.25.25.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 36.36.36.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 34.34.34.0 | 0.0.0.3 | 0 |
| R3 | 1 | 3.3.3.3 | 23.23.23.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 14.14.14.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 34.34.34.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 40.40.40.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 41.41.41.0 | 0.0.0.3 | 0 |
| R4 | 1 | 4.4.4.4 | 49.49.49.0 | 0.0.0.3 | 0 |
| R5 | 1 | 5.5.5.5 | 25.25.25.0 | 0.0.0.3 | 0 |
| R5 | 1 | 5.5.5.5 | 56.56.56.0 | 0.0.0.3 | 0 |
| R5 | 1 | 5.5.5.5 | 57.57.57.0 | 0.0.0.3 | 0 |
| R6 | 1 | 6.6.6.6 | 66.66.66.0 | 0.0.0.3 | 1 |
| R6 | 1 | 6.6.6.6 | 56.56.56.0 | 0.0.0.3 | 0 |
| R6 | 1 | 6.6.6.6 | 68.68.68.0 | 0.0.0.3 | 0 |
| R7 | 1 | 7.7.7.7 | 57.57.57.0 | 0.0.0.3 | 0 |
| R7 | 1 | 7.7.7.7 | 78.78.78.0 | 0.0.0.3 | 0 |
| R7 | 1 | 7.7.7.7 | 79.79.79.0 | 0.0.0.3 | 1 |
| R8 | 1 | 8.8.8.8 | 68.68.68.0 | 0.0.0.3 | 0 |
| R8 | 1 | 8.8.8.8 | 58.58.58.0 | 0.0.0.3 | 0 |
| R8 | 1 | 8.8.8.8 | 78.78.78.0 | 0.0.0.3 | 0 |
| R8 | 1 | 8.8.8.8 | 82.82.82.0 | 0.0.0.3 | 1 |
| R8 | 1 | 8.8.8.8 | 80.80.80.0 | 0.0.0.3 | 1 |
| R8 | 1 | 8.8.8.8 | 81.81.81.0 | 0.0.0.3 | 1 |
| R9 | 1 | 9.9.9.9 | 79.79.79.0 | 0.0.0.3 | 1 |
| R12 | 1 | 12.12.12.12 | 214.214.214.0 | 0.0.0.3 | 2 |
| R12 | 1 | 12.12.12.12 | 82.82.82.0 | 0.0.0.3 | 1 |
| R14 | 1 | 14.14.14.14 | 214.214.214.0 | 0.0.0.3 | 1 |
| R14 | 1 | 14.14.14.14 | 27.27.27.0 | 0.0.0.3 | 1 |
| R20 | 1 | — | 40.40.40.0 | 0.0.0.3 | 0 |
| R26 | 1 | 26.26.26.26 | 66.66.66.0 | 0.0.0.3 | 1 |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.

## Configuration observations

- R8 Serial8/0 and R10 Serial2/0 share 80.80.80.1/30 on the same serial link.
- The serial link R16 Serial3/0 to R17 Serial2/0 uses different saved subnets (67.67.67.0/30 and 67.0.0.0/8).
