# FND-004 — DNS A and AAAA Records

## Objective

Analyze successful Domain Name System (DNS) query-and-response communication to understand IPv4 A records, IPv6 AAAA records, DNS transaction correlation, UDP communication, DNS caching, and packet-level response timing.

Establish a known-good DNS communication reference for diagnosing name-resolution failures and distinguishing DNS-related problems from network connectivity and application availability issues.

This exercise is part of the completed Wireshark foundational packet analysis activities performed before the guided and independent troubleshooting tickets.

---

## Lab Environment

| Component | Configuration |
|---|---|
| DNS Client | Ubuntu-Server02 |
| Client IPv6 Address | fd17:625c:f037:2:a00:27ff:fee1:e4d6 |
| DNS Resolver IPv6 Address | fd17:625c:f037:2::3 |
| Capture Interface | enp0s3 |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |
| Queried Domain | example.com |
| Network Protocol | IPv6 |
| Transport Protocol | UDP |
| DNS Service Port | 53 |

The client and resolver IPv6 addresses belong to the Unique Local Address (ULA) range, fc00::/7.

The DNS resolver addresses identify the endpoints participating in the DNS communication and are distinct from the address records returned in the DNS responses.

---

## Traffic Generation and DNS Cache Management

DNS queries for A and AAAA records were generated from Server02.

During the foundational exercise, the local DNS cache was cleared using:

```bash
sudo resolvectl flush-caches
```

Explicit A and AAAA queries were subsequently generated to observe DNS query-and-response traffic.

Clearing the local systemd-resolved cache helps prevent previously cached local responses from eliminating the need for additional network queries.

However, clearing the local cache does not necessarily clear upstream DNS resolver caches or establish that an authoritative DNS server was contacted.

The captured DNS traffic was analyzed in Wireshark.

---

## Capture Details

| Attribute | Value |
|---|---|
| Exercise Classification | Foundational Packet Analysis |
| Historical Capture Filename | 04-dns-a-aaaa-server02-resolver.pcap |
| Standardized Portfolio Filename | Foundation_04_DNS_A_AAAA_Server02_Resolver.pcap |
| Packets Captured | 8 |
| DNS Queries | 4 |
| DNS Responses | 4 |
| A-Record Transactions | 2 |
| AAAA-Record Transactions | 2 |
| Documented Capture Duration | 190.003 seconds |
| Network Protocol | IPv6 |
| Transport Protocol | UDP |
| Application Protocol | DNS |
| DNS Service Port | 53 |

The original lab documentation identifies the historical capture filename and records the standardized filename in the Foundation capture inventory.

All eight packets were identified as IPv6/UDP/DNS traffic.

The exact capture duration and binary equivalence between the historical and standardized filenames remain subject to raw PCAP verification.

---

## Packet Analysis

### Complete DNS Conversation

The original Foundation capture inventory documents the following packet sequence:

| Packet | Source | Destination | DNS Message | Record Type |
|---:|---|---|---|---|
| 1 | Server02 | DNS Resolver | Query | AAAA |
| 2 | DNS Resolver | Server02 | Response | AAAA |
| 3 | Server02 | DNS Resolver | Query | A |
| 4 | DNS Resolver | Server02 | Response | A |
| 5 | Server02 | DNS Resolver | Query | A |
| 6 | DNS Resolver | Server02 | Response | A |
| 7 | Server02 | DNS Resolver | Query | AAAA |
| 8 | DNS Resolver | Server02 | Response | AAAA |

All four transactions involve the domain example.com.

The capture demonstrates DNS queries and corresponding responses for both IPv4 and IPv6 address records.

Additional transaction identifiers, temporary UDP ports, timestamps, and packet-level measurements recorded in the earlier Markdown version are retained in the Evidence Scope and Verification section.

---

## DNS A and AAAA Record Analysis

DNS A and AAAA records provide different types of address information.

| Attribute | A Record | AAAA Record |
|---|---|---|
| DNS Record Type Number | 1 | 28 |
| Address Type | IPv4 | IPv6 |
| Address Length | 32 bits | 128 bits |
| Resource Record Data Length | 4 bytes | 16 bytes |
| Transport Used in This Capture | IPv6/UDP | IPv6/UDP |

