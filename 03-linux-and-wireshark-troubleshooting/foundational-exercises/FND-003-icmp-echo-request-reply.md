# FND-003 — ICMP Echo Request and Reply

## Objective

Analyze a successful Internet Control Message Protocol (ICMP) Echo Request and Echo Reply exchange between two Ubuntu Server virtual machines.

Establish a known-good reference for:

- Basic IPv4 reachability.
- ICMP message identification.
- Request and reply correlation.
- Ethernet and IPv4 header interpretation.
- IPv4 Time to Live (TTL) analysis.
- ICMP identifier and sequence number analysis.
- Packet length interpretation.
- Checksum validation.
- Packet response-time analysis.
- Wireshark display filtering.
- Evidence-based connectivity troubleshooting.

This exercise is part of the seven completed Wireshark foundational packet analysis activities.

It establishes a successful ICMP communication baseline for comparison with subsequent Linux and Wireshark troubleshooting tickets.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Source device | Ubuntu-Server01 |
| Source IPv4 address | 192.168.50.10/24 |
| Source MAC address | 08:00:27:5f:d0:27 |
| Destination device | Ubuntu-Server02 |
| Destination IPv4 address | 192.168.50.20/24 |
| Destination MAC address | 08:00:27:d3:71:b3 |
| Internal network | labnet |
| Virtualization platform | Oracle VirtualBox |
| Traffic generation utility | ping |
| Packet capture tool | tcpdump |
| Packet analysis tool | Wireshark |

Both virtual machines operated within the same private IPv4 subnet:

    192.168.50.0/24

### Communication Path

    Ubuntu-Server01
    IPv4: 192.168.50.10
    MAC: 08:00:27:5f:d0:27
            |
    Internal Virtual Network
            |
    Ubuntu-Server02
    IPv4: 192.168.50.20
    MAC: 08:00:27:d3:71:b3

The two endpoints communicated directly over the internal virtual network.

No intermediate IP router was required for the observed on-link communication.

---

## 2. Relevant Technical Terminology

| Term | Full Meaning |
|---|---|
| ICMP | Internet Control Message Protocol |
| ICMPv6 | Internet Control Message Protocol Version 6 |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| IPv6 | Internet Protocol Version 6 |
| MAC | Media Access Control |
| ARP | Address Resolution Protocol |
| NDP | Neighbor Discovery Protocol |
| TTL | Time to Live |
| RTT | Round-Trip Time |
| PCAP | Packet Capture |
| IHL | Internet Header Length |
| DF | Don't Fragment |
| MF | More Fragments |
| MTU | Maximum Transmission Unit |
| FCS | Frame Check Sequence |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| DNS | Domain Name System |
| SSH | Secure Shell |
| HTTP | Hypertext Transfer Protocol |
| UFW | Uncomplicated Firewall |
| CLI | Command-Line Interface |
| NOC | Network Operations Center |

### Internet Control Message Protocol

ICMP supports network-layer diagnostic, informational, and error-reporting functions.

ICMPv4 is carried directly within IPv4 packets using IP protocol number 1.

It does not use TCP or UDP transport ports.

Common ICMP messages include:

- Echo Request.
- Echo Reply.
- Destination Unreachable.
- Time Exceeded.

The ping utility commonly uses ICMP Echo Requests and Echo Replies to test IP reachability.

### Ping

Ping is a network diagnostic utility used to test whether corresponding responses can be received from a destination.

For an IPv4 ping test, the requesting device normally transmits ICMP Echo Requests.

A responding destination returns ICMP Echo Replies when the relevant network and host policies permit the exchange.

Successful ping communication establishes reachability for the observed ICMP exchange.

It does not independently establish application availability.

### Ethernet

Ethernet provides data-link communication using frames.

Ethernet headers contain source and destination MAC addresses.

The destination MAC address identifies the intended local Ethernet delivery destination.

### IPv4

IPv4 provides logical network-layer addressing and packet forwarding.

An IPv4 header contains information such as:

- Source IPv4 address.
- Destination IPv4 address.
- Header length.
- Total packet length.
- Time to Live.
- Encapsulated protocol number.
- Fragmentation-related fields.
- Header checksum.

### Time to Live

TTL limits the lifetime of an IPv4 packet during network forwarding.

Routers decrement the TTL when forwarding IPv4 packets.

If the TTL expires, the packet is discarded.

An ICMP Time Exceeded message may be generated.

### Round-Trip Time

RTT describes the elapsed time associated with a request traveling toward a destination and a corresponding response returning.

The observed request-to-reply interval in a packet capture depends on the location of the capture point.

It should not automatically be treated as pure network propagation delay.

### Packet Capture

A PCAP file stores recorded packet data and associated capture timestamps.

Saved captures support repeatable offline analysis without requiring the original network traffic to be generated again.

### Wireshark

Wireshark is a graphical network protocol analyzer.

It allows inspection of packet summaries, decoded protocol fields, raw packet bytes, and communication sequences.

### tcpdump

tcpdump is a command-line packet capture and inspection utility.

It was used within the Linux networking environment to observe and collect network traffic for analysis.

---

## 3. Traffic Generation

The original Wireshark Foundation documentation records the following command.

Device: Ubuntu-Server01

```bash
ping -c 1 192.168.50.20
```

The command generated one ICMP Echo Request targeting Ubuntu-Server02.

The corresponding Echo Reply was included in the foundational packet capture.

### Command Breakdown

| Component | Purpose |
|---|---|
| `ping` | Perform an IP reachability test |
| `-c 1` | Send one Echo Request |
| `192.168.50.20` | Identify the destination IPv4 address |

### Ping Options

| Option | Purpose |
|---|---|
| `-c` | Specify the number of Echo Requests |
| `-s` | Specify the ICMP data payload size |

The number of ping requests does not normally change the size of each individual packet.

The `-c` option controls the number of requests.

The `-s` option controls the ICMP data payload size.

### Why One Echo Request Was Generated

A single request provided a simple communication sequence for identifying:

- The original Echo Request.
- The corresponding Echo Reply.
- Reversed source and destination addresses.
- Matching ICMP identifiers.
- Matching sequence numbers.
- The observed request-to-reply interval.

The two-packet capture established a clear reference for successful ICMP communication.

A single successful request does not establish long-term connectivity or packet-loss performance.

### Supplementary Capture Command

The following command provides a reusable capture reference.

Device: Ubuntu-Server02

```bash
sudo tcpdump -ni enp0s8 icmp
```

The command selects the internal interface and restricts captured traffic to ICMPv4.

It is included as supplementary diagnostic guidance rather than the confirmed original command that generated the supplied foundational PCAP.

---

## 4. Verified Capture Details

### Capture File Identification

| Attribute | Value |
|---|---|
| Historical filename | 03-icmp-echo-server01-server02.pcap |
| Standardized filename | Foundation_03_ICMP_Echo_Server01_Server02.pcap |
| Upload filename suffix | (2) |
| File format | PCAP |
| File size | 252 bytes |
| Packet records | 2 |
| Echo Requests | 1 |
| Echo Replies | 1 |
| Data-link protocol | Ethernet |
| Network protocol | IPv4 |
| Encapsulated protocol | ICMPv4 |
| Captured frame length | 98 bytes each |
| Exact capture duration | 0.000045 seconds |
| Rounded documented duration | 0.000 seconds |
| Request-to-reply interval | 0.045 milliseconds |

### Actual Supplied Filename

    Foundation_03_ICMP_Echo_Server01_Server02(2).pcap

### Raw Capture Verification

The supplied PCAP was inspected directly during the portfolio verification process.

