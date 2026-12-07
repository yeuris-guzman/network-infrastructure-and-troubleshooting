# INC-002 — DNS Resolution Failure

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-002 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Affected Device | Ubuntu-Server02 |
| Affected Service | DNS |
| Standard DNS Transport Protocols | UDP and TCP |
| Standard DNS Destination Port | 53 |
| Root Cause | Incorrect DNS Resolver Configuration |
| Tools | Linux, resolvectl, tcpdump, Wireshark |

This guided troubleshooting exercise demonstrates a structured investigation of a DNS resolution failure despite continued basic IPv4 connectivity.

The investigation combines Linux network diagnostics, DNS resolver configuration inspection, packet capture, DNS query and response analysis, corrective configuration changes, and post-resolution verification.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Affected Device | Ubuntu-Server02 |
| NAT IPv4 Address | 10.0.2.15 |
| NAT Network Interface | enp0s3 |
| NAT Default Gateway | 10.0.2.2 |
| Incorrect DNS Resolver | 203.0.113.53 |
| DNS Management | systemd-resolved |
| DNS Diagnostic Utility | resolvectl |
| Test Domain | example.com |
| Standard DNS Destination Port | 53 |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Server02 used its NAT network interface for external network communication.

The incorrect resolver address, 203.0.113.53, belongs to the TEST-NET-3 documentation range, 203.0.113.0/24.

This address range is reserved for documentation and examples rather than ordinary public Internet services.

---

## 1. Reported Issue

Server02 retained basic IPv4 connectivity but was unable to resolve domain names.

Attempts to access example.com resulted in a temporary failure in name resolution despite successful communication with the local NAT gateway.

The troubleshooting objectives were to:

- Verify basic IPv4 connectivity.
- Distinguish hostname resolution failure from a general network connectivity problem.
- Inspect the active DNS resolver configuration.
- Capture and analyze DNS traffic.
- Identify whether DNS queries were receiving responses.
- Determine the underlying cause of the resolution failure.
- Restore the working DNS resolver configuration.
- Clear the local resolver cache.
- Verify successful DNS resolution.
- Confirm restored DNS communication through packet analysis.

---

## 2. Initial Assessment

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Basic IPv4 Connectivity | Operational |
| Local NAT Gateway Reachability | Successful |
| Hostname Resolution | Failed |
| Test Domain | example.com |
| Reported Error | Temporary failure in name resolution |
| Configured DNS Resolver | 203.0.113.53 |
| DNS Responses | None observed in the failed capture |

The difference between successful local IP communication and unsuccessful hostname resolution indicated that the failure required investigation beyond basic network reachability.

Successful communication with the NAT gateway did not independently establish external Internet connectivity or DNS functionality.

---

## 3. Troubleshooting and Investigation

### Step 1 — Basic IPv4 Connectivity Verification

The investigation began by testing communication with the local NAT gateway.

The following command was executed on Server02:

```bash
ping -c 2 10.0.2.2
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ping` | Test IP reachability using ICMP Echo messages |
| `-c 2` | Send two Echo Requests |
| `10.0.2.2` | Specify the NAT gateway as the destination |

### Observed Result

The connectivity test succeeded.

This established that Server02 could communicate with its local NAT gateway.

However, successful gateway communication did not independently establish that external destinations or DNS services were reachable.

---

### Step 2 — Hostname Resolution Testing

The following command was executed on Server02:

```bash
ping -c 2 example.com
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `ping` | Test IP reachability using ICMP Echo messages |
| `-c 2` | Specify two Echo Requests |
| `example.com` | Specify the destination using a hostname |

### Observed Result

```text
Temporary failure in name resolution
```

The failure occurred during hostname resolution.

The command could not obtain the destination address required to initiate the intended ICMP exchange.

### Initial Diagnostic Comparison

| Test | Result |
|---|---|
| `ping -c 2 10.0.2.2` | Successful |
| `ping -c 2 example.com` | Name resolution failure |

The results justified further investigation of the DNS resolver configuration and DNS communication.

---

### Step 3 — DNS Resolver Configuration Inspection

The active DNS configuration was inspected using:

```bash
resolvectl status
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `resolvectl` | Inspect and manage systemd-resolved functionality |
| `status` | Display global and per-interface resolver configuration |

