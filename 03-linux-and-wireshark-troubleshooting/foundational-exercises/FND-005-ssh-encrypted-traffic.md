# FND-005 — SSH Encrypted Traffic

## Objective

Analyze an SSH connection between two Ubuntu Server virtual machines to understand TCP connection establishment, SSH protocol identification, cryptographic algorithm negotiation, key exchange, and encrypted application communication.

Correlate packet-level observations with Linux authentication logs to establish a known-good reference for SSH connectivity and authentication troubleshooting.

This exercise is part of the completed Wireshark foundational packet analysis activities performed before the guided and independent troubleshooting tickets.

---

## Lab Environment

| Component | Configuration |
|---|---|
| SSH Client | Ubuntu-Server01 |
| Client IPv4 Address | 192.168.50.10/24 |
| Client TCP Port | 45868 |
| SSH Server | Ubuntu-Server02 |
| Server IPv4 Address | 192.168.50.20/24 |
| SSH Service Port | 22 |
| SSH Protocol Version | 2.0 |
| Advertised SSH Implementation | OpenSSH 9.6p1 |
| Advertised Ubuntu Package Revision | 3ubuntu13.19 |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |
| Host-Level Evidence | Linux systemd journal |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

---

## Capture Details

| Attribute | Value |
|---|---|
| Exercise Classification | Foundational Packet Analysis |
| Historical Capture Filename | 05-ssh-encrypted-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_05_SSH_Encrypted_Server01_Server02.pcap |
| Packets Captured | 20 |
| Documented Capture Duration | 0.220 seconds |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Application Protocol | SSH |
| TCP Packets Involving Port 22 | 20 |
| TCP Connection Establishment | Observed |
| SSH Protocol Identification | Observed |
| SSH Key Exchange | Observed |
| Encrypted SSH Communication | Observed |
| Complete TCP Connection Termination | Not established by the available documentation |

A fresh SSH connection was generated from Server01 to Server02.

The saved Linux packet capture was analyzed in Wireshark for detailed inspection of TCP connection behavior and SSH protocol communication.

The original Foundation documentation identifies both the historical and standardized capture filenames.

The exact capture duration of 0.220442 seconds recorded in the earlier Markdown and binary equivalence between the two capture filenames remain subject to raw PCAP verification.

---

## Packet Analysis

### Documented SSH Connection Progression

The original Foundation documentation confirms the following protocol progression:

| Stage | Observed Behavior |
|---|---|
| TCP Connection Establishment | SYN, SYN/ACK, and ACK |
| SSH Protocol Identification | Client and server identification strings |
| Algorithm Negotiation | SSH Key Exchange Init messages |
| Key Exchange | Diffie-Hellman key exchange |
| Encryption Transition | NEWKEYS messages |
| Encrypted Communication | Bidirectional encrypted SSH traffic |
| Host-Level Authentication | Successful public-key authentication recorded in the Linux journal |
| Session Establishment | Session-opening event recorded in the Linux journal |

The packet capture establishes the observed TCP and SSH protocol progression.

The Linux journal provides complementary evidence of successful user authentication and session establishment.

The complete 20-packet conversation recorded in the earlier Markdown is preserved in the Evidence Scope and Verification section.

### TCP Segment and SSH Message Boundaries

TCP provides a reliable byte stream rather than preserving application-layer message boundaries.

A TCP segment can contain multiple SSH protocol messages, and an SSH message can span multiple TCP segments.

The TCP PSH flag does not independently identify the beginning or end of an SSH message.

Application-layer message boundaries must be interpreted using the SSH protocol structure and, when necessary, TCP stream reassembly.

Locally captured TCP segments may also reflect network interface offloading, receive aggregation, or virtualization behavior rather than individual physical on-wire Ethernet frames.

---

## TCP Connection Establishment

The original Foundation documentation explicitly confirms the TCP three-way handshake at the beginning of the capture.

| Packet | TCP Flags | Direction |
|---|---|---|
| 1 | SYN | 192.168.50.10:45868 to 192.168.50.20:22 |
| 2 | SYN, ACK | 192.168.50.20:22 to 192.168.50.10:45868 |
| 3 | ACK | 192.168.50.10:45868 to 192.168.50.20:22 |

Server01 initiates the connection using temporary client TCP port 45868 and destination TCP port 22.

Server02 responds with SYN/ACK, and Server01 completes the handshake with an ACK.

The completed handshake demonstrates successful TCP connection establishment between the observed endpoints.

However, successful TCP connection establishment does not independently confirm:

- Successful SSH protocol identification.
- Compatible cryptographic algorithm negotiation.
- Successful SSH key exchange.
- Successful server identity verification.
- Successful user authentication.
- Successful session establishment.

These are separate stages of SSH communication that require additional evidence.

---

## SSH Protocol Identification

The original Foundation documentation records the SSH identification strings exchanged by the client and server.

### Client Identification

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

### Server Identification

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

Both endpoints advertise SSH protocol version 2.0 and the same OpenSSH implementation and Ubuntu package revision.

| Attribute | Advertised Value |
|---|---|
| SSH Protocol Version | 2.0 |
| SSH Implementation | OpenSSH |
| OpenSSH Version | 9.6p1 |
| Ubuntu Package Revision | 3ubuntu13.19 |

