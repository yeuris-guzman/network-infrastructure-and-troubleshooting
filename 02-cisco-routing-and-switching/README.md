
# Cisco Routing, Switching & Network Troubleshooting

## Project Overview

A hands-on enterprise network infrastructure homelab built using Cisco Packet Tracer.

This project focuses on dual-stack network deployment, routing, switching, network security, service availability, infrastructure migration, redundancy, and structured NOC-style troubleshooting.

The environment incorporates multiple network segments, redundant infrastructure links, dynamic IPv4 routing, IPv6 routing, network address translation, access-control policies, and internal and external application services.

The project demonstrates practical skills relevant to Network Operations Center (NOC), network support, technical support, and IT infrastructure roles.

## Project Status

| Project Component | Status |
| --- | --- |
| Network infrastructure deployment | Complete |
| Controlled multilayer switch migration | Complete |
| IPv4 and IPv6 configuration | Complete |
| VLANs and inter-VLAN routing | Complete |
| Routing and network services | Complete |
| Network security configuration | Complete |
| Redundancy and baseline verification | Complete |
| Known-good baseline preservation | Complete |
| Guided troubleshooting tickets | Complete — 6 of 6 |
| Independent troubleshooting tickets | Pending — 0 of 6 completed |
| Supporting screenshot evidence | Publication pending |

## Technologies & Tools

- Cisco Packet Tracer
- Cisco IOS
- Cisco Catalyst 3650-24PS multilayer switch
- Cisco Catalyst 2960-24TT access switch
- Cisco 2911 routers
- IPv4 and IPv6
- VLANs and 802.1Q trunking
- Inter-VLAN routing
- Rapid PVST+
- LACP EtherChannel
- OSPFv2
- Static and floating static routes
- DHCP
- NAT/PAT
- IPv4 and IPv6 access control lists
- SSH
- Sticky MAC port security
- WPA2 wireless security
- ICMP, HTTP, and FTP

## Network Architecture

The simulated enterprise network consists of:

- CORE-SW1 — Multilayer core switch.
- ACCESS-SW1 — Layer 2 access switch.
- EDGE-R1 — Enterprise edge router.
- ISP-R1 — Simulated service provider router.
- MGMT-PC — Management workstation.
- USER-PC1 — User workstation.
- INT-SRV1 — Internal application server.
- NET-PRINTER1 — Network printer.
- GUEST-AP1 — Wireless access point.
- GUEST-LAPTOP1 — Guest wireless endpoint.
- EXT-APP-SRV — External application server.

### Logical Network Segmentation

| VLAN | Name | IPv4 Network | IPv6 Prefix |
| --- | --- | --- | --- |
| 10 | MANAGEMENT | 192.168.10.0/24 | 2001:DB8:ACAD:10::/64 |
| 20 | USERS | 192.168.20.0/24 | 2001:DB8:ACAD:20::/64 |
| 30 | SERVERS | 192.168.30.0/24 | 2001:DB8:ACAD:30::/64 |
| 40 | GUEST | 192.168.40.0/24 | 2001:DB8:ACAD:40::/64 |
| 999 | PARKING | Not assigned | Not assigned |

### Infrastructure Design

- Centralized inter-VLAN routing through CORE-SW1.
- LACP EtherChannel between the core and access switches.
- Rapid PVST+ with the core switch configured as the intended root bridge.
- Primary and backup routed links between CORE-SW1 and EDGE-R1.
- OSPFv2 for dynamic IPv4 routing and path preference.
- Primary and floating static routes for IPv6 redundancy.
- NAT/PAT for internal IPv4 access to the simulated external network.
- DHCP addressing for user and guest endpoints.
- Segmented management, user, server, and guest networks.
- Internal and external application services.
- IPv4 and IPv6 security policies.
- Restricted management access through SSH.
- Access-port security and unused-port isolation.

The redundancy design provides multiple infrastructure link paths rather than full device-level high availability.

### Controlled Multilayer Switch Migration

The original simulated Cisco Catalyst 3560 core switch was replaced with a Cisco Catalyst 3650-24PS after identifying IPv6 feature limitations in the original Packet Tracer platform.

The migration incorporated:

- Replacement platform capability validation.
- Configuration staging and baseline comparison.
- Controlled trunk and routed-uplink cutover.
- IPv4 routing and network service regression testing.
- DHCP, NAT/PAT, ACL, and SSH verification.
- Subsequent IPv6 deployment and validation.

This exercise demonstrates infrastructure migration planning, configuration auditing, dependency verification, and change-control awareness within a simulated environment.

