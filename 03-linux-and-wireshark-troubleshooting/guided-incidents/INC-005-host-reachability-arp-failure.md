# INC-005 — Host Reachability / ARP Resolution Failure

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-005 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Incident Category | Network Connectivity and Neighbor Resolution |
| Environment | Controlled Linux Homelab |
| Source Device | Ubuntu-Server01 |
| Affected Device | Ubuntu-Server02 |
| Affected Interface | enp0s8 |
| Protocols | ARP, IPv4, ICMP |
| Root Cause | Destination Private Network Interface Down |
| Tools | Linux CLI, iproute2, ping, tcpdump, Wireshark |

This guided troubleshooting exercise demonstrates structured investigation of a local IPv4 connectivity failure despite valid route selection.

The investigation combines Linux connectivity testing, route inspection, neighbor-table analysis, ARP packet analysis, destination interface inspection, corrective interface restoration, and post-resolution connectivity verification.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Source Host | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Source MAC Address | 08:00:27:5f:d0:27 |
| Destination Host | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Destination MAC Address | 08:00:27:d3:71:b3 |
| Private IPv4 Subnet | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| Private Network Type | VirtualBox Internal Network |
| Private Network Name | labnet |
| External Network Interface | enp0s3 |
| External Network Type | VirtualBox NAT |
| Neighbor Resolution Protocol | ARP |
| Connectivity Test Protocol | ICMP |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

The source MAC address follows the foundational lab documentation. Its presence in individual INC-005 packets requires original capture verification.

Both virtual machines reside on the same private IPv4 subnet.

Under the documented direct-route configuration, communication between these hosts does not require forwarding through a default gateway.

Normal unicast IPv4 communication over the local Ethernet network requires a usable destination MAC address.

When an appropriate neighbor mapping is unavailable, Address Resolution Protocol (ARP) provides the required IPv4-to-MAC address resolution.

---

## 1. Reported Issue

Server01 could no longer communicate with Server02 at the following IPv4 address:

```text
192.168.50.20
```

ICMP connectivity tests failed, and services hosted on Server02 appeared unreachable.

The troubleshooting objectives were to:

- Establish the local connectivity failure.
- Verify route selection.
- Inspect the destination neighbor entry.
- Capture and analyze ARP and ICMP communication.
- Distinguish routing problems from neighbor-resolution failures.
- Inspect the destination network interface.
- Identify the underlying cause.
- Restore the affected interface.
- Verify successful ARP resolution.
- Verify restored IPv4 connectivity.
- Correlate host-level and packet-level evidence.

---

## 2. Initial Assessment

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Server01-to-Server02 Connectivity | Failed |
| Destination IPv4 Address | 192.168.50.20 |
| Linux Diagnostic Message | Destination Host Unreachable |
| Ping Packet Loss | 100% |
| Route Selection | Valid direct route |
| Selected Outgoing Interface | enp0s8 |
| Destination Neighbor State | FAILED |
| ARP Requests | Repeated broadcast requests |
| ARP Replies | None observed |
| ICMP Traffic in Failure Capture | None observed |
| Destination Private Interface | Down |

The documented symptoms established that Server01 retained a valid route toward Server02 but could not successfully communicate with the destination.

The FAILED neighbor entry and unanswered ARP requests indicated that local neighbor resolution required further investigation.

These observations did not independently establish the underlying cause of the failure.

---

## 3. Troubleshooting and Investigation

### Step 1 — Establish the Connectivity Failure

The original guided investigation began by testing connectivity from Server01 to Server02 using ping.

A command corresponding to the documented connectivity test is:

```bash
ping 192.168.50.20
```

This command is reconstructed from the documented destination rather than reproduced from an exact original command transcript.

### Documented Diagnostic Message

```text
Destination Host Unreachable
```

The connectivity test reported 100% packet loss.

The exact original ping packet-count option is not specified in the primary source.

The Destination Host Unreachable message represents host-level diagnostic evidence.

It must not be interpreted as an ICMP Destination Unreachable packet observed in the saved failure capture because the original guided documentation explicitly states that the failure capture contained no ICMP traffic.

For similar incidents, IP addressing, subnet configuration, and interface state should also be verified before proceeding with additional network diagnostics.

Corresponding supplementary diagnostic commands are included later in this ticket.

---

### Step 2 — Verify Route Selection

The selected route was inspected on Server01 using the following documented command:

```bash
ip route get 192.168.50.20
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ip` | Inspect or manage Linux networking configuration |
| `route` | Access routing information |
| `get` | Determine the selected route for a destination |
| `192.168.50.20` | Specify the affected destination |

The command continued to identify a valid direct route through enp0s8.

### Documented Route Findings

| Parameter | Result |
|---|---|
| Destination | 192.168.50.20 |
| Selected Interface | enp0s8 |
| Route Type | Direct local route |
| Destination Subnet | 192.168.50.0/24 |
| Route Selection | Appropriate |

The destination was located on the same private IPv4 subnet as Server01.

This established that the documented route selection was appropriate for the destination.

However, a valid route does not establish that the destination interface is operational or that its MAC address can be resolved.

The complete original route command output is not reproduced because the primary source does not provide a complete command transcript.

---

### Step 3 — Inspect the Neighbor Table

The destination neighbor entry was inspected on Server01 using:

```bash
ip neigh show 192.168.50.20
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ip` | Inspect or manage Linux networking configuration |
| `neigh` | Access the neighbor table |
| `show` | Display neighbor entries |
| `192.168.50.20` | Identify the affected neighbor |

### Documented Neighbor State

```text
FAILED
```

