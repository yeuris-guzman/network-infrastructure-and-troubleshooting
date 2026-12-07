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

This guided troubleshooting exercise demonstrates structured investigation of a destination-specific external IPv4 connectivity failure despite operational local connectivity and network interfaces.

The investigation combines Linux connectivity testing, routing-table interpretation, destination-specific route inspection, ARP and ICMP packet analysis, corrective route removal, and post-resolution connectivity verification.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Affected Host | Ubuntu-Server02 |
| Local Test Host | Ubuntu-Server01 |
| Server01 Private IPv4 Address | 192.168.50.10/24 |
| Server02 Private IPv4 Address | 192.168.50.20/24 |
| Private IPv4 Subnet | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| Private Network Type | VirtualBox Internal Network |
| Private Network Name | labnet |
| External Network Interface | enp0s3 |
| External Network Type | VirtualBox NAT |
| Server02 NAT IPv4 Address | 10.0.2.15/24 |
| NAT Gateway | 10.0.2.2 |
| External Test Destination | 1.1.1.1 |
| Neighbor Resolution Protocol | ARP |
| Connectivity Test Protocol | ICMP |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Server02 uses separate network interfaces for private lab communication and external connectivity through VirtualBox NAT.

The private interface provides communication with Server01 over the internal lab network.

The NAT interface provides the intended path toward external IPv4 destinations.

The exercise investigates a routing failure affecting the external test destination rather than a complete network interface outage.

---

## 1. Reported Issue

Server02 could communicate normally with Server01 on the private lab network but could no longer reach the following external IPv4 destination:

```text
1.1.1.1
```

Both network interfaces remained operational.

The troubleshooting objectives were to:

- Establish the scope of the connectivity failure.
- Compare local and external connectivity.
- Inspect the selected route toward the affected destination.
- Identify the outgoing interface and selected source IPv4 address.
- Capture and analyze ARP and ICMP traffic.
- Determine why the external destination was being treated as directly reachable.
- Identify the incorrect destination-specific route.
- Remove the incorrect route.
- Verify the restored next-hop gateway and outgoing interface.
- Verify successful gateway ARP resolution.
- Verify restored external ICMP communication.
- Correlate host-level and packet-level evidence.

---

## 2. Initial Assessment

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Local Connectivity to Server01 | Operational |
| Private Network Interface | Operational |
| NAT Network Interface | Operational |
| External Destination | 1.1.1.1 |
| External Connectivity Test | Failed |
| Linux Diagnostic Message | Destination Host Unreachable |
| Initial Ping Packet Loss | 100% |
| Selected Outgoing Interface | enp0s8 |
| Selected Source IPv4 Address | 192.168.50.20 |
| ARP Target | 1.1.1.1 |
| ARP Replies | None observed |

The initial symptoms established that the failure affected the tested external destination while local communication remained operational.

The continued availability of both interfaces justified investigating route selection rather than immediately restarting network interfaces or modifying firewall configuration.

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
| `ping` | Test IP reachability using ICMP Echo messages |
| `-c 3` | Limit the test to three Echo Request attempts |
| `1.1.1.1` | Specify the external IPv4 destination |

### Documented Diagnostic Result

```text
Destination Host Unreachable
```

The connectivity test reported 100% packet loss.

Communication with Server01 at 192.168.50.10 remained successful.

The exact original local ping command and packet-count option are not specified in the primary source.

### Connectivity Scope

| Test | Result |
|---|---|
| Server02 to Server01 | Successful |
| Server02 to 1.1.1.1 | Failed |
| Both Network Interfaces | Operational |

These observations established that the problem was not a complete loss of network connectivity.

The external connectivity test used a literal IPv4 address, so DNS resolution of the destination was unnecessary.

This does not independently establish that DNS services were tested or operational.

The Destination Host Unreachable message represents documented host-level diagnostic evidence.

It does not independently establish that an ICMP Destination Unreachable packet was present in the saved failure capture.

For similar incidents, IP addressing, subnet configuration, and interface state should be verified before proceeding with additional routing diagnostics.

Corresponding supplementary commands are included later in this ticket.

---

### Step 2 — Inspect the Selected Route

The route selected by Linux for the affected external destination was inspected using:

```bash
ip route get 1.1.1.1
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ip` | Inspect or manage Linux networking configuration |
| `route` | Access routing information |
| `get` | Determine the selected route toward a destination |
| `1.1.1.1` | Specify the affected external destination |

### Documented Incorrect Route Selection

```text
1.1.1.1 dev enp0s8 src 192.168.50.20
```

### Route Interpretation

| Parameter | Observed Value |
|---|---|
| Destination | 1.1.1.1 |
| Outgoing Interface | enp0s8 |
| Selected Source IPv4 Address | 192.168.50.20 |
| Next-Hop Gateway | Not specified in the selected route |
| Route Behavior | Destination treated as directly reachable |
| Intended External Interface | enp0s3 |

The selected route incorrectly directed traffic toward the private lab network.

Linux was treating 1.1.1.1 as directly reachable through enp0s8 instead of selecting the intended gateway through enp0s3.

The route inspection provided host-level evidence of an incorrect destination-specific routing decision.

---

### Step 3 — Capture and Analyze ARP and ICMP Traffic

ARP and ICMP traffic was captured on Server02's private interface, enp0s8, using tcpdump.

The resulting packet observations were analyzed in Wireshark.

The original guided troubleshooting document confirms tcpdump usage but does not specify the exact original capture command.

### Documented ARP Request

```text
Who has 1.1.1.1? Tell 192.168.50.20
```

The original guided troubleshooting document establishes that the failure capture contained three unanswered broadcast ARP requests for 1.1.1.1.

### Documented Packet Findings

| Verification Item | Result |
|---|---|
| Capturing Device | Server02 |
| Capture Interface | enp0s8 |
| ARP Sender IPv4 Address | 192.168.50.20 |
| ARP Target IPv4 Address | 1.1.1.1 |
| ARP Delivery Type | Broadcast |
| Documented ARP Requests | 3 |
| Corresponding ARP Replies | None observed |

The packet observations established that Server02 was attempting to resolve the external destination directly through ARP on its private network.

This behavior was consistent with the incorrect route selected by Linux.

The original source establishes three unanswered ARP requests but does not explicitly establish the complete failure capture inventory or the absence of every other protocol.

Exact packet counts beyond the documented ARP observations require original PCAP verification.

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

The /32 prefix identifies a single IPv4 destination.

The incorrect route caused Linux to treat 1.1.1.1 as directly reachable through the private interface.

This prevented the intended next-hop gateway path from being selected for the affected destination.

The complete original routing-table output is not reproduced because the primary source does not provide a complete routing-table transcript.

The existence of the incorrect host route is supported by the documented routing diagnosis and corrective route-removal command.

---

