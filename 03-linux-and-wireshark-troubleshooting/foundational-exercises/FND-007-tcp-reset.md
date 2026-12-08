# FND-007 — TCP Reset

## Objective

Analyze an explicitly refused TCP connection attempt between two Ubuntu Server virtual machines to understand:

- TCP connection establishment failures.
- TCP reset and acknowledgment flags.
- Connection-refused behavior.
- TCP sequence and acknowledgment numbers.
- TCP endpoint correlation.
- TCP header fields and advertised options.
- Ethernet and IPv4 header interpretation.
- IPv4 and TCP checksum validation.
- Host-based firewall behavior.
- Destination listener availability.
- Differences between TCP timeouts and explicit connection refusals.
- Wireshark display filtering.
- Packet and host-level evidence correlation.
- Controlled troubleshooting and configuration restoration.

This exercise establishes a packet-level reference for diagnosing TCP connection attempts that receive an explicit reset response.

It is the seventh and final completed Wireshark foundational packet analysis activity.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Source device | Ubuntu-Server01 |
| Source IPv4 address | 192.168.50.10/24 |
| Source TCP port | 59270 |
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
| Firewall condition | Temporarily permitted |

Both virtual machines operate within the same private IPv4 subnet:

    192.168.50.0/24

### Communication Path

    Ubuntu-Server01
    192.168.50.10:59270
            |
       Internal Network
            |
    Ubuntu-Server02
    192.168.50.20:8080

Server01 initiated the TCP connection attempt.

Server02 returned a TCP reset with the acknowledgment flag set.

The temporary firewall rule permitted the connection attempt, but no application was listening on the requested destination port.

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
| RTT | Round-Trip Time |
| RTO | Retransmission Timeout |
| TTL | Time to Live |
| MAC | Media Access Control |
| ARP | Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| UFW | Uncomplicated Firewall |
| FCS | Frame Check Sequence |
| PCAP | Packet Capture |
| CLI | Command-Line Interface |
| NOC | Network Operations Center |

### Transmission Control Protocol

TCP is a connection-oriented transport protocol that provides reliable byte-stream communication.

TCP uses sequence numbers, acknowledgments, retransmissions, and flow-control mechanisms.

A TCP connection normally requires successful connection establishment before application data can be exchanged.

### TCP SYN

The SYN flag is used to initiate TCP connection establishment and synchronize sequence numbers.

### TCP ACK

The ACK flag indicates that the acknowledgment number field is valid.

An acknowledgment identifies the next sequence number expected from the communicating peer.

An ACK flag does not independently establish that a connection was successfully established.

### TCP RST

The RST flag is used to reset or explicitly reject a TCP connection.

A reset may occur when:

- A connection attempt reaches a closed TCP port.
- A firewall actively rejects a connection.
- An established connection is abruptly terminated.
- An endpoint receives traffic inconsistent with its connection state.

The reason for a reset must be determined using supporting evidence.

### Connection Refused

Connection refused is a client-side error commonly associated with an explicit rejection of a TCP connection attempt.

In this controlled exercise, Server02 returned RST/ACK because no application was listening on the permitted destination port.

### Uncomplicated Firewall

UFW is a Linux firewall management utility that simplifies host-based packet-filtering configuration.

A firewall allow rule permits matching traffic but does not create an application listener.

### Netcat

Netcat is a command-line networking utility commonly invoked using the `nc` command.

It can be used for:

- TCP connectivity testing.
- UDP connectivity testing.
- Temporary network listeners.
- Controlled traffic generation.
- Basic network troubleshooting.

Netcat was used to test TCP port 8080 without requiring an application-specific protocol.

---

## 3. Relationship to FND-006

FND-006 demonstrated TCP timeout behavior while Server02's UFW firewall blocked unsolicited inbound TCP/8080 traffic.

The documented packet progression was:

    Server01 → Server02    SYN

    No response captured

    Server01 → Server02    SYN retransmission

Server01 eventually reported:

    Connection timed out

FND-007 changed the firewall condition while preserving the absence of a destination listener.

This allowed a controlled comparison between:

- Silent firewall filtering.
- Explicit TCP connection rejection.

The two exercises demonstrate why packet behavior must be correlated with firewall policy and destination listener state.

---

## 4. Controlled Lab Conditions

The original Foundation and Linux Primary Lab documents establish the following conditions:

- Server01 and Server02 were connected through the internal lab network.
- Server02 used IPv4 address 192.168.50.20.
- TCP port 8080 was selected for controlled connectivity testing.
- No application was listening on TCP port 8080.
- UFW initially blocked the tested inbound TCP/8080 traffic.
- A temporary source-specific firewall rule was added.
- Server01 repeated the connection attempt.
- Server02 returned a TCP reset.
- Server01 reported connection refused.
- The temporary firewall rule was removed after testing.

This exercise was performed within a controlled homelab rather than a production environment.

---

## 5. Destination Listener Verification

The original Linux Primary Lab Document confirms that the destination listener state was examined during the controlled TCP/8080 comparison.

### Documented Command

Device: Ubuntu-Server02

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

No application was listening on TCP port 8080.

### Why Listener Verification Was Necessary

A firewall can permit traffic to a destination port even when no application is available to accept the connection.

Listener verification helps distinguish:

- Firewall filtering.
- Closed destination ports.
- Incorrect application bindings.
- Stopped services.
- Incorrect destination port selection.

### Supplementary Listener Verification

A more targeted socket filter can also be used:

```bash
sudo ss -lntp 'sport = :8080'
```

This command displays listening TCP sockets associated with local port 8080.

It is included as a supplementary diagnostic reference rather than an additional command confirmed to have been executed during this specific exercise.

---

## 6. Temporary Firewall Rule

The original Foundation document confirms that a temporary UFW rule was added to permit Server01 to reach TCP port 8080.

### Documented Command

Device: Ubuntu-Server02

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

### Firewall Rule Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| ufw | Manage host-based firewall policy |
| allow | Permit matching traffic |
| from 192.168.50.10 | Restrict the permitted source |
| to any | Match applicable local destination addresses |
| port 8080 | Restrict the destination port |
| proto tcp | Restrict the transport protocol |

### Why a Source-Specific Rule Was Used

The temporary rule permitted TCP/8080 traffic specifically from Server01.

This limited the scope of the controlled diagnostic change.

It avoided unnecessarily allowing TCP/8080 traffic from every possible source.

### Destination Listener State

No application was started on TCP port 8080 during this timeout-versus-refusal comparison.

The destination listener state remained unchanged.

The relevant controlled change was allowing the previously blocked traffic through the firewall.

### Security Consideration

Firewall changes should be:

- Authorized.
- Appropriately scoped.
- Documented.
- Verified.
- Removed when no longer required.

The temporary rule was introduced only for controlled troubleshooting.

---

## 7. Traffic Generation

The original Foundation document confirms that Server01 repeated the Netcat connection test after the temporary firewall rule was added.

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
Connection refused
```

The Linux Primary Lab Document describes the connection refusal as immediate.

### Why Netcat Was Used

Netcat allowed TCP connectivity to be tested independently of an application-specific protocol.

For example, testing TCP port 8080 with Netcat does not require a functioning HTTP server.

This makes Netcat useful for distinguishing:

- Successful TCP connection establishment.
- Connection timeout.
- Connection refusal.
- Other explicit network errors.

### Interpretation

The connection-refused result indicates that the connection attempt was explicitly rejected.

The corresponding PCAP establishes that the observed rejection was a TCP RST/ACK response.

---

## 8. Packet Capture Generation

The original Foundation document confirms that a packet capture was created to analyze the connection-refused behavior.

### Historical Capture Filename

    07-tcp-reset-server01-server02.pcap

### Standardized Portfolio Filename

    Foundation_07_TCP_Reset_Server01_Server02.pcap

### Actual Supplied Filename

    Foundation_07_TCP_Reset_Server01_Server02(2).pcap

The exact tcpdump command and capture interface used to generate this specific supplied capture are not independently established.

### Supplementary Capture Command

The following command illustrates how similar traffic could be captured on the internal network interface:

```bash
sudo tcpdump -nni enp0s8 \
  'host 192.168.50.10 and host 192.168.50.20 and tcp port 8080' \
  -w tcp-reset.pcap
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

