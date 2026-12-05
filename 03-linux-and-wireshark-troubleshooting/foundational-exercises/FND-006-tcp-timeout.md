
# FND-006 — TCP Timeout

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand unanswered SYN packets, TCP retransmission behavior, connection timeouts, and silent firewall filtering.

Establish a packet-level reference for distinguishing a TCP timeout from an explicit connection refusal.

## Lab Environment

| Component | Configuration |
|---|---|
| Source Device | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Source MAC Address | 08:00:27:5f:d0:27 |
| Destination Device | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Destination MAC Address | 08:00:27:d3:71:b3 |
| Source TCP Port | 38890 |
| Destination TCP Port | 8080 |
| Traffic Generation Utility | Netcat (nc) |
| Host Firewall | UFW |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

## Controlled Lab Conditions

At the time of the test, Server02's UFW configuration did not permit the attempted inbound TCP connection to port 8080.

The controlled exercise was designed to demonstrate the packet behavior associated with a silently dropped TCP connection attempt.

The original lab documentation identifies UFW filtering as the cause of the observed timeout.

This host-level context is important because unanswered TCP SYN packets alone cannot establish that a firewall caused the connection failure.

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

The connection attempt did not successfully establish a TCP session with Server02.

## Capture Details

| Attribute | Value |
|---|---|
| PCAP Filename | Foundation_06_TCP_Timeout_Server01_Server02.pcap |
| Packets Captured | 2 |
| Capture Duration | 1.012608 seconds |
| Data Link Protocol | Ethernet |
| Ethernet EtherType | IPv4 (0x0800) |
| Network Protocol | IPv4 |
| IPv4 Protocol Number | 6 (TCP) |
| Transport Protocol | TCP |
| Destination TCP Port | 8080 |
| SYN Packets Without ACK | 2 |
| SYN/ACK Packets | 0 |
| RST Packets | 0 |
| TCP Application Payload | None |

The capture contains an initial TCP SYN followed by a retransmitted SYN approximately one second later.

No corresponding response from Server02 appears within the captured packet sequence.

## Packet Analysis

### Complete Captured TCP Conversation

| Packet | Relative Time (s) | Source | Destination | TCP Flags | Captured Length | Observed Behavior |
|---|---:|---|---|---|---:|---|
| 1 | 0.000000 | Server01:38890 | Server02:8080 | SYN | 74 bytes | Initial connection attempt |
| 2 | 1.012608 | Server01:38890 | Server02:8080 | SYN | 74 bytes | SYN retransmission |

Both packets travel from Server01 to Server02.

No reverse-direction TCP response was captured.

### Initial TCP SYN — Packet 1

Server01 initiates a TCP connection attempt toward Server02 on destination port 8080.

#### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| EtherType | IPv4 (0x0800) |

#### IPv4 Header

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Header Length | 20 bytes |
| Total Length | 60 bytes |
| Identification | 0x4940 |
| Don't Fragment (DF) | Set |
| Time to Live (TTL) | 64 |
| Protocol | TCP (6) |
| IPv4 Header Checksum | 0x0c0d |

#### TCP Header

| Field | Observed Value |
|---|---|
| Source Port | 38890 |
| Destination Port | 8080 |
| Raw Sequence Number | 0xe0957d66 |
| Raw Acknowledgment Number | 0 |
| Header Length | 40 bytes |
| Flags | SYN (0x002) |
| SYN Flag | Set |
| ACK Flag | Not set |
| RST Flag | Not set |
| Raw Window Size | 64240 bytes |
| TCP Checksum | 0xaf4a |
| TCP Payload Length | 0 bytes |

The SYN flag indicates an attempt to initiate a TCP connection.

Under normal successful connection establishment, the destination responds with SYN/ACK.

No corresponding SYN/ACK or RST appears in this capture.

### TCP SYN Retransmission — Packet 2

Approximately one second after the initial SYN, Server01 sends another SYN using the same connection parameters.

#### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| EtherType | IPv4 (0x0800) |

#### IPv4 Header

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Header Length | 20 bytes |
| Total Length | 60 bytes |
| Identification | 0x4941 |
| Don't Fragment (DF) | Set |
| Time to Live (TTL) | 64 |
| Protocol | TCP (6) |
| IPv4 Header Checksum | 0x0c0c |

#### TCP Header

| Field | Observed Value |
|---|---|
| Source Port | 38890 |
| Destination Port | 8080 |
| Raw Sequence Number | 0xe0957d66 |
| Raw Acknowledgment Number | 0 |
| Header Length | 40 bytes |
| Flags | SYN (0x002) |
| SYN Flag | Set |
| ACK Flag | Not set |
| RST Flag | Not set |
| Raw Window Size | 64240 bytes |
| TCP Checksum | 0xab56 |
| TCP Payload Length | 0 bytes |

The matching TCP connection parameters and initial sequence number support the identification of packet 2 as a retransmission of the initial SYN.

The retransmission is a newly transmitted IP packet rather than a byte-for-byte duplicate of packet 1.

The IPv4 Identification field, IPv4 header checksum, TCP timestamp value, and TCP checksum differ between the two captured packets.

## TCP Retransmission Correlation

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

The source and destination IP addresses and TCP ports identify the observed connection attempt.

The repeated initial sequence number, SYN flag, and absence of an intervening response provide additional evidence that the second packet represents a retransmission rather than a separate connection attempt.

Although neither packet contains application payload, a TCP SYN consumes one sequence number in TCP sequence space.

## TCP Options Analysis

Both captured SYN packets contain the same TCP option types and advertised connection parameters.

| TCP Option | Observed Value |
|---|---|
| Maximum Segment Size (MSS) | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamps | Present |
| Timestamp Echo Reply | 0 |
| No Operation (NOP) | Present |
| Window Scale Shift Count | 7 |

The Maximum Segment Size option advertises the maximum TCP payload size the sending endpoint is willing to receive in a segment.

The Selective Acknowledgment Permitted option advertises support for selective acknowledgment.

The TCP timestamp option supports mechanisms such as round-trip time measurement and protection against wrapped sequence numbers.

The Window Scale option advertises a shift count of 7, corresponding to a scaling factor of 128 for subsequent window advertisements if window scaling is successfully negotiated.

The window field in a SYN packet is not itself scaled. The recorded window value of 64240 bytes therefore remains unscaled.

Because no SYN/ACK was captured, the capture does not establish successful negotiation of TCP window scaling, timestamps, or other connection options with the destination endpoint.

## Packet Length Analysis

Both packets have a captured Ethernet frame length of 74 bytes.

| Protocol Component | Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| Fixed TCP Header | 20 bytes |
| TCP Options | 20 bytes |
| TCP Application Payload | 0 bytes |
| Total Captured Length | 74 bytes |

The IPv4 Total Length field contains 60 bytes.

The TCP header occupies 40 bytes because it includes 20 bytes of TCP options in addition to the fixed 20-byte header.

Both captured packet lengths match their original lengths recorded in the PCAP metadata.

These values describe the captured representation rather than the complete physical on-wire transmission overhead.

## IPv4 and TCP Checksum Analysis

Supplementary verification of the original PCAP included independent recalculation of both IPv4 header checksums and both TCP checksums.

### IPv4 Header Checksums

| Packet | Recorded IPv4 Header Checksum | Validation Result |
|---|---|---|
| Initial SYN | 0x0c0d | Valid |
| Retransmitted SYN | 0x0c0c | Valid |

The IPv4 checksum covers the IPv4 header rather than the complete IP packet.

The checksum values differ because the IPv4 Identification field changes between the two packets.

### TCP Checksums

| Packet | Recorded TCP Checksum | Validation Result |
|---|---|---|
| Initial SYN | 0xaf4a | Valid |
| Retransmitted SYN | 0xab56 | Valid |