An A record provides an IPv4 address associated with a domain name.

An AAAA record provides an IPv6 address associated with a domain name.

The requested DNS record type does not determine the network protocol used to transport the DNS query.

Both A and AAAA queries can be transported over IPv4 or IPv6.

In this capture, both record types were requested using IPv6 and UDP.

### DNS Transport Versus Returned Address Records

| Address Category | Purpose |
|---|---|
| DNS Client IPv6 Address | Identifies the host generating the DNS query |
| DNS Resolver IPv6 Address | Identifies the resolver receiving and responding to the query |
| Returned A Record | Provides an IPv4 address associated with the queried domain |
| Returned AAAA Record | Provides an IPv6 address associated with the queried domain |

Successful DNS communication over IPv6 does not independently establish connectivity to the IPv4 or IPv6 addresses returned in the DNS answers.

The DNS transaction and subsequent application connection are separate network operations.

---

## UDP Communication Analysis

The documented DNS queries were sent from temporary client UDP ports toward UDP port 53 on the resolver.

The corresponding DNS responses reversed the source and destination port direction.

### General UDP Port Direction

| DNS Message | Source Port | Destination Port |
|---|---|---|
| Query | Temporary client UDP port | 53 |
| Response | 53 | Corresponding client UDP port |

The original detailed Foundation documentation records the following UDP communication example:

```text
Query:
Server02:48960 -> DNS Resolver:53

Response:
DNS Resolver:53 -> Server02:48960
```

This example demonstrates how DNS responses return to the client UDP port associated with the original query.

The exact client port differs from the four client ports recorded in the earlier Markdown version.

Both sets of observations are preserved in the Evidence Scope and Verification section pending reconciliation against the raw PCAP.

### UDP Transport Characteristics

UDP is a connectionless transport protocol.

Unlike TCP, UDP does not establish a connection using a three-way handshake before transmitting application data.

DNS query-and-response correlation is performed using application-layer transaction information and relevant network and transport-layer fields.

The absence of a TCP handshake is expected for the documented UDP-based DNS communication.

DNS can also operate over TCP and other transports. The use of UDP in this exercise does not establish that all DNS communication uses UDP.

---

## DNS Transaction Correlation

DNS transaction identifiers help associate responses with their corresponding queries.

The original detailed Foundation documentation identifies an analyzed AAAA transaction using:

```text
Transaction ID: 0x4d3d
```

The same transaction identifier was observed in the corresponding response.

DNS transaction correlation can be supported by examining:

- Source and destination IP addresses.
- Source and destination UDP ports.
- DNS transaction identifiers.
- Queried domain names.
- Requested record types.
- Query and response direction.
- Packet timing.

A DNS transaction identifier alone is not necessarily sufficient to uniquely identify a transaction across unrelated clients or conversations.

Multiple packet fields should be correlated when analyzing DNS traffic.

The original documentation's transaction identifier and UDP port observations appear in separate analytical subsections.

The available documentation does not independently establish that transaction ID 0x4d3d and client UDP port 48960 belong to the same transaction.

The earlier Markdown records a different set of transaction identifiers and client ports. These observations remain subject to raw PCAP reconciliation.

---

## DNS Header and Flag Analysis

DNS message headers contain information used to identify queries, responses, requested operations, response status, and resource record counts.

### DNS Header Fields

| Field | Purpose |
|---|---|
| Transaction ID | Helps correlate queries and responses |
| Query/Response (QR) | Distinguishes a query from a response |
| Opcode | Identifies the requested DNS operation |
| Authoritative Answer (AA) | Indicates authoritative answer status |
| Truncated (TC) | Indicates that the DNS message was truncated |
| Recursion Desired (RD) | Indicates that the client requests recursive resolution |
| Recursion Available (RA) | Indicates that the responding server advertises recursion availability |
| Response Code (RCODE) | Identifies the DNS response status |
| Question Count | Identifies the number of question entries |
| Answer Count | Identifies the number of answer resource records |
| Authority Count | Identifies the number of authority resource records |
| Additional Count | Identifies the number of additional resource records |

