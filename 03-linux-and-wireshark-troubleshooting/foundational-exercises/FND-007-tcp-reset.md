# FND-007 — TCP Reset

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand:

- TCP reset behavior.
- Explicit connection refusal.
- TCP flag interpretation.
- TCP sequence and acknowledgment principles.
- Destination service availability.
- Firewall policy and listening socket relationships.
- Differences between silent connection timeouts and explicit connection refusals.
- Packet and host-level evidence correlation.
- Wireshark display filtering.

Establish a packet-level reference for distinguishing silent firewall filtering from explicit connection refusal when troubleshooting network services.

This exercise is part of the completed Wireshark foundational packet analysis activities.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Source Device | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Destination Device | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Client TCP Port | 59270 |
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

The previous foundational exercise, FND-006, demonstrated a TCP connection timeout when Server02's UFW configuration did not permit the attempted connection to TCP port 8080.

For this exercise, the firewall configuration was temporarily modified to permit the tested traffic while the destination port remained without a listening application.

### Destination Listener Verification

The original Linux Primary Lab Document records the following command used during the controlled TCP failure comparison:

```bash
sudo ss -lntp | grep ':8080'
```

No application or service was listening on Server02's TCP port 8080.

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `ss` | Inspect socket information |
| `-l` | Display listening sockets |
| `-n` | Display numeric addresses and port numbers |
| `-t` | Display TCP sockets |
| `-p` | Display associated process information when available |
| `grep ':8080'` | Filter output containing the specified text |

A more precise supplementary socket filter is:

```bash
sudo ss -lntp 'sport = :8080'
```

This directly selects listening TCP sockets associated with local port 8080.

The exact-port filter is included as a supplementary diagnostic reference rather than a command confirmed to have been executed during the original exercise.

### Temporary Firewall Rule

The following source-specific UFW rule was added on Server02:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

### Firewall Rule Breakdown

| Component | Purpose |
|---|---|
| `sudo ufw` | Administer the host-based firewall |
| `allow` | Permit matching traffic |
| `from 192.168.50.10` | Restrict the permitted source to Server01 |
| `to any` | Match applicable local destination addresses |
| `port 8080` | Specify the destination port |
| `proto tcp` | Restrict the rule to TCP |

No application was started on TCP port 8080 after the firewall rule was added.

Permitting traffic through a firewall does not create a listening application or independently establish service availability.

The controlled exercise demonstrated how TCP connection behavior changed when the tested traffic was permitted through UFW while the destination port remained without a listener.

---

## Traffic Generation

Server01 repeated the TCP connectivity test:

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

Unlike the previous timeout exercise, Server01 immediately reported:

```text
Connection refused
```

The connection attempt received an explicit TCP reset rather than remaining unanswered.

---

## Capture Details

| Attribute | Documented Value |
|---|---|
| Historical Capture Filename | 07-tcp-reset-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_07_TCP_Reset_Server01_Server02.pcap |
| Packets Captured | 2 |
| Capture Duration | 0.000 seconds, rounded |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Client Endpoint | 192.168.50.10:59270 |
| Server Endpoint | 192.168.50.20:8080 |
| Initial SYN Packets | 1 |
| SYN/ACK Packets | 0 |
| RST Packets | 1 |
| Observed Reset Flags | RST, ACK |

The original Foundation capture inventory confirms that both captured packets were TCP packets.

Both server IPv4 addresses appeared in both captured packets.

The capture contains an initial TCP SYN followed by a corresponding RST/ACK response.

No successful TCP three-way handshake was observed.

The exact capture command and capture interface are not established by the exercise-specific Foundation documentation.

---

## Packet Analysis

### Complete Captured TCP Conversation

| Packet | Source | Destination | TCP Flags | Observed Behavior |
|---|---|---|---|---|
| 1 | 192.168.50.10:59270 | 192.168.50.20:8080 | SYN | Initial connection attempt |
| 2 | 192.168.50.20:8080 | 192.168.50.10:59270 | RST, ACK | Explicit connection rejection |

The response reverses the source and destination IPv4 addresses and TCP ports associated with the initial connection attempt.

### Communication Flow

```text
Server01                         Server02
192.168.50.10:59270              192.168.50.20:8080

    SYN -------------------------->

        <------------------ RST, ACK

    Connection refused
```

The documented packet sequence demonstrates an explicit response to the attempted TCP connection.

---

## Initial TCP SYN — Packet 1

Server01 initiates a TCP connection attempt toward Server02 on destination port 8080.

### Documented IPv4 Fields

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Encapsulated Protocol | TCP |

### Documented TCP Fields

