
# FND-007 — TCP Reset

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand TCP reset behavior, connection refusal, acknowledgment numbers, and destination service availability.

Compare an explicit TCP connection refusal with the silent TCP timeout previously examined in FND-006.

Establish a packet-level reference for distinguishing firewall filtering from connection refusal when troubleshooting network services.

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
| Destination TCP Port | 8080 |
| Traffic Generation Utility | Netcat (nc) |
| Host Firewall | UFW |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

## Controlled Lab Conditions

The previous foundational exercise, FND-006, demonstrated a TCP connection timeout when Server02's UFW configuration did not permit the attempted connection to TCP port 8080.

For this exercise, a temporary firewall rule was added on Server02 to permit TCP port 8080 from Server01.

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

The rule permitted the specified source address to reach TCP port 8080.

No application or service was listening on Server02's TCP port 8080 at the time of the test.

Permitting traffic through a firewall does not automatically create a listening application or make a network service available.

The controlled exercise demonstrated how the connection behavior changed when firewall filtering was removed for the tested traffic while the destination port remained without a listening service.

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

## Capture Details

| Attribute | Value |
|---|---|
| PCAP Filename | Foundation_07_TCP_Reset_Server01_Server02.pcap |
| Packets Captured | 2 |
| Capture Duration | 0.000043 seconds |
| Data Link Protocol | Ethernet |
| Ethernet EtherType | IPv4 (0x0800) |
| Network Protocol | IPv4 |
| IPv4 Protocol Number | 6 (TCP) |
| Transport Protocol | TCP |
| Destination TCP Port | 8080 |
| Initial SYN Packets | 1 |
| SYN/ACK Packets | 0 |
| RST/ACK Packets | 1 |
| TCP Application Payload | None |

The capture contains an initial TCP SYN followed by a corresponding RST/ACK response.

No successful TCP three-way handshake was observed.

## Packet Analysis

### Complete Captured TCP Conversation

| Packet | Relative Time (s) | Source | Destination | TCP Flags | Captured Length | Observed Behavior |
|---|---:|---|---|---|---:|---|
| 1 | 0.000000 | Server01:59270 | Server02:8080 | SYN | 74 bytes | Initial connection attempt |
| 2 | 0.000043 | Server02:8080 | Server01:59270 | RST, ACK | 54 bytes | Explicit connection rejection |

The response reverses the source and destination IP addresses, MAC addresses, and TCP ports associated with the initial connection attempt.

The matching connection parameters and acknowledgment number associate the reset with the original SYN.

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
| Identification | 0x33c6 |
| Don't Fragment (DF) | Set |
| Time to Live (TTL) | 64 |
| Protocol | TCP (6) |
| IPv4 Header Checksum | 0x2187 |

#### TCP Header

| Field | Observed Value |
|---|---|
| Source Port | 59270 |
| Destination Port | 8080 |
| Raw Sequence Number | 0x67880726 |
| Raw Acknowledgment Number | 0 |
| Header Length | 40 bytes |
| Flags | SYN (0x002) |
| SYN Flag | Set |
| ACK Flag | Not set |
| RST Flag | Not set |
| Raw Window Size | 64240 bytes |
| TCP Checksum | 0x433f |
| TCP Payload Length | 0 bytes |

The SYN flag indicates an attempt to establish a TCP connection.

The packet contains TCP options but does not contain application payload.

Under normal successful connection establishment, the destination would respond with SYN/ACK.

Instead, Server02 returns an explicit TCP reset.

### TCP Reset Response — Packet 2

Server02 responds to the initial connection attempt with a TCP segment containing both the RST and ACK flags.

#### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |
| EtherType | IPv4 (0x0800) |

#### IPv4 Header

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.20 |
| Destination IPv4 Address | 192.168.50.10 |
| Header Length | 20 bytes |
| Total Length | 40 bytes |
| Identification | 0x0000 |
| Don't Fragment (DF) | Set |
| Time to Live (TTL) | 64 |
| Protocol | TCP (6) |
| IPv4 Header Checksum | 0x5561 |

#### TCP Header

| Field | Observed Value |
|---|---|
| Source Port | 8080 |
| Destination Port | 59270 |
| Raw Sequence Number | 0 |
| Raw Acknowledgment Number | 0x67880727 |
| Header Length | 20 bytes |
| Flags | RST, ACK (0x014) |
| SYN Flag | Not set |
| ACK Flag | Set |
| RST Flag | Set |
| Raw Window Size | 0 bytes |
| TCP Checksum | 0x549b |
| TCP Payload Length | 0 bytes |

The RST flag indicates a TCP reset.

The ACK flag indicates that the acknowledgment field is valid.

In this captured connection attempt, the reset rejects the attempted TCP connection before a session is established.

The reset does not represent the termination of a previously established TCP session.

## TCP Reset Correlation

The initial SYN and corresponding RST/ACK were correlated using their endpoint addresses, TCP ports, flags, and sequence-space information.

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

The reversed endpoint addresses and TCP ports associate the response with the original connection attempt.

The acknowledgment number provides additional evidence that the reset corresponds to the initial SYN.

### Sequence and Acknowledgment Number Analysis

