# INC-004 — HTTP 403 Forbidden / Web Resource Permission Failure

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-004 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Incident Category | Application Connectivity and Filesystem Permissions |
| Environment | Controlled Linux Homelab |
| Source Device | Ubuntu-Server01 |
| Affected Device | Ubuntu-Server02 |
| Affected Service | Nginx |
| Application Protocol | HTTP |
| Transport Protocol | TCP |
| Destination Port | 80 |
| Root Cause | Restrictive Directory Permissions |
| Tools | Linux CLI, Nginx, curl, tcpdump, Wireshark, namei |

This guided troubleshooting exercise demonstrates a structured investigation of an HTTP 403 Forbidden response despite operational network connectivity and web service availability.

The investigation combines HTTP request and response analysis, Nginx error log inspection, Linux filesystem permission analysis, corrective configuration changes, and post-resolution resource-access verification.

---

## Lab Environment

| Component | Configuration |
|---|---|
| HTTP Client | Ubuntu-Server01 |
| Client IPv4 Address | 192.168.50.10/24 |
| Web Server | Ubuntu-Server02 |
| Server IPv4 Address | 192.168.50.20/24 |
| Internal Network | labnet |
| Internal IPv4 Subnet | 192.168.50.0/24 |
| Internal Network Interface | enp0s8 |
| Web Service | Nginx |
| Destination Port | TCP/80 |
| Requested URI | /scenario04/ |
| Affected Directory | /var/www/html/scenario04 |
| Requested File | /var/www/html/scenario04/index.html |
| Error Log | /var/log/nginx/error.log |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |

The two virtual machines communicate through the same private IPv4 subnet.

The web resource was accessed using unencrypted HTTP during this controlled troubleshooting exercise.

---

## 1. Reported Issue

Server01 could successfully reach the web server on Server02, but requesting the following resource returned an HTTP 403 Forbidden response instead of the expected web content:

```text
http://192.168.50.20/scenario04/
```

The troubleshooting objectives were to:

- Verify basic network connectivity.
- Verify TCP/80 and web service availability.
- Reproduce the HTTP resource-access failure.
- Capture and analyze HTTP communication.
- Identify the application-layer response.
- Inspect Nginx error logs.
- Examine the complete filesystem path.
- Identify the underlying permission failure.
- Restore appropriate directory permissions.
- Verify successful access to the expected web resource.
- Correlate host-level and packet-level evidence.

---

## 2. Initial Assessment

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Basic Network Connectivity | Operational |
| Server02 Reachability | Successful |
| TCP/80 Availability | Operational |
| Nginx Service | Running |
| HTTP Request Delivery | Successful |
| HTTP Response | 403 Forbidden |
| Nginx Error | Permission denied |
| Expected Web Content | Unavailable |

The documented symptoms established that Server01 could communicate with Server02 and reach the Nginx web service.

However, the requested web resource remained inaccessible.

These observations justified further investigation of the application-layer response and server-side resource-access configuration rather than immediately modifying network settings or restarting the web service.

---

## 3. Troubleshooting and Investigation

### Step 1 — Network and Web Service Availability Verification

The original guided troubleshooting documentation established that:

- Server02 remained reachable from Server01.
- TCP port 80 was accessible.
- Nginx was running normally.
- HTTP requests successfully reached Server02.

### Documented Communication Endpoints

| Parameter | Value |
|---|---|
| Source Device | Server01 |
| Source IPv4 Address | 192.168.50.10 |
| Destination Device | Server02 |
| Destination IPv4 Address | 192.168.50.20 |
| Destination TCP Port | 80 |

The successful HTTP communication established that the tested web service was reachable.

It did not independently establish that the requested application resource was accessible.

The original guided troubleshooting document does not specify every initial IP configuration, routing, or service availability verification command.

For similar incidents, IP configuration, routing, and service availability should be verified before investigating higher-layer failures.

Corresponding supplementary diagnostic commands are included later in this ticket.

---

### Step 2 — Reproduce the HTTP Failure

The HTTP resource-access failure was reproduced using curl from Server01.

A command corresponding to the documented request is:

```bash
curl http://192.168.50.20/scenario04/
```

This command is reconstructed from the documented destination and requested URI rather than reproduced from an exact original command transcript.

### Command Breakdown

| Component | Purpose |
|---|---|
| `curl` | Transfer data using the specified application protocol |
| `http://` | Specify unencrypted HTTP |
| `192.168.50.20` | Specify Server02 as the destination |
| `/scenario04/` | Specify the requested web resource |

### Documented HTTP Response

```text
HTTP/1.1 403 Forbidden
```

The HTTP status line is established by the original guided troubleshooting documentation and its recorded HTTP packet observations.

Ordinary curl output normally displays the response body rather than the HTTP response headers.

The following supplementary command includes both response headers and body:

```bash
curl -i http://192.168.50.20/scenario04/
```

The exact original curl options are not recorded in the primary source.

### Initial Interpretation

The HTTP 403 Forbidden response established that the web server understood the request but refused to fulfill it.

A 403 response alone does not establish the specific underlying cause.

Possible causes in other environments include:

- Restrictive filesystem permissions.
- Application authorization policies.
- Web server access-control configuration.
- Directory access restrictions.
- Additional operating system security controls.

