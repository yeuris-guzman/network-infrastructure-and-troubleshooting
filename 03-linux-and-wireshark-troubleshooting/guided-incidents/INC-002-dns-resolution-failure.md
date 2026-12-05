
# INC-002 — DNS Resolution Failure

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC-002 |
| Incident Category | Network Connectivity and Name Resolution |
| Exercise Type | Guided Troubleshooting |
| Environment | Ubuntu Server / Oracle VirtualBox |
| Affected Service | DNS |
| Transport Protocols | UDP and TCP |
| Destination Port | 53 |
| Tools | Linux CLI, resolvectl, tcpdump, Wireshark |
| Status | Resolved — Controlled Lab Completed |

## Reported Issue

Server02 retained basic IPv4 connectivity but was unable to resolve domain names.

Attempts to access example.com resulted in a temporary failure in name resolution, despite successful communication with the local NAT gateway.

The objective was to distinguish a DNS resolution failure from a general network connectivity problem, identify the incorrect resolver configuration, and verify restored DNS communication through packet analysis.

## Lab Environment

| Component | Configuration |
|---|---|
| Affected Host | Ubuntu-Server02 |
| NAT IPv4 Address | 10.0.2.15 |
| NAT Network Interface | enp0s3 |
| NAT Default Gateway | 10.0.2.2 |
| Incorrect DNS Resolver | 203.0.113.53 |
| Working DNS Endpoint Observed After Restoration | 8.8.8.8 |
| DNS Management | systemd-resolved |
| DNS Diagnostic Utility | resolvectl |
| Test Domain | example.com |
| DNS Destination Port | 53 |

The affected host used its NAT network interface for external network communication and DNS resolution.

The incorrect resolver address belongs to the TEST-NET-3 documentation range, 203.0.113.0/24, which is reserved for documentation and examples rather than ordinary public Internet services.

## Initial Symptoms

- Basic IPv4 connectivity remained operational.
- Server02 could successfully communicate with its NAT gateway.
- Attempts to resolve example.com failed.
- The system reported a temporary failure in name resolution.
- DNS queries were transmitted without receiving DNS responses.

These symptoms indicated that the failure required investigation beyond basic IP connectivity.

## Investigation

### 1. Verify Basic IPv4 Connectivity

The investigation began by testing communication with the NAT gateway.

Command executed on Server02:

```bash
ping -c 2 10.0.2.2
```

The connectivity test was successful.

This established that Server02 could communicate with its local NAT gateway.

However, successful gateway communication did not independently establish external Internet connectivity or DNS functionality.

### 2. Test Hostname Resolution

A hostname-based connectivity test was performed:

```bash
ping -c 2 example.com
```

The command returned:

```text
Temporary failure in name resolution
```

The difference between successful gateway communication and failed hostname resolution indicated that DNS configuration and communication required further investigation.

The error occurred during hostname resolution rather than during an established ICMP exchange with the destination domain.

### 3. Inspect DNS Resolver Configuration

The active DNS configuration was inspected using:

```bash
resolvectl status
```

The inspection identified the following incorrect DNS resolver:

```text
203.0.113.53
```

Server02 was attempting to use this address for DNS resolution.

The configured resolver was not providing the DNS responses required to complete hostname resolution.

### 4. Capture DNS Traffic

DNS-related traffic was captured on Server02's NAT interface, enp0s3, using tcpdump.

The resulting capture was analyzed in Wireshark.

The original guided troubleshooting documentation recorded:

- DNS queries originating from 10.0.2.15.
- Queries directed to 203.0.113.53.
- Repeated A and AAAA queries for example.com.
- No corresponding DNS responses.
- Repeated attempts to obtain DNS resolution.

The following Wireshark display filter was used to check for DNS responses:

```wireshark
dns.flags.response == 1
```

The filter displayed zero packets in the failed capture.

This confirmed that no DNS response messages were present in the captured traffic.

It did not establish that every transport-layer connection attempt received no response.

Supplementary analysis of the saved capture identified additional TCP connection attempts and TCP reset responses, which are documented separately below.

## Root Cause

Server02 was configured to use an incorrect, non-responsive DNS resolver at 203.0.113.53.

The host retained basic IPv4 connectivity, but the configured resolver did not provide the DNS responses required to resolve example.com.

The root cause was established through the combination of:

- Successful local gateway connectivity.
- Failed hostname resolution.
- Incorrect DNS resolver configuration.
- Repeated unanswered DNS queries.
- Successful DNS resolution after restoring the working configuration.

