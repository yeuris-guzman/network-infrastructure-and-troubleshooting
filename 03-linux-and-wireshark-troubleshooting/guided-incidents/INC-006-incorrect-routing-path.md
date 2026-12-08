# INC-006 — Incorrect Routing Path / External Connectivity Failure

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-006 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Incident Category | IPv4 Routing and External Connectivity |
| Environment | Controlled Linux Homelab |
| Affected Device | Ubuntu-Server02 |
| External Destination | 1.1.1.1 |
| Incorrect Outgoing Interface | enp0s8 |
| Correct Outgoing Interface | enp0s3 |
| Correct Next-Hop Gateway | 10.0.2.2 |
| Protocols | Ethernet, ARP, IPv4, ICMP |
| Root Cause | Incorrect Destination-Specific Host Route |
| Tools | Linux CLI, iproute2, ping, tcpdump, Wireshark |

This guided troubleshooting ticket demonstrates structured investigation of a destination-specific external IPv4 connectivity failure despite operational local connectivity and network interfaces.

The investigation combines Linux connectivity testing, destination-specific route inspection, ARP and ICMP packet analysis, incorrect-route identification, corrective route removal, and post-resolution connectivity verification.

An incorrect /32 host route caused Server02 to treat the external destination 1.1.1.1 as directly reachable through its private network interface.

Removing the incorrect route restored the intended path through the VirtualBox NAT gateway.

Subsequent raw packet capture verification confirmed three unanswered ARP requests for the remote destination during the failure and six packets demonstrating successful gateway resolution and ICMP communication following the repair.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Affected Host | Ubuntu-Server02 |
| Local Test Host | Ubuntu-Server01 |
| Server01 Private IPv4 | 192.168.50.10/24 |
| Server02 Private IPv4 | 192.168.50.20/24 |
| Private IPv4 Subnet | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| Private Network Type | VirtualBox Internal Network |
| Private Network Name | labnet |
| External Network Interface | enp0s3 |
| External Network Type | VirtualBox NAT |
| Server02 NAT IPv4 | 10.0.2.15/24 |
| NAT Gateway | 10.0.2.2 |
| External Test Destination | 1.1.1.1 |
| Neighbor Resolution Protocol | ARP |
| Connectivity Test Protocol | ICMP |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Server02 uses separate network interfaces for private lab communication and external connectivity.

The private interface, enp0s8, provides communication with Server01 through the internal lab network.

The NAT interface, enp0s3, provides the intended path toward external IPv4 destinations through the VirtualBox NAT gateway.

### Verified MAC Address Information

| Interface or Device | MAC Address |
|---|---|
| Server02 Private Interface | 08:00:27:d3:71:b3 |
| Server02 NAT Interface | 08:00:27:e1:e4:d6 |
| VirtualBox NAT Gateway | 52:54:00:12:35:00 |

All three MAC addresses were directly verified in the supplied original packet captures.

---

## 1. Reported Issue

Server02 could communicate normally with Server01 on the private lab network but could no longer reach the following external IPv4 destination:

```text
1.1.1.1
```

Both network interfaces remained operational.

### Troubleshooting Objectives

- Establish the scope of the connectivity failure.
- Compare local and external connectivity.
- Inspect the route selected for the affected destination.
- Identify the selected outgoing interface.
- Identify the selected source IPv4 address.
- Capture and analyze ARP and ICMP traffic.
- Determine why the remote destination was treated as directly reachable.
- Identify the incorrect destination-specific route.
- Remove the incorrect route.
- Verify the restored next-hop gateway.
- Verify successful gateway ARP resolution.
- Verify restored external ICMP communication.
- Correlate host-level and packet-level evidence.

---

## 2. Initial Assessment

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Local Connectivity | Operational |
| Private Network Interface | Operational |
| NAT Network Interface | Operational |
| External Destination | 1.1.1.1 |
| External Connectivity | Failed |
| Linux Diagnostic Message | Destination Host Unreachable |
| Initial Ping Packet Loss | 100% |
| Selected Outgoing Interface | enp0s8 |
| Selected Source IPv4 | 192.168.50.20 |
| ARP Target | 1.1.1.1 |
| ARP Replies | None observed |

The initial symptoms established that the failure affected the tested external destination while local communication remained operational.

The continued availability of both interfaces justified investigating route selection rather than immediately restarting interfaces or modifying unrelated network configuration.

The successful local connectivity test did not independently establish that all external destinations or application services were operational.

---

## 3. Troubleshooting and Investigation

### Step 1 — Establish the Scope of the Connectivity Failure

External connectivity was tested from Server02 using the following documented command:

```bash
ping -c 3 1.1.1.1
```

### Command Breakdown

| Component | Purpose |
|---|---|
| ping | Test IP reachability using ICMP Echo messages |
| -c 3 | Limit the test to three Echo Request attempts |
| 1.1.1.1 | Specify the external IPv4 destination |

### Documented Diagnostic Result

```text
Destination Host Unreachable
```

The connectivity test reported 100% packet loss.

Communication with Server01 at 192.168.50.10 remained successful.

The primary guided incident document does not specify the complete original local ping command.

### Connectivity Scope

| Test | Result |
|---|---|
| Server02 to Server01 | Successful |
| Server02 to 1.1.1.1 | Failed |
| Private Interface | Operational |
| NAT Interface | Operational |

These observations established that the problem was not a complete loss of host connectivity.

The external connectivity test used a literal IPv4 address, so DNS resolution of the destination was unnecessary.

This does not independently establish that DNS services were tested or operational.

### Terminal Diagnostic Versus Captured Traffic

The Destination Host Unreachable message represents host-level diagnostic evidence.

Direct inspection of the supplied failure PCAP confirms that it contains three ARP requests and no ICMP packets.

The terminal message must not be described as an ICMP Destination Unreachable packet observed in the supplied capture.

For similar incidents, IPv4 addressing, subnet configuration, and interface state should also be verified before proceeding with additional routing diagnostics.

---

### Step 2 — Inspect the Selected Route

The route selected by Linux for the affected external destination was inspected using:

```bash
ip route get 1.1.1.1
```

### Command Breakdown

| Component | Purpose |
|---|---|
| ip | Inspect or manage Linux networking configuration |
| route | Access routing information |
| get | Determine the selected route toward a destination |
| 1.1.1.1 | Specify the affected destination |

### Documented Incorrect Route Selection

```text
1.1.1.1 dev enp0s8 src 192.168.50.20
```

### Route Interpretation

| Parameter | Observed Value |
|---|---|
| Destination | 1.1.1.1 |
| Outgoing Interface | enp0s8 |
| Selected Source IPv4 | 192.168.50.20 |
| Next-Hop Gateway | Not specified |
| Route Behavior | Destination treated as directly reachable |
| Intended External Interface | enp0s3 |

The selected route incorrectly directed traffic toward the private lab network.

Linux was treating 1.1.1.1 as directly reachable through enp0s8 instead of selecting the intended gateway through enp0s3.

The route inspection provided host-level evidence of an incorrect destination-specific routing decision.

### Why ip route get Was Important

The command identifies the route Linux selects for a specified destination.

It can reveal the selected:

- Outgoing interface.
- Source IPv4 address.
- Next-hop gateway, when applicable.
- Destination-specific routing path.

This makes it particularly useful when a routing table contains multiple routes that could match a destination.

---

### Step 3 — Capture and Analyze ARP and ICMP Traffic

ARP and ICMP traffic was captured on Server02's private interface, enp0s8, using tcpdump.

The resulting packet observations were analyzed in Wireshark.

The original guided troubleshooting document confirms tcpdump usage but does not specify the complete original capture command.

### Documented ARP Request

```text
Who has 1.1.1.1?
Tell 192.168.50.20
```

The original guided documentation establishes that the failure capture contained three unanswered broadcast ARP requests for 1.1.1.1.

Subsequent direct inspection of the supplied PCAP confirmed the complete three-packet inventory.

### Verified Packet Findings

| Verification Item | Result |
|---|---|
| Capturing Device | Server02 |
| Documented Capture Interface | enp0s8 |
| ARP Sender IPv4 | 192.168.50.20 |
| ARP Sender MAC | 08:00:27:d3:71:b3 |
| ARP Target IPv4 | 1.1.1.1 |
| ARP Delivery Type | Broadcast |
| ARP Requests | 3 |
| ARP Replies | 0 |
| IPv4 Packets | 0 |
| ICMP Packets | 0 |

The packet observations established that Server02 was attempting to resolve the external destination directly through ARP on its private network.

This behavior was consistent with the incorrect route selected by Linux.

The intended next-hop gateway was not the target of the captured ARP requests.

---

### Step 4 — Identify the Incorrect Destination-Specific Route

The investigation identified an incorrect host route associated with:

```text
1.1.1.1/32
```

The route directed the destination through:

```text
enp0s8
```

The /32 prefix identifies one specific IPv4 destination.

The incorrect route caused Linux to treat 1.1.1.1 as directly reachable through the private interface.

This prevented the intended next-hop gateway path from being selected for the affected destination.

### Longest Prefix Matching

When multiple routes match a destination within the applicable routing table, the longest matching destination prefix normally takes precedence.

For example:

| Route Prefix | Meaning |
|---|---|
| 0.0.0.0/0 | Default route |
| 192.168.50.0/24 | Private subnet route |
| 1.1.1.1/32 | Destination-specific host route |

A /32 route matching 1.1.1.1 is more specific than a /0 default route.

Consequently, an incorrect /32 route can override the intended default gateway path for that particular destination.

This explains the documented routing behavior.

The example prefixes provide technical context rather than a complete reconstructed historical routing-table transcript.

The original documentation establishes the incorrect host route and the selected gateway path following its removal.

---

## 4. Root Cause Analysis

### Identified Root Cause

An incorrect destination-specific IPv4 host route directed traffic for 1.1.1.1 through Server02's private network interface, enp0s8.

Linux consequently attempted to resolve the external destination directly through ARP instead of forwarding traffic toward its intended next-hop gateway.

The unanswered ARP requests prevented normal unicast IPv4 communication with the tested external destination.

### Failure Sequence

```text
Incorrect 1.1.1.1/32 route
          |
          v
Linux selects enp0s8
          |
          v
Destination treated as on-link
          |
          v
ARP requests for 1.1.1.1
          |
          v
No ARP reply observed
          |
          v
Neighbor resolution fails
          |
          v
External IPv4 delivery fails
```

