# Network Infrastructure & Troubleshooting

## Project Overview

A hands-on IT infrastructure homelab focused on network deployment, configuration, diagnostics, packet analysis, network security, and structured incident troubleshooting.

The project consists of three complementary technical components:

- **Linux Networking:** Network configuration, service deployment, and connectivity verification using Ubuntu Server virtual machines in Oracle VirtualBox.
- **Cisco Routing and Switching:** Enterprise-style network infrastructure configured and tested within Cisco Packet Tracer.
- **Linux and Wireshark Troubleshooting:** Network diagnostics, packet-level analysis, service troubleshooting, and correlation of Linux system information with captured network traffic.

The Linux virtual machines and Cisco Packet Tracer topology operate as separate lab environments.

This project demonstrates practical skills relevant to Network Operations Center (NOC), technical support, network administration, Linux support, and IT infrastructure roles.

The homelab emphasizes systematic troubleshooting, root cause identification, targeted corrective actions, service restoration, and evidence-based verification.

---

## Project Highlights

| Accomplishment | Status |
|---|---|
| Linux network infrastructure | Completed |
| Cisco enterprise-style network topology | Completed |
| IPv4 and IPv6 dual-stack configuration | Completed |
| Foundational Wireshark exercises | 7 completed |
| Guided Cisco troubleshooting tickets | 6 completed |
| Guided Linux and Wireshark tickets | 6 completed |
| Total completed guided troubleshooting tickets | 12 |
| Original PCAP files verified | 18 |
| Packet records verified | 654 |
| Numbered portfolio screenshot entries | 69 |
| Independent troubleshooting tickets | 12 deferred |

The completed troubleshooting tickets document controlled network and service failures, diagnostic procedures, root cause identification, corrective actions, and verification results.

The seven foundational packet-analysis exercises are documented separately and are not included in the troubleshooting ticket count.

---

## Project Navigation

| Project Section | Description |
|---|---|
| [Linux Networking & Services](01-linux-networking/README.md) | Ubuntu Server network configuration, service deployment, and security |
| [Cisco Routing and Switching](02-cisco-routing-and-switching/README.md) | Enterprise-style routing, switching, segmentation, redundancy, and troubleshooting |
| [Linux & Wireshark Troubleshooting](03-linux-and-wireshark-troubleshooting/README.md) | Linux network and service diagnostics supported by packet analysis |
| [Foundational Wireshark Exercises](03-linux-and-wireshark-troubleshooting/foundational-exercises/README.md) | Seven completed packet-analysis exercises |
| [Guided Linux Troubleshooting Tickets](03-linux-and-wireshark-troubleshooting/guided-incidents/README.md) | Six completed guided Linux and Wireshark investigations |
| [Network Monitoring & NOC Operations](network-monitoring-and-noc-operations/README.md) | Planned monitoring and operational extensions |
| [Future Homelab Development Roadmap](future-homelab-roadmap/README.md) | Planned technical development, future infrastructure projects, and cross-lab integration |

Each completed project section contains technical documentation, configuration information, troubleshooting procedures, and applicable supporting evidence references.

---

## Project Objectives

- Deploy and configure interconnected Linux virtual machines.
- Configure and verify IPv4 and IPv6 network connectivity.
- Implement enterprise-style routing and switching technologies.
- Configure network segmentation and access control mechanisms.
- Establish and verify network services.
- Diagnose network connectivity and application service failures.
- Capture and analyze network traffic using tcpdump and Wireshark.
- Correlate packet-level evidence with system and service diagnostics.
- Identify demonstrated root causes of network and service failures.
- Implement and verify targeted corrective actions.
- Document troubleshooting activities using structured tickets.
- Develop repeatable troubleshooting methodologies applicable to operational IT environments.

---

## Lab Environment

The homelab consists of two primary infrastructure environments.

| Environment | Platform | Purpose |
|---|---|---|
| Linux Infrastructure | Ubuntu Server and Oracle VirtualBox | Network configuration, service administration, connectivity diagnostics, and packet capture |
| Cisco Infrastructure | Cisco Packet Tracer | Enterprise-style routing, switching, segmentation, redundancy, and network security |

### Linux Environment

The Linux environment uses two operational Ubuntu Server virtual machines:

- Ubuntu-Server01
- Ubuntu-Server02

Both virtual machines use separate network interfaces for external and private connectivity.

| Interface | Network Type | Purpose |
|---|---|---|
| enp0s3 | VirtualBox NAT | Applicable external network connectivity |
| enp0s8 | VirtualBox Internal Network | Private server-to-server communication |

The private VirtualBox Internal Network is named `labnet`.

### Private Linux Network Addressing

