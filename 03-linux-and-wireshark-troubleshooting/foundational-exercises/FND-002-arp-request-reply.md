# FND-002 — ARP Request and Reply

## Objective

Analyze an Address Resolution Protocol (ARP) request and reply between two Ubuntu Server virtual machines to understand:

- IPv4-to-MAC address resolution.
- Ethernet frame delivery.
- ARP request and reply identification.
- Ethernet and ARP header interpretation.
- Unicast and broadcast communication.
- Local network neighbor resolution.

Establish a known-good reference for diagnosing Layer 2 connectivity and ARP resolution failures.

This exercise is part of the completed Wireshark foundational packet analysis activities.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Requesting Device | Ubuntu-Server01 |
| Server01 IPv4 Address | 192.168.50.10/24 |
| Server01 MAC Address | 08:00:27:5f:d0:27 |
| Responding Device | Ubuntu-Server02 |
| Server02 IPv4 Address | 192.168.50.20/24 |
| Server02 MAC Address | 08:00:27:d3:71:b3 |
| Internal Network | labnet |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

---

## Capture Details

| Attribute | Documented Value |
|---|---|
| Historical Capture Filename | 02-arp-request-reply-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_02_ARP_Request_Reply_Server01_Server02.pcap |
| Packets Captured | 2 |
| Documented Capture Duration | 0.000 seconds, rounded |
| Data Link Protocol | Ethernet |
| Address Resolution Protocol | ARP |
| ARP Requests | 1 |
| ARP Replies | 1 |
| Communication Type | Unicast request and reply |

The original Foundation documentation confirms that the capture originated from spontaneous neighbor activity while tcpdump was waiting for ARP packets.

The dedicated ARP capture was subsequently analyzed in Wireshark.

The documented duration is rounded to three decimal places and does not indicate that the request and reply occurred simultaneously.

---

## Packet Analysis

### Complete ARP Conversation

| Packet | Source | Destination | Observed Behavior |
|---|---|---|---|
| 1 | Server01 | Server02 | ARP Request |
| 2 | Server02 | Server01 | ARP Reply |

The two packets demonstrate a successful ARP request and corresponding reply between the lab servers.

### Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20

    ARP Request ----------------->
    Who has 192.168.50.20?
    Tell 192.168.50.10

        <---------------- ARP Reply
        192.168.50.20 is at
        08:00:27:d3:71:b3
