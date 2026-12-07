# FND-003 — ICMP Echo Request and Reply

## Objective

Analyze a successful Internet Control Message Protocol (ICMP) Echo Request and Echo Reply exchange between two Ubuntu Server virtual machines.

Establish a known-good reference for:

- Basic IPv4 reachability.
- ICMP message identification.
- Request and reply correlation.
- Ethernet and IPv4 header interpretation.
- IPv4 Time to Live (TTL) analysis.
- Packet response-time analysis.
- Wireshark display filtering.
- Evidence-based connectivity troubleshooting.

This exercise is part of the completed Wireshark foundational packet analysis activities.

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
| Internal Network | labnet |
| Virtualization Platform | Oracle VirtualBox |
| Traffic Generation Utility | ping |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

---

## Traffic Generation

The following command was executed on Ubuntu-Server01:

```bash
ping -c 1 192.168.50.20
```

The command generated an ICMP Echo Request targeting Server02.

### Ping Options

| Option | Purpose |
|---|---|
| `-c` | Specify the number of Echo Requests to send |
| `-s` | Specify the ICMP data payload size |

The `-c 1` option limits the test to one Echo Request.

Changing the number of requests does not normally change the size of each individual packet.

The `-s` option can be used to change the ICMP data payload size.

---

## Capture Details

| Attribute | Documented Value |
|---|---|
| Historical Capture Filename | 03-icmp-echo-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_03_ICMP_Echo_Server01_Server02.pcap |
| Packets Captured | 2 |
| Documented Capture Duration | 0.000 seconds, rounded |
| Measured Request-to-Reply Interval | 0.045 milliseconds |
| Data Link Protocol | Ethernet |
| Network Protocol | IPv4 |
| Decoded Protocol | ICMP |
| Echo Requests | 1 |
| Echo Replies | 1 |
| Captured Frame Length | 98 bytes per frame |

The original Foundation documentation confirms that the capture contains one ICMP Echo Request and one corresponding Echo Reply.

The capture was analyzed in Wireshark to examine Ethernet, IPv4, and ICMP protocol information.

The rounded capture duration does not indicate that both packets occurred simultaneously.

---

## Packet Analysis

### Complete ICMP Conversation

| Packet | Source | Destination | Captured Length | ICMP Type | Code |
|---|---|---|---:|---|---:|
| 1 | Server01 | Server02 | 98 bytes | Echo Request (8) | 0 |
| 2 | Server02 | Server01 | 98 bytes | Echo Reply (0) | 0 |

The two packets demonstrate successful ICMP request and reply communication between the lab servers.

### Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20

    ICMP Echo Request ----------->
    Type 8, Code 0

        <---------- ICMP Echo Reply
                    Type 0, Code 0
