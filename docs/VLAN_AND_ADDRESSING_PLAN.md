# VLAN and Addressing Plan

## Design basis

The academic scenario described a hypothetical university campus split across four buildings. The capacity estimate was based on the stated rooms, endpoints, access points, phones, and shared devices. It was a planning exercise rather than a physical survey, so the approximate total of 520 wired connections is a design input—not a measured production count.

## Logical segmentation

| VLAN | Name | Network | Gateway convention | Purpose |
|---:|---|---|---|---|
| 10 | ADMIN | `10.20.2.0/24` | `10.20.2.1` | Administrative users |
| 20 | ACADEMIC | `10.20.3.0/24` | `10.20.3.1` | Faculty and academic spaces |
| 30 | STUDENTS | `10.20.0.0/23` | `10.20.0.1` | Higher-capacity student network |
| 40 | LIBRARY | `10.20.4.0/24` | `10.20.4.1` | Library systems |
| 50 | DORM | `10.20.5.0/24` | `10.20.5.1` | Dormitory endpoints |
| 60 | SERVERS | `10.20.6.0/24` | `10.20.6.1` | Shared services |
| 70 | MGMT | `10.20.7.0/24` | `10.20.7.1` | Network-management traffic |
| 80 | GUEST | `10.20.8.0/24` | `10.20.8.1` | Guest access |
| 90 | VOICE | `10.20.9.0/24` | `10.20.9.1` | Voice endpoints |

All subnets sit within the parent private block `10.20.0.0/20`. The student network uses a `/23`; the other listed VLANs use `/24` networks.

## What was visible in the retained configuration evidence

- The nine named VLANs appear in `show vlan brief` output.
- The trunk output shows VLANs `10,20,30,40,50,60,70,80,90` allowed and forwarding.
- A switchport check identifies an administrative access port on VLAN 10.
- The Packet Tracer server shows DHCP pools for the listed functional networks.
- Endpoint ping tests show successful reachability between multiple subnets.

## Recommended but not evidenced as implemented

The original design discussion included security and resilience improvements. They remain recommendations here:

- access-control lists and firewall policy;
- network address translation and Internet-edge design;
- 802.1X or another identity-aware access-control mechanism;
- monitoring such as SNMP and centralized logging;
- IPv6 addressing;
- redundant switching, routing, and uplinks;
- QoS policy for voice traffic.
