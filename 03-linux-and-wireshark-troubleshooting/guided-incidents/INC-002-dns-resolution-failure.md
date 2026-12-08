# INC-002 — DNS Resolution Failure

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-002 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Affected Device | Ubuntu-Server02 |
| Affected Interface | enp0s3 |
| Affected Service | DNS Resolution |
| Root Cause | Incorrect DNS Resolver Configuration |
| Tools | Linux, resolvectl, ping, tcpdump, Wireshark |

This guided troubleshooting ticket demonstrates the investigation and resolution of a Domain Name System (DNS) failure affecting Ubuntu-Server02.

Basic IPv4 connectivity remained operational, but the server could not resolve domain names.

The investigation combined Linux network diagnostics, DNS configuration inspection, packet capture, and protocol analysis to isolate the failure.

The incorrect DNS resolver configuration was identified and corrected. Successful A and AAAA query-response exchanges were subsequently verified through Wireshark and raw packet capture analysis.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Affected Device | Ubuntu-Server02 |
| Operating System | Ubuntu Server |
| NAT Interface | enp0s3 |
| NAT IPv4 Address | 10.0.2.15 |
| NAT Gateway | 10.0.2.2 |
| Incorrect DNS Resolver | 203.0.113.53 |
| Working DNS Resolver | 8.8.8.8 |
| Test Domain | example.com |
| DNS Service Port | 53 |
| DNS Transport Protocols | UDP and TCP |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

The investigation focused on Server02's NAT network interface rather than the separate internal lab network.

The working DNS resolver address was confirmed through the successful packet capture and portfolio evidence.

---

## 1. Reported Issue

Ubuntu-Server02 could communicate with the network using IP addresses but was unable to resolve domain names.

Attempts to access example.com resulted in a temporary failure in name resolution.

The investigation was intended to determine whether the failure originated from:

- Basic network connectivity.
- Incorrect IP configuration.
- Routing problems.
- Incorrect DNS resolver configuration.
- DNS query transmission failures.
- Missing DNS responses.

### Troubleshooting Objectives

- Verify basic IPv4 connectivity.
- Distinguish network connectivity from hostname resolution.
- Inspect the active DNS resolver configuration.
- Verify the expected network path.
- Capture DNS-related network traffic.
- Analyze failed DNS communication.
- Identify and correct the underlying condition.
- Verify successful DNS resolution.
- Correlate host-level diagnostics with packet-level evidence.

---

## 2. Initial Symptoms

### Observed Conditions

| Verification Item | Result |
|---|---|
| Basic IPv4 Connectivity | Operational |
| NAT Gateway Reachability | Successful |
| Hostname Resolution | Failed |
| Configured DNS Resolver | 203.0.113.53 |
| DNS Queries | Transmitted |
| DNS Responses | Not observed |
| Application Access by Hostname | Affected |

The successful gateway connectivity test established that Server02 retained basic IPv4 communication with its local NAT gateway.

However, hostname-based communication failed.

This difference justified investigating DNS configuration and communication rather than assuming a complete network outage.

---

## 3. Troubleshooting and Investigation

### Step 1 — Verify Basic IPv4 Connectivity

The following command was executed on Server02:

```bash
ping -c 2 10.0.2.2
```

### Command Breakdown

| Component | Purpose |
|---|---|
| ping | Test IP reachability using ICMP |
| -c 2 | Send two ICMP Echo Requests |
| 10.0.2.2 | Specify the NAT gateway |

### Observed Result

The gateway responded successfully.

### Interpretation

Successful ICMP communication established basic IPv4 reachability between Server02 and its NAT gateway.

Because the test used an IP address directly, DNS resolution was not required.

This helped distinguish the reported hostname-resolution failure from a complete loss of local network connectivity.

Successful gateway reachability alone does not establish that every external destination or application is reachable.

---

### Step 2 — Test Hostname Resolution

The following command was executed on Server02:

```bash
ping -c 2 example.com
```

### Observed Result

```text
Temporary failure in name resolution
```

### Interpretation

Unlike the gateway test, this command required the system to resolve a hostname before transmitting ICMP Echo Requests to the resolved destination.

The reported error identified a name-resolution failure.

The result did not establish that example.com was unreachable at the IP layer.

Instead, the system could not obtain the address required to attempt the hostname-based communication.

### Diagnostic Comparison

| Test | Result |
|---|---|
| Ping NAT gateway by IP address | Successful |
| Ping example.com by hostname | Name resolution failed |

The comparison narrowed the investigation toward DNS resolution.

---

### Step 3 — Inspect Active DNS Configuration

The following command was executed:

```bash
resolvectl status
```

### Command Purpose

The `resolvectl` utility communicates with systemd-resolved to inspect and manage DNS resolution settings.

The status command displays resolver information, including applicable global and per-interface DNS configuration.

### Observed DNS Configuration

| Parameter | Observed Value |
|---|---|
| Affected Interface | enp0s3 |
| Configured DNS Resolver | 203.0.113.53 |
| Hostname Resolution | Failed |

Server02 was configured to use 203.0.113.53 as its DNS resolver.

### Significance of the Resolver Address

The address 203.0.113.53 belongs to the following IPv4 documentation network:

    203.0.113.0/24

This network is designated TEST-NET-3 and is reserved for documentation and examples under RFC 5737.

It is not intended to function as a publicly reachable DNS resolver.

The configured address was therefore inappropriate for the intended external DNS resolution in this controlled lab.

The subsequent packet analysis established the observed communication behavior associated with that configuration.

---

### Step 4 — Verify Network Routing

The original guided troubleshooting documentation confirms that routing was checked and remained operational before DNS traffic was captured.

This helped distinguish the incorrect DNS resolver configuration from a general routing failure.

The exact historical routing inspection command is not recorded in the primary guided incident document.

### Supplementary Routing Inspection Commands

```bash
ip route show
```

Displays the current IPv4 routing table.

```bash
ip route get 203.0.113.53
```

Displays the route selected for the incorrectly configured resolver address.

```bash
ip route get 8.8.8.8
```

Displays the route selected for the working resolver address.

These commands are reusable diagnostic references.

They are not presented as independently confirmed commands executed during the original guided ticket.

---

### Step 5 — Capture DNS-Related Traffic

DNS traffic was captured on Server02's NAT interface, enp0s3, using tcpdump.

The resulting capture was analyzed in Wireshark.

### Why Capture on enp0s3?

The NAT interface was associated with Server02's external network communication.

Capturing on that interface allowed DNS queries directed toward the configured resolver to be examined.

### Supplementary Capture Command