These identification strings are exchanged before the initial negotiated encryption keys become active and are visible in plaintext within the capture.

### Identification Message Length

The displayed identification string contains 41 ASCII bytes.

Including the terminating carriage return and line feed produces an expected identification message length of 43 bytes.

| Component | Length |
|---|---:|
| Identification String | 41 bytes |
| Carriage Return | 1 byte |
| Line Feed | 1 byte |
| Total Expected Length | 43 bytes |

The earlier Markdown records 43-byte TCP payloads for both identification messages in packets 4 and 6.

These measurements are mathematically consistent with the expected identification message length.

However, an SSH identification message is not necessarily contained within exactly one TCP segment.

The exact packet numbers, TCP payload lengths, and message boundaries remain subject to raw PCAP verification.

### Advertised Software and Security Status

SSH identification strings describe the software versions advertised by the endpoints.

They do not independently establish:

- The complete installed software configuration.
- Whether all applicable security updates have been installed.
- Whether the advertised version accurately represents the underlying implementation.
- Whether the SSH service is securely configured.
- Whether the implementation contains exploitable vulnerabilities.

Additional host-level package and configuration inspection is required to assess these characteristics.

---

## SSH Cryptographic Algorithm Negotiation

The original Foundation documentation confirms that SSH Key Exchange Init messages and Diffie-Hellman key exchange were observed.

SSH uses key exchange initialization messages to exchange supported cryptographic algorithm lists.

These lists include:

- Key exchange algorithms.
- Server host key algorithms.
- Client-to-server encryption algorithms.
- Server-to-client encryption algorithms.
- Client-to-server message authentication algorithms.
- Server-to-client message authentication algorithms.
- Client-to-server compression algorithms.
- Server-to-client compression algorithms.

The initial algorithm proposals are visible because they are exchanged before the initial negotiated encryption keys become active.

### Algorithm Selection Methodology

SSH selects compatible algorithms according to the protocol's negotiation rules.

For the relevant algorithm categories, selection generally follows the client's ordered preferences and the algorithms also supported by the server.

The presence of an algorithm in an endpoint's proposal does not independently establish that the algorithm was selected.

Determining the negotiated algorithms requires correlation of the client and server proposals and the applicable negotiation rules.

The original Foundation documentation confirms the observed encryption algorithm:

```text
chacha20-poly1305@openssh.com
```

The exact hybrid key exchange algorithm, server host key algorithm, direction-specific encryption selections, and compression selections recorded in the earlier Markdown are preserved in the Evidence Scope and Verification section.

Reproducing those supplementary selections requires inspection of the original client and server KEXINIT messages.

---

## SSH Key Exchange Analysis

SSH key exchange establishes shared cryptographic material from which the endpoints derive keys used to protect subsequent communication.

The original Foundation documentation identifies Diffie-Hellman key exchange during the observed SSH connection.

The earlier Markdown additionally records the following exact hybrid key exchange algorithm:

```text
sntrup761x25519-sha512@openssh.com
```

This exact selection remains subject to raw PCAP verification.

### Hybrid Post-Quantum Key Exchange

The previously recorded algorithm combines:

- Streamlined NTRU Prime using sntrup761.
- X25519 elliptic-curve Diffie-Hellman.
- SHA-512 as part of the key exchange construction.

This hybrid approach combines a post-quantum key encapsulation mechanism with a conventional elliptic-curve Diffie-Hellman mechanism.

Hybrid key exchange is designed to provide protection against different classes of cryptographic threats by combining complementary mechanisms.

The exact security properties depend on the protocol construction, implementation, and underlying cryptographic assumptions.

The negotiated shared secret and resulting session encryption keys are not transmitted directly in plaintext.

This explanation provides technical context for the previously recorded algorithm and does not establish that the exact hybrid algorithm was independently verified during the current documentation review.

### Key Exchange Message Numbers

The earlier Markdown records SSH key exchange messages using message numbers 30 and 31.

SSH message numbers within the key exchange-specific range of 30 through 49 can have different meanings depending on the negotiated key exchange algorithm.

The exact message structures must therefore be interpreted in the context of the selected algorithm.

The previously recorded message numbers and packet associations remain subject to raw PCAP verification.

---

## SSH Server Host Authentication

Server host authentication allows the SSH client to verify the identity of the server during key exchange.

The earlier Markdown identifies the following negotiated server host key algorithm:

```text
ssh-ed25519
```

Ed25519 is a digital signature algorithm that can be used for SSH server host authentication.

The server uses its host private key to produce a signature associated with the key exchange.

The client can verify the signature using the corresponding server public host key.

However, verifying a signature and establishing that the public host key belongs to the intended trusted server are related but distinct requirements.

Observing a server public host key in a packet capture does not independently establish that the client verified the key against a trusted identity.

The exact Ed25519 server host key selection remains subject to raw PCAP verification.

### Server Host Authentication Versus User Authentication

| SSH Mechanism | Purpose |
|---|---|
| Key Exchange | Establish shared cryptographic material |
| Server Host Authentication | Support verification of the server's identity |
| Encryption | Protect subsequent SSH communication |
| User Authentication | Verify the user requesting access |