The FAILED state indicated that Linux had been unable to complete the required neighbor-resolution or reachability process for the destination.

Combined with the valid direct route and unsuccessful connectivity test, this shifted the investigation toward local neighbor resolution.

### Investigation Interpretation

| Observation | Interpretation |
|---|---|
| Valid direct route | Route selection remained appropriate |
| Failed connectivity test | Destination communication was unsuccessful |
| FAILED neighbor entry | Neighbor resolution or reachability had failed |
| Root cause | Required additional investigation |

The neighbor state alone did not establish why ARP communication was failing.

---

### Step 4 — Capture ARP and ICMP Traffic

ARP and ICMP traffic was captured on Server01 using tcpdump and analyzed in Wireshark.

The original guided troubleshooting document confirms the use of tcpdump but does not specify the exact capture command.

### Documented ARP Request

```text
Who has 192.168.50.20? Tell 192.168.50.10
```

The failure capture contained three broadcast ARP requests.

No corresponding ARP reply was observed.

The original guided documentation also establishes that the failure capture contained no ICMP traffic.

### Documented Packet Findings

| Verification Item | Result |
|---|---|
| ARP Sender IPv4 Address | 192.168.50.10 |
| ARP Target IPv4 Address | 192.168.50.20 |
| ARP Request Delivery Type | Broadcast |
| ARP Requests | 3 |
| ARP Replies | 0 |
| ARP Target Hardware Address | 00:00:00:00:00:00 |
| ICMP Packets | 0 |

The all-zero ARP target hardware address is explicitly documented in the description of portfolio screenshot #14.

These observations established that Server01 was attempting to resolve the destination MAC address but could not complete ARP resolution within the captured interval.

Without a usable neighbor mapping, normal unicast ICMP Echo Requests could not be delivered to Server02 through the intended Ethernet path.

The exact internal Linux packet queuing, retry, and disposal behavior is not established by the documented capture observations.

---

### Step 5 — Inspect the Destination Interface

The private network interface configuration on Server02 was investigated.

The affected interface was:

```text
enp0s8
```

The original guided troubleshooting document identified this interface as down.

This provided the host-level evidence necessary to establish the underlying cause of the unanswered ARP requests.

### Documented Interface Findings

| Parameter | Result |
|---|---|
| Affected Device | Server02 |
| Affected Interface | enp0s8 |
| Interface Purpose | Private lab communication |
| Interface State | Down |
| Neighbor Resolution | Unsuccessful |
| Local IPv4 Connectivity | Unavailable |

Unanswered ARP requests alone would not have been sufficient to establish that the destination interface was down.

Other conditions could produce similar packet-level symptoms, including:

- An unavailable destination host.
- Incorrect virtual network attachment.
- A disconnected network link.
- Incorrect destination IPv4 configuration.
- Other local Layer 2 connectivity problems.

Destination interface inspection established the actual root cause in this controlled exercise.

---

## 4. Root Cause Analysis

### Identified Root Cause

Server02's private network interface, enp0s8, was down.

As a result, Server01 could not successfully resolve 192.168.50.20 to Server02's MAC address through ARP.

Server01 retained an appropriate direct route toward the destination, but the destination interface was unavailable.

This prevented normal local IPv4 communication between the two servers.

### Supporting Evidence

- Server01 could not successfully ping Server02.
- Linux reported Destination Host Unreachable.
- The connectivity test reported 100% packet loss.
- Route selection remained valid through enp0s8.
- The destination neighbor entry was marked FAILED.
- Three broadcast ARP requests received no replies.
- No ICMP traffic was present in the failure capture.
- Server02's private interface was identified as down.
- Restoring the interface enabled successful ARP resolution.
- ICMP communication resumed after the repair.

### Root Cause Classification

| Category | Finding |
|---|---|
| IPv4 Route Selection | Operational |
| Destination Neighbor Resolution | Failed |
| ARP Request Transmission | Observed |
| ARP Reply Reception | Unsuccessful |
| Destination Interface Availability | Failed |
| Local IPv4 Communication | Unavailable |
| Primary Root Cause | Destination private interface down |

The combined host-level and packet-level evidence established that the documented failure was caused by destination interface unavailability rather than incorrect route selection.

The exercise does not establish that Server02's external NAT interface or every application service was unavailable.

---

## 5. Route Selection and Neighbor Resolution

Linux uses routing information to determine the appropriate path toward an IPv4 destination.

For a destination located on a directly connected Ethernet subnet, the selected route normally identifies the outgoing interface without requiring a default gateway.

However, Ethernet delivery also requires an appropriate destination MAC address.

### Communication Requirements

| Requirement | Purpose |
|---|---|
| Valid IPv4 Configuration | Establish the local addressing context |
| Appropriate Route | Determine the selected outgoing path |
| Operational Interface | Enable communication through the selected network attachment |
| Usable Neighbor Mapping | Identify the required destination hardware address |
| Successful Packet Delivery | Establish communication with the destination |

A valid route alone does not guarantee that every other communication requirement is satisfied.

### Documented Failure Relationship

```text
Valid direct IPv4 route
          |
          v
Correct outgoing interface selected
          |
          v
Destination MAC address required
          |
          v
Repeated ARP requests
          |
          v
No ARP reply
          |
          v
Neighbor resolution fails
          |
          v
Normal local IPv4 communication fails
```

This conceptual flow illustrates the documented relationship between route selection and unsuccessful neighbor resolution.

It does not establish exact internal kernel packet-processing behavior.

---

## 6. Linux Neighbor-State Interpretation

Linux maintains neighbor information for directly reachable network-layer destinations.

