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

This guided troubleshooting ticket demonstrates a structured investigation of an HTTP 403 Forbidden response despite operational network connectivity and web service availability.

The investigation combines HTTP request and response analysis, Nginx error log inspection, Linux filesystem permission analysis, corrective configuration changes, and post-resolution resource-access verification.

The affected directory permissions were corrected from 700 to 755, restoring access to the expected web resource.

Subsequent raw packet capture verification confirmed successful TCP connection establishment, identical HTTP requests, different HTTP response status codes, expected response content, and orderly TCP connection termination before and after the repair.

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

The web resource was accessed using unencrypted HTTP during this controlled troubleshooting ticket.

---

## 1. Reported Issue

Server01 could successfully reach the web server on Server02, but requesting the following resource returned an HTTP 403 Forbidden response instead of the expected web content:

```text
http://192.168.50.20/scenario04/
```

### Troubleshooting Objectives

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

### Step 1 — Verify Network and Web Service Availability

The original guided troubleshooting documentation establishes that:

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

Successful communication established that the tested web service was reachable.

It did not independently establish that the requested application resource was accessible.

The original guided troubleshooting document does not specify every initial IP configuration, routing, or service availability verification command.

For similar incidents, endpoint IP configuration, routing, and service availability should be verified before investigating higher-layer failures.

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
| curl | Transfer data using the specified application protocol |
| http:// | Specify unencrypted HTTP |
| 192.168.50.20 | Specify Server02 as the destination |
| /scenario04/ | Specify the requested web resource |

### Documented HTTP Response

```http
HTTP/1.1 403 Forbidden
```

The HTTP status line is established by the original guided troubleshooting documentation and verified raw packet observations.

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

The original guided troubleshooting document confirms tcpdump usage but does not record the complete capture command.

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

The exact log inspection command and complete original log transcript are not reproduced from the primary guided troubleshooting document.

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

The exact initial arguments for these utilities are not fully recorded in the primary guided troubleshooting document.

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

No specific worker account is attributed to the original ticket without supporting evidence.

---

## 4. Root Cause Analysis

### Identified Root Cause

The following directory was owned by root:root and configured with restrictive mode 700 permissions:

```text
/var/www/html/scenario04
```

The Nginx worker process lacked the applicable permissions required to traverse this directory and access the requested index.html file.

Consequently, the web server could receive and process the HTTP request but could not access the requested filesystem resource.

Nginx returned HTTP 403 Forbidden.

### Supporting Evidence

- Server01 successfully reached Server02.
- TCP port 80 accepted connections.
- Nginx remained operational.
- The HTTP request reached the web server.
- The server returned HTTP 403 Forbidden.
- Nginx logged operating system error 13, Permission denied.
- The affected directory was owned by root:root.
- The directory permissions were configured as 700.
- The Nginx worker lacked the required directory traversal permissions.
- Correcting the directory permissions restored HTTP resource access.
- The subsequent HTTP response returned 200 OK and the expected content.

### Root Cause Classification

| Category | Finding |
|---|---|
| Network Connectivity | Operational |
| TCP Connection Establishment | Operational |
| Nginx Service | Reachable |
| HTTP Request Processing | Operational |
| Filesystem Resource Access | Denied |
| Directory Ownership | root:root |
| Directory Permissions | 700 |
| Primary Root Cause | Restrictive directory permissions |

### Root Cause Limitation

HTTP 403 Forbidden does not independently establish a Linux filesystem permission failure.

The specific cause was established by correlating Nginx error logs, filesystem inspection, and successful recovery after the documented corrective action.

---

## 5. Linux Filesystem Permission Analysis

Linux filesystem permissions determine which operations are permitted for the owner, group, and other users, subject to applicable access-control mechanisms.

### Numeric Permission Values

| Permission | Numeric Value | Symbol |
|---|---|---|
| Read | 4 | r |
| Write | 2 | w |
| Execute | 1 | x |
| No Permission | 0 | - |

Numeric permission values are combined to represent the applicable access permissions.

### Common Permission Combinations

| Numeric Value | Symbolic Representation |
|---|---|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 0 | --- |

### Original Directory Permissions — 700

```text
drwx------
```

| Permission Class | Permissions |
|---|---|
| Owner | Read, write, execute |
| Group | None |
| Others | None |

The directory owner had full access under the standard permission bits.

Group members and other users had no permissions through their respective mode-bit classes.

This configuration prevented the affected Nginx worker from traversing the directory.

### Corrected Directory Permissions — 755

```text
drwxr-xr-x
```

| Permission Class | Permissions |
|---|---|
| Owner | Read, write, execute |
| Group | Read, execute |
| Others | Read, execute |

The corrected mode permits directory traversal and listing for group members and other users without granting them write permission.

### Directory Permission Semantics

Directory permissions have different operational meanings from regular file permissions.

| Permission | Directory Meaning |
|---|---|
| Read | List directory entry names |
| Write | Modify directory entries, subject to traversal and other restrictions |
| Execute | Search or traverse the directory and access entries by name |

A regular file can have readable permissions but remain inaccessible if the requesting process lacks traversal permission on a parent directory.

For example, a readable index.html file does not guarantee successful access when its containing directory cannot be traversed.

### Why Complete Path Inspection Matters

The requested resource was located at:

```text
/var/www/html/scenario04/index.html
```

The web server must have the applicable permissions required to traverse the directory components and access the requested file.

Inspecting only index.html could therefore overlook a restrictive parent directory.

The use of namei -l allowed the investigation to identify the affected directory within the complete filesystem path.

---

## 6. Resolution

The restrictive directory permissions were corrected on Server02.

### Documented Corrective Command

```bash
sudo chmod 755 /var/www/html/scenario04
```

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute the command with authorized elevated privileges |
| chmod | Modify filesystem permission mode bits |
| 755 | Set owner permissions to rwx and group/other permissions to r-x |
| /var/www/html/scenario04 | Specify the affected directory |

### Why This Corrected the Failure

The directory permission correction restored the traversal access required by the Nginx worker process.

The corrected permissions also permitted directory listing through the applicable group and other permission classes.

The successful subsequent HTTP requests established that the web server could access the intended index.html resource.

### Before-and-After Comparison

| Attribute | Before | After |
|---|---|---|
| Owner | root | root |
| Group | root | root |
| Numeric Permissions | 700 | 755 |
| Symbolic Permissions | drwx------ | drwxr-xr-x |
| Owner Access | rwx | rwx |
| Group Access | None | r-x |
| Other Access | None | r-x |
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

No additional corrective actions are attributed to the original guided ticket.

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
| namei | Examine the components of a filesystem path |
| -l | Display detailed path information, including ownership and permissions |
| /var/www/html/scenario04/index.html | Specify the complete requested resource path |

The original guided troubleshooting document establishes that the corrected path permissions were verified.

The complete original command output is not reconstructed as an exact transcript.

### Verification Objectives

The filesystem verification was used to establish that:

- The affected directory permissions had been corrected.
- The complete resource path could be inspected.
- The previously identified traversal restriction had been addressed.

The successful subsequent HTTP requests provided additional confirmation that the web service could access the intended resource.

---

## 8. Post-Resolution HTTP Verification

The corrected guided incident documentation distinguishes local HTTP verification from remote client verification.

### Stage 1 — Local HTTP Verification

A local curl test originating from Server02 returned:

```http
HTTP/1.1 200 OK
```

This test is documented in Portfolio Screenshot #10.

The successful local response established that Nginx could access and serve the previously forbidden resource.

The exact original curl options are not recorded in the primary guided troubleshooting document.

### Stage 2 — Remote HTTP Verification

The successful remote packet capture separately establishes HTTP communication from Server01 to Server02.

The same requested resource was accessed:

```http
GET /scenario04/ HTTP/1.1
```

Server02 returned:

```http
HTTP/1.1 200 OK
```

The expected response content was:

```text
Scenario 04 HTTP Test
```

The supplied successful PCAP confirms that this content was transmitted to Server01, followed by a newline character.

### Verification Results

