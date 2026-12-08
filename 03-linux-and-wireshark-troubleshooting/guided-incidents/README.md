# Guided Linux and Wireshark Troubleshooting

## Overview

This directory documents six completed guided troubleshooting tickets involving Linux networking, service availability, packet analysis, authentication, filesystem permissions, and routing.

Each ticket represents a controlled troubleshooting scenario performed within a virtualized Ubuntu Server environment.

The exercises combine Linux command-line diagnostics, Wireshark packet analysis, tcpdump captures, service inspection, firewall verification, and system log correlation to identify and resolve network and application-layer failures.

The troubleshooting activities emphasize systematic fault isolation, evidence-based root cause identification, targeted corrective actions, and post-remediation verification.

These guided exercises establish a structured troubleshooting methodology and build upon the seven completed foundational Wireshark packet-analysis exercises.

---

## Project Objectives

- Investigate controlled network and service failures.
- Verify relevant IP addressing and network interface configuration.
- Identify the affected communication layer and scope of the failure.
- Distinguish network connectivity from service availability.
- Analyze network traffic using tcpdump and Wireshark.
- Correlate packet captures with Linux diagnostic output.
- Inspect routing, neighbor, firewall, and service configurations.
- Troubleshoot DNS resolution and SSH authentication.
- Diagnose HTTP application and filesystem permission failures.
- Identify demonstrated root causes.
- Apply targeted corrective actions.
- Verify restored connectivity and application functionality.
- Document troubleshooting findings and supporting evidence.

---

## Lab Environment

### Virtual Infrastructure

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | Oracle VirtualBox |
| Virtual Machines | Ubuntu-Server01 and Ubuntu-Server02 |
| Private Connectivity | VirtualBox Internal Network |
| Internal Network Name | labnet |
| External Connectivity | VirtualBox NAT |
| Private Network Interface | enp0s8 |
| NAT Network Interface | enp0s3 |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |
| Host Firewall | UFW |
| Web Services | Nginx and Python HTTP Server |
| Remote Administration | OpenSSH |
| DNS Diagnostics | systemd-resolved and resolvectl |
| System Log Analysis | systemd journal and application logs |

### Private Network Addressing

