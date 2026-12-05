
# INC-005 — Host Reachability / ARP Resolution Failure

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC-005 |
| Incident Category | Network Connectivity and Neighbor Resolution |
| Exercise Type | Guided Troubleshooting |
| Environment | Ubuntu Server / Oracle VirtualBox |
| Affected Host | Ubuntu-Server02 |
| Affected Interface | enp0s8 |
| Protocols | ARP, IPv4, ICMP |
| Tools | Linux CLI, iproute2, ping, tcpdump, Wireshark |
| Status | Resolved — Controlled Lab Completed |

## Reported Issue

Server01 could no longer communicate with Server02 at 192.168.50.20.

ICMP connectivity tests failed, and services hosted on Server02 appeared unreachable.

The objective was to distinguish a routing problem from a local neighbor-resolution failure, identify the underlying interface-related cause, and verify restored connectivity through Linux diagnostics and packet analysis.

## Lab Environment

| Component | Configuration |
|---|---|
| Source Host | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Source MAC Address | 08:00:27:5f:d0:27 |
| Destination Host | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Destination MAC Address | 08:00:27:d3:71:b3 |
| Private Network | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| Network Type | VirtualBox Host-Only Network |
| Neighbor Resolution Protocol | ARP |
| Connectivity Test Protocol | ICMP |

Both hosts reside on the same private IPv4 subnet.

Under the documented direct-route configuration, communication between these hosts does not require forwarding through a default gateway.

Normal unicast IPv4 communication over the local Ethernet network requires the appropriate destination MAC address. When a usable neighbor mapping is unavailable, ARP provides the required IPv4-to-MAC address resolution.

## Initial Symptoms

- Server01 could not successfully ping Server02.
- Linux reported Destination Host Unreachable.
- The connectivity test reported 100% packet loss.
- Route selection continued to identify enp0s8 as the correct outgoing interface.
- The neighbor entry for 192.168.50.20 was marked FAILED.
- Repeated ARP requests received no corresponding ARP reply.
- No ICMP packets were present in the saved failure capture.

These symptoms indicated that the presence of a valid route did not guarantee successful local network communication.

## Investigation

### 1. Establish the Connectivity Failure

The original investigation began by testing connectivity from Server01 to Server02.

The affected destination was:

```text
192.168.50.20
```

A command corresponding to the documented connectivity test is:

```bash
ping 192.168.50.20
```

The original incident documentation recorded:

```text
Destination Host Unreachable
```

The connectivity test reported 100% packet loss.

The exact ping packet-count option is not specified in the original incident record.

For similar incidents, IP address and interface configuration should also be verified before proceeding with higher-layer diagnostics.

### 2. Verify Route Selection

The selected route was inspected on Server01 using:

```bash
ip route get 192.168.50.20
```

The command continued to identify a valid direct route through enp0s8.

The destination was on the same private IPv4 subnet as Server01.

This established that the documented route selection was appropriate for the destination.

However, route selection alone did not establish that Server02 was operational or that its MAC address could be resolved.

### 3. Inspect the Neighbor Table

The neighbor entry associated with Server02 was inspected using:

```bash
ip neigh show 192.168.50.20
```

The documented neighbor state was:

```text
FAILED
```

The FAILED state indicated that Linux had been unable to complete the required neighbor-resolution or reachability process for the destination.

Combined with the valid direct route and unsuccessful connectivity test, this shifted the investigation toward local neighbor resolution.

The neighbor state alone did not establish the specific reason that ARP communication was failing.

### 4. Capture ARP and ICMP Traffic

ARP and ICMP traffic was captured on Server01 using tcpdump and analyzed in Wireshark.

The original guided documentation recorded three broadcast ARP requests asking:

```text
Who has 192.168.50.20? Tell 192.168.50.10
```

No corresponding ARP reply was observed.

The failure capture contained no ICMP packets.

These observations established that Server01 was attempting to resolve the destination MAC address but was unable to complete ARP resolution within the captured interval.

Without a usable neighbor mapping, Server01 could not transmit the intended unicast ICMP Echo Requests to Server02 through normal Ethernet delivery.