A bidirectional capture is important when investigating TCP connection failures.

A source-only capture filter could display the outgoing SYN while excluding the corresponding reset response.

Capturing both directions allows the connection attempt and response to be correlated.

---

## 9. Verified Capture Details

| Attribute | Verified Value |
|---|---|
| File format | Classic PCAP |
| File size | 184 bytes |
| Captured packet records | 2 |
| Link-layer protocol | Ethernet |
| Network protocol | IPv4 |
| Transport protocol | TCP |
| Source IPv4 address | 192.168.50.10 |
| Source TCP port | 59270 |
| Destination IPv4 address | 192.168.50.20 |
| Destination TCP port | 8080 |
| Exact capture duration | 0.000043 seconds |
| Response interval | 43 microseconds |
| Rounded capture duration | 0.000 seconds |
| Initial SYN | Packet 1 |
| RST/ACK response | Packet 2 |
| Captured SYN/ACK responses | 0 |
| Captured SYN retransmissions | 0 |
| Application payload | None |

### Subsequent Raw PCAP Verification

Both raw packet records were directly inspected to verify:

- Ethernet source and destination addresses.
- IPv4 source and destination addresses.
- IPv4 header fields.
- TCP source and destination ports.
- TCP flags.
- TCP sequence numbers.
- TCP acknowledgment numbers.
- TCP receive window values.
- TCP header lengths.
- TCP options.
- TCP timestamp values.
- IPv4 and TCP checksum fields.
- Captured frame lengths.
- Packet timestamps.
- Request-to-reset interval.

Both IPv4 and both TCP checksums were also independently recalculated.

All four checksum calculations passed.

The original supplied PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original supplied file.

Byte-for-byte equivalence with a separately retained historical capture has not been established.

---

## 10. Complete Packet Analysis

### Verified Packet Sequence

| Packet | Direction | TCP Flags | Interpretation |
|---|---|---|---|
| 1 | Server01 to Server02 | SYN | Initial connection attempt |
| 2 | Server02 to Server01 | RST, ACK | Explicit connection rejection |

### Observed Communication

    Server01 → Server02    SYN

    Server02 → Server01    RST, ACK

The destination returned a reset instead of a SYN/ACK.

The normal TCP three-way handshake did not complete.

### Packet Lengths

| Packet | Captured Length | TCP Payload |
|---|---|---|
| 1 | 74 bytes | 0 bytes |
| 2 | 54 bytes | 0 bytes |

Neither packet contains application data.

### Protocol Distribution

| Protocol | Packet Count |
|---|---|
| Ethernet | 2 |
| IPv4 | 2 |
| TCP | 2 |

The capture does not demonstrate an established TCP session or successful application-layer communication.

---

## 11. Initial TCP SYN — Packet 1

Server01 initiated the connection attempt using temporary TCP source port 59270.

### Verified TCP Fields

| Field | Value |
|---|---|
| Source IPv4 address | 192.168.50.10 |
| Destination IPv4 address | 192.168.50.20 |
| Source TCP port | 59270 |
| Destination TCP port | 8080 |
| Raw sequence number | 1736967974 |
| Raw acknowledgment number | 0 |
| TCP header length | 40 bytes |
| Receive window | 64240 |
| SYN | Set |
| ACK | Not set |
| RST | Not set |
| FIN | Not set |
| PSH | Not set |
| TCP payload | 0 bytes |

### Interpretation

The initial SYN represents Server01's request to establish a TCP connection with Server02.

The SYN establishes the client's initial sequence number.

The acknowledgment number field is zero, but the ACK flag is not set.

Therefore, the acknowledgment number field is not valid as an acknowledgment in this packet.

### Destination Port Interpretation

TCP port 8080 is commonly associated with alternative HTTP services.

However, a TCP port number alone does not establish which application protocol is being used.

No application was listening on TCP port 8080 during this controlled comparison.

---

## 12. TCP Reset Response — Packet 2

Server02 returned a TCP reset with the acknowledgment flag set.

### Verified TCP Fields

| Field | Value |
|---|---|
| Source IPv4 address | 192.168.50.20 |
| Destination IPv4 address | 192.168.50.10 |
| Source TCP port | 8080 |
| Destination TCP port | 59270 |
| Raw sequence number | 0 |
| Raw acknowledgment number | 1736967975 |
| TCP header length | 20 bytes |
| Receive window | 0 |
| SYN | Not set |
| ACK | Set |
| RST | Set |
| FIN | Not set |
| PSH | Not set |
| TCP payload | 0 bytes |

### Interpretation

The RST flag indicates that the attempted TCP connection was explicitly rejected.

The ACK flag indicates that the acknowledgment number field is valid.

The acknowledgment number corresponds to the initial SYN sequence number plus one.

The response did not establish a TCP connection.

### Receive Window Interpretation

The reset response contains a receive window field of zero.

This should not be interpreted as an ordinary TCP Zero Window condition within an established connection.

No TCP connection was successfully established in this exchange.

The reset response is a connection-rejection event rather than a normal flow-control event.

---

## 13. TCP Endpoint Correlation

The source and destination addresses and ports reverse between the initial SYN and corresponding reset.

### Verified Endpoint Comparison

| Field | Packet 1 | Packet 2 |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| Source TCP port | 59270 | 8080 |
| Destination TCP port | 8080 | 59270 |

### TCP Connection Identification

A TCP connection is commonly identified using:

- Source IP address.
- Source TCP port.
- Destination IP address.
- Destination TCP port.

The transport protocol can also be included when identifying a network flow.

### Why Endpoint Correlation Matters

A TCP reset appearing near a SYN does not automatically establish that it belongs to the same connection attempt.

The following evidence supports the relationship between the two packets:

- Reversed source and destination IPv4 addresses.
- Reversed source and destination TCP ports.
- Corresponding sequence and acknowledgment numbers.
- Appropriate TCP flags.
- Closely associated packet timestamps.

Together, these attributes establish the corresponding SYN and reset exchange.

---

## 14. TCP Flag Interpretation

### Observed TCP Flags

| Flag | Packet 1 | Packet 2 |
|---|---|---|
| SYN | Set | Not set |
| ACK | Not set | Set |
| RST | Not set | Set |
| FIN | Not set | Not set |
| PSH | Not set | Not set |

### SYN Flag

The SYN flag initiates TCP connection establishment and synchronizes sequence numbers.

### ACK Flag

The ACK flag indicates that the acknowledgment number field is valid.

It does not independently establish that the connection attempt was accepted.

### RST Flag

The RST flag explicitly rejects or resets a TCP connection.

### FIN Versus RST

| Flag | General Purpose |
|---|---|
| FIN | Orderly TCP connection shutdown |
| RST | Immediate connection reset or rejection |

A FIN normally participates in an orderly connection termination process.

A RST indicates an immediate reset or rejection rather than an orderly shutdown.

### Observed Outcome

Packet 2 contains RST and ACK rather than SYN and ACK.

Therefore, the normal connection-establishment process did not continue.

---

## 15. TCP Sequence and Acknowledgment Analysis

The supplied PCAP establishes the exact raw TCP sequence and acknowledgment numbers.

### Verified Values

| Field | Value |
|---|---|
| Initial SYN sequence number | 1736967974 |
| Initial SYN acknowledgment number | 0 |
| Reset sequence number | 0 |
| Reset acknowledgment number | 1736967975 |

### Verified Acknowledgment Calculation

    Initial SYN sequence number:

    1736967974

    SYN consumes one sequence number:

    1736967974 + 1

    Expected acknowledgment:

    1736967975

    Observed reset acknowledgment:

    1736967975

The observed reset acknowledgment number matches the expected acknowledgment of the initial SYN.