The DNS question identifies the requested domain, record type, and record class.

The documented address queries use the Internet record class, IN (1).

### Recursive Resolution Interpretation

The Recursion Desired flag indicates that the client requests recursive resolution.

The Recursion Available flag indicates that the responding server advertises support for recursion.

Neither flag independently establishes that the resolver contacted upstream DNS servers during a particular transaction.

A recursive resolver may return previously cached records without performing a new upstream lookup.

The exact hexadecimal DNS flags and detailed header counts recorded in the earlier Markdown version are retained in the Evidence Scope and Verification section.

---

## DNS Answer Record Analysis

### AAAA Record Response

The original Foundation documentation identifies the following IPv6 address records returned for example.com:

| Domain | Record Type | Returned Address |
|---|---|---|
| example.com | AAAA | 2606:4700:10::ac42:93f3 |
| example.com | AAAA | 2606:4700:10::6814:179a |

The analyzed response contains multiple IPv6 address records associated with the requested domain.

These records represent historical DNS observations from the lab capture and are not presented as the domain's current DNS configuration.

### A Record Response

The original Foundation documentation confirms that an analyzed A response returned two IPv4 address records.

The earlier Markdown version records the following addresses:

| Domain | Record Type | Previously Recorded Address |
|---|---|---|
| example.com | A | 104.20.23.154 |
| example.com | A | 172.66.147.243 |

The exact numerical IPv4 addresses remain subject to raw PCAP verification.

The original documentation supports the presence of two IPv4 answers in the analyzed A response.

### Multiple Address Records

A DNS response can contain multiple address records associated with the same domain name.

Multiple records may be used for availability, traffic distribution, or other service-design purposes.

However, observing multiple address records does not independently establish the underlying infrastructure design, load-balancing implementation, or availability architecture.

The ordering and TTL values of returned records may vary between DNS transactions.

---

## DNS Response Status

The original Foundation documentation supports successful analyzed DNS responses containing the requested address records.

DNS response codes provide information about the result of processing a DNS query.

| Response Code | Name | General Interpretation |
|---:|---|---|
| 0 | No Error | The DNS operation completed without a reported DNS protocol error |
| 2 | SERVFAIL | The server encountered a failure while processing the query |
| 3 | NXDOMAIN | The queried or subsequently resolved domain name is reported as nonexistent |

A No Error response does not independently guarantee that the requested address records were returned.

The answer section must also be inspected to determine whether the response contains the requested record type or information leading to the requested records.

| Observed Response Behavior | Interpretation |
|---|---|
| No Error with corresponding address records | Successful observed address resolution |
| No Error without requested address records | Inspect answer contents and record availability |
| NXDOMAIN | Investigate the reported nonexistent domain name |
| SERVFAIL | Investigate resolver processing or upstream resolution failures |
| No corresponding response | Investigate connectivity, filtering, or resolver behavior |

The earlier Markdown records No Error status and two corresponding address records for all four transactions.

The individual response codes and answer counts remain subject to raw PCAP verification.

---

## DNS TTL and Caching Analysis

DNS resource records contain a Time to Live (TTL) value that specifies their advertised caching lifetime.

The original Foundation documentation confirms that an analyzed A response returned two IPv4 address records with TTL values of 44 seconds.

| Attribute | Documented Value |
|---|---|
| Record Type | A |
| Returned Address Records | 2 |
| DNS Record TTL | 44 seconds |

The observed TTL may represent the remaining caching lifetime of a record returned by a resolver rather than its original authoritative TTL.

DNS caches may remove records before their advertised TTL expires.

A TTL value alone does not establish the exact upstream caching behavior or when the record was originally retrieved.

### Local and Upstream DNS Caching

The following command was executed during the original exercise:

```bash
sudo resolvectl flush-caches
```

This operation clears the local systemd-resolved DNS cache.

It does not necessarily clear:

- Upstream recursive resolver caches.
- Forwarding resolver caches.
- Application-specific DNS caches.
- Other independently maintained DNS caches.

Consequently, a subsequent DNS response may still contain information previously cached by an upstream resolver.

Different transactions may return different TTL values or different answer ordering.

The additional TTL measurements recorded in the earlier Markdown version remain subject to raw PCAP verification.

### DNS TTL vs. IP TTL and Hop Limit

| Field | Purpose |
|---|---|
| DNS Record TTL | Specifies the advertised DNS record caching lifetime |
| IPv4 TTL | Limits packet lifetime during routed forwarding |
| IPv6 Hop Limit | Limits the number of forwarding hops available to an IPv6 packet |

DNS TTL is measured in seconds and applies to DNS resource records.

IPv4 TTL and IPv6 Hop Limit are network-layer packet fields and are unrelated to DNS record caching.

---

## DNS Response-Time Analysis

The original Foundation documentation records an observed A-query response interval of 46.881 milliseconds.

The same detailed A-record analysis documents returned resource records with TTL values of 44 seconds.

| Measurement | Documented Value |
|---|---|
| DNS Query Type | A |
| Observed Response Interval | 46.881 milliseconds |
| DNS Record TTL | 44 seconds |

The response interval and DNS TTL measure different characteristics.

The response interval measures the elapsed time between the observed query and response at the capture point.

The DNS TTL specifies the advertised caching lifetime of the returned resource records.

Response intervals may include:

- Network transit time.
- Resolver processing time.
- Cache lookup activity.
- Upstream resolution activity, when required.
- Capture-related timing effects.

The available documentation does not establish which factors contributed to each individual response interval.

The observed packet capture interval is not necessarily identical to the lookup duration reported by an application or DNS client utility.

### Capture Duration Versus Response Interval

The original Foundation capture inventory records an overall duration of 190.003 seconds.

The capture contains four separate DNS query-and-response transactions with intervals between them.

The overall capture duration therefore does not represent the time required to complete an individual DNS query.

Additional transaction timestamps, response intervals, and calculated statistics recorded in the earlier Markdown are retained in the Evidence Scope and Verification section.

---

## UDP Checksum Analysis

UDP checksums provide an error-detection mechanism for UDP datagrams.

For UDP communication over IPv6, checksum calculation includes:

- IPv6 pseudo-header.
- UDP header.
- UDP payload.

Ordinary UDP communication over IPv6 generally requires a nonzero valid checksum, subject to limited protocol-specific exceptions.

A valid checksum indicates that no corruption was detected by the checksum calculation.

However, a checksum does not provide cryptographic authentication or guarantee detection of every possible transmission error.

The earlier Markdown version records supplementary independent checksum calculations for all eight captured packets.

The historical results indicate that:

- All four inbound DNS responses contained checksums that validated.
- All four outbound DNS queries contained recorded checksum values that did not validate against their captured datagrams.

These previously recorded results remain subject to raw PCAP verification.

### Possible Transmit Checksum Offloading

Locally captured outbound packets may be observed before checksum processing has been finalized.

Transmit checksum offloading allows checksum processing to be completed later in the transmission path.

Consequently, the checksum value recorded by local packet capture software may differ from the finalized checksum used during transmission.

The previously recorded outbound checksum discrepancies are consistent with possible transmit checksum offloading.

However, the checksum pattern alone does not establish that offloading caused the discrepancies.

The original documentation confirms corresponding DNS responses were observed for the captured queries.

A checksum discrepancy in a locally captured outbound packet should therefore not automatically be classified as an actual transmission error or DNS communication failure.

### Complementary Offloading Diagnostics

The following command can help investigate interface offloading features and settings:

```bash
sudo ethtool -k enp0s3
```

This command is a supplementary diagnostic reference and was not performed as part of the original foundational exercise.

Interface settings can provide additional context but do not independently establish the historical checksum processing behavior of every captured packet.

Checksum validation should be interpreted alongside the capture location, traffic direction, interface behavior, and other corroborating evidence.

---

