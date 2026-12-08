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

This guided troubleshooting ticket demonstrates structured investigation of a local IPv4 connectivity failure despite valid route selection.

The investigation combines Linux connectivity testing, route inspection, neighbor-table analysis, ARP packet analysis, destination interface inspection, corrective interface restoration, and post-resolution connectivity verification.

Server02's private network interface was identified as down, preventing Server01 from resolving the destination MAC address through ARP.

Restoring the affected interface reestablished successful ARP resolution and ICMP communication between the two virtual machines.

Subsequent raw packet capture verification confirmed three unanswered broadcast ARP requests during the failure and eight packets demonstrating successful ARP and ICMP communication following the repair.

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

Both MAC addresses were directly verified in the supplied original packet captures.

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

### Troubleshooting Objectives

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

The Destination Host Unreachable message represents host-level diagnostic evidence.

It must not be interpreted as an ICMP Destination Unreachable packet observed in the saved failure capture.

Direct inspection of the supplied failure PCAP confirmed that it contains three ARP requests and no ICMP packets.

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
| ip | Inspect or manage Linux networking configuration |
| route | Access routing information |
| get | Determine the selected route for a destination |
| 192.168.50.20 | Specify the affected destination |

The command continued to identify a valid direct route through enp0s8.

### Documented Route Findings

| Parameter | Result |
|---|---|
| Destination | 192.168.50.20 |
| Selected Interface | enp0s8 |
| Source IPv4 Address | 192.168.50.10 |
| Route Type | Direct local route |
| Destination Subnet | 192.168.50.0/24 |
| Route Selection | Appropriate |

The destination was located on the same private IPv4 subnet as Server01.

This established that the documented route selection was appropriate for the destination.

However, a valid route does not establish that the destination interface is operational or that its MAC address can be resolved.

The complete original route command output is not reconstructed as an exact transcript.

---

### Step 3 — Inspect the Neighbor Table

The destination neighbor entry was inspected on Server01 using:

```bash
ip neigh show 192.168.50.20
```

### Command Breakdown

| Component | Purpose |
|---|---|
| ip | Inspect or manage Linux networking configuration |
| neigh | Access the neighbor table |
| show | Display neighbor entries |
| 192.168.50.20 | Identify the affected neighbor |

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

The original guided troubleshooting document confirms the use of tcpdump but does not specify the complete capture command.

### Documented ARP Request

```text
Who has 192.168.50.20?
Tell 192.168.50.10
```

The failure capture contained three broadcast ARP requests.

No corresponding ARP reply was observed.

The original guided documentation also establishes that the failure capture contained no ICMP traffic.

### Verified Packet Findings

| Verification Item | Result |
|---|---|
| ARP Sender IPv4 Address | 192.168.50.10 |
| ARP Sender MAC Address | 08:00:27:5f:d0:27 |
| ARP Target IPv4 Address | 192.168.50.20 |
| ARP Request Delivery Type | Broadcast |
| ARP Requests | 3 |
| ARP Replies | 0 |
| ARP Target Hardware Address | 00:00:00:00:00:00 |
| ICMP Packets | 0 |

These observations established that Server01 was attempting to resolve the destination MAC address but could not complete ARP resolution within the captured interval.

Without a usable neighbor mapping, normal unicast ICMP Echo Requests could not be delivered to Server02 through the intended Ethernet path.

The exact internal Linux packet queuing, retry, and disposal behavior is not established by the captured packets.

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

Other conditions could produce similar packet observations, including:

- Incorrect destination IPv4 addressing.
- An unavailable destination host.
- Incorrect virtual network configuration.
- Ethernet connectivity problems.
- VLAN membership mismatches in switched environments.
- Other Layer 2 communication restrictions.

The documented destination interface inspection established the specific cause in this controlled homelab.

---

## 4. Root Cause Analysis

### Identified Root Cause

Server02's private network interface, enp0s8, was down.

Server01 retained a valid direct route toward 192.168.50.20 through its own enp0s8 interface.

However, Server02 could not respond to the required ARP requests through its unavailable private network interface.

Consequently, Server01 could not establish a usable IPv4-to-MAC address mapping for Server02.

Normal unicast IPv4 communication between the hosts could not proceed through the intended private network.

### Failure Sequence

```text
Server02 enp0s8 down
          |
          v
Server01 sends ARP requests
          |
          v
No ARP reply observed
          |
          v
Neighbor resolution fails
          |
          v
Normal IPv4 delivery fails
          |
          v
Ping reports unreachable
```

### Supporting Evidence

- Server01 reported Destination Host Unreachable.
- The connectivity test reported 100% packet loss.
- Server01 retained a valid direct route through enp0s8.
- The destination neighbor entry was FAILED.
- The failure PCAP contained three broadcast ARP requests.
- No corresponding ARP reply appeared in the failure capture.
- No ICMP packets appeared in the failure capture.
- Server02's private interface was identified as down.
- Restoring the interface reestablished successful ARP communication.
- ICMP Echo Request/Reply exchanges resumed after the repair.

### Root Cause Classification

| Category | Finding |
|---|---|
| Source Route Selection | Appropriate |
| Destination Interface | Down |
| Local Neighbor Resolution | Failed |
| ARP Request Transmission | Observed |
| ARP Reply Reception | Not observed |
| IPv4 Connectivity | Unavailable |
| Primary Root Cause | Destination interface down |

### Evidence Limitation

The failure PCAP establishes unsuccessful ARP resolution during the captured interval.

It does not independently establish the administrative or operational state of Server02's interface.

That conclusion is supported by the original guided troubleshooting documentation and the successful recovery following interface restoration.

---

## 5. Resolution

Server02's private network interface was restored.

### Documented Corrective Command

On Server02:

```bash
sudo ip link set enp0s8 up
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with authorized elevated privileges |
| ip | Manage Linux networking configuration |
| link | Access network interface configuration |
| set | Modify the specified interface |
| enp0s8 | Identify the affected interface |
| up | Enable the interface administratively |

The original guided troubleshooting document confirms that the interface returned to the UP state with its expected IPv4 address:

```text
192.168.50.20/24
```

### Why This Corrected the Failure

Restoring the destination interface allowed Server02 to resume communication over the private virtual network.

Server02 could subsequently receive and respond to ARP requests for its IPv4 address.

Server01 could obtain the destination MAC address required for normal unicast IPv4 delivery.

Successful ICMP communication resumed.

### Before-and-After Comparison

| Attribute | Before | After |
|---|---|---|
| Server02 Interface | Down | UP |
| Server01 Route | Valid | Valid |
| ARP Resolution | Failed | Successful |
| Destination MAC Resolution | Unsuccessful | Successful |
| ICMP Communication | Failed | Successful |
| Local IPv4 Connectivity | Unavailable | Restored |

### Resolution Scope

The documented corrective action restored the affected interface.

The original guided troubleshooting document does not establish additional corrective actions involving:

- Routing table modifications.
- Default gateway changes.
- Static neighbor entries.
- Firewall rule changes.
- Netplan configuration changes.
- Network service restarts.
- VirtualBox network adapter reconfiguration.
- Operating system restart.

No additional corrective actions are attributed to the original guided ticket.

The command changes the interface's runtime administrative state. It does not independently establish persistent network configuration across future system restarts.

---

## 6. Post-Resolution Verification

Following the interface restoration, the original guided documentation confirms that:

- Server02's enp0s8 interface returned to the UP state.
- Server02 retained its expected IPv4 address.
- Server01 successfully resolved Server02 through ARP.
- Server02 responded with its MAC address.
- ICMP Echo Request/Reply communication resumed.
- Ping communication between the hosts succeeded.
- Wireshark confirmed restored ARP and IPv4/ICMP communication.

### Verified Destination Mapping

| Parameter | Value |
|---|---|
| Destination IPv4 Address | 192.168.50.20 |
| Destination MAC Address | 08:00:27:d3:71:b3 |
| Neighbor Resolution | Successful |
| ICMP Communication | Successful |

The supplied successful packet capture independently confirms the successful ARP and ICMP exchanges.

### Verification Results

| Verification Item | Result |
|---|---|
| Interface Restoration | Documented |
| Expected IPv4 Configuration | Verified in original documentation |
| Initial ARP Request | Observed |
| Initial ARP Reply | Observed |
| ICMP Echo Requests | 2 observed |
| ICMP Echo Replies | 2 observed |
| Additional Reverse ARP Exchange | Observed |
| Local IPv4 Connectivity | Restored |

The successful ping and packet observations establish restored IPv4 reachability between the two hosts under the tested conditions.

They do not independently establish the availability of every application service hosted on Server02.

---

## 7. Verified Raw Packet Captures

Two original packet captures were supplied for this guided troubleshooting ticket.

### Failure Capture

Actual supplied filename:

`Scenario_05_Host_Reachability_Failure(1).pcap`

### Success Capture

Actual supplied filename:

`Scenario_05_Host_Reachability_Success(1).pcap`

### Capture Comparison

| Attribute | Failure | Success |
|---|---|---|
| File Format | Classic PCAP | Classic PCAP |
| File Size | 198 bytes | 748 bytes |
| Packet Records | 3 | 8 |
| ARP Requests | 3 | 2 |
| ARP Replies | 0 | 2 |
| ICMP Echo Requests | 0 | 2 |
| ICMP Echo Replies | 0 | 2 |
| Capture Duration | 2.087242 s | 5.277398 s |
| Neighbor Resolution | Unsuccessful | Successful |
| IPv4 Communication | Not observed | Successful ICMP |

### Evidence Integrity

All 11 packet records across both supplied captures were directly inspected during subsequent portfolio verification.

All packet records were complete, with matching captured and original frame lengths.

Both original supplied PCAPs were preserved without modification.

Their corresponding copies in the corrected master archive are byte-identical to the supplied files.

Byte-for-byte equivalence with separately retained historical capture files has not been established.

The complete original commands used to save the supplied captures are not independently established.

---

## 8. Verified Failure Capture Analysis

The supplied failure capture contains three Ethernet ARP request frames.

All three requests originated from Server01 and targeted Server02's IPv4 address.

### Complete Failure Packet Sequence

| Frame | Relative Time | Frame Length | Event |
|---|---|---|---|
| 1 | 0.000000 s | 42 bytes | Broadcast ARP Request |
| 2 | 1.064326 s | 42 bytes | Broadcast ARP Request |
| 3 | 2.087242 s | 42 bytes | Broadcast ARP Request |

### Verified Ethernet Fields

All three failure frames contain the following Ethernet fields:

| Field | Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | ff:ff:ff:ff:ff:ff |
| EtherType | 0x0806 |
| Encapsulated Protocol | ARP |

The Ethernet destination is the broadcast MAC address.

This allows the request to be distributed within the applicable local Ethernet broadcast domain.

### Verified ARP Fields

| Field | Value |
|---|---|
| Hardware Type | 1 — Ethernet |
| Protocol Type | 0x0800 — IPv4 |
| Hardware Address Length | 6 bytes |
| Protocol Address Length | 4 bytes |
| Operation Code | 1 — Request |
| Sender Hardware Address | 08:00:27:5f:d0:27 |
| Sender Protocol Address | 192.168.50.10 |
| Target Hardware Address | 00:00:00:00:00:00 |
| Target Protocol Address | 192.168.50.20 |

### ARP Request Interpretation

```text
Who has 192.168.50.20?
Tell 192.168.50.10
```

Server01 advertised its own IPv4 and MAC addresses while requesting the hardware address associated with Server02's IPv4 address.

The all-zero target hardware field indicates that the request is seeking the target hardware address.

The Ethernet broadcast destination and ARP target hardware field represent separate protocol fields.

### Failure Communication Flow

```text
Server01             Server02
192.168.50.10        192.168.50.20

ARP Request 1 -------------->
             No reply observed

ARP Request 2 -------------->
             No reply observed

ARP Request 3 -------------->
             No reply observed
```

The arrows summarize the intended destination of the ARP requests. The actual Ethernet destination of each request was broadcast.

### Failure Capture Findings

- Three broadcast ARP requests were observed.
- All three targeted 192.168.50.20.
- No ARP replies were captured.
- No ICMP Echo Requests were captured.
- No ICMP Echo Replies were captured.
- No ICMP Destination Unreachable packets were captured.
- No IPv4 packets were captured.

The capture establishes unsuccessful neighbor resolution during the recorded interval.

It does not independently establish whether other unrelated traffic existed outside the capture scope.

---

## 9. ARP Request Timing Analysis

### Verified Request Intervals

| Interval | Duration |
|---|---|
| Frame 1 to Frame 2 | 1.064326 s |
| Frame 2 to Frame 3 | 1.022916 s |
| First to Last Frame | 2.087242 s |

The observed ARP requests occurred approximately one second apart.

These intervals are consistent with repeated attempts to resolve the destination hardware address.

### Timing Limitations

The supplied capture does not independently establish:

- The complete Linux neighbor retry configuration.
- The exact configured ARP retransmission timer.
- The complete number of resolution attempts outside the capture.
- The precise time at which the neighbor entry became FAILED.
- The total duration of the original connectivity test.
- The total incident or repair duration.

The recorded intervals describe the supplied packet evidence rather than the complete operating system neighbor-resolution process.

---

## 10. Verified Success Capture Analysis

The supplied successful capture contains eight packets demonstrating restored ARP and ICMP communication.

### Complete Success Packet Sequence

| Frame | Source | Destination | Event |
|---|---|---|---|
| 1 | Server01 | Broadcast | ARP Request |
| 2 | Server02 | Server01 | ARP Reply |
| 3 | Server01 | Server02 | ICMP Echo Request |
| 4 | Server02 | Server01 | ICMP Echo Reply |
| 5 | Server01 | Server02 | ICMP Echo Request |
| 6 | Server02 | Server01 | ICMP Echo Reply |
| 7 | Server02 | Server01 | Unicast ARP Request |
| 8 | Server01 | Server02 | ARP Reply |

### Verified Relative Timestamps

| Frame | Relative Time | Frame Length |
|---|---|---|
| 1 | 0.000000 s | 42 bytes |
| 2 | 0.000363 s | 60 bytes |
| 3 | 0.000368 s | 98 bytes |
| 4 | 0.000554 s | 98 bytes |
| 5 | 1.003078 s | 98 bytes |
| 6 | 1.003480 s | 98 bytes |
| 7 | 5.277387 s | 60 bytes |
| 8 | 5.277398 s | 42 bytes |

### Verified Protocol Distribution

| Protocol | Packet Count |
|---|---|
| ARP Requests | 2 |
| ARP Replies | 2 |
| ICMP Echo Requests | 2 |
| ICMP Echo Replies | 2 |
| Total | 8 |

### Successful Communication Flow

```text
Server01             Server02
192.168.50.10        192.168.50.20

ARP Request ---------------->
            <------ ARP Reply

ICMP Echo Request ---------->
            <----- Echo Reply

ICMP Echo Request ---------->
            <----- Echo Reply

            <---- ARP Request
