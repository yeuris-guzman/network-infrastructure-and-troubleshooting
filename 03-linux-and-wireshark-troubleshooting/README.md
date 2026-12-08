# Linux & Wireshark Troubleshooting

## Overview

This section documents hands-on Linux network troubleshooting, packet analysis, service diagnostics, and structured incident resolution using two Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The lab combines Linux command-line diagnostics, system and application log analysis, tcpdump packet capture, and Wireshark packet analysis to isolate connectivity, routing, firewall, service, authentication, and application-layer failures.

The troubleshooting activities build upon the completed Linux networking infrastructure and include seven foundational packet analysis exercises and six guided troubleshooting tickets.

This project demonstrates practical skills relevant to Network Operations Center (NOC), network support, Linux support, technical support, and IT infrastructure roles.

The project emphasizes systematic fault isolation, root cause identification, targeted remediation, and evidence-based verification.

---

## Project Objectives

- Establish a packet-analysis baseline for successful and failed network communication.
- Analyze Ethernet, IPv4, IPv6, and applicable transport-layer protocols.
- Identify and interpret network and application-layer communication failures.
- Correlate packet captures with Linux diagnostic commands and system logs.
- Diagnose network interface, routing, and neighbor resolution failures.
- Troubleshoot DNS resolver configuration and hostname resolution.
- Distinguish TCP connection timeouts from explicit connection refusals.
- Diagnose SSH public-key authentication failures.
- Troubleshoot HTTP service and filesystem permission failures.
- Identify firewall and service availability dependencies.
- Apply targeted corrective actions.
- Verify restored network and application functionality.
- Document troubleshooting findings, corrective actions, and supporting evidence.

---

## Lab Environment

### Virtual Infrastructure

| Component | Configuration |
|---|---|
| Host Operating System | Windows |
| Virtualization Platform | Oracle VirtualBox |
| Guest Operating System | Ubuntu Server |
| Virtual Machines | Ubuntu-Server01 and Ubuntu-Server02 |
| External Connectivity | VirtualBox NAT |
| Private Connectivity | VirtualBox Internal Network |
| Internal Network Name | labnet |
| Network Protocols | IPv4 and IPv6 |
| Network Configuration | Netplan |
| Packet Capture | tcpdump |
| Packet Analysis | Wireshark |

### Network Interface Configuration

Both Ubuntu Server virtual machines use separate network interfaces for applicable external connectivity and private server-to-server communication.

| Interface | Network Type | Purpose |
|---|---|---|
| enp0s3 | VirtualBox NAT | External connectivity |
| enp0s8 | VirtualBox Internal Network | Private server-to-server communication |

### Private Network Addressing

