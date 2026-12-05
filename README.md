
# Network Infrastructure & Troubleshooting

## Project Overview

A hands-on IT infrastructure homelab focused on network deployment, configuration, diagnostics, packet analysis, network security, and structured incident troubleshooting.

The project consists of three complementary technical components:

- **Linux Networking:** Network configuration and service connectivity using Ubuntu Server virtual machines in Oracle VirtualBox.
- **Cisco Routing and Switching:** Enterprise-style network infrastructure configured within Cisco Packet Tracer.
- **Linux and Wireshark Troubleshooting:** Network diagnostics, packet-level analysis, and correlation of Linux system information with captured network traffic.

This project demonstrates practical skills relevant to Network Operations Center (NOC), technical support, network administration, and IT infrastructure roles.

The homelab emphasizes systematic troubleshooting, root cause identification, corrective action, service restoration, and evidence-based verification.

## Project Objectives

- Deploy and configure interconnected Linux virtual machines.
- Configure and verify IPv4 and IPv6 network connectivity.
- Implement enterprise-style routing and switching technologies.
- Configure network segmentation and access control mechanisms.
- Diagnose network connectivity and application service failures.
- Capture and analyze network traffic using tcpdump and Wireshark.
- Correlate packet-level evidence with system and service diagnostics.
- Identify the underlying causes of network infrastructure incidents.
- Implement and verify appropriate corrective actions.
- Document troubleshooting activities using structured incident tickets.
- Develop repeatable troubleshooting methodologies applicable to operational IT environments.

## Lab Environment

The homelab uses two primary infrastructure environments.

| Environment | Platform | Purpose |
|---|---|---|
| Linux Infrastructure | Ubuntu Server and Oracle VirtualBox | Network configuration, service administration, connectivity diagnostics, and packet capture |
| Cisco Infrastructure | Cisco Packet Tracer | Enterprise-style routing, switching, segmentation, redundancy, and network security |

The Linux environment uses operational virtual machines with NAT and host-only network connectivity.

The Cisco environment uses simulated routers, switches, endpoints, and interconnected network segments.

Both environments provide controlled conditions for infrastructure configuration, fault isolation, troubleshooting, and remediation verification.

## Technologies and Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux networking and network service administration |
| Oracle VirtualBox | Virtual machine deployment and virtual network configuration |
| Cisco Packet Tracer | Simulated enterprise network deployment and troubleshooting |
| Cisco IOS | Simulated routing, switching, and network security configuration within Packet Tracer |
| Wireshark | Packet capture interpretation and protocol analysis |
| tcpdump | Command-line network traffic capture |
| Netplan | Linux network interface and addressing configuration |
| Nginx | HTTP web service deployment and troubleshooting |
| OpenSSH | Secure remote administration and authentication |
| UFW | Linux host-based firewall configuration |
| iptables | Linux packet filtering and firewall rule management |
| systemd | Service management and operational diagnostics |
| systemd-resolved | DNS resolver configuration and troubleshooting |
| Python HTTP Server | Temporary HTTP service deployment for controlled troubleshooting |
| Linux Networking Utilities | Connectivity, routing, socket, and neighbor discovery diagnostics |

## Core Competencies

### Network Infrastructure

- IPv4 and IPv6 addressing
- Subnetting and network segmentation
- Default gateway configuration
- Static and dynamic routing
- VLAN configuration
- IEEE 802.1Q trunking
- Inter-VLAN routing
- Single-area OSPFv2
- Static and floating static routes
- Rapid PVST+
- LACP EtherChannel
- DHCP configuration
- IPv4 NAT and PAT
- Dual-stack network connectivity

### Linux Networking and Administration

- Network interface configuration
- Static and dynamic IP addressing
- Netplan configuration
- Routing table analysis
- Default route troubleshooting
- DNS resolver configuration
- ARP and IPv6 neighbor discovery
- SSH service configuration
- HTTP service configuration
- Host-based firewall administration
- Network socket and listener analysis
- Service and authentication log interpretation
- MTU configuration and troubleshooting
- Network service availability verification

### Network Security

- Network segmentation
- IPv4 and IPv6 access control lists
- Switch port security
- SSH-based device management
- Management access restrictions
- Host-based firewall rules
- Network service exposure analysis
- SSH public-key authentication
- Least privilege considerations

### Packet Analysis