## Wireshark Display Filters

The following display filters are documented in the foundational exercise:

| Display Filter | Purpose |
|---|---|
| `dns` | Display DNS traffic |
| `dns.qry.type == 1` | Display DNS messages containing A questions |
| `dns.qry.type == 28` | Display DNS messages containing AAAA questions |
| `udp.port == 53` | Display UDP traffic involving DNS service port 53 |

DNS question-type filters can match both queries and responses because DNS responses may also contain the original question.

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `dns.flags.response == 0` | Display DNS queries |
| `dns.flags.response == 1` | Display DNS responses |
| `dns.flags.response == 1 && dns.flags.rcode == 0` | Display DNS responses with No Error status |
| `dns.flags.response == 1 && dns.flags.rcode != 0` | Display DNS responses containing nonzero response codes |
| `dns.id == 0xefb7` | Isolate messages matching a previously recorded transaction identifier |
| `dns.qry.name == "example.com"` | Display DNS messages containing the queried domain |
| `dns && ipv6` | Display DNS traffic transported over IPv6 |
| `dns && udp.port == 39585` | Isolate DNS traffic involving a previously recorded client UDP port |

The numerical transaction identifier and client port used in two supplementary filters are among the values requiring reconciliation against the raw PCAP.

These filters remain valid diagnostic examples but are not presented as verified filters for the final standardized capture.

The supplementary filters represent additional diagnostic references rather than filters claimed as having been executed during this specific foundational exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The original documented packet analysis demonstrated:

- Four DNS query-and-response transactions.
- A and AAAA record identification.
- IPv6 transport for both IPv4 and IPv6 address lookups.
- DNS communication over UDP port 53.
- Temporary client UDP ports and reversed response port direction.
- DNS transaction correlation.
- Successful analyzed DNS responses containing address records.
- Multiple address records returned for a single domain.
- The distinction between DNS resolver endpoints and returned address records.
- DNS record TTL and caching concepts.
- An observed A-query response interval of 46.881 milliseconds.
- The distinction between DNS record TTL, IPv4 TTL, and IPv6 Hop Limit.
- DNS-specific Wireshark display filtering.

The documented traffic establishes a known-good DNS communication reference for subsequent troubleshooting exercises.

Additional packet-level findings from the earlier Markdown are preserved separately pending raw evidence verification.

---

## Evidence Scope and Verification

The original Wireshark Foundation documentation supports the capture inventory, communication endpoints, queried domain, IPv6/UDP transport, packet sequence, analyzed DNS responses, documented IPv6 answer records, A-record TTL, A-query response interval, cache-flushing operation, and documented display filters.

Additional packet-level measurements recorded in the earlier Markdown version are retained below for reference.

These observations require verification against the original raw PCAP before being presented as independently confirmed packet-level findings.

### DNS Transaction ID and UDP Port Discrepancies

The original detailed Foundation documentation records the following observations:

| Attribute | Original DOCX Observation |
|---|---|
| Analyzed AAAA Transaction ID | 0x4d3d |
| Analyzed Client UDP Port | 48960 |
| DNS Resolver UDP Port | 53 |

The transaction identifier and client UDP port appear in separate analytical subsections.

Their association with the same transaction is not independently established.

The earlier Markdown records the following four transactions:

| Query Packet | Response Packet | Record Type | Transaction ID | Client UDP Port |
|---:|---:|---|---|---:|
| 1 | 2 | AAAA | 0xefb7 | 39585 |
| 3 | 4 | A | 0x1ed6 | 37041 |
| 5 | 6 | A | 0x70d2 | 53522 |
| 7 | 8 | AAAA | 0x2d56 | 57066 |

The transaction identifier 0x4d3d and client UDP port 48960 do not appear in the earlier Markdown's four-transaction table.

This represents an unresolved source-alignment discrepancy.

Possible explanations include differences between capture versions or documentation transcription errors.

The available evidence does not establish which explanation is correct.

Both sets of observations are preserved without arbitrarily replacing transaction identifiers or client ports.

Final reconciliation requires inspection of the raw historical and standardized captures.