The following details were independently confirmed from its packet records:

- Total packet count.
- Packet timestamps.
- Ethernet source and destination MAC addresses.
- Ethernet EtherType.
- IPv4 source and destination addresses.
- IPv4 header length.
- IPv4 total packet length.
- IPv4 protocol number.
- IPv4 TTL.
- IPv4 identification fields.
- IPv4 fragmentation flags and offsets.
- IPv4 header checksums.
- ICMP message types and codes.
- ICMP identifiers and sequence numbers.
- ICMP message checksums.
- ICMP data payload lengths.
- Matching request and reply payloads.
- Captured Ethernet frame lengths.
- Request-to-reply timing.

The copy included in the corrected master archive is byte-identical to the original uploaded PCAP.

The original packet capture was preserved without modification.

The historical filename is retained for documentation traceability.

Byte-for-byte equivalence with a separately retained copy under the historical filename has not been established.

---

## 5. Complete Packet Analysis

### ICMP Conversation

| Packet | Source | Destination | Length | ICMP Type | Code |
|---|---|---|---|---|---|
| 1 | Server01 | Server02 | 98 bytes | Echo Request (8) | 0 |
| 2 | Server02 | Server01 | 98 bytes | Echo Reply (0) | 0 |

Both packet records were independently inspected.

The two packets demonstrate successful ICMP Echo Request and Echo Reply communication between the lab servers.

### Protocol Distribution

| Protocol | Packet Count |
|---|---|
| Ethernet | 2 |
| IPv4 | 2 |
| ICMPv4 | 2 |

These protocol counts describe different layers of the same two captured packets.

They do not represent six separate packet records.

### Communication Flow

```text
Server01                  Server02
192.168.50.10             192.168.50.20

    ICMP Echo Request ------->
    Type 8, Code 0
    Identifier: 1102
    Sequence: 1

        <----- ICMP Echo Reply
               Type 0, Code 0
               Identifier: 1102
               Sequence: 1
```

The observed request-to-reply interval was:

    0.045 milliseconds

The matching identifier, sequence number, payload, and reversed endpoints establish the relationship between the request and reply.

---

## 6. ICMP Echo Request — Packet 1

Server01 initiated an ICMP Echo Request to test IPv4 reachability to Server02.

### Verified Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| EtherType | 0x0800 |
| Delivery type | Unicast |
| Captured frame length | 98 bytes |

The Ethernet destination MAC identified Server02 as the intended recipient of the frame.

### Verified IPv4 Header

| Field | Observed Value |
|---|---|
| IP version | 4 |
| Header length | 20 bytes |
| Total packet length | 84 bytes |
| Identification | 0x1714 |
| Don't Fragment flag | Set |
| More Fragments flag | Not set |
| Fragment offset | 0 |
| Time to Live | 64 |
| Protocol number | 1 — ICMP |
| Header checksum | 0x3e26 |
| Source IPv4 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 |

The IPv4 source and destination addresses identified the endpoints of the network-layer communication.

### Verified ICMP Header

| Field | Observed Value |
|---|---|
| Type | Echo Request (8) |
| Code | 0 |
| Checksum | 0xecc8 |
| Identifier | 1102 |
| Identifier in hexadecimal | 0x044e |
| Sequence number | 1 |
| ICMP header length | 8 bytes |
| ICMP data payload | 56 bytes |

The ICMP type identified the message as an Echo Request.

The identifier and sequence number provided information used to correlate the request with its corresponding reply.

### Diagnostic Interpretation

Packet 1 establishes that an ICMP Echo Request from Server01 toward Server02 was recorded at the capture point.

The request alone would not establish successful destination reachability.

The corresponding Echo Reply provides that additional evidence.

---

## 7. ICMP Echo Reply — Packet 2

Server02 responded to the Echo Request by returning an ICMP Echo Reply toward Server01.

### Verified Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |
| EtherType | 0x0800 |
| Delivery type | Unicast |
| Captured frame length | 98 bytes |

The Ethernet source and destination addresses reversed direction relative to the original request.

### Verified IPv4 Header

| Field | Observed Value |
|---|---|
| IP version | 4 |
| Header length | 20 bytes |
| Total packet length | 84 bytes |
| Identification | 0x5143 |
| Don't Fragment flag | Not set |
| More Fragments flag | Not set |
| Fragment offset | 0 |
| Time to Live | 64 |
| Protocol number | 1 — ICMP |
| Header checksum | 0x43f7 |
| Source IPv4 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.10 |

The IPv4 source and destination addresses also reversed direction.

### Verified ICMP Header

| Field | Observed Value |
|---|---|
| Type | Echo Reply (0) |
| Code | 0 |
| Checksum | 0xf4c8 |
| Identifier | 1102 |
| Identifier in hexadecimal | 0x044e |
| Sequence number | 1 |
| ICMP header length | 8 bytes |
| ICMP data payload | 56 bytes |

The Echo Reply retained the identifier and sequence number associated with the original request.

The reply also returned an identical 56-byte ICMP data payload.

### Diagnostic Interpretation

Packet 2 establishes that a corresponding ICMP Echo Reply was recorded at the capture point.

The matching fields and reversed endpoints support correlation with Packet 1.

Together, the two packets establish successful ICMP communication for the observed exchange.

---

## 8. Request and Reply Correlation

| Field | Echo Request | Echo Reply |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| ICMP type | 8 | 0 |
| ICMP code | 0 | 0 |
| ICMP identifier | 1102 | 1102 |
| ICMP sequence | 1 | 1 |
| IPv4 TTL | 64 | 64 |
| ICMP data payload | 56 bytes | 56 bytes |
| Captured frame length | 98 bytes | 98 bytes |

### ICMP Identifier

Both packets contained the following identifier:

    Decimal: 1102
    Hexadecimal: 0x044e

The identifier helps associate Echo Replies with the relevant Echo Request activity.

The identifier is not a TCP or UDP port number.

### ICMP Sequence Number

Both packets contained sequence number:

    1

Sequence numbers help distinguish individual requests within an ICMP Echo exchange.

When multiple requests are generated, sequence numbers can help identify missing, duplicated, or corresponding replies.

### Byte-Order Consideration

The identifier and sequence number values in this document are interpreted using network byte order.

Some protocol analysis tools may display additional little-endian interpretations of these fields.

Those alternative interpretations do not represent separate identifier or sequence fields within the packet.

### Payload Correlation

Both ICMP messages contained 56 bytes of data.

Direct comparison of the captured payloads established that they were byte-for-byte identical.

This provides additional evidence that the Echo Reply corresponds to the original Echo Request.

### Correlation Summary

The request and reply were correlated using:

- Reversed IPv4 source and destination addresses.
- Reversed Ethernet source and destination addresses.
- Corresponding ICMP message types.
- Matching ICMP code values.
- Matching ICMP identifiers.
- Matching ICMP sequence numbers.
- Identical ICMP data payloads.
- Closely associated capture timestamps.

The different ICMP type values distinguish the request from the reply.

---

## 9. Layer 2 and Layer 3 Correlation

### Layer 2 — Ethernet

| Packet | Source MAC | Destination MAC |
|---|---|---|
| Echo Request | 08:00:27:5f:d0:27 | 08:00:27:d3:71:b3 |
| Echo Reply | 08:00:27:d3:71:b3 | 08:00:27:5f:d0:27 |

The observed MAC addresses match the IPv4-to-MAC address mappings previously examined during FND-002.

### Previously Observed Address Mappings

| Device | IPv4 Address | MAC Address |
|---|---|---|
| Server01 | 192.168.50.10 | 08:00:27:5f:d0:27 |
| Server02 | 192.168.50.20 | 08:00:27:d3:71:b3 |