### Why SYN Consumes a Sequence Number

TCP sequence numbers identify positions within TCP sequence space.

Although a SYN does not need to contain application data, it consumes one sequence number during connection establishment.

This allows the communicating peer to acknowledge the initial connection request.

### Reset Sequence Number

The reset response contains a raw sequence number of zero.

For a reset generated in response to an incoming SYN without ACK set, a reset with sequence number zero and an acknowledgment covering the incoming SYN is consistent with normal TCP reset-generation behavior.

### Raw Versus Relative Sequence Numbers

Wireshark commonly displays relative TCP sequence numbers to simplify packet analysis.

The initial SYN may therefore appear with a relative sequence number of zero.

Its corresponding acknowledgment may appear as one.

The values documented in this exercise are the raw TCP header values verified from the supplied PCAP.

### Evidence Conclusion

The matching acknowledgment calculation provides additional evidence that Packet 2 is the corresponding response to Packet 1.

It does not establish successful TCP connection establishment.

---

## 16. TCP Header and Option Analysis

The initial SYN contains a 40-byte TCP header.

The reset response contains a standard 20-byte TCP header without options.

### Verified Header Lengths

| Packet | TCP Header Length |
|---|---|
| Initial SYN | 40 bytes |
| RST/ACK | 20 bytes |

A standard TCP header without options is 20 bytes.

The additional 20 bytes in the initial SYN contain TCP options and associated alignment information.

### Verified SYN Options

| TCP Option | Observed Value |
|---|---|
| Maximum Segment Size | 1460 bytes |
| Selective Acknowledgment Permitted | Present |
| TCP Timestamp | Present |
| Timestamp Echo Reply | 0 |
| Window Scale | 7 |
| Window scaling multiplier | 128 |
| No Operation | Present |

### Maximum Segment Size

MSS identifies the maximum TCP payload size that an endpoint advertises it is prepared to receive in an individual TCP segment.

The observed client advertised:

    MSS = 1460 bytes

This value is consistent with a common IPv4 Ethernet configuration using a 1500-byte IP MTU and standard 20-byte IPv4 and TCP headers.

    1500 - 20 - 20 = 1460 bytes

The advertised MSS does not independently establish the actual interface MTU or complete network path MTU.

### Maximum Transmission Unit

MTU identifies the maximum packet size supported at the applicable network layer or interface without requiring fragmentation or another applicable adaptation mechanism.

### MSS Versus MTU

| Term | Meaning |
|---|---|
| MSS | Maximum advertised TCP payload size |
| MTU | Maximum supported packet size at the applicable layer |

TCP options and other protocol overhead can reduce the amount of application data that fits within a particular packet.

### Selective Acknowledgment

SACK allows TCP receivers to report specific ranges of received sequence-space information.

This can improve retransmission efficiency when some data is lost but later data arrives successfully.

The initial SYN contains the SACK Permitted option.

This establishes advertised client support rather than successful SACK negotiation.

### TCP Window Scaling

The Window Scale option allows TCP to represent larger receive windows than the standard 16-bit window field permits.

The observed client advertised a scale shift count of:

    7

The corresponding multiplier is:

    2^7 = 128

The advertised shift count would apply to subsequent eligible window advertisements if window scaling were successfully negotiated.

The window field in a SYN packet is not scaled.

### No Operation Option

The TCP No Operation option can be used for padding or alignment between TCP options.

It does not independently provide a transport-layer reliability or security function.

### Negotiation Limitation

The initial SYN establishes the options advertised by Server01.

Server02 returned a reset rather than a SYN/ACK.

Therefore, successful TCP option negotiation is not established by the supplied capture.

---

## 17. TCP Timestamp Analysis

The initial SYN contains the TCP Timestamp option.

### Verified Timestamp Values

| Field | Initial SYN |
|---|---|
| TSval | 3921790169 |
| TSecr | 0 |

### Timestamp Value

TSval contains the timestamp value advertised by the transmitting TCP endpoint.

TCP timestamps can support functions such as:

- Round-trip time measurement.
- Protection against certain old duplicate segments.
- TCP timing analysis.

### Timestamp Echo Reply

TSecr can echo a timestamp previously received from the communicating peer.

The initial SYN contains a timestamp echo reply value of zero.

### Reset Response

The reset response contains a standard 20-byte TCP header without options.

It does not contain a TCP Timestamp option.

### Timestamp Versus PCAP Timestamp

TCP timestamp values are protocol option values generated by an endpoint.

PCAP timestamps are capture-record timestamps associated with observed packets.

They serve different purposes and should not be treated as interchangeable absolute timestamps.

The request-to-reset interval was calculated using the PCAP timestamps rather than the TCP Timestamp option.

---

## 18. Ethernet Header Analysis

The raw packet records establish the Ethernet addresses used in both communication directions.

### Verified Ethernet Fields

| Field | Packet 1 | Packet 2 |
|---|---|---|
| Source MAC | 08:00:27:5f:d0:27 | 08:00:27:d3:71:b3 |
| Destination MAC | 08:00:27:d3:71:b3 | 08:00:27:5f:d0:27 |
| EtherType | 0x0800 | 0x0800 |
| Ethernet header length | 14 bytes | 14 bytes |

### Media Access Control Address

A MAC address identifies a network interface at the data-link layer.

Ethernet uses MAC addresses to deliver frames across a local network segment.

### EtherType

The Ethernet EtherType identifies the protocol carried within the Ethernet frame.

The observed EtherType was:

    0x0800

This identifies IPv4.

### Relationship to Earlier Foundation Exercises

The observed MAC addresses are consistent with the Server01 and Server02 addresses established in:

- FND-002 — ARP Request and Reply.
- FND-003 — ICMP Echo Request and Reply.
- FND-006 — TCP Timeout.

### Ethernet Address Correlation

The Ethernet source and destination addresses reverse between the initial SYN and reset response.

This is consistent with communication between the two lab servers.

### Evidence Limitation

The supplied FND-007 capture does not contain ARP request or reply packets.

The Ethernet addresses establish the addressing used by the captured frames.

They do not independently establish the complete ARP exchange preceding the connection attempt.

---

## 19. IPv4 Header Analysis

### Verified IPv4 Fields

| Field | Packet 1 | Packet 2 |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.20 |
| Destination IPv4 | 192.168.50.20 | 192.168.50.10 |
| IP version | 4 | 4 |
| Header length | 20 bytes | 20 bytes |
| Total IPv4 length | 60 bytes | 40 bytes |
| Identification | 0x33c6 | 0x0000 |
| Protocol number | 6 | 6 |
| TTL | 64 | 64 |
| Don't Fragment | Set | Set |
| More Fragments | Not set | Not set |
| Fragment offset | 0 | 0 |
| Header checksum | 0x2187 | 0x5561 |

### IPv4 Protocol Number

The IPv4 protocol field identifies the protocol carried within the IPv4 packet.

Protocol number 6 identifies TCP.

### Time to Live

TTL limits how many router forwarding operations an IPv4 packet can undergo before being discarded.

Both captured packets had a TTL value of 64.

The observed TTL does not independently establish the complete network path or original sender configuration.

### IPv4 Identification

The IPv4 Identification field can assist with identifying fragments belonging to the same original IPv4 datagram.

The observed values were:

    Initial SYN: 0x33c6

    Reset response: 0x0000

These are IPv4 header values rather than TCP connection identifiers.

### Don't Fragment Flag

The Don't Fragment flag was set in both captured IPv4 packets.

Neither packet was fragmented.

This does not independently establish the complete network path MTU.

### Total IPv4 Length

The IPv4 Total Length field includes the IPv4 header and its encapsulated payload.

For the initial SYN:

    IPv4 header: 20 bytes

    TCP header: 40 bytes

    TCP payload: 0 bytes

    Total IPv4 length: 60 bytes

For the reset response:

    IPv4 header: 20 bytes

    TCP header: 20 bytes

    TCP payload: 0 bytes

    Total IPv4 length: 40 bytes

