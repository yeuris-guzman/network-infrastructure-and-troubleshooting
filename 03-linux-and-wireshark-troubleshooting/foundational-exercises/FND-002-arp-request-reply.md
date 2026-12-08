# FND-002 — ARP Request and Reply

## Objective

Analyze an Address Resolution Protocol (ARP) request and reply between two Ubuntu Server virtual machines to understand:

- IPv4-to-MAC address resolution.
- Ethernet frame delivery.
- ARP request and reply identification.
- Ethernet and ARP header interpretation.
- Unicast and broadcast communication.
- Local network neighbor resolution.
- Linux neighbor table behavior.
- Wireshark packet inspection and display filtering.
- Packet-level and host-level evidence correlation.

This exercise establishes a known-good reference for diagnosing Layer 2 connectivity and ARP resolution failures.

It is part of the seven completed Wireshark foundational packet analysis activities.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Requesting device | Ubuntu-Server01 |
| Server01 IPv4 address | 192.168.50.10/24 |
| Server01 MAC address | 08:00:27:5f:d0:27 |
| Responding device | Ubuntu-Server02 |
| Server02 IPv4 address | 192.168.50.20/24 |
| Server02 MAC address | 08:00:27:d3:71:b3 |
| Internal network | labnet |
| Internal network interface | enp0s8 |
| Virtualization platform | Oracle VirtualBox |
| Packet capture tool | tcpdump |
| Packet analysis tool | Wireshark |

Both virtual machines operated within the same private IPv4 subnet:

    192.168.50.0/24

The observed ARP communication occurred directly between the two virtual machines over the internal virtual network.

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

The two endpoints belonged to the same IPv4 subnet.

A router was not required for direct on-link communication between these endpoints.

---

## 2. Relevant Technical Terminology

| Term | Full Meaning |
|---|---|
| ARP | Address Resolution Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| IPv6 | Internet Protocol Version 6 |
| MAC | Media Access Control |
| NIC | Network Interface Card |
| PCAP | Packet Capture |
| ICMP | Internet Control Message Protocol |
| ICMPv6 | Internet Control Message Protocol Version 6 |
| NDP | Neighbor Discovery Protocol |
| FCS | Frame Check Sequence |
| VLAN | Virtual Local Area Network |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| CLI | Command-Line Interface |
| NOC | Network Operations Center |

### Address Resolution Protocol

ARP is used to resolve an IPv4 address to a corresponding link-layer hardware address on the local network.

On Ethernet networks, this normally involves determining the MAC address associated with an on-link IPv4 destination or next-hop gateway.

ARP does not resolve domain names.

Domain-name resolution is handled separately by DNS.

### IPv4 Address

An IPv4 address identifies a network-layer interface.

IPv4 addresses are used for logical addressing and packet forwarding.

The lab used the following internal IPv4 addresses:

- Server01: 192.168.50.10
- Server02: 192.168.50.20

### MAC Address

A MAC address identifies an Ethernet interface at the data-link layer.

Conventional Ethernet MAC addresses are 48 bits, or six bytes, in length.

The observed MAC addresses were associated with the virtual network interfaces used by the two Ubuntu Server virtual machines.

### Ethernet

Ethernet provides data-link communication using frames.

Ethernet headers contain source and destination MAC addresses.

The destination MAC address determines the intended Ethernet delivery destination.

### Neighbor Table

The Linux neighbor table maintains associations between network-layer addresses and link-layer addresses for directly reachable neighbors.

For IPv4, these associations are commonly learned and maintained using ARP.

For IPv6, neighbor resolution uses ICMPv6 Neighbor Discovery.

### Unicast

Unicast communication is directed toward an individual destination.

An Ethernet unicast frame contains a destination MAC address identifying a specific interface.

Both Ethernet frames in this foundational capture were unicast.

### Broadcast

An Ethernet broadcast frame uses the destination MAC address:

    ff:ff:ff:ff:ff:ff

Broadcast frames are distributed within the applicable Layer 2 broadcast domain.

Initial ARP discovery commonly uses broadcast delivery when the destination MAC address is not known.

### EtherType

EtherType identifies the protocol carried within an Ethernet frame.

Relevant EtherType values include:

| EtherType | Protocol |
|---|---|
| 0x0800 | IPv4 |
| 0x0806 | ARP |
| 0x86DD | IPv6 |

Both Ethernet frames in this capture contained EtherType 0x0806, identifying ARP.

The ARP payload separately contained protocol type 0x0800, identifying IPv4 as the protocol address type being resolved.

---

## 3. Capture Generation

The original Wireshark Foundation documentation describes a dedicated ARP packet capture between Server01 and Server02.

The capture originated from spontaneous neighbor activity while tcpdump was waiting for ARP packets.

The resulting capture contained:

- One ARP request.
- One corresponding ARP reply.

The capture was subsequently analyzed in Wireshark.

### Historical Capture Filename

    02-arp-request-reply-server01-server02.pcap

### Relevant Capture Command

The Linux Primary Lab Document records the following command during a separate controlled ARP investigation.

Device: Ubuntu-Server02

```bash
sudo tcpdump -ni enp0s8 arp
```

### Command Interpretation

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `tcpdump` | Capture and inspect network packets |
| `-n` | Disable address-name resolution |
| `-i enp0s8` | Select the internal network interface |
| `arp` | Restrict the capture to ARP traffic |

This command provides documented context for ARP packet collection within the Linux networking environment.

It is not presented as the complete original command that generated the supplied foundational PCAP.

### Capture Generation Limitation

The original Foundation documentation identifies the captured exchange as spontaneous neighbor activity.

The exact operating-system neighbor-cache state that triggered the exchange was not established.

The separate controlled neighbor deletion and ping exercise is documented later in this Markdown.

Those commands are not attributed to the spontaneous two-packet foundational capture.

---

## 4. Verified Capture Details

### Capture File Identification

| Attribute | Verified or Documented Value |
|---|---|
| Historical filename | 02-arp-request-reply-server01-server02.pcap |
| Standardized filename | Foundation_02_ARP_Request_Reply_Server01_Server02.pcap |
| Upload filename suffix | (2) |
| File format | PCAP |
| File size | 158 bytes |
| Packet records | 2 |
| ARP requests | 1 |
| ARP replies | 1 |
| Data-link protocol | Ethernet |
| EtherType | 0x0806 |
| ARP protocol address type | IPv4 |
| Exact capture duration | 0.000009 seconds |
| Rounded documented duration | 0.000 seconds |
| Communication type | Unicast request and reply |

