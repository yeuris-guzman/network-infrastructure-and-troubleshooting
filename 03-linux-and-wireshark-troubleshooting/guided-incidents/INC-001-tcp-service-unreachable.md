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
| Tools | Linux, Netcat, tcpdump, Wireshark, UFW, Python, curl |

This guided troubleshooting ticket demonstrates a structured investigation of an unreachable TCP service involving two separate underlying conditions.

The investigation combines Linux host-level diagnostics, firewall inspection, listening socket verification, packet analysis, and application-layer testing.

Both underlying conditions were identified and temporarily corrected. Successful TCP and HTTP communication was verified before the original lab configuration was restored.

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

Both virtual machines operate within the same private IPv4 subnet:

    192.168.50.0/24

### Communication Path

    Ubuntu-Server01
    192.168.50.10
            |
       Internal Network
            |
    Ubuntu-Server02
    192.168.50.20:8080

---

## 1. Reported Issue

A TCP application expected to be available on Server02 at 192.168.50.20 on TCP port 8080 could not be reached from Server01 at 192.168.50.10.

Basic IPv4 connectivity remained operational, but the requested TCP service was unreachable.

### Troubleshooting Objectives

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

## 2. Initial Symptoms

Server01 could successfully ping Server02.

However, testing TCP port 8080 resulted in a connection timeout.

### Documented Connectivity Test

Device: Ubuntu-Server01

```bash
nc -zv -w 3 192.168.50.20 8080
```

### Command Breakdown

| Component | Purpose |
|---|---|
| nc | Execute the Netcat network utility |
| -z | Test connection availability without application data transfer |
| -v | Enable verbose output |
| -w 3 | Specify a three-second timeout |
| 192.168.50.20 | Specify Server02 as the destination |
| 8080 | Specify the destination TCP port |

### Documented Result

```text
Connection timed out
```

### Initial Findings

| Verification Item | Observed Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| TCP/8080 Connectivity | Failed |
| Netcat Result | Connection timed out |
| Application Availability | Not established |

Successful ICMP communication established basic IPv4 reachability between the two servers.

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

### Why These Checks Were Necessary

Verifying basic connectivity and the selected network path helped establish that the problem was not a complete loss of communication between the servers.

The neighbor table inspection helped verify local address resolution.

The routing inspection confirmed that Server01 selected the intended internal network interface and source IPv4 address.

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
| sudo | Execute with elevated privileges |
| tcpdump | Capture and inspect network traffic |
| -i enp0s8 | Select the internal network interface |
| -nn | Disable hostname and service-name resolution |
| tcp port 8080 | Restrict captured traffic to TCP involving port 8080 |

### Observed Packet Behavior

The original guided documentation records:

- TCP SYN packets arriving from Server01.
- Subsequent SYN retransmission behavior.
- No corresponding TCP response returning from Server02.

### Observed Communication Flow

```text
Server01                  Server02

    SYN --------------------->

        No response observed

    SYN retransmission ------>

        No response observed
```

### Why Capture Traffic on Server02?

Capturing incoming SYN packets on Server02 established that the connection attempts reached the destination's internal network interface.

This helped distinguish packets that failed to reach the destination from packets that arrived but did not receive a response.

Packet arrival at an interface does not independently establish that the traffic was permitted through the host firewall or delivered to a listening application.

The missing response justified inspection of both firewall policy and destination listener availability.

---

### Step 3 — Destination Listener Verification

The following command was executed on Server02:

```bash
sudo ss -lntp | grep :8080
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| ss | Inspect socket information |
| -l | Display listening sockets |
| -n | Display numerical addresses and port numbers |
| -t | Display TCP sockets |
| -p | Display associated process information when available |
| Pipe operator | Pass output to another command |
| grep :8080 | Filter output containing the specified port text |

### Observed Result

No application or process was listening on TCP port 8080.

### Interpretation

This established that the requested application service was unavailable.

However, a closed TCP port commonly generates a TCP reset when the connection attempt reaches the destination TCP stack.

The absence of a corresponding reset during the initial test indicated that another condition was affecting the connection attempt.

### Supplementary Diagnostic Reference

A more precise socket inspection command is:

```bash
sudo ss -lntp 'sport = :8080'
```

This directly selects listening TCP sockets associated with local port 8080.

It is included as a supplementary diagnostic reference rather than a command confirmed to have been executed during the original guided ticket.

---

### Step 4 — UFW Firewall Inspection

Server02's UFW configuration was inspected.

UFW stands for Uncomplicated Firewall.

It is a Linux firewall management utility used to configure host-based packet filtering.

### Observed Firewall Conditions

| Firewall Parameter | Observed Condition |
|---|---|
| Default Incoming Policy | Deny |
| Applicable TCP/8080 Allow Rule | Not present |
| Tested Inbound Connection | Blocked |

The original guided troubleshooting documentation identifies the UFW policy as the cause of the initial connection timeout.

The firewall was dropping the incoming TCP connection attempts.

Two separate conditions were therefore identified:

1. The firewall did not permit the attempted TCP/8080 connection.
2. No application was listening on TCP/8080.

The exact UFW inspection command is not recorded in the original guided ticket.

### Supplementary Firewall Inspection Commands

```bash
sudo ufw status verbose
```

Displays firewall status, configured rules, and default policies.

```bash
sudo ufw status numbered
```

Displays configured firewall rules with associated rule numbers.

These commands are reusable diagnostic references and are not presented as independently confirmed original commands for this ticket.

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

### Supplementary Equivalent Rule

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

This command illustrates the source-specific firewall permission described in the original guided documentation.

The same command is documented in the related foundational TCP reset exercise.

It is not presented as an independently verified command from this specific guided ticket.

### Why Use a Source-Specific Rule?

The temporary firewall exception permitted the required traffic specifically from Server01.

This limited the scope of the diagnostic change rather than unnecessarily allowing TCP/8080 traffic from every possible source.

### Controlled Listener Condition

No application was started on TCP port 8080 at this stage.

The destination listener state remained unchanged.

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
Server01                  Server02

    SYN --------------------->

        <------------- RST, ACK

    Connection refused
```

### Interpretation

The TCP reset demonstrated that a corresponding rejection response was now being received.

The documented absence of a listening application explained the connection refusal under the controlled firewall conditions.

A reset alone does not independently distinguish a closed destination port from an active firewall rejection.