Further server-side investigation was necessary to identify the actual cause of the documented failure.

---

### Step 3 — Capture and Analyze HTTP Communication

TCP and HTTP traffic was captured using tcpdump and analyzed in Wireshark.

The original guided troubleshooting document confirms tcpdump usage but does not record the exact capture command.

### Documented HTTP Request

```http
GET /scenario04/ HTTP/1.1
```

### Documented HTTP Response

```http
HTTP/1.1 403 Forbidden
```

### Observed Packet Behavior

| Verification Item | Documented Result |
|---|---|
| HTTP Client | 192.168.50.10 |
| HTTP Server | 192.168.50.20 |
| HTTP Method | GET |
| Requested URI | /scenario04/ |
| HTTP Version | HTTP/1.1 |
| Response Status Code | 403 |
| Response Reason Phrase | Forbidden |
| HTTP Request Delivery | Successful |
| HTTP Response Delivery | Observed |

The packet observations established that the request reached the web server and that the server returned an application-layer response.

This shifted the investigation away from basic network connectivity and toward the web server's handling of the requested resource.

The HTTP exchange did not independently establish the filesystem permission root cause.

---

### Step 4 — Inspect Nginx Error Logs

The Nginx error log was inspected on Server02:

```text
/var/log/nginx/error.log
```

The documented log evidence identified the following resource:

```text
/var/www/html/scenario04/index.html
```

The error included:

```text
(13: Permission denied)
```

The original guided troubleshooting document associates this error with the following request from Server01:

```http
GET /scenario04/ HTTP/1.1
```

### Documented Log Findings

| Parameter | Observed Value |
|---|---|
| Web Service | Nginx |
| Client IPv4 Address | 192.168.50.10 |
| Requested URI | /scenario04/ |
| Affected File | /var/www/html/scenario04/index.html |
| Operating System Error Number | 13 |
| Error Description | Permission denied |

The error provided server-side evidence that filesystem access permissions were involved in the HTTP failure.

The HTTP status code identified the application-layer symptom, while the Nginx error log provided additional context about the underlying cause.

The exact log inspection command and complete original log transcript are not recorded in the primary source.

---

### Step 5 — Inspect Filesystem Permissions

Linux filesystem inspection utilities were used to examine the affected directory and complete resource path.

The original guided troubleshooting document explicitly identifies the use of:

```bash
ls
```

```bash
namei -l
```

The exact initial arguments for these utilities are not fully recorded.

The investigation identified the following directory:

```text
/var/www/html/scenario04
```

### Documented Ownership and Permissions

```text
drwx------ root root
```

| Attribute | Observed Configuration |
|---|---|
| Owner | root |
| Group | root |
| Numeric Permissions | 700 |
| Symbolic Permissions | drwx------ |
| Owner Permissions | Read, write, execute |
| Group Permissions | None |
| Other Permissions | None |

The restrictive directory permissions prevented the Nginx worker process from traversing the directory and accessing index.html.

The original guided troubleshooting document identifies the Nginx worker process as affected but does not establish its exact username or group membership.

No specific worker account is attributed to the original exercise without additional evidence.

---

## 4. Root Cause Analysis

### Identified Root Cause

The following directory was owned by root:root and configured with restrictive mode 700 permissions:

```text
/var/www/html/scenario04
```

The Nginx worker process lacked the applicable permission to traverse the directory and access the requested index.html resource.

This resulted in an HTTP 403 Forbidden response despite operational network connectivity and web service availability.

### Supporting Evidence

- Server02 remained reachable from Server01.
- TCP port 80 was accessible.
- Nginx was running normally.
- The HTTP GET request reached Server02.
- Wireshark showed an HTTP 403 Forbidden response.
- Nginx reported operating system error 13, Permission denied.
- Filesystem inspection identified restrictive directory permissions.
- The affected directory was owned by root:root.
- Correcting the directory permissions restored access to the expected web resource.

### Root Cause Classification

| Category | Finding |
|---|---|
| Network Connectivity | Operational |
| TCP Service Availability | Operational |
| Nginx Service Availability | Operational |
| HTTP Request Delivery | Successful |
| HTTP Resource Access | Denied |
| Filesystem Directory Permissions | Restrictive |
| Primary Root Cause | Directory traversal permission failure |

The combined host-level and packet-level evidence established that the failure was related to filesystem resource permissions rather than a network outage or complete web service outage.

---

## 5. Linux Filesystem Permission Analysis

Linux standard permission bits define access for the owner, group, and other users.

### Directory Permission Meanings

| Permission | Symbol | Numeric Value | Directory-Specific Purpose |
|---|---|---|---|
| Read | r | 4 | List directory entries |
| Write | w | 2 | Modify directory entries, subject to applicable permissions |
| Execute | x | 1 | Search and traverse the directory |

Directory execute permission is required to traverse a directory and access known entries within it, subject to other applicable access controls.

Directory read permission allows directory entries to be listed.

Directory write permission controls modifications to directory entries in conjunction with applicable traversal permissions and other filesystem restrictions.

### Original Directory Permissions

```text
700
drwx------
```

| Access Category | Read | Write | Execute |
|---|---|---|---|
| Owner | Yes | Yes | Yes |
| Group | No | No | No |
| Other | No | No | No |