```bash
sudo tcpdump -nni enp0s3 'port 53'
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| tcpdump | Capture network traffic |
| -nn | Disable hostname and service-name resolution |
| -i enp0s3 | Select the NAT network interface |
| port 53 | Match traffic involving DNS service port 53 |

The port filter includes both TCP and UDP traffic involving port 53.

This is useful because conventional DNS can use either transport protocol.

The exact command used to save the supplied failure and success PCAPs is not independently established.

The example above is a supplementary capture reference.

---

### Step 6 — Analyze Failed DNS Communication

Wireshark showed repeated A and AAAA queries for example.com being transmitted from Server02 toward the incorrectly configured DNS resolver.

No corresponding DNS responses were visible during the captured interval.

### Documented DNS Response Filter

```wireshark
dns.flags.response == 1
```

### Documented Result

    0 matching packets

The result established that no DNS application-layer responses were displayed in the failed capture.

Subsequent raw PCAP verification confirmed the absence of DNS responses and identified additional TCP connection attempts and reset responses that were excluded by the DNS display filter.

### Important Interpretation

The absence of DNS responses does not mean that every packet received no response.

The complete capture contains TCP RST/ACK packets.

These are transport-layer responses rather than DNS application-layer answers.

---

## 4. Root Cause Analysis

### Identified Root Cause

Server02 was configured to use an incorrect DNS resolver:

    203.0.113.53

Although basic IPv4 connectivity remained operational, DNS queries sent toward the configured resolver did not receive corresponding DNS application-layer responses.

This prevented successful hostname resolution.

### Supporting Evidence

- Server02 successfully communicated with its NAT gateway.
- Hostname-based connectivity testing failed.
- The system reported a temporary failure in name resolution.
- `resolvectl status` identified the incorrect resolver.
- Routing remained operational according to the guided documentation.
- Wireshark displayed repeated A and AAAA queries.
- No DNS application-layer responses were observed.
- The complete failure capture contained unsuccessful TCP connection attempts.
- Restoring the normal resolver configuration resulted in successful DNS communication.

### Root Cause Classification

| Category | Finding |
|---|---|
| Local IPv4 Connectivity | Operational |
| Routing | Operational |
| DNS Configuration | Incorrect |
| UDP DNS Query Transmission | Observed |
| DNS Response Reception | Not observed |
| DNS-over-TCP Establishment | Not observed |
| Hostname Resolution | Failed |

The controlled troubleshooting sequence supports the incorrect DNS resolver configuration as the underlying cause of the documented failure.

### Root Cause Limitation

Unanswered DNS queries alone do not independently establish why a resolver failed to respond.

Other possible explanations in an unrelated environment could include:

- Resolver unavailability.
- Incorrect routing.
- Firewall filtering.
- Packet loss.
- Network-path problems.
- DNS service failures.

The diagnosis in this ticket is supported by the active resolver configuration, documented network checks, packet observations, and successful recovery after restoring the working configuration.

---

## 5. Resolution

The normal DNS configuration on Server02's NAT interface was restored.

### Step 1 — Revert Runtime DNS Configuration

The following command was executed:

```bash
sudo resolvectl revert enp0s3
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| resolvectl | Manage systemd-resolved settings |
| revert | Revert per-interface runtime settings |
| enp0s3 | Specify the affected interface |

### Purpose

The command removed the applicable runtime per-interface resolver overrides.

This allowed Server02 to return to its normal working resolver configuration.

### Configuration Scope

The command operates on runtime resolver settings associated with the specified interface.

It does not independently establish that persistent Netplan, DHCP, or other network management configuration files were modified.

No persistent configuration file modification is attributed to the original guided ticket.

---

### Step 2 — Flush DNS Caches

The following command was executed:

```bash
sudo resolvectl flush-caches
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| resolvectl | Manage systemd-resolved functionality |
| flush-caches | Clear local resolver caches |

### Purpose

Clearing the local resolver caches reduced the possibility that subsequent verification would rely on previously cached DNS results.

The cache flush did not independently correct the incorrect resolver address.

The two commands served different purposes:

| Command | Function |
|---|---|
| resolvectl revert | Restore normal interface resolver settings |
| resolvectl flush-caches | Clear locally cached DNS information |

Flushing the local cache does not necessarily clear caches maintained by upstream DNS resolvers.

---

## 6. Post-Resolution Verification

After restoring the normal resolver configuration and clearing the local DNS caches, a new DNS lookup for example.com was performed.

### Observed Result

The lookup completed successfully.

A second packet capture showed successful A and AAAA query-response exchanges.

### Verified Working Resolver

The successful capture establishes communication with:

    8.8.8.8

This address is associated with Google Public DNS.

The original guided documentation records restoration of the working resolver configuration.

The successful PCAP and portfolio evidence identify 8.8.8.8 as the resolver used during verification.

The evidence does not establish that 8.8.8.8 was manually configured during the repair.

### Verification Results

| Verification Item | Result |
|---|---|
| Normal DNS Configuration Restored | Successful |
| Local DNS Caches Cleared | Completed |
| Subsequent DNS Lookup | Successful |
| A Query-Response Exchange | Verified |
| AAAA Query-Response Exchange | Verified |
| IPv4 Address Answers | Verified |
| IPv6 Address Answers | Verified |
| DNS Response Code | NOERROR |
| DNS Resolution | Restored |

The exact command used to initiate the successful verification lookup is not recorded in the primary guided incident document.

### Supplementary Verification Commands

```bash
resolvectl status
```

Inspect the active resolver configuration.

```bash
resolvectl query example.com
```

Perform a hostname lookup using systemd-resolved.

```bash
resolvectl query -t A example.com
```

Request IPv4 address records.

```bash
resolvectl query -t AAAA example.com
```

Request IPv6 address records.

These commands are supplementary diagnostic references rather than independently confirmed original verification commands.

---

## 7. Verified Raw Packet Captures

Two original packet captures were supplied for this guided troubleshooting ticket.

### Failure Capture

Actual supplied filename:

    Scenario_02_DNS_Resolution_Failure(1).pcap

### Success Capture

Actual supplied filename:

    Scenario_02_DNS_Resolution_Success(1).pcap

### Capture Comparison

| Attribute | Failure | Success |
|---|---|---|
| File Format | Classic PCAP | Classic PCAP |
| File Size | 4,814 bytes | 504 bytes |
| Packet Records | 54 | 4 |
| Network Protocol | IPv4 | IPv4 |
| UDP Packets | 8 | 4 |
| TCP Packets | 46 | 0 |
| DNS Queries | 8 | 2 |
| DNS Responses | 0 | 2 |
| Resolver | 203.0.113.53 | 8.8.8.8 |
| Duration | 77.526442 s | 0.083857 s |

### Evidence Integrity

All 58 packet records across both captures were directly inspected during subsequent portfolio verification.

Both original supplied PCAPs were preserved without modification.

Their corresponding copies in the corrected master archive are byte-identical to the supplied files.

Byte-for-byte equivalence with separately retained historical capture files has not been established.

The exact commands used to save the supplied captures are not independently established.

---

## 8. Failed DNS Capture Analysis

### Verified Communication Endpoints

| Parameter | Value |
|---|---|
| Source Device | Ubuntu-Server02 |
| Client IPv4 Address | 10.0.2.15 |
| Configured Resolver | 203.0.113.53 |
| Destination Service Port | 53 |
| Queried Domain | example.com |
| Network Protocol | IPv4 |
| Transport Protocols | UDP and TCP |

### Complete Packet Distribution

| Packet Category | Count |
|---|---|
| TCP SYN | 41 |
| TCP RST/ACK | 5 |
| UDP DNS A Queries | 4 |
| UDP DNS AAAA Queries | 4 |
| DNS Application Responses | 0 |
| Total Captured Packets | 54 |

### Transport Protocol Distribution

| Protocol | Packets | Percentage |
|---|---|---|
| TCP | 46 | 85.2% |
| UDP | 8 | 14.8% |
| Total | 54 | 100% |

The eight UDP DNS queries represent only part of the complete failure capture.

The remaining 46 packets consist of TCP SYN and TCP RST/ACK packets.

### Important Evidence Distinction

The original portfolio screenshot displays eight DNS packets using the Wireshark DNS display filter.

The complete raw capture contains 54 packets.

A display filter changes which captured packets are displayed; it does not remove the other packets from the underlying capture file.

---

## 9. Failed UDP DNS Query Analysis

All eight UDP DNS queries were directed from 10.0.2.15 toward 203.0.113.53 on UDP port 53.

Each query requested records for example.com.

### Verified Query Sequence

| Frame | Type | Transaction ID | Source Port |
|---|---|---|---|
| 15 | A | 0x1ed4 | 60584 |
| 16 | AAAA | 0xd4d0 | 39689 |
| 18 | A | 0x1ed4 | 60584 |
| 19 | AAAA | 0xd4d0 | 39689 |
| 43 | AAAA | 0xd4d0 | 50666 |
| 44 | A | 0x1ed4 | 36297 |
| 46 | AAAA | 0xd4d0 | 50666 |
| 47 | A | 0x1ed4 | 36297 |

### Query Distribution

| Record Type | Query Count | Responses |
|---|---|---|
| A | 4 | 0 |
| AAAA | 4 | 0 |
| Total | 8 | 0 |

### Transaction Identifier Interpretation

The A queries reused transaction identifier 0x1ed4.

The AAAA queries reused transaction identifier 0xd4d0.

The earlier and later query attempts used different UDP source ports.

A DNS transaction identifier should therefore be interpreted alongside:

- Source and destination IP addresses.
- Transport protocol.
- Source and destination ports.
- Queried domain name.
- Requested record type.
- Query and response direction.
- Transaction context.

A transaction identifier alone does not uniquely identify every DNS exchange.

### Verified DNS Query Header

All eight UDP queries contained the following header characteristics:

| Field | Value |
|---|---|
| Header Flags | 0x0100 |
| QR | 0 — Query |
| Opcode | 0 — Standard Query |
| RD | 1 — Recursion Desired |
| TC | 0 — Not Truncated |
| Question Count | 1 |
| Answer Count | 0 |
| Authority Count | 0 |
| Additional Count | 0 |
| Query Class | IN — Internet |

No corresponding DNS application-layer responses were present.

### Query Timing

| Frame | Relative Time |
|---|---|
| 15 | 20.488183 s |
| 16 | 20.488233 s |
| 18 | 25.694707 s |
| 19 | 25.694766 s |
| 43 | 61.699028 s |
| 44 | 61.699077 s |
| 46 | 66.951610 s |
| 47 | 66.951652 s |

The observed query timing demonstrates repeated DNS query attempts across the captured interval.

The exact internal resolver retry algorithm and timeout configuration are not independently established by these packet timestamps.

---

## 10. Failed TCP Connection Analysis

Conventional DNS can use TCP as well as UDP port 53.

The failed capture contains 41 TCP SYN packets directed from Server02 toward 203.0.113.53 on TCP port 53.

### Verified TCP Source-Port Flows

| Client Port | SYN Packets | RST/ACK Packets |
|---|---|---|
| 58308 | 7 | 1 |
| 59338 | 7 | 1 |
| 53616 | 7 | 1 |
| 46438 | 7 | 1 |
| 46706 | 7 | 1 |
| 41002 | 6 | 0 |
| Total | 41 | 5 |

### Interpretation

The capture contains six distinct client source-port flows.

Each flow contains repeated SYN packets using the same initial TCP sequence number.

These observations are consistent with repeated connection-establishment attempts and SYN retransmission behavior.

The 41 SYN packets do not represent 41 separate TCP connections.

No successful TCP three-way handshake was observed.

### TCP Connection Findings

| Verification Item | Result |
|---|---|
| Initial SYN Packets | Observed |
| Repeated SYN Packets | Observed |
| SYN/ACK Responses | Not observed |
| RST/ACK Responses | 5 observed |
| Successful TCP Handshake | Not observed |
| Established DNS-over-TCP Session | Not observed |

### Why DNS Uses TCP

DNS may use TCP for reasons including:

- Reliable stream-based DNS communication.
- Retrying certain unsuccessful DNS exchanges.
- Handling responses that exceed applicable UDP message-size limits.
- Retrying after a truncated UDP response.
- DNS zone transfers.

These are general protocol explanations.

The supplied failure capture does not independently establish why the resolver attempted TCP communication in this particular exercise.

No truncated UDP DNS response was observed.

Therefore, the TCP attempts are not attributed specifically to UDP truncation.

---

## 11. TCP Reset and Sequence Number Analysis

Five reverse-direction TCP RST/ACK packets were observed.

Their apparent source was 203.0.113.53 on TCP port 53, with destination ports corresponding to five of the client source-port flows.

### Verified Reset Frames

| Frame | Client Port |
|---|---|
| 17 | 58308 |
| 21 | 59338 |
| 36 | 53616 |
| 45 | 46438 |
| 49 | 46706 |

### Verified Raw TCP Sequence Values

| Client Port | Initial SYN Sequence |
|---|---|
| 58308 | 2680971006 |
| 59338 | 2570168558 |
| 53616 | 3798056676 |
| 46438 | 3350082411 |
| 46706 | 497024525 |
| 41002 | 4050750606 |

### Verified Reset Acknowledgments

| Client Port | RST Acknowledgment |
|---|---|
| 58308 | 2680971007 |
| 59338 | 2570168559 |
| 53616 | 3798056677 |
| 46438 | 3350082412 |
| 46706 | 497024526 |
| 41002 | Not captured |

Each observed reset acknowledgment equals the corresponding initial SYN sequence number plus one.

For example:

    Initial SYN sequence: 2680971006

    Expected acknowledgment: 2680971007

A SYN consumes one position in TCP sequence space even when it contains no application payload.

### Reset Payload Observation

Each of the five captured RST/ACK packets contains six bytes of TCP payload.

These payload bytes are not classified as valid DNS application-layer answers.

No successful TCP handshake or established DNS-over-TCP session was observed.

### Important Reset Attribution Limitation

The apparent source IPv4 address of a reset packet does not independently establish which device generated it.

A reset could originate from an endpoint or an intermediary capable of rejecting the connection.

The available evidence does not independently identify the reset-generating device.

### Transport-Layer Conclusion

The TCP resets demonstrate that some connection attempts received explicit transport-layer responses.

They do not establish successful DNS communication.

Therefore:

    TCP responses observed: 5

    DNS responses observed: 0

These findings are compatible and must not be treated as contradictory.

---

## 12. Successful DNS Capture Analysis

After restoring the working DNS configuration, the second capture showed successful DNS communication.

### Verified Communication Endpoints

| Parameter | Value |
|---|---|
| Client | Ubuntu-Server02 |
| Client IPv4 Address | 10.0.2.15 |
| Working Resolver | 8.8.8.8 |
| Transport Protocol | UDP |
| Resolver Port | 53 |
| Queried Domain | example.com |
| Captured Packets | 4 |

### Complete Packet Sequence

| Frame | Direction | DNS Message |
|---|---|---|
| 1 | Client to Resolver | A Query |
| 2 | Client to Resolver | AAAA Query |
| 3 | Resolver to Client | A Response |
| 4 | Resolver to Client | AAAA Response |

### Verified Transaction Identifiers

| Frame | Transaction ID | Type |
|---|---|---|
| 1 | 0xbcca | A Query |
| 2 | 0x9504 | AAAA Query |
| 3 | 0xbcca | A Response |
| 4 | 0x9504 | AAAA Response |

### Verified UDP Port Correlation

| Frame | Source Port | Destination Port |
|---|---|---|
| 1 | 49903 | 53 |
| 2 | 60380 | 53 |
| 3 | 53 | 49903 |
| 4 | 53 | 60380 |

### Communication Flow

```text
Server02                  DNS Resolver
10.0.2.15                 8.8.8.8

    A query ------------------->

    AAAA query ---------------->

        <------------- A response

        <---------- AAAA response
