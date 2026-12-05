
# FND-002 — ARP Request and Reply

## Objective

Analyze an Address Resolution Protocol (ARP) request and reply between two Ubuntu Server virtual machines to understand IPv4-to-MAC address resolution, Ethernet frame delivery, and neighbor communication within a local network.

Establish a known-good reference for diagnosing Layer 2 connectivity and ARP resolution failures.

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

## Capture Details

| Attribute | Value |
|---|---|
| PCAP Filename | Foundation_02_ARP_Request_Reply_Server01_Server02.pcap |
| Packets Captured | 2 |
| Capture Duration | 0.000009 seconds (9 microseconds) |
| Data Link Protocol | Ethernet |
| Address Resolution Protocol | ARP |
| Ethernet EtherType | 0x0806 |
| Communication Type | Unicast request and reply |

The capture originated from spontaneous neighbor activity while tcpdump was waiting for ARP packets.

The saved capture was imported into Wireshark for detailed packet inspection.

## Packet Analysis

### Complete ARP Conversation

| Packet | Relative Time | Source | Destination | Captured Length | Observed Behavior |
|---|---:|---|---|---:|---|
| 1 | 0 microseconds | Server01 | Server02 | 60 bytes | ARP Request |
| 2 | 9 microseconds | Server02 | Server01 | 42 bytes | ARP Reply |

The two packets demonstrate a successful ARP request and corresponding reply between the lab servers.

The ARP request contains 18 bytes of Ethernet padding, resulting in a captured length of 60 bytes. The ARP reply is recorded as 42 bytes without captured padding.

An Ethernet header of 14 bytes and an Ethernet/IPv4 ARP payload of 28 bytes account for the 42-byte unpadded representation.

The difference reflects the frame representation within the capture and does not independently indicate malformed ARP communication. Captured frame lengths should not automatically be interpreted as complete physical on-wire frame lengths.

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

The reply provides the following IPv4-to-MAC address mapping:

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

Unicast ARP requests can occur during neighbor reachability verification when a destination MAC address is already known.

The capture is consistent with this behavior, although the exact neighbor-cache state and reason for the request cannot be established from these two packets alone.

### Ethernet and ARP Field Distinction

The Ethernet destination MAC address and the ARP target MAC address are separate fields.

In packet 1:

- Ethernet destination MAC: 08:00:27:d3:71:b3
- ARP target MAC: 00:00:00:00:00:00

The Ethernet destination determines frame delivery, while the ARP payload contains the address-resolution information.

ARP is encapsulated directly within Ethernet frames using EtherType 0x0806. Although this exchange resolves IPv4 addresses, ARP does not contain an IPv4 packet header.

These distinctions are important when interpreting ARP behavior and protocol fields in Wireshark.

## ARP Response-Time Analysis

The corresponding ARP reply was captured 9 microseconds after the request.

| Event | Relative Timestamp |
|---|---:|
| ARP Request | 0 microseconds |
| ARP Reply | 9 microseconds |
| Observed Request-to-Reply Interval | 9 microseconds |

This interval represents the observed request-to-reply timing at the capture point and should not be interpreted as a standalone measurement of network latency.

## Wireshark Display Filters

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `arp.opcode == 1` | Display ARP requests |
| `arp.opcode == 2` | Display ARP replies |
| `arp.dst.proto_ipv4 == 192.168.50.20` | Display ARP packets containing Server02's IPv4 address in the target protocol address field |
| `arp.src.proto_ipv4 == 192.168.50.20` | Display ARP packets containing Server02's IPv4 address in the sender protocol address field |
| `arp.opcode == 1 && arp.dst.proto_ipv4 == 192.168.50.20` | Display ARP requests targeting Server02's IPv4 address |

These filters isolate ARP traffic, distinguish requests from replies, and identify sender and target protocol addresses.

Display filters change which recorded packets are displayed without modifying the original capture.

## Findings

The packet capture demonstrated:

- Successful ARP request and reply communication.
- The IPv4-to-MAC address mapping advertised by Server02.
- Ethernet and ARP header inspection.
- Identification of ARP request and reply opcodes.
- Unicast Ethernet delivery in both directions.
- The distinction between Ethernet destination and ARP target MAC fields.
- Differences in captured Ethernet frame lengths due to recorded padding.
- An observed ARP request-to-reply interval of 9 microseconds.

The captured exchange establishes a known-good reference for successful ARP communication between the lab servers.

## Troubleshooting Relevance

ARP analysis is useful when investigating:

- Local network reachability failures.
- Unanswered ARP requests.
- Incorrect or stale neighbor mappings.
- Network interface failures.
- Layer 2 connectivity problems.
- Incorrect on-link routing decisions.

Repeated ARP requests without corresponding replies may indicate an address-resolution or local connectivity problem.

However, unanswered ARP requests alone do not establish the underlying root cause.

Packet-level observations should be correlated with complementary Linux diagnostic commands.

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify IP addressing and interface configuration |
| `ip link show` | Inspect network interface state |
| `ip neigh show` | Inspect neighbor table entries and reachability states |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |

These commands provide complementary host-level evidence when investigating ARP-related failures.

## Key Troubleshooting Takeaway

Successful IPv4 communication over Ethernet depends on resolving the appropriate next-hop IPv4 address to a MAC address when required.

A corresponding ARP reply provides the requested IPv4-to-MAC address mapping and demonstrates successful ARP communication between the observed endpoints.

It does not independently confirm neighbor-cache installation, transport-layer connectivity, or application-layer availability.

Inspect both Ethernet headers and ARP payload fields before determining whether an ARP exchange is broadcast or unicast.

Correlate packet-level evidence with interface configuration, routing decisions, and neighbor table state before establishing the root cause of a connectivity failure.

## Status

Completed — Successful unicast ARP request and reply analyzed and documented.