| System | Private IPv4 Address |
|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` |
| Ubuntu-Server02 | `192.168.50.20/24` |

| Network Parameter | Configuration |
|---|---|
| Private IPv4 Subnet | `192.168.50.0/24` |
| Server02 NAT IPv4 Address | `10.0.2.15` |
| NAT Default Gateway | `10.0.2.2` |

The environment uses private network connectivity between the Ubuntu virtual machines and NAT connectivity for applicable external network access.

The addressing and gateway values reflect the documented lab configuration during the guided exercises.

The broader Linux infrastructure subsequently incorporated persistent private IPv6 addressing:

| System | Private IPv6 Address |
|---|---|
| Ubuntu-Server01 | `fd00:50::10/64` |
| Ubuntu-Server02 | `fd00:50::20/64` |

The IPv6 configuration represents a later infrastructure enhancement and is not presented as evidence that all six guided tickets were performed using both IP versions.

Individual tickets identify the relevant interfaces, addressing, services, and configuration conditions associated with each scenario.

See [Linux Networking & Services](../../01-linux-networking/README.md) for the underlying infrastructure configuration.

---

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux network and service troubleshooting |
| Oracle VirtualBox | Virtualized infrastructure and network isolation |
| Wireshark | Packet inspection and protocol analysis |
| tcpdump | Network traffic capture |
| UFW | Firewall inspection and controlled remediation |
| OpenSSH | Remote administration and authentication troubleshooting |
| Nginx | HTTP service and application troubleshooting |
| Python HTTP Server | Temporary service availability testing |
| systemd-resolved | DNS resolver management |
| systemd journal | System and service log analysis |
| Linux Filesystem Permissions | Resource access and directory traversal troubleshooting |

---

## Guided Troubleshooting Tickets

| Ticket | Scenario | Primary Troubleshooting Focus | Status |
|---|---|---|---|
| [INC-001](INC-001-tcp-service-unreachable.md) | TCP Service Unreachable | Firewall filtering and service listeners | Completed |
| [INC-002](INC-002-dns-resolution-failure.md) | DNS Resolution Failure | Incorrect resolver configuration | Completed |
| [INC-003](INC-003-ssh-authentication-failure.md) | SSH Public-Key Authentication Failure | Public-key authorization and authentication | Completed |
| [INC-004](INC-004-http-403-forbidden.md) | HTTP 403 Forbidden | Filesystem permissions and HTTP responses | Completed |
| [INC-005](INC-005-host-reachability-arp-failure.md) | Host Reachability and ARP Resolution Failure | Interface state and neighbor resolution | Completed |
| [INC-006](INC-006-incorrect-routing-path.md) | Incorrect Routing Path | Destination-specific routing and gateway selection | Completed |

All six tickets were completed as guided troubleshooting exercises within the controlled Linux homelab.

The completed ticket count excludes foundational packet-analysis exercises and deferred independent troubleshooting tickets.

---

## Documented Root Causes and Resolutions

| Ticket | Root Cause | Corrective Action |
|---|---|---|
| INC-001 | Firewall filtering and an absent TCP listener | Temporary source-specific firewall exception and HTTP listener |
| INC-002 | Incorrect, non-responsive DNS resolver | Restore resolver configuration and flush caches |
| INC-003 | Missing authorized_keys file | Restore the original authorization file |
| INC-004 | Restrictive web directory permissions | Change directory permissions from 700 to 755 |
| INC-005 | Server02 private network interface down | Restore enp0s8 operation |
| INC-006 | Incorrect destination-specific on-link route | Remove the incorrect host route |

The root causes were established through the documented controlled lab conditions and corresponding host-level troubleshooting observations.

Packet captures provide supporting network evidence but are not treated as independently sufficient to establish every root cause.

Temporary configuration changes and services were removed where applicable after controlled testing.

---

## Guided Ticket Summaries

### INC-001 — TCP Service Unreachable

**Reported issue:** Server01 could reach Server02 using ICMP but could not establish a TCP connection to port 8080.

**Investigation:**

- Verified basic IPv4 connectivity.
- Inspected the neighbor table and selected routing path.
- Captured TCP connection attempts on Server02.
- Identified unanswered TCP SYN packets.
- Inspected listening sockets.
- Examined the UFW firewall configuration.
- Distinguished firewall filtering from an absent service listener.

**Root cause:**

Two separate conditions affected TCP port 8080:

1. UFW's default incoming deny policy blocked the connection attempts because no applicable allow rule existed.
2. No application was listening on TCP port 8080.

After temporarily permitting the traffic, the client behavior changed from connection timeout to connection refusal.

The corresponding TCP reset behavior exposed the second condition.

**Corrective action:**

A temporary source-specific UFW exception was applied to permit Server01 to access TCP port 8080.

A temporary HTTP service was started on Server02 using:

```bash
python3 -m http.server 8080 --bind 192.168.50.20
```

**Verification:**

- Successful TCP connection testing using nc.
- Successful HTTP communication using curl.
- Completed TCP three-way handshake.
- HTTP GET request and HTTP 200 OK response.

The temporary HTTP service was stopped and the temporary firewall exception was removed after testing.

A final connection test returned to the expected timeout state, confirming restoration of the original lab conditions.

**Supporting packet evidence:**

- One supplied guided success PCAP containing 12 packets.
- Foundational TCP reset capture used as comparative evidence.
- Timeout and refusal stages documented in the original troubleshooting record.

Separate standalone guided timeout and refusal PCAPs were not supplied.

**Key troubleshooting takeaway:**

A timeout is a symptom rather than a confirmed root cause.

Firewall policy, service listener information, and packet behavior must be correlated to distinguish silent filtering from an explicit connection refusal.

A successful TCP connection should be followed by application-level verification.

**Security consideration:**

The original HTTP success capture contains an unencrypted directory listing, including administrative and SSH-related filenames.

The capture does not establish that the listed files were downloaded.

A dedicated test directory would reduce unnecessary information exposure during future temporary HTTP service testing.

The original capture remains unchanged and requires appropriate disclosure review before public release.

---

### INC-002 — DNS Resolution Failure

**Reported issue:** Server02 retained basic IP connectivity but could not resolve domain names.

**Investigation:**

- Verified relevant IP configuration and gateway connectivity.
- Distinguished IP reachability from hostname resolution.
- Inspected the active DNS resolver configuration.
- Captured DNS-related network traffic.
- Identified unanswered DNS queries directed toward the incorrect resolver.
- Compared failure and successful resolution behavior.

**Root cause:**

Server02 was configured to use the incorrect DNS resolver:

`203.0.113.53`

The observed queries did not receive successful DNS answers.

**Corrective action:**

Restored the applicable resolver configuration and flushed the resolver caches:

```bash
sudo resolvectl revert enp0s3
sudo resolvectl flush-caches
```

**Verification:**

- Restored DNS resolver functionality.
- Successful A record resolution.
- Successful AAAA record resolution.
- Corresponding DNS query and response traffic.

The successful capture contains DNS communication with resolver `8.8.8.8`.

**Supporting packet evidence:**

The failure capture contains 54 packets:

- 41 TCP SYN packets.
- 5 TCP RST/ACK packets.
- 8 unanswered UDP DNS queries.

The eight UDP DNS queries consist of four A record queries and four AAAA record queries.

No successful DNS answers are present in the failure capture.

The TCP reset packets are not DNS answers.

The success capture contains four packets representing two DNS queries and two corresponding responses.

**Key troubleshooting takeaway:**

Successful IP connectivity does not establish successful DNS resolution.

DNS display filtering can exclude related TCP connection attempts that do not contain decoded DNS messages.

The eight displayed DNS packets must be distinguished from the 54 total packets in the original failure capture.

Successful A and AAAA record resolution does not independently establish connectivity to the returned addresses.

---

### INC-003 — SSH Public-Key Authentication Failure

**Reported issue:** Server01 could communicate with Server02's SSH service but could not complete public-key authentication.

**Investigation:**

- Verified network connectivity.
- Confirmed SSH service availability.
- Examined verbose SSH client diagnostics.
- Reviewed server authentication logs.
- Inspected the user's SSH authorization files.
- Analyzed TCP establishment and SSH protocol negotiation.
- Distinguished network connectivity from authentication failure.

**Root cause:**

The labadmin account's `authorized_keys` file was missing from its expected location on Server02.

The missing authorization file prevented successful public-key authentication.

**Corrective action:**

Restored the original authorization file from its renamed troubleshooting copy:

```bash
mv ~/.ssh/authorized_keys.scenario03 ~/.ssh/authorized_keys
```

**Verification:**

- Successful SSH public-key authentication.
- Successful remote shell access.
- Remote hostname verification.
- Server authentication and session-opening log correlation.

**Supporting packet evidence:**

- Failure capture containing 26 packets.
- Success capture containing 472 packets.
- TCP three-way handshakes.
- SSH identification strings.
- Visible SSH key-exchange negotiation.
- Encrypted SSH communication.

The authentication outcomes are established through Linux-side diagnostics and successful remote session evidence.

Encrypted SSH packets alone do not establish whether authentication succeeded or failed.

**Key troubleshooting takeaway:**

Successful TCP connectivity and SSH protocol negotiation do not guarantee successful user authentication.

Encrypted application traffic should be correlated with client diagnostics, server logs, and authorization configuration.

Missing optional SSH client files should not be identified as the root cause without supporting evidence.

---

### INC-004 — HTTP 403 Forbidden

**Reported issue:** Server02's Nginx service was reachable, but requests for the scenario04 web resource returned HTTP 403 Forbidden.

**Investigation:**

- Verified network connectivity and TCP port 80 availability.
- Examined the HTTP response.
- Inspected Nginx error logs.
- Identified a filesystem permission error.
- Inspected directory ownership and permissions.
- Examined pathname traversal permissions using Linux diagnostic utilities.
- Correlated the application response with the host-side permission restriction.

**Root cause:**

The scenario04 web directory was owned by root and configured with permissions of 700.

These permissions prevented the Nginx worker process from traversing the directory and accessing the requested resource.

**Corrective action:**

Changed the directory permissions from 700 to 755:

```bash
sudo chmod 755 /var/www/html/scenario04
```

The directory permission change permitted the required traversal and access while retaining owner-only write permission.

**Verification:**

- Successful local HTTP testing from Server02.
- Successful remote HTTP testing from Server01.
- HTTP 200 OK response.
- Expected web resource content returned.

**Supporting packet evidence:**

| Capture Condition | HTTP Response | Packets |
|---|---|---:|
| Before remediation | 403 Forbidden | 10 |
| After remediation | 200 OK | 10 |

Both original PCAP files are available and verified.

The failure and success captures document the same requested web resource and the corresponding HTTP response change.

**Key troubleshooting takeaway:**

Successful network connectivity and TCP establishment do not guarantee access to an application resource.

HTTP status codes should be correlated with application logs and relevant host-side configuration.

A targeted permission correction can resolve an application-layer failure without unnecessary network or firewall changes.

---

### INC-005 — Host Reachability and ARP Resolution Failure

**Reported issue:** Server01 could not reach Server02 across the private IPv4 network.

**Investigation:**

- Verified relevant IP configuration.
- Inspected the selected routing path.
- Confirmed that Server01 retained the expected route to Server02.
- Examined the Linux neighbor table.
- Identified failed ARP resolution.
- Captured unanswered ARP requests.
- Inspected Server02's private network interface state.

**Root cause:**

Server02's private network interface, enp0s8, was down.

This prevented successful ARP resolution and normal IPv4 communication across the private network.

**Corrective action:**

Restored Server02's private network interface:

```bash
sudo ip link set enp0s8 up
```

**Verification:**

- Successful ARP address resolution.
- Successful IPv4 ICMP communication.
- Restored private network reachability.

**Supporting packet evidence:**

The failure capture contains three unanswered ARP requests.

The success capture contains eight packets:

- Two ARP requests.
- Two ARP replies.
- Two ICMP Echo Requests.
- Two ICMP Echo Replies.

The packet captures establish the observed neighbor resolution failure and subsequent successful ARP and ICMP communication.

The interface-down condition and restoration command are established by the associated Linux troubleshooting documentation.

The interface restoration command is not directly pictured in Portfolio Screenshot #15.

**Key troubleshooting takeaway:**

A valid routing entry does not guarantee successful packet delivery.

When same-subnet communication fails, interface state and neighbor resolution should be examined before assuming a higher-layer service problem.

Unanswered ARP requests demonstrate a resolution failure but do not independently establish that the destination interface is administratively down.

---

### INC-006 — Incorrect Routing Path

**Reported issue:** Server02 could communicate with Server01 but could not reach the external IPv4 destination `1.1.1.1`.

**Investigation:**

- Verified relevant network interface configuration.
- Compared private and external connectivity.
- Inspected destination-specific route selection.
- Identified an incorrect on-link routing entry.
- Examined ARP requests directed toward the remote IPv4 destination.
- Distinguished direct destination resolution from next-hop gateway resolution.

**Root cause:**

An incorrect destination-specific route caused Server02 to treat `1.1.1.1` as directly reachable through its private enp0s8 interface.

The incorrect route caused Server02 to attempt ARP resolution for the remote destination instead of forwarding traffic through its NAT gateway.

**Corrective action:**

Removed the incorrect host route:

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

**Verification:**

The corrected route selected:

- Destination: `1.1.1.1`
- Next-hop gateway: `10.0.2.2`
- Outgoing interface: enp0s3
- Source IPv4 address: `10.0.2.15`

Successful external IPv4 ICMP communication was restored.

**Supporting packet evidence:**

The failure capture contains three unanswered ARP requests targeting `1.1.1.1`.

The success capture contains six packets:

- One ARP request for the NAT gateway.
- One corresponding ARP reply.
- Two ICMP Echo Requests.
- Two ICMP Echo Replies.

The successful capture establishes gateway address resolution and successful ICMP communication with the tested external destination.

The route removal command is documented in the troubleshooting record but is not directly pictured in Portfolio Screenshot #17.

**Key troubleshooting takeaway:**

For a remote IPv4 destination reached through a gateway, the host resolves the selected next-hop gateway's MAC address rather than the remote destination's MAC address.

Destination-specific route inspection helps identify the actual path selected by Linux.

Successful external ICMP communication does not independently establish DNS resolution, HTTP availability, or the complete end-to-end forwarding path.

---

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

The methodology emphasizes identifying the demonstrated root cause rather than treating an observed symptom as a confirmed diagnosis.

---

## Troubleshooting Coverage

### Network Connectivity

- IPv4 addressing and interface configuration.
- Network interface operational state.
- Local and external network reachability.
- ARP request and reply behavior.
- Linux neighbor table inspection.
- ICMP Echo Requests and Echo Replies.
- Routing table inspection.
- Destination-specific route selection.
- Default gateway and next-hop verification.

### Transport-Layer Troubleshooting

- TCP connection establishment.
- TCP three-way handshake analysis.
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

---

## Representative Diagnostic Commands

| Command | Diagnostic Purpose |
|---|---|
| `ip addr` | Inspect network interface addressing |
| `ip link` | Inspect network interface state |
| `ip route` | Inspect IPv4 routing information |
| `ip route get` | Identify the selected destination-specific route |
| `ip neigh` | Inspect neighbor resolution state |
| `ping` | Test ICMP-based network reachability |
| `nc -zv` | Test TCP connection establishment |
| `ss -lntp` | Inspect listening TCP sockets and processes |
| `curl` | Test HTTP communication |
| `resolvectl status` | Inspect DNS resolver configuration |
| `resolvectl query` | Test DNS resolution |
| `ssh -v` | Examine verbose SSH client diagnostics |
| `journalctl` | Examine system and service logs |
| `systemctl status` | Inspect service or socket state |
| `ufw status verbose` | Inspect firewall configuration |
| `ls -l` | Inspect file ownership and permissions |
| `namei -l` | Examine permissions along a filesystem path |
| `tcpdump` | Capture relevant network traffic |

These commands represent diagnostic utilities relevant to the documented troubleshooting activities.

Commands requiring additional parameters must be completed using the applicable interface, service, destination, or filesystem path.

Their inclusion does not establish that every command was executed during every ticket.

The individual troubleshooting documents identify the applicable commands, observations, and verification results.

---

## Packet Analysis and Host-Level Correlation

The guided tickets combine packet-level observations with host-level evidence to distinguish network failures from transport-layer, authentication, and application-layer failures.

| Observed Packet Behavior | Complementary Host-Level Evidence |
|---|---|
| Unanswered TCP SYN packets | Firewall policy, routing, and listener inspection |
| TCP RST/ACK response | Destination listener state and firewall configuration |
| Unanswered DNS queries | DNS resolver configuration and connectivity tests |
| Encrypted SSH communication | Verbose client output and server authentication logs |
| HTTP 403 Forbidden response | Nginx error logs and filesystem permissions |
| Unanswered ARP requests | Interface state and neighbor table inspection |
| ARP requests for an unexpected remote IPv4 address | Routing table and selected network path |

Packet-level observations are interpreted within the context of the documented lab environment.

An unanswered TCP SYN does not independently prove firewall filtering.

A TCP reset does not independently establish the absence of a listening application.

Encrypted SSH traffic does not independently establish successful user authentication.

An HTTP 403 response does not independently establish the specific access-control or filesystem condition responsible for the failure.

Correlating packet captures with host-level diagnostics provides stronger support for troubleshooting conclusions and corrective actions.

---

## Representative Wireshark Display Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `arp.opcode == 1` | Display ARP requests |
| `arp.opcode == 2` | Display ARP replies |
| `icmp` | Display IPv4 ICMP traffic |
| `icmp.type == 8` | Display IPv4 Echo Requests |
| `icmp.type == 0` | Display IPv4 Echo Replies |
| `dns` | Display decoded DNS traffic |
| `dns.qry.type == 1` | Identify DNS A record questions |
| `dns.qry.type == 28` | Identify DNS AAAA record questions |
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.port == 22` | Display TCP traffic involving port 22 |
| `tcp.port == 80` | Display TCP traffic involving port 80 |
| `tcp.flags.syn == 1` | Display TCP packets with the SYN flag set |
| `tcp.flags.reset == 1` | Display TCP reset packets |
| `tcp.analysis.retransmission` | Display packets identified as retransmissions |
| `http` | Display decoded HTTP traffic |
| `http.response.code == 403` | Display decoded HTTP 403 responses |
| `http.response.code == 200` | Display decoded HTTP 200 responses |
| `ssh` | Display decoded SSH traffic |