## 4. Root Cause Analysis

### Identified Root Cause

An incorrect destination-specific IPv4 host route directed traffic for 1.1.1.1 through Server02's private network interface, enp0s8.

Linux consequently attempted to resolve the external destination directly through ARP instead of forwarding traffic toward its intended next-hop gateway.

The unanswered ARP requests prevented normal unicast IPv4 communication with the tested external destination.

### Supporting Evidence

- Local connectivity with Server01 remained operational.
- Both network interfaces remained operational.
- The external ping test reported 100% packet loss.
- Linux reported Destination Host Unreachable.
- The selected route incorrectly identified enp0s8.
- The selected source IPv4 address was 192.168.50.20.
- Wireshark showed three unanswered broadcast ARP requests for 1.1.1.1.
- An incorrect destination-specific host route was identified.
- Removing the incorrect route restored the intended gateway path.
- Gateway ARP resolution succeeded after the repair.
- ICMP communication with the external destination resumed.

### Root Cause Classification

| Category | Finding |
|---|---|
| Local IPv4 Connectivity | Operational |
| Network Interface Availability | Operational |
| External Route Selection | Incorrect |
| Selected Private Interface | Inappropriate for the external destination |
| Direct ARP Resolution of External Destination | Unsuccessful |
| Intended Gateway Path | Not selected during the failure |
| Primary Root Cause | Incorrect destination-specific host route |

The original failure was not established as a default gateway outage, DNS failure, interface outage, external server outage, or firewall restriction.

The documented root cause was an incorrect routing decision affecting the specific external destination.

---

## 5. IPv4 Route Selection and Longest-Prefix Matching

Linux uses routing information to determine the appropriate path toward an IPv4 destination.

Within the applicable routing table, longest-prefix matching favors the most specific matching destination prefix.

### Common IPv4 Route Prefixes

| Route Type | Example | Prefix Length |
|---|---|---|
| Default Route | 0.0.0.0/0 | /0 |
| Subnet Route | 192.168.50.0/24 | /24 |
| Host Route | 1.1.1.1/32 | /32 |

A /32 host route identifies one IPv4 destination.

A /0 default route provides a less-specific match for destinations without a more-specific applicable route.

### Illustrative Route Comparison

```text
Destination: 1.1.1.1

Matching route A:
1.1.1.1/32 dev enp0s8

Matching route B:
default via 10.0.2.2 dev enp0s3

Within the applicable routing table,
the /32 route is more specific than /0.
```

This example illustrates why an incorrect host route can override an otherwise appropriate default route.

It is not presented as a complete reproduction of the original routing table.

### Routing Policy Considerations

Linux routing policy rules can influence which routing table is consulted.

Route selection can therefore involve:

- Routing policy rules.
- Applicable routing tables.
- Destination prefix specificity.
- Route metrics and preferences.
- Selected outgoing interfaces.
- Next-hop gateway information.
- Source address selection.

Longest-prefix matching should be interpreted within the applicable routing-table and policy context.

The original exercise establishes that removing the incorrect host route restored the intended gateway path.

It does not establish that every routing table or policy rule was independently inspected.

---

## 6. Directly Connected and Gateway-Based Communication

### Directly Connected Destination

When an IPv4 destination is treated as directly reachable over Ethernet, the host normally attempts to resolve that destination's hardware address.

### Remote Destination Through a Gateway

When the selected route identifies a next-hop gateway, the host normally resolves the gateway's hardware address rather than the remote destination's hardware address.

### Address Resolution Comparison

| Characteristic | Direct Destination | Remote Destination via Gateway |
|---|---|---|
| ARP Target | Destination IPv4 address | Next-hop gateway IPv4 address |
| Ethernet Destination | Destination host MAC | Next-hop gateway MAC |
| IPv4 Destination | Intended destination | Intended remote destination |
| Gateway Forwarding | Not required for direct delivery | Required for the selected remote path |

The incorrect route caused Linux to apply directly connected destination behavior to 1.1.1.1.

The corrected route restored gateway-based communication.

ARP is a local-link protocol and does not independently discover the physical MAC address of a remote Internet endpoint.

---

## 7. Resolution

The incorrect destination-specific host route was removed from Server02.

### Documented Corrective Command

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `ip` | Manage Linux networking configuration |
| `route` | Access routing configuration |
| `del` | Remove the specified route |
| `1.1.1.1/32` | Identify the incorrect destination-specific host route |
| `dev enp0s8` | Identify the associated private interface |

Removing the incorrect route allowed Linux to select the intended gateway path toward the external destination.

### Resolution Scope

The documented corrective action removed the incorrect active route.

The original guided troubleshooting document does not establish additional corrective actions involving:

- Default gateway replacement.
- Static ARP entry creation.
- Neighbor-table flushing.
- Network interface restart.
- Firewall configuration changes.
- DNS configuration changes.
- Netplan configuration changes.
- VirtualBox network attachment changes.
- System reboot.

No additional corrective actions are attributed to the original exercise.

---

## 8. Post-Resolution Route Verification

After removing the incorrect route, the selected path was inspected again.

### Documented Verification Command

```bash
ip route get 1.1.1.1
```

### Documented Corrected Route Selection

```text
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

### Corrected Route Interpretation

| Parameter | Corrected Value |
|---|---|
| Destination | 1.1.1.1 |
| Next-Hop Gateway | 10.0.2.2 |
| Outgoing Interface | enp0s3 |
| Selected Source IPv4 Address | 10.0.2.15 |
| Network Path | VirtualBox NAT |
| Route Selection | Restored |

### Before and After Comparison

| Attribute | Before Resolution | After Resolution |
|---|---|---|
| Destination | 1.1.1.1 | 1.1.1.1 |
| Outgoing Interface | enp0s8 | enp0s3 |
| Selected Source IPv4 | 192.168.50.20 | 10.0.2.15 |
| Next-Hop Gateway | Not specified | 10.0.2.2 |
| Destination Treatment | Directly reachable | Reachable through gateway |
| Route Selection | Incorrect | Corrected |

The corrected route established that Linux was selecting the intended outgoing interface and next-hop gateway.

Subsequent ARP and ICMP verification provided additional evidence that the corrected path was operational.

---

## 9. Post-Resolution Connectivity Verification

After verifying the corrected route, external connectivity was tested again.

### Documented Verification Command

```bash
ping -c 2 1.1.1.1
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ping` | Test IP reachability using ICMP Echo messages |
| `-c 2` | Limit the test to two Echo Request attempts |
| `1.1.1.1` | Specify the external test destination |

### Documented Verification Results

| Verification Item | Result |
|---|---|
| External Destination | 1.1.1.1 |
| Ping Test Count | 2 |
| Packet Loss | 0% |
| ICMP Echo Replies | Successfully received |
| Tested External Connectivity | Restored |

The original guided troubleshooting document confirms that the subsequent connectivity test succeeded with 0% packet loss.

The exact original minimum, average, maximum, and deviation values from the ping output are not reproduced because the primary source does not establish those statistics.

Successful communication with the tested destination does not independently establish connectivity to every external destination or the availability of every external application service.

---

## 10. Post-Resolution Gateway ARP Verification

After correcting the route, the repaired traffic was captured and analyzed in Wireshark.

The original guided troubleshooting document establishes that Server02 resolved the intended gateway through ARP.

### Documented Gateway

```text
10.0.2.2
```

### Documented ARP Verification Results

| Verification Item | Result |
|---|---|
| Source Device | Server02 |
| Intended Outgoing Interface | enp0s3 |
| Selected Source IPv4 Address | 10.0.2.15 |
| ARP Target | 10.0.2.2 |
| Gateway ARP Resolution | Successful |
| Direct ARP for External Destination | No longer required by the corrected route |

### Conceptual Gateway Resolution Flow

```text
Server02                         NAT Gateway
10.0.2.15                        10.0.2.2

    ARP Request -------------------->
    Who has 10.0.2.2?

        <------------------- ARP Reply
        Gateway hardware address

    Next-hop MAC resolved
