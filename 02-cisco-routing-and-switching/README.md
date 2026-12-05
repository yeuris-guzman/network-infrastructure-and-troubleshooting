
# Cisco Routing, Switching & Network Troubleshooting

## Project Overview

A hands-on enterprise-style network infrastructure homelab built using Cisco Packet Tracer.

This project focuses on dual-stack network deployment, routing, switching, network security, service availability, infrastructure migration, redundancy, and structured Network Operations Center (NOC)-style troubleshooting.

The environment incorporates multiple network segments, redundant infrastructure links, dynamic IPv4 routing, IPv6 static routing, network address translation, access-control policies, and internal and simulated external application services.

The project demonstrates practical skills relevant to Network Operations Center (NOC), network support, technical support, network administration, and IT infrastructure roles.

The homelab emphasizes infrastructure configuration, systematic troubleshooting, root cause identification, configuration remediation, service restoration, and evidence-based verification.

## Project Objectives

- Design and configure an enterprise-style network topology.
- Implement and verify dual-stack IPv4 and IPv6 connectivity.
- Configure VLANs, trunking, and inter-VLAN routing.
- Implement single-area dynamic IPv4 routing using OSPFv2.
- Configure primary and backup IPv6 routing paths.
- Implement Layer 2 link aggregation and loop prevention.
- Configure DHCP and IPv4 NAT/PAT services.
- Implement network segmentation and access-control policies.
- Secure network device management and access ports.
- Perform controlled infrastructure migration and regression testing.
- Verify routing redundancy and service recovery.
- Preserve a known-good infrastructure baseline.
- Diagnose and resolve structured network troubleshooting tickets.
- Document configuration changes, technical findings, and remediation results.

## Project Status

| Project Component | Status |
|---|---|
| Network infrastructure deployment | Completed |
| Controlled multilayer switch migration | Completed |
| IPv4 and IPv6 configuration | Completed |
| VLANs and inter-VLAN routing | Completed |
| Routing and network services | Completed |
| Network security configuration | Completed |
| Redundancy and baseline verification | Completed |
| Known-good baseline preservation | Completed |
| Guided troubleshooting tickets | 6/6 completed |
| Independent troubleshooting tickets | 0/6 completed |
| Final technical documentation review | Pending |
| Supporting screenshot evidence | Pending final verification and publication |
| Packet Tracer project files | Maintained locally |

The infrastructure deployment and guided troubleshooting phases are complete.

The independent troubleshooting phase and final supporting screenshot publication remain pending.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Cisco Packet Tracer | Enterprise-style network simulation and troubleshooting |
| Cisco IOS | Simulated network device configuration and diagnostics |
| Cisco Catalyst 3650-24PS | Multilayer switching and inter-VLAN routing |
| Cisco Catalyst 2960-24TT | Layer 2 access switching |
| Cisco 2911 Routers | Enterprise edge and simulated ISP routing |
| IPv4 and IPv6 | Dual-stack network addressing and connectivity |
| VLANs | Logical network segmentation |
| IEEE 802.1Q | VLAN trunking |
| Rapid PVST+ | Per-VLAN spanning-tree operation and Layer 2 loop prevention |
| LACP EtherChannel | Negotiated aggregation of compatible Ethernet links |
| OSPFv2 | Single-area dynamic IPv4 routing |
| Static and Floating Static Routes | Explicit routing and alternative path configuration |
| DHCP | Dynamic IPv4 address assignment |
| NAT/PAT | IPv4 address and port translation |
| IPv4 and IPv6 ACLs | Network traffic filtering |
| SSH | Secure network device administration |
| Sticky MAC Port Security | Access-port source MAC address restrictions |
| WPA2 | Wireless network security |
| ICMP | Network reachability diagnostics |
| HTTP and FTP | Application connectivity and access-policy verification |

Cisco device functionality is implemented within Packet Tracer and is subject to the capabilities and limitations of the simulated platforms.

## Network Architecture

The simulated enterprise network consists of core and access switching, enterprise edge routing, simulated ISP connectivity, segmented internal networks, and application services.

### Device Inventory

| Device | Role |
|---|---|
| CORE-SW1 | Multilayer core switch |
| ACCESS-SW1 | Layer 2 access switch |
| EDGE-R1 | Enterprise edge router |
| ISP-R1 | Simulated service provider router |
| MGMT-PC | Management workstation |
| USER-PC1 | User workstation |
| INT-SRV1 | Internal application server |
| NET-PRINTER1 | Network printer |
| GUEST-AP1 | Wireless access point |
| GUEST-LAPTOP1 | Guest wireless endpoint |
| EXT-APP-SRV | Simulated external application server |

