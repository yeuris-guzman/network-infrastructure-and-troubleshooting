# Foundational Wireshark Packet Analysis

## Overview

This section documents seven foundational packet-analysis exercises completed before the guided Linux and Wireshark troubleshooting phase.

The exercises establish reference patterns for successful and unsuccessful network communication, providing a baseline for identifying abnormal behavior during structured incident troubleshooting.

Traffic was captured using tcpdump on Ubuntu Server and analyzed using Wireshark on the Windows host workstation.

Additional live packet capture and filtering exercises were performed directly in Wireshark to reinforce packet inspection and protocol-analysis skills.

The foundational exercises emphasize protocol behavior, network communication patterns, packet-level diagnostics, and correlation between network traffic and Linux-side evidence.

All seven foundational exercises have been completed and documented.

---

## Project Objectives

- Establish reference captures for successful network communication.
- Recognize normal and abnormal network protocol behavior.
- Analyze Ethernet, IPv4, IPv6, and transport-layer communication.
- Identify source and destination network endpoints.
- Interpret ARP and ICMP request/reply exchanges.
- Analyze DNS A and AAAA record resolution.
- Examine TCP connection establishment and termination.
- Interpret TCP retransmissions, timeouts, and resets.
- Analyze HTTP requests and responses.
- Identify SSH protocol negotiation and encrypted communication.
- Correlate packet captures with Linux diagnostic output and authentication logs.
- Develop packet-analysis skills applicable to structured network troubleshooting.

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
| Packet Capture | tcpdump |
| Packet Analysis | Wireshark |

### Private Network Addressing

