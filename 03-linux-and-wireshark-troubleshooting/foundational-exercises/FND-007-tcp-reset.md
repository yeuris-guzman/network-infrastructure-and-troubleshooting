# FND-007 — TCP Reset

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand TCP reset behavior, connection refusal, acknowledgment numbers, and destination service availability.

Compare an explicit TCP connection refusal with the silent TCP timeout previously examined in FND-006.

Establish a packet-level reference for distinguishing firewall filtering from connection refusal by correlating network traffic with firewall configuration, destination listener availability, and client-side diagnostic results.

This exercise is part of the completed Wireshark foundational packet analysis activities performed before the guided and independent troubleshooting tickets.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Source Device | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Source MAC Address | 08:00:27:5f:d0:27 |
| Destination Device | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Destination MAC Address | 08:00:27:d3:71:b3 |
| Client TCP Port | 59270 |
| Target Service Port | TCP/8080 |
| Traffic Generation Utility | Netcat (nc) |
| Host Firewall | UFW |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

The original Foundation documentation explicitly confirms the IPv4 endpoints and TCP ports.

The MAC addresses are consistent with the established lab environment. Their presence in these specific packets remains subject to raw PCAP verification.

---

## Controlled Lab Conditions

The previous foundational exercise, FND-006, demonstrated a TCP connection timeout when Server02's UFW configuration did not permit the attempted connection to TCP port 8080.

For this exercise, a temporary firewall rule was added on Server02 to permit TCP port 8080 from Server01.

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

The rule permitted matching TCP/8080 traffic from the specified source IPv4 address without disabling UFW or creating a listening application.

### Destination Listener Verification

The original Linux Primary Lab Document records the following command being executed on Server02 before the controlled TCP failure comparison:

```bash
sudo ss -lntp | grep ':8080'
```

The documented result established that no application or service was listening on TCP/8080.

No application was started before the subsequent connection refusal test.

### Controlled Configuration

| Condition | Documented State |
|---|---|
| Host Firewall | UFW active |
| Default Incoming Policy | DENY |
| Inbound TCP/8080 from Server01 | Temporarily permitted |
| TCP/8080 Application Listener | Not present |
| Expected Failure Pattern | Explicit TCP connection refusal |

Permitting traffic through a firewall does not automatically create a listening application or make a network service available.

The controlled exercise demonstrated how the connection behavior changed when the firewall permitted the tested traffic while the destination port remained without a listening service.

---

## Traffic Generation

Server01 repeated the TCP connectivity test:

```bash
nc -zv 192.168.50.20 8080
```

| Option | Purpose |
|---|---|
| `-z` | Test connection availability without exchanging application data |
| `-v` | Enable verbose output |

Unlike the previous timeout exercise, Server01 reported:

```text
Connection refused
```

The connection attempt received an explicit TCP reset rather than remaining unanswered.

The original Linux Primary Lab Document describes the connection refusal as immediate.

The complete execution time of the Netcat command is not established by the available documentation.

---

## Capture Details

| Attribute | Value |
|---|---|
| Exercise Classification | Foundational Packet Analysis |
| Historical Capture Filename | 07-tcp-reset-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_07_TCP_Reset_Server01_Server02.pcap |
| Packets Captured | 2 |
| Documented Capture Duration | 0.000 seconds (rounded) |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Client TCP Port | 59270 |
| Target Service Port | TCP/8080 |
| Initial SYN Packets | 1 |
| SYN/ACK Packets | 0 |
| RST/ACK Packets | 1 |
| Successful TCP Connection Establishment | Not observed |

The capture contains an initial TCP SYN followed by a corresponding RST/ACK response.

No successful TCP three-way handshake was observed.

The original Foundation documentation identifies both the historical and standardized capture filenames.

The exact capture duration of 0.000043 seconds recorded in the earlier Markdown, detailed protocol header fields, and binary equivalence between the two capture filenames remain subject to raw PCAP verification.

The documented duration of 0.000 seconds reflects rounding and does not establish that both packets occurred simultaneously.

---

## Packet Analysis

### Documented TCP Conversation

The original Foundation documentation confirms the following packet progression:

| Packet | Source | Destination | TCP Flags | Observed Behavior |
|---|---|---|---|---|
| 1 | Server01:59270 | Server02:8080 | SYN | Initial connection attempt |
| 2 | Server02:8080 | Server01:59270 | RST, ACK | Explicit connection rejection |

The response reverses the source and destination IPv4 addresses and TCP ports associated with the initial connection attempt.

The earlier Markdown also records reversed Ethernet MAC addresses and a corresponding TCP acknowledgment number.

These additional observations are preserved in the Evidence Scope and Verification section pending raw PCAP verification.

### Initial TCP SYN — Packet 1

Server01 initiates a TCP connection attempt from TCP port 59270 toward Server02 on TCP port 8080.

The SYN flag indicates an attempt to establish a TCP connection and synchronize TCP sequence numbers.

Under normal successful connection establishment, the destination would respond with SYN/ACK.

Instead, Server02 returns an explicit TCP reset.

The earlier Markdown records a 40-byte TCP header containing TCP options and no application payload.

The previously recorded Ethernet, IPv4, and TCP header fields are preserved in the Evidence Scope and Verification section.

### TCP Reset Response — Packet 2

Server02 responds to the initial connection attempt with a TCP segment containing both the RST and ACK flags.

The response originates from TCP port 8080 and is directed toward the client's TCP port 59270.

The RST flag indicates a TCP reset.

The ACK flag indicates that the acknowledgment field is significant.

In this documented connection attempt, the reset rejects the attempted TCP connection before a session is established.

The reset does not represent the termination of a previously established TCP session.

The earlier Markdown records a 20-byte TCP header without TCP options or application payload.

The previously recorded Ethernet, IPv4, and TCP header fields are preserved in the Evidence Scope and Verification section.