ARP Reply ------------------>
```

The initial ARP request was broadcast.

The additional reverse-direction ARP request was unicast.

### Interpretation

The initial ARP exchange established successful destination address resolution.

Two ICMP Echo Request/Reply pairs subsequently demonstrated restored IPv4 communication.

The final two frames established an additional successful ARP exchange initiated by Server02.

The exact operating system neighbor-state transition associated with the additional ARP exchange is not independently established by the capture.

---

## 11. Initial Successful ARP Exchange

### Frame 1 — Broadcast ARP Request

| Field | Value |
|---|---|
| Ethernet Source | 08:00:27:5f:d0:27 |
| Ethernet Destination | ff:ff:ff:ff:ff:ff |
| ARP Operation | 1 — Request |
| Sender IPv4 | 192.168.50.10 |
| Sender MAC | 08:00:27:5f:d0:27 |
| Target IPv4 | 192.168.50.20 |
| Target MAC | 00:00:00:00:00:00 |
| Captured Frame Length | 42 bytes |

The initial successful ARP request contains the same essential sender and target fields as the requests in the failure capture.

### Frame 2 — ARP Reply

| Field | Value |
|---|---|
| Ethernet Source | 08:00:27:d3:71:b3 |
| Ethernet Destination | 08:00:27:5f:d0:27 |
| ARP Operation | 2 — Reply |
| Sender IPv4 | 192.168.50.20 |
| Sender MAC | 08:00:27:d3:71:b3 |
| Target IPv4 | 192.168.50.10 |
| Target MAC | 08:00:27:5f:d0:27 |
| Captured Frame Length | 60 bytes |

### ARP Reply Interpretation

```text
192.168.50.20 is at
08:00:27:d3:71:b3
```

Server02 supplied its MAC address in response to Server01's request.

The reply was transmitted directly to Server01's MAC address.

### Troubleshooting Significance

The initial successful ARP exchange establishes the key difference between the failure and success conditions.

During the failure, Server01 repeatedly requested the destination MAC address without receiving a captured reply.

Following the documented interface restoration, Server02 responded successfully.

Normal IPv4 communication subsequently resumed.

---

## 12. Additional Reverse-Direction ARP Exchange

The supplied successful capture contains a second ARP request/reply exchange in frames 7 and 8.

Unlike the initial broadcast ARP request, this exchange was initiated by Server02 and used a unicast Ethernet destination.

### Frame 7 — Unicast ARP Request

| Field | Value |
|---|---|
| Ethernet Source | 08:00:27:d3:71:b3 |
| Ethernet Destination | 08:00:27:5f:d0:27 |
| ARP Operation | 1 — Request |
| Sender IPv4 | 192.168.50.20 |
| Sender MAC | 08:00:27:d3:71:b3 |
| Target IPv4 | 192.168.50.10 |
| Target MAC | 00:00:00:00:00:00 |
| Captured Frame Length | 60 bytes |

### Frame 8 — ARP Reply

| Field | Value |
|---|---|
| Ethernet Source | 08:00:27:5f:d0:27 |
| Ethernet Destination | 08:00:27:d3:71:b3 |
| ARP Operation | 2 — Reply |
| Sender IPv4 | 192.168.50.10 |
| Sender MAC | 08:00:27:5f:d0:27 |
| Target IPv4 | 192.168.50.20 |
| Target MAC | 08:00:27:d3:71:b3 |
| Captured Frame Length | 42 bytes |

### Broadcast Versus Unicast ARP

| Attribute | Initial Request | Additional Request |
|---|---|---|
| Frame | 1 | 7 |
| Initiating Host | Server01 | Server02 |
| Target Host | Server02 | Server01 |
| Ethernet Delivery | Broadcast | Unicast |
| ARP Target MAC | All zeros | All zeros |
| Corresponding Reply | Frame 2 | Frame 8 |

An ARP request does not necessarily use an Ethernet broadcast destination.

A host can send a unicast ARP request to an already known hardware address, including during neighbor reachability verification.

The observed reverse-direction request is consistent with this behavior.

However, the packet alone does not establish the precise Linux neighbor-state transition, timer expiration, or internal reason that triggered the request.

### Troubleshooting Significance

The additional exchange confirms that both hosts successfully participated in ARP request/reply communication following the repair.

It must not be omitted when describing the complete eight-packet successful capture.

---

## 13. Verified MAC Address Analysis

### Endpoint Mapping

| Device | IPv4 Address | MAC Address |
|---|---|---|
| Server01 | 192.168.50.10 | 08:00:27:5f:d0:27 |
| Server02 | 192.168.50.20 | 08:00:27:d3:71:b3 |

Both mappings were directly verified in the supplied packet captures.

### Ethernet Broadcast Address

```text
ff:ff:ff:ff:ff:ff
```

This address identifies Ethernet broadcast delivery within the applicable broadcast domain.

It is used in all three failure requests and the initial successful request.

### All-Zero ARP Target Hardware Address

```text
00:00:00:00:00:00
```

This value appears in the ARP target hardware field of all captured ARP requests.

It does not represent the Ethernet broadcast destination.

The reverse-direction unicast ARP request demonstrates that an Ethernet frame can have a known unicast destination while its ARP target hardware field contains zeros.

### MAC Address Evidence Scope

The observed MAC addresses establish the endpoint mappings used in these supplied captures.

They do not independently establish permanent hardware identity, physical device ownership, or current live interface configuration.

---

## 14. Verified ICMP Analysis

The supplied successful capture contains four IPv4 ICMP packets.

These packets form two Echo Request/Reply pairs.

### Complete ICMP Packet Summary

| Frame | Direction | Type | Code | ID | Seq |
|---|---|---|---|---|---|
| 3 | Server01 to Server02 | 8 | 0 | 1961 | 1 |
| 4 | Server02 to Server01 | 0 | 0 | 1961 | 1 |
| 5 | Server01 to Server02 | 8 | 0 | 1961 | 2 |
| 6 | Server02 to Server01 | 0 | 0 | 1961 | 2 |

### Verified IPv4 Fields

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

All four captured ICMP packets contain the same observed TTL value of 64.

### ICMP Echo Request

| Attribute | Value |
|---|---|
| ICMP Type | 8 |
| ICMP Code | 0 |
| Source IPv4 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 |
| Identifier | 1961 |
| Identifier in Hexadecimal | 0x07a9 |
| Sequence Numbers | 1 and 2 |

### ICMP Echo Reply

| Attribute | Value |
|---|---|
| ICMP Type | 0 |
| ICMP Code | 0 |
| Source IPv4 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.10 |
| Identifier | 1961 |
| Identifier in Hexadecimal | 0x07a9 |
| Sequence Numbers | 1 and 2 |

### Request/Reply Correlation

The identifier and sequence numbers correlate the observed Echo Requests with their corresponding Echo Replies.

The first request and reply use sequence number 1.

The second request and reply use sequence number 2.

The raw ICMP data bytes match within each corresponding request/reply pair.

### Troubleshooting Significance

The successful ICMP exchanges establish that normal IPv4 communication resumed between the hosts.

The packet evidence corroborates the documented interface restoration.

Successful ICMP communication does not independently establish that TCP services, UDP services, DNS resolution, SSH authentication, or HTTP resource access are operational.

---

## 15. Verified ICMP and ARP Timing

### Initial ARP Exchange

| Event | Relative Time |
|---|---|
| ARP Request | 0.000000 s |
| ARP Reply | 0.000363 s |
| Recorded Interval | 0.363 ms |

### First ICMP Exchange

| Event | Relative Time |
|---|---|
| Echo Request | 0.000368 s |
| Echo Reply | 0.000554 s |
| Recorded Interval | 0.186 ms |

### Second ICMP Exchange

| Event | Relative Time |
|---|---|
| Echo Request | 1.003078 s |
| Echo Reply | 1.003480 s |
| Recorded Interval | 0.402 ms |

### Reverse ARP Exchange

| Event | Relative Time |
|---|---|
| ARP Request | 5.277387 s |
| ARP Reply | 5.277398 s |
| Recorded Interval | 0.011 ms |

### Timing Interpretation

The initial ICMP Echo Request appeared five microseconds after the initial ARP reply in the supplied capture.

This sequence illustrates the dependency between successful neighbor resolution and subsequent IPv4 delivery in the documented communication.

The recorded request/reply intervals are timestamp differences measured within the supplied capture.

They do not independently establish:

- Exact application processing time.
- Exact operating system processing time.
- Physical network propagation delay.
- Long-term network latency.
- Production service performance.
- The complete duration of the original troubleshooting activity.

The timing measurements are specific to the captured virtualized lab communication.

---

## 16. Ethernet Frame Length Analysis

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
| 2 | ARP Reply | 60 bytes |
| 3 | ICMP Echo Request | 98 bytes |
| 4 | ICMP Echo Reply | 98 bytes |
| 5 | ICMP Echo Request | 98 bytes |
| 6 | ICMP Echo Reply | 98 bytes |
| 7 | ARP Request | 60 bytes |
| 8 | ARP Reply | 42 bytes |

### ARP Frame Structure

The unpadded Ethernet/ARP structure contains:

| Component | Length |
|---|---|
| Ethernet Header | 14 bytes |
| ARP Message | 28 bytes |
| Total | 42 bytes |

The 60-byte ARP frames in the supplied success capture contain an additional 18 zero-valued padding bytes.

The 42-byte ARP records do not contain those captured padding bytes.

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

Captured frame length should not automatically be treated as the complete physical Ethernet transmission size.

Capture mechanisms may omit Ethernet padding, frame check sequences, or other physical-layer information.

The supplied records do not establish every physical transmission detail.

The verified measurements describe the bytes present in the supplied packet records.

---

## 17. PCAP File Size Reconciliation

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
| Eight Packet Record Headers | 128 bytes |
| Captured Frame Data | 596 bytes |
| Total File Size | 748 bytes |

Captured frame data calculation:

```text
42 + 60 + 98 + 98
+ 98 + 98 + 60 + 42
= 596 bytes
```

Complete file size calculation:

```text
24 + (8 x 16) + 596
= 748 bytes
```

Both calculated file sizes match the actual supplied files.

All 11 packet records contain matching captured and original frame lengths.

The original packet captures were preserved without modification.

---

## 18. Failed Versus Successful Communication

### Complete Comparison

| Attribute | Failure | Success |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.20 |
| Destination Interface | Down | Restored |
| Initial ARP Request | Observed | Observed |
| Broadcast ARP Requests | 3 | 1 |
| Unicast ARP Requests | 0 | 1 |
| ARP Replies | 0 | 2 |
| ICMP Echo Requests | 0 | 2 |
| ICMP Echo Replies | 0 | 2 |
| Total Packet Records | 3 | 8 |
| Capture Duration | 2.087242 s | 5.277398 s |
| Neighbor Resolution | Failed | Successful |
| IPv4 Connectivity | Failed | Restored |

### Evidence Correlation

| Evidence | What It Establishes |
|---|---|
| Failed Ping | Destination communication failure |
| ip route get | Appropriate direct route selection |
| FAILED Neighbor Entry | Unsuccessful neighbor resolution or reachability |
| Failure PCAP | Unanswered ARP requests |
| Destination Interface Inspection | Specific interface-related root cause |
| ip link set | Documented corrective action |
| Initial Successful ARP Reply | Restored destination MAC resolution |
| Successful ICMP Exchanges | Restored IPv4 communication |
| Reverse ARP Exchange | Additional successful neighbor communication |

The combined host-level and packet-level evidence establishes the troubleshooting and resolution sequence.

### Main Diagnostic Distinction

The source route remained appropriate.

The destination interface was unavailable.

Correcting the destination interface state restored the ARP communication required for normal IPv4 delivery.

The longer successful capture duration does not indicate degraded performance. It includes additional communication, including the later reverse-direction ARP exchange.

---

## 19. ARP Technical Analysis

### Address Resolution Protocol

ARP stands for Address Resolution Protocol.

It resolves IPv4 protocol addresses to hardware addresses on applicable local networks.

In this ticket, ARP was used to resolve Server02's IPv4 address to its Ethernet MAC address.

### Why ARP Is Necessary

An IPv4 destination address identifies the intended network-layer destination.

An Ethernet destination MAC address identifies the applicable destination for local frame delivery.

When a host needs to transmit normal unicast IPv4 traffic over Ethernet, it requires a usable MAC address for the selected next hop.

For a directly connected destination, that next hop is ordinarily the destination host itself.

For an off-subnet destination reached through a router, the required MAC address is ordinarily the selected gateway's MAC address.

### ARP Request

An ARP request asks for the hardware address associated with a specified protocol address.

Initial resolution commonly uses an Ethernet broadcast request when the destination hardware address is not known.

ARP requests may also use unicast Ethernet delivery.

### ARP Reply

An ARP reply provides the requested address mapping.

In the initial successful exchange, Server02 returned:

```text
192.168.50.20
08:00:27:d3:71:b3
```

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

### ARP Versus DNS

| Protocol | Primary Purpose |
|---|---|
| ARP | Resolve local IPv4 addresses to hardware addresses |
| DNS | Resolve domain names and other DNS records |

ARP and DNS solve different problems.

A DNS configuration change would not correct the documented destination interface failure.

### ARP Versus IPv6 Neighbor Discovery

ARP is used for IPv4 address resolution in this Ethernet environment.

IPv6 uses Neighbor Discovery through ICMPv6 for corresponding neighbor-resolution functions.

No IPv6 Neighbor Discovery communication is attributed to this ticket.

---

## 20. Linux Neighbor Table Analysis

Linux maintains neighbor information used to communicate with adjacent network destinations.

For IPv4 Ethernet communication, this includes address mappings learned through ARP.

### Documented Inspection Command

```bash
ip neigh show 192.168.50.20
```

### Observed Failure State

```text
FAILED
```

The FAILED state indicated that the required neighbor-resolution or reachability process was unsuccessful.

### Common Linux Neighbor States

| State | General Meaning |
|---|---|
| INCOMPLETE | Address resolution is in progress |
| REACHABLE | Neighbor reachability has been confirmed recently |
| STALE | Mapping exists but recent reachability confirmation is lacking |
| DELAY | Waiting before initiating additional reachability probes |
| PROBE | Actively probing neighbor reachability |
| FAILED | Neighbor resolution or reachability verification failed |
| PERMANENT | Administratively maintained permanent entry |
| NOARP | Entry does not require ordinary neighbor validation |

These definitions provide supplementary technical context.

The original guided troubleshooting documentation explicitly establishes the FAILED state during the failure.

It does not establish every intermediate neighbor-state transition.

### Important Interpretation

A STALE entry does not necessarily indicate a connectivity failure.

A FAILED entry indicates that the applicable neighbor-resolution or reachability process failed.

The specific cause still requires investigation.

### Reverse ARP Exchange

The additional unicast ARP request in the successful capture is consistent with neighbor reachability verification.

However, the capture does not independently establish that a specific STALE, DELAY, PROBE, or REACHABLE transition occurred.

No unverified neighbor-state sequence is attributed to the original ticket.

---

## 21. Routing and Local Delivery Analysis

### Same-Subnet Communication

Server01 and Server02 use the following IPv4 configuration:

| Host | IPv4 Address |
|---|---|
| Server01 | 192.168.50.10/24 |
| Server02 | 192.168.50.20/24 |
| Shared Network | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |

Both IPv4 addresses belong to the same directly connected subnet.

### Route Selection

The documented command:

```bash
ip route get 192.168.50.20
```

identified the appropriate direct path through enp0s8.

The source did not need to forward the traffic through a default gateway under the documented configuration.

### Local Delivery Requirements

Successful communication requires more than a valid route.

The selected interface must be usable, the destination must be reachable through the intended local network, and the sender must have the required next-hop hardware address.

### Simplified Communication Process

```text
Determine destination IPv4
          |
          v