### 5. Inspect the Destination Interface

The network interface configuration on Server02 was investigated.

The affected private network interface was:

```text
enp0s8
```

The original incident documentation identified this interface as down.

This provided the host-level evidence necessary to establish the underlying cause of the unanswered ARP requests.

The absence of ARP replies alone would not have been sufficient to prove that the destination interface was down.

Other conditions, including an incorrect virtual network attachment, disconnected link, or unavailable destination host, could produce similar packet-level symptoms.

## Root Cause

Server02's private network interface, enp0s8, was down.

As a result, Server01 could not successfully resolve 192.168.50.20 to Server02's MAC address through ARP.

The source host retained an appropriate direct route to the destination, but the destination interface was unavailable for normal communication.

The root cause was established through the combination of:

- Failed ICMP connectivity testing.
- A valid direct route through enp0s8.
- A FAILED neighbor-table entry.
- Repeated unanswered ARP requests.
- Identification of the down interface on Server02.
- Successful ARP and ICMP communication after restoring the interface.

The failure was therefore associated with destination interface availability and local neighbor resolution rather than an incorrect route on Server01.

## Resolution

Server02's private network interface was restored using:

```bash
sudo ip link set enp0s8 up
```

This command administratively enabled the affected interface.

The original incident documentation recorded that enp0s8 returned to the UP state with the expected IPv4 address:

```text
192.168.50.20/24
```

Administrative interface state and operational link state are related but distinct.

Administratively enabling an interface does not independently guarantee operational link connectivity or successful IP communication.

The subsequent ARP and ICMP verification provided additional evidence that communication had actually been restored.

No route modification, static ARP entry, or firewall change is documented as part of the corrective action.

## Post-Resolution Verification

Connectivity testing was repeated after restoring Server02's private network interface.

The original guided documentation recorded:

- Successful ARP resolution.
- Server02 responding with its MAC address.
- Successful ICMP Echo Request and Echo Reply communication.
- Restored ping connectivity between Server01 and Server02.

Server02's documented MAC address was:

```text
08:00:27:d3:71:b3
```

A second packet capture was collected to verify the repaired condition.

The successful capture confirms the initial ARP exchange, two successful ICMP Echo Request/Reply pairs, and an additional reverse-direction ARP exchange.

The combined interface-state diagnostics and packet evidence establish that local IPv4 connectivity was restored.

The successful ping verification does not independently establish the availability of every application service hosted on Server02.

## Supplementary PCAP Analysis

Both saved captures were independently decoded during portfolio documentation.

This supplementary analysis expands upon the original guided troubleshooting observations without representing additional troubleshooting actions as having been performed during the original exercise.

### Capture Inventory

| Capture Filename | Condition | Packets | Duration |
|---|---|---:|---:|
| Scenario_05_Host_Reachability_Failure.pcap | Destination interface down | 3 | 2.087242 seconds |
| Scenario_05_Host_Reachability_Success.pcap | Destination interface restored | 8 | 5.277398 seconds |
| Total | — | 11 | — |

Both captures use Ethernet framing.

The failed capture contains only ARP traffic.

The successful capture contains ARP and IPv4 ICMP traffic.

The interface conditions associated with each capture are established by the original incident documentation.

## Failed Reachability Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Source MAC Address | 08:00:27:5f:d0:27 |
| Requested IPv4 Address | 192.168.50.20 |
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| ARP Target Hardware Address | 00:00:00:00:00:00 |
| Captured Packets | 3 |
| ARP Requests | 3 |
| ARP Replies | 0 |
| ICMP Packets | 0 |
| Capture Duration | 2.087242 seconds |

### Packet Sequence

Times are relative to the first captured packet.

| Packet | Relative Time (s) | Protocol | Frame Length | Observed Behavior |
|---|---:|---|---:|---|
| 1 | 0.000000 | ARP | 42 bytes | Initial broadcast ARP request |
| 2 | 1.064326 | ARP | 42 bytes | Repeated broadcast ARP request |
| 3 | 2.087242 | ARP | 42 bytes | Repeated broadcast ARP request |