| Field | Observed Value |
|---|---|
| Source TCP Port | 59270 |
| Destination TCP Port | 8080 |
| SYN Flag | Set |
| ACK Flag | Not set |
| RST Flag | Not set |

The SYN flag indicates an attempt to initiate TCP connection establishment.

Under normal successful connection establishment, the destination responds with a SYN/ACK.

In this exercise, Server02 instead returned a TCP reset with the ACK flag set.

---

## TCP Reset Response — Packet 2

Server02 responds to the initial connection attempt with a TCP RST/ACK.

### Documented IPv4 Fields

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.20 |
| Destination IPv4 Address | 192.168.50.10 |
| Encapsulated Protocol | TCP |

### Documented TCP Fields

| Field | Observed Value |
|---|---|
| Source TCP Port | 8080 |
| Destination TCP Port | 59270 |
| SYN Flag | Not set |
| RST Flag | Set |
| ACK Flag | Set |

Inspection of packet 2 in Wireshark explicitly confirmed:

```text
Reset = Set
Acknowledgment = Set
```

The reset response identifies explicit rejection of the attempted TCP connection.

The TCP three-way handshake does not complete.

---

## TCP Endpoint Correlation

| Connection Field | Initial SYN | RST/ACK Response |
|---|---|---|
| Source IPv4 Address | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 Address | 192.168.50.20 | 192.168.50.10 |
| Source TCP Port | 59270 | 8080 |
| Destination TCP Port | 8080 | 59270 |
| SYN Flag | Set | Not set |
| ACK Flag | Not set | Set |
| RST Flag | Not set | Set |

The reversed IPv4 addresses and TCP ports, together with the documented packet sequence and TCP flags, associate the reset response with the original connection attempt.

This demonstrates the importance of inspecting both communication directions when analyzing TCP connection failures.

---

## TCP Flag Interpretation

| TCP Flag | Purpose |
|---|---|
| SYN | Initiates sequence number synchronization |
| ACK | Indicates that the acknowledgment field is significant |
| RST | Resets or rejects a TCP connection |
| FIN | Indicates that an endpoint has finished sending data |

The original capture contains two distinct flag combinations:

```text
Packet 1: SYN
Packet 2: RST, ACK
```

The reset response differs from the SYN/ACK normally associated with successful TCP connection establishment.

A TCP reset during an initial connection attempt differs from a reset occurring during an established connection.

The surrounding packet sequence must be considered when interpreting reset behavior.

---

## TCP Sequence and Acknowledgment Principles

TCP uses sequence and acknowledgment numbers to track communication within its sequence space.

A SYN consumes one sequence number even when it does not contain application data.

For a conventional TCP SYN without application data and without the ACK flag set, a reset generated in response normally acknowledges the initial sequence number plus one.

### Illustrative Sequence Calculation

```text
Initial SYN sequence number: X

SYN consumes one sequence number.

Expected acknowledgment: X + 1
```

For this type of incoming segment, a conventional reset response uses:

```text
RST = Set
ACK = Set
Sequence Number = 0
Acknowledgment Number = X + 1
```

This describes standard TCP reset-generation behavior for the illustrated conditions.

It does not imply that every TCP reset uses the same sequence or acknowledgment values.

### Evidence Scope

The original Foundation documentation confirms that packet 2 contained both the RST and ACK flags.

The exact raw sequence numbers and acknowledgment numbers are not established by the original source documentation.

Therefore, the sequence calculation is included as a protocol explanation rather than an independently verified calculation from the original capture.

---

## TCP Header and Option Interpretation

TCP SYN packets can contain options used during connection establishment.

### Common TCP SYN Options

| TCP Option | Purpose |
|---|---|
| Maximum Segment Size (MSS) | Advertises the maximum TCP payload size the endpoint is willing to receive in a segment |
| Window Scale | Supports larger advertised receive windows after negotiation |
| SACK Permitted | Advertises support for selective acknowledgments |
| Timestamps | Supports TCP timing measurements and protection against wrapped sequence numbers |

An option advertised by a client does not independently establish that the destination accepted or negotiated that option.

Because the documented connection attempt received a reset instead of a SYN/ACK, successful TCP option negotiation cannot be established from the observed exchange.

### Receive Window Interpretation

The TCP receive-window field provides information used for flow control.

Window scaling is negotiated during successful connection establishment.

A reset packet should not automatically be interpreted as an ordinary receive-window or flow-control event.

The individual TCP option values, receive-window values, and exact header lengths are not reproduced as observed measurements because they are not established by the original Foundation documentation.

---