The server host key and the user's authentication key serve different purposes.

The documented Linux journal confirms successful public-key user authentication for labadmin.

It does not identify the algorithm used by the user's authentication key.

The previously recorded Ed25519 server host key algorithm must not be interpreted as proof that the user's authentication key also used Ed25519.

Successful negotiation of modern cryptographic algorithms does not independently establish secure private-key storage, correct authorization policy, trusted server identity verification, or complete implementation security.

---

## SSH Authenticated Encryption

The original Foundation documentation explicitly identifies the observed encryption algorithm:

```text
chacha20-poly1305@openssh.com
```

ChaCha20-Poly1305 is an authenticated encryption construction that provides confidentiality and cryptographic message integrity protection.

| Component | Purpose |
|---|---|
| ChaCha20 | Provides encryption |
| Poly1305 | Provides message authentication and integrity protection |

A separate negotiated MAC algorithm is not used to protect SSH traffic encrypted using this authenticated encryption construction.

The original documentation confirms encrypted SSH traffic flowing in both directions.

The earlier Markdown records ChaCha20-Poly1305 as the selected encryption algorithm in both communication directions.

The exact direction-specific selections remain subject to raw PCAP verification.

Observing the negotiated encryption algorithm does not independently establish the correctness of every cryptographic operation or server trust-verification procedure.

---

## SSH NEWKEYS Transition

The original Foundation documentation confirms that NEWKEYS messages were observed during the SSH connection.

SSH uses NEWKEYS messages to indicate the transition to the newly negotiated cryptographic keys.

Each endpoint begins using its new outbound keys after sending its NEWKEYS message.

Each endpoint begins using its new inbound keys after receiving the peer's NEWKEYS message.

The transition therefore occurs independently in each communication direction.

| Event | General Interpretation |
|---|---|
| Server Sends NEWKEYS | Subsequent server-to-client SSH messages use the new outbound keys |
| Client Receives Server NEWKEYS | Client activates the corresponding new inbound keys |
| Client Sends NEWKEYS | Subsequent client-to-server SSH messages use the new outbound keys |
| Server Receives Client NEWKEYS | Server activates the corresponding new inbound keys |

During the initial SSH key exchange, the NEWKEYS message itself is sent using the previously active protection state.

Subsequent messages in that direction use the newly negotiated protection.

The earlier Markdown records the server NEWKEYS transition in packet 12 and the client NEWKEYS transition in packet 14.

The exact packet associations and SSH message component lengths remain subject to raw PCAP verification.

### Multiple SSH Messages Within TCP Segments

A single captured TCP segment may contain multiple SSH protocol messages.

For example, a segment may contain the final key exchange reply, a NEWKEYS message, and subsequent encrypted SSH data.

The presence of these components within one TCP segment does not contradict the independent activation of encryption in each direction.

The transition is determined by the SSH protocol message sequence rather than by TCP segment boundaries.

The previously recorded component lengths for packets 12 and 14 are preserved in the Evidence Scope and Verification section.

---

## Encrypted SSH Communication

The original Foundation documentation confirms encrypted SSH traffic flowing in both directions:

```text
Server01 -> Server02

Server02 -> Server01
```

After the initial key exchange and activation of the negotiated encryption keys, subsequent SSH message contents are protected.

The original documentation explicitly states that the command entered during the SSH session and its output were not visible in plaintext within the packet capture.

The specific command and its output are not identified in the available source documentation.

### Visible Versus Protected Information

| Information | Visibility in a Normal Passive Capture |
|---|---|
| Source IPv4 Address | Visible |
| Destination IPv4 Address | Visible |
| TCP Source Port | Visible |
| TCP Destination Port | Visible |
| TCP Flags | Visible |
| Captured Packet Lengths | Visible |
| Packet Timing | Visible |
| Initial SSH Identification Strings | Visible |
| Initial Cryptographic Algorithm Proposals | Generally visible |
| Initial Key Exchange Messages | Generally visible |
| Initial Server Public Host Key | Generally visible |
| Resulting Session Encryption Keys | Not directly transmitted in plaintext |
| User Authentication Message Contents | Protected |
| Remote Commands | Protected |
| Remote Command Output | Protected |
| Subsequent SSH Application Data | Protected |

SSH encryption protects protocol and application message contents but does not conceal all network and transport-layer metadata.

Packet timing, traffic direction, endpoint addresses, and captured lengths remain useful for network troubleshooting.

Encrypted SSH communication alone does not establish whether user authentication succeeded or failed.

Host-level authentication logs and client-side diagnostics provide complementary evidence.

---

## Wireshark and Linux Authentication Log Correlation

The original Foundation documentation explicitly records correlation between the SSH packet capture and Server02's Linux journal.

### Packet Capture Evidence

Wireshark showed the initial SSH connection:

```text
Sep 9, 2026 14:57:17

192.168.50.10:45868
        |
        v
192.168.50.20:22
```

The observed connection originated from Server01 and was directed toward the SSH service on Server02.

### Linux Authentication Evidence

Server02's Linux journal subsequently recorded:

```text
Sep 09 14:57:18
Accepted publickey for labadmin from 192.168.50.10 port 45868 ssh2
```

This entry confirms successful public-key authentication for the labadmin account.

### Linux Session-Opening Evidence

The journal also recorded:

```text
Sep 09 14:57:18
session opened for user labadmin(uid=1000)
```

This entry confirms a session-opening event for the authenticated user.

### Correlation Fields

| Correlation Field | Packet Capture Evidence | Linux Journal Evidence |
|---|---|---|
| Client IPv4 Address | 192.168.50.10 | 192.168.50.10 |
| Client TCP Port | 45868 | 45868 |
| Server IPv4 Address | 192.168.50.20 | Established by Server02 context |
| SSH Service Port | 22 | Established by connection context |
| Protocol | SSH over TCP | SSH authentication event |
| Initial Connection Timestamp | 14:57:17 | Not reproduced in the authentication entry |
| Authentication Timestamp | Not independently established | 14:57:18 |
| Username | Not visible in plaintext | labadmin |
| Authentication Method | Not visible in plaintext | Public key |
| Authentication Outcome | Not independently established | Accepted |
| Session Opening | Not independently established | Recorded |

The directly matching client IPv4 address and temporary client TCP port connect the packet capture to the Linux authentication event.

The SSH protocol context, destination endpoint, and nearby timestamps provide additional supporting information.

The destination IPv4 address and destination TCP port are established by the packet capture and Server02 context rather than being explicitly reproduced in the quoted authentication log.

### Authentication and Session Interpretation

The combined evidence establishes:

- Successful TCP connection establishment.
- SSH protocol negotiation and key exchange.
- Bidirectional encrypted SSH communication.
- Successful public-key user authentication.
- A corresponding Linux session-opening event.

The packet capture alone does not establish the successful authentication outcome because the authentication messages are protected by SSH encryption.

The Linux journal provides the necessary complementary host-level evidence.

Although the original documentation confirms that a command was entered during the SSH session, the available evidence does not identify:

- The specific command.
- The command output.
- Whether the session was interactive.
- The complete authenticated session duration.
- The complete connection termination behavior.

### Timestamp Precision

The original documentation records the initial connection at 14:57:17 and the authentication and session-opening events at 14:57:18.

The displayed timestamps have whole-second precision.

They support the documented temporal relationship but do not establish an exact one-second authentication duration.

The overall packet capture duration of approximately 0.220 seconds also does not establish the complete SSH login duration.

The capture duration, authentication event timestamps, and complete session duration represent different measurements.

---

## SSH Versus Unencrypted HTTP

The unencrypted HTTP communication analyzed in FND-001 provides a useful comparison with the encrypted SSH communication analyzed in this exercise.

| Attribute | HTTP — FND-001 | SSH — FND-005 |
|---|---|---|
| Transport Protocol | TCP | TCP |
| Destination Port | 80 | 22 |
| TCP Three-Way Handshake | Visible | Visible |
| Source and Destination Addresses | Visible | Visible |
| TCP Ports and Flags | Visible | Visible |
| Packet Timing and Lengths | Visible | Visible |
| Initial Application Protocol Identification | Visible | Visible |
| Application Message Contents | Plaintext | Protected after key exchange |
| HTTP Request or SSH Command Contents | Visible in HTTP | Protected in SSH |
| HTTP Response or SSH Command Output | Visible in HTTP | Protected in SSH |
| User Authentication Contents | Depends on HTTP application behavior | Protected after key exchange |

The comparison applies specifically to the unencrypted HTTP capture documented in FND-001.

It does not imply that HTTPS or all web application communication exposes application contents in plaintext.

The comparison demonstrates how encryption affects application-layer visibility while preserving useful network and transport-layer diagnostic information.

---

## TCP Checksum Analysis

TCP checksums provide an error-detection mechanism for TCP segments.

For TCP communication over IPv4, checksum calculation includes:

- IPv4 pseudo-header.
- TCP header.
- TCP payload.

A valid TCP checksum indicates that no error was detected by the checksum calculation.

It does not provide cryptographic authentication or guarantee detection of every possible transmission error.

The earlier Markdown records supplementary independent TCP checksum calculations for all 20 captured packets.

The historical results indicate:

- Ten valid TCP checksums.
- Ten recorded TCP checksum discrepancies.
- Nine discrepancies in the server-to-client direction.
- One discrepancy in the client-to-server direction.

The exact checksum values and historical validation results are preserved in the Evidence Scope and Verification section.

These calculations have not been independently reproduced during the current documentation review.

### Possible Checksum Offloading and Virtualization Effects

Locally captured packets may contain incomplete or intermediate checksum values when observed before checksum processing has been finalized.

Network interface offloading and virtualization-related processing can affect how packets appear at a capture point.

The previously recorded checksum discrepancy pattern is consistent with possible offloading or virtualization-related capture behavior.

However, the available documentation does not establish the exact cause of the discrepancies.

Determining the cause requires additional evidence concerning:

- Capture location.
- Traffic direction.
- Network interface configuration.
- Offloading features.
- Virtualization behavior.
- Actual transmitted packet contents.

The original documentation confirms successful TCP connection establishment, SSH negotiation, key exchange, and encrypted communication.

