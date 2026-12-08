# FND-006 — TCP Timeout

## Objective

Analyze an unsuccessful TCP connection attempt between two Ubuntu Server virtual machines to understand:

- TCP connection establishment failures.
- Unanswered TCP SYN packets.
- TCP SYN retransmission behavior.
- TCP sequence numbers and connection identification.
- TCP header fields and advertised options.
- Connection timeout symptoms.
- Silent firewall filtering.
- Destination listener availability.
- Differences between connection timeouts and explicit connection refusals.
- Packet and host-level evidence correlation.
- Wireshark display filtering.
- Layered network troubleshooting.

This exercise establishes a packet-level reference for diagnosing TCP connection attempts that receive no corresponding response.

It is part of the seven completed Wireshark foundational packet analysis activities.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Source device | Ubuntu-Server01 |
| Source IPv4 address | 192.168.50.10/24 |
| Source TCP port | 38890 |
| Destination device | Ubuntu-Server02 |
| Destination IPv4 address | 192.168.50.20/24 |
| Destination TCP port | 8080 |
| Internal network | labnet |
| Network protocol | IPv4 |
| Transport protocol | TCP |
| Host-based firewall | UFW |
| Traffic generation tool | Netcat |
| Packet capture tool | tcpdump |
| Packet analysis tool | Wireshark |
| Virtualization platform | Oracle VirtualBox |
| Destination listener | No service listening on TCP/8080 |

Both virtual machines operate within the same private IPv4 subnet:

    192.168.50.0/24

### Communication Path

    Ubuntu-Server01
    192.168.50.10:38890
            |
       Internal Network
            |
    Ubuntu-Server02
    192.168.50.20:8080

Server01 initiated the TCP connection attempt.

Server02 was the intended destination.

TCP port 8080 was selected for controlled connectivity testing.

No application was listening on TCP port 8080 during the documented timeout and connection-refused comparison.

---

## 2. Relevant Technical Terminology

| Term | Full Meaning |
|---|---|
| TCP | Transmission Control Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| SYN | Synchronize |
| ACK | Acknowledgment |
| RST | Reset |
| FIN | Finish |
| PSH | Push |
| MSS | Maximum Segment Size |
| MTU | Maximum Transmission Unit |
| SACK | Selective Acknowledgment |
| RTO | Retransmission Timeout |
| RTT | Round-Trip Time |
| TTL | Time to Live |
| MAC | Media Access Control |
| ARP | Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| UFW | Uncomplicated Firewall |
| PCAP | Packet Capture |
| CLI | Command-Line Interface |
| NOC | Network Operations Center |

### Transmission Control Protocol

TCP is a connection-oriented transport protocol that provides reliable byte-stream communication.

TCP uses sequence numbers, acknowledgments, retransmissions, and flow-control mechanisms to support reliable communication.

Before application data can normally be exchanged, the communicating endpoints establish a TCP connection.

### TCP SYN

The SYN flag is used during TCP connection establishment.

A client normally sends an initial SYN to request a connection and establish its initial sequence number.

### TCP ACK

The ACK flag indicates that the acknowledgment number field is valid.

Acknowledgments identify the next sequence number expected from the communicating peer.

### TCP RST

The RST flag is used to reset or reject a TCP connection.

A reset may be returned when a connection attempt reaches a closed TCP port.

Firewalls and other network devices can also generate resets when actively rejecting connections.

### TCP Retransmission

A retransmission occurs when TCP sends previously transmitted sequence-space information again because the expected acknowledgment or response has not been received.

During connection establishment, a client can retransmit its SYN if the expected SYN/ACK is not received.

### Retransmission Timeout

The TCP retransmission timeout determines when TCP retries unacknowledged transmissions.

Retransmission timing depends on the operating system, connection state, TCP implementation, and applicable configuration.

The interval between two captured SYN packets does not independently establish the complete connection timeout duration.

### Uncomplicated Firewall

UFW is a Linux firewall management utility that simplifies configuration of host-based packet-filtering policies.

It can be used to control permitted and denied network traffic based on attributes such as:

- Source IPv4 or IPv6 address.
- Destination address.
- Transport protocol.
- Destination port.
- Traffic direction.
- Network interface.

In this exercise, UFW controlled whether the connection attempt could reach Server02's TCP stack.

### Netcat

Netcat is a command-line networking utility commonly invoked using the `nc` command.

It can be used for:

- TCP connectivity testing.
- UDP connectivity testing.
- Creating temporary network listeners.
- Controlled traffic generation.
- Basic network troubleshooting.

Netcat was used in this exercise to test TCP port 8080 without requiring an application-specific protocol.

---

## 3. Normal TCP Connection Establishment

A normal TCP connection begins with a three-way handshake.

    Client → Server    SYN

    Server → Client    SYN, ACK

    Client → Server    ACK

### Handshake Breakdown

| Stage | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Initiate the connection |
| 2 | SYN, ACK | Respond to the connection request |
| 3 | ACK | Complete connection establishment |

Once the handshake completes, application communication can normally begin.

### Successful Connection Reference

FND-001 demonstrates successful TCP connection establishment followed by HTTP communication.

FND-006 demonstrates the contrasting behavior of a connection attempt that receives no corresponding TCP response within the captured interval.

---

## 4. Original Test Conditions

The original Foundation and Linux Primary Lab documents establish the following controlled test conditions:

- Server01 attempted to connect to Server02.
- Server02 used IPv4 address 192.168.50.20.
- The destination TCP port was 8080.
- No application was listening on TCP port 8080.
- Server02's UFW configuration blocked unsolicited inbound TCP/8080 traffic.
- Server01 eventually reported a connection timeout.

These conditions were deliberately used to examine TCP failure behavior.

The exercise was performed within a controlled homelab rather than a production environment.

---

## 5. Destination Listener Verification

Before comparing TCP failure behaviors, the destination listener state was examined on Server02.

### Documented Command

```bash
sudo ss -lntp | grep ':8080'
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| ss | Inspect socket information |
| -l | Display listening sockets |
| -n | Display numeric addresses and ports |
| -t | Display TCP sockets |
| -p | Display associated process information |
| Pipe operator | Pass output to another command |
| grep | Search output for matching text |
| ':8080' | Match text associated with port 8080 |

### Documented Result

No listening application was identified on TCP port 8080.

### Why Listener Verification Was Necessary

A failed connection can occur even when the destination host is reachable.

Possible explanations include:

- No application listening on the requested port.
- An application listening on a different port.
- An application bound only to a local interface.
- Host-based firewall filtering.
- Network firewall filtering.
- Application or operating system configuration problems.

Verifying listener availability helps distinguish service availability problems from network and firewall problems.

### Supplementary Listener Verification

A more targeted socket filter can also be used:

```bash
sudo ss -lntp 'sport = :8080'
```

This command displays listening TCP sockets associated with local port 8080.

It is included as a supplementary diagnostic reference rather than an additional command confirmed to have been executed during this specific exercise.

---

## 6. TCP Connectivity Test

The original Foundation documentation confirms that Server01 attempted the following connection.

### Documented Command

Device: Ubuntu-Server01

```bash
nc -zv 192.168.50.20 8080
```

### Command Breakdown

| Component | Purpose |
|---|---|
| nc | Invoke Netcat |
| -z | Perform a connectivity test without application data transfer |
| -v | Enable verbose output |
| 192.168.50.20 | Destination IPv4 address |
| 8080 | Destination TCP port |

### Documented Result

```text
Connection timed out
```

### Why Netcat Was Used

Netcat allows TCP connectivity to be tested independently of an application-specific protocol.

For example, testing TCP port 8080 with Netcat does not require a functioning HTTP server.

This makes it useful for determining whether a TCP connection can be established before investigating application-layer behavior.

### Interpretation

The timeout indicates that the connection attempt did not complete before the applicable timeout expired.

The timeout message alone does not establish whether the failure was caused by:

- Firewall filtering.
- Packet loss.
- Routing problems.
- Destination unavailability.
- Return-path problems.
- Other network or host conditions.

Additional packet and host-level evidence is required.

---

## 7. Packet Capture Generation

The original Foundation document confirms that a packet capture was created to analyze the unsuccessful TCP connection attempt.

### Historical Capture Filename

    06-tcp-timeout-server01-server02.pcap

### Standardized Portfolio Filename

    Foundation_06_TCP_Timeout_Server01_Server02.pcap

### Actual Supplied Filename

    Foundation_06_TCP_Timeout_Server01_Server02(2).pcap

The exact tcpdump command and capture interface used to generate this specific supplied capture are not independently established.

### Supplementary Capture Command

The following command illustrates how similar traffic could be captured on the internal network interface:

```bash
sudo tcpdump -nni enp0s8 \
  'host 192.168.50.10 and host 192.168.50.20 and tcp port 8080' \
  -w tcp-timeout.pcap