---

## TCP Reset Correlation

The original Foundation documentation confirms the reversed IPv4 endpoints and TCP ports.

The earlier Markdown records supplementary correlation of the initial SYN and corresponding RST/ACK using:

- Source and destination IPv4 addresses.
- Source and destination MAC addresses.
- Source and destination TCP ports.
- TCP flags.
- Raw TCP sequence numbers.
- Raw TCP acknowledgment numbers.
- TCP window values.
- TCP payload lengths.

The reversed IPv4 endpoints and TCP ports associate the response with the original connection attempt.

The previously recorded acknowledgment number provides additional supporting evidence that the reset corresponds to the initial SYN.

The complete numerical correlation table is preserved in the Evidence Scope and Verification section.

### Sequence and Acknowledgment Number Analysis

The earlier Markdown records the initial SYN raw sequence number as:

```text
0x67880726
```

The corresponding RST/ACK raw acknowledgment number is recorded as:

```text
0x67880727
```

The recorded acknowledgment number equals the initial SYN sequence number plus one.

```text
0x67880726 + 1 = 0x67880727
```

A SYN consumes one position in TCP sequence space even when the segment contains no application payload.

The previously recorded acknowledgment number is therefore consistent with a reset generated in response to the initial SYN.

The calculation is mathematically correct.

The exact underlying packet values remain subject to raw PCAP verification.

### TCP Reset Generation Rules

When a conventional TCP reset is generated in response to an incoming segment without the ACK flag set, the response can be constructed using the following sequence-space relationship:

```text
SEQ = 0
ACK = SEG.SEQ + SEG.LEN
Flags = RST, ACK
```

For an initial SYN without application payload, the sequence-space length is one.

Using the previously recorded initial sequence number:

```text
SEQ = 0
ACK = 0x67880726 + 1
ACK = 0x67880727
```

The previously recorded reset fields are consistent with this behavior.

This relationship must not be generalized to every TCP reset.

Reset generation rules depend on the incoming segment, its flags, and the applicable TCP connection state.

### TCP Acknowledgment Field

The earlier Markdown records a raw acknowledgment number of zero in the initial SYN.

Because the ACK flag is not set, this field is not meaningful as an acknowledgment of received TCP sequence space.

The corresponding reset has the ACK flag set.

However, an RST/ACK acknowledging an initial SYN does not indicate:

- Successful TCP connection establishment.
- Acceptance of application data.
- Availability of a listening application.
- Successful negotiation of TCP options.

The acknowledgment identifies the sequence-space position associated with the rejected connection attempt.

### TCP Window Interpretation

The earlier Markdown records the following raw TCP window values:

| Packet | Previously Recorded Raw Window |
|---|---:|
| Initial SYN | 64240 bytes |
| RST/ACK | 0 bytes |

The recorded reset window of zero must not be interpreted as a conventional TCP zero-window flow-control event within an established connection.

The documented connection never completed its three-way handshake.

The exact raw window values remain subject to raw PCAP verification.

### Raw vs. Relative Sequence Numbers

Wireshark can display relative TCP sequence and acknowledgment numbers to simplify connection analysis.

| Field | Previously Recorded Raw Value | Typical Relative Display |
|---|---|---|
| Initial SYN Sequence | 0x67880726 | 0 |
| RST/ACK Acknowledgment | 0x67880727 | 1 |

The displayed relative values depend on Wireshark's preferences and available conversation information.

The raw values stored in the captured TCP headers remain unchanged.

Relative sequence numbers are a presentation feature rather than a modification of the original packet contents.

---

## TCP Options Analysis

The earlier Markdown records an initial SYN containing a 40-byte TCP header, including 20 bytes of TCP options.

| TCP Option | Previously Recorded Value |
|---|---|
| Maximum Segment Size (MSS) | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamps | Present |
| TCP Timestamp Value | 0xe9c1c4d9 |
| Timestamp Echo Reply | 0 |
| No Operation (NOP) | Present |
| Window Scale Shift Count | 7 |

The earlier Markdown also records a standard 20-byte TCP header without options in the RST/ACK.

The original Foundation documentation does not reproduce these individual TCP option measurements.

The recorded values remain subject to raw PCAP verification.

### Maximum Segment Size

The Maximum Segment Size option advertises the maximum TCP data size the sending endpoint is willing to receive in a segment.

The previously recorded MSS of 1460 bytes is consistent with a conventional 1500-byte IPv4 MTU and minimum IPv4 and TCP header lengths.

```text
1500-byte MTU
- 20-byte IPv4 header
- 20-byte TCP header
= 1460-byte TCP MSS
```

Actual TCP payload limits can also be affected by TCP and IP options, path MTU, and interface configuration.

An MSS advertisement is direction-specific.

The client's advertised MSS does not independently establish the destination's MSS or the actual path MTU.

### Selective Acknowledgment

The Selective Acknowledgment Permitted option advertises support for selective acknowledgment.

Selective acknowledgment allows a TCP receiver to report successfully received noncontiguous sequence ranges when the applicable capability has been established.

The presence of this option in an initial SYN does not independently establish that selective acknowledgment was successfully enabled for the connection or supported in both communication directions.

### TCP Timestamps

The TCP timestamp option supports mechanisms such as:

- Round-trip time measurement.
- Protection against wrapped sequence numbers.

The previously recorded initial SYN contains:

```text
Timestamp Value:      0xe9c1c4d9
Timestamp Echo Reply: 0
```

The presence of a timestamp option does not establish that a successful round-trip time measurement was obtained.

No corresponding SYN/ACK was captured.

TCP timestamp values and packet capture timestamps represent separate measurements.

The exact timestamp option values remain subject to raw PCAP verification.

### No Operation

The TCP No Operation option can be used for alignment of other TCP options within the TCP header.

Its presence does not indicate application payload or successful connection establishment.

