<a href="Daniel-Pena-Cisco-Campus-Network-Evidence.pdf"><img src="assets/banner.svg" width="100%" alt="Campus network design and validation in Cisco Packet Tracer: four buildings, nine VLANs, about 520 wired connections."></a>

<p align="center">
  <a href="Daniel-Pena-Cisco-Campus-Network-Evidence.pdf"><img src="assets/btn-pdf.svg" height="36" alt="Open the PDF brief"></a>
  <a href="docs/VLAN_AND_ADDRESSING_PLAN.md"><img src="assets/btn-plan.svg" height="36" alt="VLAN plan"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

An evidence-backed case study from an individual Computer Networking course project completed in December 2025. I designed and tested a simulated network for a hypothetical four-building university campus, moving from capacity estimates and IPv4 addressing to VLAN configuration, DHCP, inter-VLAN routing, and command-level validation.

> **Scope:** academic simulation, not a production deployment. The original Packet Tracer file and course submissions remain private; this repository publishes only a documented case study and selected screenshots.

![Campus network case-study card](assets/network-card.svg)

## Project at a glance

| Area | Retained evidence |
|---|---|
| Scenario | Four-building university campus |
| Capacity plan | Approximately 520 wired connections across the stated room and device requirements |
| Addressing | Private IPv4 block `10.20.0.0/20` |
| Segmentation | Nine functional VLANs for administration, academics, students, library, dormitory, servers, management, guests, and voice |
| Configured and checked | Access ports, 802.1Q trunks, DHCP pools, switched virtual interfaces, inter-VLAN routing, wired/wireless endpoints, and voice VLAN placement |
| Validation evidence | Cisco IOS command output and successful cross-subnet ping tests |

## Network design

The brief required one design to support administrative offices, teaching spaces, student labs, a library, dormitory access, shared services, guest access, and voice endpoints. I translated those requirements into a physical and logical topology, estimated port demand, and separated traffic by function rather than placing every device in one broadcast domain.

![Cisco Packet Tracer topology for the four-building campus](assets/campus-topology.png)

The addressing plan used `10.20.0.0/20` as the parent block. Most VLANs received a `/24`; the student VLAN received a `/23` because its projected device count was larger. Default gateways follow a consistent `.1` convention to make the plan easier to operate and review.

## VLAN and addressing plan

| VLAN | Name | Subnet | Intended use |
|---:|---|---|---|
| 10 | ADMIN | `10.20.2.0/24` | Administrative users |
| 20 | ACADEMIC | `10.20.3.0/24` | Faculty and academic spaces |
| 30 | STUDENTS | `10.20.0.0/23` | Student labs and endpoints |
| 40 | LIBRARY | `10.20.4.0/24` | Library systems |
| 50 | DORM | `10.20.5.0/24` | Dormitory endpoints |
| 60 | SERVERS | `10.20.6.0/24` | Shared services |
| 70 | MGMT | `10.20.7.0/24` | Network management |
| 80 | GUEST | `10.20.8.0/24` | Guest access |
| 90 | VOICE | `10.20.9.0/24` | Voice endpoints |

The detailed rationale, gateways, and evidence boundaries are recorded in [VLAN and addressing plan](docs/VLAN_AND_ADDRESSING_PLAN.md).

## Configuration and validation

### 1. Segmentation and switch ports

The retained IOS output shows the named VLANs active on the access switch, including access-port placement for the administrative and voice VLANs.

![show vlan brief output](assets/vlan-inventory.png)

### 2. Trunking

The inter-switch uplink used IEEE 802.1Q. The retained `show interfaces trunk` output lists VLANs `10,20,30,40,50,60,70,80,90` as allowed, active, and forwarding on the trunk.

![show interfaces trunk output](assets/trunk-validation.png)

### 3. DHCP services

Separate DHCP pools were defined for the functional networks, with VLAN-specific gateways, masks, starting addresses, and a shared DNS server in the simulated environment.

![Packet Tracer DHCP pools](assets/dhcp-pools.png)

### 4. Cross-subnet connectivity

The final checks included ICMP tests from an administrative endpoint to the server, academic, and guest networks. The retained screenshot records successful replies with zero packet loss for the shown targets.

![Successful cross-subnet ping checks](assets/inter-vlan-pings.png)

## What this project demonstrates

- Translating room, user, and device requirements into a network capacity plan.
- Designing a structured IPv4 and VLAN scheme with room for distinct user groups.
- Configuring and checking access ports, trunks, DHCP, SVIs, and inter-VLAN routing in Packet Tracer.
- Using device output and endpoint tests to verify configuration instead of relying on the topology diagram alone.
- Separating what was implemented from later recommendations.

## Evidence boundaries

This project does **not** claim a live campus deployment, measured production performance, real users, or enterprise security validation. Firewalling, ACLs, NAT, 802.1X, SNMP, IPv6, redundancy, and QoS appeared as design recommendations or future hardening work; they are not presented here as implemented features.

See [Evidence and limits](docs/EVIDENCE_AND_LIMITS.md) for the claim-by-claim boundary.

## Evidence brief

The concise PDF combines the project scope, topology, VLAN plan, configuration screenshots, validation evidence, and limitations:

**[Open the Cisco Campus Network evidence brief](Daniel-Pena-Cisco-Campus-Network-Evidence.pdf)**

## Skills evidenced

Cisco Packet Tracer · Computer Networking · Network Design · VLANs · IPv4 Subnetting · TCP/IP · DHCP · Inter-VLAN Routing · 802.1Q Trunking · Technical Documentation

## Provenance

This public presentation was reconstructed from my retained Packet Tracer project, course documents, and screenshots. AI assistance was used to organize and edit the public case study; factual claims were limited to the retained evidence. The original `.pkt` and Word submissions are not included.
