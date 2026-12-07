# FND-006 — TCP Timeout

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand:

- TCP connection establishment failures.
- Unanswered TCP SYN packets.
- TCP SYN retransmission behavior.
- Connection timeout symptoms.
- Silent firewall filtering.
- Differences between connection timeouts and explicit connection refusals.
- Packet and host-level evidence correlation.
- Wireshark display filtering.

Establish a packet-level reference for diagnosing TCP connection attempts that receive no corresponding response.

This exercise is part of the completed Wireshark foundational packet analysis activities.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Source Device | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Destination Device | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Destination TCP Port | 8080 |
| Internal Network | labnet |
| Traffic Generation Utility | Netcat (nc) |
| Host Firewall | UFW |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

---

## Controlled Lab Conditions

At the time of the test, Server02's UFW configuration did not allow the attempted inbound TCP connection to port 8080.

The controlled exercise demonstrated the packet behavior associated with a silently dropped TCP connection attempt.

The original Foundation documentation identifies UFW filtering as the cause of the observed timeout.

The Linux Primary Lab Document additionally establishes that no application was listening on TCP port 8080 during the controlled timeout and reset comparison.

### Documented Listener Verification

The following command was used on Server02 during the controlled comparison:

```bash
sudo ss -lntp | grep ':8080'
```

No service was listening on TCP port 8080.

### Command Interpretation

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `ss` | Inspect socket information |
| `-l` | Display listening sockets |
| `-n` | Display numerical addresses and port numbers |
| `-t` | Display TCP sockets |
| `-p` | Display associated process information when available |
| `grep ':8080'` | Filter output containing the specified text |

A more precise supplementary socket filter is:

```bash
sudo ss -lntp 'sport = :8080'
```

This directly selects listening TCP sockets associated with local port 8080.

The precise socket filter is included as a supplementary diagnostic reference rather than a command confirmed to have been executed during the original exercise.

The documented firewall and listener conditions provide important host-level context because unanswered TCP SYN packets alone cannot establish the exact cause of a connection timeout.

---

## Traffic Generation

The following command was executed on Server01:

```bash
nc -zv 192.168.50.20 8080
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `nc` | Execute the Netcat network utility |
| `-z` | Test connection availability without exchanging application data |
| `-v` | Enable verbose output |
| `192.168.50.20` | Specify Server02 as the destination |
| `8080` | Specify the destination TCP port |

Server01 eventually reported:

```text
Connection timed out
```

The connection attempt did not successfully establish a TCP connection with Server02.

---

## Capture Details

| Attribute | Documented Value |
|---|---|
| Historical Capture Filename | 06-tcp-timeout-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_06_TCP_Timeout_Server01_Server02.pcap |
| Packets Captured | 2 |
| Capture Duration | 1.013 seconds |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Destination TCP Port | 8080 |
| SYN Packets Without ACK | 2 |
| SYN/ACK Packets | 0 |
| RST Packets | 0 |
| Observed Behavior | Initial SYN followed by SYN retransmission |

The original Foundation capture inventory confirms that both captured packets were TCP packets directed toward destination port 8080.

Both server IPv4 addresses appeared in the two captured packets.

The exact capture command and capture interface are not established by the exercise-specific Foundation documentation.

---

## Packet Analysis

### Complete Captured TCP Packet Sequence

| Packet | Source | Destination | Observed TCP Behavior |
|---|---|---|---|
| 1 | Server01 | Server02:8080 | Initial SYN |
| 2 | Server01 | Server02:8080 | SYN retransmission |

Both captured packets travel from Server01 to Server02.

No reverse-direction TCP response appears within the documented capture.

### Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:8080

    SYN -------------------------->

          No response captured

    SYN retransmission ----------->

          Capture ends
```

The packet sequence demonstrates the network symptom associated with the documented connection timeout.

---

## Initial TCP SYN — Packet 1

Server01 initiates a TCP connection attempt toward Server02 on destination TCP port 8080.

### Documented Packet Fields

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Transport Protocol | TCP |
| Destination TCP Port | 8080 |
| SYN Flag | Set |
| ACK Flag | Not set |
| RST Flag | Not set |

The SYN flag indicates an attempt to initiate a TCP connection.

Under normal successful connection establishment, the destination responds with a SYN/ACK.

No corresponding SYN/ACK or RST appears within the documented capture.

---

## TCP SYN Retransmission — Packet 2

Approximately one second after the initial SYN, Server01 sends another SYN toward Server02.

The original Foundation documentation identifies this packet as a SYN retransmission.