### TCP Window Scaling

The previously recorded Window Scale shift count is 7.

```text
2^7 = 128
```

This corresponds to a scaling factor of 128.

If window scaling is successfully negotiated, the advertised shift count applies to subsequent receive-window advertisements sent by the endpoint that advertised it.

The client's advertised scaling factor does not automatically apply to both communication directions.

The window field in a SYN packet is not itself scaled.

The previously recorded SYN window value of 64240 bytes therefore remains unscaled.

### TCP Option Length Consistency

The conventional lengths of the previously recorded TCP options are:

| TCP Option | Length |
|---|---:|
| Maximum Segment Size | 4 bytes |
| Selective Acknowledgment Permitted | 2 bytes |
| TCP Timestamp | 10 bytes |
| No Operation | 1 byte |
| Window Scale | 3 bytes |
| Total | 20 bytes |

The recorded option list is mathematically consistent with a 40-byte TCP header.

```text
20-byte fixed TCP header
+ 20 bytes of TCP options
= 40-byte TCP header
```

This calculation assumes one instance of each listed option.

It establishes internal length consistency rather than independent verification of the exact option ordering, encoded option bytes, or actual captured header.

### Advertised Versus Negotiated TCP Options

The initial SYN can advertise connection parameters and supported TCP capabilities.

However, the connection attempt received RST/ACK rather than SYN/ACK.

The available evidence therefore does not establish:

- The destination's MSS advertisement.
- Successful TCP window scaling negotiation.
- Successful TCP timestamp negotiation.
- Selective acknowledgment support in both communication directions.
- Successful TCP connection establishment.

The previously recorded options describe the client's advertisements rather than a fully established TCP connection.

---

## Packet Length Analysis

The earlier Markdown records a 74-byte initial SYN and a 54-byte RST/ACK.

### Previously Recorded Packet Structures

| Protocol Component | Initial SYN | RST/ACK |
|---|---:|---:|
| Ethernet Header | 14 bytes | 14 bytes |
| IPv4 Header | 20 bytes | 20 bytes |
| Fixed TCP Header | 20 bytes | 20 bytes |
| TCP Options | 20 bytes | 0 bytes |
| TCP Application Payload | 0 bytes | 0 bytes |
| Total Captured Length | 74 bytes | 54 bytes |

The recorded component lengths are mathematically consistent.

### Initial SYN Length Calculation

TCP header length:

```text
20-byte fixed TCP header
+ 20 bytes of TCP options
= 40-byte TCP header
```

IPv4 total length:

```text
20-byte IPv4 header
+ 40-byte TCP header
+ 0 bytes of TCP application payload
= 60-byte IPv4 packet
```

Captured Ethernet length:

```text
14-byte Ethernet header
+ 60-byte IPv4 packet
= 74-byte captured representation
```

### RST/ACK Length Calculation

TCP header length:

```text
20-byte fixed TCP header
+ 0 bytes of TCP options
= 20-byte TCP header
```

IPv4 total length:

```text
20-byte IPv4 header
+ 20-byte TCP header
+ 0 bytes of TCP application payload
= 40-byte IPv4 packet
```

Captured Ethernet length:

```text
14-byte Ethernet header
+ 40-byte IPv4 packet
= 54-byte captured representation
```

### Packet Length Difference

```text
74 bytes - 54 bytes = 20 bytes
```

The recorded length difference is consistent with the recorded difference in TCP option lengths.

These calculations assume an untagged Ethernet representation without an included Ethernet Frame Check Sequence (FCS).

The calculations establish internal mathematical consistency rather than independent verification of the actual captured packet bytes.

### Ethernet Minimum Frame Size

A conventional untagged Ethernet frame has a minimum length of 64 bytes, including its FCS.

For an Ethernet frame carrying the previously recorded 40-byte IPv4 packet containing the TCP reset:

| Protocol Component | Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Packet | 40 bytes |
| Required Ethernet Padding | 6 bytes |
| Ethernet FCS | 4 bytes |
| Minimum Complete Ethernet Frame | 64 bytes |

```text
14 + 40 + 6 + 4 = 64 bytes
```

The previously recorded 54-byte reset representation does not independently establish that an undersized or malformed physical Ethernet frame was transmitted.

Packet captures may not include Ethernet padding or FCS.

Because this exercise was performed within a VirtualBox environment, the captured representation does not necessarily correspond to a physical Ethernet transmission.

The available documentation does not establish that physical Ethernet padding or FCS was actually generated, transmitted, or removed by a specific mechanism.

### Captured Length Versus Original Packet Length

The earlier Markdown states that both captured packet lengths matched their original packet lengths recorded in the PCAP metadata.

Matching captured and original packet lengths would indicate that the packet was not truncated relative to the original length reported by the capture mechanism.

It would not independently establish that every physical transmission component was captured.

Ethernet padding, FCS, preamble, start frame delimiter, and other physical transmission overhead must be distinguished from the captured packet representation.

The exact captured lengths, original packet lengths, and absence of truncation remain subject to raw PCAP verification.

---

## IPv4 Identification Analysis

The earlier Markdown records the following IPv4 Identification values:

| Packet | Previously Recorded IPv4 Identification |
|---|---|
| Initial SYN | 0x33c6 |
| RST/ACK | 0x0000 |

Both packets are recorded with the Don't Fragment (DF) flag set.

An IPv4 Identification value of zero is not inherently invalid.

For an IPv4 atomic datagram, a unique Identification value is not required for fragmentation reassembly.

An atomic datagram has DF set, MF unset, and a fragment offset of zero.

The available Markdown does not reproduce the More Fragments flag or fragment offset for these packets.

The previously recorded reset is therefore consistent with a possible atomic datagram, but its exact fragmentation fields remain subject to raw PCAP verification.

The recorded Identification value does not independently establish a particular operating system implementation or packet origin.