### Supporting Evidence

- Local connectivity with Server01 remained operational.
- Both network interfaces remained operational.
- The external ping test reported 100% packet loss.
- Linux reported Destination Host Unreachable.
- Route inspection selected enp0s8.
- The selected source IPv4 address was 192.168.50.20.
- The failure capture contained three unanswered ARP requests.
- All three ARP requests targeted 1.1.1.1.
- The incorrect destination-specific host route was identified.
- Removing the route restored the intended gateway path.
- Successful gateway ARP resolution followed the repair.
- ICMP Echo Request/Reply communication resumed.

### Root Cause Classification

| Category | Finding |
|---|---|
| Local Connectivity | Operational |
| Private Interface | Operational |
| NAT Interface | Operational |
| Route Selection | Incorrect |
| Selected ARP Target | Incorrect for intended path |
| Neighbor Resolution | Unsuccessful |
| External IPv4 Connectivity | Failed |
| Primary Root Cause | Incorrect host route |

### Evidence Limitation

The unanswered ARP requests establish unsuccessful neighbor resolution during the captured interval.

They do not independently establish the complete routing configuration.

The documented route inspection and corrective route removal establish the specific underlying routing problem.

---

## 5. Resolution

The incorrect destination-specific host route was removed from Server02.

### Documented Corrective Command

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with authorized elevated privileges |
| ip | Manage Linux networking configuration |
| route | Access routing configuration |
| del | Remove the specified route |
| 1.1.1.1/32 | Identify the destination-specific host route |
| dev enp0s8 | Identify the associated outgoing interface |

Removing the incorrect host route allowed Linux to select the intended gateway path.

### Documented Post-Repair Route

```text
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

### Why This Corrected the Failure

The incorrect /32 route had directed traffic toward the private network.

Removing it eliminated the incorrect destination-specific routing decision.

Linux subsequently selected gateway 10.0.2.2 through enp0s3.

Instead of attempting to resolve the remote destination directly through ARP, Server02 resolved the local next-hop gateway's MAC address.

Successful ICMP communication followed.

### Before-and-After Comparison

| Attribute | Before | After |
|---|---|---|
| Destination | 1.1.1.1 | 1.1.1.1 |
| Outgoing Interface | enp0s8 | enp0s3 |
| Source IPv4 | 192.168.50.20 | 10.0.2.15 |
| Selected Next Hop | Direct destination | 10.0.2.2 |
| ARP Target | 1.1.1.1 | 10.0.2.2 |
| ARP Resolution | Failed | Successful |
| ICMP Connectivity | Failed | Successful |

### Resolution Scope

The documented corrective action removed the incorrect runtime route.

The original guided documentation does not establish additional corrective actions involving:

- Network interface restarts.
- Firewall rule changes.
- DNS configuration changes.
- Netplan configuration changes.
- VirtualBox adapter reconfiguration.
- Operating system restart.
- Manual addition of a replacement default route.
- Static neighbor-table entries.

No additional corrective actions are attributed to the original ticket.

The ip route del command modifies the runtime routing table.

It does not independently establish that the incorrect route was removed from any persistent configuration or would remain absent following a reboot.

---

## 6. Post-Resolution Verification

### Step 1 — Verify Correct Route Selection

The selected route was inspected again using:

```bash
ip route get 1.1.1.1
```

### Documented Corrected Route

```text
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

### Verified Route Parameters

| Parameter | Corrected Value |
|---|---|
| Destination | 1.1.1.1 |
| Next-Hop Gateway | 10.0.2.2 |
| Outgoing Interface | enp0s3 |
| Selected Source IPv4 | 10.0.2.15 |

The corrected route established that Linux selected the intended NAT-side gateway path.

---

### Step 2 — Repeat the External Connectivity Test

The original guided documentation confirms the following post-resolution test:

```bash
ping -c 2 1.1.1.1
```

### Documented Result

```text
0% packet loss
```

The successful ping established restored ICMP reachability to the tested external IPv4 destination.

---

### Step 3 — Verify Gateway ARP Resolution

The repaired traffic was captured and analyzed in Wireshark.

Server02 successfully resolved gateway 10.0.2.2 through ARP.

### Verified Gateway Mapping

| Parameter | Value |
|---|---|
| Gateway IPv4 | 10.0.2.2 |
| Gateway MAC | 52:54:00:12:35:00 |
| Server02 NAT IPv4 | 10.0.2.15 |
| Server02 NAT MAC | 08:00:27:e1:e4:d6 |

The supplied successful PCAP directly confirms the gateway ARP request/reply exchange.

---

### Step 4 — Verify Successful ICMP Communication

Following successful gateway resolution, the supplied capture contains two ICMP Echo Request/Reply pairs between:

```text
10.0.2.15
1.1.1.1
```

### Verification Results

| Verification Item | Result |
|---|---|
| Incorrect Host Route Removal | Documented |
| Correct Gateway Selection | Verified |
| Correct Outgoing Interface | Verified |
| Correct Source IPv4 | Verified |
| Gateway ARP Request | Observed |
| Gateway ARP Reply | Observed |
| ICMP Echo Requests | 2 observed |
| ICMP Echo Replies | 2 observed |
| Post-Repair Ping Packet Loss | 0% |
| Tested External IPv4 Connectivity | Restored |

The successful ping and packet observations establish restored reachability to the tested external IPv4 destination.

They do not independently establish DNS resolution, HTTPS connectivity, application availability, or complete external network performance.

---

## 7. Verified Raw Packet Captures

Two original packet captures were supplied for this guided troubleshooting ticket.

### Failure Capture

Actual supplied filename:

`Scenario_06_Routing_Path_Failure(1).pcap`

### Success Capture

Actual supplied filename:

`Scenario_06_Routing_Path_Success(1).pcap`

### Capture Comparison

| Attribute | Failure | Success |
|---|---|---|
| File Format | Classic PCAP | Classic PCAP |
| File Size | 198 bytes | 618 bytes |
| Packet Records | 3 | 6 |
| ARP Requests | 3 | 1 |
| ARP Replies | 0 | 1 |
| ICMP Echo Requests | 0 | 2 |
| ICMP Echo Replies | 0 | 2 |
| Capture Duration | 2.044958 s | 1.051651 s |
| ARP Target | 1.1.1.1 | 10.0.2.2 |
| Neighbor Resolution | Unsuccessful | Successful |
| IPv4 Communication | Not observed | Successful ICMP |

### Evidence Integrity

All nine packet records across both supplied captures were directly inspected during subsequent portfolio verification.

All packet records were complete, with matching captured and original frame lengths.

Both original supplied PCAPs were preserved without modification.

Their corresponding copies in the corrected master archive are byte-identical to the supplied files.

Byte-for-byte equivalence with separately retained historical capture files has not been established.

The complete original commands used to save the supplied captures are not independently established.

---

## 8. Verified Failure Capture Analysis

The supplied failure capture contains three Ethernet ARP request frames.

All three requests originated from Server02's private network interface and targeted the external IPv4 address 1.1.1.1.

### Complete Failure Packet Sequence

| Frame | Relative Time | Frame Length | Event |
|---|---|---|---|
| 1 | 0.000000 s | 42 bytes | Broadcast ARP Request |
| 2 | 1.022529 s | 42 bytes | Broadcast ARP Request |
| 3 | 2.044958 s | 42 bytes | Broadcast ARP Request |

### Verified Ethernet Fields

All three failure frames contain the following Ethernet fields:

| Field | Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| Encapsulated Protocol | ARP |

The Ethernet destination is the broadcast MAC address.

This allows the request to be distributed within the applicable private Ethernet broadcast domain.

### Verified ARP Fields

| Field | Value |
|---|---|
| Hardware Type | 1 — Ethernet |
| Protocol Type | 0x0800 — IPv4 |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| Operation Code | 1 — Request |
| Sender Hardware Address | 08:00:27:d3:71:b3 |
| Sender Protocol Address | 192.168.50.20 |
| Target Hardware Address | 00:00:00:00:00:00 |
| Target Protocol Address | 1.1.1.1 |

### ARP Request Interpretation

```text
Who has 1.1.1.1?
Tell 192.168.50.20
```

Server02 advertised its private IPv4 and MAC addresses while requesting the hardware address associated with the external destination.

The request targeted 1.1.1.1 rather than the intended local gateway.

This was consistent with Linux treating the remote destination as directly reachable through enp0s8.

### Failure Communication Flow

```text
Server02
192.168.50.20
      |
      v
Private interface enp0s8
      |
      v
ARP Request for 1.1.1.1
      |
      v
No reply observed
```

The supplied capture contains three repetitions of this unsuccessful ARP request.

### Failure Capture Findings

- Three broadcast ARP requests were observed.
- All three originated from Server02.
- All three targeted 1.1.1.1.
- No ARP replies were captured.
- No IPv4 packets were captured.
- No ICMP Echo Requests were captured.
- No ICMP Echo Replies were captured.
- No ICMP Destination Unreachable packets were captured.

The failure capture establishes unsuccessful neighbor resolution during the recorded interval.

It does not independently establish whether unrelated traffic existed outside the capture scope.

---

## 9. ARP Request Timing Analysis

### Verified Request Intervals

| Interval | Duration |
|---|---|
| Frame 1 to Frame 2 | 1.022529 s |
| Frame 2 to Frame 3 | 1.022429 s |
| First to Last Frame | 2.044958 s |

The observed ARP requests occurred approximately one second apart.

These intervals are consistent with repeated attempts to resolve the destination hardware address.

### Timing Limitations

The supplied capture does not independently establish:

- The complete Linux neighbor retry configuration.
- The exact configured ARP retransmission timer.
- The complete number of attempts outside the capture.
- The precise time at which neighbor resolution failed.
- The complete duration of the original connectivity test.
- The total incident or repair duration.

The recorded intervals describe the supplied packet evidence rather than the complete operating system neighbor-resolution process.

---

## 10. Verified Success Capture Analysis

The supplied successful capture contains six packets demonstrating restored gateway resolution and external ICMP communication.

### Complete Success Packet Sequence