These calculations match the observed IPv4 Total Length fields.

---

## 20. IPv4 and TCP Checksum Verification

IPv4 and TCP contain separate checksum fields.

### Checksum Coverage

| Checksum | Coverage |
|---|---|
| IPv4 Header Checksum | IPv4 header |
| TCP Checksum | IP pseudo-header, TCP header, and TCP payload |

The IPv4 header checksum does not cover the TCP payload.

The TCP checksum includes an IP pseudo-header to help detect certain errors affecting transport-layer delivery.

### Verified Checksum Fields

| Checksum | Packet 1 | Packet 2 |
|---|---|---|
| IPv4 header checksum | 0x2187 | 0x5561 |
| TCP checksum | 0x433f | 0x549b |

### Independent Checksum Validation

During subsequent portfolio verification, both IPv4 and both TCP checksums were independently recalculated from the supplied raw packet records.

The validation used the one's-complement checksum method.

For TCP, the calculation included the appropriate IPv4 pseudo-header and complete captured TCP segment.

### Validation Results

| Packet | IPv4 Checksum | TCP Checksum |
|---|---|---|
| Initial SYN | Passed | Passed |
| RST/ACK | Passed | Passed |

All four calculations produced a folded one's-complement sum of:

    0xffff

This is consistent with valid checksum fields.

### What a Valid Checksum Establishes

A valid checksum indicates that no corruption was detected by the checksum calculation.

It does not independently establish:

- Successful packet delivery.
- Successful TCP connection establishment.
- Application availability.
- Cryptographic authenticity.
- Protection against deliberate packet modification.

### Checksum Offloading

Locally captured traffic can sometimes display apparent checksum discrepancies because of network interface checksum offloading.

However, both supplied IPv4 packets and both TCP segments passed independent checksum validation.

### Verification Scope

The checksum recalculation was performed during subsequent portfolio evidence verification.

It is not presented as an additional calculation personally performed during the original Wireshark exercise.

No original packet data was modified.

---

## 21. Frame Length and PCAP File Size Verification

The initial SYN and reset response have different captured frame lengths because the initial SYN contains TCP options.

### Initial SYN Frame

| Component | Length |
|---|---|
| Ethernet header | 14 bytes |
| IPv4 header | 20 bytes |
| TCP header | 40 bytes |
| TCP payload | 0 bytes |
| Total captured frame | 74 bytes |

### Initial SYN Frame Calculation

    14 + 20 + 40 + 0 = 74 bytes

### Reset Response Frame

| Component | Length |
|---|---|
| Ethernet header | 14 bytes |
| IPv4 header | 20 bytes |
| TCP header | 20 bytes |
| TCP payload | 0 bytes |
| Total captured frame | 54 bytes |

### Reset Frame Calculation

    14 + 20 + 20 + 0 = 54 bytes

### Ethernet Padding and FCS

The captured reset frame contains 54 bytes.

Physical Ethernet transmission normally requires a minimum frame length of 64 bytes, including the four-byte Frame Check Sequence.

Additional padding may therefore be required during physical transmission.

Virtualized packet capture environments can omit Ethernet padding and FCS information.

The supplied PCAP establishes the recorded frame length rather than the complete physical transmission representation.

### PCAP File Size Calculation

| Component | Length |
|---|---|
| PCAP global header | 24 bytes |
| Packet 1 record header | 16 bytes |
| Packet 1 captured frame | 74 bytes |
| Packet 2 record header | 16 bytes |
| Packet 2 captured frame | 54 bytes |
| Total PCAP file size | 184 bytes |

    24 + 16 + 74 + 16 + 54 = 184 bytes

The calculated size matches the supplied PCAP file size.

### Capture Record Integrity

Both captured frame lengths match their corresponding original packet length fields.

No record-level truncation is indicated.

This does not independently establish that every packet generated during the broader troubleshooting activity was captured.

---

## 22. TCP Reset Timing Analysis

The original Foundation capture inventory reports a rounded duration of:

    0.000 seconds

Subsequent raw PCAP verification establishes the exact interval between the two recorded packets.

### Verified Relative Timing

| Packet | Relative Capture Time |
|---|---|
| Initial SYN | 0.000000 seconds |
| RST/ACK | 0.000043 seconds |

### Exact Response Interval

    0.000043 seconds

    0.043 milliseconds

    43 microseconds

The reset response was captured 43 microseconds after the initial SYN.

### Timing Interpretation

The measured interval represents the observed request-to-reset timing at the capture point.

It does not independently establish:

- Pure network latency.
- Isolated Server02 processing time.
- Complete Netcat execution time.
- Application response time.
- Production network performance.

### Comparison with TCP Timeout

FND-006 recorded an interval of 1.012608 seconds between the initial SYN and retransmitted SYN.

FND-007 recorded an interval of 0.000043 seconds between the initial SYN and corresponding reset.

These are different types of measurements.

The FND-006 interval represents observed retransmission timing.

The FND-007 interval represents observed request-to-reset timing.

Neither measurement establishes the complete duration of the corresponding Netcat command.

---

## 23. Expected Versus Observed TCP Behavior

### Successful TCP Connection Establishment

A normal TCP connection begins with a three-way handshake.

    Client → Server    SYN

    Server → Client    SYN, ACK

    Client → Server    ACK

Once the handshake completes, application communication can normally begin.

### Observed TCP Connection Refusal

    Server01 → Server02    SYN

    Server02 → Server01    RST, ACK

The destination returned RST/ACK instead of SYN/ACK.

The TCP three-way handshake did not complete.

### Comparison

| Attribute | Successful Connection | Observed Reset |
|---|---|---|
| Initial SYN | Present | Present |
| SYN/ACK response | Present | Absent |
| RST/ACK response | Normally absent | Present |
| Completed handshake | Yes | No |
| Established TCP session | Yes | No |
| Application exchange possible | Yes | Not established |

A successful TCP handshake does not independently establish that subsequent application communication will succeed.

The supplied FND-007 capture does not demonstrate successful connection establishment.

---

## 24. Firewall Filtering and Service Availability

The original Foundation and Linux Primary Lab documents establish that Server02 initially blocked the tested TCP/8080 traffic through UFW.

No application was listening on TCP port 8080.

After the temporary source-specific firewall rule was added, the repeated connection attempt was immediately refused.

### Documented tcpdump Observation

The Linux Primary Lab Document records the following packet progression:

    Server01 → Server02    [S]

    Server02 → Server01    [R.]

### tcpdump Flag Interpretation

| Representation | Meaning |
|---|---|
| [S] | SYN |
| [R.] | RST and ACK |

These observations are consistent with the supplied Wireshark capture.

### Documented Root Cause

In this controlled lab:

1. The temporary firewall rule permitted the incoming SYN.
2. The connection attempt reached Server02's TCP stack.
3. No application was listening on TCP port 8080.
4. Server02 returned a TCP reset.
5. Server01 reported connection refused.

The firewall rule permitted matching traffic but did not create a listening TCP socket.

### Why an Open Firewall Rule Is Not an Open Service

Firewall policy and application listener availability are separate conditions.

For normal TCP connection establishment:

- The network path must support the communication.
- Applicable firewall policies must permit the communication.
- The destination must have an appropriate listening socket.
- The TCP handshake must complete.

Permitting a destination port through a firewall does not automatically start an application or establish a listening service.

### Alternative Causes of TCP Resets

Outside this controlled lab, TCP resets may also result from:

- Closed destination ports.
- Active firewall rejection.
- Application or operating system behavior.
- Connection state mismatches.
- Abrupt termination of established connections.
- Another network device actively rejecting a connection.

A reset packet alone does not independently establish that no application is listening.

The documented listener state and controlled firewall comparison provide the additional root-cause context for this exercise.

---

## 25. Comparison with FND-006 — TCP Timeout

### FND-006 — Silent Firewall Filtering

Conditions:

- UFW blocked the tested TCP/8080 traffic.
- No application was listening on TCP port 8080.

