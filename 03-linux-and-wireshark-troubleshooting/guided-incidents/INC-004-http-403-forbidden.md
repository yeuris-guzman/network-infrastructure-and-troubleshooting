
# INC-004 — HTTP 403 Forbidden / Web Resource Permission Failure

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC-004 |
| Incident Category | Application Connectivity and Filesystem Permissions |
| Exercise Type | Guided Troubleshooting |
| Environment | Ubuntu Server / Oracle VirtualBox |
| Affected Service | Nginx |
| Application Protocol | HTTP |
| Transport Protocol | TCP |
| Destination Port | 80 |
| Tools | Linux CLI, Nginx, curl, tcpdump, Wireshark, namei |
| Status | Resolved — Controlled Lab Completed |

## Reported Issue

Server01 could successfully reach the web server on Server02, but requesting the following resource returned HTTP/1.1 403 Forbidden instead of the expected web content:

```text
http://192.168.50.20/scenario04/
```

The objective was to distinguish an application-layer resource-access failure from a network connectivity or web service availability problem, identify the underlying cause, and verify successful access following the repair.

## Lab Environment

| Component | Configuration |
|---|---|
| HTTP Client | Ubuntu-Server01 |
| Client IPv4 Address | 192.168.50.10/24 |
| Web Server | Ubuntu-Server02 |
| Server IPv4 Address | 192.168.50.20/24 |
| Private Network | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| Web Service | Nginx |
| Destination Port | TCP/80 |
| Requested URI | /scenario04/ |
| Affected Directory | /var/www/html/scenario04 |
| Requested File | /var/www/html/scenario04/index.html |
| Error Log | /var/log/nginx/error.log |

## Initial Symptoms

- Server02 remained reachable from Server01.
- TCP port 80 was accessible.
- Nginx was running.
- HTTP requests reached Server02.
- The requested resource returned HTTP/1.1 403 Forbidden.
- Nginx reported a filesystem permission error.
- The expected web content could not be accessed.

These symptoms indicated that network connectivity and HTTP communication were operational, but access to the requested application resource was being denied.

## Investigation

### 1. Verify Network and Web Service Availability

The original investigation established that Server02 remained reachable and that the Nginx service and TCP/80 were operational.

These observations narrowed the investigation beyond basic network connectivity and service availability.

For similar incidents, IP configuration, routing, and service availability should be verified before investigating higher-layer failures.

The original incident documentation does not specify every initial connectivity verification command.

Additional diagnostic commands are provided in the supplementary diagnostic section.

### 2. Reproduce the HTTP Failure

The HTTP failure was reproduced using curl from Server01.

A command corresponding to the documented request is:

```bash
curl http://192.168.50.20/scenario04/
```

The HTTP transaction returned:

```text
HTTP/1.1 403 Forbidden
```

The status line is established by the documented HTTP exchange and saved packet capture.

A standard curl request normally displays the response body rather than the HTTP response headers. The supplementary diagnostic section includes a command using the -i option to display both.

The HTTP response demonstrated that the web server received the request but refused access to the requested resource.

A 403 response alone does not establish the underlying reason for the denial.

Possible causes include filesystem permissions, application authorization, and web server access-control configuration.

Further server-side investigation was required.

### 3. Analyze HTTP Packet Communication

TCP and HTTP traffic was captured using tcpdump and analyzed in Wireshark.

The original guided troubleshooting documentation recorded:

- Successful HTTP request and response communication.
- A GET /scenario04/ HTTP/1.1 request from Server01.
- An HTTP/1.1 403 Forbidden response from Server02.

The packet evidence established that the request reached the web server and that the server returned an application-layer response.

This shifted the investigation away from basic TCP connectivity and toward the web server's handling of the requested resource.

### 4. Inspect Nginx Error Logs

The Nginx error log was inspected:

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

The original documentation associated the error with the GET /scenario04/ HTTP/1.1 request originating from Server01 at 192.168.50.10.

This provided server-side evidence that filesystem access permissions were involved in the HTTP failure.

The HTTP status code identified the application-layer symptom, while the Nginx error log provided additional context about the underlying cause.

### 5. Inspect Filesystem Permissions

Linux filesystem inspection utilities, including ls and namei -l, were used to examine the affected directory and resource path.

The investigation identified the following directory:

```text
/var/www/html/scenario04
```

Its documented ownership and permissions were:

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