The listener inspection, firewall inspection, and controlled configuration change support the documented closed-port diagnosis.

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
| python3 | Execute the Python interpreter |
| -m http.server | Run Python's built-in HTTP server module |
| 8080 | Specify the listening TCP port |
| --bind 192.168.50.20 | Bind the service to Server02's internal IPv4 address |

### Why a Python HTTP Server Was Used

Python's built-in HTTP server provided a temporary listening application without requiring the deployment of a permanent web service.

It also enabled application-layer verification using an HTTP client.

Binding the service to Server02's internal IPv4 address restricted its listening address to the intended lab network address.

The temporary source-specific firewall exception remained in place during testing.

This created the required conditions for successful TCP and HTTP communication between the two servers.

### Security Limitation

Binding a service to an internal IPv4 address does not restrict which files the service makes available.

The original command did not specify a dedicated document root.

The resulting directory-listing exposure is addressed in the security considerations section of this ticket.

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

### Why curl Was Used

Netcat established that the destination TCP port could accept a connection.

However, successful TCP connection establishment does not independently establish that an application can process a request correctly.

curl generated an actual HTTP request and received an HTTP response.

This provided application-layer verification beyond the successful TCP connectivity test.

### Verification Results

| Test | Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| TCP/8080 Connectivity | Successful |
| Temporary Application Availability | Successful |
| HTTP Request | Successful |
| HTTP Response | HTTP 200 OK |

The supplied successful PCAP corresponds to the HTTP transaction.

It does not independently contain the separate Netcat connectivity test.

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

The documented firewall policy establishes the controlled lab-specific explanation.

### Stage 2 — Firewall Permitted, No Listener

| Observed Event | Result |
|---|---|
| Initial TCP SYN | Observed |
| Corresponding RST/ACK | Observed |
| Successful TCP Handshake | Not established |
| Client Result | Connection refused |

The reset response demonstrated explicit rejection rather than silent filtering.

The documented absence of a listening application and the controlled firewall conditions support the closed-port explanation.

### Stage 3 — Successful TCP and HTTP Communication

After the temporary firewall exception and HTTP server were in place, Wireshark confirmed successful TCP connection establishment and HTTP request/response communication.

The documented progression was:

```text
SYN
SYN, ACK
ACK
GET / HTTP/1.1
HTTP/1.0 200 OK
```

Subsequent raw PCAP verification additionally established the complete captured HTTP response body and TCP connection termination.

### Evidence Scope

The supplied guided PCAP represents the successful TCP and HTTP communication stage.

The initial timeout and refusal stages remain supported by the original guided documentation and related foundational packet analysis evidence.

No separate standalone guided timeout or guided reset PCAP is attributed to this ticket.

---

## 8. Verified Raw Packet Capture

### Historical Capture Filename

    scenario01-tcp-success.pcap

### Standardized Portfolio Filename

    Scenario_01_TCP_HTTP_Success.pcap

### Actual Supplied Filename

    Scenario_01_TCP_HTTP_Success(1).pcap

### Verified Capture Details

| Attribute | Verified Value |
|---|---|
| File Format | Classic PCAP |
| File Size | 3,130 bytes |
| Captured Packet Records | 12 |
| Link-Layer Protocol | Ethernet |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Application Protocol | HTTP |
| Client IPv4 Address | 192.168.50.10 |
| Client TCP Port | 51178 |
| Server IPv4 Address | 192.168.50.20 |
| Server TCP Port | 8080 |
| Capture Duration | 0.002635 seconds |
| Capture Duration in Milliseconds | 2.635 ms |
| HTTP Request | GET / HTTP/1.1 |
| HTTP Response | HTTP/1.0 200 OK |
| HTTP Response Body | 1,869 bytes |
| TCP Connection Termination | FIN/ACK exchange |

All 12 raw packet records were directly inspected during subsequent portfolio verification.

The supplied PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original supplied file.

Byte-for-byte equivalence with a separately retained historical capture has not been established.

### Capture Command Scope

The original guided ticket documents the tcpdump command used during the initial investigation.

The exact command used to save this specific successful PCAP is not independently established.

---

## 9. Complete TCP Packet Sequence

### Verified Packet Sequence

| Packet | Direction | TCP Flags | TCP Payload |
|---|---|---|---|
| 1 | Client to Server | SYN | 0 bytes |
| 2 | Server to Client | SYN, ACK | 0 bytes |
| 3 | Client to Server | ACK | 0 bytes |
| 4 | Client to Server | PSH, ACK | 81 bytes |
| 5 | Server to Client | ACK | 0 bytes |
| 6 | Server to Client | PSH, ACK | 156 bytes |
| 7 | Server to Client | ACK | 1,448 bytes |
| 8 | Server to Client | FIN, PSH, ACK | 421 bytes |
| 9 | Client to Server | ACK | 0 bytes |
| 10 | Client to Server | ACK | 0 bytes |
| 11 | Client to Server | FIN, ACK | 0 bytes |
| 12 | Server to Client | ACK | 0 bytes |

### Packet Interpretation

| Packet | Purpose |
|---|---|
| 1 | Initiate TCP connection |
| 2 | Respond to connection request |
| 3 | Complete TCP handshake |
| 4 | Send HTTP GET request |
| 5 | Acknowledge request |
| 6 | Send HTTP response headers |
| 7 | Send first portion of HTTP response body |
| 8 | Send remaining response body and server FIN |
| 9 | Acknowledge response headers |
| 10 | Acknowledge additional response data |
| 11 | Acknowledge remaining data and server FIN; send client FIN |
| 12 | Acknowledge client FIN |

### Protocol Distribution

| Protocol | Captured Frames |
|---|---|
| Ethernet | 12 |
| IPv4 | 12 |
| TCP | 12 |

HTTP application data is carried within TCP segments.

The HTTP response spans multiple TCP segments.

The number of frames displayed as HTTP in Wireshark may depend on protocol dissection and TCP reassembly settings.

---

## 10. TCP Three-Way Handshake Analysis

The first three packets establish successful TCP connection establishment.

### Packet 1 — SYN

Server01 initiated the connection:

    192.168.50.10:51178
            |
           SYN
            |
    192.168.50.20:8080

### Packet 2 — SYN/ACK

Server02 acknowledged the initial SYN and returned its own SYN.

### Packet 3 — ACK

Server01 acknowledged Server02's SYN.

This completed the normal TCP three-way handshake.

