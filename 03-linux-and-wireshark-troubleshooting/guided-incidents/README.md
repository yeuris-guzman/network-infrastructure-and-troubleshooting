
# Guided Linux and Wireshark Troubleshooting

## Overview

This directory documents six completed guided troubleshooting tickets involving Linux networking, service availability, packet analysis, authentication, filesystem permissions, and routing.

Each ticket represents a controlled troubleshooting scenario performed within a virtualized Ubuntu Server environment.

The exercises combine Linux command-line diagnostics, Wireshark packet analysis, tcpdump captures, service inspection, firewall verification, and system log correlation to identify and resolve network and application-layer failures.

These guided exercises establish a structured troubleshooting methodology and provide a foundation for independent troubleshooting exercises.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | Oracle VirtualBox |
| Server01 Private IPv4 Address | 192.168.50.10/24 |
| Server02 Private IPv4 Address | 192.168.50.20/24 |
| Private Network | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| NAT Network Interface | enp0s3 |
| Server02 NAT IPv4 Address | 10.0.2.15 |
| NAT Default Gateway | 10.0.2.2 |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |
| Host Firewall | UFW |
| Web Services | Nginx and Python HTTP Server |
| Remote Administration | OpenSSH |
| DNS Diagnostics | systemd-resolved and resolvectl |
| System Log Analysis | systemd journal and application logs |

The environment uses private network connectivity between the Ubuntu virtual machines and NAT connectivity for external network access.

The addressing and gateway values reflect the documented lab configuration during the exercises.

Individual tickets identify the relevant interfaces, addressing, services, and configuration conditions associated with each scenario.

## Guided Troubleshooting Tickets

| Ticket | Scenario | Primary Troubleshooting Focus | Status |
|---|---|---|---|
| INC-001 | TCP Service Unreachable | Firewall filtering, TCP resets, and missing service listeners | Completed |
| INC-002 | DNS Resolution Failure | Incorrect DNS resolver configuration and unanswered DNS queries | Completed |
| INC-003 | SSH Public-Key Authentication Failure | SSH connectivity, public-key authorization, and authentication logs | Completed |
| INC-004 | HTTP 403 Forbidden / Web Resource Permission Failure | Nginx error logs, Linux filesystem permissions, and HTTP response analysis | Completed |
| INC-005 | Host Reachability / ARP Resolution Failure | Network interface state, ARP resolution, and ICMP connectivity | Completed |
| INC-006 | Incorrect Routing Path / External Connectivity Failure | Destination-specific routing, next-hop selection, and external connectivity | Completed |

## Documented Root Causes and Resolutions

| Ticket | Root Cause | Corrective Action |
|---|---|---|
| INC-001 | UFW's default incoming deny policy blocked TCP/8080. After permitting the traffic, a second condition was exposed: no application was listening on TCP/8080. | Temporarily permitted TCP/8080 from Server01 and started a temporary Python HTTP server. |
| INC-002 | Server02 was configured to use an incorrect, non-responsive DNS resolver. | Reverted the interface DNS configuration and flushed the resolver cache. |
| INC-003 | The labadmin account's authorized_keys file was missing from its expected location on Server02. | Restored the authorized_keys file and verified successful SSH public-key authentication. |
| INC-004 | Restrictive directory permissions prevented the Nginx worker process from traversing the web resource directory. | Corrected directory permissions and verified successful HTTP access. |
| INC-005 | Server02's private network interface was down, preventing successful ARP resolution and normal IPv4 communication. | Restored the interface and verified ARP and ICMP communication. |
| INC-006 | An incorrect destination-specific route caused Server02 to treat a remote IPv4 address as directly reachable through its private network interface. | Removed the incorrect host route and verified the correct next-hop gateway and external connectivity. |

The root causes were established through the documented controlled lab conditions and corresponding host-level troubleshooting observations.

Packet captures provide supporting network evidence but are not treated as independently sufficient to establish every root cause.

Temporary configuration changes and services were removed where applicable after controlled testing.

## Troubleshooting Methodology