### Logical Network Segmentation

| VLAN | Name | IPv4 Network | IPv6 Prefix |
|---|---|---|---|
| 10 | MANAGEMENT | `192.168.10.0/24` | `2001:DB8:ACAD:10::/64` |
| 20 | USERS | `192.168.20.0/24` | `2001:DB8:ACAD:20::/64` |
| 30 | SERVERS | `192.168.30.0/24` | `2001:DB8:ACAD:30::/64` |
| 40 | GUEST | `192.168.40.0/24` | `2001:DB8:ACAD:40::/64` |
| 999 | PARKING | Not assigned | Not assigned |

VLAN 999 serves as the parking VLAN and the configured native VLAN on applicable trunk links.

The IPv4 networks use private address space.

The IPv6 prefixes fall within the documentation address range `2001:DB8::/32` and are used within the simulated environment rather than as publicly routed production addresses.

### Infrastructure Design

- Centralized inter-VLAN routing through CORE-SW1.
- IEEE 802.1Q trunk connectivity between the core and access switches.
- LACP EtherChannel between the core and access switches.
- Rapid PVST+ with the core switch configured as the intended root bridge.
- Primary and backup routed links between CORE-SW1 and EDGE-R1.
- Single-area OSPFv2 for dynamic IPv4 routing and path preference.
- Primary and floating static routes for IPv6 redundancy.
- IPv4 NAT/PAT for internal access to the simulated external network.
- DHCP addressing for user and guest endpoints.
- Segmented management, user, server, and guest networks.
- Internal and simulated external application services.
- IPv4 and IPv6 security policies.
- Restricted management access through SSH.
- Sticky MAC port security on applicable access ports.
- Unused-port isolation.
- WPA2-protected guest wireless connectivity.

The redundancy design provides alternative infrastructure link paths rather than full device-level high availability.

## Controlled Multilayer Switch Migration

The original simulated Cisco Catalyst 3560 core switch was replaced with a Cisco Catalyst 3650-24PS after identifying IPv6 feature limitations in the original Packet Tracer platform.

The migration incorporated:

1. Identification of the simulated platform capability limitation.
2. Replacement platform capability validation.
3. Configuration staging and baseline comparison.
4. Controlled trunk and routed-uplink cutover.
5. IPv4 routing and network service regression testing.
6. DHCP, NAT/PAT, ACL, and SSH verification.
7. Subsequent IPv6 deployment and validation.

The migration demonstrates infrastructure platform evaluation, configuration auditing, dependency verification, controlled cutover, regression testing, and change-control awareness.

The IPv6 feature limitation was specific to the simulated platform used during the lab and is not presented as a universal limitation of physical Cisco Catalyst 3560 hardware.

## Known-Good Baseline & Configuration Management

The final dual-stack infrastructure baseline was verified and saved following Step 42 of the network build.

Startup configurations were saved on all four Cisco infrastructure devices:

- CORE-SW1
- ACCESS-SW1
- EDGE-R1
- ISP-R1

Separate Packet Tracer project files were maintained:

| File | Purpose |
|---|---|
| `Lab2_DualStack_KnownGood_Baseline.pkt` | Preserved infrastructure baseline following configuration and connectivity verification |
| `Lab2_PacketTracer_Troubleshooting_Working.pkt` | Working copy used for controlled troubleshooting exercises |

The known-good baseline is preserved separately from the troubleshooting working copy.

This separation supports:

- Repeatable troubleshooting exercises.
- Configuration comparison.
- Controlled fault injection.
- Baseline preservation.
- Recovery to a previously verified lab state.
- Identification of configuration deviations.

The Packet Tracer files are maintained locally and are not currently linked as downloadable repository assets.

Saving startup configurations preserves the saved device configuration for subsequent startup. Successful operation following a device reload requires separate verification.

## Infrastructure Documentation

| Document | Description |
|---|---|
| [Network Architecture & Topology](documentation/network-architecture.md) | Device inventory, logical topology, addressing, VLAN assignments, and infrastructure design. |
| [VLAN & Switching Configurations](configurations/vlan-and-switching.md) | VLANs, trunking, access ports, Rapid PVST+, LACP EtherChannel, and switching verification. |
| [Routing & Network Services](configurations/routing-and-network-services.md) | IPv4 and IPv6 routing, OSPFv2, DHCP, NAT/PAT, and network service verification. |
| [Network Security Configurations](configurations/network-security.md) | IPv4 and IPv6 ACLs, SSH access restrictions, port security, and guest network isolation. |
| [Redundancy & Baseline Verification](documentation/redundancy-and-baseline-verification.md) | Primary and backup paths, routing preference, controlled failover testing, and known-good baseline verification. |