The directory permissions prevented the Nginx worker process from traversing the directory and accessing index.html.

Directory execute permission provides search and traversal access, while directory read permission allows directory entries to be listed.

Access to a file also depends on the applicable permissions of the remaining path components and the requested file.

Inspecting only the permissions of index.html would therefore have been insufficient to identify this particular failure.

## Root Cause

The /var/www/html/scenario04 directory was owned by root:root and configured with permissions of 700.

The Nginx worker process lacked the directory traversal permissions required to access the requested index.html resource.

The underlying network connection and HTTP service remained operational.

The root cause was established through the combination of:

- Successful network and TCP connectivity.
- Successful HTTP request delivery.
- An HTTP 403 Forbidden response.
- Nginx reporting a filesystem permission error.
- Filesystem path inspection identifying restrictive directory permissions.
- Successful resource access after correcting the directory permissions.

## Resolution

The affected directory permissions were corrected using:

```bash
sudo chmod 755 /var/www/html/scenario04
```

The resulting directory permissions were:

```text
drwxr-xr-x
```

| Permission Category | Before Repair | After Repair |
|---|---|---|
| Numeric Mode | 700 | 755 |
| Owner | rwx | rwx |
| Group | --- | r-x |
| Other | --- | r-x |

The corrective action granted group and other users read and traversal permissions without granting them write permission through the standard directory permission bits.

This allowed the Nginx worker process to traverse the directory and access the requested resource under the applicable filesystem permissions.

The corrected filesystem path was verified using:

```bash
namei -l /var/www/html/scenario04/index.html
```

The documented resolution corrected the affected directory rather than broadly changing permissions across the web document root.

No recursive permission modification or ownership change is documented as part of this repair.

## Post-Resolution Verification

The original HTTP request was repeated from Server01.

The original incident documentation recorded the following outcomes:

- The HTTP response changed from 403 Forbidden to 200 OK.
- The expected Scenario 04 HTTP Test content was returned.
- Wireshark showed the same GET /scenario04/ HTTP/1.1 request followed by HTTP/1.1 200 OK.
- The original resource-access failure was no longer present.

The documented successful response was:

```text
HTTP/1.1 200 OK
```

The successful verification established that the requested resource became accessible after correcting the directory permissions.

The successful HTTP exchange is documented in the original incident record and associated screenshot evidence.

A standalone success PCAP is not available in the current guided capture collection.

## Supplementary PCAP Analysis

The saved failure capture was independently decoded during portfolio documentation.

This supplementary analysis expands upon the original guided troubleshooting observations without representing additional troubleshooting actions as having been performed during the original exercise.

### Capture Details

| Field | Observed Value |
|---|---|
| Capture Filename | Scenario_04_HTTP_403_Forbidden_Failure.pcap |
| Captured Packets | 10 |
| Capture Duration | 0.005322 seconds |
| Data-Link Type | Ethernet |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Application Protocol | HTTP |
| Client IPv4 Address | 192.168.50.10 |
| Server IPv4 Address | 192.168.50.20 |
| Client Source Port | 49336 |
| Server Destination Port | 80 |
| HTTP Client | curl/8.5.0 |
| HTTP Server | nginx/1.24.0 (Ubuntu) |

The capture contains one TCP connection carrying an HTTP request and an HTTP 403 Forbidden response.

### Packet Classification

| TCP Flags | Packet Count |
|---|---:|
| SYN | 1 |
| SYN, ACK | 1 |
| ACK only | 4 |
| PSH, ACK | 2 |
| FIN, ACK | 2 |
| Total | 10 |

No TCP reset packets are present in the saved capture.

### Traffic Direction

| Direction | Packets |
|---|---:|
| Server01 → Server02 | 6 |
| Server02 → Server01 | 4 |
| Total | 10 |

Bidirectional TCP communication remained operational throughout the captured HTTP exchange.

### Packet Sequence

Times are relative to the first captured packet.

Captured frame lengths and TCP payload lengths are expressed in bytes.

