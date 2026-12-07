# FND-005 — SSH Encrypted Traffic

## Objective

Analyze a successful SSH connection between two Ubuntu Server virtual machines to understand:

- TCP connection establishment.
- SSH protocol identification.
- Cryptographic algorithm negotiation.
- SSH key exchange.
- Transition to encrypted communication.
- Encrypted application traffic.
- Network and transport metadata visibility.
- Linux authentication log correlation.

Establish a known-good reference for SSH connectivity, negotiation, and authentication troubleshooting.

This exercise is part of the completed Wireshark foundational packet analysis activities.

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
| Advertised SSH Protocol Version | 2.0 |
| Advertised SSH Implementation | OpenSSH 9.6p1 |
| Advertised Ubuntu Package Revision | 3ubuntu13.19 |
| Internal Network | labnet |
| Virtualization Platform | Oracle VirtualBox |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |
| Host-Level Evidence | Linux systemd journal |

Both virtual machines operate within the same private IPv4 subnet, 192.168.50.0/24.

The advertised SSH software identifiers represent historical observations from the captured communication.

---

## Capture Details

| Attribute | Documented Value |
|---|---|
| Historical Capture Filename | 05-ssh-encrypted-server01-server02.pcap |
| Standardized Portfolio Filename | Foundation_05_SSH_Encrypted_Server01_Server02.pcap |
| Packets Captured | 20 |
| Capture Duration | 0.220 seconds |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Application Protocol | SSH |
| TCP Packets Involving Port 22 | 20 |
| TCP Connection Establishment | Observed |
| SSH Protocol Identification | Observed |
| SSH Key Exchange | Observed |
| Encrypted SSH Communication | Observed |

A fresh SSH connection was generated from Server01 to Server02.

The original Foundation documentation confirms that the resulting capture was analyzed in Wireshark to examine TCP connection establishment, SSH negotiation, and encrypted communication.

Both server IPv4 addresses appeared in all twenty captured packets.

The exact capture command and capture interface are not established by the exercise-specific source documentation.

---

## Packet Analysis

### Documented SSH Communication Progression

| Stage | Observed Behavior |
|---|---|
| 1 | TCP SYN |
| 2 | TCP SYN/ACK |
| 3 | TCP ACK |
| 4 | SSH protocol identification |
| 5 | SSH Key Exchange Init |
| 6 | Key exchange identified in the original documentation as Diffie-Hellman |
| 7 | SSH New Keys |
| 8 | Encrypted SSH communication in both directions |

These stages represent the documented protocol progression rather than a complete packet-by-packet reconstruction of all twenty captured packets.

### Communication Flow

```text
Server01                         Server02
192.168.50.10:45868              192.168.50.20:22

    SYN -------------------------->
        <------------------ SYN, ACK
    ACK -------------------------->

    SSH Protocol Identification
        <------------------------->

    SSH Key Exchange Initialization
        <------------------------->

    SSH Key Exchange
        <------------------------->

    SSH NEWKEYS
        <------------------------->

    Encrypted SSH Communication
        <------------------------->
```

The diagram illustrates the documented communication stages without assigning unsupported packet numbers, timestamps, or individual message lengths.

---

## TCP Connection Establishment

The beginning of the capture demonstrates a successful TCP three-way handshake.

| Stage | TCP Flags | Source | Destination |
|---|---|---|---|
| 1 | SYN | 192.168.50.10:45868 | 192.168.50.20:22 |
| 2 | SYN, ACK | 192.168.50.20:22 | 192.168.50.10:45868 |
| 3 | ACK | 192.168.50.10:45868 | 192.168.50.20:22 |

Server01 initiated the connection using temporary TCP port 45868 and destination TCP port 22.

Server02 responded with SYN/ACK, and Server01 completed the handshake with an ACK.

The completed handshake establishes successful TCP connection establishment between the observed endpoints.

Successful TCP connectivity does not independently establish successful SSH negotiation, server identity verification, or user authentication.

