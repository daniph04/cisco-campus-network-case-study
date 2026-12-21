<a href="Daniel-Pena-Cisco-Campus-Network-Evidence.pdf"><img src="assets/banner.svg" width="100%" alt="Campus network: the network for a made-up campus with four buildings, designed and tested in a simulator."></a>

<p align="center">
  <a href="Daniel-Pena-Cisco-Campus-Network-Evidence.pdf"><img src="assets/btn-pdf.svg" height="36" alt="Open the PDF brief"></a>
  <a href="docs/VLAN_AND_ADDRESSING_PLAN.md"><img src="assets/btn-plan.svg" height="36" alt="VLAN plan"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

# Campus network in Cisco Packet Tracer

**A class project: I designed the network for a made-up campus with four buildings and tested it in a simulator.**

**The problem.** A campus has offices, classrooms, a library and student areas. Everyone needs to connect, and putting everybody on one big network gets messy.

**What I did.** I counted how many connections each building needed, about 520 in total. I split them into nine separate networks, one for each group, like offices, students and guests. Then I built it in Cisco Packet Tracer, a program for practicing with networks.

**What came out.** The devices got their addresses automatically, and the connection tests between the networks that I saved all worked. It's a simulation, not a real campus, and I didn't build the firewall or the backup links: they are only recommendations.

**What I learned.** Planning comes first. Once I knew who needed to connect and where, setting it up was much easier.

I did it on my own in December 2025.

![Packet Tracer topology for the four-building campus](assets/campus-topology.png)

## The technical part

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

The original Packet Tracer file and course submissions remain private. AI assistance was used to organize and edit this public explanation from the retained project evidence.