### Known-Good Baseline & Configuration Management

The final dual-stack infrastructure baseline was verified and saved following Step 42 of the network build.

Startup configurations were saved on all four Cisco infrastructure devices:

- CORE-SW1
- ACCESS-SW1
- EDGE-R1
- ISP-R1

Separate Packet Tracer files were maintained:

- `Lab2_DualStack_KnownGood_Baseline.pkt`
- `Lab2_PacketTracer_Troubleshooting_Working.pkt`

The known-good baseline is preserved separately from the working copy used for troubleshooting exercises.

This separation supports repeatable troubleshooting, configuration comparison, and baseline preservation.

The Packet Tracer files are maintained locally and are not currently linked as downloadable repository assets.

## Infrastructure Documentation

| Document | Description |
| --- | --- |
| [Network Architecture & Topology](documentation/network-architecture.md) | Device inventory, logical topology, addressing, VLAN assignments, and infrastructure design. |
| [VLAN & Switching Configurations](configurations/vlan-and-switching.md) | VLANs, trunking, access ports, Rapid PVST+, LACP EtherChannel, and switching verification. |
| [Routing & Network Services](configurations/routing-and-network-services.md) | IPv4 and IPv6 routing, OSPFv2, DHCP, NAT/PAT, and network service verification. |
| [Network Security Configurations](configurations/network-security.md) | IPv4 and IPv6 ACLs, SSH access restrictions, port security, and guest network isolation. |
| [Redundancy & Baseline Verification](documentation/redundancy-and-baseline-verification.md) | Primary and backup paths, routing preference, controlled failover testing, and known-good baseline verification. |

## Verified Technical Outcomes

| Verification Area | Documented Outcome |
| --- | --- |
| IPv4 and IPv6 connectivity | Internal and simulated external reachability verified |
| DHCP | Users and Guest endpoint addressing verified |
| NAT/PAT | Client-generated translations and external IPv4 access verified |
| Guest isolation | Tested internal destinations blocked; external IPv4 access preserved |
| Application security | Internal HTTP permitted; FTP restricted for tested Users VLAN traffic |
| Management security | Authorized management SSH permitted; Users VLAN SSH restricted |
| Port security | Sticky MAC learning, controlled violation, and recovery verified |
| OSPFv2 redundancy | Primary and backup routing behavior verified |
| IPv6 redundancy | Floating static route failover and failback verified |
| LACP EtherChannel | Bundled member interfaces and trunk forwarding verified |
| Rapid PVST+ | Intended root bridge and forwarding states verified |
| Infrastructure migration | Replacement core switch deployment and regression testing completed |
| Configuration persistence | All four Cisco startup configurations saved |
| Baseline preservation | Separate known-good and troubleshooting working copies maintained |

These outcomes summarize documented infrastructure build verification and guided troubleshooting results.

Routing redundancy verification does not imply that a separate physical EtherChannel member failure test was performed.

## Guided Troubleshooting Tickets

Six guided NOC-style troubleshooting tickets were completed against the simulated enterprise infrastructure.

Each ticket documents the reported issue, initial assessment, troubleshooting process, root cause analysis, corrective actions, post-repair verification, alternative diagnostic approaches, escalation considerations, and technical skills demonstrated.

| Ticket | Scenario | Primary Technical Areas | Status |
| --- | --- | --- | --- |
| [INC-001](guided-incidents/INC-001.md) | Intermittent Network Access and Application Failure | IPv4 ACLs, VLAN trunking, EtherChannel, application access | Resolved |
| [INC-002](guided-incidents/INC-002.md) | Intermittent Branch Connectivity Following Network Maintenance | DHCP gateway configuration, NAT eligibility, OSPF redundancy | Resolved |
| [INC-003](guided-incidents/INC-003.md) | Critical Network Monitoring Alerts and Infrastructure Degradation | LACP, VLAN trunking, disabled access ports, server SVI availability | Resolved |
| [INC-004](guided-incidents/INC-004.md) | Internal Services Outage and Network Security Policy Failure | Server access-port availability, IPv4 ACL placement, application security | Resolved |
| [INC-005](guided-incidents/INC-005.md) | Major WAN Outage and Redundancy Failure During Overnight Operations | OSPF adjacency, NAT/PAT, subnet addressing, IPv6 ACLs, controlled failover | Resolved |
| [INC-006](guided-incidents/INC-006.md) | Enterprise-Wide Service Degradation — Multi-System NOC Capstone | OSPF path preference, NAT interface roles, DHCP relay, IPv6 addressing, port security | Resolved |

### Troubleshooting Methodology