All three packets request the MAC address associated with 192.168.50.20.

No corresponding ARP reply is present in the saved capture.

Each captured frame consists of a 14-byte Ethernet header and a 28-byte ARP message.

Ethernet padding and the frame check sequence are not present in these captured request records.

The captured frame lengths represent the bytes recorded by the capture mechanism rather than the complete physical-layer transmission size.

### Ethernet Header Analysis

All three failed ARP requests contain the following Ethernet header characteristics:

| Field | Observed Value |
|---|---|
| Source MAC Address | 08:00:27:5f:d0:27 |
| Destination MAC Address | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| Encapsulated Protocol | ARP |

The Ethernet destination address is the broadcast MAC address.

This allows the request to be distributed within the local Layer 2 broadcast domain.

### ARP Header Analysis

All three ARP requests contain the following fields:

| ARP Field | Observed Value |
|---|---|
| Hardware Type | Ethernet (1) |
| Protocol Type | IPv4 (0x0800) |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| Operation | Request (1) |
| Sender Hardware Address | 08:00:27:5f:d0:27 |
| Sender Protocol Address | 192.168.50.10 |
| Target Hardware Address | 00:00:00:00:00:00 |
| Target Protocol Address | 192.168.50.20 |

The ARP target hardware address is all zeros in these requests.

This is consistent with Server01 attempting to obtain the destination hardware address.

The ARP target hardware address and Ethernet destination address are separate fields.

The Ethernet destination is broadcast, while the ARP target hardware address is unspecified in these requests.

### Observed ARP Retry Intervals

| Request Pair | Observed Interval |
|---|---:|
| Packet 1 → Packet 2 | 1.064326 seconds |
| Packet 2 → Packet 3 | 1.022916 seconds |

The repeated requests are consistent with unsuccessful neighbor-resolution attempts.

These intervals describe the timing observed in the saved capture.

They are not presented as universal ARP retry intervals or definitive measurements of Linux neighbor-discovery configuration parameters.

### Failure Interpretation

The failed capture establishes that:

- Server01 transmitted three broadcast ARP requests.
- Each request targeted 192.168.50.20.
- No ARP reply was captured.
- No ICMP Echo Request or Echo Reply was captured.

The original Linux diagnostics additionally recorded a FAILED neighbor entry and Destination Host Unreachable.

A valid direct route identifies the appropriate outgoing network path, but successful Ethernet delivery still depends on resolving the required next-hop hardware address.

The absence of ICMP traffic is consistent with the intended IPv4 packets being unable to proceed through normal unicast Ethernet transmission because neighbor resolution failed.

The PCAP does not independently establish the complete internal handling of queued packets by the Linux networking stack.

The documented Destination Host Unreachable message is host-level evidence and is not represented as an ICMP Destination Unreachable packet observed in the saved capture.

The destination interface state was established through the original Server02 investigation rather than inferred solely from unanswered ARP requests.

## Successful Reachability Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Server01 IPv4 Address | 192.168.50.10 |
| Server01 MAC Address | 08:00:27:5f:d0:27 |
| Server02 IPv4 Address | 192.168.50.20 |
| Server02 MAC Address | 08:00:27:d3:71:b3 |
| Captured Packets | 8 |
| ARP Requests | 2 |
| ARP Replies | 2 |
| ICMP Echo Requests | 2 |
| ICMP Echo Replies | 2 |
| Capture Duration | 5.277398 seconds |

### Packet Classification

| Packet Category | Count |
|---|---:|
| Broadcast ARP Request | 1 |
| Unicast ARP Request | 1 |
| Unicast ARP Replies | 2 |
| ICMP Echo Requests | 2 |
| ICMP Echo Replies | 2 |
| Total | 8 |

The successful capture contains both the initial ARP resolution exchange and a later reverse-direction unicast ARP exchange.

### Traffic Direction

| Direction | Packets |
|---|---:|
| Server01-originated | 4 |
| Server02-originated | 4 |
| Total | 8 |

