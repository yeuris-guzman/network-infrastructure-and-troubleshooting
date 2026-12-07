# Cisco Network Architecture & Topology

## Overview

This document describes the architecture of a simulated small-business enterprise network designed and implemented using Cisco Packet Tracer.

The network separates endpoint access, multilayer switching, edge routing, upstream ISP connectivity, and external application resources.

The architecture supports dual-stack IPv4/IPv6 connectivity, VLAN segmentation, inter-VLAN routing, network security policies, and redundant network links.

The completed infrastructure serves as the known-good baseline for structured Network Operations Center (NOC) troubleshooting exercises.

---

## Network Design Objectives

- Implement a segmented enterprise network.
- Provide IPv4 and IPv6 connectivity.
- Establish centralized inter-VLAN routing.
- Configure internal and simulated external network connectivity.
- Restrict administrative and guest network access.
- Implement Layer 2 and Layer 3 link redundancy.
- Verify network availability and security policies.
- Establish a known-good baseline for controlled troubleshooting tickets.

---

## Network Topology

```mermaid
flowchart TD
    EXT["EXT-APP-SRV"]
    ISP["ISP-R1 — Cisco 2911"]
    EDGE["EDGE-R1 — Cisco 2911"]
    CORE["CORE-SW1 — Cisco 3650-24PS"]
    ACCESS["ACCESS-SW1 — Cisco 2960-24TT"]

    EXT --- ISP
    ISP --- EDGE
    EDGE ---|Primary routed link| CORE
    EDGE ---|Secondary routed link| CORE
    CORE ---|Two-member LACP EtherChannel Po1| ACCESS

    ACCESS --- MGMT["MGMT-PC — VLAN 10"]
    ACCESS --- USER["USER-PC1 — VLAN 20"]
    ACCESS --- SERVER["INT-SRV1 — VLAN 30"]
    ACCESS --- PRINTER["NET-PRINTER1 — VLAN 30"]
    ACCESS --- AP["GUEST-AP1 — VLAN 40"]
    AP -. Wireless .- GUEST["GUEST-LAPTOP1 — VLAN 40"]
```

The topology represents the final infrastructure design after the multilayer switch migration, dual-stack implementation, and redundancy configuration.

The external server and ISP router represent simulated external network resources rather than an actual internet connection.

---

## Device Inventory

| Device | Platform or Type | Primary Role |
| --- | --- | --- |
| CORE-SW1 | Cisco 3650-24PS | Multilayer switching, inter-VLAN routing, DHCP, and network security |
| ACCESS-SW1 | Cisco 2960-24TT | Layer 2 switching and endpoint access |
| EDGE-R1 | Cisco 2911 | Edge routing and IPv4 NAT/PAT |
| ISP-R1 | Cisco 2911 | Simulated upstream ISP routing |
| MGMT-PC | Workstation | Network administration and management verification |
| USER-PC1 | Workstation | Employee network connectivity |
| INT-SRV1 | Server | Internal network resources |
| NET-PRINTER1 | Network printer | Shared network resource |
| GUEST-AP1 | Access Point-PT | Guest wireless connectivity |
| GUEST-LAPTOP1 | Wireless laptop | Guest network access |
| EXT-APP-SRV | Server | Simulated external application resource |

The completed environment consists of 11 network devices and endpoints.

---

## VLAN Architecture

| VLAN | Name | IPv4 Subnet | IPv6 Prefix |
| --- | --- | --- | --- |
| 10 | MANAGEMENT | 192.168.10.0/24 | 2001:DB8:ACAD:10::/64 |
| 20 | USERS | 192.168.20.0/24 | 2001:DB8:ACAD:20::/64 |
| 30 | SERVERS | 192.168.30.0/24 | 2001:DB8:ACAD:30::/64 |
| 40 | GUEST | 192.168.40.0/24 | 2001:DB8:ACAD:40::/64 |
| 999 | PARKING | Not assigned | Not assigned |

VLANs 10, 20, 30, and 40 provide logical separation between different network functions and broadcast domains.

VLAN 999 serves as the native trunk VLAN and parking VLAN for unused access ports. It does not provide an endpoint IP subnet or routed gateway.