Select appropriate route
          |
          v
Determine local next hop
          |
          v
Resolve next-hop MAC if needed
          |
          v
Transmit Ethernet frame
          |
          v
Receive destination response
```

The documented failure occurred during the neighbor-resolution stage.

The original route selection remained appropriate.

### Why Changing the Default Gateway Was Unnecessary

The destination was located on the same directly connected subnet.

The documented route already selected the correct private interface.

Changing the default gateway would not address the unavailable destination interface.

No gateway or routing modification was documented as part of the repair.

---

## 22. ICMP and OSI Layer Analysis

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

The supplied success capture contains ICMP types 8 and 0.

The supplied failure capture contains no ICMP packets.

### Terminal Diagnostic Versus Captured Packet

The original Linux terminal reported:

```text
Destination Host Unreachable
```

This establishes the host-level connectivity symptom.

It does not establish that an ICMP type 3 packet was present in the saved failure capture.

The failure PCAP contains only three ARP request frames.

### Relevant OSI Layers

| Layer | Relevance |
|---|---|
| Layer 1 — Physical | Underlying interface and connectivity availability |
| Layer 2 — Data Link | Ethernet frame delivery and MAC addressing |
| Layer 3 — Network | IPv4 addressing, routing, and ICMP |
| Layer 4 — Transport | TCP and UDP; not tested by the captured ICMP exchanges |
| Layer 7 — Application | Application services; not independently verified |

ARP supports the relationship between Layer 3 IPv4 addressing and Layer 2 hardware addressing.

It is carried directly within Ethernet frames in the documented environment.

The ticket demonstrates that an appropriate Layer 3 route does not guarantee successful local Layer 2 delivery.

The destination interface failure prevented the required ARP communication.

---

## 23. Wireshark Display Filters

The following filters provide reusable diagnostic references for examining the supplied captures.

Unless explicitly documented in the original source materials, these are supplementary filters rather than filters confirmed to have been executed during the original ticket.

### Display ARP Traffic

```wireshark
arp
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 3 |
| Success | 4 |

---

### Display ICMP Traffic

```wireshark
icmp
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 4 |

---

### Display ARP and ICMP Traffic

```wireshark
arp || icmp
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 3 |
| Success | 8 |

---

### Display ARP Requests

```wireshark
arp.opcode == 1
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 3 |
| Success | 2 |

---

### Display ARP Replies

```wireshark
arp.opcode == 2
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

---

### Display Requests Targeting Server02