The packet capture alone does not establish why the configured destination failed to provide DNS responses.

The controlled resolver configuration and successful post-resolution verification provide the additional evidence necessary to establish the configuration-related root cause.

## Resolution

The normal DNS configuration associated with enp0s3 was restored using:

```bash
sudo resolvectl revert enp0s3
```

This reverted the runtime per-interface DNS configuration overrides associated with the interface.

The local resolver cache was then cleared:

```bash
sudo resolvectl flush-caches
```

Flushing the local resolver cache reduced the possibility of a subsequent lookup being satisfied entirely by previously cached local records.

The working DNS configuration was restored, and the subsequent successful packet capture showed DNS communication with 8.8.8.8.

## Post-Resolution Verification

A new DNS lookup for example.com was performed successfully.

A second packet capture was collected to verify restored DNS communication.

The original guided documentation recorded successful query-response exchanges for both A and AAAA records.

The successful A record response returned:

```text
172.66.147.243
104.20.23.154
```

These results confirmed that Server02 was again able to obtain IPv4 address records for the requested domain.

Supplementary analysis of the saved successful capture also confirmed the returned IPv6 address records.

The returned addresses represent historical DNS answers observed during the controlled exercise and are not presented as permanent or current records for example.com.

## Supplementary PCAP Analysis

Both saved DNS captures were independently reviewed during portfolio documentation.

This supplementary analysis expands upon the original guided troubleshooting observations without representing additional troubleshooting actions as having been performed during the original exercise.

### Capture Inventory

| Capture Filename | Condition | Packets | Duration |
|---|---|---:|---:|
| Scenario_02_DNS_Resolution_Failure.pcap | Incorrect DNS configuration | 54 | 77.526442 seconds |
| Scenario_02_DNS_Resolution_Success.pcap | Restored DNS configuration | 4 | 0.083857 seconds |

Both captures use Ethernet framing and contain IPv4 traffic.

## Failed DNS Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Client IPv4 Address | 10.0.2.15 |
| Configured Resolver | 203.0.113.53 |
| Destination Port | 53 |
| Transport Protocols | UDP and TCP |
| DNS Query Name | example.com |
| DNS Query Types | A and AAAA |
| Total Captured Packets | 54 |
| DNS Query Messages | 8 |
| DNS Response Messages | 0 |

### Packet Classification

| Packet Category | Count |
|---|---:|
| UDP DNS queries | 8 |
| TCP SYN packets | 41 |
| TCP RST/ACK packets | 5 |
| Total | 54 |

The failed capture contains both unanswered UDP DNS queries and unsuccessful TCP connection attempts directed to port 53.

No DNS response messages are present.

The TCP reset responses are transport-layer messages and must not be interpreted as DNS application-layer responses.

### UDP DNS Query Analysis

All eight UDP DNS query packets request records for example.com.

The capture contains four A queries and four AAAA queries.

| Packet | Relative Time (s) | Source Port | DNS Transaction ID | Query Type |
|---|---:|---|---|---|
| 15 | 20.488183 | 60584 | 0x1ed4 | A |
| 16 | 20.488233 | 39689 | 0xd4d0 | AAAA |
| 18 | 25.694707 | 60584 | 0x1ed4 | A |
| 19 | 25.694766 | 39689 | 0xd4d0 | AAAA |
| 43 | 61.699028 | 50666 | 0xd4d0 | AAAA |
| 44 | 61.699077 | 36297 | 0x1ed4 | A |
| 46 | 66.951610 | 50666 | 0xd4d0 | AAAA |
| 47 | 66.951652 | 36297 | 0x1ed4 | A |

All eight queries were directed to UDP port 53 at 203.0.113.53.

Each captured UDP DNS query frame is 71 bytes long.

The DNS transaction identifiers distinguish the A and AAAA queries within their corresponding transport context.

The repeated transaction identifiers, query names, record types, and source ports within each retry pair are consistent with repeated DNS query attempts.

Later attempts use different UDP source ports while retaining the same DNS transaction identifiers.

### DNS Query Header Characteristics

| DNS Header Field | Observed Value |
|---|---|
| Flags | 0x0100 |
| Query/Response Flag | Query |
| Opcode | Standard Query |
| Recursion Desired | Set |
| Question Count | 1 |
| Answer Count | 0 |
| Authority Record Count | 0 |
| Additional Record Count | 0 |
| Query Class | IN |