- Ethernet frame interpretation
- ARP request and reply analysis
- ICMP echo request and reply analysis
- TCP connection establishment and termination
- TCP sequence and acknowledgment analysis
- TCP retransmission analysis
- TCP timeout and reset identification
- DNS query and response correlation
- IPv4 and IPv6 traffic analysis
- HTTP request and response interpretation
- SSH protocol negotiation analysis
- Encrypted SSH traffic interpretation
- Packet timing and communication flow analysis

### Incident Troubleshooting

- Symptom identification
- Layered network diagnostics
- Fault isolation
- Root cause analysis
- System and service verification
- Packet-level evidence interpretation
- Corrective action implementation
- Connectivity and service restoration
- Post-remediation validation
- Structured incident documentation

## Project Structure

| Directory | Description |
|---|---|
| `01-linux-networking/` | Linux network configuration, service deployment, and infrastructure documentation |
| `02-cisco-routing-and-switching/` | Cisco network configuration, routing and switching, and troubleshooting tickets |
| `03-linux-and-wireshark-troubleshooting/` | Foundational packet analysis exercises, troubleshooting tickets, and supporting packet captures |
| `diagrams/` | Planned location for network topology diagrams and supporting infrastructure illustrations |

The repository separates infrastructure configuration, foundational exercises, guided troubleshooting tickets, independent troubleshooting tickets, and supporting evidence.

Supporting files and evidence are being organized and reviewed before publication.

## 01 — Linux Networking

The Linux networking component establishes the virtualized infrastructure used for network configuration, connectivity testing, and network service troubleshooting.

### Infrastructure Configuration

- Ubuntu Server virtual machine deployment
- Oracle VirtualBox network adapter configuration
- NAT and host-only network connectivity
- Static IPv4 addressing
- IPv6 addressing and connectivity
- Netplan network configuration
- Routing and default gateway configuration
- DNS resolver configuration
- Network interface and MTU configuration

### Network Services and Security

- OpenSSH server configuration
- SSH remote administration
- Custom SSH port configuration
- Nginx web server deployment
- HTTP service availability testing
- Service listener verification
- UFW and iptables firewall configuration
- IPv4 and IPv6 service connectivity testing

### Diagnostic Activities

- Network interface and IP address verification
- Routing table and gateway analysis
- DNS resolution troubleshooting
- Network socket and listener inspection
- Service status and log analysis
- Firewall rule inspection
- ARP and neighbor discovery analysis
- Application connectivity verification

This component provides the Linux infrastructure foundation for subsequent packet analysis and troubleshooting activities.

## 02 — Cisco Routing and Switching

The Cisco component implements an enterprise-style network topology within Cisco Packet Tracer.

The topology includes core and access switching, edge routing, simulated ISP connectivity, segmented networks, and endpoint devices.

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

### Troubleshooting Coverage

The Cisco infrastructure and guided troubleshooting activities cover technologies and fault conditions involving:

- Switch port connectivity
- VLAN assignment
- Trunk and native VLAN configuration
- Inter-VLAN communication
- Default gateway connectivity
- EtherChannel configuration
- Port security
- OSPF routing and convergence
- Static and floating static routing
- Access control lists
- NAT/PAT operation
- IPv4 and IPv6 connectivity

The guided troubleshooting tickets document observed symptoms, diagnostic procedures, identified root causes, corrective actions, and verification results.

The Cisco environment is simulated and does not represent administration of physical production networking equipment.

### Cisco Troubleshooting Status

| Activity | Status |
|---|---|
| Enterprise-style network topology | Configured |
| Routing and switching implementation | Completed |
| Guided troubleshooting tickets | 6 completed |
| Independent troubleshooting tickets | 6 planned |
| Supporting screenshots and configuration evidence | Pending final review and publication |

## 03 — Linux and Wireshark Troubleshooting

This component combines Linux network diagnostics with packet capture analysis to investigate connectivity, authentication, application, and routing failures.

### Lab Network

The packet analysis environment uses two Ubuntu Server virtual machines.