The standard mode bits granted access to the owner while denying group and other access.

Under the documented lab configuration, the Nginx worker process could not traverse the affected directory.

### Complete Filesystem Path Considerations

Access to a file depends on more than the permissions of the file itself.

Relevant factors can include:

- Permissions of each parent directory.
- File ownership.
- File group membership.
- File permission bits.
- Access-control lists.
- Effective service account privileges.
- Additional operating system security controls.

A readable file may remain inaccessible when a process cannot traverse one of its parent directories.

The original investigation used namei to identify the restrictive directory within the complete resource path.

---

## 6. Resolution

The affected directory permissions were corrected on Server02.

### Documented Corrective Command

```bash
sudo chmod 755 /var/www/html/scenario04
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `chmod` | Modify filesystem permission bits |
| `755` | Grant owner read/write/execute and group/other read/execute |
| `/var/www/html/scenario04` | Specify the affected directory |

### Corrected Directory Permissions

```text
755
drwxr-xr-x
```

| Access Category | Read | Write | Execute |
|---|---|---|---|
| Owner | Yes | Yes | Yes |
| Group | Yes | No | Yes |
| Other | Yes | No | Yes |

The correction restored the directory traversal permission required by the Nginx worker process under the documented lab configuration.

The resulting standard permission bits did not grant group or other users directory write access.

### Before and After Comparison

| Attribute | Before Resolution | After Resolution |
|---|---|---|
| Numeric Permissions | 700 | 755 |
| Symbolic Permissions | drwx------ | drwxr-xr-x |
| Owner Access | Read, write, execute | Read, write, execute |
| Group Access | None | Read, execute |
| Other Access | None | Read, execute |
| Required Directory Traversal | Denied | Restored |
| HTTP Resource Access | Forbidden | Restored |

### Resolution Scope

The documented corrective command targeted the affected directory.

The command did not include a recursive option.

The original guided troubleshooting document does not establish additional corrective actions involving:

- Recursive permission modifications.
- Ownership changes.
- Group membership changes.
- File permission modifications.
- Nginx configuration changes.
- Nginx service restart.
- Firewall configuration changes.
- Network configuration changes.
- Use of mode 777.

No additional corrective actions are attributed to the original exercise.

---

## 7. Post-Resolution Filesystem Verification

Following the directory permission correction, the complete filesystem path was inspected.

### Documented Verification Command

```bash
namei -l /var/www/html/scenario04/index.html
```

### Command Breakdown

| Component | Purpose |
|---|---|
| `namei` | Examine the components of a filesystem path |
| `-l` | Display detailed path information, including ownership and permissions |
| `/var/www/html/scenario04/index.html` | Specify the complete requested resource path |

The original guided troubleshooting document establishes that the corrected path permissions were verified.

The exact complete namei output is not reproduced because the primary source does not provide a complete command transcript.

### Verification Objectives

The filesystem verification was used to establish that:

- The affected directory permissions had been corrected.
- The complete resource path could be inspected.
- The previously identified traversal restriction had been addressed.

The successful subsequent HTTP request provided additional confirmation that the web service could access the intended resource.

---

## 8. Post-Resolution HTTP Verification

After correcting and verifying the filesystem permissions, the original HTTP request was repeated from Server01 using curl.

### Documented HTTP Response

```http
HTTP/1.1 200 OK
```

The expected web content was returned.

The original guided troubleshooting document identifies the expected content as:

```text
Scenario 04 HTTP Test
```

This text identifies the documented expected content rather than reproducing a complete verified HTML response body.

### Verification Results

| Verification Item | Result |
|---|---|
| Subsequent HTTP Request | Successful |
| Requested URI | /scenario04/ |
| HTTP Response Status | 200 OK |
| Expected Web Content | Returned |
| Original 403 Condition | Resolved |
| Resource Availability | Restored |

The exact curl options used during post-resolution verification are not recorded in the original guided troubleshooting document.

The successful HTTP status and expected response content collectively established that access to the intended web resource was restored.

---

## 9. Wireshark Packet Analysis

The original guided troubleshooting document records packet observations associated with both the failed and successful HTTP exchanges.

### Stage 1 — Failed HTTP Resource Access

| Observed Event | Result |
|---|---|
| HTTP Request Delivery | Successful |
| HTTP Request Method | GET |
| Requested URI | /scenario04/ |
| HTTP Response | 403 Forbidden |
| Requested Resource Access | Denied |

### Conceptual Failure Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:80

    GET /scenario04/ HTTP/1.1 ---->

        <---- HTTP/1.1 403 Forbidden

    Requested resource inaccessible
```

This diagram illustrates the documented HTTP request-response relationship.

It does not reproduce exact TCP packet ordering, packet counts, timestamps, sequence numbers, or connection termination behavior.

---

### Stage 2 — Successful HTTP Resource Access

After the directory permissions were corrected, Wireshark showed the same HTTP request followed by a successful response.

| Observed Event | Result |
|---|---|
| HTTP Request Method | GET |
| Requested URI | /scenario04/ |
| HTTP Response | 200 OK |
| Expected Web Content | Returned according to the original verification |
| Requested Resource Access | Restored |

