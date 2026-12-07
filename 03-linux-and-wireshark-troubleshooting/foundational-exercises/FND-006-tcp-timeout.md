# FND-006 — TCP Timeout

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand unanswered SYN packets, TCP retransmission behavior, connection timeouts, and silent firewall filtering.

Establish a packet-level reference for distinguishing a TCP timeout from an explicit connection refusal by correlating network traffic with firewall configuration, destination listener availability, and client-side diagnostic results.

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
| Previously Recorded Source TCP Port | 38890 |
| Destination TCP Port | 8080 |
| Traffic Generation Utility | Netcat (nc) |
| Host Firewall | UFW |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

The MAC addresses are consistent with the established lab environment. Their presence in these specific packets and the exact temporary source TCP port remain subject to raw PCAP verification.

---

## Controlled Lab Conditions

At the time of the test, Server02's UFW configuration did not permit the attempted inbound TCP connection to port 8080.

No application or service was listening on TCP/8080.

The controlled exercise was designed to demonstrate the packet behavior associated with a silently dropped TCP connection attempt.

### Destination Listener Verification

The original Linux Primary Lab Document records the following command being executed on Server02 before the controlled TCP failure comparison:

```bash
sudo ss -lntp | grep ':8080'
```

The documented result established that no service was listening on TCP/8080.

### Firewall Conditions

| Condition | Documented State |
|---|---|
| Host Firewall | UFW active |
| Default Incoming Policy | DENY |
| Inbound TCP/8080 | Not permitted for the attempted connection |
| TCP/8080 Application Listener | Not present |
| Expected Failure Pattern | Silent filtering and connection timeout |

The original lab documentation identifies UFW filtering as the cause of the observed timeout.

The absence of a listening application was an additional controlled condition.

This host-level context is important because unanswered TCP SYN packets alone cannot establish that a firewall caused the connection failure.

---

## Traffic Generation

The following command was executed on Server01:

```bash
nc -zv 192.168.50.20 8080
```

| Option | Purpose |
|---|---|
| `-z` | Test connection availability without exchanging application data |
| `-v` | Enable verbose output |

Server01 eventually reported:

```text
Connection timed out
```

The connection attempt did not successfully establish a TCP connection with Server02.

The Netcat output provides host-level evidence of the unsuccessful connection attempt.

The complete duration of the Netcat connection attempt is not established by the available documentation.

---

## Capture Details

| Attribute | Value |
|---|---|
| Exercise Classification | Foundational Packet Analysis |
| Historical Capture Filename | 06-tcp-timeout-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_06_TCP_Timeout_Server01_Server02.pcap |
| Packets Captured | 2 |
| Documented Capture Duration | 1.013 seconds |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Destination TCP Port | 8080 |
| SYN Packets Without ACK | 2 |
| SYN/ACK Packets | 0 |
| RST Packets | 0 |
| Successful TCP Connection Establishment | Not observed |

The capture contains an initial TCP SYN followed by a retransmitted SYN approximately one second later.

No corresponding response from Server02 appears within the captured packet sequence.

The original Foundation documentation identifies both the historical and standardized capture filenames.

The exact capture duration of 1.012608 seconds recorded in the earlier Markdown, detailed data-link and protocol header fields, and binary equivalence between the two capture filenames remain subject to raw PCAP verification.

---

## Packet Analysis

### Documented TCP Conversation

The original Foundation documentation confirms the following packet progression:

| Packet | Source | Destination | TCP Flags | Observed Behavior |
|---|---|---|---|---|
| 1 | Server01 | Server02:8080 | SYN | Initial connection attempt |
| 2 | Server01 | Server02:8080 | SYN | SYN retransmission |

Both packets travel from Server01 to Server02.

No reverse-direction TCP response was captured.

The complete packet conversation, including previously recorded timestamps, temporary source port, and captured frame lengths, is preserved in the Evidence Scope and Verification section.

### Initial TCP SYN — Packet 1

Server01 initiates a TCP connection attempt toward Server02 on destination port 8080.

The SYN flag indicates an attempt to initiate a TCP connection and synchronize TCP sequence numbers.

Under normal successful connection establishment, the destination responds with SYN/ACK.

No corresponding SYN/ACK or RST appears in this capture.

The previously recorded Ethernet, IPv4, and TCP header fields for packet 1 are preserved in the Evidence Scope and Verification section.

### TCP SYN Retransmission — Packet 2