```

The measured request-to-reply interval was approximately 0.045 milliseconds.

---

## ICMP Echo Request — Packet 1

Server01 initiates an ICMP Echo Request to test IPv4 reachability to Server02.

### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |

The Ethernet destination MAC identifies Server02 as the intended recipient of the frame.

### IPv4 Header

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Time to Live (TTL) | 64 |
| Encapsulated Protocol | ICMP |

The IPv4 addresses identify the source and destination of the ICMP communication.

### ICMP Header

| Field | Observed Value |
|---|---|
| Type | Echo Request (8) |
| Code | 0 |
| Identifier | Matches corresponding Echo Reply |
| Sequence Number | Matches corresponding Echo Reply |

The ICMP type identifies the message as an Echo Request.

The identifier and sequence number provide information used to correlate the request with its corresponding reply.

---

## ICMP Echo Reply — Packet 2

Server02 responds to the Echo Request by returning an ICMP Echo Reply toward Server01.

### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |

The Ethernet source and destination addresses reverse direction relative to the original request.

### IPv4 Header

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.20 |
| Destination IPv4 Address | 192.168.50.10 |
| Time to Live (TTL) | 64 |
| Encapsulated Protocol | ICMP |

The IPv4 source and destination addresses also reverse direction.

### ICMP Header

| Field | Observed Value |
|---|---|
| Type | Echo Reply (0) |
| Code | 0 |
| Identifier | Matches original Echo Request |
| Sequence Number | Matches original Echo Request |

The Echo Reply retains the identifier and sequence number associated with the original request.

These matching fields allow the two packets to be correlated as part of the same ICMP exchange.

---

## Request and Reply Correlation

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| ICMP Type | 8 | 0 |
| ICMP Code | 0 | 0 |
| Identifier | Original identifier | Matching identifier |
| Sequence Number | Original sequence number | Matching sequence number |
| IPv4 TTL | 64 | 64 |
| Captured Frame Length | 98 bytes | 98 bytes |

The reversed endpoints, matching identifier, and matching sequence number establish the relationship between the captured Echo Request and Echo Reply.

The different ICMP type values distinguish the request from the response.

ICMP uses message types and codes rather than TCP or UDP port numbers.

---

## Layer 2 and Layer 3 Correlation

### Layer 2 — Ethernet

| Packet | Source MAC | Destination MAC |
|---|---|---|
| Echo Request | 08:00:27:5f:d0:27 | 08:00:27:d3:71:b3 |
| Echo Reply | 08:00:27:d3:71:b3 | 08:00:27:5f:d0:27 |

The observed MAC addresses match the IPv4-to-MAC address mappings previously examined during FND-002.

### Layer 3 — IPv4

| Packet | Source IPv4 | Destination IPv4 |
|---|---|---|
| Echo Request | 192.168.50.10 | 192.168.50.20 |
| Echo Reply | 192.168.50.20 | 192.168.50.10 |

Both the Ethernet MAC addresses and IPv4 addresses reverse direction between the request and reply.

This demonstrates the relationship between local Ethernet frame delivery, IPv4 addressing, and ICMP communication.

### Protocol Identification

The following values describe standard protocol identifiers applicable to Ethernet-encapsulated ICMPv4 communication:

| Protocol Field | Standard Value |
|---|---|
| Ethernet EtherType for IPv4 | 0x0800 |
| IPv4 Protocol Number for ICMP | 1 |
| ICMP Echo Request Type | 8 |
| ICMP Echo Reply Type | 0 |
| ICMP Echo Request and Reply Code | 0 |

The EtherType and IPv4 protocol number are included as standard protocol references.

The ICMP types and codes were explicitly observed in the documented capture.

---

## ICMP Checksum Interpretation

ICMP includes a checksum field used to detect certain forms of corruption within the ICMP message.

The ICMPv4 checksum is calculated over the ICMP message, including its header and payload.

A valid checksum indicates that no corruption was detected by the checksum calculation.

It does not provide cryptographic authentication or guarantee detection of every possible transmission error.

The ICMP checksum also covers the message type field, which differs between Echo Requests and Echo Replies.

This section provides protocol interpretation rather than a claim that the original packet checksums were independently recalculated or validated.

---

## Packet Length Analysis

The original Foundation documentation confirms that both captured Ethernet frames were 98 bytes.

### Standard Protocol Structure

| Protocol Component | Standard or Example Length |
|---|---:|
| Untagged Ethernet Header | 14 bytes |
| IPv4 Header Without Options | 20 bytes |
| ICMP Echo Header | 8 bytes |
| Example ICMP Data Payload | 56 bytes |
| Combined Example Length | 98 bytes |

Under the illustrated conditions, the IPv4 packet length would be:

```text
20 + 8 + 56 = 84 bytes
```

Including the Ethernet header:

```text
14 + 84 = 98 bytes
```

This calculation demonstrates a conventional protocol structure consistent with the documented 98-byte captured frames.

The individual component lengths are presented as an explanatory example rather than independently verified measurements of the original packet headers and payload.

Captured frame lengths should not automatically be interpreted as complete physical on-wire transmission lengths.

Capture environments may omit certain Ethernet overhead, including the Frame Check Sequence (FCS).

---

## Time to Live (TTL) Analysis

Both captured IPv4 packets contained a TTL value of 64.

| Packet | Observed IPv4 TTL |
|---|---:|
| Echo Request | 64 |
| Echo Reply | 64 |

TTL limits the lifetime of an IPv4 packet and is decremented during router forwarding.

The two virtual machines communicate directly within the same IPv4 subnet, 192.168.50.0/24.

The observed Ethernet addressing and documented network topology are consistent with direct local-network communication without an intermediate IP router.

No routed hop was observed between the two systems in the documented exchange.

TTL alone does not establish the number of traversed routers unless the original TTL value is known.

---

## ICMP Response-Time Analysis

The original Foundation documentation records a measured response time of:

```text
0.045 milliseconds
```

### Measurement Conversion

| Unit | Equivalent Value |
|---|---:|
| Milliseconds | 0.045 ms |
| Microseconds | 45 µs |
| Seconds | 0.000045 s |

The capture inventory reports a rounded duration of 0.000 seconds.

The documented 0.045-millisecond request-to-reply interval is consistent with that rounded duration.

The measurement represents the observed request-to-reply interval at the capture point.

It may include:

- Network transit time.
- Endpoint processing time.
- Virtualization-related timing effects.

The measured interval should not be interpreted as pure one-way network latency or isolated endpoint processing time.

One corresponding reply was observed for the single captured request.

Although no unanswered request was observed in this capture, a single successful exchange does not establish sustained network reliability, representative latency, or a long-term packet-loss rate.

---

## Wireshark Display Filters

The original Foundation documentation confirms that the following seven display filters were practiced during the exercise:

| Display Filter | Purpose |
|---|---|
| `icmp` | Display ICMPv4 traffic |
| `icmp.type == 8` | Display ICMP Echo Requests |
| `icmp.type == 0` | Display ICMP Echo Replies |
| `icmp.type == 8 && ip.src == 192.168.50.10` | Display Echo Requests originating from Server01 |
| `icmp.type == 0 && ip.src == 192.168.50.20` | Display Echo Replies originating from Server02 |
| `icmp && ip.addr == 192.168.50.20` | Display ICMP traffic involving Server02 |
| `icmp.type == 8 \|\| icmp.type == 0` | Display ICMP Echo Requests or Echo Replies |

These filters were used to identify ICMP traffic, distinguish message types, inspect communication direction, and combine filtering conditions.

### Supplementary Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `icmp && ip.addr == 192.168.50.10` | Display ICMP traffic involving Server01 |
| `icmp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Isolate ICMP traffic between both lab servers |