| Verification Item | Result |
|---|---|
| Corrected Directory Permissions | 755 |
| Complete Filesystem Path Verification | Completed |
| Local HTTP Test from Server02 | 200 OK |
| Remote HTTP Request from Server01 | Successful |
| Requested URI | /scenario04/ |
| Remote HTTP Response | 200 OK |
| Expected Web Content | Returned |
| Original 403 Condition | Resolved |
| Resource Availability | Restored |

The successful local test and remote packet capture provide complementary verification.

The local test confirms that the web server could serve the resource.

The remote capture confirms that the original client could successfully request and receive the intended content across the lab network.

---

## 9. Verified Raw Packet Captures

Two original packet captures were supplied for this guided troubleshooting ticket.

### Failure Capture

Actual supplied filename:

`Scenario_04_HTTP_403_Forbidden_Failure(1).pcap`

### Success Capture

Actual supplied filename:

`Scenario_04_HTTP_200_OK_Success.pcap`

### Capture Comparison

| Attribute | Failure | Success |
|---|---|---|
| File Format | Classic PCAP | Classic PCAP |
| File Size | 1,273 bytes | 1,214 bytes |
| Packet Records | 10 | 10 |
| Client IPv4 | 192.168.50.10 | 192.168.50.10 |
| Server IPv4 | 192.168.50.20 | 192.168.50.20 |
| Client TCP Port | 49336 | 50052 |
| Server TCP Port | 80 | 80 |
| TCP Flows | 1 | 1 |
| Duration | 0.005322 s | 0.005297 s |
| HTTP Response | 403 Forbidden | 200 OK |

### Evidence Integrity

All 20 packet records across both supplied captures were directly inspected during subsequent portfolio verification.

All records were complete, with matching captured and original frame lengths.

Both original supplied PCAPs were preserved without modification.

Their corresponding copies in the corrected master archive are byte-identical to the supplied files.

Byte-for-byte equivalence with separately retained historical capture files has not been established.

The exact commands used to save the supplied captures are not independently established.

---

## 10. TCP Packet Distribution

Both supplied captures contain bidirectional IPv4 TCP communication between Server01 and Server02.

### Verified TCP Flag Distribution

| TCP Flags | Failure | Success |
|---|---|---|
| SYN | 1 | 1 |
| SYN/ACK | 1 | 1 |
| ACK only | 4 | 4 |
| PSH/ACK | 2 | 2 |
| FIN/ACK | 2 | 2 |
| RST | 0 | 0 |
| Total | 10 | 10 |

### Directional Packet Distribution

| Direction | Failure | Success |
|---|---|---|
| Server01 to Server02 | 6 | 6 |
| Server02 to Server01 | 4 | 4 |
| Total | 10 | 10 |

### Interpretation

Both captures establish successful bidirectional TCP communication.

Both captures contain the same TCP flag distribution and the same number of packets.

The difference between the failed and successful requests is established by the application-layer HTTP response and returned content rather than packet count alone.

---

## 11. Verified TCP and HTTP Packet Sequence

Both supplied captures contain the same TCP flag sequence.

### Complete Packet Sequence

| Frame | Direction | TCP Flags | Event |
|---|---|---|---|
| 1 | Client to Server | SYN | Connection initiation |
| 2 | Server to Client | SYN/ACK | Connection response |
| 3 | Client to Server | ACK | Handshake completion |
| 4 | Client to Server | PSH/ACK | HTTP GET request |
| 5 | Server to Client | ACK | Request acknowledgment |
| 6 | Server to Client | PSH/ACK | HTTP response |
| 7 | Client to Server | ACK | Response acknowledgment |
| 8 | Client to Server | FIN/ACK | Client initiates closure |
| 9 | Server to Client | FIN/ACK | Server closes its direction |
| 10 | Client to Server | ACK | Final acknowledgment |

### Failure Capture Communication Flow

```text
Server01                 Server02
192.168.50.10            192.168.50.20
TCP/49336                TCP/80

SYN --------------------------->
    <------------------- SYN/ACK
ACK --------------------------->

GET /scenario04/ --------------->
    <----------------------- ACK

    <--------- 403 Forbidden
ACK --------------------------->

FIN/ACK ----------------------->
    <------------------- FIN/ACK
ACK --------------------------->
```

### Success Capture Communication Flow

```text
Server01                 Server02
192.168.50.10            192.168.50.20
TCP/50052                TCP/80

SYN --------------------------->
    <------------------- SYN/ACK
ACK --------------------------->

GET /scenario04/ --------------->
    <----------------------- ACK

    <------------------- 200 OK
ACK --------------------------->

FIN/ACK ----------------------->
    <------------------- FIN/ACK
ACK --------------------------->
```

These diagrams summarize the verified packet ordering rather than reproducing every TCP header field.

### Troubleshooting Significance

Both TCP connections were established successfully.

Both HTTP requests reached Server02.

Both HTTP responses were transmitted to Server01.

The failed HTTP request received a valid application-layer error response rather than experiencing a TCP connection timeout or refusal.

---

## 12. TCP Connection Establishment

Both captures contain a successful TCP three-way handshake.

### Verified Handshake Frames

| Frame | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Initiate TCP connection establishment |
| 2 | SYN/ACK | Acknowledge the client SYN and synchronize the server sequence space |
| 3 | ACK | Complete TCP connection establishment |

### Failure Capture Connection

| Parameter | Value |
|---|---|
| Client IPv4 | 192.168.50.10 |
| Client TCP Port | 49336 |
| Server IPv4 | 192.168.50.20 |
| Server TCP Port | 80 |

### Success Capture Connection

| Parameter | Value |
|---|---|
| Client IPv4 | 192.168.50.10 |
| Client TCP Port | 50052 |
| Server IPv4 | 192.168.50.20 |
| Server TCP Port | 80 |

### Interpretation

The completed handshakes establish transport-layer connectivity to the web service.

They do not independently establish successful access to the requested resource.

This distinction is important because an HTTP application-layer error can occur within an otherwise operational TCP connection.

---

## 13. TCP Sequence and Acknowledgment Principles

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

This example assumes that the corresponding data was received in sequence and acknowledged cumulatively.

### Illustrative FIN Acknowledgment

```text
FIN sequence number: F

Expected acknowledgment:

ACK = F + 1
```

These examples illustrate standard TCP behavior rather than reproducing exact raw sequence and acknowledgment values from the supplied captures.

### Verified Payload Lengths

| HTTP Message | Failure | Success |
|---|---|---|
| Request Payload | 87 bytes | 87 bytes |
| Response Payload | 326 bytes | 267 bytes |

A TCP acknowledgment confirms receipt of the corresponding sequence space at the transport layer.

It does not independently establish that the receiving application successfully processed the data or fulfilled the request.

The HTTP status code and returned content establish the application-layer outcome.

---

## 14. Verified HTTP Request Analysis

Both supplied captures contain identical HTTP request payloads in frame 4.

### Captured HTTP Request

```http
GET /scenario04/ HTTP/1.1
Host: 192.168.50.20
User-Agent: curl/8.5.0
Accept: */*
```

The original request payload includes CRLF line endings and the terminating blank line.

### Verified Request Fields

| Attribute | Value |
|---|---|
| Request Method | GET |
| Request URI | /scenario04/ |
| HTTP Version | HTTP/1.1 |
| Host | 192.168.50.20 |
| User-Agent | curl/8.5.0 |
| Accept | Any media type |
| TCP Payload Length | 87 bytes |
| Request Frame | 4 |

### HTTP Request Field Interpretation

#### GET

Requests a representation of the specified resource.

#### Request URI

Identifies the requested resource path on the web server.

The requested path in both captures was:

```text
/scenario04/
```

#### HTTP/1.1

Identifies the HTTP protocol version used in the request.

#### Host

Identifies the intended HTTP host.

#### User-Agent

Identifies the client software advertised in the request.

Both captures advertise curl version 8.5.0.

#### Accept

Indicates the media types the client is willing to receive.

The wildcard value permits any media type.

### Troubleshooting Significance

The complete HTTP request payload is identical in both supplied captures.

The requested resource, destination host, request method, protocol version, and advertised client software remained unchanged.

This provides strong before-and-after evidence when correlated with the documented directory permission correction.

---

## 15. Verified HTTP 403 Forbidden Response

Frame 6 of the failure capture contains the following HTTP response headers.

### Captured Response Headers

