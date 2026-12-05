
# Foundational Wireshark Packet Analysis

## Overview

This section documents seven foundational packet-analysis exercises completed before the guided Linux and Wireshark troubleshooting phase.

The exercises establish reference patterns for successful and unsuccessful network communication, providing a baseline for identifying abnormal behavior during incident troubleshooting.

Traffic was captured using tcpdump on Ubuntu Server and analyzed using Wireshark on the Windows host workstation. Additional live packet capture and filtering exercises were performed directly in Wireshark.

## Lab Environment

| Device | IPv4 Address | Role in Foundation Captures |
|---|---|---|
| Ubuntu-Server01 | 192.168.50.10/24 | Internal client and traffic source |
| Ubuntu-Server02 | 192.168.50.20/24 | Internal service endpoint and DNS client |

Both virtual machines operate within the Linux networking environment hosted in Oracle VirtualBox.

DNS traffic was also analyzed over IPv6 using Server02's configured DNS resolver.

## Foundation Exercise Register

| ID | Exercise | Packets Captured | Primary Protocols |
|---|---|---:|---|
| FND-001 | HTTP Success | 10 | TCP, HTTP |
| FND-002 | ARP Request and Reply | 2 | ARP |
| FND-003 | ICMP Echo Request and Reply | 2 | IPv4, ICMP |
| FND-004 | DNS A and AAAA Records | 8 | IPv6, UDP, DNS |
| FND-005 | SSH Encrypted Traffic | 20 | TCP, SSH |
| FND-006 | TCP Timeout | 2 | TCP |
| FND-007 | TCP Reset | 2 | TCP |
| | **Total** | **46** | |

## Packet Analysis Techniques

- Inspection of the Packet List, Packet Details, and Packet Bytes panes
- Capture filtering and display filtering
- Live packet capture and offline PCAP analysis
- Protocol-layer inspection
- Source and destination MAC and IP address identification
- TCP port and flag analysis
- Request and response correlation
- DNS transaction identification
- TCP stream reconstruction using Follow TCP Stream
- Response-time analysis
- Packet capture and Linux log correlation

## Network Behavior Reference

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| TCP handshake followed by HTTP 200 OK | Successful TCP establishment and HTTP response |
| ARP request followed by a corresponding reply | Successful local address resolution |
| ICMP Echo Request followed by a matching Echo Reply | Successful ICMP reachability |
| DNS query followed by a successful response containing address records | Successful name resolution for the observed transaction |
| SSH negotiation followed by encrypted traffic | Established SSH communication with protected session contents |
| Repeated TCP SYN packets without a response | Connection attempt receiving no observed response |
| TCP SYN followed by RST/ACK | Explicit TCP connection refusal |

## Packet Capture and Log Correlation

The SSH foundation exercise demonstrated how packet-level observations can be correlated with Linux authentication logs.

Connection timestamps, source IP addresses, and client TCP ports were used to associate the captured SSH connection with successful public-key authentication and session-opening events recorded on the destination server.

This demonstrates the importance of combining network evidence with host-level diagnostics when encrypted application traffic prevents direct inspection of session contents.

## Troubleshooting Principles

- Packet captures establish observed network behavior but do not always identify the underlying root cause.
- Successful ICMP reachability does not guarantee TCP or UDP service availability.
- A TCP timeout does not independently prove firewall filtering.
- A TCP reset differs from a silently unanswered connection attempt.
- DNS record types are independent of the IP version transporting the DNS message.
- Successful DNS resolution does not guarantee application availability.
- Encrypted SSH traffic should be correlated with client diagnostics and server logs to verify authentication outcomes.
- Capture filters determine which packets are collected.
- Display filters change which captured packets are displayed without modifying the original capture.
- Packet-level observations should be correlated with Linux network configuration, service state, firewall policy, and system logs.

## Completion Status

All seven foundational packet-analysis exercises have been completed and documented, comprising 46 packets across the seven foundational PCAPs.

Additional live capture and filtering exercises supplemented the foundational PCAP analysis.

The knowledge established through these exercises is applied throughout the guided Linux and Wireshark troubleshooting tickets.
