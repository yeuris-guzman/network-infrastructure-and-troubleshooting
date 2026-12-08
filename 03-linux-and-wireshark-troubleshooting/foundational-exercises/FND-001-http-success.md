# FND-001 — HTTP Success

## Objective

Analyze a successful TCP and HTTP conversation between two Ubuntu Server virtual machines to establish a known-good reference for:

- TCP connection establishment.
- HTTP request and response communication.
- Application-layer connectivity verification.
- HTTP request-to-response timing analysis.
- Orderly TCP connection termination.
- Wireshark packet inspection and display filtering.
- TCP stream reconstruction.
- Evidence-based network troubleshooting.

This exercise is part of the seven completed Wireshark foundational packet analysis activities.

It establishes a successful communication baseline for comparison with subsequent network and application troubleshooting tickets.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| Client | Ubuntu-Server01 |
| Client IPv4 address | 192.168.50.10/24 |
| Client TCP port | 45888 |
| Server | Ubuntu-Server02 |
| Server IPv4 address | 192.168.50.20/24 |
| Server TCP port | 80 |
| Web server | Nginx 1.24.0 (Ubuntu) |
| HTTP client | curl 8.5.0 |
| Virtualization platform | Oracle VirtualBox |
| Packet capture tool | tcpdump |
| Packet analysis tool | Wireshark |
| Host workstation | Windows |

The Nginx and curl versions represent the software identifiers observed in the captured HTTP headers.

Both Ubuntu Server virtual machines communicated through the internal lab network.

### Communication Path

    Ubuntu-Server01
    192.168.50.10
    TCP Client Port 45888
            |
    Internal Virtual Network
            |
    Ubuntu-Server02
    192.168.50.20
    TCP Server Port 80
    Nginx Web Service

The two endpoints belonged to the same IPv4 subnet.

The captured HTTP communication used direct IPv4 addressing rather than a DNS hostname.

---

## 2. Relevant Technical Terminology

| Term | Full Meaning |
|---|---|
| TCP | Transmission Control Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| HTTP | Hypertext Transfer Protocol |
| PCAP | Packet Capture |
| SYN | Synchronize |
| ACK | Acknowledgment |
| FIN | Finish |
| RST | Reset |
| PSH | Push |
| ARP | Address Resolution Protocol |
| ICMP | Internet Control Message Protocol |
| DNS | Domain Name System |
| MTU | Maximum Transmission Unit |
| RTT | Round-Trip Time |
| UFW | Uncomplicated Firewall |
| CLI | Command-Line Interface |

### TCP

TCP is a connection-oriented transport protocol that provides reliable, ordered delivery of application data.

It uses sequence numbers, acknowledgments, retransmissions, and flow-control mechanisms to support communication between endpoints.

The successful TCP handshake established the transport connection required for the observed HTTP exchange.

### HTTP

HTTP is an application-layer protocol used to exchange requests and responses between clients and servers.

The client requested the root webpage from Nginx using an HTTP GET request.

The server returned an HTTP 200 OK response and the requested webpage content.

### Nginx

Nginx is web server software that can also function as a reverse proxy and load balancer.

In this exercise, Nginx served a webpage from Ubuntu-Server02 over TCP port 80.

### curl

curl is a command-line tool used to transfer data using supported network protocols.

It was used as the HTTP client to request the Nginx webpage.

The captured User-Agent header identified curl version 8.5.0.

### tcpdump

tcpdump is a command-line packet capture and inspection utility.

It was used during the Linux networking lab to capture network traffic and save packet records for subsequent analysis.

### Wireshark

Wireshark is a graphical network protocol analyzer.

It provides detailed visibility into captured packet headers, protocol fields, communication sequences, and supported application-layer content.

### PCAP

PCAP is a packet capture file format used to store recorded network packets and their associated capture timestamps.

Saved captures can be reopened for offline analysis without generating the original traffic again.

---

## 3. Capture Generation

The Linux Command Reference documents the following command for saving an HTTP conversation between Server01 and Server02.

Device: Ubuntu-Server02

```bash
sudo tcpdump -nni enp0s8 \
  'host 192.168.50.10 and tcp port 80' \
  -c 10 -w ~/lab-http.pcap
```

The command is formatted across multiple lines for readability.

### Capture Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `tcpdump` | Capture network packets |
| `-nn` | Disable address and service-name resolution |
| `-i enp0s8` | Select the internal network interface |
| `host 192.168.50.10` | Match traffic involving Server01 |
| `tcp port 80` | Match TCP traffic involving port 80 |
| `-c 10` | Stop after ten matching packets |
| `-w ~/lab-http.pcap` | Save packets to the specified file |

The capture filter restricts recorded traffic to TCP/80 communication involving Server01.

### Why the Internal Interface Was Selected

The internal network interface carried communication between the two Ubuntu Server virtual machines.

Selecting the relevant interface helped isolate the intended lab traffic from unrelated network activity.

### Why a Capture Filter Was Used

The capture filter restricted the collected traffic to the intended client and HTTP service.