### Verified Raw TCP Sequence Numbers

| Packet | Sequence Number | Acknowledgment Number |
|---|---|---|
| 1 — SYN | 884694426 | 0 |
| 2 — SYN/ACK | 217082407 | 884694427 |
| 3 — ACK | 884694427 | 217082408 |

### Client SYN Acknowledgment

    884694426 + 1 = 884694427

Server02's SYN/ACK correctly acknowledges the client's initial SYN.

### Server SYN Acknowledgment

    217082407 + 1 = 217082408

Server01's final ACK correctly acknowledges the server's SYN.

A SYN consumes one position in TCP sequence space even when it carries no application payload.

The initial SYN has an acknowledgment field of zero, but its ACK flag is not set.

### Raw Versus Relative Sequence Numbers

Wireshark commonly displays relative TCP sequence numbers to simplify analysis.

The values documented above are raw TCP header values verified directly from the supplied PCAP.

### Transport-Layer Conclusion

The three-way handshake establishes successful TCP connection establishment between the captured endpoints.

It does not independently establish successful HTTP application communication.

The subsequent HTTP request and response provide that additional verification.

---

## 11. HTTP Request Analysis

Packet 4 contains the plaintext HTTP request generated by curl.

### Verified HTTP Request

```http
GET / HTTP/1.1
Host: 192.168.50.20:8080
User-Agent: curl/8.5.0
Accept: */*
```

### Request Details

| Field | Verified Value |
|---|---|
| HTTP Method | GET |
| Requested Resource | / |
| HTTP Version | HTTP/1.1 |
| Host | 192.168.50.20:8080 |
| Client Software | curl/8.5.0 |
| TCP Payload Length | 81 bytes |

### HTTP GET

The GET method requests a representation of the specified resource.

In this exercise, the requested resource was the root path of the temporary Python HTTP server.

### Host Header

The Host header identifies the requested server authority.

The observed Host header includes Server02's IPv4 address and TCP port 8080.

### User-Agent Header

The User-Agent header identifies the client software associated with the request.

The captured request identifies curl version 8.5.0.

### Application-Layer Significance

The request confirms that application data was transmitted after successful TCP connection establishment.

This is stronger verification than relying exclusively on a successful TCP port test.

---

## 12. HTTP Response Analysis

Packet 6 contains the plaintext HTTP response headers.

### Verified HTTP Response

```http
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Date: Fri, 11 Sep 2026 19:51:19 GMT
Content-type: text/html; charset=utf-8
Content-Length: 1869
```

### Response Details

| Field | Verified Value |
|---|---|
| HTTP Version | HTTP/1.0 |
| Status Code | 200 |
| Reason Phrase | OK |
| Server Software | SimpleHTTP/0.6 |
| Python Version | 3.12.3 |
| Content Type | text/html |
| Character Encoding | UTF-8 |
| Advertised Content Length | 1,869 bytes |
| Captured Header Length | 156 bytes |

### HTTP 200 OK

HTTP status code 200 indicates that the server successfully processed the request.

The exact meaning of the response body depends on the requested resource and application behavior.

In this exercise, the temporary HTTP server returned an HTML directory listing.

### HTTP Version Difference

The client sent an HTTP/1.1 request.

The server returned an HTTP/1.0 response.

This difference is consistent with the observed behavior of Python's temporary HTTP server and does not independently indicate a configuration error.

### HTTP Response Date

The Date header is the server-provided HTTP response timestamp.

It is not treated as independent proof of clock synchronization or isolated server processing time.

---

## 13. HTTP Response Body and TCP Reassembly

The response headers and body are distributed across three captured TCP segments.

### Verified Response Distribution

| Packet | Content | TCP Payload |
|---|---|---|
| 6 | HTTP response headers | 156 bytes |
| 7 | First portion of HTML body | 1,448 bytes |
| 8 | Remaining HTML body | 421 bytes |

### Response Body Calculation

    1448 + 421 = 1869 bytes

The combined captured response body matches the advertised HTTP Content-Length.

### Complete HTTP Response Calculation

    HTTP headers: 156 bytes

    HTTP body: 1869 bytes

    Total HTTP response: 2025 bytes

### TCP Reassembly

TCP provides a byte-stream transport service.

An HTTP message may be distributed across multiple TCP segments.

Wireshark can reassemble those segments to display a complete application-layer message.

The original portfolio screenshot displays the HTTP response in Packet 8.

Direct raw PCAP inspection establishes that the response headers begin in Packet 6, with the remaining response data continuing through Packet 8.

These observations are compatible with TCP reassembly.

### Application-Layer Conclusion

The supplied capture contains:

- The complete captured HTTP GET request.
- The HTTP 200 OK response headers.
- The complete advertised 1,869-byte response body.
- TCP acknowledgments covering the response data.

The evidence therefore establishes more than the presence of a successful HTTP status code.

### Confidentiality Consideration

The response body is an HTML directory listing rather than a dedicated test webpage.

The directory listing includes administrative and SSH-related filenames.

The original capture must be reviewed for publication suitability before public release.

---

## 14. TCP Connection Termination

The supplied capture also establishes the observed termination of the HTTP connection.

### Termination Sequence

| Packet | Direction | TCP Flags |
|---|---|---|
| 8 | Server to Client | FIN, PSH, ACK |
| 9 | Client to Server | ACK |
| 10 | Client to Server | ACK |
| 11 | Client to Server | FIN, ACK |
| 12 | Server to Client | ACK |

### Server-Initiated Shutdown

Packet 8 contains the remaining 421 bytes of the HTTP response body and the FIN flag.

This indicates that Server02 sent its remaining application data and initiated shutdown of its sending direction.

### Client Shutdown

Packet 11 acknowledges the remaining response data and the server's FIN.

It also contains the client's FIN.

### Final Acknowledgment

Packet 12 acknowledges the client's FIN.

### FIN Versus RST

| Flag | Purpose |
|---|---|
| FIN | Orderly TCP connection shutdown |
| RST | Immediate TCP connection reset or rejection |

The successful capture contains an orderly FIN-based termination exchange rather than a TCP reset.

### Sequence and Acknowledgment Verification

The server's final data segment begins with raw sequence number:

    217084012

It contains 421 bytes of application data and a FIN.

The expected acknowledgment is:

    217084012 + 421 + 1 = 217084434

Packet 11 contains acknowledgment number:

    217084434

