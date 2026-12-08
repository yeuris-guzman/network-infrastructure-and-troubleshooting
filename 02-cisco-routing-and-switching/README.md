# Cisco Routing, Switching & Network Troubleshooting

## Project Overview

A hands-on enterprise-style network infrastructure homelab built using Cisco Packet Tracer.

This project focuses on dual-stack network deployment, routing, switching, network security, service availability, infrastructure migration, redundancy, and structured Network Operations Center (NOC)-style troubleshooting.

The environment incorporates multiple network segments, redundant infrastructure links, dynamic IPv4 routing, IPv6 static routing, network address translation, access-control policies, and internal and simulated external application services.

The project demonstrates practical skills relevant to Network Operations Center (NOC), network support, technical support, network administration, and IT infrastructure roles.

The homelab emphasizes infrastructure configuration, systematic troubleshooting, root cause identification, configuration remediation, service restoration, and evidence-based verification.

---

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

---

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
| Guided troubleshooting tickets | 6 of 6 completed |
| Independent troubleshooting tickets | 6 deferred |
| Corrected source documentation review | Completed |
| Guided ticket Markdown reconciliation | Completed at revision stage |
| Supporting screenshot evidence review | Completed |
| Supporting evidence publication | Pending |
| Packet Tracer project files | Documented as maintained locally |
| Final repository reconciliation | In progress |

The infrastructure deployment and guided troubleshooting phases are complete.

The independent troubleshooting phase has been deferred.

The supporting source documentation and screenshot descriptions have undergone technical review and correction.

Final supporting evidence placement and publication verification remain pending.

---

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

### Key Networking Terminology

| Acronym | Full Meaning |
|---|---|
| VLAN | Virtual Local Area Network |
| SVI | Switched Virtual Interface |
| LACP | Link Aggregation Control Protocol |
| STP | Spanning Tree Protocol |
| Rapid PVST+ | Rapid Per-VLAN Spanning Tree Plus |
| OSPFv2 | Open Shortest Path First Version 2 |
| DHCP | Dynamic Host Configuration Protocol |
| NAT | Network Address Translation |
| PAT | Port Address Translation |
| ACL | Access Control List |
| SSH | Secure Shell |
| MAC | Media Access Control |
| ARP | Address Resolution Protocol |
| NDP | Neighbor Discovery Protocol |
| ICMP | Internet Control Message Protocol |
| HTTP | Hypertext Transfer Protocol |
| FTP | File Transfer Protocol |
| WPA2 | Wi-Fi Protected Access 2 |
| ISP | Internet Service Provider |
| NOC | Network Operations Center |
| AD | Administrative Distance |

---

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

### Inter-VLAN Gateway Configuration

CORE-SW1 provides Layer 3 gateway functionality for the internal VLANs through Switched Virtual Interfaces.

| VLAN | IPv4 Gateway | IPv6 Gateway |
|---|---|---|
| 10 | `192.168.10.1` | `2001:DB8:ACAD:10::1` |
| 20 | `192.168.20.1` | `2001:DB8:ACAD:20::1` |
| 30 | `192.168.30.1` | `2001:DB8:ACAD:30::1` |
| 40 | `192.168.40.1` | `2001:DB8:ACAD:40::1` |

The SVIs provide routing functionality between the configured VLANs, subject to applicable IPv4 and IPv6 access-control policies.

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

---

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

---

## Known-Good Baseline & Configuration Management

The final dual-stack infrastructure baseline was verified and saved following Step 42 of the network build.

Startup configurations were saved on all four Cisco infrastructure devices:

- CORE-SW1
- ACCESS-SW1
- EDGE-R1
- ISP-R1

### Baseline Verification

The final regression verification included:

- Access VLAN assignments.
- DHCP and endpoint addressing.
- IPv4 gateway connectivity.
- IPv6 gateway connectivity.
- Simulated external IPv4 and IPv6 reachability.
- Guest network isolation.
- Permitted HTTP and restricted FTP communication.
- SSH management access restrictions.
- Access-port security verification.