This reduced unrelated packet records and made the TCP and HTTP conversation easier to analyze.

### Why the Capture Was Limited to Ten Packets

The documented command used a ten-packet capture limit.

The supplied foundation PCAP contains ten packets representing the complete observed TCP and HTTP conversation.

A ten-packet limit does not guarantee that every future HTTP transaction will fit within ten packets.

Different network conditions, application responses, retransmissions, and connection behavior can produce longer conversations.

### Historical Capture Filename

The Linux Command Reference identifies the historical capture as:

    lab-http.pcap

The supplied foundation PCAP uses a standardized portfolio filename with an upload suffix.

Although the documented communication behavior is consistent, byte-for-byte equivalence between the historical `lab-http.pcap` and the supplied foundation capture has not been established.

The historical capture-generation command is retained as documented lab context rather than proof of the exact command that produced the supplied file.

---

## 4. Capture File Inspection

The Linux Command Reference documents the following capture inspection commands.

Device: Ubuntu-Server02

```bash
ls -lh ~/lab-http.pcap
file ~/lab-http.pcap
sudo tcpdump -nn -r ~/lab-http.pcap
sudo tcpdump -nn -r ~/lab-http.pcap 'tcp dst port 80'
```

### Command Interpretation

| Command or Option | Purpose |
|---|---|
| `ls -lh` | Inspect file existence and readable file size |
| `file` | Identify the file format |
| `tcpdump -r` | Read a saved capture |
| `-nn` | Disable address and service-name resolution |
| `tcp dst port 80` | Select packets destined for TCP port 80 |

These commands support capture file inspection, format identification, offline packet reading, and destination-port filtering.

The original lab documentation describes importing the saved Linux packet capture into Wireshark on the Windows host workstation for detailed analysis.

---

## 5. Verified Capture Details

### Capture File Identification

| Attribute | Value |
|---|---|
| Historical filename | lab-http.pcap |
| Standardized filename | Foundation_01_HTTP_Success_Server01_Server02.pcap |
| Upload filename suffix | (2) |
| File format | PCAP |
| File size | 1,226 bytes |
| Packet records | 10 |
| Capture duration | 0.039714 seconds |
| Rounded duration | 0.040 seconds |
| Network protocol | IPv4 |
| Transport protocol | TCP |
| Application protocol | HTTP/1.1 |
| HTTP status | 200 OK |

### Actual Supplied Filename

```text
Foundation_01_HTTP_Success_Server01_Server02(2).pcap
```

### Capture Endpoints

| Endpoint | Address and Port |
|---|---|
| Client | 192.168.50.10:45888 |
| Server | 192.168.50.20:80 |

All ten packet records belong to the same observed TCP conversation between the two lab servers.

The capture includes:

- TCP connection establishment.
- HTTP request transmission.
- HTTP response transmission.
- Returned webpage content.
- TCP acknowledgments.
- Orderly TCP connection termination.

### Raw Capture Verification

The supplied PCAP was inspected directly during the portfolio verification process.

The following details were independently confirmed from its packet records:

- Packet count.
- Capture timestamps.
- IPv4 source and destination addresses.
- TCP source and destination ports.
- TCP flags.
- HTTP request headers.
- HTTP response headers.
- Returned HTTP response body.
- Request-to-response timing.
- Complete capture duration.

The verified copy in the corrected master archive is byte-identical to the original uploaded PCAP.

The original packet capture was preserved without modification.

---

## 6. Complete Packet Analysis

### TCP and HTTP Conversation

| Packet | Source | Destination | Observed Behavior |
|---|---|---|---|
| 1 | Server01 | Server02 | SYN |
| 2 | Server02 | Server01 | SYN, ACK |
| 3 | Server01 | Server02 | ACK |
| 4 | Server01 | Server02 | PSH, ACK — HTTP GET |
| 5 | Server02 | Server01 | ACK |
| 6 | Server02 | Server01 | PSH, ACK — HTTP 200 OK |
| 7 | Server01 | Server02 | ACK |
| 8 | Server01 | Server02 | FIN, ACK |
| 9 | Server02 | Server01 | FIN, ACK |
| 10 | Server01 | Server02 | ACK |

The packet sequence was confirmed directly from the supplied raw capture.

### Protocol Distribution

| Protocol | Packet Count |
|---|---|
| IPv4 | 10 |
| TCP | 10 |
| HTTP application messages | 2 |

The HTTP request and response are carried within TCP segments.

The HTTP messages are not additional packets beyond the ten TCP packet records.

### Communication Flow

```text
Server01                  Server02
192.168.50.10             192.168.50.20
TCP 45888                 TCP 80

    SYN --------------------->
        <------------ SYN, ACK
    ACK --------------------->

    HTTP GET / -------------->
        <----------------- ACK
        <---------- HTTP 200 OK
    ACK --------------------->

    FIN, ACK ---------------->
        <------------ FIN, ACK
    ACK --------------------->
```