This acknowledges the remaining server data and the server's FIN.

The client FIN uses raw sequence number:

    884694508

The final server acknowledgment is:

    884694509

This correctly acknowledges the client's FIN.

### Termination Conclusion

The capture demonstrates successful connection establishment, application communication, and an orderly TCP termination exchange.

It does not independently establish the complete internal socket-state transitions of either operating system.

---

## 15. Capture Timing and Frame Lengths

### Verified Relative Packet Timing

| Packet | Relative Time |
|---|---|
| 1 | 0.000000 s |
| 2 | 0.000036 s |
| 3 | 0.000427 s |
| 4 | 0.000427 s |
| 5 | 0.000456 s |
| 6 | 0.001623 s |
| 7 | 0.001654 s |
| 8 | 0.001726 s |
| 9 | 0.001777 s |
| 10 | 0.001777 s |
| 11 | 0.002621 s |
| 12 | 0.002635 s |

### Verified Captured Frame Lengths

| Packet | Captured Length |
|---|---|
| 1 | 74 bytes |
| 2 | 74 bytes |
| 3 | 66 bytes |
| 4 | 147 bytes |
| 5 | 66 bytes |
| 6 | 222 bytes |
| 7 | 1,514 bytes |
| 8 | 487 bytes |
| 9 | 66 bytes |
| 10 | 66 bytes |
| 11 | 66 bytes |
| 12 | 66 bytes |

### PCAP File Size Verification

| Component | Size |
|---|---|
| PCAP Global Header | 24 bytes |
| Twelve Packet Record Headers | 192 bytes |
| Total Captured Frame Data | 2,914 bytes |
| Total PCAP File Size | 3,130 bytes |

    24 + 192 + 2914 = 3130 bytes

The calculated file size matches the supplied PCAP.

### Capture Duration

The interval between the first and last captured packets was:

    0.002635 seconds

    2.635 milliseconds

### Timing Limitations

These values represent observed packet timing at the capture point.

They do not independently establish:

- Complete curl command execution time.
- Isolated network latency.
- Isolated server processing time.
- Production application performance.
- Long-term service availability.

The exact raw measurements were established during subsequent portfolio verification rather than additional original troubleshooting activities.

---

## 16. Wireshark Display Filters

The following display filters provide reusable diagnostic references for the verified packet behavior.

Unless explicitly documented in the original source materials, they are supplementary filters rather than commands confirmed to have been executed during the original ticket.

### Display TCP Traffic

```wireshark
tcp
```

Expected result in the successful capture:

    12 packets

### Isolate TCP Port 8080

```wireshark
tcp.port == 8080
```

Expected result:

    12 packets

### Isolate Both Lab Servers

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20
```

Expected result:

    12 packets

### Isolate the Successful TCP Conversation

```wireshark
tcp.port == 51178 &&
tcp.port == 8080
```

Expected result:

    12 packets

### Initial TCP SYN

```wireshark
tcp.flags.syn == 1 &&
tcp.flags.ack == 0
```

Expected result:

    Packet 1

### TCP SYN/ACK

```wireshark
tcp.flags.syn == 1 &&
tcp.flags.ack == 1
```

Expected result:

    Packet 2

### TCP Reset

```wireshark
tcp.flags.reset == 1
```

Expected result in the successful capture:

    0 packets

The same filter can be used with the related foundational reset capture to isolate the corresponding RST/ACK response.

### TCP FIN

```wireshark
tcp.flags.fin == 1
```

Expected result:

    Packets 8 and 11

### TCP Application Payload

```wireshark
tcp.len > 0
```

Expected result:

    Packets 4, 6, 7, and 8

### HTTP Traffic

```wireshark
http
```

Displays traffic identified by Wireshark as HTTP.

### HTTP GET Requests

```wireshark
http.request.method == "GET"
```

Isolates HTTP GET requests when the traffic is decoded as HTTP.

### Successful HTTP Responses

```wireshark
http.response.code == 200
```

Isolates decoded HTTP responses with status code 200.

### TCP Retransmission Analysis

```wireshark
tcp.analysis.retransmission
```

Displays packets classified by Wireshark as TCP retransmissions.

This filter is useful when investigating timeout behavior.

Wireshark's analysis classifications depend on the available capture and protocol-analysis settings.

### Display Filter Scope

HTTP display-filter results depend on protocol dissection and TCP reassembly.

The supplementary filters were not independently rerun in Wireshark during subsequent raw PCAP verification.

Expected TCP flag and payload matches are based on directly verified packet fields.

---

## 17. Comparison of the Three TCP States

### State 1 — Connection Timeout

```text
SYN
No response
SYN retransmission
```

Documented client result:

```text
Connection timed out
```

The original firewall configuration blocked the tested incoming connection.

### State 2 — Connection Refused

```text
SYN
RST, ACK
```

Documented client result:

```text
Connection refused
```

The temporary firewall rule permitted the connection attempt, but no application was listening.

### State 3 — Successful Connection

```text
SYN
SYN, ACK
ACK
HTTP GET
HTTP 200 OK
FIN-based termination
```

The temporary firewall exception and listening application were both available.

### Controlled Comparison

| Attribute | Timeout | Refused | Successful |
|---|---|---|---|
| Firewall Condition | Blocked | Allowed | Allowed |
| Application Listener | None | None | Available |
| Initial SYN | Yes | Yes | Yes |
| SYN Retransmission | Observed | Not required | Not observed in supplied success sequence |
| RST/ACK | Not observed | Yes | No |
| SYN/ACK | Not observed | No | Yes |
| Completed Handshake | No | No | Yes |
| HTTP Communication | No | No | Yes |

### Key Interpretation

A timeout is a symptom rather than a definitive root cause.

A reset is an explicit rejection or connection-reset event, but its exact cause requires supporting evidence.

Successful TCP connection establishment confirms transport-layer connectivity.

Successful HTTP communication provides additional application-layer verification.

---

## 18. Post-Resolution Verification

The original guided documentation confirms that both underlying conditions were temporarily corrected.

### Verification Summary

| Verification Item | Result |
|---|---|
| Basic IPv4 Reachability | Successful |
| Expected Internal Network Path | Confirmed |
| Destination Listener Availability | Restored for testing |
| Temporary Firewall Permission | Configured |
| Netcat TCP Connectivity | Successful |
| TCP Three-Way Handshake | Verified |
| HTTP GET Request | Verified |
| HTTP 200 OK Response | Verified |
| Complete Advertised HTTP Body | Verified |
| TCP FIN-Based Termination | Verified |

The original host-level diagnostics establish the controlled troubleshooting conditions and configuration changes.

The supplied successful PCAP independently establishes the corresponding TCP and HTTP communication.

The combined evidence supports the documented resolution.

---

## 19. Lab Cleanup

After completing the controlled troubleshooting ticket:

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

### Why Cleanup Was Necessary

The temporary application and firewall exception were introduced only for controlled diagnostic testing.

Neither was required as a permanent service.

Removing them avoided leaving unnecessary network exposure and restored the established lab baseline.

The final timeout was an intentional result of restoring the original controlled lab configuration.

It does not represent an unsuccessful troubleshooting resolution.

Both underlying conditions had already been identified, temporarily corrected, and successfully verified before cleanup.

### Supplementary Firewall Rule Removal Reference

```bash
sudo ufw status numbered
```

After identifying the correct temporary rule:

```bash
sudo ufw delete RULE_NUMBER
```

Replace `RULE_NUMBER` with the appropriate current rule number.

The current firewall rule list should be verified before deleting a rule.

The exact historical firewall rule-removal command and rule number are not recorded in the original guided ticket.

---

## 20. Security Considerations

### Confidentiality

The temporary Python HTTP server was started without explicitly specifying a dedicated document root.

By default, Python's built-in HTTP server serves resources from its working directory unless an alternative directory is specified.

Direct inspection of the supplied successful PCAP confirms that the HTTP response body contains an unencrypted directory listing.

The listing includes:

- Administrative filenames.
- SSH-related directory names.
- Backup filenames.
- Homelab documentation and evidence filenames.

The capture establishes disclosure of directory-listing information to the permitted lab client.

It does not establish that the contents of the listed files were downloaded.

No unauthorized access or compromise is established by the documented controlled exercise.

### HTTP Encryption Limitation

The temporary service used HTTP rather than HTTPS.

HTTP transmits application data without transport encryption.

The request headers, response headers, and directory listing are therefore visible in the supplied packet capture.

### Integrity

The original supplied PCAP was preserved without modification.

Its corresponding copy in the corrected master archive is byte-identical to the original supplied file.

Any future sanitized or recreated publication artifact must be clearly identified and must not be represented as an unchanged original capture.

### Availability and Exposure Management

Temporary diagnostic services and firewall exceptions should be restricted to the required:

- Listening addresses.
- Source addresses.
- Destination ports.
- Transport protocols.
- Testing duration.
- Intended test content.

The documented exercise used a source-specific firewall exception and bound the temporary HTTP service to Server02's internal IPv4 address.

The temporary service and firewall exception were removed after testing.

No persistent availability impact is established by the documented exercise.

### Recommended Improvement

For future controlled testing, use a dedicated directory containing only non-sensitive test resources.

Example:

```bash
mkdir -p ~/http-test
```

Create a dedicated test webpage:

```bash
echo "Homelab HTTP test" > ~/http-test/index.html
```

Start the temporary HTTP server using the dedicated directory:

```bash
python3 -m http.server 8080 \
  --bind 192.168.50.20 \
  --directory ~/http-test