Rapid PVST+ and LACP EtherChannel verification was completed during the preceding infrastructure build steps.

These earlier verification results remain part of the documented baseline.

They are not represented as additional tests independently repeated during Step 42.

### Packet Tracer Project Files

Separate Packet Tracer project files are documented in the source materials:

| File | Purpose |
|---|---|
| `Lab2_DualStack_KnownGood_Baseline.pkt` | Preserved infrastructure baseline following configuration and connectivity verification |
| `Lab2_PacketTracer_Troubleshooting_Working.pkt` | Working copy used for controlled troubleshooting exercises |

The known-good baseline is documented as preserved separately from the troubleshooting working copy.

This separation supports:

- Repeatable troubleshooting exercises.
- Configuration comparison.
- Controlled fault injection.
- Baseline preservation.
- Recovery to a previously verified lab state.
- Identification of configuration deviations.

The source documentation establishes the creation and preservation of these files.

The standalone Packet Tracer files were not included in the supplied master archive used for subsequent portfolio verification.

Their internal configurations were therefore not independently reopened during that review.

No unverified repository download links are provided.

Saving startup configurations preserves the saved device configuration for subsequent startup.

Successful operation following a device reload requires separate verification.

---

## Infrastructure Documentation

| Document | Description |
|---|---|
| [Network Architecture & Topology](documentation/network-architecture.md) | Device inventory, logical topology, addressing, VLAN assignments, and infrastructure design. |
| [VLAN & Switching Configurations](configurations/vlan-and-switching.md) | VLANs, trunking, access ports, Rapid PVST+, LACP EtherChannel, and switching verification. |
| [Routing & Network Services](configurations/routing-and-network-services.md) | IPv4 and IPv6 routing, OSPFv2, DHCP, NAT/PAT, and network service verification. |
| [Network Security Configurations](configurations/network-security.md) | IPv4 and IPv6 ACLs, SSH access restrictions, port security, and guest network isolation. |
| [Redundancy & Baseline Verification](documentation/redundancy-and-baseline-verification.md) | Primary and backup paths, routing preference, controlled failover testing, and known-good baseline verification. |

These documents provide detailed technical information supporting the infrastructure configuration and verification activities summarized in this README.

---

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

### LACP EtherChannel

The core and access switches use LACP to aggregate compatible physical Ethernet links into a single logical Layer 2 interface.

The verified final EtherChannel configuration is:

| Device | Logical Interface | Physical Members |
|---|---|---|
| CORE-SW1 | Port-channel1 | Gi1/0/1, Gi1/0/4 |
| ACCESS-SW1 | Port-channel1 | Gi0/1, Gi0/2 |

### Logical Trunk Configuration

| Parameter | Configuration |
|---|---|
| Logical Interface | Port-channel1 |
| EtherChannel Protocol | LACP |
| Negotiation Mode | Active on both switches |
| Trunk Encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10, 20, 30, 40, 999 |
| Verified Port-Channel State | Po1(SU) |
| Verified Physical Member State | Both members marked (P) |

The final logical trunk is Port-channel1 rather than two independent forwarding trunks.

The physical interfaces operate as members of the logical EtherChannel bundle.

In the documented EtherChannel summary output:

- S identifies a Layer 2 port channel.
- U identifies an in-use port channel.
- P identifies a physical interface bundled into the port channel.

Rapid PVST+ evaluates the logical port channel as part of the spanning-tree topology.

The documented verification established operational EtherChannel membership and trunk forwarding.

A separate member-link failure test is not claimed.

### Rapid PVST+

Rapid PVST+ provides per-VLAN spanning-tree operation and Layer 2 loop prevention.

The core switch was configured as the intended root bridge for the applicable VLANs.

Verification included examination of spanning-tree root information, port roles, forwarding states, and the logical EtherChannel uplink.

The documented verification establishes the observed spanning-tree state for the tested configuration.

It does not establish measured convergence performance for every possible Layer 2 failure.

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
- IPv4 and IPv6 connectivity and applicable service verification.