Internal servers and the network printer intentionally share VLAN 30 within the compact lab design.

VLAN segmentation provides logical separation at Layer 2. Access Control Lists (ACLs) enforce configured restrictions on routed traffic between VLANs.

---

## Inter-VLAN Routing

CORE-SW1 provides Layer 3 connectivity between the internal VLANs through Switch Virtual Interfaces (SVIs).

### Default Gateway Assignments

| SVI | IPv4 Gateway | IPv6 Gateway |
| --- | --- | --- |
| VLAN 10 | 192.168.10.1/24 | 2001:DB8:ACAD:10::1/64 |
| VLAN 20 | 192.168.20.1/24 | 2001:DB8:ACAD:20::1/64 |
| VLAN 30 | 192.168.30.1/24 | 2001:DB8:ACAD:30::1/64 |
| VLAN 40 | 192.168.40.1/24 | 2001:DB8:ACAD:40::1/64 |

IPv4 and IPv6 routing are enabled on the multilayer switch.

Traffic between VLANs is routed through the corresponding SVIs and is subject to configured access control policies.

Centralizing inter-VLAN routing on CORE-SW1 allows internal traffic to be routed without requiring a separate physical router interface for every VLAN.

---

## Management Addressing

| Device | Interface or Network | IPv4 Address |
| --- | --- | --- |
| CORE-SW1 | VLAN 10 SVI | 192.168.10.1/24 |
| ACCESS-SW1 | VLAN 10 SVI | 192.168.10.2/24 |
| MGMT-PC | VLAN 10 | 192.168.10.10/24 |

ACCESS-SW1 uses 192.168.10.1 as its IPv4 default gateway.

The management SVI on ACCESS-SW1 provides IP connectivity for switch administration without converting the access switch into a Layer 3 routing device.

SSH administration was successfully verified from MGMT-PC to both switches during the infrastructure build.

IPv4 SSH management access is restricted to the authorized management workstation through configured access control policies.

---

## Endpoint IPv4 Addressing

| Endpoint | VLAN | Documented IPv4 Address | Default Gateway | Assignment |
| --- | --- | --- | --- | --- |
| MGMT-PC | 10 | 192.168.10.10/24 | 192.168.10.1 | Static |
| USER-PC1 | 20 | 192.168.20.21/24 | 192.168.20.1 | DHCP |
| INT-SRV1 | 30 | 192.168.30.10/24 | 192.168.30.1 | Static |
| NET-PRINTER1 | 30 | 192.168.30.20/24 | 192.168.30.1 | Static |
| GUEST-LAPTOP1 | 40 | 192.168.40.21/24 | 192.168.40.1 | DHCP |
| EXT-APP-SRV | External | 198.51.100.10/24 | 198.51.100.1 | Static |

The DHCP addresses represent observed lab assignments rather than permanently reserved endpoint addresses.

CORE-SW1 provides IPv4 Dynamic Host Configuration Protocol (DHCP) services for the USERS and GUEST VLANs.

Addresses ending in .1 through .20 are excluded from dynamic assignment in both DHCP pools.

### Verified IPv6 Endpoint Examples

| Endpoint | IPv6 Address | Default Gateway |
| --- | --- | --- |
| USER-PC1 | 2001:DB8:ACAD:20::21/64 | 2001:DB8:ACAD:20::1 |
| EXT-APP-SRV | 2001:DB8:ACAD:300::10/64 | 2001:DB8:ACAD:300::1 |

These examples identify the endpoints used in documented IPv6 external connectivity and redundancy verification.

---

## Switching Infrastructure

### Access Layer

ACCESS-SW1 provides wired endpoint connectivity and access to the guest wireless access point.

| Interface | Connected Device | VLAN |
| --- | --- | --- |
| Fa0/1 | MGMT-PC | 10 |
| Fa0/2 | USER-PC1 | 20 |
| Fa0/3 | INT-SRV1 | 30 |
| Fa0/4 | NET-PRINTER1 | 30 |
| Fa0/5 | GUEST-AP1 | 40 |
| Fa0/6–Fa0/24 | Unused | 999 |

Unused FastEthernet interfaces are assigned to VLAN 999 and administratively shut down.