### Documented Packet Fields

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Transport Protocol | TCP |
| Destination TCP Port | 8080 |
| SYN Flag | Set |
| ACK Flag | Not set |
| RST Flag | Not set |
| Observed Behavior | SYN retransmission |

The retransmission indicates that the initiating TCP endpoint continued attempting connection establishment.

No corresponding response from Server02 appears within the saved two-packet capture.

---

## TCP Retransmission Analysis

TCP uses retransmission mechanisms to recover from missing acknowledgments and other conditions affecting reliable communication.

During connection establishment, a client may retransmit its initial SYN when the expected response is not received.

### Initial SYN vs. SYN Retransmission

| Attribute | Initial SYN | SYN Retransmission |
|---|---|---|
| Source IPv4 Address | 192.168.50.10 | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 | 192.168.50.20 |
| Destination TCP Port | 8080 | 8080 |
| SYN Flag | Set | Set |
| ACK Flag | Not set | Not set |
| RST Flag | Not set | Not set |
| Purpose | Initiate connection | Retry connection establishment |

A retransmitted SYN normally belongs to the same connection attempt and retains the original initial TCP sequence number.

Source and destination ports, endpoint addresses, sequence numbers, and packet timing can help distinguish retransmissions from separate connection attempts.

These characteristics describe standard TCP retransmission analysis.

The exact client source port and raw sequence numbers are not established by the original Foundation documentation.

### Wireshark Retransmission Classification

Wireshark can identify suspected TCP retransmissions using:

```text
tcp.analysis.retransmission
```

This field is generated by Wireshark's TCP analysis engine.

It is not a flag contained within the TCP header.

Retransmission classification can depend on:

- Capture completeness.
- Packet ordering.
- Connection context.
- TCP sequence information.
- Wireshark analysis settings.

The original Foundation documentation identifies the second captured packet as a SYN retransmission.

---

## TCP Header and Option Interpretation

TCP SYN packets contain information used during connection establishment.

### Relevant TCP Header Fields

| Field | Purpose |
|---|---|
| Source Port | Identifies the initiating transport endpoint |
| Destination Port | Identifies the requested destination transport endpoint |
| Sequence Number | Identifies the position of data or sequence-consuming control flags |
| Acknowledgment Number | Identifies the next expected sequence number when the ACK flag is set |
| SYN Flag | Initiates sequence number synchronization |
| ACK Flag | Indicates that the acknowledgment field is significant |
| RST Flag | Resets or rejects a connection |
| Window Size | Advertises receive-window information |
| Checksum | Detects certain forms of segment corruption |

A SYN consumes one TCP sequence number.

During successful connection establishment, the corresponding SYN/ACK normally acknowledges the client's initial sequence number plus one.

No corresponding SYN/ACK was observed in this capture.

### Common TCP SYN Options

| TCP Option | Purpose |
|---|---|
| Maximum Segment Size (MSS) | Advertises the maximum TCP payload size the endpoint is willing to receive in a segment |
| Window Scale | Supports larger advertised receive windows after negotiation |
| SACK Permitted | Advertises support for selective acknowledgments |
| Timestamps | Supports TCP timing measurements and protection against wrapped sequence numbers |

These options may be advertised during TCP connection establishment.

The presence of an option in a client SYN does not independently establish successful negotiation with the destination.

Because no corresponding SYN/ACK was captured, successful negotiation of TCP options cannot be established from the documented packet sequence.

The individual option values and raw TCP header measurements are not reproduced as observed values because they are not established by the original Foundation documentation.

---

## Ethernet and IPv4 Protocol Context

The documented TCP connection attempt occurred between two IPv4 hosts within the same internal network.

The following protocol identifiers describe conventional Ethernet-encapsulated IPv4 TCP communication.

| Protocol Field | Standard Value |
|---|---|
| Ethernet EtherType for IPv4 | 0x0800 |
| IPv4 Protocol Number for TCP | 6 |
| Untagged Ethernet Header Length | 14 bytes |
| Minimum IPv4 Header Length | 20 bytes |
| Minimum TCP Header Length | 20 bytes |

IPv4 and TCP headers may contain additional options that increase their lengths.

Captured Ethernet frame lengths may exclude padding or the Ethernet Frame Check Sequence (FCS), depending on the capture environment.

These values provide standard protocol references rather than independently verified measurements of the original two captured packets.

---

## TCP and IPv4 Checksum Interpretation

IPv4 and TCP include separate checksum fields.

### Checksum Coverage

| Checksum | Coverage |
|---|---|
| IPv4 Header Checksum | IPv4 header |
| TCP Checksum | IP pseudo-header, TCP header, and TCP payload |