### Observed Result

Server02 was configured to use the following DNS resolver:

```text
203.0.113.53
```

The configured resolver belonged to the TEST-NET-3 documentation address range.

### DNS Configuration Findings

| Parameter | Observed Value |
|---|---|
| Affected Device | Server02 |
| Configured Resolver | 203.0.113.53 |
| Resolver Address Range | 203.0.113.0/24 |
| Address Range Classification | TEST-NET-3 |
| Resolver Behavior | No DNS responses observed |

The incorrect resolver configuration provided a potential explanation for the hostname resolution failure.

Packet analysis was used to establish whether DNS requests were being transmitted and whether corresponding responses were being received.

---

### Step 4 — DNS Packet Capture

After investigating basic IP connectivity and the resolver configuration, DNS traffic was captured on Server02 using tcpdump.

The documented capture interface was:

```text
enp0s3
```

The original guided troubleshooting document confirms tcpdump usage but does not record the exact capture command.

The resulting PCAP was analyzed in Wireshark.

### Documented Communication Endpoints

| Parameter | Observed Value |
|---|---|
| Source Device | Server02 |
| Source IPv4 Address | 10.0.2.15 |
| Destination DNS Resolver | 203.0.113.53 |
| Queried Domain | example.com |
| Observed Query Types | A and AAAA |

### Observed Packet Behavior

Wireshark showed:

- DNS queries originating from Server02.
- A queries for example.com.
- AAAA queries for example.com.
- Queries directed toward 203.0.113.53.
- Repeated DNS query attempts.
- No corresponding DNS responses in the failed capture.

The packet observations established that Server02 was transmitting DNS requests but was not receiving the corresponding DNS responses within the documented capture.

### Conceptual Failure Communication Flow

```text
Server02                         Incorrect DNS Resolver
10.0.2.15                        203.0.113.53

    A query ---------------------->

          No DNS response observed

    AAAA query ------------------->

          No DNS response observed

    Repeated queries ------------->

          No DNS response observed
```

This diagram illustrates the documented failure behavior.

It does not represent exact packet ordering, packet counts, or individual packet timestamps.

---

### Step 5 — DNS Response Filter Verification

The following Wireshark display filter was explicitly applied during the original guided exercise:

```wireshark
dns.flags.response == 1
```

### Documented Result

```text
0 matching packets
```

The filter displayed no packets identified by Wireshark as DNS responses within the failed capture.

### Evidence Interpretation

The filter result supported the observed absence of DNS query-response exchanges.

However, a display filter returning zero packets does not independently establish that:

- No other network traffic was present.
- No transport-layer responses occurred.
- No intermediary generated an error.
- No response occurred outside the capture window.
- Every possible response was successfully captured and decoded.

The result must be interpreted alongside the observed DNS requests, active resolver configuration, and original troubleshooting context.

---

## 4. Root Cause Analysis

### Identified Root Cause

Server02 was configured to use an incorrect and non-responsive DNS resolver:

```text
203.0.113.53
```

Although basic IP connectivity remained operational, DNS queries sent toward the configured resolver did not receive corresponding DNS responses.

This prevented successful hostname resolution.

### Supporting Evidence

- Server02 successfully communicated with the local NAT gateway.
- Hostname-based connectivity testing failed.
- The system reported a temporary failure in name resolution.
- `resolvectl status` identified 203.0.113.53 as the configured DNS resolver.
- Wireshark showed repeated A and AAAA queries for example.com.
- No corresponding DNS responses were observed in the failed capture.
- The DNS response display filter returned zero matching packets.
- Restoring the working resolver configuration resulted in successful DNS resolution.

### Root Cause Classification

| Category | Finding |
|---|---|
| Basic IP Connectivity | Operational |
| DNS Configuration | Incorrect |
| DNS Query Transmission | Observed |
| DNS Response Reception | Not observed in the failed capture |
| Hostname Resolution | Failed |
| Primary Root Cause | Incorrect DNS resolver configuration |

The controlled investigation identified the incorrect resolver configuration as the cause of the documented DNS availability failure.

The absence of DNS responses alone would not independently establish the precise root cause in an unrelated network environment.

---

## 5. Resolution