### Actual Supplied Filename

    Foundation_02_ARP_Request_Reply_Server01_Server02(2).pcap

### Raw Capture Verification

The supplied PCAP was inspected directly during the portfolio verification process.

The following details were independently confirmed from its packet records:

- Total packet count.
- Capture timestamps.
- Ethernet source and destination addresses.
- Ethernet EtherType.
- ARP hardware type.
- ARP protocol type.
- Hardware and protocol address lengths.
- ARP operation codes.
- Sender and target MAC addresses.
- Sender and target IPv4 addresses.
- Captured frame lengths.
- Request-to-reply timing.
- Unicast Ethernet delivery in both directions.

The copy included in the corrected master archive is byte-identical to the original uploaded PCAP.

The original packet capture was preserved without modification.

The historical capture filename is retained for documentation traceability.

Byte-for-byte equivalence with a separately retained copy under the historical filename has not been established.

---

## 5. Complete Packet Analysis

### ARP Conversation

| Packet | Source | Destination | Observed Behavior |
|---|---|---|---|
| 1 | Server01 | Server02 | ARP Request |
| 2 | Server02 | Server01 | ARP Reply |

Both packet records were independently inspected.

The two packets demonstrate a successful ARP request and corresponding reply between the lab servers.

### Communication Flow

```text
Server01                  Server02
192.168.50.10             192.168.50.20

    ARP Request ------------->
    Who has 192.168.50.20?
    Tell 192.168.50.10

        <----------- ARP Reply
        192.168.50.20 is at
        08:00:27:d3:71:b3
```

Both Ethernet frames were unicast.

The exchange established successful ARP communication between the observed endpoints.

### Packet Length Summary

| Packet | Captured Length |
|---|---|
| Packet 1 — ARP Request | 60 bytes |
| Packet 2 — ARP Reply | 42 bytes |
| Combined captured frame data | 102 bytes |

The complete PCAP file contains 158 bytes.

The file size includes packet capture headers in addition to the captured frame data.

---

## 6. ARP Request — Packet 1

Server01 requested hardware-address information associated with Server02's IPv4 address.

The documented Wireshark packet summary was:

```text
Who has 192.168.50.20? Tell 192.168.50.10
```

### Verified ARP Header Fields

| Field | Observed Value |
|---|---|
| Hardware type | Ethernet (1) |
| Protocol type | IPv4 (0x0800) |
| Hardware address length | 6 bytes |
| Protocol address length | 4 bytes |
| Opcode | Request (1) |
| Sender MAC address | 08:00:27:5f:d0:27 |
| Sender IPv4 address | 192.168.50.10 |
| Target MAC address | 00:00:00:00:00:00 |
| Target IPv4 address | 192.168.50.20 |

The request identified Server01 as the sender and Server02's IPv4 address as the target protocol address.

The target MAC address within the ARP payload contained all zeros.

### Verified Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| EtherType | 0x0806 |
| Delivery type | Unicast |
| Captured frame length | 60 bytes |

The Ethernet destination MAC identified Server02.

Although the target MAC field within the ARP payload contained zeros, the Ethernet frame was directed toward Server02's individual MAC address.

The Ethernet frame was therefore unicast rather than broadcast.

### Why the ARP Request Matters

The request sought confirmation of the hardware-address information associated with 192.168.50.20.

The observed Ethernet destination indicates that the frame was already directed toward Server02's MAC address.

This is consistent with unicast ARP behavior, which can occur during neighbor reachability verification.

The exact neighbor-cache state responsible for this spontaneous exchange was not independently established.

---

## 7. ARP Reply — Packet 2

Server02 responded with its MAC address.

The documented Wireshark packet summary was:

```text
192.168.50.20 is at 08:00:27:d3:71:b3
```

### Verified ARP Header Fields

| Field | Observed Value |
|---|---|
| Hardware type | Ethernet (1) |
| Protocol type | IPv4 (0x0800) |
| Hardware address length | 6 bytes |
| Protocol address length | 4 bytes |
| Opcode | Reply (2) |
| Sender MAC address | 08:00:27:d3:71:b3 |
| Sender IPv4 address | 192.168.50.20 |
| Target MAC address | 08:00:27:5f:d0:27 |
| Target IPv4 address | 192.168.50.10 |

The reply advertised the following IPv4-to-MAC address mapping:

```text
192.168.50.20
    corresponds to
08:00:27:d3:71:b3
```

### Verified Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |
| EtherType | 0x0806 |
| Delivery type | Unicast |
| Captured frame length | 42 bytes |

The reply was directed toward Server01's individual Ethernet MAC address.

The response corresponded to the preceding request.

### Why the ARP Reply Matters

The reply provided the requested IPv4-to-MAC address information.

It established that the observed ARP request received a corresponding response.

However, the packet exchange alone does not independently establish that Server01 installed or refreshed a specific neighbor-table entry.

Host-level neighbor-table inspection provides that additional evidence.

---

## 8. ARP Header Interpretation

### Hardware Type

Both packets contained hardware type:

    1 — Ethernet

This identified Ethernet as the hardware-address environment.

### Protocol Type

Both packets contained protocol type:

    0x0800 — IPv4

This identified IPv4 as the network-layer protocol address type being resolved.

### Hardware Address Length

Both packets contained hardware address length:

    6 bytes

This corresponds to the standard 48-bit Ethernet MAC address length.

### Protocol Address Length

Both packets contained protocol address length:

    4 bytes

This corresponds to the standard 32-bit IPv4 address length.

### Operation Code

| Opcode | Meaning |
|---|---|
| 1 | ARP Request |
| 2 | ARP Reply |

Packet 1 contained opcode 1.

Packet 2 contained opcode 2.

### Sender Hardware Address

The sender hardware address identifies the MAC address advertised by the ARP message sender.

### Sender Protocol Address

The sender protocol address identifies the IPv4 address advertised by the ARP message sender.

### Target Hardware Address

The target hardware address identifies the hardware-address field associated with the target of the ARP message.

In the captured request, this field contained zeros.

In the reply, it contained Server01's MAC address.

### Target Protocol Address

The target protocol address identifies the IPv4 address associated with the target of the ARP message.

The request targeted Server02's IPv4 address.

The reply targeted Server01's IPv4 address.

### EtherType Versus ARP Protocol Type