The conversation establishes successful transport-layer connection establishment, application-layer communication, and orderly connection termination.

---

## 7. TCP Three-Way Handshake

Packets 1–3 demonstrate successful TCP connection establishment.

| Packet | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Client initiates the connection |
| 2 | SYN, ACK | Server responds and acknowledges the client SYN |
| 3 | ACK | Client acknowledges the server SYN |

### Packet 1 — SYN

Source:

    192.168.50.10:45888

Destination:

    192.168.50.20:80

The client initiated a TCP connection to the Nginx service.

The SYN flag indicates a request to synchronize TCP sequence information and establish a connection.

### Packet 2 — SYN, ACK

Source:

    192.168.50.20:80

Destination:

    192.168.50.10:45888

The server responded with SYN and ACK flags.

This acknowledged the client's SYN and provided the server's own synchronization information.

### Packet 3 — ACK

The client acknowledged the server's SYN.

The three-way handshake was completed.

The connection was available for application data exchange.

### Why the TCP Handshake Matters

A successful TCP handshake establishes that the observed endpoints successfully completed transport-layer connection establishment.

It provides stronger evidence of TCP service reachability than an ICMP ping alone.

However, a successful handshake does not independently establish:

- Successful HTTP communication.
- Correct webpage content.
- Successful application authentication.
- Correct application authorization.
- Overall application health.

The HTTP request and response must be inspected separately.

---

## 8. TCP Port Analysis

### Client Source Port

The client used TCP source port:

    45888

This was the observed client-side port for the captured connection.

Client applications commonly use temporary source ports when initiating connections to remote services.

The observed port should not be treated as a permanent HTTP client port.

### Server Destination Port

The Nginx service used TCP port:

    80

TCP port 80 is conventionally associated with unencrypted HTTP communication.

### TCP Connection Identification

The observed TCP connection can be identified using the combination of:

- Source IP address.
- Source TCP port.
- Destination IP address.
- Destination TCP port.
- Transport protocol.

The captured conversation used:

    TCP
    192.168.50.10:45888
    192.168.50.20:80

The source and destination roles reverse when the server responds to the client.

---

## 9. HTTP Request Analysis

Packet 4 contains the client's HTTP request.

### Observed HTTP Request

```http
GET / HTTP/1.1
Host: 192.168.50.20
User-Agent: curl/8.5.0
Accept: */*
```

### Request Header Interpretation

| Field | Observed Value |
|---|---|
| HTTP method | GET |
| Requested resource | / |
| HTTP version | HTTP/1.1 |
| Host | 192.168.50.20 |
| User-Agent | curl/8.5.0 |
| Accept | Any media type |

### GET Method

The GET method requests a representation of the specified resource.

The client requested the root path of the Nginx web service.

### Host Header

The Host header identified the requested HTTP host.

In this capture, the host was specified directly using the server's IPv4 address.

### User-Agent Header

The User-Agent header identified the client software as curl version 8.5.0.

### Accept Header

The value `*/*` indicated that the client accepted any media type.

### TCP Flags

Packet 4 contained PSH and ACK flags.

The packet carried the HTTP request as TCP application data.

The PSH flag relates to TCP data delivery behavior.

The ACK flag acknowledges received TCP sequence information.

### Server Acknowledgment

Packet 5 contained a TCP ACK from Server02.

This acknowledged the received TCP data.

A TCP acknowledgment does not independently establish that the HTTP application processed the request successfully.

The application response provides that additional evidence.

---

## 10. HTTP Response Analysis

Packet 6 contains the server's HTTP response.

### Observed HTTP Response Headers

```http
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Mon, 07 Sep 2026 20:49:31 GMT
Content-Type: text/html
Content-Length: 45
Last-Modified: Thu, 03 Sep 2026 01:15:44 GMT
Connection: keep-alive
ETag: "6a98ca40-2d"
Accept-Ranges: bytes
```

These header values were confirmed directly from the supplied PCAP.

### Response Header Interpretation

| Field | Observed Value |
|---|---|
| HTTP version | HTTP/1.1 |
| Status code | 200 |
| Reason phrase | OK |
| Server | nginx/1.24.0 (Ubuntu) |
| Content type | text/html |
| Content length | 45 bytes |
| Connection | keep-alive |
| Accept-Ranges | bytes |

### HTTP 200 OK

HTTP status code 200 indicates that the server successfully handled the observed request.

The returned response body provided additional evidence that the expected webpage was retrieved.

### Server Header

The Server header identified the responding software as Nginx 1.24.0 on Ubuntu.

This is the software identifier advertised in the HTTP response.

An advertised Server header alone does not independently establish the complete installed software configuration.

### Content-Type

The response identified its content as:

    text/html

This indicated that the returned representation was HTML content.

### Content-Length

The response advertised a content length of 45 bytes.

The Content-Length field describes the length of the HTTP message body in bytes.

It does not describe the complete Ethernet frame, IP packet, TCP segment, or HTTP response including headers.

### Connection Header

The response advertised:

    Connection: keep-alive