---

## SSH Protocol Identification

The original Foundation capture inventory records the following SSH identification strings.

### Client Identification

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

### Server Identification

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

Both endpoints advertised the same SSH protocol version, OpenSSH implementation, and Ubuntu package revision.

### Identification String Interpretation

| Component | Meaning |
|---|---|
| SSH-2.0 | Advertised SSH protocol version |
| OpenSSH_9.6p1 | Advertised OpenSSH software version |
| Ubuntu-3ubuntu13.19 | Advertised Ubuntu package revision |

SSH identification strings are exchanged before encrypted SSH binary packet communication begins.

These strings are therefore visible in plaintext within the capture.

The advertised software identifiers do not independently establish the installed software's complete security patch status or vulnerability exposure.

---

## SSH Cryptographic Negotiation

Following TCP connection establishment and SSH protocol identification, Wireshark identified SSH Key Exchange Init messages.

SSH key exchange initialization allows the communicating endpoints to advertise supported cryptographic algorithms.

### Algorithm Negotiation Categories

| Category | Purpose |
|---|---|
| Key Exchange Algorithm | Establish shared cryptographic key material |
| Server Host Key Algorithm | Support server identity authentication |
| Encryption Algorithm | Protect communication confidentiality |
| Integrity Protection | Detect unauthorized modification of protected communication |
| Compression Algorithm | Determine whether supported compression will be used |

These categories describe standard SSH negotiation behavior.

The original Foundation documentation confirms that key exchange initialization and subsequent key exchange were observed.

It does not establish the complete negotiated algorithm suite for this capture.

---

## SSH Key Exchange

The original Foundation documentation identifies the observed key exchange as Diffie-Hellman.

SSH key exchange establishes shared cryptographic material that can be used to derive session protection keys.

### Distinct SSH Security Functions

| Function | Purpose |
|---|---|
| Key Exchange | Establish shared cryptographic material |
| Server Host Authentication | Verify the identity associated with the server host key |
| User Authentication | Verify the connecting user's identity |
| Session Encryption | Protect application communication |

These functions are related but serve different security purposes.

Successful key exchange does not independently establish that user authentication succeeded.

The exact negotiated key exchange algorithm identifier and server host key algorithm are not established by the original Foundation documentation.

---

## Negotiated Encryption

The original Foundation documentation explicitly identifies the following negotiated encryption algorithm:

```text
chacha20-poly1305@openssh.com
```

### Algorithm Interpretation

| Component | Purpose |
|---|---|
| ChaCha20 | Stream cipher used to protect communication confidentiality |
| Poly1305 | Message authentication mechanism used to protect integrity and authenticity |
| @openssh.com | Identifies the OpenSSH-specific algorithm construction |

The OpenSSH ChaCha20-Poly1305 construction provides authenticated encryption.

Authenticated encryption protects communication confidentiality while also providing integrity and authenticity protection for the encrypted messages.

The observed algorithm demonstrates that SSH protects application communication rather than transmitting ordinary session contents as plaintext.

The documented algorithm is retained without assigning additional unsupported cryptographic negotiation parameters.

---

## Transition to Encrypted Communication

The original Foundation documentation confirms that SSH New Keys messages were observed.

SSH uses NEWKEYS messages to transition communication to the newly established cryptographic protection.

### Directional Key Activation

In standard SSH operation:

- An endpoint sends NEWKEYS before using the newly negotiated protection for subsequent outbound messages.
- An endpoint activates the corresponding new inbound protection after receiving the peer's NEWKEYS message.

The transition occurs independently for each communication direction.

The original capture demonstrates progression from SSH identification and key exchange to encrypted SSH communication.

The exact packet numbers and individual message lengths associated with this transition are not established by the original source documentation.

---

## Encrypted SSH Communication

Wireshark identified encrypted SSH traffic flowing in both directions.