The documented Linux journal also confirms successful public-key authentication and a session-opening event.

The historical checksum discrepancies should therefore not independently be classified as evidence of actual packet corruption or SSH communication failure.

### TCP Checksum Versus SSH Cryptographic Integrity

| Mechanism | Purpose |
|---|---|
| TCP Checksum | Detect certain transmission errors |
| SSH Authenticated Encryption | Provide cryptographic confidentiality and message integrity protection |

A valid TCP checksum does not establish cryptographic authenticity.

A checksum discrepancy recorded at a local capture point does not independently establish that SSH cryptographic integrity verification failed.

These mechanisms operate at different protocol layers and provide different security properties.

### Complementary Offloading Diagnostics

Interface offloading features can be investigated using:

```bash
sudo ethtool -k enp0s8
```

This command is a supplementary diagnostic reference and was not performed as part of the original foundational exercise.

Current interface settings can provide additional diagnostic context but do not independently establish the historical processing behavior of every captured packet.

---

## Wireshark Display Filters

The original Foundation documentation identifies the following useful display filters for examining the SSH conversation:

| Display Filter | Purpose |
|---|---|
| `tcp.port == 22` | Display TCP traffic involving the SSH service port |
| `ssh` | Display packets decoded as SSH |
| `ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display IPv4 traffic involving both lab servers |

The SSH display filter identifies packets decoded as SSH.

The TCP port filter can also display connection establishment and acknowledgment packets that do not contain SSH payloads.

These filters are documented reference filters. The available source does not independently establish that every listed filter was executed during the exercise.

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display initial SSH-related TCP SYN packets |
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display SSH-related TCP SYN/ACK packets |
| `tcp.port == 22 && tcp.flags.reset == 1` | Display TCP resets involving port 22 |
| `tcp.port == 22 && tcp.flags.fin == 1` | Display TCP FIN packets involving port 22 |
| `tcp.port == 22 && tcp.len > 0` | Display TCP segments involving port 22 that contain payload data |
| `tcp.port == 45868 && tcp.port == 22` | Display TCP traffic involving both recorded port numbers |
| `tcp.port == 22 && tcp.analysis.retransmission` | Display packets identified by Wireshark as TCP retransmissions involving port 22 |

The TCP port combination filter identifies traffic involving both recorded port numbers.

It does not independently restrict the results to the two lab IP addresses or uniquely identify a connection in a larger capture where port numbers may be reused.

The `tcp.analysis.retransmission` field is generated by Wireshark's TCP analysis and is not an actual TCP header flag.

These additional filters provide supplementary diagnostic references for investigating SSH connectivity and TCP connection behavior.

They are not presented as additional filters confirmed to have been executed during the original foundational exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The original documented packet analysis demonstrated:

- Successful TCP three-way handshake.
- SSH communication over TCP port 22.
- Client and server SSH protocol identification.
- SSH Key Exchange Init messages.
- Diffie-Hellman key exchange.
- Negotiation of ChaCha20-Poly1305 encryption.
- Transition to encrypted communication through NEWKEYS messages.
- Encrypted SSH traffic flowing in both directions.
- Visibility of network and transport-layer metadata despite application encryption.
- Protection of remote command contents and output.
- The distinction between TCP connectivity, SSH negotiation, and user authentication.

The documented Linux journal additionally established:

- Successful public-key authentication for labadmin.
- A corresponding session-opening event.
- Correlation between network packet evidence and Linux authentication logs using matching client IP addresses, client TCP ports, protocol context, and nearby timestamps.

The combined packet and host-level evidence provides a known-good reference for successful SSH connectivity and authentication.

Additional cryptographic selections, exact packet measurements, and historical checksum validation results from the earlier Markdown are preserved separately pending raw evidence verification.

---

## Evidence Scope and Verification

The original Wireshark Foundation documentation supports the capture inventory, communication endpoints, TCP connection establishment, SSH identification strings, key exchange progression, ChaCha20-Poly1305 encryption, NEWKEYS messages, bidirectional encrypted communication, successful public-key authentication, and Linux session-opening evidence.

Additional packet-level observations recorded in the earlier Markdown are retained below.

These observations require verification against the original raw PCAP before being presented as independently confirmed packet-level findings.

### Previously Recorded Complete SSH Conversation

| Packet | Relative Time (ms) | Source | Destination | TCP Flags | TCP Payload Length | Observed Behavior |
|---|---:|---|---|---|---:|---|
| 1 | 0.000 | Server01 | Server02 | SYN | 0 bytes | TCP connection initiation |
| 2 | 0.044 | Server02 | Server01 | SYN, ACK | 0 bytes | TCP connection response |
| 3 | 0.312 | Server01 | Server02 | ACK | 0 bytes | TCP handshake completion |
| 4 | 0.556 | Server01 | Server02 | PSH, ACK | 43 bytes | Client SSH identification |
| 5 | 0.581 | Server02 | Server01 | ACK | 0 bytes | TCP acknowledgment |
| 6 | 11.489 | Server02 | Server01 | PSH, ACK | 43 bytes | Server SSH identification |
| 7 | 11.778 | Server01 | Server02 | ACK | 0 bytes | TCP acknowledgment |
| 8 | 12.125 | Server01 | Server02 | PSH, ACK | 1536 bytes | Client SSH key exchange initialization |
| 9 | 12.753 | Server02 | Server01 | PSH, ACK | 1120 bytes | Server SSH key exchange initialization |
| 10 | 54.361 | Server01 | Server02 | ACK | 0 bytes | TCP acknowledgment |
| 11 | 110.453 | Server01 | Server02 | PSH, ACK | 1208 bytes | Client key exchange message |
| 12 | 125.828 | Server02 | Server01 | PSH, ACK | 1532 bytes | Server key exchange reply, NEWKEYS, and encrypted data |
| 13 | 126.160 | Server01 | Server02 | ACK | 0 bytes | TCP acknowledgment |
| 14 | 159.660 | Server01 | Server02 | PSH, ACK | 84 bytes | Client NEWKEYS and encrypted data |
| 15 | 218.908 | Server02 | Server01 | ACK | 0 bytes | TCP acknowledgment |
| 16 | 219.204 | Server01 | Server02 | PSH, ACK | 44 bytes | Encrypted SSH data |
| 17 | 219.218 | Server02 | Server01 | ACK | 0 bytes | TCP acknowledgment |
| 18 | 219.281 | Server02 | Server01 | PSH, ACK | 44 bytes | Encrypted SSH data |
| 19 | 219.582 | Server01 | Server02 | PSH, ACK | 68 bytes | Encrypted SSH data |
| 20 | 220.442 | Server02 | Server01 | PSH, ACK | 256 bytes | Encrypted SSH data |

Relative timestamps are measured from the first captured packet.

The TCP payload lengths describe the previously recorded TCP segments rather than the size of individual SSH messages.

The original documentation confirms the overall protocol progression and total packet count.

The exact packet timestamps, individual TCP flags, payload lengths, and SSH message associations remain subject to raw PCAP verification.

### Previously Recorded Cryptographic Algorithm Selections

The earlier Markdown records supplementary analysis of the client and server SSH algorithm proposals.

| Cryptographic Function | Previously Recorded Selection |
|---|---|
| Key Exchange Algorithm | sntrup761x25519-sha512@openssh.com |
| Server Host Key Algorithm | ssh-ed25519 |
| Client-to-Server Encryption | chacha20-poly1305@openssh.com |
| Server-to-Client Encryption | chacha20-poly1305@openssh.com |
| Client-to-Server Compression | none |
| Server-to-Client Compression | none |

The original Foundation documentation explicitly supports Diffie-Hellman key exchange and the observed ChaCha20-Poly1305 encryption algorithm.

The exact hybrid key exchange selection, Ed25519 server host key selection, direction-specific encryption selections, and compression selections remain subject to raw PCAP verification.

Reproducing the complete negotiation requires inspection of the actual client and server KEXINIT algorithm lists.

### Previously Recorded SSH Message Numbers

| Packet | Direction | Recorded SSH Message |
|---|---|---|
| 8 | Client to Server | SSH_MSG_KEXINIT (20) |
| 9 | Server to Client | SSH_MSG_KEXINIT (20) |
| 11 | Client to Server | Key Exchange Message (30) |
| 12 | Server to Client | Key Exchange Reply (31), NEWKEYS (21), and encrypted data |
| 14 | Client to Server | NEWKEYS (21) and encrypted data |

The original documentation confirms Key Exchange Init, Diffie-Hellman key exchange, and NEWKEYS messages.

The exact packet associations and algorithm-specific key exchange message interpretations remain subject to raw PCAP verification.

### Previously Recorded SSH Message Component Lengths

The earlier Markdown records multiple SSH protocol components within packets 12 and 14.

| Component | Packet 12 | Packet 14 |
|---|---:|---:|
| Key Exchange Reply | 1232 bytes | Not present |
| NEWKEYS Message | 16 bytes | 16 bytes |
| Subsequent Encrypted Data | 284 bytes | 68 bytes |
| Total TCP Payload | 1532 bytes | 84 bytes |

The component lengths are mathematically consistent with the previously recorded total TCP payload lengths.

```text
Packet 12:

1232 + 16 + 284 = 1532 bytes
```

```text
Packet 14:

16 + 68 = 84 bytes
```

These calculations verify the internal consistency of the recorded measurements.

They do not independently verify the underlying packet contents or exact SSH message boundaries.

### Previously Recorded TCP Payload Lengths and MTU Considerations

The earlier Markdown records the following TCP payload lengths:

| Packet | Recorded TCP Payload Length |
|---|---:|
| 8 | 1536 bytes |
| 12 | 1532 bytes |

These values exceed the conventional 1460-byte TCP maximum segment size associated with a 1500-byte IPv4 MTU and minimum IPv4 and TCP header lengths.

```text
1500-byte MTU
- 20-byte IPv4 header
- 20-byte TCP header
= 1460-byte TCP payload
```

Actual TCP payload limits can be affected by header options, negotiated MSS values, path MTU, and interface configuration.

Possible explanations for larger locally captured TCP payloads include:

- Transmit segmentation offloading.
- Receive-side packet aggregation.
- Virtualization-related packet processing.
- A different configured MTU.

The recorded payload lengths alone do not establish that oversized physical Ethernet frames were transmitted.

The original documentation does not establish the actual cause of the previously recorded larger payload lengths.

The exact measurements and their interpretation remain subject to raw PCAP and supporting interface evidence verification.

### Previously Recorded Protocol Event Timing

| Event | Relative Timestamp |
|---|---:|
| Initial TCP SYN | 0.000 ms |
| TCP Handshake Completion | 0.312 ms |
| Client SSH Identification | 0.556 ms |
| Server SSH Identification | 11.489 ms |
| Client KEXINIT | 12.125 ms |
| Server KEXINIT | 12.753 ms |
| Client Key Exchange Message | 110.453 ms |
| Server Key Exchange Reply and NEWKEYS | 125.828 ms |
| Client NEWKEYS | 159.660 ms |
| Final Captured Packet | 220.442 ms |

The previously recorded exact capture duration is:

```text
0.220442 seconds = 220.442 milliseconds
```

Rounded to three decimal places in seconds, this equals the original Foundation inventory duration of 0.220 seconds.

The conversion is mathematically correct.

The exact timestamps and additional decimal precision remain subject to raw PCAP verification.

These timestamps describe the previously recorded packet sequence at the capture point.

They do not represent the complete SSH login duration, authenticated session duration, or execution time of commands within the SSH session.

### Previously Recorded TCP Checksum Validation

The earlier Markdown states that supplementary verification of the original PCAP included independent recalculation of TCP checksums using the IPv4 pseudo-header, TCP header, and TCP payload.

| Packet | Direction | Recorded TCP Checksum | Historical Validation Result |
|---|---|---|---|
| 1 | Client to Server | 0x2bd9 | Valid |
| 2 | Server to Client | 0xe59d | Does not validate |
| 3 | Client to Server | 0x9881 | Valid |
| 4 | Client to Server | 0x3af1 | Valid |
| 5 | Server to Client | 0xe595 | Does not validate |
| 6 | Server to Client | 0xe5c0 | Does not validate |
| 7 | Client to Server | 0x9814 | Valid |
| 8 | Client to Server | 0xeb95 | Does not validate |
| 9 | Server to Client | 0xe9f5 | Does not validate |
| 10 | Client to Server | 0x8d7a | Valid |
| 11 | Client to Server | 0x3911 | Valid |
| 12 | Server to Client | 0xeb91 | Does not validate |
| 13 | Client to Server | 0x8218 | Valid |
| 14 | Client to Server | 0x6148 | Valid |
| 15 | Server to Client | 0xe595 | Does not validate |
| 16 | Client to Server | 0xba24 | Valid |
| 17 | Server to Client | 0xe595 | Does not validate |
| 18 | Server to Client | 0xe5c1 | Does not validate |
| 19 | Client to Server | 0x61e2 | Valid |
| 20 | Server to Client | 0xe695 | Does not validate |

### Historical Checksum Validation Summary

| Traffic Direction | Packets | Valid Checksums | Checksum Discrepancies |
|---|---:|---:|---:|
| Client to Server | 11 | 10 | 1 |
| Server to Client | 9 | 0 | 9 |
| Total | 20 | 10 | 10 |

The summary counts are internally consistent with the previously recorded checksum validation table.

The historical results indicate that all nine server-to-client packets and one client-to-server packet contained recorded checksum values that did not validate against their captured segments.

This pattern is consistent with possible checksum offloading or virtualization-related capture behavior.

However, neither the historical checksum calculations nor the proposed offloading explanation has been independently reproduced during the current documentation review.

The raw PCAP is required to reproduce the checksum calculations.

Additional corroborating interface and capture-point evidence would be required to establish the cause of any confirmed discrepancies.

### Previously Recorded TCP Connection Termination

The earlier Markdown states that the capture ends during encrypted SSH communication and that no TCP FIN or RST flags were observed.

The original Foundation documentation confirms encrypted SSH communication but does not explicitly establish the absence of FIN and RST flags.

The previously recorded final packet behavior and absence of connection termination flags remain subject to raw PCAP verification.

The available documentation does not establish the complete TCP connection termination behavior.

### Evidence Limitations

The documented packet capture and Linux journal establish successful SSH connectivity, protocol negotiation, encrypted communication, public-key authentication, and a corresponding session-opening event.

They do not independently establish:

- Exact packet-level measurements beyond the documented source observations.
- Exact hybrid key exchange algorithm selection.
- Exact server host key algorithm selection.
- The algorithm used by the user's authentication key.
- Direction-specific encryption and compression selections.
- Complete verification of the server's trusted identity.
- Secure private-key storage.
- Complete SSH implementation security.
- Correctness of every cryptographic operation.
- Exact SSH authentication duration.
- Complete authenticated session duration.
- Specific remote commands or their output.
- Complete connection termination behavior.
- Sustained SSH service availability.
- Confirmed network interface offloading.
- Reproduced TCP checksum validation.
- Binary equivalence between historical and standardized capture filenames.

A packet capture establishes network behavior observed at its capture location.

Host-level authentication logs, client-side diagnostics, service configuration, and additional evidence should be correlated when investigating broader infrastructure or security issues.

---

## Troubleshooting Relevance

SSH packet analysis is useful when investigating:

- TCP connection timeouts.
- TCP connection refusals.
- Missing SSH identification messages.
- SSH cryptographic negotiation failures.
- SSH key exchange failures.
- Server host key verification failures.
- User authentication failures.
- Unexpected connection termination.
- Differences between network connectivity and application authentication.
- Apparent checksum discrepancies in locally captured traffic.

Different observed behaviors provide different troubleshooting evidence.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN without corresponding SYN/ACK or RST | Investigate reachability, routing, filtering, or service availability |
| SYN followed by RST/ACK | Investigate connection refusal, listener state, or active rejection |
| Successful TCP handshake without SSH identification | Investigate SSH service behavior and application-layer communication |
| SSH identification followed by negotiation failure | Investigate algorithm compatibility or protocol configuration |
| Client reports host key verification failure | Investigate trusted host key records and server identity |
| Encrypted SSH communication with failed authentication logs | Investigate credentials, public-key configuration, permissions, and authentication policy |
| Encrypted SSH communication with accepted authentication and session-opening logs | Evidence of successful authentication and session establishment |
| Checksum discrepancies with successful protocol progression | Investigate capture location and possible offloading before concluding packet corruption |

These observations guide troubleshooting but do not independently establish the underlying root cause.

### Complementary Linux Diagnostics

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify interface addressing |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |
| `ping -c 4 192.168.50.20` | Test ICMP reachability from Server01 |
| `nc -zv -w 3 192.168.50.20 22` | Test TCP connectivity to the SSH service |
| `sudo ss -lntp` | Inspect listening TCP sockets on Server02 |
| `systemctl status ssh` | Inspect SSH service status on Server02 |
| `systemctl status ssh.socket` | Inspect SSH socket activation status when applicable |
| `ssh -v labadmin@192.168.50.20` | Inspect client-side SSH connection and authentication diagnostics |
| `sudo journalctl -u ssh --no-pager` | Inspect SSH service journal entries on Server02 |
| `sudo ufw status verbose` | Inspect firewall status and policy |
| `ls -ld ~/.ssh` | Inspect SSH directory ownership and permissions when executed as the relevant user |
| `ls -l ~/.ssh/authorized_keys` | Inspect the relevant user's authorized public-key file on the SSH server |
| `sudo ethtool -k enp0s8` | Inspect supported and configured interface offloading features |

These commands provide complementary host-level evidence for SSH troubleshooting.

The original Foundation documentation confirms that Server02's Linux journal was examined.

However, the exact journal inspection command used during the original exercise is not established by the available source.

The command table is a supplementary diagnostic reference and does not represent additional actions claimed to have been performed during this foundational capture.

---

## Skills Demonstrated

- Wireshark packet inspection and display filtering.
- TCP connection establishment analysis.
- TCP flag and connection-state interpretation.
- SSH protocol identification.
- SSH cryptographic negotiation interpretation.
- Diffie-Hellman key exchange analysis.
- Authenticated encryption interpretation.
- SSH NEWKEYS transition analysis.
- Bidirectional encrypted traffic analysis.
- Differentiation between visible network metadata and protected application contents.
- Differentiation between server host authentication and user authentication.
- Linux systemd journal inspection.
- Public-key authentication log analysis.
- Network packet capture and host-level log correlation.
- Differentiation between TCP connectivity and successful SSH authentication.
- Network and application-layer troubleshooting.
- Evidence-based technical documentation.

---

## Key Troubleshooting Takeaway

Successful TCP connection establishment does not independently establish successful SSH authentication.

An SSH connection can progress through TCP establishment, protocol identification, key exchange, and encrypted communication before user authentication succeeds or fails.

Distinguish server host authentication from user authentication.

Distinguish cryptographic algorithm negotiation from complete security assurance.

Encrypted packet contents limit direct inspection of authentication messages, remote commands, and application output.

Network and transport-layer metadata remain useful for diagnosing connectivity and protocol progression.

Interpret TCP checksum discrepancies in the context of capture location, traffic direction, network interface behavior, and subsequent protocol communication.

Distinguish TCP error detection from SSH cryptographic integrity protection.

Correlate packet-level observations with client-side SSH diagnostics and server-side authentication logs before determining whether an SSH connection successfully authenticated or identifying the cause of a failure.

Matching source IP addresses, temporary source ports, protocol context, and nearby timestamps can connect network evidence with host-level authentication events.

Reconcile detailed packet-level observations against the original evidence before establishing definitive technical conclusions.

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**Technical Outcome:** Successful SSH connection establishment, protocol identification, key exchange, encrypted communication, public-key authentication, and Linux authentication log correlation analyzed and documented.

**Documentation Review:** Completed.

**Evidence Verification:** Original lab documentation reviewed. Exact packet timestamps, individual TCP flags and payload lengths, detailed cryptographic algorithm selections, SSH message component lengths, historical TCP checksum validation, TCP termination flags, and capture filename equivalence remain pending raw PCAP verification.

This exercise establishes a known-good SSH connectivity and authentication reference and is not classified as a guided or independent troubleshooting ticket.
