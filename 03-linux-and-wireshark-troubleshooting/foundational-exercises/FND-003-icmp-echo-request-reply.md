# FND-003 — ICMP Echo Request and Reply

## Objective

Analyze a successful Internet Control Message Protocol (ICMP) Echo Request and Echo Reply between two Ubuntu Server virtual machines to understand basic IPv4 reachability, request-and-reply correlation, Ethernet frame delivery, and packet-level response timing.

Establish a known-good reference for diagnosing network reachability and ICMP communication failures.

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
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

---

## Traffic Generation

The following command was executed on Server01 to generate a single ICMP Echo Request toward Server02:

```bash
ping -c 1 192.168.50.20
```

The `-c 1` option limits the number of Echo Requests to one.

The `-c` option controls the request count rather than the ICMP payload size. The `-s` option can be used to specify the payload size.

The generated traffic was captured and imported into Wireshark for detailed packet analysis.

---

## Capture Details

| Attribute | Value |
|---|---|
| Exercise Classification | Foundational Packet Analysis |
| Original Capture Filename | 03-icmp-echo-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_03_ICMP_Echo_Server01_Server02.pcap |
| Packets Captured | 2 |
| ICMP Echo Requests | 1 |
| ICMP Echo Replies | 1 |
| Documented Capture Duration | 0.000 seconds (rounded) |
| Observed Request-to-Reply Interval | 0.045 milliseconds |
| Captured Frame Length | 98 bytes per packet |
| Data Link Protocol | Ethernet |
| Network Protocol | IPv4 |
| Control Message Protocol | ICMPv4 |

The original lab documentation identifies the historical capture filename and records the standardized filename in the foundation capture inventory.

Both captured packets were identified as ICMP traffic.

The documented capture duration of 0.000 seconds reflects the reporting precision of the original capture inventory and does not establish that the two packets occurred simultaneously.

---

## Packet Analysis

### Complete ICMP Conversation

| Packet | Source | Destination | Captured Length | ICMP Type | Code |
|---:|---|---|---:|---|---:|
| 1 | Server01 | Server02 | 98 bytes | Echo Request (8) | 0 |
| 2 | Server02 | Server01 | 98 bytes | Echo Reply (0) | 0 |

The capture contains one ICMP Echo Request followed by its corresponding Echo Reply.

The observed exchange provides a known-good reference for successful ICMP communication between the two lab servers.

### ICMP Echo Request — Packet 1

Server01 initiates an ICMP Echo Request to test IPv4 reachability to Server02.

#### Ethernet Header

| Field | Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| EtherType | IPv4 (0x0800) |

#### IPv4 Header

| Field | Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| Time to Live (TTL) | 64 |
| Protocol | ICMP (1) |

#### ICMP Header

| Field | Documented Observation |
|---|---|
| Type | Echo Request (8) |
| Code | 0 |
| Identifier | Matches corresponding Echo Reply |
| Sequence Number | Matches corresponding Echo Reply |

The ICMP type identifies the message as an Echo Request.

The identifier and sequence number provide information used to correlate the request with its corresponding reply.

Additional numerical header fields recorded in the earlier Markdown version are retained in the Evidence Scope and Verification section pending raw PCAP verification.

### ICMP Echo Reply — Packet 2

Server02 responds to the Echo Request by returning an ICMP Echo Reply to Server01.

#### Ethernet Header

| Field | Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |
| EtherType | IPv4 (0x0800) |

#### IPv4 Header

| Field | Value |
|---|---|
| Source IPv4 Address | 192.168.50.20 |
| Destination IPv4 Address | 192.168.50.10 |
| Time to Live (TTL) | 64 |
| Protocol | ICMP (1) |

#### ICMP Header

| Field | Documented Observation |
|---|---|
| Type | Echo Reply (0) |
| Code | 0 |
| Identifier | Matches original Echo Request |
| Sequence Number | Matches original Echo Request |

The Echo Reply reverses the source and destination addresses while retaining the identifier and sequence number associated with the original request.

Returning the original Echo Request data is expected ICMP Echo Reply behavior. The previously recorded byte-for-byte payload comparison remains subject to raw PCAP verification.

---

## Request and Reply Correlation

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| ICMP Type | 8 | 0 |
| ICMP Code | 0 | 0 |
| Identifier | Matching | Matching |
| Sequence Number | Matching | Matching |
| Captured Frame Length | 98 bytes | 98 bytes |

The reversed endpoints, matching identifiers, and matching sequence numbers support the correlation between the captured Echo Request and Echo Reply.

The different ICMP type values distinguish the request from the response.

Unlike TCP and UDP, ICMP does not use transport-layer source and destination port numbers.