---

## IPv4 and TCP Checksum Analysis

The earlier Markdown records supplementary independent recalculation of both IPv4 header checksums and both TCP checksums.

The original Foundation documentation does not reproduce the checksum values or the independent validation procedure.

The historical checksum values and validation results are preserved in the Evidence Scope and Verification section.

### IPv4 Header Checksum

The IPv4 header checksum covers the IPv4 header rather than the complete IPv4 packet.

It provides an error-detection mechanism for the fields contained within that header.

The earlier Markdown records:

| Packet | Recorded IPv4 Header Checksum |
|---|---|
| Initial SYN | 0x2187 |
| RST/ACK | 0x5561 |

### TCP Checksum

The TCP checksum calculation for IPv4 communication includes:

- IPv4 pseudo-header.
- TCP header.
- TCP options, when present.
- TCP payload, when present.

The IPv4 pseudo-header incorporates relevant source and destination addressing, protocol, and TCP length information.

The earlier Markdown records:

| Packet | Recorded TCP Checksum |
|---|---|
| Initial SYN | 0x433f |
| RST/ACK | 0x549b |

### Historical Checksum Validation

The earlier Markdown reports that all four independently evaluated checksums validated successfully.

| Checksum Category | Historically Valid | Historical Discrepancies |
|---|---:|---:|
| IPv4 Header | 2 | 0 |
| TCP | 2 | 0 |
| Total | 4 | 0 |

The original Foundation documentation does not reproduce the underlying checksum calculations.

The historical validation results remain subject to raw PCAP verification.

### Conditional IPv4 Checksum Reconstruction

The documentation triple-check records an additional conditional checksum reconstruction using the previously recorded IPv4 header fields.

The reconstruction assumes:

- IPv4 version 4.
- A 20-byte IPv4 header.
- Zero DSCP and ECN values.
- Don't Fragment set.
- More Fragments unset.
- Fragment offset zero.
- The previously recorded IPv4 total lengths.
- The previously recorded IPv4 Identification values.
- TTL of 64.
- IPv4 protocol number 6.
- The previously recorded source and destination IPv4 addresses.
- A zeroed checksum field during calculation.

The reported conditional reconstruction results are:

| Packet | Recorded Checksum | Reconstructed Checksum | Result |
|---|---|---|---|
| Initial SYN | 0x2187 | 0x2187 | Match |
| RST/ACK | 0x5561 | 0x5561 | Match |

The reconstructed values are consistent with the recorded IPv4 checksums under the stated assumptions.

This is a conditional reconstruction from previously recorded header fields rather than direct verification of the original packet bytes.

### Conditional TCP Reset Checksum Reconstruction

The documentation triple-check also records conditional reconstruction of the RST/ACK TCP checksum using:

- The previously recorded IPv4 source and destination addresses.
- TCP protocol number 6.
- TCP segment length of 20 bytes.
- Source TCP port 8080.
- Destination TCP port 59270.
- Raw sequence number of zero.
- Raw acknowledgment number 0x67880727.
- TCP header length of 20 bytes.
- RST and ACK flags.
- Raw TCP window value of zero.
- Assumed zero reserved bits.
- Assumed zero urgent pointer.
- No TCP options.
- No TCP application payload.
- A zeroed checksum field during calculation.

The reported conditional reconstruction result is:

| Packet | Recorded Checksum | Reconstructed Checksum | Result |
|---|---|---|---|
| RST/ACK | 0x549b | 0x549b | Match |

The reconstructed value is consistent with the previously recorded TCP checksum under the stated assumptions.

The initial SYN TCP checksum was not reconstructed during the documentation triple-check because the exact encoded TCP option bytes and ordering were not established.

### Checksum Verification Categories

| Verification Category | Result |
|---|---|
| Historical IPv4 Header Checksum Validation | 2/2 reported valid |
| Historical TCP Checksum Validation | 2/2 reported valid |
| Conditional IPv4 Checksum Reconstruction | 2/2 reported matching |
| Conditional TCP Reset Checksum Reconstruction | 1/1 reported matching |
| Initial SYN TCP Checksum Reconstruction | Not performed |
| Raw PCAP Checksum Verification | Pending |

The conditional reconstruction provides additional support for the internal consistency of the previously recorded packet fields.

It does not establish that the reconstructed headers exactly match the original captured headers.

Complete independent checksum verification requires inspection of the original packet bytes.

### Checksum Interpretation

A valid checksum indicates that no corruption was detected by the checksum calculation within its coverage.

It does not independently establish:

- Successful packet delivery.
- Successful TCP connection establishment.
- Successful application communication.
- Availability of a listening service.
- Cryptographic authenticity.
- The absence of every possible transmission error.
- The reason for a TCP reset.

Even if all historical checksum validation results are reproduced successfully, valid checksums alone would not establish why the destination returned a reset.

---

## Response-Time Analysis

The original Foundation documentation records a rounded capture duration of 0.000 seconds.

The earlier Markdown records the following exact relative timestamps:

| Event | Previously Recorded Relative Time |
|---|---:|
| Initial TCP SYN | 0.000000 seconds |
| RST/ACK Response | 0.000043 seconds |
| Response Interval | 0.043 milliseconds |
| Response Interval | 43 microseconds |

The recorded unit conversions are mathematically correct.

```text
0.000043 seconds
= 0.043 milliseconds
= 43 microseconds
```

Rounded to three decimal places in seconds, the previously recorded duration equals the original Foundation inventory duration of 0.000 seconds.

The recorded short response interval is consistent with the documented prompt connection refusal within the local virtualized lab environment.

No SYN retransmission appears in the documented two-packet capture.

### Response Interval Interpretation

The previously recorded response interval represents elapsed time between the captured SYN and RST/ACK at the capture location.

It does not independently establish:

- One-way network latency.
- Physical network propagation delay.
- Destination processing time in isolation.
- Complete Netcat execution time.
- Application response performance.

The recorded six-decimal-place timestamps do not independently establish the actual timing accuracy of the capture mechanism.

The exact timestamps and 43-microsecond response interval remain subject to raw PCAP verification.

---

## Expected vs. Observed TCP Behavior

### Successful TCP Connection

```text
Client                       Server
  |                             |
  |------------ SYN ----------->|
  |<--------- SYN/ACK -----------|
  |------------ ACK ----------->|
  |                             |
  |     Connection established  |
```

This sequence illustrates normal TCP three-way handshake behavior.

It is a reference example rather than the observed outcome of FND-007.

### Observed TCP Connection Refusal

```text
Server01                     Server02
  |                             |
  |------------ SYN ----------->|
  |<--------- RST/ACK -----------|
  |                             |
  |      Connection refused     |
```

Unlike a successful connection attempt, the destination returns RST/ACK rather than SYN/ACK.

The TCP three-way handshake does not complete.

No established TCP session or application data exchange is observed in the documented packet progression.

The reset represents rejection of the attempted connection rather than termination of a previously established session.

---

## Firewall Filtering and Service Availability

The original Foundation and Linux Primary Lab documents establish the following controlled conditions:

- Server02 initially did not permit the tested TCP port through UFW.
- A temporary source-specific firewall rule was added to permit TCP/8080 from Server01.
- No application or service was listening on TCP/8080.
- The repeated Netcat test reported Connection refused.
- Wireshark captured a corresponding RST/ACK response.
- The temporary firewall rule was removed after testing.

The change from unanswered SYN packets to an explicit TCP reset demonstrates the difference between silent filtering and a rejected connection attempt under the documented lab conditions.

A firewall allow rule permits matching traffic but does not create a listening TCP socket.

When a TCP connection attempt reaches an endpoint with no matching listening socket, the endpoint can respond with a TCP reset.

The original lab documentation identifies the absence of a listening application after the firewall permitted the connection attempt as the cause of the controlled connection refusal.

### Alternative Causes of TCP Resets

Outside this controlled lab, a TCP reset may also be generated because of:

- Active firewall rejection.
- Connection-state inconsistencies.
- Application or operating system behavior.
- Unexpected termination of an established connection.
- Reset generation by an intermediate network device.
- Other conditions causing a TCP connection to be rejected or aborted.

A reset packet alone does not independently establish that the destination port lacks a listening application.

The documented listener state and controlled firewall configuration provide the additional root-cause context for this exercise.

---

## Comparison with FND-006 — TCP Timeout

| Attribute | FND-006 — TCP Timeout | FND-007 — TCP Reset |
|---|---|---|
| Source Device | Server01 | Server01 |
| Destination Device | Server02 | Server02 |
| Target Service Port | TCP/8080 | TCP/8080 |
| Client TCP Port | 38890 (previously recorded) | 59270 (source-confirmed) |
| Initial SYN | Present | Present |
| SYN Retransmission | Present | Not captured |
| SYN/ACK | Not captured | Not captured |
| RST/ACK | Not captured | Present |
| Captured Packets | 2 | 2 |
| Documented Capture Duration | 1.013 seconds | 0.000 seconds (rounded) |
| Previously Recorded Exact Duration | 1.012608 seconds | 0.000043 seconds |
| Observed Netcat Result | Connection timed out | Connection refused |
| Firewall Condition | Attempted connection blocked | Matching traffic permitted |
| TCP/8080 Listener | Not present | Not present |

The two exercises demonstrate different failure patterns involving the same destination IPv4 address and TCP service port.

The previously recorded FND-006 client TCP port and the exact capture durations of both exercises remain subject to raw PCAP verification.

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

The firewall condition changed between the two tests while the absence of a listening application remained unchanged.

In FND-006, the documented UFW configuration silently blocked the attempted connection.

In FND-007, the temporary firewall rule permitted the connection attempt to reach Server02's TCP stack, but no application was listening on TCP/8080.

Server02 consequently returned a TCP reset.

The capture durations describe the recorded packet sequences.

They should not be interpreted as measurements of the complete Netcat execution times.

### Broader Linux Lab Comparison

The original Linux Primary Lab Document also records a separate successful TCP/8080 test involving a temporary Netcat listener.

| Firewall Condition | Listener Condition | Documented Outcome |
|---|---|---|
| Traffic blocked | No listener | Connection timed out |
| Traffic permitted | No listener | Connection refused |
| Traffic permitted | Listener available | Connection succeeded |

The successful listener test belongs to the broader Linux lab activities.

It is not part of the two-packet FND-006 timeout capture or the two-packet FND-007 reset capture.

### General Troubleshooting Comparison

| Attribute | TCP Timeout | TCP Connection Refusal |
|---|---|---|
| Initial Client SYN | Present | Present |
| Corresponding SYN/ACK | Absent | Absent |
| Explicit TCP Reset | Not observed in this pattern | Commonly RST/ACK |
| Client Behavior | May retransmit before timing out | Typically reports refusal promptly |
| Possible Cause | Silent filtering, packet loss, or connectivity failure | No listening service or active rejection |
| Root-Cause Confirmation | Requires additional evidence | Requires additional evidence |

A timeout indicates that the expected connection-establishment response was not received before the applicable timeout expired.

A connection refusal commonly involves an explicit TCP reset returned in response to the connection attempt.

The two captures demonstrate why unsuccessful TCP connectivity tests should be classified according to the observed response behavior rather than treated as equivalent failures.

---

## Wireshark Display Filters

### Explicitly Executed Filter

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

```text
Reset = Set
Acknowledgment = Set
```

This provided a direct packet-level comparison between silent timeout behavior and explicit connection refusal.

### Source-Listed Reference Filters