### Previously Recorded Packet Timestamps

| Packet | DNS Message | Relative Timestamp |
|---:|---|---:|
| 1 | AAAA Query | 0.000000 seconds |
| 2 | AAAA Response | 0.058729 seconds |
| 3 | A Query | 13.557090 seconds |
| 4 | A Response | 13.603971 seconds |
| 5 | A Query | 141.516367 seconds |
| 6 | A Response | 141.563599 seconds |
| 7 | AAAA Query | 189.961882 seconds |
| 8 | AAAA Response | 190.003308 seconds |

The previously recorded exact capture duration is:

```text
190.003308 seconds
```

Rounded to three decimal places, this equals the original Foundation inventory duration of 190.003 seconds.

The exact timestamps and additional decimal precision remain subject to raw PCAP verification.

### Previously Recorded DNS Header Fields

The earlier Markdown records the following DNS header fields for the first AAAA query-and-response pair:

| Field | Query | Response |
|---|---|---|
| Transaction ID | 0xefb7 | 0xefb7 |
| DNS Flags | 0x0100 | 0x8180 |
| Query/Response (QR) | 0 | 1 |
| Opcode | 0 | 0 |
| Authoritative Answer (AA) | 0 | 0 |
| Truncated (TC) | 0 | 0 |
| Recursion Desired (RD) | 1 | 1 |
| Recursion Available (RA) | 0 | 1 |
| Response Code (RCODE) | 0 | 0 |
| Question Count | 1 | 1 |
| Answer Count | 0 | 2 |
| Authority Count | 0 | 0 |
| Additional Count | 1 | 1 |
| Question Name | example.com | example.com |
| Question Type | AAAA (28) | AAAA (28) |
| Question Class | IN (1) | IN (1) |

The flag interpretations are technically consistent with the previously recorded hexadecimal values.

However, the exact hexadecimal flags and individual header counts remain subject to raw PCAP verification.

The additional-record count alone does not establish the type or contents of the additional resource record.

For example, an additional record may contain EDNS information, but its presence cannot be independently confirmed from the count alone.

### Previously Recorded Captured Frame Lengths

| Packet | DNS Message | Reported Captured Length |
|---:|---|---:|
| 1 | AAAA Query | 102 bytes |
| 2 | AAAA Response | 158 bytes |
| 3 | A Query | 102 bytes |
| 4 | A Response | 134 bytes |

The previously recorded frame lengths remain subject to raw PCAP verification.

Captured frame lengths depend on the actual network and transport-layer headers, DNS message structure, resource records, name compression, additional records, and capture representation.

The recorded lengths alone do not establish the exact DNS message contents or additional-record types.

### Previously Recorded DNS Answer Records

The earlier Markdown records the following address sets:

| Record Type | Previously Recorded Address Records |
|---|---|
| A | 104.20.23.154 |
| A | 172.66.147.243 |
| AAAA | 2606:4700:10::ac42:93f3 |
| AAAA | 2606:4700:10::6814:179a |

The original Foundation documentation supports the two numerical IPv6 addresses and the presence of two IPv4 answers in the analyzed A response.

The exact numerical IPv4 addresses and answer ordering across individual responses remain subject to raw PCAP verification.

These addresses represent historical DNS observations rather than current DNS records.

### Previously Recorded DNS Response Codes and Answer Counts

| Response Packet | Record Type | Recorded Response Code | Recorded Answer Count |
|---:|---|---|---:|
| 2 | AAAA | No Error (0) | 2 |
| 4 | A | No Error (0) | 2 |
| 6 | A | No Error (0) | 2 |
| 8 | AAAA | No Error (0) | 2 |

The original documentation supports successful analyzed DNS responses containing address records.

The individual response codes and answer counts for all four transactions remain subject to raw PCAP verification.

### Previously Recorded DNS TTL Measurements

| Response Packet | Record Type | Recorded TTL |
|---:|---|---:|
| 2 | AAAA | 167 seconds |
| 4 | A | 44 seconds |
| 6 | A | 49 seconds |
| 8 | AAAA | 136 seconds |