| System | IPv4 Address | IPv6 Address |
|---|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` | `fd00:50::10/64` |
| Ubuntu-Server02 | `192.168.50.20/24` | `fd00:50::20/64` |

| Network Parameter | Configuration |
|---|---|
| Private IPv4 Subnet | `192.168.50.0/24` |
| Private IPv6 Prefix | `fd00:50::/64` |
| IPv6 Address Type | Unique Local Address (ULA) |
| VirtualBox Internal Network | labnet |
| NAT Gateway | `10.0.2.2` |

The private IPv4 and IPv6 networks provide communication between the two Ubuntu Server virtual machines.

The NAT interfaces provide applicable external connectivity through VirtualBox.

The internal interfaces use persistent static addressing configured through Netplan.

The private IPv6 addresses are Unique Local Addresses and are not publicly routed Internet addresses.

### System Roles

| System | Typical Role |
|---|---|
| Ubuntu-Server01 | Client, administrative, and diagnostic endpoint |
| Ubuntu-Server02 | Network service and troubleshooting endpoint |

Both servers may perform different client, server, and diagnostic roles depending on the exercise.

### Packet Capture Environment

Network traffic was collected from applicable Linux network interfaces using tcpdump and analyzed using Wireshark.

Packet captures were generated according to the traffic path and troubleshooting objective of each exercise.

The internal interface was used for private server-to-server communication, while the NAT interface was used for applicable external network and DNS traffic.

The VirtualBox Internal Network does not inherently provide direct Windows host access to the private network.

Detailed infrastructure configuration is maintained in the [Linux Networking & Services](../01-linux-networking/README.md) section.

---

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux networking and service administration |
| Oracle VirtualBox | Virtual machine deployment and network isolation |
| Wireshark | Packet inspection and protocol analysis |
| tcpdump | Command-line network traffic capture |
| Netplan | Persistent network configuration |
| Nginx | HTTP service deployment and troubleshooting |
| OpenSSH | Secure remote administration and authentication |
| UFW | Host-based firewall configuration |
| systemd | Service and socket management |
| systemd-resolved | DNS resolver management and diagnostics |
| Python HTTP Server | Temporary HTTP service for controlled connectivity testing |

### Linux Diagnostic Utilities

| Utility | Purpose |
|---|---|
| `ip` | Inspect addressing, interfaces, routes, and neighbor information |
| `ping` | Test ICMP-based network reachability |
| `ss` | Inspect network sockets and listening services |
| `nc` | Test TCP service connectivity |
| `curl` | Test HTTP communication and application responses |
| `resolvectl` | Inspect and troubleshoot DNS resolver configuration |
| `journalctl` | Examine system and service logs |
| `systemctl` | Inspect and manage services and sockets |
| `ssh` | Establish and troubleshoot secure remote sessions |
| `ls` | Inspect files, ownership, and permissions |
| `namei` | Examine pathname components and directory permissions |
| `chmod` | Modify filesystem permissions |
| `mv` | Move or rename files |
| `ufw` | Inspect and manage firewall rules |
| `tcpdump` | Capture and inspect network traffic |

These utilities support different stages of troubleshooting and are selected according to the symptoms and affected network or service components.

---

## Key Networking Terminology

| Acronym | Full Meaning |
|---|---|
| NOC | Network Operations Center |
| NAT | Network Address Translation |
| ARP | Address Resolution Protocol |
| NDP | Neighbor Discovery Protocol |
| ICMP | Internet Control Message Protocol |
| DNS | Domain Name System |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| HTTP | Hypertext Transfer Protocol |
| SSH | Secure Shell |
| UFW | Uncomplicated Firewall |
| MAC | Media Access Control |
| MTU | Maximum Transmission Unit |
| TTL | Time to Live |
| ULA | Unique Local Address |
| PCAP | Packet Capture |
| SYN | Synchronize |
| ACK | Acknowledgment |
| RST | Reset |
| FIN | Finish |

---

## Technical Skills Demonstrated

### Packet Analysis

- Packet capture generation, import, and PCAP analysis.
- Wireshark capture and display filtering.
- Ethernet, IPv4, and IPv6 packet inspection.
- Unicast and broadcast ARP behavior interpretation.
- ICMP Echo Request and Echo Reply analysis.
- DNS A and AAAA query-response analysis.
- DNS transaction correlation and response-code interpretation.
- DNS caching, TTL, and response-time analysis.
- IPv4 and IPv6 DNS transport interpretation.
- TCP three-way handshake analysis.
- TCP connection termination analysis.
- TCP retransmission, timeout, and reset analysis.
- HTTP request, response, and status-code analysis.
- SSH protocol identification and negotiation analysis.
- SSH encrypted traffic interpretation.
- TCP stream reconstruction using Follow TCP Stream.
- Live network traffic collection.
- Packet capture and Linux log correlation.
- Comparison of failure and successful communication patterns.

### Linux Network Troubleshooting

- IP addressing and network interface verification.
- Network interface operational-state analysis.
- IPv4 and IPv6 connectivity verification.
- Routing table inspection.
- Destination-specific route selection analysis.
- Next-hop gateway verification.
- ARP and neighbor table diagnostics.
- DNS resolver configuration and troubleshooting.
- TCP port and listening socket verification.
- Firewall policy inspection and controlled remediation.
- Network-layer and transport-layer fault isolation.
- Post-remediation connectivity verification.

### Linux Service Troubleshooting

- Service and socket availability verification.
- SSH public-key authentication troubleshooting.
- Verbose SSH client diagnostics.
- Server authentication log analysis.
- SSH authorized_keys verification.
- Nginx service and error log analysis.
- HTTP response interpretation.
- Linux filesystem permission analysis.
- Directory traversal permission troubleshooting.
- Application-layer fault isolation.
- Service recovery and application verification.

### Technical Documentation

- Structured troubleshooting ticket documentation.
- Initial incident assessment.
- Service-impact identification.
- Diagnostic command selection.
- Root cause analysis.
- Corrective action documentation.
- Packet-level evidence interpretation.
- Before-and-after verification.
- Identification of evidence limitations.
- Guided and independent troubleshooting classification.

---

## Foundational Packet Analysis

Seven foundational packet analysis exercises were completed to establish a reference for normal and abnormal network communication.

These exercises demonstrate how successful network communication, unanswered connection attempts, explicit connection resets, and encrypted sessions appear in packet captures.

### Completed Foundational Exercises

| ID | Foundation Exercise | Primary Focus | Packets |
|---|---|---|---:|
| [FND-001](foundational-exercises/FND-001-http-success.md) | HTTP Success | TCP establishment and HTTP communication | 10 |
| [FND-002](foundational-exercises/FND-002-arp-request-reply.md) | ARP Request and Reply | Unicast ARP address resolution | 2 |
| [FND-003](foundational-exercises/FND-003-icmp-echo-request-reply.md) | ICMP Echo Request and Reply | IPv4 reachability verification | 2 |
| [FND-004](foundational-exercises/FND-004-dns-a-aaaa-records.md) | DNS A and AAAA Records | DNS queries and responses over IPv6 transport | 8 |
| [FND-005](foundational-exercises/FND-005-ssh-encrypted-traffic.md) | SSH Encrypted Traffic | SSH negotiation and encrypted communication | 20 |
| [FND-006](foundational-exercises/FND-006-tcp-timeout.md) | TCP Timeout | Unanswered SYN and retransmission | 2 |
| [FND-007](foundational-exercises/FND-007-tcp-reset.md) | TCP Reset | SYN followed by RST/ACK | 2 |
| **Total** | **7 completed exercises** | | **46** |

### Foundational Technical Outcomes

#### FND-001 — HTTP Success

Demonstrates successful TCP session establishment, an HTTP request, an HTTP 200 OK response, and TCP connection termination.

The capture provides a reference for successful transport-layer and application-layer communication.

#### FND-002 — ARP Request and Reply

Demonstrates a unicast ARP request and corresponding reply between the two Ubuntu Server virtual machines.

This particular capture represents unicast ARP activity rather than initial broadcast address discovery.

#### FND-003 — ICMP Echo Request and Reply

Demonstrates successful IPv4 ICMP communication between the two servers.

The capture establishes successful reachability for the observed Echo Request and Echo Reply exchange.

#### FND-004 — DNS A and AAAA Records

Demonstrates four DNS queries and four corresponding responses.

The queries include IPv4 A records and IPv6 AAAA records for example.com.

The supplied capture carries DNS traffic over IPv6 using UDP.

The requested DNS record type is independent of the IP version used to transport the DNS query.

Successful DNS record resolution does not independently establish connectivity to the returned addresses.

#### FND-005 — SSH Encrypted Traffic

Demonstrates TCP session establishment, SSH identification strings, key exchange, and encrypted SSH communication.

Packet analysis identifies visible protocol negotiation and encrypted traffic characteristics.

Successful SSH authentication is established through correlation with Linux-side authentication evidence rather than encrypted packets alone.

#### FND-006 — TCP Timeout

Demonstrates an initial TCP SYN followed by a retransmitted SYN without a captured SYN/ACK or RST response.

The capture establishes an unanswered connection-attempt pattern.

Linux-side firewall and service evidence is required to identify the underlying cause.

#### FND-007 — TCP Reset

Demonstrates a TCP SYN followed by an explicit RST/ACK response.

The capture provides a comparison with the unanswered TCP connection attempt documented in FND-006.

A reset alone does not establish whether the underlying cause is an absent listener, an explicit rejection policy, or another reset-generating condition.

### Foundational Exercise Documentation

The foundational exercises establish the packet-analysis reference used throughout the guided troubleshooting tickets.

Each exercise documents applicable protocol behavior, packet observations, useful Wireshark display filters, technical interpretation, and evidence limitations.

The seven foundational exercises are not included in the completed troubleshooting ticket count.

See [Foundational Packet Analysis Exercises](foundational-exercises/README.md) for the complete exercise index.

---

## Guided Troubleshooting Tickets

Six guided troubleshooting tickets were completed using Linux diagnostics and Wireshark packet analysis.

The tickets involve controlled network and service faults within the two-server Ubuntu environment.

Each ticket emphasizes identifying the affected communication layer, correlating network traffic with host-side evidence, applying a targeted corrective action, and verifying the result.

### Completed Guided Tickets

| Ticket | Incident | Primary Troubleshooting Focus | Status |
|---|---|---|---|
| [INC-001](guided-incidents/INC-001-tcp-service-unreachable.md) | TCP Service Unreachable | Firewall filtering and service availability | Resolved |
| [INC-002](guided-incidents/INC-002-dns-resolution-failure.md) | DNS Resolution Failure | Incorrect resolver configuration | Resolved |
| [INC-003](guided-incidents/INC-003-ssh-authentication-failure.md) | SSH Public-Key Authentication Failure | Public-key authorization and authentication | Resolved |
| [INC-004](guided-incidents/INC-004-http-403-forbidden.md) | HTTP 403 Forbidden | Web resource and directory permissions | Resolved |
| [INC-005](guided-incidents/INC-005-host-reachability-arp-failure.md) | Host Reachability and ARP Failure | Interface state and neighbor resolution | Resolved |
| [INC-006](guided-incidents/INC-006-incorrect-routing-path.md) | Incorrect Routing Path | Route selection and gateway resolution | Resolved |

### Guided Ticket Summaries

#### INC-001 — TCP Service Unreachable

**Observed issue:** TCP connection attempts to Server02 on port 8080 initially timed out.

**Root cause:** The host-based firewall did not permit the attempted connection, and no application was listening on the target TCP port.

**Troubleshooting activities:**

- Verified IP addressing and basic network reachability.
- Inspected routing and neighbor information.
- Examined TCP connection attempts using tcpdump.
- Inspected listening sockets and firewall configuration.
- Distinguished an unanswered TCP connection attempt from an explicit connection refusal.
- Correlated network traffic with service availability.

**Corrective action:** Applied a temporary source-specific firewall exception and started a temporary Python HTTP server bound to Server02's private IPv4 address on TCP port 8080.

**Verification:** Successful TCP connectivity and HTTP 200 OK communication were established.

The temporary service and firewall exception were subsequently removed as part of the controlled lab cleanup.

The supplied guided PCAP documents successful TCP and HTTP communication.

The foundational TCP reset capture provides comparative evidence for connection-refusal behavior.

Separate guided timeout and refusal PCAP files were not supplied.

#### INC-002 — DNS Resolution Failure

**Observed issue:** Server02 retained basic IP connectivity but could not resolve domain names.

**Root cause:** Server02 was configured to use the incorrect or non-responsive DNS resolver `203.0.113.53`.

**Troubleshooting activities:**

- Verified network addressing and gateway connectivity.
- Distinguished IP connectivity from hostname resolution.
- Inspected the active DNS resolver configuration.
- Captured and analyzed DNS traffic.
- Identified unanswered DNS queries.
- Compared failure and successful resolution behavior.

**Corrective action:** Restored the applicable DNS resolver configuration using `resolvectl revert enp0s3` and flushed the DNS caches.

**Verification:** Successful A and AAAA record resolution was established.

The failure capture contains eight unanswered UDP DNS queries and additional TCP connection-attempt and reset traffic.

The success capture contains four DNS packets representing two queries and two corresponding responses.

Successful DNS resolution is not presented as proof of successful application communication or external IPv6 connectivity.

#### INC-003 — SSH Public-Key Authentication Failure

**Observed issue:** Server01 could establish communication with Server02's SSH service but could not complete public-key authentication.

**Root cause:** The labadmin account's `authorized_keys` file was missing on Server02.

**Troubleshooting activities:**

- Verified network connectivity and SSH service availability.
- Examined verbose SSH client diagnostics.
- Reviewed server authentication logs.
- Inspected the user's SSH authorization files.
- Analyzed TCP and SSH protocol negotiation.
- Distinguished transport-layer success from authentication failure.

**Corrective action:** Restored the original `authorized_keys` file from its renamed troubleshooting copy.

**Verification:** Successful public-key authentication, remote shell access, and remote hostname verification were established.

Server-side authentication evidence was correlated with the successful SSH session.

The failure and success PCAPs document TCP establishment, SSH negotiation, and encrypted communication.

Encrypted SSH packets alone do not establish the authentication result.

#### INC-004 — HTTP 403 Forbidden

**Observed issue:** Server02's Nginx service was reachable, but requests for the scenario04 web resource returned HTTP 403 Forbidden.

**Root cause:** The web directory was owned by root and configured with permissions of 700, preventing the Nginx worker process from traversing the directory and accessing the requested resource.

**Troubleshooting activities:**

- Verified IP connectivity and TCP port 80 availability.
- Examined the HTTP response.
- Inspected Nginx error logs.
- Identified the filesystem permission error.
- Examined directory ownership and permissions using Linux diagnostic utilities.
- Correlated the HTTP failure with the documented permission restriction.

**Corrective action:** Changed the scenario04 directory permissions from 700 to 755.

**Verification:** Successful local HTTP communication from Server02 and successful remote HTTP communication from Server01 were established.

The failure and success captures document HTTP 403 Forbidden and HTTP 200 OK responses, respectively.

The ticket demonstrates that successful TCP connectivity does not guarantee access to a requested application resource.

#### INC-005 — Host Reachability and ARP Failure

**Observed issue:** Server01 could not reach Server02 across the private IPv4 network.

**Root cause:** Server02's private network interface, enp0s8, was down.

**Troubleshooting activities:**

- Verified IP configuration and the expected directly connected network.
- Inspected the selected routing path.
- Examined neighbor table information.
- Identified failed ARP resolution.
- Captured unanswered ARP requests.
- Inspected Server02's private interface state.

**Corrective action:** Restored the Server02 private interface using `sudo ip link set enp0s8 up`.

**Verification:** Successful ARP resolution and IPv4 ICMP communication were restored.

The failure capture contains three unanswered ARP requests.

The success capture contains two ARP request/reply exchanges and two ICMP Echo Request/Echo Reply exchanges.

The packet captures establish the observed neighbor resolution failure and recovery.

The interface-down condition and restoration command are established by the associated Linux troubleshooting documentation.

#### INC-006 — Incorrect Routing Path

**Observed issue:** Server02 could communicate with the private lab network but could not reach the tested external IPv4 destination.

**Root cause:** An incorrect destination-specific route caused Linux to treat `1.1.1.1` as directly reachable through the private enp0s8 interface.

**Troubleshooting activities:**

- Verified network interface configuration.
- Compared private and external connectivity.
- Inspected the selected route to the affected destination.
- Identified an incorrect on-link routing entry.
- Analyzed ARP requests for the remote destination.
- Distinguished direct destination resolution from next-hop gateway resolution.

**Corrective action:** Removed the incorrect destination-specific route using `sudo ip route del 1.1.1.1/32 dev enp0s8`.

**Verification:** The corrected routing path selected the NAT gateway through enp0s3, and successful external IPv4 ICMP communication was restored.

The failure capture contains three unanswered ARP requests for the external destination.

The success capture contains gateway ARP resolution and two ICMP Echo Request/Echo Reply exchanges.

The successful capture establishes the observed gateway resolution and ICMP communication.

It does not independently establish DNS resolution or HTTP application availability.

### Guided Ticket Documentation Structure

The individual tickets document applicable sections covering:

- Reported issue and affected service.
- Lab environment.
- Initial troubleshooting assessment.
- Diagnostic commands and observations.
- Packet capture analysis.
- Linux-side evidence.
- Root cause identification.
- Corrective actions.
- Post-remediation verification.
- Supporting screenshot evidence.
- Alternative diagnostic approaches.
- Escalation considerations.
- Technical skills demonstrated.
- Key troubleshooting takeaways.
- Evidence scope and limitations.

All six guided tickets represent completed troubleshooting exercises within a controlled Linux homelab.

They are not represented as independently completed investigations or professional production incidents.

See [Guided Troubleshooting Tickets](guided-incidents/README.md) for the complete ticket index.

---

## Independent Troubleshooting Tickets

Six additional independent Linux and Wireshark troubleshooting tickets are included in the established lab plan.

These exercises are intended to reinforce the technical skills developed during the foundational packet analysis and guided troubleshooting phases.

The independent phase will emphasize:

- Independent incident assessment.
- Independent diagnostic command selection.
- Network and service fault isolation.
- Packet capture collection and interpretation.
- Linux command output and log correlation.
- Root cause identification.
- Targeted corrective actions.
- Post-remediation verification.
- Structured troubleshooting ticket documentation.

**Current progress: 0 of 6 completed — deferred.**

The independent tickets will be documented separately when this phase resumes.

They are not included in the current completed-ticket count.

---

## Troubleshooting Methodology

The lab emphasizes a structured, evidence-based troubleshooting workflow.

1. Identify and reproduce the reported issue where appropriate.
2. Verify relevant IP addressing and network interface configuration.
3. Determine the scope of the failure.
4. Establish the expected network or application behavior.
5. Inspect routing, neighbor state, service availability, and firewall configuration as applicable.
6. Capture and analyze relevant network traffic.
7. Correlate packet-level observations with Linux command output and system or application logs.
8. Identify the demonstrated root cause.
9. Apply a targeted corrective action.
10. Verify the resolution using the original affected workflow.
11. Perform applicable regression or security-policy checks.
12. Document the investigation, corrective action, verification results, and technical takeaways.

The specific troubleshooting sequence depends on the reported symptoms and available evidence.

The methodology emphasizes identifying the underlying cause rather than treating an observed symptom as a confirmed diagnosis.

### Troubleshooting by Communication Layer

| Layer or Component | Diagnostic Focus |
|---|---|
| Network Interface | Interface state and network configuration |
| Data Link | Ethernet communication and ARP resolution |
| Network | IP addressing, routing, gateway selection, and ICMP reachability |
| Transport | TCP establishment, retransmissions, resets, and service ports |
| Application | DNS resolution, HTTP responses, and SSH protocol behavior |
| Authentication | SSH public-key authorization and authentication logs |
| Host Security | Firewall policy and filesystem permissions |

Authentication, firewall policy, and filesystem permissions may affect communication across multiple protocol layers.

They are evaluated as relevant system and service components rather than treated as separate OSI layers.

### Representative Diagnostic Commands

| Command | Diagnostic Purpose |
|---|---|
| `ip addr` | Verify interface addressing |
| `ip link` | Verify interface state and MTU |
| `ip route` | Inspect IPv4 routing information |
| `ip -6 route` | Inspect IPv6 routing information |
| `ip route get` | Identify the selected destination-specific route |
| `ip neigh` | Inspect neighbor resolution state |
| `ping` | Test IP reachability |
| `ss -lntp` | Inspect listening TCP sockets and associated processes |
| `nc -zv` | Test TCP connection establishment |
| `curl -v` | Inspect HTTP communication and response details |
| `resolvectl status` | Inspect DNS resolver configuration |
| `resolvectl query` | Perform DNS resolution testing |
| `ssh -v` | Examine verbose SSH client diagnostics |
| `systemctl status` | Inspect service or socket status |
| `journalctl` | Examine system and service logs |
| `ufw status verbose` | Inspect firewall state and applicable rules |
| `tcpdump` | Capture relevant network traffic |
| `ls -l` | Inspect file ownership and permissions |
| `namei -l` | Inspect permissions along a filesystem path |

Commands requiring additional parameters must be completed using the applicable interface, service, destination, or filesystem path.

The table summarizes representative diagnostic commands rather than establishing that every command was executed during every ticket.

The individual troubleshooting documents identify the applicable commands and observed results.

---

## Wireshark Packet Analysis

Wireshark was used to inspect network traffic and correlate protocol behavior with Linux-side diagnostic evidence.

### Packet Analysis Activities

- Identification of source and destination endpoints.
- Ethernet frame and IP packet inspection.
- ARP request and reply correlation.
- ICMP request and reply correlation.
- DNS query and response matching.
- DNS transaction identifier analysis.
- TCP sequence and acknowledgment analysis.
- TCP handshake and connection termination analysis.
- TCP retransmission and reset identification.
- HTTP request and response inspection.
- TCP stream reconstruction.
- SSH identification and negotiation analysis.
- Encrypted SSH traffic interpretation.
- Failure and successful communication comparison.

### Representative Wireshark Display Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `arp.opcode == 1` | Display ARP requests |
| `arp.opcode == 2` | Display ARP replies |
| `icmp` | Display IPv4 ICMP traffic |
| `icmpv6` | Display ICMPv6 traffic |
| `icmp.type == 8` | Display IPv4 Echo Requests |
| `icmp.type == 0` | Display IPv4 Echo Replies |
| `dns` | Display decoded DNS traffic |
| `dns.qry.type == 1` | Identify DNS A record questions |
| `dns.qry.type == 28` | Identify DNS AAAA record questions |
| `tcp` | Display TCP traffic |
| `tcp.port == 80` | Display TCP traffic involving port 80 |
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.port == 22` | Display TCP traffic involving port 22 |
| `tcp.flags.syn == 1` | Display TCP packets with the SYN flag set |
| `tcp.flags.reset == 1` | Display TCP reset packets |
| `tcp.analysis.retransmission` | Display packets identified as retransmissions |
| `http` | Display decoded HTTP traffic |
| `http.response.code == 403` | Display decoded HTTP 403 responses |
| `http.response.code == 200` | Display decoded HTTP 200 responses |
| `ssh` | Display decoded SSH traffic |