The GigabitEthernet uplinks are active EtherChannel members and are not part of the unused access-port range.

### Switching Uplinks

| ACCESS-SW1 Interface | CORE-SW1 Interface | Function |
| --- | --- | --- |
| Gi0/1 | Gi1/0/1 | LACP EtherChannel member |
| Gi0/2 | Gi1/0/4 | LACP EtherChannel member |

Both physical uplinks are members of logical Port-channel1 (Po1).

The EtherChannel operates as an IEEE 802.1Q trunk with:

- Allowed VLANs: 10, 20, 30, 40, and 999.
- Native VLAN: 999.
- Link Aggregation Control Protocol (LACP).
- Active LACP negotiation on both switches.

The logical trunk carries traffic for multiple VLANs between CORE-SW1 and ACCESS-SW1.

The two-member EtherChannel is designed to provide aggregate link capacity and tolerance of a single member-link failure, subject to the health and available capacity of the remaining link.

Successful bundle membership was verified. A separate physical member-link failure test is not claimed as part of this verification.

---

## Routed Network Infrastructure

### IPv4 Transit Networks

| Connection | IPv4 Network |
| --- | --- |
| Primary CORE–EDGE link | 10.0.0.0/30 |
| Secondary CORE–EDGE link | 10.0.0.4/30 |
| EDGE–ISP link | 203.0.113.0/30 |
| External server network | 198.51.100.0/24 |

### IPv4 Interface Assignments

| Device | Interface | IPv4 Address |
| --- | --- | --- |
| CORE-SW1 | Gi1/0/2 | 10.0.0.1/30 |
| EDGE-R1 | Gi0/0 | 10.0.0.2/30 |
| CORE-SW1 | Gi1/0/3 | 10.0.0.5/30 |
| EDGE-R1 | Gi0/2 | 10.0.0.6/30 |
| EDGE-R1 | Gi0/1 | 203.0.113.1/30 |
| ISP-R1 | Gi0/0 | 203.0.113.2/30 |
| ISP-R1 | Gi0/1 | 198.51.100.1/24 |
| EXT-APP-SRV | Fa0 | 198.51.100.10/24 |

### IPv6 Transit Networks

| Connection | IPv6 Prefix |
| --- | --- |
| Primary CORE–EDGE link | 2001:DB8:ACAD:100::/64 |
| Secondary CORE–EDGE link | 2001:DB8:ACAD:400::/64 |
| EDGE–ISP link | 2001:DB8:ACAD:200::/64 |
| External server network | 2001:DB8:ACAD:300::/64 |

### IPv6 Interface Assignments

| Device | Interface | IPv6 Address |
| --- | --- | --- |
| CORE-SW1 | Gi1/0/2 | 2001:DB8:ACAD:100::1/64 |
| EDGE-R1 | Gi0/0 | 2001:DB8:ACAD:100::2/64 |
| CORE-SW1 | Gi1/0/3 | 2001:DB8:ACAD:400::1/64 |
| EDGE-R1 | Gi0/2 | 2001:DB8:ACAD:400::2/64 |
| EDGE-R1 | Gi0/1 | 2001:DB8:ACAD:200::1/64 |
| ISP-R1 | Gi0/0 | 2001:DB8:ACAD:200::2/64 |
| ISP-R1 | Gi0/1 | 2001:DB8:ACAD:300::1/64 |
| EXT-APP-SRV | Fa0 | 2001:DB8:ACAD:300::10/64 |

### Addressing Scope

The internal IPv4 networks use private RFC 1918 address space.

The simulated external IPv4 networks use RFC 5737 documentation address ranges.

The IPv6 networks use prefixes within 2001:DB8::/32, reserved for documentation under RFC 3849.

These addresses represent simulated network resources and are not intended to provide actual public internet connectivity.

---

## Routing Architecture

### IPv4 Routing

The IPv4 routing architecture includes:

- Connected routes for internal VLANs.
- Single-area Open Shortest Path First Version 2 (OSPFv2) dynamic routing.
- Static and default routes.
- OSPFv2 path preference and reconvergence across the CORE–EDGE routed links.
- IPv4 Network Address Translation (NAT) and Port Address Translation (PAT) at the edge router.