Server01-originated traffic includes the initial broadcast ARP request.

### Complete Packet Sequence

Times are relative to the first captured packet.

| Packet | Relative Time (s) | Direction | Protocol | Frame Length | Observed Behavior |
|---|---:|---|---|---:|---|
| 1 | 0.000000 | Server01 → Broadcast | ARP | 42 bytes | Resolve Server02 MAC address |
| 2 | 0.000363 | Server02 → Server01 | ARP | 60 bytes | Server02 ARP reply |
| 3 | 0.000368 | Server01 → Server02 | ICMP | 98 bytes | Echo Request, sequence 1 |
| 4 | 0.000554 | Server02 → Server01 | ICMP | 98 bytes | Echo Reply, sequence 1 |
| 5 | 1.003078 | Server01 → Server02 | ICMP | 98 bytes | Echo Request, sequence 2 |
| 6 | 1.003480 | Server02 → Server01 | ICMP | 98 bytes | Echo Reply, sequence 2 |
| 7 | 5.277387 | Server02 → Server01 | ARP | 60 bytes | Reverse-direction unicast ARP request |
| 8 | 5.277398 | Server01 → Server02 | ARP | 42 bytes | Server01 ARP reply |

The packet sequence demonstrates successful local address resolution followed by successful IPv4 ICMP communication.

The additional ARP exchange confirms that Server02 also initiated an ARP request toward Server01 later in the capture.

### ARP Frame Length and Padding

| Packets | Ethernet Header | ARP Message | Captured Padding | Total Frame Length |
|---|---:|---:|---:|---:|
| 1, 8 | 14 bytes | 28 bytes | 0 bytes | 42 bytes |
| 2, 7 | 14 bytes | 28 bytes | 18 bytes | 60 bytes |

Packets 2 and 7 contain 18 bytes of zero-valued Ethernet padding following the ARP message.

The padding is consistent with the minimum Ethernet frame length of 60 bytes excluding the 4-byte frame check sequence.

Packets 1 and 8 do not contain this padding in their captured records.

The difference in captured frame lengths does not indicate a difference in the length of the ARP protocol message.

The capture does not independently establish precisely where padding was added or omitted along the virtual networking and capture path.

### Initial ARP Request

Packet 1 contains a broadcast ARP request from Server01.

| Field | Observed Value |
|---|---|
| Ethernet Source | 08:00:27:5f:d0:27 |
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| ARP Operation | Request (1) |
| Sender MAC | 08:00:27:5f:d0:27 |
| Sender IPv4 | 192.168.50.10 |
| Target MAC | 00:00:00:00:00:00 |
| Target IPv4 | 192.168.50.20 |

The request has the same relevant address-resolution fields as the requests observed in the failure capture.

The difference is that Server02 responds after its private network interface has been restored.

### Initial ARP Reply

Packet 2 contains the corresponding ARP reply from Server02.

| Field | Observed Value |
|---|---|
| Ethernet Source | 08:00:27:d3:71:b3 |
| Ethernet Destination | 08:00:27:5f:d0:27 |
| EtherType | 0x0806 |
| ARP Operation | Reply (2) |
| Sender MAC | 08:00:27:d3:71:b3 |
| Sender IPv4 | 192.168.50.20 |
| Target MAC | 08:00:27:5f:d0:27 |
| Target IPv4 | 192.168.50.10 |

The ARP reply associates Server02's IPv4 address with its MAC address:

```text
192.168.50.20 → 08:00:27:d3:71:b3
```

The subsequent ICMP Echo Request uses Server02's MAC address as its Ethernet destination.

This demonstrates that the corresponding hardware address was used for the following IPv4 communication.

The capture does not independently expose every internal neighbor-table state transition.

### Initial ARP Response Timing

| Measurement | Interval |
|---|---:|
| ARP Request to ARP Reply | 363 microseconds |
| ARP Reply to First ICMP Echo Request | 5 microseconds |

The first ICMP Echo Request follows the successful ARP reply almost immediately within the saved capture.