The original Foundation documentation explicitly supports a 44-second TTL for both returned IPv4 records in an analyzed A response.

The remaining TTL values and their exact association with the numbered packets remain subject to raw PCAP verification.

### Previously Recorded DNS Response Intervals

| Query Packet | Response Packet | Record Type | Recorded Response Interval |
|---:|---:|---|---:|
| 1 | 2 | AAAA | 58.729 ms |
| 3 | 4 | A | 46.881 ms |
| 5 | 6 | A | 47.232 ms |
| 7 | 8 | AAAA | 41.426 ms |

The recorded response intervals are mathematically consistent with the previously recorded relative packet timestamps.

The original Foundation documentation explicitly supports an A-query response interval of 46.881 milliseconds.

The remaining intervals require raw PCAP verification.

### Previously Recorded Response-Time Summary

| Measurement | Calculated Value |
|---|---:|
| Minimum Response Interval | 41.426 ms |
| Maximum Response Interval | 58.729 ms |
| Mean Response Interval | 48.567 ms |
| Observed Query-and-Response Pairs | 4 of 4 |

The mean response interval is calculated as follows:

```text
(58.729 + 46.881 + 47.232 + 41.426) / 4
= 48.567 milliseconds
```

These statistics are mathematically correct based on the previously recorded inputs.

They do not establish long-term DNS resolver performance or reliability.

The complete response-time dataset remains subject to raw PCAP verification.

### Previously Recorded UDP Checksum Validation

The earlier Markdown states that supplementary verification of the original PCAP included independent recalculation of the UDP checksums using the IPv6 pseudo-header, UDP header, and UDP payload.

| Packet | Direction | Recorded UDP Checksum | Historical Validation Result |
|---:|---|---|---|
| 1 | Outbound Query | 0xb558 | Does not validate |
| 2 | Inbound Response | 0x7ba2 | Valid |
| 3 | Outbound Query | 0xb558 | Does not validate |
| 4 | Inbound Response | 0xe27f | Valid |
| 5 | Outbound Query | 0xb558 | Does not validate |
| 6 | Inbound Response | 0x4622 | Valid |
| 7 | Outbound Query | 0xb558 | Does not validate |
| 8 | Inbound Response | 0x37bb | Valid |

The historical validation results indicate that all four inbound response checksums validated, while all four outbound query checksums did not validate against their captured datagrams.

This pattern is consistent with possible transmit checksum offloading.

However, neither the historical checksum validation nor the proposed offloading explanation has been independently reproduced during the current documentation review.

The raw PCAP is required to reproduce the checksum calculations.

Additional corroborating interface and capture-point evidence would be required to establish the cause of any confirmed checksum discrepancies.

### Evidence Limitations

The documented capture establishes DNS query-and-response communication and successful analyzed address resolution.

It does not independently establish:

- Long-term DNS resolver reliability.
- Representative DNS response times.
- Current DNS records for example.com.
- Exact upstream DNS resolution behavior.
- Whether an authoritative DNS server was contacted for each transaction.
- Reachability of every returned IPv4 or IPv6 address.
- Successful TCP connectivity to returned addresses.
- Successful TLS negotiation.
- HTTP or HTTPS service availability.
- Absence of unrelated network or infrastructure faults.
- Confirmed transmit checksum offloading.
- Binary equivalence between historical and standardized capture filenames.

The unresolved transaction identifier and client UDP port discrepancies must be reconciled before the detailed packet-level evidence is classified as fully verified.

A packet capture establishes network behavior observed at its capture location and should be correlated with host-side and application-side evidence when investigating broader infrastructure problems.

---

## Troubleshooting Relevance

DNS packet analysis is useful when investigating:

- DNS queries receiving no corresponding response.
- Incorrect DNS resolver configuration.
- DNS response errors such as SERVFAIL or NXDOMAIN.
- Successful DNS responses without the requested address records.
- Unexpected or stale address records.
- DNS caching behavior.
- DNS response-time abnormalities.
- Network connectivity or firewall issues affecting resolver communication.
- Apparent checksum discrepancies in locally captured traffic.