These filters are representative examples relevant to the documented protocols and troubleshooting activities.

Their inclusion does not establish that every filter was used during every exercise.

Protocol-specific display filters may exclude related transport-layer packets.

For example, a DNS display filter can hide TCP connection attempts that do not contain decoded DNS messages.

Packet counts displayed after filtering must be distinguished from the total packet records contained in the original capture.

### Capture and Display Filtering

Capture filters determine which traffic is collected during packet capture.

Display filters determine which packets are shown during subsequent analysis.

Display filtering does not remove packets from the original capture file.

Packet interpretation must consider the capture interface, selected filter, capture duration, and available network visibility.

---

## Key Troubleshooting Principles

### Connectivity and Service Availability

- Successful ICMP communication does not guarantee application availability.
- Successful TCP connectivity does not guarantee successful application communication.
- A TCP timeout is a symptom rather than a confirmed root cause.
- An explicit TCP reset differs from an unanswered connection attempt.
- An absent TCP listener and firewall filtering represent different failure conditions.
- A TCP reset does not independently establish the exact reset-generating condition.

### DNS and Application Communication

- Successful DNS resolution does not guarantee application connectivity.
- DNS A and AAAA record types are independent of the IP version used to transport DNS messages.
- A TCP reset is not a DNS answer.
- An HTTP 403 response establishes an application-layer access denial but does not independently establish its underlying cause.
- HTTP responses should be correlated with service configuration, application logs, and applicable access controls.

