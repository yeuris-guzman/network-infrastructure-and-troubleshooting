# INC-001 — TCP Service Unreachable

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-001 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Affected Device | Ubuntu-Server02 |
| Affected Service | TCP/8080 |
| Source Device | Ubuntu-Server01 |
| Primary Root Cause | UFW Firewall Filtering |
| Secondary Root Cause | Missing Application Listener |
| Tools | Linux, Netcat, tcpdump, Wireshark, UFW, curl |

This guided troubleshooting exercise demonstrates a structured investigation of an unreachable TCP service involving two separate underlying conditions.

The investigation combines Linux host-level diagnostics, firewall inspection, listening socket verification, packet analysis, and application-layer testing.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Source Device | Ubuntu-Server01 |
| Source IPv4 Address | 192.168.50.10/24 |
| Destination Device | Ubuntu-Server02 |
| Destination IPv4 Address | 192.168.50.20/24 |
| Internal Network | labnet |
| Internal Network Interface | enp0s8 |
| Destination TCP Port | 8080 |
| Host Firewall | UFW |
| Temporary Application | Python HTTP Server |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

---

## 1. Reported Issue

A TCP application expected to be available on Server02 at 192.168.50.20 on TCP port 8080 could not be reached from Server01 at 192.168.50.10.

Basic IPv4 connectivity remained operational, but the requested TCP service was unreachable.

The troubleshooting objectives were to:

- Verify basic network connectivity.
- Confirm the expected network path.
- Identify where TCP connection establishment was failing.
- Inspect destination service availability.
- Evaluate host-based firewall behavior.
- Isolate the underlying conditions preventing connectivity.
- Restore TCP and application-layer communication.
- Verify successful communication through packet analysis.
- Restore the original lab configuration after testing.

---

## 2. Initial Assessment

Server01 could successfully ping Server02.

However, testing TCP port 8080 resulted in a connection timeout.

### Initial Connectivity Test

The following command was executed on Server01:

```bash
nc -zv -w 3 192.168.50.20 8080
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `nc` | Execute the Netcat network utility |
| `-z` | Test connection availability without exchanging application data |
| `-v` | Enable verbose output |
| `-w 3` | Specify a three-second timeout |
| `192.168.50.20` | Specify Server02 as the destination |
| `8080` | Specify the destination TCP port |

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| TCP/8080 Connectivity | Failed |
| Netcat Result | Connection timed out |
| Application Availability | Not established |

Successful ICMP connectivity established basic IPv4 reachability between the two servers.

It did not independently establish TCP service availability or confirm that the host firewall permitted the requested traffic.

The difference between successful ICMP communication and unsuccessful TCP communication justified further transport-layer and host-level investigation.

---

## 3. Troubleshooting and Investigation

### Step 1 — Network Reachability and Path Verification

The investigation began by verifying that Server02 was reachable and that Server01 was using the expected network path.

The following commands were executed on Server01:

```bash
ping -c 2 192.168.50.20
ip neigh show 192.168.50.20
ip route get 192.168.50.20
```

### Command Interpretation

| Command | Purpose |
|---|---|
| `ping -c 2 192.168.50.20` | Verify basic IPv4 reachability |
| `ip neigh show 192.168.50.20` | Inspect neighbor resolution for Server02 |
| `ip route get 192.168.50.20` | Inspect the selected network path and source address |

### Observed Results

- Server02 responded successfully to ICMP Echo Requests.
- A neighbor entry for Server02 was present.
- Server01 selected the expected internal network interface, enp0s8.
- Server01 used source IPv4 address 192.168.50.10.

### Network Path

| Parameter | Observed Value |
|---|---|
| Destination IPv4 Address | 192.168.50.20 |
| Selected Interface | enp0s8 |
| Selected Source IPv4 Address | 192.168.50.10 |

The documented results confirmed that basic IPv4 reachability, neighbor resolution, and the selected internal network path were operational.

The investigation therefore continued toward TCP connection behavior, destination listener availability, and firewall policy.

---

### Step 2 — TCP Packet Capture

TCP/8080 traffic was captured on Server02 using:

```bash
sudo tcpdump -i enp0s8 -nn 'tcp port 8080'
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `tcpdump` | Capture and inspect network traffic |
| `-i enp0s8` | Select the internal network interface |
| `-nn` | Disable hostname and service-name resolution |
| `tcp port 8080` | Restrict captured traffic to TCP involving port 8080 |