| Frame | Event | Frame Length |
|---|---|---|
| 1 | Broadcast ARP Request for Gateway | 42 bytes |
| 2 | Gateway ARP Reply | 64 bytes |
| 3 | ICMP Echo Request | 98 bytes |
| 4 | ICMP Echo Reply | 98 bytes |
| 5 | ICMP Echo Request | 98 bytes |
| 6 | ICMP Echo Reply | 98 bytes |

### Verified Relative Timestamps

| Frame | Relative Time |
|---|---|
| 1 | 0.000000 s |
| 2 | 0.000211 s |
| 3 | 0.000216 s |
| 4 | 0.034728 s |
| 5 | 1.007201 s |
| 6 | 1.051651 s |

### Verified Protocol Distribution

| Protocol | Packet Count |
|---|---|
| ARP Requests | 1 |
| ARP Replies | 1 |
| ICMP Echo Requests | 2 |
| ICMP Echo Replies | 2 |
| Total | 6 |

### Successful Communication Flow

```text
Server02
10.0.2.15
      |
      v
ARP for gateway 10.0.2.2
      |
      v
Gateway ARP Reply
      |
      v
ICMP Request to 1.1.1.1
      |
      v
ICMP Reply from 1.1.1.1
      |
      v
Second ICMP Request
      |
      v
Second ICMP Reply
```

The flow summarizes the logical communication sequence observed in the supplied capture.

The capture observes the local NAT-side Ethernet traffic.

It does not directly observe every intermediate external network hop.

### Interpretation

The initial ARP exchange established successful resolution of the intended local next-hop gateway.

Two ICMP Echo Request/Reply pairs subsequently demonstrated restored communication with the tested external IPv4 destination.

The successful capture corroborates the documented route correction.

---

## 11. Verified Gateway ARP Exchange

### Frame 1 — Broadcast ARP Request

| Field | Value |
|---|---|
| Ethernet Source | 08:00:27:e1:e4:d6 |
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| ARP Operation | 1 — Request |
| Sender IPv4 | 10.0.2.15 |
| Sender MAC | 08:00:27:e1:e4:d6 |
| Target IPv4 | 10.0.2.2 |
| Target MAC | 00:00:00:00:00:00 |
| Captured Frame Length | 42 bytes |

### ARP Request Interpretation

```text
Who has 10.0.2.2?
Tell 10.0.2.15
```

Server02 requested the hardware address associated with its selected local gateway.

Unlike the failure capture, the ARP target was the gateway rather than the remote destination.

---

### Frame 2 — Gateway ARP Reply

| Field | Value |
|---|---|
| Ethernet Source | 52:54:00:12:35:00 |
| Ethernet Destination | 08:00:27:e1:e4:d6 |
| EtherType | 0x0806 |
| ARP Operation | 2 — Reply |
| Sender IPv4 | 10.0.2.2 |
| Sender MAC | 52:54:00:12:35:00 |
| Target IPv4 | 10.0.2.15 |
| Target MAC | 08:00:27:e1:e4:d6 |
| Captured Frame Length | 64 bytes |

### ARP Reply Interpretation

```text
10.0.2.2 is at
52:54:00:12:35:00
```

The gateway supplied its MAC address in response to Server02's request.

The reply was transmitted directly to Server02's NAT-side MAC address.

### Troubleshooting Significance

The initial successful ARP exchange establishes the key difference between the failure and success conditions.

During the failure, Server02 attempted to resolve 1.1.1.1 directly through the private interface.

Following the route correction, Server02 successfully resolved gateway 10.0.2.2 through the intended NAT-side network.

Successful external ICMP communication followed.

---

## 12. Verified MAC Address and Next-Hop Analysis

### Verified Address Mappings

| Interface or Device | IPv4 Address | MAC Address |
|---|---|---|
| Server02 Private Interface | 192.168.50.20 | 08:00:27:d3:71:b3 |
| Server02 NAT Interface | 10.0.2.15 | 08:00:27:e1:e4:d6 |
| VirtualBox NAT Gateway | 10.0.2.2 | 52:54:00:12:35:00 |

The MAC addresses were directly verified from the supplied captures.

### Outgoing ICMP Ethernet Fields

Frames 3 and 5 contain:

| Field | Value |
|---|---|
| Ethernet Source | 08:00:27:e1:e4:d6 |
| Ethernet Destination | 52:54:00:12:35:00 |
| EtherType | 0x0800 |
| IPv4 Source | 10.0.2.15 |
| IPv4 Destination | 1.1.1.1 |

### Incoming ICMP Ethernet Fields

Frames 4 and 6 contain:

| Field | Value |
|---|---|
| Ethernet Source | 52:54:00:12:35:00 |
| Ethernet Destination | 08:00:27:e1:e4:d6 |
| EtherType | 0x0800 |
| IPv4 Source | 1.1.1.1 |
| IPv4 Destination | 10.0.2.15 |

### Ethernet Versus IPv4 Destination

During outgoing external communication:

| Address Type | Destination |
|---|---|
| Ethernet Destination | Gateway MAC |
| IPv4 Destination | 1.1.1.1 |

The Ethernet destination identifies the local next hop.

The IPv4 destination identifies the intended remote network-layer endpoint as observed in the capture.

The gateway's MAC address is not the MAC address of the remote system at 1.1.1.1.

### Simplified Outgoing Packet Structure

```text
Ethernet Frame
  Source MAC: Server02 NAT MAC
  Destination MAC: Gateway MAC

IPv4 Packet
  Source IP: 10.0.2.15
  Destination IP: 1.1.1.1

ICMP Message
  Echo Request
```

This distinction demonstrates the relationship between Layer 2 frame delivery and Layer 3 destination addressing.

The supplied capture does not independently establish the translated external source address or every subsequent forwarding decision made outside the virtual machine.

---

## 13. Verified ICMP Analysis

The supplied successful capture contains four IPv4 ICMP packets.

These packets form two Echo Request/Reply pairs.

### Complete ICMP Packet Summary

| Frame | Direction | Type | Code | ID | Seq |
|---|---|---|---|---|---|
| 3 | Server02 to Remote IP | 8 | 0 | 1893 | 1 |
| 4 | Remote IP to Server02 | 0 | 0 | 1893 | 1 |
| 5 | Server02 to Remote IP | 8 | 0 | 1893 | 2 |
| 6 | Remote IP to Server02 | 0 | 0 | 1893 | 2 |

### Verified IPv4 and ICMP Fields

| Attribute | Value |
|---|---|
| IP Version | 4 |
| IPv4 Header Length | 20 bytes |
| IPv4 Total Length | 84 bytes |
| IPv4 Protocol Number | 1 — ICMP |
| Observed TTL | 64 |
| ICMP Header Length | 8 bytes |
| ICMP Data Length | 56 bytes |
| Captured Ethernet Frame Length | 98 bytes |

All four captured ICMP packets contain an observed TTL value of 64.

### ICMP Echo Request

| Attribute | Value |
|---|---|
| ICMP Type | 8 |
| ICMP Code | 0 |
| Source IPv4 | 10.0.2.15 |
| Destination IPv4 | 1.1.1.1 |
| Identifier | 1893 |
| Identifier in Hexadecimal | 0x0765 |
| Sequence Numbers | 1 and 2 |

### ICMP Echo Reply

| Attribute | Value |
|---|---|
| ICMP Type | 0 |
| ICMP Code | 0 |
| Source IPv4 | 1.1.1.1 |
| Destination IPv4 | 10.0.2.15 |
| Identifier | 1893 |
| Identifier in Hexadecimal | 0x0765 |
| Sequence Numbers | 1 and 2 |

### Request/Reply Correlation

The identifier and sequence numbers correlate the observed Echo Requests with their corresponding Echo Replies.

The first request and reply use sequence number 1.

The second request and reply use sequence number 2.

The raw ICMP data bytes match within each corresponding request/reply pair.

### TTL Interpretation

TTL stands for Time to Live.

IPv4 routers normally decrement TTL during packet forwarding.

However, the observed TTL values in this VirtualBox NAT-side capture do not independently establish:

- The original TTL selected by the external system.
- The complete number of intermediate routers.
- The complete external routing path.
- Whether the external destination is directly connected.

The returned TTL value of 64 must not be interpreted as proof that no intermediate routers exist.

### Troubleshooting Significance

The successful ICMP exchanges establish restored reachability to the tested external IPv4 destination under the documented virtualized conditions.

They do not independently establish DNS, TCP, UDP, HTTPS, or other application service availability.

---

## 14. Verified ARP and ICMP Timing

### Gateway ARP Exchange

| Event | Relative Time |
|---|---|
| ARP Request | 0.000000 s |
| ARP Reply | 0.000211 s |
| Recorded Interval | 0.211 ms |

### First ICMP Exchange

| Event | Relative Time |
|---|---|
| Echo Request | 0.000216 s |
| Echo Reply | 0.034728 s |
| Recorded Interval | 34.512 ms |

### Second ICMP Exchange

| Event | Relative Time |
|---|---|
| Echo Request | 1.007201 s |
| Echo Reply | 1.051651 s |
| Recorded Interval | 44.450 ms |

### Timing Interpretation

The initial ICMP Echo Request appeared five microseconds after the gateway ARP reply in the supplied capture.

This sequence illustrates the dependency between successful next-hop resolution and subsequent IPv4 packet delivery.

The recorded ICMP request/reply intervals describe the observed communication within the supplied capture.

They do not independently establish:

- Exact external system processing time.
- Physical network propagation delay.
- Long-term Internet latency.
- Production network performance.
- The complete external routing path.
- The total duration of the original troubleshooting activity.

The timing measurements are specific to the captured virtualized lab communication.

---

## 15. Ethernet Frame Length Analysis

### Failure Capture Frame Lengths

| Frame | Protocol | Length |
|---|---|---|
| 1 | ARP Request | 42 bytes |
| 2 | ARP Request | 42 bytes |
| 3 | ARP Request | 42 bytes |

### Success Capture Frame Lengths

| Frame | Protocol | Length |
|---|---|---|
| 1 | ARP Request | 42 bytes |
| 2 | ARP Reply | 64 bytes |
| 3 | ICMP Echo Request | 98 bytes |
| 4 | ICMP Echo Reply | 98 bytes |
| 5 | ICMP Echo Request | 98 bytes |
| 6 | ICMP Echo Reply | 98 bytes |

### ARP Frame Structure

The unpadded Ethernet/ARP structure contains:

| Component | Length |
|---|---|
| Ethernet Header | 14 bytes |
| ARP Message | 28 bytes |
| Total | 42 bytes |