### SSH and Authentication

- Successful TCP connectivity to an SSH port does not guarantee successful SSH authentication.
- Successful SSH protocol negotiation does not guarantee successful user authorization.
- Encrypted SSH packet analysis must be correlated with client diagnostics and server logs to establish authentication outcomes.
- Missing optional SSH client files should not be treated as confirmed root causes without supporting evidence.

### Routing and Neighbor Resolution

- A configured route does not guarantee successful packet delivery.
- A valid route does not guarantee successful neighbor resolution.
- For a remote IPv4 destination reached through a gateway, ARP resolution targets the selected next-hop gateway rather than the remote destination.
- An incorrect on-link route can cause inappropriate ARP requests for a remote destination.
- Unanswered ARP requests do not independently establish that a remote interface is administratively down.
- IPv4 ARP and IPv6 Neighbor Discovery perform related address-resolution functions using different protocols.

### Evidence-Based Verification

- Packet captures demonstrate observed network behavior but do not necessarily establish the complete root cause.
- The absence of a packet within a capture does not establish that the packet could not have existed outside the capture scope.
- Filtered packet counts must be distinguished from complete capture counts.
- A successful application response does not independently establish every underlying network configuration detail.
- Corrective actions should be targeted, preserve applicable security controls, and be followed by verification.
- Original observations, subsequent evidence verification, and controlled fault recreation must be distinguished.
- Documented corrective actions must not be represented as directly pictured unless the corresponding evidence shows them.