```

This diagram illustrates the documented gateway-resolution relationship.

It does not reproduce exact captured MAC addresses, packet timestamps, frame lengths, or the complete successful capture inventory.

The exact gateway MAC address recorded in the historical repository analysis requires original PCAP verification.

---

## 11. Wireshark Failure Capture Analysis

The original guided troubleshooting document establishes three unanswered broadcast ARP requests for the external destination.

### Source-Confirmed Failure Observations

| Protocol or Event | Documented Result |
|---|---|
| Capture Interface | enp0s8 |
| ARP Sender IPv4 Address | 192.168.50.20 |
| ARP Target IPv4 Address | 1.1.1.1 |
| Broadcast ARP Requests | 3 |
| Corresponding ARP Replies | 0 |
| External Connectivity Test | Failed |

### Conceptual Failure Communication

```text
Server02                    Private Lab Network
192.168.50.20               enp0s8

    ARP Request -------------------->
    Who has 1.1.1.1?

    No reply

    ARP Request -------------------->
    Who has 1.1.1.1?

    No reply

    ARP Request -------------------->
    Who has 1.1.1.1?

    No reply

    External destination unreachable
```

The three unanswered ARP requests are explicitly supported by the primary source.

The complete packet inventory, exact packet timestamps, Ethernet frame lengths, retry intervals, and full ARP header values require original capture verification.

### Failure Interpretation

The packet observations were consistent with the incorrect directly reachable route selected by Linux.

The external destination was being treated as a local neighbor on the private network.

The packet evidence did not independently establish the complete routing configuration.

Correlating the packet observations with the documented route inspection established the actual routing failure.

---

## 12. Wireshark Successful Capture Analysis

After the incorrect route was removed, Wireshark showed successful gateway ARP resolution followed by ICMP communication with the external destination.

### Source-Confirmed Successful Observations

| Event | Documented Result |
|---|---|
| Selected Gateway | 10.0.2.2 |
| Gateway ARP Resolution | Successful |
| ICMP Source IPv4 Address | 10.0.2.15 |
| ICMP Destination IPv4 Address | 1.1.1.1 |
| ICMP Echo Requests | Observed |
| ICMP Echo Replies | Observed |
| Tested External Connectivity | Restored |

### Conceptual Successful Communication

```text
Server02              NAT Gateway          External Destination
10.0.2.15             10.0.2.2             1.1.1.1

    ARP Request --------->

    <---------- ARP Reply

    ICMP Echo Request -------------------------->

    <---------------------------- ICMP Echo Reply

    External connectivity restored