The normal DNS configuration on Server02's NAT interface was restored.

### Step 1 — Revert Runtime DNS Configuration

The following command was executed on Server02:

```bash
sudo resolvectl revert enp0s3
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `resolvectl` | Manage systemd-resolved configuration |
| `revert` | Revert per-interface runtime resolver settings |
| `enp0s3` | Specify the affected NAT network interface |

The command removed the applicable runtime per-interface resolver configuration overrides.

Server02 returned to its working DNS resolver configuration.

### Configuration Scope

The `resolvectl revert` command operates on per-interface runtime resolver settings.

It does not necessarily rewrite persistent Netplan configuration, DHCP configuration, or other network management configuration files.

The original guided troubleshooting document establishes successful restoration of the working DNS configuration.

It does not establish that persistent network configuration files were modified.

---

### Step 2 — Clear Resolver Cache

The following command was executed:

```bash
sudo resolvectl flush-caches
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `resolvectl` | Manage systemd-resolved functionality |
| `flush-caches` | Clear local resolver caches |

Clearing the local resolver cache reduced the possibility of subsequent verification relying on previously cached DNS results.

The cache flush did not independently correct the incorrect resolver configuration.

The resolver configuration restoration and cache flush served separate purposes within the resolution process.

---

## 6. Post-Resolution Connectivity Testing

After restoring the working DNS configuration and clearing the resolver cache, a new DNS lookup for example.com was performed.

### Observed Result

The DNS lookup completed successfully.

A second packet capture showed successful A and AAAA query-response exchanges.

### Documented Verification Results

| Verification Item | Result |
|---|---|
| Working DNS Configuration Restored | Successful |
| Resolver Cache Cleared | Completed |
| Subsequent DNS Lookup | Successful |
| A Query-Response Exchange | Observed |
| AAAA Query-Response Exchange | Observed |
| IPv4 Address Answers | Returned |
| DNS Resolution | Restored |

The exact command used to initiate the successful verification lookup is not recorded in the original guided troubleshooting document.

The exact working resolver address is also not established by that document.

No unsupported resolver address or verification command is attributed to the original exercise.

---

## 7. Wireshark Packet Analysis

The original guided troubleshooting documentation records two distinct DNS communication conditions.

### Stage 1 — Failed DNS Communication

| Observed Event | Result |
|---|---|
| A Queries | Observed |
| AAAA Queries | Observed |
| Repeated Query Attempts | Observed |
| Corresponding DNS Responses | Not observed |
| DNS Response Filter | Zero matching packets |
| Hostname Resolution | Failed |

The failed capture demonstrated repeated DNS queries directed toward the incorrect resolver without corresponding DNS responses.

---

### Stage 2 — Successful DNS Communication

After the resolver configuration was restored, a second packet capture showed successful query-response exchanges.

### Documented Protocol Progression

| Record Type | Query | Corresponding Response |
|---|---|---|
| A | Observed | Observed |
| AAAA | Observed | Observed |

### Conceptual Successful Communication Flow

```text
Server02                         Working DNS Resolver
10.0.2.15

    A query ---------------------->

        <---------------- A response

    AAAA query ------------------->

        <------------- AAAA response
```

The diagram illustrates the documented successful query-response relationships.

It does not establish exact packet ordering, transport protocol, packet count, or individual response intervals.

The documented exchanges establish that DNS communication was restored following the corrective configuration changes.

---

## 8. DNS Record Type Analysis

The original guided troubleshooting document confirms that both A and AAAA queries were observed.

### DNS Record Types

| Record Type | Numeric Type | Purpose |
|---|---|---|
| A | 1 | Associate a domain name with an IPv4 address |
| AAAA | 28 | Associate a domain name with an IPv6 address |

A and AAAA queries can both be transmitted using IPv4 or IPv6 transport.

The requested DNS record type does not independently determine the network-layer protocol used to communicate with the DNS resolver.

---

### Documented A Record Response

The successful A response returned the following IPv4 addresses for example.com:

| Record Type | Returned IPv4 Address |
|---|---|
| A | 172.66.147.243 |
| A | 104.20.23.154 |

These addresses are historical observations from the original controlled lab exercise.

DNS records may change over time.

The documented addresses should not be interpreted as guaranteed current DNS records for example.com.