### Observed Packet Behavior

The capture showed:

- TCP SYN packets arriving from Server01.
- Subsequent SYN retransmissions.
- No corresponding TCP response returning from Server02.

### Observed Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:8080

    SYN -------------------------->

          No response observed

    SYN retransmission ----------->

          No response observed
```

Capturing the incoming SYN packets on Server02 established that the connection attempts reached the destination's internal network interface.

However, packet arrival at the interface did not independently establish that the traffic was permitted through the host firewall or delivered to a listening application.

The missing response justified inspection of both firewall policy and service listener availability.

---

### Step 3 — Destination Listener Verification

The following command was executed on Server02:

```bash
sudo ss -lntp | grep :8080
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `ss` | Inspect socket information |
| `-l` | Display listening sockets |
| `-n` | Display numerical addresses and port numbers |
| `-t` | Display TCP sockets |
| `-p` | Display associated process information when available |
| `grep :8080` | Filter output containing the specified port text |

### Observed Result

No application or process was listening on TCP port 8080.

This established that the requested application service was unavailable.

However, a closed TCP port commonly generates a TCP reset when the connection attempt reaches the destination TCP stack.

The absence of a corresponding reset during the initial test indicated that another condition was affecting the connection attempt.

### Supplementary Diagnostic Reference

A more precise socket inspection command is:

```bash
sudo ss -lntp 'sport = :8080'
```

This directly selects listening TCP sockets associated with local port 8080.

This command is included as a supplementary diagnostic reference and is not presented as a command executed during the original guided exercise.

---

### Step 4 — UFW Firewall Inspection

Server02's UFW configuration was inspected.

The investigation established the following conditions:

| Firewall Parameter | Observed Condition |
|---|---|
| Default Incoming Policy | Deny |
| Applicable TCP/8080 Allow Rule | Not present |
| Tested Inbound Connection | Not permitted |

The original guided troubleshooting documentation identifies the UFW policy as the cause of the initial connection timeout.

The firewall was dropping the incoming TCP connection attempts before the destination TCP stack could return the expected response.

Two separate conditions were therefore identified:

1. The firewall did not permit the attempted TCP/8080 connection.
2. No application was listening on TCP/8080.

The exact UFW inspection command is not recorded in the original guided ticket and is not reconstructed as an executed command.

---

### Step 5 — Firewall and Listener Isolation

To distinguish firewall filtering from the missing application listener, a temporary source-specific UFW exception was added on Server02.

### Temporary Firewall Exception

| Parameter | Configuration |
|---|---|
| Permitted Source | 192.168.50.10 |
| Destination Service Port | 8080 |
| Transport Protocol | TCP |
| Purpose | Isolate firewall behavior from listener availability |
| Scope | Temporary controlled diagnostic change |

The exact firewall rule-addition command is not recorded in the original guided ticket.

No application was started on TCP port 8080 at this stage.

Server01 repeated the TCP connectivity test:

```bash
nc -zv -w 3 192.168.50.20 8080
```

### Observed Result

The connection behavior changed from:

```text
Connection timed out
```

To:

```text
Connection refused
```

A new packet capture showed:

```text
SYN
RST, ACK
```

### Observed Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:8080

    SYN -------------------------->

        <------------------ RST, ACK

    Connection refused