```

### Command Breakdown

| Component | Purpose |
|---|---|
| tcpdump | Capture and inspect network packets |
| -nn | Disable hostname and service-name resolution |
| -i enp0s8 | Select the specified network interface |
| host | Match traffic involving the specified address |
| tcp port 8080 | Restrict matching traffic to TCP port 8080 |
| -w | Write captured packets to a file |

This command is a supplementary reference.

It is not presented as the exact historical command used to generate the supplied PCAP.

### Why Both Traffic Directions Matter

A connection attempt requires communication in both directions.

A source-only capture filter could display outgoing SYN packets while excluding incoming responses.

A bidirectional capture filter helps determine whether SYN/ACK or RST responses are present at the selected capture point.

---

## 8. Verified Capture Details

| Attribute | Verified Value |
|---|---|
| File format | Classic PCAP |
| File size | 204 bytes |
| Captured packet records | 2 |
| Link-layer protocol | Ethernet |
| Network protocol | IPv4 |
| Transport protocol | TCP |
| Source IPv4 address | 192.168.50.10 |
| Source TCP port | 38890 |
| Destination IPv4 address | 192.168.50.20 |
| Destination TCP port | 8080 |
| Exact capture duration | 1.012608 seconds |
| Rounded capture duration | 1.013 seconds |
| Initial SYN | Packet 1 |
| SYN retransmission | Packet 2 |
| Captured SYN/ACK responses | 0 |
| Captured TCP resets | 0 |
| Captured reverse-direction packets | 0 |
| Application payload | None |

### Raw PCAP Verification

During subsequent portfolio verification, both raw packet records were directly inspected to confirm:

- Ethernet source and destination addresses.
- IPv4 source and destination addresses.
- IPv4 header fields.
- TCP source and destination ports.
- TCP flags.
- TCP sequence numbers.
- TCP acknowledgment number fields.
- TCP receive window values.
- TCP options.
- TCP timestamp values.
- Captured frame lengths.
- TCP payload lengths.
- Packet timestamps.
- Retransmission interval.

The original uploaded PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original supplied file.

Byte-for-byte equivalence with a separately retained historical capture has not been established.

---

## 9. Complete Packet Analysis

### Verified Packet Sequence

| Packet | Direction | TCP Flags | Interpretation |
|---|---|---|---|
| 1 | Server01 to Server02 | SYN | Initial connection attempt |
| 2 | Server01 to Server02 | SYN | Retransmission of the connection attempt |

### Observed Communication

    Server01 → Server02    SYN

    No response captured

    Approximately 1.013 seconds later

    Server01 → Server02    SYN retransmission

No reverse-direction TCP packet appears in the supplied capture.

### Packet Lengths

| Packet | Captured Length | TCP Payload |
|---|---|---|
| 1 | 74 bytes | 0 bytes |
| 2 | 74 bytes | 0 bytes |

Both packets contain Ethernet, IPv4, and TCP headers.

Neither packet contains application data.

### Protocol Distribution

| Protocol | Packet Count |
|---|---|
| Ethernet | 2 |
| IPv4 | 2 |
| TCP | 2 |

The supplied capture does not contain an application-layer exchange.

TCP connection establishment did not complete within the captured interval.

---

## 10. Ethernet Header Analysis

Both captured packets contain the same Ethernet source and destination addresses.

### Verified Ethernet Addresses

| Field | Value |
|---|---|
| Source MAC address | 08:00:27:5f:d0:27 |
| Destination MAC address | 08:00:27:d3:71:b3 |
| EtherType | 0x0800 |
| Ethernet header length | 14 bytes |

### Media Access Control Address

A MAC address identifies a network interface at the data-link layer.

Ethernet uses MAC addresses to deliver frames across a local network segment.

### EtherType

The Ethernet EtherType identifies the protocol carried within the Ethernet frame.

The observed EtherType was:

    0x0800

This identifies IPv4.

### Relationship to FND-002

The observed MAC addresses are consistent with the Server01 and Server02 MAC addresses documented in the ARP foundational exercise.

### ARP and TCP Relationship

ARP can resolve a local IPv4 address to a corresponding MAC address.

TCP operates above IPv4 and provides transport-layer communication.

A system can successfully resolve a destination MAC address while still being unable to establish a TCP connection.

For example, a host-based firewall may allow ARP communication while dropping incoming TCP traffic.

### Evidence Limitation

The supplied FND-006 capture does not contain ARP request or reply packets.

The observed Ethernet addresses establish the addressing used by the captured frames.

They do not independently establish:

- When the neighbor entry was learned.
- Whether the neighbor entry was dynamically or statically configured.
- The complete ARP exchange preceding the TCP attempt.
- Whether the destination host processed the captured SYN packets.

---

## 11. IPv4 Header Analysis

### Verified IPv4 Fields

| Field | Packet 1 | Packet 2 |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.20 |
| IP version | 4 | 4 |
| Header length | 20 bytes | 20 bytes |
| Total IPv4 length | 60 bytes | 60 bytes |
| Protocol number | 6 | 6 |
| TTL | 64 | 64 |
| Identification | 0x4940 | 0x4941 |
| Don't Fragment flag | Set | Set |
| Fragment offset | 0 | 0 |

### IPv4 Protocol Number

The IPv4 protocol field identifies the protocol carried within the IPv4 packet.

Protocol number 6 identifies TCP.

### Time to Live

TTL limits how many router forwarding operations an IPv4 packet can undergo before being discarded.

Both captured packets had a TTL value of 64.

The observed TTL does not independently establish the complete network path or original sender configuration.

### IPv4 Identification

The IPv4 Identification field can assist with identifying fragments belonging to the same original IPv4 datagram.

The observed IPv4 Identification values were different:

    Packet 1: 0x4940

    Packet 2: 0x4941

The different IPv4 Identification values do not prevent the TCP packets from representing the same TCP connection attempt.

TCP retransmission analysis relies on transport-layer connection and sequence-space information.

### Don't Fragment Flag

The Don't Fragment flag was set in both captured IPv4 packets.

Neither packet was fragmented.

This capture does not independently establish the complete network path MTU.

---

## 12. TCP Header Analysis

Both packets contain TCP headers with the SYN flag set.

### Verified TCP Fields

| Field | Packet 1 | Packet 2 |
|---|---|---|
| Source port | 38890 | 38890 |
| Destination port | 8080 | 8080 |
| Raw sequence number | 3767893350 | 3767893350 |
| Raw acknowledgment number | 0 | 0 |
| TCP header length | 40 bytes | 40 bytes |
| Receive window | 64240 | 64240 |
| SYN | Set | Set |
| ACK | Not set | Not set |
| RST | Not set | Not set |
| FIN | Not set | Not set |
| PSH | Not set | Not set |
| TCP payload | 0 bytes | 0 bytes |

### Source TCP Port

Server01 used temporary TCP source port 38890.

Client applications commonly use temporary source ports to distinguish individual transport connections.

### Destination TCP Port

Both packets targeted TCP port 8080 on Server02.

A TCP port identifies a transport-layer communication endpoint.

The port number alone does not establish which application, if any, is listening.

### TCP Header Length

Both TCP headers were 40 bytes long.

A standard TCP header without options is 20 bytes.

The additional 20 bytes contain TCP options and associated alignment information.

### TCP Receive Window

Both packets advertised a TCP receive window value of:

    64240 bytes

The receive window participates in TCP flow control.

The Window Scale option is discussed separately because scaling does not apply to the window field carried in SYN packets.

---

## 13. TCP Sequence Number Analysis

Both captured SYN packets contain the same raw TCP sequence number.

### Verified Sequence Numbers

| Packet | Raw TCP Sequence Number |
|---|---|
| 1 | 3767893350 |
| 2 | 3767893350 |

### Initial Sequence Number

TCP uses sequence numbers to track information within its byte stream.

During connection establishment, the SYN establishes the sender's initial sequence number.

Although a SYN does not need to contain application data, it consumes one position in TCP sequence space.

### Expected Acknowledgment

If the destination accepted the connection attempt and returned a normal SYN/ACK, the acknowledgment number would ordinarily acknowledge the initial SYN.

For this observed sequence number:

    Initial sequence number: 3767893350

    Expected acknowledgment: 3767893351

No corresponding SYN/ACK was captured.

The expected acknowledgment value is a protocol-based calculation rather than an observed response.

### Raw Versus Relative Sequence Numbers

Wireshark commonly displays relative TCP sequence numbers to simplify analysis.

An initial SYN may therefore appear with a relative sequence number of zero even though its raw sequence number is much larger.

The values documented here are the raw TCP header values verified from the supplied PCAP.

### Acknowledgment Number Field

Both packets contain a raw acknowledgment number field of zero.

However, the ACK flag is not set.

Therefore, the acknowledgment number field is not valid as an acknowledgment in these packets.

---

## 14. TCP Retransmission Verification

Packet 2 is consistent with a retransmission of Packet 1.

### Supporting Evidence

| Attribute | Comparison |
|---|---|
| Source IPv4 address | Identical |
| Destination IPv4 address | Identical |
| Source TCP port | Identical |
| Destination TCP port | Identical |
| Raw TCP sequence number | Identical |
| TCP flags | Identical |
| TCP receive window | Identical |
| Application payload | None in either packet |
| Packet timing | Approximately 1.013 seconds apart |

The matching connection endpoints, sequence numbers, flags, and timing support the documented SYN retransmission interpretation.

### TCP Connection Identification

A TCP connection is commonly identified using:

- Source IPv4 or IPv6 address.
- Source TCP port.
- Destination IPv4 or IPv6 address.
- Destination TCP port.

The transport protocol can also be included when identifying a network flow.

### Why Sequence Numbers Matter

Two SYN packets directed toward the same destination do not automatically represent a retransmission.

They could belong to separate connection attempts.

Matching source ports, destination ports, endpoint addresses, sequence numbers, and timing provides stronger evidence that the second packet belongs to the original connection attempt.

### Retransmission Versus Packet Duplication

A retransmission is a new transmission of previously sent sequence-space information.

It does not require every Ethernet, IPv4, or TCP header field to remain identical.

The IPv4 Identification and TCP timestamp values differ between the two captured packets.

These differences are consistent with the sender transmitting the SYN again.

### Retransmission Conclusion

The supplied evidence supports:

    Initial SYN

    No corresponding response captured

    SYN retransmission

It does not establish the total number of retransmissions generated during the complete connection attempt.

---

## 15. TCP Options Analysis

Both captured SYN packets advertise TCP options.

### Verified TCP Options

| Option | Observed Value |
|---|---|
| Maximum Segment Size | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamp | Present |
| Timestamp Echo Reply | 0 |
| Window Scale | 7 |
| Window scaling multiplier | 128 |
| No Operation | Present |

### Maximum Segment Size

MSS specifies the maximum TCP payload size that an endpoint advertises it is prepared to receive in a single TCP segment.

The observed client advertised:

    MSS = 1460 bytes

This value is consistent with a common IPv4 Ethernet configuration using a 1500-byte IP MTU and standard 20-byte IPv4 and TCP headers.

    1500 - 20 - 20 = 1460 bytes

However, the advertised MSS does not independently establish the actual interface MTU or complete path MTU.

### Maximum Transmission Unit

MTU identifies the maximum packet size supported by a network interface or communication path without requiring fragmentation or another applicable adaptation mechanism.

MSS and MTU are related but are not the same measurement.

### MSS Versus MTU

| Term | Meaning |
|---|---|
| MSS | Maximum advertised TCP payload size |
| MTU | Maximum supported packet size at the applicable layer |

TCP options and other protocol overhead can reduce the amount of application data that fits within a particular packet.

### Selective Acknowledgment

SACK allows TCP receivers to report specific ranges of received sequence-space information.

This can improve retransmission efficiency when some data is lost but later data arrives successfully.

Both captured SYN packets contain the SACK Permitted option.

This establishes that Server01 advertised support for selective acknowledgment.

It does not establish that SACK was successfully negotiated or used.

### TCP Window Scaling

The Window Scale option allows TCP to represent larger receive windows than the standard 16-bit window field permits.

The observed scale shift count was:

    7

The corresponding multiplier is:

    2^7 = 128

The advertised shift count would apply to subsequent eligible window advertisements if window scaling were successfully negotiated.

The window field in a SYN packet is not scaled.

### No Operation Option

The TCP No Operation option can be used for padding or alignment between TCP options.

It does not independently provide a transport-layer reliability or security function.

### Negotiation Limitation

The captured SYN packets establish the TCP options advertised by Server01.

No SYN/ACK was captured.

Therefore, the supplied evidence does not establish that Server02 accepted or negotiated these options.

---

## 16. TCP Timestamp Analysis

Both captured SYN packets contain the TCP Timestamp option.

### Verified Timestamp Values

| Field | Packet 1 | Packet 2 |
|---|---|---|
| TSval | 3921131814 | 3921132826 |
| TSecr | 0 | 0 |

### Timestamp Value

TSval contains the timestamp value advertised by the transmitting TCP endpoint.

TCP timestamps can support functions such as:

- Round-trip time measurement.
- Protection against certain old duplicate segments.
- TCP timing analysis.

### Timestamp Echo Reply

TSecr can echo a timestamp previously received from the communicating peer.

Both initial connection-attempt packets contain a timestamp echo reply value of zero.

No corresponding reverse-direction timestamp was captured.

### Observed Timestamp Difference

    3921132826 - 3921131814 = 1012

The advertised timestamp value advanced by 1012 units between the two captured SYN packets.

The PCAP timestamps establish that the packets were captured 1.012608 seconds apart.

These values are consistent with the observed retransmission interval.

The exact internal TCP timestamp clock implementation is not independently established.

### Timestamp Versus PCAP Timestamp

TCP timestamps are protocol option values generated by an endpoint.

PCAP timestamps are capture-record timestamps associated with observed packets.

They serve different purposes and should not be treated as interchangeable absolute timestamps.

---

## 17. Frame Length and PCAP File Size Verification

Both captured Ethernet frames contain 74 bytes.

### Verified Frame Components

| Component | Length |
|---|---|
| Ethernet header | 14 bytes |
| IPv4 header | 20 bytes |
| TCP header | 40 bytes |
| TCP application payload | 0 bytes |
| Total captured frame | 74 bytes |

### Frame Length Calculation

    14 + 20 + 40 + 0 = 74 bytes

Both captured packet records contain 74 bytes.

The recorded original packet lengths also equal 74 bytes.

No record-level truncation is indicated by these captured and original length fields.

### PCAP File Size Calculation

| Component | Length |
|---|---|
| PCAP global header | 24 bytes |
| Packet 1 record header | 16 bytes |
| Packet 1 captured frame | 74 bytes |
| Packet 2 record header | 16 bytes |
| Packet 2 captured frame | 74 bytes |
| Total PCAP file size | 204 bytes |

    24 + 16 + 74 + 16 + 74 = 204 bytes

The calculated size matches the supplied PCAP file size.

### Evidence Interpretation

The PCAP file contains both complete recorded packet frames.

This does not establish that every packet generated during the complete connection attempt was captured.

The capture interval, capture filters, capture point, and possible capture loss must also be considered.

---

## 18. Capture Timing Analysis

The exact duration of the supplied two-packet capture was:

    1.012608 seconds

### Verified Relative Timing

| Packet | Relative Capture Time |
|---|---|
| 1 | 0.000000 seconds |
| 2 | 1.012608 seconds |

### Observed Retransmission Interval

The interval between the initial SYN and subsequent SYN was approximately:

    1.013 seconds

This establishes the observed interval between the two captured packets.

### Retransmission Interval Versus Complete Timeout

The complete Netcat connection attempt eventually returned:

    Connection timed out

However, the supplied PCAP ends at the second captured SYN.

It does not contain the complete connection-attempt timeline.

Therefore, the capture does not independently establish:

- The complete connection timeout duration.
- The total number of SYN retransmissions.
- The final retransmission attempt.
- The exact time Netcat displayed its timeout message.
- The operating system's complete retransmission schedule.

### Round-Trip Time

RTT measures the time required for communication to travel to a destination and for a corresponding response to return.

No corresponding TCP response appears in this capture.

Therefore, a successful TCP handshake RTT cannot be calculated from the supplied evidence.

The observed 1.012608-second interval is a retransmission interval rather than a measured network round-trip time.

---

## 19. Missing TCP Response Analysis

The supplied capture contains no:

- SYN/ACK response.
- TCP reset.
- Reverse-direction TCP acknowledgment.
- Application-layer response.
- Successful TCP three-way handshake.

### Observed Behavior

    SYN → No response captured → SYN retransmission

### Interpretation

The expected TCP connection-establishment response was not observed within the supplied capture.

Possible explanations in a general troubleshooting scenario include:

- Host-based firewall filtering.
- Network firewall filtering.
- Destination host unavailability.
- Incorrect routing.
- Return-path routing problems.
- Packet loss.
- Incorrect destination addressing.
- Neighbor resolution problems.
- Capture filtering.
- Capture-point limitations.

### Evidence Limitation

The absence of a response in a packet capture does not independently establish where the communication stopped.

A capture from one observation point may not establish whether:

- The destination received the original SYN.
- The destination generated a response.
- A response was dropped along the return path.
- The capture configuration excluded a response.

In this controlled lab, the documented firewall conditions and subsequent comparison establish the supported explanation.

---

## 20. Documented Firewall Root Cause

The original Foundation and Linux Primary Lab documents establish that Server02's UFW configuration blocked unsolicited inbound TCP/8080 traffic.

At the same time, no application was listening on TCP port 8080.

### Controlled Timeout Condition

    Server01
        |
        | TCP SYN
        |
    Server02 firewall
        |
        X Connection attempt dropped

The client did not receive a corresponding TCP response within the captured interval.

Server01 eventually reported:

    Connection timed out

### Why the Firewall Was Relevant

A host-based firewall can process incoming traffic before it reaches the destination application's listening socket or the normal closed-port response behavior of the TCP stack.

If the firewall silently drops the incoming SYN, the client may receive no response.

TCP can then retransmit the SYN while waiting for connection establishment.

### DROP Versus REJECT

| Firewall Behavior | General Effect |
|---|---|
| DROP | Discard matching traffic without an explicit rejection response |
| REJECT | Discard matching traffic and return an explicit rejection response |
| ALLOW | Permit matching traffic to continue processing |

The exact response generated by a rejection policy depends on the protocol, firewall implementation, and rule configuration.

### Important Distinction

A firewall DROP can produce a timeout symptom.

However, a timeout does not automatically prove that a firewall dropped the traffic.

The firewall-related conclusion in this exercise is supported by the documented lab configuration and controlled comparison.

The raw PCAP alone establishes the unanswered SYN pattern.

---

## 21. Controlled Firewall Comparison

The original documentation confirms that a temporary firewall rule was added to permit TCP/8080 traffic from Server01.

### Documented Command

Device: Ubuntu-Server02

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| ufw | Manage host-based firewall policy |
| allow | Permit matching traffic |
| from 192.168.50.10 | Restrict the permitted source |
| to any | Match applicable local destination addresses |
| port 8080 | Restrict the destination port |
| proto tcp | Restrict the transport protocol to TCP |

### Why a Source-Specific Rule Was Used

The temporary rule permitted the required traffic specifically from Server01.

This avoided unnecessarily allowing TCP/8080 traffic from every possible source.

The rule was introduced for a controlled diagnostic comparison.

It was not intended as a permanent service configuration.

### Listener State

No application was started on TCP port 8080 during this timeout-versus-refusal comparison.

The destination listener state remained unchanged.

The relevant controlled change was permitting the previously blocked traffic.

### Repeated Connectivity Test

Device: Ubuntu-Server01

```bash
nc -zv 192.168.50.20 8080
```

### Documented Result

```text
Connection refused
```

The separate FND-007 capture demonstrates:

    Server01 → Server02    SYN

    Server02 → Server01    RST, ACK

### Why the Result Changed

Once the firewall permitted the incoming connection attempt, Server02's TCP stack could process the SYN.

Because no application was listening on TCP port 8080, Server02 returned a TCP reset.

This changed the observed client symptom from a timeout to an explicit connection refusal.

### Root-Cause Verification

The controlled comparison supports the documented conclusion that firewall filtering was responsible for the original silent timeout behavior.

The absence of a listening service explains the subsequent connection refusal once the firewall permitted the traffic.

These conclusions are supported by the original host-level documentation and corresponding packet evidence.

---

## 22. Firewall Baseline Restoration

The original Foundation and Linux Primary Lab documents confirm that the temporary TCP/8080 firewall rule was removed after testing.

### Why the Rule Was Removed

The rule was introduced for a controlled troubleshooting comparison.

No permanent TCP/8080 service was required.

Removing the temporary rule restored the established Server02 firewall baseline.

### Supplementary Rule Inspection

```bash
sudo ufw status numbered
```

Displays firewall rules with associated rule numbers.

### Supplementary Rule Removal

After verifying the correct rule number:

```bash
sudo ufw delete RULE_NUMBER
```

Replace `RULE_NUMBER` with the number of the intended temporary rule.

Rule numbers can change after firewall rules are added or removed.

The current rule list should be verified before deleting a rule.

### Supplementary Post-Change Verification

```bash
sudo ufw status verbose
```

Displays firewall status, default policies, and configured rules.

### Evidence Scope

The removal of the temporary rule is documented in the original source materials.

The exact removal command and historical rule number are not independently established for this specific comparison.

The commands above are included as supplementary administrative references.

No additional firewall changes were performed during subsequent portfolio verification.

---

## 23. Comparison of TCP Connection States

The broader Linux networking lab demonstrated successful TCP connectivity, connection refusal, and timeout behavior.

### State 1 — Firewall Filtering

Conditions:

- Firewall blocks the connection attempt.
- No corresponding response is observed.

Packet pattern:

    SYN

    No response captured

    SYN retransmission

Client symptom:

    Connection timed out

This is the condition represented by FND-006.

### State 2 — Firewall Permits Traffic, No Listener

Conditions:

- Firewall permits the connection attempt.
- No application is listening on the requested port.

Packet pattern:

    SYN

    RST, ACK

Client symptom:

    Connection refused

This is the condition represented by FND-007.

### State 3 — Firewall Permits Traffic, Listener Available

Conditions:

- Firewall permits the connection attempt.
- A listening TCP service accepts the connection.

Typical packet pattern:

    SYN

    SYN, ACK

    ACK

Client symptom:

    TCP connection established

Successful TCP connection establishment does not independently establish that subsequent application communication will succeed.

### Comparison Table

| Condition | Typical TCP Behavior |
|---|---|
| Silent filtering | SYN retransmissions |
| Accessible closed port | RST/ACK |
| Accessible listening port | Three-way handshake |

### Controlled Lab Results

| Attribute | FND-006 | FND-007 |
|---|---|---|
| Destination port | 8080 | 8080 |
| Firewall policy | Blocked | Temporarily allowed |
| Destination listener | None | None |
| Captured initial SYN | Yes | Yes |
| Captured SYN retransmission | Yes | No |
| Captured RST/ACK | No | Yes |
| Client result | Timeout | Refused |

The successful connection state was demonstrated elsewhere in the broader Linux lab.

It is not represented by the supplied FND-006 PCAP.

---

## 24. Documented Wireshark Display Filters

The original Foundation documentation identifies the following useful filters.

### TCP Traffic

```wireshark
tcp
```

Displays packets decoded as TCP.

Expected result for the supplied capture:

    2 packets

### Initial SYN and Retransmitted SYN Packets

```wireshark
tcp.flags.syn == 1 &&
tcp.flags.ack == 0
```

Displays TCP packets with SYN set and ACK not set.

Expected result:

    Packets 1 and 2

This filter does not independently distinguish an initial SYN from a retransmitted SYN.

Additional connection and sequence-number information is required.

### TCP Retransmission Analysis

```wireshark
tcp.analysis.retransmission
```

Displays packets classified by Wireshark's TCP analysis engine as retransmissions.

The documented packet sequence identifies Packet 2 as a SYN retransmission.

### Documented TCP Reset Comparison

The original Foundation document explicitly records the following filter being applied to the timeout capture:

```wireshark
tcp.flags.reset == 1
```

Documented result:

    0 packets

The same filter returned one RST/ACK packet in the separate FND-007 capture.

### Display Filter Interpretation

Display filters change which recorded packets are displayed.

They do not modify the original packet capture.

The subsequent raw PCAP verification did not involve rerunning these filters in Wireshark.

---

## 25. Supplementary Wireshark Display Filters

The following filters provide reusable troubleshooting references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

### Isolate TCP Port 8080

```wireshark
tcp.port == 8080
```

Expected result:

    2 packets

### Isolate the Client TCP Port

```wireshark
tcp.port == 38890
```

Expected result:

    2 packets

### Isolate Both Lab Servers

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20
```