The gateway ARP reply is recorded as 64 bytes.

Direct inspection confirms that this record contains the 42-byte Ethernet/ARP structure followed by 22 zero-valued bytes.

The exact physical transmission details and presence or absence of a Frame Check Sequence cannot be established solely from this recorded length.

### ICMP Frame Structure

Each captured ICMP frame contains:

| Component | Length |
|---|---|
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| ICMP Header | 8 bytes |
| ICMP Data | 56 bytes |
| Total | 98 bytes |

### Frame Length Limitations

Captured frame lengths should not automatically be treated as complete physical Ethernet transmission sizes.

Capture mechanisms may omit or include different padding and frame-related information.

The supplied records establish the bytes present in the captured virtualized Ethernet frames.

---

## 16. PCAP File Size Reconciliation

Both supplied files use the classic PCAP format.

Classic PCAP contains a global file header followed by individual packet record headers and captured frame data.

### Failure Capture

| Component | Length |
|---|---|
| Global PCAP Header | 24 bytes |
| Three Packet Record Headers | 48 bytes |
| Three Captured ARP Frames | 126 bytes |
| Total File Size | 198 bytes |

Calculation:

```text
24 + (3 x 16) + (3 x 42)
= 198 bytes
```

### Success Capture

| Component | Length |
|---|---|
| Global PCAP Header | 24 bytes |
| Six Packet Record Headers | 96 bytes |
| Captured Frame Data | 498 bytes |
| Total File Size | 618 bytes |

Captured frame data calculation:

```text
42 + 64 + (4 x 98)
= 498 bytes
```

Complete file size calculation:

```text
24 + (6 x 16) + 498
= 618 bytes
```

Both calculated file sizes match the actual supplied files.

All nine packet records contain matching captured and original frame lengths.

Both original packet captures were preserved without modification.

---

## 17. Failed Versus Successful Communication

### Complete Comparison

| Attribute | Failure | Success |
|---|---|---|
| Remote Destination | 1.1.1.1 | 1.1.1.1 |
| Source IPv4 | 192.168.50.20 | 10.0.2.15 |
| Outgoing Interface | enp0s8 | enp0s3 |
| Selected Next Hop | Direct destination | 10.0.2.2 |
| ARP Target | 1.1.1.1 | 10.0.2.2 |
| ARP Requests | 3 | 1 |
| ARP Replies | 0 | 1 |
| ICMP Echo Requests | 0 | 2 |
| ICMP Echo Replies | 0 | 2 |
| Total Packet Records | 3 | 6 |
| Capture Duration | 2.044958 s | 1.051651 s |
| Neighbor Resolution | Failed | Successful |
| Tested External Connectivity | Failed | Restored |

### Evidence Correlation

| Evidence | What It Establishes |
|---|---|
| Failed External Ping | External destination reachability failure |
| Successful Local Ping | Continued local connectivity |
| Original ip route get | Incorrect route selection |
| Failure PCAP | Unanswered ARP requests for remote IP |
| Incorrect /32 Route | Documented underlying routing problem |
| ip route del | Documented corrective action |
| Corrected ip route get | Restored gateway path |
| Successful Gateway ARP | Restored next-hop resolution |
| Successful ICMP Exchanges | Restored tested external reachability |

The combined host-level and packet-level evidence establishes the troubleshooting and resolution sequence.

### Main Diagnostic Distinction

The network interfaces remained operational.

The incorrect route selected the wrong interface and next-hop behavior.

Correcting the route restored the intended gateway resolution and subsequent external communication.

---

## 18. IPv4 Routing Technical Analysis

### Routing Table

A routing table contains information used to determine how packets should be delivered toward destination networks or hosts.

A route can identify:

- A destination network or host.
- A destination prefix length.
- An outgoing interface.
- A next-hop gateway.
- Additional route attributes.

### Destination-Specific Route

A destination-specific route applies to a particular destination network or host.

The incorrect route in this ticket targeted:

```text
1.1.1.1/32
```

### Host Route

An IPv4 /32 prefix identifies one specific IPv4 address.

A route using that prefix is commonly called a host route.

### Default Route

An IPv4 default route uses the following destination prefix:

```text
0.0.0.0/0
```

It provides a matching route for destinations without a more specific applicable route.

A default route commonly identifies a gateway used to reach external destinations.

### Longest Prefix Matching

Within the applicable routing table, the most specific matching destination prefix normally takes precedence.

For the destination 1.1.1.1:

| Example Prefix | Match |
|---|---|
| 0.0.0.0/0 | Yes |
| 192.168.50.0/24 | No |
| 1.1.1.1/32 | Yes — most specific |

The matching /32 host route takes precedence over the /0 default route in ordinary longest-prefix route selection.

This explains why the incorrect route affected the particular external destination.

The examples are supplementary technical explanations rather than a complete historical routing-table reconstruction.

### Route Metrics

Route metrics can help select among otherwise comparable routes.

A lower metric on a less specific route does not ordinarily override a more specific matching prefix within the same routing table.

Linux policy routing and multiple routing tables can introduce additional route-selection considerations.

No policy-routing problem was established in this ticket.

### On-Link Destination

An on-link destination is treated as directly reachable through the selected local network interface.

A gateway is not required for the selected route.

When Ethernet neighbor resolution is required, the host attempts to resolve the destination IPv4 address directly.

The incorrect host route caused Linux to treat 1.1.1.1 in this manner.

### Gateway-Based Route

A gateway-based route identifies a next-hop router through which the destination can be reached.

For ordinary IPv4 Ethernet delivery, the host resolves the gateway's MAC address rather than the remote destination's MAC address.

The corrected route selected gateway 10.0.2.2 through enp0s3.

---

## 19. ARP and Next-Hop Resolution Analysis

### Address Resolution Protocol

ARP stands for Address Resolution Protocol.

It resolves IPv4 protocol addresses to hardware addresses on applicable local networks.

### Same-Subnet Communication

When a destination is directly reachable on the local Ethernet network, the host ordinarily resolves the destination host's MAC address.

For example:

```text
Server02: 192.168.50.20
Server01: 192.168.50.10
```

Under the documented private subnet configuration, Server02 can communicate directly with Server01.

### Remote Destination Communication

When a destination must be reached through a gateway, the host ordinarily resolves the selected next-hop gateway's MAC address.

For this ticket:

```text
Source IPv4: 10.0.2.15
Gateway IPv4: 10.0.2.2
Remote IPv4: 1.1.1.1
```

The local Ethernet frame is addressed to the gateway.

The IPv4 packet retains the intended remote destination.

### Incorrect ARP Behavior

The incorrect route produced:

```text
Who has 1.1.1.1?
Tell 192.168.50.20
```

This indicated that Server02 was attempting to resolve the remote destination directly through the private network.

### Correct ARP Behavior

The corrected route produced:

```text
Who has 10.0.2.2?
Tell 10.0.2.15
```

This demonstrated that Server02 was resolving the intended local next-hop gateway.

### ARP Operation Codes

| Operation | Value |
|---|---|
| Request | 1 |
| Reply | 2 |

### Ethernet Protocol Identifiers

| EtherType | Protocol |
|---|---|
| 0x0806 | ARP |
| 0x0800 | IPv4 |

ARP messages in these captures are carried directly within Ethernet frames.

They are not encapsulated inside IPv4 packets.

### Diagnostic Significance

An ARP request for an unexpected remote IPv4 address can provide strong evidence of an incorrect on-link routing decision.

However, ARP observations should be correlated with the actual host configuration.

Other network designs, including proxy ARP, can affect expected neighbor-resolution behavior.

The documented route inspection established the specific cause in this controlled homelab.

---

## 20. VirtualBox NAT Technical Analysis

### Network Address Translation

NAT stands for Network Address Translation.

NAT allows network address information to be translated between different network environments.

VirtualBox NAT provides virtual machines with a path toward external network destinations through its virtual networking implementation.

### Documented NAT-Side Configuration

| Parameter | Value |
|---|---|
| Server02 NAT Interface | enp0s3 |
| Server02 NAT IPv4 | 10.0.2.15/24 |
| VirtualBox NAT Gateway | 10.0.2.2 |
| Gateway MAC | 52:54:00:12:35:00 |
| External Test Destination | 1.1.1.1 |

### Private Network Versus NAT Network

| Attribute | Private Network | NAT Network |
|---|---|---|
| Interface | enp0s8 | enp0s3 |
| Server02 IPv4 | 192.168.50.20 | 10.0.2.15 |
| Network Purpose | Internal lab communication | External connectivity |
| Intended Local Destination | Server01 | VirtualBox NAT gateway |

The incorrect route selected the private network interface for the external destination.

The corrected route selected the NAT-side interface and gateway.

### Capture Visibility

The successful capture contains guest-side traffic between Server02 and its local virtual gateway.

The supplied capture establishes:

- Server02's guest-side IPv4 address.
- Server02's NAT-side MAC address.
- The virtual gateway's IPv4 and MAC addresses.
- Successful gateway ARP resolution.
- ICMP requests addressed to 1.1.1.1.
- ICMP replies with source IPv4 address 1.1.1.1.

The supplied capture does not independently establish:

- The translated external source IPv4 address.
- The complete NAT translation state.
- The host computer's external network configuration.
- Every intermediate external routing hop.
- The complete external network topology.

These limitations preserve the distinction between guest-side packet observations and the broader virtualized networking implementation.

---

## 21. ICMP and OSI Layer Analysis

### Internet Control Message Protocol

ICMP stands for Internet Control Message Protocol.

It supports IP-layer diagnostic and control messaging.

The ping utility commonly uses ICMP Echo Requests and Echo Replies to test IPv4 reachability.

### Common ICMPv4 Message Types

| Type | Meaning |
|---|---|
| 0 | Echo Reply |
| 3 | Destination Unreachable |
| 8 | Echo Request |
| 11 | Time Exceeded |

The supplied successful capture contains ICMP types 8 and 0.

The supplied failure capture contains no ICMP packets.

### Relevant OSI Layers

| Layer | Relevance |
|---|---|
| Layer 1 — Physical | Underlying interface and connectivity availability |
| Layer 2 — Data Link | Ethernet frames and MAC addressing |
| Layer 3 — Network | IPv4 addressing, routing, and ICMP |
| Layer 4 — Transport | TCP and UDP; not tested by captured ICMP |
| Layer 7 — Application | Application services; not independently verified |