These filters are representative examples relevant to the documented troubleshooting scenarios.

Their inclusion does not establish that every filter was used during every ticket.

Display filtering changes which captured packets are shown without modifying the original PCAP.

Protocol-specific filters may exclude related transport-layer packets.

Filtered packet counts must be distinguished from the total packet records contained in the original capture.

---

## Packet Capture Inventory

The supplied guided troubleshooting evidence consists of 11 original PCAP files associated with the six completed guided tickets.

### Verified Capture Statistics

| Ticket | Condition | Packets | Capture Duration |
|---|---|---:|---:|
| INC-001 | Success | 12 | 0.002635 s |
| INC-002 | Failure | 54 | 77.526442 s |
| INC-002 | Success | 4 | 0.083857 s |
| INC-003 | Failure | 26 | 0.233907 s |
| INC-003 | Success | 472 | 8.446917 s |
| INC-004 | Failure | 10 | 0.005322 s |
| INC-004 | Success | 10 | 0.005297 s |
| INC-005 | Failure | 3 | 2.087242 s |
| INC-005 | Success | 8 | 5.277398 s |
| INC-006 | Failure | 3 | 2.044958 s |
| INC-006 | Success | 6 | 1.051651 s |
| **Total** | **11 captures** | **608** | — |

Capture duration represents the elapsed interval between the first and last packet timestamps within each supplied capture.