| Communication Direction | Documented Observation |
|---|---|
| Server01 to Server02 | Encrypted SSH traffic |
| Server02 to Server01 | Encrypted SSH traffic |

The original Foundation documentation confirms that the actual command entered during the SSH session and its output were not visible in plaintext within Wireshark.

This demonstrates the confidentiality protection provided by the negotiated SSH encryption.

### Information Visible During Packet Analysis

Network and transport metadata can remain observable even when SSH application contents are encrypted.

| Information | Visibility |
|---|---|
| Source and Destination IPv4 Addresses | Visible |
| TCP Source and Destination Ports | Visible |
| TCP Flags | Visible |
| Packet Timing | Visible |
| Captured Packet Lengths | Visible |
| Initial SSH Identification Strings | Visible |
| Initial SSH Negotiation Messages | Observable before encryption |
| Encrypted Remote Command Contents | Not visible as plaintext |
| Encrypted Command Output | Not visible as plaintext |

Encryption protects application contents but does not conceal all network and transport metadata.

### Comparison with Plaintext HTTP

| Characteristic | Plaintext HTTP — FND-001 | SSH — FND-005 |
|---|---|---|
| Transport Protocol | TCP | TCP |
| Observed Service Port | 80 | 22 |
| IP Addresses and TCP Ports | Visible | Visible |
| Application Contents | Visible as plaintext | Protected by encryption after negotiation |
| Application Troubleshooting | Direct HTTP message inspection | Packet metadata and host-level evidence correlation |

This comparison applies to the unencrypted HTTP communication observed in FND-001.

It does not imply that HTTPS application communication is unencrypted.

---

## TCP Segmentation and SSH Message Structure

TCP provides a reliable byte-stream transport rather than preserving application message boundaries.

An SSH protocol message can span multiple TCP segments.

A single TCP segment can also contain data associated with multiple SSH protocol messages.

Therefore, TCP payload length should not automatically be interpreted as the length of an individual SSH protocol message.

Locally captured TCP segments may also reflect network interface offloading or virtualization-related behavior.

These explanations provide general protocol context rather than independently verified measurements of individual packets within the original SSH capture.

---

## Linux Authentication Log Correlation

The original Foundation documentation correlates the SSH packet capture with Server02's Linux journal.

### Documented Journal Inspection Command

The Linux Command Reference records the following command:

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

This command was used to locate the successful public-key authentication event associated with the captured SSH connection.

### Command Breakdown

| Component | Purpose |
|---|---|
| `sudo` | Execute with elevated privileges |
| `journalctl` | Inspect systemd journal entries |
| `-u ssh` | Filter entries associated with the SSH service |
| `--since "today"` | Restrict entries to the current day |
| `--no-pager` | Display output without an interactive pager |
| `tail -20` | Display the final twenty output lines |

---

## Packet-Level Connection Evidence

The original Foundation documentation records the initial SSH connection at:

```text
Sep 9, 2026 14:57:17
```

The observed connection endpoints were:

```text
192.168.50.10:45868
        |
        v
192.168.50.20:22
```

| Connection Field | Documented Value |
|---|---|
| Source IPv4 Address | 192.168.50.10 |
| Source TCP Port | 45868 |
| Destination IPv4 Address | 192.168.50.20 |
| Destination TCP Port | 22 |
| Transport Protocol | TCP |

These fields establish the network connection associated with the SSH investigation.

---

## Successful Public-Key Authentication

Server02's Linux journal recorded the following authentication event:

```text
Sep 09 14:57:18

Accepted publickey for labadmin from 192.168.50.10 port 45868 ssh2
```

### Authentication Event Interpretation

| Field | Documented Value |
|---|---|
| Authentication Result | Accepted |
| Authentication Method | Public key |
| User Account | labadmin |
| Source IPv4 Address | 192.168.50.10 |
| Source TCP Port | 45868 |
| SSH Protocol | SSH2 |

The journal establishes that the SSH server accepted public-key authentication for the labadmin account.

The source IPv4 address and TCP source port match the observed client endpoint in the packet capture.