These observations demonstrate the relationship between successful neighbor resolution and subsequent IPv4 packet transmission.

The timing values are capture-observed intervals rather than isolated measurements of host processing time.

## ICMP Communication Analysis

Packets 3–6 contain two successful ICMP Echo Request/Reply exchanges.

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

The observed IPv4 TTL values are consistent with local communication between the two lab hosts.

TTL alone is not sufficient to establish the complete network path or original sender configuration.

### ICMP Header Analysis

| Packet | Source | Destination | ICMP Type | Code | Identifier | Sequence |
|---|---|---|---:|---:|---:|---:|
| 3 | 192.168.50.10 | 192.168.50.20 | 8 | 0 | 1961 | 1 |
| 4 | 192.168.50.20 | 192.168.50.10 | 0 | 0 | 1961 | 1 |
| 5 | 192.168.50.10 | 192.168.50.20 | 8 | 0 | 1961 | 2 |
| 6 | 192.168.50.20 | 192.168.50.10 | 0 | 0 | 1961 | 2 |

The ICMP identifier is 1961 in decimal, equivalent to 0x07a9 in hexadecimal, when interpreted in network byte order.

ICMP Type 8 represents an Echo Request.

ICMP Type 0 represents an Echo Reply.

Both message types use Code 0 in the captured exchanges.

### ICMP Request-Reply Correlation

| Request Packet | Reply Packet | Identifier | Sequence | Response Interval |
|---|---:|---:|---:|---:|
| 3 | 4 | 1961 | 1 | 186 microseconds |
| 5 | 6 | 1961 | 2 | 402 microseconds |

Each reply corresponds to its request through:

- Reversed source and destination IPv4 addresses.
- Matching ICMP identifiers.
- Matching ICMP sequence numbers.
- Matching ICMP data payloads within the corresponding request/reply pair.

Both captured Echo Requests received corresponding Echo Replies.

The two captured exchanges therefore show no unanswered ICMP Echo Requests within the saved success capture.

The observed intervals are not presented as universal network latency benchmarks or a replacement for the original ping command's complete statistics.

### ICMP Data Payload Analysis

| Packet Pair | Request Data Length | Reply Data Length | Payload Comparison |
|---|---:|---:|---|
| 3 and 4 | 56 bytes | 56 bytes | Identical within pair |
| 5 and 6 | 56 bytes | 56 bytes | Identical within pair |

The data payload differs between the first and second Echo Request exchanges.

However, each Echo Reply returns the same 56-byte data payload as its corresponding Echo Request.

This provides additional evidence supporting request-reply correlation.

### Ethernet Address Usage

The successful ICMP Echo Requests use:

```text
Ethernet source:      08:00:27:5f:d0:27
Ethernet destination: 08:00:27:d3:71:b3
```

The corresponding Echo Replies use:

```text
Ethernet source:      08:00:27:d3:71:b3
Ethernet destination: 08:00:27:5f:d0:27
```

The IPv4 source and destination addresses also reverse between requests and replies.

These observations confirm bidirectional Ethernet and IPv4 communication between the two hosts.

## Additional Reverse-Direction ARP Exchange

Supplementary analysis identified an additional ARP request and reply after the two successful ICMP exchanges.

This exchange was not explicitly detailed in the original guided incident narrative.

The term reverse-direction refers to the opposite direction of the ARP request relative to the initial exchange.

Both packets use standard ARP operations, not the separate Reverse Address Resolution Protocol (RARP).

### Reverse-Direction ARP Request

Packet 7 contains an ARP request originating from Server02.

| Field | Observed Value |
|---|---|
| Relative Time | 5.277387 seconds |
| Ethernet Source | 08:00:27:d3:71:b3 |
| Ethernet Destination | 08:00:27:5f:d0:27 |
| ARP Operation | Request (1) |
| Sender MAC | 08:00:27:d3:71:b3 |
| Sender IPv4 | 192.168.50.20 |
| Target MAC | 00:00:00:00:00:00 |
| Target IPv4 | 192.168.50.10 |