Different DNS failure patterns provide different diagnostic evidence.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| Query with no corresponding response | Investigate resolver reachability, routing, filtering, or resolver availability |
| NXDOMAIN response (RCODE 3) | Investigate the reported nonexistent domain name |
| SERVFAIL response (RCODE 2) | Investigate resolver processing or upstream resolution failures |
| No Error with no requested address records | Inspect answer contents and determine whether the requested record type exists |
| No Error with corresponding address records | Successful resolution for the observed query |
| Outbound checksum discrepancy with successful responses | Investigate capture location and possible checksum offloading before concluding packet corruption |

These observations guide troubleshooting but do not independently establish the underlying root cause.

### Complementary Linux Diagnostics

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify interface addressing |
| `ip -6 route show` | Inspect IPv6 routing configuration |
| `ip -6 route get fd17:625c:f037:2::3` | Inspect the selected route toward the DNS resolver |
| `resolvectl status` | Inspect resolver and interface DNS configuration |
| `resolvectl query --type=A example.com` | Request IPv4 address records |
| `resolvectl query --type=AAAA example.com` | Request IPv6 address records |
| `resolvectl statistics` | Inspect available resolver statistics |
| `sudo resolvectl flush-caches` | Clear the local systemd-resolved DNS cache |
| `sudo tcpdump -i enp0s3 -nn 'udp port 53'` | Capture UDP traffic involving DNS service port 53 |
| `sudo ethtool -k enp0s3` | Inspect supported and configured interface offloading features |
| `curl -I https://example.com` | Perform a separate HTTPS application-layer test using an HTTP HEAD request |

These commands provide complementary host-level and service-level diagnostic evidence.

Except for the documented cache-flushing operation, the commands in this table are supplementary troubleshooting references and are not additional steps claimed to have been performed during this foundational capture.

---

## Skills Demonstrated

- Wireshark packet inspection and display filtering.
- DNS protocol analysis.
- DNS query-and-response identification.
- A and AAAA record differentiation.
- IPv6 transport analysis.
- UDP source and destination port interpretation.
- DNS transaction correlation.
- DNS header and response-status interpretation.
- DNS resource record inspection.
- DNS TTL interpretation.
- Local DNS cache management.
- DNS response-time analysis.
- Differentiation between DNS transport addresses and returned address records.
- Differentiation between DNS resolution and application availability.
- Network and application-layer troubleshooting.
- Evidence-based technical documentation.

---

## Key Troubleshooting Takeaway

Successful DNS resolution requires more than observing an outbound query.

Verify the corresponding response, transaction correlation, response code, requested record type, and returned answer data before concluding that the observed DNS lookup succeeded.

Distinguish the DNS record type being requested from the network protocol used to transport the query.

Distinguish DNS resolver reachability from the reachability of addresses returned in DNS records.

Successful DNS resolution does not independently confirm TCP connectivity, TLS negotiation, HTTP availability, or successful application-layer communication with the resolved destination.

Interpret DNS TTL values separately from query response intervals, IPv4 TTL, and IPv6 Hop Limit.

Interpret checksum discrepancies in the context of capture location and possible network interface offloading.

Correlate packet-level evidence with resolver configuration, routing information, caching behavior, and application-specific diagnostics when investigating DNS-related incidents.

Reconcile conflicting packet-level observations against the original evidence before establishing definitive technical conclusions.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**Technical Outcome:** Successful DNS A and AAAA query-and-response communication analyzed and documented using IPv6 and UDP.

**Documentation Review:** Completed.

**Evidence Verification:** Original lab documentation reviewed. DNS transaction identifier and client UDP port discrepancies remain unresolved. Exact packet timestamps, detailed DNS header fields, additional TTL measurements, additional response intervals, captured frame lengths, numerical IPv4 answer records, historical UDP checksum validation, and capture filename equivalence remain pending raw PCAP verification.

This exercise establishes a known-good DNS communication baseline and is not classified as a guided or independent troubleshooting ticket.