---

## Portfolio Evidence

Supporting evidence includes:

- Linux diagnostic command output.
- Network interface and IP configuration.
- Routing table and selected-path diagnostics.
- Neighbor resolution information.
- Firewall and service diagnostics.
- System and application logs.
- SSH client and server authentication evidence.
- Wireshark packet analysis.
- Original packet capture files.
- Root cause identification.
- Corrective action documentation.
- Post-remediation connectivity and application verification.

The evidence supports the documented foundational exercises and guided troubleshooting tickets.

### Verified Original PCAP Inventory

The supplied packet capture collection consists of 18 original PCAP files.

| Evidence Category | PCAP Files | Packet Records |
|---|---:|---:|
| Foundational exercises | 7 | 46 |
| Guided troubleshooting tickets | 11 | 608 |
| **Total** | **18** | **654** |

All 18 supplied original PCAPs were inspected during subsequent portfolio verification.

The original capture files were preserved without modification.

The corrected master archive contains byte-identical copies of the supplied original PCAP files.

The packet counts describe the supplied capture files rather than every packet generated during the original troubleshooting activities.

### Foundational Capture Inventory

| Exercise | PCAP Files | Packet Records |
|---|---:|---:|
| FND-001 — HTTP Success | 1 | 10 |
| FND-002 — ARP Request and Reply | 1 | 2 |
| FND-003 — ICMP Echo Request and Reply | 1 | 2 |
| FND-004 — DNS A and AAAA Records | 1 | 8 |
| FND-005 — SSH Encrypted Traffic | 1 | 20 |
| FND-006 — TCP Timeout | 1 | 2 |
| FND-007 — TCP Reset | 1 | 2 |
| **Total** | **7** | **46** |