Capture duration does not necessarily represent application response time, complete session duration, or the total time spent troubleshooting the incident.

### Failure and Success Capture Summary

| Ticket | Failure Packets | Success Packets | Total |
|---|---:|---:|---:|
| INC-001 | Not supplied | 12 | 12 |
| INC-002 | 54 | 4 | 58 |
| INC-003 | 26 | 472 | 498 |
| INC-004 | 10 | 10 | 20 |
| INC-005 | 3 | 8 | 11 |
| INC-006 | 3 | 6 | 9 |
| **Total** | **96** | **512** | **608** |

| Capture Category | PCAP Files | Packet Records |
|---|---:|---:|
| Failure captures | 5 | 96 |
| Success captures | 6 | 512 |
| **Total** | **11** | **608** |

INC-001 contains one supplied guided success capture.

The remaining five guided tickets contain separate failure and success captures.

The foundational TCP reset capture provides comparative evidence for INC-001 but is not counted as an additional guided PCAP.

### Original PCAP Filenames

#### INC-001 — TCP Service Unreachable

Success:

`Scenario_01_TCP_HTTP_Success(1).pcap`

#### INC-002 — DNS Resolution Failure

Failure:

`Scenario_02_DNS_Resolution_Failure(1).pcap`

Success:

`Scenario_02_DNS_Resolution_Success(1).pcap`