```http
HTTP/1.1 403 Forbidden
Server: nginx/1.24.0 (Ubuntu)
Date: Sat, 12 Sep 2026 21:31:04 GMT
Content-Type: text/html
Content-Length: 162
Connection: keep-alive
```

### Captured Response Body

```html
<html>
<head><title>403 Forbidden</title></head>
<body>
<center><h1>403 Forbidden</h1></center>
<hr><center>nginx/1.24.0 (Ubuntu)</center>
</body>
</html>
```

The original captured response body uses CRLF line endings.

### Verified Response Measurements

| Attribute | Value |
|---|---|
| Response Frame | 6 |
| HTTP Version | HTTP/1.1 |
| Status Code | 403 |
| Reason Phrase | Forbidden |
| Advertised Server | nginx/1.24.0 (Ubuntu) |
| Content Type | text/html |
| Content-Length Header | 162 bytes |
| Captured Body Length | 162 bytes |
| Headers and Separator | 164 bytes |
| Complete TCP Response Payload | 326 bytes |
| Captured Ethernet Frame Length | 392 bytes |

### Interpretation

The web server received the request and returned an HTTP response denying access to the requested resource.

The returned HTML content was an error page rather than the expected Scenario 04 test content.

The successful delivery of the error response established that the underlying TCP connection and HTTP communication were operational.

The HTTP response did not independently identify the filesystem permission root cause.

That conclusion was established through the Nginx error log, filesystem inspection, and successful recovery after correcting the directory permissions.

---

## 16. Verified HTTP 200 OK Response

Frame 6 of the successful capture contains the following HTTP response headers.

### Captured Response Headers

```http
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Sat, 12 Sep 2026 22:05:42 GMT
Content-Type: text/html
Content-Length: 22
Last-Modified: Sat, 12 Sep 2026 21:24:49 GMT
Connection: keep-alive
ETag: "6aa5c321-16"
Accept-Ranges: bytes
```

### Captured Response Body

```text
Scenario 04 HTTP Test
```

The captured response body contains the displayed text followed by one newline character.

### Verified Response Measurements

| Attribute | Value |
|---|---|
| Response Frame | 6 |
| HTTP Version | HTTP/1.1 |
| Status Code | 200 |
| Reason Phrase | OK |
| Advertised Server | nginx/1.24.0 (Ubuntu) |
| Content Type | text/html |
| Content-Length Header | 22 bytes |
| Captured Body Length | 22 bytes |
| Headers and Separator | 245 bytes |
| Complete TCP Response Payload | 267 bytes |
| Captured Ethernet Frame Length | 333 bytes |

### Interpretation

The web server successfully returned the expected test content following the documented directory permission correction.

The successful capture establishes that Server01 received both HTTP 200 OK and the intended response body.

This provides stronger resource-access verification than TCP port reachability or an HTTP status code alone.

---

## 17. HTTP Response Header Interpretation

### Server

```http
Server: nginx/1.24.0 (Ubuntu)
```

Identifies the server software advertised in the HTTP response.

Both captures advertise the same Nginx version.

The advertised value does not independently establish the complete installed package inventory, patch status, or vulnerability status.

### Date

Identifies the server-reported HTTP message origination time.

The failure and success captures contain different Date header values.

These values are HTTP metadata rather than independently verified repair timestamps.

### Content-Type

```http
Content-Type: text/html
```

Identifies the advertised media type of the response body.

Both the error response and successful response advertise text/html.

### Content-Length

Identifies the advertised length of the HTTP message body in bytes.

| Capture | Advertised Length | Captured Body |
|---|---|---|
| Failure | 162 bytes | 162 bytes |
| Success | 22 bytes | 22 bytes |

The advertised Content-Length values match the captured body lengths.

Content-Length does not represent the complete HTTP response size, TCP segment size, Ethernet frame size, or PCAP file size.

### Connection

```http
Connection: keep-alive
```

Indicates HTTP connection persistence behavior.

The header does not prevent the client or server from subsequently closing the TCP connection.

Both supplied captures contain orderly TCP connection termination.

### Last-Modified

```http
Last-Modified: Sat, 12 Sep 2026 21:24:49 GMT
```

Identifies the server-reported modification time of the returned resource.

This header appears in the successful response.

It does not independently establish when the directory permission repair occurred.

### ETag

```http
ETag: "6aa5c321-16"
```

Provides an entity tag that can be used for HTTP resource validation.

The captured response advertises an ETag.

No conditional request or cache validation transaction is attributed to this ticket.

### Accept-Ranges

```http
Accept-Ranges: bytes
```

Advertises support for byte-range requests.

The presence of this header does not establish that a byte-range request occurred during the captured exchange.

---

## 18. Verified Frame Length and Payload Analysis

### Complete Frame Length Comparison

| Frame | Failure | Success |
|---|---|---|
| 1 | 74 bytes | 74 bytes |
| 2 | 74 bytes | 74 bytes |
| 3 | 66 bytes | 66 bytes |
| 4 | 153 bytes | 153 bytes |
| 5 | 66 bytes | 66 bytes |
| 6 | 392 bytes | 333 bytes |
| 7 | 66 bytes | 66 bytes |
| 8 | 66 bytes | 66 bytes |
| 9 | 66 bytes | 66 bytes |
| 10 | 66 bytes | 66 bytes |

All captured frame lengths match their corresponding original frame lengths recorded in the PCAP records.

### TCP Payload Distribution

| Frame | Failure Payload | Success Payload |
|---|---|---|
| 1 | 0 bytes | 0 bytes |
| 2 | 0 bytes | 0 bytes |
| 3 | 0 bytes | 0 bytes |
| 4 | 87 bytes | 87 bytes |
| 5 | 0 bytes | 0 bytes |
| 6 | 326 bytes | 267 bytes |
| 7 | 0 bytes | 0 bytes |
| 8 | 0 bytes | 0 bytes |
| 9 | 0 bytes | 0 bytes |
| 10 | 0 bytes | 0 bytes |

### Total TCP Payload

| Attribute | Failure | Success |
|---|---|---|
| HTTP Request Payload | 87 bytes | 87 bytes |
| HTTP Response Payload | 326 bytes | 267 bytes |
| Total TCP Payload | 413 bytes | 354 bytes |

### Total Captured Frame Bytes

| Capture | Total Frame Bytes |
|---|---|
| Failure | 1,089 bytes |
| Success | 1,030 bytes |

### PCAP File Size Reconciliation

Classic PCAP files contain a global header and individual packet record headers in addition to the captured frame data.

For these supplied captures:

- Global PCAP header: 24 bytes.
- Packet record header: 16 bytes.
- Packet records per capture: 10.
- Total packet record header bytes: 160.

### Failure Capture

```text
24 + 160 + 1089 = 1273 bytes
```

### Success Capture

```text
24 + 160 + 1030 = 1214 bytes
```

Both calculated file sizes match the supplied PCAP file sizes.

### HTTP Message Size Distinction

The HTTP response body is only one component of the complete captured response.

For the failure capture:

```text
HTTP headers and separator: 164 bytes
HTTP body:                  162 bytes
TCP response payload:       326 bytes
```

For the success capture:

```text
HTTP headers and separator: 245 bytes
HTTP body:                   22 bytes
TCP response payload:       267 bytes
```

The successful response contains more header bytes but a substantially smaller response body.

The resulting complete TCP response payload is 59 bytes smaller than the failure response payload.

### Troubleshooting Significance

Packet length, TCP payload length, HTTP message length, and HTTP body length represent different measurements.

They should not be treated as interchangeable.

In these captures, each complete HTTP request and response is contained within an individual payload-bearing TCP segment.

This is a capture-specific observation rather than a general guarantee that HTTP messages always align with TCP segment boundaries.

---

## 19. TCP Connection Termination

Both supplied captures contain an orderly TCP connection termination sequence.

### Verified Termination Frames

| Frame | Direction | TCP Flags |
|---|---|---|
| 8 | Client to Server | FIN/ACK |
| 9 | Server to Client | FIN/ACK |
| 10 | Client to Server | ACK |

### TCP Flag Interpretation

FIN indicates that the sender has finished transmitting data in the applicable direction.

ACK acknowledges received TCP sequence information.

The observed FIN/ACK exchanges and final acknowledgment support orderly termination of both captured connections.

