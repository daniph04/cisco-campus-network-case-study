# Evidence and Limits

This file separates what the retained artifacts support from what the project does not claim.

## Evidence sources

The public case study was prepared from:

- the original Cisco Packet Tracer `.pkt` file;
- the submitted phase-one and final Word documents;
- screenshots embedded in those documents;
- a December 2025 project date retained in the course materials.

The original source files remain private. Selected screenshots and a derived evidence brief are published here.

## Supported claims

| Claim | Evidence type |
|---|---|
| Individual academic Packet Tracer project | Course submission context and retained source files |
| Hypothetical four-building campus | Project brief and topology |
| Approximate 520-connection capacity plan | Stated room/device calculations in the project documents |
| Parent IPv4 block `10.20.0.0/20` | Addressing plan |
| Nine functional VLANs | Addressing table and `show vlan brief` output |
| 802.1Q trunk carrying VLANs 10–90 | `show interfaces trunk` output |
| DHCP pools for the functional networks | Packet Tracer DHCP-services screenshot |
| Cross-subnet reachability for shown targets | Endpoint ping screenshot |

## Claims intentionally excluded

- No real university network was deployed or operated.
- No live users, uptime, throughput, latency, availability, or cost savings were measured.
- No claim is made that the diagram represents Carroll University's actual network.
- No production security audit or penetration test was performed.
- Firewall, ACL, NAT, 802.1X, SNMP, IPv6, redundancy, and QoS are not claimed as implemented.
- Cisco did not sponsor, review, certify, or endorse this project.

## Publication choices

The `.pkt` file and Word submissions are excluded to keep course materials and editable source artifacts private. The repository exists to make the reasoning, configuration evidence, validation method, and limits reviewable without presenting the academic simulation as professional deployment experience.