## Ethernet and IPv4 Protocol Context

The documented connection attempt occurred between two IPv4 hosts within the same internal network.

The following values describe conventional Ethernet-encapsulated IPv4 TCP communication.

| Protocol Field | Standard Value |
|---|---|
| Ethernet EtherType for IPv4 | 0x0800 |
| IPv4 Protocol Number for TCP | 6 |
| Untagged Ethernet Header Length | 14 bytes |
| Minimum IPv4 Header Length | 20 bytes |
| Minimum TCP Header Length | 20 bytes |

IPv4 and TCP headers may contain additional options that increase their lengths.

### Illustrative Frame Structure

A conventional untagged Ethernet frame carrying an IPv4 TCP segment without header options or application payload contains the following protocol components:

```text
Ethernet Header: 14 bytes
IPv4 Header:     20 bytes
TCP Header:      20 bytes

Combined Length: 54 bytes
```

This example excludes Ethernet padding and the Frame Check Sequence (FCS).

Physical Ethernet transmission may require additional padding to satisfy minimum frame-length requirements.

Virtualized capture environments may omit padding or FCS information.

The example illustrates standard protocol structure rather than an independently verified frame-length measurement from FND-007.

The original Foundation documentation does not establish the exact captured Ethernet frame lengths, IPv4 header lengths, TCP header lengths, or padding information for this exercise.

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
- Application availability.
- Cryptographic authenticity.

Locally captured traffic may also display apparent checksum discrepancies because of network interface checksum offloading.

These explanations provide general protocol and diagnostic context.

The original IPv4 and TCP checksum values are not reproduced, and no independent raw PCAP checksum validation is claimed.

---

## TCP Reset Timing Analysis

The original Foundation capture inventory records a duration of:

```text
0.000 seconds
```

This value is rounded to three decimal places.

The documented packet sequence establishes that the reset followed the initial SYN.

The Linux Primary Lab Document additionally describes the Netcat connection refusal as immediate.

### Timing Interpretation

| Measurement | Documented Value |
|---|---|
| Captured Packets | 2 |
| Initial SYN | Observed |
| Corresponding RST/ACK | Observed |
| Capture Duration | 0.000 seconds, rounded |
| Netcat Result | Immediate connection refusal |

The rounded capture duration does not indicate that both packets occurred simultaneously.

The exact microsecond-level request-to-reset interval requires verification of the original packet timestamps.

The documented capture duration should not be interpreted as:

- Pure network latency.
- Isolated destination processing time.
- Complete Netcat execution time.

No SYN retransmission appears within the documented two-packet capture.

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

### Observed TCP Connection Refusal

```text
Server01                     Server02
  |                             |
  |------------ SYN ----------->|
  |<--------- RST/ACK ----------|
  |                             |
  |      Connection refused     |
```

Unlike a successful connection attempt, Server02 returned RST/ACK rather than SYN/ACK.

The TCP three-way handshake did not complete.

No established TCP session or successful application communication is demonstrated by the documented exchange.

---

## Firewall Filtering and Service Availability

The original Foundation and Linux Primary Lab documents establish the following controlled conditions:

- Server02 initially did not permit the tested TCP/8080 traffic through UFW.
- No application or service was listening on TCP port 8080.
- A temporary source-specific firewall rule was added.
- Server01 repeated the Netcat connectivity test.
- The connection was immediately refused.
- Wireshark identified a corresponding RST/ACK response.

The Linux Primary Lab Document also records the following tcpdump packet progression:

```text
Server01 -> Server02    [S]
Server02 -> Server01    [R.]
```

### tcpdump Flag Interpretation

| Representation | Meaning |
|---|---|
| `[S]` | SYN |
| `[R.]` | RST and ACK |

The tcpdump observations are consistent with the TCP flag progression documented in the foundational Wireshark capture.

### Documented Root Cause

In this controlled lab, the temporary firewall rule allowed the connection attempt to reach Server02's TCP stack.

Because no application was listening on the requested destination port, Server02 returned a TCP reset.

The firewall allow rule permitted matching traffic but did not create a listening TCP socket.

### Alternative Causes of TCP Resets

Outside the controlled lab, TCP resets may also result from:

- A closed destination port.
- Active firewall rejection.
- Application or operating system behavior.
- Connection state mismatches.
- Abrupt termination of an established connection.
- Another network device actively rejecting the connection.

A reset packet alone does not independently establish that the destination port lacks a listening application.

The documented listener state and controlled firewall configuration provide the additional root-cause context for this exercise.

---

## Comparison with FND-006 — TCP Timeout