### Reset Verification

| Capture | TCP Reset Packets |
|---|---|
| Failure | 0 |
| Success | 0 |

Neither supplied capture contains a TCP reset.

### Troubleshooting Significance

An HTTP application-layer error does not necessarily result in an abrupt TCP connection termination.

The failed HTTP request received a valid HTTP 403 response and was followed by orderly TCP closure.

The successful HTTP request received HTTP 200 OK and was also followed by orderly TCP closure.

Orderly TCP connection termination therefore does not independently establish successful application resource access.

---

## 20. Capture Timing Analysis

### Verified Capture Durations

| Capture | Duration |
|---|---|
| Failure | 0.005322 seconds |
| Success | 0.005297 seconds |

### Millisecond Conversion

| Capture | Duration |
|---|---|
| Failure | 5.322 milliseconds |
| Success | 5.297 milliseconds |

The difference between the two recorded capture durations is:

```text
5.322 ms - 5.297 ms = 0.025 ms
```

This corresponds to 25 microseconds.

### Timing Interpretation

Both captures contain short TCP and HTTP exchanges within the controlled virtualized lab network.

The capture durations represent the intervals between the first and last recorded packets.

They do not independently establish:

- Isolated network latency.
- Exact Nginx request processing time.
- Exact filesystem access time.
- Exact application response time.
- Long-term web service performance.
- Production service-level compliance.
- Total troubleshooting or repair duration.

The small difference between the two capture durations is not treated as evidence of a meaningful performance improvement.

The successful resolution is established by the corrected permissions, HTTP status code, and expected response content.

---

## 21. Failed Versus Successful HTTP Communication

### Complete Comparison

| Attribute | Failure | Success |
|---|---|---|
| Client IPv4 | 192.168.50.10 | 192.168.50.10 |
| Server IPv4 | 192.168.50.20 | 192.168.50.20 |
| Client TCP Port | 49336 | 50052 |
| Server TCP Port | 80 | 80 |
| TCP Handshake | Successful | Successful |
| HTTP Method | GET | GET |
| Requested URI | /scenario04/ | /scenario04/ |
| HTTP Version | 1.1 | 1.1 |
| Request Payload | 87 bytes | 87 bytes |
| Response Payload | 326 bytes | 267 bytes |
| HTTP Body | 162 bytes | 22 bytes |
| HTTP Response | 403 Forbidden | 200 OK |
| Expected Content | Not returned | Returned |
| Packet Records | 10 | 10 |
| TCP Resets | 0 | 0 |
| TCP Closure | Orderly | Orderly |
| Directory Permissions | 700 | 755 |

### Main Diagnostic Distinction

Both connections successfully established transport-layer connectivity.

Both HTTP requests reached the web server.

Both responses were successfully transmitted across the network.

The difference was the web server's ability to access and return the requested filesystem resource.

The restrictive directory permissions prevented access during the failed request.

Correcting the directory permissions restored access during the successful request.

### Evidence Correlation

| Evidence | What It Establishes |
|---|---|
| TCP Handshake | Transport-layer connectivity |
| HTTP GET | Request delivery to the web server |
| HTTP 403 | Application-layer access refusal |
| Nginx Error Log | Filesystem permission-denied condition |
| ls and namei | Restrictive directory permissions |
| chmod 755 | Documented corrective action |
| Post-Repair namei | Corrected filesystem path permissions |
| Local HTTP 200 | Local web resource availability |
| Remote HTTP 200 | Successful remote HTTP response |
| Expected Response Body | Retrieval of intended test content |
| TCP FIN/ACK | Orderly connection termination |

The combined host-level and packet-level evidence establishes the troubleshooting and resolution sequence.

---

## 22. HTTP Status Code Analysis

HTTP status codes describe the outcome of application-layer requests.

### Common HTTP Status Codes

| Status Code | Name | General Meaning |
|---|---|---|
| 200 | OK | The request succeeded |
| 301 | Moved Permanently | The resource has a permanent redirect |
| 400 | Bad Request | The server cannot or will not process the request due to a perceived client error |
| 401 | Unauthorized | Valid authentication credentials are required |
| 403 | Forbidden | The server understood the request but refuses to fulfill it |
| 404 | Not Found | The requested resource was not found or its existence is not disclosed |
| 500 | Internal Server Error | An unexpected server condition prevented request fulfillment |
| 502 | Bad Gateway | A gateway or proxy received an invalid upstream response |
| 503 | Service Unavailable | The server is currently unable to handle the request |
| 504 | Gateway Timeout | A gateway or proxy did not receive a timely upstream response |

### HTTP 403 Versus HTTP 401

HTTP 401 generally indicates that valid authentication credentials are required.

HTTP 403 indicates that the server understood the request but refuses to fulfill it.

An HTTP 403 response does not necessarily indicate that the client failed to authenticate.

In this controlled ticket, the underlying issue involved server-side filesystem permissions.

### HTTP 403 Versus TCP Connection Refusal

An HTTP 403 response is an application-layer response.

A TCP connection refusal occurs before an HTTP request can be successfully exchanged over that connection.

The supplied failure capture establishes successful TCP connection establishment followed by HTTP 403 Forbidden.

### HTTP 403 Versus TCP Timeout

A TCP connection timeout can occur when the expected connection response is not received.

The documented HTTP 403 condition was not a TCP connection timeout because the server successfully responded at the HTTP layer.

### HTTP 200 and Expected Content

HTTP 200 establishes successful HTTP request handling according to the server response.

Inspecting the returned content provides additional verification that the intended resource was delivered.

Both the HTTP 200 response and expected Scenario 04 HTTP Test content were verified in the supplied success capture.

---

## 23. Wireshark Display Filters

The following filters provide reusable diagnostic references for analyzing the supplied HTTP captures.

Unless explicitly documented in the original source materials, these are supplementary filters rather than filters confirmed to have been executed during the original ticket.

### Display HTTP Protocol Traffic

```wireshark
http
```

Displays packets identified by Wireshark as HTTP.

The HTTP protocol filter does not necessarily display every TCP control packet associated with the connection.

The supplied captures each contain one HTTP request and one HTTP response.

---

### Display All TCP Port 80 Traffic

```wireshark
tcp.port == 80
```

Expected results based on verified raw packet fields:

| Capture | Packets |
|---|---|
| Failure | 10 |
| Success | 10 |

This filter includes the HTTP exchange and associated TCP connection-control packets.

---

### Isolate Communication Between Both Servers