| Field | Captured Value | Meaning |
|---|---|---|
| Ethernet EtherType | 0x0806 | Ethernet payload contains ARP |
| ARP protocol type | 0x0800 | ARP resolves IPv4 protocol addresses |

These fields have different purposes.

The presence of 0x0800 within the ARP message does not mean the Ethernet frame carries an ordinary IPv4 packet.

The Ethernet EtherType identifies the payload as ARP.

ARP is carried directly within Ethernet rather than inside an IPv4 packet.

---

## 9. Unicast Versus Broadcast ARP

### Conventional Broadcast ARP Discovery

When a host needs an on-link IPv4-to-MAC mapping and does not know the corresponding destination MAC address, it commonly sends an Ethernet broadcast ARP request.

The Ethernet destination address is:

    ff:ff:ff:ff:ff:ff

The broadcast allows devices within the applicable Layer 2 broadcast domain to receive the request.

The device associated with the requested IPv4 address can respond with its hardware-address information.

### Observed Unicast ARP Request

The captured request used the following Ethernet destination:

    08:00:27:d3:71:b3

This is Server02's individual MAC address.

The observed request was therefore unicast.

### Comparison

| Attribute | Conventional Discovery | Observed Capture |
|---|---|---|
| Ethernet destination | Broadcast MAC | Server02 MAC |
| Delivery type | Broadcast | Unicast |
| ARP opcode | Request (1) | Request (1) |
| Target IPv4 address | Address being resolved | 192.168.50.20 |
| Reply | Commonly unicast | Unicast |

ARP requests are not necessarily broadcast.

The Ethernet destination MAC address must be inspected to determine the actual delivery type.

### Ethernet Destination Versus ARP Target MAC

Packet 1 contained two distinct hardware-address fields:

```text
Ethernet destination:
08:00:27:d3:71:b3

ARP target hardware address:
00:00:00:00:00:00
```

The Ethernet destination determines Ethernet frame delivery.

The ARP target hardware address belongs to the ARP message itself.

The all-zero ARP target hardware address does not establish that the Ethernet frame was broadcast.

### Possible Neighbor Reachability Verification

Linux can use unicast ARP probes when verifying reachability for a previously known IPv4 neighbor.

The observed unicast request is consistent with this type of behavior.

However, the capture does not independently establish:

- The precise Linux neighbor state.
- The exact operating-system event that initiated the request.
- Whether a particular cache timer expired.
- Whether a specific neighbor-table entry was refreshed.

These possibilities are technical context rather than confirmed causes of the captured exchange.

---

## 10. Ethernet Frame Structure

A conventional untagged Ethernet header contains 14 bytes.

An Ethernet/IPv4 ARP message contains 28 bytes.

### Standard Protocol Structure

| Component | Standard Length |
|---|---|
| Ethernet destination MAC | 6 bytes |
| Ethernet source MAC | 6 bytes |
| EtherType | 2 bytes |
| Ethernet header total | 14 bytes |
| Ethernet/IPv4 ARP message | 28 bytes |
| Combined length before padding and FCS | 42 bytes |

### Verified Packet 1 Structure

The supplied PCAP contains a 60-byte ARP request frame.

| Component | Captured Length |
|---|---|
| Ethernet header | 14 bytes |
| ARP message | 28 bytes |
| Additional zero padding | 18 bytes |
| Total | 60 bytes |

The raw request contains 18 zero-valued padding bytes following the ARP message.

### Verified Packet 2 Structure

The supplied PCAP contains a 42-byte ARP reply frame.

| Component | Captured Length |
|---|---|
| Ethernet header | 14 bytes |
| ARP message | 28 bytes |
| Additional captured padding | 0 bytes |
| Total | 42 bytes |

The captured reply contains the Ethernet header and ARP message without additional recorded padding.

### Ethernet Minimum Frame Size

A conventional Ethernet frame has a minimum length of 64 bytes when the four-byte Frame Check Sequence is included.

Padding may be required when the Ethernet payload is shorter than the minimum payload size.

Packet capture environments may omit padding or the FCS.

Virtual interfaces and packet capture mechanisms can also expose frame representations that differ from complete physical on-wire frames.

The captured 42-byte ARP reply does not independently establish an Ethernet minimum-frame-size violation.

### PCAP File Size Calculation

The supplied file uses the classic PCAP format.

Its file size can be accounted for as follows:

| Component | Length |
|---|---|
| Global PCAP header | 24 bytes |
| Packet 1 record header | 16 bytes |
| Packet 1 captured data | 60 bytes |
| Packet 2 record header | 16 bytes |
| Packet 2 captured data | 42 bytes |
| Total file size | 158 bytes |

This calculation matches the actual supplied PCAP file size.

The PCAP file size is not equivalent to the combined Ethernet frame lengths.

---

## 11. ARP Timing Analysis

The original Foundation capture inventory recorded the duration as:

    0.000 seconds

This value was rounded to three decimal places.

The supplied raw PCAP allows the original packet timestamps to be inspected at microsecond resolution.

### Verified Timing Results

| Measurement | Result |
|---|---|
| Request frame | 1 |
| Reply frame | 2 |
| Request fractional timestamp | 879775 microseconds |
| Reply fractional timestamp | 879784 microseconds |
| Request-to-reply interval | 9 microseconds |
| Capture duration | 0.000009 seconds |
| Capture duration | 0.009 milliseconds |
| Rounded duration | 0.000 seconds |

Both packets were recorded within the same whole-second timestamp.

### Timing Calculation

```text
879784 - 879775 = 9 microseconds

9 microseconds = 0.009 milliseconds

9 microseconds = 0.000009 seconds
```

Because the capture contains only the request and corresponding reply, the request-to-reply interval is also the complete observed capture duration.

### Timing Interpretation

The nine-microsecond interval represents the elapsed time between the two recorded packet timestamps.

The measurement applies to this particular exchange within the virtualized lab environment.

It should not be interpreted as:

- Pure physical network propagation delay.
- Isolated server processing time.
- A general ARP performance benchmark.
- A guaranteed response time for future requests.
- A measured production service-level agreement.

The original rounded duration of 0.000 seconds does not mean that the two packets occurred simultaneously.

---

## 12. Wireshark Analysis Techniques

### Packet List

The Packet List pane was used to identify the two-packet ARP conversation.

The relevant information included:

- Packet number.
- Source address.
- Destination address.
- Protocol.
- Packet length.
- Packet summary.

### Packet Details

The Packet Details pane provided decoded Ethernet and ARP protocol fields.