Approximately one second after the initial SYN, Server01 sends another SYN.

The original Foundation documentation explicitly identifies the second packet as a SYN retransmission.

The retransmission demonstrates that the expected TCP connection-establishment response was not observed before the client retransmitted its SYN.

The previously recorded connection parameters and initial sequence number provide additional supporting evidence for the retransmission classification.

However, the exact numerical fields remain subject to raw PCAP verification.

A TCP retransmission does not necessarily reproduce every original network and transport-layer header field.

Fields such as IPv4 Identification, TCP timestamps, and checksums can change while the TCP sequence number and connection parameters remain unchanged.

---

## TCP Retransmission Correlation

The original Foundation documentation confirms that the second captured packet represents a retransmission of the initial SYN.

The earlier Markdown records matching values for:

- Source IPv4 address.
- Destination IPv4 address.
- Source TCP port.
- Destination TCP port.
- Initial TCP sequence number.
- SYN flag.
- TCP payload length.

The earlier Markdown also records differences in:

- IPv4 Identification.
- IPv4 header checksum.
- TCP timestamp value.
- TCP checksum.

The matching connection parameters and initial sequence number are consistent with retransmission of the original connection-establishment request.

The differing header fields are consistent with a newly transmitted IP packet rather than a byte-for-byte duplicate of the initial packet.

The complete numerical correlation table is preserved in the Evidence Scope and Verification section.

### TCP Sequence Space

A TCP SYN consumes one sequence number even when the segment contains no application payload.

A destination accepting the connection attempt would normally acknowledge the client's initial sequence number plus one in its SYN/ACK response.

The earlier Markdown records the initial raw sequence number as:

```text
0xe0957d66
```

The corresponding theoretical acknowledgment number would be:

```text
0xe0957d67
```

This is a protocol calculation based on the previously recorded sequence number.

No corresponding acknowledgment was observed in the documented timeout capture.

### TCP Acknowledgment Field

The earlier Markdown records a raw acknowledgment number of zero in both SYN packets.

Because the ACK flag is not set, the acknowledgment number field is not meaningful as an acknowledgment of received TCP sequence space.

The raw field value must be interpreted together with the associated TCP flags.

The exact sequence and acknowledgment field values remain subject to raw PCAP verification.

---

## TCP Options Analysis

The earlier Markdown records supplementary inspection of TCP options contained in both SYN packets.

| TCP Option | Previously Recorded Value |
|---|---|
| Maximum Segment Size (MSS) | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamps | Present |
| Timestamp Echo Reply | 0 |
| No Operation (NOP) | Present |
| Window Scale Shift Count | 7 |

The original Foundation documentation does not reproduce these individual TCP option measurements.

The recorded option values remain subject to raw PCAP verification.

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

The presence of this option in an initial SYN does not independently establish that selective acknowledgment was successfully enabled for the connection.

### TCP Timestamps

The TCP timestamp option supports mechanisms such as:

- Round-trip time measurement.
- Protection against wrapped sequence numbers.

The previously recorded timestamp values are:

| Packet | TCP Timestamp Value |
|---|---|
| Initial SYN | 0xe9b7b926 |
| Retransmitted SYN | 0xe9b7bd1a |

The recorded difference is:

```text
0xe9b7bd1a - 0xe9b7b926 = 0x03f4

0x03f4 = 1012 timestamp units
```

TCP timestamp units are implementation-dependent.

The difference alone does not establish the exact timestamp clock frequency or an elapsed duration of 1012 milliseconds.

TCP timestamp counter values and packet capture timestamps represent separate measurements.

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

### Advertised Versus Negotiated TCP Options

The initial SYN can advertise connection parameters and supported TCP capabilities.

However, no corresponding SYN/ACK was captured during this exercise.

The available evidence therefore does not establish:

- The destination's MSS advertisement.
- Successful TCP window scaling negotiation.
- Successful TCP timestamp negotiation.
- Selective acknowledgment support in both communication directions.
- Successful TCP connection establishment.

The previously recorded options describe the client's advertisements rather than a fully established TCP connection.

---

## Packet Length Analysis

The earlier Markdown records both captured packets as 74 bytes.

| Protocol Component | Previously Recorded Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| Fixed TCP Header | 20 bytes |
| TCP Options | 20 bytes |
| TCP Application Payload | 0 bytes |
| Total Captured Length | 74 bytes |