#### INC-003 — SSH Public-Key Authentication Failure

Failure:

`Scenario_03_SSH_Authentication_Failure(1).pcap`

Success:

`Scenario_03_SSH_Authentication_Success(1).pcap`

#### INC-004 — HTTP 403 Forbidden

Failure:

`Scenario_04_HTTP_403_Forbidden_Failure(1).pcap`

Success:

`Scenario_04_HTTP_200_OK_Success.pcap`

#### INC-005 — Host Reachability and ARP Resolution Failure

Failure:

`Scenario_05_Host_Reachability_Failure(1).pcap`

Success:

`Scenario_05_Host_Reachability_Success(1).pcap`

#### INC-006 — Incorrect Routing Path

Failure:

`Scenario_06_Routing_Path_Failure(1).pcap`

Success:

`Scenario_06_Routing_Path_Success(1).pcap`

The filenames identify the supplied original evidence files.

Upload suffixes are retained for accurate identification.

Historical capture filenames recorded in the original troubleshooting documentation are distinguished from the subsequently supplied PCAP filenames.

Byte-for-byte equivalence between differently named historical captures and supplied files is not assumed without supporting verification.

---

## Packet Capture Verification

All 11 supplied guided PCAPs were inspected during subsequent portfolio verification.

The review included:

- Original file integrity verification.
- Packet-record count verification.
- Capture duration verification.
- Network endpoint identification.
- Protocol and traffic direction analysis.
- TCP connection establishment and termination analysis.
- TCP retransmission and reset interpretation.
- ARP request and reply identification.
- ICMP request and reply correlation.
- DNS query and response analysis.
- HTTP request and response inspection.
- Visible SSH negotiation and encrypted traffic analysis.
- Comparison with the supporting troubleshooting documentation.