The original Foundation documentation also identifies the following useful display filters:

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1` | Display packets with the SYN flag set, including SYN/ACK packets |

These are documented reference filters.

The available source does not independently establish that every listed reference filter was executed during the original exercise.

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN packets without ACK |
| `tcp.flags.reset == 1 && tcp.flags.ack == 1` | Display TCP resets with the ACK flag set |
| `tcp.port == 8080 && tcp.flags.reset == 1` | Display TCP resets involving port 8080 |
| `tcp.srcport == 8080 && tcp.flags.reset == 1` | Display TCP resets originating from port 8080 |
| `tcp.port == 59270 && tcp.port == 8080` | Display TCP traffic involving both documented TCP ports |
| `tcp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display TCP traffic involving both lab servers |

The TCP port combination filter identifies traffic involving both specified port numbers.

It does not independently restrict the results to the two lab IPv4 addresses or uniquely identify a connection in a larger capture where port numbers may be reused.

These additional filters provide supplementary diagnostic references for investigating TCP connection attempts and reset behavior.

They are not presented as additional filters confirmed to have been executed during the original foundational exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Lab Cleanup

After completing the controlled exercise, the temporary TCP port 8080 UFW rule was removed from Server02.

This cleanup restored the firewall configuration without leaving the temporary test rule in place.

The original Foundation documentation confirms that the rule was removed but does not specify the exact removal command.

No additional cleanup command is attributed to the original exercise.

---

## Findings

The original documented packet analysis demonstrated:

- An initial TCP SYN directed toward TCP/8080.
- Communication from Server01 TCP port 59270 to Server02 TCP port 8080.
- A corresponding TCP RST/ACK response.
- Reversal of the IPv4 endpoint addresses and TCP ports.
- Two captured TCP packets.
- No successful TCP three-way handshake.
- No captured SYN retransmission.
- Explicit connection rejection rather than an unanswered connection attempt.
- A documented capture duration of 0.000 seconds when rounded to three decimal places.
- A direct packet-level comparison between TCP timeout and explicit connection refusal behavior.

The original host-level documentation additionally established:

- No application or service was listening on TCP/8080.
- A temporary source-specific UFW rule permitted the connection attempt.
- Netcat reported a connection refusal.
- The temporary firewall rule was removed after testing.
- A separate successful listener test demonstrated the relationship between firewall policy and application availability.

The earlier Markdown also records supplementary packet-level observations involving:

- Exact Ethernet header fields.
- Exact IPv4 header fields.
- Additional TCP header fields.
- TCP sequence and acknowledgment correlation.
- TCP option measurements.
- Exact packet lengths and capture metadata.
- A 43-microsecond response interval.
- Independent IPv4 and TCP checksum validation.

These previously recorded observations are preserved separately pending raw PCAP verification.

The documentation triple-check additionally records conditional checksum reconstruction results that are consistent with three of the previously recorded checksum values under explicitly stated assumptions.

Together, the original packet analysis and documented host-level observations establish a reference for troubleshooting TCP connection refusal.

---

## Evidence Scope and Verification

The original Wireshark Foundation and Linux Primary Lab documents support the capture inventory, communication endpoints, TCP ports, SYN and RST/ACK behavior, absence of a successful three-way handshake, Netcat connection refusal, controlled firewall configuration, destination listener verification, and firewall cleanup.

Additional packet-level observations recorded in the earlier Markdown are retained below.

These observations require verification against the original raw PCAP before being presented as independently confirmed packet-level findings.

### Previously Recorded Complete TCP Conversation

| Packet | Relative Time (s) | Source | Destination | TCP Flags | Captured Length | Observed Behavior |
|---|---:|---|---|---|---:|---|
| 1 | 0.000000 | Server01:59270 | Server02:8080 | SYN | 74 bytes | Initial connection attempt |
| 2 | 0.000043 | Server02:8080 | Server01:59270 | RST, ACK | 54 bytes | Explicit connection rejection |

The original documentation confirms the overall packet progression, total packet count, TCP ports, IPv4 endpoints, and TCP flags.

The exact timestamps, captured frame lengths, and additional numerical measurements remain subject to raw PCAP verification.

### Previously Recorded Data-Link and Protocol Fields

| Attribute | Previously Recorded Value |
|---|---|
| Data Link Protocol | Ethernet |
| Ethernet EtherType | IPv4 (0x0800) |
| Network Protocol | IPv4 |
| IPv4 Protocol Number | 6 (TCP) |
| Transport Protocol | TCP |
| TCP Application Payload | None |

The original documentation confirms IPv4 endpoint communication and TCP behavior.

The exact encoded header fields and zero-length TCP payload measurements remain subject to raw PCAP verification.

### Previously Recorded Ethernet Headers

| Field | Initial SYN | RST/ACK |
|---|---|---|
| Source MAC | 08:00:27:5f:d0:27 | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:d3:71:b3 | 08:00:27:5f:d0:27 |
| EtherType | IPv4 (0x0800) | IPv4 (0x0800) |

The recorded MAC addresses are consistent with the established lab environment.

Their presence in these specific packets and the exact Ethernet header fields remain subject to raw PCAP verification.

### Previously Recorded IPv4 Headers

| Field | Initial SYN | RST/ACK |
|---|---|---|
| Source IPv4 Address | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 Address | 192.168.50.20 | 192.168.50.10 |
| Header Length | 20 bytes | 20 bytes |
| Total Length | 60 bytes | 40 bytes |
| Identification | 0x33c6 | 0x0000 |
| Don't Fragment (DF) | Set | Set |
| Time to Live (TTL) | 64 | 64 |
| Protocol | TCP (6) | TCP (6) |
| IPv4 Header Checksum | 0x2187 | 0x5561 |

The original documentation supports the reversed IPv4 endpoints and TCP protocol.

The remaining exact IPv4 header measurements require verification against the original packet bytes.

### Previously Recorded TCP Headers