The MAC-address information is consistent across the ARP and ICMP foundational captures.

The supplied ICMP capture does not contain a separate ARP exchange.

The absence of ARP packets does not independently establish the exact neighbor-cache state before the ping.

### Layer 3 — IPv4

| Packet | Source IPv4 | Destination IPv4 |
|---|---|---|
| Echo Request | 192.168.50.10 | 192.168.50.20 |
| Echo Reply | 192.168.50.20 | 192.168.50.10 |

Both the Ethernet MAC addresses and IPv4 addresses reversed direction between the request and reply.

This demonstrates the relationship between local Ethernet frame delivery, IPv4 addressing, and ICMP communication.

### Protocol Encapsulation

```text
Ethernet Frame
    |
    +-- IPv4 Packet
            |
            +-- ICMP Message
                    |
                    +-- ICMP Data Payload
```

The Ethernet header provides local frame-delivery information.

The IPv4 header provides network-layer addressing and identifies ICMP as the encapsulated protocol.

The ICMP message provides the Echo Request or Echo Reply information.

### Verified Protocol Identifiers

| Protocol Field | Observed Value |
|---|---|
| Ethernet EtherType | 0x0800 — IPv4 |
| IPv4 protocol number | 1 — ICMP |
| ICMP Echo Request type | 8 |
| ICMP Echo Reply type | 0 |
| ICMP Echo code | 0 |

These values were confirmed directly from both raw packet records.

### ICMP Versus TCP and UDP

ICMP does not use TCP or UDP source and destination ports.

IPv4 identifies ICMP using protocol number 1.

For comparison:

| IPv4 Protocol Number | Protocol |
|---|---|
| 1 | ICMP |
| 6 | TCP |
| 17 | UDP |

ICMP uses message types, codes, and message-specific fields rather than transport-layer port numbers.

---

## 10. ICMP Checksum Analysis

ICMPv4 includes a checksum field used to detect certain forms of corruption within the ICMP message.

The checksum covers the ICMP header and data payload.

### Verified ICMP Checksums

| Packet | Recorded Checksum | Validation |
|---|---|---|
| Echo Request | 0xecc8 | Valid |
| Echo Reply | 0xf4c8 | Valid |

Both checksums were independently validated during the raw PCAP verification.

### Checksum Calculation

The ICMPv4 checksum uses a one's-complement calculation over the ICMP message.

For validation, the captured message is processed as 16-bit words, including its existing checksum field.

After folding any carries, a valid message produces a one's-complement sum of:

    0xffff

The independent validation produced this result for both captured ICMP messages.

### Why the ICMP Checksums Differed

The request and reply contained identical identifiers, sequence numbers, and data payloads.

However, their ICMP message types differed.

| Packet | ICMP Type | Checksum |
|---|---|---|
| Echo Request | 8 | 0xecc8 |
| Echo Reply | 0 | 0xf4c8 |

Because the checksum covers the ICMP type field, changing the message type affects the resulting checksum.

The different checksum values are consistent with the different ICMP message types.

### Checksum Limitations

A valid checksum indicates that the checksum calculation did not detect corruption in the captured message.

It does not provide:

- Cryptographic authentication.
- Encryption.
- Proof of sender identity.
- Guaranteed detection of every possible error.
- Protection against intentional packet modification.

Checksum validation should not be confused with cryptographic integrity verification.

---

## 11. IPv4 Header Checksum Analysis

IPv4 contains a checksum that covers its own header.

Unlike the ICMP checksum, the IPv4 header checksum does not cover the encapsulated ICMP message or its data payload.

### Verified IPv4 Header Checksums

| Packet | Recorded Checksum | Validation |
|---|---|---|
| Echo Request | 0x3e26 | Valid |
| Echo Reply | 0x43f7 | Valid |

Both IPv4 header checksums were independently validated using the captured 20-byte IPv4 headers.

Both produced a valid one's-complement sum of:

    0xffff

### Checksum Scope Comparison

| Checksum | Coverage |
|---|---|
| IPv4 header checksum | IPv4 header |
| ICMPv4 checksum | ICMP header and data |
| Ethernet FCS | Ethernet frame error detection |

The Ethernet Frame Check Sequence was not included as an additional four-byte field in the supplied captured frame data.

No separate Ethernet FCS validation is claimed.

### Checksum Verification Summary

| Verification | Result |
|---|---|
| Packet 1 IPv4 header checksum | Valid |
| Packet 1 ICMP checksum | Valid |
| Packet 2 IPv4 header checksum | Valid |
| Packet 2 ICMP checksum | Valid |

The four checksum validations were performed during the subsequent raw PCAP audit.

They are not presented as additional checksum calculations performed during the original Wireshark exercise.

---

## 12. Packet Length Analysis

Both captured Ethernet frames were 98 bytes.

The raw PCAP independently confirms the individual protocol component lengths.

### Verified Protocol Structure

| Component | Captured Length |
|---|---|
| Ethernet header | 14 bytes |
| IPv4 header | 20 bytes |
| ICMP Echo header | 8 bytes |
| ICMP data payload | 56 bytes |
| Total captured frame | 98 bytes |

Both packets contained an untagged Ethernet header and an IPv4 header without options.

### ICMP Message Length

```text
ICMP header:        8 bytes
ICMP data payload: 56 bytes
                   --------
ICMP message:      64 bytes
```

### IPv4 Total Packet Length

```text
IPv4 header:  20 bytes
ICMP message: 64 bytes
              --------
IPv4 packet:  84 bytes
```

The IPv4 Total Length field in both packets contained 84 bytes.

### Captured Ethernet Frame Length

```text
Ethernet header: 14 bytes
IPv4 packet:     84 bytes
                 --------
Captured frame:  98 bytes
```

The calculated component lengths match the captured frame lengths.

### Internet Header Length

The IPv4 Internet Header Length field contained a value of 5.

The field expresses the IPv4 header length in 32-bit words.

```text
5 x 4 bytes = 20 bytes
```

Both packets therefore contained a 20-byte IPv4 header.

No additional IPv4 options were present in either captured header.

### Ping Payload Size

The observed ICMP data payload was 56 bytes.

The complete ICMP message was 64 bytes because it also contained the eight-byte ICMP Echo header.

The IPv4 packet and Ethernet frame included additional protocol headers.

These values should not be confused with one another.

### Captured Length Versus Physical Frame Length

Captured frame lengths should not automatically be interpreted as complete physical on-wire transmission lengths.

Packet capture environments may omit certain Ethernet overhead, including the Frame Check Sequence.

The supplied PCAP records contain 98 captured bytes per frame.

No additional physical Ethernet transmission overhead is claimed as captured evidence.

### PCAP File Size Calculation

The supplied file uses the classic PCAP format.

| Component | Length |
|---|---|
| Global PCAP header | 24 bytes |
| Packet 1 record header | 16 bytes |
| Packet 1 captured data | 98 bytes |
| Packet 2 record header | 16 bytes |
| Packet 2 captured data | 98 bytes |
| Total file size | 252 bytes |

The calculated total matches the actual supplied PCAP file size.

The complete PCAP file size includes capture-format metadata in addition to recorded Ethernet frame data.

---

## 13. IPv4 Identification and Fragmentation Analysis

### Verified IPv4 Identification Fields

| Packet | Identification |
|---|---|
| Echo Request | 0x1714 |
| Echo Reply | 0x5143 |

The IPv4 identification fields were different because the request and reply were separate IPv4 packets.