All 608 packet records were accounted for.

The corrected master archive contains byte-identical copies of the 11 supplied original guided PCAP files.

The original packet captures were preserved without modification.

### Combined Linux and Wireshark Evidence Inventory

| Evidence Category | PCAP Files | Packet Records |
|---|---:|---:|
| Foundational exercises | 7 | 46 |
| Guided troubleshooting tickets | 11 | 608 |
| **Total** | **18** | **654** |

The foundational and guided captures are classified separately to prevent duplicate evidence counting.

See [Foundational Wireshark Exercises](../foundational-exercises/README.md) for the foundational capture inventory.

---

## Evidence Limitations

Not every documented troubleshooting stage has a corresponding standalone saved PCAP file.

### INC-001

The timeout and connection refusal stages are documented in the original troubleshooting record.

The supplied standalone guided PCAP represents successful TCP and HTTP communication.

The foundational TCP reset capture provides comparative evidence for connection-refusal behavior.

### INC-002

The DNS-filtered failure evidence displays eight UDP DNS queries.

The complete failure capture contains 54 packets, including additional TCP SYN and RST/ACK traffic.

The apparent source address of a reset packet does not independently establish which device generated the reset.

### INC-003

Authentication outcomes are established through host-level evidence rather than direct inspection of encrypted SSH authentication messages.

Successful TCP and SSH negotiation are not treated as proof of successful authentication.

### INC-004

Both the HTTP 403 Forbidden failure capture and HTTP 200 OK success capture are available and verified.

The packet captures establish the observed HTTP response change.

The Nginx error logs and Linux permission diagnostics establish the underlying cause and documented remediation.

### INC-005

The packet captures establish failed ARP resolution followed by successful ARP and ICMP communication.

The interface-down condition and restoration command are established by the Linux troubleshooting documentation.

### INC-006

The packet captures establish inappropriate direct ARP resolution followed by successful gateway resolution and external ICMP communication.

The incorrect routing entry and its removal are established by the Linux troubleshooting documentation.

Individual ticket documentation distinguishes observations supported by the supplied PCAPs from observations recorded in the original lab documentation.

Supplementary packet analysis is identified separately from actions performed during the original guided exercises.

---

## Portfolio Evidence

The original guided troubleshooting exercises include 19 numbered portfolio screenshot entries.

| Ticket | Screenshot Numbers | Documented Evidence Coverage |
|---|---|---|
| INC-001 | #1–2 | Comparative TCP reset and successful HTTP communication |
| INC-002 | #3–4 | DNS resolution failure and restored DNS communication |
| INC-003 | #5–8 | SSH authentication failure, successful access, and packet captures |
| INC-004 | #9–12 | Nginx error logs, permission correction, HTTP 403, and HTTP 200 verification |
| INC-005 | #13–15 | Host reachability failure, unanswered ARP requests, and restored connectivity |
| INC-006 | #16–19 | Incorrect routing, corrected route selection, and packet captures |

| Ticket | Numbered Evidence Entries |
|---|---:|
| INC-001 | 2 |
| INC-002 | 2 |
| INC-003 | 4 |
| INC-004 | 4 |
| INC-005 | 3 |
| INC-006 | 4 |
| **Total** | **19** |

The original screenshot numbering is preserved for consistency with the corresponding troubleshooting documentation.

A numbered evidence entry may contain multiple observations or screenshot panels.

