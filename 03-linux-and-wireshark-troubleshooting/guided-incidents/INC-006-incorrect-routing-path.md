
# INC-006 — Incorrect Routing Path / External Connectivity Failure

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC-006 |
| Incident Category | IPv4 Routing and External Connectivity |
| Exercise Type | Guided Troubleshooting |
| Environment | Ubuntu Server / Oracle VirtualBox |
| Affected Host | Ubuntu-Server02 |
| Affected Destination | 1.1.1.1 |
| Protocols | ARP, IPv4, ICMP |
| Tools | Linux CLI, iproute2, ping, tcpdump, Wireshark |
| Status | Resolved — Controlled Lab Completed |

## Reported Issue

Server02 retained normal connectivity to Server01 on the private lab network but could no longer reach the external IPv4 destination 1.1.1.1.

Both network interfaces remained operational.

The objective was to distinguish local connectivity from external routing problems, identify the incorrect destination-specific route, and verify restored connectivity through Linux diagnostics and packet analysis.

## Lab Environment

| Component | Configuration |
|---|---|
| Affected Host | Ubuntu-Server02 |
| Private Network Interface | enp0s8 |
| Private IPv4 Address | 192.168.50.20/24 |
| Private Interface MAC Address | 08:00:27:d3:71:b3 |
| Private Network | 192.168.50.0/24 |
| Local Test Destination | 192.168.50.10 |
| NAT Interface | enp0s3 |
| NAT IPv4 Address | 10.0.2.15 |
| NAT Interface MAC Address | 08:00:27:e1:e4:d6 |
| NAT Gateway | 10.0.2.2 |
| Observed Gateway MAC Address | 52:54:00:12:35:00 |
| External Test Destination | 1.1.1.1 |
| Neighbor Resolution Protocol | ARP |
| Connectivity Test Protocol | ICMP |

Server02 uses separate interfaces for private lab communication and external connectivity through VirtualBox NAT.

The private interface provides communication with Server01.

The NAT interface provides the documented gateway path for reaching the external test destination.

The interface and gateway MAC addresses are supported by the saved packet captures.

## Initial Symptoms

- Server02 could not successfully ping 1.1.1.1.
- Linux reported Destination Host Unreachable.
- The external connectivity test reported 100% packet loss.
- Local communication with Server01 remained operational.
- Both network interfaces remained operational.
- Route selection incorrectly identified enp0s8 as the outgoing interface for 1.1.1.1.
- Repeated ARP requests directly targeting 1.1.1.1 received no corresponding replies.

These symptoms indicated that the failure was not a complete loss of network connectivity.

The investigation focused on the route selected for the affected external destination.

## Investigation

### 1. Establish the Scope of the Connectivity Failure

The external connectivity failure was reproduced on Server02 using:

```bash
ping -c 3 1.1.1.1
```

The original incident documentation recorded:

```text
Destination Host Unreachable
```

The connectivity test reported 100% packet loss.

Local communication with Server01 at 192.168.50.10 remained successful.

Both network interfaces were documented as operational.

These observations established that the failure affected the tested external destination while local communication remained available.

Successful local connectivity did not independently establish that the NAT gateway or external network path was operational.

For similar incidents, IP addressing and interface configuration should be verified before investigating route selection.

### 2. Inspect the Selected Route

The route selected for the affected external destination was inspected using:

```bash
ip route get 1.1.1.1
```

The relevant documented output was:

```text
1.1.1.1 dev enp0s8 src 192.168.50.20
```

| Route Attribute | Observed Value |
|---|---|
| Destination | 1.1.1.1 |
| Selected Interface | enp0s8 |
| Selected Source IPv4 Address | 192.168.50.20 |
| Next-Hop Gateway | Not specified in the selected path |

The route caused Linux to treat 1.1.1.1 as directly reachable through the private network interface.

This was inconsistent with the intended lab network design.

The external destination should have been reached through the NAT gateway associated with enp0s3.

The ip route get command revealed the selected path for the specified destination rather than merely displaying the available routing-table entries.

### 3. Analyze ARP and ICMP Traffic

ARP and ICMP traffic was captured on Server02's private network interface, enp0s8, using tcpdump and analyzed in Wireshark.

The original guided incident documentation recorded repeated broadcast ARP requests asking:

```text
Who has 1.1.1.1? Tell 192.168.50.20
```

No corresponding ARP reply was observed.

The saved failure capture contains three ARP requests and no ICMP packets.

These observations demonstrate that Server02 was attempting to resolve the external destination directly at Layer 2.

The selected route did not direct the traffic toward the intended NAT gateway.

Without a usable neighbor mapping, the intended unicast IPv4 packets could not proceed through normal Ethernet delivery on the selected interface.

### 4. Identify the Incorrect Destination-Specific Route

The original investigation identified an incorrect on-link host route associated with:

```text
1.1.1.1/32 dev enp0s8
```