The query messages request recursive DNS resolution.

An answer count of zero in an outgoing query is normal and does not independently indicate a DNS failure.

The failure is established by the absence of corresponding DNS response messages and the documented unsuccessful hostname lookup.

### Observed UDP Query Retry Intervals

| Query Type | Initial Query (s) | Repeated Query (s) | Interval |
|---|---:|---:|---:|
| A | 20.488183 | 25.694707 | 5.206524 s |
| AAAA | 20.488233 | 25.694766 | 5.206533 s |
| AAAA | 61.699028 | 66.951610 | 5.252582 s |
| A | 61.699077 | 66.951652 | 5.252575 s |

These intervals represent observed timing within the saved capture.

They are not presented as universal DNS retry intervals or definitive measurements of the resolver's configured timeout values.

### TCP Port 53 Connection Attempts

Supplementary analysis identified six distinct TCP connection attempts directed to the configured DNS resolver.

The attempts are distinguishable by their client source ports and TCP initial sequence numbers.

| Client Source Port | Initial SYN Time (s) | Captured SYN Packets | Captured RST/ACK Responses |
|---|---:|---:|---:|
| 58308 | 0.000000 | 7 | 1 |
| 59338 | 10.203027 | 7 | 1 |
| 53616 | 30.942333 | 7 | 1 |
| 46438 | 41.231077 | 7 | 1 |
| 46706 | 51.480935 | 7 | 1 |
| 41002 | 72.210819 | 6 | 0 |
| Total | — | 41 | 5 |

The 41 SYN packets consist of six initial SYN packets and 35 repeated SYN transmissions.

The repeated SYN packets within each connection attempt retain the same client source port and initial sequence number, consistent with TCP connection retransmissions.

Five TCP RST/ACK responses were captured with source address 203.0.113.53 and source port 53.

### TCP Reset Correlation

| Client Port | Initial SYN Packet | Raw Initial Sequence Number | RST/ACK Packet | Raw Reset Acknowledgement Number |
|---|---:|---:|---:|---:|
| 58308 | 1 | 2680971006 | 17 | 2680971007 |
| 59338 | 8 | 2570168558 | 21 | 2570168559 |
| 53616 | 20 | 3798056676 | 36 | 3798056677 |
| 46438 | 28 | 3350082411 | 45 | 3350082412 |
| 46706 | 35 | 497024525 | 49 | 497024526 |
| 41002 | 48 | 4050750606 | Not captured | Not captured |

The acknowledgement numbers in the five reset responses correspond to the initial sequence numbers of their associated connection attempts, incremented by one.

This is consistent with the SYN flag consuming one TCP sequence number.

No successful TCP three-way handshake is present in the failed capture.

No DNS application messages are carried within the captured TCP connection attempts.

The final TCP connection attempt has no corresponding response within the available capture window.

### Interpretation of TCP Behavior

DNS can use both UDP and TCP port 53.

The presence of TCP connection attempts alongside UDP queries demonstrates that the failure involved more than unanswered UDP traffic alone.

However, the packet capture does not independently establish the precise resolver logic responsible for initiating the TCP attempts.

The TCP reset responses indicate unsuccessful connection establishment but do not establish whether the responses were generated by the addressed destination or an intermediary network component.

The absence of DNS response messages remains the relevant application-layer finding.

### DNS Failure Interpretation

The failed capture establishes that:

- Server02 transmitted DNS queries to the incorrect resolver.
- Both A and AAAA record types were requested.
- DNS query attempts were repeated.
- Six distinct TCP connections to port 53 were attempted.
- Five TCP reset responses were observed.
- No successful TCP connection establishment was observed.
- No DNS response messages were captured.

This behavior differs from a resolver returning an explicit DNS error response such as NXDOMAIN, SERVFAIL, or REFUSED.

In those cases, a DNS response message would be available for inspection.

The failed capture contains no such response messages.

## Successful DNS Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Client IPv4 Address | 10.0.2.15 |
| Working DNS Endpoint | 8.8.8.8 |
| Transport Protocol | UDP |
| DNS Destination Port | 53 |
| DNS Query Name | example.com |
| Total Captured Packets | 4 |
| DNS Queries | 2 |
| DNS Responses | 2 |
| Capture Duration | 83.857 ms |

The successful capture contains two complete DNS query-response exchanges.