```

The TCP reset demonstrated that Server02 was now responding to the connection attempt.

The previously identified absence of a listening application explained the connection refusal under the controlled firewall conditions.

This isolated the two underlying conditions and demonstrated that permitting traffic through a firewall does not independently establish application availability.

---

### Step 6 — Temporary Application Deployment

A temporary Python HTTP server was started on Server02:

```bash
python3 -m http.server 8080 --bind 192.168.50.20
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `python3` | Execute the Python interpreter |
| `-m http.server` | Run Python's built-in HTTP server module |
| `8080` | Specify the listening TCP port |
| `--bind 192.168.50.20` | Bind the service to Server02's internal IPv4 address |

The temporary service provided a listening application on TCP port 8080.

Binding the service to the internal IPv4 address restricted its listening address to the intended lab network interface address.

The temporary source-specific firewall exception remained in place during testing.

This created the required conditions for successful TCP and HTTP communication between the two servers.

---

## 4. Root Cause Analysis

### Root Cause 1 — Host-Based Firewall Filtering

Server02's UFW configuration used a default incoming deny policy without an applicable rule permitting the tested TCP/8080 connection.

As a result, the incoming TCP connection attempts were silently dropped.

### Supporting Evidence

- Basic IPv4 connectivity remained operational.
- Server01 selected the expected internal network path.
- TCP SYN packets reached Server02's internal interface.
- No corresponding TCP response was observed.
- UFW did not contain an applicable TCP/8080 allow rule.
- The connection changed from timeout to refusal after the temporary firewall exception was added.

The firewall filtering condition explained the original connection timeout.

---

### Root Cause 2 — Missing Application Listener

No application was listening on Server02's TCP port 8080.

Once the temporary firewall exception permitted the connection attempt, Server02 returned a TCP reset.

### Supporting Evidence

- Listening socket inspection identified no application on TCP/8080.
- The temporary firewall exception changed the client result to connection refused.
- Packet analysis identified SYN followed by RST/ACK.
- Starting the temporary HTTP server enabled successful TCP and HTTP communication.

The missing application listener explained the connection refusal after firewall filtering was isolated.

### Root Cause Summary

| Condition | Resulting Behavior |
|---|---|
| Firewall blocked the connection attempt | Connection timed out |
| Firewall permitted the attempt, but no listener existed | Connection refused |
| Firewall permitted the attempt and a listener was available | Successful TCP and HTTP communication |

The investigation established that multiple underlying conditions prevented access to the same requested service.

---

## 5. Resolution

Both underlying conditions were temporarily corrected within the controlled lab.

### Firewall Resolution

A temporary source-specific UFW rule was added to permit TCP/8080 from Server01.

This allowed the tested connection attempts to reach Server02's TCP stack.

### Service Resolution

A temporary Python HTTP server was started:

```bash
python3 -m http.server 8080 --bind 192.168.50.20
```

The temporary service provided an available listening application on the requested TCP port.

### Resolution Scope

The changes were performed for controlled troubleshooting and verification.

They were not intended to establish a permanent production HTTP service or permanently modify the established firewall baseline.

---

## 6. Post-Resolution Connectivity Testing

### TCP Connectivity Verification

Server01 repeated the Netcat connectivity test:

```bash
nc -zv -w 3 192.168.50.20 8080
```

The connection succeeded.

This established that TCP connection establishment was operational after both underlying conditions were temporarily corrected.

### HTTP Application Verification

Server01 also executed:

```bash
curl http://192.168.50.20:8080
```

The HTTP request succeeded.

Successful HTTP communication provided application-layer verification beyond the successful TCP connectivity test.

### Verification Results

| Test | Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| TCP/8080 Connectivity | Successful |
| Temporary Application Availability | Successful |
| HTTP Request | Successful |
| HTTP Response | HTTP 200 OK |

---

## 7. Wireshark Packet Analysis

The original guided troubleshooting documentation records three distinct TCP behaviors observed during the investigation.