```

The diagram illustrates the documented communication relationship.

It does not establish the complete external forwarding path, NAT translation mechanism, or exact packet inventory.

### Historical Supplementary Capture Analysis

The original repository Markdown included additional packet-specific analysis describing:

- A six-packet successful capture.
- One gateway ARP request.
- One gateway ARP reply.
- Two ICMP Echo Request/Reply pairs.
- Three outbound and three inbound packets.
- Exact Ethernet source and destination addresses.
- Individual frame lengths.
- ICMP identifiers and sequence numbers.
- ICMP payload comparisons.
- Packet-specific timing measurements.

These details remain historical supplementary observations pending original PCAP verification.

The original two-packet ping test is independently supported by the guided troubleshooting document.

The exact number of packets recorded in the successful capture must be verified separately rather than inferred from the ping command alone.

---

## 13. ARP Protocol Analysis

Address Resolution Protocol (ARP) provides IPv4-to-hardware address resolution on applicable local networks.

For IPv4 communication over Ethernet, ARP commonly establishes the hardware address required for local frame delivery.

### Standard Ethernet and ARP Fields

| Field | Standard Value or Purpose |
|---|---|
| Ethernet EtherType for ARP | 0x0806 |
| ARP Hardware Type for Ethernet | 1 |
| ARP Protocol Type for IPv4 | 0x0800 |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| ARP Request Operation | 1 |
| ARP Reply Operation | 2 |
| Sender Hardware Address | Hardware address of the sender |
| Sender Protocol Address | IPv4 address of the sender |
| Target Hardware Address | Target hardware address when known or applicable |
| Target Protocol Address | IPv4 address being resolved |

These values describe standard Ethernet/IPv4 ARP protocol structure.

They do not independently establish the complete captured header inventory of every INC-006 packet.

### Broadcast ARP Requests

The standard Ethernet broadcast destination is:

```text
ff:ff:ff:ff:ff:ff
```

A conventional broadcast ARP request may contain an all-zero target hardware address when the required hardware address is unknown.

The original source confirms broadcast ARP requests during the failure condition.

The exact ARP target hardware address field requires original packet verification for this ticket.

### Incorrect and Correct ARP Targets

| Condition | ARP Target |
|---|---|
| Incorrect Direct Route | 1.1.1.1 |
| Correct Gateway Route | 10.0.2.2 |

This change in ARP behavior provides meaningful packet-level evidence of the corrected routing decision.

---

## 14. Ethernet Frame Length and Trailing-Byte Analysis

### Standard Ethernet/IPv4 ARP Message Structure

| Component | Standard Length |
|---|---|
| Hardware Type | 2 bytes |
| Protocol Type | 2 bytes |
| Hardware Address Length | 1 byte |
| Protocol Address Length | 1 byte |
| Operation | 2 bytes |
| Sender Hardware Address | 6 bytes |
| Sender Protocol Address | 4 bytes |
| Target Hardware Address | 6 bytes |
| Target Protocol Address | 4 bytes |
| Total ARP Message | 28 bytes |

A standard untagged Ethernet header contains 14 bytes.

### Illustrative ARP Frame Accounting

```text
14-byte Ethernet header
+ 28-byte ARP message
= 42 bytes before padding and FCS
```

A conventional minimum Ethernet frame contains 64 bytes including the four-byte Frame Check Sequence (FCS).

Excluding the FCS, the corresponding minimum frame length is 60 bytes.

For a conventional untagged ARP frame:

```text
14-byte Ethernet header
+ 28-byte ARP message
+ 18 bytes of padding
= 60 bytes excluding FCS
```

Including the FCS:

```text
60 bytes
+ 4-byte FCS
= 64 bytes
```

These calculations illustrate standard Ethernet frame accounting.

They do not independently establish the recorded frame lengths of the original INC-006 packets.

### Historical Gateway ARP Reply Analysis

The original repository Markdown recorded a 64-byte gateway ARP reply and described 22 additional captured bytes beyond the standard Ethernet header and ARP message.

The historical arithmetic is:

```text
64 - 14 - 28 = 22 additional bytes
```

The calculation is mathematically correct.

However, the original frame length and trailing-byte contents require raw PCAP verification.

The historical analysis also described the additional bytes as zeros.

That byte-level observation remains unverified.

The additional bytes must not automatically be classified as:

- Ethernet padding.
- A retained Frame Check Sequence.
- A combination of padding and FCS.
- Additional ARP message content.

The exact interpretation depends on the original frame contents, capture metadata, and virtual network implementation.

### Capture-Specific Considerations

Packet captures may represent frames differently depending on:

- Capture location.
- Data-link type.
- Virtual network implementation.
- Network adapter behavior.
- Capture configuration.
- Ethernet padding visibility.
- FCS retention.

Ethernet padding does not increase the length of the ARP message itself.

A captured frame length does not necessarily represent every byte transmitted on a physical Ethernet medium.

---

## 15. ICMP Communication Analysis

Internet Control Message Protocol (ICMP) supports IPv4 diagnostic and error-reporting functions.

ICMP Echo Request and Echo Reply messages are commonly used to test basic IP reachability.

### Standard ICMP Echo Message Types

| Message | Type | Code |
|---|---|---|
| Echo Request | 8 | 0 |
| Echo Reply | 0 | 0 |

The IPv4 protocol number for ICMP is 1.

### Standard ICMP Echo Fields

| Field | Purpose |
|---|---|
| Type | Identify the ICMP message category |
| Code | Provide additional message classification |
| Checksum | Support message integrity checking |
| Identifier | Support correlation of related Echo messages |
| Sequence Number | Support correlation and ordering of Echo exchanges |
| Data | Carry the Echo message payload |

### Documented ICMP Communication

| Parameter | Value |
|---|---|
| Guest-Side Request Source | 10.0.2.15 |
| Request Destination | 1.1.1.1 |
| Reply Source | 1.1.1.1 |
| Guest-Side Reply Destination | 10.0.2.15 |
| Communication Result | Successful |

The original guided troubleshooting document establishes successful ICMP Echo Request/Reply communication between 10.0.2.15 and 1.1.1.1.

### Illustrative ICMP Length Accounting

The conventional ICMP Echo header contains eight bytes.

For an example containing 56 bytes of Echo data:

```text
8-byte ICMP Echo header
+ 56-byte Echo data
= 64-byte ICMP message
```

Assuming a standard 20-byte IPv4 header without options:

```text
20-byte IPv4 header
+ 64-byte ICMP message
= 84-byte IPv4 packet
```

Assuming an untagged 14-byte Ethernet header:

```text
14-byte Ethernet header
+ 84-byte IPv4 packet
= 98 bytes excluding FCS
```

These calculations illustrate conventional protocol overhead.

The exact ICMP data length, IPv4 header length, IPv4 total length, and captured frame lengths of the original INC-006 packets require original PCAP verification.

### Identifier and Sequence Correlation

ICMP identifiers and sequence numbers support correlation of Echo Requests with corresponding Echo Replies.

Echo Replies return the corresponding Echo Request data.

The original repository Markdown recorded a specific ICMP identifier, sequence numbers, and payload comparisons.

These capture-specific observations require original packet verification.

### TTL Interpretation

Time to Live (TTL) limits the forwarding lifetime of an IPv4 packet.

The historical repository analysis included specific TTL observations.

Those exact values require original PCAP verification.

An observed TTL value alone does not independently establish the complete external network path or the exact number of intermediate router hops without additional context.

---

## 16. Layer 2 and Layer 3 Address Analysis

Ethernet and IPv4 addressing serve different communication functions.

Ethernet addresses identify local link-layer communication endpoints.

IPv4 addresses identify network-layer communication endpoints.

### Expected Outbound Addressing Relationship

For the documented corrected gateway path:

| Addressing Field | Expected Value or Role |
|---|---|
| Ethernet Source | Server02 NAT interface MAC |
| Ethernet Destination | Next-hop gateway MAC |
| IPv4 Source | 10.0.2.15 |
| IPv4 Destination | 1.1.1.1 |
| Encapsulated Protocol | ICMP |

### Expected Inbound Addressing Relationship

| Addressing Field | Expected Value or Role |
|---|---|
| Ethernet Source | Local gateway MAC |
| Ethernet Destination | Server02 NAT interface MAC |
| IPv4 Source | 1.1.1.1 |
| IPv4 Destination | 10.0.2.15 |
| Encapsulated Protocol | ICMP |

The IPv4 communication endpoints are supported by the original guided troubleshooting document.

The Ethernet address roles describe the expected local-link relationship for the corrected gateway path.

The exact Ethernet addresses recorded in individual original packets require raw capture verification.

### Conceptual Outbound Encapsulation

```text
Ethernet Frame
|
|-- Source MAC: Server02 NAT interface
|-- Destination MAC: Next-hop gateway
|
|-- IPv4 Packet
    |
    |-- Source IP: 10.0.2.15
    |-- Destination IP: 1.1.1.1
    |
    |-- ICMP Echo Request