NAT/PAT provides IPv4 address and port translation and is not treated as a substitute for network access-control policies.

### DHCP and Access-Control Dependencies

DHCP provides dynamic IPv4 configuration to applicable client endpoints.

The documented infrastructure includes DHCP relay configuration where required.

During the guest network configuration, the original access-control policy interfered with initial DHCP communication.

A client requesting its initial IPv4 configuration does not yet possess an address within the assigned guest subnet.

Consequently, a rule permitting traffic only from the configured guest subnet did not cover the initial DHCP exchange.

The guest ACL was corrected by placing the applicable DHCP exception before the restrictive policy entries.

The documented DHCP exception was:

`access-list 140 permit udp any eq bootpc any eq bootps`

The Users VLAN application-access ACL also incorporated an applicable DHCP exception.

This configuration demonstrates the importance of evaluating network security policies alongside the protocols and services required for normal endpoint operation.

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

### Guest Network Isolation

The guest network is assigned to VLAN 40.

The documented IPv4 guest policy restricts access to the management, user, and server networks while permitting applicable external communication.

The DHCP exception preserves the initial client addressing process.

IPv6 access-control policies are configured and evaluated separately from IPv4 policies.

Successful IPv4 guest isolation does not independently establish equivalent IPv6 policy enforcement.

### Application Access Restrictions

The documented Users VLAN IPv4 application policy permits HTTP access to the internal application server while restricting FTP access for the applicable tested traffic.

The verification distinguishes between:

- Successful network-layer reachability.
- Successful TCP connectivity.
- Successful application communication.
- Expected security-policy enforcement.

An established TCP connection or an FTP server greeting does not independently establish successful authenticated FTP access.

### SSH Management Security

SSH provides secure remote administration of the simulated Cisco infrastructure.

The documented configuration restricts management access to authorized management sources.

Verification included permitted management access and restricted access from the tested unauthorized source network.

Historical RSA key-generation settings reflect the capabilities and compatibility requirements of the simulated Cisco platforms.

Simulator-compatible RSA settings should not be interpreted as current production cryptographic recommendations.

Production environments require appropriately supported modern cryptographic settings and applicable organizational security standards.

### Switch Port Security

Sticky MAC port security was configured on applicable access ports.

The documented configuration and troubleshooting activities included:

- Secure MAC address learning.
- Maximum secure MAC address configuration.
- Security violation-mode configuration.
- Violation-counter inspection.
- Controlled security violation and recovery verification.
- Access-port connectivity verification.

The final baseline verification included ACCESS-SW1 Fa0/2 with:

| Parameter | Verified State |
|---|---|
| Port Security | Enabled |
| Port Status | Secure-up |
| Violation Mode | Shutdown |
| Maximum Secure MAC Addresses | 1 |
| Sticky MAC Addresses | 1 |
| Security Violations | 0 |

The maximum secure MAC address setting controls the permitted number of secure MAC addresses.

It is not exclusively a limit on sticky MAC addresses.

Port security supplements other network access controls and is not a substitute for comprehensive endpoint authentication.

---

## Infrastructure Redundancy

The infrastructure includes primary and backup routed paths between CORE-SW1 and EDGE-R1.

### IPv4 Routing Redundancy

IPv4 routing redundancy is implemented using OSPFv2.

OSPF exchanges routing information between participating devices and calculates paths using cumulative OSPF costs.

Interface-cost configuration influences primary and backup path selection.

The documented troubleshooting activities include:

- OSPF neighbor verification.
- Routing-table inspection.
- Interface-cost analysis.
- Primary and backup path identification.
- Controlled failover testing.
- Recovery and path-preference verification.

An established OSPF neighbor relationship does not independently establish correct end-to-end routing or successful application communication.

OSPF neighbor state, route selection, interface configuration, and connectivity results are evaluated together.

### IPv6 Routing Redundancy

IPv6 routing redundancy is implemented using primary and floating static routes.