```

The transaction identifiers, record types, endpoint addresses, and UDP ports establish the corresponding query-response relationships.

### Successful Communication Findings

- Both DNS queries were transmitted.
- Both corresponding responses were received.
- Both responses reported NOERROR.
- Each response contained two answer records.
- The returned records included IPv4 and IPv6 addresses.
- No TCP connection establishment was required in the supplied successful capture.

---

## 13. Verified DNS Answer Records

### A Record Response

Frame 3 contains two IPv4 address answers for example.com.

| Record Type | Returned Address | DNS TTL |
|---|---|---|
| A | 172.66.147.243 | 63 seconds |
| A | 104.20.23.154 | 63 seconds |

### AAAA Record Response

Frame 4 contains two IPv6 address answers for example.com.

| Record Type | Returned Address | DNS TTL |
|---|---|---|
| AAAA | 2606:4700:10::ac42:93f3 | 300 seconds |
| AAAA | 2606:4700:10::6814:179a | 300 seconds |

### DNS Record Type Comparison

| Record Type | Numeric Value | Purpose |
|---|---|---|
| A | 1 | Return an IPv4 address |
| AAAA | 28 | Return an IPv6 address |

### DNS TTL

TTL stands for Time to Live.

For DNS resource records, TTL indicates how long the record may be cached before it should be refreshed, subject to applicable resolver behavior.

DNS TTL is different from the IPv4 packet TTL field.

| TTL Type | Purpose |
|---|---|
| DNS Record TTL | Controls resource record cache lifetime |
| IPv4 Packet TTL | Limits packet forwarding lifetime |

The returned addresses and TTL values are historical observations from the supplied capture.

They should not be interpreted as guaranteed current DNS records or original authoritative TTL settings.

### IPv6 Connectivity Limitation

Both A and AAAA query-response exchanges in the successful capture were transported over IPv4 using UDP.

Receiving an AAAA response does not independently establish IPv6 network connectivity.

IPv6 reachability to the returned addresses would require separate testing.

No such external IPv6 connectivity test is attributed to this ticket.

---

## 14. DNS Header Analysis

DNS headers contain information used to identify transactions, distinguish queries from responses, and describe message contents.

### Standard DNS Header Fields

| Field | Meaning |
|---|---|
| Transaction ID | Helps correlate queries and responses |
| QR | Query or Response |
| Opcode | DNS Operation Code |
| AA | Authoritative Answer |
| TC | Truncated Message |
| RD | Recursion Desired |
| RA | Recursion Available |
| RCODE | Response Code |
| QDCOUNT | Question Count |
| ANCOUNT | Answer Count |
| NSCOUNT | Authority Record Count |
| ARCOUNT | Additional Record Count |

### Verified Successful Query Headers

Frames 1 and 2 contain:

| Field | Value |
|---|---|
| Header Flags | 0x0100 |
| QR | 0 |
| Opcode | 0 |
| RD | 1 |
| Question Count | 1 |
| Answer Count | 0 |
| Authority Count | 0 |
| Additional Count | 1 |

The additional record is an EDNS OPT pseudo-record.

### Verified Successful Response Headers

Frames 3 and 4 contain:

| Field | Value |
|---|---|
| Header Flags | 0x8180 |
| QR | 1 |
| Opcode | 0 |
| AA | 0 |
| TC | 0 |
| RD | 1 |
| RA | 1 |
| RCODE | 0 — NOERROR |
| Question Count | 1 |
| Answer Count | 2 |
| Authority Count | 0 |
| Additional Count | 1 |

### Recursion Desired

The RD flag indicates that the client requests recursive DNS resolution.

### Recursion Available

The RA flag indicates that the responding resolver supports recursion.

It does not independently establish whether the resolver contacted authoritative servers or answered from its cache.

### Authoritative Answer

The AA flag is not set in either successful response.

The responses are not identified as authoritative answers.

### Truncation

The TC flag is not set in either successful response.

The supplied responses were not marked as truncated.

### Response Code

Both successful responses contain response code 0, corresponding to NOERROR.

The two answer records in each response establish that the requested address records were returned.

NOERROR alone does not always guarantee that a response contains answer records.

---

## 15. DNS Response Codes and Failure Interpretation

### Common DNS Response Codes

| Code | Name | Meaning |
|---|---|---|
| 0 | NOERROR | No DNS protocol error |
| 1 | FORMERR | Format Error |
| 2 | SERVFAIL | Server Failure |
| 3 | NXDOMAIN | Nonexistent Domain |
| 4 | NOTIMP | Not Implemented |
| 5 | REFUSED | Query Refused |

### Observed Failure Condition

The failed capture contains no DNS response messages.

Therefore, no DNS response code was received in the captured DNS exchanges.

The failure must not be classified as NXDOMAIN, SERVFAIL, or REFUSED based on the available packets.

### Observed Successful Condition

Both successful DNS responses contain:

    RCODE: 0 — NOERROR

Each response also contains two address answer records.

### Diagnostic Distinction

| Condition | Interpretation |
|---|---|
| No DNS response | No application-layer response observed |
| NXDOMAIN | DNS response indicates nonexistent domain |
| SERVFAIL | DNS response indicates server processing failure |
| REFUSED | DNS response indicates query refusal |
| TCP RST | Transport-layer rejection or reset |
| NOERROR with answers | Successful DNS response containing answers |

A TCP reset is not equivalent to the DNS REFUSED response code.

The two events occur at different protocol layers.

---

## 16. EDNS Analysis

EDNS stands for Extension Mechanisms for DNS.

EDNS extends traditional DNS functionality through the use of an OPT pseudo-resource record.

### Verified EDNS Presence

| Capture | Message | OPT Record |
|---|---|---|
| Failure | UDP DNS Queries | Not present |
| Success | DNS Queries | Present |
| Success | DNS Responses | Present |

### Advertised UDP Payload Sizes

| Message | Advertised Size |
|---|---|
| Successful A Query | 1,472 bytes |
| Successful AAAA Query | 1,472 bytes |
| Successful A Response | 512 bytes |
| Successful AAAA Response | 512 bytes |

### Verified EDNS Characteristics

The successful capture contains OPT records with:

- EDNS version 0.
- No extended response error indicated.
- No additional EDNS option data.
- The DNSSEC OK flag not set.

### Interpretation

The advertised UDP payload size describes the DNS message-handling capability represented by the OPT record.

It is not the actual size of the captured DNS message.

The presence of an OPT record does not independently establish DNSSEC validation or encrypted DNS communication.

### Evidence Limitation

The failed queries contain no OPT records, while the successful queries and responses contain OPT records.

This is a verified packet-level difference.

The capture does not independently establish that EDNS configuration caused the original DNS resolution failure.

The documented root cause remains the incorrect resolver configuration.

---

## 17. Capture Timing Analysis

### Failure Capture Duration

The interval between the first and last captured packets was:

    77.526442 seconds

This duration includes both UDP DNS queries and TCP connection attempts.

It is not exclusively the duration of a single DNS lookup.

### Successful Capture Timing

| Frame | Relative Time |
|---|---|
| 1 — A Query | 0.000000 s |
| 2 — AAAA Query | 0.000050 s |
| 3 — A Response | 0.083857 s |
| 4 — AAAA Response | 0.083857 s |

### Verified Query-Response Intervals

| Transaction | Observed Interval |
|---|---|
| A Query to A Response | 83.857 ms |
| AAAA Query to AAAA Response | 83.807 ms |

### Successful Capture Duration

    0.083857 seconds

    83.857 milliseconds

Both successful response packets have the same recorded timestamp at the capture's available precision.

This does not establish that both responses were generated at precisely the same physical instant.

### Timing Limitations

These measurements represent observed packet intervals at the capture point.

They do not independently establish:

- Complete application lookup duration.
- Isolated network latency.
- Isolated DNS resolver processing time.
- Internal resolver retry configuration.
- Long-term DNS service performance.
- Production DNS availability.

The exact measurements were established during subsequent portfolio verification.

---

## 18. Wireshark Display Filters

The following filters provide reusable diagnostic references for analyzing the supplied DNS captures.

Unless explicitly documented in the original source materials, these are supplementary filters rather than filters confirmed to have been executed during the original ticket.

### Display DNS Messages

```wireshark
dns
```

Expected DNS message counts:

| Capture | DNS Messages |
|---|---|
| Failure | 8 |
| Success | 4 |

The failure capture also contains 46 TCP packets that are not displayed as DNS application messages.

---

### Display All Traffic Involving Port 53

```wireshark
udp.port == 53 || tcp.port == 53
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 54 |
| Success | 4 |