The recorded component lengths are mathematically consistent.

### TCP Header Length

```text
20-byte fixed TCP header
+ 20 bytes of TCP options
= 40-byte TCP header
```

### IPv4 Total Length

```text
20-byte IPv4 header
+ 40-byte TCP header
+ 0 bytes of TCP application payload
= 60-byte IPv4 packet
```

### Captured Ethernet Length

```text
14-byte Ethernet header
+ 60-byte IPv4 packet
= 74-byte captured representation
```

These calculations are consistent with the previously recorded IPv4 Total Length and TCP Header Length fields.

The breakdown assumes an untagged Ethernet representation without an included Ethernet Frame Check Sequence (FCS).

The calculations establish internal mathematical consistency rather than independent verification of the actual captured packet bytes.

### Captured Length Versus Original Packet Length

The earlier Markdown states that both captured packet lengths matched their original packet lengths recorded in the PCAP metadata.

Matching captured and original packet lengths would indicate that the packet was not truncated relative to the original length reported by the capture mechanism.

It would not independently establish that every physical transmission component was captured.

Ethernet FCS, preamble, start frame delimiter, and other physical transmission overhead must be distinguished from the captured packet representation.

The exact captured lengths, original packet lengths, and absence of capture truncation remain subject to raw PCAP verification.

---

## IPv4 and TCP Checksum Analysis

The earlier Markdown records supplementary independent recalculation of both IPv4 header checksums and both TCP checksums.

The original Foundation documentation does not reproduce the checksum values or the independent validation procedure.

The historical checksum values and validation results are preserved in the Evidence Scope and Verification section.

### IPv4 Header Checksum

The IPv4 header checksum covers the IPv4 header rather than the complete IPv4 packet.

It provides an error-detection mechanism for the fields contained within that header.

The previously recorded IPv4 Identification and header checksum values differ between the initial SYN and the retransmitted SYN.

### TCP Checksum

The TCP checksum calculation for IPv4 communication includes:

- IPv4 pseudo-header.
- TCP header.
- TCP options.
- TCP payload, when present.

The IPv4 pseudo-header incorporates relevant source and destination addressing, protocol, and TCP length information.

The previously recorded TCP timestamp and checksum values differ between the initial SYN and the retransmitted SYN.

### Checksum Difference Consistency

The previously recorded IPv4 Identification values are:

```text
Initial SYN:       0x4940
Retransmitted SYN: 0x4941
```

The recorded difference is:

```text
0x4941 - 0x4940 = 0x0001
```

The corresponding recorded IPv4 checksum values are:

```text
Initial SYN:       0x0c0d
Retransmitted SYN: 0x0c0c
```

The checksum decreases by:

```text
0x0c0d - 0x0c0c = 0x0001
```

The previously recorded TCP timestamp values are:

```text
Initial SYN:       0xe9b7b926
Retransmitted SYN: 0xe9b7bd1a
```

The recorded timestamp difference is:

```text
0xe9b7bd1a - 0xe9b7b926 = 0x03f4
```

The corresponding recorded TCP checksum values are:

```text
Initial SYN:       0xaf4a
Retransmitted SYN: 0xab56
```

The recorded checksum decreases by:

```text
0xaf4a - 0xab56 = 0x03f4
```

These numerical relationships are consistent with one's-complement checksum behavior, assuming the other relevant checksum-covered fields remain unchanged.

However, the relationships do not independently establish that the complete checksums are valid or that the identified field changes were the only causes of the checksum differences.

Complete checksum validation requires inspection of the original packet bytes.

### Checksum Interpretation

A valid checksum indicates that no corruption was detected by the checksum calculation within its coverage.

It does not independently establish:

- Successful packet delivery.
- Destination acceptance.
- Successful TCP connection establishment.
- Cryptographic authenticity.
- The absence of every possible transmission error.
- The reason for a missing TCP response.

Even if the historical checksum validation results are reproduced successfully, valid checksums alone would not explain why no corresponding TCP response was captured.

---

## Retransmission Timing

The original Foundation documentation records a capture duration of approximately 1.013 seconds.

The capture contains an initial SYN followed by a retransmitted SYN.

The earlier Markdown records the following exact timestamps:

| Event | Previously Recorded Relative Time |
|---|---:|
| Initial TCP SYN | 0.000000 seconds |
| Retransmitted TCP SYN | 1.012608 seconds |
| Retransmission Interval | 1012.608 milliseconds |