---

### Documented AAAA Query-Response Exchange

The original guided troubleshooting document confirms a successful AAAA query-response exchange.

The exact returned IPv6 addresses and individual AAAA answer records are not established by the primary source.

Those values require separate packet evidence verification.

Successful AAAA resolution does not independently establish that Server02 can reach the returned IPv6 destinations.

IPv6 connectivity must be verified separately.

---

## 9. DNS Transaction and Header Interpretation

DNS messages contain header fields used to identify transactions, distinguish queries from responses, and describe message contents.

### Standard DNS Header Fields

| Field | Purpose |
|---|---|
| Transaction ID | Helps associate DNS responses with corresponding queries |
| QR | Identifies a message as a query or response |
| Opcode | Identifies the DNS operation |
| AA | Indicates an authoritative answer |
| TC | Indicates message truncation |
| RD | Indicates recursion desired |
| RA | Indicates recursion available |
| RCODE | Indicates the response status |
| QDCOUNT | Number of entries in the question section |
| ANCOUNT | Number of resource records in the answer section |
| NSCOUNT | Number of resource records in the authority section |
| ARCOUNT | Number of resource records in the additional section |

These fields provide context for analyzing DNS query-response exchanges.

### Transaction Correlation

DNS transaction identifiers help associate requests with corresponding responses.

A reliable transaction analysis should also consider:

- Source and destination addresses.
- Transport protocol.
- Source and destination ports.
- Queried domain name.
- Requested record type.
- Query and response direction.
- Surrounding transaction context.

A transaction identifier alone does not necessarily identify a globally unique DNS exchange.

Identifiers can be reused across different transactions.

### Query and Response Flags

| QR Value | Meaning |
|---|---|
| 0 | DNS query |
| 1 | DNS response |

The original exercise explicitly used the DNS response flag to isolate response messages.

The exact transaction identifiers, complete header flag values, record counts, and transport source ports require original PCAP verification.

These values are not reproduced as independently verified observations.

---

## 10. DNS Transport Protocol Analysis

Traditional DNS communication can use both UDP and TCP port 53.

### UDP-Based DNS

UDP is commonly used for conventional DNS queries and responses.

UDP does not establish a TCP-style connection before transmitting application data.

When a DNS query receives no response, the resolver may retry the query according to its implementation and configuration.

### TCP-Based DNS

DNS can also use TCP port 53.

TCP may be used for reasons including:

- Retrying a DNS exchange after receiving a truncated UDP response.
- Handling DNS exchanges that require TCP transport.
- DNS zone transfers.
- Resolver implementation or configuration requirements.

TCP connection establishment must occur before ordinary DNS application messages can be exchanged over an established TCP connection.

### TCP Connection Behavior

| Observed TCP Pattern | General Interpretation |
|---|---|
| SYN followed by SYN/ACK and ACK | Successful TCP connection establishment |
| SYN followed by repeated SYN attempts | Missing connection-establishment response |
| SYN followed by RST/ACK | Explicit connection rejection |

A TCP reset is a transport-layer response.

It is not a DNS application-layer response.

A reset observed in traffic directed toward a DNS resolver does not independently establish whether the addressed resolver or an intermediary generated the response.

### Historical Supplementary Analysis

The original repository Markdown included detailed supplementary analysis describing unsuccessful TCP/53 connection attempts during the DNS failure condition.

That analysis included TCP SYN packets, repeated connection attempts, reset responses, and sequence and acknowledgment calculations.

These observations extend beyond the packet-specific details established by the original guided troubleshooting document.

The original PCAP must be inspected before confirming:

- Exact TCP packet counts.
- Exact connection-attempt counts.
- TCP retransmission counts.
- Reset packet counts.
- Raw sequence and acknowledgment values.
- Transport source ports.
- Successful or unsuccessful TCP handshakes.
- Presence or absence of TCP-carried DNS messages.
- The origin of observed reset responses.

The standard TCP explanations remain applicable as supplementary troubleshooting references.

---

## 11. TCP Sequence and Acknowledgment Principles

A TCP SYN consumes one sequence number.

For a conventional SYN without application data or an ACK flag, a reset generated in response normally acknowledges the initial sequence number plus one.

### Illustrative Calculation