Expected result:

    2 packets

### Isolate the Complete TCP Conversation

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20 &&
tcp.port == 38890 &&
tcp.port == 8080
```

Expected result:

    2 packets

### SYN Attempts Toward TCP/8080

```wireshark
tcp.dstport == 8080 &&
tcp.flags.syn == 1 &&
tcp.flags.ack == 0
```

Expected result:

    2 packets

### SYN/ACK Responses

```wireshark
tcp.port == 8080 &&
tcp.flags.syn == 1 &&
tcp.flags.ack == 1
```

Expected result:

    0 packets

### TCP Reset Responses

```wireshark
tcp.port == 8080 &&
tcp.flags.reset == 1
```

Expected result:

    0 packets

### TCP Acknowledgment Flag

```wireshark
tcp.flags.ack == 1
```

Expected result:

    0 packets

### TCP Segments Containing Application Payload

```wireshark
tcp.len > 0
```

Expected result:

    0 packets

### TCP Retransmissions Associated with Port 8080

```wireshark
tcp.port == 8080 &&
tcp.analysis.retransmission
```

Intended to isolate TCP retransmissions involving port 8080.

### Reverse-Direction TCP Traffic

```wireshark
ip.src == 192.168.50.20 &&
ip.dst == 192.168.50.10 &&
tcp.srcport == 8080
```

Expected result:

    0 packets

### Filter Verification Scope

Expected packet matches are based on verified raw packet fields.

Wireshark's retransmission classification is generated by its TCP analysis engine.

It is not an actual TCP header flag.

Analysis-generated results can depend on Wireshark's version, configuration, and available packet history.

---

## 26. Packet and Host-Level Evidence Correlation

The original exercise combined network packet analysis with Linux host-level diagnostics.

### Evidence Sources

| Evidence | Supported Observation |
|---|---|
| Original timeout PCAP | Initial SYN and retransmission |
| TCP header analysis | Matching connection endpoints and sequence numbers |
| Netcat output | Connection timed out |
| Listener inspection | No service listening on TCP/8080 |
| Documented UFW policy | Inbound TCP/8080 blocked |
| Temporary UFW rule | Server01 permitted to access TCP/8080 |
| Repeated Netcat test | Connection refused |
| Separate FND-007 PCAP | SYN followed by RST/ACK |
| Original lab documentation | Temporary rule removed |

### Why Multiple Evidence Sources Were Necessary

The PCAP establishes the observed network behavior.

The host-level diagnostics provide context about destination listener availability and firewall policy.

The controlled comparison demonstrates how changing the firewall policy affected the connection result while the destination listener state remained unchanged.

### Firewall Log Correlation

Firewall logs can provide additional evidence when a matching packet-filtering event is recorded.

Relevant correlation attributes include:

- Timestamp.
- Source IPv4 address.
- Destination IPv4 address.
- Source TCP port.
- Destination TCP port.
- Transport protocol.
- Traffic direction.
- Firewall action.

### Supplementary Firewall Log Inspection

```bash
sudo journalctl -k --no-pager | grep 'UFW BLOCK'
```

This command searches available kernel journal output for UFW BLOCK messages.

Whether matching messages are available depends on the firewall logging configuration, logging rate limits, and journal retention.

### Evidence Limitation

The broader Linux documentation includes firewall logging activities.

However, a specific firewall log entry matching source port 38890 was not independently established during subsequent FND-006 verification.

No unsupported timestamp-specific firewall log correlation is asserted.

### Root-Cause Conclusion

The combined evidence supports the documented explanation:

1. Server01 attempted to establish a TCP connection.
2. Server02's firewall blocked the attempted TCP/8080 communication.
3. No corresponding TCP response was observed.
4. Server01 retransmitted the SYN.
5. Netcat eventually reported a timeout.
6. A temporary firewall rule permitted the traffic.
7. The repeated attempt reached a closed TCP port.
8. Server02 returned a TCP reset.
9. Netcat reported connection refused.
10. The temporary firewall rule was removed.

The original timeout PCAP establishes the packet behavior associated with the first connection attempt.

The separate reset capture and host-level documentation establish the controlled comparison.

---

## 27. Findings

The original exercise and subsequent raw PCAP verification established:

- Two captured Ethernet frames.
- Two IPv4 packets.
- Two TCP packets.
- Source IPv4 address 192.168.50.10.
- Destination IPv4 address 192.168.50.20.
- Temporary source TCP port 38890.
- Destination TCP port 8080.
- An initial TCP SYN.
- A subsequent TCP SYN retransmission.
- Matching raw TCP sequence numbers.
- Raw sequence number 3767893350.
- Raw acknowledgment number fields of zero.
- ACK flags not set.
- TCP receive window values of 64240.
- TCP header lengths of 40 bytes.
- Advertised MSS of 1460 bytes.
- Advertised SACK support.
- Advertised Window Scale shift count of 7.
- TCP timestamp options.
- Different TCP timestamp values.
- Different IPv4 Identification values.
- IPv4 TTL values of 64.
- IPv4 Don't Fragment flags set.
- Captured frame lengths of 74 bytes.
- No TCP application payload.
- No captured SYN/ACK response.
- No captured TCP reset.
- No captured reverse-direction packet.
- No completed TCP handshake within the capture.
- A retransmission interval of 1.012608 seconds.
- A verified PCAP file size of 204 bytes.

The original host-level documentation additionally establishes:

- No application listening on TCP port 8080.
- A Netcat timeout while UFW blocked the connection.
- A temporary source-specific UFW allow rule.
- An explicit connection refusal after the rule was added.
- A corresponding TCP reset in the separate FND-007 capture.
- Removal of the temporary firewall rule.

Together, these findings establish a controlled reference for TCP timeout analysis, silent firewall filtering, and connection-refused comparison.

---

## 28. Troubleshooting Relevance

TCP timeout analysis is useful when investigating:

- Unreachable network services.
- Host-based firewall filtering.
- Network firewall filtering.
- Incorrect IPv4 or IPv6 addressing.
- Incorrect routing.
- Return-path failures.
- Network path interruptions.
- Destination host unavailability.
- Missing transport-layer responses.
- TCP retransmission behavior.
- Service listener availability.
- Application connectivity problems.

### Diagnostic Interpretation

| Observation | Investigation Area |
|---|---|
| SYN without response | Reachability, routing, filtering |
| Repeated SYN packets | Missing connection response |
| SYN followed by RST/ACK | Closed port or active rejection |
| Completed TCP handshake | Application-layer investigation |
| ICMP succeeds but TCP fails | Protocol-specific behavior |
| No destination listener | Service availability |
| Matching firewall BLOCK log | Firewall policy |
| Destination sees SYN but client receives no response | Return path or filtering |

These observations provide diagnostic clues rather than definitive root-cause identification without supporting evidence.

### Why TCP Timeout Analysis Matters

A timeout can occur at several communication stages.

For example:

- The destination host may be unreachable.
- The destination may receive the SYN but not respond.
- A firewall may drop the SYN.
- A firewall may drop the SYN/ACK.
- The response may follow an incorrect return path.

Packet captures and host-level diagnostics help identify which stage is failing.

---

## 29. Complementary Linux Diagnostics

The following commands provide reusable troubleshooting references unless explicitly identified as documented original activities.

### Verify Endpoint IP Addressing

```bash
ip addr show
```

Displays interface addressing information.

This is a useful first step when investigating connectivity failures.

### Verify Interface State

```bash
ip link show
```

Displays network interface information and operational state.

### Inspect the Selected Route

Device: Ubuntu-Server01

```bash
ip route get 192.168.50.20
```

Displays the selected route toward Server02.

This can help identify:

- Selected outgoing interface.
- Selected source IPv4 address.
- Applicable next hop.
- Destination routing behavior.

### Inspect Neighbor Resolution

```bash
ip neigh show
```

Displays IPv4 and IPv6 neighbor table information.

For directly connected IPv4 communication, unresolved neighbor entries can prevent normal packet delivery.

### Test ICMP Reachability

Device: Ubuntu-Server01

```bash
ping -c 4 192.168.50.20
```

Tests ICMP reachability toward Server02.

A successful ping does not independently establish TCP port availability.

An unsuccessful ping also does not independently establish that every other protocol is blocked.

### Test TCP Connectivity

```bash
nc -zv 192.168.50.20 8080
```

This is the documented original connectivity test.

### Test TCP Connectivity with a Specified Timeout

```bash
nc -zv -w 3 192.168.50.20 8080
```

The `-w` option specifies a timeout according to the installed Netcat implementation.

This is a supplementary diagnostic command.

It is not presented as the exact command used to generate the original capture.

### Inspect Listening TCP Sockets

Device: Ubuntu-Server02

```bash
sudo ss -lntp
```

Displays listening TCP sockets and associated process information when available.

### Documented Listener Verification

```bash
sudo ss -lntp | grep ':8080'
```

This command was documented in the original controlled TCP/8080 comparison.

### Inspect Firewall Status

```bash
sudo ufw status verbose
```

Displays UFW status, configured rules, and default policies.

### Inspect Numbered Firewall Rules

```bash
sudo ufw status numbered
```

Displays numbered firewall rules.

### Inspect Kernel Journal Messages

```bash
sudo journalctl -k --no-pager
```

Displays available kernel journal messages.

Firewall events may appear when the applicable logging configuration is enabled.

### Capture TCP/8080 Traffic

```bash
sudo tcpdump -nni enp0s8 'tcp port 8080'
```

Displays TCP traffic involving port 8080 on the selected interface.

The interface should be verified before starting the capture.

### Capture Both Endpoint Directions

```bash
sudo tcpdump -nni enp0s8 \
  'host 192.168.50.10 and host 192.168.50.20 and tcp port 8080'
