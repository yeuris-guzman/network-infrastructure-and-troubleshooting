
# Cisco Network Architecture & Topology

## Overview

This document describes the architecture of a simulated small-business enterprise network designed and implemented using Cisco Packet Tracer.

The network separates endpoint access, multilayer switching, edge routing, upstream ISP connectivity, and external application resources.

The architecture supports dual-stack IPv4/IPv6 connectivity, VLAN segmentation, inter-VLAN routing, network security policies, and redundant network links.

The completed infrastructure serves as the known-good baseline for structured NOC-style troubleshooting exercises.

## Network Design Objectives

- Implement a segmented enterprise network.
- Provide IPv4 and IPv6 connectivity.
- Establish centralized inter-VLAN routing.
- Configure internal and simulated external network connectivity.
- Restrict administrative and guest network access.
- Implement Layer 2 and Layer 3 link redundancy.
- Establish a verified baseline for incident troubleshooting.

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

## VLAN Architecture

| VLAN | Name | IPv4 Subnet | IPv6 Prefix |
| --- | --- | --- | --- |
| 10 | MANAGEMENT | 192.168.10.0/24 | 2001:DB8:ACAD:10::/64 |
| 20 | USERS | 192.168.20.0/24 | 2001:DB8:ACAD:20::/64 |
| 30 | SERVERS | 192.168.30.0/24 | 2001:DB8:ACAD:30::/64 |
| 40 | GUEST | 192.168.40.0/24 | 2001:DB8:ACAD:40::/64 |
| 999 | PARKING | Not assigned | Not assigned |

VLANs 10, 20, 30, and 40 provide logical separation between different network functions.

VLAN 999 serves as the native trunk VLAN and parking VLAN for unused access ports. It does not provide an endpoint IP subnet or routed gateway.

Internal servers and the network printer intentionally share VLAN 30 within the compact lab design.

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

## Management Addressing

| Device | Interface or Network | IPv4 Address |
| --- | --- | --- |
| CORE-SW1 | VLAN 10 SVI | 192.168.10.1/24 |
| ACCESS-SW1 | VLAN 10 SVI | 192.168.10.2/24 |
| MGMT-PC | VLAN 10 | 192.168.10.10/24 |

ACCESS-SW1 uses 192.168.10.1 as its IPv4 default gateway.

The management SVI on ACCESS-SW1 provides IP connectivity for switch administration without converting the access switch into a Layer 3 routing device.

SSH administration was successfully verified from MGMT-PC to both switches.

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

CORE-SW1 provides IPv4 DHCP services for the USERS and GUEST VLANs.

Addresses ending in .1 through .20 are excluded from dynamic assignment in both DHCP pools.

### Verified IPv6 Endpoint Examples

| Endpoint | IPv6 Address | Default Gateway |
| --- | --- | --- |
| USER-PC1 | 2001:DB8:ACAD:20::21/64 | 2001:DB8:ACAD:20::1 |
| EXT-APP-SRV | 2001:DB8:ACAD:300::10/64 | 2001:DB8:ACAD:300::1 |

These examples identify the endpoints used in documented IPv6 external connectivity and redundancy verification.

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

### Switching Uplinks

| ACCESS-SW1 Interface | CORE-SW1 Interface | Function |
| --- | --- | --- |
| Gi0/1 | Gi1/0/1 | LACP EtherChannel member |
| Gi0/2 | Gi1/0/4 | LACP EtherChannel member |

Both physical uplinks are members of logical Port-channel1.

The EtherChannel operates as an IEEE 802.1Q trunk with:

- Allowed VLANs: 10, 20, 30, 40, and 999.
- Native VLAN: 999.
- LACP active negotiation.

The redundant physical members provide continued switching connectivity if one member link becomes unavailable.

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

## Routing Architecture

### IPv4 Routing

The IPv4 routing architecture includes:

- Connected routes for internal VLANs.
- Single-area OSPFv2 dynamic routing.
- Static and default routes.
- OSPFv2 path preference and reconvergence across the CORE–EDGE routed links.
- IPv4 NAT/PAT at the edge router.

EDGE-R1 provides IPv4 address translation for internal networks communicating with the simulated external network.

Internal IPv4 traffic is translated to the EDGE-R1 outside interface address, 203.0.113.1, when matched by the configured PAT policy.