```text
Initial SYN sequence number: X

SYN consumes one sequence number.

Expected acknowledgment: X + 1
```

This calculation illustrates standard TCP reset-generation behavior under the stated conditions.

It does not establish that every TCP reset uses the same sequence or acknowledgment values.

The exact TCP sequence and acknowledgment numbers recorded in the historical repository analysis require original packet verification.

No independent raw packet validation is claimed for those measurements.

---

## 12. DNS Failure and Response Code Interpretation

An unanswered DNS query differs from a DNS query that receives an explicit error response.

### Common DNS Response Codes

| Response Code | Name | Meaning |
|---|---|---|
| 0 | NOERROR | No DNS protocol error reported |
| 1 | FORMERR | Format error |
| 2 | SERVFAIL | Server failed to process the query successfully |
| 3 | NXDOMAIN | Queried domain name does not exist |
| 4 | NOTIMP | Requested operation is not implemented |
| 5 | REFUSED | Server refuses to perform the requested operation |

A NOERROR response does not necessarily contain the requested address records.

The answer section must also be inspected.

### Failure Interpretation

| Condition | Diagnostic Meaning |
|---|---|
| Repeated DNS queries without responses | Investigate resolver reachability, configuration, filtering, or service availability |
| NXDOMAIN response | The resolver reports that the queried name does not exist |
| SERVFAIL response | The resolver reports a failure processing the query |
| REFUSED response | The resolver declines to perform the requested operation |
| NOERROR with expected address records | Successful resolution of the requested address records |

The original failed capture demonstrated repeated DNS queries without corresponding DNS responses.

It did not establish an explicit DNS error response such as NXDOMAIN or SERVFAIL.

The exact response code and complete DNS flag values in the successful capture require original PCAP verification.

---

## 13. DNS TTL and EDNS Context

### DNS Time to Live

DNS resource records can include a Time to Live (TTL) value.

The TTL specifies how long a resource record may ordinarily remain cached before requiring refresh.

DNS record TTL values differ from the IPv4 packet TTL field.

| TTL Type | Purpose |
|---|---|
| DNS Record TTL | Controls resource record caching lifetime |
| IPv4 Packet TTL | Limits packet forwarding lifetime |

The exact A and AAAA record TTL values recorded in the historical repository analysis require original packet verification.

---

### Extension Mechanisms for DNS

EDNS extends traditional DNS message capabilities.

An EDNS OPT pseudo-record can advertise capabilities such as supported UDP payload size.

The advertised UDP payload size describes message-handling capability rather than the actual size of an individual captured DNS message.

The OPT pseudo-record is not an ordinary A or AAAA resource record.

Its presence does not independently establish that DNS communication is encrypted or authenticated.

The exact EDNS observations and advertised payload sizes in the historical repository analysis require original PCAP verification.

---

## 14. Packet Timing and Capture Scope

Packet timestamps can be used to measure observed intervals between DNS queries, retries, and corresponding responses.

### Common DNS Timing Measurements

| Measurement | Purpose |
|---|---|
| Query-to-Response Interval | Measure the observed interval between a query and its response |
| Query Retry Interval | Measure the interval between repeated query attempts |
| Capture Duration | Measure the interval between the first and last captured packets |
| TCP Connection Establishment Interval | Measure the observed progression of TCP connection establishment |

These measurements depend on the capture location, timestamp resolution, packet correlation, and available capture context.

They do not independently establish:

- One-way network latency.
- Isolated DNS server processing time.
- Complete application execution time.
- Overall DNS performance across different capture conditions.

The original repository Markdown included exact packet counts, capture durations, retry intervals, and successful DNS response measurements.

Those values require inspection of the original PCAP files.

No exact packet timing, frame length, or packet count is presented as independently verified in this ticket.

---

## 15. Failure and Success Comparison

| Characteristic | Failed DNS Communication | Successful DNS Communication |
|---|---|---|
| Affected Device | Server02 | Server02 |
| Client IPv4 Address | 10.0.2.15 | 10.0.2.15 |
| Resolver Configuration | Incorrect | Working configuration restored |
| Incorrect Resolver Address | 203.0.113.53 | No longer the documented active incorrect resolver |
| A Queries | Observed | Observed |
| AAAA Queries | Observed | Observed |
| Repeated DNS Queries | Observed | Exact retry behavior not established |
| Corresponding DNS Responses | Not observed | Observed |
| A Record Answers | Not received in documented failed exchange | Returned |
| AAAA Query-Response Exchange | Unsuccessful | Successful |
| Hostname Resolution | Failed | Successful |