| Device | IPv4 Address | IPv6 Address |
|---|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` | `fd00:50::10/64` |
| Ubuntu-Server02 | `192.168.50.20/24` | `fd00:50::20/64` |

### Network Interfaces

| Interface | Network Type | Purpose |
|---|---|---|
| enp0s3 | VirtualBox NAT | Applicable external network communication |
| enp0s8 | VirtualBox Internal Network | Private server-to-server communication |

### System Roles

| Device | Role in Foundation Captures |
|---|---|
| Ubuntu-Server01 | Internal client and traffic source |
| Ubuntu-Server02 | Internal service endpoint and DNS client |

Both virtual machines operate within the Linux networking environment hosted in Oracle VirtualBox.

The internal network provides private server-to-server communication using IPv4 and IPv6.

DNS traffic was also analyzed over IPv6 using Server02's configured resolver through its NAT interface.

The IPv6 addresses observed in the DNS capture are distinct from the static IPv6 addresses assigned to the private lab interfaces.

The VirtualBox Internal Network does not inherently provide direct Windows host access to the private network.

Packet captures collected on the Ubuntu Server virtual machines were available for subsequent analysis using Wireshark on the Windows workstation.

Additional live Wireshark exercises supplemented the seven foundational captures.

See [Linux Networking & Services](../../01-linux-networking/README.md) for the underlying infrastructure configuration.

---

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Wireshark | Packet inspection, filtering, and protocol analysis |
| tcpdump | Command-line network traffic capture |
| Ubuntu Server | Network traffic generation and host-side diagnostics |
| Oracle VirtualBox | Virtual machine deployment and network isolation |
| Nginx | HTTP service communication |
| OpenSSH | Secure remote administration and encrypted traffic |
| UFW | Controlled firewall filtering and connectivity testing |
| systemd-resolved | DNS resolution and resolver diagnostics |
| Linux Authentication Logs | SSH authentication and session verification |

---

## Key Networking Terminology

| Acronym | Full Meaning |
|---|---|
| PCAP | Packet Capture |
| ARP | Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| DNS | Domain Name System |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| HTTP | Hypertext Transfer Protocol |
| SSH | Secure Shell |
| MAC | Media Access Control |
| NAT | Network Address Translation |
| TTL | Time to Live |
| SYN | Synchronize |
| ACK | Acknowledgment |
| RST | Reset |
| FIN | Finish |

---

## Foundation Exercise Register

| ID | Exercise | Packets Captured | Primary Protocols |
|---|---|---:|---|
| [FND-001](FND-001-http-success.md) | HTTP Success | 10 | TCP, HTTP |
| [FND-002](FND-002-arp-request-reply.md) | ARP Request and Reply | 2 | ARP |
| [FND-003](FND-003-icmp-echo-request-reply.md) | ICMP Echo Request and Reply | 2 | IPv4, ICMP |
| [FND-004](FND-004-dns-a-aaaa-records.md) | DNS A and AAAA Records | 8 | IPv6, UDP, DNS |
| [FND-005](FND-005-ssh-encrypted-traffic.md) | SSH Encrypted Traffic | 20 | TCP, SSH |
| [FND-006](FND-006-tcp-timeout.md) | TCP Timeout | 2 | TCP |
| [FND-007](FND-007-tcp-reset.md) | TCP Reset | 2 | TCP |
| | **Total** | **46** | |

Each foundational exercise documents the relevant network behavior, packet observations, protocol characteristics, useful Wireshark display filters, technical interpretation, and evidence limitations.

The foundational exercises are classified separately from the guided and independent troubleshooting tickets.

---

## Foundational Exercise Summaries

### FND-001 — HTTP Success

**Objective:** Establish a reference for successful TCP and HTTP communication between the two Ubuntu Server virtual machines.

**Observed communication:**

- TCP three-way handshake.
- HTTP GET request.
- HTTP 200 OK response.
- TCP acknowledgment behavior.
- TCP connection termination.

The capture contains 10 packets associated with communication between Server01 and Server02 using TCP port 80.

The observed HTTP response was generated by the Nginx web server.

**Technical significance:**

This exercise demonstrates successful transport-layer connection establishment and application-layer HTTP communication.

It provides a known-good reference for distinguishing network connectivity failures from application-layer failures.

Successful HTTP communication establishes the observed availability of the requested resource rather than comprehensive application security or availability.

---

### FND-002 — ARP Request and Reply

**Objective:** Examine IPv4-to-MAC address resolution between the two Ubuntu Server virtual machines.

**Observed communication:**

- One unicast ARP request.
- One corresponding ARP reply.
- IPv4 and MAC address information associated with both endpoints.

The capture contains two ARP packets involving Server01 and Server02.

The request was directed from Server01 to Server02, and the corresponding reply was returned from Server02.

This particular capture demonstrates unicast ARP activity rather than initial broadcast ARP discovery.

**Technical significance:**

ARP enables IPv4 devices to resolve applicable local or next-hop IPv4 addresses to link-layer addresses.

Successful ARP resolution is necessary for ordinary IPv4 Ethernet communication with the selected local destination or next-hop gateway.

This exercise provides a reference for identifying successful neighbor resolution during later troubleshooting activities.

Successful ARP resolution does not independently establish application availability.

---

### FND-003 — ICMP Echo Request and Reply

**Objective:** Examine successful IPv4 reachability testing using ICMP.

**Observed communication:**

- One ICMP Echo Request.
- One matching ICMP Echo Reply.
- Corresponding source and destination IPv4 addresses.
- Matching ICMP identifier and sequence information.

The capture contains two ICMP packets exchanged between Server01 and Server02.

The request and reply were separated by approximately 45 microseconds.

**Technical significance:**

The exercise demonstrates successful IPv4 ICMP communication for the observed exchange.

It establishes a reference for interpreting ping traffic and distinguishing successful reachability from unanswered connectivity tests.

Successful ICMP communication does not independently establish TCP or UDP service availability.

---

### FND-004 — DNS A and AAAA Records

**Objective:** Examine DNS name-resolution traffic and distinguish IPv4 A records from IPv6 AAAA records.

**Observed communication:**

- Two DNS A record queries.
- Two corresponding A record responses.
- Two DNS AAAA record queries.
- Two corresponding AAAA record responses.

All eight packets were transported using IPv6 and UDP.

The queries requested address records for `example.com`.

The capture demonstrates successful resolution of both IPv4 and IPv6 address records.

**Technical significance:**

DNS A records contain IPv4 addresses.

DNS AAAA records contain IPv6 addresses.

The requested DNS record type is independent of the IP version used to transport the DNS query.

An A record can be requested over IPv6, just as an AAAA record can be requested over IPv4.

The capture duration of approximately 190 seconds represents the interval between the first and last captured packets, not the response time of an individual DNS transaction.

Successful DNS resolution does not independently establish connectivity to the returned addresses or successful application communication.

This exercise provides a known-good DNS reference for later resolver troubleshooting.

---

### FND-005 — SSH Encrypted Traffic

**Objective:** Examine SSH connection establishment, protocol negotiation, and encrypted communication.

**Observed communication:**

- TCP three-way handshake.
- SSH protocol identification strings.
- SSH key-exchange negotiation.
- Transition to encrypted communication.
- Encrypted SSH session traffic.

The capture contains 20 TCP packets involving TCP port 22 between Server01 and Server02.

The visible SSH identification strings establish OpenSSH communication between the endpoints.

The capture permits examination of visible protocol negotiation and encrypted traffic characteristics.

Normal encrypted session contents are not directly readable as plaintext.

**Technical significance:**

This exercise demonstrates the importance of correlating packet-level observations with Linux-side authentication evidence.

Successful TCP connection establishment and SSH negotiation do not independently establish successful user authentication.

The associated server authentication logs document successful public-key authentication and session establishment.

The capture provides a reference for later SSH authentication troubleshooting.

---

### FND-006 — TCP Timeout

**Objective:** Examine an unanswered TCP connection attempt and subsequent retransmission.

**Observed communication:**

- Initial TCP SYN.
- Retransmitted TCP SYN.
- No captured SYN/ACK response.
- No captured RST response.

Both captured packets were directed from Server01 to Server02 on TCP port 8080.

The two SYN packets were separated by approximately 1.013 seconds.

**Technical significance:**

The capture demonstrates an unanswered TCP connection-attempt pattern consistent with silent traffic filtering or another condition preventing a response.

The associated Linux documentation establishes the controlled firewall configuration used during the exercise.

The packet capture alone does not independently prove that firewall filtering caused the timeout.

This exercise provides a reference for distinguishing unanswered connection attempts from explicit TCP resets.

---

### FND-007 — TCP Reset

**Objective:** Examine an explicit TCP reset response and compare it with an unanswered connection attempt.

**Observed communication:**

- TCP SYN from Server01 to Server02.
- Corresponding TCP RST/ACK response from Server02.

The capture contains two packets involving TCP port 8080.

The reset response was captured approximately 43 microseconds after the initial SYN.

The associated Linux documentation establishes that the applicable firewall exception was temporarily configured while no application was listening on the destination port.

**Technical significance:**

An explicit TCP reset differs from a connection attempt that receives no observed response.

A reset can be associated with an absent listener, an explicit rejection policy, or another reset-generating condition.

The packet capture establishes the observed reset behavior, while Linux-side firewall and listener information establishes the documented root cause.

This exercise provides comparative evidence for the TCP service troubleshooting activities.

---

## Packet Analysis Techniques

The foundational exercises and supplementary Wireshark activities reinforced the following techniques:

- Inspection of the Packet List, Packet Details, and Packet Bytes panes.
- Capture filtering and display filtering.
- Live packet capture and offline PCAP analysis.
- Protocol-layer inspection.
- Ethernet frame analysis.
- Source and destination MAC address identification.
- IPv4 and IPv6 address identification.
- TCP source and destination port analysis.
- TCP flag interpretation.
- TCP sequence and acknowledgment analysis.
- Request and response correlation.
- DNS transaction identification.
- DNS record and response interpretation.
- TCP stream reconstruction using Follow TCP Stream.
- Response-time and packet-interval analysis.
- SSH protocol identification and negotiation analysis.
- Encrypted traffic interpretation.
- Packet capture and Linux log correlation.

### Capture Filters and Display Filters

Capture filters determine which traffic is collected during a packet capture.

Display filters determine which previously captured packets are shown during analysis.

Applying a display filter does not modify or remove packets from the original capture file.

Packet counts displayed after filtering must be distinguished from the complete packet-record count.

Packet interpretation should account for the capture interface, capture filter, display filter, capture duration, and available network visibility.

---

## Representative Wireshark Display Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `arp.opcode == 1` | Display ARP requests |
| `arp.opcode == 2` | Display ARP replies |
| `icmp` | Display IPv4 ICMP traffic |
| `icmp.type == 8` | Display ICMP Echo Requests |
| `icmp.type == 0` | Display ICMP Echo Replies |
| `dns` | Display decoded DNS traffic |
| `dns.qry.type == 1` | Identify DNS A record questions |
| `dns.qry.type == 28` | Identify DNS AAAA record questions |
| `udp.port == 53` | Display UDP traffic involving port 53 |
| `tcp` | Display TCP traffic |
| `tcp.port == 80` | Display TCP traffic involving port 80 |
| `tcp.port == 22` | Display TCP traffic involving port 22 |
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.flags.syn == 1` | Display TCP packets with the SYN flag set |
| `tcp.flags.reset == 1` | Display TCP reset packets |
| `tcp.analysis.retransmission` | Display packets identified as retransmissions |
| `http` | Display decoded HTTP traffic |
| `http.response.code == 200` | Display decoded HTTP 200 responses |
| `ssh` | Display decoded SSH traffic |