```wireshark
arp.opcode == 1 &&
arp.dst.proto_ipv4 == 192.168.50.20
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 3 |
| Success | 1 |

---

### Display Replies Originating from Server02

```wireshark
arp.opcode == 2 &&
arp.src.proto_ipv4 == 192.168.50.20
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 1 |

---

### Display Broadcast ARP Requests

```wireshark
arp.opcode == 1 &&
eth.dst == ff:ff:ff:ff:ff:ff
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 3 |
| Success | 1 |

---

### Display the Reverse Unicast ARP Request

```wireshark
arp.opcode == 1 &&
eth.dst == 08:00:27:5f:d0:27
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 1 |

The matching packet in the supplied success capture is frame 7.

---

### Display ICMP Echo Requests

```wireshark
icmp.type == 8
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

---

### Display ICMP Echo Replies

```wireshark
icmp.type == 0
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 2 |

---

### Display ICMP Destination Unreachable Messages

```wireshark
icmp.type == 3
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 0 |

This reinforces the distinction between the Linux terminal diagnostic and the packets present in the supplied captures.

---

### Display IPv4 Communication Between Both Hosts

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 0 |
| Success | 4 |

The ip.addr field applies to IP packets and does not include ordinary Ethernet ARP frames.

### Display Filter Scope

The expected packet counts are derived from directly verified raw packet fields.

The supplementary filters were not independently rerun in Wireshark during subsequent portfolio verification.

---

## 24. Supplementary Linux Diagnostic Commands

The following commands provide reusable references for similar connectivity failures.

They are not claims that every command was executed during the original guided ticket.

### Verify IPv4 Configuration

```bash
ip -4 addr show
```

Inspect configured IPv4 addresses and subnet prefixes.

### Inspect the Private Interface Address

```bash
ip addr show dev enp0s8
```

Inspect the address configuration associated with the private interface.

### Verify Interface State

```bash
ip link show dev enp0s8
```

Inspect the interface's administrative and reported operational state.

### Display the Routing Table

```bash
ip route show
```

Inspect connected networks, configured routes, and default gateways.

### Verify Route Selection

```bash
ip route get 192.168.50.20
```

Identify the selected route, outgoing interface, and source address.

This command was explicitly documented in the original guided investigation.

### Test Basic IPv4 Connectivity

```bash
ping -c 3 192.168.50.20
```

Test ICMP reachability to Server02.

This is a supplementary command corresponding to the documented connectivity test.

### Inspect the Destination Neighbor Entry

```bash
ip neigh show 192.168.50.20
```

Inspect the destination's neighbor-resolution state.

This command was explicitly documented in the original guided investigation.

### Inspect Neighbors on the Private Interface

```bash
ip neigh show dev enp0s8
```

Display neighbor entries associated with the private interface.

### Monitor Neighbor Changes

```bash
ip monitor neigh
```

Observe neighbor-table events as they occur.

This can help correlate neighbor-state changes with connectivity testing.

### Inspect Interface Statistics

```bash
ip -s link show dev enp0s8
```

Inspect interface packet counters, errors, and dropped-packet statistics.

### Capture ARP and ICMP Traffic

```bash
sudo tcpdump -nni enp0s8 'arp or icmp'
```

Capture ARP and ICMP traffic on the private interface.

### Save ARP and ICMP Traffic

```bash
sudo tcpdump -nni enp0s8 \
  -w ~/arp-icmp-troubleshooting.pcap \
  'arp or icmp'