```

The local Ethernet destination identifies the next-hop gateway.

The IPv4 destination identifies the intended external endpoint at the guest-side observation point.

The gateway's hardware address is used for local delivery rather than the physical MAC address of the remote Internet destination.

---

## 17. VirtualBox NAT Evidence Limitations

The original exercise uses VirtualBox NAT for the intended external communication path.

The documented successful route identifies:

```text
1.1.1.1 via 10.0.2.2 dev enp0s3 src 10.0.2.15
```

The original guided troubleshooting document establishes successful guest-side connectivity through this path.

### Evidence Scope

| Parameter | Verification Status |
|---|---|
| Guest-Side Source IPv4 Address | 10.0.2.15 |
| Selected Gateway | 10.0.2.2 |
| Selected Interface | enp0s3 |
| External Test Destination | 1.1.1.1 |
| Successful Guest-Side ICMP Communication | Documented |
| Host Workstation External IPv4 Address | Not established |
| Translated External Source IPv4 Address | Not established |
| Complete NAT Translation State | Not established |
| Complete External Forwarding Path | Not established |
| Remote Destination Physical MAC Address | Not established |
| Number of Intermediate Router Hops | Not established |
| Exact VirtualBox ICMP Handling Mechanism | Not established |

A guest-side capture does not independently establish the complete communication process beyond the virtual network boundary.

The original exercise does not establish the precise external ICMP forwarding, proxying, or translation mechanism used by VirtualBox.

No host-side capture or external routing-path inspection is attributed to the original exercise without supporting evidence.

---

## 18. Packet Timing and Historical Measurements

Packet timestamps can support measurements of observed communication intervals.

### Common Timing Measurements

| Measurement | Purpose |
|---|---|
| ARP Retry Interval | Measure time between observed ARP requests |
| Gateway ARP Response Interval | Measure time between a gateway request and corresponding reply |
| ARP-to-ICMP Interval | Measure time between successful resolution and subsequent ICMP traffic |
| ICMP Response Interval | Measure time between an Echo Request and corresponding Echo Reply |
| Capture Duration | Measure time between the first and last captured packets |

These measurements depend on capture location, timestamp resolution, packet correlation, and capture boundaries.

### Historical Supplementary Measurements

The original repository Markdown included detailed measurements concerning:

- Failure capture duration.
- Successful capture duration.
- Individual ARP retry intervals.
- Gateway ARP response time.
- ARP-to-ICMP transition timing.
- Individual ICMP response intervals.
- Mean observed ICMP response interval.
- Directional packet counts.
- Ethernet frame lengths.
- IPv4 and ICMP message lengths.
- ICMP identifiers and sequence numbers.
- ICMP payload comparisons.

These measurements require original PCAP verification.

The historical numerical relationships were internally consistent during the documentation audit.

However, arithmetic consistency does not independently establish that the underlying measurements match the original packet captures.

### Timing Interpretation Limitations

Capture-observed ICMP response intervals should not automatically be treated as:

- Complete ping command statistics.
- Universal network latency benchmarks.
- Isolated gateway processing time.
- Isolated external server processing time.
- Complete incident repair duration.

The duration of a packet capture does not independently establish the duration of the troubleshooting incident.

The original historical supplementary packet analysis remains preserved in the supplied repository ZIP for subsequent verification.

---

## 19. Failure and Success Comparison

| Characteristic | Failure Condition | Successful Condition |
|---|---|---|
| Affected Device | Server02 | Server02 |
| External Destination | 1.1.1.1 | 1.1.1.1 |
| Local Connectivity | Operational | Not the affected path |
| Network Interfaces | Operational | Correct external path operational |
| Selected Outgoing Interface | enp0s8 | enp0s3 |
| Selected Source IPv4 Address | 192.168.50.20 | 10.0.2.15 |
| Next-Hop Gateway | Not specified | 10.0.2.2 |
| Destination Treatment | Directly reachable | Reachable through gateway |
| ARP Target | 1.1.1.1 | 10.0.2.2 |
| ARP Resolution | Unsuccessful | Successful |
| Documented Failure ARP Requests | 3 | Not applicable |
| Ping Test Count | 3 | 2 |
| Ping Packet Loss | 100% | 0% |
| External Connectivity Test | Failed | Successful |
| Route Selection | Incorrect | Corrected |

The comparison demonstrates that operational interfaces and successful local communication do not guarantee appropriate route selection for an external destination.

Removing the incorrect host route restored the intended next-hop gateway path and successful communication with the tested external destination.

Exact capture inventories, frame lengths, and packet timing comparisons require original PCAP verification.

---

## 20. Wireshark Display Filters

The following twenty filters provide supplementary references for analyzing ARP, ICMP, and destination-specific routing behavior.

### All ARP Traffic

```wireshark
arp
```

Displays traffic decoded as ARP.

### ARP Requests

```wireshark
arp.opcode == 1
```

Displays ARP request messages.

### ARP Replies

```wireshark
arp.opcode == 2
```

Displays ARP reply messages.

### Incorrect Direct ARP Requests

```wireshark
arp.opcode == 1 && arp.dst.proto_ipv4 == 1.1.1.1
```

Displays ARP requests targeting the external IPv4 destination directly.

### Correct Gateway ARP Requests

```wireshark
arp.opcode == 1 && arp.dst.proto_ipv4 == 10.0.2.2
```

Displays ARP requests targeting the intended next-hop gateway.

### Gateway ARP Replies

```wireshark
arp.opcode == 2 && arp.src.proto_ipv4 == 10.0.2.2
```

Displays ARP replies containing the gateway's IPv4 address as the sender protocol address.

### Broadcast ARP Requests

```wireshark
arp.opcode == 1 && eth.dst == ff:ff:ff:ff:ff:ff
```

Displays ARP requests using the Ethernet broadcast destination.

### ARP Traffic Originating from the Private IPv4 Address

```wireshark
arp.src.proto_ipv4 == 192.168.50.20
```

Displays ARP messages containing Server02's private IPv4 address as the sender protocol address.

### ARP Traffic Originating from the NAT IPv4 Address

```wireshark
arp.src.proto_ipv4 == 10.0.2.15
```

Displays ARP messages containing Server02's NAT IPv4 address as the sender protocol address.

### ARP Traffic Associated with the Gateway

```wireshark
arp.src.proto_ipv4 == 10.0.2.2 || arp.dst.proto_ipv4 == 10.0.2.2
```

Displays ARP messages involving the gateway's IPv4 address.

### All ICMP Traffic

```wireshark
icmp
```

Displays traffic decoded as IPv4 ICMP.

### ICMP Traffic Associated with the External Destination

```wireshark
icmp && ip.addr == 1.1.1.1
```

Displays ICMP traffic involving the external test destination.

### Outbound ICMP Echo Requests

```wireshark
icmp.type == 8 && ip.src == 10.0.2.15 && ip.dst == 1.1.1.1
```

Displays Echo Requests originating from Server02's NAT IPv4 address and targeting the external destination.

### Inbound ICMP Echo Replies

```wireshark
icmp.type == 0 && ip.src == 1.1.1.1 && ip.dst == 10.0.2.15
```

Displays Echo Replies originating from the external destination and returning to Server02's NAT IPv4 address.

### IPv4 Traffic Originating from the NAT Address

```wireshark
ip.src == 10.0.2.15 && ip.dst == 1.1.1.1
```

Displays IPv4 traffic originating from Server02's NAT address and targeting the external destination.

### IPv4 Traffic Returning to the NAT Address

```wireshark
ip.src == 1.1.1.1 && ip.dst == 10.0.2.15
```

Displays IPv4 traffic returning from the external destination to Server02's NAT address.

### Standard ICMP Echo Requests

```wireshark
icmp.type == 8 && icmp.code == 0
```

Displays conventional ICMP Echo Request messages.

### Standard ICMP Echo Replies

```wireshark
icmp.type == 0 && icmp.code == 0
```

Displays conventional ICMP Echo Reply messages.

### ICMP Destination Unreachable Messages

```wireshark
icmp.type == 3
```

Displays decoded IPv4 ICMP Destination Unreachable messages.

This is a supplementary diagnostic reference.

Its inclusion does not establish that an ICMP Destination Unreachable packet was present in the original failure capture.

### Combined ARP and ICMP Traffic

```wireshark
arp || icmp
```

Displays ARP and ICMP communication.

### Filter Interpretation

ARP protocol address fields should be used when filtering ARP messages by sender or target IPv4 addresses.

The ip.addr field applies to IP packet dissection and does not directly substitute for ARP protocol address fields.

Exact MAC address, ICMP identifier, and sequence-number filters should be constructed using values established from the actual capture being analyzed.

The original repository Markdown included filters containing historical interface MAC addresses, gateway MAC addresses, ICMP identifiers, and sequence numbers.

These capture-specific values require original packet verification.

The twenty filters above are supplementary analysis references.

The original guided troubleshooting document does not explicitly identify the execution of particular Wireshark display filters.

Their inclusion does not imply that all twenty filters were executed during the original exercise.

---

## 21. Supplementary Linux Diagnostic Commands

The following eighteen commands provide additional diagnostic options for similar destination-specific routing incidents.

### Verify IP Configuration

```bash
ip -br addr show
```

Displays a concise summary of network interfaces and associated IP addresses.

---

### Inspect Private Interface Configuration

```bash
ip addr show enp0s8
```

Displays addressing information associated with the private network interface.

---

### Inspect NAT Interface Configuration

```bash
ip addr show enp0s3
```

Displays addressing information associated with the NAT network interface.

---

### Inspect Interface State

```bash
ip link show
```

Displays interface attributes and available administrative and operational link-state indicators.

---

### Test Local Connectivity

```bash
ping -c 2 192.168.50.10
```

Tests connectivity from Server02 to Server01.

The original guided documentation establishes successful local communication but does not specify this exact local ping packet-count option.

---

### Test External IPv4 Connectivity

```bash
ping -c 3 1.1.1.1
```

Tests reachability of the external IPv4 destination.

This exact command is explicitly documented during the original failure investigation.

---

### Inspect IPv4 Routes

```bash
ip -4 route show
```

Displays IPv4 routing entries from the applicable default route-listing context.

Additional routing tables may require separate inspection.

---

### Inspect the Destination-Specific Route

```bash
ip -4 route show exact 1.1.1.1/32
```

Displays matching route entries for the specified exact destination prefix in the selected route-listing context.

This command may assist with identifying an incorrect host route.

---

### Inspect the Selected External Route

```bash
ip route get 1.1.1.1
```

Displays the selected route toward the external destination.

This exact command is explicitly documented before and after the original corrective action.

---

### Inspect the Selected Local Route

```bash
ip route get 192.168.50.10
```

Displays the selected route toward Server01.

This command can help compare local and external route selection.

---

### Inspect Default Routes

```bash
ip -4 route show default
```

Displays matching IPv4 default route entries in the selected route-listing context.

---

### Inspect Routing Policy Rules

```bash
ip rule show
```

Displays IPv4 routing policy rules.

These rules may influence which routing table is consulted for a particular communication flow.

---

### Inspect the NAT Gateway Neighbor Entry

```bash
ip neigh show 10.0.2.2 dev enp0s3
```

Displays neighbor information associated with the intended NAT gateway on enp0s3.

---

### Inspect the Private Interface Neighbor Table

```bash
ip neigh show dev enp0s8
```

Displays neighbor entries associated with the private interface.

This command may help investigate unsuccessful address resolution for an incorrectly selected destination.

---

### Capture Traffic on the Private Interface

```bash
sudo tcpdump -i enp0s8 -nn -e 'arp or icmp'
```

Captures ARP and ICMP traffic on the private network interface.

This command may help identify incorrect direct ARP requests for an external destination.

---

### Capture Traffic on the NAT Interface

```bash
sudo tcpdump -i enp0s3 -nn -e 'arp or icmp'
```

Captures ARP and ICMP traffic on the NAT interface.

This command may help verify correct gateway resolution and subsequent external ICMP communication.

### tcpdump Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `tcpdump` | Capture and inspect network traffic |
| `-i` | Select the capture interface |
| `-nn` | Disable applicable address and service-name resolution |
| `-e` | Include link-layer header information in displayed output |
| `'arp or icmp'` | Capture traffic matching the ARP or ICMP filter |

The original guided troubleshooting document establishes tcpdump usage but does not specify these exact complete capture commands.

---

### Monitor Active Route Changes

```bash
ip monitor route
```

Monitors route-related events reported by the Linux networking subsystem.

This command may assist with investigating unexpected route additions, removals, or changes during a controlled reproduction.

---

### Inspect Persistent Netplan Configuration

```bash
sudo netplan get
```

Displays the merged Netplan configuration.

This command may assist with investigating persistent network configuration when an incorrect route returns after a reboot or configuration reload.

It does not independently identify every possible source of a persistent or dynamically installed route.

Additional configuration sources and network-management mechanisms may require separate investigation.

### Evidence Attribution

The original guided troubleshooting document explicitly records the following commands from this supplementary diagnostic section:

```bash
ping -c 3 1.1.1.1
```

```bash
ip route get 1.1.1.1
```

The remaining sixteen complete command forms are supplementary references unless separately established by the original documentation.

The original corrective command and successful post-resolution ping command are documented separately in their corresponding sections.

---

## 22. Configuration Persistence

The documented corrective command removed an incorrect route from the active Linux routing configuration.

```bash
sudo ip route del 1.1.1.1/32 dev enp0s8
```

This command does not independently establish that the source of the incorrect route was removed from persistent configuration.

### Possible Persistent or Dynamic Route Sources

In other Linux environments, routes may originate from:

- Netplan configuration.
- NetworkManager configuration.
- systemd-networkd configuration.
- DHCP-provided routing information.
- Startup scripts.
- Network automation.
- Other administrative configuration mechanisms.

These are supplementary troubleshooting considerations.

The original guided troubleshooting document does not establish which mechanism initially created the incorrect route.

It also does not establish that persistent configuration was modified or that the repaired state was independently tested across a reboot.

The documented successful outcome applies to the original lab session.

---

## 23. Post-Resolution Verification Summary

| Verification Item | Documented Result |
|---|---|
| Original External Connectivity Failure | Documented |
| Local Connectivity to Server01 | Operational |
| Both Network Interfaces | Operational |
| Initial External Ping Count | 3 |
| Original Ping Packet Loss | 100% |
| Destination Host Unreachable | Documented |
| Incorrect Selected Interface | enp0s8 |
| Incorrect Selected Source IPv4 | 192.168.50.20 |
| Unanswered Broadcast ARP Requests | 3 |
| Incorrect Destination-Specific Route | Identified |
| Incorrect Route Prefix | /32 |
| Corrective Route Removal | Completed |
| Restored Outgoing Interface | enp0s3 |
| Restored Next-Hop Gateway | 10.0.2.2 |
| Restored Selected Source IPv4 | 10.0.2.15 |
| Gateway ARP Resolution | Successful |
| ICMP Echo Request/Reply Communication | Successful |
| Post-Resolution Ping Count | 2 |
| Post-Resolution Packet Loss | 0% |
| Tested External Connectivity | Restored |
| Exact Successful Capture Inventory | Raw verification pending |
| Exact Captured Ethernet Addresses | Raw verification pending |
| Exact Ethernet Frame Lengths | Raw verification pending |
| Historical Trailing-Byte Contents | Raw verification pending |
| Exact ICMP Identifiers and Sequences | Raw verification pending |
| Exact Packet Timing Measurements | Raw verification pending |
| Complete External NAT Translation State | Not established |
| Persistent Configuration Across Reboots | Not established |

The combined host-level diagnostics and documented packet observations establish that the incorrect destination-specific routing condition was successfully resolved.

---

## 24. Supplementary Security Considerations

### Confidentiality

ARP communication exposes local IPv4-to-MAC address associations.

ICMP communication may expose:

- Network endpoint information.
- ICMP message types and codes.
- ICMP identifiers.
- Sequence numbers.
- Unencrypted Echo data.
- Other information associated with the captured communication.

Private lab IPv4 addresses and virtual network adapter MAC addresses do not automatically constitute high-risk confidential information.

Their publication suitability depends on the surrounding environment and associated information.

The exact contents of the original ICMP payloads require raw capture verification.

No claim is made that the original captures have been independently verified as free of credentials, sensitive data, or unintended application payloads.

---

### Integrity

Incorrect routing entries can alter intended network forwarding behavior.

In managed environments, unauthorized routing modifications could potentially redirect traffic, disrupt communication, or interfere with expected network paths.

The original exercise establishes a controlled routing misconfiguration.

It does not establish malicious route manipulation, unauthorized administrative activity, ARP spoofing, or traffic interception.

Original packet captures should be preserved as evidence.

Any sanitized or recreated publication artifact should be clearly identified and must not be represented as an unchanged original capture.

The binary integrity and preservation status of the original PCAP files have not been independently established during the current documentation review.

---

### Availability

The incorrect destination-specific route prevented successful communication with the tested external IPv4 destination.

Local communication and both network interfaces remained operational.

This represented a destination-specific availability failure rather than a complete network outage.

Removing the incorrect route restored the intended gateway path and successful ICMP communication with 1.1.1.1.

The exercise does not independently establish the availability of every external destination or application service.

---

### Recommended Improvements

In managed environments:

- Monitor unexpected routing-table changes.
- Restrict unauthorized network configuration modifications.
- Verify IP addressing and interface state before changing routes.
- Inspect destination-specific route selection when external connectivity fails.
- Compare local and external communication paths.
- Review routing policy rules when multiple routing tables are involved.
- Verify next-hop gateway reachability.
- Correlate routing decisions with ARP and ICMP packet observations.
- Investigate persistent configuration when incorrect routes repeatedly return.
- Avoid replacing valid default routes unnecessarily.
- Verify the affected destination after corrective changes.
- Verify relevant application services when required by the incident scope.
- Preserve original packet evidence before preparing sanitized publication copies.

These recommendations are supplementary security and operational considerations.

They are not presented as additional corrective actions performed during the original guided exercise.

The original screenshots and packet captures require confidentiality, integrity, and publication suitability review before public release.

---

## 25. Key Troubleshooting Findings

- Successful local connectivity does not guarantee successful external connectivity.
- Operational network interfaces do not guarantee correct route selection.
- Destination-specific routing failures may affect only one external endpoint.
- Testing a literal IPv4 address does not require DNS resolution of that destination.
- The ip route get command identifies the selected path toward a specific destination.
- An IPv4 /32 host route identifies one destination.
- Longest-prefix matching favors the most specific matching route within the applicable routing table.
- Linux routing policy can influence which routing table is consulted.
- An incorrect host route can override a less-specific applicable route.
- A remote destination incorrectly treated as directly reachable can trigger unsuccessful ARP resolution.
- Unanswered ARP requests alone do not establish the complete underlying routing configuration.
- Remote communication through a gateway normally requires resolution of the gateway's hardware address.
- Ethernet destination addresses and IPv4 destination addresses serve different purposes.
- Correcting a destination-specific route does not necessarily require replacing the default gateway.
- Host-level Destination Host Unreachable messages do not independently establish captured ICMP error packets.
- Ping test counts and packet capture inventories are separate measurements.
- Ethernet padding and FCS interpretation require appropriate capture evidence.
- Guest-side packet captures do not independently establish the complete external NAT translation process.
- Successful ping communication does not establish every external application service's availability.
- Active route removal does not independently establish persistent configuration repair.
- Host-level routing diagnostics and packet-level evidence should be correlated when identifying root cause.
- Post-resolution verification should include both route selection and actual connectivity testing.

---

## 26. Skills Demonstrated

- Structured network troubleshooting.
- Linux network configuration analysis.
- IPv4 routing diagnostics.
- Destination-specific route inspection.
- Local versus external connectivity isolation.
- Outgoing interface identification.
- Source IPv4 address selection analysis.
- IPv4 host route interpretation.
- Incorrect routing-path identification.
- ARP next-hop behavior analysis.
- Gateway resolution troubleshooting.
- Linux iproute2 command usage.
- Controlled route removal.
- tcpdump packet capture.
- Wireshark ARP and ICMP analysis.
- Layer 2 and Layer 3 addressing interpretation.
- Host-level and packet-level evidence correlation.
- Evidence-based root-cause identification.
- Post-resolution route verification.
- Post-resolution ICMP connectivity verification.
- Structured troubleshooting ticket documentation.

### Supplementary Technical Analysis Topics

The ticket also includes supporting technical references covering:

- IPv4 longest-prefix matching.
- Linux routing policy and routing-table selection.
- Directly connected and gateway-based communication.
- Ethernet and ARP header structure.
- Ethernet frame length and padding.
- Frame Check Sequence interpretation.
- ICMP header structure.
- ICMP identifier and sequence-number correlation.
- ICMP payload comparison.
- IPv4 and ICMP protocol overhead.
- Packet timing interpretation.
- VirtualBox NAT evidence limitations.
- Persistent network configuration considerations.
- Routing-related security and availability considerations.

These supplementary topics are distinguished from packet-specific observations established by the original guided troubleshooting documentation.

---

## 27. Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #16 | Routing Path Failure Linux Evidence |
| Screenshot #17 | Routing Path Repair and Connectivity Verification |
| Screenshot #18 | Incorrect Route ARP Packet Analysis (Linux + Wireshark) |
| Screenshot #19 | Correct Gateway & ICMP Path Verification (Linux + Wireshark) |
| `Scenario_06_Routing_Path_Failure.pcap` | Documented unanswered ARP requests for the external destination |
| `Scenario_06_Routing_Path_Success.pcap` | Documented gateway ARP resolution and successful external ICMP communication |

The screenshot descriptions and numbering follow the original guided troubleshooting documentation.

The failure and success PCAP filenames follow the existing repository documentation.

### Screenshot Evidence Descriptions

**Screenshot #16 — Routing Path Failure Linux Evidence**

Documents the failed external connectivity test, Destination Host Unreachable, and 100% packet loss while local communication with Server01 remains successful.

**Screenshot #17 — Routing Path Repair and Connectivity Verification**

Documents the corrected route through gateway 10.0.2.2 on enp0s3 and successful ICMP replies from 1.1.1.1.

**Screenshot #18 — Incorrect Route ARP Packet Analysis (Linux + Wireshark)**

Documents three broadcast ARP requests asking which endpoint owns 1.1.1.1, with 192.168.50.20 identified as the sender IPv4 address.

**Screenshot #19 — Correct Gateway & ICMP Path Verification (Linux + Wireshark)**

Documents successful ARP resolution of gateway 10.0.2.2 followed by ICMP Echo Request/Reply communication between 10.0.2.15 and 1.1.1.1.

These descriptions are based on the original guided troubleshooting document.

The actual embedded screenshot contents remain subject to separate visual verification.

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and Updated |
| Screenshot #16 | Visual verification pending |
| Screenshot #17 | Visual verification pending |
| Screenshot #18 | Visual verification pending |
| Screenshot #19 | Visual verification pending |
| Failure PCAP | Raw packet verification pending |
| Success PCAP | Raw packet verification pending |
| Original PCAP File Format | Binary verification pending |
| PCAP Confidentiality Review | Pending |
| PCAP Integrity Verification | Pending |
| PCAP Publication Suitability | Pending |

The original repository Markdown identifies both failure and success PCAP files for supplementary packet analysis.

No standalone PCAP or PCAPNG files were present in the supplied master and repository ZIP archives during the documentation review.

Their current standalone availability and contents require separate verification.

The historical supplementary packet analysis remains preserved in the original repository Markdown contained in the supplied repository ZIP.

Screenshot and PCAP publication remain subject to the separate evidence verification process.

---

## 28. Source Documentation

This ticket is based on the original Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`

