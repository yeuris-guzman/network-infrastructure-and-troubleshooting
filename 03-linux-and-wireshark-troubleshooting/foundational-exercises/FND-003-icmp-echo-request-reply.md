
# FND-003 — ICMP Echo Request and Reply

## Objective

Analyze a successful Internet Control Message Protocol (ICMP) Echo Request and Echo Reply exchange between two Ubuntu Server virtual machines.

Establish a known-good reference for basic IPv4 reachability, ICMP message identification, request-and-reply correlation, and packet response-time analysis.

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
| Traffic Generation Utility | ping |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

## Traffic Generation

The following command was executed on Ubuntu-Server01:

```bash
ping -c 1 192.168.50.20
```

The `-c 1` option limits the test to one ICMP Echo Request.

The `-c` option controls the number of requests, while the `-s` option can be used to specify the ICMP payload size.

## Capture Details

| Attribute | Value |
|---|---|
| PCAP Filename | Foundation_03_ICMP_Echo_Server01_Server02.pcap |
| Packets Captured | 2 |
| Capture Duration | 0.000045 seconds (45 microseconds) |
| Data Link Protocol | Ethernet |
| Network Protocol | IPv4 |
| IPv4 Protocol Number | 1 (ICMP) |
| Ethernet EtherType | 0x0800 |
| Echo Requests | 1 |
| Echo Replies | 1 |

The saved Linux packet capture was imported into Wireshark for detailed analysis of the Ethernet, IPv4, and ICMP protocol fields.

## Packet Analysis

### Complete ICMP Conversation

| Packet | Relative Time | Source | Destination | Captured Length | ICMP Type | Code |
|---|---:|---|---|---:|---|---:|
| 1 | 0 microseconds | Server01 | Server02 | 98 bytes | Echo Request (8) | 0 |
| 2 | 45 microseconds | Server02 | Server01 | 98 bytes | Echo Reply (0) | 0 |

The capture contains one ICMP Echo Request followed by its corresponding Echo Reply.

### ICMP Echo Request — Packet 1

Server01 initiates an ICMP Echo Request to test IPv4 reachability to Server02.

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
| Time to Live (TTL) | 64 |
| Protocol | ICMP (1) |
| Total Length | 84 bytes |

#### ICMP Header

| Field | Observed Value |
|---|---|
| Type | Echo Request (8) |
| Code | 0 |
| Checksum | 0xecc8 |
| Identifier (Big-Endian) | 1102 (0x044e) |
| Sequence Number (Big-Endian) | 1 (0x0001) |
| Payload Length | 56 bytes |

The ICMP type identifies the message as an Echo Request. The identifier and sequence number provide information used to correlate the request with its corresponding reply.

### ICMP Echo Reply — Packet 2

Server02 responds to the Echo Request by returning an ICMP Echo Reply to Server01.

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
| Time to Live (TTL) | 64 |
| Protocol | ICMP (1) |
| Total Length | 84 bytes |

#### ICMP Header

| Field | Observed Value |
|---|---|
| Type | Echo Reply (0) |
| Code | 0 |
| Checksum | 0xf4c8 |
| Identifier (Big-Endian) | 1102 (0x044e) |
| Sequence Number (Big-Endian) | 1 (0x0001) |
| Payload Length | 56 bytes |

The Echo Reply reverses the source and destination addresses while retaining the identifier, sequence number, and payload associated with the original request.

## Request and Reply Correlation

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| ICMP Type | 8 | 0 |
| ICMP Code | 0 | 0 |
| Identifier (Big-Endian) | 1102 | 1102 |
| Sequence Number (Big-Endian) | 1 | 1 |
| ICMP Payload Length | 56 bytes | 56 bytes |
| ICMP Payload Contents | Original payload | Identical payload |

The reversed endpoints, matching identifier, matching sequence number, and identical payload contents establish the relationship between the captured Echo Request and Echo Reply.

The different ICMP type values distinguish the request from the response.

ICMP uses message types and codes rather than TCP or UDP port numbers.

## Layer 2 and Layer 3 Correlation

Both the Ethernet MAC addresses and IPv4 addresses reverse direction between the request and reply.

The observed MAC addresses match the IPv4-to-MAC address mappings previously examined during FND-002.

This demonstrates the relationship between local Ethernet frame delivery, IPv4 addressing, and ICMP communication.

## ICMP Checksum Analysis

Independent verification of the original PCAP confirmed that both ICMP checksums are valid.

| Packet | Recorded Checksum | Validation Result |
|---|---|---|
| Echo Request | 0xecc8 | Valid |
| Echo Reply | 0xf4c8 | Valid |