This indicated persistent connection behavior was available for the HTTP exchange.

It did not require the client to keep the TCP connection open indefinitely.

The subsequent FIN and ACK exchange established that the observed connection was closed in an orderly manner.

### Date and Last-Modified Headers

The Date header represented the HTTP message origination time advertised by the server.

The Last-Modified header represented the advertised modification time of the returned resource.

These are application-layer header values.

They should not be confused with independently measured packet capture timestamps.

### ETag

An ETag is an HTTP entity tag used as a resource representation validator.

It can support cache validation and conditional requests.

The capture contained an ETag header, but no separate conditional request or cache-validation exercise is claimed.

### Accept-Ranges

The response advertised support for byte-range requests.

No separate HTTP range request was established within this capture.

---

## 11. HTTP Response Body Verification

The supplied PCAP contains the following webpage content:

```html
<h1>Ubuntu-Server02 - Lab 2 Web Service</h1>
```

The captured body also contains a trailing newline.

The returned content identifies the expected Ubuntu-Server02 lab web service.

This provides application-layer evidence beyond:

- A successful ICMP ping.
- A successful TCP handshake.
- An HTTP status code alone.

The original Wireshark exercise used Follow TCP Stream to inspect the HTTP conversation and returned webpage content.

The supplied raw PCAP independently confirms that the expected HTML content was present.

### Client Acknowledgment

Packet 7 contains the client's TCP acknowledgment following the HTTP response.

The acknowledgment confirms receipt of the corresponding TCP sequence information.

The response status and returned webpage content establish the successful observed HTTP transaction.

---

## 12. HTTP Response-Time Analysis

The original Wireshark documentation recorded an approximately 1.853 ms interval between the HTTP request and corresponding response.

The supplied PCAP timestamps independently confirm this measurement.

### Verified Timing Results

| Measurement | Result |
|---|---|
| HTTP request frame | 4 |
| HTTP response frame | 6 |
| Request-to-response interval | 1.853 ms |
| Request-to-response interval | 0.001853 seconds |
| Complete capture duration | 39.714 ms |
| Complete capture duration | 0.039714 seconds |
| Rounded capture duration | 0.040 seconds |

### Request-to-Response Calculation

```text
Response timestamp
- Request timestamp
= Request-to-response interval

Result: 0.001853 seconds

0.001853 x 1000 = 1.853 ms
```

### Capture Duration Calculation

```text
Final packet timestamp
- Initial packet timestamp
= Complete capture duration

Result: 0.039714 seconds

0.039714 x 1000 = 39.714 ms
```

### Interpretation

The request-to-response interval represents the elapsed time between the observed HTTP request and response at the capture point.

The interval may include:

- Network transit time.
- Server-side request processing.
- Virtualized network behavior.
- Other communication-related delays.

The measurement should not be interpreted as:

- Pure network latency.
- Isolated server processing time.
- A general application performance benchmark.
- A guaranteed response time for future requests.
- A measured service-level agreement.

The complete capture duration includes the observed TCP handshake, HTTP exchange, and connection termination.

It is not equivalent to the HTTP request-to-response interval.

A single successful transaction does not establish long-term application performance or availability.

---

## 13. TCP Connection Termination

Packets 8–10 demonstrate orderly TCP connection termination.

| Packet | TCP Flags | Observed Behavior |
|---|---|---|
| 8 | FIN, ACK | Client initiates closure |
| 9 | FIN, ACK | Server acknowledges the client FIN and sends its own FIN |
| 10 | ACK | Client acknowledges the server FIN |

### Packet 8 — Client FIN, ACK

The client initiated termination of its sending direction.

The FIN flag indicates that the sender has finished sending data for that direction of the TCP connection.

### Packet 9 — Server FIN, ACK

The server acknowledged the client's FIN and transmitted its own FIN.

The acknowledgment and server FIN were combined within the same observed packet.

### Packet 10 — Final ACK

The client acknowledged the server's FIN.

This completed the observed orderly connection termination sequence.

### Why Only Three Termination Packets Were Observed

TCP connection termination is commonly illustrated using four separate segments.

However, the acknowledgment of one endpoint's FIN and transmission of the other endpoint's FIN can be combined.

That combined behavior was observed in this capture.

The three-packet termination sequence is therefore consistent with orderly TCP connection closure.

### TCP Reset Verification

The supplied ten-packet capture contains no TCP RST flag.

This provides a known-good reference for distinguishing orderly termination from unexpected connection resets.

The absence of a reset in this capture does not establish that the service never experiences connection resets.

---

## 14. Wireshark Analysis Techniques

Three primary Wireshark panes were examined during the original exercise.

| Pane | Purpose |
|---|---|
| Packet List | Review packet summaries and communication order |
| Packet Details | Inspect decoded protocol fields |
| Packet Bytes | Examine the raw bytes of the selected packet |

### Packet List Pane

The Packet List pane provides an overview of the captured communication.

Relevant fields include:

- Packet number.
- Timestamp.
- Source address.
- Destination address.
- Protocol.
- Packet length.
- Packet summary.

The pane was useful for identifying the complete TCP and HTTP sequence.

### Packet Details Pane

The Packet Details pane provides decoded protocol information.

Relevant protocol layers include:

- Ethernet.
- IPv4.
- TCP.
- HTTP.

The pane allows individual protocol fields to be inspected without relying exclusively on packet summaries.

### Packet Bytes Pane

The Packet Bytes pane displays the underlying packet data.

It provides hexadecimal and corresponding character representations of the selected packet.

This supports inspection of actual captured protocol fields and application content.

### Follow TCP Stream

Wireshark's Follow TCP Stream feature was used during the original exercise to reconstruct the HTTP application conversation.

The reconstructed stream displayed:

- HTTP request headers.
- HTTP response headers.
- Returned Nginx webpage content.

Because the captured communication used unencrypted HTTP, the application-layer content was visible without decryption.

The supplied PCAP independently confirms the presence of the request, response, and webpage content.

### HTTP Versus Encrypted Application Traffic

Unencrypted HTTP can expose application content to an observer with access to the relevant traffic.

Encrypted protocols protect application payloads from ordinary plaintext inspection.

Network metadata and some connection characteristics may remain observable even when application payloads are encrypted.

The SSH foundation exercise provides a separate reference for examining encrypted application communication.

---

## 15. Wireshark Display Filters

The original Foundation documentation identifies the following useful display filters.

### TCP Traffic

```wireshark
tcp
```

Displays packets decoded as TCP.

### HTTP Traffic

```wireshark
http
```

Displays packets decoded as HTTP.