### Stage 1 — Firewall Filtering and Timeout

| Observed Event | Result |
|---|---|
| Initial TCP SYN | Observed |
| SYN Retransmission | Observed |
| Corresponding SYN/ACK | Not observed |
| Corresponding RST | Not observed |
| Client Result | Connection timed out |

The initial TCP connection attempts received no corresponding response.

The documented firewall policy established the controlled lab-specific cause of this behavior.

---

### Stage 2 — Firewall Permitted, No Listener

| Observed Event | Result |
|---|---|
| Initial TCP SYN | Observed |
| Corresponding RST/ACK | Observed |
| Successful TCP Handshake | Not established |
| Client Result | Connection refused |

The reset response demonstrated explicit rejection rather than silent filtering.

The documented absence of a listening application established the controlled lab-specific explanation.

---

### Stage 3 — Successful TCP and HTTP Communication

After the temporary firewall exception and HTTP server were in place, Wireshark confirmed successful TCP connection establishment and HTTP request/response communication.

### Documented Protocol Progression

| Stage | Direction | Observed Behavior |
|---|---|---|
| 1 | Server01 to Server02 | TCP SYN |
| 2 | Server02 to Server01 | TCP SYN/ACK |
| 3 | Server01 to Server02 | TCP ACK |
| 4 | Server01 to Server02 | GET / HTTP/1.1 |
| 5 | Server02 to Server01 | HTTP/1.0 200 OK |

These stages represent the documented protocol progression rather than a complete packet-by-packet reconstruction of the saved capture.

### Successful Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:8080

    SYN -------------------------->

        <------------------ SYN, ACK

    ACK -------------------------->

    GET / HTTP/1.1 --------------->

        <----------- HTTP/1.0 200 OK
```

The documented sequence establishes successful transport-layer connection establishment followed by successful HTTP application communication.

---

## 8. TCP Three-Way Handshake Analysis

The successful connection demonstrated the standard TCP three-way handshake.

| Stage | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Initiate connection establishment |
| 2 | SYN, ACK | Acknowledge the client's SYN and synchronize the server's sequence number |
| 3 | ACK | Acknowledge the server's SYN and complete connection establishment |

### Sequence and Acknowledgment Principles

A TCP SYN consumes one sequence number.

For a conventional handshake without application data in the SYN segments:

```text
Client initial sequence number: X
Server initial sequence number: Y

Client SYN:
SEQ = X

Server SYN/ACK:
SEQ = Y
ACK = X + 1