Relevant information included:

- Ethernet source MAC.
- Ethernet destination MAC.
- Ethernet EtherType.
- ARP hardware type.
- ARP protocol type.
- ARP operation code.
- Sender and target addresses.

### Packet Bytes

The Packet Bytes pane provides access to the underlying captured frame data.

The subsequent raw PCAP verification independently confirmed the Ethernet and ARP header fields.

It also established the captured frame lengths and the additional zero padding present in Packet 1.

### Why Multiple Protocol Fields Were Inspected

Inspecting only the packet summary could identify the request and reply.

However, inspecting the actual Ethernet destination MAC was necessary to distinguish unicast delivery from conventional broadcast ARP discovery.

The exercise demonstrates the importance of examining the appropriate protocol layer rather than relying exclusively on packet summaries.

---

## 13. Documented Wireshark Display Filters

The original Foundation document confirms that six display filters were practiced during ARP analysis.

### All ARP Traffic

```wireshark
arp
```

Displays packets decoded as ARP.

Expected result for the supplied capture: both packets.

### ARP Requests

```wireshark
arp.opcode == 1
```

Displays ARP request messages.

Expected result: Packet 1.

### ARP Replies

```wireshark
arp.opcode == 2
```

Displays ARP reply messages.

Expected result: Packet 2.

### Target IPv4 Address

```wireshark
arp.dst.proto_ipv4 == 192.168.50.20
```

Displays ARP messages containing Server02's IPv4 address in the target protocol address field.

Expected result: Packet 1.

### Sender IPv4 Address

```wireshark
arp.src.proto_ipv4 == 192.168.50.20
```

Displays ARP messages containing Server02's IPv4 address in the sender protocol address field.

Expected result: Packet 2.

### Combined ARP Request Filter

```wireshark
arp.opcode == 1 &&
arp.dst.proto_ipv4 == 192.168.50.20
```

Displays ARP requests targeting Server02's IPv4 address.

Expected result: Packet 1.

### Filter Summary

| Filter | Matching Packets |
|---|---|
| `arp` | 1 and 2 |
| `arp.opcode == 1` | 1 |
| `arp.opcode == 2` | 2 |
| Target IPv4 address filter | 1 |
| Sender IPv4 address filter | 2 |
| Combined request filter | 1 |

The expected results are consistent with the original documented filtering exercise and verified raw packet fields.

The subsequent PCAP verification did not involve rerunning these filters in Wireshark.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## 14. Supplementary Wireshark Display Filters

The following filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

### Ethernet Broadcast Traffic

```wireshark
eth.dst == ff:ff:ff:ff:ff:ff
```

Displays Ethernet frames using the broadcast destination address.

Neither packet in the supplied capture uses this destination.

### ARP Broadcast Requests

```wireshark
arp.opcode == 1 &&
eth.dst == ff:ff:ff:ff:ff:ff
```

Displays ARP requests transmitted using Ethernet broadcast delivery.

Neither packet in the supplied capture matches these conditions.

### ARP Requests Directed Toward Server02

```wireshark
arp.opcode == 1 &&
eth.dst == 08:00:27:d3:71:b3
```

Displays ARP requests using Server02's individual MAC address as the Ethernet destination.

The verified Packet 1 fields match these conditions.

### Ethernet Source Address

```wireshark
eth.src == 08:00:27:5f:d0:27
```

Displays Ethernet frames sourced from Server01.

The verified Packet 1 fields match this condition.

### Ethernet Destination Address

```wireshark
eth.dst == 08:00:27:5f:d0:27
```

Displays Ethernet frames directed toward Server01.

The verified Packet 2 fields match this condition.

### ARP EtherType

```wireshark
eth.type == 0x0806
```

Displays Ethernet frames containing ARP.

Both captured frames contain this EtherType.

### Capture Filters Versus Display Filters

| Filter Type | Purpose |
|---|---|
| Capture filter | Select traffic for recording |
| Display filter | Select already-recorded traffic for viewing |

The tcpdump capture filter:

```text
arp
```

restricts captured traffic to ARP.

The Wireshark display filter:

```wireshark
arp
```

restricts displayed packet records to traffic decoded as ARP.

Although these particular expressions look identical, capture and display filters operate at different stages and generally use different syntax.

---

## 15. Related Linux ARP and Neighbor Table Investigation

The original Linux Primary Lab Document describes a separate controlled ARP investigation performed before the dedicated Wireshark foundational analysis.

This investigation correlated packet observations with Linux neighbor-table information.

It must remain separate from the spontaneous two-packet foundational capture.

### Step 1 — Observe ARP Traffic

Device: Ubuntu-Server02

```bash
sudo tcpdump -ni enp0s8 arp
```

This command captures ARP traffic on the internal network interface.

### Step 2 — Inspect the Existing Neighbor Entry

Device: Ubuntu-Server01

```bash
ip neigh show 192.168.50.20
```

Server01 initially contained a STALE neighbor entry for Server02.

A STALE entry indicates that a neighbor mapping exists but has not recently been confirmed reachable.

It does not inherently indicate a connectivity failure.

### Step 3 — Remove the Cached Neighbor Entry

Device: Ubuntu-Server01

```bash
sudo ip neigh del 192.168.50.20 dev enp0s8
```

The command removed the specified neighbor-table entry from the internal interface.

The purpose was to create a controlled condition requiring neighbor resolution when new traffic was generated.

### Command Interpretation

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `ip neigh` | Manage Linux neighbor entries |
| `del` | Delete a specified neighbor entry |
| `192.168.50.20` | Identify the target IPv4 neighbor |
| `dev enp0s8` | Identify the associated interface |

The command targeted one specific neighbor entry rather than flushing the entire neighbor table.

### Step 4 — Verify Entry Removal

Device: Ubuntu-Server01

```bash
ip neigh show 192.168.50.20
```

The original lab documentation records verification that the cached entry had been removed before generating new traffic.

### Step 5 — Generate Traffic

Device: Ubuntu-Server01

```bash
ping -c 1 192.168.50.20
```

The ping command generated traffic toward Server02.

Because the destination was on-link, the host needed the appropriate Ethernet destination information to transmit the IPv4 packet.

### Step 6 — Observe ARP Resolution

The separate controlled tcpdump investigation displayed an ARP request and corresponding reply.

This established that ARP communication occurred following the controlled neighbor-entry removal and traffic generation.

### Step 7 — Verify Neighbor Mapping