### Conceptual Successful Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:80

    GET /scenario04/ HTTP/1.1 ---->

        <---------- HTTP/1.1 200 OK

    Expected web content returned
```

The documented HTTP exchanges establish that the previously forbidden resource became accessible after the directory permission correction.

The exact packet sequence and transport-layer behavior of the successful exchange are not independently established by a standalone success PCAP during the current documentation review.

---

## 10. TCP Connection Behavior

HTTP/1.1 commonly operates over TCP.

TCP provides reliable, ordered byte-stream communication between endpoints.

### Standard TCP Three-Way Handshake

| Stage | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Initiate TCP connection establishment |
| 2 | SYN, ACK | Acknowledge the client's SYN and synchronize the server's sequence number |
| 3 | ACK | Complete TCP connection establishment |

A successful TCP handshake establishes transport-layer connectivity.

It does not independently establish that a requested application resource is accessible.

### Application-Layer Failure Within TCP

An HTTP 403 Forbidden response can occur within an otherwise operational TCP connection.

TCP can successfully deliver both the HTTP request and the HTTP error response even though the requested resource remains inaccessible.

This distinction is important when separating network transport failures from application-layer resource-access failures.

### Historical Supplementary TCP Analysis

The original repository Markdown included detailed supplementary packet observations describing:

- TCP three-way handshake completion.
- HTTP request transmission.
- HTTP response transmission.
- TCP data acknowledgments.
- TCP connection termination.
- TCP flag inventories.
- Directional packet counts.
- Client source port information.

The original guided troubleshooting document establishes successful HTTP request-response communication.

The exact TCP handshake packets, flag inventories, connection termination sequence, and reset counts require original PCAP verification.

These historical packet observations are not presented as independently verified measurements.

---

## 11. TCP Sequence and Acknowledgment Principles

TCP sequence numbers identify positions within the transmitted byte stream.

TCP acknowledgment numbers ordinarily identify the next sequence number expected from the communicating endpoint.

A SYN consumes one sequence number.

A FIN also consumes one sequence number.

### Illustrative TCP Handshake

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

This example assumes a conventional handshake without application data in the SYN segments.

### Illustrative HTTP Data Acknowledgment

```text
Initial data sequence number: S
TCP payload length: L bytes

Expected cumulative acknowledgment:

ACK = S + L
```

This example assumes the corresponding data was received in sequence and acknowledged cumulatively.

### Illustrative FIN Acknowledgment

```text
FIN sequence number: F

Expected acknowledgment:

ACK = F + 1
```

These examples illustrate standard TCP sequence and acknowledgment behavior.

A TCP acknowledgment confirms receipt of the corresponding sequence space at the transport layer.

It does not independently establish that the receiving application successfully processed the data or fulfilled the request.

Exact sequence numbers, acknowledgment numbers, TCP payload lengths, and FIN acknowledgment values recorded in the historical repository analysis require original PCAP verification.

---

## 12. HTTP Request and Response Interpretation

### Documented HTTP Request Line

```http
GET /scenario04/ HTTP/1.1
```

| Component | Purpose |
|---|---|
| GET | Request a representation of the specified resource |
| /scenario04/ | Identify the requested resource |
| HTTP/1.1 | Specify the HTTP protocol version |

### Documented Failed Response Status Line

```http
HTTP/1.1 403 Forbidden
```

| Component | Purpose |
|---|---|
| HTTP/1.1 | Specify the HTTP protocol version |
| 403 | Identify the response status code |
| Forbidden | Describe the response status |

### Documented Successful Response Status Line

```http
HTTP/1.1 200 OK
```

| Component | Purpose |
|---|---|
| HTTP/1.1 | Specify the HTTP protocol version |
| 200 | Identify successful request handling |
| OK | Describe the response status |

The status line and request line are explicitly established by the original guided troubleshooting documentation.

The complete HTTP request headers, response headers, advertised software versions, and complete response bodies require original packet verification.

---

## 13. HTTP Status Code Analysis

HTTP status codes describe the outcome of application-layer requests.

### Common HTTP Status Codes

| Status Code | Name | General Meaning |
|---|---|---|
| 200 | OK | The request succeeded |
| 301 | Moved Permanently | The resource has a permanent redirect |
| 400 | Bad Request | The server cannot or will not process the request because of a perceived client error |
| 401 | Unauthorized | Valid authentication credentials are required |
| 403 | Forbidden | The server understood the request but refuses to fulfill it |
| 404 | Not Found | The requested resource was not found or its existence is not disclosed |
| 500 | Internal Server Error | An unexpected server condition prevented request fulfillment |
| 502 | Bad Gateway | A gateway or proxy received an invalid upstream response |
| 503 | Service Unavailable | The server is temporarily unable to handle the request |

These status codes provide supplementary HTTP troubleshooting context.

Only HTTP 403 Forbidden and HTTP 200 OK are established as observed responses during the original guided exercise.

### Failure Interpretation

The HTTP 403 response established that the request reached the web service and was refused.

The status code did not independently establish whether the denial resulted from filesystem permissions, application authorization, or another access-control mechanism.

Nginx error logs and filesystem inspection identified the actual root cause.

### Successful Response Interpretation

The HTTP 200 response established successful handling of the repeated request.

Verification of the expected Scenario 04 HTTP Test content provided additional evidence that the intended resource was restored.

---

## 14. HTTP Headers, Payloads, and Message Boundaries

### Common HTTP Header Fields

| Header | General Purpose |
|---|---|
| Host | Identify the requested host and optional port |
| User-Agent | Identify the advertised client software |
| Accept | Describe acceptable response media types |
| Server | Advertise server software information when provided |
| Date | Represent the message origination time advertised by the server |
| Content-Type | Describe the media type of the message content |
| Content-Length | Describe content length in bytes when applicable |
| Connection | Communicate connection-specific options |

These fields provide supplementary HTTP protocol analysis references.

Their exact presence and values in the original failure capture require raw PCAP verification.

The HTTP Date header is server-advertised information.

It is not an independently verified packet capture timestamp.

### HTTP/1.1 Message Structure

A conventional HTTP/1.1 message contains:

- A request line or response status line.
- Header fields.
- An empty line separating the header section from the message body.
- A message body when applicable.

HTTP/1.1 uses carriage return and line feed characters, represented as CRLF, to terminate lines in its conventional wire-format message structure.

### Content-Length Interpretation

When applicable, Content-Length specifies the length of the HTTP message content in bytes.

It does not include the HTTP header section.

For a conventional HTTP response containing a header section and a body:

```text
Complete HTTP message length =
Header section length + Message body length
```

The header section length in this example includes the status line, header fields, and terminating empty line.

The exact HTTP header length, response body length, Content-Length value, and complete payload size recorded in the historical repository analysis require original PCAP verification.

### TCP and HTTP Message Boundaries

TCP provides a byte-stream transport service.

An HTTP message may span multiple TCP segments.

A single TCP segment may also contain multiple HTTP message components.

HTTP response headers and body can appear within the same TCP segment, but this behavior must be established through packet inspection.

The historical observation that the original HTTP response headers and body occupied one TCP segment remains subject to raw PCAP verification.

### HTTP Connection Persistence

HTTP/1.1 supports persistent connections.

A persistent connection allows multiple HTTP exchanges to use the same TCP connection when applicable.

Connection persistence does not prevent either endpoint from closing the TCP connection.

The exact Connection header and client-initiated or server-initiated termination behavior of the original capture require original packet verification.

---

## 15. Packet Timing and Capture Scope

Packet timestamps can support measurements of network and application communication intervals.

### Common HTTP and TCP Timing Measurements

| Measurement | Purpose |
|---|---|
| SYN-to-SYN/ACK Interval | Measure the observed interval between connection initiation and the SYN/ACK response |
| TCP Handshake Duration | Measure the observed progression of connection establishment |
| HTTP Request-to-Response Interval | Measure the observed interval between a request and its corresponding response |
| Response Acknowledgment Interval | Measure the observed interval between response transmission and acknowledgment |
| Capture Duration | Measure the interval between the first and last captured packets |

These measurements depend on capture location, timestamp resolution, packet correlation, and capture boundaries.

An observed HTTP request-to-response interval does not independently establish isolated Nginx processing time.

It may include network communication, operating system processing, application handling, and other factors.

### Captured Frame Length Interpretation

Captured Ethernet frame lengths can include link-layer, network-layer, transport-layer, and application-layer information.

The difference between a captured frame length and its TCP payload length does not necessarily represent every byte transmitted on the physical medium.

Capture behavior can vary according to the data-link type, capture configuration, protocol headers, and whether fields such as the Ethernet frame check sequence are retained.

Exact frame lengths and header overhead require original packet verification.

### Historical Supplementary Packet Measurements

The original repository Markdown included detailed supplementary analysis of the failed HTTP capture, including:

- Total packet count.
- Capture duration.
- Client source port.
- Directional packet counts.
- TCP flag inventories.
- Individual packet timestamps.
- Timestamp resolution.
- Ethernet frame lengths.
- TCP payload lengths.
- Raw sequence and acknowledgment numbers.
- HTTP request and response header values.
- HTTP message body lengths.
- Complete HTML error response content.
- TCP connection termination behavior.

The historical numerical relationships were internally consistent during the documentation audit.

However, mathematical consistency does not independently establish that the underlying measurements match the original PCAP.

Exact capture-specific measurements remain subject to original packet verification.

---

## 16. Failure and Success Comparison

| Characteristic | Failed HTTP Exchange | Successful HTTP Exchange |
|---|---|---|
| Source Device | Server01 | Server01 |
| Destination Device | Server02 | Server02 |
| Destination TCP Port | 80 | 80 |
| Network Connectivity | Operational | Operational |
| Nginx Service Availability | Operational | Operational |
| HTTP Method | GET | GET |
| Requested URI | /scenario04/ | /scenario04/ |
| HTTP Version | HTTP/1.1 | HTTP/1.1 |
| HTTP Response | 403 Forbidden | 200 OK |
| Directory Permissions | 700 | 755 |
| Required Directory Traversal | Denied | Restored |
| Expected Web Content | Unavailable | Returned |
| Resource Availability | Failed | Restored |

The comparison demonstrates that a reachable web service can return an application-layer error when filesystem permissions prevent access to the requested resource.

The documented corrective action restored resource accessibility without requiring a documented network or web service availability repair.

Exact packet inventories and transport-layer comparisons require original packet verification.

---

## 17. Wireshark Display Filters

The following fourteen filters provide supplementary references for analyzing HTTP and TCP communication.

| Display Filter | Purpose |
|---|---|
| `http` | Display traffic decoded as HTTP |
| `tcp.port == 80` | Display TCP traffic involving port 80 |
| `ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display IPv4 traffic involving both lab servers |
| `tcp.port == 80 && ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display HTTP-related TCP traffic between both servers |
| `http.request` | Display decoded HTTP requests |
| `http.request.method == "GET"` | Display HTTP GET requests |
| `http.request.uri == "/scenario04/"` | Display HTTP requests for the affected resource |
| `http.response` | Display decoded HTTP responses |
| `http.response.code == 403` | Display HTTP 403 Forbidden responses |
| `http.response.code == 200` | Display HTTP 200 OK responses |
| `tcp.port == 80 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display TCP/80 SYN packets without ACK |
| `tcp.port == 80 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display TCP/80 SYN/ACK packets |
| `tcp.port == 80 && tcp.flags.fin == 1` | Display TCP/80 packets with the FIN flag set |
| `tcp.port == 80 && tcp.flags.reset == 1` | Display TCP/80 packets with the RST flag set |

These fourteen filters are supplementary analysis references.

The original guided troubleshooting document does not explicitly identify the execution of any particular Wireshark display filter.

Their inclusion does not imply that all fourteen filters were executed during the original exercise.

### Individual Connection Isolation

For captures containing multiple HTTP connections, Wireshark's Follow TCP Stream functionality can be used to isolate an individual TCP connection.

The applicable TCP stream index must be identified from the capture being analyzed.

Exact client source ports and TCP stream indices should not be assumed across separate captures.

### Successful Response Filter Scope

The HTTP 200 response filter is included as a reusable comparison reference.

Its inclusion does not establish the availability of a separate successful HTTP PCAP for this guided exercise.

### Filter Interpretation

HTTP-specific display filters depend on successful protocol dissection and the availability of corresponding application-layer fields.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## 18. Supplementary Linux Diagnostic Commands

The following twelve commands provide additional diagnostic options for similar HTTP resource-access incidents.

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify local IP configuration |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 |
| `nc -zv -w 3 192.168.50.20 80` | Test TCP/80 connection availability |
| `systemctl status nginx` | Inspect Nginx service status |
| `sudo ss -lntp 'sport = :80'` | Inspect listening TCP sockets on port 80 |
| `curl -i http://192.168.50.20/scenario04/` | Inspect HTTP response headers and body |
| `sudo tail -n 50 /var/log/nginx/error.log` | Inspect recent Nginx error log entries |
| `ls -ld /var/www/html/scenario04` | Inspect affected directory ownership and permissions |
| `ls -l /var/www/html/scenario04/index.html` | Inspect requested file ownership and permissions |
| `namei -l /var/www/html/scenario04/index.html` | Inspect ownership and permissions across the complete resource path |
| `ps -eo user,group,pid,comm` | Inspect process accounts, groups, identifiers, and command names |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 80'` | Capture TCP traffic involving HTTP port 80 |