The IPv4 identification field is distinct from the ICMP Echo identifier.

### IPv4 Identification Versus ICMP Identifier

| Field | Purpose |
|---|---|
| IPv4 identification | Supports IPv4 fragment identification and reassembly |
| ICMP Echo identifier | Supports Echo Request and Echo Reply correlation |

The request and reply contained different IPv4 identification values but matching ICMP Echo identifiers.

These fields should not be confused during packet analysis.

### Verified Fragmentation Fields

| Field | Echo Request | Echo Reply |
|---|---|---|
| Don't Fragment | Set | Not set |
| More Fragments | Not set | Not set |
| Fragment offset | 0 | 0 |

Neither captured packet represented a fragmented IPv4 datagram.

### Don't Fragment

The DF flag indicates that IPv4 fragmentation is not permitted for the packet when the flag is set.

The Echo Request contained the DF flag.

The Echo Reply did not.

The difference is not inherently an indication of a network fault.

### More Fragments

The MF flag indicates whether additional fragments follow the current fragment.

Neither captured packet had the MF flag set.

### Fragment Offset

The fragment offset identifies a fragment's position within the original IPv4 payload.

Both captured packets had a fragment offset of zero.

### Maximum Transmission Unit

MTU identifies the maximum packet size supported at a relevant network interface or link layer.

Fragmentation-related fields can be useful when investigating:

- MTU mismatches.
- Path MTU Discovery.
- Oversized IPv4 packets.
- Fragmentation-related connectivity failures.

The supplied ICMP capture does not establish a separate MTU investigation or Path MTU Discovery test.

The fragmentation fields are included because they were directly verified during the subsequent packet audit.

---

## 14. Time to Live Analysis

Both captured IPv4 packets contained a TTL value of 64.

| Packet | Observed IPv4 TTL |
|---|---|
| Echo Request | 64 |
| Echo Reply | 64 |

### TTL Function

TTL limits the lifetime of an IPv4 packet during network forwarding.

A router normally decrements the TTL by one when forwarding an IPv4 packet.

If the TTL reaches zero, the packet is discarded.

An ICMP Time Exceeded message may be returned to the source.

### Observed Lab Behavior

The two virtual machines communicated directly within the same IPv4 subnet:

    192.168.50.0/24

The observed Ethernet destination addresses identified the other lab endpoint rather than an intermediate router.

The documented network topology and captured addressing were consistent with direct on-link communication.

No intermediate routed hop was observed.

### TTL Interpretation Limitation

The observed TTL value alone does not establish the number of traversed routers unless the original TTL is known.

Different operating systems and configurations may use different initial TTL values.

An observed TTL of 64 should not automatically be interpreted as proof that a packet traversed zero routers in every network environment.

In this lab, the direct communication interpretation is supported by the documented topology and Ethernet addressing in addition to the TTL values.

### Troubleshooting Relevance

TTL information can be useful when investigating:

- Unexpected routing paths.
- Routing loops.
- TTL expiration.
- Differences in network forwarding behavior.

However, a single TTL observation does not establish the complete path taken by a packet.

---

## 15. ICMP Response-Time Analysis

The original Foundation documentation records a measured response interval of:

    0.045 milliseconds

The supplied raw PCAP independently confirms this measurement.

### Verified Timing Results

| Measurement | Result |
|---|---|
| Request frame | 1 |
| Reply frame | 2 |
| Request fractional timestamp | 424356 microseconds |
| Reply fractional timestamp | 424401 microseconds |
| Request-to-reply interval | 45 microseconds |
| Request-to-reply interval | 0.045 milliseconds |
| Complete capture duration | 0.000045 seconds |
| Rounded documented duration | 0.000 seconds |

Both packets were recorded within the same whole-second timestamp.

### Timing Calculation

```text
424401 - 424356 = 45 microseconds

45 microseconds = 0.045 milliseconds

45 microseconds = 0.000045 seconds
```

Because the capture contains only the request and corresponding reply, the request-to-reply interval is also the complete observed capture duration.

### Why the Rounded Duration Was 0.000 Seconds

The original capture inventory rounded the duration to three decimal places.

The actual interval was shorter than one millisecond.

The rounded value does not mean that both packets occurred simultaneously.

### Timing Interpretation

The measured interval represents the elapsed time between the recorded request and reply at the capture point.

It may include:

- Virtual network communication delay.
- Destination ICMP processing.
- Operating-system scheduling behavior.
- Capture-point-specific timing effects.

The measurement should not be interpreted as:

- Pure physical network propagation delay.
- Isolated destination processing time.
- A general network performance benchmark.
- A guaranteed response time for future requests.
- A measured production service-level agreement.

### Packet Loss Limitation

The capture contains one request and one corresponding reply.

This establishes that the observed request received a response.

It does not establish sustained zero packet loss across a longer monitoring period.

A larger and appropriately designed test would be required to evaluate longer-term packet-loss behavior.

---

## 16. Wireshark Analysis Techniques

The original foundational exercise used Wireshark to inspect Ethernet, IPv4, and ICMP information.

### Packet List Pane

The Packet List pane provides a summary of the recorded communication.

Relevant information includes:

- Packet number.
- Timestamp.
- Source address.
- Destination address.
- Protocol.
- Packet length.
- Packet summary.

The pane was used to identify the two-packet ICMP conversation.

### Packet Details Pane

The Packet Details pane provides decoded protocol information.

Relevant fields include:

- Ethernet source and destination MAC addresses.
- IPv4 source and destination addresses.
- IPv4 TTL.
- ICMP message type.
- ICMP message code.
- ICMP identifier.
- ICMP sequence number.

The decoded information supported request and reply correlation.

### Packet Bytes Pane

The Packet Bytes pane provides access to the underlying captured packet data.

The subsequent raw PCAP verification independently confirmed:

- Ethernet and IPv4 header values.
- ICMP header values.
- Captured frame lengths.
- Identical ICMP data payloads.
- Recorded checksum values.

The original exercise and subsequent raw PCAP audit are distinguished from one another.

The independent verification did not require regenerating the original network traffic.

### Why Multiple Protocol Layers Were Inspected

The ICMP summary established the message type.

The IPv4 header established the logical network endpoints.

The Ethernet header established the local frame-delivery endpoints.

Examining the three protocol layers together provided a more complete understanding of the communication.

---

## 17. Documented Wireshark Display Filters

The original Foundation document confirms that seven display filters were practiced during the ICMP analysis.

### All ICMP Traffic

```wireshark
icmp
```

Displays packets decoded as ICMPv4.

Expected result: both packets.

### ICMP Echo Requests

```wireshark
icmp.type == 8
```

Displays ICMP Echo Request messages.

Expected result: Packet 1.

### ICMP Echo Replies

```wireshark
icmp.type == 0
```

Displays ICMP Echo Reply messages.

Expected result: Packet 2.

### Echo Requests Originating From Server01

```wireshark
icmp.type == 8 &&
ip.src == 192.168.50.10
```

Displays Echo Requests originating from Server01.

Expected result: Packet 1.

### Echo Replies Originating From Server02

```wireshark
icmp.type == 0 &&
ip.src == 192.168.50.20
```

Displays Echo Replies originating from Server02.

Expected result: Packet 2.

### ICMP Traffic Involving Server02

```wireshark
icmp &&
ip.addr == 192.168.50.20
```

Displays ICMP traffic where Server02 is either the source or destination.

Expected result: both packets.

### Combined Echo Request and Echo Reply Filter

```wireshark
icmp.type == 8 ||
icmp.type == 0
```

Displays either ICMP Echo Requests or ICMP Echo Replies.