The numbered entry count is not necessarily the total number of individual image files.

### Screenshot Evidence Attribution

The corrected portfolio evidence documentation distinguishes directly observed evidence from documented troubleshooting actions and technical interpretation.

| Screenshot | Verified Evidence Attribution |
|---|---|
| #1 | Foundational TCP reset capture used as comparative evidence |
| #2 | Successful TCP and HTTP communication |
| #3 | DNS-filtered failure traffic |
| #4 | Successful DNS query and response traffic |
| #5 | Verbose SSH authentication failure diagnostics |
| #6 | Successful remote SSH session and hostname verification |
| #7–8 | SSH negotiation and encrypted communication |
| #9 | Nginx filesystem permission error |
| #10 | Directory permission correction and local HTTP verification |
| #11 | Remote HTTP 403 Forbidden response |
| #12 | Remote HTTP 200 OK response |
| #13 | Host reachability failure and failed neighbor state |
| #14 | Unanswered ARP requests |
| #15 | Restored ARP and ICMP communication |
| #16 | External reachability failure with successful local connectivity |
| #17 | Corrected selected route and successful external connectivity |
| #18 | Incorrect direct ARP resolution for a remote destination |
| #19 | Gateway ARP resolution and successful external ICMP communication |

### Important Evidence Distinctions

- Screenshot #1 is comparative foundational evidence rather than a separate guided failure PCAP.
- Screenshot #3 displays DNS-filtered traffic rather than every packet in the original failure capture.
- Screenshots #7 and #8 require host-side evidence to establish SSH authentication outcomes.
- Screenshot #10 documents local HTTP verification from Server02.
- Screenshot #12 documents successful remote HTTP verification from Server01.
- Screenshot #15 documents successful ARP and ICMP communication but does not directly show the interface restoration command.
- Screenshot #17 documents corrected route selection and successful connectivity but does not directly show the route removal command.

Detailed screenshot interpretations are maintained in the individual troubleshooting tickets and corrected portfolio evidence document.

The screenshot descriptions have undergone corrective review.

Final supporting evidence placement and GitHub publication verification remain pending.

---

## Supporting Source Documentation