These documents provide detailed technical information supporting the infrastructure configuration and verification activities summarized in this README.

## Technical Implementation

### Routing and Switching

The infrastructure implements Layer 2 switching and Layer 3 routing across segmented internal networks.

| Technology | Implementation Focus |
|---|---|
| VLANs | Segmentation of management, user, server, and guest networks |
| IEEE 802.1Q | Transport of VLAN traffic across configured trunk links |
| Inter-VLAN Routing | Layer 3 communication between VLANs through the multilayer core switch, subject to applicable access controls |
| Rapid PVST+ | Per-VLAN loop prevention and spanning-tree convergence |
| LACP EtherChannel | Aggregation of compatible Ethernet links into a logical port channel |
| OSPFv2 | Dynamic IPv4 route exchange and cost-based path selection within a single area |
| Static Routing | Explicitly configured network paths |
| Floating Static Routes | Alternative routes configured with higher administrative distance than preferred routes to the same destination prefix |
| Dual-Stack Networking | Concurrent IPv4 and IPv6 network operation |

### Network Services

The infrastructure supports internal network services and simulated external application connectivity.

Configuration and verification activities include:

- DHCP configuration for applicable endpoint networks.
- DHCP default gateway and relay configuration.
- IPv4 NAT/PAT configuration.
- NAT inside and outside interface-role verification.
- NAT source-address eligibility analysis.
- NAT translation-table interpretation.
- Internal application connectivity testing.
- Simulated external application connectivity testing.
- IPv4 and IPv6 service availability verification.

NAT/PAT provides IPv4 address and port translation and is not treated as a substitute for network access-control policies.

### Network Security

Network security configuration includes:

- IPv4 and IPv6 access control lists.
- Network segmentation.
- Guest network isolation.
- Restricted SSH management access.
- Sticky MAC port security.
- Secure MAC address limit configuration.
- Unused-port isolation.
- WPA2 wireless security.
- Application-specific traffic restrictions.

Security-policy verification evaluates both permitted and denied traffic where applicable.

VLAN segmentation, port security, and address translation serve different functions and do not independently establish comprehensive network security.

Successful testing of selected traffic flows demonstrates the observed behavior of those flows rather than validation of every possible network access path.

### Infrastructure Redundancy

The infrastructure includes primary and backup routed paths between CORE-SW1 and EDGE-R1.

IPv4 routing redundancy is implemented using OSPFv2, with path preference influenced by cumulative OSPF path costs.

IPv6 routing redundancy is implemented using primary and floating static routes.

A floating static route provides an alternative when the preferred route to the same destination prefix is no longer eligible for installation and the alternative route remains valid.

Layer 2 infrastructure also incorporates LACP EtherChannel and Rapid PVST+.

These technologies address different aspects of network availability:

- OSPFv2 provides dynamic IPv4 routing and alternative path selection.
- Floating static routes provide configured alternative IPv6 routes.
- LACP EtherChannel combines compatible Ethernet links into a logical link.
- Rapid PVST+ provides per-VLAN spanning-tree operation and Layer 2 loop prevention.

The documented redundancy testing focuses on controlled routing failover and recovery.

A separate EtherChannel member-link failure test is not claimed.

The redundancy design does not eliminate all single points of failure or establish production-grade device-level high availability.

## Verified Technical Outcomes

The following outcomes summarize the documented infrastructure build verification and guided troubleshooting results.

| Verification Area | Documented Outcome |
|---|---|
| IPv4 and IPv6 connectivity | Internal and simulated external reachability verified |
| DHCP | User and guest endpoint addressing verified |
| NAT/PAT | Client-generated translations and simulated external IPv4 access verified |
| Guest isolation | Tested internal destinations blocked while external IPv4 access was preserved |
| Application access policy | Internal HTTP permitted and FTP restricted for tested Users VLAN traffic |
| Management security | Authorized management SSH permitted and tested Users VLAN SSH restricted |
| Port security | Sticky MAC learning, controlled violation, and recovery verified |
| OSPFv2 redundancy | Primary and backup routing behavior verified |
| IPv6 redundancy | Floating static route failover and failback verified |
| LACP EtherChannel | Bundled member interfaces and trunk forwarding verified |
| Rapid PVST+ | Intended root bridge and forwarding states verified |
| Infrastructure migration | Replacement core switch deployment and regression testing completed |
| Configuration management | All four Cisco startup configurations saved |
| Baseline preservation | Separate known-good and troubleshooting working copies maintained |