For IPv4 communication over Ethernet, this information includes IPv4-to-MAC address associations established through ARP.

### Common Linux Neighbor States

| State | General Meaning |
|---|---|
| INCOMPLETE | Neighbor resolution has not yet completed |
| REACHABLE | Neighbor reachability has recently been confirmed |
| STALE | A usable mapping exists, but recent reachability confirmation is unavailable |
| DELAY | Reachability probing is delayed while additional confirmation may occur |
| PROBE | Neighbor reachability is being actively investigated |
| FAILED | Neighbor resolution or reachability verification has failed |
| PERMANENT | A manually configured entry is retained without ordinary dynamic expiration |
| NOARP | The entry does not require ordinary neighbor validation |

These states provide supplementary Linux networking context.

Only the FAILED neighbor state is explicitly established during the original failure investigation.

The exact sequence of internal neighbor-state transitions before and after the repair is not established by the primary source.

Successful ARP resolution after repair does not independently establish that a specific post-resolution neighbor state was observed in command output.

---

## 7. Resolution

The affected private network interface was restored on Server02.

### Documented Corrective Command

```bash
sudo ip link set enp0s8 up
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `ip` | Manage Linux networking configuration |
| `link` | Access network interface information and settings |
| `set` | Modify interface attributes |
| `enp0s8` | Specify the affected private network interface |
| `up` | Administratively enable the interface |

The command restored the administrative state of the affected interface.

Subsequent verification established that the interface returned to the UP state with its expected IPv4 address.

### Resolution Scope

The documented corrective action targeted the affected private network interface.

The original guided troubleshooting document does not establish additional corrective actions involving:

- Static route modifications.
- Default gateway modifications.
- Static ARP entries.
- Neighbor-table flushing.
- Firewall configuration changes.
- Netplan configuration changes.
- VirtualBox network attachment changes.
- System reboot.

No additional corrective actions are attributed to the original exercise.

### Configuration Persistence

The ip link command modifies the interface's runtime administrative state.

The original exercise verifies successful interface and connectivity restoration during the lab session.

It does not establish that a persistent network configuration change was implemented or that the repaired state was independently tested across a reboot.

---

## 8. Post-Resolution Interface Verification

Following the corrective action, Server02's private interface was inspected.

### Documented Interface Configuration

| Parameter | Result |
|---|---|
| Device | Server02 |
| Interface | enp0s8 |
| Interface State | UP |
| IPv4 Address | 192.168.50.20/24 |
| Private Network | labnet |

The original guided troubleshooting document establishes that enp0s8 returned to the UP state with its expected IPv4 address.

The exact complete interface verification command and output are not reproduced because the primary source does not provide a complete command transcript.

### Administrative and Operational State

Administrative interface state and operational connectivity are distinct concepts.

An administratively enabled interface does not independently guarantee that:

- The underlying network link is operational.
- The interface is attached to the correct network.
- The expected destination is reachable.
- Neighbor resolution succeeds.
- Application services are available.

The subsequent successful ARP and ICMP exchanges provided additional evidence that local communication was restored.

---

## 9. Post-Resolution ARP Verification

After restoring Server02's private interface, ARP and ICMP traffic was captured again.

The original guided troubleshooting document establishes successful ARP request/reply communication.

### Documented Destination MAC Address

```text
08:00:27:d3:71:b3
```

Server02 responded with its MAC address, allowing Server01 to resolve the required destination hardware address.

### Documented ARP Verification Results

| Verification Item | Result |
|---|---|
| ARP Request | Observed |
| ARP Reply | Observed |
| Resolved IPv4 Address | 192.168.50.20 |
| Resolved MAC Address | 08:00:27:d3:71:b3 |
| Neighbor Resolution | Successful |
| Original ARP Failure | Resolved |

### Conceptual ARP Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20

    ARP Request -------------------->
    Who has 192.168.50.20?

        <------------------- ARP Reply
        192.168.50.20 is at
        08:00:27:d3:71:b3

    Destination MAC resolved
```

This diagram illustrates the documented ARP request/reply relationship.

It does not reproduce exact frame lengths, timestamps, complete packet headers, or the entire successful capture inventory.

---

## 10. Post-Resolution ICMP Verification

Following successful ARP resolution, ICMP Echo Request and Echo Reply communication resumed between the two servers.

The original guided troubleshooting document establishes that subsequent ping communication succeeded.

### Documented ICMP Verification Results

| Verification Item | Result |
|---|---|
| Source Device | Server01 |
| Destination Device | Server02 |
| Source IPv4 Address | 192.168.50.10 |
| Destination IPv4 Address | 192.168.50.20 |
| ICMP Echo Requests | Observed |
| ICMP Echo Replies | Observed |
| Subsequent Ping | Successful |
| Local IPv4 Connectivity | Restored |

The exact number of successful ICMP exchanges, complete ping statistics, and packet-specific response intervals are not explicitly established by the primary source.

### Conceptual ICMP Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20

    ICMP Echo Request ------------->

        <------------- ICMP Echo Reply

    Local IPv4 connectivity restored