The recorded conversion is mathematically correct.

```text
1.012608 seconds = 1012.608 milliseconds
```

Rounded to three decimal places in seconds, the previously recorded duration equals the original Foundation inventory duration of 1.013 seconds.

An approximately one-second retransmission interval is consistent with common initial TCP retransmission timeout behavior.

However, the observed interval does not independently establish the exact configured retransmission timer.

Retransmission timing can depend on operating system behavior, timer scheduling, TCP implementation, and other conditions.

### Retransmission Interval Versus Network RTT

The interval between the two SYN packets is not a measured network round-trip time because no corresponding response was captured.

A retransmission interval describes the elapsed time between transmissions rather than the time required for a packet and its corresponding response to traverse the network.

### Capture Duration Versus Connection Timeout

The documented capture duration does not establish the complete duration of the Netcat connection attempt.

The original Netcat output separately confirms that the connection eventually timed out.

The saved Foundation capture contains two packets.

The broader Linux Primary Lab Document describes repeated SYN transmissions using an illustrative sequence containing additional SYN entries.

These observations can represent different observation intervals.

The saved FND-006 capture does not establish:

- The complete retransmission schedule.
- The total number of SYN transmissions throughout the connection attempt.
- The complete Netcat timeout duration.
- Whether additional retransmissions occurred outside the saved capture interval.

The exact timestamps and additional decimal precision remain subject to raw PCAP verification.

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

It is a reference example rather than the observed outcome of FND-006.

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

A successful TCP three-way handshake was not observed in this capture.

The absence of corresponding SYN/ACK and RST responses distinguishes the documented packet pattern from successful TCP connection establishment and explicit TCP connection refusal.

The capture ends with the retransmitted SYN and does not establish how long the client continued waiting afterward.

---

## Firewall Filtering and Root Cause

The original Foundation and Linux Primary Lab documents identify Server02's UFW configuration as the cause of the controlled timeout.

The packet capture supports the documented failure symptom by showing:

- An initial outbound TCP SYN.
- No corresponding SYN/ACK.
- No corresponding TCP RST.
- A retransmitted SYN.

A firewall configured to silently drop traffic can produce this pattern because the initiating endpoint receives no explicit TCP rejection.

### Additional Host-Level Evidence

The original Linux Primary Lab Document confirms:

- UFW was configured to block the attempted inbound TCP/8080 connection.
- No service was listening on TCP/8080.
- Netcat reported a connection timeout.
- tcpdump displayed repeated SYN transmissions without a corresponding response.
- A blocked TCP/8080 connection generated a UFW BLOCK event during the broader lab testing.

The documented firewall event contained:

- Source IP address.
- Destination IP address.
- Destination port.
- Protocol.
- Timestamp.

This provides additional evidence of firewall filtering during the broader controlled TCP/8080 testing.

However, the available documentation does not establish that the particular UFW BLOCK event corresponds directly to either of the two packets in the saved FND-006 capture.

The exact firewall log entry is therefore not reconstructed or presented as packet-specific evidence.

### Alternative Causes of Unanswered SYN Packets

Outside this controlled lab, the same packet pattern may occur because of:

- Network path failures.
- Incorrect routing.
- Packet loss.
- An unavailable destination host.
- Filtering elsewhere along the network path.
- Return-path connectivity failures.
- Other conditions preventing the expected TCP response.

The packet capture establishes the observed TCP behavior at its capture location.

The documented firewall configuration and host-level observations provide the controlled lab's root-cause context.

The capture alone does not establish the exact point at which a packet was dropped or whether the destination received the original SYN.

---

## TCP Timeout vs. Connection Refusal

The original Foundation documentation establishes a controlled comparison between silent firewall filtering and an explicit TCP reset.

After the timeout test, a temporary UFW rule was added on Server02:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

This rule permitted Server01 to reach TCP/8080.

No application was started before the subsequent connection refusal test.

Server01 repeated:

```bash
nc -zv 192.168.50.20 8080
```

The subsequent result was:

```text
Connection refused
```

The separate FND-007 capture documents the corresponding SYN and RST/ACK packet sequence.

The temporary TCP/8080 firewall rule was removed after testing, restoring the established firewall baseline.

### Controlled Failure Comparison