Device: Ubuntu-Server01

```bash
ip neigh show 192.168.50.20
```

The Linux neighbor table subsequently contained the learned IPv4-to-MAC address mapping again.

Server02 also contained a REACHABLE neighbor entry for Server01.

### Packet and Host-Level Correlation

| Evidence Source | Documented Observation |
|---|---|
| Server01 initial neighbor table | STALE entry |
| Neighbor deletion | Specified entry removed |
| Traffic generation | Ping toward Server02 |
| tcpdump | ARP request and reply observed |
| Server01 final neighbor table | Server02 mapping relearned |
| Server02 neighbor table | Server01 entry in REACHABLE state |

This separate Linux investigation demonstrated the relationship between observed ARP traffic and neighbor information maintained by the operating system.

### Scope Distinction

The controlled neighbor deletion and ping commands are documented in the Linux Primary Lab Document.

They are not attributed to the spontaneous two-packet Wireshark capture documented in FND-002.

The supplied FND-002 PCAP does not contain a ping exchange or host-level neighbor-table output.

---

## 16. Linux Neighbor Table States

The following explanations provide technical context for interpreting Linux neighbor-table information.

| State | Meaning |
|---|---|
| INCOMPLETE | Address resolution has not yet completed |
| REACHABLE | Reachability has been confirmed recently |
| STALE | Mapping exists without recent reachability confirmation |
| DELAY | Reachability confirmation is temporarily delayed |
| PROBE | Active reachability verification is occurring |
| FAILED | Resolution or reachability verification failed |
| PERMANENT | Entry is configured to remain until explicitly changed |
| NOARP | Entry is valid without normal neighbor validation |

### STALE

A STALE neighbor entry contains an existing address mapping.

It indicates that recent reachability confirmation is unavailable.

Traffic may still be delivered successfully using the existing mapping.

The operating system can subsequently verify reachability as required.

A STALE entry should not automatically be treated as a failed neighbor.

### REACHABLE

A REACHABLE entry indicates that the operating system has recently confirmed neighbor reachability.

It does not guarantee that the neighbor will remain reachable indefinitely.

### INCOMPLETE

An INCOMPLETE entry can occur while the operating system is attempting to resolve the required hardware address.

### PROBE

A PROBE entry indicates active neighbor reachability verification.

Unicast ARP requests can be associated with this type of IPv4 neighbor verification.

However, the spontaneous FND-002 capture does not independently establish that the requesting host was in the PROBE state.

### FAILED

A FAILED entry indicates that the applicable neighbor resolution or reachability verification did not succeed.

This state can be useful when investigating:

- Disconnected interfaces.
- Incorrect VLAN assignments.
- Unavailable destinations.
- Incorrect on-link routing decisions.
- Virtual network configuration failures.

A FAILED entry is a diagnostic observation rather than a complete root-cause determination.

### Documented Versus Supplementary States

STALE and REACHABLE were documented during the separate controlled Linux investigation.

The remaining states are supplementary technical explanations for troubleshooting and interview preparation.

They are not presented as additional states observed during FND-002.

---

## 17. Local and Remote IPv4 Communication

### Same-Subnet Communication

When an IPv4 destination is considered directly reachable through an interface, the host normally resolves the destination's IPv4 address to the corresponding link-layer address.

In this lab:

```text
Source:
192.168.50.10/24

Destination:
192.168.50.20/24
```

Both addresses belong to:

    192.168.50.0/24

The two endpoints can communicate directly over the internal Ethernet network when the relevant interface, addressing, and forwarding conditions are satisfied.

### Remote-Subnet Communication

When a destination is reached through a next-hop router, the host normally resolves the next-hop router's IPv4 address to a MAC address.

It does not normally resolve the remote destination's MAC address across routed networks.

### Example

```text
Local host
    |
Default gateway
    |
Remote network
```

The IPv4 destination can identify a remote host.

The Ethernet destination for the local hop identifies the next-hop router.

### Why Route Selection Matters

The operating system's selected route determines whether the destination is treated as directly reachable or reached through a gateway.

An incorrect on-link route can cause a host to attempt ARP resolution for a destination that is not actually present on the local network.

This concept is relevant to later Linux and Wireshark routing troubleshooting tickets.

The remote-subnet explanation is supplementary technical context rather than a separate communication scenario captured in FND-002.

---

## 18. Findings

The original documented analysis and subsequent raw PCAP verification established:

- Two captured ARP packet records.
- One ARP request and one corresponding reply.
- Successful ARP communication between the lab servers.
- Identification of Ethernet source and destination MAC addresses.
- Identification of ARP sender and target IPv4 addresses.
- Identification of ARP sender and target MAC addresses.
- Ethernet EtherType 0x0806.
- ARP protocol type 0x0800.
- ARP request opcode 1.
- ARP reply opcode 2.
- The IPv4-to-MAC address mapping advertised by Server02.
- Unicast Ethernet delivery in both directions.
- The distinction between Ethernet destination and ARP target hardware fields.
- A 60-byte captured ARP request.
- A 42-byte captured ARP reply.
- Eighteen zero-padding bytes in the captured request.
- A verified nine-microsecond request-to-reply interval.
- Practical Wireshark ARP display filtering.

The captured exchange establishes a known-good reference for successful unicast ARP communication between the lab servers.

---

## 19. Troubleshooting Relevance

ARP analysis is useful when investigating:

- Local network reachability failures.
- Unanswered ARP requests.
- Incorrect neighbor mappings.
- Neighbor reachability failures.
- Network interface failures.
- Virtual network link failures.
- Incorrect VLAN assignments.
- Layer 2 connectivity problems.
- Incorrect on-link routing decisions.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| ARP request and corresponding reply | Observed ARP communication succeeded |
| Repeated requests without replies | Investigate local connectivity and destination availability |
| STALE neighbor entry | Mapping exists without recent confirmation |
| INCOMPLETE neighbor entry | Resolution has not yet completed |
| FAILED neighbor entry | Resolution or reachability verification failed |
| Unexpected MAC in ARP reply | Investigate address conflicts or incorrect mappings |
| Successful ARP but failed TCP | Investigate filtering, listeners, and higher-layer connectivity |

These observations provide diagnostic clues rather than definitive root-cause identification without supporting evidence.

### Unanswered ARP Requests

Repeated unanswered ARP requests may indicate:

- A disconnected or disabled destination interface.
- An unavailable destination host.
- Incorrect local network configuration.
- Incorrect VLAN membership.
- An incorrect on-link routing decision.
- Other conditions preventing the request or reply from reaching its destination.