| System | Private Lab IPv4 Address | Role |
|---|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` | Client, diagnostic host, and packet analysis endpoint |
| Ubuntu-Server02 | `192.168.50.20/24` | Server, network service host, and troubleshooting endpoint |

The virtual machines use a host-only network for private lab communication and NAT interfaces for applicable external connectivity.

The environment supports controlled network fault injection, service troubleshooting, and packet capture collection.

### Foundational Packet Analysis Exercises

Seven foundational exercises were completed to establish reference communication patterns before progressing to structured incident troubleshooting.

| ID | Exercise | Primary Focus |
|---|---|---|
| FND-001 | [HTTP Success](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-001-http-success.md) | TCP establishment, HTTP requests and responses, and connection termination |
| FND-002 | [ARP Request and Reply](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-002-arp-request-reply.md) | IPv4-to-MAC address resolution |
| FND-003 | [ICMP Echo Request and Reply](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-003-icmp-echo-request-reply.md) | Host reachability and request-response correlation |
| FND-004 | [DNS A and AAAA Records](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-004-dns-a-aaaa-records.md) | DNS transactions and IPv4/IPv6 address record resolution |
| FND-005 | [SSH Encrypted Traffic](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-005-ssh-encrypted-traffic.md) | SSH negotiation, encrypted traffic, and host log correlation |
| FND-006 | [TCP Timeout](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-006-tcp-timeout.md) | Unanswered TCP connection attempts and retransmissions |
| FND-007 | [TCP Reset](./03-linux-and-wireshark-troubleshooting/foundational-exercises/FND-007-tcp-reset.md) | TCP connection refusal and reset behavior |

These exercises are documented separately from the guided and independent troubleshooting tickets.

### Guided Troubleshooting Tickets

Six guided troubleshooting tickets were completed using Linux diagnostics and supporting Wireshark packet analysis.

| ID | Troubleshooting Ticket | Identified Root Cause |
|---|---|---|
| INC-001 | [TCP Service Unreachable](./03-linux-and-wireshark-troubleshooting/guided-incidents/INC-001-tcp-service-unreachable.md) | Firewall filtering and absence of an active service listener |
| INC-002 | DNS Resolution Failure | Incorrect DNS resolver configuration |
| INC-003 | [SSH Authentication Failure](./03-linux-and-wireshark-troubleshooting/guided-incidents/INC-003-ssh-authentication-failure.md) | Missing `authorized_keys` file at the expected location |
| INC-004 | [HTTP 403 Forbidden](./03-linux-and-wireshark-troubleshooting/guided-incidents/INC-004-http-403-forbidden.md) | Insufficient directory traversal permissions |
| INC-005 | [Host Reachability and ARP Resolution Failure](./03-linux-and-wireshark-troubleshooting/guided-incidents/INC-005-host-reachability-arp-failure.md) | Disabled destination network interface |
| INC-006 | [Incorrect Routing Path](./03-linux-and-wireshark-troubleshooting/guided-incidents/INC-006-incorrect-routing-path.md) | Incorrect on-link host route overriding the expected gateway path |

Each ticket documents the investigation process, relevant Linux diagnostic information, supporting network evidence, corrective actions, and service or connectivity verification.

### Independent Troubleshooting Tickets

Six additional independent Linux and Wireshark troubleshooting tickets are planned.

These tickets will evaluate the application of previously practiced troubleshooting techniques without relying on the step-by-step procedures used during the guided exercises.

The independent tickets will emphasize:

- Initial symptom investigation
- Independent diagnostic command selection
- Packet capture collection and interpretation
- Root cause identification
- Corrective action implementation
- Post-remediation verification
- Technical documentation

Independent tickets will be added as they are completed and reviewed.

### Packet Capture Evidence

The completed foundational exercises and guided Linux troubleshooting tickets are supported by 17 existing packet capture files.

| Capture Category | Available Captures |
|---|---:|
| Foundational packet analysis exercises | 7 |
| Guided troubleshooting tickets | 10 |
| Total | 17 |

The captures contain traffic generated or observed during controlled Linux lab activities.

Depending on the exercise, the captures document normal communication, failure conditions, successful remediation, or selected stages of the troubleshooting process.

Not every incident has a separate packet capture for every troubleshooting stage.

Where a standalone capture is unavailable, the corresponding documentation distinguishes packet-level evidence from host-side diagnostics and recorded verification results.

The original packet capture files are retained, with final evidence verification and repository publication pending.

## Troubleshooting Methodology

The homelab applies a structured troubleshooting methodology across Linux and Cisco environments.

1. Identify the reported symptom and affected system or service.
2. Establish the expected network or application behavior.
3. Verify network interface status and IP configuration.
4. Validate local connectivity and applicable network paths.
5. Examine routing, gateway, VLAN, and neighbor information where relevant.
6. Verify service availability, listening ports, and authentication requirements.
7. Inspect applicable firewall rules and access control configurations.
8. Collect relevant system logs, command output, or network traffic.
9. Correlate available evidence to isolate the underlying fault.
10. Implement an appropriate corrective action.
11. Verify restored connectivity or expected service functionality.
12. Document the root cause, remediation, verification results, and evidence limitations.

The specific diagnostic sequence varies according to the incident and available evidence.

The methodology emphasizes identifying the underlying cause rather than applying configuration changes without supporting evidence.

## Diagnostic Commands and Utilities

### Linux Diagnostics

| Command or Utility | Purpose |
|---|---|
| `ip addr` | Inspect network interfaces and IP addressing |
| `ip link` | Inspect and manage network interface state |
| `ip route` | Examine IPv4 routing information |
| `ip -6 route` | Examine IPv6 routing information |
| `ip route get` | Determine the selected routing path for a destination |
| `ip neigh` | Inspect ARP and IPv6 neighbor information |
| `ping` | Test ICMP-based reachability |
| `ss` | Inspect network sockets and listening services |
| `nc` | Test TCP service connectivity |
| `curl` | Test HTTP service and application responses |
| `resolvectl` | Inspect and troubleshoot DNS resolver configuration |
| `systemctl` | Inspect and manage system services |
| `journalctl` | Examine system and service logs |
| `ssh` | Test secure remote administration and authentication |
| `tcpdump` | Capture and inspect network traffic |
| `ufw` | Inspect and manage host-based firewall rules |
| `iptables` | Inspect and manage applicable IPv4 packet filtering rules |
| `ls` | Inspect files and permissions |
| `namei` | Examine pathname components and directory permissions |

### Cisco Diagnostics

Representative Cisco diagnostic commands applicable to the configured technologies include:

| Command | Purpose |
|---|---|
| `show ip interface brief` | Inspect IPv4 interface addressing and status |
| `show ipv6 interface brief` | Inspect IPv6 interface addressing and status |
| `show interfaces status` | Inspect switch port connectivity and operational status |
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

These tables summarize relevant diagnostic utilities and representative commands.

The individual troubleshooting tickets identify the commands and procedures used during their respective investigations.

Command availability and output may vary according to the operating system, simulated device, and Packet Tracer capabilities.

## Evidence-Based Troubleshooting

The project emphasizes correlating multiple evidence sources rather than relying on a single diagnostic result.

Examples include:

- Distinguishing unanswered TCP connection attempts from explicit TCP connection refusals.
- Correlating service listener information with firewall behavior and TCP packet analysis.
- Distinguishing DNS resolution failures from general IP connectivity failures.
- Correlating encrypted SSH traffic with host-side authentication logs.
- Identifying application-layer HTTP errors despite successful TCP connectivity.
- Correlating ARP resolution failures with destination interface status.
- Identifying incorrect routing decisions through routing table information and packet capture evidence.
- Evaluating VLAN, trunk, EtherChannel, routing, and access control behavior using configuration and operational information.

The documentation distinguishes directly observed network behavior from conclusions that require system logs, device configuration, or additional diagnostic evidence.

### Technical Evidence Limitations

- Unanswered TCP SYN packets do not independently establish that a firewall caused the connection failure.
- Successful ICMP responses do not independently establish application service availability.
- Successful DNS resolution does not establish connectivity to the returned IP addresses.
- DNS AAAA responses do not independently establish working IPv6 connectivity.
- Encrypted SSH packet captures do not independently reveal authentication outcomes without additional supporting evidence.
- Unanswered ARP requests do not independently establish the exact cause of an address resolution failure.
- Successful HTTP responses do not independently establish complete network or application security.
- Restored connectivity does not necessarily establish that every configuration change will persist after a restart.

These distinctions support accurate root cause analysis and prevent conclusions that exceed the available evidence.

## Documentation Standards

### Foundational Exercises

Applicable documentation includes:

- Exercise objectives and lab environment
- Traffic generation procedures
- Packet capture information
- Protocol and packet analysis
- Observed communication patterns
- Technical interpretations
- Supporting evidence
- Scope and limitations

### Troubleshooting Tickets

Applicable ticket documentation includes:

- Incident identifier and description
- Affected infrastructure
- Reported symptoms and expected behavior
- Investigation methodology
- Diagnostic commands and observed evidence
- Root cause analysis
- Corrective actions
- Remediation verification
- Supporting packet captures or screenshots
- Technical considerations
- Scope and limitations

Guided and independent troubleshooting activities are documented separately.

Controlled fault recreation and supplementary evidence are identified where applicable to distinguish them from original incident observations.

## Evidence and Supporting Files

The project is supported by applicable infrastructure configurations, network diagrams, screenshots, diagnostic command output, and packet captures.

Evidence publication follows a review process intended to maintain technical accuracy, appropriate context, and consistent documentation.

The review includes:

- Verification of documented configuration and diagnostic information.
- Correlation of packet capture data with written technical findings.
- Review of screenshot descriptions and evidence numbering.
- Identification of recreated or supplementary evidence.
- Review of potentially sensitive information.
- Preservation of original packet capture files.
- Documentation of evidence limitations.

Supporting evidence will be published after the corresponding verification and organization activities are completed.

## Training and Certifications

The homelab reinforces technical concepts associated with the following earned CompTIA certifications:

- CompTIA A+
- CompTIA Network+
- CompTIA Security+
- CompTIA Cybersecurity Analyst (CySA+)

The project extends certification knowledge through practical infrastructure configuration, network diagnostics, packet analysis, and structured troubleshooting activities.

## Professional Relevance

This project demonstrates technical competencies relevant to:

- Network Operations Center (NOC) Technician or Analyst
- Technical Support Engineer
- Network Support Technician
- IT Infrastructure Support
- Linux Support Engineer
- Junior Network Administrator

The homelab emphasizes operational troubleshooting skills, including fault isolation, connectivity diagnostics, root cause identification, service restoration, and technical documentation.

## Related Portfolio Projects

### Linux System Administration

An Ubuntu Server homelab focused on Linux administration, remote access, user and group management, file permissions, system services, and structured troubleshooting.

Repository: `linux-system-administration`

### Cybersecurity Operations & Incident Response

A cybersecurity portfolio featuring 14 guided training projects covering security operations, incident response, vulnerability management, log correlation, phishing investigations, and network traffic analysis.

Repository: `cybersecurity-operations-and-incident-response`

## Project Status

| Component | Status |
|---|---|
| Linux network infrastructure | Configured |
| Cisco enterprise-style topology | Configured |
| Foundational Wireshark exercises | 7/7 completed |
| Guided Cisco troubleshooting tickets | 6/6 completed |
| Guided Linux and Wireshark troubleshooting tickets | 6/6 completed |
| Independent Cisco troubleshooting tickets | 0/6 completed |
| Independent Linux and Wireshark troubleshooting tickets | 0/6 completed |
| Existing packet capture files | 17 collected |
| Guided troubleshooting documentation | Prepared; final evidence review pending |
| Supporting evidence publication | Pending final verification |
| Repository organization | In progress |

### Troubleshooting Ticket Summary

| Ticket Category | Completed | Planned Total |
|---|---:|---:|
| Guided Cisco | 6 | 6 |
| Guided Linux and Wireshark | 6 | 6 |
| Independent Cisco | 0 | 6 |
| Independent Linux and Wireshark | 0 | 6 |
| Total | 12 | 24 |

The seven foundational packet analysis exercises are documented separately and are not included in the troubleshooting ticket totals.

The guided troubleshooting phase is complete.

The independent troubleshooting phase and final supporting evidence publication remain pending.

## Scope and Limitations

This project was developed within a controlled homelab environment using virtualized Linux infrastructure and simulated Cisco networking equipment.

The Linux environment includes configured virtual machines, operational network services, controlled troubleshooting scenarios, and captured network traffic.

The Cisco environment uses Cisco Packet Tracer rather than physical enterprise networking equipment.

Guided troubleshooting tickets represent completed structured learning exercises.

Independent troubleshooting tickets are documented separately as they are completed.

The project does not represent professional production infrastructure administration, enterprise network deployment, or commercial incident response engagements.

Packet capture findings are interpreted within the scope of the available capture data and correlated system information.

Successful remediation verification establishes the observed restoration of the tested functionality rather than comprehensive validation of infrastructure security or reliability.

The repository is actively maintained as additional troubleshooting tickets, verified evidence, and technical documentation are completed.