ICMP Echo communication can be correlated using:

- Source and destination IPv4 addresses.
- ICMP message types and codes.
- Identifiers.
- Sequence numbers.
- Payload comparison, when available.

Wireshark can display both big-endian and little-endian interpretations of ICMP Echo identifiers and sequence numbers.

The exact numerical identifier and sequence values recorded in the earlier Markdown use the big-endian interpretation and remain subject to raw PCAP verification.

---

## Layer 2 and Layer 3 Correlation

Both the Ethernet MAC addresses and IPv4 addresses reverse direction between the request and reply.

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source MAC | 08:00:27:5f:d0:27 | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:d3:71:b3 | 08:00:27:5f:d0:27 |
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |

The observed MAC addresses match the IPv4-to-MAC address mappings previously examined during FND-002.

This demonstrates the relationship between local Ethernet frame delivery, IPv4 addressing, and ICMP communication.

### Protocol Encapsulation

| Protocol Field | Value | Purpose |
|---|---|---|
| Ethernet EtherType | 0x0800 | Identifies IPv4 as the Ethernet payload |
| IPv4 Protocol Number | 1 | Identifies ICMP as the IPv4 payload protocol |

Unlike ARP, which is encapsulated directly within Ethernet, ICMPv4 messages are carried within IPv4 packets.

These protocol identifiers provide the context needed to interpret the Ethernet, IPv4, and ICMP layers in Wireshark.

---

## ICMP Checksum Analysis

The ICMPv4 checksum is calculated using the one's-complement sum of the ICMP message, including its header and payload.

During checksum generation, the checksum field is initially set to zero. The one's complement of the resulting sum is then stored in the checksum field.

Unlike TCP and UDP checksum calculations over IPv4, the ICMPv4 checksum does not include an IPv4 pseudo-header.

A valid ICMP checksum indicates that no corruption was detected by the checksum calculation.

However, checksum validation does not provide:

- Cryptographic authentication.
- Protection against intentional message modification.
- A guarantee that every possible transmission error will be detected.

The earlier Markdown version recorded checksum values for both packets and stated that independent validation had been performed.

Those historical observations are retained in the Evidence Scope and Verification section.

The checksum validation procedure has not been independently reproduced during the current documentation review because the raw PCAP is not available for inspection.

---

## Packet Length Analysis

The original lab documentation confirms that both captured Ethernet frames were 98 bytes.

The following protocol breakdown is consistent with an untagged Ethernet frame containing an IPv4 packet without IP options and a standard Linux ping payload.

| Protocol Component | Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| ICMP Echo Header | 8 bytes |
| ICMP Payload | 56 bytes |
| Total Captured Length | 98 bytes |

The corresponding IPv4 packet length would be:

```text
IPv4 header:       20 bytes
ICMP Echo header:   8 bytes
ICMP payload:      56 bytes
Total:             84 bytes
```

Including the Ethernet header:

```text
Ethernet header:   14 bytes
IPv4 packet:       84 bytes
Total:             98 bytes
```

The reported 56-byte ICMP payload is consistent with the normal Linux ping default when no alternative payload size is specified.

However, expected protocol behavior and mathematically consistent calculations do not substitute for inspection of the actual packet fields.

The total captured length of 98 bytes per packet is supported by the original lab documentation.

The exact IPv4 header length, IPv4 Total Length field, and ICMP payload length recorded in the earlier Markdown remain subject to raw PCAP verification.

These calculations describe the expected captured representation rather than the complete physical on-wire transmission overhead.

---

## Time to Live (TTL) Analysis

Both captured IPv4 packets contain a TTL value of 64.

TTL limits the lifetime of an IPv4 packet and is decremented during router forwarding.

The two virtual machines communicate within the same IPv4 subnet using their respective destination MAC addresses.

The observed Ethernet addressing and documented lab topology are consistent with direct local-network communication without an intermediate IP router.

TTL alone does not establish the number of traversed routers unless the original TTL value is known.

The TTL field should therefore be interpreted alongside the documented network topology, routing information, and Ethernet addressing.

---

## ICMP Response-Time Analysis

The original lab documentation records an observed ICMP request-to-reply interval of 0.045 milliseconds.

This interval is equivalent to 45 microseconds.

| Measurement | Value |
|---|---:|
| Observed Request-to-Reply Interval | 0.045 milliseconds |
| Equivalent Interval | 45 microseconds |
| Equivalent Interval in Seconds | 0.000045 seconds |
| Documented Rounded Capture Duration | 0.000 seconds |

The unit conversions are:

```text
0.045 milliseconds = 45 microseconds
45 microseconds = 0.000045 seconds
```