The following combined filter identifies TCP packets with the SYN flag set and the ACK flag unset:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

The following combined filter identifies IPv4 packets involving both private lab endpoints:

```text
ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

These filters are representative examples relevant to the documented foundational exercises.

Their inclusion does not establish that every filter was used during every capture.

Protocol-specific filters may exclude related transport-layer packets.

The individual foundational exercise documents provide more detailed filter examples and interpretations.

---

## Network Behavior Reference

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| TCP handshake followed by HTTP 200 OK | Successful TCP establishment and HTTP response |
| ARP request followed by a corresponding reply | Successful address resolution for the observed exchange |
| ICMP Echo Request followed by a matching Echo Reply | Successful ICMP reachability |
| DNS query followed by a successful response containing address records | Successful name resolution for the observed transaction |
| SSH negotiation followed by encrypted traffic | Established SSH protocol communication with protected session contents |
| Repeated TCP SYN packets without a captured response | Connection attempt receiving no observed response |
| TCP SYN followed by RST/ACK | Explicit TCP reset response |

The observed packet behavior identifies the communication pattern.

Additional Linux-side diagnostics may be necessary to establish the underlying root cause.

### TCP Timeout and Reset Comparison

| Characteristic | FND-006 — Timeout | FND-007 — Reset |
|---|---|---|
| Initial TCP SYN | Observed | Observed |
| SYN Retransmission | Observed | Not observed |
| SYN/ACK Response | Not observed | Not observed |
| RST Response | Not observed | Observed |
| Captured Packets | 2 | 2 |
| Documented Lab Condition | Firewall filtering | No listening service after firewall exception |
| Client Result | Connection timed out | Connection refused |

The two exercises demonstrate different TCP connection failure patterns.

An unanswered SYN may indicate filtering, packet loss, routing problems, an unavailable destination, or another condition preventing a response.

An explicit reset establishes that a reset response was observed but does not independently identify the exact reset-generating condition.

Firewall configuration, listening socket information, routing information, and other host-side diagnostics are used to establish the root cause.

---

## Packet Capture and Log Correlation

The SSH foundation exercise demonstrated how packet-level observations can be correlated with Linux authentication logs.

Connection timestamps, source IP addresses, and client TCP ports were used to associate the captured SSH connection with successful public-key authentication and session-opening events recorded on the destination server.

The correlation included:

- Source IPv4 address: `192.168.50.10`
- Destination IPv4 address: `192.168.50.20`
- Client TCP source port: `45868`
- SSH destination port: `22`
- Successful public-key authentication for the lab account.
- Successful session-opening event.

The captured SSH communication and associated authentication logs support different aspects of the verification.

| Evidence Source | Information Established |
|---|---|
| TCP packet capture | Transport-layer connection establishment |
| SSH packet analysis | Protocol identification, negotiation, and encrypted communication |
| Server authentication logs | Successful public-key authentication |
| Server session logs | Successful session establishment |

This demonstrates the importance of combining network evidence with host-level diagnostics when encrypted application traffic prevents direct inspection of session contents.

Successful SSH authentication is not inferred solely from the presence of encrypted packets.

---

## Representative Linux Diagnostic Utilities

| Utility | Diagnostic Purpose |
|---|---|
| `ip addr` | Inspect network interface addressing |
| `ip link` | Inspect interface state and MTU |
| `ip route` | Inspect IPv4 routing information |
| `ip neigh` | Inspect network neighbor information |
| `ping` | Test ICMP-based reachability |
| `nc` | Test TCP service connectivity |
| `ss` | Inspect network sockets and listening services |
| `curl` | Test HTTP communication |
| `resolvectl` | Inspect and test DNS resolution |
| `ssh` | Establish and troubleshoot SSH communication |
| `journalctl` | Examine system and authentication logs |
| `ufw` | Inspect and manage host-based firewall rules |
| `tcpdump` | Capture network traffic |

These utilities complement packet analysis by providing information about network configuration, service availability, firewall policy, authentication, and system state.

The table summarizes representative utilities rather than establishing that every utility was executed during every foundational exercise.

Detailed commands and observations are maintained in the individual exercise documents and Linux command reference.

---

## Verified Foundational PCAP Inventory

The foundational evidence collection consists of seven original PCAP files.

### Capture Statistics

| Exercise | Packet Records | Capture Duration | File Size |
|---|---:|---:|---:|
| FND-001 | 10 | 0.039714 s | 1,226 bytes |
| FND-002 | 2 | 0.000009 s | 158 bytes |
| FND-003 | 2 | 0.000045 s | 252 bytes |
| FND-004 | 8 | 190.003308 s | 1,144 bytes |
| FND-005 | 20 | 0.220442 s | 7,658 bytes |
| FND-006 | 2 | 1.012608 s | 204 bytes |
| FND-007 | 2 | 0.000043 s | 184 bytes |
| **Total** | **46** | — | **10,826 bytes** |

Capture duration represents the elapsed interval between the first and last packet timestamps within each supplied capture.

Capture duration does not necessarily represent application response time, complete session duration, or the total time spent performing the exercise.

File sizes include the applicable PCAP file header, packet-record headers, and captured packet data.

The packet counts describe the supplied evidence files rather than every packet generated during the original lab activities.

### Original PCAP Filenames

#### FND-001

`Foundation_01_HTTP_Success_Server01_Server02(2).pcap`

#### FND-002

`Foundation_02_ARP_Request_Reply_Server01_Server02(2).pcap`

#### FND-003

`Foundation_03_ICMP_Echo_Server01_Server02(2).pcap`

#### FND-004

`Foundation_04_DNS_A_AAAA_Server02_Resolver(2).pcap`

#### FND-005

`Foundation_05_SSH_Encrypted_Server01_Server02(2).pcap`

#### FND-006

`Foundation_06_TCP_Timeout_Server01_Server02(2).pcap`

#### FND-007

`Foundation_07_TCP_Reset_Server01_Server02(2).pcap`

The filenames identify the supplied original evidence files.

The upload suffixes are retained for accurate identification.

Historical capture filenames recorded in the original exercise documentation are distinguished from the subsequently supplied filenames.

Byte-for-byte equivalence between differently named historical captures and supplied files is not assumed without supporting verification.

---

## Evidence Verification

All seven supplied foundational PCAPs were inspected during subsequent portfolio verification.

The review included:

- Original file integrity verification.
- Packet-record count verification.
- Capture duration verification.
- Capture file-size verification.
- Network endpoint identification.
- Protocol and traffic direction analysis.
- ARP request and reply identification.
- ICMP request and reply correlation.
- DNS query and response analysis.
- TCP flag and connection-state analysis.
- HTTP request and response inspection.
- Visible SSH negotiation and encrypted traffic analysis.
- Comparison with the supporting foundational documentation.

All 46 packet records were accounted for.

The corrected master archive contains byte-identical copies of the seven supplied original foundational PCAPs.

The original packet capture files were preserved without modification.

The corrected foundational documentation was reconciled with the supplied packet evidence.

### Supporting Source Documentation

The foundational exercises are supported by the corrected versions of:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The foundational Wireshark document provides the primary reference for the seven exercises.

The Linux infrastructure and command reference documents provide supporting information regarding network configuration, service availability, diagnostic procedures, and applicable host-side evidence.

The corrected source documentation and original foundational PCAPs are available within the corrected master archive.

### Evidence Publication Status

| Evidence Component | Status |
|---|---|
| Foundational source documentation | Reviewed and corrected |
| Original foundational PCAPs | 7 of 7 verified |
| Packet-record inventory | 46 records verified |
| Capture durations | Verified |
| Original file integrity | Preserved |
| Individual exercise Markdown revisions | Delivered |
| Corrected master archive | Available |
| Supporting evidence placement | Pending |
| Final GitHub publication verification | Pending |

Technical evidence verification and public publication suitability are separate considerations.

Packet captures may contain network identifiers, application data, protocol information, or other environmental details.

Original captures remain unmodified and subject to appropriate public disclosure review.

Availability within the corrected master archive does not independently establish that the files have been published to GitHub.

No unverified packet capture download paths are provided.

---

## Troubleshooting Principles

### Network Connectivity

- Packet captures establish observed network behavior but do not always identify the underlying root cause.
- Successful ARP resolution does not independently establish application availability.
- Successful ICMP reachability does not guarantee TCP or UDP service availability.
- Successful TCP establishment does not guarantee successful application communication.
- A TCP timeout does not independently prove firewall filtering.
- A TCP reset differs from a silently unanswered connection attempt.
- A TCP reset does not independently establish that a destination port has no listening application.

### DNS and Application Communication

- DNS record types are independent of the IP version transporting the DNS message.
- Successful DNS resolution does not guarantee connectivity to the returned addresses.
- Successful DNS resolution does not guarantee application availability.
- HTTP response codes should be interpreted in conjunction with application behavior and relevant host-side evidence.

### SSH and Encrypted Communication

- Successful TCP connectivity does not establish successful SSH authentication.
- Successful SSH negotiation does not establish successful user authorization.
- Encrypted SSH traffic should be correlated with client diagnostics and server logs to verify authentication outcomes.
- Encrypted application traffic limits direct inspection of normal session contents.

### Packet Capture Interpretation

- Capture filters determine which packets are collected.
- Display filters change which captured packets are displayed without modifying the original capture.
- Filtered packet counts must be distinguished from complete capture counts.
- Capture duration is not necessarily equivalent to application response time.
- The absence of a packet within a capture does not establish that the packet could not have existed outside the capture scope.
- Packet-level observations should be correlated with Linux network configuration, service state, firewall policy, and system logs.
- Technical interpretation should remain within the scope of the available evidence.

---

## Relationship to Guided Troubleshooting

The foundational exercises establish packet-analysis reference patterns used throughout the six completed guided Linux and Wireshark troubleshooting tickets.

| Foundational Exercise | Troubleshooting Application |
|---|---|
| FND-001 — HTTP Success | Successful TCP and HTTP communication reference |
| FND-002 — ARP Request and Reply | Neighbor resolution and local connectivity troubleshooting |
| FND-003 — ICMP Echo Request and Reply | Basic network reachability verification |
| FND-004 — DNS A and AAAA Records | DNS resolution and resolver troubleshooting |
| FND-005 — SSH Encrypted Traffic | SSH negotiation and authentication troubleshooting |
| FND-006 — TCP Timeout | Unanswered TCP connection attempts and filtering analysis |
| FND-007 — TCP Reset | Explicit connection refusal and listener diagnostics |

The foundational TCP reset capture also provides comparative evidence for the guided TCP service-unreachable ticket.

It remains classified as a foundational capture and is not counted as an additional guided ticket PCAP.

The foundational exercises reinforce the ability to recognize normal and abnormal communication patterns before investigating more complex network and service failures.

See [Guided Troubleshooting Tickets](../guided-incidents/README.md) for the corresponding troubleshooting activities.

---

## Technical Skills Demonstrated

### Packet Analysis

- Wireshark packet inspection.
- tcpdump packet capture.
- Offline PCAP analysis.
- Capture and display filtering.
- Protocol-layer interpretation.
- MAC and IP address identification.
- TCP port and flag analysis.
- TCP handshake and termination analysis.
- TCP retransmission and reset interpretation.
- DNS transaction correlation.
- TCP stream reconstruction.
- Packet interval and response-time analysis.

### Network Diagnostics

- ARP address resolution analysis.
- ICMP reachability verification.
- IPv4 and IPv6 traffic interpretation.
- DNS A and AAAA record analysis.
- TCP service connectivity testing.
- Firewall filtering analysis.
- Listening service verification.
- Network and application-layer fault differentiation.

### Service and Authentication Analysis

- HTTP request and response inspection.
- HTTP status-code interpretation.
- SSH protocol identification.
- SSH negotiation analysis.
- Encrypted traffic interpretation.
- Linux authentication log correlation.
- Public-key authentication verification.

### Technical Documentation

- Packet capture inventory management.
- Evidence-based technical interpretation.
- Protocol behavior documentation.
- Network communication comparison.
- Packet capture and host-side evidence correlation.
- Identification of evidence limitations.
- Preservation of original technical evidence.

---

## Professional Relevance

The foundational exercises demonstrate practical packet-analysis and network diagnostic skills relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Network Support Technician.
- Linux Support Engineer.
- Technical Support Engineer.
- IT Infrastructure Support.

The exercises reinforce the ability to recognize expected network communication, identify abnormal packet behavior, correlate network observations with system evidence, and establish appropriate next troubleshooting steps.

These skills provide a foundation for structured incident assessment, root cause analysis, service restoration, and remediation verification.

---

## Completion Status

| Component | Status |
|---|---|
| Foundational packet-analysis exercises | 7 of 7 completed |
| Original foundational PCAPs | 7 of 7 verified |
| Verified packet records | 46 |
| Original PCAP file integrity | Preserved |
| Foundational source documentation review | Completed |
| Individual exercise Markdown reconciliation | Completed at revision stage |
| Supplementary live capture and filtering exercises | Completed |
| Supporting evidence publication | Pending |

All seven foundational packet-analysis exercises have been completed and documented, comprising 46 packet records across seven original foundational PCAPs.

Additional live capture and filtering exercises supplemented the foundational PCAP analysis.

The knowledge established through these exercises is applied throughout the six completed guided Linux and Wireshark troubleshooting tickets.

The seven foundational exercises are not classified as troubleshooting tickets.

The six independent Linux and Wireshark troubleshooting tickets remain deferred and are excluded from the completed activity count for this section.

---

## Lab Scope & Limitations

The foundational exercises were completed within a controlled Linux homelab using Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The exercises demonstrate practical packet analysis, protocol interpretation, network diagnostics, and correlation between packet captures and host-side evidence.

They are not represented as production incidents, professional employment experience, or independently completed troubleshooting tickets.

The original PCAP files represent specific captured traffic within defined capture intervals and network visibility.

They do not necessarily contain every packet or diagnostic action associated with the original exercises.

The seven supplied foundational PCAPs are distinguished from supplementary live capture and filtering activities.

Successful communication establishes the observed behavior of the captured exchange rather than comprehensive validation of network security, application availability, performance, or reliability.

The original packet captures remain unmodified.

Technical verification does not independently establish that every capture is suitable for unrestricted public disclosure.

Final supporting evidence placement and GitHub publication verification remain pending.

---

## Project Navigation

- [Main Project Overview](../../README.md)
- [Linux Networking & Services](../../01-linux-networking/README.md)
- [Linux & Wireshark Troubleshooting](../README.md)
- [Guided Troubleshooting Tickets](../guided-incidents/README.md)