The guided exercises apply a structured troubleshooting approach appropriate to each reported issue.

1. Identify the reported issue and affected service.
2. Verify relevant IP addressing and network interface configuration.
3. Establish the scope of the failure.
4. Test network connectivity and service availability.
5. Inspect relevant routing, neighbor, firewall, and service configurations.
6. Capture and analyze relevant network traffic.
7. Correlate packet observations with Linux diagnostics and system logs.
8. Identify the underlying cause.
9. Implement the appropriate corrective action.
10. Verify restored connectivity or expected application behavior.
11. Perform applicable lab cleanup.
12. Document the findings and supporting evidence.

The exact commands and investigation sequence vary according to the symptoms and technical requirements of each ticket.

## Troubleshooting Coverage

### Network Connectivity

- IPv4 addressing and interface configuration.
- Network interface operational state.
- Local and external network reachability.
- ARP request and reply behavior.
- Linux neighbor table inspection.
- ICMP echo requests and replies.
- Routing table inspection.
- Destination-specific route selection.
- Default gateway and next-hop verification.

### Transport-Layer Troubleshooting

- TCP connection establishment and three-way handshake analysis.
- TCP SYN retransmissions.
- Connection timeout behavior.
- TCP reset and connection refusal behavior.
- Destination port and service listener verification.
- Firewall filtering and traffic rejection.

### Application-Layer Troubleshooting

- DNS query and response analysis.
- DNS A and AAAA record inspection.
- DNS resolver configuration.
- SSH protocol identification and encrypted communication.
- SSH public-key authentication.
- HTTP request and response analysis.
- HTTP 403 Forbidden and HTTP 200 OK responses.

### Linux System Diagnostics

- Network interface, routing, and neighbor table inspection.
- Listening socket verification.
- Firewall configuration inspection.
- SSH authentication log analysis.
- Nginx error log analysis.
- Filesystem ownership and permissions.
- Directory traversal permission verification.
- Service availability and application behavior.

## Packet Analysis and Host-Level Correlation

The guided tickets combine packet-level observations with host-level evidence to distinguish network failures from transport-layer, authentication, and application-layer failures.

| Observed Behavior | Complementary Host-Level Evidence |
|---|---|
| Unanswered TCP SYN packets | Firewall policy, routing, and service listener inspection |
| TCP RST/ACK response | Destination listener state and firewall configuration |
| Unanswered DNS queries | DNS resolver configuration and connectivity tests |
| Encrypted SSH communication | Client verbose output and server authentication logs |
| HTTP 403 Forbidden response | Nginx error logs and filesystem permissions |
| Unanswered ARP requests | Interface state and neighbor table inspection |
| ARP requests targeting an unexpected remote IPv4 address | Routing table and selected network path |

Packet-level observations are interpreted within the context of the documented lab environment.

An unanswered TCP SYN does not independently prove firewall filtering. A TCP reset does not independently establish the absence of a listening application. Encrypted SSH traffic does not independently establish successful user authentication.

Correlating packet captures with host-level diagnostics provides stronger support for troubleshooting conclusions and corrective actions.

## Packet Capture Inventory

The following saved PCAP files are associated with the guided troubleshooting tickets.

| Ticket | PCAP Filename | Documented Capture Condition |
|---|---|---|
| INC-001 | Scenario_01_TCP_HTTP_Success.pcap | Successful TCP and HTTP communication |
| INC-002 | Scenario_02_DNS_Resolution_Failure.pcap | DNS resolution failure |
| INC-002 | Scenario_02_DNS_Resolution_Success.pcap | Restored DNS resolution |
| INC-003 | Scenario_03_SSH_Authentication_Failure.pcap | SSH connection associated with failed authentication |
| INC-003 | Scenario_03_SSH_Authentication_Success.pcap | SSH connection associated with successful authentication |
| INC-004 | Scenario_04_HTTP_403_Forbidden_Failure.pcap | HTTP 403 Forbidden response |
| INC-005 | Scenario_05_Host_Reachability_Failure.pcap | Failed host reachability |
| INC-005 | Scenario_05_Host_Reachability_Success.pcap | Restored host reachability |
| INC-006 | Scenario_06_Routing_Path_Failure.pcap | Incorrect routing behavior |
| INC-006 | Scenario_06_Routing_Path_Success.pcap | Restored routing and external connectivity |

