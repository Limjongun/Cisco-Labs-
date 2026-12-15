# Cisco Labs

Cisco Packet Tracer labs for routing and switching practice.

## Lab index

[Topology, IPv4 address plans, and VLAN documentation](docs/README.md) · [IPv4 CSV](docs/ipv4-address-plan.csv) · [VLAN and trunk CSV](docs/vlan-and-trunk-plan.csv)

Open the linked `.pkt` files in Cisco Packet Tracer. The saved files report Packet Tracer 8.2.2.

### Routing

| Packet Tracer file | Focus |
| --- | --- |
| [Lab 12](labs/routing/ospf-campus/prak12OSPF.pkt) | OSPF on an eight-router campus topology |
| [Lab 15](labs/routing/wireless-rip/prak15%20wireless%20rip.pkt) | RIP, wireless segments, and DHCP |
| [Lab 16](labs/routing/wireless-rip/prak16%20wireless%20rip.pkt) | Expanded RIP and wireless topology |
| [Lab 17](labs/routing/ripv2/prak%2017%20RIP.pkt) | RIPv2 across three routed LANs |
| [Lab 18](labs/routing/eigrp/prak%2018%20EIGRP.pkt) | EIGRP across three routed LANs |
| [Lab 19](labs/routing/ospf-single-area/prak%2019%20ospf.pkt) | OSPF area 0 across five routed LANs |
| [Lab 20](labs/routing/ospf-cost/prak%2020%20metric%20ospf.pkt) | OSPF interface costs and path selection |
| [Lab 21](labs/routing/ospf-multi-area/prak%2021%20metric%20ospf%20multi%20area%20.pkt) | OSPF areas 0, 1, and 2 on a 26-router topology |
| [Lab 22](labs/routing/ospf-multi-area/prak%2022%20ospf%20multi%20area%20.pkt) | OSPF areas 0 and 1 |
| [Lab 23](labs/routing/ospf-multi-area/prak%2023%20ospf%20multi%20area%201%202%203%20.pkt) | OSPF areas 0, 1, 2, and 3 |
| [Lab 25 · Routing loop](labs/routing/routing-loop/prak%2025%20loop.pkt) | Routing loop practice topology |

### Switching

| Packet Tracer file | Focus |
| --- | --- |
| [Lab 13](labs/switching/vlan-basics/prak13vlan.pkt) | VLAN access ports and 802.1Q trunking |
| [Lab 14](labs/switching/inter-vlan-campus/prak14routevlan.pkt) | Inter-VLAN routing and OSPF on a campus topology |
| [Lab 24 · Inter-VLAN routing](labs/switching/inter-vlan-routing/prak%2024%20inter%20vlan%20.pkt) | Inter-VLAN routing with 802.1Q subinterfaces |
| [Lab 24 · Trunking](labs/switching/inter-vlan-routing/prak%2024%20inter%20vlan%20trunking%20%28VTP%29%20.pkt) | Inter-VLAN routing with two switches and trunk links |
| [Lab 24 · Trunking and DHCP](labs/switching/inter-vlan-routing/prak%2024%20inter%20vlan%20trunking%20DHCP%20server%20%28VTP%29%20.pkt) | Inter-VLAN routing with a DHCP server topology |
| [Lab 26](labs/switching/etherchannel/prak%2026%20etherchannel.pkt) | EtherChannel and trunking across four switches |

### Redundancy

| Packet Tracer file | Focus |
| --- | --- |
| [Lab 25 · HSRP](labs/redundancy/hsrp/prak%2025%20HSRP%20.pkt) | HSRP gateway redundancy |

### Access Control

| Packet Tracer file | Focus |
| --- | --- |
| [Lab 27](labs/security/acl/prak%2027%20Acces%20control%20list.pkt) | IP access control lists |

### Network Services

| Packet Tracer file | Focus |
| --- | --- |
| [Lab 28](labs/services/nat/prak%2028%20NAT.pkt) | NAT practice topology with internal and external segments |

## Configuration notes

- Lab 19 uses the same IPv4 address on both ends of the R3–R5 serial link. Its end-to-end connectivity remains to be verified in Packet Tracer.
- The Lab 24 VTP variants contain VLAN and trunking configurations. Their saved VTP domain fields are blank.
- Lab 28 is indexed as a NAT practice topology. The saved router configurations need NAT rule verification.