```

This configuration would reduce unnecessary information exposure during controlled HTTP testing.

These commands are retrospective security recommendations.

They were not part of the original guided ticket resolution.

### Publication Suitability

The original PCAP remains available and preserved within the corrected master archive.

Its technical evidence has been verified.

However, the directory-listing disclosure requires confidentiality and publication suitability review before the original capture is released publicly.

Technical evidence verification does not automatically establish that an artifact is appropriate for public distribution.

---

## 21. Key Technical Terminology

| Term | Full Meaning |
|---|---|
| TCP | Transmission Control Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| ICMP | Internet Control Message Protocol |
| ARP | Address Resolution Protocol |
| SYN | Synchronize |
| ACK | Acknowledgment |
| RST | Reset |
| FIN | Finish |
| PSH | Push |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| UFW | Uncomplicated Firewall |
| PCAP | Packet Capture |
| CLI | Command-Line Interface |
| CIA | Confidentiality, Integrity, Availability |
| NOC | Network Operations Center |

### TCP

TCP is a connection-oriented transport protocol that provides reliable byte-stream communication using sequence numbers, acknowledgments, and retransmission mechanisms.

### ICMP

ICMP supports network diagnostic and control functions.

The ping utility uses ICMP Echo Request and Echo Reply messages to test IP reachability.

### ARP

ARP resolves IPv4 addresses to link-layer addresses on a local network.

The neighbor table inspection helped verify local address resolution during this ticket.

### TCP SYN

The SYN flag initiates TCP connection establishment and synchronizes sequence numbers.

### TCP ACK

The ACK flag indicates that the acknowledgment number field is valid.

An ACK does not independently establish successful connection establishment.

### TCP RST

The RST flag is used to explicitly reject or reset a TCP connection.

### TCP FIN

The FIN flag indicates that an endpoint has finished sending data in its direction of a TCP connection.

### TCP PSH

The PSH flag indicates push behavior associated with TCP data delivery.

It does not independently identify the application protocol.

### HTTP

HTTP is an application-layer protocol used to exchange requests and responses between clients and servers.

### Netcat

Netcat is a command-line networking utility used for connectivity testing, temporary listeners, and controlled traffic generation.

### tcpdump

tcpdump is a command-line packet capture and analysis utility.

It was used to determine whether TCP connection attempts reached Server02.

### Wireshark

Wireshark is a graphical network protocol analyzer.

It was used to inspect TCP flags, connection establishment, connection refusal, and HTTP communication.

### ss

The Linux `ss` utility displays socket information.

It was used to determine whether an application was listening on TCP port 8080.

### curl

curl is a command-line data-transfer utility.

It was used to generate an HTTP request and verify application-layer communication.

---

## 22. Key Troubleshooting Findings

- Successful ICMP communication does not independently establish TCP service availability.
- Network path verification helps distinguish basic connectivity failures from transport-layer and application-layer problems.
- Incoming SYN packets captured on a destination interface do not independently establish that the host firewall permitted them.
- An unanswered TCP SYN does not independently prove firewall filtering.
- TCP SYN retransmissions indicate repeated connection-establishment attempts.
- A TCP reset can indicate a closed destination port or another active rejection mechanism.
- Firewall inspection and listening socket verification help distinguish these conditions.
- Multiple underlying conditions can prevent access to the same service.
- Permitting traffic through a firewall does not create a listening application.
- Successful TCP connection establishment does not independently verify application functionality.
- HTTP request and response analysis provides additional application-layer verification.
- TCP reassembly can affect where application messages are displayed in Wireshark.
- HTTP Content-Length can be compared with captured response body data.
- FIN-based termination differs from a TCP reset.
- Temporary diagnostic services should use appropriate listening addresses and non-sensitive content.
- Controlled troubleshooting changes should be removed after testing when appropriate.
- Original packet capture evidence should be preserved.
- Technical verification and public publication suitability are separate considerations.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 23. Recommended Troubleshooting Methodology

The following methodology provides a reusable approach for investigating unreachable TCP services.

It is a supplementary diagnostic reference rather than a claim that every listed step was executed during this specific ticket.

### Step 1 — Verify Endpoint Configuration

Confirm the source and destination IP addresses, subnet configuration, and applicable default gateway.

Example:

```bash
ip addr show
```

### Step 2 — Verify Interface State

Confirm that the relevant network interfaces are operational.

```bash
ip link show
```

### Step 3 — Verify Routing and Neighbor Resolution

```bash
ip route get 192.168.50.20
ip neigh show 192.168.50.20
```

Confirm the selected interface, source address, applicable next hop, and local address resolution.

### Step 4 — Verify Basic Reachability

```bash
ping -c 2 192.168.50.20
```

Interpret the result in the context of applicable firewall policies.

### Step 5 — Test the Requested TCP Port

```bash
nc -zv -w 3 192.168.50.20 8080
```

Distinguish a successful connection from a timeout or explicit refusal.

### Step 6 — Capture Traffic

```bash
sudo tcpdump -i enp0s8 -nn 'tcp port 8080'
```

Determine whether the connection attempt reaches the intended capture point and whether a corresponding response is observed.

### Step 7 — Verify Listener Availability

```bash
sudo ss -lntp 'sport = :8080'
```

Determine whether an appropriate application is listening.

### Step 8 — Inspect Firewall Policy

```bash
sudo ufw status verbose
```

Determine whether applicable firewall policies permit, silently drop, or actively reject the tested traffic.

### Step 9 — Isolate Underlying Conditions

Where authorized, introduce narrowly scoped diagnostic changes one condition at a time.

Retest after each relevant change.

### Step 10 — Verify Application Availability

Confirm that the intended application is running and bound to the appropriate address and port.

### Step 11 — Verify Application-Layer Communication

For an HTTP service:

```bash
curl http://192.168.50.20:8080
```

Verify that the application responds appropriately.

### Step 12 — Correlate Evidence

Compare host configuration, packet behavior, service state, and client results.

### Step 13 — Restore Temporary Changes

Remove temporary services and diagnostic firewall exceptions when no longer required.

### Step 14 — Document the Ticket

Record:

- Reported symptoms.
- Diagnostic commands.
- Observed results.
- Supporting evidence.
- Identified root causes.
- Controlled changes.
- Verification results.
- Cleanup.
- Remaining limitations.

---

## 24. Technical Interview Review

### How Would You Explain This Ticket During an Interview?

I investigated a TCP service that was unreachable between two Ubuntu Server virtual machines.

Server01 could successfully ping Server02, but TCP port 8080 timed out.

I verified the neighbor table and selected route to confirm that Server01 was using the expected internal network interface and source IPv4 address.

I then captured traffic on Server02 using tcpdump and observed incoming SYN packets without corresponding responses.

I checked the listening sockets using ss and found that no application was listening on TCP port 8080.

I also inspected UFW and identified a default incoming deny policy without an applicable rule permitting the connection.

To isolate the firewall condition from the missing listener, I temporarily allowed TCP/8080 traffic specifically from Server01.

The connection changed from timed out to connection refused, and packet analysis showed SYN followed by RST/ACK.

This demonstrated that the firewall condition had been isolated, but the destination still had no listening application.

I then started a temporary Python HTTP server bound to Server02's internal IPv4 address.

I verified successful TCP connectivity using Netcat and successful HTTP communication using curl.

Wireshark confirmed the TCP three-way handshake, HTTP GET request, and HTTP 200 OK response.

Subsequent portfolio verification also established the complete captured HTTP response body and orderly TCP termination.

After testing, I stopped the temporary server and removed the firewall exception to restore the original lab baseline.

The most important lesson was that firewall filtering and missing application listeners are separate conditions that can prevent access to the same service.

### Why Did You Ping Server02 First?

I wanted to establish basic IP reachability before investigating TCP service availability.

Successful ping helped narrow the investigation but did not establish that TCP port 8080 was accessible.

### Why Did You Inspect the Neighbor Table?

I wanted to verify local address resolution between the two servers.

Because both servers were on the same IPv4 subnet, local link-layer resolution was relevant to communication.

### Why Did You Use ip route get?

I wanted to confirm the actual route selected for the destination.

The command established that Server01 used enp0s8 and source address 192.168.50.10.

### Why Did You Capture Traffic on Server02?

Capturing traffic at the destination helped determine whether the connection attempts reached Server02's internal interface.

The incoming SYN packets showed that the problem was not simply that the traffic never reached the destination interface.

### Why Did You Use the -nn Option with tcpdump?

It prevented hostname and service-name resolution.

This allowed the capture output to display numerical IP addresses and TCP port numbers directly.

### Why Did You Use ss?

I needed to determine whether an application was listening on the requested destination port.

This helped distinguish service availability from firewall filtering.

### What Was the Primary Root Cause?

UFW's default incoming deny policy blocked the tested TCP/8080 connection.

### What Was the Secondary Root Cause?

No application was listening on TCP port 8080.

### Why Did Opening the Firewall Not Immediately Resolve the Ticket?

The firewall permission addressed only one underlying condition.

The destination still had no listening application.

### Why Did the Connection Change from Timed Out to Refused?

After the temporary firewall permission was added, the connection attempt could reach the destination TCP stack.

Because no application was listening, Server02 returned a TCP reset.

### Does a TCP Reset Always Mean a Closed Port?

No.

A reset can also result from an active firewall rejection or other connection-state conditions.

I correlated the reset with the documented firewall configuration and listener state to establish the supported explanation.

### Why Did You Use a Source-Specific Firewall Rule?

It limited the temporary diagnostic permission to the required source device.

This avoided unnecessarily allowing the destination port from every possible source.

### Why Did You Start a Python HTTP Server?

I needed a temporary listening application on TCP port 8080.

Python's built-in HTTP server allowed me to establish a test service and verify both TCP and HTTP communication.

### Why Did You Bind the Server to 192.168.50.20?

I wanted the temporary service to listen on Server02's intended internal IPv4 address.

Binding the service to that address did not independently restrict the files served by the application.

### Why Did You Use Netcat and curl?

Netcat verified TCP connection availability.

curl generated an actual HTTP request and verified application-layer communication.

Using both provided verification at different layers.

### What Did the TCP Three-Way Handshake Establish?

It established successful TCP connection establishment between the captured client and server endpoints.

### What Did HTTP 200 OK Establish?

It established that the temporary HTTP server successfully processed the captured request.

### What Was the HTTP Response Body?

The response body was an HTML directory listing.

Subsequent raw PCAP verification established that the captured body contained 1,869 bytes, matching the advertised Content-Length.

### Why Did Wireshark Display the HTTP Response in Packet 8?

The response was distributed across multiple TCP segments.

Wireshark can reassemble TCP data to display the complete HTTP message.

The raw response headers began in Packet 6, and the remaining response body continued through Packet 8.

### What Is the Difference Between FIN and RST?

FIN participates in orderly TCP connection shutdown.

RST explicitly rejects or resets a TCP connection.

The successful capture contained an orderly FIN-based termination exchange.

### How Many Packets Were in the Successful Capture?

The supplied successful TCP and HTTP capture contained 12 packet records.

### What Was the Capture Duration?

The observed interval between the first and last captured packets was 2.635 milliseconds.

This was not the complete curl command execution time or an isolated network latency measurement.

### Why Did You Remove the Firewall Rule and Stop the Service?

The changes were introduced only for controlled troubleshooting.

Removing them restored the original security and service baseline.

### Why Did the Final Connectivity Test Time Out Again?

The original firewall and service conditions had been restored.

The final timeout was expected and intentional.

Successful communication had already been verified before cleanup.

### What Would You Improve If You Repeated This Ticket?

I would serve a dedicated directory containing only non-sensitive test content.

The original temporary Python HTTP server returned a directory listing that included administrative and SSH-related filenames.

Using a dedicated test directory would reduce unnecessary information exposure.

### Why Is This Ticket Relevant to NOC Work?

Service availability failures can result from network connectivity, firewall policy, transport-layer behavior, or application state.

This ticket demonstrates how to isolate those conditions systematically rather than assuming that a timeout identifies the root cause.

### Why Is This Ticket Relevant to Technical Support?

It demonstrates structured troubleshooting, appropriate command selection, evidence correlation, controlled configuration changes, and application-layer verification.

### Why Is This Ticket Relevant to Security Operations?

It demonstrates host-based firewall analysis, narrowly scoped diagnostic permissions, service exposure management, plaintext HTTP analysis, and the importance of reviewing evidence for confidentiality concerns before publication.

---

## 25. Skills Demonstrated

### Network Troubleshooting

- IPv4 connectivity verification.
- Linux routing inspection.
- Linux neighbor table inspection.
- Network path verification.
- TCP connection behavior analysis.
- TCP timeout differentiation.
- TCP reset and connection refusal analysis.
- Transport-layer connectivity verification.

### Linux Administration

- Netcat connectivity testing.
- Linux listening socket inspection.
- Host-based firewall inspection.
- Source-restricted firewall access.
- Firewall and application listener isolation.
- Temporary Python HTTP service deployment.
- Application binding verification.
- Controlled configuration changes.
- Lab configuration restoration.

### Packet Analysis

- tcpdump packet capture.
- Wireshark protocol analysis.
- TCP three-way handshake analysis.
- TCP SYN retransmission interpretation.
- TCP reset interpretation.
- HTTP request and response analysis.
- Packet and host-level evidence correlation.

### Subsequent Portfolio Evidence Verification

- Direct raw PCAP inspection.
- TCP endpoint verification.
- TCP sequence and acknowledgment verification.
- Complete packet sequence reconciliation.
- HTTP header inspection.
- HTTP response body length verification.
- TCP reassembly interpretation.
- TCP termination analysis.
- Capture timing verification.
- PCAP file size reconciliation.
- Original evidence preservation.

These subsequent verification activities are distinguished from the original guided troubleshooting ticket.

### IT Operations and Security

- Evidence-based root-cause identification.
- Controlled diagnostic changes.
- Post-resolution verification.
- Security-conscious firewall configuration.
- Temporary service exposure management.
- Confidentiality review.
- Structured troubleshooting ticket documentation.

---

## 26. Portfolio Evidence

The original portfolio evidence document contains two numbered screenshots associated with this guided ticket.

### Screenshot #1 — TCP Connection Refused Analysis

This exhibit shows:

- An initial TCP SYN.
- A corresponding RST/ACK response.
- Communication from Server01 to Server02.
- Destination TCP port 8080.
- Expanded TCP reset and acknowledgment flags.

The screenshot demonstrates the difference between explicit connection refusal and silent timeout behavior.

The earlier visual evidence audit identified the displayed capture as:

    07-tcp-reset-server01-server02.pcap

This is the related foundational TCP reset capture.

It is retained as comparative supporting evidence for the documented refusal behavior.

It is not presented as a separately supplied standalone guided reset PCAP.

### Screenshot #2 — Successful TCP and HTTP Communication Verification

This exhibit shows:

- The successful TCP three-way handshake.
- An HTTP GET request.
- An HTTP 200 OK response.
- Successful transport-layer and application-layer communication.

The screenshot corresponds to the successful TCP and HTTP communication stage.

The displayed HTTP response is consistent with the TCP reassembly of response data spanning multiple captured segments.

### Raw Packet Capture

The actual supplied guided capture is:

    Scenario_01_TCP_HTTP_Success(1).pcap

### Evidence Summary

| Evidence | Supported Observation |
|---|---|
| Original guided documentation | Complete troubleshooting sequence |
| Screenshot #1 | Comparative TCP reset behavior |
| Screenshot #2 | Successful TCP and HTTP communication |
| Related FND-006 capture | Comparative TCP timeout behavior |
| Related FND-007 capture | Comparative TCP reset behavior |
| Guided success PCAP | Successful TCP and HTTP transaction |
| Guided success PCAP | Complete advertised HTTP response body |
| Guided success PCAP | TCP FIN-based termination |
| Original cleanup documentation | Restoration of lab baseline |

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and reconciled |
| Screenshot #1 | Previously visually reviewed |
| Screenshot #2 | Previously visually reviewed |
| Successful TCP/HTTP PCAP | Available and verified |
| Original PCAP Preservation | Byte-identical |
| Packet Count | 12 — verified |
| HTTP Response Body | 1,869 bytes — verified |
| Capture Duration | 2.635 ms — verified |
| Directory-Listing Disclosure | Confirmed |
| Public PCAP Publication Suitability | Review required |
| Final Repository Evidence Placement | Pending verification |

The original supplied PCAP is retained within the corrected master archive.

No unverified GitHub download path is provided.

---

## 27. Source Documentation

This ticket is supported by the following corrected Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

### Raw Evidence Source

    Scenario_01_TCP_HTTP_Success(1).pcap

### Guided Incident Documentation

The guided troubleshooting document establishes:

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
- The directory-listing security consideration.

### Guided Portfolio Evidence Documentation

The portfolio evidence document establishes:

- Screenshot #1 — TCP Connection Refused Analysis.
- Screenshot #2 — Successful TCP and HTTP Communication Verification.
- The intended troubleshooting takeaways.
- The relationship between packet analysis and host-level diagnostics.

### Subsequent Raw PCAP Verification

The supplied raw PCAP independently establishes:

- The 12-packet successful TCP and HTTP exchange.
- The client TCP port of 51178.
- The destination TCP port of 8080.
- Raw TCP sequence and acknowledgment values.
- HTTP request headers.
- HTTP response headers.
- The complete advertised 1,869-byte HTTP response body.
- The unencrypted directory listing.
- The FIN-based termination exchange.
- The 2.635-millisecond capture duration.
- The 3,130-byte PCAP file size.

Standard protocol explanations, supplementary display filters, diagnostic references, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

---

## 28. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-001 — HTTP Success](../foundational-exercises/FND-001-http-success.md)
- [FND-006 — TCP Timeout](../foundational-exercises/FND-006-tcp-timeout.md)
- [FND-007 — TCP Reset](../foundational-exercises/FND-007-tcp-reset.md)
- [Linux and Wireshark Troubleshooting](../README.md)

### Relationship to the Foundational Exercises

FND-001 provides a reference for successful TCP connection establishment and HTTP communication.

FND-006 provides a reference for unanswered SYN packets and TCP timeout behavior.

FND-007 provides a reference for SYN followed by RST/ACK and explicit connection refusal.

INC-001 combines these concepts into a structured guided troubleshooting ticket involving firewall policy, listener availability, and application-layer verification.

The foundational exercises remain separately classified and are not counted as additional guided or independent troubleshooting tickets.

---

## 29. Scope and Limitations

This ticket represents completed guided troubleshooting within a controlled Linux homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by Original Documentation

- Successful basic IPv4 reachability.
- Expected internal network path.
- Incoming TCP SYN observations.
- Initial connection timeout.
- Missing TCP/8080 listener.
- UFW default incoming deny condition.
- Temporary source-specific firewall permission.
- Connection refusal after the firewall change.
- Temporary Python HTTP server deployment.
- Successful Netcat connectivity test.
- Successful curl HTTP test.
- Removal of the temporary service.
- Removal of the temporary firewall exception.
- Restoration of the original controlled lab configuration.

### Established by the Supplied Successful PCAP

- Twelve captured TCP packet records.
- Verified client and server endpoints.
- Successful TCP three-way handshake.
- Verified raw sequence and acknowledgment values.
- HTTP GET request.
- HTTP 200 OK response.
- Complete advertised HTTP response body.
- Unencrypted directory-listing content.
- FIN-based termination exchange.
- Verified captured frame lengths.
- Verified capture duration.
- Verified PCAP file size.

### Not Independently Established

The available evidence does not independently establish:

- The exact historical UFW inspection command.
- The exact historical firewall rule-addition command for this guided ticket.
- The exact historical firewall rule-removal command.
- The historical firewall rule number.
- A separate standalone guided timeout PCAP.
- A separate standalone guided reset PCAP.
- The exact command used to save the supplied successful PCAP.
- Independent mathematical validation of every captured checksum.
- The complete Netcat execution duration.
- The complete curl execution duration.
- Isolated network latency.
- Isolated server processing time.
- Download of the contents of files listed in the HTTP response.
- Unauthorized access or compromise.
- Current live firewall configuration.
- Current live application availability.
- Long-term service performance.
- Production network performance.
- Byte-for-byte equivalence with a separately retained historical capture.

The supplied PCAP was directly inspected during subsequent portfolio verification.

The original Wireshark exercise was not repeated.

Supplementary diagnostic commands, security recommendations, and interview explanations do not represent additional completed troubleshooting activities.

---

## 30. Final Status

| Category | Status |
|---|---|
| Ticket Status | Completed — Resolution Verified |
| Classification | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Primary Root Cause | UFW Firewall Filtering |
| Secondary Root Cause | Missing TCP/8080 Application Listener |
| TCP Connectivity Restoration | Successful |
| HTTP Application Verification | Successful |
| Raw PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Captured Packet Count | 12 — verified |
| TCP Three-Way Handshake | Verified |
| HTTP GET Request | Verified |
| HTTP 200 OK Response | Verified |
| HTTP Response Body | 1,869 bytes — verified |
| TCP Connection Termination | Verified |
| Temporary Firewall Exception Cleanup | Completed |
| Temporary Service Cleanup | Completed |
| Original Lab Configuration | Restored |
| Directory-Listing Disclosure | Confirmed |
| Public PCAP Publication Suitability | Review required |
| Repository Evidence Publication | Pending final verification |

### Technical Outcome

Both underlying conditions were identified and temporarily corrected.

Successful TCP connection establishment and HTTP application communication were verified before the original controlled lab configuration was restored.

The supplied raw PCAP independently confirms the successful TCP and HTTP transaction, complete advertised HTTP response body, and orderly TCP termination exchange.

This ticket demonstrates structured, evidence-based troubleshooting across network connectivity, transport-layer communication, host-based firewall policy, and application availability.

It represents a completed guided homelab troubleshooting ticket rather than an independent or production incident.