Identifier and sequence number fields can also be used to correlate specific ICMP exchanges.

Their actual values should be obtained from the packet details before constructing an identifier-specific display filter.

These supplementary filters provide reusable diagnostic references rather than additional filters confirmed to have been executed during the original exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The original documented packet analysis demonstrated:

- Two captured ICMP packets.
- One ICMP Echo Request and one corresponding Echo Reply.
- Successful ICMP communication between the lab servers.
- Bidirectional IPv4 communication for the observed exchange.
- Identification of ICMP message types and codes.
- Request and reply correlation using matching identifiers and sequence numbers.
- Ethernet source and destination MAC address identification.
- IPv4 source and destination address identification.
- Reversal of Ethernet and IPv4 endpoints between the request and reply.
- Consistency with previously observed IPv4-to-MAC address mappings.
- An IPv4 TTL value of 64 in both packets.
- A captured frame length of 98 bytes for both packets.
- An approximately 0.045-millisecond request-to-reply interval.
- Practical Wireshark ICMP display filtering.

The captured exchange establishes a known-good reference for successful ICMP reachability between the two lab servers.

---

## Troubleshooting Relevance

ICMP analysis is useful when investigating:

- Host reachability failures.
- Missing Echo Replies.
- Network interface failures.
- Neighbor resolution problems.
- Routing and next-hop problems.
- Firewall filtering of ICMP traffic.
- Potential packet loss.
- Response-time abnormalities.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| Echo Request followed by corresponding Echo Reply | ICMP communication succeeded for the observed exchange |
| Echo Request without corresponding Echo Reply | Investigate filtering, reachability, packet loss, or destination availability |
| Destination Unreachable message | Investigate the specific ICMP code, routing, neighbor resolution, or destination conditions |
| Time Exceeded message | Investigate TTL expiration or other conditions identified by the ICMP code |
| Successful ICMP communication with unsuccessful TCP connectivity | Investigate transport-layer filtering and destination listeners |
| Successful ICMP communication with unsuccessful HTTP requests | Investigate application availability, configuration, or permissions |