The IPv4 header checksum does not cover the TCP payload.

The TCP checksum includes an IP pseudo-header to help detect certain errors affecting transport-layer delivery.

A valid checksum indicates that no corruption was detected by the checksum calculation.

It does not independently establish:

- Successful packet delivery.
- Successful connection establishment.
- Destination application availability.
- Cryptographic authenticity.

Locally captured traffic may also display apparent checksum discrepancies because of network interface checksum offloading.

These explanations provide general protocol context rather than a claim that the original IPv4 and TCP checksums were independently recalculated or validated.

---

## Retransmission Timing Analysis

The original Foundation capture inventory records a duration of:

```text
1.013 seconds
```

Because the documented capture contains only the initial SYN and its retransmission, the recorded capture duration represents their approximate observed separation.

### Timing Interpretation

| Measurement | Documented Value |
|---|---|
| Packets Captured | 2 |
| Initial SYN | Observed |
| SYN Retransmission | Observed |
| Approximate Retransmission Interval | 1.013 seconds |
| Corresponding Response | Not captured |

The observed interval is consistent with TCP retransmission behavior occurring approximately one second after the initial connection attempt.

The exact retransmission timing can depend on:

- Operating system behavior.
- TCP implementation.
- Retransmission timer configuration.
- Timer scheduling.
- Network conditions.

The documented interval does not represent a measured network round-trip time because no corresponding response was captured.

It also does not establish the complete connection timeout duration.

Only two SYN packets are present in the documented capture.

Additional retransmissions outside the saved capture interval cannot be evaluated from this file.

The original Netcat output provides separate host-level evidence that the connection attempt eventually timed out.

---

## Expected vs. Observed TCP Behavior

### Successful TCP Connection Establishment

```text
Client                       Server
  |                             |
  |------------ SYN ----------->|
  |<--------- SYN/ACK ----------|
  |------------ ACK ----------->|
  |                             |
  |    Connection established   |
```

A successful TCP three-way handshake requires the initial SYN, corresponding SYN/ACK, and final acknowledgment.

### Observed TCP Timeout Pattern

```text
Server01                     Server02
  |                             |
  |------------ SYN ----------->|
  |                             |
  |    No response captured     |
  |                             |
  |------ SYN retransmission -->|
  |                             |
  |        Capture ends         |
```

The successful TCP three-way handshake was not observed in the documented timeout capture.

The absence of SYN/ACK and RST responses distinguishes the observed packet pattern from both successful TCP connection establishment and explicit TCP connection refusal.

---

## Firewall Filtering and Root Cause

The original Foundation documentation identifies Server02's UFW configuration as the cause of the controlled connection timeout.

At the time of the test, inbound TCP traffic targeting port 8080 was not permitted.

The packet capture supports the documented failure symptom by showing:

- An initial outbound TCP SYN.
- No corresponding SYN/ACK.
- No corresponding TCP RST.
- A subsequent SYN retransmission.

A firewall configured to silently drop traffic can produce this behavior because the initiating endpoint receives no explicit rejection.

### Host-Level Firewall Evidence

The Linux Primary Lab Document also records a UFW BLOCK event associated with a blocked TCP/8080 connection attempt during the broader firewall investigation.

The documented firewall event contained:

- Source IPv4 address.
- Destination IPv4 address.
- Destination port.
- Transport protocol.
- Timestamp.

This provides supporting evidence of UFW's behavior during the controlled TCP/8080 investigation.

The available documentation does not establish an exact packet-by-packet correlation between that firewall log entry and the two packets saved in FND-006.

### Alternative Causes of Unanswered SYN Packets

Outside the controlled lab, a similar packet pattern may result from:

- Network path failures.
- Incorrect routing.
- Packet loss.
- An unavailable destination host.
- Host-based firewall filtering.
- Filtering elsewhere along the network path.
- Return-path connectivity failures.

The packet capture establishes the observed TCP behavior.

The documented firewall configuration and controlled comparison establish the lab-specific root-cause context.

The two-packet capture alone does not independently establish the exact location where traffic was dropped or whether the original SYN reached the destination interface.

---

## Controlled Firewall Comparison

The original Linux Primary Lab Document and Linux Command Reference describe a controlled comparison of TCP/8080 connection behavior.

### State 1 — Firewall Blocks TCP/8080

Server02's UFW configuration did not permit the attempted connection.

Server01 executed:

```bash
nc -zv 192.168.50.20 8080
```

The connection eventually timed out.

The associated packet pattern was:

```text
SYN
No response
SYN retransmission
```