```

The successful ARP and ICMP exchanges establish restored local Layer 2 and Layer 3 communication within the documented lab scope.

Successful ping communication does not independently establish the availability of every application service hosted on Server02.

---

## 11. Wireshark Failure Capture Analysis

The original guided troubleshooting document establishes three unanswered broadcast ARP requests during the failure condition.

### Source-Confirmed Failure Capture Inventory

| Protocol or Event | Documented Count |
|---|---|
| Broadcast ARP Requests | 3 |
| ARP Replies | 0 |
| ICMP Packets | 0 |

### Documented ARP Address Information

| Field | Value |
|---|---|
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| ARP Sender IPv4 Address | 192.168.50.10 |
| ARP Target IPv4 Address | 192.168.50.20 |
| ARP Target Hardware Address | 00:00:00:00:00:00 |

The Ethernet broadcast destination and the all-zero ARP target hardware address serve different purposes.

The Ethernet destination identifies broadcast delivery across the local Ethernet network.

The ARP target hardware address represents the unknown hardware address being resolved.

### Conceptual Failure Sequence

```text
Server01                         Server02
192.168.50.10                    192.168.50.20
                                 enp0s8 DOWN

    Broadcast ARP Request --------->

    No reply

    Broadcast ARP Request --------->

    No reply

    Broadcast ARP Request --------->

    No reply

    Neighbor resolution unsuccessful
```

The three ARP requests are explicitly supported by the original guided troubleshooting document.

Exact packet timestamps, frame lengths, retry intervals, Ethernet padding, and complete header values require original PCAP verification.

---

## 12. Wireshark Successful Capture Analysis

After the affected interface was restored, the original guided troubleshooting document establishes successful ARP request/reply communication followed by ICMP Echo Request/Reply pairs.

### Source-Confirmed Successful Communication

| Event | Documented Result |
|---|---|
| ARP Request | Observed |
| ARP Reply | Observed |
| Destination MAC Resolution | Successful |
| ICMP Echo Request | Observed |
| ICMP Echo Reply | Observed |
| Local IPv4 Communication | Restored |

### Conceptual Successful Sequence

```text
Server01                         Server02
192.168.50.10                    192.168.50.20
                                 enp0s8 UP

    ARP Request -------------------->

        <------------------- ARP Reply

    ICMP Echo Request -------------->

        <-------------- ICMP Echo Reply

    Successful local communication