The TCP checksum calculation includes the IPv4 pseudo-header and complete captured TCP segment.

The TCP checksum values differ because the TCP timestamp value changes between the initial SYN and the retransmission.

### Validation Summary

| Checksum Category | Valid | Discrepancies |
|---|---:|---:|
| IPv4 Header | 2 | 0 |
| TCP | 2 | 0 |
| Total | 4 | 0 |

All four independently evaluated checksums validate successfully.

A valid checksum indicates that no corruption was detected by the checksum calculation within its coverage.

It does not establish successful packet delivery, destination acceptance, cryptographic authenticity, or the absence of every possible transmission error.

The valid checksums do not explain why no corresponding TCP response was captured.

## Retransmission Timing

The second SYN was captured 1.012608 seconds after the initial SYN.

| Event | Relative Time |
|---|---:|
| Initial TCP SYN | 0.000000 seconds |
| Retransmitted TCP SYN | 1.012608 seconds |
| Observed Retransmission Interval | 1012.608 milliseconds |

This interval is consistent with an initial TCP retransmission timeout of approximately one second.

The exact retransmission timing can depend on operating system behavior, timer scheduling, network conditions, and TCP implementation.

The observed interval is not a measured network round-trip time because no corresponding response was captured.

The capture does not establish the complete retransmission schedule or total connection timeout duration.

Only two SYN packets are present in the saved PCAP. Additional connection attempts outside the captured interval cannot be evaluated from this file.

The original Netcat output provides separate host-level evidence that the connection attempt eventually timed out.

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

The successful TCP three-way handshake was not observed in this capture.

The absence of SYN/ACK and RST responses distinguishes the observed pattern from both successful TCP connection establishment and explicit TCP connection refusal.

The capture ends with the retransmitted SYN and does not establish how long the client continued waiting afterward.

## Firewall Filtering and Root Cause

The original lab documentation identifies Server02's UFW configuration as the cause of the controlled timeout.

The packet capture supports the documented failure symptom by showing:

- An initial outbound TCP SYN.
- No corresponding SYN/ACK.
- No corresponding TCP RST.
- A retransmitted SYN using the same connection parameters.

A firewall configured to silently drop traffic can produce this pattern because the initiating endpoint receives no explicit TCP rejection.

However, the same packet pattern may also occur because of:

- Network path failures.
- Incorrect routing.
- Packet loss.
- An unavailable destination host.
- Filtering elsewhere along the network path.
- Return-path connectivity failures.

The PCAP establishes the observed TCP behavior, while the documented firewall configuration provides the controlled lab's root-cause context.

The capture alone does not establish where the packet was dropped or whether the destination received the original SYN.

## TCP Timeout vs. Connection Refusal

| Attribute | TCP Timeout | TCP Connection Refusal |
|---|---|---|
| Initial Client SYN | Present | Present |
| Corresponding SYN/ACK | Absent | Absent |
| Explicit TCP Reset | Not observed | Commonly RST/ACK |
| Client Behavior | May retransmit before timing out | Typically reports refusal promptly |
| Possible Cause | Silent filtering, packet loss, or connectivity failure | No listening service or active rejection |
| Root-Cause Confirmation | Requires additional evidence | Requires additional evidence |

A timeout indicates that the expected connection-establishment response was not received before the applicable timeout expired.

A connection refusal commonly involves an explicit TCP reset returned in response to the connection attempt.

The explicit reset pattern is examined separately in FND-007.

## Wireshark Display Filters

The following display filters are documented in the foundational exercise:

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN packets and SYN retransmissions without ACK |
| `tcp.analysis.retransmission` | Display packets identified by Wireshark as TCP retransmissions |

### Documented Reset Comparison

The original lab documentation also records the following filter being applied to the timeout capture:

```text
tcp.flags.reset == 1
```

Observed result:

```text
0 packets
```

This confirms that no TCP reset was present in the saved timeout capture.

The same filter identified a reset packet in the separate FND-007 capture, providing a direct comparison between the two failure patterns.

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.dstport == 8080 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN attempts directed toward TCP port 8080 |
| `tcp.port == 8080 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display SYN/ACK responses involving TCP port 8080 |
| `tcp.port == 8080 && tcp.flags.reset == 1` | Display TCP resets involving port 8080 |
| `tcp.port == 38890 && tcp.port == 8080` | Isolate traffic involving both observed TCP ports |
| `tcp.port == 8080 && tcp.analysis.retransmission` | Display TCP retransmissions involving port 8080 |
| `tcp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display TCP traffic between both lab servers |

Wireshark's TCP analysis fields are generated from its interpretation of the captured packet sequence.

Retransmission classification can depend on capture completeness, packet ordering, and TCP analysis preferences.

The matching connection parameters and sequence numbers provide supporting evidence independently of the generated retransmission label.

Display filters change which recorded packets are displayed without modifying the original capture.

## Findings

The packet capture demonstrated:

- An unsuccessful TCP connection attempt toward port 8080.
- An initial TCP SYN followed by a SYN retransmission.
- Matching source and destination IP addresses and TCP ports.
- Matching initial TCP sequence numbers.
- No captured SYN/ACK or RST responses.
- TCP header and option inspection.
- An observed retransmission interval of 1.012608 seconds.
- No successful TCP three-way handshake within the captured interval.
- No TCP application payload.

Supplementary PCAP verification also confirmed:

- Valid IPv4 header checksums in both packets.
- Valid TCP checksums in both packets.
- Matching captured and original packet lengths.

The original lab documentation records the resulting Netcat connection timeout and identifies Server02's UFW configuration as the controlled cause.

Together, the packet capture and documented host-level observations establish a reference for troubleshooting silent TCP connection failures.

## Troubleshooting Relevance

TCP timeout analysis is useful when investigating:

- Unreachable network services.
- Firewall filtering.
- Incorrect network routing.
- Network path interruptions.
- Unanswered TCP connection attempts.
- TCP retransmission behavior.
- Destination or return-path connectivity failures.

Different packet patterns provide different troubleshooting evidence.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN followed by SYN/ACK and ACK | Successful TCP connection establishment |
| SYN followed by repeated SYN attempts | Investigate missing connection-establishment responses |
| SYN followed by RST/ACK | Investigate connection refusal or active rejection |
| Successful TCP handshake followed by application failure | Investigate application or service-layer behavior |
| Valid checksums with unanswered SYN packets | Check reachability, filtering, routing, and destination behavior |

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
| `sudo ufw status verbose` | Inspect firewall status, rules, and default policies |
| `sudo ufw status numbered` | Inspect numbered UFW rules |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 8080'` | Capture TCP traffic involving port 8080 on the lab interface |
| `sudo journalctl -k --no-pager` | Inspect kernel journal messages, including firewall events when logged |

These commands provide complementary host-level evidence for investigating TCP connection failures.

The command table is a supplementary diagnostic reference and does not represent additional actions claimed to have been performed during this foundational capture.

## Key Troubleshooting Takeaway

Repeated TCP SYN packets without a corresponding SYN/ACK or RST indicate that the expected TCP connection-establishment response was not observed.

A silent firewall drop is one possible explanation, but unanswered SYN packets alone do not establish the exact root cause.

Verify IP addressing, interface state, routing, neighbor resolution, firewall policy, and destination listener state before determining why a TCP connection attempt failed.

When possible, correlate packet captures from both endpoints with host-level diagnostics to determine where communication stops.

Distinguish a TCP timeout from an explicit connection refusal rather than treating all unsuccessful connection attempts as the same failure condition.

## Status

Completed — TCP timeout behavior, SYN retransmission, and controlled firewall filtering analyzed and documented.
