# FND-002 — ARP Request and Reply

## Objective

Analyze an Address Resolution Protocol (ARP) request and reply between two Ubuntu Server virtual machines to understand IPv4-to-MAC address resolution, Ethernet frame delivery, and neighbor communication within a local network.

Establish a known-good reference for diagnosing Layer 2 connectivity and ARP resolution failures.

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

## Capture Details

| Attribute | Value |
|---|---|
| Exercise Classification | Foundational Packet Analysis |
| Original Capture Filename | 02-arp-request-reply-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_02_ARP_Request_Reply_Server01_Server02.pcap |
| Packets Captured | 2 |
| ARP Requests | 1 |
| ARP Replies | 1 |
| Documented Capture Duration | 0.000 seconds (rounded) |
| Data Link Protocol | Ethernet |
| Address Resolution Protocol | ARP |
| Ethernet EtherType | 0x0806 |
| Communication Type | Unicast request and reply |

The capture originated from spontaneous neighbor activity while tcpdump was waiting for ARP packets.

The saved capture was imported into Wireshark for detailed packet inspection.

The original lab documentation identifies the historical capture filename and records the standardized filename in the foundation capture inventory.

The documented duration of 0.000 seconds reflects the reporting precision of the original capture inventory and does not establish that the two packets occurred simultaneously.

---

## Packet Analysis

### Complete ARP Conversation

| Packet | Source | Destination | Observed Behavior |
|---:|---|---|---|
| 1 | Server01 | Server02 | ARP Request |
| 2 | Server02 | Server01 | ARP Reply |

The two packets demonstrate a successful ARP request and corresponding reply between the lab servers.

The exchange provides a reference for examining IPv4-to-MAC address resolution and Ethernet frame delivery within the local network.

### ARP Request — Packet 1

Server01 requests the MAC address associated with Server02's IPv4 address.

Wireshark packet summary:

```text
Who has 192.168.50.20? Tell 192.168.50.10
```

#### ARP Header Fields

| Field | Observed Value |
|---|---|
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| Opcode | Request (1) |
| Sender MAC Address | 08:00:27:5f:d0:27 |
| Sender IPv4 Address | 192.168.50.10 |
| Target MAC Address | 00:00:00:00:00:00 |
| Target IPv4 Address | 192.168.50.20 |

The ARP request identifies Server01 as the sender and requests the hardware address associated with 192.168.50.20.

The target MAC address within the ARP payload is all zeros.

#### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| EtherType | ARP (0x0806) |

Although the target MAC field within the ARP payload contains zeros, the Ethernet destination MAC identifies Server02.

The Ethernet frame is therefore unicast rather than broadcast.

### ARP Reply — Packet 2

Server02 responds with its MAC address.

Wireshark packet summary:

```text
192.168.50.20 is at 08:00:27:d3:71:b3
```

#### ARP Header Fields

| Field | Observed Value |
|---|---|
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| Opcode | Reply (2) |
| Sender MAC Address | 08:00:27:d3:71:b3 |
| Sender IPv4 Address | 192.168.50.20 |
| Target MAC Address | 08:00:27:5f:d0:27 |
| Target IPv4 Address | 192.168.50.10 |

The reply advertises the following IPv4-to-MAC address mapping:

```text
192.168.50.20 -> 08:00:27:d3:71:b3
```

#### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |
| EtherType | ARP (0x0806) |

Server02 sends the reply directly to Server01 using its MAC address.

---

## Ethernet-Layer Analysis

Both captured Ethernet frames use unicast destination MAC addresses.

| Packet | Ethernet Destination | Delivery Type |
|---|---|---|
| ARP Request | 08:00:27:d3:71:b3 | Unicast |
| ARP Reply | 08:00:27:5f:d0:27 | Unicast |

A conventional initial ARP discovery request typically uses the Ethernet broadcast address:

```text
ff:ff:ff:ff:ff:ff
```

However, this capture demonstrates a unicast ARP exchange rather than an initial broadcast discovery.

### Unicast ARP and Neighbor Reachability

Unicast ARP requests can occur during neighbor reachability verification when a destination MAC address is already known.

A previously learned IPv4-to-MAC address mapping does not necessarily establish that the neighbor is currently reachable.

Neighbor reachability verification allows a host to determine whether communication with a previously known neighbor remains possible.

The captured exchange is consistent with this behavior. However, the exact neighbor-cache state and reason for the request cannot be established from these two packets alone.

No specific Linux neighbor-cache state is claimed as having been observed during this exercise.

### Ethernet and ARP Field Distinction

The Ethernet destination MAC address and the ARP target MAC address are separate fields.

In packet 1:

- Ethernet destination MAC: 08:00:27:d3:71:b3
- ARP target MAC: 00:00:00:00:00:00

The Ethernet destination determines frame delivery, while the ARP payload contains the address-resolution information.

An all-zero target MAC address within the ARP payload does not make the enclosing Ethernet frame a broadcast.

Both Ethernet and ARP header fields must be inspected when determining the delivery type and interpreting address-resolution behavior.

### Ethernet EtherType and ARP Protocol Type