This filter includes both UDP and TCP traffic involving the DNS service port.

---

### Display UDP DNS Traffic

```wireshark
udp.port == 53
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 8 |
| Success | 4 |

---

### Display TCP Traffic on Port 53

```wireshark
tcp.port == 53
```

Expected packet counts:

| Capture | Packets |
|---|---|
| Failure | 46 |
| Success | 0 |

---

### Display DNS Queries

```wireshark
dns.flags.response == 0
```

Expected results:

| Capture | Queries |
|---|---|
| Failure | 8 |
| Success | 2 |

---

### Display DNS Responses

```wireshark
dns.flags.response == 1
```

Expected results:

| Capture | Responses |
|---|---|
| Failure | 0 |
| Success | 2 |

The original guided troubleshooting document explicitly records zero matching packets for this filter in the failure capture.

---

### Display A Record Queries

```wireshark
dns.flags.response == 0 && dns.qry.type == 1
```

Expected results:

| Capture | A Queries |
|---|---|
| Failure | 4 |
| Success | 1 |

---

### Display AAAA Record Queries

```wireshark
dns.flags.response == 0 && dns.qry.type == 28
```

Expected results:

| Capture | AAAA Queries |
|---|---|
| Failure | 4 |
| Success | 1 |

---

### Display DNS Messages for example.com

```wireshark
dns.qry.name == "example.com"
```

Isolates decoded DNS messages containing the requested domain name.

---

### Display Successful DNS Responses

```wireshark
dns.flags.response == 1 && dns.flags.rcode == 0
```

Expected results:

| Capture | NOERROR Responses |
|---|---|
| Failure | 0 |
| Success | 2 |

---

### Display Initial TCP SYN Packets

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Expected results:

| Capture | SYN Packets |
|---|---|
| Failure | 41 |
| Success | 0 |

---

### Display TCP Reset Responses

```wireshark
tcp.flags.reset == 1
```

Expected results:

| Capture | Reset Packets |
|---|---|
| Failure | 5 |
| Success | 0 |

---

### Display Traffic Involving the Incorrect Resolver

```wireshark
ip.addr == 203.0.113.53
```

Expected result in the failure capture:

    54 packets

---

### Display Traffic Involving the Working Resolver

```wireshark
ip.addr == 8.8.8.8
```

Expected result in the successful capture:

    4 packets

---

### Isolate the Successful A Transaction

```wireshark
dns.id == 0xbcca
```

Expected result:

    Frames 1 and 3

---

### Isolate the Successful AAAA Transaction

```wireshark
dns.id == 0x9504
```

Expected result:

    Frames 2 and 4

---

### Display TCP Retransmission Analysis

```wireshark
tcp.analysis.retransmission
```

This filter displays packets classified by Wireshark as TCP retransmissions.

The exact displayed count can depend on protocol analysis settings and capture context.

The supplied raw capture establishes repeated SYN packets within six source-port flows.

The Wireshark retransmission classification was not independently rerun during subsequent raw packet verification.

### Display Filter Scope

The expected results above are based on verified packet fields and decoded DNS message contents.

The supplementary display filters were not independently rerun in Wireshark during subsequent portfolio verification.

---

## 19. Failure Versus Successful DNS Communication

### Failure Condition

```text
Server02
10.0.2.15

    UDP DNS A query
    UDP DNS AAAA query
    Repeated UDP queries

    No DNS responses observed
```

Additional TCP communication:

```text
    TCP SYN
    Repeated TCP SYN packets

    Some attempts receive RST/ACK

    No successful TCP handshake
    No established DNS-over-TCP session
```

### Successful Condition

```text
Server02
10.0.2.15

    A query
    AAAA query

    A response
    AAAA response

    DNS resolution successful