Expected result: both packets.

### Filter Summary

| Filter | Matching Packets |
|---|---|
| All ICMP | 1 and 2 |
| Echo Requests | 1 |
| Echo Replies | 2 |
| Requests from Server01 | 1 |
| Replies from Server02 | 2 |
| ICMP involving Server02 | 1 and 2 |
| Requests or replies | 1 and 2 |

The expected results are consistent with the original documented filtering exercise and verified raw packet fields.

The subsequent PCAP verification did not involve rerunning these filters in Wireshark.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## 18. Supplementary Wireshark Display Filters

The following filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

### ICMP Traffic Involving Server01

```wireshark
icmp &&
ip.addr == 192.168.50.10
```

Displays ICMP traffic involving Server01.

Both captured packets match these conditions.

### ICMP Traffic Between Both Lab Servers

```wireshark
icmp &&
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20
```

Displays ICMP communication between the two lab servers.

Both captured packets match these conditions.

### ICMP Identifier

```wireshark
icmp.ident == 1102
```

Displays ICMP messages containing the verified identifier.

Both captured packets contain this identifier.

### ICMP Sequence Number

```wireshark
icmp.seq == 1
```

Displays ICMP messages containing the verified sequence number.

Both captured packets contain this sequence number.

### Combined Identifier and Sequence Filter

```wireshark
icmp.ident == 1102 &&
icmp.seq == 1
```

Displays ICMP messages containing the matching identifier and sequence number.

Both captured packets match these field values.

### IPv4 TTL

```wireshark
icmp &&
ip.ttl == 64
```

Displays ICMP traffic with an IPv4 TTL of 64.

Both captured packets contain this TTL value.

### IPv4 Don't Fragment Flag

```wireshark
icmp &&
ip.flags.df == 1
```

Displays ICMP traffic with the IPv4 Don't Fragment flag set.

The verified Packet 1 fields match these conditions.

### ICMP Destination Unreachable

```wireshark
icmp.type == 3
```

Displays ICMPv4 Destination Unreachable messages.

Neither packet in the supplied capture contains this message type.

### ICMP Time Exceeded

```wireshark
icmp.type == 11
```

Displays ICMPv4 Time Exceeded messages.

Neither packet in the supplied capture contains this message type.

### Capture Filters Versus Display Filters

| Filter Type | Purpose |
|---|---|
| Capture filter | Select traffic for recording |
| Display filter | Select recorded packets for viewing |

A supplementary tcpdump capture filter is:

```text
icmp and host 192.168.50.20
```

A corresponding Wireshark display filter is:

```wireshark
icmp &&
ip.addr == 192.168.50.20
```

Both expressions restrict attention to ICMP traffic involving Server02.

However, they operate at different stages of packet analysis and use different filter syntax.

---

## 19. Findings

The original documented packet analysis and subsequent raw PCAP verification established:

- Two captured ICMP packet records.
- One ICMP Echo Request.
- One corresponding ICMP Echo Reply.
- Successful ICMP communication between the lab servers.
- Bidirectional IPv4 communication for the observed exchange.
- Identification of ICMP message types and codes.
- Matching ICMP identifier of 1102.
- Matching ICMP sequence number of 1.
- Identical 56-byte ICMP data payloads.
- Ethernet source and destination MAC address identification.
- IPv4 source and destination address identification.
- Reversal of Ethernet and IPv4 endpoints.
- Consistency with previously observed ARP address mappings.
- Ethernet EtherType 0x0800.
- IPv4 protocol number 1.
- An IPv4 TTL value of 64 in both packets.
- A 20-byte IPv4 header in both packets.
- An 84-byte IPv4 packet length in both packets.
- A 98-byte captured frame length in both packets.
- Valid IPv4 header checksums.
- Valid ICMP message checksums.
- No observed IPv4 fragmentation.
- A verified 45-microsecond request-to-reply interval.
- Practical Wireshark ICMP display filtering.

The captured exchange establishes a known-good reference for successful ICMP reachability between the two lab servers.

---

## 20. Troubleshooting Relevance

ICMP analysis is useful when investigating:

- Host reachability failures.
- Missing Echo Replies.
- Network interface failures.
- Neighbor resolution problems.
- Routing and next-hop problems.
- Firewall filtering of ICMP traffic.
- Potential packet loss.
- Response-time abnormalities.
- TTL-related forwarding failures.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| Request and corresponding reply | Observed ICMP exchange succeeded |
| Request without a reply | Investigate filtering, loss, or reachability |
| Destination Unreachable | Inspect the ICMP code and network conditions |
| Time Exceeded | Investigate TTL expiration or related conditions |
| Successful ping but failed TCP | Investigate listeners and transport filtering |
| Successful ping but failed HTTP | Investigate application availability and policy |
| Successful IP ping but failed hostname lookup | Investigate DNS resolution |

These observations provide troubleshooting clues rather than definitive root-cause identification without supporting evidence.

### Missing Echo Replies

An Echo Request without a corresponding Echo Reply may justify investigation into:

- Destination interface state.
- Incorrect IP addressing.
- Incorrect subnet masks.
- Routing failures.
- Neighbor resolution failures.
- Firewall filtering.
- ICMP rate limiting.
- Destination availability.
- Packet loss.

A capture at one observation point does not independently establish where the request or reply was lost.

### Destination Unreachable

ICMPv4 Destination Unreachable messages use type 3.

The associated code provides additional information about the reported condition.

Examples include:

| Code | Meaning |
|---|---|
| 0 | Network unreachable |
| 1 | Host unreachable |
| 3 | Port unreachable |
| 4 | Fragmentation needed with DF set |

The appropriate interpretation depends on the message code, source, surrounding traffic, and network configuration.

No Destination Unreachable message was observed in the supplied foundational capture.

### Time Exceeded

ICMPv4 Time Exceeded messages use type 11.

Code 0 indicates TTL expiration during transit.

Code 1 relates to fragment reassembly time expiration.

No Time Exceeded message was observed in the supplied foundational capture.

### Why an Unsuccessful Ping Does Not Prove a Host Is Offline

A destination may remain operational while ICMP Echo Requests or Echo Replies are filtered.

Network devices and hosts may also rate-limit ICMP traffic.

Application-specific testing and host-level diagnostics may be necessary before determining that a destination is unavailable.

### Why Successful Ping Is Not Sufficient

Successful ICMP communication does not independently establish:

- TCP connection establishment.
- UDP service availability.
- DNS resolution.
- SSH authentication.
- HTTP application functionality.
- Application authorization.
- Correct firewall configuration.

The specific service associated with the reported issue must be tested separately.

---

## 21. Complementary Linux Diagnostics

The following commands provide supplementary host-level and application-level troubleshooting references.

They are not presented as additional troubleshooting steps performed during this foundational packet analysis exercise.

### Client-Side Diagnostics

Device: Ubuntu-Server01

```bash
ip addr show
ip link show
ip route get 192.168.50.20
ip neigh show
ip neigh show 192.168.50.20
ping -c 4 192.168.50.20
```

### Client Command Interpretation

| Command | Purpose |
|---|---|
| `ip addr show` | Verify interface addressing |
| `ip link show` | Inspect interface state |
| `ip route get` | Inspect selected destination route |
| `ip neigh show` | Inspect neighbor-table entries |
| Targeted neighbor inspection | Inspect Server02's mapping |
| `ping -c 4` | Perform additional IPv4 reachability testing |

### Why Route Selection Should Be Verified

The selected route determines the outgoing interface and whether a destination is treated as on-link or reached through a gateway.

An incorrect route can produce connectivity failures even when the endpoint's interface remains operational.