| System | IPv4 Address | IPv6 Address |
|---|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` | `fd00:50::10/64` |
| Ubuntu-Server02 | `192.168.50.20/24` | `fd00:50::20/64` |

The private IPv6 addresses are Unique Local Addresses (ULAs).

Persistent private network addressing is configured through Netplan.

The Linux infrastructure supports private IPv4 and IPv6 communication, remote administration, web service testing, firewall diagnostics, and packet capture.

### Cisco Environment

The Cisco environment consists of an enterprise-style network topology implemented in Cisco Packet Tracer.

The topology includes:

- Core switching.
- Access switching.
- Edge routing.
- Simulated ISP connectivity.
- Multiple VLANs.
- Client and server endpoints.
- Primary and backup network paths.
- IPv4 and IPv6 addressing.
- Network segmentation and access control.

The Cisco environment uses simulated networking equipment rather than physical enterprise devices.

Both environments provide controlled conditions for infrastructure configuration, fault isolation, troubleshooting, and remediation verification.

---

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux networking and service administration |
| Oracle VirtualBox | Virtual machine deployment and virtual network configuration |
| Cisco Packet Tracer | Simulated enterprise network deployment and troubleshooting |
| Cisco IOS | Routing, switching, and security configuration within Packet Tracer |
| Wireshark | Packet inspection and protocol analysis |
| tcpdump | Command-line network traffic capture |
| Netplan | Persistent Linux network configuration |
| Nginx | HTTP web service deployment and troubleshooting |
| OpenSSH | Secure remote administration and authentication |
| UFW | Linux host-based firewall configuration |
| iptables | IPv4 packet filtering and firewall diagnostics |
| systemd | Service and socket management |
| systemd-resolved | DNS resolver configuration and troubleshooting |
| Python HTTP Server | Temporary HTTP service deployment for controlled testing |
| Linux Networking Utilities | Connectivity, routing, socket, and neighbor diagnostics |

---

## Core Competencies

### Network Infrastructure

- IPv4 and IPv6 addressing.
- Subnetting and network segmentation.
- Default gateway configuration.
- Static and dynamic routing.
- VLAN configuration.
- IEEE 802.1Q trunking.
- Inter-VLAN routing.
- Single-area OSPFv2.
- Static and floating static routes.
- Rapid PVST+.
- LACP EtherChannel.
- DHCP configuration.
- IPv4 NAT and PAT.
- Dual-stack network connectivity.
- Primary and backup routing paths.

### Linux Networking and Administration

- Network interface configuration.
- Static and dynamic IP addressing.
- Persistent Netplan configuration.
- Routing table analysis.
- Default route troubleshooting.
- DNS resolver configuration.
- ARP and IPv6 Neighbor Discovery.
- SSH service and socket configuration.
- HTTP service configuration.
- Host-based firewall administration.
- Network socket and listener analysis.
- Service and authentication log interpretation.
- MTU configuration and troubleshooting.
- Network service availability verification.

### Network Security

- Network segmentation.
- IPv4 and IPv6 access control lists.
- Switch port security.
- SSH-based device management.
- Management access restrictions.
- Host-based firewall rules.
- Network service exposure analysis.
- SSH public-key authentication.
- Filesystem permissions and access control.
- Least privilege considerations.

### Packet Analysis

- Ethernet frame interpretation.
- ARP request and reply analysis.
- ICMP Echo Request and Echo Reply analysis.
- TCP connection establishment and termination.
- TCP sequence and acknowledgment analysis.
- TCP retransmission analysis.
- TCP timeout and reset identification.
- DNS query and response correlation.
- IPv4 and IPv6 traffic analysis.
- HTTP request and response interpretation.
- SSH protocol negotiation analysis.
- Encrypted SSH traffic interpretation.
- Packet timing and communication flow analysis.

### Incident Troubleshooting

- Symptom identification.
- Layered network diagnostics.
- Fault isolation.
- Root cause analysis.
- System and service verification.
- Packet-level evidence interpretation.
- Corrective action implementation.
- Connectivity and service restoration.
- Post-remediation validation.
- Structured troubleshooting ticket documentation.

---

## 01 — Linux Networking & Services

The Linux networking component establishes the virtualized infrastructure used for network configuration, connectivity testing, network service administration, and troubleshooting.

### Infrastructure Configuration

- Ubuntu Server virtual machine deployment.
- Oracle VirtualBox network adapter configuration.
- NAT and Internal Network connectivity.
- Static private IPv4 addressing.
- Static private IPv6 addressing.
- Persistent Netplan configuration.
- Routing and default gateway configuration.
- DNS resolver configuration.
- Network interface and MTU configuration.

### Network Services and Security

- OpenSSH server configuration.
- SSH remote administration.
- SSH service and socket diagnostics.
- Custom SSH port configuration and troubleshooting.
- Nginx web server deployment.
- HTTP service availability testing.
- Network socket and listener verification.
- UFW and iptables firewall configuration and diagnostics.
- IPv4 and IPv6 service connectivity testing.

### Diagnostic Activities

- Network interface and IP address verification.
- Routing table and gateway analysis.
- DNS resolution troubleshooting.
- Network socket and listener inspection.
- Service status and log analysis.
- Firewall rule inspection.
- ARP and IPv6 Neighbor Discovery analysis.
- Application connectivity verification.

### Verified Infrastructure Outcomes

The completed Linux infrastructure establishes:

- Private IPv4 communication between both virtual machines.
- Private IPv6 communication between both virtual machines.
- Applicable external connectivity through VirtualBox NAT.
- Persistent private network configuration.
- SSH remote administration.
- Nginx HTTP service availability.
- IPv4 and IPv6 HTTP connectivity verification.
- Host-based firewall configuration.

The custom SSH port 2222 was used during a documented configuration and troubleshooting exercise.

The later verified baseline uses TCP port 22 for SSH.

The documented IPv6 HTTP firewall rule is broader than the corresponding source-restricted IPv4 HTTP rule.

Successful IPv6 SSH connectivity is not asserted without supporting verification.

This component provides the infrastructure foundation for subsequent Linux and Wireshark troubleshooting activities.

See [Linux Networking & Services](01-linux-networking/README.md) for detailed configuration and supporting documentation.

---

## 02 — Cisco Routing and Switching

The Cisco component implements an enterprise-style network topology within Cisco Packet Tracer.

The topology includes core and access switching, edge routing, simulated ISP connectivity, segmented networks, endpoint devices, and redundant network paths.

### Network Configuration

| Technology | Implementation Focus |
|---|---|
| VLANs | Logical network segmentation using VLANs 10, 20, 30, and 40 |
| Native VLAN | Dedicated native VLAN 999 configuration |
| IEEE 802.1Q | VLAN trunk connectivity between network devices |
| Inter-VLAN Routing | Layer 3 communication between VLANs, subject to applicable access controls |
| OSPFv2 | Single-area dynamic IPv4 routing |
| Static Routing | Explicit network path configuration |
| Floating Static Routes | Alternative routes with higher administrative distance than preferred routes |
| Rapid PVST+ | Per-VLAN spanning-tree operation, loop prevention, and convergence |
| LACP EtherChannel | Negotiated aggregation of compatible Ethernet links |
| DHCP | Dynamic IPv4 address assignment |
| ACLs | IPv4 and IPv6 traffic filtering |
| Port Security | Control of permitted source MAC addresses on configured switch ports |
| SSH | Secure remote device administration |
| NAT/PAT | IPv4 address and port translation |
| Dual-Stack Networking | IPv4 and IPv6 network operation |

### Core Network Devices

| Device | Role |
|---|---|
| CORE-SW1 | Core switching and Layer 3 network connectivity |
| ACCESS-SW1 | Endpoint access switching |
| EDGE-R1 | Edge routing and external connectivity |
| ISP-R1 | Simulated upstream network connectivity |

### Redundancy and Network Availability

The Cisco infrastructure incorporates:

- Primary and secondary routing paths.
- OSPFv2 dynamic routing.
- Static and floating static routes.
- IPv6 primary and backup routing.
- Rapid PVST+ loop prevention.
- LACP EtherChannel link aggregation.
- Controlled failover and failback verification.

The completed Cisco build includes a documented Step 42 dual-stack known-good baseline.

The baseline verification covered applicable:

- VLAN and endpoint configuration.
- DHCP and client addressing.
- IPv4 and IPv6 gateway connectivity.
- IPv4 and IPv6 external connectivity.
- Guest network isolation.
- HTTP and FTP access policy.
- SSH management access restrictions.
- Switch port security.

Rapid PVST+ and LACP EtherChannel were verified during earlier build stages.

The final build documentation records saved startup configurations on all four Cisco network devices.

The documented Packet Tracer baseline and separate troubleshooting working copy were saved during the original lab activities.

The standalone Packet Tracer files were not included in the supplied master evidence archive and are not represented as currently available repository downloads.

### Troubleshooting Coverage

The Cisco infrastructure and guided troubleshooting activities cover technologies and fault conditions involving:

- Switch port connectivity.
- VLAN assignment.
- Trunk and native VLAN configuration.
- Inter-VLAN communication.
- Default gateway connectivity.
- EtherChannel configuration.
- Spanning-tree operation.
- Port security.
- OSPF routing and convergence.
- Static and floating static routing.
- Access control lists.
- DHCP and DHCP relay.
- NAT/PAT operation.
- IPv4 and IPv6 connectivity.

See [Cisco Routing and Switching](02-cisco-routing-and-switching/README.md) for the detailed infrastructure documentation and troubleshooting ticket register.

---

## 03 — Linux & Wireshark Troubleshooting

The Linux and Wireshark component combines network diagnostics, packet analysis, service troubleshooting, and host-level evidence correlation.

The exercises use Linux command-line utilities, tcpdump captures, Wireshark packet analysis, service inspection, firewall diagnostics, and system logs.

The completed activities consist of:

- Seven foundational packet-analysis exercises.
- Six guided Linux and Wireshark troubleshooting tickets.

The foundational exercises establish reference communication patterns used throughout the guided troubleshooting phase.

---

## Foundational Wireshark Exercises

Seven foundational exercises were completed to establish reference patterns for successful and unsuccessful network communication.

| Exercise | Technical Focus | Packets |
|---|---|---:|
| [FND-001 — HTTP Success](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-001-http-success.md) | TCP establishment and HTTP 200 OK | 10 |
| [FND-002 — ARP Request and Reply](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-002-arp-request-reply.md) | Unicast ARP address resolution | 2 |
| [FND-003 — ICMP Echo Request and Reply](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-003-icmp-echo-request-reply.md) | IPv4 reachability verification | 2 |
| [FND-004 — DNS A and AAAA Records](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-004-dns-a-aaaa-records.md) | DNS resolution over IPv6 transport | 8 |
| [FND-005 — SSH Encrypted Traffic](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-005-ssh-encrypted-traffic.md) | SSH negotiation and encrypted communication | 20 |
| [FND-006 — TCP Timeout](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-006-tcp-timeout.md) | Unanswered TCP SYN and retransmission | 2 |
| [FND-007 — TCP Reset](03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-007-tcp-reset.md) | TCP SYN followed by RST/ACK | 2 |
| **Total** | **7 completed exercises** | **46** |

The exercises demonstrate protocol behavior, packet inspection, network communication patterns, and correlation between packet captures and Linux-side evidence.

The foundational TCP timeout and reset exercises establish reference patterns for distinguishing unanswered connection attempts from explicit connection refusals.

The foundational SSH exercise demonstrates the importance of correlating encrypted packet traffic with host-side authentication logs.

See [Foundational Wireshark Exercises](03-linux-and-wireshark-troubleshooting/foundational-exercises/README.md) for the complete exercise documentation and verified capture inventory.

---

## Completed Troubleshooting Tickets

A total of 12 guided troubleshooting tickets were completed across the Cisco and Linux environments.

Each ticket documents a controlled troubleshooting investigation involving relevant network or service faults, diagnostic procedures, root cause identification, corrective actions, and verification.

### Guided Cisco Packet Tracer Tickets

Six guided Cisco troubleshooting tickets were completed using the simulated enterprise-style network.

| Ticket | Status |
|---|---|
| [Cisco INC-001](02-cisco-routing-and-switching/guided-incidents/INC-001.md) | Completed |
| [Cisco INC-002](02-cisco-routing-and-switching/guided-incidents/INC-002.md) | Completed |
| [Cisco INC-003](02-cisco-routing-and-switching/guided-incidents/INC-003.md) | Completed |
| [Cisco INC-004](02-cisco-routing-and-switching/guided-incidents/INC-004.md) | Completed |
| [Cisco INC-005](02-cisco-routing-and-switching/guided-incidents/INC-005.md) | Completed |
| [Cisco INC-006](02-cisco-routing-and-switching/guided-incidents/INC-006.md) | Completed |

The Cisco tickets involve controlled configuration deviations and network service failures across routing, switching, redundancy, segmentation, and network security technologies.

The individual tickets document the specific faults investigated, configuration corrections, supporting device output, and applicable verification results.

See [Cisco Routing and Switching](02-cisco-routing-and-switching/README.md) for the corresponding infrastructure and troubleshooting overview.

### Guided Linux and Wireshark Tickets

Six guided Linux and Wireshark troubleshooting tickets were completed using the Ubuntu Server environment.

| Ticket | Scenario | Documented Root Cause |
|---|---|---|
| [Linux INC-001](03-linux-and-wireshark-troubleshooting/guided-incidents/INC-001-tcp-service-unreachable.md) | TCP Service Unreachable | Firewall filtering and an absent TCP listener |
| [Linux INC-002](03-linux-and-wireshark-troubleshooting/guided-incidents/INC-002-dns-resolution-failure.md) | DNS Resolution Failure | Incorrect DNS resolver configuration |
| [Linux INC-003](03-linux-and-wireshark-troubleshooting/guided-incidents/INC-003-ssh-authentication-failure.md) | SSH Authentication Failure | Missing authorized_keys file |
| [Linux INC-004](03-linux-and-wireshark-troubleshooting/guided-incidents/INC-004-http-403-forbidden.md) | HTTP 403 Forbidden | Restrictive web directory permissions |
| [Linux INC-005](03-linux-and-wireshark-troubleshooting/guided-incidents/INC-005-host-reachability-arp-failure.md) | Host Reachability and ARP Failure | Disabled private network interface |
| [Linux INC-006](03-linux-and-wireshark-troubleshooting/guided-incidents/INC-006-incorrect-routing-path.md) | Incorrect Routing Path | Incorrect destination-specific on-link route |

### Linux Ticket Resolution Summary

| Ticket | Corrective Action | Verification |
|---|---|---|
| INC-001 | Temporary firewall exception and HTTP listener | Successful TCP and HTTP communication |
| INC-002 | Restore DNS resolver configuration and flush caches | Successful A and AAAA record resolution |
| INC-003 | Restore authorized_keys | Successful public-key authentication and remote shell access |
| INC-004 | Correct directory permissions from 700 to 755 | HTTP 200 OK response |
| INC-005 | Restore the private network interface | Successful ARP and ICMP communication |
| INC-006 | Remove the incorrect destination-specific route | Correct gateway selection and successful external ICMP communication |

Each ticket documents the investigation process, relevant Linux diagnostic information, supporting network evidence, corrective actions, and service or connectivity verification.

The Linux and Cisco ticket identifiers are maintained within their respective project directories.

See [Guided Linux Troubleshooting Tickets](03-linux-and-wireshark-troubleshooting/guided-incidents/README.md) for detailed investigations and evidence references.

---

## Independent Troubleshooting Tickets

The independent troubleshooting phase is maintained separately from the completed guided activities.

| Independent Troubleshooting Track | Completed | Deferred |
|---|---:|---:|
| Cisco Packet Tracer | 0 | 6 |
| Linux and Wireshark | 0 | 6 |
| **Total** | **0** | **12** |

The independent phase is intended to reinforce:

- Independent incident assessment.
- Diagnostic command selection.
- Network and service fault isolation.
- Packet capture interpretation.
- Root cause identification.
- Targeted corrective actions.
- Post-remediation verification.
- Structured troubleshooting documentation.

All 12 independent troubleshooting tickets are currently deferred.

They will be documented separately when the independent troubleshooting phase resumes.

The deferred tickets are not included in the completed-ticket count.

---

## Troubleshooting Methodology

The project emphasizes a structured, evidence-based troubleshooting approach.

1. Identify the reported issue and affected service.
2. Verify relevant IP addressing and network interface configuration.
3. Determine the scope of the failure.
4. Establish the expected network or application behavior.
5. Inspect applicable routing, switching, neighbor, firewall, and service configurations.
6. Capture and analyze relevant network traffic or inspect device diagnostic output.
7. Correlate network observations with system information and logs.
8. Identify the demonstrated root cause.
9. Implement a targeted corrective action.
10. Verify restored functionality using the original affected workflow.
11. Perform applicable regression, security-policy, or cleanup checks.
12. Document the findings, corrective actions, and supporting evidence.

The specific troubleshooting sequence depends on the reported symptoms, affected infrastructure, and available evidence.

The methodology emphasizes identifying the underlying cause rather than treating an observed symptom as a confirmed diagnosis.

### Troubleshooting by Layer and Component

| Layer or Component | Diagnostic Focus |
|---|---|
| Physical or Virtual Interface | Link state and interface configuration |
| Data Link | Ethernet, VLANs, trunks, EtherChannel, and ARP |
| Network | IP addressing, routing, gateways, and ICMP |
| Transport | TCP establishment, retransmissions, resets, and service ports |
| Application | DNS, HTTP, and SSH communication |
| Authentication | Public-key authorization and authentication logs |
| Host and Network Security | Firewall policies, ACLs, port security, and filesystem permissions |

Authentication and security controls may affect communication across multiple protocol layers.

They are evaluated as relevant system and network components rather than treated as separate OSI layers.

---

## Representative Diagnostic Commands

### Linux Diagnostics

| Command | Purpose |
|---|---|
| `ip addr` | Inspect network interface addressing |
| `ip link` | Inspect interface state and MTU |
| `ip route` | Examine IPv4 routing information |
| `ip -6 route` | Examine IPv6 routing information |
| `ip route get` | Identify the selected destination-specific route |
| `ip neigh` | Inspect network neighbor information |
| `ping` | Test IP reachability |
| `nc -zv` | Test TCP connection establishment |
| `ss -lntp` | Inspect listening TCP sockets and processes |
| `curl` | Test HTTP communication and application responses |
| `resolvectl` | Inspect and troubleshoot DNS resolution |
| `systemctl` | Inspect and manage system services and sockets |
| `journalctl` | Examine system and service logs |
| `ssh -v` | Examine verbose SSH client diagnostics |
| `tcpdump` | Capture and inspect network traffic |
| `ufw` | Inspect and manage host-based firewall rules |
| `iptables` | Inspect applicable IPv4 packet filtering rules |
| `ls -l` | Inspect file ownership and permissions |
| `namei -l` | Examine permissions along a filesystem path |

### Cisco Diagnostics

| Command | Purpose |
|---|---|
| `show ip interface brief` | Inspect IPv4 interface addressing and status |
| `show ipv6 interface brief` | Inspect IPv6 interface addressing and status |
| `show interfaces status` | Inspect switch port connectivity |
| `show vlan brief` | Verify VLAN configuration and access port assignments |
| `show interfaces trunk` | Inspect trunk operation and VLAN information |
| `show spanning-tree` | Examine spanning-tree topology and port states |
| `show etherchannel summary` | Inspect EtherChannel membership and operational status |
| `show ip route` | Examine IPv4 routing information |
| `show ipv6 route` | Examine IPv6 routing information |
| `show ip ospf neighbor` | Inspect OSPFv2 neighbor relationships |
| `show access-lists` | Examine configured access control lists |
| `show ipv6 access-list` | Examine IPv6 access control lists |
| `show port-security` | Inspect switch port security information |
| `show ip nat translations` | Examine IPv4 NAT translation entries |
| `show ip dhcp binding` | Inspect DHCP address bindings |
| `ping` | Verify network reachability |
| `traceroute` | Investigate network paths |

These tables summarize representative diagnostic commands relevant to the configured technologies.

Commands requiring additional parameters must be completed using the applicable interface, destination, service, or filesystem path.

The individual troubleshooting tickets identify the commands and procedures used during their respective investigations.

Command availability and output may vary according to the operating system, simulated device, and Packet Tracer capabilities.

---

## Evidence-Based Troubleshooting

The project emphasizes correlating multiple evidence sources rather than relying on a single diagnostic result.

Examples include:

- Distinguishing unanswered TCP connection attempts from explicit TCP connection refusals.
- Correlating service listener information with firewall behavior and TCP packet analysis.
- Distinguishing DNS resolution failures from general IP connectivity failures.
- Correlating encrypted SSH traffic with host-side authentication logs.
- Identifying application-layer HTTP errors despite successful TCP connectivity.
- Correlating ARP resolution failures with destination interface status.
- Identifying incorrect routing decisions through routing information and packet capture evidence.
- Evaluating VLAN, trunk, EtherChannel, routing, and access control behavior using configuration and operational information.

### Technical Evidence Principles

- An unanswered TCP SYN does not independently establish firewall filtering as the root cause.
- A TCP reset does not independently establish the absence of a listening application.
- Successful ICMP communication does not independently establish application service availability.
- Successful DNS resolution does not establish connectivity to the returned IP addresses.
- DNS AAAA responses do not independently establish working IPv6 connectivity.
- Encrypted SSH traffic does not independently establish successful authentication.
- Unanswered ARP requests do not independently establish the exact cause of an address resolution failure.
- Successful HTTP responses do not independently establish complete network or application security.
- Restored connectivity does not necessarily establish that every configuration change will persist after a restart.

The documentation distinguishes directly observed network behavior from conclusions requiring system logs, device configuration, or additional diagnostic evidence.

These distinctions support accurate root cause analysis and prevent conclusions that exceed the available evidence.

---

## Portfolio Evidence

The project is supported by applicable infrastructure configurations, topology documentation, screenshots, diagnostic command output, system logs, and packet captures.

### Verified Original PCAP Inventory

| Evidence Category | Original PCAP Files | Packet Records |
|---|---:|---:|
| Foundational Wireshark exercises | 7 | 46 |
| Guided Linux and Wireshark tickets | 11 | 608 |
| **Total** | **18** | **654** |

All 18 supplied original PCAP files were inspected during subsequent portfolio verification.

The original packet captures were preserved without modification.

The corrected master archive contains byte-identical copies of the supplied original captures.

The packet counts describe the supplied evidence files rather than every packet generated during the original lab activities.

### Guided Linux Capture Inventory

| Ticket | Failure Packets | Success Packets | Total |
|---|---:|---:|---:|
| INC-001 | Not supplied | 12 | 12 |
| INC-002 | 54 | 4 | 58 |
| INC-003 | 26 | 472 | 498 |
| INC-004 | 10 | 10 | 20 |
| INC-005 | 3 | 8 | 11 |
| INC-006 | 3 | 6 | 9 |
| **Total** | **96** | **512** | **608** |

INC-001 contains one supplied guided success capture.

The remaining five guided tickets contain separate failure and success captures.

The foundational TCP reset capture provides comparative evidence for INC-001 and is not counted as an additional guided PCAP.

### Portfolio Screenshot Evidence

| Evidence Category | Numbered Entries |
|---|---:|
| Cisco Packet Tracer troubleshooting | 50 |
| Linux and Wireshark troubleshooting | 19 |
| **Total** | **69** |

The Cisco topology diagram provides additional supporting infrastructure evidence.

A numbered evidence entry may contain multiple screenshot panels or diagnostic observations.

The numbered entry count is not necessarily the total number of individual image files.

Original evidence numbering has been preserved for consistency with the corresponding troubleshooting documentation.

### Supporting Technical Documentation

The project is supported by documentation covering:

- Linux network infrastructure.
- Linux diagnostic command references.
- Cisco Packet Tracer infrastructure deployment.
- Cisco routing, switching, and network security configuration.
- Cisco guided troubleshooting tickets.
- Cisco portfolio screenshot evidence.
- Foundational Wireshark exercises.
- Guided Linux and Wireshark troubleshooting tickets.
- Linux and Wireshark portfolio screenshot evidence.
- Future monitoring and NOC operations activities.

The completed technical source documentation has undergone corrective review.

The individual repository sections provide detailed technical summaries and references to the corresponding source documents.

### Evidence Verification

The portfolio evidence review included:

- Verification of documented configuration and diagnostic information.
- Correlation of packet capture data with written technical findings.
- Packet-record and capture-duration verification.
- Review of screenshot descriptions and evidence numbering.
- Identification of recreated or supplementary evidence.
- Review of potentially sensitive information.
- Preservation of original packet capture files.
- Documentation of evidence limitations.

Technical verification and public publication suitability are separate considerations.

Original packet captures may contain unencrypted application data, internal filenames, network identifiers, or other environmental information.

The original INC-001 HTTP success capture contains an unencrypted directory listing and requires appropriate disclosure review before public release.

The original PCAP remains unchanged.

### Evidence Publication Status

| Evidence Component | Status |
|---|---|
| Corrected technical source documentation | Completed |
| Original PCAP verification | 18 of 18 verified |
| Packet-record inventory | 654 records verified |
| Screenshot description review | Completed |
| Numbered screenshot evidence | 69 entries |
| Original evidence numbering | Preserved |
| Original PCAP file integrity | Preserved |
| Corrected master archive | Available |
| Supporting evidence placement | Pending |
| Final GitHub publication verification | Pending |

Availability within the corrected master archive does not independently establish that the supporting files have been published to GitHub.

No unverified packet capture, screenshot, source document, or Packet Tracer download paths are provided.

---

## Documentation Standards

### Foundational Exercises

Applicable documentation includes:

- Exercise objectives and lab environment.
- Traffic generation procedures.
- Packet capture information.
- Protocol and packet analysis.
- Observed communication patterns.
- Technical interpretations.
- Supporting evidence.
- Scope and limitations.

### Troubleshooting Tickets

Applicable ticket documentation includes:

- Ticket identifier and description.
- Affected infrastructure.
- Reported symptoms and expected behavior.
- Investigation methodology.
- Diagnostic commands and observed evidence.
- Root cause analysis.
- Corrective actions.
- Remediation verification.
- Supporting packet captures or screenshots.
- Technical considerations.
- Alternative diagnostic approaches.
- Escalation considerations.
- Scope and limitations.

Guided and independent troubleshooting activities are documented separately.

Controlled fault recreation and supplementary evidence are identified where applicable to distinguish them from original troubleshooting observations.

Documented corrective actions are not represented as directly pictured unless the corresponding evidence shows them.

---

## Network Monitoring & NOC Operations

Network monitoring and operational extensions are included in the future homelab roadmap.

Planned activities include:

- PRTG Network Monitor implementation.
- Zabbix implementation.
- Network device and host availability monitoring.
- Monitoring dashboard configuration.
- Alert configuration and interpretation.
- Performance and availability monitoring.
- Operational incident documentation.
- Evaluation of remote monitoring and management tools.

These activities remain planned and are not represented as completed practical implementations.

See [Network Monitoring & NOC Operations](network-monitoring-and-noc-operations/README.md) for the planned monitoring scope.

---

## Future Homelab Development

The infrastructure, network diagnostics, packet analysis, and structured troubleshooting experience established in this project serve as a foundation for continued hands-on IT infrastructure development.

The future homelabs are designed to expand upon existing technical environments while developing practical skills relevant to Network Operations Center (NOC), technical support, Linux administration, application support, and IT infrastructure roles.

### Remaining Homelab 2 Objectives

- Six independent Cisco Packet Tracer troubleshooting tickets.
- Six independent Linux and Wireshark troubleshooting tickets.
- Independent root cause analysis, targeted corrective actions, service verification, and structured technical documentation.

These 12 independent troubleshooting tickets remain deferred and are not included in the completed-ticket count.

### Planned Homelab Expansion

| Lab | Technical Focus | Status |
|---|---|---|
| 3 | Windows Server & Active Directory | Next major infrastructure build |
| 4 | Linux Monitoring, Logs & Incident Response | Planned |
| 5 | Linux Storage, Backup & Recovery | Planned |
| 6 | Microsoft Entra ID & Cloud Identity | Planned |
| 7 | SQL Database & Application Support | Planned |
| 8 | Linux Web, Applications & Containers | Planned |
| 9 | Bash/Python Operations Automation | Planned |
| 10 | Ansible Multi-Server Automation | Planned |

Future projects will reuse existing virtual machines, network configurations, services, and automation scripts where appropriate.

The development methodology emphasizes independent problem-solving, structured troubleshooting, root cause analysis, original-symptom retesting, applicable regression and security checks, and sanitized technical evidence.

### Development Roadmap

- [IT Homelab Development Roadmap](future-homelab-roadmap/README.md)
- [Detailed Roadmap Document](future-homelab-roadmap/it-homelab-development-roadmap.docx)

The supporting roadmap provides a detailed overview of completed homelab foundations, future technical environments, implementation objectives, cross-lab infrastructure integration, monitoring, automation, and documentation standards.

The roadmap represents an ongoing professional development plan. Planned technologies and implementation objectives are not presented as completed experience.

Future project scope and sequencing may evolve according to technical requirements, available resources, and professional development priorities.

---

## Training & Certifications

The homelab reinforces technical concepts associated with the following earned CompTIA certifications:

- **CompTIA A+**
- **CompTIA Network+**
- **CompTIA Security+**
- **CompTIA Cybersecurity Analyst (CySA+)**

The project extends certification knowledge through practical infrastructure configuration, network diagnostics, packet analysis, service troubleshooting, and structured technical documentation.

---

## Professional Relevance

This project demonstrates practical competencies relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Technical Support Engineer.
- Network Support Technician.
- IT Infrastructure Support.
- Linux Support Engineer.
- Application Support Analyst.
- Junior Network Administrator.

### Network Operations

- Network connectivity diagnostics.
- Infrastructure configuration verification.
- Routing and switching troubleshooting.
- Packet-level network analysis.
- Service availability testing.
- Fault isolation and root cause identification.
- Post-remediation verification.

### Linux and Infrastructure Support

- Linux network configuration.
- Service and socket diagnostics.
- DNS resolver troubleshooting.
- SSH authentication troubleshooting.
- Firewall configuration and diagnostics.
- System and application log analysis.
- Filesystem permission troubleshooting.

### Technical and Application Support

- Structured troubleshooting.
- Network and application dependency analysis.
- HTTP service diagnostics.
- Application status-code interpretation.
- Service recovery verification.
- Technical documentation.

The homelab emphasizes operational troubleshooting skills and the ability to correlate multiple sources of evidence to identify and resolve network and service failures.

---

## Related Portfolio Projects

### Linux System Administration

An Ubuntu Server homelab focused on:

- Linux administration.
- Remote access.
- User and group management.
- Filesystem permissions.
- System services.
- Structured troubleshooting.

Repository: `linux-system-administration`

### Cybersecurity Operations & Incident Response

A cybersecurity training portfolio covering:

- Security operations.
- Incident response.
- Vulnerability management.
- Log correlation.
- Phishing investigations.
- Network traffic analysis.

Repository: `cybersecurity-operations-and-incident-response`

These projects complement the networking, infrastructure, and troubleshooting skills demonstrated in this repository.

---

## Project Status

| Component | Status |
|---|---|
| Linux network infrastructure | Completed |
| Cisco enterprise-style topology | Completed |
| Linux private dual-stack configuration | Completed |
| Cisco dual-stack known-good baseline | Verified and saved |
| Foundational Wireshark exercises | 7 of 7 completed |
| Guided Cisco troubleshooting tickets | 6 of 6 completed |
| Guided Linux and Wireshark tickets | 6 of 6 completed |
| Independent Cisco troubleshooting tickets | 6 deferred |
| Independent Linux and Wireshark tickets | 6 deferred |
| Original packet capture verification | 18 of 18 verified |
| Verified packet records | 654 |
| Numbered portfolio screenshot entries | 69 |
| Corrected technical source documentation | Completed |
| Supporting evidence publication | Pending |
| Network monitoring implementation | Planned |

### Troubleshooting Ticket Summary

| Ticket Category | Completed | Deferred |
|---|---:|---:|
| Guided Cisco | 6 | 0 |
| Guided Linux and Wireshark | 6 | 0 |
| Independent Cisco | 0 | 6 |
| Independent Linux and Wireshark | 0 | 6 |
| **Total** | **12** | **12** |

### Overall Completed Activities

| Activity Category | Completed |
|---|---:|
| Foundational packet-analysis exercises | 7 |
| Guided Cisco troubleshooting tickets | 6 |
| Guided Linux and Wireshark troubleshooting tickets | 6 |
| **Total documented exercises and tickets** | **19** |

The 19 completed activities consist of seven foundational exercises and 12 guided troubleshooting tickets.

The foundational exercises are not classified as troubleshooting tickets.

The independent troubleshooting phase is deferred.

Final supporting evidence placement and publication verification remain pending.

Network monitoring and advanced infrastructure extensions remain planned.

---

## Scope & Limitations

This project was developed within a controlled homelab environment using virtualized Linux infrastructure and simulated Cisco networking equipment.

The Linux environment includes operational virtual machines, configured network services, controlled troubleshooting scenarios, and captured network traffic.

The Cisco environment uses Cisco Packet Tracer rather than physical enterprise networking equipment.

The Linux and Cisco environments operate separately.

Guided troubleshooting tickets represent completed structured learning exercises. Independent troubleshooting tickets will be documented separately as they are completed.

The project demonstrates practical technical skills developed through hands-on infrastructure configuration, network diagnostics, service administration, packet analysis, and structured troubleshooting rather than professional production infrastructure administration.

Packet capture findings are interpreted within the scope of the available capture data and correlated system information.

Successful remediation verification establishes the observed restoration of the tested functionality rather than comprehensive validation of infrastructure security, performance, or reliability.

Original packet capture files remain unmodified to preserve the integrity of the supporting network evidence.

Supporting technical documentation, troubleshooting tickets, screenshots, and packet captures are organized throughout the repository.

This repository will continue to evolve as additional independent troubleshooting tickets, infrastructure projects, monitoring capabilities, and automation solutions are developed.

Future technical development objectives are outlined in the [IT Homelab Development Roadmap](future-homelab-roadmap/README.md).