```

This conceptual sequence represents the documented successful ARP and ICMP communication.

It does not establish the exact number or ordering of every packet in the successful capture.

### Historical Supplementary Capture Analysis

The original repository Markdown included additional packet-specific analysis describing:

- An eight-packet successful capture.
- Initial broadcast ARP resolution.
- Two ICMP Echo Request/Reply pairs.
- Directional packet inventories.
- Individual frame lengths.
- ICMP identifier and sequence-number values.
- ICMP payload comparisons.
- Packet timing measurements.
- An additional reverse-direction unicast ARP exchange.

These details remain historical supplementary observations pending original PCAP verification.

The primary source independently supports successful ARP and ICMP communication but does not explicitly establish every additional packet-specific observation.

---

## 13. ARP Protocol Analysis

Address Resolution Protocol (ARP) provides IPv4-to-hardware address resolution on applicable local networks.

For IPv4 communication over Ethernet, ARP commonly establishes the destination MAC address required for local frame delivery.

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
| Target Protocol Address | IPv4 address associated with the target |

These values describe standard Ethernet/IPv4 ARP protocol structure.

Their inclusion does not independently establish the complete captured field inventory of every INC-005 packet.

### ARP Request Interpretation

A conventional broadcast ARP request asks which local endpoint owns a specified IPv4 address.

The request normally includes:

- The sender's hardware address.
- The sender's IPv4 address.
- The target IPv4 address.
- A target hardware address that may be unknown and represented by zeros.

### ARP Reply Interpretation

An ARP reply provides the relevant hardware address associated with the requested protocol address.

The original guided troubleshooting document establishes that Server02 responded with:

```text
08:00:27:d3:71:b3
```

This successful resolution enabled subsequent normal unicast IPv4 communication between the two lab servers.

---

## 14. Ethernet Broadcast and Unicast Communication

### Ethernet Broadcast

The standard Ethernet broadcast destination is:

```text
ff:ff:ff:ff:ff:ff
```

Broadcast ARP requests are commonly used when the required destination hardware address is not known.

The documented failure capture contained three broadcast ARP requests.

### Ethernet Unicast

Unicast Ethernet communication targets a particular destination hardware address.

ARP requests may also be transmitted using unicast Ethernet destinations when applicable neighbor information is already available.

An ARP request does not necessarily have to use an Ethernet broadcast destination.

### Ethernet Destination and ARP Target Hardware Address

These fields belong to different protocol structures.

| Field | Purpose |
|---|---|
| Ethernet Destination MAC | Identify the intended link-layer frame recipient or broadcast destination |
| ARP Target Hardware Address | Identify the target hardware address within the ARP message when applicable |

A broadcast Ethernet destination can coexist with an all-zero ARP target hardware address.

The all-zero ARP target hardware address is explicitly established in the original screenshot #14 description.

The exact Ethernet and ARP header fields of the additional historical unicast ARP exchange require raw PCAP verification.

---

## 15. Ethernet Frame Length and Padding Analysis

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

### Illustrative Ethernet Frame Accounting

A standard untagged Ethernet header contains 14 bytes.

An Ethernet/IPv4 ARP message contains 28 bytes.

```text
14-byte Ethernet header
+ 28-byte ARP message
= 42 bytes before padding and FCS
```

A conventional minimum Ethernet frame contains 64 bytes including the four-byte Frame Check Sequence (FCS).

Excluding the FCS, the corresponding minimum frame length is 60 bytes.

For this illustrative untagged ARP frame:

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

They do not establish the exact recorded lengths of the original INC-005 packets.

### Capture-Specific Considerations

Packet captures may represent frames differently depending on:

- Capture location.
- Virtual network implementation.
- Data-link type.
- Network adapter behavior.
- Capture configuration.
- Padding visibility.
- FCS retention.

Ethernet padding does not increase the length of the ARP message itself.

A captured frame length does not necessarily represent every byte transmitted on the physical medium.

The historical 42-byte and 60-byte frame observations require original PCAP verification.

The exact location or mechanism responsible for adding or omitting padding is not established by the primary source.

---

## 16. ICMP Protocol Analysis

Internet Control Message Protocol (ICMP) supports IPv4 diagnostic and error-reporting functions.

ICMP Echo Request and Echo Reply messages are commonly used to test basic IP reachability.

### Standard ICMP Echo Fields

| Field | Purpose |
|---|---|
| Type | Identify the ICMP message category |
| Code | Provide additional message classification |
| Checksum | Support message integrity checking |
| Identifier | Support correlation of related Echo messages |
| Sequence Number | Support correlation and ordering of Echo exchanges |
| Data | Carry the Echo message payload |

### Standard ICMP Echo Message Types

| Message | Type | Code |
|---|---|---|
| Echo Request | 8 | 0 |
| Echo Reply | 0 | 0 |

The IPv4 protocol number for ICMP is 1.

The conventional ICMP Echo header contains eight bytes.

### Illustrative ICMP Length Accounting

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

The exact ICMP data length, IPv4 header length, IPv4 total length, and captured frame length of the original INC-005 packets require original capture verification.

### Identifier and Sequence Correlation

ICMP identifiers and sequence numbers support correlation of Echo Requests with corresponding Echo Replies.

Echo Replies return the corresponding Echo Request data.

The original repository Markdown included exact ICMP identifier, sequence-number, and payload observations.

Those capture-specific values remain subject to raw PCAP verification.

### TTL Interpretation

Time to Live (TTL) limits the forwarding lifetime of an IPv4 packet.

The exact TTL values in the original INC-005 packets require capture-specific verification.

An observed TTL value alone does not independently establish the complete network path or the exact number of traversed routers without additional context.

---

## 17. Additional Reverse-Direction ARP Analysis

The historical repository Markdown describes an additional ARP exchange after successful ICMP communication.

According to that historical supplementary analysis:

- Server02 initiated an additional ARP request toward Server01.
- The request used a unicast Ethernet destination.
- Server01 returned an ARP reply.
- The exchange occurred after successful ICMP communication.

The original guided troubleshooting document does not explicitly describe this additional exchange.

Its occurrence, exact packet position, header fields, and timing remain subject to original PCAP verification.

### Possible Technical Interpretation

Operating systems may perform additional neighbor reachability verification after an initial hardware address mapping has been established.

Such activity may involve unicast ARP requests when applicable neighbor information is available.

However, packet traffic alone does not necessarily establish:

- The exact internal Linux neighbor state.
- A specific neighbor-state transition.
- The kernel timer responsible for the request.
- The complete operating system decision process.

The historical exchange should not be attributed to a specific internal neighbor-state transition without additional evidence.

### Reverse-Direction ARP and RARP

An ordinary ARP request initiated by the opposite endpoint is still ARP.

It is not the separate Reverse Address Resolution Protocol (RARP).

The term reverse-direction ARP describes the communication direction in this historical supplementary analysis.

It does not identify a different protocol.

No ARP spoofing or poisoning event is established by the primary source.

---

## 18. Packet Timing and Historical Measurements

Packet timestamps can support measurements of observed communication intervals.

### Common ARP and ICMP Timing Measurements

| Measurement | Purpose |
|---|---|
| ARP Retry Interval | Measure time between observed ARP requests |
| ARP Response Interval | Measure time between a request and corresponding reply |
| ARP-to-ICMP Interval | Measure time between successful resolution and subsequent ICMP traffic |
| ICMP Response Interval | Measure time between an Echo Request and corresponding Echo Reply |
| Capture Duration | Measure time between the first and last captured packets |

These measurements depend on capture location, timestamp resolution, packet correlation, and capture boundaries.

Capture-observed ICMP response intervals should not automatically be treated as complete ping statistics or universal network latency benchmarks.

The duration of a packet capture also does not independently establish the duration of the troubleshooting incident or repair process.

### Historical Supplementary Measurements

The original repository Markdown included exact measurements concerning:

- Failure capture duration.
- Successful capture duration.
- ARP retry intervals.
- Initial ARP response time.
- ARP-to-ICMP transition timing.
- Individual ICMP response intervals.
- Timing of the additional historical ARP exchange.
- Directional packet counts.
- Ethernet frame lengths.
- IPv4 and ICMP message lengths.
- ICMP identifiers and sequence numbers.
- ICMP payload comparisons.

These measurements require original PCAP verification.

Arithmetic consistency alone does not independently establish that the recorded values match the original packet captures.

The original historical supplementary analysis remains available in the supplied repository ZIP for subsequent verification.

---

## 19. Failure and Success Comparison

| Characteristic | Failure Condition | Successful Condition |
|---|---|---|
| Source Device | Server01 | Server01 |
| Destination Device | Server02 | Server02 |
| Destination IPv4 Address | 192.168.50.20 | 192.168.50.20 |
| Private Network | labnet | labnet |
| Source Route Selection | Valid direct route | Local communication restored |
| Destination Private Interface | Down | UP |
| Destination IPv4 Address After Repair | Not established during failure | 192.168.50.20/24 |
| Neighbor Resolution | Failed | Successful |
| Documented Neighbor State | FAILED | Exact post-repair state not specified |
| ARP Requests | Three broadcast requests | Successful request/reply communication |
| ARP Replies | None observed | Observed |
| Destination MAC Resolution | Unsuccessful | Successful |
| ICMP Traffic | None in failure capture | Echo Request/Reply pairs |
| Ping Result | 100% packet loss | Successful |
| Local IPv4 Connectivity | Unavailable | Restored |

The comparison demonstrates that appropriate route selection did not guarantee destination reachability.

Restoring the affected destination interface resolved the neighbor-resolution failure and enabled successful local IPv4 communication.

Exact successful capture packet counts and complete transport timing comparisons require original packet verification.

---

## 20. Wireshark Display Filters

The following sixteen filters provide supplementary references for analyzing ARP and ICMP communication.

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

### ARP Messages Targeting Server02

```wireshark
arp.dst.proto_ipv4 == 192.168.50.20
```

Displays ARP messages containing Server02's IPv4 address as the target protocol address.

### ARP Messages Originating from Server01

```wireshark
arp.src.proto_ipv4 == 192.168.50.10
```

Displays ARP messages containing Server01's IPv4 address as the sender protocol address.

### ARP Messages Originating from Server02

```wireshark
arp.src.proto_ipv4 == 192.168.50.20
```

Displays ARP messages containing Server02's IPv4 address as the sender protocol address.

### Broadcast ARP Requests

```wireshark
arp.opcode == 1 && eth.dst == ff:ff:ff:ff:ff:ff
```

Displays ARP requests using the Ethernet broadcast destination.

### Unknown ARP Target Hardware Address

```wireshark
arp.opcode == 1 && arp.dst.hw_mac == 00:00:00:00:00:00
```

Displays ARP requests containing an all-zero target hardware address.

### Reverse-Direction ARP Requests

```wireshark
arp.opcode == 1 && arp.src.proto_ipv4 == 192.168.50.20 && arp.dst.proto_ipv4 == 192.168.50.10
```

Displays ARP requests originating from Server02 and targeting Server01.

This is a supplementary analysis reference and does not establish that the historical additional exchange has been independently verified.

### All ICMP Traffic

```wireshark
icmp
```

Displays traffic decoded as IPv4 ICMP.

### ICMP Echo Requests

```wireshark
icmp.type == 8 && icmp.code == 0
```

Displays conventional ICMP Echo Request messages.

### ICMP Echo Replies

```wireshark
icmp.type == 0 && icmp.code == 0
```

Displays conventional ICMP Echo Reply messages.

### ICMP Communication Between Both Servers

```wireshark
icmp && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

