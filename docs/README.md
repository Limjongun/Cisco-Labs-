# Cisco Packet Tracer lab documentation

Each lab links to its Packet Tracer file, device inventory, physical port map, IPv4 addressing table, and saved VLAN or trunk details.

- [IPv4 address plan CSV](ipv4-address-plan.csv)
- [VLAN and trunk plan CSV](vlan-and-trunk-plan.csv)

## How to read the tables

These tables document the saved Cisco Packet Tracer configurations. Connectivity, neighbor states, and failover require simulator testing.

- IOS interface addresses come from the running configuration. End-device addresses come from saved port or device settings.
- A blank DHCP address indicates an enabled DHCP client with no populated lease address on the saved port.
- VLAN tables focus on custom VLANs and explicit switchport settings. A platform default label indicates a port setting without an override.
- Physical links describe saved cable endpoints. Wireless associations and current link state require simulator verification.
- Focused diagrams show selected connections. The corresponding cable tables include the full port map.

## Lab index

| Lab | Devices | Physical links | IPv4 records | VLAN IDs | Explicit trunks |
| --- | --- | --- | --- | --- | --- |
| [prak12OSPF.pkt](labs/prak12ospf.md) | 51 | 42 | 61 | 0 | 0 |
| [prak13vlan.pkt](labs/prak13vlan.md) | 4 | 3 | 4 | 2 | 2 |
| [prak14routevlan.pkt](labs/prak14routevlan.md) | 65 | 64 | 56 | 2 | 1 |
| [prak15 wireless rip.pkt](labs/prak15-wireless-rip.md) | 21 | 19 | 26 | 0 | 0 |
| [prak16 wireless rip.pkt](labs/prak16-wireless-rip.md) | 34 | 34 | 32 | 0 | 0 |
| [prak 17 RIP.pkt](labs/prak-17-rip.md) | 9 | 9 | 12 | 0 | 0 |
| [prak 18 EIGRP.pkt](labs/prak-18-eigrp.md) | 9 | 9 | 12 | 0 | 0 |
| [prak 19 ospf.pkt](labs/prak-19-ospf.md) | 15 | 15 | 20 | 0 | 0 |
| [prak 20 metric ospf.pkt](labs/prak-20-metric-ospf.md) | 4 | 4 | 8 | 0 | 0 |
| [prak 21 metric ospf multi area .pkt](labs/prak-21-metric-ospf-multi-area.md) | 26 | 30 | 60 | 0 | 0 |
| [prak 22 ospf multi area .pkt](labs/prak-22-ospf-multi-area.md) | 8 | 7 | 10 | 0 | 0 |
| [prak 23 ospf multi area 1 2 3 .pkt](labs/prak-23-ospf-multi-area-1-2-3.md) | 14 | 15 | 30 | 0 | 0 |
| [prak 24 inter vlan .pkt](labs/prak-24-inter-vlan.md) | 6 | 5 | 8 | 4 | 1 |
| [prak 24 inter vlan trunking (VTP) .pkt](labs/prak-24-inter-vlan-trunking-vtp.md) | 9 | 8 | 10 | 5 | 5 |
| [prak 24 inter vlan trunking DHCP server (VTP) .pkt](labs/prak-24-inter-vlan-trunking-dhcp-server-vtp.md) | 9 | 8 | 3 | 2 | 5 |
| [prak 25 HSRP .pkt](labs/prak-25-hsrp.md) | 5 | 4 | 6 | 0 | 0 |
| [prak 25 loop.pkt](labs/prak-25-loop.md) | 3 | 3 | 6 | 0 | 0 |
| [prak 26 etherchannel.pkt](labs/prak-26-etherchannel.md) | 4 | 8 | 0 | 0 | 24 |
| [prak 27 Acces control list.pkt](labs/prak-27-acces-control-list.md) | 8 | 7 | 8 | 0 | 0 |
| [prak 28 NAT.pkt](labs/prak-28-nat.md) | 9 | 8 | 9 | 0 | 0 |