```wireshark
ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

Displays traffic involving both lab servers.

---

### Display HTTP GET Requests

```wireshark
http.request.method == "GET"
```

Targets HTTP GET requests.

The verified request is contained in frame 4 of each supplied capture.

---

### Display Requests for the Affected Resource

```wireshark
http.request.uri == "/scenario04/"
```

Targets requests for the documented resource.

The verified request URI is identical in both supplied captures.

---

### Display HTTP 403 Responses

```wireshark
http.response.code == 403
```

Expected HTTP observation:

- Failure capture: frame 6.
- Success capture: no HTTP 403 response.

---

### Display HTTP 200 Responses

```wireshark
http.response.code == 200
```

Expected HTTP observation:

- Failure capture: no HTTP 200 response.
- Success capture: frame 6.

---

### Isolate the Failed TCP Connection

```wireshark
tcp.port == 49336 && tcp.port == 80
```

Expected result in the failure capture:

```text
10 packets
```

---

### Isolate the Successful TCP Connection

```wireshark
tcp.port == 50052 && tcp.port == 80
```

Expected result in the success capture:

```text
10 packets
```

---

### Display Initial TCP SYN Packets

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Expected result:

One packet in each supplied capture.

---

### Display TCP SYN/ACK Packets

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Expected result:

One packet in each supplied capture.

---

### Display TCP Payload-Bearing Packets

```wireshark
tcp.len > 0
```

Expected results:

| Capture | Payload-Bearing Packets |
|---|---|
| Failure | 2 |
| Success | 2 |

The payload-bearing packets are frames 4 and 6 in both captures.

---

### Display TCP FIN Packets

```wireshark
tcp.flags.fin == 1
```

Expected results:

| Capture | FIN Packets |
|---|---|
| Failure | 2 |
| Success | 2 |

---

### Display TCP Reset Packets

```wireshark
tcp.flags.reset == 1
```

Expected results:

| Capture | Reset Packets |
|---|---|
| Failure | 0 |
| Success | 0 |

### Follow TCP Stream

Wireshark's Follow TCP Stream functionality can assist with examining the complete HTTP request and response exchange.

Because the documented traffic uses unencrypted HTTP, the application headers and response content are observable in the supplied captures.

### Display Filter Scope

The expected packet counts are based on verified raw packet fields.

The supplementary display filters were not independently rerun in Wireshark during subsequent portfolio verification.

HTTP dissector behavior may depend on Wireshark version, protocol preferences, and TCP reassembly settings.

---

## 24. Security Considerations

### Least-Privilege Permissions

Filesystem permissions should provide only the access required for legitimate operations.

The documented correction from 700 to 755 restored the necessary directory access without granting group members or other users write permissions.

However, mode 755 is not universally the minimum appropriate permission configuration for every production web resource.

Alternative configurations may involve:

- Dedicated service accounts.
- Restricted group membership.
- Group-based directory permissions.
- Filesystem access control lists.
- Application-specific access controls.
- Additional operating system security policies.

These are supplementary security considerations rather than additional changes performed during the original ticket.

### Avoid Excessive Permission Changes

A command such as:

```bash
chmod 777 /var/www/html/scenario04
```

would grant read, write, and execute permissions to all three standard permission classes.

Such a change would introduce unnecessary access for this documented problem.

Mode 777 was not used during the original repair.

The documented correction targeted only the affected directory and did not use a recursive option.

### Confidentiality

The supplied captures contain unencrypted HTTP communication.

Observable information includes:

- Private lab IPv4 addresses.
- TCP port numbers.
- Requested URI.
- Advertised client software.
- Advertised web server software.
- HTTP response headers.
- HTTP error content.
- Successful response content.
- Packet lengths and timing.

The supplied HTTP traffic does not use TLS.

HTTPS should be considered when protecting application data in transit is required.

### Integrity

Excessive filesystem write permissions can allow unauthorized modification of web resources.

The documented mode 755 correction did not grant group or other users write permissions on the affected directory.

The original packet evidence was preserved without modification.

### Availability

Restrictive filesystem permissions can prevent legitimate resource access even when the underlying network and web service remain operational.

The documented permission correction restored access to the intended web resource.

### Evidence Publication

Technical evidence verification and public publication suitability are separate considerations.

The supplied original PCAPs remain preserved within the corrected master archive.

Final public evidence placement should follow the portfolio's confidentiality and publication review.

---

## 25. Key Technical Terminology

| Term | Full Meaning |
|---|---|
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| TCP | Transmission Control Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| URI | Uniform Resource Identifier |
| URL | Uniform Resource Locator |
| HTML | Hypertext Markup Language |
| CLI | Command-Line Interface |
| PCAP | Packet Capture |
| ACL | Access Control List |
| TLS | Transport Layer Security |
| SYN | Synchronize |
| ACK | Acknowledgment |
| PSH | Push |
| FIN | Finish |
| RST | Reset |
| CRLF | Carriage Return and Line Feed |
| NOC | Network Operations Center |

### Nginx

Nginx is web server software that can also provide reverse proxying, load balancing, and other HTTP-related functionality.

In this ticket, Nginx served a test web resource from Server02.

### HTTP

An application-layer protocol used to exchange requests and responses.

The ticket used HTTP/1.1 over TCP port 80.

### TCP

A transport-layer protocol providing reliable, ordered byte-stream communication.

Both the failed and successful HTTP requests used successfully established TCP connections.

### curl

A command-line utility used to transfer data using supported network protocols.

It was used to reproduce and verify the HTTP resource-access condition.

### tcpdump

A command-line packet capture and analysis utility.

It was used to capture network traffic for subsequent Wireshark analysis.

### Wireshark

A graphical network protocol analyzer used to inspect captured network communication.

It was used to distinguish successful TCP communication from an unsuccessful HTTP resource request.

### chmod

A Linux utility used to modify filesystem permission mode bits.

The documented corrective command changed the affected directory from mode 700 to mode 755.

### namei

A Linux utility used to examine filesystem path components.

The -l option displays detailed information, including ownership and permissions.

It was used to identify and verify the restrictive directory permissions.

### ls

A Linux utility used to list filesystem entries and associated information.

It was used during the documented filesystem investigation.

### Directory Traversal Permission

Execute permission on a directory allows a process to search or traverse the directory and access entries by name, subject to other applicable permissions.

The lack of required directory traversal access caused the documented failure.

### HTTP 403 Forbidden

An HTTP response indicating that the server understood the request but refuses to fulfill it.

In this ticket, the underlying cause was restrictive directory permissions.

### HTTP 200 OK

An HTTP response indicating successful request handling.

The successful response and expected content verified restoration of the web resource.

### Content-Length

An HTTP header indicating the message body length in bytes.

The supplied failure and success captures contain verified body lengths of 162 and 22 bytes, respectively.

### ETag

An HTTP entity tag used for resource validation.

An ETag was advertised in the successful HTTP response.

### Keep-Alive

HTTP connection persistence behavior allowing a connection to potentially support additional requests.

The presence of a keep-alive header does not prevent subsequent TCP connection closure.

### Least Privilege

A security principle requiring users and processes to receive only the access necessary for their intended functions.

The documented repair restored required access without granting unnecessary group or other write permissions.

---

## 26. Key Troubleshooting Findings

- Successful network connectivity does not establish application resource availability.
- An accessible TCP port does not establish authorization to access a web resource.
- A successful TCP connection can carry an HTTP application-layer error.
- HTTP 403 Forbidden indicates that the server understood the request but refused to fulfill it.
- HTTP status codes alone do not establish the precise underlying cause.
- Nginx error logs provide filesystem and application context unavailable from ordinary packet inspection.
- Operating system error 13 indicates a permission-denied condition.
- Directory execute permission controls search and traversal access.
- Directory read permission allows directory entry names to be listed.
- A readable file may remain inaccessible when a parent directory cannot be traversed.
- Filesystem troubleshooting should examine the complete resource path.
- Restrictive directory permissions can cause resource-level availability failures.
- Permission corrections should avoid unnecessarily weakening security controls.
- Mode 755 does not universally represent the minimum required permission configuration.
- TCP acknowledgments do not independently establish successful application processing.
- HTTP response delivery can succeed even when the requested resource remains inaccessible.
- TCP segment boundaries do not necessarily correspond to HTTP message boundaries.
- Identical packet counts do not establish identical application outcomes.
- HTTP Content-Length differs from complete HTTP response size.
- Capture duration differs from isolated application processing time.
- Repeating the original request provides meaningful post-resolution verification.
- Local HTTP verification and remote client verification provide complementary evidence.
- Expected response content provides additional evidence of successful resource restoration.
- Original packet evidence should be preserved without unsupported modification.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 27. Recommended Troubleshooting Methodology

The following methodology provides a reusable approach for investigating HTTP connectivity and resource-access failures.

It is a supplementary diagnostic reference rather than a claim that every listed command was executed during the original guided ticket.

### Step 1 — Verify Endpoint IP Configuration

```bash
ip addr show
```

Confirm the relevant IP addresses and subnet configuration.

### Step 2 — Verify Interface State

```bash
ip link show
```

Confirm that the relevant network interface is operational.

### Step 3 — Verify Route Selection

```bash
ip route get 192.168.50.20
```

Confirm the selected route, interface, and source address toward the web server.

### Step 4 — Verify Basic Network Reachability

```bash
ping -c 2 192.168.50.20
```

Test ICMP reachability to Server02.

An unsuccessful ICMP test does not independently establish that TCP port 80 is unavailable.

### Step 5 — Verify TCP Port Reachability

```bash
nc -zv -w 3 192.168.50.20 80
```

Test whether a TCP connection can be established to the web service.

A successful result does not establish that the requested resource is accessible.

### Step 6 — Reproduce the HTTP Failure

```bash
curl -i http://192.168.50.20/scenario04/
```

Inspect the HTTP response headers and body.

Additional verbose diagnostic information can be requested using:

```bash
curl -v http://192.168.50.20/scenario04/
```

Identify whether the problem occurs during connection establishment or HTTP request handling.

### Step 7 — Verify the Web Server Listener

On Server02:

```bash
sudo ss -lntp 'sport = :80'
```

Inspect TCP listeners associated with port 80.

### Step 8 — Verify Nginx Service Status

```bash
systemctl status nginx --no-pager
```

Inspect the Nginx service state.

### Step 9 — Inspect Nginx Error Logs

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

Review recent Nginx error entries.

Correlate the error information with the requested URI, affected file, client address, and request time.

### Step 10 — Inspect Directory Ownership and Permissions

```bash
ls -ld /var/www/html/scenario04
```

Inspect the affected directory's ownership and permission mode.

### Step 11 — Inspect the Requested File

```bash
ls -l /var/www/html/scenario04/index.html
```

Inspect the requested file's ownership and permissions.

### Step 12 — Inspect the Complete Filesystem Path

```bash
namei -l /var/www/html/scenario04/index.html
```

Identify restrictive directory components that may prevent the web server from accessing the requested resource.

### Step 13 — Capture HTTP Communication

On the relevant lab interface:

```bash
sudo tcpdump -nni enp0s8 'tcp port 80'
```

Capture observable TCP and HTTP communication.

A supplementary command for saving a capture is:

```bash
sudo tcpdump -nni enp0s8 \
  -w ~/http-troubleshooting.pcap 'tcp port 80'