ARP supports the relationship between Layer 3 IPv4 addressing and Layer 2 hardware addressing.

It is carried directly within Ethernet frames in the documented environment.

### Layer 2 Versus Layer 3 Fault Isolation

The underlying problem in this ticket involved Layer 3 route selection.

The incorrect routing decision produced a Layer 2 neighbor-resolution symptom.

Server02 attempted to resolve an inappropriate destination MAC address because the selected route treated the remote IPv4 address as directly reachable.

Correcting the Layer 3 routing decision restored the intended Layer 2 next-hop resolution.

Successful Layer 3 ICMP communication followed.

---

## 22. Wireshark Display Filters

The following filters provide reusable diagnostic references for examining the supplied captures.

Unless explicitly documented in the original source materials, these are supplementary filters rather than filters confirmed to have been executed during the original ticket.

### Display ARP Traffic

```wireshark
arp
```

| Capture | Expected Packets |
|---|---|
| Failure | 3 |
| Success | 2 |

---

### Display ICMP Traffic

```wireshark
icmp
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 4 |

---

### Display ARP and ICMP Traffic

```wireshark
arp || icmp
```

| Capture | Expected Packets |
|---|---|
| Failure | 3 |
| Success | 6 |

---

### Display ARP Requests

```wireshark
arp.opcode == 1
```

| Capture | Expected Packets |
|---|---|
| Failure | 3 |
| Success | 1 |

---

### Display ARP Replies

```wireshark
arp.opcode == 2
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 1 |

---

### Display ARP Requests for the Remote Destination

```wireshark
arp.opcode == 1 &&
arp.dst.proto_ipv4 == 1.1.1.1
```

| Capture | Expected Packets |
|---|---|
| Failure | 3 |
| Success | 0 |

This filter isolates the incorrect ARP target observed during the failure.

---

### Display ARP Requests for the Gateway

```wireshark
arp.opcode == 1 &&
arp.dst.proto_ipv4 == 10.0.2.2
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 1 |

This filter isolates the successful gateway resolution request.

---

### Display Gateway ARP Replies

```wireshark
arp.opcode == 2 &&
arp.src.proto_ipv4 == 10.0.2.2
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 1 |

---

### Display ICMP Echo Requests

```wireshark
icmp.type == 8
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

---

### Display ICMP Echo Replies

```wireshark
icmp.type == 0
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

---

### Display ICMP Destination Unreachable Messages

```wireshark
icmp.type == 3
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 0 |

This reinforces the distinction between the Linux terminal diagnostic and the packets present in the supplied captures.

---

### Display IPv4 Communication With the Remote Destination

```wireshark
ip.addr == 1.1.1.1
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 4 |

The ip.addr field applies to IP packets.

It does not match ordinary Ethernet ARP frames simply because their ARP protocol address fields contain the specified IPv4 address.

---

### Display Outgoing ICMP Traffic Through the Gateway

```wireshark
icmp &&
eth.dst == 52:54:00:12:35:00 &&
ip.dst == 1.1.1.1
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

This filter demonstrates the distinction between the Ethernet next-hop destination and the remote IPv4 destination.

---

### Display Incoming ICMP Traffic Through the Gateway

```wireshark
icmp &&
eth.src == 52:54:00:12:35:00 &&
ip.src == 1.1.1.1
```

| Capture | Expected Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

### Display Filter Scope

The expected packet counts are derived from directly verified raw packet fields.

The supplementary filters were not independently rerun in Wireshark during subsequent portfolio verification.

---

## 23. Supplementary Linux Diagnostic Commands

The following commands provide reusable references for similar routing failures.

They are not claims that every command was executed during the original guided ticket.

### Verify IPv4 Configuration

```bash
ip -4 addr show
```

Inspect configured IPv4 addresses and subnet prefixes.

### Inspect the Private Interface

```bash
ip addr show dev enp0s8
```

Inspect the private network interface configuration.

### Inspect the NAT Interface

```bash
ip addr show dev enp0s3
```

Inspect the NAT-side network interface configuration.

### Verify Interface States

```bash
ip link show
```

Inspect interface administrative and reported operational states.

### Display the IPv4 Routing Table

```bash
ip -4 route show
```

Inspect connected networks, host routes, default routes, and associated interfaces.

### Display Default Routes

```bash
ip route show default
```

Inspect configured IPv4 default routes.

### Inspect the Selected Route

```bash
ip route get 1.1.1.1
```

Identify the selected route, outgoing interface, next-hop gateway when applicable, and source IPv4 address.

This command was explicitly documented in the original guided investigation.

### Compare Local Route Selection

```bash
ip route get 192.168.50.10
```

Determine the selected path toward Server01.

### Inspect the Destination-Specific Route

```bash
ip route show exact 1.1.1.1/32
```

Inspect an exact matching host route when present.

### Test External Connectivity

```bash
ping -c 3 1.1.1.1
```

This command was explicitly documented during the original failure investigation.

### Test Local Connectivity

```bash
ping -c 2 192.168.50.10
```

Test connectivity with Server01.

This is a supplementary command corresponding to the documented local connectivity test.

### Test Gateway Connectivity

```bash
ping -c 2 10.0.2.2
```

Test ICMP reachability to the intended gateway when supported.

This test was not independently established as part of the original guided ticket.

### Inspect Neighbor Entries

```bash
ip neigh show
```

Inspect local neighbor mappings and reachability states.

### Inspect the Gateway Neighbor Entry

```bash
ip neigh show 10.0.2.2 dev enp0s3
```

Inspect the gateway mapping on the intended external interface.

### Inspect Private Interface Neighbors

```bash
ip neigh show dev enp0s8
```

Inspect neighbor information associated with the private network.

### Capture Traffic on the Incorrect Interface

```bash
sudo tcpdump -nni enp0s8 'arp or icmp'
```

Observe ARP and ICMP traffic on the private interface.

### Capture Traffic on the Correct Interface

```bash
sudo tcpdump -nni enp0s3 'arp or icmp'
```

Observe ARP and ICMP traffic on the NAT interface.

### Save Failure Traffic

```bash
sudo tcpdump -nni enp0s8 \
  -w ~/routing-path-failure.pcap \
  'arp or icmp'
```

Save relevant private-interface traffic for packet analysis.

### Save Recovery Traffic

```bash
sudo tcpdump -nni enp0s3 \
  -w ~/routing-path-success.pcap \
  'arp or icmp'