These twelve commands provide supplementary host-level and packet-level troubleshooting references.

### Nginx Process Inspection

The process listing can be narrowed to entries containing nginx:

```bash
ps -eo user,group,pid,comm | grep nginx
```

This helps distinguish the Nginx master process from worker processes and identify the accounts under which they operate.

A substring-based grep filter may also match other command output containing the specified text.

The resulting process names and accounts should be inspected before drawing conclusions.

### Execution Context

IP configuration, route inspection, TCP connectivity testing, and HTTP client diagnostics should be performed from the initiating client when investigating client-to-server communication.

Nginx service status, listener inspection, error log inspection, filesystem permission inspection, and process inspection should be performed on the destination server.

Packet capture should be performed on the appropriate system and interface for the intended observation point.

### Evidence Attribution

The original guided troubleshooting document explicitly records the following complete verification command:

```bash
namei -l /var/www/html/scenario04/index.html
```

The original document also establishes the use of curl, tcpdump, ls, and namei -l during the investigation.

The remaining complete command forms in this section are supplementary references unless separately established by the original troubleshooting documentation.

---

## 19. Post-Resolution Verification Summary

| Verification Item | Documented Result |
|---|---|
| Basic Network Connectivity | Operational |
| TCP/80 Availability | Operational |
| Nginx Service Availability | Operational |
| HTTP GET Request Delivery | Documented |
| HTTP 403 Forbidden Response | Documented |
| Nginx Permission Error | Identified |
| Affected Directory | Identified |
| Original Directory Permissions | 700 |
| Directory Ownership | root:root |
| Directory Permission Correction | Completed |
| Corrected Directory Permissions | 755 |
| Complete Filesystem Path Verification | Completed |
| Subsequent HTTP Request | Successful |
| HTTP 200 OK Response | Documented |
| Expected Web Content | Returned |
| Original HTTP 403 Condition | Resolved |
| Exact TCP Packet Measurements | Raw PCAP verification pending |
| Exact HTTP Header and Body Measurements | Raw PCAP verification pending |
| Exact TCP Termination Sequence | Raw PCAP verification pending |