### Guided Ticket Capture Inventory

| Ticket | Supplied Failure Packets | Supplied Success Packets | Total Packets |
|---|---:|---:|---:|
| INC-001 | Not supplied | 12 | 12 |
| INC-002 | 54 | 4 | 58 |
| INC-003 | 26 | 472 | 498 |
| INC-004 | 10 | 10 | 20 |
| INC-005 | 3 | 8 | 11 |
| INC-006 | 3 | 6 | 9 |
| **Total** | **96** | **512** | **608** |

INC-001 is supported by one supplied guided success capture.

The remaining five guided tickets are supported by separate failure and success captures.

The foundational TCP reset capture provides comparative evidence for INC-001 but is not counted as an additional guided ticket PCAP.

The absence of separate supplied INC-001 failure captures does not invalidate the documented Linux-side troubleshooting observations.

It limits the packet-level evidence independently available for those failure stages.

### Packet Capture Verification Scope

The subsequent packet capture review included:

- Original file integrity verification.
- Packet-record count verification.
- Capture duration verification.
- Network endpoint identification.
- Protocol and traffic direction analysis.
- TCP flag and connection-state analysis.
- ARP request and reply identification.
- ICMP request and reply identification.
- DNS query and response correlation.
- HTTP request and response inspection.
- Visible SSH negotiation and encrypted traffic analysis.
- Comparison with the supporting troubleshooting documentation.

