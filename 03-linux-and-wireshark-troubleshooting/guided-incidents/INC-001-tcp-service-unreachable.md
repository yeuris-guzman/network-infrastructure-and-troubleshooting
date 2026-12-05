
# INC-001 — TCP Service Unreachable

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC-001 |
| Incident Category | Network and Service Connectivity |
| Exercise Type | Guided Troubleshooting |
| Environment | Ubuntu Server / Oracle VirtualBox |
| Affected Service | TCP/8080 |
| Tools | Linux CLI, tcpdump, Wireshark, UFW, Netcat, curl |
| Status | Resolved — Controlled Lab Completed |

## Reported Issue

A TCP application expected to be available on Server02 at TCP port 8080 could not be reached from Server01.

Basic IPv4 connectivity remained operational, but attempts to establish a TCP connection to the destination service resulted in a connection timeout.

The objective was to identify the underlying cause, distinguish firewall filtering from service availability problems, and verify successful transport-layer and application-layer communication.

## Lab Environment

| Component | Configuration |
|---|---|
| Client | Ubuntu-Server01 |
| Client IPv4 Address | 192.168.50.10/24 |
| Destination | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Private Network | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| Transport Protocol | TCP |
| Destination Port | 8080 |
| Host Firewall | UFW |
| Temporary Application | Python HTTP Server |

## Initial Symptoms

- Server01 could successfully ping Server02.
- TCP connection attempts to port 8080 timed out.
- The expected application was unavailable.
- Basic IP reachability did not establish TCP service availability.

The initial TCP connectivity test was performed using:

```bash
nc -zv -w 3 192.168.50.20 8080
```

The connection attempt resulted in a timeout.

## Investigation

### 1. Verify Network Connectivity and Routing

The investigation began by verifying basic network reachability, neighbor resolution, and the selected network path.

Commands executed on Server01:

```bash
ping -c 2 192.168.50.20
ip neigh show 192.168.50.20
ip route get 192.168.50.20
```

Findings:

- Server02 responded to ICMP echo requests.
- A neighbor entry for Server02 was present.
- Server01 selected the expected private network interface, enp0s8.
- The selected source IPv4 address was 192.168.50.10.

These observations confirmed basic IPv4 reachability and established that the TCP failure was not caused by a complete loss of network connectivity.

### 2. Capture TCP Connection Attempts

TCP/8080 traffic was captured on Server02 using:

```bash
sudo tcpdump -i enp0s8 -nn 'tcp port 8080'
```

The original troubleshooting documentation recorded the following behavior:

- TCP SYN packets arrived from Server01.
- No corresponding TCP response was observed.
- TCP SYN retransmissions occurred.
- The client reported a connection timeout.

The arrival of SYN packets on Server02 confirmed that the connection attempts reached the destination host's capture interface.

However, packet arrival alone did not establish whether the host firewall permitted the traffic or whether an application was listening.

### 3. Verify Service Listener Availability

Listening TCP sockets were inspected on Server02 using:

```bash
sudo ss -lntp | grep :8080
```

No application was listening on TCP/8080.

This established a service availability problem but did not independently explain the absence of a TCP reset response during the original connection attempts.

### 4. Inspect Host Firewall Configuration

The UFW configuration on Server02 was inspected.

The investigation identified:

- A default incoming deny policy.
- No applicable rule permitting the TCP/8080 connection attempts.

The firewall configuration, combined with the observed unanswered SYN packets, supported the conclusion that incoming connection attempts were being dropped.

### 5. Isolate Firewall Filtering from Service Availability

A temporary UFW rule was added to permit TCP/8080 traffic from Server01.

The connection was tested again.

The observed behavior changed from a connection timeout to a connection refusal.

The original packet analysis recorded:

```text
Server01 → Server02: SYN
Server02 → Server01: RST, ACK
```

Server02 was now responding to the connection attempt.

Combined with the listening socket inspection and the controlled firewall change, this established that firewall filtering had previously prevented the connection attempts from reaching the normal TCP processing behavior associated with a closed port.

The absence of a listening application remained a separate condition requiring correction.

### 6. Start a Temporary HTTP Service

A temporary Python HTTP server was started on Server02:

```bash
python3 -m http.server 8080 --bind 192.168.50.20
```

The application was bound to Server02's private IPv4 address on TCP/8080.

Server01 then retested transport-layer connectivity and HTTP application communication.

```bash
nc -zv -w 3 192.168.50.20 8080
curl http://192.168.50.20:8080
```