---

## Session-Opening Evidence

Server02's journal also recorded:

```text
Sep 09 14:57:18

session opened for user labadmin(uid=1000)
```

| Field | Documented Value |
|---|---|
| Session Event | Session opened |
| User Account | labadmin |
| User ID | 1000 |

This event provides additional host-level evidence that a session was opened for the authenticated account.

The session-opening entry does not independently establish whether the session was an interactive shell or a noninteractive remote command session.

No specific remote command or command output is reconstructed from the encrypted packet contents.

---

## Packet and Log Evidence Correlation

| Correlation Field | Wireshark Evidence | Linux Journal Evidence |
|---|---|---|
| Source IPv4 Address | 192.168.50.10 | 192.168.50.10 |
| Source TCP Port | 45868 | 45868 |
| Destination IPv4 Address | 192.168.50.20 | Server02 journal |
| Destination TCP Port | 22 | SSH service context |
| Protocol | TCP/SSH | SSH2 authentication |
| Initial Connection Time | 14:57:17 | Not applicable |
| Authentication Time | Not established from encrypted payload | 14:57:18 |
| Authentication Method | Not established from encrypted payload | Public key |
| Authentication Result | Not established from encrypted payload | Accepted |
| Session-Opening Event | Not established from encrypted payload | Recorded |

The matching source IPv4 address and TCP source port, together with the destination server and timestamp context, correlate the captured SSH connection with the documented authentication event.

This demonstrates the value of combining packet-level observations with host-level authentication evidence.

---

## Capture Timing and Authentication Timing

The original Foundation capture inventory records a duration of:

```text
0.220 seconds
```

The documented timestamps establish the following sequence:

| Event | Documented Time |
|---|---|
| Initial TCP SYN | Sep 9, 2026 14:57:17 |
| Successful Public-Key Authentication | Sep 09 14:57:18 |
| Session-Opening Event | Sep 09 14:57:18 |

The original Foundation documentation describes the initial SYN as occurring approximately one second before the authentication and session-opening log entries.

The displayed timestamps have whole-second precision.

The exact elapsed authentication time cannot be calculated from these displayed values alone.

### Measurement Distinction

| Measurement | Interpretation |
|---|---|
| 0.220-second capture duration | Documented observation interval across the twenty captured packets |
| Approximately one-second timestamp difference | Difference between the displayed initial connection and authentication event times |

These measurements describe different evidence sources.

The capture duration does not independently establish the complete SSH authentication duration.

The available timestamp precision and documentation do not establish the exact position of the authentication event relative to the final captured packet.

The original Foundation documentation also does not establish complete TCP connection termination behavior.

---

## TCP Checksum Interpretation

TCP includes a checksum field used to detect certain forms of corruption within a TCP segment.

For TCP communication over IPv4, checksum calculation includes:

- The IPv4 pseudo-header.
- The TCP header.
- The TCP payload.

Locally captured traffic may display apparent checksum discrepancies when transmit checksum offloading is enabled.

Packets may be captured before the physical or virtual networking implementation completes the final checksum calculation.

An apparent checksum discrepancy does not independently establish that a corrupted packet was transmitted.

### Supplementary Interface Diagnostics

```bash
sudo ethtool -k enp0s8
```

This command displays supported and configured network interface offloading features.

It is included as a supplementary diagnostic reference and is not presented as a command executed during the original foundational SSH exercise.

Checksum interpretation should consider:

- Capture location.
- Traffic direction.
- Interface offloading configuration.
- Virtualization behavior.
- Subsequent protocol communication.
- Corroborating host-level evidence.

This section provides general diagnostic context rather than a claim that the original twenty TCP checksums were independently recalculated or validated.

---

## Wireshark Display Filters

The original Foundation documentation identifies the following three useful display filters:

| Display Filter | Purpose |
|---|---|
| `tcp.port == 22` | Display TCP traffic involving the SSH service port |
| `ssh` | Display packets decoded as SSH |
| `ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display IP traffic involving both lab servers |

The TCP port filter can display connection establishment and acknowledgment packets that do not contain SSH application payloads.

The SSH protocol filter displays packets identified by Wireshark as SSH.

### Supplementary Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display initial TCP SYN packets involving port 22 |
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display TCP SYN/ACK packets involving port 22 |
| `tcp.port == 22 && tcp.flags.reset == 1` | Display TCP resets involving port 22 |
| `tcp.port == 22 && tcp.flags.fin == 1` | Display TCP packets involving port 22 with the FIN flag set |
| `tcp.port == 22 && tcp.len > 0` | Display TCP segments involving port 22 that contain payload data |
| `tcp.port == 45868 && tcp.port == 22` | Display TCP traffic involving both documented ports |
| `tcp.port == 22 && tcp.analysis.retransmission` | Display packets involving port 22 identified by Wireshark as TCP retransmissions |

The documented client port can help narrow the displayed traffic.

Matching port numbers alone does not guarantee identification of a unique connection.

Endpoint addresses, connection context, and TCP stream information should also be considered.

The retransmission filter uses Wireshark's TCP analysis classification rather than an actual TCP retransmission flag.

These supplementary filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## Findings

The original documented packet analysis demonstrated:

- Twenty captured TCP packets.
- A documented capture duration of 0.220 seconds.
- SSH communication between the two lab servers.
- Successful TCP three-way handshake.
- Client communication from TCP port 45868.
- Server communication through TCP port 22.
- Client and server SSH protocol identification.
- Matching advertised OpenSSH software identifiers.
- SSH key exchange initialization.
- Key exchange identified in the original documentation as Diffie-Hellman.
- Negotiated encryption using chacha20-poly1305@openssh.com.
- Transition to encrypted communication through New Keys messages.
- Encrypted SSH traffic flowing in both directions.
- Protection of remote command contents and command output from plaintext packet inspection.
- Visibility of network and transport metadata despite application encryption.

The documented Linux journal additionally established:

- Successful public-key authentication for labadmin.
- Authentication originating from 192.168.50.10.
- Authentication associated with TCP source port 45868.
- A corresponding session-opening event.
- Correlation between packet-level connection evidence and host-level authentication evidence.

The combined evidence establishes a known-good reference for successful SSH connectivity, encrypted communication, and public-key authentication.

---

## Troubleshooting Relevance

SSH packet analysis and authentication log correlation are useful when investigating:

- TCP connection timeouts.
- TCP connection refusals.
- Missing SSH identification messages.
- Cryptographic negotiation failures.
- SSH key exchange failures.
- Server host identity verification problems.
- Public-key authentication failures.
- SSH authorization problems.
- Unexpected connection termination.
- Differences between TCP connectivity and application authentication.
- Apparent checksum discrepancies in locally captured traffic.

### Diagnostic Interpretation

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN without corresponding SYN/ACK or RST | Investigate reachability, routing, filtering, packet loss, or destination availability |
| SYN followed by RST/ACK | Investigate listener availability or active connection rejection |
| Completed TCP handshake without SSH identification | Investigate SSH service behavior and application-layer communication |
| SSH identification followed by negotiation failure | Investigate algorithm compatibility, host key verification, or SSH configuration |
| Encrypted SSH communication with failed authentication logs | Investigate public-key configuration, credentials, permissions, or authentication policy |
| Accepted authentication and session-opening logs correlated with the connection | Evidence of successful SSH authentication and session establishment |
| Apparent checksum discrepancies with continued protocol progression | Investigate capture location and possible offloading before concluding packet corruption |

These observations provide troubleshooting clues rather than definitive root-cause identification without supporting evidence.

### Complementary Linux Diagnostics

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify interface addressing |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 when executed on Server01 |
| `ping -c 4 192.168.50.20` | Test IPv4 reachability from Server01 |
| `nc -zv -w 3 192.168.50.20 22` | Test TCP connectivity to the SSH service |
| `sudo ss -lntp` | Inspect listening TCP sockets on Server02 |
| `systemctl status ssh` | Inspect SSH service status on Server02 |
| `systemctl status ssh.socket` | Inspect SSH socket activation status when applicable |
| `ssh -v labadmin@192.168.50.20` | Inspect client-side SSH connection and authentication diagnostics |
| `sudo journalctl -u ssh --no-pager` | Inspect SSH service journal entries |
| `sudo ufw status verbose` | Inspect host-based firewall policy |
| `ls -ld ~/.ssh` | Inspect the relevant user's SSH directory ownership and permissions |
| `ls -l ~/.ssh/authorized_keys` | Inspect the relevant user's authorized public-key file |
| `sudo ethtool -k enp0s8` | Inspect supported and configured interface offloading features |

The SSH directory and authorized_keys commands must be executed in the appropriate user account context.

These commands provide supplementary host-level diagnostic references.

They are not presented as additional troubleshooting steps performed during the original foundational SSH capture.

---

## Skills Demonstrated

- Wireshark packet inspection.
- TCP three-way handshake analysis.
- TCP endpoint identification.
- SSH protocol identification.
- SSH cryptographic negotiation analysis.
- SSH key exchange interpretation.
- Authenticated encryption interpretation.
- Encrypted application traffic analysis.
- Network and transport metadata interpretation.
- Plaintext and encrypted protocol differentiation.
- Linux SSH journal inspection.
- Public-key authentication event analysis.
- Session-opening event analysis.
- Packet and host-level evidence correlation.
- Timestamp interpretation.
- Wireshark display filtering.
- Layered SSH connectivity troubleshooting.
- Structured technical documentation.

---

## Key Troubleshooting Takeaway

Verify IP addressing, interface configuration, routing, and transport-layer connectivity before investigating SSH authentication problems.

Successful TCP connection establishment does not independently establish successful SSH negotiation or authentication.

An SSH connection can progress through protocol identification, key exchange, and encrypted communication before user authentication succeeds or fails.

Encrypted application contents limit direct inspection of authentication messages, remote commands, and command output.

Correlate packet-level observations with SSH client diagnostics and server-side authentication logs.

Use matching endpoint addresses, source ports, protocol context, and timestamps to associate network connections with host-level events.

Distinguish the documented packet capture duration from the complete authentication or session duration.

Interpret apparent checksum discrepancies in the context of the capture environment before concluding that network corruption occurred.

---

## Source Documentation

This exercise is based on the original Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Command_Reference_FINAL.docx`