The original capture files remain unchanged.

Historical capture filenames recorded in the source documentation are distinguished from the subsequently supplied original PCAP filenames.

Byte-for-byte equivalence between differently named historical captures and supplied files is not assumed without supporting verification.

### Portfolio Screenshot Evidence

The guided troubleshooting phase is supported by 19 numbered portfolio screenshot entries.

| Ticket | Screenshot Range | Numbered Entries |
|---|---|---:|
| INC-001 | #1–2 | 2 |
| INC-002 | #3–4 | 2 |
| INC-003 | #5–8 | 4 |
| INC-004 | #9–12 | 4 |
| INC-005 | #13–15 | 3 |
| INC-006 | #16–19 | 4 |
| **Total** | **#1–19** | **19** |

The screenshot entries document applicable failure conditions, diagnostic observations, corrective actions, and successful verification.

A numbered evidence entry may include more than one observation or screenshot panel.

The numbered entry count is not necessarily the total number of individual image files.

### Screenshot Evidence Attribution

The corrected portfolio evidence documentation distinguishes directly observed evidence from documented troubleshooting actions and technical interpretation.

Examples include:

| Evidence | Verified Attribution |
|---|---|
| Screenshot #1 | Foundational TCP reset capture used as comparative evidence |
| Screenshot #3 | DNS-filtered traffic that excludes additional TCP packets |
| Screenshots #7–8 | SSH negotiation and encrypted traffic requiring host-side authentication correlation |
| Screenshot #10 | Directory permission correction and local HTTP verification from Server02 |
| Screenshot #15 | Successful ARP and ICMP communication following documented interface restoration |
| Screenshot #17 | Corrected route selection and connectivity following documented route removal |

Screenshot #15 establishes successful ARP and ICMP communication but does not directly show the interface restoration command.

Screenshot #17 establishes the corrected selected route and successful connectivity but does not directly show the route removal command.

The corresponding Linux troubleshooting documentation establishes the corrective actions.

Detailed screenshot interpretations are maintained in the individual troubleshooting tickets and corrected portfolio evidence document.

### Supporting Source Documentation