These outcomes apply to the documented configuration states and tested network traffic.

Supporting screenshot evidence remains subject to final visual verification and security review.

Routing redundancy verification does not imply that every possible infrastructure failure condition was tested.

## Guided Troubleshooting Tickets

Six guided NOC-style troubleshooting tickets were completed against the simulated enterprise infrastructure.

Each ticket documents applicable sections covering:

- Reported incident and affected infrastructure.
- Initial assessment and service-impact evaluation.
- Troubleshooting methodology.
- Diagnostic commands and observed evidence.
- Root cause analysis.
- Corrective actions.
- Post-repair verification.
- Alternative diagnostic approaches.
- Escalation considerations.
- Technical skills demonstrated.

### Completed Guided Tickets

| Ticket | Scenario | Primary Technical Areas | Status |
|---|---|---|---|
| [INC-001](guided-incidents/INC-001.md) | Intermittent Network Access and Application Failure | IPv4 ACLs, VLAN trunking, EtherChannel, application access | Resolved |
| [INC-002](guided-incidents/INC-002.md) | Intermittent Branch Connectivity Following Network Maintenance | DHCP gateway configuration, NAT eligibility, OSPF redundancy | Resolved |
| [INC-003](guided-incidents/INC-003.md) | Critical Network Monitoring Alerts and Infrastructure Degradation | LACP, VLAN trunking, disabled access ports, server SVI availability | Resolved |
| [INC-004](guided-incidents/INC-004.md) | Internal Services Outage and Network Security Policy Failure | Server access-port availability, IPv4 ACL placement, application access policy | Resolved |
| [INC-005](guided-incidents/INC-005.md) | Major WAN Outage and Redundancy Failure During Overnight Operations | OSPF adjacency, NAT/PAT, subnet addressing, IPv6 ACLs, controlled failover | Resolved |
| [INC-006](guided-incidents/INC-006.md) | Enterprise-Wide Service Degradation — Multi-System NOC Capstone | OSPF path preference, NAT interface roles, DHCP relay, IPv6 addressing, port security | Resolved |

The guided tickets represent completed structured troubleshooting exercises rather than independently completed investigations or professional production incidents.

The monitoring alerts, incident priorities, branch connectivity descriptions, and overnight operational scenarios are simulated incident descriptions.

No dedicated network monitoring platform deployment is claimed.

## Troubleshooting Methodology

The guided exercises incorporated a structured troubleshooting approach:

1. Establish the reported symptoms and affected service scope.
2. Identify expected network and application behavior.
3. Verify endpoint IP addressing, gateway configuration, and interface status.
4. Compare expected and observed connectivity.
5. Follow the affected network traffic path.
6. Inspect relevant device configurations and operational states.
7. Examine applicable switching, routing, DHCP, NAT, and security policies.
8. Identify configuration faults and their demonstrated service impact.
9. Apply targeted corrective actions.
10. Verify restored network and application functionality.
11. Confirm expected security-policy behavior and perform applicable regression tests.
12. Document findings, corrective actions, verification results, limitations, and escalation considerations.

The specific diagnostic sequence varies according to the incident and available evidence.

The exercises emphasize distinguishing demonstrated service-impacting root causes from additional configuration deviations that may not have independently caused the reported symptoms.

## Diagnostic Commands and Utilities

Representative Cisco IOS commands relevant to the configured infrastructure include:

### Interface and Switching Diagnostics

| Command | Purpose |
|---|---|
| `show ip interface brief` | Inspect IPv4 interface addressing and operational status |
| `show ipv6 interface brief` | Inspect IPv6 interface addressing and operational status |
| `show interfaces status` | Inspect switch port connectivity and status |
| `show interfaces` | Examine interface state, counters, and operational information |
| `show vlan brief` | Verify VLAN configuration and access-port assignments |
| `show interfaces trunk` | Inspect trunk operation and VLAN information |
| `show interfaces switchport` | Examine Layer 2 switch port configuration and operational mode |
| `show etherchannel summary` | Inspect EtherChannel membership and operational status |
| `show spanning-tree` | Examine spanning-tree topology, root bridge information, and port states |
| `show mac address-table` | Inspect learned MAC address information |