Client ACK:
SEQ = X + 1
ACK = Y + 1
```

This example illustrates standard TCP sequence and acknowledgment behavior.

The exact raw sequence numbers, acknowledgment numbers, client source port, and individual packet measurements are not reproduced as verified observations because they require inspection of the original PCAP.

Successful TCP connection establishment confirms transport-layer connectivity.

It does not independently establish that the requested application responds correctly.

---

## 9. HTTP Request and Response Analysis

### Documented HTTP Request

```http
GET / HTTP/1.1
```

| Request Field | Documented Value |
|---|---|
| HTTP Method | GET |
| Requested Resource | / |
| HTTP Version | HTTP/1.1 |

The request demonstrates that Server01 attempted to retrieve the root resource from the temporary HTTP server.

### Documented HTTP Response

```http
HTTP/1.0 200 OK
```

| Response Field | Documented Value |
|---|---|
| HTTP Version | HTTP/1.0 |
| Status Code | 200 |
| Reason Phrase | OK |

The HTTP response indicates that the temporary server successfully handled the request.

The client used HTTP/1.1 for its request, while the server returned an HTTP/1.0 response.

### Evidence Scope

The original guided troubleshooting documentation confirms the successful HTTP request and response.

The following additional details require original PCAP verification:

- Exact HTTP request headers.
- Exact curl version.
- Exact HTTP server identification header.
- Exact Python software version.
- Content-Type and Content-Length values.
- HTTP response body length.
- HTTP response body segmentation.
- Directory-listing contents.
- Complete response body transfer.

These details are not presented as independently verified packet observations.

---

## 10. TCP Connection Termination and Timing Context

### TCP Connection Termination

TCP endpoints can use FIN and ACK flags to perform orderly connection termination.

TCP resets can indicate connection rejection or abrupt termination, depending on the surrounding connection state.

A FIN consumes one TCP sequence number.

The original guided troubleshooting documentation establishes successful connection establishment and HTTP communication.

It does not establish the complete packet-by-packet TCP termination sequence.

The exact FIN and ACK progression and total reset count within the successful capture require raw PCAP verification.

### Packet Timing

Packet timestamps can be used to measure observed intervals such as:

- Initial SYN to SYN/ACK.
- TCP handshake completion.
- HTTP request to response.
- First to last captured packet.

These measurements represent intervals observed at the capture location.

They do not independently establish one-way network latency or isolated application processing time.

The exact packet timestamps, handshake duration, HTTP response interval, and total capture duration are not reproduced as verified measurements because the original PCAP requires separate inspection.

---

## 11. Comparison of Troubleshooting Stages

| Condition | Firewall Filtering | Firewall Permitted, No Listener | Firewall Permitted, Service Listening |
|---|---|---|---|
| Basic IPv4 Reachability | Operational | Operational | Operational |
| Applicable Firewall Permission | Absent | Present | Present |
| Application Listener | Absent | Absent | Present |
| Initial TCP SYN | Observed | Observed | Observed |
| SYN Retransmission | Observed | Not established as part of the documented sequence | Not established as part of the documented sequence |
| TCP Reset | No corresponding response observed | RST/ACK observed | Total reset count requires PCAP verification |
| Successful TCP Handshake | No | No | Yes |
| Successful HTTP Communication | No | No | Yes |
| Client Result | Connection timed out | Connection refused | Successful connection |

The three stages demonstrate how firewall policy and destination service availability independently affect TCP connection behavior.

The documented packet sequences provide supporting evidence for each stage of the controlled investigation.

---

## 12. Wireshark Display Filters

The following ten filters provide supplementary references for reviewing TCP/8080 traffic and comparing the documented connection behaviors.

| Display Filter | Purpose |
|---|---|
| `tcp.port == 8080` | Display TCP traffic involving port 8080 |
| `ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display IP traffic involving both lab servers |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display initial SYN packets and retransmitted SYN packets without ACK |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display TCP SYN/ACK packets |
| `tcp.flags.reset == 1` | Display TCP packets with the RST flag set |
| `tcp.analysis.retransmission` | Display packets identified by Wireshark as TCP retransmissions |
| `http.request` | Display decoded HTTP requests |
| `http.response.code == 200` | Display decoded HTTP responses with status code 200 |
| `tcp.flags.fin == 1` | Display TCP packets with the FIN flag set |
| `tcp.port == 8080 && tcp.len > 0` | Display TCP segments involving port 8080 that contain payload data |

These filters are provided as supplementary analysis references.

Their inclusion does not imply that every filter was executed during the original guided troubleshooting exercise.

Wireshark's retransmission classification is generated by its TCP analysis engine and is not an actual TCP header flag.

HTTP-specific filters require Wireshark to recognize the traffic as HTTP.

If automatic protocol dissection does not occur, the appropriate Decode As configuration may be required.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## 13. Post-Resolution Verification

| Verification Item | Documented Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| Expected Internal Network Path | Verified |
| Neighbor Resolution | Verified |
| Incoming TCP Connection Attempts | Observed |
| Firewall Filtering Identification | Confirmed |
| Missing Service Listener Identification | Confirmed |
| Temporary Firewall Exception | Applied |
| Firewall and Listener Isolation | Successful |
| Temporary Application Availability | Successful |
| Netcat Connectivity Test | Successful |
| TCP Three-Way Handshake | Verified |
| HTTP GET Request | Verified |
| HTTP 200 OK Response | Verified |