| Attribute | FND-006 — TCP Timeout | FND-007 — TCP Reset |
|---|---|---|
| Initial Client SYN | Present | Present |
| Corresponding SYN/ACK | Absent | Absent |
| Explicit TCP Reset | Not observed | RST/ACK observed |
| Firewall Condition | Attempted connection blocked | Server01 permitted |
| TCP/8080 Listener | Not present | Not present |
| Client Result | Connection timed out | Connection refused |

The firewall condition changed between the two tests while the absence of a listening application remained unchanged.

In the controlled timeout test, UFW silently blocked the attempted connection.

In the subsequent refusal test, UFW permitted the connection attempt to reach Server02's TCP stack, but no application was listening on TCP/8080.

Server02 consequently returned a TCP reset.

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

An explicit reset does not universally establish that no service is listening because active firewall rejection and other conditions can also generate resets.

The explicit reset pattern is examined separately in FND-007.

---

## Wireshark Display Filters

The original Foundation documentation identifies the following useful display filters:

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN packets without ACK, including SYN retransmissions |
| `tcp.analysis.retransmission` | Display packets identified by Wireshark as TCP retransmissions |

These are documented reference filters.

The available source does not independently establish that every listed reference filter was executed during the original exercise.

### Documented Reset Comparison

The original Foundation documentation explicitly records the following filter being applied to the timeout capture:

```text
tcp.flags.reset == 1
```

Observed result:

```text
0 packets
```

The same filter identified packet 2 in the separate FND-007 reset capture.

| Capture | Documented Reset Filter Result |
|---|---|
| FND-006 — TCP Timeout | 0 packets |
| FND-007 — TCP Reset | 1 packet |

This provides a direct comparison between the two documented failure patterns.

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.dstport == 8080 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN attempts directed toward TCP port 8080 |
| `tcp.port == 8080 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display SYN/ACK packets involving TCP port 8080 |
| `tcp.port == 8080 && tcp.flags.reset == 1` | Display TCP resets involving port 8080 |
| `tcp.port == 38890 && tcp.port == 8080` | Display TCP traffic involving both previously recorded TCP ports |
| `tcp.port == 8080 && tcp.analysis.retransmission` | Display packets identified as TCP retransmissions involving port 8080 |
| `tcp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display TCP traffic involving both lab servers |

The TCP port combination filter identifies traffic involving both specified port numbers.

It does not independently restrict the results to the two lab IP addresses or uniquely identify a connection in a larger capture where port numbers may be reused.

The exact temporary source port of 38890 remains subject to raw PCAP verification.

These additional filters provide supplementary diagnostic references and are not presented as additional filters confirmed to have been executed during the original foundational exercise.

### Wireshark Retransmission Analysis

Wireshark's TCP analysis fields are generated from its interpretation of the captured packet sequence.

The `tcp.analysis.retransmission` field is not an actual TCP header flag.

Retransmission classification can depend on:

- Capture completeness.
- Packet ordering.
- TCP analysis preferences.
- Availability of preceding connection information.

Matching connection parameters and sequence numbers can provide supporting evidence independently of the generated retransmission label.

The exact previously recorded sequence numbers remain subject to raw PCAP verification.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The original documented packet analysis demonstrated:

- An unsuccessful TCP connection attempt toward TCP/8080.
- An initial TCP SYN followed by a SYN retransmission.
- Communication from Server01 toward Server02.
- Two captured SYN packets without ACK.
- No captured SYN/ACK responses.
- No captured TCP reset responses.
- No successful TCP three-way handshake within the captured interval.
- A documented capture duration of approximately 1.013 seconds.
- A direct packet-level comparison between timeout and explicit connection refusal behavior.

The original host-level documentation additionally established:

- Netcat reported a connection timeout.
- Server02 had no application listening on TCP/8080.
- Server02's UFW configuration blocked the attempted inbound connection.
- A temporary source-specific firewall rule permitted the subsequent connection attempt.
- The subsequent attempt returned a connection refusal while no application was listening.
- The temporary firewall rule was removed after testing.
- Firewall logging provided additional evidence of blocked TCP/8080 traffic during the broader lab activities.

Together, the packet analysis and documented host-level observations establish a reference for troubleshooting silent TCP connection failures.

Previously recorded exact packet measurements, TCP options, checksum validation results, and packet metadata observations are preserved separately pending raw evidence verification.

---

## Evidence Scope and Verification

The original Wireshark Foundation and Linux Primary Lab documents support the capture inventory, communication endpoints, TCP destination port, SYN retransmission behavior, absence of corresponding SYN/ACK and RST responses, Netcat timeout, destination listener verification, and controlled firewall filtering.