Both tests were successful.

## Root Cause

Two separate conditions prevented successful TCP/8080 communication.

### Primary Root Cause — Firewall Filtering

UFW's default incoming deny policy dropped the incoming TCP/8080 connection attempts because no applicable allow rule existed.

This produced the original connection timeout.

### Secondary Root Cause — Missing Service Listener

No application was listening on TCP/8080.

After the firewall permitted the connection attempts, Server02 returned TCP RST/ACK responses, exposing the second condition.

Both conditions had to be addressed to establish successful TCP and HTTP communication.

## Resolution

The following corrective actions were performed:

1. Temporarily permitted TCP/8080 traffic from Server01 through UFW.
2. Started a temporary Python HTTP server bound to 192.168.50.20:8080.
3. Retested TCP connectivity using Netcat.
4. Verified HTTP application communication using curl.
5. Analyzed the successful TCP and HTTP exchange using Wireshark.

The corrective actions restored the expected application behavior during the controlled troubleshooting exercise.

## Supplementary PCAP Analysis

The saved success capture was independently reviewed during portfolio documentation to verify the actual packet contents.

This supplementary analysis is separate from the original guided troubleshooting activities.

### Capture Details

| Field | Observed Value |
|---|---|
| Capture Filename | Scenario_01_TCP_HTTP_Success.pcap |
| Captured Packets | 12 |
| Capture Duration | 0.002635 seconds |
| Data-Link Type | Ethernet |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Application Protocol | HTTP |
| Client IPv4 Address | 192.168.50.10 |
| Server IPv4 Address | 192.168.50.20 |
| Client Source Port | 51178 |
| Server Destination Port | 8080 |
| HTTP Client | curl/8.5.0 |
| HTTP Server | SimpleHTTP/0.6 Python/3.12.3 |

The capture contains one successful TCP connection carrying an HTTP request and response.

The Netcat verification is documented in the original incident record but is not represented as a separate connection in this saved capture.

### Packet Sequence

Times are relative to the first captured packet.

Captured frame lengths and TCP payload lengths are expressed in bytes.

| Packet | Relative Time (ms) | Direction | TCP Flags | Frame Length | TCP Payload | Observed Behavior |
|---|---:|---|---|---:|---:|---|
| 1 | 0.000 | Client → Server | SYN | 74 | 0 | Connection initiation |
| 2 | 0.036 | Server → Client | SYN, ACK | 74 | 0 | Connection acknowledgement |
| 3 | 0.427 | Client → Server | ACK | 66 | 0 | TCP handshake completion |
| 4 | 0.427 | Client → Server | PSH, ACK | 147 | 81 | HTTP GET request |
| 5 | 0.456 | Server → Client | ACK | 66 | 0 | Request data acknowledgement |
| 6 | 1.623 | Server → Client | PSH, ACK | 222 | 156 | HTTP response headers |
| 7 | 1.654 | Server → Client | ACK | 1514 | 1448 | HTTP response body |
| 8 | 1.726 | Server → Client | FIN, PSH, ACK | 487 | 421 | Remaining response body and connection termination initiation |
| 9 | 1.777 | Client → Server | ACK | 66 | 0 | Response header acknowledgement |
| 10 | 1.777 | Client → Server | ACK | 66 | 0 | Additional response data acknowledgement |
| 11 | 2.621 | Client → Server | FIN, ACK | 66 | 0 | Remaining response acknowledgement and client connection termination |
| 12 | 2.635 | Server → Client | ACK | 66 | 0 | Final acknowledgement |

The packet sequence confirms successful connection establishment, HTTP data transfer, and orderly TCP connection termination.

Identical timestamps for packets 3 and 4, and packets 9 and 10, are recorded at the microsecond timestamp resolution of the saved capture.

### TCP Three-Way Handshake

Packets 1–3 establish the TCP connection.

| Packet | Flags | Raw Sequence Number | Raw Acknowledgement Number |
|---|---|---:|---:|
| 1 | SYN | 884694426 | 0 |
| 2 | SYN, ACK | 217082407 | 884694427 |
| 3 | ACK | 884694427 | 217082408 |

The acknowledgement values are consistent with TCP sequence number progression.

The SYN flag consumes one sequence number, even when the segment carries no application payload.

The acknowledgement field in the initial SYN is not significant because the ACK flag is not set.

The successful handshake confirms that TCP connection establishment was possible between the two hosts on port 8080 during the captured test.

It does not independently establish successful application-layer communication, which is verified separately through the HTTP exchange.