The guided exercises incorporated:

1. Establishing the reported symptoms and affected service scope.
2. Comparing expected and observed network behavior.
3. Following the affected traffic path.
4. Inspecting relevant device configurations and operational states.
5. Identifying configuration faults and their demonstrated impact.
6. Applying targeted corrective actions.
7. Verifying network and application recovery.
8. Confirming expected security-policy behavior.
9. Documenting findings, limitations, and escalation considerations.

The exercises emphasize distinguishing demonstrated service-impacting root causes from additional configuration deviations.

## Independent Troubleshooting Tickets

Six additional independent Cisco troubleshooting tickets are included in the established lab plan.

These exercises are intended to reinforce the concepts practiced during the guided troubleshooting phase through independent diagnosis, remediation, and verification.

The independent tickets will be documented separately as they are completed.

Current progress: 0 of 6 completed.

They are not included in the current completed-ticket count.

## Supporting Evidence

Supporting evidence has been collected in a companion portfolio document.

The guided troubleshooting evidence consists of 50 numbered evidence groups, in addition to the shared network topology reference.

The evidence includes:

- Network topology.
- Interface and VLAN configuration.
- EtherChannel membership and trunk forwarding.
- Spanning Tree Protocol operational state.
- OSPF neighbor and routing tables.
- NAT/PAT configuration and translations.
- DHCP configuration findings.
- IPv4 and IPv6 addressing.
- ACL and port-security verification.
- Before-and-after connectivity tests.
- Application availability and security-policy checks.
- Controlled routing failover and recovery observations.

Individual evidence images and corresponding navigation links will be published following visual verification and security review.

## Technical Skills Demonstrated

### Network Infrastructure

- Enterprise network topology design.
- IPv4 subnetting and IPv6 addressing.
- Network segmentation.
- VLAN and trunk configuration.
- Layer 2 and Layer 3 switching.
- Inter-VLAN routing.
- Infrastructure configuration verification.
- Controlled multilayer switch migration.
- Infrastructure platform capability validation.
- Configuration staging and comparison.
- Infrastructure cutover and regression verification.
- Known-good baseline preservation.
- Startup configuration management.

### Routing & Redundancy

- OSPFv2 neighbor and route analysis.
- OSPF interface-cost troubleshooting.
- Static and floating static routing.
- Primary and backup path configuration.
- Controlled routing failover and recovery verification.
- LACP EtherChannel configuration.
- Rapid PVST+ root bridge and forwarding-state analysis.

### Network Services

- DHCP configuration and troubleshooting.
- NAT/PAT configuration and troubleshooting.
- NAT interface-role verification.
- NAT source-eligibility analysis.
- NAT translation-table interpretation.
- Internal and external application connectivity testing.

### Network Security

- IPv4 and IPv6 ACL configuration.
- Network segmentation and guest isolation.
- SSH management access restrictions.
- Sticky MAC port security.
- Secure MAC address limit verification.
- Security violation-counter interpretation.
- Application-specific access verification.
- Configuration baseline auditing.

### NOC & Technical Support

- Structured network troubleshooting.
- Service-impact assessment.
- Multi-device fault isolation.
- IPv4 and IPv6 connectivity comparison.
- Multi-vantage-point connectivity testing.
- Root cause analysis.
- Configuration remediation.
- Post-repair regression testing.
- Troubleshooting ticket documentation.
- Escalation and change-control awareness.

## Lab Scope & Limitations

This project was completed in a simulated Cisco Packet Tracer environment.

The ISP router and external application server represent simulated external infrastructure rather than actual internet services.

The project demonstrates hands-on infrastructure configuration, controlled infrastructure migration, guided troubleshooting, and documented verification.

The six completed guided tickets are not represented as production incidents, employment experience, or independently completed troubleshooting exercises.

The independent troubleshooting tickets will be added separately as they are completed.

Redundancy testing demonstrates documented link-path recovery behavior within the simulated environment rather than production-grade device redundancy or measured service-level guarantees.

LACP EtherChannel membership and trunk forwarding were verified, but a separate physical member-link failure test is not claimed.

References to NOC monitoring alerts, incident priorities, overnight operations, and escalation scenarios reflect simulated troubleshooting exercises.

The original Cisco Catalyst 3560 IPv6 capability limitation was specific to the simulated platform used during the lab and is not presented as a universal limitation of physical Cisco 3560 hardware.

Supporting screenshot evidence remains pending publication.

## Related Projects

- [Main Project Overview](../README.md)
- [Linux Networking Infrastructure](../01-linux-networking/README.md)