Ten saved PCAP files are available for the six guided troubleshooting tickets.

### Evidence Limitations

Not every documented troubleshooting stage has a corresponding standalone saved PCAP file.

- INC-001: The timeout and connection refusal stages are documented in the original incident records and associated portfolio evidence. The available standalone PCAP represents successful TCP and HTTP communication.
- INC-004: The successful HTTP verification is documented in the original incident records and associated portfolio evidence. The available standalone PCAP represents the HTTP 403 Forbidden failure.
- INC-003: Authentication outcomes are established through host-level evidence rather than direct inspection of encrypted SSH authentication messages.

Individual ticket documentation distinguishes observations supported by the saved PCAP files from observations recorded in the original lab documentation.

Supplementary packet analysis is identified separately from the actions performed during the original guided exercises.

Packet capture publication is deferred until the written documentation and evidence review are complete.

## Portfolio Evidence

The original guided troubleshooting exercises include 19 numbered portfolio screenshot entries.

| Ticket | Screenshot Numbers | Documented Evidence Coverage |
|---|---|---|
| INC-001 | 1–2 | TCP connection refusal and successful HTTP communication |
| INC-002 | 3–4 | DNS resolution failure and restored DNS communication |
| INC-003 | 5–8 | SSH authentication failure, successful access, and associated packet captures |
| INC-004 | 9–12 | Nginx error logs, permission correction, HTTP 403, and HTTP 200 verification |
| INC-005 | 13–15 | Host reachability failure, unanswered ARP requests, and restored connectivity |
| INC-006 | 16–19 | Incorrect routing, route correction, and associated packet captures |

The original screenshot numbering is preserved for consistency with the corresponding incident documentation.

Screenshot review and publication are deferred until the written repository documentation is complete.

## Incident Documentation Structure

Individual guided troubleshooting tickets document the following elements where applicable:

- Reported issue and symptoms.
- Lab environment.
- Initial connectivity and configuration verification.
- Investigation and diagnostic commands.
- Packet analysis.
- Supporting host-level evidence.
- Root cause.
- Resolution.
- Post-resolution verification.
- Lab cleanup.
- Troubleshooting findings and lessons learned.
- Associated portfolio evidence.

## Guided vs. Independent Troubleshooting

The six tickets documented in this directory were completed as guided troubleshooting exercises.

They establish practical experience with structured diagnostic procedures, controlled fault conditions, packet interpretation, corrective actions, and technical documentation.

Independent troubleshooting exercises are maintained separately to distinguish guided learning from independent problem-solving.

## Skills Demonstrated

- Structured network troubleshooting.
- Linux command-line diagnostics.
- TCP/IP protocol analysis.
- Wireshark display filtering and tcpdump packet capture.
- Network interface, routing, and neighbor verification.
- Firewall and service listener inspection.
- DNS and SSH troubleshooting.
- HTTP application-layer troubleshooting.
- Linux filesystem permission analysis.
- Application and system log correlation.
- Evidence-based root-cause identification.
- Corrective action and post-resolution verification.
- Technical incident documentation.

These skills are relevant to Network Operations Center (NOC), network support, Linux support, technical support, and IT infrastructure roles.

## Project Status

| Component | Status |
|---|---|
| Guided Troubleshooting Exercises | 6 of 6 completed |
| Original Incident Documentation | Completed |
| Foundational Wireshark Exercises | 7 of 7 completed |
| Available Guided PCAP Files | 10 |
| Original Portfolio Screenshot Entries | 19 |
| Individual GitHub Ticket Documentation | In progress |
| Screenshot Publication | Deferred |
| PCAP Publication | Deferred |

## Related Documentation

- [Linux and Wireshark Troubleshooting](../README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