| Packet | Relative Time (ms) | Direction | TCP Flags | Frame Length | TCP Payload | Observed Behavior |
|---|---:|---|---|---:|---:|---|
| 1 | 0.000 | Client → Server | SYN | 74 | 0 | Connection initiation |
| 2 | 0.036 | Server → Client | SYN, ACK | 74 | 0 | Connection acknowledgement |
| 3 | 0.346 | Client → Server | ACK | 66 | 0 | TCP handshake completion |
| 4 | 0.346 | Client → Server | PSH, ACK | 153 | 87 | HTTP GET request |
| 5 | 0.375 | Server → Client | ACK | 66 | 0 | Request data acknowledgement |
| 6 | 0.526 | Server → Client | PSH, ACK | 392 | 326 | HTTP 403 response headers and body |
| 7 | 0.781 | Client → Server | ACK | 66 | 0 | HTTP response acknowledgement |
| 8 | 4.367 | Client → Server | FIN, ACK | 66 | 0 | Client initiates TCP termination |
| 9 | 4.567 | Server → Client | FIN, ACK | 66 | 0 | Server acknowledges and closes |
| 10 | 5.322 | Client → Server | ACK | 66 | 0 | Final TCP acknowledgement |

The identical timestamps for packets 3 and 4 reflect the timestamps recorded at the microsecond resolution of the saved capture.

Frame lengths represent captured Ethernet frame lengths rather than the complete physical-layer transmission overhead.

The packet sequence confirms successful TCP establishment, HTTP request and response delivery, and orderly TCP connection termination despite the application-layer resource-access failure.

### TCP Three-Way Handshake

Packets 1–3 establish the TCP connection.

| Packet | Flags | Raw Sequence Number | Raw Acknowledgement Number |
|---|---|---:|---:|
| 1 | SYN | 273668088 | 0 |
| 2 | SYN, ACK | 2688314480 | 273668089 |
| 3 | ACK | 273668089 | 2688314481 |

The acknowledgement values are consistent with TCP sequence number progression.

The SYN flag consumes one sequence number even when no application payload is present.

The acknowledgement field in the initial SYN is not significant because the ACK flag is not set.

The successful handshake confirms that TCP connection establishment to Server02 on port 80 was operational.

It does not independently establish that the requested web resource was accessible.

### HTTP Request Analysis

Packet 4 contains the following HTTP request:

```http
GET /scenario04/ HTTP/1.1
Host: 192.168.50.20
User-Agent: curl/8.5.0
Accept: */*
```