```

Save captured traffic for subsequent packet analysis.

These tcpdump commands are supplementary examples rather than exact reconstructed historical capture commands.

### tcpdump Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with authorized elevated privileges |
| tcpdump | Capture network packets |
| -nn | Disable address and protocol/port name resolution |
| -i | Select the capture interface |
| enp0s8 | Specify the private lab interface |
| -w | Write captured packets to a file |
| arp or icmp | Limit capture to ARP or ICMP traffic |

### Restore the Affected Interface

On Server02:

```bash
sudo ip link set enp0s8 up
```

This was the explicitly documented corrective command.

### Verify the Restored Interface

```bash
ip link show dev enp0s8
```

Inspect the interface following restoration.

### Verify the Expected IPv4 Address

```bash
ip -4 addr show dev enp0s8
```

Confirm the expected IPv4 configuration.

### Repeat the Connectivity Test

From Server01:

```bash
ping -c 2 192.168.50.20
```

Verify restored ICMP communication.

### Reinspect the Neighbor Entry

```bash
ip neigh show 192.168.50.20
```

Inspect the resulting neighbor mapping and current state.

The original guided documentation establishes successful ARP resolution following the repair but does not establish an exact final neighbor-state transcript.

---

## 25. Recommended Troubleshooting Methodology

The following methodology provides a reusable approach for investigating same-subnet IPv4 connectivity failures.

It is a supplementary diagnostic reference rather than a claim that every step was executed in this exact order during the original ticket.

### Step 1 — Verify IP Configuration

Confirm:

- Source IPv4 address.
- Destination IPv4 address.
- Subnet prefix.
- Expected network interface.
- Expected local network.

### Step 2 — Verify Interface State

Inspect the source interface and, when accessible, the destination interface.

Determine whether the relevant interfaces are administratively enabled and operational.

### Step 3 — Reproduce the Connectivity Failure

Use ping to test the affected destination.

Record the observed response, diagnostic messages, and packet loss.

### Step 4 — Verify Route Selection

Use ip route get to determine the selected route, interface, and source address.

Establish whether the destination should be reached directly or through a gateway.

### Step 5 — Inspect the Neighbor Table

Use ip neigh to inspect the relevant destination or next-hop mapping.

Identify incomplete, failed, or otherwise relevant neighbor states.

### Step 6 — Capture Relevant Traffic

Capture ARP and ICMP traffic on the appropriate interface.

Repeat the original connectivity test while capturing traffic.

### Step 7 — Analyze ARP Communication

Determine whether:

- ARP requests are transmitted.
- Requests target the expected IPv4 address.
- The Ethernet destination is appropriate.
- Corresponding replies are received.
- The returned hardware address matches the expected neighbor.

### Step 8 — Inspect the Destination

If route selection is appropriate but ARP resolution fails, inspect the destination interface and local network configuration.

Do not assume the destination interface is down based solely on unanswered ARP requests.

### Step 9 — Identify the Root Cause

Correlate source diagnostics, packet observations, and destination configuration.

Determine the specific condition preventing communication.

### Step 10 — Apply the Targeted Correction

Correct the identified problem without introducing unnecessary routing, firewall, or unrelated service changes.

For this documented ticket, the correction was:

```bash
sudo ip link set enp0s8 up
```

### Step 11 — Verify Interface and Address Configuration

Confirm that the affected interface is enabled and retains the expected IPv4 configuration.

### Step 12 — Repeat the Original Connectivity Test

Repeat the ping test from the original source.

Verify successful communication.

### Step 13 — Capture Post-Resolution Traffic

Verify successful ARP resolution and subsequent ICMP Echo Request/Reply communication.

### Step 14 — Correlate the Evidence

Compare the original failure and post-resolution observations.

Distinguish directly captured packet evidence from host-level configuration evidence.

### Step 15 — Document the Ticket

Record:

- Initial symptoms.
- Diagnostic commands.
- Route selection.
- Neighbor-table findings.
- Packet observations.
- Destination interface findings.
- Root cause.
- Corrective action.
- Post-resolution verification.
- Supporting evidence.
- Remaining evidence limitations.

---

## 26. Security Considerations

### Confidentiality

ARP and ordinary IPv4 ICMP communication do not inherently provide application-data encryption.

The supplied captures expose information including:

- Private IPv4 addresses.
- MAC addresses.
- ARP operation codes.
- ICMP message types.
- ICMP identifiers and sequence numbers.
- Packet timing.
- ICMP data bytes.

The original packet captures were preserved without modification.

Technical evidence verification and public publication suitability remain separate considerations.

### Integrity

ARP does not inherently authenticate the claimed IPv4-to-MAC address mapping.

Incorrect or malicious ARP mappings can interfere with legitimate local network communication.

No ARP spoofing, poisoning, or malicious activity was established in this ticket.

The documented root cause was an unavailable destination interface.

### Availability

An unavailable network interface can prevent local address resolution and subsequent IPv4 communication.

The documented failure affected communication availability between the two virtual machines.

Restoring the interface corrected the identified availability problem.

### Least-Change Troubleshooting

The documented corrective action addressed the affected interface directly.

No unnecessary firewall, routing, or unrelated service configuration changes were documented.

### Supplementary Production Considerations

Depending on the environment, additional considerations may include:

- Interface-state monitoring.
- Network configuration change tracking.
- Switch port and VLAN verification.
- Authorized ARP inspection controls.
- Network availability monitoring.
- Persistent network configuration review.

These are supplementary recommendations rather than additional activities completed during the original guided ticket.

---

## 27. Key Technical Terminology

| Term | Full Meaning |
|---|---|
| ARP | Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| ICMPv6 | Internet Control Message Protocol Version 6 |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| MAC | Media Access Control |
| NIC | Network Interface Card |
| OSI | Open Systems Interconnection |
| TTL | Time to Live |
| PCAP | Packet Capture |
| CLI | Command-Line Interface |
| NAT | Network Address Translation |
| VLAN | Virtual Local Area Network |
| DNS | Domain Name System |
| NOC | Network Operations Center |
| NUD | Neighbor Unreachability Detection |

### ARP

Resolves IPv4 addresses to hardware addresses on applicable local networks.

### ICMP

Supports IP-layer diagnostic and control messaging.

### MAC Address

An identifier used for local data-link communication.

### Broadcast

Communication directed to all applicable recipients within a broadcast domain.

### Unicast

Communication directed to a specific destination.

### Neighbor Table

A Linux networking structure containing information about adjacent network destinations and their address mappings or reachability states.

### Direct Route

A route that reaches a destination through a directly connected network without requiring an intermediate gateway under the selected configuration.

### Default Gateway

A next-hop router commonly used for destinations that do not match a more specific route.

### Interface Administrative State

Indicates whether a network interface has been enabled or disabled through configuration.

Administrative state and operational connectivity are related but distinct.

### EtherType

An Ethernet header field identifying the encapsulated protocol.

### TTL

An IPv4 header field that limits packet forwarding lifetime.

The captured ICMP packets contain an observed TTL of 64.

### ICMP Identifier

A field that can help correlate ICMP Echo Requests with their corresponding Echo Replies.

### ICMP Sequence Number

A field used to distinguish individual Echo Request/Reply exchanges.

### tcpdump

A command-line packet capture and analysis utility.

### Wireshark

A graphical network protocol analyzer used to inspect captured network traffic.

### iproute2

A collection of Linux networking utilities that includes the ip command.

### VirtualBox Internal Network

A virtual networking mode allowing participating virtual machines to communicate through an isolated virtual network.

### VirtualBox NAT

A virtual networking mode that provides external connectivity through network address translation.

The documented failure involved the private internal network rather than an established failure of the external NAT network.

---

## 28. Key Troubleshooting Findings

- A valid route does not guarantee destination reachability.
- Correct IPv4 addressing does not establish successful Ethernet communication.
- Local unicast IPv4 delivery requires a usable next-hop hardware address.
- ARP resolves IPv4 addresses to hardware addresses on applicable local networks.
- Same-subnet communication does not ordinarily require a default gateway.
- A FAILED neighbor entry indicates unsuccessful neighbor resolution or reachability verification.
- A FAILED neighbor entry does not independently identify the underlying cause.
- Repeated unanswered ARP requests establish a neighbor-resolution symptom.
- Unanswered ARP requests alone do not prove that the destination interface is down.
- Destination interface inspection established the specific root cause.
- The failure capture contained no ICMP packets.
- A terminal diagnostic must not be misrepresented as a captured ICMP packet.
- The documented corrective command restored the affected interface.
- Successful ARP communication resumed following the repair.
- ICMP Echo Request/Reply communication established restored IPv4 reachability.
- ARP requests can use either broadcast or unicast Ethernet delivery.
- The Ethernet destination and ARP target hardware address are separate fields.
- The successful capture contains an additional reverse-direction unicast ARP exchange.
- Exact neighbor-state transitions cannot be established from that exchange alone.
- Successful ping does not establish application service availability.
- Captured frame lengths do not necessarily represent complete physical Ethernet transmission sizes.
- Packet timestamp differences should not be treated as isolated application processing times.
- Host-level and packet-level evidence provide complementary diagnostic information.
- Original packet evidence should be preserved without unsupported modification.
- Technical conclusions should remain within the scope of the available evidence.

---

## 29. Technical Interview Review

### How Would You Explain This Ticket During an Interview?

I completed a guided troubleshooting ticket involving a local IPv4 connectivity failure between two Ubuntu Server virtual machines.

Server01 could no longer reach Server02 at 192.168.50.20.

The ping test reported Destination Host Unreachable and 100% packet loss.

I used ip route get to verify that Server01 still selected the correct direct route through enp0s8.

I then inspected the neighbor table using ip neigh and found that the destination neighbor entry was FAILED.

This indicated that the problem involved local neighbor resolution rather than incorrect route selection.

I captured ARP and ICMP traffic using tcpdump and analyzed the capture in Wireshark.

The failure capture showed three broadcast ARP requests for Server02's IPv4 address, but no corresponding ARP replies or ICMP packets.

I inspected Server02 and identified that its private network interface, enp0s8, was down.

I restored the interface using sudo ip link set enp0s8 up and verified its expected IPv4 configuration.

Following the repair, Server01 successfully resolved Server02's MAC address and ICMP communication resumed.

During subsequent portfolio verification, both original packet captures were inspected in greater detail.

The failure capture contained three unanswered ARP requests.

The successful capture contained two ARP requests, two ARP replies, two ICMP Echo Requests, and two ICMP Echo Replies.

The main lesson was that correct route selection does not guarantee successful destination reachability. Local IPv4 communication also depends on an operational network interface and successful neighbor resolution.

---

### Why Did You Start With Connectivity Testing?

I needed to reproduce the reported failure and establish the observed symptom before making configuration changes.

The ping test confirmed that Server01 could not successfully communicate with Server02.

### Why Did You Use ip route get?

It identifies the route selected for a specific destination, including the outgoing interface and applicable source address.

I used it to establish that Server01 still selected the correct direct path through enp0s8.

### Why Was the Routing Table Not the Root Cause?

The documented route selection remained appropriate.

The problem occurred because the destination interface was unavailable and could not participate in the required ARP communication.

### Why Did You Use ip neigh?

It displays information about neighboring network destinations.

I used it to inspect the destination's neighbor-resolution state and identified the FAILED entry.

### What Does FAILED Mean?

It indicates that the applicable neighbor-resolution or reachability process failed.

It does not independently establish why the failure occurred.

### What Does ARP Stand For?

Address Resolution Protocol.

### Why Is ARP Necessary?

A host needs a usable next-hop hardware address to transmit normal unicast IPv4 traffic over Ethernet.

ARP provides the required IPv4-to-MAC address resolution.

### Why Did Server01 Send ARP Requests?

Server01 needed to resolve the hardware address associated with 192.168.50.20 before normal unicast IPv4 communication could proceed.

### Why Were the Initial ARP Requests Broadcast?

The destination hardware address was being resolved.

Broadcast delivery allowed the request to reach applicable recipients within the local broadcast domain.

### What Is the Ethernet Broadcast Address?

```text
ff:ff:ff:ff:ff:ff
```

### Why Was the ARP Target MAC Address All Zeros?

The request was seeking the target hardware address.

The all-zero target hardware field is distinct from the Ethernet destination address.

### Does ARP Always Use Broadcast Requests?

No.

ARP requests can also use unicast Ethernet delivery.

The successful capture contains a reverse-direction unicast ARP request from Server02.

### What Is the Difference Between ARP and DNS?

ARP resolves IPv4 addresses to hardware addresses on applicable local networks.

DNS resolves domain names and other DNS records.

### Why Did You Use tcpdump?

It allowed me to capture ARP and ICMP traffic on the relevant Linux network interface.

### Why Did You Use Wireshark?

It allowed me to inspect the captured ARP requests and determine whether corresponding replies were present.

It also helped verify successful ARP and ICMP communication following the repair.

### Did the Unanswered ARP Requests Prove the Interface Was Down?

No.

They established that neighbor resolution was unsuccessful during the captured interval.

Inspecting Server02 established that its private interface was down.

### What Was the Root Cause?

Server02's private network interface, enp0s8, was down.

This prevented Server02 from participating in the required ARP communication.

### How Did You Correct the Failure?

I restored the affected interface using:

```bash
sudo ip link set enp0s8 up
```

### Why Did You Use ip link Instead of ip route?

The identified problem involved the network interface state rather than route selection.

The ip link command manages network interface properties.

### Did You Change the Default Gateway?

No gateway change was documented.

Both hosts were on the same directly connected IPv4 subnet.

### Did You Modify Firewall Rules?

No firewall modification was documented.

The identified root cause was the unavailable destination interface.

### Did You Modify Netplan?

No Netplan configuration change was documented as part of the repair.

The corrective action restored the affected interface's runtime administrative state.

### Does ip link set enp0s8 up Guarantee Persistent Configuration?

No.

It enables the interface administratively at runtime.

Persistent configuration depends on the system's network configuration and management mechanisms.

### Why Were No ICMP Packets Captured During the Failure?

The required neighbor resolution did not complete.

Normal unicast IPv4 delivery could not proceed through the intended Ethernet path.

### Was Destination Host Unreachable Captured as an ICMP Packet?

No.

It was a Linux terminal diagnostic.

The supplied failure PCAP contains three ARP requests and no ICMP packets.

### What Does ICMP Stand For?

Internet Control Message Protocol.

### What Is the Difference Between an Echo Request and Echo Reply?

An Echo Request uses ICMPv4 type 8.

An Echo Reply uses ICMPv4 type 0.

They can be correlated using their identifier and sequence numbers.

### How Did You Verify the Repair?

I verified that the affected interface returned to the UP state with its expected IPv4 configuration.

Successful ARP resolution and ICMP Echo Request/Reply communication subsequently confirmed restored connectivity.

### How Many Packets Were in the Failure Capture?

Three packets.

All three were broadcast ARP requests targeting Server02.

### How Many Packets Were in the Successful Capture?

Eight packets:

- Two ARP requests.
- Two ARP replies.
- Two ICMP Echo Requests.
- Two ICMP Echo Replies.

### Why Were There Two ARP Exchanges?

The initial exchange resolved Server02's hardware address.

A later reverse-direction unicast ARP request from Server02 received a reply from Server01.

The additional exchange is consistent with neighbor reachability verification, but the exact operating system state transition was not established.

### What Is the Difference Between Layer 2 and Layer 3?

Layer 2 handles local data-link communication, including Ethernet frames and MAC addresses.

Layer 3 handles network-layer addressing and routing, including IPv4 and ICMP.

This ticket demonstrated how unsuccessful local address resolution can prevent normal IPv4 communication despite correct route selection.

### Does Successful Ping Prove That SSH or HTTP Works?

No.

Successful ping establishes ICMP/IP reachability under the tested conditions.

SSH and HTTP require separate service-level verification.

### What Would You Investigate if ARP Still Failed After Restoring the Interface?

I would verify both hosts' IPv4 configurations, interface states, virtual network membership, neighbor entries, and packet observations.

In a switched network, I would also investigate relevant switch ports and VLAN configuration.

These are supplementary troubleshooting considerations rather than additional actions performed during the original ticket.

### Why Is This Ticket Relevant to NOC Work?

It demonstrates structured fault isolation across interface availability, local Ethernet communication, IPv4 route selection, and neighbor resolution.

It also demonstrates how to use packet evidence to narrow the investigation before applying corrective changes.

### Why Is This Ticket Relevant to Linux Administration?

It demonstrates Linux interface management, route inspection, neighbor-table analysis, packet capture, and post-resolution connectivity verification.

### Why Is This Ticket Relevant to Technical Support?

It demonstrates symptom reproduction, diagnostic evidence collection, root-cause identification, targeted corrective action, and verification of restored communication.

---

## 30. Skills Demonstrated

### Network Troubleshooting

- IPv4 connectivity testing.
- Same-subnet communication analysis.
- Route selection verification.
- Local neighbor-resolution troubleshooting.
- Ethernet communication analysis.
- Layer 2 and Layer 3 fault isolation.
- Destination interface troubleshooting.
- Targeted connectivity restoration.

### Linux Administration

- Linux command-line diagnostics.
- iproute2 networking utilities.
- Interface configuration inspection.
- Runtime interface state management.
- Routing information inspection.
- Neighbor-table analysis.
- ICMP connectivity testing.

### Packet Analysis

- tcpdump packet capture.
- Wireshark protocol analysis.
- Ethernet source and destination inspection.
- ARP request/reply interpretation.
- Broadcast ARP analysis.
- Unicast ARP analysis.
- IPv4 and ICMP packet inspection.
- ICMP Echo Request/Reply correlation.
- Host-level and packet-level evidence correlation.

### Subsequent Portfolio Evidence Verification

- Direct raw PCAP inspection.
- Complete packet-count verification.
- Ethernet address verification.
- ARP field verification.
- ARP operation-code verification.
- ICMP identifier verification.
- ICMP sequence-number verification.
- ICMP type and code verification.
- IPv4 TTL verification.
- Packet timestamp comparison.
- Captured frame length reconciliation.
- PCAP file size reconciliation.
- Original packet evidence preservation.

These subsequent evidence-verification activities are distinguished from the original guided troubleshooting ticket.

### Security and IT Operations

- Availability-focused troubleshooting.
- Least-change corrective actions.
- Evidence integrity awareness.
- Evidence confidentiality awareness.
- Structured technical troubleshooting.
- Root-cause analysis.
- Post-resolution verification.
- Technical troubleshooting ticket documentation.

---

## 31. Portfolio Evidence

The corrected guided portfolio evidence document contains three numbered screenshots associated with this ticket.

### Screenshot #13 — Host Reachability Failure Linux Evidence

This exhibit demonstrates:

- Failed connectivity testing from Server01.
- Destination Host Unreachable.
- 100% packet loss.
- Valid route selection through enp0s8.
- A FAILED neighbor entry for 192.168.50.20.

### Evidence Attribution

The screenshot establishes that route selection remained appropriate while destination communication and neighbor resolution were unsuccessful.

It does not independently establish the destination interface state.

---

### Screenshot #14 — ARP Resolution Failure Packet Analysis

This exhibit demonstrates:

- Three broadcast ARP requests.
- Server01 as the requesting host.
- Server02's IPv4 address as the target.
- An all-zero ARP target hardware address.
- No corresponding ARP reply.

### Raw PCAP Correlation

The supplied failure capture contains:

- Three complete packet records.
- Three broadcast Ethernet ARP requests.
- Source MAC 08:00:27:5f:d0:27.
- Source IPv4 192.168.50.10.
- Target IPv4 192.168.50.20.
- No ARP replies.
- No ICMP packets.
- A recorded duration of 2.087242 seconds.

### Evidence Limitation

The unanswered requests establish unsuccessful ARP resolution during the captured interval.

The destination interface inspection established the specific underlying cause.

---

### Screenshot #15 — ARP and ICMP Reachability Success Verification

This exhibit demonstrates:

- Successful ARP request/reply communication.
- Server02's IPv4-to-MAC address mapping.
- Successful ICMP Echo Request/Reply communication.
- Restored connectivity between the two hosts.

### Raw PCAP Correlation

The supplied successful capture contains:

- Eight complete packet records.
- Two ARP requests.
- Two ARP replies.
- Two ICMP Echo Requests.
- Two ICMP Echo Replies.
- An initial broadcast ARP exchange.
- An additional reverse-direction unicast ARP exchange.
- A recorded duration of 5.277398 seconds.

### Evidence Attribution

The interface restoration command is documented in the guided incident documentation.

The command itself is not pictured in Screenshot #15.

The screenshot establishes successful ARP and ICMP communication following the documented repair.

The complete eight-packet sequence is independently established by the supplied successful PCAP.

---

### Raw Evidence Files

- `Scenario_05_Host_Reachability_Failure(1).pcap`
- `Scenario_05_Host_Reachability_Success(1).pcap`

### Evidence Summary

| Evidence | Supported Observation |
|---|---|
| Guided Incident Documentation | Troubleshooting and repair sequence |
| Screenshot #13 | Failed ping, valid route, FAILED neighbor |
| Screenshot #14 | Unanswered ARP requests |
| Screenshot #15 | Restored ARP and ICMP communication |
| Failure PCAP | Three broadcast ARP requests |
| Success PCAP | Eight-packet successful communication sequence |
| Both PCAPs | Verified endpoint MAC and IPv4 fields |
| Success PCAP | Two successful ICMP request/reply pairs |
| Success PCAP | Additional reverse-direction ARP exchange |

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Documentation | Reviewed |
| Repository Markdown | Reviewed and reconciled |
| Screenshots #13–15 | Previously visually reviewed |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Total Packet Records | 11 — verified |
| Final Repository Evidence Placement | Pending verification |

The original supplied PCAPs remain available within the corrected master archive.

No unverified GitHub evidence download path is provided.

---

## 32. Source Documentation

This ticket is supported by the following corrected Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

### Raw Evidence Sources

- `Scenario_05_Host_Reachability_Failure(1).pcap`
- `Scenario_05_Host_Reachability_Success(1).pcap`

### Guided Incident Documentation

The guided incident document establishes:

- The reported local IPv4 connectivity failure.
- Destination Host Unreachable.
- 100% ping packet loss.
- Appropriate direct route selection.
- Use of ip route get.
- Use of ip neigh.
- The FAILED neighbor entry.
- Use of tcpdump and Wireshark.
- Three unanswered broadcast ARP requests.
- Absence of ICMP traffic in the failure capture.
- Server02's private interface down condition.
- The identified interface-related root cause.
- The documented interface restoration command.
- Restoration of the expected IPv4 configuration.
- Successful ARP resolution.
- Server02's MAC address.
- Successful ICMP communication.
- Restored local IPv4 connectivity.

### Guided Portfolio Evidence Documentation

The portfolio evidence document establishes:

- Screenshot #13 — Host Reachability Failure Linux Evidence.
- Screenshot #14 — ARP Resolution Failure Packet Analysis.
- Screenshot #15 — ARP and ICMP Reachability Success Verification.
- The distinction between valid route selection and failed neighbor resolution.
- The distinction between the documented interface restoration and the successful packet evidence.
- The correlation between the original failure and post-resolution communication.

### Subsequent Raw PCAP Verification

The supplied captures independently establish:

- Complete packet counts.
- Complete captured frame lengths.
- Complete PCAP file sizes.
- Ethernet source and destination addresses.
- ARP sender and target fields.
- ARP operation codes.
- Broadcast and unicast ARP delivery.
- Both endpoint MAC addresses.
- Three unanswered failure requests.
- Absence of ICMP traffic in the failure capture.
- Two successful ARP exchanges.
- Two successful ICMP request/reply pairs.
- ICMP identifiers and sequence numbers.
- ICMP types and codes.
- IPv4 TTL values.
- ICMP data lengths.
- Request/reply timestamp differences.
- Complete capture durations.

General protocol explanations, supplementary diagnostic commands, additional display filters, security considerations, and interview preparation material are distinguished from explicitly documented troubleshooting actions.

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
- [Linux and Wireshark Troubleshooting](../README.md)

### Relationship to FND-002

FND-002 demonstrates successful foundational ARP request/reply communication.

INC-005 applies those concepts to a neighbor-resolution failure caused by an unavailable destination interface.

Both exercises demonstrate the relationship between IPv4 addresses and Ethernet MAC addresses.

### Relationship to FND-003

FND-003 demonstrates successful foundational ICMP Echo Request/Reply communication.

INC-005 demonstrates how failed neighbor resolution can prevent normal ICMP communication and how restoring ARP resolution allows IPv4 connectivity to resume.

### Relationship to INC-001

INC-001 demonstrates TCP service reachability problems.

INC-005 demonstrates a lower-layer connectivity failure that prevents normal IPv4 delivery before transport-layer service communication can be established.

### Relationship to INC-002

INC-002 demonstrates unsuccessful DNS resolution despite underlying IP connectivity.

INC-005 demonstrates a local IPv4 reachability failure involving ARP and destination interface availability.

### Relationship to INC-003

INC-003 demonstrates unsuccessful SSH authentication despite successful TCP connectivity and SSH transport negotiation.

INC-005 demonstrates a lower-layer failure involving neighbor resolution and destination interface availability.

### Relationship to INC-004

INC-004 demonstrates unsuccessful HTTP resource access despite operational TCP communication.

INC-005 demonstrates a failure occurring before normal IPv4 communication can reach the destination.

These tickets collectively demonstrate the importance of identifying the specific layer and underlying cause of a communication failure.

The foundational exercises and guided troubleshooting tickets remain separately classified.

---

## 34. Scope and Limitations

This ticket represents completed guided troubleshooting within a controlled Linux homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by Original Documentation

- Failed connectivity between Server01 and Server02.
- Destination Host Unreachable.
- 100% ping packet loss.
- Appropriate direct route selection.
- FAILED destination neighbor entry.
- Unanswered ARP requests.
- No ICMP traffic in the failure capture.
- Server02's private interface down condition.
- The documented interface restoration command.
- Restoration of the expected IPv4 configuration.
- Successful ARP resolution.
- Successful ICMP communication.
- Restored local IPv4 connectivity.

### Established by Supplied Raw PCAPs

- Three failure packet records.
- Eight success packet records.
- Complete captured frame lengths.
- Complete PCAP file sizes.
- Both endpoint MAC addresses.
- Ethernet broadcast and unicast destinations.
- ARP operation codes.
- ARP sender and target fields.
- Three unanswered broadcast ARP requests.
- Absence of ICMP packets in the failure capture.
- Two successful ARP request/reply exchanges.
- Two successful ICMP Echo Request/Reply pairs.
- ICMP identifiers and sequence numbers.
- ICMP types and codes.
- IPv4 TTL values.
- ICMP data lengths.
- Request/reply timestamp differences.
- Complete capture durations.

### Not Independently Established

The available evidence does not independently establish:

- Every exact historical connectivity-test command.
- Complete original interface inspection command transcripts.
- Complete original route command transcripts.
- Complete original tcpdump capture commands.
- The exact reason the destination interface was initially down.
- Every internal Linux neighbor-state transition.
- Exact configured neighbor retransmission timers.
- The precise trigger for the reverse unicast ARP request.
- Complete operating system packet queuing behavior.
- Independent mathematical validation of every packet checksum.
- Complete physical Ethernet transmission sizes.
- Persistent interface configuration across future reboots.
- Additional routing changes.
- Additional firewall changes.
- Netplan modifications.
- Additional service restarts.
- IPv6 Neighbor Discovery communication.
- External Internet connectivity.
- DNS service availability.
- SSH service availability.
- HTTP service availability.
- Long-term network performance.
- Production service availability.
- Malicious ARP activity.
- Byte-for-byte equivalence with separately retained historical captures.

The supplied PCAPs were directly inspected during subsequent portfolio verification.

The original Wireshark exercise was not repeated.

Supplementary diagnostic commands, protocol explanations, security recommendations, and interview preparation material do not represent additional completed troubleshooting activities.

---

## 35. Final Status

| Category | Status |
|---|---|
| Ticket Status | Completed — Resolution Verified |
| Classification | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Root Cause | Destination private interface down |
| Source Route Selection | Appropriate |
| Original Neighbor State | FAILED |
| Original ARP Resolution | Unsuccessful |
| Original ICMP Connectivity | Failed |
| Corrective Action | Interface restoration |
| Restored Interface | enp0s8 |
| Expected Destination IPv4 | 192.168.50.20/24 |
| Destination MAC | 08:00:27:d3:71:b3 |
| Post-Repair ARP Resolution | Successful |
| Post-Repair ICMP Connectivity | Successful |
| Local IPv4 Connectivity | Restored |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Failure Packet Count | 3 — verified |
| Success Packet Count | 8 — verified |
| Repository Evidence Publication | Pending final verification |

### Technical Outcome

Server02's unavailable private network interface was identified as the underlying cause of the local IPv4 connectivity failure.

Server01 retained a valid direct route toward the destination but could not successfully resolve Server02's hardware address through ARP.

The destination neighbor entry was FAILED, and the supplied failure capture contained three unanswered broadcast ARP requests with no ICMP traffic.

Restoring Server02's enp0s8 interface reestablished successful ARP communication and normal IPv4 delivery.

The supplied successful capture independently confirms two ARP request/reply exchanges and two ICMP Echo Request/Reply pairs.

The complete successful capture contains eight packets, including an additional reverse-direction unicast ARP exchange.

This ticket demonstrates structured, evidence-based troubleshooting across Linux network interface management, IPv4 routing, Ethernet communication, ARP neighbor resolution, ICMP diagnostics, packet analysis, targeted corrective action, and post-resolution connectivity verification.

It represents a completed guided homelab troubleshooting ticket rather than an independent or production incident.