```

These are reusable capture commands rather than exact reconstructed historical commands.

### Step 14 — Apply the Identified Correction

For the documented restrictive directory permissions:

```bash
sudo chmod 755 /var/www/html/scenario04
```

This command is appropriate for the identified controlled lab condition.

It is not a universal repair for every HTTP 403 response.

### Step 15 — Verify the Corrected Filesystem Path

```bash
namei -l /var/www/html/scenario04/index.html
```

Confirm that the previously identified restrictive directory permissions have been corrected.

### Step 16 — Perform Local HTTP Verification

From Server02:

```bash
curl -i http://192.168.50.20/scenario04/
```

Verify that the web server can serve the intended resource locally.

This command is a supplementary example corresponding to the documented local verification.

### Step 17 — Perform Remote HTTP Verification

From Server01:

```bash
curl -i http://192.168.50.20/scenario04/
```

Repeat the original remote request.

Verify the HTTP status code and expected response content.

### Step 18 — Correlate Post-Resolution Evidence

Verify:

- Corrected directory permissions.
- Successful local HTTP response.
- Successful remote HTTP response.
- Expected response content.
- Successful TCP communication.
- Absence of the original HTTP 403 condition in the repeated request.

### Step 19 — Document the Ticket

Record:

- Initial symptoms.
- Diagnostic commands.
- Observed results.
- HTTP response status.
- Relevant server error logs.
- Identified filesystem permission problem.
- Corrective action.
- Post-resolution verification.
- Supporting packet evidence.
- Remaining evidence limitations.

---

## 28. Technical Interview Review

### How Would You Explain This Ticket During an Interview?

I completed a guided troubleshooting ticket involving an HTTP 403 Forbidden response between two Ubuntu Server virtual machines.

Server01 could reach Server02, TCP port 80 was accessible, and Nginx was operational.

However, requesting the scenario04 web resource returned HTTP 403 Forbidden.

I reproduced the problem using curl and captured the network traffic using tcpdump.

Wireshark showed that the HTTP GET request reached the web server and that Nginx returned a valid HTTP 403 response.

This helped establish that the problem was not a basic network connectivity failure or unavailable TCP listener.

I then inspected the Nginx error log and identified operating system error 13, Permission denied, associated with the requested index.html file.

I used Linux filesystem inspection tools, including ls and namei -l, to examine the complete resource path.

The scenario04 directory was owned by root:root and configured with mode 700 permissions.

This prevented the Nginx worker process from traversing the directory and accessing the requested file.

I corrected the directory permissions to 755 using chmod and verified the complete filesystem path using namei -l.

A local HTTP test from Server02 returned HTTP 200 OK.

The subsequent remote packet capture independently confirmed that Server01 received HTTP 200 OK and the expected Scenario 04 HTTP Test content.

During subsequent portfolio verification, both original packet captures were inspected in greater detail.

Each capture contained ten packets, including a successful TCP handshake, HTTP request and response, and orderly TCP connection termination.

The HTTP requests were identical, but the application-layer responses differed.

The main lesson was that successful network connectivity and web service availability do not guarantee that the requested application resource is accessible.

---

### Why Did You Verify Network Connectivity First?

I needed to establish whether the client could reach the web server before investigating the application-layer failure.

Network addressing, routing, interface, or firewall problems could prevent an HTTP request from reaching the server.

The documented connection successfully reached TCP port 80.

### Why Did You Use curl?

curl allowed me to reproduce the original HTTP request and observe the server response.

It is useful for distinguishing connection problems from HTTP application-layer errors.

### What Does HTTP 403 Forbidden Mean?

It means that the server understood the request but refuses to fulfill it.

The status code alone does not identify the exact underlying cause.

### How Did You Know This Was Not a Blocked TCP Port?

The TCP connection was successfully established, and the server returned a valid HTTP response.

The packet evidence confirmed successful bidirectional communication.

### Why Did You Use Wireshark?

Wireshark allowed me to inspect the HTTP request and response exchange.

It helped distinguish successful TCP communication from unsuccessful application resource access.

### Why Did You Inspect Nginx Error Logs?

The HTTP 403 response identified the symptom but did not establish the root cause.

The Nginx error log provided additional server-side information identifying a filesystem permission-denied condition.

### What Does Error Number 13 Mean?

It identifies the operating system Permission denied error.

The documented Nginx log associated this error with the requested index.html file.

### What Was the Root Cause?

The scenario04 directory was owned by root:root and configured with mode 700 permissions.

The Nginx worker process lacked the required permission to traverse the directory and access index.html.

### What Does chmod Do?

chmod modifies filesystem permission mode bits.

I used it to correct the permissions on the affected directory.

### What Does Mode 700 Mean?

The owner has read, write, and execute permissions.

Group members and other users have no permissions through their respective mode-bit classes.

### What Does Mode 755 Mean?

The owner has read, write, and execute permissions.

Group members and other users have read and execute permissions without write permission.

### Why Did You Change the Permissions to 755?

The Nginx worker required access through the affected directory.

Mode 755 restored the required traversal access without granting group or other users write permissions.

### Why Did You Not Use chmod 777?

Mode 777 would grant unnecessary write permissions to all standard permission classes.

That would exceed the access required for the documented repair.

### Is Mode 755 Always the Best Web Directory Permission?

No.

The appropriate permissions depend on service accounts, ownership, group membership, access-control requirements, and security policy.

Mode 755 was the documented correction for this controlled lab condition.

### Why Is Execute Permission Important on a Directory?

Execute permission allows a process to search or traverse the directory and access entries by name.

Without the required traversal permission, a process may be unable to access a readable file inside that directory.

### What Is the Difference Between Read and Execute Permissions on a Directory?

Read permission allows directory entry names to be listed.

Execute permission allows traversal and access to entries by name, subject to other applicable permissions.

### Why Did You Use namei -l?

It allowed me to inspect ownership and permissions throughout the complete filesystem path.

Checking only index.html could have overlooked the restrictive parent directory.

### Did You Change the Directory Ownership?

No ownership change was documented.

The corrective action modified the affected directory's permission mode.

### Did You Modify the Permissions Recursively?

No.

The documented chmod command targeted the affected directory and did not include a recursive option.

### Did You Restart Nginx?

No Nginx restart was documented as part of the repair.

The web service was already operational.

The identified problem involved filesystem permissions rather than a stopped service.

### Did You Modify Firewall Rules?

No firewall modification was documented.

The original TCP connection and HTTP exchange were already successful.

### How Did You Verify the Repair?

I verified the corrected filesystem path permissions.

A local HTTP test returned 200 OK.

The successful remote packet capture separately confirmed HTTP 200 OK and delivery of the expected test content to Server01.

### Why Was Local HTTP Verification Useful?

It established that the web server could access and serve the previously forbidden resource.

The separate remote verification confirmed that the original client could also access it across the lab network.

### Why Did Both Captures Contain Ten Packets?

Both connections completed the same general TCP and HTTP communication sequence.

The difference was the HTTP response status and returned content rather than the number of packets.

### What Is the Difference Between HTTP 403 and HTTP 401?

HTTP 401 generally indicates that valid authentication credentials are required.

HTTP 403 indicates that the server understood the request but refuses to fulfill it.

The documented 403 response resulted from server-side filesystem permissions.

### What Is the Difference Between HTTP 403 and a TCP Reset?

HTTP 403 is an application-layer response.

A TCP reset is a transport-layer control event that can terminate or reject a TCP connection.

The supplied failure capture contains HTTP 403 Forbidden and no TCP reset.

### What Is Content-Length?

It identifies the advertised length of the HTTP message body in bytes.

It does not represent the complete HTTP response or Ethernet frame size.

### Why Was the Failed Response Larger Than the Successful Response?

The failed response contained a larger HTML error page.

The successful response contained the short Scenario 04 test content.

The complete response payload sizes were 326 and 267 bytes, respectively.

### What Does Connection: keep-alive Mean?

It indicates HTTP connection persistence behavior.

It does not prevent the client or server from subsequently closing the connection.

### Why Did Both Captures End With FIN/ACK?

Both TCP connections were closed in an orderly manner after the HTTP exchange.

An HTTP application-layer failure does not necessarily require an abrupt TCP connection termination.

### Did the Permission Correction Improve Network Latency?

The supplied captures do not establish a meaningful network latency improvement.

The measured capture durations represent complete recorded exchange intervals rather than isolated network latency.

The repair restored resource availability.

### Why Is This Ticket Relevant to NOC Work?

It demonstrates how to distinguish network connectivity, TCP service availability, and application-layer failures.

This helps prevent unnecessary network changes and supports appropriate troubleshooting or escalation.

### Why Is This Ticket Relevant to Linux Administration?

It demonstrates filesystem permission analysis, directory traversal troubleshooting, Nginx log inspection, controlled permission correction, and service verification.

### Why Is This Ticket Relevant to Technical Support?

It demonstrates structured troubleshooting, symptom reproduction, evidence correlation, root-cause identification, corrective action, and verification of the original user workflow.

### Why Is This Ticket Relevant to Security Operations?

It demonstrates how access-control configuration can affect resource availability.

It also reinforces least-privilege principles and the importance of avoiding unnecessarily permissive configuration changes.

---

## 29. Skills Demonstrated

### Network Troubleshooting

- Network reachability verification.
- TCP service availability verification.
- Transport-layer connectivity analysis.
- Network versus application failure isolation.
- TCP handshake interpretation.
- TCP connection termination analysis.

### Linux Administration

- Linux command-line troubleshooting.
- Nginx web service administration.
- Nginx error log inspection.
- Filesystem ownership analysis.
- Numeric and symbolic permission interpretation.
- Directory traversal troubleshooting.
- Complete filesystem path inspection using namei.
- Controlled permission correction using chmod.

### HTTP and Application Troubleshooting

- HTTP request reproduction using curl.
- HTTP request and response analysis.
- HTTP status code interpretation.
- HTTP 403 Forbidden investigation.
- HTTP 200 OK verification.
- HTTP header interpretation.
- Expected response content verification.
- Local versus remote service verification.

### Packet Analysis

- tcpdump packet capture.
- Wireshark protocol inspection.
- TCP flag interpretation.
- Bidirectional communication analysis.
- HTTP request and response correlation.
- TCP source-port identification.
- Application-layer failure isolation.
- Host-level and packet-level evidence correlation.

### Security and Access Control

- Least-privilege considerations.
- Filesystem access-control analysis.
- Directory permission troubleshooting.
- Avoidance of excessive permission changes.
- Resource availability restoration.
- Unencrypted HTTP traffic awareness.

### Subsequent Portfolio Evidence Verification

- Direct raw PCAP inspection.
- Complete packet-count reconciliation.
- TCP flag distribution verification.
- Directional packet-count verification.
- HTTP request payload comparison.
- HTTP response header verification.
- HTTP response body verification.
- Content-Length verification.
- TCP payload length verification.
- Captured frame length reconciliation.
- PCAP file size reconciliation.
- Capture timing verification.
- Original packet evidence preservation.

These subsequent evidence-verification activities are distinguished from the original guided troubleshooting ticket.

### IT Operations

- Structured troubleshooting methodology.
- Evidence-based root-cause analysis.
- Controlled corrective changes.
- Post-resolution verification.
- Technical troubleshooting ticket documentation.
- Evidence confidentiality and integrity awareness.

---

## 30. Portfolio Evidence

The corrected guided portfolio evidence document contains four numbered screenshots associated with this ticket.

### Screenshot #9 — HTTP 403 Nginx Error Log Evidence

This exhibit demonstrates:

- Nginx error log inspection.
- HTTP resource-access failure.
- Operating system error 13, Permission denied.
- The affected index.html file.
- The GET /scenario04/ HTTP/1.1 request.
- The requesting client address, 192.168.50.10.

### Evidence Attribution

The screenshot provides server-side evidence of a filesystem access problem.

The HTTP status code alone does not establish this underlying cause.

---

### Screenshot #10 — HTTP Permission Root Cause and Repair

This exhibit demonstrates:

- Complete filesystem path inspection using namei -l.
- The root-owned scenario04 directory.
- Original directory permissions of 700.
- Correction of directory permissions to 755.
- Corrected filesystem path inspection.
- Successful local HTTP 200 OK verification from Server02.

### Evidence Attribution

The successful curl test documented in this screenshot originated locally from Server02.

It is not attributed to a remote request originating from Server01.

Remote client access is separately established by Screenshot #12 and the supplied successful PCAP.

---

### Screenshot #11 — HTTP 403 Forbidden Packet Analysis

This exhibit demonstrates:

- An HTTP GET request originating from Server01.
- The requested URI, /scenario04/.
- An HTTP 403 Forbidden response from Server02.
- Observable HTTP response fields.
- The advertised Nginx web server.

### Raw PCAP Correlation

The supplied failure capture contains:

- Ten TCP packet records.
- A successful TCP three-way handshake.
- The HTTP GET request in frame 4.
- The HTTP 403 response in frame 6.
- The returned HTML error page.
- Orderly TCP connection termination.

### Evidence Limitation

The HTTP response establishes application-layer access refusal.

The filesystem permission root cause is established through the corresponding Nginx error log and filesystem inspection.

---

### Screenshot #12 — Successful HTTP 200 OK Verification

This exhibit demonstrates:

- A remote HTTP request originating from Server01.
- The same requested URI, /scenario04/.
- A successful HTTP 200 OK response from Server02.
- Successful access to the previously forbidden resource.

### Raw PCAP Correlation

The supplied success capture contains:

- Ten TCP packet records.
- A successful TCP three-way handshake.
- The HTTP GET request in frame 4.
- The HTTP 200 response in frame 6.
- The expected Scenario 04 HTTP Test content.
- Orderly TCP connection termination.

### Evidence Attribution

The successful remote capture complements the local HTTP verification documented in Screenshot #10.

It establishes that the intended resource was successfully returned to the original remote client.

---

### Raw Evidence Files

- `Scenario_04_HTTP_403_Forbidden_Failure(1).pcap`
- `Scenario_04_HTTP_200_OK_Success.pcap`

### Evidence Summary

| Evidence | Supported Observation |
|---|---|
| Guided Incident Documentation | Troubleshooting and repair sequence |
| Screenshot #9 | Nginx permission-denied error |
| Screenshot #10 | Directory correction and local HTTP verification |
| Screenshot #11 | Remote HTTP 403 response |
| Screenshot #12 | Remote HTTP 200 response |
| Failure PCAP | Complete ten-packet failed exchange |
| Success PCAP | Complete ten-packet successful exchange |
| Both PCAPs | Successful TCP handshakes |
| Both PCAPs | Identical HTTP request payloads |
| Both PCAPs | Orderly TCP connection termination |
| Success PCAP | Expected response content |

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Documentation | Reviewed |
| Repository Markdown | Reviewed and reconciled |
| Screenshots #9–12 | Previously visually reviewed |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Total Packet Records | 20 — verified |
| Final Repository Evidence Placement | Pending verification |

The original supplied PCAPs remain available within the corrected master archive.

No unverified GitHub evidence download path is provided.

---

## 31. Source Documentation

This ticket is supported by the following corrected Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

### Raw Evidence Sources

- `Scenario_04_HTTP_403_Forbidden_Failure(1).pcap`
- `Scenario_04_HTTP_200_OK_Success.pcap`

### Guided Incident Documentation

The guided incident document establishes:

- The reported HTTP resource-access failure.
- Operational network connectivity.
- TCP/80 accessibility.
- Nginx service availability.
- The use of curl to reproduce the failure.
- The use of tcpdump and Wireshark.
- The GET /scenario04/ HTTP/1.1 request.
- The HTTP 403 Forbidden response.
- Nginx error log inspection.
- The operating system permission-denied error.
- The affected directory and requested file.
- The use of ls and namei -l.
- The original root:root directory ownership.
- The original mode 700 directory permissions.
- The Nginx worker directory traversal failure.
- The documented chmod 755 corrective command.
- The documented namei -l verification command.
- Successful local HTTP verification.
- Separate successful remote HTTP verification.
- The expected Scenario 04 HTTP Test content.
- Successful resource-access restoration.

### Guided Portfolio Evidence Documentation

The portfolio evidence document establishes:

- Screenshot #9 — HTTP 403 Nginx Error Log Evidence.
- Screenshot #10 — HTTP Permission Root Cause and Repair.
- Screenshot #11 — HTTP 403 Forbidden Packet Analysis.
- Screenshot #12 — Successful HTTP 200 OK Verification.
- The distinction between local and remote HTTP verification.
- The correlation between the HTTP failure, server error logs, filesystem permissions, and successful recovery.

### Subsequent Raw PCAP Verification

The supplied captures independently establish:

- Complete packet counts.
- TCP communication endpoints.
- Client TCP source ports.
- TCP flag distributions.
- Directional packet distributions.
- Successful TCP handshakes.
- Identical HTTP request payloads.
- Complete captured HTTP request headers.
- Complete captured HTTP response headers.
- HTTP 403 and HTTP 200 status codes.
- Advertised Nginx and curl versions.
- HTTP response body contents.
- Content-Length values.
- TCP payload lengths.
- Captured frame lengths.
- Complete PCAP file sizes.
- Capture durations.
- Orderly TCP connection termination.
- Absence of TCP reset packets.

General protocol explanations, supplementary diagnostic commands, additional display filters, security considerations, and interview preparation material are distinguished from explicitly documented troubleshooting actions.

---

## 32. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-001 — HTTP Success](../foundational-exercises/FND-001-http-success.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [INC-003 — SSH Public-Key Authentication Failure](INC-003-ssh-authentication-failure.md)
- [Linux and Wireshark Troubleshooting](../README.md)

### Relationship to FND-001

FND-001 demonstrates successful foundational HTTP communication.

INC-004 applies those concepts to an application-layer failure involving restrictive filesystem permissions.

Both exercises demonstrate TCP connection establishment, HTTP request and response analysis, and orderly TCP connection termination.

### Relationship to INC-001

INC-001 demonstrates TCP service reachability problems and transport-layer failure isolation.

INC-004 demonstrates a different failure condition in which TCP connectivity remains operational but the requested HTTP resource is inaccessible.

### Relationship to INC-002

INC-002 demonstrates that successful IP connectivity does not establish successful DNS resolution.

INC-004 applies the same layered troubleshooting principle by demonstrating that successful TCP connectivity does not establish successful HTTP resource access.

### Relationship to INC-003

INC-003 demonstrates unsuccessful SSH user authentication despite successful TCP connectivity and SSH transport negotiation.

INC-004 demonstrates unsuccessful HTTP resource access despite successful TCP connectivity and web server communication.

Both tickets reinforce the importance of investigating higher-layer failures after establishing underlying network connectivity.

The foundational exercises and guided troubleshooting tickets remain separately classified.

---

## 33. Scope and Limitations

This ticket represents completed guided troubleshooting within a controlled Linux homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by Original Documentation

- Successful network connectivity.
- Successful TCP port 80 connectivity.
- Operational Nginx service.
- HTTP 403 Forbidden response.
- Nginx error log inspection.
- Operating system permission-denied error.
- Restrictive root-owned directory permissions.
- Original directory mode 700.
- Documented chmod 755 corrective action.
- Complete filesystem path verification.
- Successful local HTTP 200 response.
- Successful remote HTTP 200 response.
- Expected web content returned.

### Established by Supplied Raw PCAPs

- Ten failure packet records.
- Ten success packet records.
- Successful TCP connection establishment.
- Client source ports 49336 and 50052.
- Complete TCP flag distributions.
- Directional packet distributions.
- Identical HTTP request payloads.
- Complete captured HTTP headers.
- HTTP 403 and HTTP 200 responses.
- Captured HTTP response bodies.
- Advertised Content-Length values.
- Verified HTTP body lengths.
- TCP payload lengths.
- Captured frame lengths.
- PCAP file sizes.
- Capture durations.
- Orderly TCP connection termination.
- No captured TCP reset packets.

### Not Independently Established

The available evidence does not independently establish:

- Every exact historical initial connectivity command.
- Exact original curl options.
- Complete original tcpdump capture commands.
- Complete original Nginx error log transcripts.
- The exact Nginx worker username.
- Complete original filesystem inspection transcripts.
- Every historical TCP sequence and acknowledgment value.
- Independent mathematical validation of every packet checksum.
- Additional ownership changes.
- Recursive permission modifications.
- Additional file permission modifications.
- Nginx service restart during the repair.
- Firewall modification during the repair.
- Network configuration modification during the repair.
- HTTPS or TLS communication.
- HTTP authentication policy changes.
- Isolated network latency.
- Exact Nginx processing duration.
- Exact filesystem access duration.
- Long-term web service availability.
- Production web service performance.
- Current live Nginx configuration.
- Unauthorized access or malicious filesystem modification.
- Byte-for-byte equivalence with separately retained historical captures.

The supplied PCAPs were directly inspected during subsequent portfolio verification.

The original Wireshark exercise was not repeated.

Supplementary diagnostic commands, protocol explanations, security recommendations, and interview preparation material do not represent additional completed troubleshooting activities.

---

## 34. Final Status

| Category | Status |
|---|---|
| Ticket Status | Completed — Resolution Verified |
| Classification | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Root Cause | Restrictive Directory Permissions |
| Network Connectivity | Operational |
| TCP Port 80 | Operational |
| Nginx Service | Operational |
| Original HTTP Response | 403 Forbidden |
| Original Directory Permissions | 700 |
| Corrected Directory Permissions | 755 |
| Complete Filesystem Path Verification | Completed |
| Local HTTP Verification | 200 OK |
| Remote HTTP Verification | 200 OK |
| Expected Web Content | Returned |
| Resource Availability | Restored |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Failure Packet Count | 10 — verified |
| Success Packet Count | 10 — verified |
| HTTP Request Payloads | Identical |
| HTTP Response Content | Verified |
| TCP Resets | 0 in both captures |
| Repository Evidence Publication | Pending final verification |

### Technical Outcome

Restrictive directory permissions were identified as the underlying cause of the HTTP 403 Forbidden response.

Network connectivity, TCP connection establishment, and Nginx service availability remained operational.

The Nginx worker process could not traverse the root-owned scenario04 directory because its permissions were configured as 700.

The affected directory permissions were corrected to 755, and the complete filesystem path was verified.

A local HTTP test returned HTTP 200 OK.

The subsequent remote packet capture independently confirmed HTTP 200 OK and successful delivery of the expected Scenario 04 HTTP Test content to Server01.

The supplied raw packet captures establish that both the failed and successful HTTP requests used successfully established TCP connections, identical HTTP request payloads, and orderly TCP connection termination.

The difference between the two exchanges was the application-layer response and returned content.

This ticket demonstrates structured, evidence-based troubleshooting across network connectivity, transport-layer communication, HTTP request processing, Linux filesystem permissions, web service administration, and post-resolution resource-access verification.

It represents a completed guided homelab troubleshooting ticket rather than an independent or production incident.