The DNS endpoint address reflects the source and destination information observed at the capture interface. The capture does not independently establish upstream NAT processing or the complete recursive resolution path.

### Packet Sequence

| Packet | Relative Time (ms) | Direction | Source Port | Destination Port | Transaction ID | DNS Message | Frame Length |
|---|---:|---|---:|---:|---|---|---:|
| 1 | 0.000 | Client → Resolver | 49903 | 53 | 0xbcca | A query | 82 |
| 2 | 0.050 | Client → Resolver | 60380 | 53 | 0x9504 | AAAA query | 82 |
| 3 | 83.857 | Resolver → Client | 53 | 49903 | 0xbcca | A response | 114 |
| 4 | 83.857 | Resolver → Client | 53 | 60380 | 0x9504 | AAAA response | 138 |

Captured frame lengths are expressed in bytes.

Both responses correspond to their respective queries through matching DNS transaction identifiers, query names, record types, and reversed UDP endpoint information.

The identical timestamps for the two response packets reflect the timestamps recorded at the microsecond resolution of the saved capture.

### DNS Query-Response Correlation

| Query Type | Transaction ID | Client Port | Response Packet | Response Interval |
|---|---|---:|---:|---:|
| A | 0xbcca | 49903 | 3 | 83.857 ms |
| AAAA | 0x9504 | 60380 | 4 | 83.807 ms |

Both queries received corresponding responses.

The observed response intervals describe this specific capture and are not presented as general DNS performance benchmarks.

### DNS Response Header Analysis

Both DNS response messages contain the following header characteristics:

| DNS Header Field | Observed Value |
|---|---|
| Flags | 0x8180 |
| Query/Response Flag | Response |
| Opcode | Standard Query |
| Authoritative Answer | Not Set |
| Truncated | Not Set |
| Recursion Desired | Set |
| Recursion Available | Set |
| Response Code | NOERROR (0) |
| Question Count | 1 |
| Answer Count | 2 |
| Authority Record Count | 0 |
| Additional Record Count | 1 |

The NOERROR response code and the presence of the requested address records establish successful DNS resolution for both queries.

The responses are not marked as authoritative answers.

The additional record in each message is an EDNS OPT pseudo-record rather than an additional address answer.

### A Record Response

Packet 3 contains the successful A record response.

| Field | Observed Value |
|---|---|
| DNS Transaction ID | 0xbcca |
| Query Name | example.com |
| Record Type | A (1) |
| Record Class | IN |
| Answer Count | 2 |
| Response Code | NOERROR (0) |

Returned IPv4 records:

| IPv4 Address | DNS TTL |
|---|---:|
| 172.66.147.243 | 63 seconds |
| 104.20.23.154 | 63 seconds |

An A record associates a domain name with an IPv4 address.

The returned records confirm successful IPv4 address resolution for the requested domain.

### AAAA Record Response

Packet 4 contains the successful AAAA record response.

| Field | Observed Value |
|---|---|
| DNS Transaction ID | 0x9504 |
| Query Name | example.com |
| Record Type | AAAA (28) |
| Record Class | IN |
| Answer Count | 2 |
| Response Code | NOERROR (0) |

Returned IPv6 records:

| IPv6 Address | DNS TTL |
|---|---:|
| 2606:4700:10::ac42:93f3 | 300 seconds |
| 2606:4700:10::6814:179a | 300 seconds |

An AAAA record associates a domain name with an IPv6 address.

The successful AAAA response confirms IPv6 address resolution.

It does not independently establish that Server02 has operational IPv6 connectivity to the returned addresses.

### DNS Record Type vs. Transport Protocol

Both the A and AAAA queries in the successful capture were transported using UDP over IPv4.

The record type identifies the type of address being requested, not the network-layer protocol used to carry the DNS message.

An IPv6 address can therefore be resolved through a DNS exchange transported over IPv4.

### DNS TTL Interpretation

The DNS TTL values indicate how long the returned resource records may be cached.

They are distinct from the IPv4 packet header TTL, which limits packet forwarding lifetime.

The observed DNS TTL values are historical values associated with this particular DNS exchange.

### EDNS Observation

The successful capture includes EDNS OPT pseudo-records in both queries and responses.

| Message Category | Advertised UDP Payload Size |
|---|---:|
| Client Queries | 1472 bytes |
| Resolver Responses | 512 bytes |

EDNS provides a mechanism for extending DNS capabilities, including communicating supported UDP payload sizes.