A /32 IPv4 route identifies a single destination address.

Within the applicable routing table, longest-prefix matching favors a matching /32 route over less-specific routes, including a default route.

Linux routing policy rules can influence which routing table is consulted.

In this incident, the documented host route caused traffic for 1.1.1.1 to select the private interface instead of the intended gateway path.

The packet capture supported this finding by showing ARP requests for the external destination rather than for the next-hop gateway.

The routing configuration and selected route were established through the original Linux investigation, not inferred solely from the ARP packets.

## Root Cause

An incorrect destination-specific on-link IPv4 route caused Server02 to treat 1.1.1.1 as directly reachable through enp0s8.

Consequently, Server02 attempted to resolve 1.1.1.1 directly through ARP on the private lab network instead of sending the traffic toward its NAT gateway.

The root cause was established through the combination of:

- Failed external connectivity testing.
- Successful local connectivity testing.
- Operational network interfaces.
- Incorrect route selection through enp0s8.
- Identification of the destination-specific host route.
- Repeated unanswered ARP requests for 1.1.1.1.
- Correct gateway selection after removing the incorrect route.
- Successful ICMP communication following the repair.

The failure was associated with an incorrect routing decision rather than a general interface outage.

The original connectivity test used a literal IPv4 address and therefore did not require DNS resolution of the destination.

## Resolution

The incorrect destination-specific route was removed using:

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

The route selection was then inspected again:

```bash
ip route get 1.1.1.1
```

The relevant documented output after repair was:

```text
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

| Route Attribute | Before Repair | After Repair |
|---|---|---|
| Destination | 1.1.1.1 | 1.1.1.1 |
| Selected Interface | enp0s8 | enp0s3 |
| Source IPv4 Address | 192.168.50.20 | 10.0.2.15 |
| Next-Hop Gateway | None specified | 10.0.2.2 |
| ARP Resolution Target | 1.1.1.1 | 10.0.2.2 |

Removing the incorrect host route allowed Linux to select the existing correct gateway path.

No replacement default route, static neighbor entry, interface restart, or firewall modification is documented as part of the corrective action.

The ip route del command modifies the active routing configuration.

The original incident documentation does not establish whether the incorrect route originated from a persistent configuration file or whether persistence across reboot was tested.

## Post-Resolution Verification

The external connectivity test was repeated using:

```bash
ping -c 2 1.1.1.1
```

The original incident documentation recorded successful communication with 0% packet loss.

A second packet capture was collected to verify the repaired condition.

The successful capture confirms:

- Server02 requesting the MAC address associated with gateway 10.0.2.2.
- An ARP reply advertising the gateway's MAC address.
- Server02 transmitting IPv4 ICMP Echo Requests addressed to 1.1.1.1 using the gateway's Ethernet address.
- Corresponding ICMP Echo Replies returning to Server02 with 1.1.1.1 as their IPv4 source.
- Two successful ICMP Echo Request/Reply exchanges.

The combined route-selection diagnostics and packet evidence establish that the intended guest-side gateway path was restored for the tested destination.

Successful ICMP communication with 1.1.1.1 does not independently establish that every external destination, DNS resolver, or application service is reachable.

## Supplementary PCAP Analysis

Both saved captures were independently decoded during portfolio documentation.

This supplementary analysis expands upon the original guided troubleshooting observations without representing additional troubleshooting actions as having been performed during the original exercise.

### Capture Inventory

| Capture Filename | Condition | Packets | Duration |
|---|---|---:|---:|
| Scenario_06_Routing_Path_Failure.pcap | Incorrect on-link host route | 3 | 2.044958 seconds |
| Scenario_06_Routing_Path_Success.pcap | Correct gateway path restored | 6 | 1.051651 seconds |
| Total | — | 9 | — |

Both captures use Ethernet framing.

The failure capture contains only ARP traffic.

The success capture contains ARP and IPv4 ICMP traffic.

The routing conditions are established by the original incident documentation.

The Ethernet and protocol addresses observed in each capture are consistent with the documented interface selection.

The interface names are derived from the original Linux investigation rather than interface-name metadata embedded in the classic PCAP files.

## Failed Routing Path Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Source Host | Ubuntu-Server02 |
| Documented Capture Interface | enp0s8 |
| Source IPv4 Address | 192.168.50.20 |
| Source MAC Address | 08:00:27:d3:71:b3 |
| Requested IPv4 Address | 1.1.1.1 |
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| ARP Target Hardware Address | 00:00:00:00:00:00 |
| Captured Packets | 3 |
| ARP Requests | 3 |
| ARP Replies | 0 |
| ICMP Packets | 0 |
| Capture Duration | 2.044958 seconds |

### Complete Packet Sequence

Times are relative to the first captured packet.

| Packet | Relative Time (s) | Protocol | Frame Length | Observed Behavior |
|---|---:|---|---:|---|
| 1 | 0.000000 | ARP | 42 bytes | Initial broadcast ARP request for 1.1.1.1 |
| 2 | 1.022529 | ARP | 42 bytes | Repeated broadcast ARP request |
| 3 | 2.044958 | ARP | 42 bytes | Repeated broadcast ARP request |

All three packets request the hardware address associated with 1.1.1.1.

No corresponding ARP reply is present in the saved capture.

Each captured frame consists of a 14-byte Ethernet header and a 28-byte ARP message.

No additional Ethernet padding or frame check sequence is present in these captured request records.

The captured frame lengths represent the bytes recorded by the capture mechanism rather than the complete physical-layer transmission size.

### Ethernet Header Analysis

All three failed ARP requests contain the following Ethernet header characteristics:

| Field | Observed Value |
|---|---|
| Source MAC Address | 08:00:27:d3:71:b3 |
| Destination MAC Address | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| Encapsulated Protocol | ARP |

The Ethernet destination is the broadcast MAC address.

The requests are therefore directed toward the local Layer 2 broadcast domain associated with the selected private interface.

### ARP Header Analysis

All three requests contain the following ARP fields:

| ARP Field | Observed Value |
|---|---|
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| Operation | Request (1) |
| Sender Hardware Address | 08:00:27:d3:71:b3 |
| Sender Protocol Address | 192.168.50.20 |
| Target Hardware Address | 00:00:00:00:00:00 |
| Target Protocol Address | 1.1.1.1 |

The ARP target hardware address is unspecified in the captured requests.

The target protocol address is the external destination rather than the intended next-hop gateway.

This is consistent with the documented incorrect on-link host route.

The Ethernet destination and ARP target hardware address are separate fields.

The Ethernet destination is broadcast, while the ARP target hardware address contains all zeros.

### Observed ARP Retry Intervals

| Request Pair | Observed Interval |
|---|---:|
| Packet 1 → Packet 2 | 1.022529 seconds |
| Packet 2 → Packet 3 | 1.022429 seconds |

These repeated requests are consistent with unsuccessful neighbor-resolution attempts.

The intervals describe observed timing within the saved capture.

They are not presented as universal ARP retry intervals or definitive measurements of Linux neighbor-discovery configuration parameters.

### Failure Interpretation

The failed capture establishes that:

- Server02 transmitted three broadcast ARP requests.
- Each request originated from the private interface's documented IPv4 and MAC addresses.
- Each request targeted 1.1.1.1.
- No corresponding ARP reply was captured.
- No ICMP Echo Request or Echo Reply was captured.

The packet evidence is consistent with the incorrect routing decision established through the original Linux diagnostics.

ARP normally resolves IPv4 addresses within the local Layer 2 network.

For a destination reached through a gateway, the sending host uses the next-hop gateway's hardware address rather than the final remote destination's hardware address.

If a usable gateway neighbor mapping is unavailable, ARP can provide the required address resolution.

An explicitly configured on-link route can cause a host to attempt direct neighbor resolution for an address outside its normal interface subnet.

The saved capture demonstrates this behavior in the controlled lab.

The absence of an ARP reply alone does not independently establish the complete routing-table configuration or prove that the external destination itself was unavailable.

The documented Destination Host Unreachable message is host-level evidence and is not represented as an ICMP Destination Unreachable packet observed in the saved capture.

## Successful Routing Path Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Source Host | Ubuntu-Server02 |
| Documented Repaired Interface | enp0s3 |
| Source IPv4 Address | 10.0.2.15 |
| Source MAC Address | 08:00:27:e1:e4:d6 |
| Next-Hop Gateway | 10.0.2.2 |
| Gateway MAC Address | 52:54:00:12:35:00 |
| External IPv4 Destination | 1.1.1.1 |
| Captured Packets | 6 |
| ARP Requests | 1 |
| ARP Replies | 1 |
| ICMP Echo Requests | 2 |
| ICMP Echo Replies | 2 |
| Capture Duration | 1.051651 seconds |

### Packet Classification

| Packet Category | Count |
|---|---:|
| Broadcast ARP Request | 1 |
| Unicast ARP Reply | 1 |
| ICMP Echo Requests | 2 |
| ICMP Echo Replies | 2 |
| Total | 6 |

The successful capture contains an initial gateway ARP exchange followed by two successful ICMP exchanges.

### Traffic Direction

| Direction | Packets |
|---|---:|
| Outbound from Server02 | 3 |
| Inbound toward Server02 | 3 |
| Total | 6 |

The outbound traffic includes the initial broadcast ARP request.

The inbound ICMP traffic uses the gateway's Ethernet source address and 1.1.1.1 as its IPv4 source.

### Complete Packet Sequence

Times are relative to the first captured packet.

| Packet | Relative Time (s) | Direction | Protocol | Frame Length | Observed Behavior |
|---|---:|---|---|---:|---|
| 1 | 0.000000 | Server02 → Broadcast | ARP | 42 bytes | Resolve gateway 10.0.2.2 |
| 2 | 0.000211 | Gateway → Server02 | ARP | 64 bytes | Gateway ARP reply |
| 3 | 0.000216 | Server02 → Gateway | ICMP | 98 bytes | Echo Request to 1.1.1.1, sequence 1 |
| 4 | 0.034728 | Gateway → Server02 | ICMP | 98 bytes | Echo Reply with source 1.1.1.1, sequence 1 |
| 5 | 1.007201 | Server02 → Gateway | ICMP | 98 bytes | Echo Request to 1.1.1.1, sequence 2 |
| 6 | 1.051651 | Gateway → Server02 | ICMP | 98 bytes | Echo Reply with source 1.1.1.1, sequence 2 |

The direction column describes Ethernet-level communication.

The ICMP packets contain the external destination or source IPv4 address as appropriate.

The saved capture represents guest-side network communication and does not expose the complete external forwarding path.

### Gateway ARP Request

Packet 1 contains a broadcast ARP request from Server02's NAT interface.

| Field | Observed Value |
|---|---|
| Ethernet Source | 08:00:27:e1:e4:d6 |
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| ARP Operation | Request (1) |
| Sender MAC | 08:00:27:e1:e4:d6 |
| Sender IPv4 | 10.0.2.15 |
| Target MAC | 00:00:00:00:00:00 |
| Target IPv4 | 10.0.2.2 |

The request corresponds to:

```text
Who has 10.0.2.2? Tell 10.0.2.15
```

Unlike the failed capture, the repaired capture shows Server02 requesting the hardware address of its next-hop gateway rather than the external destination.

### Gateway ARP Reply

Packet 2 contains the corresponding ARP reply.

| Field | Observed Value |
|---|---|
| Ethernet Source | 52:54:00:12:35:00 |
| Ethernet Destination | 08:00:27:e1:e4:d6 |
| EtherType | 0x0806 |
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| ARP Operation | Reply (2) |
| Sender MAC | 52:54:00:12:35:00 |
| Sender IPv4 | 10.0.2.2 |
| Target MAC | 08:00:27:e1:e4:d6 |
| Target IPv4 | 10.0.2.15 |

The ARP reply advertises the following IPv4-to-MAC association:

```text
10.0.2.2 → 52:54:00:12:35:00
```

The subsequent ICMP Echo Requests use this MAC address as their Ethernet destination.

This demonstrates that the corresponding gateway hardware address was used for the following IPv4 communication.

The capture does not independently expose every internal neighbor-table state transition.

### ARP Frame Length Analysis

| Packet | Ethernet Header | ARP Message | Additional Captured Bytes | Total Frame Length |
|---|---:|---:|---:|---:|
| 1 | 14 bytes | 28 bytes | 0 bytes | 42 bytes |
| 2 | 14 bytes | 28 bytes | 22 bytes | 64 bytes |

Packet 2 contains 22 zero-valued bytes following the standard ARP message.

These bytes are outside the 28-byte Ethernet/IPv4 ARP message.

A conventional minimum Ethernet frame contains 60 bytes excluding the 4-byte frame check sequence.

However, the presence of 64 captured bytes does not independently establish that the final four bytes represent an FCS.

The exact origin and classification of the trailing bytes remain unconfirmed.

They are therefore documented as captured trailing bytes rather than attributed to a specific padding or FCS mechanism.

The difference in captured frame lengths does not indicate a difference in the length of the ARP protocol message.

### Gateway ARP Response Timing

| Measurement | Observed Interval |
|---|---:|
| Gateway ARP Request to Reply | 211 microseconds |
| Gateway ARP Reply to First ICMP Echo Request | 5 microseconds |

The first ICMP Echo Request follows the successful gateway ARP reply almost immediately within the saved capture.

This demonstrates the relationship between next-hop address resolution and subsequent IPv4 packet transmission.

These intervals describe observed capture timing rather than isolated measurements of gateway or host processing time.

## ICMP Communication Analysis

Packets 3–6 contain two successful ICMP Echo Request/Reply exchanges involving Server02 and the external test address as observed at the guest interface.

### IPv4 Header Characteristics

All four ICMP packets contain the following IPv4 characteristics:

| Field | Observed Value |
|---|---|
| IP Version | IPv4 |
| Protocol | ICMP (1) |
| IPv4 Header Length | 20 bytes |
| IPv4 Total Length | 84 bytes |
| Observed IPv4 TTL | 64 |
| Captured Ethernet Frame Length | 98 bytes |

The ICMP message occupies 64 bytes, consisting of an 8-byte ICMP Echo header and 56 bytes of ICMP data.

All four captured IPv4 packets have an observed TTL of 64.

The observed TTL values do not independently establish the number of external router hops or the original TTL of a remote packet before processing by the virtual NAT environment.

### ICMP Header Analysis

| Packet | Source IPv4 | Destination IPv4 | ICMP Type | Code | Identifier | Sequence |
|---|---|---|---:|---:|---:|---:|
| 3 | 10.0.2.15 | 1.1.1.1 | 8 | 0 | 1893 | 1 |
| 4 | 1.1.1.1 | 10.0.2.15 | 0 | 0 | 1893 | 1 |
| 5 | 10.0.2.15 | 1.1.1.1 | 8 | 0 | 1893 | 2 |
| 6 | 1.1.1.1 | 10.0.2.15 | 0 | 0 | 1893 | 2 |

The ICMP identifier is 1893 in decimal, equivalent to 0x0765 in hexadecimal, when interpreted in network byte order.

ICMP Type 8 represents an Echo Request.

ICMP Type 0 represents an Echo Reply.

Both message types use Code 0 in the captured exchanges.

### ICMP Request-Reply Correlation

| Request Packet | Reply Packet | Identifier | Sequence | Response Interval |
|---|---|---:|---:|---:|
| 3 | 4 | 1893 | 1 | 34.512 milliseconds |
| 5 | 6 | 1893 | 2 | 44.450 milliseconds |

Each reply corresponds to its request through:

- Reversed source and destination IPv4 addresses.
- Matching ICMP identifiers.
- Matching ICMP sequence numbers.
- Matching ICMP data payloads within the corresponding request/reply pair.

Both captured Echo Requests received corresponding Echo Replies.

The two captured exchanges therefore show no unanswered ICMP Echo Requests within the saved success capture.

### ICMP Data Payload Analysis

| Packet Pair | Request Data Length | Reply Data Length | Payload Comparison |
|---|---:|---:|---|
| 3 and 4 | 56 bytes | 56 bytes | Identical within pair |
| 5 and 6 | 56 bytes | 56 bytes | Identical within pair |

The data payload differs between the first and second Echo Request exchanges.

Each Echo Reply returns the same 56-byte data payload as its corresponding Echo Request.

This provides additional evidence supporting request-reply correlation.

### Observed ICMP Response Timing

| Measurement | Interval |
|---|---:|
| First ICMP Exchange | 34.512 ms |
| Second ICMP Exchange | 44.450 ms |
| Mean Observed Response Interval | 39.481 ms |
| First to Last Captured Packet | 1051.651 ms |

The mean response interval is calculated from the two captured ICMP exchanges.

These values describe the saved guest-side packet capture.

They are not presented as general external network performance benchmarks or a replacement for the original ping command's complete statistics.

## Layer 2 and Layer 3 Address Analysis

A key finding in the repaired capture is the distinction between the Ethernet next-hop destination and the final IPv4 destination.

### Outbound ICMP Echo Requests

Packets 3 and 5 contain the following addresses:

| Layer | Source | Destination |
|---|---|---|
| Ethernet | 08:00:27:e1:e4:d6 | 52:54:00:12:35:00 |
| IPv4 | 10.0.2.15 | 1.1.1.1 |

The Ethernet destination is the NAT gateway's MAC address.

The IPv4 destination remains the external test destination, 1.1.1.1.

Server02 does not need to resolve the external destination's MAC address because the selected route identifies a next-hop gateway.

### Inbound ICMP Echo Replies

Packets 4 and 6 contain the following addresses:

| Layer | Source | Destination |
|---|---|---|
| Ethernet | 52:54:00:12:35:00 | 08:00:27:e1:e4:d6 |
| IPv4 | 1.1.1.1 | 10.0.2.15 |

The Ethernet source is the gateway's MAC address.

The IPv4 source is 1.1.1.1.

The Ethernet addresses describe communication across the local virtual network segment.

The IPv4 addresses describe the source and destination fields of the encapsulated IP packets as observed at the guest interface.

### Next-Hop Addressing Interpretation

The repaired capture demonstrates that:

- The documented routing decision identifies the next-hop gateway.
- ARP provides the gateway's hardware address.
- Outbound Ethernet frames use the gateway's MAC address.
- Outbound IPv4 packets retain the external destination address.
- Returning Ethernet frames use the gateway's MAC address as their source.
- Returning IPv4 packets contain the external address as their source.

This provides packet-level evidence of correct next-hop addressing within the guest's virtual network.

The capture does not independently establish every intermediate router, external link-layer address, or forwarding decision beyond the guest-side network segment.

## VirtualBox NAT Evidence Limitations

The documented environment uses VirtualBox NAT for external connectivity.

The successful capture shows guest-side communication from 10.0.2.15 toward 1.1.1.1 using the virtual gateway's Ethernet address.

The capture does not independently establish:

- The host workstation's external IPv4 address.
- The translated source IPv4 address used outside the guest network.
- The complete NAT translation state.
- The complete external routing path.
- The external destination's physical MAC address.
- The precise number of intermediate router hops.
- The exact forwarding, proxying, or other ICMP handling mechanism used by the virtual NAT implementation.

The evidence supports restored guest-side gateway selection and successful ICMP testing of the specified external address.

It is not presented as a capture of the entire external network path or a complete NAT translation analysis.

Independent verification of the host-side or external forwarding behavior would require additional evidence beyond the saved guest-side captures.

## Failure and Success Comparison

| Characteristic | Failure Condition | Repaired Condition |
|---|---|---|
| External Destination | 1.1.1.1 | 1.1.1.1 |
| Selected Interface | enp0s8 | enp0s3 |
| Source IPv4 Address | 192.168.50.20 | 10.0.2.15 |
| Source MAC Address | 08:00:27:d3:71:b3 | 08:00:27:e1:e4:d6 |
| Next-Hop Gateway | None specified | 10.0.2.2 |
| ARP Target | 1.1.1.1 | 10.0.2.2 |
| ARP Requests | 3 | 1 |
| ARP Replies | 0 | 1 |
| ICMP Echo Requests | 0 | 2 |
| ICMP Echo Replies | 0 | 2 |
| Captured Packets | 3 | 6 |
| Capture Duration | 2.044958 seconds | 1.051651 seconds |
| Original Ping Count | 3 | 2 |
| Documented Ping Packet Loss | 100% | 0% |
| External Connectivity Test | Failed | Successful |

The original failure capture demonstrates unsuccessful direct ARP resolution for the external destination.

The successful capture demonstrates gateway ARP resolution followed by successful ICMP communication.

The original ping tests used different packet counts before and after the repair.

The documented packet-loss percentages apply to their respective tests.

The capture durations are not direct measurements of the time required to repair the incident.

## Wireshark Display Filters

The following filters support analysis of the documented routing, ARP, and ICMP behavior.

### ARP Traffic

```wireshark
arp
```

### ARP Requests

```wireshark
arp.opcode == 1
```

### ARP Replies

```wireshark
arp.opcode == 2
```

### Incorrect Direct ARP Requests for the External Destination

```wireshark
arp.opcode == 1 && arp.dst.proto_ipv4 == 1.1.1.1
```

### Correct Gateway ARP Requests

```wireshark
arp.opcode == 1 && arp.dst.proto_ipv4 == 10.0.2.2
```

### Gateway ARP Replies

```wireshark
arp.opcode == 2 && arp.src.proto_ipv4 == 10.0.2.2
```

### Broadcast ARP Requests

```wireshark
arp.opcode == 1 && eth.dst == ff:ff:ff:ff:ff:ff
```

### Traffic Associated with the Private Interface MAC Address

```wireshark
eth.addr == 08:00:27:d3:71:b3
```

### Traffic Associated with the NAT Interface MAC Address

```wireshark
eth.addr == 08:00:27:e1:e4:d6
```

### Traffic Associated with the Gateway MAC Address

```wireshark
eth.addr == 52:54:00:12:35:00
```

### ICMP Traffic

```wireshark
icmp
```

### ICMP Traffic Associated with the External Destination

```wireshark
icmp && ip.addr == 1.1.1.1
```

### Outbound ICMP Echo Requests

```wireshark
icmp.type == 8 && ip.src == 10.0.2.15 && ip.dst == 1.1.1.1
```

### Inbound ICMP Echo Replies

```wireshark
icmp.type == 0 && ip.src == 1.1.1.1 && ip.dst == 10.0.2.15
```

### Outbound ICMP Traffic Using the Gateway MAC Address

```wireshark
icmp.type == 8 && eth.dst == 52:54:00:12:35:00 && ip.dst == 1.1.1.1
```

### Inbound ICMP Traffic Using the Gateway MAC Address

```wireshark
icmp.type == 0 && eth.src == 52:54:00:12:35:00 && ip.src == 1.1.1.1
```

### Specific ICMP Identifier

```wireshark
icmp.ident == 1893
```

### First ICMP Exchange

```wireshark
icmp.ident == 1893 && icmp.seq == 1
```

### Second ICMP Exchange

```wireshark
icmp.ident == 1893 && icmp.seq == 2
```

The identifier and sequence-number filters use the network-byte-order interpretation of the ICMP fields.

### Combined ARP and ICMP Traffic

```wireshark
arp || icmp
```

These filters are provided as supplementary analysis references.

Their inclusion does not imply that every filter was executed during the original guided exercise.

ARP protocol address fields should be used when filtering ARP messages by their sender or target IPv4 addresses.

The ip.addr field applies to IP packet dissection and does not directly substitute for ARP protocol address fields.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar routing and external connectivity incidents.

### Verify IP Configuration

Run on Server02:

```bash
ip -br addr show
```

This provides a concise view of interface addresses and reported interface states.

### Inspect Private Interface Configuration

```bash
ip addr show enp0s8
```

### Inspect NAT Interface Configuration

```bash
ip addr show enp0s3
```

### Inspect Interface State

```bash
ip link show
```

### Test Local Connectivity

```bash
ping -c 2 192.168.50.10
```

### Test External IPv4 Connectivity

```bash
ping -c 3 1.1.1.1
```

### Inspect IPv4 Routes

```bash
ip -4 route show
```

### Inspect the Destination-Specific Route

```bash
ip -4 route show exact 1.1.1.1/32
```

### Inspect the Selected External Route

```bash
ip route get 1.1.1.1
```

### Inspect the Selected Local Route

```bash
ip route get 192.168.50.10
```

### Inspect Default Routes

```bash
ip -4 route show default
```

### Inspect Routing Policy Rules

```bash
ip rule show
```

Routing policy rules may influence which routing table is consulted.

This command is useful when route selection cannot be explained by the expected main routing table.

### Inspect the NAT Gateway Neighbor Entry

```bash
ip neigh show 10.0.2.2 dev enp0s3
```

### Inspect the Private Interface Neighbor Table

```bash
ip neigh show dev enp0s8
```

### Capture Traffic on the Private Interface

```bash
sudo tcpdump -i enp0s8 -nn -e 'arp or icmp'
```

### Capture Traffic on the NAT Interface

```bash
sudo tcpdump -i enp0s3 -nn -e 'arp or icmp'
```

The -e option includes link-layer header information in tcpdump's displayed output.

Capturing on the appropriate interface helps correlate route selection with actual packet transmission.

### Monitor Active Route Changes

```bash
ip monitor route
```

This command can assist with investigating unexpected routing changes.

### Inspect Persistent Netplan Configuration

```bash
sudo netplan get
```

Persistent network configuration should be reviewed when an incorrect route returns after reboot or network configuration changes.

Netplan is one potential source of persistent configuration in the documented Ubuntu environment.

Other network-management processes or administrative scripts may also introduce routes.

The command may display sensitive network configuration information and should be reviewed before its output is published.

These commands are provided as supplementary troubleshooting references.

Commands not explicitly identified in the original investigation are not represented as actions performed during the guided exercise.

## Verification Summary

| Verification Item | Result |
|---|---|
| Original External Connectivity Failure | Documented |
| Destination Host Unreachable | Documented |
| Original Ping Packet Loss | Documented as 100% |
| Local Connectivity to Server01 | Documented as operational |
| Both Network Interfaces | Documented as operational |
| Incorrect Route Selection | Documented |
| Incorrect Destination-Specific Route | Identified in original investigation |
| Three Broadcast ARP Requests for 1.1.1.1 | Verified |
| Absence of ARP Replies in Failure Capture | Verified |
| Absence of ICMP Traffic in Failure Capture | Verified |
| Incorrect Host Route Removal | Documented as completed |
| Correct Gateway Route Selection | Documented |
| Gateway ARP Request and Reply | Verified |
| Gateway IPv4-to-MAC Association | Verified |
| Captured ARP Frame Lengths | Verified |
| Gateway ARP Reply Trailing Bytes | Verified |
| Exact Origin of Trailing Bytes | Not independently established |
| Correct Outbound Ethernet Destination | Verified |
| Correct External IPv4 Destination | Verified |
| Two ICMP Echo Request/Reply Pairs | Verified |
| ICMP Identifier and Sequence Correlation | Verified |
| Matching ICMP Data Within Each Pair | Verified |
| Repaired Ping Packet Loss | Documented as 0% |
| Complete External Forwarding Path | Not independently established |
| NAT Translation Details | Not independently established |
| Route Persistence Across Reboot | Not independently established |

The combined host-level diagnostics and packet-level evidence establish that the original routing failure was resolved for the tested destination.

## Supplementary Security Considerations

### Confidentiality

The captures expose private lab IPv4 addresses, virtual network adapter MAC addresses, gateway addressing information, and the external test destination.

ARP messages expose local IPv4-to-MAC address associations.

ICMP Echo messages expose endpoint information, identifiers, sequence numbers, and unencrypted Echo data.

No credentials or sensitive application payloads were identified within the decoded ARP and ICMP fields.

Private lab addresses and virtual MAC addresses do not automatically constitute high-risk confidential information.

Their publication suitability depends on the surrounding environment and associated information.

The original captures and associated screenshots remain subject to publication suitability review.

### Integrity

An incorrect destination-specific route can alter the intended forwarding path.

Unauthorized routing changes could potentially redirect or disrupt network communication.

Traditional ARP does not provide cryptographic authentication of IPv4-to-MAC address associations.

However, this exercise documents a controlled routing misconfiguration rather than an established malicious routing manipulation or ARP poisoning event.

The original packet captures are retained unchanged to preserve evidence integrity.

### Availability

The incorrect host route prevented successful communication with the tested external destination.

Local communication remained operational.

This represents a controlled destination-specific availability failure rather than a complete network outage.

Removing the incorrect route restored the intended gateway path and successful ICMP testing.

### Configuration Persistence

Removing an active route does not independently establish that the underlying persistent configuration has been corrected.

If an incorrect route is defined in persistent configuration or introduced by an automated network-management process, it may return after a reboot or configuration reload.

The original exercise verified the active routing repair.

Persistent configuration review and reboot verification are supplementary recommendations rather than documented actions performed during this exercise.

### Recommended Improvements

In managed environments:

- Monitor unexpected changes to routing configurations.
- Verify the selected route for affected destinations before modifying network settings.
- Restrict administrative access to routing configuration.
- Maintain documented baseline routing configurations.
- Investigate persistent configuration when incorrect routes repeatedly return.
- Correlate routing decisions with ARP and Ethernet addressing.
- Avoid unnecessary changes to otherwise operational interfaces.
- Verify local and external connectivity separately.
- Test affected application services when appropriate.
- Preserve original packet evidence when preparing sanitized publication copies.

These recommendations are supplementary security considerations rather than additional corrective actions performed during the original exercise.

## Key Troubleshooting Findings

- Successful local connectivity does not guarantee external connectivity.
- Destination-specific routing failures can occur while network interfaces remain operational.
- The ip route get command identifies the selected path for a specific destination.
- A matching /32 host route is more specific than a default route within the applicable routing table.
- Routing policy rules can influence which routing table is consulted.
- An incorrect on-link route can cause ARP requests for an external destination.
- ARP requests reveal the address the host is attempting to resolve at Layer 2.
- Unanswered ARP requests alone do not establish the complete underlying routing configuration.
- Remote destinations reached through a gateway require a usable next-hop hardware address.
- Ethernet destination addresses and IPv4 destination addresses serve different purposes.
- The local Ethernet destination can be the gateway while the IPv4 destination remains the remote host.
- Captured frame lengths do not independently establish the presence of an Ethernet FCS.
- ICMP identifiers, sequence numbers, and payloads support request-reply correlation.
- Guest-side NAT captures do not independently expose the complete external forwarding path.
- Successful connectivity testing of a literal IPv4 address does not independently verify DNS functionality.
- Active routing changes do not necessarily persist across reboot.
- Post-resolution verification should repeat the affected connectivity test and inspect the corrected route.
- Packet-level observations should be correlated with host-level diagnostics before establishing root cause.

## Skills Demonstrated

- Structured network troubleshooting.
- Linux network interface diagnostics.
- IPv4 routing-table analysis.
- Destination-specific route inspection.
- Host-route and longest-prefix matching interpretation.
- Local versus external connectivity isolation.
- Incorrect routing-path identification.
- Linux route modification.
- Next-hop gateway resolution.
- ARP request and reply analysis.
- Ethernet header and frame-length interpretation.
- Layer 2 and Layer 3 address correlation.
- ICMP Echo Request/Reply analysis.
- ICMP identifier and sequence-number correlation.
- ICMP payload comparison.
- VirtualBox NAT networking interpretation.
- tcpdump packet capture.
- Wireshark packet analysis.
- Host-level and packet-level evidence correlation.
- Evidence-based root-cause identification.
- Post-resolution connectivity verification.
- Routing configuration security considerations.
- Technical incident documentation.

## Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #16 | Routing Path Failure Linux Evidence |
| Screenshot #17 | Routing Path Repair and Connectivity Verification |
| Screenshot #18 | Incorrect Route ARP Packet Analysis (Linux + Wireshark) |
| Screenshot #19 | Correct Gateway & ICMP Path Verification (Linux + Wireshark) |
| Scenario_06_Routing_Path_Failure.pcap | Three unanswered broadcast ARP requests directly targeting 1.1.1.1 |
| Scenario_06_Routing_Path_Success.pcap | Gateway ARP resolution followed by two successful ICMP exchanges involving the external test address |

The screenshot descriptions and numbering follow the original incident documentation.

Both failure and success PCAP files are available for supplementary analysis.

Detailed packet timings, ICMP fields, and trailing-byte observations are derived from the saved PCAPs and are not attributed to individual screenshots without separate visual verification.

Screenshot review and PCAP publication remain deferred.

## Final Status

The guided troubleshooting exercise was completed successfully.

An incorrect destination-specific on-link host route was identified as the underlying cause of the external connectivity failure.

Removing the incorrect route restored gateway selection through enp0s3.

Supplementary packet analysis confirmed three unanswered ARP requests directly targeting 1.1.1.1 during the failure condition.

The repaired capture confirmed successful gateway ARP resolution and two successful ICMP Echo Request/Reply exchanges involving the external test address.

The incident demonstrates the importance of inspecting destination-specific route selection, distinguishing Layer 2 next-hop addressing from Layer 3 destination addressing, and correlating Linux routing diagnostics with packet-level evidence.

## Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