### IPv6 Routing

The IPv6 routing architecture uses connected routes, static routes, and floating static routes.

| Path | Route Type | Administrative Distance |
| --- | --- | --- |
| Primary CORE–EDGE | Preferred static route | 1 |
| Secondary CORE–EDGE | Floating static route | 200 |

CORE-SW1 uses primary and backup IPv6 default routes toward EDGE-R1.

EDGE-R1 uses primary and backup IPv6 return routes toward VLANs 10, 20, 30, and 40.

EDGE-R1 maintains a separate IPv6 default route toward ISP-R1.

IPv6 connectivity uses routed IPv6 addresses rather than IPv4 NAT/PAT.

## Network Redundancy

### Layer 2 Redundancy

LACP EtherChannel combines two physical switching uplinks into one logical Port-channel interface.

Rapid PVST+ provides per-VLAN spanning-tree loop prevention and rapid convergence.

Both CORE-SW1 and ACCESS-SW1 use Rapid PVST+.

| Device | Configured Bridge Priority |
| --- | --- |
| CORE-SW1 | 4096 |
| ACCESS-SW1 | 32768 |

CORE-SW1 is configured as the preferred root bridge for VLANs 10, 20, 30, 40, and 999.

The configured bridge priorities are shown before addition of the VLAN-specific extended system ID.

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

This corrective action allowed EDGE-R1 to select its floating static return routes while the primary link remained unavailable.

The precise internal route-resolution mechanism responsible for the original behavior was not independently established.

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

These redundancy mechanisms provide link-level resilience. The topology does not implement full device-level high availability because the core switch, edge router, and upstream ISP connection remain single points of failure.

## Network Security Architecture

Security controls are implemented at the access, management, and routing layers.

| Security Control | Purpose |
| --- | --- |
| VLAN segmentation | Separate network functions and endpoint groups |
| Restricted trunk VLAN lists | Limit VLANs carried across switching uplinks |
| IPv4 and IPv6 ACLs | Enforce network access policies |
| Guest network isolation | Restrict guest access to internal networks |
| SSH management restrictions | Limit administrative access |
| Cisco Port Security | Restrict unauthorized source MAC addresses on protected access ports |
| Unused-port shutdown | Reduce unnecessary physical access exposure |
| WPA2-AES | Protect guest wireless connectivity |

Detailed security configurations and verification procedures are maintained separately.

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

The platform limitation was specific to the simulated Cisco 3560 environment used in this lab and is not a general claim about all physical Cisco 3560 switches.

This activity was performed in a simulated environment rather than on production network equipment.

## Known-Good Baseline

The final dual-stack known-good baseline was verified and saved during Step 42 of the infrastructure build.

### Earlier Redundancy Verification

Rapid PVST+ and LACP EtherChannel operation were verified during Steps 40 and 41.

The IPv6 primary and backup routing paths had also been verified through controlled failure and restoration testing.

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

| Verification | Documented Result |
| --- | --- |
| USER-PC1 IPv4 gateway connectivity | Successful |
| USER-PC1 IPv4 external connectivity | Successful on retest |
| USER-PC1 IPv6 gateway and external connectivity | Successful |
| Guest access to management and internal server networks | Blocked |
| Guest IPv4 external connectivity | Successful |
| USER-PC1 HTTP access to INT-SRV1 | Permitted |
| USER-PC1 FTP access to INT-SRV1 | Blocked |
| MGMT-PC SSH access to CORE-SW1 | Permitted |
| USER-PC1 SSH access to CORE-SW1 | Blocked |
| ACCESS-SW1 Fa0/2 Port Security | Secure-up, one sticky MAC, zero violations |

All four Cisco infrastructure device startup configurations and the known-good Packet Tracer baseline were saved.

The verified baseline provides a reference for identifying deviations during subsequent troubleshooting exercises.

## Project Scope

The Cisco Packet Tracer environment operates independently of the Ubuntu Linux virtual machines documented elsewhere in this repository.

The completed infrastructure supports six completed guided troubleshooting incidents and six planned independent troubleshooting tickets.

All implementation, migration, security verification, and troubleshooting activities were performed within a simulated lab environment.

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Main Project Overview](../../README.md)