A packet capture at one observation point does not independently establish where the communication failed.

Host-level and infrastructure-level verification may be required.

### Unexpected ARP Mapping

An unexpected MAC address associated with an IPv4 address can justify investigation into:

- Duplicate IPv4 addresses.
- Stale or incorrect neighbor mappings.
- Legitimate infrastructure changes.
- Proxy ARP behavior.
- Unauthorized ARP activity.

An unexpected mapping alone does not establish an ARP spoofing attack.

Additional evidence is necessary.

### Successful ARP but Failed Application Access

Successful ARP communication does not independently establish:

- Successful ICMP connectivity.
- Successful TCP connection establishment.
- Successful UDP application communication.
- Correct firewall configuration.
- Successful HTTP communication.
- Application availability.

Higher-layer verification remains necessary.

---

## 20. Complementary Linux Diagnostics

The following commands provide supplementary troubleshooting references.

They are not presented as additional steps confirmed to have been performed during the spontaneous foundational capture.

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

### Command Interpretation

| Command | Purpose |
|---|---|
| `ip addr show` | Verify interface addressing |
| `ip link show` | Inspect interface state |
| `ip route get` | Inspect selected destination route |
| `ip neigh show` | Inspect neighbor entries |
| Targeted neighbor inspection | Inspect Server02's mapping and state |
| `ping -c 4` | Test IPv4 reachability |

### Server-Side Diagnostics

Device: Ubuntu-Server02

```bash
ip addr show
ip link show
ip neigh show 192.168.50.10
sudo tcpdump -ni enp0s8 arp
```

These commands support verification of Server02's addressing, interface state, neighbor information, and observed ARP communication.

### Packet Capture for ARP and ICMP

Either relevant lab endpoint:

```bash
sudo tcpdump -ni enp0s8 'arp or icmp'
```

This supplementary capture filter allows ARP and IPv4 ICMP traffic to be observed together.

It can help correlate neighbor resolution with subsequent ping communication.

### Save an ARP Capture

```bash
sudo tcpdump -ni enp0s8 arp \
  -w ~/arp-analysis.pcap
```

This supplementary command saves observed ARP traffic for offline analysis.

The example filename is not the historical filename of the supplied foundation capture.

### Read a Saved ARP Capture

```bash
tcpdump -nn -r ~/arp-analysis.pcap
```

This command reads the saved example capture without generating new network traffic.

### Recommended Troubleshooting Sequence

1. Verify local IP addressing and subnet mask.
2. Inspect local interface state.
3. Inspect the selected route toward the destination.
4. Inspect the relevant neighbor-table entry.
5. Observe ARP requests and replies.
6. Verify the destination interface when accessible.
7. Test IPv4 reachability.
8. Continue with transport and application diagnostics.

The appropriate sequence depends on the reported symptoms and available evidence.

### Operational Consideration

Deleting a neighbor entry changes the operating system's current neighbor state.

The controlled deletion performed during the lab was used to demonstrate relearning.

In production, state-changing commands should be used only when justified and authorized.

Read-only diagnostics should generally precede configuration or state changes.

---

## 21. IPv4 and IPv6 Neighbor Resolution

| Address Family | Neighbor Resolution Mechanism |
|---|---|
| IPv4 | Address Resolution Protocol |
| IPv6 | ICMPv6 Neighbor Discovery |

### IPv4 ARP

IPv4 uses ARP to resolve appropriate on-link IPv4 addresses to link-layer addresses.

Initial discovery commonly uses Ethernet broadcast delivery.

Unicast ARP requests can also occur.

### IPv6 Neighbor Discovery

IPv6 does not use ARP.

IPv6 uses Neighbor Discovery, which operates through ICMPv6 messages.

Relevant messages include:

- Neighbor Solicitation.
- Neighbor Advertisement.

IPv6 address resolution commonly uses solicited-node multicast rather than Ethernet broadcast ARP.

Neighbor Discovery also supports additional functions, including router discovery and neighbor reachability verification.

### Dual-Stack Troubleshooting

Successful IPv4 ARP communication does not independently establish successful IPv6 neighbor resolution.

Both address families must be investigated independently when troubleshooting dual-stack environments.

### Supplementary IPv6 Diagnostics

```bash
ip -6 addr show
ip -6 route show
ip -6 neigh show
```

These commands provide IPv6 addressing, routing, and neighbor-table information.

A supplementary Wireshark display filter for IPv6 neighbor resolution is:

```wireshark
icmpv6.type == 135 ||
icmpv6.type == 136
```

These ICMPv6 message types identify Neighbor Solicitation and Neighbor Advertisement.

The IPv6 commands and filter are supplementary references.

The supplied FND-002 capture contains IPv4 ARP communication rather than IPv6 Neighbor Discovery.

---

## 22. Technical Interview Review

### How Would You Explain This Exercise During an Interview?

I analyzed a two-packet ARP conversation between two Ubuntu Server virtual machines connected to the same internal VirtualBox network.

Server01 used IPv4 address 192.168.50.10, and Server02 used 192.168.50.20.

I examined the ARP request and corresponding reply using Wireshark.

I inspected the Ethernet headers, ARP operation codes, sender and target addresses, and IPv4-to-MAC address mapping.

One important finding was that both Ethernet frames were unicast.

Although the ARP request contained an all-zero target hardware address, its Ethernet destination was Server02's individual MAC address.

That distinction helped reinforce why packet analysis requires inspecting the appropriate protocol fields instead of relying only on packet summaries.

In a separate controlled Linux investigation, I inspected the neighbor table, removed a specific cached neighbor entry, generated traffic, and verified that the mapping was relearned.

Together, these exercises helped me understand how packet-level ARP behavior relates to Linux neighbor resolution and local network troubleshooting.

### What Is ARP?

ARP is Address Resolution Protocol.

It resolves appropriate on-link IPv4 addresses to link-layer hardware addresses.

On Ethernet networks, it commonly determines the MAC address needed to deliver traffic to a local destination or next-hop gateway.

### Why Is ARP Necessary?

IPv4 provides logical addressing, while Ethernet uses MAC addresses for local frame delivery.

A host needs the appropriate Ethernet destination address to transmit an IPv4 packet over the local Ethernet network.

ARP provides that address mapping when required.

### What Is the Difference Between an IP Address and a MAC Address?

An IP address provides logical network-layer addressing.