### Routing and Network Service Diagnostics

| Command | Purpose |
|---|---|
| `show ip route` | Examine IPv4 routing information |
| `show ipv6 route` | Examine IPv6 routing information |
| `show ip ospf neighbor` | Inspect OSPFv2 neighbor relationships |
| `show ip ospf interface` | Examine OSPF interface parameters and costs |
| `show ip protocols` | Inspect IPv4 routing protocol information |
| `show ip dhcp binding` | Inspect DHCP address bindings on the DHCP server |
| `show ip dhcp pool` | Examine DHCP pool information |
| `show ip nat translations` | Inspect IPv4 NAT translation entries |
| `show ip nat statistics` | Examine NAT operational statistics and interface information |
| `show ip arp` | Inspect IPv4-to-MAC address mappings |
| `show ipv6 neighbors` | Inspect IPv6 neighbor information |
| `ping` | Test network reachability |
| `traceroute` | Investigate network paths |

### Security and Configuration Diagnostics

| Command | Purpose |
|---|---|
| `show access-lists` | Inspect access control list information |
| `show ip interface` | Examine IPv4 interface information and applicable ACL associations |
| `show ipv6 access-list` | Inspect IPv6 access control lists |
| `show ipv6 interface` | Examine IPv6 interface information and applicable ACL associations |
| `show port-security` | Inspect switch port security information |
| `show port-security interface` | Examine security settings and counters for a specified interface |
| `show port-security address` | Inspect secure MAC address information |
| `show ip ssh` | Inspect SSH server settings and status |
| `show running-config` | Inspect the active device configuration |
| `show startup-config` | Inspect the saved startup configuration |

### Configuration Management

| Command | Purpose |
|---|---|
| `copy running-config startup-config` | Save the active configuration as the startup configuration |

These tables summarize representative commands applicable to the configured technologies rather than establishing that every listed command was executed during each activity.

Commands requiring interface identifiers or additional parameters must be completed using the applicable device-specific syntax.

Command availability, syntax, and output may vary according to the simulated device and Packet Tracer capabilities.

The individual infrastructure documents and troubleshooting tickets identify the commands and procedures used during their respective activities.

## Independent Troubleshooting Tickets

Six additional independent Cisco troubleshooting tickets are included in the established lab plan.

These exercises are intended to reinforce the concepts practiced during the guided troubleshooting phase through independent diagnosis, remediation, and verification.

The independent tickets will emphasize:

- Initial incident assessment.
- Independent diagnostic command selection.
- Multi-device fault isolation.
- Configuration and operational-state analysis.
- Root cause identification.
- Corrective action implementation.
- Network and application recovery verification.
- Security-policy regression testing.
- Structured incident documentation.

The independent tickets will be documented separately as they are completed.

**Current progress: 0 of 6 completed.**

They are not included in the current completed-ticket count.

## Supporting Evidence

Supporting evidence has been collected in a companion portfolio document.

The guided troubleshooting evidence consists of 50 numbered evidence groups, in addition to the shared network topology reference.

The evidence includes:

- Network topology.
- Interface and VLAN configuration.
- EtherChannel membership and trunk forwarding.
- Spanning Tree Protocol operational state.
- OSPF neighbor relationships and routing tables.
- NAT/PAT configuration and translations.
- DHCP configuration findings.
- IPv4 and IPv6 addressing.
- ACL and port-security verification.
- Before-and-after connectivity tests.
- Application availability and security-policy checks.
- Controlled routing failover and recovery observations.

### Evidence Review and Publication

Supporting evidence is subject to a final review covering:

- Technical accuracy of screenshot descriptions.
- Consistency between screenshots and written incident reports.
- Evidence numbering and organization.
- Identification of original and recreated fault conditions.
- Identification of supplementary verification evidence.
- Review of potentially sensitive information.
- Appropriate interpretation of diagnostic command output.
- Accurate representation of remediation and verification results.

Controlled fault recreation and supplementary evidence will be identified where applicable rather than presented as original incident observations.

Individual evidence images and corresponding navigation links will be published following visual verification and security review.

## Evidence-Based Troubleshooting

The project emphasizes correlating configuration information, operational state, connectivity tests, and application behavior.

Important technical distinctions include:

- A configured VLAN does not independently establish successful end-to-end VLAN connectivity.
- An operational trunk does not independently establish that every required VLAN is permitted and forwarding.
- EtherChannel membership does not independently establish successful member-link failure recovery.
- An established OSPF neighbor relationship does not independently establish correct end-to-end routing.
- A populated routing table does not independently establish application availability.
- A NAT translation entry does not independently establish successful application communication.
- Successful IPv4 connectivity does not independently establish working IPv6 connectivity.
- A configured ACL does not independently establish that the intended policy is correctly enforced.
- Successful ICMP reachability does not independently establish HTTP, FTP, or SSH service availability.
- A saved startup configuration does not independently establish successful post-reload operation.
- Routing failover and failback observations do not establish production-grade device-level high availability.

These distinctions support accurate fault isolation, root cause analysis, and evidence-based remediation verification.

## Technical Skills Demonstrated

### Network Infrastructure

- Enterprise-style network topology design
- IPv4 subnetting and IPv6 addressing
- Network segmentation
- VLAN and trunk configuration
- Layer 2 and Layer 3 switching
- Inter-VLAN routing
- Infrastructure configuration verification
- Controlled multilayer switch migration
- Infrastructure platform capability validation
- Configuration staging and comparison
- Infrastructure cutover and regression verification
- Known-good baseline preservation
- Startup configuration management

### Routing & Redundancy

- OSPFv2 neighbor and route analysis
- OSPF interface-cost troubleshooting
- Static and floating static routing
- Primary and backup path configuration
- Controlled routing failover and recovery verification
- LACP EtherChannel configuration
- Rapid PVST+ root bridge and forwarding-state analysis

### Network Services

- DHCP configuration and troubleshooting
- DHCP gateway and relay troubleshooting
- NAT/PAT configuration and troubleshooting
- NAT interface-role verification
- NAT source-eligibility analysis
- NAT translation-table interpretation
- Internal and simulated external application connectivity testing

### Network Security

- IPv4 and IPv6 ACL configuration
- Network segmentation and guest isolation
- SSH management access restrictions
- Sticky MAC port security
- Secure MAC address limit verification
- Security violation-counter interpretation
- Application-specific access verification
- Unused-port isolation
- WPA2 wireless security
- Configuration baseline auditing

### NOC & Technical Support

- Structured network troubleshooting
- Service-impact assessment
- Multi-device fault isolation
- IPv4 and IPv6 connectivity comparison
- Multi-vantage-point connectivity testing
- Root cause analysis
- Configuration remediation
- Post-repair regression testing
- Troubleshooting ticket documentation
- Escalation and change-control awareness

## Professional Relevance

This project demonstrates practical infrastructure and troubleshooting skills relevant to:

- Network Operations Center (NOC) Technician or Analyst
- Network Support Technician
- Technical Support Engineer
- IT Infrastructure Support
- Junior Network Administrator

The homelab emphasizes infrastructure configuration, network diagnostics, multi-device fault isolation, service restoration, configuration verification, and structured technical documentation.

## Lab Scope & Limitations

This project was completed within a controlled Cisco Packet Tracer simulation environment.

The ISP router and external application server represent simulated external infrastructure rather than actual internet services.

The project demonstrates hands-on simulated infrastructure configuration, controlled infrastructure migration, guided troubleshooting, and documented verification.

The six completed guided tickets are not represented as production incidents, employment experience, or independently completed troubleshooting exercises.

The independent troubleshooting tickets will be added separately as they are completed.

Redundancy testing demonstrates documented link-path recovery behavior within the simulated environment rather than production-grade device redundancy or measured service-level guarantees.

LACP EtherChannel membership and trunk forwarding were verified, but a separate member-link failure test is not claimed.

References to NOC monitoring alerts, incident priorities, overnight operations, and escalation scenarios reflect simulated troubleshooting exercises.

The original Cisco Catalyst 3560 IPv6 capability limitation was specific to the simulated platform used during the lab and is not presented as a universal limitation of physical Cisco Catalyst 3560 hardware.

The Cisco infrastructure and Ubuntu Server virtual machines operate as independent lab environments.

Supporting screenshot evidence remains pending publication. Packet Tracer project files are maintained locally.

Successful remediation verification establishes the observed restoration of tested network or application functionality rather than comprehensive validation of infrastructure security, performance, or reliability.

---

## Project Navigation

- [Main Project Overview](../README.md)
- [Linux Networking Infrastructure](../01-linux-networking/README.md)
- [Linux and Wireshark Troubleshooting](../03-linux-and-wireshark-troubleshooting/README.md)