| Field | Initial SYN | RST/ACK |
|---|---|---|
| Source Port | 59270 | 8080 |
| Destination Port | 8080 | 59270 |
| Raw Sequence Number | 0x67880726 | 0x00000000 |
| Raw Acknowledgment Number | 0x00000000 | 0x67880727 |
| Header Length | 40 bytes | 20 bytes |
| Flags | SYN (0x002) | RST, ACK (0x014) |
| SYN Flag | Set | Not set |
| ACK Flag | Not set | Set |
| RST Flag | Not set | Set |
| Raw Window Size | 64240 bytes | 0 bytes |
| TCP Checksum | 0x433f | 0x549b |
| TCP Payload Length | 0 bytes | 0 bytes |

The original Foundation documentation supports both TCP ports and the SYN and RST/ACK flags.

The exact raw sequence and acknowledgment numbers, TCP header lengths, raw window sizes, checksum values, and payload lengths remain subject to raw PCAP verification.

### Previously Recorded TCP Reset Correlation

| Field | Initial SYN | RST/ACK Response |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| Source TCP Port | 59270 | 8080 |
| Destination TCP Port | 8080 | 59270 |
| Raw Sequence Number | 0x67880726 | 0x00000000 |
| Raw Acknowledgment Number | 0x00000000 | 0x67880727 |
| TCP Flags | SYN | RST, ACK |
| Raw Window Size | 64240 bytes | 0 bytes |
| TCP Payload Length | 0 bytes | 0 bytes |

The reversed IPv4 endpoints and TCP ports are explicitly supported by the original documentation.

The recorded acknowledgment number is mathematically consistent with the initial SYN sequence number plus one.

The exact numerical sequence-space correlation remains subject to raw PCAP verification.

### Previously Recorded TCP Options

| TCP Option | Initial SYN |
|---|---|
| Maximum Segment Size (MSS) | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamps | Present |
| TCP Timestamp Value | 0xe9c1c4d9 |
| Timestamp Echo Reply | 0 |
| No Operation (NOP) | Present |
| Window Scale Shift Count | 7 |

The earlier Markdown records a 40-byte initial SYN TCP header and a 20-byte RST/ACK TCP header without options.

The recorded options describe the client's previously documented connection parameter advertisements.

Because no SYN/ACK was captured, successful negotiation of the applicable TCP capabilities is not established.

The exact TCP option values, ordering, encoded bytes, and header lengths remain subject to raw PCAP verification.

### Previously Recorded Packet Length Metadata

The earlier Markdown records the following packet length observations:

| Packet | Recorded Captured Length | Recorded Original Length |
|---|---:|---:|
| Initial SYN | 74 bytes | 74 bytes |
| RST/ACK | 54 bytes | 54 bytes |

The earlier Markdown states that the captured and original lengths matched in the PCAP metadata.

The recorded component lengths are internally consistent with the previously documented 74-byte and 54-byte captured representations.

However, the original Foundation documentation does not reproduce the exact PCAP metadata.

The recorded lengths and absence of truncation relative to the capture-reported original lengths remain subject to raw PCAP verification.

### Previously Recorded IPv4 Header Checksum Validation

The earlier Markdown states that supplementary verification of the original PCAP included independent recalculation of both IPv4 header checksums.

| Packet | Recorded IPv4 Header Checksum | Historical Validation Result |
|---|---|---|
| Initial SYN | 0x2187 | Valid |
| RST/ACK | 0x5561 | Valid |

The documentation triple-check reports that both recorded checksum values match conditionally reconstructed IPv4 headers under explicitly stated assumptions.

The original Foundation documentation does not reproduce the underlying historical checksum calculations.

The historical validation results remain subject to raw PCAP verification.

### Previously Recorded TCP Checksum Validation

The earlier Markdown also states that supplementary verification included independent recalculation of both TCP checksums using the IPv4 pseudo-header and complete captured TCP segment.

| Packet | Recorded TCP Checksum | Historical Validation Result |
|---|---|---|
| Initial SYN | 0x433f | Valid |
| RST/ACK | 0x549b | Valid |

The documentation triple-check reports that the recorded RST/ACK checksum matches a conditionally reconstructed TCP segment under explicitly stated assumptions.

The initial SYN TCP checksum was not reconstructed because the exact encoded TCP option bytes and ordering were not established.

The historical validation results remain subject to raw PCAP verification.

### Historical Checksum Validation Summary

| Checksum Category | Valid | Discrepancies |
|---|---:|---:|
| IPv4 Header | 2 | 0 |
| TCP | 2 | 0 |
| Total | 4 | 0 |

The summary is internally consistent with the previously recorded checksum validation tables.

The earlier Markdown reports that all four independently evaluated checksums validated successfully.

These historical calculations have not been independently reproduced from the original packet bytes during the current documentation review.

### Conditional Checksum Reconstruction Summary

| Checksum Category | Reconstructed | Matching |
|---|---:|---:|
| IPv4 Header | 2 | 2 |
| TCP | 1 | 1 |
| Total | 3 | 3 |

The reported conditional reconstruction results support the internal consistency of the recorded header fields.

They depend on the assumptions documented in the IPv4 and TCP Checksum Analysis section.

Conditional reconstruction is not equivalent to independent verification of the original captured packet bytes.

### Previously Recorded Response Timing

| Event | Relative Time |
|---|---|
| Initial TCP SYN | 0.000000 seconds |
| RST/ACK | 0.000043 seconds |
| Response Interval | 0.043 milliseconds |
| Response Interval | 43 microseconds |

The recorded conversions and rounding are mathematically correct.

The exact timestamps and additional decimal precision remain subject to raw PCAP verification.

The response interval does not independently establish one-way network latency, isolated destination processing time, or complete Netcat execution time.

### Evidence Limitations