```

Restricts matching traffic to the intended communication endpoints and TCP port.

### Documented Temporary Firewall Rule

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

This rule was used during the original controlled comparison.

Firewall changes should be authorized, appropriately scoped, documented, and removed when no longer required.

---

## 30. Recommended Troubleshooting Methodology

The following sequence provides a reusable approach for investigating TCP connection timeouts.

### Step 1 — Verify Endpoint Configuration

Confirm:

- Correct source IP address.
- Correct destination IP address.
- Correct subnet configuration.
- Appropriate default gateway where applicable.

### Step 2 — Verify Interface State

Confirm that the relevant interfaces are operational.

### Step 3 — Verify Routing

Determine the selected outgoing interface, source address, and next hop.

For directly connected destinations, verify that the route correctly identifies the local network.

### Step 4 — Verify Neighbor Resolution

Inspect ARP or IPv6 Neighbor Discovery information where applicable.

### Step 5 — Test Network Reachability

Use ICMP or another appropriate reachability test.

Interpret the result in the context of applicable firewall policy.

### Step 6 — Test TCP Connectivity

Use Netcat or another appropriate TCP connectivity tool.

Record whether the result is:

- Successful connection.
- Connection timed out.
- Connection refused.
- Another explicit network error.

### Step 7 — Inspect the Destination Listener

Verify whether an application is listening on the intended destination port.

### Step 8 — Inspect Firewall Policy

Review applicable host-based and network firewall policies.

Avoid assuming that every timeout is caused by a firewall.

### Step 9 — Capture and Analyze Traffic

Inspect:

- Initial SYN packets.
- SYN retransmissions.
- SYN/ACK responses.
- TCP resets.
- Endpoint addresses.
- TCP ports.
- Sequence numbers.
- Packet timing.

### Step 10 — Compare Both Observation Points

When available, capture traffic at both the source and destination.

This can help determine whether the SYN reached the destination and whether a corresponding response was generated.

### Step 11 — Correlate Host-Level Evidence

Review relevant:

- Firewall logs.
- Service logs.
- Socket information.
- Routing information.
- Interface state.

### Step 12 — Apply an Authorized Controlled Change

When appropriate, introduce a narrowly scoped diagnostic change.

In this exercise, the controlled change was a temporary source-specific UFW rule.

### Step 13 — Retest

Compare the new connection result with the original result.

### Step 14 — Restore the Baseline

Remove temporary diagnostic changes that are no longer required.

### Step 15 — Document Findings

Record:

- Observed symptoms.
- Commands executed.
- Supporting evidence.
- Verified root cause.
- Controlled changes.
- Retest results.
- Baseline restoration.
- Remaining limitations.

This methodology is a reusable diagnostic reference.

It does not represent additional steps independently confirmed to have been performed during the specific FND-006 capture.

---

## 31. Technical Interview Review

### How Would You Explain This Exercise During an Interview?

I analyzed a controlled TCP connection timeout between two Ubuntu Server virtual machines.

Server01 attempted to connect from 192.168.50.10 using temporary TCP port 38890 to Server02 at 192.168.50.20 on TCP port 8080.

I used Netcat to generate the connection attempt and Wireshark to examine the captured TCP traffic.

The capture contained an initial SYN followed by a SYN retransmission approximately 1.013 seconds later.

No SYN/ACK or TCP reset was captured.

The original lab documentation established that Server02's UFW firewall blocked the incoming connection and that no application was listening on TCP port 8080.

To distinguish firewall filtering from a closed destination port, I temporarily allowed TCP/8080 specifically from Server01.

The repeated connection attempt returned connection refused, and the separate packet capture showed a SYN followed by RST/ACK.

Because the listener state remained unchanged, the controlled comparison demonstrated how the firewall policy affected the observed connection behavior.

I removed the temporary firewall rule after testing.

The most important lesson was that a TCP timeout is a symptom rather than proof of a specific root cause.

### What Is TCP?

TCP stands for Transmission Control Protocol.

It provides reliable, connection-oriented byte-stream communication between network endpoints.

### What Is a TCP SYN?

A SYN is used to initiate TCP connection establishment and synchronize sequence numbers.

### What Is the TCP Three-Way Handshake?

It consists of:

1. SYN.
2. SYN/ACK.
3. ACK.

This establishes a TCP connection before normal application communication begins.

### What Is a TCP Timeout?

A TCP timeout occurs when the expected response is not received before the applicable connection or communication timeout expires.

### What Is a SYN Retransmission?

A SYN retransmission occurs when TCP sends the connection initiation request again because the expected response has not been received.

### How Did You Identify the Second Packet as a Retransmission?

The packets used the same source and destination IP addresses, TCP ports, raw sequence number, and TCP flags.

They were captured approximately 1.013 seconds apart.

These attributes support the documented retransmission interpretation.

### What Was the Source TCP Port?

The verified source TCP port was 38890.

It was the temporary client port used for the observed connection attempt.

### What Was the Destination TCP Port?

The destination port was TCP/8080.

It was selected for controlled connectivity testing.

### Does TCP Port 8080 Automatically Mean HTTP?

No.

TCP port 8080 is commonly associated with alternative HTTP services, but a port number alone does not establish the application protocol.

No application was listening on TCP/8080 during this controlled comparison.

### What Was the Raw TCP Sequence Number?

Both captured SYN packets contained raw sequence number 3767893350.

The matching sequence number supports the retransmission interpretation.

### Why Does a SYN Consume a Sequence Number?

TCP assigns sequence-space significance to the SYN flag during connection establishment.

A SYN consumes one sequence number even when it contains no application payload.

### Why Was the Acknowledgment Number Zero?

The ACK flag was not set in either captured SYN.

The acknowledgment number field was therefore not valid as an acknowledgment.

### What Is MSS?

MSS stands for Maximum Segment Size.

It identifies the maximum TCP payload size advertised by an endpoint for receiving individual TCP segments.

The observed client advertised an MSS of 1460 bytes.

### What Is the Difference Between MSS and MTU?

MSS concerns TCP payload size.

MTU concerns the maximum supported packet size at the applicable network layer or interface.

Protocol headers contribute to the relationship between these values.

### What Is SACK?

SACK stands for Selective Acknowledgment.

It allows TCP receivers to report specific received sequence ranges, which can improve retransmission efficiency.

The client advertised SACK support in both captured SYN packets.

### What Is TCP Window Scaling?

TCP Window Scaling allows TCP to represent larger receive windows.

The observed client advertised a scale shift count of 7, corresponding to a multiplier of 128.

The SYN packet's own window field is not scaled.

### Were These TCP Options Successfully Negotiated?

That is not established.

The capture contains only the client's SYN packets.

No SYN/ACK was captured to establish the server's corresponding option negotiation.

### What Is TTL?

TTL stands for Time to Live.

It limits the number of router forwarding operations an IPv4 packet can undergo before being discarded.

Both captured packets had a TTL of 64.

### What Is UFW?

UFW stands for Uncomplicated Firewall.

It is a Linux firewall management utility used to configure host-based network filtering.

### Why Did the Original Connection Time Out?

The original lab documentation established that Server02's UFW policy blocked the incoming TCP/8080 connection attempt.

The client did not receive a corresponding response and retransmitted its SYN.

### Does a Timeout Always Mean a Firewall Is Blocking Traffic?

No.

A timeout can also result from routing problems, packet loss, destination unavailability, return-path failures, or other communication problems.

Additional evidence is required.

### How Did You Verify That the Firewall Was Responsible?

I used a controlled comparison.

The original connection timed out while the firewall blocked TCP/8080.

I temporarily permitted TCP/8080 from Server01 without starting a listening application.

The next connection attempt returned connection refused.

This demonstrated how the firewall policy affected the observed connection behavior.

### Why Did Allowing the Port Produce Connection Refused?

The firewall allowed the connection attempt to reach Server02's TCP stack.

However, no application was listening on TCP port 8080.

Server02 therefore returned a TCP reset.

### What Is the Difference Between a Timeout and Connection Refused?

A timeout occurs when the expected response is not received before the applicable timeout expires.

Connection refused commonly occurs when an explicit TCP reset rejects the connection attempt.

### Does a TCP Reset Always Mean No Application Is Listening?

No.

A destination TCP stack may return a reset for a closed port.

A firewall or another network device may also actively reject a connection using a reset.

Additional evidence is required to establish the exact cause.

### What Is the Difference Between DROP and REJECT?

DROP generally discards matching traffic without sending an explicit rejection response.

REJECT generally discards matching traffic and returns an explicit rejection response.

The exact rejection behavior depends on the protocol and firewall configuration.

### Why Did You Use Netcat?

Netcat allowed me to test TCP connectivity independently of an application-specific protocol.

It helped distinguish connection success, timeout, and connection-refused behavior.

### Why Did You Use ss?

I used `ss` to determine whether an application was listening on TCP port 8080.

This helped distinguish destination listener availability from firewall filtering.

### Why Did You Use a Source-Specific Firewall Rule?

The temporary rule permitted the required traffic specifically from Server01.

This limited the scope of the diagnostic change and avoided unnecessarily allowing traffic from every source.

### Why Did You Remove the Temporary Firewall Rule?

The rule was introduced only for controlled troubleshooting.

Removing it restored the established Server02 firewall baseline.

### How Long Was the Capture?

The supplied capture lasted 1.012608 seconds.

This represents the interval between the two captured SYN packets.

### Did the Complete Connection Timeout Last Exactly 1.013 Seconds?

No.

That measurement represents the observed retransmission interval.

The capture does not establish the complete connection timeout duration.

### Could You Calculate RTT from This Capture?

No successful TCP response was captured.

Therefore, the supplied evidence does not establish a TCP handshake round-trip time.

### Does Successful Ping Prove TCP Port 8080 Is Reachable?

No.

Ping uses ICMP.

TCP connectivity depends on additional conditions such as firewall policy and destination listener availability.

### Why Would You Capture Traffic at Both Endpoints?

Capturing at both endpoints can help determine whether the original SYN reached the destination and whether the destination generated a response.

This can help distinguish forward-path problems from destination processing or return-path problems.

### What Would You Check First During a TCP Timeout?

I would begin by verifying endpoint IP addressing, interface state, routing, and neighbor resolution.

I would then test TCP connectivity, inspect the destination listener, examine firewall policy, and analyze packet captures.

### What Would You Check If the Destination Received the SYN but the Client Received No Response?

I would determine whether the destination generated a response.

If it did, I would investigate return-path routing, firewall filtering, and packet loss.

If it did not, I would investigate destination firewall behavior and TCP processing.

### Why Is This Exercise Relevant to NOC Work?

TCP connection failures are common in infrastructure and service monitoring.

Understanding the difference between silent timeouts, explicit refusals, and successful connection establishment helps narrow the investigation to the appropriate network, firewall, or service layer.

### Why Is This Exercise Relevant to Security Operations?

Firewall behavior affects network exposure and connectivity.

Correlating packet captures with firewall configuration and host-level logs helps investigate blocked connections, unexpected access attempts, and filtering behavior without making unsupported conclusions.

---

## 32. Skills Demonstrated

### Network and Transport Analysis

- TCP connection establishment analysis.
- TCP SYN flag interpretation.
- TCP retransmission analysis.
- TCP sequence number interpretation.
- TCP endpoint identification.
- TCP timeout analysis.
- TCP reset differentiation.
- TCP option interpretation.
- TCP timestamp interpretation.
- IPv4 header interpretation.
- Ethernet addressing analysis.
- Capture timing analysis.

### Linux Administration

- Netcat connectivity testing.
- Linux socket inspection.
- Destination listener verification.
- UFW firewall policy analysis.
- Source-specific firewall rule configuration.
- Controlled firewall testing.
- Firewall baseline restoration.

### Wireshark

- Packet capture inspection.
- TCP protocol analysis.
- TCP flag filtering.
- Endpoint filtering.
- TCP port filtering.
- Retransmission analysis.
- Missing response identification.
- Timeout and reset comparison.

### Subsequent Raw PCAP Verification

- Direct packet record inspection.
- Ethernet header verification.
- IPv4 header verification.
- TCP header verification.
- Raw sequence number verification.
- TCP option verification.
- TCP timestamp verification.
- Packet length verification.
- Capture duration verification.
- PCAP file size verification.
- Original evidence integrity preservation.

These subsequent verification activities are distinguished from the original foundational exercise.

### IT Operations and Troubleshooting

- Layered network troubleshooting.
- Connectivity and service availability differentiation.
- Firewall and listener state comparison.
- Controlled diagnostic changes.
- Evidence-based root-cause analysis.
- Packet and host-level evidence correlation.
- Security-conscious troubleshooting.
- Structured technical documentation.

---

## 33. Key Troubleshooting Lessons

- Verify endpoint addressing before investigating higher-layer connectivity.
- Verify network interface state.
- Verify routing and neighbor resolution.
- Successful ICMP communication does not establish TCP service availability.
- TCP connection establishment requires a corresponding response.
- Repeated SYN packets can indicate connection-establishment retransmissions.
- Compare endpoint addresses, TCP ports, and sequence numbers when identifying retransmissions.
- A timeout is a symptom rather than proof of a specific root cause.
- An explicit TCP reset differs from a silent timeout.
- A reset alone does not establish the exact reason for connection rejection.
- Verify destination listener availability independently.
- Inspect host-based and network firewall policies.
- Distinguish advertised TCP options from successfully negotiated options.
- Distinguish MSS from MTU.
- Distinguish TCP timestamps from PCAP timestamps.
- Distinguish retransmission intervals from complete timeout durations.
- Capture both communication directions when investigating connection failures.
- Correlate packet observations with host-level evidence.
- Use narrowly scoped and authorized diagnostic firewall changes.
- Restore temporary configuration changes after testing.
- Preserve original packet capture evidence.
- Distinguish documented execution from supplementary diagnostic references.
- State only what the available evidence supports.

---

## 34. Supporting Evidence

### Raw Packet Capture

The original supplied packet capture is:

    Foundation_06_TCP_Timeout_Server01_Server02(2).pcap

### Verified Evidence Summary

| Attribute | Verified Result |
|---|---|
| File size | 204 bytes |
| Packet count | 2 |
| Source IPv4 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 |
| Source TCP port | 38890 |
| Destination TCP port | 8080 |
| Initial SYN | Packet 1 |
| SYN retransmission | Packet 2 |
| Raw sequence number | 3767893350 |
| TCP receive window | 64240 |
| Advertised MSS | 1460 bytes |
| SACK support | Advertised |
| Window Scale | 7 |
| TCP timestamps | Present |
| IPv4 TTL | 64 |
| Captured frame length | 74 bytes each |
| TCP application payload | None |
| SYN/ACK response | Not captured |
| TCP reset | Not captured |
| Reverse-direction traffic | Not captured |
| Capture duration | 1.012608 seconds |

### Host-Level Evidence

The original supporting documentation establishes:

- The Netcat connection test.
- The documented timeout result.
- Destination listener verification.
- The original UFW filtering condition.
- The temporary source-specific firewall rule.
- The repeated Netcat connection test.
- The subsequent connection-refused result.
- The corresponding separate TCP reset capture.
- Removal of the temporary firewall rule.

### Evidence Preservation

The original supplied PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original uploaded file.

### Evidence Publication

The raw PCAP is available within the corrected master archive.

Final repository placement and publication verification remain part of the portfolio evidence phase.

No unverified GitHub download path is provided.

---

## 35. Source Documentation

This exercise is supported by the following corrected Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

### Raw Evidence Source

    Foundation_06_TCP_Timeout_Server01_Server02(2).pcap

### Wireshark Foundation Document

The Foundation document establishes:

- The original TCP timeout exercise.
- The Netcat connectivity test.
- The documented timeout result.
- Initial SYN and SYN retransmission behavior.
- The original firewall filtering condition.
- The controlled comparison with TCP reset behavior.
- The documented reset-filter comparison.
- Removal of the temporary firewall rule.

### Linux Primary Lab Document

The Linux Primary Lab Document establishes:

- Destination listener verification.
- The controlled TCP/8080 test conditions.
- The Netcat timeout result.
- Repeated SYN behavior.
- The temporary firewall policy change.
- The subsequent connection-refused result.
- TCP reset behavior.
- Restoration of the firewall baseline.

### Linux Command Reference

The Linux Command Reference supports:

- Netcat connectivity testing.
- The source-specific UFW allow rule.
- The timeout-versus-refusal comparison.
- Relevant Wireshark display filters.
- Complementary Linux troubleshooting commands.

### Subsequent Raw PCAP Verification

The supplied raw PCAP independently establishes additional packet-level details, including:

- Exact source TCP port.
- Ethernet source and destination addresses.
- IPv4 header fields.
- TCP sequence numbers.
- TCP acknowledgment number fields.
- TCP receive window values.
- TCP options.
- TCP timestamp values.
- Packet lengths.
- Exact capture duration.
- PCAP file size.

Standard protocol explanations and supplementary troubleshooting commands are distinguished from documented original exercise execution.

---

## 36. Related Documentation

- [FND-001 — HTTP Success](FND-001-http-success.md)
- [FND-002 — ARP Request and Reply](FND-002-arp-request-reply.md)
- [FND-007 — TCP Reset](FND-007-tcp-reset.md)

FND-001 provides a reference for successful TCP connection establishment and application communication.

FND-002 provides a reference for local IPv4-to-MAC address resolution.

FND-007 provides the controlled comparison between silent firewall filtering and explicit TCP connection refusal.

---

## 37. Scope and Limitations

This exercise represents completed foundational packet analysis within a controlled Linux networking homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by the Supplied PCAP

- Two captured TCP SYN packets.
- Matching connection endpoints.
- Matching raw TCP sequence numbers.
- SYN retransmission behavior.
- Verified Ethernet and IPv4 header fields.
- Verified TCP header fields.
- Advertised TCP options.
- Verified TCP timestamp values.
- No captured application payload.
- No captured SYN/ACK response.
- No captured TCP reset.
- No captured reverse-direction traffic.
- A verified retransmission interval.
- A verified PCAP file size.

### Established by Documented Host-Level Evidence

- The original Netcat connection timeout.
- No application listening on TCP/8080.
- The original UFW filtering condition.
- The temporary source-specific firewall rule.
- The subsequent connection-refused result.
- The corresponding separate TCP reset capture.
- Removal of the temporary firewall rule.

### Not Independently Established

The supplied evidence does not independently establish:

- The exact historical capture-generation command.
- The exact historical capture interface.
- The complete connection-attempt duration.
- The total number of SYN retransmissions.
- The exact time Netcat reported the timeout.
- The operating system's complete retransmission schedule.
- A successful TCP handshake round-trip time.
- Successful negotiation of the advertised TCP options.
- The complete network path MTU.
- The complete ARP exchange preceding the TCP attempt.
- A specific firewall log entry matching source port 38890.
- The exact historical firewall rule removal command.
- The historical firewall rule number.
- Current firewall configuration.
- Current destination listener state.
- Independent TCP or IPv4 checksum validation.
- Long-term service availability.
- Production network performance.
- Byte-for-byte equivalence with a separately retained historical capture.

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
| Initial TCP SYN | Verified |
| TCP SYN retransmission | Verified |
| TCP header analysis | Verified |
| TCP option analysis | Verified |
| TCP timestamp analysis | Verified |
| Capture duration | 1.012608 seconds |
| TCP connection timeout | Documented |
| Destination listener verification | Documented |
| Controlled firewall filtering | Documented |
| TCP reset comparison | Completed |
| Firewall baseline restoration | Documented |
| Repository evidence publication | Pending final verification |
| Technical outcome | TCP timeout behavior analyzed |

This exercise establishes a reference for subsequent Linux and Wireshark troubleshooting activities.

It demonstrates TCP connection analysis, SYN retransmission behavior, TCP header and option interpretation, silent firewall filtering, destination listener verification, controlled diagnostic comparison, and packet-to-host evidence correlation within a controlled homelab environment.

It is not classified as a guided or independent troubleshooting ticket.