### Communication Between Both Lab Servers

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20
```

Displays IPv4 traffic involving both lab servers.

### TCP Port 80

```wireshark
tcp.port == 80
```

Displays TCP packets with source or destination port 80.

### Original Display Filter Summary

| Filter | Purpose |
|---|---|
| `tcp` | Inspect TCP communication |
| `http` | Inspect HTTP messages |
| Both lab IP addresses | Isolate communication between the servers |
| `tcp.port == 80` | Inspect TCP/80 traffic |

Additional documented filtering practice included:

- Source and destination IP addresses.
- Traffic direction.
- TCP source and destination ports.
- TCP flags.
- HTTP protocol identification.
- Logical operators.

---

## 16. Supplementary Diagnostic Filters

The following filters provide reusable troubleshooting references.

They are not presented as exact filter expressions confirmed to have been executed during the original exercise.

### Source Address

```wireshark
ip.src == 192.168.50.10
```

Displays IPv4 packets sourced from Server01.

### Destination Address

```wireshark
ip.dst == 192.168.50.20
```

Displays IPv4 packets destined for Server02.

### TCP Destination Port

```wireshark
tcp.dstport == 80
```

Displays TCP packets destined for port 80.

### TCP Source Port

```wireshark
tcp.srcport == 80
```

Displays TCP packets originating from port 80.

### Initial SYN Packets

```wireshark
tcp.flags.syn == 1 &&
tcp.flags.ack == 0
```

Displays SYN packets without the ACK flag.

### SYN/ACK Packets

```wireshark
tcp.flags.syn == 1 &&
tcp.flags.ack == 1
```

Displays packets with both SYN and ACK flags.

### HTTP GET Requests

```wireshark
http.request.method == "GET"
```

Displays HTTP GET requests.

### HTTP 200 Responses

```wireshark
http.response.code == 200
```

Displays HTTP responses with status code 200.

### TCP FIN Packets

```wireshark
tcp.flags.fin == 1
```

Displays packets with the FIN flag.

### TCP Reset Packets

```wireshark
tcp.flags.reset == 1
```

Displays packets with the RST flag.

### Capture Filters Versus Display Filters

| Filter Type | Purpose |
|---|---|
| Capture filter | Determines which packets are selected for recording |
| Display filter | Determines which recorded packets are displayed |

Display filters do not modify the original packet capture.

Capture filters and Wireshark display filters use different expression syntax.

The original tcpdump capture filter was:

```text
host 192.168.50.10 and tcp port 80
```

A corresponding Wireshark display filter is:

```wireshark
ip.addr == 192.168.50.10 &&
tcp.port == 80
```

Both expressions restrict attention to traffic involving the specified host and TCP port, but they operate at different stages of packet analysis.

---

## 17. Findings

The original documented analysis and subsequent raw PCAP verification established:

- A complete ten-packet TCP and HTTP conversation.
- Successful TCP three-way handshake.
- Client communication from TCP port 45888.
- Server communication through TCP port 80.
- Successful HTTP GET request.
- HTTP/1.1 200 OK response.
- Identification of HTTP request and response headers.
- An advertised HTTP response body length of 45 bytes.
- Successful retrieval of the expected Nginx webpage.
- HTTP request and response correlation.
- A verified 1.853 ms request-to-response interval.
- A verified 39.714 ms complete capture duration.
- Visibility of unencrypted HTTP application data.
- Orderly TCP connection termination.
- No TCP reset within the supplied capture.
- Wireshark packet inspection and display filtering.
- TCP stream reconstruction.

The observed traffic establishes a known-good reference for successful HTTP communication between the two lab servers.

---

## 18. Troubleshooting Relevance

This capture provides a baseline for differentiating successful application communication from common network and service failures.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN without a response | Investigate reachability, filtering, packet loss, or destination availability |
| SYN followed by RST/ACK | Investigate closed ports or active connection rejection |
| Completed TCP handshake | TCP connection establishment succeeded |
| HTTP 200 OK with expected content | The observed application request succeeded |
| HTTP 403 Forbidden | Investigate authorization, permissions, or access restrictions |
| HTTP 404 Not Found | Investigate resource paths and application configuration |
| Unexpected TCP reset | Investigate connection rejection or abrupt termination |
| FIN and ACK exchange | Evidence of orderly TCP connection termination |

These patterns provide diagnostic clues rather than definitive root-cause identification without supporting evidence.

### Layered Troubleshooting Interpretation

| Layer | Relevant Verification |
|---|---|
| Layer 2 — Data Link | Interface state and neighbor resolution |
| Layer 3 — Network | IP addressing, routing, and ICMP |
| Layer 4 — Transport | TCP ports, handshake, and connection state |
| Layer 7 — Application | HTTP request, response status, and returned content |

The successful HTTP capture primarily demonstrates Layer 4 and Layer 7 communication over the observed IPv4 network.

The capture does not contain a separate ARP exchange.

ARP behavior is examined in FND-002.

ICMP behavior is examined in FND-003.

### Why a Successful Ping Is Not Sufficient

A successful ping establishes the tested ICMP reachability.

It does not independently establish that:

- TCP port 80 is accessible.
- Nginx is listening.
- The HTTP request succeeds.
- The expected webpage is returned.

Application-specific verification is therefore necessary when investigating web service availability.

---

## 19. Complementary Linux Diagnostics

The following commands provide supplementary host-level and application-level troubleshooting references.

They are not presented as additional troubleshooting steps performed during this foundational exercise.

### Client-Side Diagnostics

Device: Ubuntu-Server01

```bash
ip addr show
ip link show
ip route get 192.168.50.20
ip neigh show
ping -c 4 192.168.50.20
nc -zv 192.168.50.20 80
curl -v http://192.168.50.20
```

### Client Command Interpretation

| Command | Purpose |
|---|---|
| `ip addr show` | Verify interface addressing |
| `ip link show` | Inspect interface state |
| `ip route get` | Inspect the selected destination route |
| `ip neigh show` | Inspect neighbor resolution |
| `ping -c 4` | Test IPv4 reachability |
| `nc -zv` | Test remote TCP port connectivity |
| `curl -v` | Inspect HTTP communication |

The client-side commands support progressive investigation from local configuration to application-layer connectivity.

### Server-Side Diagnostics

Device: Ubuntu-Server02

```bash
ip addr show
ip link show
sudo ss -lntp 'sport = :80'
systemctl status nginx
sudo ufw status verbose
```

### Server Command Interpretation

| Command | Purpose |
|---|---|
| `ip addr show` | Verify server addressing |
| `ip link show` | Inspect server interface state |
| `ss -lntp` | Inspect listening TCP sockets and processes |
| `systemctl status nginx` | Inspect Nginx service state |
| `ufw status verbose` | Inspect host-based firewall policy |

### Nginx Log Inspection

Device: Ubuntu-Server02

```bash
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
```

| Log | Purpose |
|---|---|
| access.log | Inspect recorded HTTP requests |
| error.log | Inspect recorded Nginx errors |

These commands can help correlate packet-level observations with application behavior.

Actual log locations depend on the active Nginx configuration.

### Local HTTP Verification

Device: Ubuntu-Server02

```bash
curl -v http://127.0.0.1
```

A local HTTP test can help distinguish application availability from remote network connectivity problems.

However, a successful loopback test does not independently establish remote TCP accessibility.

The service must also listen on an appropriate network address, and the relevant network and firewall policies must permit the traffic.

---

## 20. Technical Interview Review

### How Would You Explain This Exercise During an Interview?

I captured and analyzed a successful TCP and HTTP conversation between two Ubuntu Server virtual machines.

Ubuntu-Server01 acted as the HTTP client, and Ubuntu-Server02 hosted the Nginx web service.

I used tcpdump during the Linux networking lab to capture traffic and Wireshark to inspect the communication.

I identified the TCP three-way handshake, the HTTP GET request, the HTTP 200 OK response, the returned webpage content, and the orderly TCP termination sequence.

I also examined the HTTP headers, client and server ports, and request-to-response timing.

The supplied foundation PCAP contains ten packets, with a verified HTTP response interval of 1.853 milliseconds.

This exercise established a known-good baseline that I could compare against later troubleshooting scenarios involving failed connections, service availability, and application access restrictions.

### Why Did You Use tcpdump?

tcpdump allowed me to capture network traffic directly from the Linux environment.

I could restrict the capture to the relevant interface, client address, and TCP service port.

The saved PCAP could then be analyzed offline.

### Why Did You Use Wireshark?

Wireshark provided detailed graphical inspection of the captured communication.

I could examine packet order, protocol headers, TCP flags, HTTP messages, and the reconstructed TCP stream.

### Why Did You Filter TCP Port 80?

The Nginx service used TCP port 80 for HTTP communication.

Filtering that port helped isolate the relevant application conversation.

### What Is the TCP Three-Way Handshake?

The TCP three-way handshake consists of SYN, SYN/ACK, and ACK.

It establishes the TCP connection and synchronizes the sequence information required for communication.

### What Does a Successful TCP Handshake Prove?

It proves that the observed endpoints successfully established a TCP connection.

It does not independently establish that the application processed a request successfully.

### Why Did the Client Use Port 45888?

The client used that port for the observed connection to the server.

Client applications commonly use temporary source ports when initiating connections.

The server used TCP port 80 as its HTTP service port.

### What Does HTTP GET Mean?

GET requests a representation of a specified resource.

In this capture, the client requested the root webpage from the Nginx server.

### What Does HTTP 200 OK Mean?

It indicates that the server successfully handled the observed HTTP request.

I also inspected the returned webpage content to verify that the expected resource was retrieved.

### What Is the Difference Between a TCP ACK and HTTP 200 OK?

A TCP ACK acknowledges received TCP sequence information.

HTTP 200 OK is an application-layer response indicating successful handling of an HTTP request.

A TCP acknowledgment does not independently establish application success.

### Why Did You Inspect the HTTP Response Body?

An HTTP status code provides useful application information.

Inspecting the response body also established that the expected Ubuntu-Server02 lab webpage was returned.

### What Does Content-Length Mean?

It identifies the length of the HTTP message body in bytes.

The response advertised a Content-Length of 45 bytes.

It does not represent the complete packet or all HTTP response headers.

### What Was the HTTP Response Time?

The observed request-to-response interval was 1.853 milliseconds.

That measurement was independently confirmed from the supplied packet timestamps.

### Was 1.853 ms the Network Latency?

Not necessarily.

It represents the elapsed time between the captured HTTP request and corresponding response.

It may include network transit and server-side processing.

### What Was the Complete Capture Duration?

The complete capture duration was 39.714 milliseconds.

It included the observed TCP handshake, HTTP exchange, and termination.

It was different from the HTTP request-to-response interval.

### Why Did the Connection Close Despite Keep-Alive?

The keep-alive header indicated persistent HTTP connection behavior was available.

It did not require the client to maintain the connection indefinitely.

The client initiated an orderly TCP closure after the observed transaction.

### What Does FIN Mean?

FIN indicates that the sender has finished sending data in its direction of the TCP connection.

It is used during orderly TCP connection termination.

### What Is the Difference Between FIN and RST?

FIN participates in orderly TCP connection closure.

RST resets a TCP connection or rejects certain connection attempts.

A reset must be interpreted using the surrounding packet behavior and relevant host configuration.

### Why Were There Only Three Termination Packets?

The server combined its acknowledgment of the client FIN with its own FIN.

The client then acknowledged the server FIN.

This produced the observed three-packet termination sequence.

### Why Was the HTTP Content Visible in Wireshark?

The observed HTTP communication was unencrypted.

The application payload could therefore be inspected directly.

Encrypted application traffic generally requires appropriate decryption material to inspect protected payloads.

### What Is Follow TCP Stream?

Follow TCP Stream reconstructs the captured data associated with a selected TCP conversation.

It can help inspect application exchanges such as HTTP requests and responses.

### What Is the Difference Between Capture and Display Filters?

Capture filters determine which packets are selected for recording.

Display filters determine which already-recorded packets are displayed during analysis.

Display filtering does not modify the original capture.

### Did This Capture Verify DNS?

No.

The HTTP request used the server's IPv4 address directly.

DNS resolution is examined separately in the DNS foundation exercise.

### How Would You Investigate a Failed HTTP Connection?

I would verify the client's IP configuration, interface state, route selection, and neighbor resolution.

I would then test TCP port connectivity and inspect the HTTP response.

On the server, I would verify the listening socket, Nginx service state, firewall configuration, and application logs.

Packet captures would help correlate the observed failure with those host-level findings.

### Why Was This Foundation Exercise Important?

It established what successful TCP and HTTP communication looks like.

That baseline makes it easier to recognize abnormal packet behavior during later troubleshooting tickets.

---

## 21. Skills Demonstrated

### Linux Networking

- Linux packet capture using tcpdump.
- Capture interface selection.
- Capture filtering.
- Saved packet capture inspection.
- Offline packet analysis.

### Network Protocol Analysis

- IPv4 endpoint identification.
- TCP source and destination port identification.
- TCP three-way handshake analysis.
- TCP flag interpretation.
- TCP acknowledgment analysis.
- TCP connection termination analysis.
- Identification of a complete TCP conversation.

### Application-Layer Analysis

- HTTP request interpretation.
- HTTP response interpretation.
- HTTP header inspection.
- HTTP response status interpretation.
- Returned webpage verification.
- HTTP request-to-response timing analysis.
- Plaintext application protocol inspection.

### Wireshark

- Packet List inspection.
- Packet Details inspection.
- Packet Bytes inspection.
- Display filtering.
- TCP stream reconstruction.
- Protocol-layer correlation.

### IT Operations and Troubleshooting

- Known-good communication baseline establishment.
- Network and application connectivity differentiation.
- Evidence-based troubleshooting.
- Packet-level verification.
- Structured technical documentation.
- Preservation of original packet evidence.

These skills were demonstrated or reinforced through a completed foundational packet analysis exercise.

---

## 22. Key Troubleshooting Lessons

- Verify endpoint addressing and interface state before investigating higher-layer problems.
- Inspect routing and neighbor resolution when relevant.
- A successful ping does not independently establish application availability.
- A successful TCP handshake does not independently establish application functionality.
- Inspect HTTP response status and returned content.
- Distinguish TCP acknowledgments from application-layer responses.
- Distinguish HTTP response timing from total capture duration.
- Do not interpret one transaction as a general performance benchmark.
- Distinguish orderly TCP termination from connection resets.
- Correlate packet behavior with service state, firewall configuration, and application logs.
- Understand the difference between capture filters and display filters.
- Preserve original packet captures for repeatable analysis.
- Distinguish documented historical observations from independently verified raw packet evidence.

---

## 23. Supporting Evidence

### Raw Packet Capture

The original supplied packet capture is:

```text
Foundation_01_HTTP_Success_Server01_Server02(2).pcap
```

The verified file contains:

| Attribute | Verified Result |
|---|---|
| File size | 1,226 bytes |
| Packet count | 10 |
| Capture duration | 0.039714 seconds |
| HTTP request frame | 4 |
| HTTP response frame | 6 |
| HTTP response interval | 1.853 ms |
| TCP reset packets | 0 |

### Evidence Preservation

The original supplied PCAP was preserved without modification.

The copy included in the corrected master archive is byte-identical to the original uploaded file.

### Evidence Publication

The raw capture is available within the corrected master archive.

Final repository placement and publication verification remain part of the portfolio evidence phase.

No unverified GitHub download path is provided.

The historical filename and standardized portfolio filename are retained for documentation traceability.

Their byte-for-byte equivalence to the historical `lab-http.pcap` has not been established.

---

## 24. Source Documentation

This exercise is supported by the following corrected Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Command_Reference_FINAL.docx`