Additional packet-level observations recorded in the earlier Markdown are retained below.

These observations require verification against the original raw PCAP before being presented as independently confirmed packet-level findings.

### Previously Recorded Complete TCP Conversation

| Packet | Relative Time (s) | Source | Destination | TCP Flags | Captured Length | Observed Behavior |
|---|---:|---|---|---|---:|---|
| 1 | 0.000000 | Server01:38890 | Server02:8080 | SYN | 74 bytes | Initial connection attempt |
| 2 | 1.012608 | Server01:38890 | Server02:8080 | SYN | 74 bytes | SYN retransmission |

The original documentation confirms the overall packet progression and total packet count.

The exact source port, timestamps, captured frame lengths, and additional numerical measurements remain subject to raw PCAP verification.

### Previously Recorded Data-Link and Protocol Fields

| Attribute | Previously Recorded Value |
|---|---|
| Data Link Protocol | Ethernet |
| Ethernet EtherType | IPv4 (0x0800) |
| Network Protocol | IPv4 |
| IPv4 Protocol Number | 6 (TCP) |
| Transport Protocol | TCP |
| TCP Application Payload | None |

The original documentation confirms IPv4 endpoint communication and TCP SYN behavior.

The exact encoded header fields and zero-length TCP payload measurements remain subject to raw PCAP verification.

### Previously Recorded Ethernet Headers

| Field | Initial SYN | Retransmitted SYN |
|---|---|---|
| Source MAC | 08:00:27:5f:d0:27 | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 | 08:00:27:d3:71:b3 |
| EtherType | IPv4 (0x0800) | IPv4 (0x0800) |

The recorded MAC addresses are consistent with the established lab environment.

Their presence in these specific packets and the exact Ethernet header fields remain subject to raw PCAP verification.

### Previously Recorded IPv4 Headers

| Field | Initial SYN | Retransmitted SYN |
|---|---|---|
| Source IPv4 Address | 192.168.50.10 | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 | 192.168.50.20 |
| Header Length | 20 bytes | 20 bytes |
| Total Length | 60 bytes | 60 bytes |
| Identification | 0x4940 | 0x4941 |
| Don't Fragment (DF) | Set | Set |
| Time to Live (TTL) | 64 | 64 |
| Protocol | TCP (6) | TCP (6) |
| IPv4 Header Checksum | 0x0c0d | 0x0c0c |

The original documentation supports the communication endpoints and TCP protocol.

The remaining exact IPv4 header measurements require verification against the original packet bytes.

### Previously Recorded TCP Headers

| Field | Initial SYN | Retransmitted SYN |
|---|---|---|
| Source Port | 38890 | 38890 |
| Destination Port | 8080 | 8080 |
| Raw Sequence Number | 0xe0957d66 | 0xe0957d66 |
| Raw Acknowledgment Number | 0 | 0 |
| Header Length | 40 bytes | 40 bytes |
| Flags | SYN (0x002) | SYN (0x002) |
| SYN Flag | Set | Set |
| ACK Flag | Not set | Not set |
| RST Flag | Not set | Not set |
| Raw Window Size | 64240 bytes | 64240 bytes |
| TCP Checksum | 0xaf4a | 0xab56 |
| TCP Payload Length | 0 bytes | 0 bytes |

The original Foundation documentation supports the destination port and SYN retransmission behavior.

The exact source port, raw sequence and acknowledgment numbers, TCP header lengths, raw window sizes, checksum values, and payload lengths remain subject to raw PCAP verification.

### Previously Recorded Retransmission Correlation

| Field | Initial SYN | Retransmitted SYN |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.20 |
| Source TCP Port | 38890 | 38890 |
| Destination TCP Port | 8080 | 8080 |
| Raw Sequence Number | 0xe0957d66 | 0xe0957d66 |
| TCP Flags | SYN | SYN |
| TCP Payload Length | 0 bytes | 0 bytes |
| IPv4 Identification | 0x4940 | 0x4941 |
| IPv4 Header Checksum | 0x0c0d | 0x0c0c |
| TCP Timestamp Value | 0xe9b7b926 | 0xe9b7bd1a |
| TCP Checksum | 0xaf4a | 0xab56 |

The recorded matching connection parameters and initial sequence number are consistent with the source-confirmed retransmission behavior.