The original Foundation document establishes the packet count, capture duration, communication endpoints, TCP connection establishment, SSH identification strings, key exchange progression, negotiated encryption, encrypted communication, authentication events, session-opening event, and useful Wireshark display filters.

The Linux Command Reference establishes the journal inspection command used to correlate successful public-key authentication with the captured SSH connection.

Standard protocol explanations and supplementary diagnostic commands are distinguished from explicitly documented packet observations and executed commands.

No private keys, passwords, or authentication secrets are reproduced in this documentation.

---

## Related Documentation

- [FND-001 — HTTP Success](FND-001-http-success.md)

---

## Status

**Exercise Status:** Completed

**Classification:** Foundational Packet Analysis

**TCP Connection Establishment:** Verified in the original lab documentation

**SSH Protocol Identification:** Documented

**SSH Key Exchange:** Documented

**Negotiated Encryption:** Documented

**Encrypted SSH Communication:** Documented

**Public-Key Authentication:** Verified through correlated Linux journal evidence

**Session-Opening Event:** Documented

**Technical Outcome:** Successful SSH connection establishment, cryptographic negotiation, encrypted communication, and Linux authentication log correlation analyzed and documented.

This exercise establishes a known-good reference for subsequent Linux and Wireshark troubleshooting activities.

It is not classified as a guided or independent troubleshooting ticket.