| Attribute | FND-006 — TCP Timeout | FND-007 — TCP Reset |
|---|---|---|
| Source Device | Server01 | Server01 |
| Destination Device | Server02 | Server02 |
| Destination TCP Port | 8080 | 8080 |
| Captured Packets | 2 | 2 |
| Initial SYN | Present | Present |
| SYN Retransmission | Observed | Not observed in saved capture |
| SYN/ACK | Absent | Absent |
| RST/ACK | Absent | Present |
| Capture Duration | 1.013 seconds | 0.000 seconds, rounded |
| Netcat Result | Connection timed out | Connection refused |
| Controlled Firewall Condition | TCP/8080 blocked | TCP/8080 temporarily permitted from Server01 |
| Destination Listener | Not available | Not available |
| Documented Cause | Silent firewall filtering | No listening service after firewall permitted the attempt |

The two exercises demonstrate different failure patterns involving the same destination IPv4 address and TCP service port.

### TCP Timeout Pattern

```text
SYN
 |
No response captured
 |
SYN retransmission
```

### TCP Connection Refusal Pattern

```text
SYN
 |
RST/ACK
 |
Connection refused
```

The capture durations describe the recorded packet sequences.

They should not be interpreted as measurements of the complete Netcat execution times.

The two captures demonstrate why unsuccessful TCP connectivity tests should be classified according to their observed response behavior rather than treated as equivalent failures.

### Related Successful Listener Test

The original Linux Primary Lab Document also records a separate controlled TCP/8080 investigation involving a temporary Netcat listener.

Remote TCP connectivity succeeded while the listener was available.

The listener was subsequently removed.

This separate investigation demonstrates the difference between a permitted connection attempt and an available listening service.

It is not part of the two-packet FND-007 capture.

---

## Wireshark Display Filters

The original Foundation documentation identifies the following three useful display filters:

| Display Filter | Purpose |
|---|---|
| `tcp.flags.reset == 1` | Display TCP packets with the RST flag set |
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1` | Display TCP packets with the SYN flag set |

The SYN filter can display initial SYN packets and SYN/ACK packets because both contain the SYN flag.

Additional conditions are required when isolating initial SYN packets without ACK.

### Documented Reset Filter Comparison

The following display filter was explicitly applied during the original foundational exercise:

```text
tcp.flags.reset == 1
```

### Documented Filter Results

| Capture | Matching Packets |
|---|---|
| FND-006 — TCP Timeout | 0 |
| FND-007 — TCP Reset | 1 (Packet 2) |

Inspection of packet 2 confirmed that both the Reset and Acknowledgment flags were set.

This provided a direct packet-level comparison between silent timeout behavior and explicit connection refusal.

### Supplementary Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN packets without ACK |
| `tcp.flags.reset == 1 && tcp.flags.ack == 1` | Display TCP resets with the ACK flag set |
| `tcp.port == 8080 && tcp.flags.reset == 1` | Display TCP resets involving port 8080 |
| `tcp.srcport == 8080 && tcp.flags.reset == 1` | Display TCP resets originating from port 8080 |
| `tcp.port == 59270 && tcp.port == 8080` | Display TCP traffic involving both documented TCP ports |
| `tcp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display TCP traffic involving both lab servers |

The documented client port can help narrow the displayed traffic.

Matching port numbers alone does not guarantee identification of a unique connection.

Endpoint addresses, connection context, and TCP stream information should also be considered.

These supplementary filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Lab Cleanup

After completing the controlled exercise, the temporary TCP/8080 UFW rule was removed from Server02.

This restored the established Server02 firewall baseline.

The original Foundation and Linux Primary Lab documents confirm that the temporary rule was removed.

The exact rule-removal command is not established by the exercise-specific documentation.

No additional cleanup command or verification result is attributed to the original exercise.

---

## Findings

The original documented packet analysis demonstrated:

- Two captured TCP packets.
- An initial TCP SYN directed toward port 8080.
- Client communication from TCP port 59270.
- A corresponding TCP RST/ACK response.
- Reversal of source and destination IPv4 addresses.
- Reversal of source and destination TCP ports.
- Confirmation of the Reset and Acknowledgment flags in packet 2.
- No captured SYN/ACK response.
- No successful TCP three-way handshake.
- No captured SYN retransmission.
- A documented capture duration of 0.000 seconds, rounded.
- Explicit connection rejection rather than an unanswered connection attempt.
- Successful isolation of the reset packet using a Wireshark display filter.
- Direct comparison with the timeout capture.

The original Linux documentation additionally established:

- No listening application on TCP port 8080.
- A temporary source-specific UFW allow rule.
- An immediate Netcat connection refusal after the rule was added.
- TCP SYN and RST/ACK behavior observed using tcpdump.
- Removal of the temporary firewall rule after testing.

Together, the packet observations and documented host-level evidence establish a reference for troubleshooting TCP connection refusal.

---

## Troubleshooting Relevance

TCP reset analysis is useful when investigating:

- Connection refused errors.
- Unavailable or stopped network services.
- Incorrect destination service ports.
- Applications listening on unexpected interfaces.
- Active firewall rejection.
- Unexpected TCP session termination.
- Differences between network reachability and application availability.
- Differences between silent filtering and explicit rejection.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN followed by SYN/ACK and ACK | Successful TCP connection establishment |
| SYN followed by repeated SYN attempts | Investigate missing connection-establishment responses |
| SYN followed by RST/ACK | Investigate connection refusal, listener state, or active rejection |
| RST during an established connection | Investigate abrupt connection termination and its surrounding context |
| Successful TCP handshake followed by application failure | Investigate application or service-layer behavior |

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
| `sudo ss -lntp 'sport = :8080'` | Inspect listening TCP sockets associated with local port 8080 |
| `sudo ufw status verbose` | Inspect firewall status, rules, and default policies |
| `sudo ufw status numbered` | Inspect numbered UFW rules |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 8080'` | Observe TCP traffic involving port 8080 on the internal interface |
| `systemctl status <service-name>` | Inspect the expected service when its systemd unit is known |

Replace the service-name placeholder with the appropriate systemd unit before executing the command.

These twelve commands provide complementary host-level evidence for investigating TCP connection refusals.

They are supplementary diagnostic references rather than additional commands confirmed to have been executed during the specific FND-007 capture.

---

## Skills Demonstrated

- Wireshark packet inspection.
- TCP connection establishment analysis.
- TCP SYN flag interpretation.
- TCP RST and ACK flag interpretation.
- Explicit connection refusal identification.
- TCP endpoint and port correlation.
- TCP sequence and acknowledgment interpretation.
- TCP timeout and connection refusal differentiation.
- Netcat connectivity testing.
- Linux listening socket inspection.
- Source-restricted UFW rule configuration.
- Host-based firewall behavior analysis.
- Packet and host-level evidence correlation.
- Wireshark display filtering.
- Controlled diagnostic configuration changes.
- Temporary firewall rule cleanup.
- Layered network troubleshooting.
- Evidence-based root-cause identification.
- Structured technical documentation.

---

## Key Troubleshooting Takeaway

Verify IP addressing, interface state, routing, and neighbor resolution before investigating transport-layer connectivity failures.

A TCP reset returned in response to an initial SYN indicates explicit rejection of the attempted connection.

A connection refusal differs from a timeout because the initiating endpoint receives an explicit response rather than waiting for a missing connection-establishment response.

An accessible destination host and a permissive firewall rule do not independently establish that an application is listening on the requested TCP port.

Inspect destination listener availability and firewall policy independently.

Correlate packet-level observations with host-level diagnostics to distinguish silent filtering, active rejection, and unavailable network services.

When temporary configuration changes are necessary for controlled troubleshooting, remove those changes after testing.

State only what the available packet and host-level evidence supports.

---

## Source Documentation

This exercise is based on the original Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`

The original Foundation document establishes the packet count, rounded capture duration, communication endpoints, TCP ports, SYN and RST/ACK packet sequence, reset flag inspection, Netcat connection refusal, temporary UFW rule, reset-filter comparison, and firewall cleanup.

The Linux Primary Lab Document establishes the broader TCP/8080 investigation, listener verification, tcpdump observations, controlled firewall comparison, related successful listener test, and restoration of the firewall baseline.

Standard protocol explanations and supplementary diagnostic references are distinguished from documented packet observations and executed commands.

---

## Related Documentation

- [FND-001 — HTTP Success](FND-001-http-success.md)
- [FND-006 — TCP Timeout](FND-006-tcp-timeout.md)

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**TCP SYN and RST/ACK:** Verified in the original lab documentation

**TCP Connection Refusal:** Documented

**Destination Listener State:** Documented

**Controlled Firewall Comparison:** Completed

**Wireshark Reset Filter Comparison:** Completed

**Temporary Firewall Rule Cleanup:** Documented

**Technical Outcome:** TCP reset behavior, explicit connection refusal, TCP endpoint correlation, and comparison with silent firewall filtering analyzed and documented.

This exercise establishes a reference for subsequent Linux and Wireshark troubleshooting activities.

It is not classified as a guided or independent troubleshooting ticket.