Unlike the initial ARP request, this request is transmitted using a unicast Ethernet destination.

The Ethernet destination identifies Server01's MAC address, even though the ARP target hardware address field contains all zeros.

These fields serve different purposes and do not need to contain identical values.

### Reverse-Direction ARP Reply

Packet 8 contains the corresponding ARP reply from Server01.

| Field | Observed Value |
|---|---|
| Relative Time | 5.277398 seconds |
| Ethernet Source | 08:00:27:5f:d0:27 |
| Ethernet Destination | 08:00:27:d3:71:b3 |
| ARP Operation | Reply (2) |
| Sender MAC | 08:00:27:5f:d0:27 |
| Sender IPv4 | 192.168.50.10 |
| Target MAC | 08:00:27:d3:71:b3 |
| Target IPv4 | 192.168.50.20 |

The reply advertises the IPv4-to-MAC association for Server01:

```text
192.168.50.10 → 08:00:27:5f:d0:27
```

This association is consistent with the documented lab configuration and the preceding ICMP communication.

### Reverse-Direction ARP Timing

| Measurement | Interval |
|---|---:|
| Final ICMP Echo Reply to Reverse-Direction ARP Request | 4.273907 seconds |
| Reverse-Direction ARP Request to ARP Reply | 11 microseconds |

### Reverse-Direction ARP Interpretation

The unicast ARP request is consistent with neighbor reachability verification behavior.

Linux can use unicast ARP probes when it already has hardware-address information associated with a neighbor.

However, the capture does not independently establish:

- The exact neighbor-table state before the request.
- The specific kernel timer that triggered the request.
- The complete neighbor-state transition sequence.
- Whether a particular neighbor-discovery parameter determined the observed timing.

The additional exchange provides further evidence of successful bidirectional ARP communication after the repair.

No evidence establishes that this exchange represents a separate reachability failure or an ARP spoofing event.

## Failure and Success Comparison

| Characteristic | Failure Capture | Success Capture |
|---|---|---|
| Server02 Interface | Documented as down | Documented as restored |
| Source Route Selection | Valid direct route | Local communication restored |
| Captured Packets | 3 | 8 |
| Broadcast ARP Requests | 3 | 1 |
| Unicast ARP Requests | 0 | 1 |
| ARP Replies | 0 | 2 |
| ICMP Echo Requests | 0 | 2 |
| ICMP Echo Replies | 0 | 2 |
| Neighbor Resolution | Failed | Successful |
| Local IPv4 Connectivity | Failed | Restored |
| Capture Duration | 2.087242 seconds | 5.277398 seconds |

The failed capture demonstrates repeated unsuccessful ARP resolution.

The successful capture demonstrates completed ARP exchanges and bidirectional ICMP communication following the documented interface restoration.

The longer successful capture duration includes an additional ARP exchange after the ICMP traffic.

The capture durations are not direct measurements of the time required to repair the incident.

## Wireshark Display Filters

The following filters support analysis of the documented ARP and ICMP behavior.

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

### ARP Requests for Server02

```wireshark
arp.opcode == 1 && arp.dst.proto_ipv4 == 192.168.50.20
```

### ARP Replies from Server02

```wireshark
arp.opcode == 2 && arp.src.proto_ipv4 == 192.168.50.20
```

### Broadcast ARP Requests

```wireshark
arp.opcode == 1 && eth.dst == ff:ff:ff:ff:ff:ff
```

### Reverse-Direction Unicast ARP Request

```wireshark
arp.opcode == 1 && arp.src.proto_ipv4 == 192.168.50.20 && arp.dst.proto_ipv4 == 192.168.50.10 && eth.dst == 08:00:27:5f:d0:27
```

### ARP Requests with an Unspecified Target Hardware Address

```wireshark
arp.opcode == 1 && arp.dst.hw_mac == 00:00:00:00:00:00
```

### ICMP Traffic

```wireshark
icmp
```

### ICMP Echo Requests

```wireshark
icmp.type == 8
```

### ICMP Echo Replies

```wireshark
icmp.type == 0
```