The combined host-level diagnostics and documented packet observations established that the original failure was caused by restrictive filesystem permissions rather than basic network connectivity or web service availability.

The original guided troubleshooting document confirms the successful technical outcome.

---

## 20. Supplementary Security Considerations

### Confidentiality

Traditional HTTP communication without TLS does not inherently provide transport encryption.

Unencrypted HTTP communication may expose:

- Requested URIs.
- Network endpoint information.
- HTTP request headers.
- HTTP response headers.
- Advertised client and server software information.
- Application response content.
- Authentication headers or session information when present.

The original guided troubleshooting document establishes the HTTP request URI and associated response status codes.

The exact additional information contained within the original packet capture requires separate inspection.

The associated Nginx logs and filesystem screenshots may expose internal paths or administrative information.

No claim is made that the original capture has been independently verified as free of credentials, authentication headers, session cookies, or sensitive file contents.

---

### Integrity

The documented directory permission correction changed the mode from 700 to 755.

The resulting standard permission bits did not grant group or other users directory write access.

This avoided unnecessarily granting broad directory write permissions as part of the documented repair.

However, directory permissions alone do not establish the integrity or accessibility of every contained file.

File ownership, file permissions, access-control lists, effective process privileges, and broader application configuration must also be considered where applicable.

Original packet captures should be preserved as evidence.

Any sanitized or recreated publication artifact should be clearly identified and must not be represented as an unchanged original capture.

The binary integrity and preservation status of the original PCAP have not been independently established during the current documentation review.

---

### Availability

The restrictive directory permissions prevented the Nginx worker process from accessing the requested web resource.

The underlying network, TCP service, and Nginx web service remained operational.

This represented a controlled resource-level availability failure rather than a complete web server outage.

Correcting the directory permissions restored access to the intended web resource.

The documented HTTP 200 response and expected web content established the successful resolution.

---

### Least-Privilege Considerations

The documented repair used mode 755 for the affected web directory.

This configuration grants group and other users standard read and execute permissions while withholding standard directory write permission.

Directory traversal requires applicable execute permission.

Listing directory entries is not necessarily required to access a known file.

Mode 755 is commonly appropriate for directories containing publicly served web resources, but it is not universally the minimum permission configuration required.

The appropriate configuration depends on:

- Intended resource accessibility.
- Effective web service account.
- Directory and file ownership.
- Group membership.
- Access-control lists.
- Additional operating system security controls.
- Organizational security requirements.

Filesystem permissions and web application access controls serve different purposes.

Granting directory traversal permission does not independently establish that every resource within the directory should be publicly accessible.

More restrictive ownership, group permissions, or access-control lists may be appropriate when the resource is not intended for broad access.

---

### Recommended Improvements

In managed environments:

- Verify permissions across the complete filesystem path.
- Grant only the access required by the web service.
- Avoid using chmod 777 as a general troubleshooting fix.
- Avoid unnecessary recursive permission modifications.
- Verify the effective service account before modifying permissions.
- Review web document roots for unintended sensitive content.
- Restrict access to web server logs.
- Use HTTPS when protecting application data in transit is required.
- Repeat the original HTTP request after correcting resource-access problems.
- Verify that the expected response content is returned.
- Preserve original evidence before performing publication-related sanitization.

These recommendations are supplementary security considerations.

They are not presented as additional corrective actions performed during the original guided exercise.

The original screenshots and packet capture require confidentiality, integrity, and publication suitability review before public release.

---

## 21. Key Troubleshooting Findings

- Successful network connectivity does not establish application resource availability.
- An accessible TCP port does not establish authorization to access a web resource.
- A successful TCP connection can carry an HTTP application-layer error.
- An HTTP 403 Forbidden response indicates that the server understood the request but refused to fulfill it.
- HTTP status codes alone do not establish the precise underlying cause.
- Nginx error logs provide filesystem and application context unavailable from ordinary packet inspection.
- Operating system error 13 indicates a permission-denied condition.
- Directory execute permission controls search and traversal access.
- Directory read permission allows directory entries to be listed.
- A readable file may remain inaccessible when a parent directory cannot be traversed.
- Filesystem troubleshooting should examine the complete resource path.
- Restrictive directory permissions can cause resource-level availability failures.
- Permission corrections should avoid unnecessarily weakening security controls.
- Mode 755 does not universally represent the minimum required permission configuration.
- TCP acknowledgments do not independently establish successful application processing.
- HTTP response delivery can succeed even when the requested resource remains inaccessible.
- TCP segment boundaries do not necessarily correspond to HTTP message boundaries.
- Repeating the original request provides meaningful post-resolution verification.
- Expected response content provides additional evidence of successful resource restoration.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 22. Skills Demonstrated

- Structured network and application troubleshooting.
- Linux web service administration.
- Network connectivity and application-layer failure isolation.
- TCP service availability verification.
- HTTP request and response analysis.
- HTTP status code interpretation.
- HTTP 403 Forbidden and 200 OK comparison.
- Nginx error log analysis.
- Linux filesystem ownership inspection.
- Linux filesystem permission analysis.
- Numeric and symbolic permission interpretation.
- Directory traversal troubleshooting.
- Complete filesystem path inspection using namei.
- Controlled directory permission correction.
- tcpdump packet capture.
- Wireshark packet analysis.
- Host-level and packet-level evidence correlation.
- Evidence-based root-cause identification.
- Least-privilege security considerations.
- Post-resolution HTTP verification.
- Expected application content verification.
- Structured troubleshooting ticket documentation.