```

### Complete Comparison

| Attribute | Failure | Success |
|---|---|---|
| Resolver | 203.0.113.53 | 8.8.8.8 |
| Total Packets | 54 | 4 |
| UDP DNS Queries | 8 | 2 |
| UDP DNS Responses | 0 | 2 |
| TCP SYN Packets | 41 | 0 |
| TCP RST/ACK Packets | 5 | 0 |
| Successful TCP Handshake | None | Not applicable |
| A Answer Records | 0 | 2 |
| AAAA Answer Records | 0 | 2 |
| DNS Response Code | None received | NOERROR |
| EDNS OPT Records | Not present | Present |
| Hostname Resolution | Failed | Successful |

The successful capture demonstrates restored DNS query-response communication after the incorrect resolver configuration was corrected.

---

## 20. Security Considerations

### DNS Availability

DNS is a critical infrastructure service.

Incorrect resolver configuration can prevent hostname-based access even when basic network connectivity remains operational.

Affected services may include:

- Web applications.
- Remote administration.
- Software repositories.
- Authentication infrastructure.
- Monitoring platforms.
- Internal and external application services.

These are general examples of potential operational impact.

The documented ticket establishes a controlled hostname-resolution failure, not an outage affecting all listed services.

### DNS Confidentiality

Conventional unencrypted DNS exposes information such as:

- Queried domain names.
- Requested record types.
- Resolver addresses.
- Transaction identifiers.
- Returned address records.

The supplied captures contain conventional DNS messages rather than encrypted DNS-over-HTTPS or DNS-over-TLS exchanges.

No unauthorized interception or compromise is established by the controlled exercise.

### DNS Integrity

Incorrect or unauthorized resolver configuration can create security risks.

Potential risks in other environments include:

- Redirected DNS communication.
- Incorrect hostname resolution.
- Unauthorized resolver use.
- Manipulated DNS answers.

This ticket establishes an incorrect resolver configuration.

It does not establish DNS poisoning, DNS hijacking, malicious redirection, or an attacker-controlled resolver.

### Evidence Preservation

Both original supplied PCAPs were preserved without modification.

Their corresponding copies in the corrected master archive remain byte-identical.

Technical evidence verification and public publication suitability are separate considerations.

Final publication should follow the portfolio's evidence confidentiality review.

---

## 21. Key Technical Terminology

| Term | Full Meaning |
|---|---|
| DNS | Domain Name System |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| IPv6 | Internet Protocol Version 6 |
| ICMP | Internet Control Message Protocol |
| UDP | User Datagram Protocol |
| TCP | Transmission Control Protocol |
| NAT | Network Address Translation |
| TTL | Time to Live |
| EDNS | Extension Mechanisms for DNS |
| OPT | DNS Option Pseudo-Record |
| QR | Query/Response |
| RD | Recursion Desired |
| RA | Recursion Available |
| RCODE | Response Code |
| SYN | Synchronize |
| ACK | Acknowledgment |
| RST | Reset |
| PCAP | Packet Capture |
| NOC | Network Operations Center |

### DNS

DNS is a distributed naming system that allows applications to obtain information associated with domain names.

A common use is resolving hostnames to IPv4 and IPv6 addresses.

### DNS Resolver

A resolver processes DNS requests and obtains the information needed to answer them.

A recursive resolver may answer from its cache or obtain information from other DNS servers.

### systemd-resolved

A Linux system service that provides DNS resolution and related name-resolution functionality.

### resolvectl

A command-line utility used to inspect and manage systemd-resolved functionality.

It was used during this ticket to identify the incorrect resolver configuration and restore the working runtime settings.

### A Record

A DNS resource record containing an IPv4 address.

### AAAA Record

A DNS resource record containing an IPv6 address.

### UDP

A connectionless transport protocol commonly used for DNS queries and responses.

UDP does not establish a TCP-style three-way handshake.

### TCP

A connection-oriented transport protocol that provides reliable byte-stream communication.

DNS can use TCP as well as UDP.

### DNS Cache

Stored DNS information that can be reused for subsequent lookups.

Flushing the local cache helps ensure that subsequent verification is not satisfied exclusively by previously cached local results.

### NAT

Network Address Translation allows traffic to be translated between network addressing contexts.

Server02 used its VirtualBox NAT interface for the DNS communication examined in this ticket.

### tcpdump

A command-line network packet capture and analysis utility.

It was used to capture DNS-related traffic on Server02.

### Wireshark

A graphical network protocol analyzer.

It was used to inspect DNS queries, missing responses, and successful query-response exchanges.

---

## 22. Key Troubleshooting Findings

- Successful IP connectivity does not independently establish successful DNS resolution.
- Testing an IP address directly helps isolate name-resolution dependencies.
- A hostname-resolution error does not independently establish that the destination host is unreachable.
- Active resolver configuration should be inspected during DNS troubleshooting.
- Routing should be verified before attributing missing DNS responses to the resolver.
- Packet capture helps determine whether DNS queries are transmitted and responses are received.
- Repeated DNS queries can indicate unsuccessful resolution attempts.
- An unanswered DNS query is different from a returned DNS error response.
- TCP resets are not DNS application-layer responses.
- Conventional DNS can use both UDP and TCP port 53.
- A Wireshark display filter does not represent the complete underlying capture.
- Repeated TCP SYN packets do not necessarily represent separate connections.
- DNS transaction identifiers should be correlated with endpoints, ports, and record types.
- A records return IPv4 addresses.
- AAAA records return IPv6 addresses.
- A and AAAA queries can both travel over IPv4.
- Successful AAAA resolution does not independently establish IPv6 connectivity.
- DNS record TTL differs from IPv4 packet TTL.
- EDNS advertised payload size differs from actual DNS message size.
- Restoring resolver configuration and flushing local DNS caches serve different purposes.
- Successful query-response exchanges provide packet-level verification of restored DNS communication.
- Original evidence should be preserved without unsupported modifications.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 23. Recommended Troubleshooting Methodology

The following methodology provides a reusable approach for investigating DNS resolution failures.

It is a supplementary diagnostic reference rather than a claim that every listed command was executed during the original guided ticket.

### Step 1 — Verify Endpoint Configuration

```bash
ip addr show
```

Confirm the relevant IP addresses and subnet configuration.

### Step 2 — Verify Interface State

```bash
ip link show
```

Confirm that the relevant network interfaces are operational.

### Step 3 — Verify Basic IP Connectivity

```bash
ping -c 2 10.0.2.2
```

Test local gateway reachability without relying on DNS.

### Step 4 — Test Hostname Resolution

```bash
resolvectl query example.com
```

Determine whether the system can resolve the requested hostname.

### Step 5 — Inspect Active DNS Configuration

```bash
resolvectl status
```

Identify the active resolver configuration and affected interface.

### Step 6 — Verify Routing

```bash
ip route show
```

Inspect the routing table.

```bash
ip route get 8.8.8.8
```

Inspect the selected path toward the intended resolver.

### Step 7 — Capture DNS Traffic

```bash
sudo tcpdump -nni enp0s3 'port 53'
```

Determine whether DNS-related traffic is transmitted and whether responses return.

### Step 8 — Analyze Packet Behavior

Inspect:

- DNS queries.
- DNS responses.
- Transaction identifiers.
- Record types.
- Response codes.
- TCP connection attempts.
- TCP reset responses.
- Repeated query behavior.

### Step 9 — Correct the Identified Configuration

Apply an authorized correction appropriate to the underlying cause.

For the runtime resolver override documented in this ticket:

```bash
sudo resolvectl revert enp0s3
```

This command should not be treated as a universal fix for every DNS problem.

### Step 10 — Clear Local DNS Caches When Appropriate

```bash
sudo resolvectl flush-caches
```

Reduce reliance on previously cached local results during verification.

### Step 11 — Verify DNS Record Resolution

```bash
resolvectl query -t A example.com
```

```bash
resolvectl query -t AAAA example.com
```

Verify the requested address record types.

### Step 12 — Correlate Verification Evidence

Confirm that the restored resolver configuration and successful packet exchanges support the documented resolution.

### Step 13 — Document the Ticket

Record:

- Initial symptoms.
- Diagnostic commands.
- Observed results.
- Identified root cause.
- Corrective changes.
- Verification results.
- Supporting packet evidence.
- Remaining limitations.

---

## 24. Technical Interview Review

### How Would You Explain This Ticket During an Interview?

I investigated a DNS resolution failure affecting an Ubuntu Server virtual machine.

The server could successfully communicate with its NAT gateway using an IP address, but attempts to resolve example.com resulted in a temporary failure in name resolution.

I verified basic IP connectivity first to distinguish a DNS problem from a general network outage.

I then inspected the active resolver configuration using resolvectl status and identified 203.0.113.53 as the incorrectly configured DNS resolver.

After confirming that routing was operational, I captured DNS-related traffic on the NAT interface using tcpdump and analyzed the capture in Wireshark.

Wireshark showed repeated A and AAAA queries without corresponding DNS responses.

I restored the normal runtime resolver configuration using resolvectl revert and cleared the local DNS caches using resolvectl flush-caches.

A subsequent DNS lookup succeeded.

The successful capture showed corresponding A and AAAA queries and responses from 8.8.8.8.

Subsequent portfolio verification established that the failed capture contained 54 packets, including eight UDP DNS queries, 41 TCP SYN packets, and five TCP reset responses.

The TCP resets were transport-layer responses rather than DNS answers.

The successful capture contained four packets and returned two IPv4 and two IPv6 address records.

The most important lesson was that successful IP connectivity does not prove DNS is working, and that packet analysis should distinguish transport-layer behavior from application-layer responses.

---

### Why Did You Ping the NAT Gateway First?

I wanted to establish basic IPv4 connectivity without depending on DNS resolution.

The successful gateway test helped narrow the investigation toward hostname resolution.

It did not independently establish complete external network connectivity.

### Why Did You Ping example.com?

The hostname-based test required DNS resolution.

The temporary failure in name resolution indicated that the system could not obtain the address needed to attempt the communication.

### Why Did You Use resolvectl status?

I needed to inspect the active DNS resolver configuration.

The command identified 203.0.113.53 as the incorrectly configured resolver.

### What Was Wrong With 203.0.113.53?

The address belongs to TEST-NET-3, a network reserved for documentation and examples.

It was inappropriate for the intended external DNS resolution in this controlled lab.

### Why Did You Verify Routing?

An incorrect route can also prevent DNS communication.

Checking routing helped distinguish the resolver configuration problem from a general network-path failure.

### Why Did You Capture Traffic on enp0s3?

It was Server02's NAT interface associated with external DNS communication.

Capturing on that interface allowed the DNS queries directed toward the configured resolver to be examined.

### Why Did You Use tcpdump and Wireshark?

tcpdump provided packet capture capability directly on the Linux server.

Wireshark provided protocol analysis, display filtering, and detailed inspection of DNS messages and TCP behavior.

### What Was the Root Cause?

The server was configured to use an incorrect DNS resolver.

DNS queries sent toward that resolver did not receive corresponding DNS application-layer responses.

### Does an Unanswered DNS Query Always Mean the Resolver Is Misconfigured?

No.

Unanswered queries can also result from filtering, packet loss, routing problems, or resolver unavailability.

I correlated the packet behavior with the active resolver configuration and successful recovery after correcting that configuration.

### Why Did Wireshark Display Eight DNS Packets When the Capture Contained 54?

The DNS display filter showed the eight UDP DNS queries.

The remaining 46 packets consisted of TCP connection attempts and reset responses.

Display filters change the visible packet subset rather than the contents of the underlying capture.

### How Many TCP Connection Attempts Were Observed?

The failure capture contained 41 SYN packets across six distinct client source-port flows.

The repeated SYN packets should not be interpreted as 41 separate connections.

### Were There Any Responses in the Failure Capture?

There were five TCP RST/ACK responses.

However, there were no DNS application-layer responses.

The distinction is important because TCP resets do not provide DNS answers.

### Does a TCP Reset Prove That the DNS Server Generated It?

No.

The apparent source IP address does not independently identify the device that generated the reset.

An endpoint or intermediary may generate a rejection response.

### Why Does DNS Use Both TCP and UDP?

UDP is commonly used for conventional DNS queries and responses.

TCP supports reliable stream-based DNS communication and may be used for larger responses, retries, zone transfers, and other protocol requirements.

The specific reason for the TCP attempts in this failure capture was not independently established.

### Was TCP Used Because a UDP DNS Response Was Truncated?

That was not established.

No truncated UDP DNS response was present in the failure capture.

I would not attribute the TCP attempts specifically to UDP truncation without supporting evidence.

### Why Did You Use resolvectl revert?

The command removed the applicable runtime resolver overrides associated with enp0s3.

This allowed the interface to return to its normal working resolver configuration.

### Did You Manually Configure 8.8.8.8?

The documented repair restored the normal resolver configuration using resolvectl revert.

The successful capture established that subsequent DNS communication used 8.8.8.8.

A manual configuration of that address during the repair was not documented.

### Why Did You Flush the DNS Cache?

I wanted subsequent verification to obtain DNS information without relying exclusively on previously cached local results.

Flushing the cache was a separate step from correcting the resolver configuration.

### What Is the Difference Between A and AAAA Records?

An A record returns an IPv4 address.

An AAAA record returns an IPv6 address.

### Does a Successful AAAA Response Prove IPv6 Connectivity?

No.

An AAAA query can be transported over IPv4.

The successful capture used IPv4 and UDP for both record types.

IPv6 reachability would require separate verification.

### What Is a DNS Transaction ID?

It is a DNS header field used to help associate a response with its corresponding query.

It should be interpreted together with the communication endpoints, ports, requested record type, and transaction context.

### What Does NOERROR Mean?

NOERROR is DNS response code 0.

It indicates that no DNS protocol error was reported.

In this capture, both successful responses also contained two answer records.

### What Is the Difference Between NXDOMAIN and No DNS Response?

NXDOMAIN is an explicit DNS response indicating that the requested domain name does not exist.

No DNS response means that no application-layer response was observed.

The failed capture did not establish an NXDOMAIN response.

### What Is DNS TTL?

DNS Time to Live indicates how long a resource record may be cached before it should be refreshed.

It differs from the TTL field in an IPv4 packet header.

### What Is EDNS?

EDNS extends traditional DNS functionality through an OPT pseudo-record.

Among other capabilities, it allows DNS messages to advertise supported UDP payload sizes.

### Did EDNS Cause the Failure?

That was not established.

The failed queries lacked OPT records, while the successful messages contained them.

The documented root cause remained the incorrect resolver configuration.

### How Did You Verify That the Resolution Worked?

I confirmed successful hostname resolution and analyzed the second packet capture.

The capture contained corresponding A and AAAA query-response pairs from the working resolver.

Both responses reported NOERROR and returned address records.

### How Long Did the Successful Capture Last?

The observed interval between the first and last captured packets was 83.857 milliseconds.

This represents capture timing rather than isolated network latency or complete application execution time.

### Why Is This Ticket Relevant to NOC Work?

DNS failures can affect many services even when the underlying network remains operational.

This ticket demonstrates how to distinguish basic connectivity, routing, resolver configuration, transport-layer behavior, and DNS application communication.

### Why Is This Ticket Relevant to Technical Support?

It demonstrates structured troubleshooting, appropriate command selection, configuration inspection, root-cause isolation, and evidence-based verification.

### Why Is This Ticket Relevant to Security Operations?

Incorrect resolver configuration can affect availability and potentially create confidentiality or integrity risks.

This ticket demonstrates DNS traffic analysis, configuration verification, and the importance of avoiding unsupported security conclusions.

---

## 25. Skills Demonstrated

### Network Troubleshooting

- IPv4 connectivity verification.
- Gateway reachability testing.
- Routing verification.
- Hostname-resolution troubleshooting.
- Network versus application-layer isolation.
- UDP and TCP communication analysis.
- DNS service availability troubleshooting.

### Linux Administration

- systemd-resolved configuration inspection.
- resolvectl status interpretation.
- Runtime resolver configuration restoration.
- Local DNS cache management.
- Network interface identification.
- Linux packet capture.

### DNS Protocol Analysis

- A and AAAA record identification.
- DNS query and response analysis.
- DNS response-code interpretation.
- Repeated query recognition.
- DNS transaction correlation.
- DNS resolver communication verification.

### Packet Analysis

- tcpdump packet capture.
- Wireshark display filtering.
- UDP DNS message inspection.
- TCP SYN analysis.
- TCP reset interpretation.
- Packet-level verification of DNS recovery.

### Subsequent Portfolio Evidence Verification

- Direct raw PCAP inspection.
- Complete packet-count reconciliation.
- UDP and TCP protocol distribution analysis.
- TCP source-port flow analysis.
- TCP sequence and acknowledgment verification.
- DNS transaction identifier verification.
- DNS answer record verification.
- DNS TTL verification.
- EDNS OPT record inspection.
- Capture timing verification.
- Original packet capture preservation.

These subsequent evidence-verification activities are distinguished from the original guided troubleshooting exercise.

### IT Operations and Security

- Evidence-based root-cause analysis.
- Configuration troubleshooting.
- DNS availability analysis.
- Controlled corrective changes.
- Post-resolution verification.
- Structured troubleshooting ticket documentation.
- Evidence confidentiality and integrity awareness.

---

## 26. Portfolio Evidence

The original guided portfolio evidence document contains two numbered screenshots associated with this ticket.

### Screenshot #3 — DNS Query Failure Analysis

This exhibit shows:

- Server02 using source IPv4 address 10.0.2.15.
- DNS queries directed toward 203.0.113.53.
- Repeated A and AAAA queries for example.com.
- No corresponding DNS responses in the displayed interval.

### Corrected Evidence Attribution

The DNS display filter shows eight UDP DNS queries.

The complete raw capture contains:

| Packet Category | Count |
|---|---|
| UDP DNS Queries | 8 |
| TCP SYN Packets | 41 |
| TCP RST/ACK Packets | 5 |
| Total Packets | 54 |

The screenshot does not display the complete TCP packet sequence.

The TCP resets are not DNS answers.

The screenshot and raw capture together support the documented unsuccessful DNS communication.

### Screenshot #4 — Successful DNS Resolution Verification

This exhibit shows:

- DNS communication with 8.8.8.8.
- Successful A and AAAA query-response pairs.
- Valid IPv4 address answers.
- No DNS protocol error in the selected A response.

Subsequent raw PCAP verification also establishes:

- Both returned IPv6 address records.
- All four returned address record TTL values.
- The DNS transaction identifiers.
- The UDP source and destination ports.
- EDNS OPT record characteristics.
- Exact observed query-response intervals.

### Raw Evidence Files

    Scenario_02_DNS_Resolution_Failure(1).pcap

    Scenario_02_DNS_Resolution_Success(1).pcap

### Evidence Summary

| Evidence | Supported Observation |
|---|---|
| Guided Incident Documentation | Troubleshooting and resolution sequence |
| Screenshot #3 | Failed DNS query behavior |
| Screenshot #4 | Successful DNS query-response behavior |
| Failure PCAP | Complete 54-packet failure sequence |
| Failure PCAP | Six TCP source-port flows |
| Failure PCAP | Five TCP reset responses |
| Success PCAP | Four-packet DNS exchange |
| Success PCAP | Two IPv4 address answers |
| Success PCAP | Two IPv6 address answers |

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Documentation | Reviewed |
| Repository Markdown | Reviewed and reconciled |
| Screenshot #3 | Previously visually reviewed |
| Screenshot #4 | Previously visually reviewed |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Total Packet Records | 58 — verified |
| Final Repository Evidence Placement | Pending verification |

The original supplied PCAPs remain available within the corrected master archive.

No unverified GitHub evidence download path is provided.

---

## 27. Source Documentation

This ticket is supported by the following corrected Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

### Raw Evidence Sources

- `Scenario_02_DNS_Resolution_Failure(1).pcap`
- `Scenario_02_DNS_Resolution_Success(1).pcap`

### Guided Incident Documentation

The guided incident document establishes:

- The reported hostname-resolution failure.
- Successful NAT gateway connectivity.
- The hostname-based ping failure.
- The incorrect resolver identified by resolvectl.
- Operational routing.
- DNS traffic capture on enp0s3.
- Repeated A and AAAA queries.
- No corresponding DNS responses.
- Restoration of normal runtime resolver settings.
- Local DNS cache flushing.
- Successful subsequent DNS resolution.
- Successful A and AAAA query-response exchanges.
- The returned IPv4 address answers.

### Guided Portfolio Evidence Documentation

The portfolio evidence document establishes:

- Screenshot #3 — DNS Query Failure Analysis.
- Screenshot #4 — Successful DNS Resolution Verification.
- The working resolver address of 8.8.8.8.
- The distinction between the filtered DNS view and complete failure capture.
- The distinction between TCP reset responses and DNS answers.

### Subsequent Raw PCAP Verification

The supplied captures independently establish:

- The complete 54-packet failure sequence.
- The complete four-packet successful sequence.
- UDP and TCP protocol distribution.
- TCP source-port flows.
- Raw TCP sequence and acknowledgment values.
- DNS transaction identifiers.
- DNS transport ports.
- DNS header fields.
- Both IPv4 answer records.
- Both IPv6 answer records.
- DNS record TTL values.
- EDNS OPT record characteristics.
- Capture durations.
- Query-response intervals.

General protocol explanations, supplementary diagnostic commands, additional display filters, and interview preparation material are distinguished from explicitly documented troubleshooting actions.

---

## 28. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-004 — DNS A and AAAA Records](../foundational-exercises/FND-004-dns-a-aaaa-records.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [Linux and Wireshark Troubleshooting](../README.md)

### Relationship to FND-004

FND-004 demonstrates foundational DNS query-response analysis involving A and AAAA records.

INC-002 applies those concepts to a guided troubleshooting ticket involving an incorrect resolver configuration and unsuccessful DNS communication.

The foundational exercise used IPv6 transport for its DNS exchanges.

The successful INC-002 capture used IPv4 transport.

Both exercises demonstrate that the requested DNS record type does not independently determine the network-layer protocol used for the DNS exchange.

### Relationship to INC-001

INC-001 demonstrates TCP connection timeout, explicit connection refusal, and successful transport-layer and application-layer communication.

INC-002 applies related transport-layer concepts while distinguishing TCP connection behavior from DNS application-layer responses.

The foundational exercises and guided troubleshooting tickets remain separately classified.

---

## 29. Scope and Limitations

This ticket represents completed guided troubleshooting within a controlled Linux homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by Original Documentation

- Successful NAT gateway reachability.
- Failed hostname resolution.
- Incorrect active DNS resolver configuration.
- Operational routing.
- DNS traffic capture on enp0s3.
- Repeated DNS query behavior.
- Absence of corresponding DNS responses.
- Restoration of runtime resolver configuration.
- Local DNS cache flushing.
- Successful subsequent hostname resolution.

### Established by Supplied Raw PCAPs

- Fifty-four captured failure packet records.
- Four captured success packet records.
- Eight failed UDP DNS queries.
- Forty-one TCP SYN packets.
- Six TCP source-port flows.
- Five TCP RST/ACK responses.
- No successful TCP handshake in the failure capture.
- No DNS application-layer responses in the failure capture.
- Successful A and AAAA query-response pairs.
- Communication with the working resolver at 8.8.8.8.
- Two returned IPv4 address records.
- Two returned IPv6 address records.
- Verified DNS transaction identifiers.
- Verified DNS header fields.
- Verified DNS record TTL values.
- Verified EDNS OPT record characteristics.
- Verified capture timing.

### Not Independently Established

The available evidence does not independently establish:

- The exact historical routing inspection command.
- The exact commands used to save the supplied PCAPs.
- The exact command used to initiate the successful verification lookup.
- Persistent Netplan or DHCP configuration modifications.
- Manual configuration of 8.8.8.8 during the repair.
- The device that generated the TCP reset packets.
- The exact reason the resolver attempted TCP communication.
- TCP fallback caused by a truncated UDP DNS response.
- The internal DNS resolver retry algorithm.
- EDNS configuration as the underlying cause.
- Isolated network latency.
- Isolated resolver processing time.
- Complete application lookup duration.
- Independent mathematical validation of every packet checksum.
- Successful external IPv6 connectivity.
- DNSSEC validation.
- Encrypted DNS communication.
- DNS poisoning or malicious resolver manipulation.
- Current live resolver configuration.
- Current DNS records for example.com.
- Long-term DNS availability.
- Production DNS service performance.
- Byte-for-byte equivalence with separately retained historical captures.

The supplied PCAPs were directly inspected during subsequent portfolio verification.

The original Wireshark exercise was not repeated.

Supplementary diagnostic commands, protocol explanations, and interview preparation material do not represent additional completed troubleshooting activities.

---

## 30. Final Status

| Category | Status |
|---|---|
| Ticket Status | Completed — Resolution Verified |
| Classification | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Root Cause | Incorrect DNS Resolver Configuration |
| Basic IPv4 Connectivity | Operational |
| Resolver Configuration Restoration | Completed |
| Local DNS Cache Flush | Completed |
| Hostname Resolution | Restored |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Failure Packet Count | 54 — verified |
| Success Packet Count | 4 — verified |
| Failed UDP DNS Queries | 8 — verified |
| Failed TCP SYN Packets | 41 — verified |
| TCP Reset Responses | 5 — verified |
| Failed DNS Responses | 0 — verified |
| Successful DNS Responses | 2 — verified |
| A Record Answers | 2 — verified |
| AAAA Record Answers | 2 — verified |
| Successful DNS Response Code | NOERROR |
| Repository Evidence Publication | Pending final verification |

### Technical Outcome

The incorrect DNS resolver configuration was identified and corrected.

Basic IPv4 connectivity remained operational throughout the documented failure.

Restoring the normal runtime resolver configuration and clearing the local DNS caches resulted in successful hostname resolution.

The supplied failure capture establishes repeated UDP DNS queries, unsuccessful TCP connection attempts, and the absence of DNS application-layer responses.

The supplied successful capture independently confirms successful A and AAAA query-response exchanges, valid returned address records, and NOERROR response codes.

This ticket demonstrates structured, evidence-based troubleshooting across network connectivity, routing, DNS configuration, transport-layer communication, and application-layer verification.

It represents a completed guided homelab troubleshooting ticket rather than an independent or production incident.