### ICMP Traffic Between Both Servers

```wireshark
icmp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

### Specific ICMP Identifier

```wireshark
icmp.ident == 1961
```

### First ICMP Exchange

```wireshark
icmp.ident == 1961 && icmp.seq == 1
```

### Second ICMP Exchange

```wireshark
icmp.ident == 1961 && icmp.seq == 2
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

The following commands provide additional diagnostic options for similar local reachability incidents.

### Verify IP Configuration

Run on both servers:

```bash
ip addr show enp0s8
```

### Inspect Interface State

Run on both servers:

```bash
ip link show enp0s8
```

This command helps distinguish administrative interface state from available operational link-state indicators.

### Test Local IPv4 Connectivity

Run on Server01:

```bash
ping -c 3 192.168.50.20
```

### Verify Route Selection

Run on Server01:

```bash
ip route get 192.168.50.20
```

### Inspect the Destination Neighbor Entry

Run on Server01:

```bash
ip neigh show 192.168.50.20
```

### Inspect Neighbors Associated with the Private Interface

```bash
ip neigh show dev enp0s8
```

### Monitor Neighbor-State Changes

```bash
ip monitor neigh
```

### Capture ARP and ICMP Traffic

Run on the appropriate lab endpoint:

```bash
sudo tcpdump -i enp0s8 -nn -e 'arp or icmp'
```

The -e option includes link-layer header information in tcpdump's displayed output.

### Inspect Interface Statistics

```bash
ip -s link show enp0s8
```

These commands are provided as supplementary troubleshooting references.

Commands not explicitly identified in the original investigation are not represented as actions performed during the guided exercise.

## Verification Summary

| Verification Item | Result |
|---|---|
| Original Connectivity Failure | Documented |
| Destination Host Unreachable | Documented |
| Original Ping Packet Loss | Documented as 100% |
| Direct Route Selection | Documented as valid |
| FAILED Neighbor Entry | Documented |
| Three Broadcast ARP Requests | Verified |
| Absence of ARP Replies in Failure Capture | Verified |
| Absence of ICMP Traffic in Failure Capture | Verified |
| Destination Interface Down | Identified in original investigation |
| Interface Restoration | Documented as completed |
| Expected Destination IPv4 Address | Documented as present after repair |
| Initial ARP Request/Reply Exchange | Verified |
| Destination MAC Address | Verified |
| ARP Frame Lengths and Padding | Verified |
| Two ICMP Echo Request/Reply Pairs | Verified |
| ICMP Identifier and Sequence Correlation | Verified |
| Matching ICMP Data Within Each Pair | Verified |
| Reverse-Direction Unicast ARP Exchange | Verified |
| Bidirectional Local IPv4 Communication | Verified |
| Application Service Availability | Not independently established |

The combined host-level diagnostics and packet-level evidence establish that the original local reachability failure was resolved.

## Supplementary Security Considerations

### Confidentiality

ARP communication exposes local IPv4-to-MAC address associations.

The captured ICMP messages also expose network endpoint information, identifiers, sequence numbers, and unencrypted Echo data.

The decoded captures contain private lab IPv4 addresses, virtual network adapter MAC addresses, and ordinary ICMP test data.

No credentials or sensitive application payloads were identified within the decoded ARP and ICMP fields.

Private lab addresses and virtual MAC addresses do not automatically constitute high-risk confidential information.

Their publication suitability depends on the surrounding environment and associated information.

The original packet captures and associated screenshots remain subject to publication suitability review.

### Integrity

Traditional ARP does not provide cryptographic authentication of IPv4-to-MAC address associations.

In an untrusted Layer 2 environment, forged ARP messages could potentially manipulate neighbor information and redirect or disrupt communication.

The captured ARP exchanges are consistent with the documented lab endpoint addresses.

No observed ARP spoofing or poisoning event was established during this exercise.

The original packet captures are retained unchanged to preserve evidence integrity.

### Availability

The unavailable destination interface prevented successful neighbor resolution and local IPv4 communication.