The foundational exercises and guided troubleshooting tickets are supported by the corrected versions of:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`
- `Lab_2_Wireshark_Foundation(1).docx`
- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

The supporting documentation has undergone technical review and correction.

The original source filenames are retained for accurate document identification.

The exercises and troubleshooting activities are classified consistently throughout the repository.

### Evidence Review and Publication Status

| Evidence Component | Status |
|---|---|
| Foundational documentation | Reviewed and corrected |
| Guided troubleshooting documentation | Reviewed and corrected |
| Portfolio screenshot descriptions | Reviewed and corrected |
| Original screenshot numbering | Preserved |
| Original PCAP verification | 18 of 18 verified |
| Packet-record inventory | 654 records verified |
| Foundational Markdown revisions | Delivered |
| Guided ticket Markdown revisions | Delivered |
| Original PCAP file integrity | Preserved |
| Corrected master archive | Available |
| Final supporting evidence placement | Pending |
| Final GitHub publication verification | Pending |

Technical evidence verification and public publication suitability are separate considerations.

Packet captures may contain unencrypted application data, internal filenames, network identifiers, or other environmental information.

Original packet captures are preserved without modification and remain subject to appropriate public disclosure review.

Availability within the corrected master archive does not independently establish that the supporting files have been published to GitHub.

No unverified screenshot or packet capture download paths are provided.

---

## Professional Relevance

This project demonstrates practical skills relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Network Support Technician.
- Linux Support Engineer.
- Technical Support Engineer.
- Application Support Analyst.
- IT Infrastructure Support.

### Network Operations

- Network connectivity verification.
- Packet-level network diagnostics.
- TCP service availability testing.
- Routing and next-hop analysis.
- DNS troubleshooting.
- ARP and neighbor resolution diagnostics.
- Structured fault isolation.
- Root cause identification.
- Post-remediation verification.

### Linux and Infrastructure Support

- Linux network interface diagnostics.
- Routing table interpretation.
- Service and socket verification.
- Host-based firewall troubleshooting.
- SSH authentication troubleshooting.
- System and service log analysis.
- Filesystem permission troubleshooting.
- Linux network configuration verification.

### Application and Technical Support

- HTTP request and response analysis.
- Application status-code interpretation.
- Nginx service diagnostics.
- Application-layer fault isolation.
- Network and application dependency analysis.
- Service recovery verification.
- Structured technical documentation.

### Security and Troubleshooting

- Firewall filtering analysis.
- SSH public-key authorization verification.
- Encrypted traffic interpretation.
- Access-control troubleshooting.
- Filesystem permission analysis.
- Targeted corrective actions.
- Evidence-based security and service verification.

The project emphasizes the ability to correlate multiple sources of technical evidence rather than relying on a single diagnostic command or packet capture.

---

## Project Status

| Component | Status |
|---|---|
| Linux infrastructure deployment | Completed |
| Private IPv4 and IPv6 network configuration | Completed |
| Foundational packet analysis | 7 of 7 completed |
| Guided troubleshooting tickets | 6 of 6 completed |
| Independent troubleshooting tickets | 6 deferred |
| Original PCAP verification | 18 of 18 verified |
| Verified packet records | 654 |
| Numbered guided screenshot entries | 19 |
| Corrected source documentation review | Completed |
| Foundational Markdown reconciliation | Completed at revision stage |
| Guided ticket Markdown reconciliation | Completed at revision stage |
| Supporting evidence publication | Pending |
| Final repository reconciliation | In progress |

The foundational packet analysis and guided troubleshooting phases are complete.

The independent troubleshooting phase has been deferred.

### Completed Activity Summary

| Activity Category | Completed | Deferred |
|---|---:|---:|
| Foundational packet analysis exercises | 7 | 0 |
| Guided troubleshooting tickets | 6 | 0 |
| Independent troubleshooting tickets | 0 | 6 |
| **Total activities** | **13** | **6** |

The completed activities consist of seven foundational exercises and six guided troubleshooting tickets.

The foundational exercises are not classified as troubleshooting tickets.

The six deferred independent tickets are excluded from the completed activity and ticket counts.

Final supporting evidence placement and publication verification remain pending within the broader homelab.

---

## Lab Scope & Limitations

This project was completed within a controlled Linux homelab using two Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The Linux virtual machines and Cisco Packet Tracer infrastructure operate as separate lab environments.

The project demonstrates practical network diagnostics, packet analysis, service troubleshooting, authentication troubleshooting, configuration remediation, and technical documentation.

The six completed guided troubleshooting tickets are not represented as production incidents, professional employment experience, or independently completed troubleshooting exercises.

The six independent Linux and Wireshark troubleshooting tickets are deferred and will be documented separately when completed.

The seven foundational packet analysis exercises establish protocol-analysis references and are not classified as completed troubleshooting tickets.

The original PCAP files represent specific captured traffic within defined capture intervals and network visibility.

They do not necessarily contain every packet or diagnostic action associated with the original troubleshooting activities.

Successful packet communication establishes the observed behavior of the captured exchange rather than comprehensive validation of the underlying infrastructure.

Encrypted SSH traffic does not independently establish successful user authentication.

Successful DNS resolution does not independently establish connectivity to the returned addresses.

Successful IPv4 connectivity does not independently establish successful IPv6 connectivity.

Successful ICMP communication does not independently establish application availability.

Successful HTTP communication does not independently establish comprehensive application security.

Original packet captures remain unmodified.

Technical verification does not independently establish that every capture is suitable for unrestricted public disclosure.

The corrected source documentation and screenshot descriptions have undergone technical review.

Final supporting evidence placement and GitHub publication verification remain pending.

---

## Project Navigation

- [Main Project Overview](../README.md)
- [Linux Networking & Services](../01-linux-networking/README.md)
- [Cisco Routing and Switching](../02-cisco-routing-and-switching/README.md)
- [Foundational Packet Analysis Exercises](foundational-exercises/README.md)
- [Guided Troubleshooting Tickets](guided-incidents/README.md)