The differing header values are consistent with retransmission without byte-for-byte duplication of every header field.

The exact numerical correlation remains subject to raw PCAP verification.

### Previously Recorded TCP Options

| TCP Option | Initial SYN | Retransmitted SYN |
|---|---|---|
| Maximum Segment Size (MSS) | 1460 bytes | 1460 bytes |
| Selective Acknowledgment Permitted | Present | Present |
| TCP Timestamps | Present | Present |
| TCP Timestamp Value | 0xe9b7b926 | 0xe9b7bd1a |
| Timestamp Echo Reply | 0 | 0 |
| No Operation (NOP) | Present | Present |
| Window Scale Shift Count | 7 | 7 |

The recorded options describe the client's previously documented connection parameter advertisements.

Because no SYN/ACK was captured, successful negotiation of the applicable TCP capabilities is not established.

The exact TCP option values and their presence in both packets remain subject to raw PCAP verification.

### Previously Recorded Packet Length Metadata

The earlier Markdown records the following packet length observations:

| Packet | Recorded Captured Length | Recorded Original Length |
|---|---:|---:|
| Initial SYN | 74 bytes | 74 bytes |
| Retransmitted SYN | 74 bytes | 74 bytes |

The earlier Markdown states that the captured and original lengths matched in the PCAP metadata.

The recorded component lengths are internally consistent with the previously documented 74-byte captured representation.

However, the original Foundation documentation does not reproduce the exact PCAP metadata.

The recorded lengths and absence of truncation relative to the capture-reported original lengths remain subject to raw PCAP verification.

### Previously Recorded IPv4 Header Checksum Validation

The earlier Markdown states that supplementary verification of the original PCAP included independent recalculation of both IPv4 header checksums.

| Packet | Recorded IPv4 Header Checksum | Historical Validation Result |
|---|---|---|
| Initial SYN | 0x0c0d | Valid |
| Retransmitted SYN | 0x0c0c | Valid |

The previously recorded checksum differences are mathematically consistent with the recorded change in IPv4 Identification, assuming the other relevant header fields remain unchanged.

The original Foundation documentation does not reproduce the underlying checksum calculations.

The historical validation results remain subject to raw PCAP verification.

### Previously Recorded TCP Checksum Validation

The earlier Markdown also states that supplementary verification included independent recalculation of both TCP checksums using the IPv4 pseudo-header and complete captured TCP segment.

| Packet | Recorded TCP Checksum | Historical Validation Result |
|---|---|---|
| Initial SYN | 0xaf4a | Valid |
| Retransmitted SYN | 0xab56 | Valid |

The previously recorded checksum differences are mathematically consistent with the recorded change in TCP timestamp value, assuming the other relevant checksum-covered fields remain unchanged.

The original Foundation documentation does not reproduce the underlying checksum calculations.

The historical validation results remain subject to raw PCAP verification.

### Historical Checksum Validation Summary

| Checksum Category | Valid | Discrepancies |
|---|---:|---:|
| IPv4 Header | 2 | 0 |
| TCP | 2 | 0 |
| Total | 4 | 0 |

The summary is internally consistent with the previously recorded checksum validation tables.

The earlier Markdown reports that all four independently evaluated checksums validated successfully.

However, these historical calculations have not been independently reproduced during the current documentation review.

The original raw PCAP is required to reproduce the complete checksum calculations.

### Previously Recorded Retransmission Timing

| Event | Relative Time |
|---|---:|
| Initial TCP SYN | 0.000000 seconds |
| Retransmitted TCP SYN | 1.012608 seconds |
| Retransmission Interval | 1012.608 milliseconds |

The recorded conversion and rounding are mathematically correct.

The exact timestamps and additional decimal precision remain subject to raw PCAP verification.

The retransmission interval does not establish the complete connection timeout duration, complete retransmission schedule, or network round-trip time.

### Evidence Limitations

The original documented evidence establishes the controlled TCP timeout behavior and its firewall-related root-cause context.

It does not independently establish:

- The exact temporary source TCP port.
- Every individual Ethernet header field.
- Every individual IPv4 header field.
- Every individual TCP header field.
- Exact TCP sequence and acknowledgment numbers.
- Exact TCP option values.
- Successful negotiation of TCP options.
- The actual path MTU.
- The exact TCP timestamp clock frequency.
- Exact captured and original packet lengths.
- Complete capture metadata.
- Reproduced IPv4 and TCP checksum validation.
- Definitive causation of every checksum difference.
- Exact retransmission timing beyond the documented rounded duration.
- The exact configured TCP retransmission timer.
- The complete retransmission schedule.
- The complete connection timeout duration.
- A measured network round-trip time.
- Exact correlation between the documented UFW BLOCK event and the two saved packets.
- The complete physical transmission representation.
- Binary equivalence between historical and standardized capture filenames.

The packet capture establishes network behavior observed at its capture location.

Firewall configuration, listener inspection, client-side diagnostic results, and additional host-level evidence provide complementary information for determining the controlled root cause.

---

## Troubleshooting Relevance

TCP timeout analysis is useful when investigating:

- Unreachable network services.
- Firewall filtering.
- Incorrect network routing.
- Network path interruptions.
- Unanswered TCP connection attempts.
- TCP retransmission behavior.
- Destination listener availability.
- Destination or return-path connectivity failures.

Different packet patterns provide different troubleshooting evidence.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN followed by SYN/ACK and ACK | Successful TCP connection establishment |
| SYN followed by repeated SYN attempts | Investigate missing connection-establishment responses |
| SYN followed by RST/ACK | Investigate connection refusal or active rejection |
| Successful TCP handshake followed by application failure | Investigate application or service-layer behavior |
| Valid checksums with unanswered SYN packets | Check reachability, filtering, routing, and destination behavior |
| Listening application with remote connection timeout | Investigate firewall policy and network path accessibility |
| Permitted connection with no listening application | Investigate destination service availability |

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
| `sudo ufw status numbered` | Inspect numbered UFW rules |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 8080'` | Capture TCP traffic involving port 8080 on the lab interface |
| `sudo journalctl -k --no-pager` | Inspect kernel journal messages, including firewall events when logged |

These commands provide complementary host-level evidence for investigating TCP connection failures.

The original Linux Primary Lab Document confirms that the following listener inspection command was performed:

```bash
sudo ss -lntp | grep ':8080'
```

The original Foundation and Linux Primary Lab documents also confirm the Netcat connection attempt:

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
- TCP SYN flag interpretation.
- TCP retransmission identification.
- Unanswered TCP connection analysis.
- Netcat connectivity testing.
- Linux TCP listener inspection.
- UFW firewall policy interpretation.
- Correlation of packet-level and host-level troubleshooting evidence.
- Differentiation between firewall filtering and destination listener availability.
- Differentiation between TCP timeouts and explicit connection refusals.
- Controlled network failure comparison.
- Interpretation of packet capture scope and evidence limitations.
- Structured network troubleshooting.
- Evidence-based technical documentation.

---

## Key Troubleshooting Takeaway

Repeated TCP SYN packets without a corresponding SYN/ACK or RST indicate that the expected TCP connection-establishment response was not observed.

A silent firewall drop is one possible explanation, but unanswered SYN packets alone do not establish the exact root cause.

Verify IP addressing, interface state, routing, neighbor resolution, firewall policy, and destination listener state before determining why a TCP connection attempt failed.

Successful host reachability does not independently establish that a particular TCP service is accessible.

A listening application can be blocked by firewall policy, while a permitted connection can still fail because no application is listening.

Distinguish advertised TCP connection parameters from successfully negotiated TCP capabilities.

Distinguish retransmission timing from network round-trip time and complete connection timeout duration.

Valid checksums do not independently establish successful packet delivery or destination acceptance.

When possible, correlate packet captures from both endpoints with host-level diagnostics to determine where communication stops.

Distinguish a TCP timeout from an explicit connection refusal rather than treating all unsuccessful connection attempts as the same failure condition.

Reconcile detailed packet-level observations against the original evidence before establishing definitive technical conclusions.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**Technical Outcome:** TCP timeout behavior, SYN retransmission, controlled UFW filtering, destination listener availability, and timeout-versus-refusal behavior analyzed and documented.

**Documentation Review:** Completed.

**Evidence Verification:** Original Wireshark Foundation and Linux Primary Lab documentation reviewed. Exact packet timestamps, temporary source port, detailed Ethernet, IPv4 and TCP header fields, TCP options, packet length metadata, historical checksum validation, and capture filename equivalence remain pending raw PCAP verification.

This exercise establishes a foundational reference for troubleshooting silent TCP connection failures and is not classified as a guided or independent troubleshooting ticket.