This represents a controlled availability failure affecting access to Server02 through its private network interface.

Restoring the interface resolved the documented connectivity problem.

The exercise does not establish that every other interface or service on Server02 was unavailable during the failure.

### Recommended Improvements

In managed environments:

- Monitor network interface availability and operational state.
- Investigate failed neighbor entries before unnecessarily modifying valid routes.
- Verify virtual network attachments when troubleshooting virtual machines.
- Correlate ARP behavior with host-level interface diagnostics.
- Monitor unexpected changes in IPv4-to-MAC address associations.
- Use appropriate Layer 2 protections where supported by the network infrastructure.
- Verify restored application connectivity when an incident affects application services.
- Preserve original packet evidence when preparing sanitized publication copies.

These recommendations are supplementary security considerations rather than additional corrective actions performed during the original exercise.

## Key Troubleshooting Findings

- A valid IP route does not guarantee destination reachability.
- Same-subnet IPv4 communication over Ethernet normally requires a usable neighbor mapping.
- A FAILED neighbor entry can identify a problem beyond route selection.
- Repeated unanswered ARP requests indicate unsuccessful local address resolution within the observed interval.
- Unanswered ARP requests alone do not establish the underlying cause.
- Destination interface state must be verified independently.
- Administrative interface state and operational connectivity are distinct.
- The Ethernet destination address and ARP target hardware address are separate fields.
- ARP requests can be transmitted using broadcast or unicast Ethernet destinations.
- Captured Ethernet padding does not change the length of the ARP message.
- Successful ARP resolution enables subsequent normal unicast IPv4 communication.
- ICMP identifiers, sequence numbers, and payloads support request-reply correlation.
- A successful ping test does not independently verify every application service.
- Packet evidence should be correlated with host-level diagnostics when establishing root cause.
- Additional packet exchanges should be documented without inventing unsupported internal host behavior.

## Skills Demonstrated

- Structured network troubleshooting.
- Linux interface-state diagnostics.
- IPv4 addressing and subnet interpretation.
- Linux route-selection analysis.
- Neighbor-table inspection.
- ARP failure analysis.
- Ethernet frame and padding interpretation.
- Broadcast and unicast communication analysis.
- MAC address resolution.
- ICMP Echo Request/Reply analysis.
- ICMP identifier and sequence-number correlation.
- ICMP payload comparison.
- Layer 2 and Layer 3 failure isolation.
- tcpdump packet capture.
- Wireshark packet analysis.
- Host-level and packet-level evidence correlation.
- Controlled network interface restoration.
- Evidence-based root-cause identification.
- Post-resolution connectivity verification.
- Technical incident documentation.

## Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #13 | Host Reachability Failure Linux Evidence |
| Screenshot #14 | ARP Resolution Failure Packet Analysis (Linux + Wireshark) |
| Screenshot #15 | ARP & ICMP Reachability Success Verification (Linux + Wireshark) |
| Scenario_05_Host_Reachability_Failure.pcap | Three unanswered broadcast ARP requests |
| Scenario_05_Host_Reachability_Success.pcap | Initial ARP resolution, two ICMP exchanges, and a reverse-direction unicast ARP exchange |

The screenshot descriptions and numbering follow the original incident documentation.

Both failure and success PCAP files are available for supplementary analysis.

The additional reverse-direction ARP exchange is established by the saved success PCAP and is not attributed to screenshot #15 without separate visual verification.

Screenshot review and PCAP publication remain deferred.

## Final Status

The guided troubleshooting exercise was completed successfully.

Server02's unavailable private network interface was identified as the underlying cause of the local reachability failure.

The interface was restored, and successful ARP resolution and bidirectional ICMP communication were verified.

Supplementary packet analysis confirmed three unanswered broadcast ARP requests during the failure condition.

The successful capture confirmed an initial ARP request/reply exchange, two successful ICMP Echo Request/Reply pairs, and an additional reverse-direction unicast ARP exchange.

The incident demonstrates the importance of distinguishing route selection from neighbor resolution and correlating packet-level observations with destination interface diagnostics.

## Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