A MAC address provides data-link addressing for local Ethernet communication.

They serve different purposes within the network communication process.

### Does ARP Resolve Domain Names?

No.

ARP resolves IPv4-to-hardware-address mappings.

DNS resolves domain names to associated resource records, including IPv4 and IPv6 addresses.

### What Is the Difference Between an ARP Request and an ARP Reply?

An ARP request asks for hardware-address information associated with a protocol address.

An ARP reply provides the corresponding address information.

The request uses opcode 1.

The reply uses opcode 2.

### Are All ARP Requests Broadcast?

No.

Initial discovery commonly uses broadcast ARP when the destination MAC address is unknown.

Unicast ARP requests can also occur, including during neighbor reachability verification.

The request in this capture was unicast.

### How Did You Determine That the Request Was Unicast?

I inspected the Ethernet destination MAC address.

It contained Server02's individual MAC address:

    08:00:27:d3:71:b3

It did not contain the Ethernet broadcast address.

### Why Was the ARP Target MAC Address All Zeros?

The all-zero field belonged to the ARP message's target hardware address.

It was separate from the Ethernet destination MAC address.

The Ethernet destination determined the actual frame delivery type.

### Why Might Linux Send a Unicast ARP Request?

Linux can send unicast ARP probes when verifying reachability for a previously known neighbor.

However, I did not establish the exact neighbor-cache state that triggered the spontaneous request in this capture.

### What Was the MAC Address Advertised by Server02?

The reply advertised:

    192.168.50.20
    08:00:27:d3:71:b3

### What Is EtherType?

EtherType identifies the protocol carried within an Ethernet frame.

The captured Ethernet frames used EtherType 0x0806, identifying ARP.

### What Is the Difference Between 0x0806 and 0x0800?

EtherType 0x0806 identifies an Ethernet payload containing ARP.

Within the ARP message, protocol type 0x0800 identifies IPv4 as the protocol address type being resolved.

These fields serve different purposes.

### Does ARP Travel Inside an IPv4 Packet?

No.

In this Ethernet capture, ARP was carried directly within Ethernet frames identified by EtherType 0x0806.

### What Was the Capture Duration?

The original documentation rounded the duration to 0.000 seconds.

The supplied raw packet timestamps established an exact recorded interval of nine microseconds.

### Was Nine Microseconds the General Network Latency?

No.

It was the observed interval between the captured ARP request and reply.

It applies to that particular exchange within the virtualized lab environment.

### Why Were the Captured Frames Different Lengths?

The request contained a 14-byte Ethernet header, a 28-byte ARP message, and 18 additional zero-padding bytes.

The captured reply contained the Ethernet header and ARP message without additional recorded padding.

Capture representations can differ from complete physical on-wire frames.

### Did the 42-Byte Reply Violate Ethernet Minimum Frame Size?

The captured length alone does not establish that.

Packet captures may omit padding and the Frame Check Sequence.

The virtualized capture environment can expose a different frame representation from a complete physical Ethernet transmission.

### What Is the Linux Neighbor Table?

The Linux neighbor table maintains associations between network-layer addresses and link-layer addresses for directly reachable neighbors.

It also tracks relevant neighbor reachability states.

### What Does a STALE Neighbor Entry Mean?

It means an address mapping exists but has not recently been confirmed reachable.

It does not automatically indicate a network failure.

### What Does a REACHABLE Neighbor Entry Mean?

It indicates that neighbor reachability was confirmed recently.

### What Does a FAILED Neighbor Entry Mean?

It indicates that the applicable address resolution or reachability verification failed.

I would investigate the local interface, selected route, destination availability, and relevant Layer 2 configuration.

### Why Did You Delete the Neighbor Entry?

In the separate controlled Linux investigation, I removed one specific cached neighbor entry so that subsequent traffic would require the operating system to relearn the mapping.

This allowed me to correlate ARP traffic with changes in the Linux neighbor table.

### Did You Delete the Neighbor Entry to Generate This Exact PCAP?

That is not established.

The Foundation document identifies this two-packet capture as spontaneous neighbor activity.

The controlled neighbor deletion and ping investigation was a separate documented exercise.

### What Does `ip neigh show` Do?

It displays Linux neighbor-table entries.

The output can include protocol addresses, hardware addresses, associated interfaces, and reachability states.

### Why Did You Use tcpdump?

tcpdump allowed me to observe ARP traffic directly on the relevant Linux network interface.

I could restrict the capture to ARP and correlate packet behavior with host-level diagnostics.

### Why Did You Use Wireshark?

Wireshark allowed me to inspect the Ethernet and ARP protocol fields in greater detail.

It also provided display filtering for requests, replies, and sender or target addresses.

### Does a Successful ARP Reply Prove That Ping Will Work?

No.

The ARP exchange establishes the observed address-resolution communication.

ICMP traffic could still fail because of filtering or other network conditions.

### Does a Successful ARP Reply Prove That the Neighbor Table Was Updated?

Not independently.

The packet provides the advertised mapping.

Host-level neighbor-table inspection is needed to establish the operating system's recorded state.

### What Happens When an ARP Request Receives No Reply?

The host may retry resolution according to its operating-system behavior.

If resolution ultimately fails, the host may report an unreachable destination or mark the neighbor entry as failed.

I would investigate the interface, selected route, local network configuration, and destination availability.

### What Would You Check If Two Devices Could Not Communicate on the Same Subnet?

I would first verify their IP addresses, subnet masks, and interface states.

I would then inspect route selection and neighbor-table information.

Packet capture would help determine whether ARP requests were transmitted and whether corresponding replies were received.

I would also verify the destination interface and relevant switching or virtual network configuration.

### Does a Host ARP for a Remote Internet Server?

Normally, a host resolves the MAC address of its selected local next-hop gateway when communicating with an off-link destination.

It does not directly resolve the remote Internet server's MAC address across routed networks.

An incorrect on-link route can cause inappropriate ARP attempts for remote destinations.

### Does IPv6 Use ARP?

No.

IPv6 uses ICMPv6 Neighbor Discovery.

Neighbor Solicitation and Neighbor Advertisement support IPv6 address resolution.

### Why Is This Foundation Exercise Important for NOC Work?

It provides a known-good reference for local address-resolution behavior.

Understanding ARP requests, replies, neighbor states, and route selection helps isolate connectivity problems before investigating transport or application services.

---

## 23. Skills Demonstrated

### Network Protocol Analysis