### HTTP Request Analysis

Packet 4 contains the following HTTP request:

```http
GET / HTTP/1.1
Host: 192.168.50.20:8080
User-Agent: curl/8.5.0
Accept: */*
```

Observed request characteristics:

| Field | Value |
|---|---|
| Request Method | GET |
| Requested Resource | / |
| HTTP Request Version | HTTP/1.1 |
| Host | 192.168.50.20:8080 |
| User-Agent | curl/8.5.0 |
| TCP Payload Length | 81 bytes |

The request confirms that the client progressed beyond TCP connection establishment and requested an application resource from the temporary HTTP server.

### HTTP Response Analysis

Packet 6 contains the HTTP response headers.

| Field | Value |
|---|---|
| HTTP Response Version | HTTP/1.0 |
| Status Code | 200 |
| Reason Phrase | OK |
| Server | SimpleHTTP/0.6 Python/3.12.3 |
| Content-Type | text/html; charset=utf-8 |
| Content-Length | 1869 bytes |
| Response Header Payload | 156 bytes |

The HTTP response body is distributed across packets 7 and 8.

| Packet | HTTP Body Bytes |
|---|---:|
| 7 | 1448 |
| 8 | 421 |
| Total | 1869 |

The combined response body length matches the advertised HTTP Content-Length.

The response confirms successful HTTP communication and delivery of the requested resource.

The client used HTTP/1.1 for its request, while the Python HTTP server returned an HTTP/1.0 response.

The returned resource was an HTML directory listing. Its contents are not reproduced in this documentation because they include unnecessary internal lab information.

### TCP Connection Termination

The server initiated connection termination in packet 8 while transmitting the final portion of the HTTP response body.

The client subsequently acknowledged the remaining server data and the server's FIN while sending its own FIN in packet 11.

The server acknowledged the client's FIN in packet 12.

| Packet | Relevant Raw Sequence or Acknowledgement Value |
|---|---:|
| 8 — Server sequence number | 217084012 |
| 11 — Client acknowledgement number | 217084434 |
| 11 — Client sequence number | 884694508 |
| 12 — Server acknowledgement number | 884694509 |

The client acknowledgement in packet 11 accounts for the final 421 bytes of server payload and the server's FIN, which consumes one additional sequence number.

The server acknowledgement in packet 12 accounts for the client's FIN.

The observed sequence is consistent with orderly TCP connection termination.

No TCP reset packets are present in the saved successful exchange.

### Observed Timing

| Measurement | Interval |
|---|---:|
| Initial SYN to SYN/ACK | 0.036 ms |
| Initial SYN to handshake completion | 0.427 ms |
| HTTP request to response headers | 1.196 ms |
| First to last captured packet | 2.635 ms |

These measurements represent observed intervals within the saved capture.

They are not treated as general network performance benchmarks or independent measurements of one-way network latency.

## Comparison of Troubleshooting Stages

| Condition | Observed TCP Behavior | Client Result | Supporting Host-Level Evidence |
|---|---|---|---|
| Firewall filtering | SYN attempts without an observed response | Connection timed out | UFW incoming deny policy and absence of an applicable allow rule |
| Firewall permitted, no listener | SYN followed by RST/ACK | Connection refused | No application listening on TCP/8080 |
| Firewall permitted, service listening | SYN, SYN/ACK, ACK followed by HTTP communication | Successful connection | Temporary Python HTTP server running |

The timeout and connection refusal stages are documented in the original incident record.

The available standalone PCAP independently supports the successful TCP and HTTP stage.

## Wireshark Display Filters

The following filters are applicable to reviewing the captured traffic and comparing the documented TCP behaviors.

### TCP/8080 Traffic

```wireshark
tcp.port == 8080
```

### Traffic Between Both Lab Servers