Supporting network architecture and protocol context is provided by:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Lab_2_Wireshark_Foundation(1).docx`

The original guided troubleshooting document establishes:

- The reported external connectivity failure.
- Continued local communication with Server01.
- Operational network interfaces.
- The original three-packet external ping test.
- Destination Host Unreachable.
- The original 100% packet loss.
- The documented route inspection command.
- Incorrect route selection through enp0s8.
- The incorrect selected source IPv4 address.
- tcpdump and Wireshark usage.
- Three unanswered broadcast ARP requests for 1.1.1.1.
- The ARP sender IPv4 address of 192.168.50.20.
- Identification of the incorrect destination-specific host route.
- The documented route-removal command.
- Corrected route selection through enp0s3.
- The restored next-hop gateway of 10.0.2.2.
- The restored selected source IPv4 address of 10.0.2.15.
- Successful gateway ARP resolution.
- Successful ICMP Echo Request/Reply communication.
- The successful two-packet post-resolution ping test.
- The post-resolution 0% packet loss.
- Restored connectivity to the tested external destination.
- Portfolio screenshot references #16 through #19.

Standard protocol explanations, illustrative routing examples, supplementary diagnostic references, display filters, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

Exact packet-specific measurements requiring raw PCAP verification are not presented as independently verified evidence.

---

## 29. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-002 — ARP Request and Reply](../foundational-exercises/FND-002-arp-request-reply.md)
- [FND-003 — ICMP Echo Request and Reply](../foundational-exercises/FND-003-icmp-echo-request-reply.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [INC-003 — SSH Public-Key Authentication Failure](INC-003-ssh-authentication-failure.md)
- [INC-004 — HTTP 403 Forbidden](INC-004-http-403-forbidden.md)
- [INC-005 — Host Reachability / ARP Resolution Failure](INC-005-host-reachability-arp-failure.md)
- [Linux and Wireshark Troubleshooting](../README.md)

---

## 30. Final Status

**Ticket Status:** Completed — Resolution Verified

**Classification:** Guided Troubleshooting

**Environment:** Controlled Linux Homelab

**Affected Device:** Ubuntu-Server02

**External Destination:** 1.1.1.1

**Local Connectivity:** Operational

**Network Interfaces:** Operational

**Root Cause:** Incorrect destination-specific IPv4 host route

**Incorrect Route Prefix:** 1.1.1.1/32

**Incorrect Outgoing Interface:** enp0s8

**Incorrect Selected Source IPv4:** 192.168.50.20

**Original Connectivity Result:** Destination Host Unreachable

**Original Ping Packet Loss:** 100%

**Failure Packet Evidence:** Three unanswered broadcast ARP requests for 1.1.1.1

**Corrective Action:** Removed the incorrect destination-specific host route

**Corrected Outgoing Interface:** enp0s3

**Corrected Next-Hop Gateway:** 10.0.2.2

**Corrected Selected Source IPv4:** 10.0.2.15

**Gateway ARP Resolution:** Successful

**Post-Resolution ICMP Communication:** Successful

**Post-Resolution Ping Packet Loss:** 0%

**Tested External Connectivity:** Restored

**Technical Outcome:** Server02 retained operational network interfaces and local connectivity but could not reach 1.1.1.1 because an incorrect destination-specific host route directed traffic through the private enp0s8 interface. Removing the incorrect route restored the intended gateway path through 10.0.2.2 on enp0s3. Successful gateway ARP resolution and ICMP Echo Request/Reply communication verified the repair.

This ticket demonstrates structured, evidence-based troubleshooting of destination-specific IPv4 routing failures through local and external connectivity testing, route-selection analysis, ARP next-hop interpretation, packet capture, corrective route removal, and post-resolution connectivity verification.

It represents a completed guided homelab troubleshooting exercise rather than an independent or production incident.