The original documented evidence establishes the controlled TCP connection refusal behavior and its firewall and listener-related root-cause context.

It does not independently establish:

- Every individual Ethernet header field.
- Every individual IPv4 header field.
- Every individual TCP header field.
- Exact IPv4 fragmentation fields.
- Definitive IPv4 atomic datagram classification.
- Exact TCP sequence and acknowledgment numbers.
- Exact TCP window values.
- Exact TCP option values and ordering.
- Successful negotiation of TCP options.
- The actual path MTU.
- Exact captured and original packet lengths.
- Complete capture metadata.
- Reproduced IPv4 and TCP checksum validation from the original packet bytes.
- Exact equivalence between reconstructed and captured headers.
- Exact response timing beyond the documented rounded duration.
- Actual capture timestamp accuracy.
- One-way network latency.
- Destination processing time in isolation.
- Complete Netcat execution time.
- The complete physical Ethernet transmission representation.
- Binary equivalence between historical and standardized capture filenames.

The packet capture establishes network behavior observed at its capture location.

Firewall configuration, listener inspection, and client-side diagnostic results provide complementary information for determining the controlled root cause.

---

## Troubleshooting Relevance

TCP reset analysis is useful when investigating:

- Connection refused errors.
- Unavailable or stopped network services.
- Incorrect destination service ports.
- Applications listening on an unexpected interface.
- Active firewall rejection.
- Unexpected TCP session termination.
- Differences between network reachability and application availability.

Different TCP response patterns provide different troubleshooting evidence.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN followed by SYN/ACK and ACK | Successful TCP connection establishment |
| SYN followed by repeated SYN attempts | Investigate missing connection-establishment responses |
| SYN followed by RST/ACK | Investigate connection refusal, listener state, or active rejection |
| RST during an established connection | Investigate abrupt connection termination and its surrounding context |
| Successful TCP handshake followed by application failure | Investigate application or service-layer behavior |
| Permitted connection with no listening application | Investigate destination service availability |
| Listening application with remote connection timeout | Investigate firewall policy and network path accessibility |

These observations guide troubleshooting but do not independently establish the underlying root cause.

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
| `sudo ss -lntp 'sport = :8080'` | Inspect listening TCP sockets using an exact local port filter |
| `sudo ufw status verbose` | Inspect firewall status, rules, and default policies |
| `sudo ufw status numbered` | Inspect numbered firewall rules |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 8080'` | Capture TCP traffic involving port 8080 on the lab interface |
| `systemctl status <service-name>` | Inspect the expected service when its systemd unit is known |

The service-name placeholder must be replaced with the actual systemd unit name before execution.

The command template does not establish that a specific service was identified or inspected during FND-007.

These commands provide complementary host-level evidence for investigating TCP connection refusals.

The original Linux Primary Lab Document confirms that the following listener inspection command was performed before the controlled TCP failure comparison:

```bash
sudo ss -lntp | grep ':8080'
```

The original Foundation documentation also confirms the temporary firewall rule and subsequent Netcat connection attempt:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

```bash
nc -zv 192.168.50.20 8080
```

The exact socket filter included in the supplementary command table provides a more precise alternative to the historical text-based port search.

A text search for `:8080` can also match longer port numbers beginning with 8080.

The supplementary command table does not represent additional actions claimed to have been performed during this foundational capture.

---

## Skills Demonstrated

- Wireshark packet inspection and display filtering.
- TCP connection establishment analysis.
- TCP SYN, RST, and ACK flag interpretation.
- TCP connection refusal analysis.
- Netcat connectivity testing.
- Linux TCP listener inspection.
- UFW firewall configuration and policy interpretation.
- Controlled firewall rule modification and cleanup.
- Differentiation between silent filtering and explicit connection refusal.
- Differentiation between network reachability and application availability.
- Correlation of packet-level and host-level troubleshooting evidence.
- Controlled network failure comparison.
- Interpretation of packet capture scope and evidence limitations.
- Structured network troubleshooting.
- Evidence-based technical documentation.

---

## Key Troubleshooting Takeaway

A TCP reset returned in response to an initial SYN indicates explicit rejection of the attempted connection.

A connection refusal differs from a timeout because the initiating endpoint receives an explicit response rather than waiting for a missing connection-establishment response.

An accessible destination host and a permissive firewall rule do not independently establish that an application is listening on the requested TCP port.

Verify IP addressing, interface state, routing, neighbor resolution, firewall policy, destination listener state, and application configuration before determining the cause of a connection refusal.

Distinguish an initial connection rejection from a reset occurring during an established TCP connection.

An RST/ACK acknowledging an initial SYN does not indicate successful connection establishment or acceptance of application data.

Distinguish advertised TCP connection parameters from successfully negotiated TCP capabilities.

Distinguish captured packet lengths from complete physical Ethernet frame representations.

Distinguish packet response intervals from isolated processing time, physical network latency, and complete command execution time.

Valid checksums do not independently establish successful connection establishment or the reason for a reset.

Correlate packet-level observations with host-level diagnostics to distinguish silent filtering, active rejection, and unavailable network services.

Reconcile detailed packet-level observations against the original evidence before establishing definitive technical conclusions.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**Technical Outcome:** TCP reset behavior, connection refusal, destination listener availability, controlled UFW configuration, and comparison with silent firewall filtering analyzed and documented.

**Documentation Review:** Completed.

**Evidence Verification:** Original Wireshark Foundation and Linux Primary Lab documentation reviewed. Previously recorded packet measurements and historical checksum validation results preserved. Conditional checksum reconstruction results documented separately. Exact packet timestamps, detailed Ethernet, IPv4 and TCP header fields, TCP options, packet length metadata, historical checksum validation, and capture filename equivalence remain pending raw PCAP verification.

This exercise establishes a foundational reference for troubleshooting TCP connection refusal and is not classified as a guided or independent troubleshooting ticket.