These advertised values describe DNS message-handling capabilities rather than the actual sizes of the captured DNS messages.

The OPT pseudo-record is not an ordinary A or AAAA resource record.

Its presence does not indicate that the captured DNS messages were encrypted or authenticated.

## Failure and Success Comparison

| Characteristic | Failed Capture | Successful Capture |
|---|---|---|
| Client IPv4 Address | 10.0.2.15 | 10.0.2.15 |
| DNS Endpoint | 203.0.113.53 | 8.8.8.8 |
| Captured Packets | 54 | 4 |
| Transport Protocols Observed | UDP and TCP | UDP |
| UDP DNS Queries | 8 | 2 |
| DNS Responses | 0 | 2 |
| TCP SYN Packets | 41 | 0 |
| TCP RST/ACK Packets | 5 | 0 |
| Successful DNS Answer Records | 0 | 4 |
| Hostname Resolution | Failed | Successful |

The comparison demonstrates the difference between unsuccessful communication with an incorrectly configured resolver and successful query-response exchanges after restoring the working configuration.

The difference in capture duration does not independently measure the overall improvement in DNS performance because the captures contain different traffic sequences and observation windows.

## Wireshark Display Filters

The following filters support investigation of the documented DNS and TCP behavior.

### DNS Traffic

```wireshark
dns
```

### DNS Queries

```wireshark
dns.flags.response == 0
```

### DNS Responses

```wireshark
dns.flags.response == 1
```

The original guided documentation records that the DNS response filter displayed zero packets in the failed capture.

### A Record Queries

```wireshark
dns.flags.response == 0 && dns.qry.type == 1
```

### AAAA Record Queries

```wireshark
dns.flags.response == 0 && dns.qry.type == 28
```

### Queries for the Test Domain

```wireshark
dns.qry.name == "example.com"
```

### UDP Port 53 Traffic

```wireshark
udp.port == 53
```

### TCP Port 53 Traffic

```wireshark
tcp.port == 53
```

### TCP Connection Attempts