This is the behavior documented in FND-006.

### State 2 — Firewall Allows TCP/8080 Without a Listener

The following temporary source-specific firewall rule was added on Server02:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

No application was started on TCP port 8080.

Server01 repeated:

```bash
nc -zv 192.168.50.20 8080
```

The connection was refused.

The associated packet pattern was:

```text
SYN
RST/ACK
```

This separate capture is documented in FND-007.

The temporary firewall rule was removed after testing.

The exact rule-removal command is not attributed to this exercise because it is not explicitly established by the exercise-specific documentation.

### Related Successful Listener Test

The original Linux Primary Lab Document also records a separate controlled TCP/8080 investigation in which a temporary Netcat listener was created.

Remote TCP connectivity succeeded while the listener was available.

The listener was independently verified using socket inspection and was subsequently removed.

This related investigation demonstrates the difference between a permitted connection attempt and an available listening service.

It is not part of the two-packet FND-006 capture.

---

## TCP Timeout vs. Connection Refusal

| Attribute | FND-006 — TCP Timeout | FND-007 — TCP Reset |
|---|---|---|
| Captured Packets | 2 | 2 |
| Initial Client SYN | Present | Present |
| SYN Retransmission | Observed | Not observed in saved capture |
| Corresponding SYN/ACK | Absent | Absent |
| Explicit TCP Reset | Absent | RST/ACK observed |
| Documented Capture Duration | 1.013 seconds | 0.000 seconds, rounded |
| Client Result | Connection timed out | Connection refused |
| Controlled Firewall Condition | TCP/8080 blocked | TCP/8080 temporarily permitted from Server01 |
| Destination Listener | Not available | Not available |
| Documented Cause | Silent firewall filtering | No listening service after firewall permitted the attempt |

The controlled comparison demonstrates how firewall policy and destination listener state affect TCP connection behavior.

### General Troubleshooting Interpretation

A timeout indicates that the expected connection-establishment response was not received before the applicable timeout expired.

A connection refusal commonly involves an explicit TCP reset returned in response to the connection attempt.

An explicit reset may originate from a destination TCP stack or another device actively rejecting the connection.

Neither failure pattern independently establishes the complete root cause without supporting evidence.

---

## Wireshark Display Filters

The original Foundation documentation identifies the following three useful display filters:

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN packets without the ACK flag |
| `tcp.analysis.retransmission` | Display packets identified by Wireshark as TCP retransmissions |

The SYN filter can display both initial SYN packets and retransmitted SYN packets.

Additional connection information is required to distinguish individual connection attempts.

### Documented Reset Comparison

The original Foundation documentation also records the following filter being applied to the timeout capture:

```text
tcp.flags.reset == 1
```

Observed result:

```text
0 packets
```

The filter confirmed that no TCP reset was present in the documented timeout capture.

The same filter identified a reset packet in the separate FND-007 capture.

This provided a direct comparison between silent timeout behavior and explicit connection refusal.

### Supplementary Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.dstport == 8080 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN attempts directed toward TCP port 8080 |
| `tcp.port == 8080 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display SYN/ACK packets involving port 8080 |
| `tcp.port == 8080 && tcp.flags.reset == 1` | Display TCP resets involving port 8080 |
| `tcp.port == 8080 && tcp.analysis.retransmission` | Display TCP retransmissions involving port 8080 |
| `tcp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display TCP traffic involving both lab servers |

These supplementary filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The original documented packet analysis demonstrated:

- Two captured TCP packets.
- An unsuccessful TCP connection attempt toward port 8080.
- An initial TCP SYN from Server01.
- A subsequent SYN retransmission.
- Consistent source and destination IPv4 addresses.
- Destination TCP port 8080 in both captured packets.
- Two SYN packets without the ACK flag.
- No captured SYN/ACK responses.
- No captured TCP reset responses.
- An approximately 1.013-second retransmission interval.
- No successful TCP three-way handshake within the captured interval.
- Wireshark TCP retransmission analysis.
- A reset-filter comparison between timeout and refusal captures.

The original Linux documentation additionally established:

- No listening application on TCP port 8080 during the controlled comparison.
- A Netcat connection timeout while UFW blocked the attempted connection.
- An explicit connection refusal after a temporary source-specific firewall rule permitted the attempt.
- Removal of the temporary firewall rule after testing.

Together, the packet observations and documented host-level evidence establish a reference for troubleshooting silent TCP connection failures.

---

## Troubleshooting Relevance

TCP timeout analysis is useful when investigating:

- Unreachable network services.
- Host-based firewall filtering.
- Network firewall filtering.
- Incorrect routing.
- Network path interruptions.
- Unanswered TCP connection attempts.
- TCP retransmission behavior.
- Destination availability.
- Return-path connectivity failures.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN followed by SYN/ACK and ACK | Successful TCP connection establishment |
| SYN followed by repeated SYN attempts | Investigate missing connection-establishment responses |
| SYN followed by RST/ACK | Investigate closed ports or active connection rejection |
| Successful TCP handshake followed by application failure | Investigate application or service-layer behavior |
| Successful ICMP communication with TCP timeout | Investigate protocol-specific filtering, routing, or destination behavior |
| Firewall BLOCK event matching the attempted connection | Evidence supporting firewall filtering as a cause |

These observations provide troubleshooting clues rather than definitive root-cause identification without supporting evidence.

### Complementary Linux Diagnostics

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify IP addressing and interface configuration |
| `ip link show` | Inspect network interface state |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |
| `ip neigh show` | Inspect local neighbor table entries |
| `ping -c 4 192.168.50.20` | Test ICMP reachability from Server01 |
| `nc -zv -w 3 192.168.50.20 8080` | Perform a TCP connectivity test with a specified timeout |
| `sudo ss -lntp` | Inspect listening TCP sockets on Server02 |
| `sudo ss -lntp 'sport = :8080'` | Inspect local listening TCP sockets associated with port 8080 |
| `sudo ufw status verbose` | Inspect firewall status, rules, and default policies |
| `sudo ufw status numbered` | Inspect numbered UFW rules |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 8080'` | Observe TCP traffic involving port 8080 on the internal interface |
| `sudo journalctl -k --no-pager` | Inspect kernel journal messages, including firewall events when logged |

These commands provide complementary host-level evidence for investigating TCP connection failures.

They are supplementary diagnostic references rather than additional commands confirmed to have been executed during the specific FND-006 capture.

---

## Skills Demonstrated

- Wireshark packet inspection.
- TCP connection establishment analysis.
- TCP SYN flag interpretation.
- TCP SYN retransmission analysis.
- Missing TCP response identification.
- TCP timeout interpretation.
- TCP endpoint and destination port identification.
- Retransmission timing interpretation.
- TCP timeout and connection refusal differentiation.
- Netcat connectivity testing.
- Linux listening socket inspection.
- UFW firewall behavior analysis.
- Packet and host-level evidence correlation.
- Wireshark display filtering.
- Layered network troubleshooting.
- Evidence-based root-cause identification.
- Structured technical documentation.

---

## Key Troubleshooting Takeaway

Verify IP addressing, interface state, routing, and neighbor resolution before investigating transport-layer connectivity failures.

Repeated TCP SYN packets without a corresponding SYN/ACK or RST indicate that the expected connection-establishment response was not observed.

A silent firewall drop is one possible explanation, but unanswered SYN packets alone do not establish the exact root cause.

Inspect destination listener availability and firewall policy independently.

When possible, correlate packet captures from both endpoints with firewall logs, routing information, and host-level diagnostics to determine where communication stops.

Distinguish the observed retransmission interval from the complete connection timeout duration.

Distinguish a TCP timeout from an explicit connection refusal rather than treating all unsuccessful connection attempts as the same failure condition.

State only what the available packet and host-level evidence supports.

---

## Source Documentation

This exercise is based on the original Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The original Foundation document establishes the packet count, capture duration, communication endpoints, destination port, SYN retransmission behavior, absence of SYN/ACK and RST responses, Netcat timeout result, controlled firewall condition, and useful Wireshark display filters.

The Linux Primary Lab Document establishes the broader TCP/8080 investigation, listener verification, firewall behavior, related firewall logging, and controlled comparison between timeout, refusal, and successful connectivity.

The Linux Command Reference supports the documented Netcat connectivity test and temporary source-specific UFW rule.

Standard protocol explanations and supplementary diagnostic references are distinguished from documented packet observations and executed commands.

---

## Related Documentation

- [FND-001 — HTTP Success](FND-001-http-success.md)
- [FND-007 — TCP Reset](FND-007-tcp-reset.md)

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**TCP SYN and Retransmission:** Verified in the original lab documentation

**TCP Connection Timeout:** Documented

**Controlled Firewall Filtering:** Documented

**TCP Reset Comparison:** Completed

**Technical Outcome:** TCP timeout behavior, unanswered SYN packets, SYN retransmission, and controlled firewall filtering analyzed and documented.

This exercise establishes a reference for subsequent Linux and Wireshark troubleshooting activities.

It is not classified as a guided or independent troubleshooting ticket.