| Field | Value | Purpose |
|---|---|---|
| Ethernet EtherType | 0x0806 | Identifies ARP as the Ethernet payload |
| ARP Protocol Type | 0x0800 | Identifies IPv4 as the protocol address type being resolved |

ARP is encapsulated directly within Ethernet frames using EtherType 0x0806.

Although this exchange resolves IPv4 addresses, the ARP message is not encapsulated within an IPv4 packet and does not contain an IPv4 packet header.

These distinctions are important when interpreting protocol fields in Wireshark.

---

## Ethernet Frame Structure and Padding

The following calculations provide general technical context for interpreting Ethernet/IPv4 ARP frame lengths.

### ARP Payload Structure

| ARP Field | Size |
|---|---:|
| Hardware Type | 2 bytes |
| Protocol Type | 2 bytes |
| Hardware Address Length | 1 byte |
| Protocol Address Length | 1 byte |
| Opcode | 2 bytes |
| Sender Hardware Address | 6 bytes |
| Sender Protocol Address | 4 bytes |
| Target Hardware Address | 6 bytes |
| Target Protocol Address | 4 bytes |
| Total ARP Payload | 28 bytes |

A standard untagged Ethernet header contains 14 bytes.

The Ethernet header and ARP payload therefore account for 42 bytes before Ethernet padding and the Frame Check Sequence (FCS).

```text
Ethernet header: 14 bytes
ARP payload:     28 bytes
Total:           42 bytes
```

### Minimum Ethernet Frame Size

A standard minimum-sized untagged Ethernet frame contains 64 bytes, including the four-byte FCS.

| Component | Size |
|---|---:|
| Ethernet Header | 14 bytes |
| ARP Payload | 28 bytes |
| Ethernet Padding | 18 bytes |
| Frame Check Sequence | 4 bytes |
| Total | 64 bytes |

Excluding the FCS, the padded frame accounts for 60 bytes.

```text
14 + 28 + 18 = 60 bytes
60 + 4 = 64 bytes
```

### Capture Representation

Packet capture software may report frame representations that do not include every field or padding byte associated with physical Ethernet transmission.

This is particularly relevant when analyzing traffic captured within virtualized environments.

Wireshark can distinguish between the captured length and the original frame length reported by the capture mechanism.

A recorded length of 42 bytes is consistent with a representation containing an Ethernet header and an Ethernet/IPv4 ARP payload without recorded padding or FCS.

Such a representation does not independently establish that a physically transmitted Ethernet frame was only 42 bytes or that the ARP communication was malformed.

The exact recorded frame lengths, padding, and FCS representation for this exercise remain subject to raw PCAP verification.

---

## ARP Response-Time Analysis

The original lab capture inventory documents a rounded capture duration of 0.000 seconds.

The earlier Markdown version recorded an approximately nine-microsecond interval between the ARP request and corresponding reply.

This measurement is mathematically consistent with the rounded capture duration.

```text
9 microseconds = 0.009 milliseconds
9 microseconds = 0.000009 seconds
```

Rounded to three decimal places in seconds:

```text
0.000009 seconds = approximately 0.000 seconds
```

The previously recorded interval represents the reported request-to-reply timing at the capture point.

It should not be interpreted as a standalone measurement of network latency because the observed interval may include transmission, processing, and capture-related timing effects.

The exact nine-microsecond measurement remains subject to raw PCAP verification.

---

## Wireshark Display Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `arp.opcode == 1` | Display ARP requests |
| `arp.opcode == 2` | Display ARP replies |
| `arp.dst.proto_ipv4 == 192.168.50.20` | Display ARP packets containing Server02's IPv4 address in the target protocol address field |
| `arp.src.proto_ipv4 == 192.168.50.20` | Display ARP packets containing Server02's IPv4 address in the sender protocol address field |
| `arp.opcode == 1 && arp.dst.proto_ipv4 == 192.168.50.20` | Display ARP requests targeting Server02's IPv4 address |

These filters were used to isolate ARP traffic, distinguish requests from replies, identify sender and target protocol addresses, and combine filtering conditions.

The sender and target protocol address filters examine fields within the ARP payload rather than an IPv4 packet header.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The documented packet capture demonstrated:

- Successful ARP request and reply communication.
- The IPv4-to-MAC address mapping advertised by Server02.
- Ethernet and ARP header inspection.
- Identification of ARP request and reply opcodes.
- Unicast Ethernet delivery in both directions.
- The distinction between Ethernet destination and ARP target MAC fields.
- The distinction between Ethernet EtherType and ARP protocol type.
- Identification of sender and target hardware addresses.
- Identification of sender and target protocol addresses.
- ARP-specific Wireshark display filtering.

The captured exchange establishes a known-good reference for successful ARP communication between the lab servers.

---

## Evidence Scope and Verification

The original Wireshark Foundation documentation supports the capture inventory, communication endpoints, MAC addresses, ARP header fields, Ethernet header fields, unicast delivery, capture origin, and documented display filters.

Additional packet-level measurements recorded in the earlier Markdown version are retained below for reference pending final verification against the original PCAP.

### Previously Recorded Packet Measurements