```wireshark
tcp.port == 53 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### TCP Reset Responses

```wireshark
tcp.port == 53 && tcp.flags.reset == 1
```

### TCP Retransmissions

```wireshark
tcp.port == 53 && tcp.analysis.retransmission
```

### Incorrect DNS Resolver Traffic

```wireshark
ip.addr == 203.0.113.53
```

### Working DNS Endpoint Traffic

```wireshark
ip.addr == 8.8.8.8
```

### DNS Responses With NOERROR Status

```wireshark
dns.flags.response == 1 && dns.flags.rcode == 0
```

A NOERROR response does not necessarily contain the requested answer records. The answer section must also be inspected.

### DNS Error Responses

```wireshark
dns.flags.response == 1 && dns.flags.rcode != 0
```

### Specific Successful A Record Exchange

```wireshark
dns.id == 0xbcca && udp.port == 49903
```

### Specific Successful AAAA Record Exchange

```wireshark
dns.id == 0x9504 && udp.port == 60380
```

Except where explicitly identified as part of the original guided documentation, these filters are supplementary analysis references.

Their inclusion does not imply that every filter was executed during the original exercise.

Wireshark-generated analysis fields, including retransmission indicators, depend on protocol dissection and the available capture context.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar DNS resolution incidents.

### Verify IP Configuration

```bash
ip addr show enp0s3
```

### Verify Routing

```bash
ip route show
ip route get 8.8.8.8
```

### Inspect DNS Configuration

```bash
resolvectl status
```

### Test Specific DNS Record Types

```bash
resolvectl query --type=A example.com
resolvectl query --type=AAAA example.com
```

### Inspect Resolver Statistics

```bash
resolvectl statistics
```

### Capture UDP and TCP DNS Traffic

```bash
sudo tcpdump -i enp0s3 -nn 'udp port 53 or tcp port 53'
```

These commands are provided as supplementary troubleshooting references.

Commands not explicitly identified in the original investigation are not represented as actions performed during the guided exercise.

## Verification Summary

| Verification Item | Result |
|---|---|
| Local NAT Gateway Connectivity | Successful |
| Incorrect DNS Resolver Identification | Confirmed |
| Failed DNS Query Analysis | Verified |
| Absence of DNS Responses in Failed Capture | Verified |
| Unsuccessful TCP/53 Connection Attempts | Verified |
| Runtime DNS Configuration Restoration | Completed |
| Resolver Cache Flush | Completed |
| Successful A Query-Response Exchange | Verified |
| Successful AAAA Query-Response Exchange | Verified |
| Returned IPv4 Address Records | Verified |
| Returned IPv6 Address Records | Verified |
| DNS Transaction Correlation | Verified |
| DNS Resolution | Restored |

The combined host-level diagnostics and packet analysis establish that DNS resolution was restored following the corrective configuration changes.

## Supplementary Security Considerations

### Confidentiality

Traditional DNS communication over UDP or TCP port 53 does not inherently provide transport encryption.

The captured DNS messages expose the requested domain name, resolver addresses, query types, and returned address records.

The observed query name is the documentation domain example.com.

No user credentials or sensitive application payloads were identified within the decoded DNS messages.

The captures and associated screenshots remain subject to publication suitability review.

### Integrity

Incorrect or unauthorized DNS resolver configuration can affect the integrity of name resolution.

A malicious resolver could potentially provide misleading address records or redirect clients toward unintended destinations.

This controlled exercise involved an incorrect, non-responsive resolver rather than an observed malicious DNS response.

No DNS poisoning, malicious redirection, or unauthorized configuration change was established.

The original captures are retained unchanged to preserve evidence integrity.

### Availability

The incorrect DNS resolver configuration prevented successful hostname resolution despite continued basic IP connectivity.

This represents a controlled availability failure affecting services and applications that depend on DNS.

Restoring the working resolver configuration resolved the documented availability problem.

### Recommended Improvement

In managed environments, DNS configuration should be validated against approved resolver settings.

Troubleshooting should distinguish between:

- Incorrect resolver configuration.
- Unreachable DNS services.
- Unanswered DNS queries.
- Transport-layer connection failures.
- Explicit DNS error responses.
- Unexpected or incorrect DNS answers.

These recommendations are supplementary considerations rather than additional actions performed during the original exercise.

## Key Troubleshooting Findings

- Successful local IP connectivity does not establish DNS functionality.
- Hostname resolution failures should be distinguished from general network outages.
- DNS resolver configuration is an important early diagnostic checkpoint.
- DNS can use both UDP and TCP port 53.
- TCP reset responses are not DNS application-layer responses.
- Repeated unanswered DNS queries differ from explicit DNS error responses.
- DNS transaction identifiers should be correlated with transport endpoints and query details.
- A and AAAA records can both be requested through IPv4 transport.
- Successful AAAA resolution does not independently prove IPv6 connectivity.
- A NOERROR response code alone does not establish that the requested address records were returned.
- Post-resolution packet captures provide evidence of restored DNS communication.
- Incorrect DNS configuration can affect service availability and potentially name-resolution integrity.

## Skills Demonstrated

- Structured network troubleshooting.
- IP connectivity and DNS failure isolation.
- Linux DNS resolver configuration inspection.
- systemd-resolved and resolvectl diagnostics.
- tcpdump packet capture.
- Wireshark packet analysis.
- UDP and TCP port 53 traffic interpretation.
- DNS query and response correlation.
- DNS retry behavior analysis.
- TCP connection attempt and reset analysis.
- TCP sequence and acknowledgement number interpretation.
- DNS A and AAAA record interpretation.
- DNS response code and header flag analysis.
- DNS TTL interpretation.
- Evidence-based root-cause identification.
- Corrective configuration changes.
- Post-resolution verification.
- Technical incident documentation.

## Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #3 | DNS Query Failure Analysis |
| Screenshot #4 | Successful DNS Resolution Verification |
| Scenario_02_DNS_Resolution_Failure.pcap | Failed DNS communication and unsuccessful TCP/53 connection attempts |
| Scenario_02_DNS_Resolution_Success.pcap | Successful A and AAAA query-response exchanges |

The screenshot descriptions and numbering follow the original portfolio documentation.

Both failure and success PCAP files are available for supplementary analysis.

Screenshot review and PCAP publication remain deferred.

## Final Status

The guided troubleshooting exercise was completed successfully.

The incorrect DNS resolver configuration was identified and corrected, the resolver cache was cleared, and successful DNS resolution was verified.

Supplementary packet analysis confirmed the absence of DNS responses during the failure condition and successful A and AAAA query-response exchanges following restoration of the working DNS configuration.

The supplementary review also identified unsuccessful TCP/53 connection attempts that expand upon the original documented DNS troubleshooting observations.

## Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