The ICMP checksum is calculated over the ICMP message, including its header and payload.

The checksum values differ because the ICMP message type changes between the request and reply.

A valid ICMP checksum indicates that no corruption was detected by the checksum calculation. It does not provide cryptographic authentication or guarantee that all possible transmission errors would be detected.

## Packet Length Analysis

Both packets have a captured length of 98 bytes.

| Protocol Component | Length |
|---|---:|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| ICMP Echo Header | 8 bytes |
| ICMP Payload | 56 bytes |
| Total Captured Length | 98 bytes |

The IPv4 Total Length field contains 84 bytes, accounting for the IPv4 header, ICMP header, and ICMP payload.

The additional 14-byte Ethernet header accounts for the difference between the IPv4 packet length and the captured Ethernet frame length.

These values describe the captured representation rather than the complete physical on-wire transmission overhead.

## Time to Live (TTL) Analysis

Both captured IPv4 packets contain a TTL value of 64.

TTL limits the lifetime of an IPv4 packet and is decremented during router forwarding.

The two virtual machines communicate within the same IPv4 subnet using their respective destination MAC addresses.

The observed Ethernet addressing and documented lab topology are consistent with direct local-network communication without an intermediate IP router.

TTL alone does not establish the number of traversed routers unless the original TTL value is known.

## ICMP Response-Time Analysis

The Echo Reply was captured 45 microseconds after the Echo Request.

| Event | Relative Timestamp |
|---|---:|
| ICMP Echo Request | 0 microseconds |
| ICMP Echo Reply | 45 microseconds |
| Observed Request-to-Reply Interval | 0.045 milliseconds |

The interval represents the observed request-to-reply timing at the capture point.

This measurement may include packet transit, endpoint processing, and virtualization-related timing effects. It should not be interpreted as a pure one-way network latency measurement.

One corresponding reply was observed for the single captured request.

Although no unanswered request was observed in this capture, a single successful exchange does not establish sustained network reliability, representative latency, or a long-term packet-loss rate.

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
| `icmp.type == 8 || icmp.type == 0` | Display ICMP Echo Requests or Echo Replies |

### Additional Diagnostic Filters

The following filters provide additional ways to isolate the observed communication:

| Display Filter | Purpose |
|---|---|
| `icmp && ip.addr == 192.168.50.10` | Display ICMP traffic involving Server01 |
| `icmp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Isolate ICMP traffic between both lab servers |
| `icmp.ident == 1102 && icmp.seq == 1` | Isolate ICMP messages matching the observed big-endian identifier and sequence number |

Display filters change which recorded packets are displayed without modifying the original capture.

## Findings

The packet capture demonstrated:

- Successful ICMP Echo Request and Echo Reply communication.
- Bidirectional IPv4 communication between the observed endpoints.
- Correct identification of ICMP message types and codes.
- Request-and-reply correlation using identifiers, sequence numbers, and payload contents.
- Ethernet and IPv4 header inspection.
- Consistency with previously observed IPv4-to-MAC address mappings.
- Valid ICMP checksums in both captured packets.
- IPv4 TTL interpretation.
- Packet length and protocol overhead analysis.
- An observed request-to-reply interval of 0.045 milliseconds.

The captured exchange establishes a known-good reference for successful ICMP reachability between the two lab servers.

## Troubleshooting Relevance

ICMP analysis is useful when investigating:

- Host reachability failures.
- Missing Echo Replies.
- Network interface failures.
- Routing and next-hop problems.
- Firewall filtering of ICMP traffic.
- Potential packet loss and response-time abnormalities.

A successful Echo Reply provides evidence of ICMP reachability for the observed exchange.

However, unsuccessful ping communication does not necessarily indicate that a destination host is offline. ICMP traffic may be filtered, rate-limited, or affected by other network conditions.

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

These commands are supplementary diagnostic references for investigating connectivity failures and are not additional steps claimed to have been performed during this foundational capture.

## Key Troubleshooting Takeaway

Successful ICMP communication establishes basic IP reachability for the observed exchange but does not independently confirm TCP connectivity, UDP service availability, DNS resolution, or successful application-layer communication.

Correlate Echo Requests and Echo Replies using their endpoints, identifiers, sequence numbers, and payload contents rather than relying solely on packet counts.

Use ICMP as an initial diagnostic tool, then verify the specific transport protocol, destination port, and application service associated with the reported issue.

State only what the available packet evidence supports.

## Status

Completed — Successful ICMP Echo Request and Echo Reply analyzed and documented.