```

---

## ARP Request — Packet 1

Server01 requests the MAC address associated with Server02's IPv4 address.

The documented Wireshark packet summary was:

```text
Who has 192.168.50.20? Tell 192.168.50.10
```

### ARP Header Fields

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

The ARP request identifies Server01 as the sender and requests hardware-address information associated with 192.168.50.20.

The target MAC address within the ARP payload contains all zeros.

### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:5f:d0:27 |
| Destination MAC | 08:00:27:d3:71:b3 |
| Delivery Type | Unicast |

Although the target MAC field within the ARP payload contains zeros, the Ethernet destination MAC identifies Server02.

The Ethernet frame is therefore unicast rather than broadcast.

---

## ARP Reply — Packet 2

Server02 responds with its MAC address.

The documented Wireshark packet summary was:

```text
192.168.50.20 is at 08:00:27:d3:71:b3
```

### ARP Header Fields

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

### Ethernet Header

| Field | Observed Value |
|---|---|
| Source MAC | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:5f:d0:27 |
| Delivery Type | Unicast |

Server02 sends the reply directly to Server01 using its MAC address.

---

## Ethernet-Layer Analysis

Both captured Ethernet frames use unicast destination MAC addresses.

| Packet | Ethernet Source | Ethernet Destination | Delivery Type |
|---|---|---|---|
| ARP Request | 08:00:27:5f:d0:27 | 08:00:27:d3:71:b3 | Unicast |
| ARP Reply | 08:00:27:d3:71:b3 | 08:00:27:5f:d0:27 | Unicast |

A conventional initial ARP discovery request typically uses the Ethernet broadcast address:

```text
ff:ff:ff:ff:ff:ff
```

However, the original Foundation documentation explicitly confirms that both Ethernet frames in this capture were unicast.

Unicast ARP requests can occur during neighbor reachability verification when a destination MAC address is already known.

The observed exchange is consistent with this behavior, although the exact neighbor-cache state and reason for the spontaneous request were not established by the documented capture.

---

## Ethernet and ARP Field Distinction

The Ethernet destination MAC address and the ARP target MAC address are separate protocol fields.

The documented request demonstrates this distinction:

| Field | Observed Value |
|---|---|
| Ethernet Destination MAC | 08:00:27:d3:71:b3 |
| ARP Target MAC | 00:00:00:00:00:00 |
| ARP Target IPv4 | 192.168.50.20 |

The Ethernet destination address identifies the intended recipient of the Ethernet frame.

The ARP payload contains the address-resolution information being exchanged.

The all-zero target MAC address within the ARP payload does not mean that the Ethernet frame was broadcast.

### Protocol Identification

For Ethernet-encapsulated IPv4 ARP, the following protocol values apply:

| Protocol Field | Standard Value |
|---|---|
| Ethernet EtherType for ARP | 0x0806 |
| ARP Hardware Type for Ethernet | 1 |
| ARP Protocol Type for IPv4 | 0x0800 |
| Ethernet Hardware Address Length | 6 bytes |
| IPv4 Protocol Address Length | 4 bytes |

ARP is encapsulated directly within Ethernet frames.

Although ARP resolves IPv4 addresses in this environment, it does not contain an IPv4 packet header.

The EtherType value is included as a protocol reference rather than an independently verified raw packet measurement.

---

## Ethernet Frame Structure

A conventional untagged Ethernet header contains 14 bytes.

An Ethernet/IPv4 ARP message contains 28 bytes.

| Component | Standard Length |
|---|---:|
| Untagged Ethernet Header | 14 bytes |
| Ethernet/IPv4 ARP Message | 28 bytes |
| Combined Length Before Padding and FCS | 42 bytes |

Ethernet may require padding to satisfy its minimum frame-length requirements.

Packet captures may omit padding or the Ethernet Frame Check Sequence (FCS), depending on the capture environment and interface behavior.

Captured frame lengths should not automatically be interpreted as complete physical on-wire frame lengths.

These values describe standard protocol structure rather than measured frame lengths from this specific capture.

---

## ARP Timing Interpretation

The original Foundation capture inventory records a duration of:

```text
0.000 seconds
```

This value is rounded to three decimal places.

The documented packet progression confirms that the ARP request was followed by its corresponding reply.

The rounded capture duration does not establish an exact microsecond-level response interval.

An exact request-to-reply interval requires verification of the original packet timestamps.

---

## Wireshark Display Filters

The original Foundation document confirms that the following six display filters were practiced during ARP analysis:

| Display Filter | Purpose |
|---|---|
| `arp` | Display ARP traffic |
| `arp.opcode == 1` | Display ARP requests |
| `arp.opcode == 2` | Display ARP replies |
| `arp.dst.proto_ipv4 == 192.168.50.20` | Display ARP packets containing Server02's IPv4 address in the target protocol address field |
| `arp.src.proto_ipv4 == 192.168.50.20` | Display ARP packets containing Server02's IPv4 address in the sender protocol address field |
| `arp.opcode == 1 && arp.dst.proto_ipv4 == 192.168.50.20` | Display ARP requests targeting Server02's IPv4 address |

These filters were used to isolate ARP traffic, distinguish requests from replies, identify sender and target protocol addresses, and combine filtering conditions.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Related Linux ARP and Neighbor Table Investigation

The original Linux Primary Lab Document describes a separate controlled ARP investigation performed before the dedicated Wireshark foundational analysis.

This investigation correlated network packet observations with Linux neighbor table information.

### Packet Capture on Server02

```bash
sudo tcpdump -ni enp0s8 arp
```

This command captures ARP traffic on the internal network interface.

### Neighbor Inspection on Server01

```bash
ip neigh show 192.168.50.20
```

Server01 initially contained a STALE neighbor entry for Server02.

A STALE entry indicates that a neighbor mapping exists without recent reachability confirmation.

It does not inherently indicate a connectivity failure.

### Controlled Neighbor Entry Removal

The cached neighbor entry was removed using:

```bash
sudo ip neigh del 192.168.50.20 dev enp0s8
```

After verifying that the entry had been removed, traffic was generated using:

```bash
ping -c 1 192.168.50.20
```

The packet capture displayed an ARP request and corresponding reply.

The Linux neighbor table subsequently contained the learned IPv4-to-MAC address mapping again.

Server02 also contained a REACHABLE neighbor entry for Server01.

### Packet and Host-Level Correlation

| Evidence Source | Documented Observation |
|---|---|
| tcpdump | ARP request and reply observed |
| Server01 Neighbor Table | Server02 mapping relearned |
| Server02 Neighbor Table | Server01 entry in REACHABLE state |

This separate Linux exercise demonstrated the relationship between observed ARP traffic and neighbor information maintained by the operating system.

The controlled neighbor deletion and ping commands are not attributed to the spontaneous two-packet Wireshark capture documented in FND-002.

---

## Findings

The original foundational Wireshark packet analysis demonstrated:

- Two captured ARP packets.
- One ARP request and one corresponding reply.
- Successful ARP communication between the lab servers.
- Identification of sender and target IPv4 addresses.
- Identification of sender and target MAC addresses.
- Identification of ARP request and reply opcodes.
- The IPv4-to-MAC address mapping advertised by Server02.
- Unicast Ethernet delivery in both directions.
- The distinction between Ethernet destination and ARP target MAC fields.
- Ethernet and ARP header inspection.
- Practical Wireshark ARP display filtering.

The captured exchange establishes a known-good reference for successful ARP communication between the lab servers.

---

## Troubleshooting Relevance

ARP analysis is useful when investigating:

- Local network reachability failures.
- Unanswered ARP requests.
- Incorrect neighbor mappings.
- Neighbor reachability failures.
- Network interface failures.
- Virtual network link failures.
- Layer 2 connectivity problems.
- Incorrect on-link routing decisions.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| ARP request followed by corresponding reply | Address-resolution communication succeeded for the observed exchange |
| Repeated ARP requests without corresponding replies | Investigate local connectivity, interface state, VLAN configuration, or destination availability |
| STALE neighbor entry | A mapping exists without recent reachability confirmation |
| FAILED neighbor entry | Neighbor resolution or reachability confirmation failed |
| Unexpected MAC address in an ARP reply | Investigate address conflicts, incorrect mappings, or unauthorized ARP activity |
| Successful ARP resolution with unsuccessful TCP connectivity | Investigate network filtering, destination listeners, or higher-layer connectivity |

These observations provide troubleshooting clues rather than definitive root-cause identification without supporting evidence.

### Complementary Linux Diagnostics

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify IP addressing and interface configuration |
| `ip link show` | Inspect network interface state |
| `ip neigh show` | Inspect neighbor table entries and reachability states |
| `ip neigh show 192.168.50.20` | Inspect Server02's neighbor entry |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |
| `ping -c 4 192.168.50.20` | Test IPv4 reachability |
| `sudo tcpdump -ni enp0s8 arp` | Observe ARP traffic on the internal interface |

These commands provide complementary host-level diagnostic references.

They are not presented as additional steps confirmed to have been performed during the spontaneous foundational capture.

---

## IPv4 and IPv6 Neighbor Resolution

| Address Family | Neighbor Resolution Mechanism |
|---|---|
| IPv4 | Address Resolution Protocol (ARP) |
| IPv6 | ICMPv6 Neighbor Discovery |

IPv6 does not use ARP for neighbor resolution.

Successful IPv4 ARP communication does not independently establish successful IPv6 neighbor discovery or IPv6 connectivity.

Both address families must be investigated independently when troubleshooting dual-stack environments.

---

## Skills Demonstrated

- Wireshark packet inspection.
- ARP request and reply analysis.
- IPv4-to-MAC address resolution.
- Ethernet header interpretation.
- ARP header interpretation.
- Sender and target address identification.
- Unicast and broadcast communication differentiation.
- Wireshark display filtering.
- Linux neighbor table inspection.
- Packet and host-level evidence correlation.
- Local network connectivity troubleshooting.
- Structured technical documentation.

---

## Key Troubleshooting Takeaway

Successful IPv4 communication over Ethernet depends on resolving the appropriate next-hop IPv4 address to a MAC address when required.

A corresponding ARP reply provides the requested IPv4-to-MAC address mapping and demonstrates successful ARP communication between the observed endpoints.

The packet exchange alone does not independently confirm neighbor-cache installation, transport-layer connectivity, or application-layer availability.

Inspect both Ethernet headers and ARP payload fields before determining whether an ARP exchange is broadcast or unicast.

Verify IP addressing, interface configuration, routing decisions, and neighbor table state when investigating local connectivity failures.

Correlate packet-level observations with host-level evidence before establishing the underlying root cause.

---

## Source Documentation

This exercise is based on the original Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The original Foundation document establishes the dedicated two-packet ARP conversation, Ethernet addresses, ARP header fields, unicast delivery, spontaneous capture generation, and practiced Wireshark display filters.

The Linux Primary Lab Document establishes the separate controlled neighbor table investigation.

The Linux Command Reference supports the associated diagnostic commands and ARP display filters.

Standard protocol explanations are distinguished from measurements observed during the original capture.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**ARP Request and Reply:** Verified in the original lab documentation

**IPv4-to-MAC Address Mapping:** Documented

**Unicast Ethernet Communication:** Documented

**Wireshark ARP Filtering:** Completed

**Technical Outcome:** Successful unicast ARP request and reply analyzed and documented.

This exercise establishes a known-good reference for subsequent Linux and Wireshark troubleshooting activities.

It is not classified as a guided or independent troubleshooting ticket.
