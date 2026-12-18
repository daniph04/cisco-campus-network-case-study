<a href="Daniel-Pena-Cisco-Campus-Network-Evidence.pdf"><img src="assets/banner.svg" width="100%" alt="Campus network design and validation in Cisco Packet Tracer: four buildings, nine VLANs, about 520 wired connections."></a>

<p align="center">
  <a href="Daniel-Pena-Cisco-Campus-Network-Evidence.pdf"><img src="assets/btn-pdf.svg" height="36" alt="Open the PDF brief"></a>
  <a href="docs/VLAN_AND_ADDRESSING_PLAN.md"><img src="assets/btn-plan.svg" height="36" alt="VLAN plan"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

# Campus network in Cisco Packet Tracer

An individual university project completed in **December 2025**. I designed and tested a network for a hypothetical four-building campus, starting with room and device requirements and working through addressing, configuration and connectivity checks.

![Packet Tracer topology for the four-building campus](assets/campus-topology.png)

## What I did

- Estimated capacity for **about 520 wired connections** across offices, teaching spaces, student areas, a library and shared services.
- Divided the private `10.20.0.0/20` address block into **nine VLANs**, using a larger subnet for students and consistent gateways.
- Configured access ports, **802.1Q trunks, DHCP pools, switched virtual interfaces and inter-VLAN routing** in Packet Tracer.
- Checked the configuration with Cisco IOS output and cross-subnet ping tests. The saved ping results show successful connectivity to the tested destinations.

## Review the design

- **[Three-page PDF brief](Daniel-Pena-Cisco-Campus-Network-Evidence.pdf)**
- [VLANs, subnets and gateway plan](docs/VLAN_AND_ADDRESSING_PLAN.md)
- [VLAN inventory](assets/vlan-inventory.png), [trunk output](assets/trunk-validation.png), [DHCP pools](assets/dhcp-pools.png) and [ping results](assets/inter-vlan-pings.png)
- [Evidence and implementation limits](docs/EVIDENCE_AND_LIMITS.md)

This is an **academic simulation**. The screenshots establish configuration and connectivity for the shown tests; they do not establish production performance or security isolation. ACLs, firewalling, redundancy and other hardening measures were recommendations rather than implemented features.

The original Packet Tracer file and course submissions remain private. AI assistance was used to organise and edit this public explanation from the retained project evidence.