| Field | Observed Value |
|---|---|
| Request Method | GET |
| Request URI | /scenario04/ |
| HTTP Version | HTTP/1.1 |
| Host | 192.168.50.20 |
| User-Agent | curl/8.5.0 |
| Accept | */* |
| TCP Payload Length | 87 bytes |

The request confirms that Server01 progressed beyond TCP connection establishment and requested the affected web resource.

The original request uses carriage return and line feed (CRLF) line endings.

The request line, headers, and terminating blank line account for the complete 87-byte TCP payload.

No HTTP request body is present.

### HTTP Response Analysis

Packet 6 contains the following HTTP response headers:

```http
HTTP/1.1 403 Forbidden
Server: nginx/1.24.0 (Ubuntu)
Date: Sat, 12 Sep 2026 21:31:04 GMT
Content-Type: text/html
Content-Length: 162
Connection: keep-alive
```

| Field | Observed Value |
|---|---|
| HTTP Response Version | HTTP/1.1 |
| Status Code | 403 |
| Reason Phrase | Forbidden |
| Server | nginx/1.24.0 (Ubuntu) |
| Content-Type | text/html |
| Content-Length | 162 bytes |
| Connection Header | keep-alive |
| Total TCP Payload | 326 bytes |

The HTTP response contains both the response headers and the complete HTML error body within a single captured TCP segment.

The Date header is reproduced as observed in the original response and represents the timestamp advertised by the HTTP server.

### HTTP Response Body

The captured response body contains:

```html
<html>
<head><title>403 Forbidden</title></head>
<body>
<center><h1>403 Forbidden</h1></center>
<hr><center>nginx/1.24.0 (Ubuntu)</center>
</body>
</html>
```

The original captured body uses CRLF line endings, including a terminating CRLF after the closing HTML tag.

The displayed code block presents the readable HTML content rather than a byte-for-byte representation of its line-ending encoding.

| Response Component | Length |
|---|---:|
| HTTP Status Line and Header Fields | 160 bytes |
| Final Header Terminator (CRLF CRLF) | 4 bytes |
| Complete HTTP Header Section | 164 bytes |
| HTML Response Body | 162 bytes |
| Total TCP Payload | 326 bytes |

The captured response body length matches the advertised HTTP Content-Length exactly.

The response confirms that Nginx returned an HTML error page rather than the expected web resource.

The packet capture does not independently reveal the filesystem permission error or the affected directory's ownership and permission settings.

Those findings are established by the original Nginx log inspection and Linux filesystem diagnostics.

### TCP Data Acknowledgement

The client transmitted 87 bytes of HTTP request data beginning at raw sequence number 273668089.

Packet 5 acknowledges that request data.

The server transmitted 326 bytes of HTTP response data beginning at raw sequence number 2688314481.

Packet 7 acknowledges the complete response.

| Event | Raw Sequence or Acknowledgement Value |
|---|---:|
| Client Request Starting Sequence | 273668089 |
| Server Request Acknowledgement | 273668176 |
| Server Response Starting Sequence | 2688314481 |
| Client Response Acknowledgement | 2688314807 |

The acknowledgement values are consistent with the captured application payload lengths.

The acknowledgement progression establishes receipt of the corresponding data by the receiving TCP stacks.

TCP acknowledgements alone do not establish that an application successfully processed or displayed the received data.

The decoded HTTP request and response provide additional application-layer evidence.

### TCP Connection Termination

The connection ended through the following sequence:

```text
Server01 → Server02: FIN, ACK
Server02 → Server01: FIN, ACK
Server01 → Server02: ACK
```

| Packet | Raw Sequence Number | Raw Acknowledgement Number |
|---|---:|---:|
| 8 | 273668176 | 2688314807 |
| 9 | 2688314807 | 273668177 |
| 10 | 273668177 | 2688314808 |

The acknowledgement progression accounts for the FIN flag consuming one additional sequence number in each direction.

Although the HTTP response advertised Connection: keep-alive, the client subsequently initiated TCP connection termination.

Persistent HTTP connection capability does not prevent either endpoint from closing the connection.

No TCP reset is present in the saved capture.

The application-layer failure therefore occurred within an otherwise successfully established and orderly terminated TCP connection.

### Observed Timing

| Measurement | Interval |
|---|---:|
| Initial SYN to SYN/ACK | 0.036 ms |
| Initial SYN to Handshake Completion | 0.346 ms |
| HTTP Request to Response | 0.180 ms |
| HTTP Response to Client Acknowledgement | 0.255 ms |
| First to Last Captured Packet | 5.322 ms |

These measurements describe observed intervals within the saved capture.

They are not presented as general network performance benchmarks or isolated measurements of Nginx processing time.

## Failure and Success Comparison

| Characteristic | Failure Condition | Repaired Condition |
|---|---|---|
| Server Reachability | Operational | Operational |
| TCP Port 80 | Accessible | Accessible |
| Nginx Service | Operational | Operational |
| Requested URI | /scenario04/ | /scenario04/ |
| Directory Owner | root:root | No ownership change documented |
| Directory Permissions | 700 | 755 |
| Directory Traversal | Denied to Nginx worker | Permitted |
| HTTP Response | 403 Forbidden | 200 OK |
| Expected Web Content | Not accessible | Accessible |
| Standalone PCAP | Available | Not available |
| Original Incident Evidence | Available | Available |

The original failure capture independently supports the HTTP 403 Forbidden condition.

The repaired condition is supported by the original incident documentation and associated portfolio screenshots.

No packet counts, timestamps, TCP sequence numbers, or response headers are attributed to the repaired exchange beyond the available documented evidence.

## Wireshark Display Filters

The following filters support analysis of the documented HTTP and TCP behavior.

### HTTP Traffic

```wireshark
http
```

### TCP Port 80 Traffic

```wireshark
tcp.port == 80
```

### Traffic Between Both Lab Servers

```wireshark
ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

### Specific Captured TCP Connection

```wireshark
tcp.port == 49336 && tcp.port == 80
```

### HTTP Requests

```wireshark
http.request
```

### HTTP GET Requests

```wireshark
http.request.method == "GET"
```

### Requested Resource

```wireshark
http.request.uri == "/scenario04/"
```

### HTTP Responses

```wireshark
http.response
```

### HTTP 403 Forbidden Responses

```wireshark
http.response.code == 403
```

### HTTP 200 OK Responses

```wireshark
http.response.code == 200
```

The HTTP 200 response filter is provided for comparison with successful HTTP captures.

It is not expected to return a matching response in the saved failure capture.

### HTTP Client Error Responses

```wireshark
http.response.code >= 400 && http.response.code < 500
```

### TCP Segments Carrying Application Data

```wireshark
tcp.port == 80 && tcp.len > 0
```

### TCP Connection Termination

```wireshark
tcp.port == 80 && tcp.flags.fin == 1
```

### TCP Reset Packets

```wireshark
tcp.port == 80 && tcp.flags.reset == 1
```

These filters are provided as supplementary analysis references.

Their inclusion does not imply that every filter was executed during the original guided exercise.

HTTP-specific filters depend on successful protocol dissection.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar HTTP resource-access incidents.

### Verify IP Configuration

```bash
ip addr show
```

### Verify the Selected Network Path

Run on Server01:

```bash
ip route get 192.168.50.20
```

### Verify TCP Port Availability

Run on Server01:

```bash
nc -zv -w 3 192.168.50.20 80
```

### Inspect Nginx Service Status

Run on Server02:

```bash
systemctl status nginx
```

### Verify the HTTP Listener

Run on Server02:

```bash
sudo ss -lntp 'sport = :80'
```

### Inspect HTTP Response Headers and Body

Run on Server01:

```bash
curl -i http://192.168.50.20/scenario04/
```

The -i option includes the HTTP response headers in curl's output.

### Inspect Recent Nginx Error Logs

Run on Server02:

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

### Inspect Directory Permissions

Run on Server02:

```bash
ls -ld /var/www/html/scenario04
```

### Inspect Requested File Permissions

Run on Server02:

```bash
ls -l /var/www/html/scenario04/index.html
```

### Inspect the Complete Filesystem Path

Run on Server02:

```bash
namei -l /var/www/html/scenario04/index.html
```

### Identify Nginx Processes and Their Accounts

Run on Server02:

```bash
ps -eo user,group,pid,comm | grep nginx
```

This helps distinguish the Nginx master process from worker processes and identify the accounts under which they operate.

### Capture HTTP Traffic

Run on the appropriate lab endpoint:

```bash
sudo tcpdump -i enp0s8 -nn 'tcp port 80'
```

These commands are provided as supplementary troubleshooting references.

Commands not explicitly identified in the original investigation are not represented as actions performed during the guided exercise.

## Verification Summary

| Verification Item | Result |
|---|---|
| Basic Network Connectivity | Documented as operational |
| TCP Port 80 Availability | Verified |
| Nginx Service Availability | Documented as operational |
| TCP Three-Way Handshake | Verified |
| HTTP GET Request | Verified |
| HTTP 403 Forbidden Response | Verified |
| HTTP Error Response Body | Verified |
| HTTP Content-Length | Matches captured response body |
| TCP Data Acknowledgement | Verified |
| TCP Connection Termination | Verified |
| Nginx Permission Error | Documented |
| Restrictive Directory Permissions | Identified in original investigation |
| Directory Permission Correction | Documented as completed |
| Corrected Filesystem Path | Documented as verified |
| HTTP 200 OK Response | Documented after repair |
| Expected Web Content | Documented as restored |

The combined host-level diagnostics and packet-level evidence established that the original failure was related to filesystem resource permissions rather than basic network connectivity or web service availability.

## Supplementary Security Considerations

### Confidentiality

The captured HTTP request and response are transmitted without transport encryption.

The capture exposes the requested URI, network endpoint information, HTTP client identification, and advertised Nginx software version.

The decoded response body contains a generic HTTP 403 Forbidden error page.

No credentials, authentication headers, session cookies, or sensitive file contents were identified within the decoded HTTP request and response.

The associated Nginx logs and filesystem screenshots may expose additional internal paths or administrative information.

These artifacts remain subject to publication suitability review.

### Integrity

The directory permission correction changed the mode from 700 to 755.

The resulting standard permission bits did not grant group or other users write access to the directory.

This avoided unnecessarily granting broad directory write permissions as part of the repair.

However, directory permissions alone do not establish the integrity of every file within the directory.

File ownership, file permissions, access-control lists, and the broader application configuration must also be considered where applicable.

The original packet capture is retained unchanged to preserve evidence integrity.

### Availability

The restrictive directory permissions prevented the web server from accessing the requested resource.

The underlying TCP and HTTP services remained operational.

This represents a controlled resource-level availability failure rather than a complete web server outage.

Correcting the directory permissions restored access to the requested resource according to the original incident documentation.

### Least-Privilege Considerations

The documented repair used mode 755 for the affected web directory.

This configuration grants group and other users permission to list directory entries and traverse the directory, subject to the applicable filesystem access controls.

Directory traversal requires execute permission, but listing directory entries is not necessarily required to access a known file.

Mode 755 is commonly appropriate for directories containing publicly served web resources, but it is not universally the minimum permission configuration required.

The operating system's filesystem permissions and the web application's access controls serve different purposes.

Granting directory traversal permission does not independently establish that every resource within the directory should be publicly accessible.

In managed environments, directory access should be based on the intended audience, service account, group membership, and organizational security requirements.

More restrictive ownership, group permissions, or access-control lists may be appropriate when the resource is not intended for broad access.

### Recommended Improvements

In managed environments:

- Verify permissions across the entire filesystem path.
- Grant only the access required by the web service.
- Avoid using chmod 777 as a general troubleshooting fix.
- Avoid unnecessary recursive permission changes.
- Review web document roots for unintended sensitive content.
- Restrict access to web server logs.
- Use HTTPS when protecting application data in transit is required.
- Repeat the original HTTP request after correcting resource-access problems.

These recommendations are supplementary security considerations rather than additional corrective actions performed during the original exercise.

## Key Troubleshooting Findings

- Successful network connectivity does not establish application resource availability.
- A successful TCP handshake confirms transport connectivity but not authorization to access a web resource.
- An HTTP 403 Forbidden response indicates that the server understood the request but refused to fulfill it.
- HTTP status codes alone do not establish the specific underlying cause.
- Nginx error logs can provide filesystem and application context unavailable in packet captures.
- Directory execute permission controls traversal.
- Directory read permission allows directory entries to be listed.
- Filesystem troubleshooting should examine the complete resource path.
- Restrictive permissions can cause resource-level availability failures.
- Permission corrections should avoid unnecessarily weakening access controls.
- HTTP response delivery can succeed even when the requested resource is inaccessible.
- TCP acknowledgements do not independently establish successful application processing.
- An HTTP application-layer failure can occur within an otherwise normal TCP connection.
- Repeating the original request provides meaningful post-resolution verification.

## Skills Demonstrated

- Structured network and application troubleshooting.
- Linux web service administration.
- HTTP request and response analysis.
- HTTP status code interpretation.
- Nginx error log analysis.
- Linux filesystem ownership and permission inspection.
- Numeric and symbolic permission interpretation.
- Directory traversal troubleshooting.
- Complete filesystem path inspection using namei.
- Controlled permission correction.
- TCP connection behavior analysis.
- TCP sequence and acknowledgement number interpretation.
- Wireshark packet analysis.
- HTTP header, payload, and response body analysis.
- HTTP Content-Length verification.
- Host-level and packet-level evidence correlation.
- Evidence-based root-cause identification.
- Least-privilege security considerations.
- Post-resolution verification.
- Technical incident documentation.

## Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #9 | HTTP 403 Nginx Error Log Evidence |
| Screenshot #10 | HTTP Permission Root Cause and Repair |
| Screenshot #11 | HTTP 403 Forbidden Packet Analysis (Linux + Wireshark) |
| Screenshot #12 | Successful HTTP 200 OK Verification (Linux + Wireshark) |
| Scenario_04_HTTP_403_Forbidden_Failure.pcap | HTTP request and 403 Forbidden response with successful TCP establishment and termination |

The screenshot descriptions and numbering follow the original portfolio documentation.

The standalone failure PCAP is available for supplementary analysis.

A standalone success PCAP is not available in the current guided capture collection.

The repaired HTTP exchange is supported by the original incident documentation and associated screenshot evidence.

Screenshot review and PCAP publication remain deferred.

## Final Status

The guided troubleshooting exercise was completed successfully.

The restrictive directory permissions were identified and corrected, and access to the expected web resource was restored according to the original incident documentation.

Supplementary packet analysis confirmed successful TCP establishment, HTTP request delivery, an HTTP 403 Forbidden response, complete TCP acknowledgement of the response data, and orderly TCP termination during the original failure condition.

The incident demonstrates the importance of correlating application-layer packet evidence with server logs and Linux filesystem permissions when troubleshooting web resource-access failures.

## Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