### Why Neighbor Resolution Should Be Verified

For directly reachable IPv4 destinations, the host normally needs the appropriate link-layer address.

An unresolved or failed neighbor entry can prevent the intended IPv4 packet from reaching its destination.

The separate FND-002 ARP exercise provides a reference for this behavior.

### Server-Side Diagnostics

Device: Ubuntu-Server02

```bash
ip addr show
ip link show
ip neigh show 192.168.50.10
sudo ufw status verbose
```

These commands support verification of destination addressing, interface state, neighbor information, and host-based firewall policy.

UFW status output is useful but does not independently establish every possible ICMP filtering condition.

Additional inspection of the active packet-filtering configuration may be required.

### Observe ICMP Traffic

Either relevant lab endpoint:

```bash
sudo tcpdump -ni enp0s8 icmp
```

This command displays ICMP traffic observed on the internal interface.

### Observe ARP and ICMP Together

```bash
sudo tcpdump -ni enp0s8 'arp or icmp'
```

This command allows neighbor-resolution traffic and ICMP communication to be observed together.

It can help distinguish address-resolution problems from higher-layer reachability failures.

### Save an ICMP Capture

```bash
sudo tcpdump -ni enp0s8 \
  -w ~/icmp-analysis.pcap \
  'icmp and host 192.168.50.20'
```

This supplementary command saves relevant ICMP traffic for offline analysis.

The example filename is not the historical filename of the supplied foundational capture.

### Read a Saved ICMP Capture

```bash
tcpdump -nn -r ~/icmp-analysis.pcap
```

This command reads the saved example capture without generating new network traffic.

### Transport-Layer Verification

Device: Ubuntu-Server01

```bash
nc -zv -w 3 192.168.50.20 80
```

This command tests TCP connection establishment to Server02's expected HTTP service port.

A successful TCP connection provides transport-layer evidence beyond an ICMP ping.

### Application-Layer Verification

Device: Ubuntu-Server01

```bash
curl -v http://192.168.50.20
```

This command tests HTTP application communication.

The response status and returned content can be inspected to establish whether the observed HTTP request succeeded.

The FND-001 HTTP exercise provides a known-good reference for this application behavior.

### Server-Side Application Verification

Device: Ubuntu-Server02

```bash
sudo ss -lntp 'sport = :80'
systemctl status nginx
```

These supplementary commands inspect the expected TCP listening socket and Nginx service state.

### Recommended Troubleshooting Sequence

1. Verify endpoint IP addressing and subnet mask.
2. Inspect network interface state.
3. Inspect the selected route toward the destination.
4. Inspect relevant neighbor-table information.
5. Perform an ICMP reachability test.
6. Observe packet behavior when necessary.
7. Verify destination-side configuration and filtering.
8. Test the relevant TCP or UDP service.
9. Verify application-specific functionality.
10. Document findings and remaining limitations.

The appropriate sequence depends on the reported symptoms and available evidence.

---

## 22. IPv4 ICMP Versus ICMPv6

ICMPv4 and ICMPv6 provide related diagnostic and control functions for different IP address families.

### Protocol Comparison

| Attribute | ICMPv4 | ICMPv6 |
|---|---|---|
| Address family | IPv4 | IPv6 |
| Protocol identifier | 1 | 58 |
| Echo Request type | 8 | 128 |
| Echo Reply type | 0 | 129 |
| Lifetime field | TTL | Hop Limit |
| Neighbor resolution | ARP is separate | ICMPv6 Neighbor Discovery |

### IPv6 Neighbor Discovery

IPv6 does not use ARP.

IPv6 Neighbor Discovery operates using ICMPv6 messages.

Relevant message types include:

| ICMPv6 Type | Message |
|---|---|
| 133 | Router Solicitation |
| 134 | Router Advertisement |
| 135 | Neighbor Solicitation |
| 136 | Neighbor Advertisement |

These messages support functions such as router discovery, address resolution, and neighbor reachability verification.

### IPv6 Checksum Distinction

ICMPv6 checksum calculation includes an IPv6 pseudo-header in addition to the ICMPv6 message.

IPv6 does not contain an IPv4-style header checksum.

The checksum calculations verified in this foundational exercise apply specifically to IPv4 and ICMPv4.

### Supplementary IPv6 Diagnostics

```bash
ip -6 addr show
ip -6 route show
ip -6 neigh show
```

These commands provide IPv6 addressing, routing, and neighbor-table information.

### Supplementary Wireshark ICMPv6 Filter

```wireshark
icmpv6
```

Displays traffic decoded as ICMPv6.

### IPv6 Echo Request and Reply Filter

```wireshark
icmpv6.type == 128 ||
icmpv6.type == 129
```

Displays ICMPv6 Echo Requests and Echo Replies.

These IPv6 explanations and filters are supplementary technical references.

The supplied FND-003 capture contains ICMPv4 rather than ICMPv6.

No separate IPv6 ping or Neighbor Discovery exchange is attributed to this capture.

---

## 23. Technical Interview Review

### How Would You Explain This Exercise During an Interview?

I analyzed a successful ICMP Echo Request and Echo Reply exchange between two Ubuntu Server virtual machines connected to the same internal VirtualBox network.

I generated one ping from Server01 to Server02 and inspected the resulting two-packet capture using Wireshark.

I examined the Ethernet and IPv4 source and destination addresses, ICMP message types, identifiers, sequence numbers, TTL values, and response timing.

The request used ICMP type 8, while the reply used type 0.

The matching identifiers and sequence numbers, along with the reversed endpoints, allowed me to correlate the request with its corresponding reply.

The observed request-to-reply interval was 0.045 milliseconds.

During subsequent portfolio verification, the original PCAP also confirmed the individual packet component lengths, identical ICMP payloads, and valid IPv4 and ICMP checksums.

The main lesson was that successful ICMP communication establishes basic reachability for the observed exchange, but it does not independently establish that services such as DNS, SSH, or HTTP are functioning.

### What Is ICMP?

ICMP is Internet Control Message Protocol.

It supports network-layer diagnostic, informational, and error-reporting functions.

Ping commonly uses ICMP Echo Requests and Echo Replies to test IP reachability.

### What OSI Layer Does ICMP Operate At?

ICMP is generally associated with Layer 3, the Network layer.

ICMPv4 is carried directly within IPv4 packets.

It does not use TCP or UDP transport ports.

### What Is the Difference Between ICMP and TCP?

ICMP supports network-layer diagnostic and control functions.

TCP provides connection-oriented transport services for applications.

ICMP does not establish a TCP connection or use TCP port numbers.

### What Is the Difference Between ICMP and UDP?

UDP provides connectionless transport services using source and destination ports.

ICMP provides network-layer diagnostic and control messages using types, codes, and message-specific fields.

### What Is the ICMP Echo Request Type?

For ICMPv4, an Echo Request uses type 8 and code 0.

### What Is the ICMP Echo Reply Type?

For ICMPv4, an Echo Reply uses type 0 and code 0.

### What Is the IPv4 Protocol Number for ICMP?

ICMPv4 uses IPv4 protocol number 1.

### Does ICMP Use Port Numbers?

No.

ICMP does not use TCP or UDP source and destination ports.

It uses message types, codes, and additional message-specific fields.

### Why Did You Use `ping -c 1`?

The command generated one Echo Request.

This produced a simple communication sequence that made it easier to correlate the request with its corresponding reply.

### What Is the Difference Between `ping -c` and `ping -s`?

The `-c` option specifies the number of requests.

The `-s` option specifies the ICMP data payload size.