Observed packet progression:

    SYN

    No response captured

    SYN retransmission

Documented client result:

    Connection timed out

### FND-007 — Explicit Connection Refusal

Conditions:

- UFW temporarily permitted TCP/8080 traffic from Server01.
- No application was listening on TCP port 8080.

Observed packet progression:

    SYN

    RST, ACK

Documented client result:

    Connection refused

### Verified Comparison

| Attribute | FND-006 | FND-007 |
|---|---|---|
| Source device | Server01 | Server01 |
| Destination device | Server02 | Server02 |
| Source TCP port | 38890 | 59270 |
| Destination TCP port | 8080 | 8080 |
| Captured packets | 2 | 2 |
| Initial SYN | Yes | Yes |
| SYN retransmission | Yes | No |
| RST/ACK | No | Yes |
| Capture duration | 1.012608 s | 0.000043 s |
| Firewall condition | Blocked | Temporarily allowed |
| Destination listener | None | None |
| Client result | Timeout | Refused |

### DROP Versus REJECT

| Firewall Behavior | General Effect |
|---|---|
| DROP | Silently discard matching traffic |
| REJECT | Discard traffic and return an explicit rejection |
| ALLOW | Permit matching traffic to continue processing |

The exact response generated by a REJECT policy depends on the protocol, firewall implementation, and rule configuration.

In FND-007, the documented reset resulted from the destination TCP stack responding to a closed port after the firewall permitted the traffic.

It is not classified as a firewall-generated REJECT response.

### Controlled Comparison Conclusion

The destination listener state remained unchanged between the timeout and refusal tests.

The relevant controlled change was the temporary firewall permission.

The different packet patterns and client results demonstrate how firewall policy and destination listener availability affect TCP connection behavior.

---

## 26. Related Successful Listener Test

The broader Linux Primary Lab Document also records a separate successful TCP/8080 listener test.

The documented progression was:

1. TCP/8080 had no listener.
2. The remote connection was refused.
3. A temporary Netcat listener was created.
4. Remote TCP connectivity succeeded.
5. The listener was independently verified using ss.
6. The temporary listener was stopped.
7. TCP/8080 returned to a refused state.

### Related Listener Command

The Linux Command Reference documents the following Netcat listener command:

```bash
nc -l 8080
```

This creates a temporary listener using the installed Netcat implementation.

### Related Connectivity Test

```bash
nc -zv 192.168.50.20 8080
```

This tests whether the destination TCP port can accept a connection.

### Three Controlled Network States

| Firewall Condition | Listener State | Typical Result |
|---|---|---|
| Silently blocks traffic | None | Timeout |
| Permits traffic | None | Connection refused |
| Permits traffic | Available | Successful connection |

### Evidence Scope

The successful listener test is documented in the broader Linux networking lab.

It is not represented by the supplied two-packet FND-007 capture.

No successful TCP/8080 connection or application data exchange is attributed to this capture.

---

## 27. Wireshark Display Filters

### Documented Reset Filter Comparison

The original Foundation document explicitly confirms that the following display filter was applied:

```wireshark
tcp.flags.reset == 1
```

### Documented Results

| Capture | Matching Packets |
|---|---|
| FND-006 — TCP Timeout | 0 |
| FND-007 — TCP Reset | 1 |

The filter returned Packet 2 in FND-007.

Inspection confirmed that both the RST and ACK flags were set.

### Why This Filter Was Used

The filter isolated TCP reset packets.

This provided a direct comparison between:

- A connection attempt that received no corresponding TCP response.
- A connection attempt that received an explicit TCP reset.

### Display Filter Interpretation

Wireshark display filters change which recorded packets are displayed.

They do not modify the original packet capture.

The subsequent raw PCAP verification did not involve rerunning the original display filters in Wireshark.

---

## 28. Supplementary Wireshark Display Filters

The following filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

### Display TCP Traffic

```wireshark
tcp
```

Expected result:

    2 packets

### Isolate TCP Port 8080

```wireshark
tcp.port == 8080
```

Expected result:

    2 packets

### Isolate the Client TCP Port

```wireshark
tcp.port == 59270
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
tcp.port == 59270 &&
tcp.port == 8080
```

Expected result:

    2 packets

### Initial SYN

```wireshark
tcp.flags.syn == 1 &&
tcp.flags.ack == 0
```

Expected result:

    Packet 1

### TCP Reset

```wireshark
tcp.flags.reset == 1
```

Expected result:

    Packet 2

This is also the historically documented reset filter.

### TCP Reset with Acknowledgment

```wireshark
tcp.flags.reset == 1 &&
tcp.flags.ack == 1
```

Expected result:

    Packet 2

### Reset Response from Server02

```wireshark
ip.src == 192.168.50.20 &&
tcp.srcport == 8080 &&
tcp.flags.reset == 1
```

Expected result:

    Packet 2

### SYN/ACK Responses

