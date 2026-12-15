# prak 25 loop

[Packet Tracer file](../../labs/routing/routing-loop/prak%2025%20loop.pkt) · [Documentation index](../README.md)

Saved in Cisco Packet Tracer 8.2.2.0400. The topology contains 3 physical links.

## Topology

### Device inventory

| Device | Type | Packet Tracer model |
| --- | --- | --- |
| 1 | Router | Router-PT |
| 2 | Router | Router-PT |
| 3 | Router | Router-PT |

### Physical link map

| Device A | Port A | Device B | Port B | Medium | Cable detail |
| --- | --- | --- | --- | --- | --- |
| 1 | Serial2/0 | 2 | Serial2/0 | Serial | — |
| 2 | Serial3/0 | 3 | Serial2/0 | Serial | — |
| 3 | Serial3/0 | 1 | Serial3/0 | Serial | — |

## IPv4 address plan

| Device | Interface | IPv4 / prefix | Subnet | Default gateway | Evidence / role |
| --- | --- | --- | --- | --- | --- |
| 1 | Serial2/0 | 12.12.12.1/30 | 12.12.12.0/30 | — | IOS running-config |
| 1 | Serial3/0 | 13.13.13.1/30 | 13.13.13.0/30 | — | IOS running-config |
| 2 | Serial2/0 | 12.12.12.2/30 | 12.12.12.0/30 | — | IOS running-config |
| 2 | Serial3/0 | 23.23.23.1/30 | 23.23.23.0/30 | — | IOS running-config |
| 3 | Serial2/0 | 23.23.23.2/30 | 23.23.23.0/30 | — | IOS running-config |
| 3 | Serial3/0 | 13.13.13.2/30 | 13.13.13.0/30 | — | IOS running-config |

## VLAN and trunk plan

The snapshot records zero custom VLAN entries, explicit access VLAN assignments, or 802.1Q router subinterfaces.