The comparison demonstrates the difference between unanswered DNS queries directed toward an incorrect resolver and successful DNS communication after restoring the working configuration.

Exact packet counts, transport-specific inventories, resolver response intervals, and additional packet measurements require raw PCAP verification.

---

## 16. Wireshark Display Filters

### Documented Executed Filter

The original guided troubleshooting document explicitly records the following filter:

| Display Filter | Purpose |
|---|---|
| `dns.flags.response == 1` | Display decoded DNS response messages |

### Documented Result

The filter returned zero matching packets in the failed capture.

---

### Supplementary DNS Analysis Filters

| Display Filter | Purpose |
|---|---|
| `dns` | Display decoded DNS traffic |
| `dns.flags.response == 0` | Display DNS queries |
| `dns.flags.response == 0 && dns.qry.type == 1` | Display A record queries |
| `dns.flags.response == 0 && dns.qry.type == 28` | Display AAAA record queries |
| `dns.qry.name == "example.com"` | Display DNS messages containing the specified query name |
| `udp.port == 53` | Display UDP traffic involving port 53 |
| `tcp.port == 53` | Display TCP traffic involving port 53 |
| `tcp.port == 53 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display TCP/53 SYN packets without ACK |
| `tcp.port == 53 && tcp.flags.reset == 1` | Display TCP/53 reset packets |
| `tcp.port == 53 && tcp.analysis.retransmission` | Display TCP/53 packets classified as retransmissions |
| `ip.addr == 203.0.113.53` | Display traffic involving the documented incorrect resolver |
| `dns.flags.response == 1 && dns.flags.rcode == 0` | Display DNS responses reporting NOERROR |
| `dns.flags.response == 1 && dns.flags.rcode != 0` | Display DNS responses reporting nonzero response codes |
| `dns && ip.addr == 10.0.2.15` | Display decoded DNS traffic involving Server02 |
| `dns.qry.name == "example.com" && dns.qry.type == 1` | Display DNS messages associated with A questions for example.com |
| `dns.qry.name == "example.com" && dns.qry.type == 28` | Display DNS messages associated with AAAA questions for example.com |

These sixteen supplementary filters provide reusable DNS and transport-layer analysis references.

Together with the explicitly documented response filter, this section contains seventeen display filters.

The supplementary filters are not presented as additional filters confirmed to have been executed during the original guided exercise.

Wireshark-generated TCP analysis fields depend on protocol dissection and available capture context.

The retransmission classification is not an actual TCP header flag.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## 17. Supplementary Linux Diagnostic Commands

The following commands provide additional diagnostic options for similar DNS resolution incidents.

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show enp0s3` | Verify IP addressing on the affected interface |
| `ip route show` | Inspect the routing table |
| `ip route get 203.0.113.53` | Inspect the selected route toward the documented incorrect resolver |
| `resolvectl status` | Inspect active DNS resolver configuration |
| `resolvectl query --type=A example.com` | Request A record resolution |
| `resolvectl query --type=AAAA example.com` | Request AAAA record resolution |
| `resolvectl statistics` | Inspect resolver statistics |
| `sudo tcpdump -i enp0s3 -nn 'udp port 53 or tcp port 53'` | Capture conventional UDP and TCP DNS traffic |

These eight commands provide complementary host-level and packet-level diagnostic references.

The `resolvectl status` command was explicitly executed during the original investigation.

The remaining seven commands are supplementary references and are not attributed to the original guided exercise.

A route lookup toward a resolver establishes the selected local routing path.

It does not independently establish that the destination resolver is reachable or operational.

---

## 18. Post-Resolution Verification