```wireshark
tcp.flags.syn == 1 &&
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

### Filter Verification Scope

Expected matches are based on the directly verified raw packet fields.

The supplementary filters were not independently rerun in Wireshark during subsequent portfolio verification.

---

## 29. Firewall Baseline Restoration

The original Foundation and Linux Primary Lab documents confirm that the temporary TCP/8080 firewall rule was removed after testing.

### Why the Rule Was Removed

The temporary rule was introduced only for a controlled troubleshooting comparison.

No permanent TCP/8080 service was required.

Removing the rule restored the established Server02 firewall baseline and avoided leaving unnecessary network exposure.

### Supplementary Rule Inspection

```bash
sudo ufw status numbered
```

Displays firewall rules with associated rule numbers.

### Supplementary Rule Removal

After identifying the correct temporary rule:

```bash
sudo ufw delete RULE_NUMBER
```

Replace `RULE_NUMBER` with the number of the intended rule.

Rule numbers can change after firewall rules are added or removed.

The current rule list should be verified before deleting a rule.

### Supplementary Post-Change Verification

```bash
sudo ufw status verbose
```

Displays firewall status, configured rules, and default policies.

### Evidence Scope

The removal of the temporary rule is documented in the original source materials.

The exact historical removal command and rule number are not independently established.

The commands above are included as supplementary administrative references.

No additional firewall changes were performed during subsequent portfolio verification.

---

## 30. Packet and Host-Level Evidence Correlation

The original exercise combined packet analysis with Linux host-level diagnostics.

### Evidence Sources

| Evidence | Supported Observation |
|---|---|
| Original timeout PCAP | Initial SYN and retransmission |
| Listener inspection | No service listening on TCP/8080 |
| Temporary UFW rule | Server01 permitted to access TCP/8080 |
| Netcat output | Connection refused |
| Original reset PCAP | SYN followed by RST/ACK |
| Endpoint correlation | Corresponding connection attempt |
| Sequence analysis | Reset acknowledges initial SYN |
| tcpdump observation | SYN followed by RST/ACK |
| Original lab documentation | Temporary rule removed |

### Why Multiple Evidence Sources Were Necessary

The supplied PCAP establishes the observed TCP rejection behavior.

The original Linux diagnostics establish destination listener availability and firewall conditions.

The controlled comparison demonstrates how changing the firewall policy affected the connection result while the listener state remained unchanged.

### Root-Cause Conclusion

The combined evidence supports the documented explanation that:

- The initial connection attempt was blocked by UFW.
- The firewall permission was temporarily changed.
- The destination still had no listening application.
- The repeated connection attempt received a TCP reset.
- The temporary firewall rule was removed.

The supplied reset PCAP alone does not independently establish every host-level condition.

The root-cause conclusion is supported by the original documentation and corresponding packet evidence.

---

## 31. Findings

The original exercise and subsequent raw PCAP verification established:

- Two captured Ethernet frames.
- Two IPv4 packets.
- Two TCP packets.
- Source IPv4 address 192.168.50.10.
- Destination IPv4 address 192.168.50.20.
- Temporary source TCP port 59270.
- Destination TCP port 8080.
- An initial TCP SYN.
- A corresponding RST/ACK response.
- Reversed source and destination IPv4 addresses.
- Reversed source and destination TCP ports.
- Reversed Ethernet source and destination addresses.
- Raw SYN sequence number 1736967974.
- Raw reset sequence number of zero.
- Raw reset acknowledgment number 1736967975.
- Correct acknowledgment of the initial SYN.
- Initial TCP receive window of 64240.
- Reset receive window of zero.
- Initial TCP header length of 40 bytes.
- Reset TCP header length of 20 bytes.
- Advertised MSS of 1460 bytes.
- Advertised SACK support.
- Advertised Window Scale shift count of 7.
- TCP Timestamp option in the initial SYN.
- No TCP options in the reset response.
- IPv4 TTL values of 64.
- IPv4 Don't Fragment flags set.
- No IPv4 fragmentation.
- Initial captured frame length of 74 bytes.
- Reset captured frame length of 54 bytes.
- Two valid IPv4 header checksums.
- Two valid TCP checksums.
- No captured SYN/ACK response.
- No captured SYN retransmission.
- No completed TCP handshake.
- No TCP application payload.
- A request-to-reset interval of 43 microseconds.
- A verified PCAP file size of 184 bytes.

The original host-level documentation additionally establishes:

- No application listening on TCP port 8080.
- The original UFW filtering condition.
- A temporary source-specific firewall allow rule.
- The repeated Netcat connectivity test.
- An immediate connection-refused result.
- Removal of the temporary firewall rule.

Together, these findings establish a controlled reference for TCP reset analysis, connection-refused behavior, firewall policy, and destination listener verification.

---

## 32. Troubleshooting Relevance

TCP reset analysis is useful when investigating:

- Unavailable network services.
- Closed destination ports.
- Stopped applications.
- Incorrect application bindings.
- Incorrect destination port selection.
- Active firewall rejection.
- Abrupt TCP connection termination.
- Connection state mismatches.
- Service monitoring failures.
- Application connectivity problems.

### Diagnostic Interpretation

| Observation | Investigation Area |
|---|---|
| SYN without response | Routing, reachability, filtering |
| Repeated SYN packets | Missing connection response |
| SYN followed by RST/ACK | Closed port or active rejection |
| No destination listener | Service availability |
| Listener bound only to localhost | Application binding |
| Completed TCP handshake | Application-layer investigation |
| Reset during established session | Application or connection state |

These observations provide diagnostic clues rather than definitive root-cause identification without supporting evidence.

### Why TCP Reset Analysis Matters

An explicit reset provides different diagnostic information from a silent timeout.

A reset establishes that a corresponding rejection response was observed.

However, additional evidence is required to determine which device generated the reset and why.

In this exercise, the documented destination listener state and controlled firewall comparison establish the supported explanation.

---

## 33. Complementary Linux Diagnostics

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

```bash
ip route get 192.168.50.20
```

Displays the selected route toward Server02.

This can help identify the selected outgoing interface, source address, and applicable next hop.

### Inspect Neighbor Resolution

```bash
ip neigh show
```

Displays IPv4 and IPv6 neighbor table information.

### Test ICMP Reachability

```bash
ping -c 4 192.168.50.20
```

Tests ICMP reachability toward Server02.

Successful ICMP communication does not independently establish TCP service availability.

### Documented TCP Connectivity Test

```bash
nc -zv 192.168.50.20 8080
```

Tests whether the destination TCP port can accept a connection.

This was the documented original connectivity test.

### Inspect Listening TCP Sockets

```bash
sudo ss -lntp
```

Displays listening TCP sockets and associated process information when available.

### Documented Listener Verification

```bash
sudo ss -lntp | grep ':8080'
```

This command was documented during the original controlled TCP/8080 comparison.

### Inspect a Specific Service

```bash
systemctl status SERVICE_NAME
```

Replace `SERVICE_NAME` with the appropriate systemd service unit.

This can help determine whether an expected service is active.

No specific TCP/8080 application service was expected to be running during FND-007.

### Inspect Service Logs

```bash
journalctl -u SERVICE_NAME --no-pager
```

Displays available journal entries associated with the specified service.

This is a supplementary reference for troubleshooting an expected service that fails to listen.

### Inspect Firewall Status

```bash
sudo ufw status verbose
```

Displays firewall status, configured rules, and default policies.

### Inspect Numbered Firewall Rules

```bash
sudo ufw status numbered
```

Displays numbered firewall rules.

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

## 34. Recommended Troubleshooting Methodology

The following sequence provides a reusable approach for investigating TCP connection refusals.

### Step 1 — Verify Endpoint Configuration

Confirm:

- Correct source IP address.
- Correct destination IP address.
- Correct subnet configuration.
- Appropriate default gateway where applicable.

### Step 2 — Verify Interface State

Confirm that the relevant interfaces are operational.

### Step 3 — Verify Routing

Determine the selected outgoing interface, source address, and applicable next hop.

### Step 4 — Verify Neighbor Resolution

Inspect ARP or IPv6 Neighbor Discovery information where applicable.

### Step 5 — Test Network Reachability

Use ICMP or another appropriate reachability test.

Interpret the result in the context of applicable firewall policies.

### Step 6 — Test TCP Connectivity

Use Netcat or another appropriate connectivity tool.

Record whether the result is:

- Successful connection.
- Connection timed out.
- Connection refused.
- Another explicit network error.

### Step 7 — Verify Destination Listener Availability

Determine whether an application is listening on the requested destination port.

### Step 8 — Inspect Application Binding

If a listener exists, determine whether it is bound to:

- The intended network interface address.
- A loopback address.
- All applicable local addresses.
- An unexpected address or port.

### Step 9 — Inspect Service State

If a service is expected to be available, inspect its process state, configuration, and relevant logs.

### Step 10 — Inspect Firewall Policy

Review applicable host-based and network firewall policies.

Determine whether traffic is permitted, silently dropped, or actively rejected.

### Step 11 — Capture and Analyze Traffic

Inspect:

- Initial SYN packets.
- SYN/ACK responses.
- TCP resets.
- Endpoint addresses.
- TCP ports.
- Sequence numbers.
- Acknowledgment numbers.
- Packet timing.

### Step 12 — Correlate Packet and Host-Level Evidence

Determine whether the packet behavior is consistent with:

- Destination listener availability.
- Firewall policy.
- Application state.
- Operating system behavior.

### Step 13 — Apply an Authorized Controlled Change

When appropriate, introduce a narrowly scoped diagnostic change.

In this exercise, the controlled change was a temporary source-specific firewall allow rule.

### Step 14 — Retest

Compare the new connection result with the original result.

### Step 15 — Restore the Baseline

Remove temporary diagnostic changes that are no longer required.

### Step 16 — Document Findings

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

It does not represent additional steps independently confirmed to have been performed during the specific FND-007 capture.

---

## 35. Technical Interview Review

### How Would You Explain This Exercise During an Interview?

I performed a controlled TCP connection-refusal analysis between two Ubuntu Server virtual machines.

In the preceding timeout exercise, Server01 attempted to connect to Server02 on TCP port 8080 while UFW blocked the incoming traffic.

The packet capture showed an initial SYN followed by a retransmission without a corresponding response.

For the reset exercise, I temporarily allowed TCP/8080 traffic specifically from Server01 while leaving the destination listener state unchanged.

No application was listening on port 8080.

I repeated the Netcat connectivity test, and the connection was immediately refused.

Wireshark showed an initial SYN from Server01 followed by a RST/ACK response from Server02.

The supplied capture contained two packets.

Subsequent portfolio verification established that the reset was captured 43 microseconds after the initial SYN and that its acknowledgment number correctly corresponded to the SYN sequence number plus one.

The controlled comparison demonstrated that allowing traffic through a firewall does not automatically make a service available.

I removed the temporary firewall rule after testing to restore the established security baseline.

The most important lesson was to distinguish network filtering from destination listener availability using both packet and host-level evidence.

### What Does TCP RST Mean?

RST stands for Reset.

It is used to explicitly reject or reset a TCP connection.

### What Is a TCP SYN?

A SYN initiates TCP connection establishment and synchronizes sequence numbers.

### What Does the ACK Flag Mean?

ACK indicates that the acknowledgment number field is valid.

It does not independently establish that a connection was successfully established.

### Why Did Server02 Return RST/ACK?

The temporary firewall rule permitted the incoming TCP/8080 connection attempt.

However, no application was listening on that port.

Server02 therefore returned a TCP reset.

### Why Was the ACK Flag Also Set?

The reset acknowledged the incoming SYN.

The verified acknowledgment number was equal to the initial SYN sequence number plus one.

### What Was the Initial TCP Sequence Number?

The raw SYN sequence number was 1736967974.

### What Was the Reset Acknowledgment Number?

The raw reset acknowledgment number was 1736967975.

### Why Was the Acknowledgment Number One Greater?

A TCP SYN consumes one position in TCP sequence space.

The reset acknowledgment therefore covered the initial SYN.

### How Did You Correlate the Reset with the Original SYN?

I compared the source and destination IP addresses, TCP ports, TCP flags, sequence numbers, acknowledgment numbers, and packet timing.

The addresses and ports reversed correctly.

The reset acknowledgment also matched the initial SYN sequence number plus one.

### Did the TCP Three-Way Handshake Complete?

No.

The destination returned RST/ACK instead of SYN/ACK.

No established TCP session or application data exchange was demonstrated.

### Does a TCP Reset Always Mean the Destination Port Is Closed?

No.

A closed destination port is one possible cause.

A firewall or another network device can also actively reject a connection using a reset.

Additional evidence is required to determine the cause.

### What Is the Difference Between Connection Refused and Connection Timed Out?

Connection refused commonly indicates that an explicit rejection response was received.

Connection timed out indicates that the expected response was not received before the applicable timeout expired.

### What Is the Difference Between DROP and REJECT?

DROP generally discards matching traffic without an explicit rejection response.

REJECT generally discards matching traffic and returns an explicit rejection response.

The exact rejection behavior depends on the firewall and protocol.

### Was the FND-007 Reset Generated by a Firewall REJECT Rule?

That is not the documented explanation.

The temporary UFW rule allowed the traffic.

The documented reset resulted from Server02's TCP stack responding to a closed port.

### Does Allowing a Firewall Port Start an Application?

No.

Firewall permission and application listener availability are separate conditions.

A service must be listening on the appropriate destination port for normal TCP connection establishment.

### Why Did You Use Netcat?

Netcat allowed me to test TCP connectivity independently of an application-specific protocol.

It helped distinguish successful connections, timeouts, and explicit connection refusals.

### Why Did You Use ss?

I used `ss` to determine whether an application was listening on TCP port 8080.

This helped distinguish destination listener availability from firewall filtering.

### What Is UFW?

UFW stands for Uncomplicated Firewall.

It is a Linux firewall management utility used to configure host-based packet filtering.

### Why Did You Use a Source-Specific Firewall Rule?

The temporary rule permitted the required traffic specifically from Server01.

This limited the scope of the diagnostic change and avoided unnecessarily allowing traffic from every source.

### Why Did You Remove the Firewall Rule?

The rule was introduced only for controlled troubleshooting.

Removing it restored the established Server02 firewall baseline.

### What Is MSS?

MSS stands for Maximum Segment Size.

It identifies the maximum TCP payload size advertised by an endpoint for receiving individual TCP segments.

The observed client advertised an MSS of 1460 bytes.

### What Is SACK?

SACK stands for Selective Acknowledgment.

It allows TCP receivers to report specific received sequence ranges, which can improve retransmission efficiency.

The client advertised SACK support in the initial SYN.

### What Is TCP Window Scaling?

TCP Window Scaling allows TCP to represent larger receive windows.

The observed client advertised a scale shift count of 7, corresponding to a multiplier of 128.

The SYN packet's own window field is not scaled.

### Were the TCP Options Successfully Negotiated?

No successful negotiation was established.

The client advertised options in its initial SYN, but the destination returned a reset instead of a SYN/ACK.

### Why Was the Reset Packet Smaller Than the SYN?

The initial SYN contained a 40-byte TCP header with options.

The reset contained a standard 20-byte TCP header without options.

Neither packet contained application data.

### Does a Zero Receive Window in a Reset Mean the Server Was Experiencing Flow-Control Problems?

No.

The reset response was part of a rejected connection attempt.

No established TCP connection existed in which ordinary receive-window flow control could occur.

### What Is the Purpose of a TCP Checksum?

The TCP checksum helps detect certain errors affecting the TCP header, payload, and IP pseudo-header information.

It does not provide cryptographic authentication.

### What Is the Difference Between the IPv4 and TCP Checksums?

The IPv4 checksum covers the IPv4 header.

The TCP checksum covers the TCP segment and an IP pseudo-header.

Both IPv4 and both TCP checksums passed subsequent independent verification.

### How Long Did the Reset Response Take?

The observed request-to-reset interval was 43 microseconds at the capture point.

This is not an isolated measurement of network latency or complete Netcat execution time.

### Does Successful Ping Prove That a TCP Service Is Available?

No.

Ping uses ICMP.

TCP service availability depends on additional conditions such as firewall policy, listener state, and successful connection establishment.

### What Would You Check If a Service Was Expected to Be Listening but the Connection Was Refused?

I would verify endpoint addressing and routing first.

I would then inspect:

- Destination listening sockets.
- Application binding.
- Service state.
- Application logs.
- Firewall policies.
- Packet captures.

I would correlate the observed reset with the destination's actual configuration before determining the root cause.

### What Would You Check If a Service Was Listening Only on 127.0.0.1?

I would inspect the application's binding configuration.

A service listening only on the loopback address may be accessible locally but unavailable to remote systems.

Any configuration change would need to follow the applicable service requirements and authorization procedures.

### Why Is This Exercise Relevant to NOC Work?

Connection refusals and service availability failures are common infrastructure monitoring symptoms.

Understanding TCP resets helps distinguish a reachable but unavailable service from silent filtering or broader network connectivity problems.

### Why Is This Exercise Relevant to Security Operations?

TCP resets and timeouts can provide information about firewall policy and network exposure.

Correlating packet behavior with host-level evidence helps investigate blocked connections and unexpected service availability without making unsupported conclusions.

---

## 36. Skills Demonstrated

### Network and Transport Analysis

- TCP connection establishment analysis.
- TCP reset interpretation.
- TCP acknowledgment interpretation.
- TCP endpoint correlation.
- TCP sequence number analysis.
- Connection-refused analysis.
- TCP timeout differentiation.
- TCP header interpretation.
- TCP option interpretation.
- Ethernet addressing analysis.
- IPv4 header interpretation.
- Packet timing analysis.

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
- TCP reset filtering.
- Endpoint correlation.
- Connection-refused analysis.
- Timeout and reset comparison.

### Subsequent Raw PCAP Verification

- Direct packet record inspection.
- Ethernet header verification.
- IPv4 header verification.
- TCP header verification.
- Raw sequence number verification.
- Raw acknowledgment number verification.
- TCP option verification.
- TCP timestamp verification.
- IPv4 checksum validation.
- TCP checksum validation.
- Packet length verification.
- Capture duration verification.
- PCAP file size verification.
- Original evidence integrity preservation.

These subsequent verification activities are distinguished from the original foundational exercise.

### IT Operations and Troubleshooting

- Layered network troubleshooting.
- Firewall and service availability differentiation.
- Controlled diagnostic comparisons.
- Evidence-based root-cause analysis.
- Packet and host-level evidence correlation.
- Security-conscious configuration changes.
- Structured technical documentation.

---

## 37. Key Troubleshooting Lessons

- Verify endpoint addressing before investigating higher-layer connectivity.
- Verify interface state, routing, and neighbor resolution.
- Successful ICMP communication does not establish TCP service availability.
- Firewall permission and destination listener availability are separate conditions.
- A TCP timeout is a symptom rather than proof of firewall filtering.
- A TCP reset is an explicit rejection or connection-reset event.
- A reset alone does not establish the exact reason for rejection.
- Correlate connection endpoints and sequence numbers when analyzing TCP responses.
- A SYN consumes one position in TCP sequence space.
- An ACK flag does not independently establish a successful connection.
- A RST/ACK response is different from a SYN/ACK response.
- Distinguish advertised TCP options from successfully negotiated options.
- Distinguish a reset's receive window from established-connection flow control.
- Distinguish captured frame lengths from physical Ethernet transmission lengths.
- Distinguish packet response intervals from complete command execution times.
- Valid checksums do not establish successful application communication.
- Capture both communication directions when investigating TCP failures.
- Correlate packet observations with firewall policy and listener state.
- Use narrowly scoped and authorized diagnostic changes.
- Restore temporary configuration changes after testing.
- Preserve original packet capture evidence.
- Distinguish documented execution from supplementary diagnostic references.
- State only what the available evidence supports.

---

## 38. Supporting Evidence

### Raw Packet Capture

The original supplied packet capture is:

    Foundation_07_TCP_Reset_Server01_Server02(2).pcap

### Verified Evidence Summary

| Attribute | Verified Result |
|---|---|
| File size | 184 bytes |
| Packet count | 2 |
| Source IPv4 | 192.168.50.10 |
| Destination IPv4 | 192.168.50.20 |
| Source TCP port | 59270 |
| Destination TCP port | 8080 |
| Initial SYN | Packet 1 |
| RST/ACK response | Packet 2 |
| Raw SYN sequence number | 1736967974 |
| Raw reset acknowledgment | 1736967975 |
| SYN receive window | 64240 |
| Reset receive window | 0 |
| Advertised MSS | 1460 bytes |
| Advertised SACK support | Present |
| Window Scale | 7 |
| SYN frame length | 74 bytes |
| Reset frame length | 54 bytes |
| IPv4 checksum validation | Both passed |
| TCP checksum validation | Both passed |
| TCP application payload | None |
| SYN/ACK response | Not captured |
| Completed handshake | No |
| Response interval | 43 microseconds |

### Host-Level Evidence

The original supporting documentation establishes:

- Destination listener verification.
- The original UFW filtering condition.
- The temporary source-specific firewall rule.
- The repeated Netcat connection test.
- The connection-refused result.
- The corresponding SYN and RST/ACK packet progression.
- Removal of the temporary firewall rule.

### Evidence Preservation

The original supplied PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original supplied file.

### Evidence Publication

The raw PCAP is available within the corrected master archive.

Final repository placement and publication verification remain part of the portfolio evidence phase.

No unverified GitHub download path is provided.

---

## 39. Source Documentation

This exercise is supported by the following corrected Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

### Raw Evidence Source

    Foundation_07_TCP_Reset_Server01_Server02(2).pcap

### Wireshark Foundation Document

The Foundation document establishes:

- The original TCP reset exercise.
- The temporary source-specific firewall rule.
- The absence of a destination listener.
- The repeated Netcat connection test.
- The connection-refused result.
- The documented source and destination TCP ports.
- The initial SYN.
- The corresponding RST/ACK.
- The documented reset-filter comparison.
- Removal of the temporary firewall rule.

### Linux Primary Lab Document

The Linux Primary Lab Document establishes:

- Destination listener verification.
- The controlled TCP/8080 test conditions.
- The original timeout behavior.
- The temporary firewall policy change.
- The subsequent immediate connection refusal.
- The tcpdump SYN and RST/ACK observations.
- The documented closed-port explanation.
- Restoration of the firewall baseline.
- The separate successful Netcat listener test.

### Linux Command Reference

The Linux Command Reference supports:

- Netcat connectivity testing.
- Temporary Netcat listener usage.
- The source-specific UFW allow rule.
- The timeout-versus-refusal comparison.
- Relevant Wireshark display filters.
- Complementary Linux troubleshooting commands.

### Subsequent Raw PCAP Verification

The supplied raw PCAP independently establishes additional packet-level details, including:

- Ethernet source and destination addresses.
- IPv4 header fields.
- TCP sequence and acknowledgment numbers.
- TCP receive window values.
- TCP header lengths.
- TCP options.
- TCP timestamp values.
- IPv4 and TCP checksum fields.
- Independent checksum validation.
- Packet lengths.
- Exact request-to-reset interval.
- PCAP file size.

Standard protocol explanations and supplementary troubleshooting commands are distinguished from documented original exercise execution.

---

## 40. Related Documentation

- [FND-001 — HTTP Success](FND-001-http-success.md)
- [FND-002 — ARP Request and Reply](FND-002-arp-request-reply.md)
- [FND-006 — TCP Timeout](FND-006-tcp-timeout.md)

FND-001 provides a reference for successful TCP connection establishment and application communication.

FND-002 provides a reference for local IPv4-to-MAC address resolution.

FND-006 provides the controlled comparison between silent firewall filtering and explicit TCP connection refusal.

---

## 41. Scope and Limitations

This exercise represents completed foundational packet analysis within a controlled Linux networking homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by the Supplied PCAP

- Two captured TCP packets.
- An initial SYN.
- A corresponding RST/ACK response.
- Verified connection endpoints.
- Verified Ethernet and IPv4 header fields.
- Verified TCP header fields.
- Verified sequence and acknowledgment numbers.
- Correct acknowledgment of the initial SYN.
- Advertised client TCP options.
- Verified TCP timestamp values.
- Verified IPv4 and TCP checksum fields.
- Successful independent checksum validation.
- No captured SYN/ACK response.
- No captured SYN retransmission.
- No completed TCP handshake.
- No captured application payload.
- Verified packet lengths.
- Verified request-to-reset interval.
- Verified PCAP file size.

### Established by Documented Host-Level Evidence

- No application listening on TCP port 8080.
- The original UFW filtering condition.
- The temporary source-specific firewall rule.
- The repeated Netcat connection test.
- The immediate connection-refused result.
- The corresponding tcpdump packet progression.
- Removal of the temporary firewall rule.

### Not Independently Established

The supplied evidence does not independently establish:

- The exact historical capture-generation command.
- The exact historical capture interface.
- The complete Netcat execution duration.
- Isolated network latency.
- Isolated Server02 processing time.
- Successful negotiation of the advertised TCP options.
- The complete network path MTU.
- The complete ARP exchange preceding the connection attempt.
- The exact historical firewall rule removal command.
- The historical firewall rule number.
- Current firewall configuration.
- Current destination listener state.
- Long-term service availability.
- Production network performance.
- Byte-for-byte equivalence with a separately retained historical capture.

The separate successful Netcat listener test is documented in the broader Linux networking lab.

It is not attributed to the supplied two-packet FND-007 capture.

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
| TCP RST/ACK response | Verified |
| TCP endpoint correlation | Verified |
| TCP sequence analysis | Verified |
| TCP acknowledgment analysis | Verified |
| TCP header analysis | Verified |
| TCP option analysis | Verified |
| IPv4 checksum validation | Both passed |
| TCP checksum validation | Both passed |
| Response interval | 43 microseconds |
| Destination listener verification | Documented |
| Temporary firewall rule | Documented |
| Connection refusal | Documented |
| TCP timeout comparison | Completed |
| Firewall baseline restoration | Documented |
| Repository evidence publication | Pending final verification |
| Technical outcome | TCP reset behavior analyzed |

This exercise completes the seven foundational Wireshark packet analysis activities.

It demonstrates TCP connection-refused analysis, TCP reset interpretation, endpoint correlation, sequence and acknowledgment analysis, firewall and service availability differentiation, controlled troubleshooting, and packet-to-host evidence correlation within a controlled homelab environment.

It is not classified as a guided or independent troubleshooting ticket.