```

Save relevant NAT-interface traffic for packet analysis.

These tcpdump commands and filenames are supplementary examples rather than exact reconstructed historical capture commands.

### tcpdump Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with authorized elevated privileges |
| tcpdump | Capture network packets |
| -nn | Disable address and protocol/port name resolution |
| -i | Select the capture interface |
| -w | Write captured packets to a file |
| arp or icmp | Limit capture to ARP or ICMP traffic |

### Remove the Incorrect Host Route

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

This was the explicitly documented corrective command.

Route removal should be performed only after confirming the route is incorrect and the change is authorized.

### Verify the Corrected Route

```bash
ip route get 1.1.1.1
```

Confirm that Linux selects the intended gateway and interface.

This command was explicitly documented following the repair.

### Repeat the External Connectivity Test

```bash
ping -c 2 1.1.1.1
```

Verify restored external ICMP communication.

This command was explicitly documented following the repair.

### Inspect Routing Policy

```bash
ip rule show
```

Inspect routing-policy rules when ordinary route inspection does not explain the selected path.

No routing-policy modification was documented in this ticket.

---

## 24. Recommended Troubleshooting Methodology

The following methodology provides a reusable approach for investigating destination-specific IPv4 connectivity failures.

It is supplementary diagnostic guidance rather than a claim that every step was executed in this exact order during the original ticket.

### Step 1 — Verify IP Configuration

Confirm:

- Source IPv4 addresses.
- Subnet prefixes.
- Expected private network.
- Expected external network.
- Intended next-hop gateway.

### Step 2 — Verify Interface Availability

Inspect the relevant network interfaces.

Determine whether they are administratively enabled and operational.

### Step 3 — Reproduce the Reported Failure

Test the affected destination.

Record diagnostic messages, packet loss, and other observed symptoms.

### Step 4 — Establish the Scope

Compare:

- Local connectivity.
- Gateway connectivity.
- Connectivity to the affected external destination.
- Other relevant external destinations, when authorized.

Determine whether the failure is local, destination-specific, or more widespread.

### Step 5 — Inspect the Selected Route

Use ip route get to determine the actual path selected for the affected destination.

Inspect the outgoing interface, selected source address, and gateway.

### Step 6 — Inspect the Routing Table

Identify matching connected routes, host routes, and default routes.

Determine whether a more specific route is overriding the intended path.

### Step 7 — Capture Relevant Traffic

Capture ARP and ICMP traffic on the selected interface.

Repeat the affected connectivity test while capturing traffic.

### Step 8 — Analyze Neighbor Resolution

Determine whether the host is resolving:

- The correct local destination.
- The intended next-hop gateway.
- An unexpected remote destination.

Correlate the ARP target with the selected route.

### Step 9 — Identify the Root Cause

Use host configuration and packet evidence together.

Do not conclude that an interface is down or a gateway is unavailable solely because ARP requests remain unanswered.

### Step 10 — Apply the Targeted Correction

Remove or correct the identified incorrect route when authorized.

For this documented ticket, the corrective command was:

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

### Step 11 — Verify Correct Route Selection

Confirm the intended gateway, outgoing interface, and selected source IPv4 address.

### Step 12 — Repeat the Original Connectivity Test

Verify whether the original destination is now reachable.

### Step 13 — Capture Recovery Traffic

Verify successful next-hop ARP resolution and subsequent ICMP communication.

### Step 14 — Evaluate Persistence

Determine whether the incorrect route originated from runtime configuration or persistent network configuration.

This is a supplementary production consideration.

Persistent configuration verification was not independently established in the original guided ticket.

### Step 15 — Document the Ticket

Record:

- Initial symptoms.
- Scope of the failure.
- Original route selection.
- Incorrect ARP target.
- Root cause.
- Corrective action.
- Corrected route selection.
- Successful gateway resolution.
- Post-resolution connectivity results.
- Supporting evidence.
- Remaining evidence limitations.

---

## 25. Security Considerations

### Confidentiality

ARP and ordinary IPv4 ICMP communication do not inherently provide application-data encryption.

The supplied captures expose information including:

- Private IPv4 addresses.
- External test destination addresses.
- MAC addresses.
- ARP operation codes.
- ICMP message types.
- ICMP identifiers and sequence numbers.
- Packet timing.
- ICMP data bytes.

Both original packet captures were preserved without modification.

Technical evidence verification and public publication suitability remain separate considerations.

### Integrity

Unauthorized or incorrect routing changes can alter the path selected for network communication.

ARP also does not inherently authenticate the claimed IPv4-to-MAC address mapping.

No malicious route modification, ARP spoofing, traffic interception, or unauthorized activity was established in this ticket.

The documented root cause was an incorrect destination-specific route in a controlled homelab.

### Availability

An incorrect route can prevent communication with a specific destination even when network interfaces and local connectivity remain operational.

The documented failure affected reachability to the tested external IPv4 address.

Removing the incorrect route restored the intended path and successful ICMP communication.

### Least-Change Troubleshooting

The corrective action addressed the identified route directly.

No unnecessary firewall, DNS, interface, or unrelated service changes were documented.

### Supplementary Production Considerations

Depending on the environment, additional considerations may include:

- Authorized network configuration change management.
- Routing-table monitoring.
- Configuration backups.
- Route-change auditing.
- Persistent network configuration verification.
- Gateway availability monitoring.
- Post-change application testing.
- Documented rollback procedures.

These are supplementary recommendations rather than additional activities completed during the original guided ticket.

---

## 26. Key Technical Terminology

| Term | Full Meaning |
|---|---|
| ARP | Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| MAC | Media Access Control |
| NIC | Network Interface Card |
| NAT | Network Address Translation |
| OSI | Open Systems Interconnection |
| TTL | Time to Live |
| PCAP | Packet Capture |
| CLI | Command-Line Interface |
| CIDR | Classless Inter-Domain Routing |
| LPM | Longest Prefix Match |
| FCS | Frame Check Sequence |
| DNS | Domain Name System |
| NOC | Network Operations Center |

### Routing Table

A collection of routing information used to determine how packets should be delivered toward destination networks or hosts.

### Host Route

A route identifying a single destination address.

For IPv4, a host route uses a /32 prefix.

### Default Route

A route using the IPv4 destination prefix 0.0.0.0/0.

It provides a matching route when no more specific applicable route is selected.

### CIDR

Classless Inter-Domain Routing.

CIDR prefix notation identifies the number of leading address bits used to describe a network or route.

### Prefix Length

The number of leading bits used to identify an address prefix.

An IPv4 /32 prefix identifies one address.

An IPv4 /0 prefix matches every IPv4 destination.

### Longest Prefix Matching

The process of selecting the most specific matching destination prefix within the applicable routing table.

### Next Hop

The adjacent destination or router used for the next stage of packet delivery.

### Gateway

A router or gateway function that provides a path toward destinations outside the directly connected network.

### On-Link Destination

A destination treated as directly reachable through the selected local network interface.

### Route Metric

A route attribute that can influence selection among otherwise comparable routes.

### Source Address Selection

The process of selecting the local source IP address used for outgoing communication.

### ARP

Resolves IPv4 addresses to hardware addresses on applicable local networks.

### MAC Address

An identifier used for local data-link communication.

### Broadcast

Communication directed to all applicable recipients within a broadcast domain.

### Unicast

Communication directed to a specific destination.

### NAT

Network Address Translation.

A mechanism that translates network address information between network environments.

### ICMP

Supports IP-layer diagnostic and control messaging.

### TTL

An IPv4 header field that limits packet forwarding lifetime.

### EtherType

An Ethernet header field identifying the encapsulated protocol.

### FCS

Frame Check Sequence.

An Ethernet error-detection field whose presence in a capture depends on the capture mechanism and environment.

### tcpdump

A command-line packet capture and analysis utility.

### Wireshark

A graphical network protocol analyzer used to inspect captured network traffic.

### iproute2

A collection of Linux networking utilities that includes the ip command.

---

## 27. Key Troubleshooting Findings

- Successful local connectivity does not establish successful external connectivity.
- Operational interfaces do not guarantee correct route selection.
- A destination-specific route can affect one destination without causing a complete network outage.
- The ip route get command identifies the selected path toward a specific destination.
- A /32 IPv4 host route identifies one destination address.
- A /32 route is more specific than a /0 default route.
- Longest prefix matching explains why the incorrect host route took precedence.
- Route selection determines the outgoing interface and next-hop behavior.
- Incorrect route selection can produce a neighbor-resolution failure.
- An on-link route can cause Linux to ARP directly for the selected destination.
- A gateway-based route ordinarily requires resolution of the gateway's MAC address.
- The remote IPv4 destination and local Ethernet destination are separate addressing fields.
- The gateway's MAC address is not the remote system's MAC address.
- The failure capture contained three unanswered ARP requests for 1.1.1.1.
- The failure capture contained no ICMP packets.
- A terminal diagnostic must not be misrepresented as a captured ICMP packet.
- Removing the incorrect host route restored the intended gateway path.
- Successful gateway ARP resolution preceded successful ICMP communication.
- The successful capture contained six packets.
- The gateway ARP reply was recorded as 64 bytes.
- Captured frame lengths do not independently establish complete physical transmission details.
- Observed TTL values do not independently establish the complete external routing path.
- Successful ping does not establish DNS or application service availability.
- Runtime route removal does not independently establish persistent configuration.
- Host-level and packet-level evidence provide complementary diagnostic information.
- Original packet evidence should be preserved without unsupported modification.
- Technical conclusions should remain within the scope of the available evidence.

---

## 28. Relationship to INC-005

INC-005 and INC-006 demonstrate different underlying causes of unsuccessful ARP resolution.

### Incident Comparison

| Attribute | INC-005 | INC-006 |
|---|---|---|
| Primary Problem | Interface availability | Route selection |
| Destination Type | Local | External |
| Original Route | Correct | Incorrect |
| Interface Condition | Destination interface down | Both operational |
| ARP Target | Correct local destination | Incorrect remote destination |
| ARP Replies During Failure | None | None |
| Corrective Action | Restore interface | Remove incorrect route |
| Failure Packet Count | 3 | 3 |
| Success Packet Count | 8 | 6 |
| Final Outcome | Connectivity restored | Connectivity restored |

### INC-005

Server01 selected the correct route toward Server02.

However, Server02's private network interface was down.

The destination could not participate in the required ARP communication.

Restoring the interface corrected the underlying problem.

### INC-006

Server02's network interfaces remained operational.

However, an incorrect host route directed traffic toward the wrong interface.

Linux attempted to resolve the remote destination directly through ARP.

Removing the incorrect route restored the intended gateway path.

### Shared Troubleshooting Lesson

Both tickets produced unanswered ARP requests.

However, their underlying causes were different.

This demonstrates why packet observations must be correlated with host configuration rather than used to assign a root cause solely from a shared network symptom.

---

## 29. Technical Interview Review

### How Would You Explain This Ticket During an Interview?

I completed a guided troubleshooting ticket involving a destination-specific external IPv4 connectivity failure on an Ubuntu Server virtual machine.

Server02 could communicate normally with Server01 on the private lab network but could no longer reach 1.1.1.1.

The external ping test reported Destination Host Unreachable and 100% packet loss.

Because local connectivity and both network interfaces remained operational, I investigated the selected routing path.

I used ip route get 1.1.1.1 and identified that Linux was incorrectly directing traffic through enp0s8 using the private source address 192.168.50.20.

I captured ARP and ICMP traffic using tcpdump and analyzed the capture in Wireshark.

The failure capture showed Server02 repeatedly attempting to resolve 1.1.1.1 directly through ARP on the private network.

I identified an incorrect /32 host route directing that destination through enp0s8.

The route was more specific than a normal default route, which explains why it took precedence for that destination.

I removed the incorrect route using sudo ip route del 1.1.1.1/32 dev enp0s8.

I then used ip route get again and confirmed that Linux selected gateway 10.0.2.2 through enp0s3 with source address 10.0.2.15.

The post-resolution ping test succeeded with 0% packet loss.

Wireshark confirmed successful gateway ARP resolution followed by ICMP Echo Request/Reply communication with the tested external IPv4 address.

During subsequent portfolio verification, both original packet captures were directly inspected.

The failure capture contained three unanswered ARP requests.

The successful capture contained one ARP request, one ARP reply, two ICMP Echo Requests, and two ICMP Echo Replies.

The main lesson was that correct interface operation does not guarantee correct route selection. An incorrect Layer 3 routing decision can produce a Layer 2 neighbor-resolution failure.

---

### Why Did You Test Local Connectivity?

I needed to determine whether the failure affected the entire host or a particular destination.

Successful local communication established that Server02 retained connectivity with Server01.

### Why Did You Use ip route get?

It identifies the route Linux selects for a specific destination.

It helped me determine the selected outgoing interface, source IPv4 address, and applicable next-hop gateway.

### What Was Incorrect About the Original Route?

It directed traffic for 1.1.1.1 through the private enp0s8 interface without the intended gateway.

Linux consequently treated the remote destination as directly reachable.

### What Is a Host Route?

A route that identifies one specific destination address.

An IPv4 host route uses a /32 prefix.

### What Does /32 Mean?

All 32 IPv4 address bits are included in the prefix.

The prefix identifies one IPv4 address.

### What Does /0 Mean?

A /0 prefix contains no fixed destination address bits.

It matches every IPv4 destination and is used for the IPv4 default route.

### What Is Longest Prefix Matching?

It is the process of selecting the most specific matching destination prefix within the applicable routing table.

### Why Did the Incorrect Host Route Take Precedence?

The /32 route matched the specific destination and was more specific than a normal /0 default route.

### Would a Lower Default Route Metric Normally Override a Matching /32 Route?

No.

Within the same applicable routing table, longest prefix matching ordinarily takes precedence over metrics used to compare otherwise comparable routes.

### What Is an On-Link Destination?

A destination treated as directly reachable through the selected local network interface.

### Why Was Linux Sending ARP Requests for 1.1.1.1?

The incorrect host route caused Linux to treat 1.1.1.1 as directly reachable through enp0s8.

Linux therefore attempted to resolve the destination's hardware address directly.

### Why Were Those ARP Requests Unsuccessful?

The remote destination was not reachable as an ordinary directly connected neighbor on the private lab network.

No corresponding ARP reply appeared in the supplied failure capture.

### Did the ARP Requests Alone Establish the Root Cause?

No.

They established the unexpected neighbor-resolution behavior.

The documented route inspection and incorrect host route established the underlying cause.

### What Is a Next Hop?

The adjacent destination or router used for the next stage of packet delivery.

### Which MAC Address Should Be Resolved for a Remote Destination?

For an ordinary gateway-based IPv4 Ethernet route, the host resolves the selected local next-hop gateway's MAC address.

### What Was the Correct Next-Hop Gateway?

```text
10.0.2.2
```

### What Was the Correct Outgoing Interface?

```text
enp0s3
```

### What Was the Correct Source IPv4 Address?

```text
10.0.2.15
```

### How Did You Correct the Failure?

I removed the incorrect host route using:

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

### Why Did You Remove the Route Instead of Restarting the Interface?

The interfaces remained operational.

The identified problem involved route selection rather than interface availability.

Removing the incorrect route addressed the underlying cause directly.

### Did You Need to Add a Replacement Default Route?

No replacement default route was documented.

Removing the incorrect host route restored the intended existing gateway path.

### Did You Modify DNS Configuration?

No DNS modification was documented.

The affected connectivity test used a literal IPv4 address and did not require DNS resolution.

### Did You Modify Firewall Rules?

No firewall modification was documented.

The identified root cause was an incorrect destination-specific route.

### Did You Modify Netplan?

No Netplan modification was documented as part of the repair.

### Does ip route del Guarantee Persistent Configuration?

No.

It modifies the runtime routing table.

Persistent configuration depends on the system's network configuration and management mechanisms.

### What Does NAT Stand For?

Network Address Translation.

### Why Was NAT Relevant to This Ticket?

Server02 used a VirtualBox NAT interface for its intended external connectivity.

The incorrect route directed traffic through the private interface instead.

### What Was the Gateway's MAC Address?

```text
52:54:00:12:35:00
```

### Was That the MAC Address of 1.1.1.1?

No.

It was the observed local virtual gateway's MAC address.

### What Is the Difference Between the Ethernet and IPv4 Destination?

The Ethernet destination identifies the local next hop.

The IPv4 destination identifies the intended network-layer destination.

In the successful capture, the Ethernet destination was the gateway's MAC address while the IPv4 destination was 1.1.1.1.

### Why Did You Use tcpdump?

It allowed me to capture relevant ARP and ICMP traffic on the selected Linux network interface.

### Why Did You Use Wireshark?

It allowed me to inspect the ARP target during the failure and verify successful gateway resolution and ICMP communication following the repair.

### Was Destination Host Unreachable Captured as an ICMP Packet?

No.

It was a Linux terminal diagnostic.

The supplied failure PCAP contains three ARP requests and no ICMP packets.

### How Many Packets Were in the Failure Capture?

Three packets.

All three were broadcast ARP requests targeting 1.1.1.1.

### How Many Packets Were in the Successful Capture?

Six packets:

- One ARP request.
- One ARP reply.
- Two ICMP Echo Requests.
- Two ICMP Echo Replies.

### What Does the Successful ARP Exchange Establish?

It establishes successful resolution of the intended local gateway's hardware address.

### How Did You Verify the Repair?

I confirmed the corrected route selection, successful gateway ARP resolution, and successful external ICMP communication.

The post-resolution ping test reported 0% packet loss.

### Does Successful Ping Prove DNS Works?

No.

DNS resolution requires separate verification.

### Does Successful Ping Prove HTTPS Works?

No.

HTTPS requires separate transport-layer and application-layer verification.

### Does the Returned TTL of 64 Prove There Were No Intermediate Routers?

No.

The observed TTL in the virtualized NAT-side capture does not independently establish the complete external path.

### What Is the Difference Between INC-005 and INC-006?

INC-005 involved an unavailable destination interface despite correct route selection.

INC-006 involved incorrect route selection despite operational network interfaces.

Both produced unsuccessful ARP resolution, but the underlying causes were different.

### What Would You Investigate if Removing the Route Did Not Restore Connectivity?

I would verify the selected route again, inspect the gateway configuration, verify neighbor resolution, and capture traffic on the intended interface.

Depending on the observations, I would investigate routing policy, NAT connectivity, firewall configuration, and upstream network availability.

These are supplementary troubleshooting considerations rather than additional actions performed during the original ticket.

### Why Is This Ticket Relevant to NOC Work?

It demonstrates structured fault isolation, destination-specific routing analysis, next-hop verification, packet analysis, and evidence-based restoration of connectivity.

### Why Is This Ticket Relevant to Network Engineering?

It demonstrates longest prefix matching, host routes, gateway selection, Layer 2 and Layer 3 addressing, and the relationship between routing decisions and neighbor resolution.

### Why Is This Ticket Relevant to Linux Administration?

It demonstrates Linux route inspection, runtime routing-table management, interface identification, packet capture, and post-resolution verification.

---

## 30. Skills Demonstrated

### Network Troubleshooting

- IPv4 connectivity testing.
- Local versus external connectivity isolation.
- Destination-specific fault isolation.
- Routing-path analysis.
- Host route identification.
- Longest prefix matching interpretation.
- Next-hop gateway analysis.
- Layer 2 and Layer 3 fault isolation.
- Targeted connectivity restoration.

### Linux Administration

- Linux command-line diagnostics.
- iproute2 networking utilities.
- Routing information inspection.
- Destination-specific route inspection.
- Runtime route removal.
- Network interface identification.
- Source IPv4 address interpretation.
- ICMP connectivity testing.

### Packet Analysis

- tcpdump packet capture.
- Wireshark protocol analysis.
- Ethernet source and destination inspection.
- ARP request/reply interpretation.
- Incorrect ARP target identification.
- Gateway ARP resolution analysis.
- IPv4 packet inspection.
- ICMP Echo Request/Reply correlation.
- Host-level and packet-level evidence correlation.

### Virtualized Networking

- VirtualBox Internal Network interpretation.
- VirtualBox NAT interface identification.
- Private versus external interface differentiation.
- Virtual gateway identification.
- Guest-side packet analysis.
- NAT-side evidence interpretation.

### Subsequent Portfolio Evidence Verification

- Direct raw PCAP inspection.
- Complete packet-count verification.
- Ethernet address verification.
- ARP sender and target field verification.
- ARP operation-code verification.
- ICMP identifier verification.
- ICMP sequence-number verification.
- ICMP type and code verification.
- IPv4 TTL verification.
- ICMP request/reply data comparison.
- Packet timestamp comparison.
- Captured frame length reconciliation.
- PCAP file size reconciliation.
- Original packet evidence preservation.

These subsequent evidence-verification activities are distinguished from the original guided troubleshooting ticket.

### Security and IT Operations

- Availability-focused troubleshooting.
- Least-change corrective actions.
- Routing configuration integrity awareness.
- Evidence integrity awareness.
- Evidence confidentiality awareness.
- Structured technical troubleshooting.
- Root-cause analysis.
- Post-resolution verification.
- Technical troubleshooting ticket documentation.

---

## 31. Portfolio Evidence

The corrected guided portfolio evidence document contains four numbered screenshots associated with this ticket.

### Screenshot #16 — Routing Path Failure Linux Evidence

This exhibit demonstrates:

- Failed external connectivity testing.
- Destination Host Unreachable.
- 100% packet loss when testing 1.1.1.1.
- Continued successful communication with Server01.
- The distinction between local and external connectivity.

### Evidence Attribution

The screenshot establishes that the external destination was unreachable while local connectivity remained operational.

The screenshot does not independently establish the complete routing-table configuration.

---

### Screenshot #17 — Routing Path Repair and Connectivity Verification

This exhibit demonstrates:

- Corrected destination-specific route selection.
- Gateway 10.0.2.2.
- Outgoing interface enp0s3.
- Selected source IPv4 address 10.0.2.15.
- Successful external ICMP communication.
- 0% packet loss.

### Documented Corrected Route

```text
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