Displays ICMP traffic involving both lab servers.

### ICMP Traffic from Server01 to Server02

```wireshark
icmp && ip.src == 192.168.50.10 && ip.dst == 192.168.50.20
```

Displays ICMP traffic originating from Server01 and targeting Server02.

### ICMP Traffic from Server02 to Server01

```wireshark
icmp && ip.src == 192.168.50.20 && ip.dst == 192.168.50.10
```

Displays ICMP traffic originating from Server02 and targeting Server01.

### Combined ARP and ICMP Traffic

```wireshark
arp || icmp
```

Displays ARP and ICMP communication.

### Filter Interpretation

ARP protocol address fields should be used when filtering ARP messages by sender or target IPv4 addresses.

The ip.addr field applies to IP packet dissection and does not directly substitute for ARP protocol address fields.

Exact ICMP identifier and sequence-number filters should be constructed from the actual capture being analyzed rather than assuming that historical values apply to other captures.

These sixteen filters are supplementary analysis references.

The original guided troubleshooting document does not explicitly identify the execution of particular Wireshark display filters.

Their inclusion does not imply that all sixteen filters were executed during the original exercise.

---

## 21. Supplementary Linux Diagnostic Commands

The following nine commands provide additional diagnostic options for similar local reachability incidents.

### Verify IP Configuration

Run on both servers:

```bash
ip addr show enp0s8
```

Displays IPv4 and IPv6 addressing information associated with the private network interface.

---

### Inspect Interface State

Run on both servers:

```bash
ip link show enp0s8
```

Displays interface attributes and available administrative and operational link-state indicators.

---

### Test Local IPv4 Connectivity

Run on Server01:

```bash
ping -c 3 192.168.50.20
```

Sends three ICMP Echo Requests toward Server02.

The original guided documentation establishes ping usage but does not specify this exact packet-count option.

---

### Verify Route Selection

Run on Server01:

```bash
ip route get 192.168.50.20
```

Displays the selected route toward Server02.

This exact command is explicitly documented during the original investigation.

---

### Inspect the Destination Neighbor Entry

Run on Server01:

```bash
ip neigh show 192.168.50.20
```

Displays neighbor information associated with Server02.

This exact command is explicitly documented during the original investigation.

---

### Inspect Neighbors Associated with the Private Interface

```bash
ip neigh show dev enp0s8
```

Displays neighbor entries associated with the specified private interface.

---

### Monitor Neighbor-State Changes

```bash
ip monitor neigh
```

Monitors neighbor-related events reported by the Linux networking subsystem.

This command may assist with investigating neighbor-state changes during a controlled reproduction.

It is not documented as executed during the original exercise.

---

### Capture ARP and ICMP Traffic

Run on the appropriate lab endpoint:

```bash
sudo tcpdump -i enp0s8 -nn -e 'arp or icmp'
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `tcpdump` | Capture and inspect network traffic |
| `-i enp0s8` | Select the private network interface |
| `-nn` | Disable applicable address and service-name resolution |
| `-e` | Include link-layer header information in displayed output |
| `'arp or icmp'` | Capture traffic matching the ARP or ICMP filter |

The original guided troubleshooting document establishes tcpdump usage but does not specify this exact capture command.

---

### Inspect Interface Statistics

```bash
ip -s link show enp0s8
```

Displays interface information and associated traffic statistics.

These statistics may assist with investigating interface errors, dropped packets, and traffic activity.

### Evidence Attribution

The original guided troubleshooting document explicitly records:

```bash
ip route get 192.168.50.20
```

```bash
ip neigh show 192.168.50.20
```

The remaining complete diagnostic command forms are supplementary references unless separately established by the original documentation.

The corrective command is documented separately in the resolution section.

---

## 22. Post-Resolution Verification Summary

| Verification Item | Documented Result |
|---|---|
| Original Connectivity Failure | Documented |
| Destination Host Unreachable | Documented |
| Original Ping Packet Loss | 100% |
| Direct Route Selection | Valid |
| FAILED Neighbor Entry | Identified |
| Broadcast ARP Requests | 3 |
| ARP Replies During Failure | None observed |
| ICMP Traffic During Failure | None observed |
| Destination Interface Down | Identified |
| Interface Restoration | Completed |
| Restored Interface State | UP |
| Expected Destination IPv4 Address | 192.168.50.20/24 |
| Successful ARP Request/Reply | Documented |
| Destination MAC Address | 08:00:27:d3:71:b3 |
| Successful ICMP Echo Request/Reply | Documented |
| Subsequent Ping Communication | Successful |
| Local IPv4 Connectivity | Restored |
| Exact Successful Capture Inventory | Raw verification pending |
| Exact Ethernet Frame Lengths and Padding | Raw verification pending |
| Exact ICMP Identifiers and Sequences | Raw verification pending |
| Exact ICMP Payload Comparisons | Raw verification pending |
| Additional Reverse-Direction ARP Exchange | Raw verification pending |
| Application Service Availability | Not independently established |
| Persistent Configuration Across Reboots | Not independently established |

The combined host-level diagnostics and documented packet observations establish that the original local reachability failure was successfully resolved.

---

## 23. Supplementary Security Considerations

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

Traditional ARP does not provide cryptographic authentication of IPv4-to-MAC address associations.

In an untrusted Layer 2 environment, forged ARP messages could potentially manipulate neighbor information and redirect or disrupt communication.

No ARP spoofing or poisoning event is established by the original guided troubleshooting document.

Original packet captures should be preserved as evidence.

Any sanitized or recreated publication artifact should be clearly identified and must not be represented as an unchanged original capture.

The binary integrity and preservation status of the original PCAP files have not been independently established during the current documentation review.

---

### Availability

The unavailable destination interface prevented successful neighbor resolution and normal local IPv4 communication.

This represented a controlled availability failure affecting access to Server02 through its private network interface.

Restoring the interface resolved the documented connectivity problem.

The exercise does not establish that every other interface or application service on Server02 was unavailable during the failure.

Successful ARP resolution and ICMP communication establish restored local connectivity within the documented scope.

---

### Recommended Improvements

In managed environments:

- Monitor network interface availability and operational state.
- Verify IP addressing and subnet configuration.
- Investigate failed neighbor entries before unnecessarily modifying valid routes.
- Verify virtual network attachments when troubleshooting virtual machines.
- Correlate ARP behavior with host-level interface diagnostics.
- Monitor unexpected changes in IPv4-to-MAC address associations.
- Use appropriate Layer 2 protections where supported by the network infrastructure.
- Verify restored application connectivity when an incident affects application services.
- Verify persistent network configuration when a permanent repair is required.
- Preserve original packet evidence before preparing sanitized publication copies.

These recommendations are supplementary security and operational considerations.

They are not presented as additional corrective actions performed during the original guided exercise.

The original screenshots and packet captures require confidentiality, integrity, and publication suitability review before public release.

---

## 24. Key Troubleshooting Findings

- A valid IPv4 route does not guarantee destination reachability.
- Same-subnet IPv4 communication normally does not require a default gateway.
- Normal unicast IPv4 communication over Ethernet requires an appropriate destination hardware address.
- A FAILED neighbor entry can identify a problem beyond route selection.
- Repeated unanswered ARP requests indicate unsuccessful local address resolution within the observed interval.
- Unanswered ARP requests alone do not establish the underlying cause.
- Destination interface state must be verified independently.
- Administrative interface state and operational connectivity are distinct.
- An interface restoration command does not independently establish persistent configuration.
- The Ethernet destination address and ARP target hardware address are separate fields.
- ARP requests may use broadcast or unicast Ethernet destinations.
- Ethernet padding does not change the length of the ARP message itself.
- Successful ARP resolution enables subsequent normal unicast IPv4 communication.
- ICMP identifiers and sequence numbers support request/reply correlation.
- A host-level Destination Host Unreachable message does not independently establish the presence of a captured ICMP error packet.
- Capture-observed response intervals should not be treated as universal latency measurements.
- Successful ping communication does not independently verify every application service.
- Packet evidence should be correlated with host-level diagnostics when establishing root cause.
- Additional packet exchanges should be documented without inventing unsupported internal host behavior.

---

## 25. Skills Demonstrated

- Structured network troubleshooting.
- Linux network interface diagnostics.
- IPv4 addressing and subnet interpretation.
- Linux route-selection analysis.
- Linux neighbor-table inspection.
- ARP failure analysis.
- Local IPv4 connectivity troubleshooting.
- Ethernet broadcast communication analysis.
- MAC address resolution.
- ICMP Echo Request/Reply analysis.
- Layer 2 and Layer 3 failure isolation.
- tcpdump packet capture.
- Wireshark ARP and ICMP analysis.
- Host-level and packet-level evidence correlation.
- Controlled network interface restoration.
- Evidence-based root-cause identification.
- Post-resolution connectivity verification.
- Structured troubleshooting ticket documentation.

### Supplementary Technical Analysis Topics

The ticket also includes supporting technical references covering:

- Linux neighbor-state interpretation.
- Ethernet and ARP header structure.
- Ethernet broadcast and unicast communication.
- Ethernet frame lengths and padding.
- ICMP header structure.
- ICMP identifier and sequence-number correlation.
- ICMP payload comparison.
- IPv4 and ICMP protocol overhead.
- Packet timing interpretation.
- Possible neighbor reachability verification.
- ARP-related security considerations.

These supplementary topics are distinguished from packet-specific observations established by the original guided troubleshooting documentation.

---

## 26. Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #13 | Host Reachability Failure Linux Evidence |
| Screenshot #14 | ARP Resolution Failure Packet Analysis (Linux + Wireshark) |
| Screenshot #15 | ARP & ICMP Reachability Success Verification (Linux + Wireshark) |
| `Scenario_05_Host_Reachability_Failure.pcap` | Three unanswered broadcast ARP requests |
| `Scenario_05_Host_Reachability_Success.pcap` | Successful ARP resolution and ICMP communication |

The screenshot descriptions and numbering follow the original guided troubleshooting documentation.

The failure and success PCAP filenames follow the existing repository documentation.

### Historical Supplementary Success Capture Analysis

The original repository Markdown additionally describes two successful ICMP exchanges and a reverse-direction unicast ARP exchange.

These additional packet-specific observations require original success PCAP verification.

The additional reverse-direction ARP exchange is not attributed to screenshot #15 without separate visual verification.

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and Updated |
| Screenshot #13 | Visual verification pending |
| Screenshot #14 | Visual verification pending |
| Screenshot #15 | Visual verification pending |
| Failure PCAP | Raw packet verification pending |
| Success PCAP | Raw packet verification pending |
| PCAP Confidentiality Review | Pending |
| PCAP Integrity Verification | Pending |
| PCAP Publication Suitability | Pending |

The original repository Markdown identifies both failure and success PCAP files for supplementary packet analysis.

Their current standalone availability and contents require separate verification.

The historical supplementary packet analysis remains preserved in the original repository Markdown contained in the supplied repository ZIP.

Screenshot and PCAP publication remain subject to the separate evidence verification process.

---

## 27. Source Documentation

This ticket is based on the original Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Lab_2_Wireshark_Foundation(1).docx`

