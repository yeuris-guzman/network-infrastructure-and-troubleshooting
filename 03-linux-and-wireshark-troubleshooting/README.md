
# Linux & Wireshark Troubleshooting

## Overview

This section documents hands-on Linux network troubleshooting, packet analysis, service diagnostics, and structured incident resolution using two Ubuntu Server virtual machines.

The lab combines Linux command-line diagnostics with Wireshark packet analysis to isolate connectivity, routing, firewall, service, authentication, and application-layer failures.

This project demonstrates practical skills relevant to Network Operations Center (NOC), network support, Linux support, technical support, and IT infrastructure roles.

## Lab Environment

- Two Ubuntu Server virtual machines hosted in Oracle VirtualBox
- Windows host workstation
- Private inter-server network: 192.168.50.0/24
- Ubuntu-Server01: 192.168.50.10/24
- Ubuntu-Server02: 192.168.50.20/24
- NAT-based external network connectivity
- Host-only network for remote administration and live packet capture

## Technologies & Tools

- Ubuntu Server
- Oracle VirtualBox
- Wireshark
- tcpdump
- Netplan
- Nginx
- OpenSSH
- UFW
- systemd
- Python HTTP Server

### Linux Diagnostic Utilities

- ip
- ping
- ss
- netcat (nc)
- curl
- resolvectl
- journalctl
- systemctl
- ssh
- ls
- namei

## Technical Skills Demonstrated

### Packet Analysis

- Packet capture generation, import, and PCAP analysis
- Wireshark capture and display filtering
- Ethernet, IPv4, and IPv6 packet inspection
- Unicast and broadcast ARP analysis
- ICMP Echo Request and Echo Reply analysis
- DNS A and AAAA query-response analysis
- DNS transaction correlation and response-code interpretation
- DNS caching, TTL, and response-time analysis
- TCP three-way handshake and connection termination
- TCP retransmission, timeout, and reset analysis
- HTTP request, response, and status-code analysis
- SSH protocol negotiation and encrypted traffic analysis
- TCP stream reconstruction using Follow TCP Stream
- Live network traffic capture
- Packet capture and Linux log correlation

### Linux Network & Service Troubleshooting

- IP addressing and network interface verification
- Routing table, destination-specific route, and next-hop analysis
- ARP and neighbor table diagnostics
- DNS resolver configuration and troubleshooting
- TCP port and listening socket verification
- Firewall policy inspection and controlled remediation
- SSH public-key authentication troubleshooting
- SSH client diagnostics and server authentication log analysis
- Nginx service and error log analysis
- Linux filesystem permission and directory traversal troubleshooting
- Transport-layer and application-layer verification

## Foundational Packet Analysis

Seven foundational packet captures were created and analyzed to establish a baseline for normal and abnormal network behavior.

| ID | Foundation Exercise | Primary Focus |
|---|---|---|
| FND-001 | HTTP Success | TCP session establishment and HTTP communication |
| FND-002 | ARP Request and Reply | Layer 2 address resolution |
| FND-003 | ICMP Echo Request and Reply | IP reachability verification |
| FND-004 | DNS A and AAAA Records | DNS query-response correlation |
| FND-005 | SSH Encrypted Traffic | SSH negotiation and encrypted communication |
| FND-006 | TCP Timeout | Unanswered SYN packets and retransmissions |
| FND-007 | TCP Reset | Explicit TCP connection refusal |

These exercises establish the packet-analysis foundation used throughout the troubleshooting tickets.

## Guided Troubleshooting Tickets

Six guided troubleshooting tickets were completed using Linux diagnostics and Wireshark packet analysis.

| Ticket | Incident | Primary Troubleshooting Focus | Status |
|---|---|---|---|
| INC-001 | TCP Service Unreachable | Firewall filtering, TCP behavior, and service availability | Resolved |
| INC-002 | DNS Resolution Failure | DNS resolver configuration and unanswered queries | Resolved |
| INC-003 | SSH Public-Key Authentication Failure | Authentication diagnostics and encrypted traffic analysis | Resolved |
| INC-004 | HTTP 403 Forbidden / Web Resource Permission Failure | HTTP response analysis and filesystem permissions | Resolved |
| INC-005 | Host Reachability / ARP Resolution Failure | Interface state, neighbor resolution, and connectivity | Resolved |
| INC-006 | Incorrect Routing Path / External Connectivity Failure | Route selection, gateway resolution, and external reachability | Resolved |

## Independent Troubleshooting Tickets

Six additional independent Linux and Wireshark troubleshooting tickets are planned to reinforce the technical skills developed during the foundational exercises and guided troubleshooting phase.

This phase focuses on independent fault isolation, root-cause identification, targeted remediation, and evidence-based verification.

## Troubleshooting Methodology

The lab emphasizes a structured, evidence-based troubleshooting workflow:

1. Identify and reproduce the reported issue.
2. Verify relevant IP configuration and network connectivity.
3. Determine the scope of the failure.
4. Inspect routing, neighbor state, service availability, and firewall configuration as applicable.
5. Capture and analyze relevant network traffic.
6. Correlate packet-level observations with Linux command output and system logs.
7. Identify the root cause.
8. Apply a targeted corrective action.
9. Verify the resolution using the original affected workflow.
10. Document the investigation, resolution, and key troubleshooting takeaways.

## Key Troubleshooting Principles

- Successful ICMP communication does not guarantee application availability.
- A TCP timeout is a symptom, not a confirmed root cause.
- An explicit TCP reset differs from an unanswered connection attempt.
- Successful DNS resolution does not guarantee application connectivity.
- Successful SSH transport and protocol negotiation do not guarantee successful authentication.
- Encrypted SSH packet analysis must be correlated with client diagnostics and server logs to establish authentication outcomes.
- A valid route does not guarantee successful neighbor resolution.
- For remote destinations, next-hop resolution targets the selected gateway rather than the remote destination.
- Packet captures demonstrate observed network behavior but do not necessarily establish the complete root cause.
- Corrective actions should be targeted, preserve existing security controls, and be followed by verification.

## Portfolio Evidence

Supporting evidence includes:

- Linux command output
- Wireshark packet analysis
- Network configuration and routing diagnostics
- Firewall and service diagnostics
- System and application logs
- Root-cause identification
- Post-resolution connectivity and application verification

The guided troubleshooting phase is supported by 19 numbered portfolio screenshot entries documenting failure conditions, diagnostic findings, corrective actions, and successful verification.

## Project Status

| Component | Status |
|---|---|
| Foundational Packet Analysis | 7 of 7 completed |
| Guided Troubleshooting Tickets | 6 of 6 completed |
| Independent Troubleshooting Tickets | 6 planned |
| Portfolio Evidence Publication | Pending |