The combined host-level and packet-level evidence confirmed successful transport-layer and application-layer communication during the controlled test.

Complete HTTP body transfer, exact packet measurements, and TCP connection termination details require separate raw PCAP verification.

---

## 14. Lab Cleanup

After completing the controlled troubleshooting exercise:

- The temporary Python HTTP server was stopped.
- The temporary UFW allow rule was removed.
- TCP/8080 connectivity was tested again.
- The connection returned to the expected timeout state.

### Final Lab Conditions

| Component | Final Condition |
|---|---|
| Temporary HTTP Server | Stopped |
| Temporary Firewall Exception | Removed |
| TCP/8080 Connectivity | Expected timeout |
| Original Controlled Lab Configuration | Restored |

The exact firewall rule-removal command is not recorded in the original guided ticket.

The final timeout was an intentional result of restoring the original controlled lab configuration.

It does not represent an unsuccessful troubleshooting resolution.

The underlying conditions had already been identified, temporarily corrected, and successfully verified before cleanup.

---

## 15. Supplementary Security Considerations

### Confidentiality

The temporary Python HTTP server was started without explicitly specifying a dedicated document root.

By default, Python's built-in HTTP server serves resources from its working directory unless an alternative directory is specified.

Depending on the available resources and filesystem permissions, this can expose directory listings, filenames, directory names, or file contents to permitted clients.

The previous repository analysis identified a potential directory-listing exposure concern associated with the successful HTTP capture.

The original PCAP must be inspected before determining the exact information contained within the HTTP response.

HTTP also transmits application data without transport encryption.

No unauthorized access or compromise is established by the documented controlled exercise.

### Integrity

Original packet captures should be preserved as evidence.

Any sanitized or recreated publication artifact should be clearly identified and must not be represented as an unchanged original capture.

The binary integrity and preservation status of the original PCAP have not been independently established during the current documentation review.

### Availability and Exposure Management

Temporary diagnostic services and firewall exceptions should be restricted to the required:

- Listening addresses.
- Source addresses.
- Destination ports.
- Transport protocols.
- Testing duration.

The documented exercise used a source-specific firewall exception and bound the temporary HTTP service to Server02's internal IPv4 address.

The original guided troubleshooting documentation confirms that the temporary service and firewall exception were removed after testing.

No persistent availability impact is established by the documented exercise.

### Recommended Improvement

For future controlled testing, use a dedicated directory containing only non-sensitive test resources.

Example:

```bash
python3 -m http.server 8080 \
  --bind 192.168.50.20 \
  --directory /path/to/dedicated-test-directory
```

Replace the directory placeholder with an appropriate existing test directory.

This configuration would reduce unnecessary information exposure during controlled HTTP testing.

It is a supplementary security recommendation and was not part of the original guided incident resolution.

The original PCAP requires confidentiality, integrity, and publication suitability review before public release.

---

## 16. Key Troubleshooting Findings

- Successful ICMP communication does not independently establish TCP service availability.
- Network path verification helps distinguish basic connectivity failures from transport-layer and application-layer problems.
- Incoming SYN packets captured on a destination interface do not independently establish that the host firewall permitted them.
- An unanswered TCP SYN does not independently prove firewall filtering.
- TCP SYN retransmissions indicate that the initiating endpoint continued attempting connection establishment.
- A TCP reset can indicate a closed destination port or another active rejection mechanism.
- Firewall inspection and listening socket verification help distinguish these conditions.
- Multiple underlying conditions can prevent access to the same service.
- Permitting traffic through a firewall does not create a listening application.
- Successful TCP connection establishment does not independently verify application functionality.
- HTTP request and response analysis provides additional application-layer verification.
- Temporary diagnostic services should be restricted to appropriate listening addresses and non-sensitive content.
- Controlled troubleshooting changes should be removed after testing when appropriate.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 17. Skills Demonstrated