| Verification Item | Documented Result |
|---|---|
| Basic IPv4 Connectivity | Operational |
| Local NAT Gateway Reachability | Successful |
| Incorrect DNS Resolver Identification | Confirmed |
| Failed DNS Query Analysis | Completed |
| Absence of Matching DNS Responses in Failed Capture | Documented |
| Runtime DNS Configuration Restoration | Completed |
| Resolver Cache Flush | Completed |
| Subsequent DNS Lookup | Successful |
| A Query-Response Exchange | Verified in source documentation |
| AAAA Query-Response Exchange | Verified in source documentation |
| Returned IPv4 Address Records | Documented |
| DNS Resolution | Restored |

The combined host-level diagnostics and documented packet observations establish that DNS resolution was restored following the corrective configuration changes.

The original guided troubleshooting document confirms the successful technical outcome.

Exact packet-specific measurements, individual IPv6 answer values, and supplementary TCP/53 observations remain subject to original PCAP verification.

---

## 19. Supplementary Security Considerations

### Confidentiality

Traditional DNS communication over UDP or TCP port 53 does not inherently provide transport encryption.

Unencrypted DNS messages may expose:

- Requested domain names.
- Resolver addresses.
- Query types.
- Returned resource records.
- DNS transaction information.

The documented query name in this exercise was example.com, a domain reserved for illustrative examples.

The original PCAP files require separate inspection before determining whether additional sensitive information is present.

No claim is made that all captured traffic has been independently verified as free of credentials or sensitive information.

---

### Integrity

Incorrect or unauthorized DNS resolver configuration can affect the integrity of name resolution.

A malicious resolver could potentially return misleading resource records or redirect clients toward unintended destinations.

The documented exercise involved an incorrect and non-responsive DNS resolver.

No DNS poisoning, malicious redirection, or unauthorized configuration change is established by the original guided troubleshooting documentation.

Original packet captures should be preserved as evidence.

Any sanitized or recreated publication artifact should be clearly identified and must not be represented as an unchanged original capture.

The binary integrity and preservation status of the original PCAP files have not been independently established during the current documentation review.

---

### Availability

The incorrect DNS resolver configuration prevented successful hostname resolution despite continued basic IP connectivity.

This represented a controlled availability failure affecting applications and services that depend on DNS.

Restoring the working DNS resolver configuration resolved the documented availability problem.

Successful DNS query-response exchanges provided supporting verification.

---

### Recommended Improvements

In managed environments, DNS configuration should be validated against approved resolver settings.

Troubleshooting should distinguish between:

- Incorrect DNS resolver configuration.
- Unreachable DNS services.
- Host-based or network-based filtering.
- Unanswered DNS queries.
- Transport-layer connection failures.
- Explicit DNS error responses.
- Unexpected or incorrect DNS answers.
- Local resolver cache behavior.
- Runtime and persistent configuration differences.

These recommendations are supplementary security and troubleshooting considerations.

They are not presented as additional actions performed during the original guided exercise.

The original packet captures and screenshots require confidentiality, integrity, and publication suitability review before public release.

---

## 20. Key Troubleshooting Findings

- Successful local IP connectivity does not independently establish external Internet connectivity or DNS functionality.
- Hostname resolution failures should be distinguished from general network connectivity failures.
- DNS resolver configuration is an important early diagnostic checkpoint.
- DNS queries can be transmitted successfully without receiving corresponding responses.
- Repeated unanswered DNS queries differ from explicit DNS error responses.
- A and AAAA records can both be requested using IPv4 or IPv6 transport.
- Successful AAAA resolution does not independently establish IPv6 destination reachability.
- DNS can use both UDP and TCP port 53.
- TCP reset responses are not DNS application-layer responses.
- DNS transaction identifiers should be correlated with endpoint information and query details.
- A NOERROR response does not independently establish that the requested address records were returned.
- Runtime resolver configuration restoration differs from persistent network configuration modification.
- Clearing resolver caches does not independently correct an incorrect resolver configuration.
- Post-resolution packet analysis provides supporting evidence of restored DNS communication.
- Incorrect DNS configuration can affect service availability and potentially name-resolution integrity.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 21. Skills Demonstrated