### Supplementary Technical Analysis Topics

The ticket also includes supporting technical references covering:

- TCP connection establishment.
- TCP sequence and acknowledgment principles.
- TCP connection termination.
- HTTP request and response message structure.
- HTTP header interpretation.
- HTTP Content-Length interpretation.
- HTTP connection persistence.
- HTTP message and TCP segment boundaries.
- Captured frame length interpretation.
- Packet timing interpretation.
- HTTP confidentiality, integrity, and availability considerations.

These supplementary topics are distinguished from packet-specific observations established by the original guided troubleshooting documentation.

---

## 23. Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #9 | HTTP 403 Nginx Error Log Evidence |
| Screenshot #10 | HTTP Permission Root Cause and Repair |
| Screenshot #11 | HTTP 403 Forbidden Packet Analysis (Linux + Wireshark) |
| Screenshot #12 | Successful HTTP 200 OK Verification (Linux + Wireshark) |
| `Scenario_04_HTTP_403_Forbidden_Failure.pcap` | Failed HTTP resource-access exchange containing the documented HTTP 403 response |

The screenshot descriptions and numbering follow the original guided troubleshooting documentation.

The failure PCAP filename follows the existing repository documentation.

### Standalone PCAP Availability

The original repository Markdown identifies a standalone failure PCAP for supplementary packet analysis.

It also states that a standalone successful HTTP PCAP was unavailable in the guided capture collection.

The successful HTTP exchange is supported by the original guided troubleshooting documentation and associated screenshot references.

No separate successful HTTP PCAP is added to the evidence inventory without verification.

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and Updated |
| Screenshot #9 | Visual verification pending |
| Screenshot #10 | Visual verification pending |
| Screenshot #11 | Visual verification pending |
| Screenshot #12 | Visual verification pending |
| Failed HTTP PCAP | Raw packet verification pending |
| Standalone Successful HTTP PCAP | Not listed as available in the original guided capture collection |
| PCAP Confidentiality Review | Pending |
| PCAP Integrity Verification | Pending |
| PCAP Publication Suitability | Pending |

No standalone PCAP or PCAPNG files were present in the supplied master and repository ZIP archives during the documentation review.

The current availability and contents of the original standalone failure capture require separate verification.

The historical supplementary packet analysis remains preserved in the original repository Markdown contained in the supplied repository ZIP.

Screenshot and PCAP publication remain subject to the separate evidence verification process.

---

## 24. Source Documentation

This ticket is based on the original Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`

The original guided troubleshooting document establishes:

- The reported HTTP resource-access failure.
- Operational network connectivity.
- TCP/80 accessibility.
- Nginx service availability.
- The use of curl to reproduce the failure.
- The use of tcpdump and Wireshark.
- The GET /scenario04/ HTTP/1.1 request.
- The HTTP/1.1 403 Forbidden response.
- The Nginx error log inspection.
- The operating system permission-denied error.
- The affected directory and requested file.
- The use of ls and namei -l.
- The original root:root directory ownership.
- The original mode 700 directory permissions.
- The Nginx worker directory traversal failure.
- The documented chmod 755 corrective command.
- The documented namei -l verification command.
- The successful subsequent HTTP request.
- The HTTP/1.1 200 OK response.
- The expected Scenario 04 HTTP Test content.
- Successful resource-access restoration.
- Portfolio screenshot references #9 through #12.

Standard protocol explanations, reconstructed commands, supplementary diagnostic references, display filters, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

Exact packet-specific measurements requiring raw PCAP verification are not presented as independently verified evidence.

---

## 25. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-001 — HTTP Success](../foundational-exercises/FND-001-http-success.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [INC-003 — SSH Public-Key Authentication Failure](INC-003-ssh-authentication-failure.md)
- [Linux and Wireshark Troubleshooting](../README.md)

---

## 26. Final Status

**Ticket Status:** Completed — Resolution Verified

**Classification:** Guided Troubleshooting

**Environment:** Controlled Linux Homelab

**Root Cause:** Restrictive directory permissions preventing the Nginx worker process from traversing /var/www/html/scenario04

**Basic Network Connectivity:** Operational

**TCP/80 Availability:** Operational

**Nginx Service Availability:** Operational

**Original HTTP Response:** 403 Forbidden

**Original Directory Permissions:** 700

**Corrected Directory Permissions:** 755

**Complete Filesystem Path Verification:** Completed

**Post-Resolution HTTP Response:** 200 OK

**Expected Web Content:** Returned

**Resource Availability:** Restored

**Technical Outcome:** The restrictive directory permissions were identified through Nginx error log analysis and Linux filesystem inspection. The affected directory permissions were corrected from 700 to 755, the complete resource path was verified, and access to the expected web content was successfully restored.

This ticket demonstrates structured, evidence-based troubleshooting of HTTP resource-access failures through application-layer packet analysis, Nginx error log inspection, Linux filesystem permission analysis, corrective configuration changes, and post-resolution verification.

It represents a completed guided homelab troubleshooting exercise rather than an independent or production incident.