The original guided troubleshooting document establishes:

- The reported local connectivity failure.
- Destination Host Unreachable.
- The original 100% ping packet loss.
- Valid direct route selection through enp0s8.
- The documented route inspection command.
- The documented neighbor inspection command.
- The FAILED neighbor entry.
- tcpdump and Wireshark usage.
- Three unanswered broadcast ARP requests.
- The all-zero ARP target hardware address.
- The absence of ICMP traffic in the failure capture.
- Server02's private interface being down.
- The documented interface restoration command.
- The restored UP interface state.
- The restored 192.168.50.20/24 IPv4 address.
- Successful ARP resolution.
- Server02's MAC address.
- Successful ICMP Echo Request/Reply communication.
- Successful subsequent ping communication.
- Restored local Layer 2 and Layer 3 communication.
- Portfolio screenshot references #13 through #15.

The Linux primary lab and foundational Wireshark documentation provide supporting network architecture and endpoint configuration context.

Standard protocol explanations, reconstructed commands, supplementary diagnostic references, display filters, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

Exact packet-specific measurements requiring raw PCAP verification are not presented as independently verified evidence.

---

## 28. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-002 — ARP Request and Reply](../foundational-exercises/FND-002-arp-request-reply.md)
- [FND-003 — ICMP Echo Request and Reply](../foundational-exercises/FND-003-icmp-echo-request-reply.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [INC-003 — SSH Public-Key Authentication Failure](INC-003-ssh-authentication-failure.md)
- [INC-004 — HTTP 403 Forbidden](INC-004-http-403-forbidden.md)
- [Linux and Wireshark Troubleshooting](../README.md)

---

## 29. Final Status

**Ticket Status:** Completed — Resolution Verified

**Classification:** Guided Troubleshooting

**Environment:** Controlled Linux Homelab

**Private Network:** VirtualBox Internal Network — labnet

**Root Cause:** Server02's private network interface enp0s8 was down

**Original Connectivity Result:** Destination Host Unreachable

**Original Ping Packet Loss:** 100%

**Route Selection:** Valid direct route

**Original Neighbor State:** FAILED

**Failure Capture:** Three unanswered broadcast ARP requests and no ICMP traffic

**Corrective Action:** Restored Server02's private network interface

**Restored Interface State:** UP

**Restored IPv4 Address:** 192.168.50.20/24

**Destination MAC Resolution:** Successful

**Resolved Destination MAC Address:** 08:00:27:d3:71:b3

**Post-Resolution ICMP Communication:** Successful

**Local IPv4 Connectivity:** Restored

**Technical Outcome:** Server01 retained a valid direct route toward Server02 but could not complete ARP resolution because Server02's private network interface was down. The affected interface was restored, successful ARP resolution was established, and ICMP Echo Request/Reply communication resumed.

This ticket demonstrates structured, evidence-based troubleshooting of local IPv4 reachability failures through route-selection analysis, neighbor-table inspection, ARP packet analysis, destination interface diagnostics, corrective interface restoration, and post-resolution connectivity verification.

It represents a completed guided homelab troubleshooting exercise rather than an independent or production incident.