The guided troubleshooting tickets are supported by the corrected versions of:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`
- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The guided troubleshooting document provides the primary record of the six investigations.

The portfolio evidence document provides the numbered screenshot descriptions and associated technical interpretations.

The foundational Wireshark document provides reference packet-analysis exercises and comparative evidence.

The Linux infrastructure and command reference documents provide supporting network configuration, service administration, and diagnostic context.

The corrected source documentation and original PCAP files are available within the corrected master archive.

### Evidence Publication Status

| Evidence Component | Status |
|---|---|
| Guided troubleshooting documentation | Reviewed and corrected |
| Portfolio screenshot descriptions | Reviewed and corrected |
| Original screenshot numbering | Preserved |
| Original guided PCAP verification | 11 of 11 verified |
| Guided packet-record inventory | 608 records verified |
| Original PCAP file integrity | Preserved |
| Individual ticket Markdown revisions | Delivered |
| Corrected master archive | Available |
| Final supporting evidence placement | Pending |
| Final GitHub publication verification | Pending |

Technical evidence verification and public publication suitability are separate considerations.

Packet captures may contain unencrypted application data, internal filenames, network identifiers, or other environmental information.

Original packet captures remain unmodified and subject to appropriate public disclosure review.

The INC-001 HTTP success capture requires particular consideration because it contains an unencrypted directory listing.

Availability within the corrected master archive does not independently establish that the supporting files have been published to GitHub.

No unverified screenshot or packet capture download paths are provided.

---

## Ticket Documentation Structure

Individual guided troubleshooting tickets document the following elements where applicable:

- Reported issue and symptoms.
- Lab environment.
- Affected service or communication path.
- Initial connectivity and configuration verification.
- Investigation and diagnostic commands.
- Packet analysis.
- Supporting host-level evidence.
- Root cause identification.
- Corrective action.
- Post-remediation verification.
- Applicable lab cleanup.
- Troubleshooting findings and lessons learned.
- Alternative diagnostic approaches.
- Escalation considerations.
- Technical skills demonstrated.
- Associated portfolio evidence.
- Evidence scope and limitations.

The documentation emphasizes reproducible technical explanations, accurate evidence attribution, and clear separation between observed results and supplementary analysis.

---

## Guided vs. Independent Troubleshooting

The six tickets documented in this directory were completed as guided troubleshooting exercises.

They establish practical experience with structured diagnostic procedures, controlled fault conditions, packet interpretation, corrective actions, and technical documentation.

The independent troubleshooting phase is maintained separately to distinguish guided learning from independent problem-solving.

| Activity Category | Completed | Deferred |
|---|---:|---:|
| Foundational packet-analysis exercises | 7 | 0 |
| Guided Linux and Wireshark tickets | 6 | 0 |
| Independent Linux and Wireshark tickets | 0 | 6 |

The six independent Linux and Wireshark troubleshooting tickets remain deferred.

They will be documented separately when the independent troubleshooting phase resumes.

The foundational exercises are not classified as troubleshooting tickets.

The six completed guided tickets are not represented as independently completed investigations or professional production incidents.

---

## Skills Demonstrated

### Network Troubleshooting

- Structured network fault isolation.
- IP addressing and interface verification.
- Network connectivity testing.
- Routing table inspection.
- Destination-specific route analysis.
- Next-hop gateway verification.
- ARP and neighbor resolution diagnostics.
- ICMP reachability analysis.
- TCP service connectivity testing.
- Firewall filtering analysis.

### Packet Analysis

- Wireshark packet inspection.
- tcpdump network traffic capture.
- Offline PCAP analysis.
- Capture and display filtering.
- TCP/IP protocol analysis.
- TCP handshake, retransmission, and reset interpretation.
- DNS transaction analysis.
- HTTP request and response inspection.
- SSH protocol negotiation analysis.
- Encrypted traffic interpretation.
- Failure and success capture comparison.

### Linux Service Troubleshooting

- Listening socket verification.
- Host-based firewall inspection.
- DNS resolver troubleshooting.
- SSH public-key authentication troubleshooting.
- Linux authentication log correlation.
- Nginx error log analysis.
- HTTP application-layer troubleshooting.
- Filesystem ownership and permission analysis.
- Directory traversal permission troubleshooting.
- Service recovery verification.

### Technical Documentation

- Structured troubleshooting ticket documentation.
- Initial issue assessment.
- Diagnostic command selection.
- Evidence-based root cause identification.
- Corrective action documentation.
- Post-remediation verification.
- Packet capture and host-side evidence correlation.
- Evidence inventory management.
- Identification of technical evidence limitations.
- Preservation of original technical evidence.

---

## Professional Relevance

These guided troubleshooting activities demonstrate practical skills relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Network Support Technician.
- Linux Support Engineer.
- Technical Support Engineer.
- Application Support Analyst.
- IT Infrastructure Support.

The exercises reinforce the ability to investigate network and service failures, identify the affected communication layer, interpret packet behavior, correlate system evidence, implement targeted corrective actions, and verify restored functionality.

The troubleshooting methodology emphasizes evidence-based investigation rather than assumptions based on isolated symptoms.

---

## Project Status

| Component | Status |
|---|---|
| Guided troubleshooting tickets | 6 of 6 completed |
| Original troubleshooting documentation | Completed |
| Foundational Wireshark exercises | 7 of 7 completed |
| Independent Linux and Wireshark tickets | 6 deferred |
| Original guided PCAP files | 11 of 11 verified |
| Guided packet records | 608 verified |
| Combined foundational and guided PCAPs | 18 verified |
| Combined packet records | 654 verified |
| Original portfolio screenshot entries | 19 |
| Corrected source documentation review | Completed |
| Screenshot evidence description review | Completed |
| Individual ticket Markdown reconciliation | Completed at revision stage |
| Original PCAP file integrity | Preserved |
| Corrected master archive | Available |
| Supporting evidence publication | Pending |
| Final repository reconciliation | In progress |

All six guided Linux and Wireshark troubleshooting tickets have been completed and documented.

The guided phase is supported by 11 original PCAP files containing 608 packet records and 19 numbered portfolio screenshot entries.

The six independent troubleshooting tickets remain deferred and are excluded from the completed-ticket count.

Final supporting evidence placement and GitHub publication verification remain pending.

---

## Lab Scope & Limitations

The guided troubleshooting tickets were completed within a controlled Linux homelab using Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The Linux virtual machines and Cisco Packet Tracer infrastructure operate as separate lab environments.

The project demonstrates practical network troubleshooting, packet analysis, service diagnostics, authentication troubleshooting, configuration remediation, and technical documentation.

The completed tickets are not represented as production incidents, professional employment experience, or independently completed troubleshooting exercises.

The supplied packet captures represent specific observed traffic within defined capture intervals and network visibility.

They do not necessarily contain every packet or diagnostic action associated with the original troubleshooting activities.

Packet-level observations are correlated with Linux-side diagnostics to establish the documented root causes.

Successful packet communication establishes the observed behavior of the captured exchange rather than comprehensive validation of network security, performance, reliability, or application availability.

The original PCAP files remain unmodified.

Technical verification does not independently establish that every capture is suitable for unrestricted public disclosure.

The corrected source documentation and screenshot descriptions have undergone technical review.

Final supporting evidence placement and GitHub publication verification remain pending.

---

## Related Documentation

- [Main Project Overview](../../README.md)
- [Linux Networking & Services](../../01-linux-networking/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