These observations provide troubleshooting clues rather than definitive root-cause identification without supporting evidence.

Unsuccessful ping communication does not necessarily indicate that a destination host is offline.

ICMP traffic may be filtered, rate-limited, or affected by other network conditions.

### Complementary Linux Diagnostics

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify IP addressing and interface configuration |
| `ip link show` | Inspect network interface state |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |
| `ip neigh show` | Inspect neighbor table entries |
| `ping -c 4 192.168.50.20` | Perform an additional IPv4 reachability test from Server01 |
| `sudo ufw status verbose` | Inspect UFW firewall status and policy |
| `nc -zv -w 3 192.168.50.20 80` | Test TCP connectivity to the expected HTTP service |
| `curl http://192.168.50.20` | Test HTTP application-layer communication |

These commands provide supplementary host-level and application-level diagnostic references.

They are not presented as additional troubleshooting steps performed during this foundational packet analysis exercise.

---

## Skills Demonstrated

- Wireshark packet inspection.
- ICMP Echo Request and Echo Reply analysis.
- IPv4 reachability verification.
- ICMP type and code interpretation.
- Request and reply correlation.
- Ethernet header interpretation.
- IPv4 header interpretation.
- MAC and IPv4 address correlation.
- IPv4 TTL interpretation.
- Captured frame-length interpretation.
- Packet response-time analysis.
- Wireshark display filtering.
- Layered network troubleshooting.
- Evidence-based diagnostic interpretation.
- Structured technical documentation.

---

## Key Troubleshooting Takeaway

Verify IP addressing, interface state, routing, and neighbor resolution when investigating network connectivity failures.

An observed ICMP Echo Request followed by its corresponding Echo Reply provides evidence that the request reached the destination and that a corresponding response returned to the capture point.

Successful ICMP communication establishes basic IP reachability for the observed exchange.

It does not independently confirm:

- TCP connectivity.
- UDP service availability.
- DNS resolution.
- SSH availability.
- HTTP application functionality.

Correlate Echo Requests and Echo Replies using their endpoints, identifiers, and sequence numbers rather than relying solely on packet counts.

Use ICMP as an initial diagnostic tool, then verify the specific transport protocol, destination port, and application service associated with the reported issue.

State only what the available packet evidence supports.

---

## Source Documentation

This exercise is based on the original Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`

The original Foundation document establishes the traffic generation command, packet sequence, Ethernet and IPv4 endpoints, ICMP types and codes, matching identifiers and sequence numbers, TTL values, captured frame lengths, response interval, and practiced Wireshark display filters.

Standard protocol explanations and supplementary diagnostic commands are distinguished from measurements and activities explicitly documented during the original exercise.

---

## Related Documentation

- [FND-002 — ARP Request and Reply](FND-002-arp-request-reply.md)

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**ICMP Echo Request and Reply:** Verified in the original lab documentation

**IPv4 Reachability:** Verified for the observed exchange

**Layer 2 and Layer 3 Correlation:** Documented

**Wireshark ICMP Filtering:** Completed

**Technical Outcome:** Successful ICMP Echo Request and Echo Reply communication analyzed and documented.

This exercise establishes a known-good reference for subsequent Linux and Wireshark troubleshooting activities.

It is not classified as a guided or independent troubleshooting ticket.