| Packet | Relative Time | Source | Destination | Reported Captured Length |
|---:|---:|---|---|---:|
| 1 | 0 microseconds | Server01 | Server02 | 60 bytes |
| 2 | 9 microseconds | Server02 | Server01 | 42 bytes |

The earlier Markdown version also recorded:

- 18 bytes of Ethernet padding in the ARP request.
- No recorded Ethernet padding in the ARP reply.
- An ARP request-to-reply interval of 9 microseconds.
- An exact capture duration of 0.000009 seconds.

These measurements are technically and mathematically consistent with the reported Ethernet frame representations and the rounded duration in the original lab documentation.

However, the individual timestamps, exact captured lengths, recorded padding, and FCS representation remain subject to raw PCAP verification.

Binary equivalence between the historical and standardized capture filenames also remains pending verification.

### Evidence Limitations

The documented exchange demonstrates that an ARP request and corresponding reply were observed between the two lab servers.

An ARP reply advertises an IPv4-to-MAC address mapping but does not independently establish:

- Installation or updating of the mapping in the receiving host's neighbor table.
- The exact neighbor-cache state before or after the exchange.
- Independent authentication or legitimacy of the advertised mapping.
- Successful IPv4 packet delivery following the exchange.
- Transport-layer connectivity.
- Application-layer availability.
- Absence of unrelated network or infrastructure faults.

ARP does not inherently authenticate advertised address mappings. Packet-level observations should therefore be correlated with trusted host-side and network-side evidence when investigating unexpected or conflicting ARP behavior.

A packet capture establishes network behavior observed at its capture location and should not be treated as independent proof of every related host or network condition.

---

## Troubleshooting Relevance

ARP analysis is useful when investigating:

- Local network reachability failures.
- Unanswered ARP requests.
- Incorrect or stale neighbor mappings.
- Unexpected IPv4-to-MAC address mappings.
- Network interface failures.
- Layer 2 connectivity problems.
- Incorrect on-link routing decisions.
- Next-hop address-resolution failures.

Repeated ARP requests without corresponding replies may indicate an address-resolution or local connectivity problem.

However, unanswered ARP requests alone do not establish the underlying root cause.

### Local and Remote Next-Hop Resolution

Successful IPv4 communication over Ethernet depends on resolving the appropriate next-hop IPv4 address to a MAC address when required.

| Destination Type | Address Resolved Through ARP |
|---|---|
| On-Link Destination | Destination host's IPv4 address |
| Off-Link Destination via a Gateway | Selected gateway's IPv4 address |

For communication between Server01 and Server02 within the same directly connected subnet, ARP resolves the destination server's IPv4 address.

For an off-link destination reached through a gateway, ARP normally resolves the selected local gateway's IPv4 address rather than the remote destination's IPv4 address.

Incorrect routing decisions can cause a host to attempt ARP resolution for an inappropriate destination or next hop.

Route selection should therefore be verified when investigating unexpected ARP behavior.

These routing concepts provide general troubleshooting context rather than additional captured activity claimed as part of this foundational exercise.

### Complementary Linux Diagnostic Commands

Packet-level observations should be correlated with complementary Linux diagnostic commands.

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify IP addressing and interface configuration |
| `ip link show` | Inspect network interface state |
| `ip neigh show` | Inspect neighbor table entries and reachability states |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |

These commands provide complementary host-level evidence when investigating ARP-related failures.

They represent general troubleshooting guidance rather than additional commands claimed as having been executed during this specific foundational exercise.

---

## Skills Demonstrated

- Wireshark packet inspection and display filtering.
- Ethernet frame analysis.
- ARP protocol analysis.
- IPv4-to-MAC address mapping identification.
- ARP request and reply opcode interpretation.
- Sender and target hardware address inspection.
- Sender and target protocol address inspection.
- Ethernet EtherType interpretation.
- Unicast versus broadcast traffic differentiation.
- Ethernet header and ARP payload correlation.
- Analysis of local network address-resolution behavior.
- Layer 2 connectivity troubleshooting.
- Evidence-based technical documentation.

---

## Key Troubleshooting Takeaway

Successful IPv4 communication over Ethernet depends on resolving the appropriate next-hop IPv4 address to a MAC address when required.

A corresponding ARP reply provides the requested address mapping and demonstrates successful ARP communication between the observed endpoints.

It does not independently confirm neighbor-cache installation, address mapping authenticity, transport-layer connectivity, or application-layer availability.

Inspect both Ethernet headers and ARP payload fields before determining whether an ARP exchange is broadcast or unicast.

Verify the selected routing path to determine whether the destination host or a local gateway should be resolved through ARP.

Correlate packet-level evidence with interface configuration, routing decisions, and neighbor table state before establishing the root cause of a connectivity failure.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**Technical Outcome:** Successful unicast ARP request and reply analyzed and documented.

**Evidence Verification:** Original lab documentation reviewed. Exact packet timestamps, captured frame lengths, Ethernet padding, FCS representation, and capture filename equivalence remain pending raw PCAP verification.

This exercise establishes a known-good ARP communication baseline and is not classified as a guided or independent troubleshooting ticket.