OSPFv2 provides dynamic route selection and allows routing to reconverge when an available path changes.

EDGE-R1 provides IPv4 address translation for internal networks communicating with the simulated external network.

Internal IPv4 traffic is translated to the EDGE-R1 outside interface address, 203.0.113.1, when matched by the configured PAT policy and processed through the appropriate NAT interface roles.

PAT allows multiple internal IPv4 hosts to share the outside interface address using transport-layer port numbers or other protocol-specific identifiers.

### IPv6 Routing

The IPv6 routing architecture uses connected routes, static routes, and floating static routes.

| Path | Route Type | Administrative Distance |
| --- | --- | --- |
| Primary CORE–EDGE | Preferred static route | 1 |
| Secondary CORE–EDGE | Floating static route | 200 |

CORE-SW1 uses primary and backup IPv6 default routes toward EDGE-R1.

EDGE-R1 uses primary and backup IPv6 return routes toward VLANs 10, 20, 30, and 40.

EDGE-R1 maintains a separate IPv6 default route toward ISP-R1.

The higher Administrative Distance (AD) assigned to the floating static routes makes them less preferred than the primary static routes for the same destination.

IPv6 connectivity uses routed IPv6 addresses without relying on IPv4 NAT/PAT.

The IPv4 and IPv6 routing mechanisms are intentionally different:

- IPv4 uses OSPFv2 for dynamic path selection and reconvergence.
- IPv6 uses preferred and floating static routes for primary and backup path selection.

---

## Network Redundancy

### Layer 2 Redundancy

LACP EtherChannel combines two physical switching uplinks into one logical Port-channel interface.

Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+) provides per-VLAN spanning-tree loop prevention and rapid convergence.

Both CORE-SW1 and ACCESS-SW1 use Rapid PVST+.

| Device | Configured Bridge Priority |
| --- | --- |
| CORE-SW1 | 4096 |
| ACCESS-SW1 | 32768 |

CORE-SW1 is configured as the preferred root bridge for VLANs 10, 20, 30, 40, and 999.

The configured bridge priorities are shown before addition of the VLAN-specific extended system ID.

### Verified EtherChannel Membership

The following output was documented during the infrastructure build.

CORE-SW1:

```text
1  Po1(SU)  LACP  Gig1/0/4(P) Gig1/0/1(P)
```

ACCESS-SW1:

```text
1  Po1(SU)  LACP  Gig0/2(P) Gig0/1(P)
```

| Indicator | Meaning |
| --- | --- |
| S | Layer 2 EtherChannel |
| U | Port-channel in use |
| P | Physical interface bundled in the Port-channel |

Both switches reported Po1 operating as an 802.1Q trunk with native VLAN 999 and all five intended VLANs allowed, active, forwarding, and not pruned.

ACCESS-SW1 also reported Po1 as the forwarding root port for VLAN 10.

These results establish operational EtherChannel membership and logical trunk forwarding at the documented verification checkpoint.

### Layer 3 Redundancy

Two separate routed links connect CORE-SW1 and EDGE-R1.

| Path | CORE Interface | EDGE Interface |
| --- | --- | --- |
| Primary | Gi1/0/2 | Gi0/0 |
| Secondary | Gi1/0/3 | Gi0/2 |

IPv4 uses OSPFv2 path preference and reconvergence.

IPv6 uses preferred static routes and floating static backup routes.

### IPv6 Failover Troubleshooting

During controlled primary-link failure testing, CORE-SW1 successfully installed its floating IPv6 default route.

However, EDGE-R1 initially retained its preferred IPv6 return routes despite the loss of the primary connected transit network.

The original next-hop-only primary static routes were replaced with interface-qualified static routes specifying both GigabitEthernet0/0 and the primary IPv6 next hop.

This correction was applied to the preferred return routes for VLANs 10, 20, 30, and 40.

The corrective action allowed EDGE-R1 to select its floating static return routes while the primary link remained unavailable.

Recursive next-hop resolution was identified as a possible explanation for the original behavior, but the precise internal route-resolution mechanism was not independently established.

### Verified IPv6 Failover Results