Changing the request count does not normally change the size of each individual packet.

### How Did You Correlate the Echo Request and Echo Reply?

I compared the source and destination addresses, ICMP message types, identifier, and sequence number.

The endpoints reversed direction, while the identifier and sequence number matched.

The subsequent raw PCAP verification also confirmed identical data payloads.

### What Was the ICMP Identifier?

The verified identifier was 1102 in decimal, or 0x044e in hexadecimal.

Both the request and reply contained the same identifier.

### What Was the Sequence Number?

Both packets contained sequence number 1 when interpreted using network byte order.

### What Is the Purpose of an ICMP Sequence Number?

It helps distinguish individual Echo Requests and correlate their corresponding replies.

It can also assist in identifying missing or duplicated responses during multi-request ping tests.

### What Is the Difference Between the IPv4 Identification Field and the ICMP Identifier?

The IPv4 identification field supports fragment identification and reassembly.

The ICMP Echo identifier helps correlate Echo Requests and Echo Replies.

They are separate fields with different purposes.

### What Was the TTL Value?

Both captured IPv4 packets contained a TTL of 64.

### What Is TTL?

TTL is Time to Live.

It limits the lifetime of an IPv4 packet during forwarding.

Routers decrement the value when forwarding packets.

A packet is discarded when its TTL expires.

### Does a TTL of 64 Prove That No Router Was Traversed?

Not by itself.

The original TTL must be known to infer how many times it was decremented.

In this lab, the documented topology and Ethernet destination addresses also supported direct communication between the two endpoints.

### What Was the Observed Response Time?

The observed request-to-reply interval was 0.045 milliseconds, or 45 microseconds.

### Was 0.045 Milliseconds the Pure Network Latency?

Not necessarily.

It was the elapsed time between the captured request and reply.

The measurement may include network transit, destination processing, and virtualized environment behavior.

### Why Did the Original Capture Duration Display 0.000 Seconds?

The original duration was rounded to three decimal places.

The actual interval was 0.000045 seconds.

The rounded value did not mean that the packets occurred simultaneously.

### How Large Were the Captured Ethernet Frames?

Both captured frames were 98 bytes.

### How Was the 98-Byte Frame Length Calculated?

The captured frame contained:

- 14-byte Ethernet header.
- 20-byte IPv4 header.
- 8-byte ICMP Echo header.
- 56-byte ICMP data payload.

Together, these components totaled 98 bytes.

### What Was the IPv4 Packet Length?

The IPv4 packet length was 84 bytes.

It included the 20-byte IPv4 header and 64-byte ICMP message.

### What Was the ICMP Data Payload Size?

The ICMP data payload was 56 bytes in both packets.

The subsequent raw PCAP verification confirmed that the request and reply payloads were identical.

### What Is an ICMP Checksum?

It is an error-detection value calculated over the ICMP message, including its header and data payload.

It helps detect certain forms of message corruption.

### Were the Captured Checksums Valid?

Yes.

The subsequent raw PCAP verification independently validated both IPv4 header checksums and both ICMP message checksums.

### Why Did the ICMP Request and Reply Have Different Checksums?

Their ICMP message types differed.

The checksum covers the message type field, so changing the type affects the calculated checksum.

### Does a Valid Checksum Prove That a Packet Is Authentic?

No.

A checksum provides error-detection functionality.

It does not provide cryptographic authentication or prove the sender's identity.

### What Is the Difference Between the IPv4 and ICMP Checksums?

The IPv4 checksum covers the IPv4 header.

The ICMPv4 checksum covers the ICMP message, including its header and data payload.

### What Does the Don't Fragment Flag Mean?

The DF flag indicates that IPv4 fragmentation is not permitted for the packet when the flag is set.

It can be relevant to MTU and Path MTU Discovery troubleshooting.

### Were the Captured Packets Fragmented?

No fragmentation was observed.

Both packets had a fragment offset of zero and the More Fragments flag was not set.

### Why Did You Inspect Ethernet MAC Addresses?

The Ethernet addresses helped establish local frame-delivery behavior.

They also matched the IPv4-to-MAC address mappings examined during the separate ARP foundational exercise.

### What Is the Relationship Between ARP and ICMP?

ARP helps resolve appropriate on-link IPv4 addresses to link-layer addresses.

ICMP supports network-layer diagnostic communication.

A host may need successful neighbor resolution before transmitting an IPv4 ICMP packet over Ethernet.

### Did This Capture Contain ARP Traffic?

No.

The supplied capture contained two ICMP packets.

ARP behavior was examined separately in FND-002.

### Does a Successful Ping Prove That a Web Server Is Working?

No.

A successful ping establishes ICMP reachability for the observed exchange.

I would separately test TCP port 80 and inspect the HTTP response to verify the web service.

### What Would You Do If Ping Succeeded but SSH Failed?

I would verify TCP connectivity to the configured SSH port.

On the server, I would inspect the listening socket, SSH service state, firewall configuration, authentication settings, and relevant logs.

Successful ping would help narrow the investigation but would not establish the cause of the SSH failure.

### What Would You Do If Ping Failed?

I would verify endpoint addressing, subnet masks, interface state, route selection, and neighbor resolution.

I would then inspect packet behavior and relevant firewall policies.

I would not immediately assume that the destination was offline because ICMP may be filtered or rate-limited.

### What Is an ICMP Destination Unreachable Message?

It is an ICMPv4 type 3 message that reports a destination-related delivery problem.

The associated code provides more specific information about the reported condition.

### What Is an ICMP Time Exceeded Message?

It is an ICMPv4 type 11 message.

It can indicate that a packet's TTL expired during forwarding or that fragment reassembly exceeded its allowed time.

### Does IPv6 Use the Same ICMP Message Types?

Not for Echo Requests and Echo Replies.

ICMPv6 uses type 128 for Echo Requests and type 129 for Echo Replies.

IPv6 also uses ICMPv6 for Neighbor Discovery.

### Why Did You Use Wireshark?

Wireshark allowed me to inspect the communication at multiple protocol layers.

I could identify the packet sequence, Ethernet addresses, IPv4 addresses, ICMP message fields, and timing information.

### Why Is This Exercise Important for NOC Work?

ICMP is a common initial connectivity diagnostic.

Understanding what ping proves and what it does not prove helps prevent premature conclusions.

It also supports structured investigation of routing, neighbor resolution, filtering, transport connectivity, and application availability.

---

## 24. Skills Demonstrated

### Network Protocol Analysis

- ICMP Echo Request and Echo Reply identification.
- IPv4 reachability verification.
- ICMP type and code interpretation.
- Request and reply correlation.
- ICMP identifier interpretation.
- ICMP sequence number interpretation.
- Ethernet header interpretation.
- IPv4 header interpretation.
- MAC and IPv4 address correlation.
- IPv4 TTL interpretation.
- Protocol encapsulation analysis.
- Captured frame-length interpretation.
- Packet response-time analysis.

### Wireshark

- Packet List inspection.
- Packet Details inspection.
- Ethernet and IPv4 protocol analysis.
- ICMP message analysis.
- ICMP display filtering.
- Source and destination address filtering.
- Combined filter expressions.
- Communication sequence interpretation.

### Linux Networking

- ICMP traffic generation using ping.
- Request-count configuration.
- Understanding ICMP payload sizing.
- Interface-specific packet capture concepts.
- Network-layer connectivity verification.
- Correlation with previously examined ARP behavior.

### Subsequent Raw PCAP Verification

- Packet record inspection.
- Raw protocol field verification.
- IPv4 header-length verification.
- ICMP payload comparison.
- IPv4 fragmentation field interpretation.
- IPv4 header checksum validation.
- ICMP checksum validation.
- Capture timestamp analysis.
- Original evidence integrity preservation.