A floating static route provides an alternative when the preferred route to the same destination prefix is no longer eligible for installation and the alternative route remains valid.

The documented IPv6 redundancy configuration uses higher administrative distance for the floating backup routes.

The backup routes use administrative distance 200.

During controlled failover verification, an IPv6 route-selection issue was identified on EDGE-R1.

The original next-hop-only primary return routes remained selected under the observed failure condition.

The primary return routes were corrected by specifying both the primary outgoing interface and the next-hop IPv6 address.

The existing floating backup routes were retained.

Subsequent verification established backup route selection during the controlled primary-link failure and restoration of the preferred path following recovery.

This demonstrates the importance of verifying actual route installation and forwarding behavior rather than relying solely on the presence of configured backup routes.

### Layer 2 Redundancy and Loop Prevention

Layer 2 infrastructure incorporates LACP EtherChannel and Rapid PVST+.

These technologies address different aspects of network availability:

- OSPFv2 provides dynamic IPv4 routing and alternative path selection.
- Floating static routes provide configured alternative IPv6 routes.
- LACP EtherChannel combines compatible Ethernet links into a logical link.
- Rapid PVST+ provides per-VLAN spanning-tree operation and Layer 2 loop prevention.

The documented redundancy testing focuses on controlled routing failover and recovery.

A separate EtherChannel member-link failure test is not claimed.

The redundancy design does not eliminate all single points of failure or establish production-grade device-level high availability.

---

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
| LACP EtherChannel | Bundled member interfaces and logical trunk forwarding verified |
| Rapid PVST+ | Intended root bridge and forwarding states verified |
| Infrastructure migration | Replacement core switch deployment and regression testing completed |
| Configuration management | All four Cisco startup configurations saved |
| Baseline preservation | Separate known-good and troubleshooting working copies documented |

These outcomes apply to the documented configuration states and tested network traffic.

The corrected supporting documentation distinguishes original observations, controlled fault recreation, supplementary evidence, documented corrective actions, and post-repair verification.

Routing redundancy verification does not imply that every possible infrastructure failure condition was tested.

---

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

### Guided Ticket Completion

| Category | Count |
|---|---:|
| Completed guided Cisco tickets | 6 |
| Deferred independent Cisco tickets | 6 |
| Total completed Cisco troubleshooting tickets | 6 |

The deferred independent tickets are excluded from the completed-ticket count.

---

## Troubleshooting Methodology

The guided exercises incorporated a structured troubleshooting approach:

1. Establish the reported symptoms and affected service scope.
2. Verify endpoint IP addressing, gateway configuration, and interface status.
3. Identify expected network and application behavior.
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

The methodology also distinguishes the identification of a configuration fault from the verification of its corrective action.

---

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

---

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
- Structured troubleshooting ticket documentation.

The independent tickets will be documented separately when this phase resumes.

**Current progress: 0 of 6 completed — deferred.**

They are not included in the current completed-ticket count.

---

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

The numbered evidence groups may contain multiple screenshot panels or supplementary observations.

The evidence numbering does not represent a count of individual image files.

### Evidence Review

The supporting Cisco documentation and screenshot descriptions have undergone technical review and correction.

The review addressed:

- Technical accuracy of screenshot descriptions.
- Consistency between screenshots and written troubleshooting tickets.
- Evidence numbering and organization.
- Identification of original and recreated fault conditions.
- Identification of supplementary verification evidence.
- Review of potentially sensitive information.
- Appropriate interpretation of diagnostic command output.
- Accurate representation of remediation and verification results.
- Distinction between documented actions and directly pictured actions.
- Preservation of original screenshot numbering.

Controlled fault recreation and supplementary evidence are identified where applicable rather than presented as original incident observations.

### Evidence Attribution

The corrected evidence documentation preserves important distinctions between the underlying troubleshooting activities and the observations directly established by individual screenshots.

Examples include:

| Evidence | Attribution |
|---|---|
| Screenshot #12 | Controlled fault recreation with capture provenance limitations |
| Screenshot #17 | Degraded EtherChannel membership rather than port-security verification |
| Screenshot #23 | Connected interface state rather than direct evidence of the original shutdown condition |
| Screenshot #36 | Recreated pre-repair IPv6 ACL condition |
| Screenshot #41 | HTTP connectivity rather than direct proof of final OSPF route selection or adjacency state |

These distinctions prevent individual screenshots from being used to support conclusions beyond their actual contents.

Detailed evidence interpretations are maintained in the corresponding guided troubleshooting tickets and corrected portfolio evidence document.

### Supporting Source Documentation

The Cisco infrastructure and guided troubleshooting activities are supported by the corrected versions of:

- `Lab_2_Packet_Tracer_Build_SANITIZED_FINAL.docx`
- `Lab_2_Packet_Tracer_Roadmap_FINAL.docx`
- `(REVIEW) Guided_Packet_Tracer_Incident_Reports_Triple_Checked_Numbering.docx`
- `Cisco_Guided_Portfolio_Evidence_SANITIZED.docx`

The original source filenames are retained for accurate document identification.

The troubleshooting exercises are referred to as tickets throughout the repository.

The corrected source documentation is available within the corrected master archive.

### Evidence Publication Status

| Evidence Component | Status |
|---|---|
| Infrastructure build documentation | Reviewed and corrected |
| Cisco lab roadmap | Reviewed and corrected |
| Guided troubleshooting documentation | Reviewed and corrected |
| Numbered screenshot evidence descriptions | Reviewed and corrected |
| Original screenshot numbering | Preserved |
| Guided ticket Markdown revisions | Delivered |
| Standalone Packet Tracer project files | Not included in supplied master archive |
| Final supporting evidence placement | Pending |
| Final GitHub publication verification | Pending |

Technical evidence review and public publication suitability are separate considerations.

Availability within the corrected master archive does not independently establish that the supporting files have been published to GitHub.

Individual evidence assets and corresponding navigation links remain subject to final placement, security, and publication verification.

No unverified screenshot or Packet Tracer download paths are provided.

---

## Evidence-Based Troubleshooting

The project emphasizes correlating configuration information, operational state, connectivity tests, and application behavior.

Important technical distinctions include:

- A configured VLAN does not independently establish successful end-to-end VLAN connectivity.
- An operational trunk does not independently establish that every required VLAN is permitted and forwarding.
- EtherChannel membership does not independently establish successful member-link failure recovery.
- An established OSPF neighbor relationship does not independently establish correct end-to-end routing.
- A populated routing table does not independently establish application availability.
- A configured backup route does not independently establish successful failover.
- A NAT translation entry does not independently establish successful application communication.
- Successful IPv4 connectivity does not independently establish working IPv6 connectivity.
- A configured ACL does not independently establish that the intended policy is correctly enforced.
- Successful ICMP reachability does not independently establish HTTP, FTP, or SSH service availability.
- Successful TCP connectivity does not independently establish application authentication.
- A secure MAC address limit is not exclusively a sticky MAC address limit.
- A connected interface screenshot does not independently establish its earlier shutdown state.
- A successful application response does not independently establish a particular routing path.
- A saved startup configuration does not independently establish successful post-reload operation.
- Routing failover and failback observations do not establish production-grade device-level high availability.

These distinctions support accurate fault isolation, root cause analysis, and evidence-based remediation verification.

---

## Technical Skills Demonstrated

### Network Infrastructure

- Enterprise-style network topology design.
- IPv4 subnetting and IPv6 addressing.
- Network segmentation.
- VLAN and trunk configuration.
- Layer 2 and Layer 3 switching.
- Inter-VLAN routing.
- Switched Virtual Interface configuration.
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
- Administrative distance interpretation.
- Primary and backup path configuration.
- Controlled routing failover and recovery verification.
- LACP EtherChannel configuration.
- Logical port-channel verification.
- Rapid PVST+ root bridge and forwarding-state analysis.

### Network Services