| Verification | Documented Result |
| --- | --- |
| CORE primary routed interface disabled | Floating default route selected with AD 200 |
| CORE to backup EDGE neighbor | 5/5 ICMPv6 replies |
| CORE to external IPv6 server through backup path | 5/5 ICMPv6 replies |
| EDGE return routes after correction | All four VLAN routes selected backup next hop with AD 200 |
| USER-PC1 to external IPv6 server through backup path | 4/4 ICMPv6 replies |
| Primary routed interface restored | Preferred CORE default route selected with AD 1 |
| EDGE return routes after restoration | All four preferred VLAN routes restored |
| Final external IPv6 connectivity | Successfully reverified |

The exercise demonstrated the importance of verifying route selection in both directions rather than relying exclusively on successful outbound connectivity.

### Redundancy Limitations

The implemented redundancy mechanisms provide link-level resilience rather than complete device-level high availability.

The following remain single points of failure within the topology:

- CORE-SW1.
- ACCESS-SW1 for connected access-layer endpoints.
- EDGE-R1.
- ISP-R1.
- The EDGE–ISP routed connection.

The topology does not implement redundant core switches, redundant edge routers, redundant ISP routers, or multiple upstream providers.

---

## Network Security Architecture

Security controls are implemented at the access, management, and routing layers.

| Security Control | Purpose |
| --- | --- |
| VLAN segmentation | Separate network functions and broadcast domains |
| Restricted trunk VLAN lists | Limit VLANs carried across switching uplinks |
| IPv4 and IPv6 ACLs | Enforce configured network access policies |
| Guest network isolation | Restrict guest access to internal networks |
| SSH management restrictions | Limit administrative access from unauthorized sources |
| Cisco Port Security | Restrict permitted source MAC addresses on protected access ports |
| Unused-port shutdown | Reduce unnecessary physical access exposure |
| WPA2-PSK with AES | Protect guest wireless connectivity |

### Access Control Policies

| Policy | Primary Purpose |
| --- | --- |
| ACL 10 | Restrict IPv4 SSH management access to MGMT-PC |
| ACL 140 | Restrict guest IPv4 access to internal networks |
| ACL 150 | Permit HTTP and deny FTP from the Users VLAN to INT-SRV1 |
| GUEST-IPV6 | Restrict guest IPv6 access to internal networks |
| USERS-IPV6 | Enforce IPv6 service-access restrictions for the Users VLAN |

The guest isolation and service-access policies are implemented separately for IPv4 and IPv6.

The IPv4 SSH source restriction is not presented as an independently verified IPv6 management-access restriction.

Detailed ACL entries, interface attachment points, Port Security settings, and security verification procedures are maintained separately in the network security documentation.

Authentication credentials and wireless passphrases are intentionally excluded from this architecture document.

---

## Controlled Multilayer Switch Migration

The original CORE-SW1 platform was a Cisco 3560.

The simulated platform did not expose the IPv6 routing functionality required for the planned dual-stack implementation.

A Cisco 3650-24PS was selected after validating the required IPv6 capabilities.

The migration followed a controlled infrastructure change process:

1. Identify the platform capability limitation.
2. Validate the replacement platform in an isolated environment.
3. Reproduce the existing IPv4 configuration.
4. Audit the staged configuration.
5. Migrate the switching uplink.
6. Migrate the routed edge connection.
7. Verify IPv4 routing, DHCP, NAT/PAT, ACLs, SSH access, and application connectivity.
8. Save the verified configuration.
9. Proceed with IPv6 implementation.

The migration separated the platform replacement from the IPv6 deployment to reduce troubleshooting complexity and establish a stable intermediate baseline.

Regression testing was used to verify that existing IPv4 connectivity and security policies continued to operate before introducing the IPv6 configuration.

The platform limitation was specific to the simulated Cisco 3560 environment used in this lab and is not a general claim about all physical Cisco 3560 switches.

This activity was performed in a simulated environment rather than on production network equipment.

---

## Known-Good Baseline

The final dual-stack known-good baseline was verified and saved during Step 42 of the infrastructure build.

### Earlier Redundancy Verification

Rapid PVST+ and LACP EtherChannel operation were verified during Steps 40 and 41.

The IPv6 primary and backup routing paths had also been verified through controlled failure and restoration testing.