The subsequent raw PCAP verification activities are distinguished from the original foundational Wireshark exercise.

### IT Operations and Troubleshooting

- Known-good connectivity baseline establishment.
- Layered network troubleshooting.
- Network and application availability differentiation.
- Evidence-based diagnostic interpretation.
- Recognition of packet evidence limitations.
- Structured technical documentation.

These skills were demonstrated or reinforced through completed foundational packet analysis and subsequent evidence verification.

---

## 25. Key Troubleshooting Lessons

- Verify endpoint IP addressing before investigating higher-layer connectivity.
- Inspect interface state, selected routes, and neighbor resolution.
- Understand the relationship between Ethernet, IPv4, and ICMP.
- Correlate requests and replies using protocol fields rather than packet counts alone.
- Distinguish ICMP identifiers from IPv4 identification fields.
- Understand the difference between ICMP types and codes.
- ICMP does not use TCP or UDP port numbers.
- A successful ping establishes reachability for the observed exchange.
- A successful ping does not independently establish application availability.
- An unsuccessful ping does not necessarily establish that a destination is offline.
- TTL alone does not establish the complete routing path.
- Distinguish captured frame lengths from physical on-wire frame lengths.
- Distinguish ICMP data length from total packet length.
- Understand the different scopes of IPv4 and ICMP checksums.
- Do not confuse checksum validation with cryptographic authentication.
- Do not interpret rounded capture duration as zero elapsed time.
- Do not interpret one successful transaction as a general performance benchmark.
- Verify the specific transport protocol, port, and application associated with the reported issue.
- Distinguish documented historical observations from subsequently verified raw packet evidence.
- Preserve original packet captures for repeatable analysis.
- State only what the available evidence supports.

---

## 26. Supporting Evidence

### Raw Packet Capture

The original supplied packet capture is:

    Foundation_03_ICMP_Echo_Server01_Server02(2).pcap

### Verified Evidence Summary

| Attribute | Verified Result |
|---|---|
| File size | 252 bytes |
| Packet count | 2 |
| Echo Requests | 1 |
| Echo Replies | 1 |
| Ethernet EtherType | 0x0800 |
| IPv4 protocol number | 1 |
| ICMP identifier | 1102 |
| ICMP sequence number | 1 |
| IPv4 TTL | 64 in both packets |
| IPv4 header length | 20 bytes each |
| IPv4 packet length | 84 bytes each |
| ICMP header length | 8 bytes each |
| ICMP data payload | 56 bytes each |
| Captured frame length | 98 bytes each |
| Matching ICMP payloads | Verified |
| IPv4 checksums | Both valid |
| ICMP checksums | Both valid |
| IPv4 fragmentation | None observed |
| Request-to-reply interval | 45 microseconds |
| Complete capture duration | 0.000045 seconds |

### Evidence Preservation

The original supplied PCAP was preserved without modification.

The copy included in the corrected master archive is byte-identical to the original uploaded file.

### Evidence Publication

The raw capture is available within the corrected master archive.

Final repository placement and publication verification remain part of the portfolio evidence phase.

No unverified GitHub download path is provided.

The historical and standardized filenames are retained for documentation traceability.

---

## 27. Source Documentation

This exercise is supported by the following corrected Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`

### Raw Evidence Source

    Foundation_03_ICMP_Echo_Server01_Server02(2).pcap

The Foundation document establishes:

- The original ping traffic generation command.
- The two-packet ICMP conversation.
- Ethernet and IPv4 endpoint information.
- ICMP message types and codes.
- Matching identifiers and sequence numbers.
- IPv4 TTL values.
- Captured Ethernet frame lengths.
- The observed request-to-reply interval.
- Practiced Wireshark display filters.
- The documented troubleshooting interpretation.

The supplied raw PCAP independently confirms:

- Both captured packet records.
- Ethernet and IPv4 header fields.
- Actual ICMP identifier and sequence number values.
- IPv4 identification and fragmentation fields.
- Individual protocol component lengths.
- Identical ICMP data payloads.
- IPv4 header checksum validity.
- ICMP message checksum validity.
- Exact capture duration.
- Request-to-reply timing.

Supplementary technical explanations, diagnostic commands, display filters, and interview questions are distinguished from documented exercise execution.

---

## 28. Related Documentation

- [FND-002 — ARP Request and Reply](FND-002-arp-request-reply.md)

The ARP foundational exercise provides complementary context for the IPv4-to-MAC address mappings observed in this ICMP capture.

The two exercises demonstrate related but distinct network communication functions.

---

## 29. Scope and Limitations

This exercise represents completed foundational packet analysis within a controlled Linux networking homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

The supplied raw capture establishes:

- One ICMP Echo Request.
- One corresponding ICMP Echo Reply.
- Successful observed ICMP communication.
- Bidirectional IPv4 communication for the observed exchange.
- Matching ICMP identifiers and sequence numbers.
- Identical ICMP data payloads.
- Ethernet and IPv4 endpoint correlation.
- Verified protocol component lengths.
- Verified IPv4 and ICMP checksums.
- The recorded request-to-reply interval.

The supplied capture does not independently establish:

- DNS resolution.
- TCP connection establishment.
- UDP service availability.
- SSH authentication.
- HTTP application functionality.
- IPv6 reachability.
- IPv6 Neighbor Discovery.
- A separate ARP exchange.
- The exact neighbor-cache state.
- Long-term destination availability.
- Sustained zero packet loss.
- General network latency.
- Isolated destination processing time.
- Sustained network throughput.
- A separate MTU investigation.
- Path MTU Discovery behavior.
- Complete physical on-wire Ethernet frame lengths.
- Ethernet FCS validity.
- The complete network firewall configuration.
- Production service-level agreement compliance.
- Byte-for-byte equivalence with a separately retained historical capture.

The original Wireshark analysis techniques are supported by the Foundation document.

The subsequent raw PCAP verification confirms packet-level details without claiming that the original Wireshark exercise was performed again.

Checksum validation was performed during the subsequent evidence audit.

Supplementary diagnostic commands, technical explanations, and interview questions do not represent additional completed troubleshooting activities.

---

## Status

| Category | Status |
|---|---|
| Foundation exercise | Completed |
| Classification | Foundational Packet Analysis |
| Original documentation | Reviewed |
| Raw PCAP | Available and verified |
| Original PCAP integrity | Preserved |
| Packet count | 2 — verified |
| ICMP Echo Request | Verified |
| ICMP Echo Reply | Verified |
| IPv4 reachability | Verified for observed exchange |
| ICMP identifier | 1102 — verified |
| ICMP sequence number | 1 — verified |
| Ethernet and IPv4 correlation | Verified |
| IPv4 TTL | 64 — verified |
| Captured frame lengths | 98 bytes each — verified |
| Matching ICMP payloads | Verified |
| IPv4 header checksums | Both valid |
| ICMP message checksums | Both valid |
| Request-to-reply interval | 0.045 ms — verified |
| Wireshark ICMP filtering | Completed |
| Repository evidence publication | Pending final verification |
| Technical outcome | Successful ICMP communication |

This exercise establishes a known-good reference for subsequent Linux and Wireshark troubleshooting activities.

It demonstrates ICMP packet analysis, IPv4 reachability verification, Ethernet and IPv4 correlation, request and reply identification, packet timing interpretation, Wireshark filtering, and evidence-based network troubleshooting within a controlled homelab environment.

It is not classified as a guided or independent troubleshooting ticket.