Because the documented capture contains only one Echo Request and its corresponding Echo Reply, the observed response interval is consistent with the capture duration.

The interval represents the observed request-to-reply timing at the capture point.

This measurement may include:

- Packet transit time.
- Endpoint processing time.
- Virtualization-related timing effects.
- Capture-related timing effects.

It should not be interpreted as a pure one-way network latency measurement.

The observed packet capture interval is also not necessarily identical to the round-trip time reported by the ping utility.

The original lab documentation does not provide a separate ping-reported round-trip time for comparison.

One corresponding reply was observed for the single captured request.

Although no unanswered request was observed in this capture, a single successful exchange does not establish sustained network reliability, representative latency, or a long-term packet-loss rate.

---

## Wireshark Display Filters

The following display filters were practiced during the foundational exercise:

| Display Filter | Purpose |
|---|---|
| `icmp` | Display ICMPv4 traffic |
| `icmp.type == 8` | Display ICMP Echo Requests |
| `icmp.type == 0` | Display ICMP Echo Replies |
| `icmp.type == 8 && ip.src == 192.168.50.10` | Display Echo Requests originating from Server01 |
| `icmp.type == 0 && ip.src == 192.168.50.20` | Display Echo Replies originating from Server02 |
| `icmp && ip.addr == 192.168.50.20` | Display ICMP traffic involving Server02 |
| `icmp.type == 8 \|\| icmp.type == 0` | Display ICMP Echo Requests or Echo Replies |

These filters were used to isolate ICMP traffic, distinguish requests from replies, identify communication direction, and combine filtering conditions.

### Additional Diagnostic Filters

The following filters provide additional ways to isolate similar ICMP communication:

| Display Filter | Purpose |
|---|---|
| `icmp && ip.addr == 192.168.50.10` | Display ICMP traffic involving Server01 |
| `icmp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Isolate ICMP traffic between both lab servers |
| `icmp.ident == 1102 && icmp.seq == 1` | Isolate ICMP messages matching the previously recorded big-endian identifier and sequence number |

The numerical identifier and sequence values used in the final supplementary filter remain subject to raw PCAP verification.

These supplementary filters represent additional diagnostic references rather than filters claimed as having been executed during this specific foundational exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The documented packet capture demonstrated:

- Successful ICMP Echo Request and Echo Reply communication.
- Bidirectional IPv4 communication for the observed exchange.
- Identification of ICMP message types and codes.
- Request-and-reply correlation using matching identifiers and sequence numbers.
- Ethernet and IPv4 header inspection.
- Consistency with previously observed IPv4-to-MAC address mappings.
- IPv4 TTL interpretation.
- Captured Ethernet frame length inspection.
- An observed request-to-reply interval of 0.045 milliseconds.
- ICMP-specific Wireshark display filtering.

The captured exchange establishes a known-good reference for successful ICMP reachability between the two lab servers.

---

## Evidence Scope and Verification

The original Wireshark Foundation documentation supports the capture inventory, traffic generation command, communication endpoints, MAC addresses, ICMP message types and codes, matching identifiers and sequence numbers, TTL values, captured frame lengths, observed response interval, and practiced display filters.

Additional packet-level details recorded in the earlier Markdown version are retained below for reference pending final verification against the original PCAP.

### Previously Recorded Packet Fields

| Field | Echo Request | Echo Reply |
|---|---|---|
| IPv4 Header Length | 20 bytes | 20 bytes |
| IPv4 Total Length | 84 bytes | 84 bytes |
| ICMP Checksum | 0xecc8 | 0xf4c8 |
| Identifier (Big-Endian) | 1102 (0x044e) | 1102 (0x044e) |
| Sequence Number (Big-Endian) | 1 (0x0001) | 1 (0x0001) |
| ICMP Payload Length | 56 bytes | 56 bytes |
| ICMP Payload Contents | Original payload | Identical payload |

The previously recorded hexadecimal and decimal identifier values are mathematically consistent.

```text
0x044e = 1102
0x0001 = 1
```

The exact numerical packet fields and byte-for-byte payload comparison remain subject to raw PCAP verification.

The original lab documentation confirms that the identifiers and sequence numbers matched but does not independently establish their exact numerical values.

### Previously Recorded Checksum Validation

The earlier Markdown version stated that independent verification of the original PCAP confirmed both ICMP checksums were valid.

| Packet | Previously Recorded Checksum | Previously Recorded Result |
|---|---|---|
| Echo Request | 0xecc8 | Valid |
| Echo Reply | 0xf4c8 | Valid |

The relationship between the previously recorded checksum values is mathematically consistent with the ICMP message type changing from 8 to 0, assuming all other relevant message bytes remain unchanged.

```text
0xecc8 + 0x0800 = 0xf4c8
```

This relationship does not independently establish that either checksum is valid or that the remaining message bytes are identical.

Independent checksum validation requires inspection of the complete ICMP message and reproduction of the checksum calculation.

The previously recorded checksum values and validation results remain subject to raw PCAP verification.

### Previously Recorded Packet Timestamps

| Event | Relative Timestamp |
|---|---:|
| ICMP Echo Request | 0 microseconds |
| ICMP Echo Reply | 45 microseconds |

The relative timestamps are consistent with the documented request-to-reply interval of 0.045 milliseconds.

The response interval is supported by the original lab documentation, while the exact raw packet timestamp fields remain subject to PCAP verification.

Binary equivalence between the historical and standardized capture filenames also remains pending verification.

### Evidence Limitations

The documented exchange establishes successful ICMP communication for the specific observed request and reply.

It does not independently establish:

- Sustained network reliability.
- Long-term zero packet loss.
- Representative network latency.
- Accessibility of TCP or UDP ports.
- Successful DNS resolution.
- SSH or HTTP service availability.
- Correct operation of every network path.
- Absence of unrelated network or infrastructure faults.

Matching ICMP identifiers and sequence numbers support request-and-reply correlation.

Payload comparison and checksum validation can provide additional packet-level evidence when the complete raw packet contents are available.

A packet capture establishes network behavior observed at its capture location and should be correlated with host-side evidence when investigating broader infrastructure or application problems.

---

## Troubleshooting Relevance

ICMP analysis is useful when investigating:

- Host reachability failures.
- Missing Echo Replies.
- Network interface failures.
- Routing and next-hop problems.
- Firewall filtering of ICMP traffic.
- Potential packet loss.
- Response-time abnormalities.

A successful Echo Reply provides evidence of ICMP reachability for the observed exchange.

However, unsuccessful ping communication does not necessarily indicate that a destination host is offline.

ICMP traffic may be filtered, rate-limited, or affected by other network conditions even when other services remain operational.

### Complementary Linux Diagnostic Commands

Packet-level observations should be correlated with complementary Linux diagnostic commands.

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify IP addressing and interface configuration |
| `ip link show` | Inspect network interface state |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |
| `ip neigh show` | Inspect neighbor table entries |
| `ping -c 4 192.168.50.20` | Perform an additional ICMP reachability test from Server01 |
| `sudo ufw status verbose` | Inspect UFW firewall status and policy |
| `nc -zv -w 3 192.168.50.20 80` | Test TCP connectivity to the expected HTTP service |
| `curl http://192.168.50.20` | Test HTTP application-layer communication |