- DHCP configuration and troubleshooting.
- DHCP gateway and relay troubleshooting.
- DHCP and ACL dependency analysis.
- NAT/PAT configuration and troubleshooting.
- NAT interface-role verification.
- NAT source-eligibility analysis.
- NAT translation-table interpretation.
- Internal and simulated external application connectivity testing.

### Network Security

- IPv4 and IPv6 ACL configuration.
- Network segmentation and guest isolation.
- SSH management access restrictions.
- Sticky MAC port security.
- Secure MAC address limit verification.
- Security violation-counter interpretation.
- Application-specific access verification.
- Unused-port isolation.
- WPA2 wireless security.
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
- Evidence-based technical verification.
- Escalation and change-control awareness.

---

## Professional Relevance

This project demonstrates practical infrastructure and troubleshooting skills relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Network Support Technician.
- Technical Support Engineer.
- IT Infrastructure Support.
- Junior Network Administrator.

The homelab emphasizes infrastructure configuration, network diagnostics, multi-device fault isolation, service restoration, configuration verification, and structured technical documentation.

### Network Operations

- Network infrastructure diagnostics.
- Routing and switching troubleshooting.
- Network service availability verification.
- Service-impact assessment.
- Primary and backup path analysis.
- Structured incident investigation.
- Root cause identification.
- Post-resolution verification.

### Network Administration

- VLAN segmentation and inter-VLAN routing.
- IPv4 and IPv6 configuration.
- Dynamic and static routing.
- Network infrastructure redundancy.
- DHCP and NAT/PAT configuration.
- Infrastructure configuration management.
- Controlled migration and regression testing.

### Network Security

- Access-control policy configuration.
- Guest network isolation.
- Restricted device management.
- Access-port security.
- Security-policy troubleshooting.
- Permitted and denied traffic verification.

The project applies routing, switching, infrastructure security, and troubleshooting concepts relevant to Cisco CCNA-level networking knowledge within a controlled simulation environment.

---

## Lab Scope & Limitations

This project was completed within a controlled Cisco Packet Tracer simulation environment.

The ISP router and external application server represent simulated external infrastructure rather than actual Internet services.

The project demonstrates hands-on simulated infrastructure configuration, controlled infrastructure migration, guided troubleshooting, and documented verification.

The six completed guided tickets are not represented as production incidents, employment experience, or independently completed troubleshooting exercises.

The six independent Cisco troubleshooting tickets are deferred and will be documented separately when completed.

Redundancy testing demonstrates documented link-path recovery behavior within the simulated environment rather than production-grade device redundancy or measured service-level guarantees.

LACP EtherChannel membership and trunk forwarding were verified, but a separate member-link failure test is not claimed.

References to NOC monitoring alerts, incident priorities, overnight operations, and escalation scenarios reflect simulated troubleshooting exercises.

No completed PRTG, Zabbix, or other dedicated network monitoring platform deployment is claimed.

Optional ASA and advanced infrastructure extensions remain outside the completed project scope.

The original Cisco Catalyst 3560 IPv6 capability limitation was specific to the simulated platform used during the lab and is not presented as a universal limitation of physical Cisco Catalyst 3560 hardware.

Simulator-compatible cryptographic settings are not presented as production security recommendations.

The Cisco infrastructure and Ubuntu Server virtual machines operate as separate lab environments.

The source documentation records the creation and preservation of the known-good Packet Tracer baseline and troubleshooting working copy.

The standalone Packet Tracer files were not included in the supplied master archive and were not independently reopened during subsequent portfolio verification.

The supporting documentation and screenshot descriptions have undergone corrective review.

Final supporting evidence placement and GitHub publication verification remain pending.

Successful remediation verification establishes the observed restoration of tested network or application functionality rather than comprehensive validation of infrastructure security, performance, or reliability.

---

## Project Navigation

- [Main Project Overview](../README.md)
- [Linux Networking Infrastructure](../01-linux-networking/README.md)
- [Linux and Wireshark Troubleshooting](../03-linux-and-wireshark-troubleshooting/README.md)