- Structured network troubleshooting.
- IPv4 connectivity verification.
- Linux routing inspection.
- Linux neighbor table inspection.
- TCP connection behavior analysis.
- TCP SYN retransmission interpretation.
- TCP reset and connection refusal analysis.
- Host-based firewall inspection.
- Firewall and application listener isolation.
- Linux listening socket verification.
- Source-restricted firewall access.
- Netcat connectivity testing.
- tcpdump packet capture.
- Wireshark packet analysis.
- TCP three-way handshake analysis.
- HTTP request and response analysis.
- Transport-layer connectivity verification.
- Application-layer service verification.
- Evidence-based root-cause identification.
- Controlled configuration changes.
- Temporary service deployment.
- Post-resolution verification.
- Lab configuration restoration.
- Structured troubleshooting ticket documentation.

---

## 18. Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #1 | TCP Connection Refused Analysis |
| Screenshot #2 | Successful TCP and HTTP Communication Verification |
| `Scenario_01_TCP_HTTP_Success.pcap` | Successful TCP and HTTP packet capture |

The screenshot descriptions and numbering follow the existing portfolio documentation.

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and Updated |
| Screenshot #1 | Visual verification pending |
| Screenshot #2 | Visual verification pending |
| Successful TCP/HTTP PCAP | Raw packet verification pending |
| PCAP Confidentiality Review | Pending |
| PCAP Publication Suitability | Pending |

No raw PCAP or PCAPNG files were present in the supplied ZIP archives during the current documentation review.

The availability of separate standalone captures for the timeout and connection refusal stages has not been independently established.

Those stages remain supported by the original guided troubleshooting documentation.

Screenshot and PCAP publication remain subject to the separate evidence verification process.

---

## 19. Source Documentation

This ticket is based on the original Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`

The original guided troubleshooting document establishes:

- The reported TCP service connectivity failure.
- The initial connectivity symptoms.
- The documented Linux diagnostic commands.
- The expected internal network path.
- The incoming TCP SYN observations.
- The missing application listener.
- The UFW firewall condition.
- The temporary source-specific firewall exception.
- The connection refusal and RST/ACK response.
- The temporary Python HTTP server deployment.
- The successful Netcat and curl tests.
- The successful TCP three-way handshake.
- The successful HTTP request and response.
- The two underlying conditions.
- The controlled resolution.
- The final cleanup and expected timeout.

Standard protocol explanations, supplementary display filters, diagnostic references, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

Exact packet-specific measurements requiring raw PCAP verification are not presented as independently verified evidence.

---

## 20. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-001 — HTTP Success](../foundational-exercises/FND-001-http-success.md)
- [FND-006 — TCP Timeout](../foundational-exercises/FND-006-tcp-timeout.md)
- [FND-007 — TCP Reset](../foundational-exercises/FND-007-tcp-reset.md)
- [Linux and Wireshark Troubleshooting](../README.md)

---

## 21. Final Status

**Ticket Status:** Completed — Resolution Verified

**Classification:** Guided Troubleshooting

**Environment:** Controlled Linux Homelab

**Primary Root Cause:** UFW firewall filtering

**Secondary Root Cause:** Missing TCP/8080 application listener

**TCP Connectivity Restoration:** Successful

**HTTP Application Verification:** Successful

**Temporary Firewall Exception Cleanup:** Completed

**Temporary Service Cleanup:** Completed

**Original Lab Configuration:** Restored

**Technical Outcome:** Both underlying conditions were identified and temporarily corrected. Successful TCP connection establishment and HTTP application communication were verified before the original controlled lab configuration was restored.

This ticket demonstrates structured, evidence-based troubleshooting across network connectivity, transport-layer communication, host-based firewall policy, and application availability.

It represents a completed guided homelab troubleshooting exercise rather than an independent or production incident.