### Evidence Attribution

The original guided incident documentation establishes the following corrective command:

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

The route removal command itself is not pictured in Screenshot #17.

The screenshot establishes the corrected route selection and successful connectivity following the documented repair.

---

### Screenshot #18 — Incorrect Route ARP Packet Analysis

This exhibit demonstrates:

- Three broadcast ARP requests.
- Server02's private IPv4 address as the sender.
- 1.1.1.1 as the unresolved target.
- No corresponding ARP reply.
- Incorrect direct neighbor-resolution behavior.

### Raw PCAP Correlation

The supplied failure capture contains:

- Three complete packet records.
- Three broadcast Ethernet ARP requests.
- Source MAC 08:00:27:d3:71:b3.
- Source IPv4 192.168.50.20.
- Target IPv4 1.1.1.1.
- No ARP replies.
- No IPv4 packets.
- No ICMP packets.
- A recorded duration of 2.044958 seconds.

### Evidence Limitation

The unanswered requests establish unsuccessful resolution of the remote destination during the captured interval.

The documented route inspection and route removal establish the specific underlying routing problem.

---

### Screenshot #19 — Correct Gateway and ICMP Path Verification

This exhibit demonstrates:

- Successful ARP resolution of gateway 10.0.2.2.
- The gateway's MAC address.
- Server02's NAT-side IPv4 address.
- Successful ICMP Echo Request/Reply communication.
- Restored connectivity to the tested external IPv4 destination.

### Raw PCAP Correlation

The supplied successful capture contains:

- Six complete packet records.
- One ARP request.
- One ARP reply.
- Two ICMP Echo Requests.
- Two ICMP Echo Replies.
- Gateway MAC 52:54:00:12:35:00.
- Server02 NAT MAC 08:00:27:e1:e4:d6.
- A recorded duration of 1.051651 seconds.

### Evidence Attribution

The screenshot demonstrates successful next-hop resolution and external ICMP communication following the documented route correction.

The complete six-packet sequence is independently established by the supplied successful PCAP.

The screenshot and PCAP do not independently establish DNS resolution, HTTPS connectivity, application availability, or the complete external routing path.

---

### Raw Evidence Files

- `Scenario_06_Routing_Path_Failure(1).pcap`
- `Scenario_06_Routing_Path_Success(1).pcap`