- ARP request and reply identification.
- IPv4-to-MAC address resolution.
- Ethernet header interpretation.
- ARP header interpretation.
- EtherType identification.
- ARP opcode interpretation.
- Sender and target address identification.
- Unicast and broadcast differentiation.
- Captured frame-length interpretation.
- Packet timing interpretation.

### Linux Networking

- Linux neighbor-table inspection.
- Neighbor reachability-state interpretation.
- Targeted neighbor-entry removal.
- Controlled traffic generation.
- Neighbor mapping relearning.
- Interface-specific packet capture.
- Packet and host-level evidence correlation.

The controlled neighbor-table activities belong to the separate documented Linux investigation.

### Wireshark

- Packet List inspection.
- Packet Details inspection.
- Ethernet and ARP protocol analysis.
- ARP display filtering.
- Sender and target address filtering.
- Combined filter expressions.

### IT Operations and Troubleshooting

- Known-good network baseline establishment.
- Layer 2 connectivity analysis.
- Local network reachability investigation.
- Neighbor-resolution troubleshooting.
- Evidence-based diagnostic reasoning.
- Original packet evidence preservation.
- Structured technical documentation.

These skills were demonstrated or reinforced through completed foundational packet analysis and the related controlled Linux investigation.

---

## 24. Key Troubleshooting Lessons

- Verify endpoint addressing before investigating higher-layer connectivity.
- Inspect interface state and selected routes.
- Understand the relationship between IPv4 and Ethernet addressing.
- Do not assume every ARP request is broadcast.
- Inspect the Ethernet destination MAC to determine frame delivery type.
- Distinguish Ethernet destination fields from ARP target hardware fields.
- A STALE neighbor entry does not automatically indicate failure.
- A corresponding ARP reply does not independently establish application availability.
- Packet evidence alone does not establish neighbor-table installation.
- Correlate packet observations with host-level diagnostics.
- Distinguish captured frame lengths from physical on-wire frame lengths.
- Do not interpret rounded capture duration as zero elapsed time.
- Do not interpret one ARP exchange as a general performance benchmark.
- Distinguish IPv4 ARP from IPv6 Neighbor Discovery.
- Preserve original PCAP evidence for repeatable analysis.
- Avoid attributing separate controlled exercises to spontaneous packet captures.

---

## 25. Supporting Evidence

### Raw Packet Capture

The original supplied packet capture is:

    Foundation_02_ARP_Request_Reply_Server01_Server02(2).pcap

### Verified Evidence Summary

| Attribute | Verified Result |
|---|---|
| File size | 158 bytes |
| Packet count | 2 |
| ARP request count | 1 |
| ARP reply count | 1 |
| Request frame length | 60 bytes |
| Reply frame length | 42 bytes |
| Request padding | 18 zero-valued bytes |
| Ethernet EtherType | 0x0806 |
| ARP protocol type | 0x0800 |
| Request-to-reply interval | 9 microseconds |
| Broadcast frames | 0 |
| Unicast frames | 2 |

### Evidence Preservation

The original supplied PCAP was preserved without modification.

The copy included in the corrected master archive is byte-identical to the original uploaded file.

### Evidence Publication

The raw capture is available within the corrected master archive.

Final repository placement and publication verification remain part of the portfolio evidence phase.

No unverified GitHub download path is provided.

The historical and standardized filenames are retained for documentation traceability.

---

## 26. Source Documentation

This exercise is supported by the following corrected Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

### Raw Evidence Source

    Foundation_02_ARP_Request_Reply_Server01_Server02(2).pcap

The Foundation document establishes:

- The dedicated two-packet ARP conversation.
- Ethernet source and destination addresses.
- ARP header fields.
- Unicast delivery.
- Spontaneous capture generation.
- Practiced Wireshark display filters.

The Linux Primary Lab Document establishes the separate controlled neighbor-table investigation.

The Linux Command Reference supports the associated diagnostic commands and ARP display filters.

The supplied raw PCAP independently confirms:

- Both captured packet records.
- Ethernet and ARP header fields.
- Captured frame lengths.
- Request padding.
- EtherType.
- Request-to-reply timing.
- Unicast delivery.

Supplementary technical explanations and diagnostic references are distinguished from documented exercise execution.

---

## 27. Scope and Limitations

This exercise represents completed foundational packet analysis within a controlled Linux networking homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

The supplied capture establishes:

- One ARP request.
- One corresponding ARP reply.
- Successful observed ARP communication.
- The advertised IPv4-to-MAC address mapping.
- Unicast Ethernet delivery in both directions.
- Verified Ethernet and ARP header fields.
- Verified captured frame lengths.
- The recorded nine-microsecond request-to-reply interval.

The supplied capture does not independently establish:

- The exact neighbor-cache state that triggered the request.
- The precise operating-system event that initiated the exchange.
- Installation or refresh of a particular neighbor-table entry.
- A controlled neighbor-entry deletion.
- A subsequent ICMP ping exchange.
- TCP or UDP application connectivity.
- DNS resolution.
- IPv6 Neighbor Discovery.
- Long-term neighbor reachability.
- General network performance.
- Complete physical on-wire frame lengths.
- Production service-level agreement compliance.

The separate controlled Linux investigation establishes documented neighbor-table inspection, targeted entry removal, traffic generation, and mapping relearning.

Those observations are not attributed to the spontaneous two-packet foundation capture.

The subsequent raw PCAP verification confirms packet-level details without claiming that the original Wireshark exercise was performed again.

Supplementary diagnostic commands and interview explanations do not represent additional completed troubleshooting activities.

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
| ARP request | Verified |
| ARP reply | Verified |
| IPv4-to-MAC mapping | Verified |
| Unicast Ethernet communication | Verified |
| Ethernet and ARP header fields | Verified |
| Captured frame lengths | Verified |
| Request-to-reply interval | 9 microseconds — verified |
| Wireshark ARP filtering | Completed |
| Separate Linux neighbor investigation | Completed — documented |
| Repository evidence publication | Pending final verification |
| Technical outcome | Successful unicast ARP communication |

This exercise establishes a known-good reference for subsequent Linux and Wireshark troubleshooting activities.

It demonstrates Ethernet and ARP protocol analysis, IPv4-to-MAC address resolution, unicast and broadcast differentiation, Wireshark filtering, Linux neighbor-table interpretation, and evidence-based network troubleshooting within a controlled homelab environment.

It is not classified as a guided or independent troubleshooting ticket.