### Raw Evidence Source

```text
Foundation_01_HTTP_Success_Server01_Server02(2).pcap
```

The Foundation document supports the original exercise context, documented packet sequence, protocol observations, capture duration, and Wireshark analysis techniques.

The Linux Command Reference supports the historical capture-generation and capture-inspection commands.

The supplied raw PCAP independently confirms the observed endpoints, TCP flags, HTTP messages, returned webpage content, packet count, and timing measurements.

Supplementary technical explanations, diagnostic commands, and interview questions are distinguished from documented exercise execution.

---

## 25. Scope and Limitations

This exercise represents completed foundational packet analysis within a controlled Linux networking homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

The supplied raw capture establishes:

- Successful TCP connection establishment.
- Successful HTTP request and response communication.
- Retrieval of the expected webpage content.
- The observed request-to-response interval.
- The complete capture duration.
- Orderly TCP connection termination.

The capture does not independently establish:

- DNS resolution.
- IPv6 HTTP connectivity.
- HTTPS or TLS operation.
- Application authentication.
- Long-term service availability.
- General network latency.
- Isolated server processing time.
- Sustained throughput.
- Application load-testing results.
- Production SLA compliance.
- The complete firewall configuration.
- The complete Nginx configuration.
- A separate ARP or ICMP exchange.
- The original tcpdump kernel-drop statistics.
- Byte-for-byte equivalence with the historical `lab-http.pcap`.

The original Wireshark analysis techniques are supported by the lab documentation.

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
| Packet count | 10 — verified |
| TCP connection establishment | Verified |
| HTTP GET request | Verified |
| HTTP 200 OK response | Verified |
| Expected webpage content | Verified |
| HTTP response interval | 1.853 ms — verified |
| Complete capture duration | 39.714 ms — verified |
| TCP connection termination | Verified |
| TCP resets | None observed |
| Repository evidence publication | Pending final verification |
| Technical outcome | Successful TCP and HTTP communication |

This exercise establishes a known-good packet analysis reference for subsequent Linux and Wireshark troubleshooting activities.

It demonstrates TCP connection analysis, HTTP application verification, packet timing interpretation, Wireshark filtering, TCP stream reconstruction, and evidence-based network troubleshooting within a controlled homelab environment.

It is not classified as a guided or independent troubleshooting ticket.