```wireshark
ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

### Initial TCP SYN Packets

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### TCP SYN/ACK Packets

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

### TCP Reset Packets

```wireshark
tcp.flags.reset == 1
```

### TCP Retransmissions

```wireshark
tcp.analysis.retransmission
```

### HTTP Requests

```wireshark
http.request
```

### Successful HTTP Responses

```wireshark
http.response.code == 200
```

### TCP Connection Termination

```wireshark
tcp.flags.fin == 1
```

### TCP Segments Carrying Payload

```wireshark
tcp.port == 8080 && tcp.len > 0
```

These filters are provided as supplementary analysis references.

Their inclusion does not imply that every filter was executed during the original guided exercise.

HTTP-specific filters require Wireshark to recognize the traffic as HTTP. If automatic protocol dissection does not occur, the appropriate Decode As configuration may be required.

## Post-Resolution Verification

| Verification Item | Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| Expected Private Network Path | Verified |
| Firewall Isolation | Successful |
| Missing Service Listener Identification | Confirmed |
| Temporary Service Availability | Successful |
| Netcat Connectivity Test | Successful |
| TCP Three-Way Handshake | Verified |
| HTTP GET Request | Verified |
| HTTP 200 OK Response | Verified |
| HTTP Response Body Transfer | Verified |
| TCP Connection Termination | Verified |

The combined host-level and packet-level evidence confirmed successful transport-layer and application-layer communication during the controlled test.

## Lab Cleanup

After testing was complete:

- The temporary Python HTTP server was stopped.
- The temporary UFW allow rule was removed.
- TCP/8080 connectivity was tested again.
- The connection returned to the expected timeout state.

The final timeout was an intentional result of restoring the original controlled lab configuration rather than an unsuccessful resolution.

## Supplementary Security Considerations

### Confidentiality

The captured HTTP response contains an HTML directory listing that exposes internal lab filenames and directory names.

The captured response does not contain the contents of the files referenced by the directory listing.

However, exposing directory names and filenames can disclose information about the host environment and its administrative activities.

The Python HTTP server was started without explicitly specifying a dedicated document root. This can make resources within its working directory accessible to permitted clients, subject to the server process's filesystem permissions.

HTTP also transmits application data without transport encryption.

These conditions were identified during supplementary portfolio review and are not evidence of unauthorized access or compromise.

### Integrity

The original packet capture is retained unchanged to preserve the recorded evidence.

Any sanitized or recreated publication artifact must be clearly identified and must not be represented as the unchanged original capture.

### Availability and Exposure Management

Temporary diagnostic services and firewall exceptions should be limited to the required interfaces, source addresses, ports, and testing duration.

The original incident documentation confirms that the temporary HTTP server was stopped and the temporary firewall rule was removed after testing.

No persistent availability impact was established by the documented exercise.

### Recommended Improvement

For future controlled testing, a dedicated directory containing only non-sensitive test resources would reduce unnecessary information exposure.

An example configuration would be:

```bash
python3 -m http.server 8080 \
  --bind 192.168.50.20 \
  --directory /path/to/dedicated-test-directory
```

This example is a supplementary security recommendation and was not part of the original incident resolution.

The original PCAP requires confidentiality and publication suitability review before being added to the public portfolio.

## Key Troubleshooting Findings

- Successful ICMP communication does not establish TCP service availability.
- An unanswered TCP SYN does not independently prove firewall filtering.
- A TCP reset can indicate a closed port or an active rejection mechanism.
- Firewall configuration and service listener inspection help distinguish these conditions.
- Multiple underlying conditions can prevent access to the same service.
- Successful TCP connection establishment does not independently verify application functionality.
- HTTP request and response analysis provides additional application-layer verification.
- Temporary diagnostic services should be restricted to appropriate interfaces and non-sensitive content.
- Controlled troubleshooting changes should be removed after testing when appropriate.

## Skills Demonstrated

- Structured network troubleshooting.
- IPv4 connectivity verification.
- Linux routing and neighbor table inspection.
- TCP connection behavior analysis.
- Firewall isolation.
- Service listener verification.
- tcpdump packet capture.
- Wireshark packet analysis.
- TCP sequence and acknowledgement number interpretation.
- HTTP request and response analysis.
- Transport-layer and application-layer verification.
- Evidence-based root-cause identification.
- Controlled configuration changes and cleanup.
- Technical incident documentation.

## Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #1 | TCP Connection Refused Analysis |
| Screenshot #2 | Successful TCP and HTTP Communication Verification |
| Scenario_01_TCP_HTTP_Success.pcap | Successful TCP and HTTP packet capture |

The screenshot descriptions and numbering follow the original portfolio documentation.

Standalone PCAP files for the timeout and connection refusal stages are not available in the current guided capture collection.

Those stages are supported by the original incident documentation and associated portfolio evidence.

Screenshot review and PCAP publication remain deferred.

## Final Status

The controlled troubleshooting exercise was completed successfully.

Both underlying conditions were identified and temporarily corrected, successful TCP and HTTP communication was verified, and the original lab configuration was restored.

Supplementary packet analysis confirmed the successful TCP and HTTP exchange and identified confidentiality considerations for portfolio publication review.

## Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