### Evidence Summary

| Evidence | Supported Observation |
|---|---|
| Guided Incident Documentation | Troubleshooting and repair sequence |
| Screenshot #16 | External failure and successful local connectivity |
| Screenshot #17 | Corrected route and successful external ping |
| Screenshot #18 | Unanswered ARP requests for remote destination |
| Screenshot #19 | Successful gateway ARP and ICMP communication |
| Failure PCAP | Three broadcast ARP requests |
| Success PCAP | Six-packet successful communication sequence |
| Both PCAPs | Verified interface and gateway MAC addresses |
| Success PCAP | Two successful ICMP request/reply pairs |

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Documentation | Reviewed |
| Repository Markdown | Reviewed and reconciled |
| Screenshots #16–19 | Previously visually reviewed |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Total Packet Records | 9 — verified |
| Final Repository Evidence Placement | Pending verification |

Both original supplied PCAPs remain available within the corrected master archive.

No unverified GitHub evidence download path is provided.

---

## 32. Source Documentation

This ticket is supported by the following corrected Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

### Raw Evidence Sources

- `Scenario_06_Routing_Path_Failure(1).pcap`
- `Scenario_06_Routing_Path_Success(1).pcap`

### Guided Incident Documentation

The guided incident document establishes:

- Failed external connectivity to 1.1.1.1.
- Continued successful local connectivity.
- Operational network interfaces.
- Destination Host Unreachable.
- 100% initial ping packet loss.
- Use of ip route get.
- Incorrect route selection through enp0s8.
- Selected source IPv4 address 192.168.50.20.
- Use of tcpdump and Wireshark.
- Three unanswered ARP requests for 1.1.1.1.
- Identification of the incorrect destination-specific route.
- The documented route removal command.
- Restored gateway selection through enp0s3.
- Selected source IPv4 address 10.0.2.15.
- Successful gateway ARP resolution.
- Successful external ICMP communication.
- 0% post-resolution ping packet loss.

### Guided Portfolio Evidence Documentation

The portfolio evidence document establishes:

- Screenshot #16 — Routing Path Failure Linux Evidence.
- Screenshot #17 — Routing Path Repair and Connectivity Verification.
- Screenshot #18 — Incorrect Route ARP Packet Analysis.
- Screenshot #19 — Correct Gateway and ICMP Path Verification.
- The distinction between local and external connectivity.
- The distinction between the documented route removal and pictured post-repair verification.
- The correlation between incorrect route selection and unexpected ARP behavior.
- The correlation between corrected route selection and successful gateway resolution.

### Subsequent Raw PCAP Verification

The supplied captures independently establish:

- Complete packet counts.
- Complete captured frame lengths.
- Complete PCAP file sizes.
- Ethernet source and destination addresses.
- ARP sender and target fields.
- ARP operation codes.
- Three verified interface and gateway MAC addresses.
- Three unanswered failure requests.
- Absence of ICMP packets in the failure capture.
- One successful gateway ARP exchange.
- Two successful ICMP request/reply pairs.
- ICMP identifiers and sequence numbers.
- ICMP types and codes.
- IPv4 TTL values.
- ICMP data lengths.
- Matching ICMP request/reply data.
- Request/reply timestamp differences.
- Complete capture durations.

General routing explanations, supplementary diagnostic commands, additional display filters, security considerations, and interview preparation material are distinguished from explicitly documented troubleshooting actions.

---

## 33. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-002 — ARP Request/Reply](../foundational-exercises/FND-002-arp-request-reply.md)
- [FND-003 — ICMP Echo Request/Reply](../foundational-exercises/FND-003-icmp-echo-request-reply.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [INC-003 — SSH Public-Key Authentication Failure](INC-003-ssh-authentication-failure.md)
- [INC-004 — HTTP 403 Forbidden](INC-004-http-403-forbidden.md)
- [INC-005 — Host Reachability / ARP Failure](INC-005-host-reachability-arp-failure.md)
- [Linux and Wireshark Troubleshooting](../README.md)

### Relationship to FND-002

FND-002 demonstrates successful foundational ARP request/reply communication.

INC-006 applies those concepts to an incorrect next-hop resolution problem caused by a destination-specific routing error.

### Relationship to FND-003

FND-003 demonstrates successful foundational ICMP Echo Request/Reply communication.

INC-006 demonstrates how incorrect route selection can prevent normal IPv4 delivery and how restoring the correct gateway path allows ICMP communication to resume.

### Relationship to INC-001

INC-001 demonstrates TCP service reachability problems.

INC-006 demonstrates an incorrect routing decision that prevents normal communication with the affected destination before transport-layer service verification can occur.

### Relationship to INC-002

INC-002 demonstrates unsuccessful DNS resolution despite underlying IP connectivity.

INC-006 demonstrates an IPv4 routing failure that does not require DNS resolution to reproduce.

### Relationship to INC-003

INC-003 demonstrates unsuccessful SSH authentication despite successful TCP connectivity and SSH transport negotiation.

INC-006 demonstrates a lower-layer routing and next-hop resolution failure.

### Relationship to INC-004

INC-004 demonstrates unsuccessful HTTP resource access despite operational TCP communication.

INC-006 demonstrates a failure involving the selected network path before application communication can be established.

### Relationship to INC-005

INC-005 demonstrates failed ARP resolution caused by an unavailable destination interface.

INC-006 demonstrates failed ARP resolution caused by an incorrect routing decision.

Both tickets emphasize the importance of correlating packet observations with host-level configuration.

These exercises collectively demonstrate structured troubleshooting across multiple network and application layers.

The foundational exercises and guided troubleshooting tickets remain separately classified.

---

## 34. Scope and Limitations

This ticket represents completed guided troubleshooting within a controlled Linux homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by Original Documentation

- Failed external connectivity to 1.1.1.1.
- Continued successful local connectivity.
- Operational network interfaces.
- Destination Host Unreachable.
- 100% initial ping packet loss.
- Incorrect route selection through enp0s8.
- Selected private source IPv4 address.
- Three unanswered ARP requests.
- Identification of the incorrect destination-specific route.
- The documented route removal command.
- Restored gateway selection through enp0s3.
- Successful gateway ARP resolution.
- Successful external ICMP communication.
- 0% post-resolution ping packet loss.

### Established by Supplied Raw PCAPs

- Three failure packet records.
- Six success packet records.
- Complete captured frame lengths.
- Complete PCAP file sizes.
- Three interface and gateway MAC addresses.
- Ethernet broadcast and unicast destinations.
- ARP operation codes.
- ARP sender and target fields.
- Three unanswered broadcast ARP requests.
- Absence of ICMP packets in the failure capture.
- One successful gateway ARP exchange.
- Two successful ICMP request/reply pairs.
- ICMP identifiers and sequence numbers.
- ICMP types and codes.
- IPv4 TTL values.
- ICMP data lengths.
- Matching ICMP request/reply data.
- Request/reply timestamp differences.
- Complete capture durations.

### Not Independently Established

The available evidence does not independently establish:

- The complete original routing-table transcript.
- Every exact historical diagnostic command.
- Complete original tcpdump capture commands.
- The original mechanism that introduced the incorrect route.
- Persistent route configuration across future reboots.
- Every internal Linux neighbor-state transition.
- Exact configured neighbor retransmission timers.
- Complete operating system packet queuing behavior.
- Independent mathematical validation of every packet checksum.
- Complete physical Ethernet transmission sizes.
- Presence or absence of an Ethernet FCS in the 64-byte ARP reply.
- The complete external NAT translation state.
- The translated external source IPv4 address.
- Every intermediate external routing hop.
- The complete external network topology.
- Additional routing changes.
- Additional firewall changes.
- DNS configuration changes.
- Netplan modifications.
- Additional service restarts.
- IPv6 connectivity.
- DNS service availability.
- SSH service availability.
- HTTP or HTTPS service availability.
- Reachability to every external destination.
- Long-term external network performance.
- Production service availability.
- Malicious routing or ARP activity.
- Byte-for-byte equivalence with separately retained historical captures.

The supplied PCAPs were directly inspected during subsequent portfolio verification.

The original Wireshark exercise was not repeated.

Supplementary diagnostic commands, routing explanations, security recommendations, and interview preparation material do not represent additional completed troubleshooting activities.

---

## 35. Final Status

| Category | Status |
|---|---|
| Ticket Status | Completed — Resolution Verified |
| Classification | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Root Cause | Incorrect destination-specific host route |
| Incorrect Route | 1.1.1.1/32 through enp0s8 |
| Original Local Connectivity | Operational |
| Original Network Interfaces | Operational |
| Original External Connectivity | Failed |
| Original Ping Packet Loss | 100% |
| Original ARP Target | 1.1.1.1 |
| Corrective Action | Incorrect route removal |
| Corrected Gateway | 10.0.2.2 |
| Corrected Interface | enp0s3 |
| Corrected Source IPv4 | 10.0.2.15 |
| Gateway MAC | 52:54:00:12:35:00 |
| Post-Repair ARP Resolution | Successful |
| Post-Repair ICMP Connectivity | Successful |
| Post-Repair Ping Packet Loss | 0% |
| Tested External IPv4 Connectivity | Restored |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Failure Packet Count | 3 — verified |
| Success Packet Count | 6 — verified |
| Repository Evidence Publication | Pending final verification |

### Technical Outcome

An incorrect destination-specific IPv4 host route was identified as the underlying cause of Server02's external connectivity failure.

The incorrect /32 route caused Linux to select the private enp0s8 interface and treat the remote destination 1.1.1.1 as directly reachable.

The supplied failure capture independently confirms three unanswered broadcast ARP requests for the remote destination, with no IPv4 or ICMP packets present.

Removing the incorrect route restored the intended gateway path through 10.0.2.2 on enp0s3.

The supplied successful capture independently confirms successful gateway ARP resolution followed by two ICMP Echo Request/Reply pairs.

The complete successful capture contains six packets.

The documented post-resolution connectivity test reported 0% packet loss.

This ticket demonstrates structured, evidence-based troubleshooting across Linux routing management, destination-specific route selection, longest prefix matching, Ethernet next-hop resolution, ARP analysis, ICMP diagnostics, packet analysis, targeted corrective action, and post-resolution connectivity verification.

It represents a completed guided homelab troubleshooting ticket rather than an independent or production incident.