These earlier results are retained as supporting baseline verification and are not represented as separate tests repeated during Step 42.

### Step 42 Final Regression Verification

The final regression included:

- Access VLAN assignments.
- IPv4 DHCP and client addressing.
- IPv4 and IPv6 gateway connectivity.
- Simulated external network reachability.
- Guest network isolation.
- Permitted HTTP and blocked FTP access.
- Management-source SSH access restrictions.
- Port Security operational state.

### Connectivity and Security Results

| Verification | Documented Result |
| --- | --- |
| USER-PC1 IPv4 gateway connectivity | 4/4 successful |
| USER-PC1 IPv4 external server connectivity | Initially 3/4; subsequently 4/4 |
| USER-PC1 IPv6 gateway connectivity | 4/4 successful |
| USER-PC1 IPv6 external server connectivity | 4/4 successful |
| Guest IPv4 access to MGMT-PC | 0/4; blocked as intended |
| Guest IPv4 access to INT-SRV1 | 0/4; blocked as intended |
| Guest IPv4 external connectivity | 4/4 successful |
| USER-PC1 HTTP access to INT-SRV1 | Successful |
| USER-PC1 FTP access to INT-SRV1 | Failed as intended |
| MGMT-PC SSH access to CORE-SW1 | Successful |
| USER-PC1 SSH access to CORE-SW1 | Blocked as intended |

The initial IPv4 external connectivity result of 3/4 is retained alongside the successful 4/4 retest rather than presenting the initial test as having achieved complete success.

### Port Security Verification

ACCESS-SW1 interface Fa0/2 was verified with the following operational state.

| Parameter | Documented Result |
| --- | --- |
| Port Security | Enabled |
| Port status | Secure-up |
| Violation mode | Shutdown |
| Maximum permitted MAC addresses | 1 |
| Sticky MAC addresses | 1 |
| Security violations | 0 |

These results establish the expected Port Security configuration and operational state at the final baseline checkpoint.

### Configuration Preservation

The build documentation records that startup configurations were saved on all four Cisco infrastructure devices:

- CORE-SW1.
- ACCESS-SW1.
- EDGE-R1.
- ISP-R1.

The following Packet Tracer files were documented as created:

| File | Purpose |
| --- | --- |
| `Lab2_DualStack_KnownGood_Baseline.pkt` | Preserved known-good infrastructure configuration |
| `Lab2_PacketTracer_Troubleshooting_Working.pkt` | Separate working copy for controlled fault injection and troubleshooting |

The known-good baseline was preserved separately to provide a stable reference for identifying configuration deviations during troubleshooting exercises.

The creation and preservation of these files are documented in the original infrastructure build reference. The actual Packet Tracer binary files have not been independently inspected during the repository documentation audit.

---

## Project Scope

The Cisco Packet Tracer environment operates independently of the Ubuntu Linux virtual machines documented elsewhere in this repository.

The two environments provide complementary opportunities to develop infrastructure configuration, network diagnostics, packet analysis, and structured troubleshooting skills.

### Cisco Troubleshooting Status

| Activity | Status |
| --- | --- |
| Cisco infrastructure deployment | Completed |
| Dual-stack IPv4/IPv6 implementation | Completed |
| Layer 2 and Layer 3 redundancy configuration | Completed |
| Step 42 known-good baseline | Completed and documented as saved |
| Guided Cisco troubleshooting tickets | 6 completed |
| Independent Cisco troubleshooting tickets | 6 planned |

The completed guided troubleshooting tickets are separate from the planned independent troubleshooting tickets.

Cisco Packet Tracer ticket and screenshot numbering are maintained independently of the Linux and Wireshark troubleshooting environment.

All implementation, migration, security verification, and troubleshooting activities were performed within a controlled simulated homelab environment and do not represent production infrastructure or professional employment experience.

---

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [VLAN and Switching Configuration](../configurations/vlan-and-switching.md)
- [Routing and Network Services](../configurations/routing-and-network-services.md)
- [Network Security](../configurations/network-security.md)
- [Redundancy and Baseline Verification](redundancy-and-baseline-verification.md)
- [Main Project Overview](../../README.md)