These commands provide complementary host-level evidence when investigating network connectivity and service availability failures.

They represent general troubleshooting guidance rather than additional commands claimed as having been executed during this specific foundational exercise.

---

## Skills Demonstrated

- Wireshark packet inspection and display filtering.
- Ethernet frame analysis.
- IPv4 header inspection.
- ICMPv4 protocol analysis.
- ICMP message type and code interpretation.
- ICMP request-and-reply correlation.
- Identifier and sequence-number interpretation.
- Ethernet and IPv4 address correlation.
- IPv4 TTL interpretation.
- Captured frame length analysis.
- Request-to-reply timing analysis.
- Network reachability verification.
- Layer 2 and Layer 3 troubleshooting.
- Differentiation between network reachability and application availability.
- Evidence-based technical documentation.

---

## Key Troubleshooting Takeaway

Successful ICMP communication establishes basic IP reachability for the observed exchange but does not independently confirm TCP connectivity, UDP service availability, DNS resolution, or successful application-layer communication.

Correlate Echo Requests and Echo Replies using their endpoints, message types, identifiers, and sequence numbers rather than relying solely on packet counts.

Payload comparison and checksum validation can provide additional corroboration when the complete packet evidence is available.

Use ICMP as an initial diagnostic tool, then verify the specific transport protocol, destination port, and application service associated with the reported issue.

Correlate packet-level observations with interface configuration, routing decisions, neighbor table state, firewall policies, and relevant service diagnostics before establishing the root cause of a connectivity failure.

State only what the available packet evidence supports.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**Technical Outcome:** Successful ICMP Echo Request and Echo Reply analyzed and documented.

**Evidence Verification:** Original lab documentation reviewed. Exact numerical identifiers, sequence values, checksum values, historical checksum validation, detailed packet header measurements, payload comparison, raw packet timestamps, and capture filename equivalence remain pending raw PCAP verification.

This exercise establishes a known-good ICMP communication baseline and is not classified as a guided or independent troubleshooting ticket.