The initial SYN contains the following raw sequence number:

```text
0x67880726
```

The corresponding RST/ACK contains the following raw acknowledgment number:

```text
0x67880727
```

The acknowledgment number equals the initial SYN sequence number plus one.

```text
0x67880726 + 1 = 0x67880727
```

Although the SYN contains no application payload, it consumes one position in TCP sequence space.

The RST/ACK therefore acknowledges the initial SYN correctly.

The acknowledgment does not indicate successful connection establishment or acceptance of application data.

It identifies the sequence-space position associated with the rejected connection attempt.

### Raw vs. Relative Sequence Numbers

Wireshark can display relative TCP sequence and acknowledgment numbers to simplify connection analysis.

With relative sequence numbering enabled, the initial SYN may be displayed with a sequence number of 0 and the corresponding reset with an acknowledgment number of 1.

The raw values stored in the captured TCP headers remain unchanged.

Relative sequence numbers are a presentation feature rather than a modification of the original packet contents.

## TCP Options Analysis

The initial SYN contains a 40-byte TCP header, including 20 bytes of TCP options.

| TCP Option | Observed Value |
|---|---|
| Maximum Segment Size (MSS) | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamps | Present |
| TCP Timestamp Value | 0xe9c1c4d9 |
| Timestamp Echo Reply | 0 |
| No Operation (NOP) | Present |
| Window Scale Shift Count | 7 |

The Maximum Segment Size option advertises the maximum TCP payload size the sending endpoint is willing to receive in a segment.

The Selective Acknowledgment Permitted option advertises support for selective acknowledgment.

The TCP timestamp option supports mechanisms such as round-trip time measurement and protection against wrapped sequence numbers.

The Window Scale option advertises a shift count of 7, corresponding to a scaling factor of 128 if window scaling is successfully negotiated.

The initial SYN's advertised window value of 64240 bytes is not scaled.

The RST/ACK contains a standard 20-byte TCP header without TCP options.

Because the connection attempt receives a reset rather than SYN/ACK, successful negotiation of the advertised TCP options is not established.

## Packet Length Analysis

### Initial SYN

| Protocol Component | Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| Fixed TCP Header | 20 bytes |
| TCP Options | 20 bytes |
| TCP Application Payload | 0 bytes |
| Total Captured Length | 74 bytes |

### RST/ACK Response

| Protocol Component | Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| Fixed TCP Header | 20 bytes |
| TCP Options | 0 bytes |
| TCP Application Payload | 0 bytes |
| Total Captured Length | 54 bytes |

The 20-byte difference between the captured frame lengths corresponds to the TCP options present in the initial SYN but absent from the RST/ACK.

Both captured packet lengths match their original lengths recorded in the PCAP metadata.

The 54-byte reset frame is the representation recorded at the capture point.

It does not establish that a physical Ethernet frame smaller than the applicable Ethernet minimum frame size was transmitted.

Ethernet padding, frame check sequences, and physical transmission overhead may not be included in the captured representation.

## IPv4 and TCP Checksum Analysis

Supplementary verification of the original PCAP included independent recalculation of both IPv4 header checksums and both TCP checksums.

### IPv4 Header Checksums

| Packet | Recorded IPv4 Header Checksum | Validation Result |
|---|---|---|
| Initial SYN | 0x2187 | Valid |
| RST/ACK Response | 0x5561 | Valid |

The IPv4 checksum covers the IPv4 header rather than the complete IP packet.

### TCP Checksums

| Packet | Recorded TCP Checksum | Validation Result |
|---|---|---|
| Initial SYN | 0x433f | Valid |
| RST/ACK Response | 0x549b | Valid |

The TCP checksum calculation includes the IPv4 pseudo-header and complete captured TCP segment.

### Validation Summary

| Checksum Category | Valid | Discrepancies |
|---|---:|---:|
| IPv4 Header | 2 | 0 |
| TCP | 2 | 0 |
| Total | 4 | 0 |

All four independently evaluated checksums validate successfully.

A valid checksum indicates that no corruption was detected by the checksum calculation within its coverage.

It does not establish cryptographic authenticity or successful application-layer communication.

The valid checksums support the structural consistency of the captured packets but do not independently establish why the destination returned a reset.

## Response-Time Analysis

The RST/ACK response was captured 43 microseconds after the initial SYN.

| Event | Relative Time |
|---|---:|
| Initial TCP SYN | 0.000000 seconds |
| RST/ACK Response | 0.000043 seconds |
| Observed Response Interval | 0.043 milliseconds |
| Observed Response Interval | 43 microseconds |

The observed response interval represents the elapsed time between the initial SYN and corresponding reset at the capture point.

It may include network transit, destination processing, and capture-related timing effects.

It does not independently establish one-way network latency or the complete execution time of the Netcat command.

The short response interval is consistent with a prompt rejection within the local virtualized lab environment.

No SYN retransmission appears in the saved capture.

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

No established TCP session or application data exchange is observed.

## Firewall Filtering and Service Availability

The original lab documentation establishes the following controlled conditions:

- Server02 initially did not permit the tested TCP port through UFW.
- A temporary firewall rule was added to permit TCP port 8080 from Server01.
- No application or service was listening on TCP port 8080.
- The repeated Netcat test reported Connection refused.
- Wireshark captured a corresponding RST/ACK response.

The change from unanswered SYN packets to an explicit TCP reset demonstrates the difference between silent filtering and a rejected connection attempt under the documented lab conditions.

A firewall allow rule permits matching traffic but does not create a listening TCP socket.

When a TCP connection attempt reaches an endpoint with no matching listening socket, the endpoint can respond with a TCP reset.

However, a TCP reset may also be generated by a firewall configured for active rejection or by another network device.

The reset packet alone does not independently establish that the destination port lacks a listening application.

The documented listener state and controlled firewall configuration provide the additional root-cause context for this exercise.

## Comparison with FND-006 — TCP Timeout

| Attribute | FND-006 — TCP Timeout | FND-007 — TCP Reset |
|---|---|---|
| Source Device | Server01 | Server01 |
| Destination Device | Server02 | Server02 |
| Destination TCP Port | 8080 | 8080 |
| Client TCP Port | 38890 | 59270 |
| Initial SYN | Present | Present |
| SYN Retransmission | Present | Not captured |
| SYN/ACK | Not captured | Not captured |
| RST/ACK | Not captured | Present |
| Captured Packets | 2 | 2 |
| Capture Duration | 1.012608 seconds | 0.000043 seconds |
| Observed Netcat Result | Connection timed out | Connection refused |
| Documented Lab Condition | Silent UFW filtering | Temporary UFW allow rule with no listening service |

The two exercises demonstrate different failure patterns involving the same destination IP address and TCP service port.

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

The two captures demonstrate why unsuccessful TCP connectivity tests should be classified according to the observed response behavior rather than treated as equivalent failures.

## Wireshark Display Filters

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

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `tcp.flags.syn == 1` | Display packets with the SYN flag set |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display SYN packets without ACK |
| `tcp.flags.reset == 1 && tcp.flags.ack == 1` | Display TCP resets with the ACK flag set |
| `tcp.port == 8080 && tcp.flags.reset == 1` | Display TCP resets involving port 8080 |
| `tcp.srcport == 8080 && tcp.flags.reset == 1` | Display TCP resets originating from port 8080 |
| `tcp.port == 59270 && tcp.port == 8080` | Isolate traffic involving both observed TCP ports |
| `tcp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display TCP traffic between both lab servers |

These additional filters provide supplementary diagnostic references for investigating TCP connection attempts and reset behavior.

Display filters change which recorded packets are displayed without modifying the original capture.

## Lab Cleanup

After completing the controlled exercise, the temporary TCP port 8080 UFW rule was removed from Server02.

This cleanup restored the firewall configuration without leaving the temporary test rule in place.

The original foundation documentation confirms that the rule was removed but does not specify the exact removal command.

No additional cleanup command is attributed to the original exercise.

## Findings

The packet capture demonstrated:

- An initial TCP SYN directed toward port 8080.
- A corresponding TCP RST/ACK response.
- Correct reversal of endpoint IP addresses, MAC addresses, and TCP ports.
- Correct acknowledgment of the initial SYN in TCP sequence space.
- An observed response interval of 43 microseconds.
- TCP header and option inspection.
- No successful TCP three-way handshake.
- No captured SYN retransmission.
- No TCP application payload.
- Explicit connection rejection rather than an unanswered connection attempt.

Supplementary PCAP verification also confirmed:

- Valid IPv4 header checksums in both packets.
- Valid TCP checksums in both packets.
- Matching captured and original packet lengths.

The original lab documentation confirms the temporary UFW allow rule, absence of a listening service, Netcat connection refusal, and removal of the temporary firewall rule.

Together, the packet capture and documented host-level observations establish a reference for troubleshooting TCP connection refusal.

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
| `sudo ss -lntp 'sport = :8080'` | Inspect TCP listeners using local port 8080 |
| `sudo ufw status verbose` | Inspect firewall status, rules, and default policies |
| `sudo ufw status numbered` | Inspect numbered firewall rules |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 8080'` | Capture TCP traffic involving port 8080 on the lab interface |
| `systemctl status <service-name>` | Inspect the expected service when its systemd unit is known |

These commands provide complementary host-level evidence for investigating TCP connection refusals.

The command table is a supplementary diagnostic reference and does not represent additional actions claimed to have been performed during this foundational capture.

## Key Troubleshooting Takeaway

A TCP reset returned in response to an initial SYN indicates explicit rejection of the attempted connection.

A connection refusal differs from a timeout because the initiating endpoint receives an explicit response rather than waiting for a missing connection-establishment response.

An accessible destination host and a permissive firewall rule do not independently establish that an application is listening on the requested TCP port.

Verify IP addressing, routing, firewall policy, destination listener state, and application configuration before determining the cause of a connection refusal.

Correlate packet-level observations with host-level diagnostics to distinguish silent filtering, active rejection, and unavailable network services.

## Status

Completed — TCP reset behavior, connection refusal, sequence and acknowledgment correlation, and comparison with silent firewall filtering analyzed and documented.