- Structured network troubleshooting.
- Basic IPv4 connectivity verification.
- IP connectivity and hostname resolution failure isolation.
- Linux DNS resolver configuration inspection.
- systemd-resolved diagnostics.
- resolvectl configuration management.
- Incorrect DNS resolver identification.
- tcpdump packet capture.
- Wireshark packet analysis.
- DNS query and response identification.
- Repeated DNS query recognition.
- DNS A and AAAA record interpretation.
- DNS response flag filtering.
- DNS response absence analysis.
- Runtime DNS configuration restoration.
- Resolver cache management.
- Post-resolution DNS verification.
- Evidence-based root-cause identification.
- Controlled corrective configuration changes.
- Structured troubleshooting ticket documentation.

### Supplementary Technical Analysis Topics

The ticket also includes supporting technical references covering:

- UDP and TCP port 53 communication.
- TCP connection establishment and reset behavior.
- TCP sequence and acknowledgment principles.
- DNS transaction correlation.
- DNS response codes and header fields.
- DNS record TTL interpretation.
- EDNS capabilities.
- Packet timing interpretation.
- DNS confidentiality, integrity, and availability considerations.

These supplementary topics are distinguished from practical packet-specific observations established by the original guided troubleshooting documentation.

---

## 22. Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #3 | DNS Query Failure Analysis |
| Screenshot #4 | Successful DNS Resolution Verification |
| `Scenario_02_DNS_Resolution_Failure.pcap` | Failed DNS communication |
| `Scenario_02_DNS_Resolution_Success.pcap` | Successful A and AAAA query-response exchanges |

The screenshot descriptions and numbering follow the original guided troubleshooting documentation.

The PCAP filenames follow the existing repository documentation.

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and Updated |
| Screenshot #3 | Visual verification pending |
| Screenshot #4 | Visual verification pending |
| Failed DNS PCAP | Raw packet verification pending |
| Successful DNS PCAP | Raw packet verification pending |
| PCAP Confidentiality Review | Pending |
| PCAP Integrity Verification | Pending |
| PCAP Publication Suitability | Pending |

No raw PCAP or PCAPNG files were present in the supplied master and repository ZIP archives during the current documentation review.

The existence and contents of the original standalone capture files require separate verification.

The historical supplementary packet analysis remains available in the original repository Markdown for comparison during raw PCAP verification.

Screenshot and PCAP publication remain subject to the separate evidence verification process.

---

## 23. Source Documentation

This ticket is based on the original Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`

The original guided troubleshooting document establishes:

- The reported DNS resolution failure.
- Successful basic IP connectivity.
- The documented NAT gateway connectivity test.
- The failed hostname resolution test.
- The active incorrect DNS resolver configuration.
- The affected capture interface.
- The repeated A and AAAA queries.
- The absence of corresponding DNS responses in the failed capture.
- The documented DNS response display filter.
- The incorrect resolver root cause.
- The runtime DNS configuration restoration.
- The resolver cache flush.
- The successful subsequent DNS lookup.
- The successful A and AAAA query-response exchanges.
- The two documented IPv4 address answers.
- The successful restoration of DNS functionality.
- Portfolio screenshot references #3 and #4.

Standard protocol explanations, supplementary diagnostic commands, additional display filters, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

Exact packet-specific measurements requiring raw PCAP verification are not presented as independently verified evidence.

---

## 24. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-004 — DNS A and AAAA](../foundational-exercises/FND-004-dns-a-aaaa.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [Linux and Wireshark Troubleshooting](../README.md)

---

## 25. Final Status

**Ticket Status:** Completed — Resolution Verified

**Classification:** Guided Troubleshooting

**Environment:** Controlled Linux Homelab

**Root Cause:** Incorrect DNS resolver configuration

**Basic IPv4 Connectivity:** Operational

**Incorrect DNS Resolver Identification:** Confirmed

**Runtime DNS Configuration Restoration:** Completed

**Resolver Cache Flush:** Completed

**Successful A Query-Response Exchange:** Documented

**Successful AAAA Query-Response Exchange:** Documented

**DNS Resolution Restoration:** Successful

**Technical Outcome:** The incorrect DNS resolver configuration was identified and corrected. The resolver cache was cleared, and successful DNS resolution was verified through subsequent lookup results and documented A and AAAA query-response exchanges.

This ticket demonstrates structured, evidence-based troubleshooting of DNS resolution failures through Linux resolver diagnostics, packet analysis, corrective configuration changes, and post-resolution verification.

It represents a completed guided homelab troubleshooting exercise rather than an independent or production incident.
