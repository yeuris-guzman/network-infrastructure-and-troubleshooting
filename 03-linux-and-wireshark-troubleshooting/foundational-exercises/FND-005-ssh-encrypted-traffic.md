
# FND-005 — SSH Encrypted Traffic

## Objective

Analyze an SSH connection between two Ubuntu Server virtual machines to understand TCP connection establishment, SSH protocol identification, cryptographic algorithm negotiation, key exchange, and encrypted application communication.

Correlate packet-level observations with Linux authentication logs to establish a known-good reference for SSH connectivity and authentication troubleshooting.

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

## Capture Details

| Attribute | Value |
|---|---|
| PCAP Filename | Foundation_05_SSH_Encrypted_Server01_Server02.pcap |
| Packets Captured | 20 |
| Capture Duration | 0.220442 seconds (approximately 0.220 seconds) |
| Network Protocol | IPv4 |
| Transport Protocol | TCP |
| Application Protocol | SSH |
| TCP Packets Involving Port 22 | 20 |
| TCP Connection Establishment | Observed |
| SSH Protocol Identification | Observed |
| SSH Key Exchange | Observed |
| Encrypted SSH Communication | Observed |
| TCP Connection Termination | Not captured |

A fresh SSH connection was generated from Server01 to Server02.

The saved Linux packet capture was imported into Wireshark for detailed inspection of TCP connection behavior and SSH protocol communication.

## Packet Analysis

### Complete Captured SSH Conversation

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

The TCP payload lengths describe the recorded TCP segments rather than the size of individual SSH messages.

A TCP segment can contain multiple SSH protocol messages, and an SSH message can span multiple TCP segments.

Locally captured TCP segments may also reflect network interface offloading or virtualization behavior rather than individual physical on-wire Ethernet frames.

The capture ends during encrypted communication. No TCP FIN or RST flags were observed.

## TCP Connection Establishment

Packets 1–3 demonstrate the TCP three-way handshake.

| Packet | TCP Flags | Direction |
|---|---|---|
| 1 | SYN | 192.168.50.10:45868 to 192.168.50.20:22 |
| 2 | SYN, ACK | 192.168.50.20:22 to 192.168.50.10:45868 |
| 3 | ACK | 192.168.50.10:45868 to 192.168.50.20:22 |

Server01 initiates the connection using client TCP port 45868 and destination TCP port 22.

Server02 responds with SYN/ACK, and Server01 completes the handshake with an ACK.

The completed handshake demonstrates successful TCP connection establishment between the observed endpoints.

However, successful TCP connection establishment does not independently confirm successful SSH negotiation or user authentication.

## SSH Protocol Identification

Packets 4 and 6 contain the SSH identification strings exchanged by the client and server.

### Client Identification — Packet 4

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

### Server Identification — Packet 6

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

Both endpoints advertise SSH protocol version 2.0 and the same OpenSSH implementation and Ubuntu package revision.

Each identification string occupies 43 bytes of TCP payload, including its terminating carriage return and line feed characters.

These identification strings are exchanged before encrypted SSH communication begins and are visible in plaintext within the capture.

The identification strings describe the software versions advertised by the endpoints. They do not independently establish the installed software's complete security or patch status.

## SSH Cryptographic Algorithm Negotiation

Packets 8 and 9 contain SSH key exchange initialization messages.

| Packet | Direction | SSH Message |
|---|---|---|
| 8 | Client to Server | SSH_MSG_KEXINIT (20) |
| 9 | Server to Client | SSH_MSG_KEXINIT (20) |

The KEXINIT messages contain supported algorithm lists used during SSH negotiation.

These lists include:

- Key exchange algorithms.
- Server host key algorithms.
- Client-to-server encryption algorithms.
- Server-to-client encryption algorithms.
- Message authentication algorithms.
- Compression algorithms.

The initial algorithm proposals are visible because they are exchanged before the negotiated encryption keys become active.

### Selected Algorithms

Supplementary inspection of the captured client and server algorithm proposals identifies the following negotiated parameters.

| Function | Algorithm |
|---|---|
| Key Exchange | sntrup761x25519-sha512@openssh.com |
| Server Host Key | ssh-ed25519 |
| Client-to-Server Encryption | chacha20-poly1305@openssh.com |
| Server-to-Client Encryption | chacha20-poly1305@openssh.com |
| Client-to-Server Compression | none |
| Server-to-Client Compression | none |

The selected algorithms are determined by comparing the ordered client preferences with the algorithms supported by the server, according to SSH negotiation rules.

The server host key algorithm is additionally supported by the public host key structure visible in the server's key exchange reply.

### Key Exchange Algorithm

The negotiated key exchange algorithm combines Streamlined NTRU Prime, a post-quantum key encapsulation mechanism, with X25519 elliptic-curve Diffie-Hellman key exchange.

This hybrid approach combines post-quantum and conventional cryptographic mechanisms to establish shared key material.

### Server Host Key Algorithm

The ssh-ed25519 host key algorithm supports server identity authentication during SSH key exchange.

The server's public host key is visible within the initial key exchange reply.

Observing the public host key does not independently establish that the client verified it against a trusted identity or known_hosts entry.

### Encryption Algorithm

The negotiated ChaCha20-Poly1305 algorithm provides authenticated encryption, combining confidentiality and message integrity protection.

Because ChaCha20-Poly1305 provides integrated authentication, a separate message authentication code algorithm is not used for traffic protected by this cipher.

The observed negotiation does not independently establish that all cryptographic operations or trust-verification procedures were implemented correctly.

### Algorithm Negotiation vs. User Authentication

SSH key exchange, server host authentication, and user authentication serve different purposes.

| Mechanism | Purpose |
|---|---|
| Key Exchange | Establish shared cryptographic key material |
| Server Host Authentication | Allow the client to verify the server's identity |
| Encryption | Protect subsequent SSH communication |
| User Authentication | Verify the identity of the user attempting to access the server |

Observing key exchange and a server host key does not independently establish that a user successfully authenticated.

## SSH Key Exchange and NEWKEYS

Packets 11–14 contain the key exchange messages and transition to encrypted communication.

| Packet | Direction | Observed SSH Message |
|---|---|---|
| 11 | Client to Server | Key exchange initialization message (30) |
| 12 | Server to Client | Key exchange reply (31), SSH_MSG_NEWKEYS (21), and encrypted data |
| 13 | Client to Server | TCP acknowledgment |
| 14 | Client to Server | SSH_MSG_NEWKEYS (21) and encrypted data |

The key exchange messages allow the endpoints to establish shared cryptographic material without transmitting the resulting session encryption keys directly in plaintext.

SSH_MSG_NEWKEYS indicates the transition to the newly negotiated cryptographic keys.

Each endpoint begins using its new outbound keys after sending its NEWKEYS message and its new inbound keys after receiving the peer's NEWKEYS message.

The capture demonstrates that the server and client transition to encrypted communication independently in their respective sending directions.

### TCP Segment and SSH Message Boundaries

Packets 12 and 14 contain multiple SSH protocol components within individual captured TCP segments.

| Component | Packet 12 | Packet 14 |
|---|---:|---:|
| Initial Key Exchange Reply | 1232 bytes | Not present |
| NEWKEYS Message | 16 bytes | 16 bytes |
| Subsequent Encrypted Data | 284 bytes | 68 bytes |
| Total TCP Payload | 1532 bytes | 84 bytes |

The unencrypted SSH message lengths include their SSH packet-length fields, padding-length fields, message payloads, and padding.

The remaining bytes following each NEWKEYS message represent encrypted SSH traffic.

This illustrates why TCP segment boundaries should not be assumed to correspond directly to individual application-layer protocol messages.

## Encrypted SSH Traffic

Following key exchange and the NEWKEYS transition, the capture contains encrypted SSH data flowing in both directions.

| Packet | Direction | TCP Payload Length |
|---|---|---:|
| 16 | Client to Server | 44 bytes |
| 18 | Server to Client | 44 bytes |
| 19 | Client to Server | 68 bytes |
| 20 | Server to Client | 256 bytes |

Encrypted communication is also present following the NEWKEYS messages in packets 12 and 14.

Wireshark can identify the TCP conversation and SSH protocol context, but the protected SSH message contents are not visible as ordinary plaintext.

The encrypted payloads cannot independently establish the specific commands executed, their output, or the outcome of user authentication.

### Visible vs. Encrypted Information

| Information | Visibility in This Capture |
|---|---|
| Source and Destination IP Addresses | Visible |
| Source and Destination TCP Ports | Visible |
| TCP Flags | Visible |
| Packet Lengths and Timing | Visible |
| Initial SSH Identification Strings | Visible |
| Initial Cryptographic Algorithm Proposals | Visible |
| Initial Key Exchange Messages | Visible |
| Server Public Host Key | Visible |
| Session Encryption Keys | Not transmitted directly in plaintext |
| User Authentication Message Contents | Protected by SSH encryption |
| Remote Commands and Output | Protected by SSH encryption |

The presence of encrypted SSH communication demonstrates the transition to protected protocol traffic.

It does not independently establish that the connection completed user authentication or that an interactive shell was successfully opened.

The capture also does not establish which specific encrypted SSH message types are contained within the protected payloads.

## Linux Authentication Log Correlation

The SSH packet capture was correlated with authentication evidence from the Linux journal on Server02.

### Packet Capture Evidence

The original lab documentation records the initial TCP connection at:

```text
Sep 9, 2026 14:57:17

192.168.50.10:45868
        |
        v
192.168.50.20:22
```

### Linux Journal Evidence

The documented authentication log contains the following successful public-key authentication message:

```text
Sep 09 14:57:18
Accepted publickey for labadmin from 192.168.50.10 port 45868 ssh2
```

The journal also records a corresponding session-opening event:

```text
Sep 09 14:57:18
session opened for user labadmin(uid=1000)
```

### Correlation Fields

| Attribute | Packet Capture | Linux Journal |
|---|---|---|
| Initial Connection Time | 14:57:17 | Not applicable |
| Authentication Event Time | Not independently established | 14:57:18 |
| Client IPv4 Address | 192.168.50.10 | 192.168.50.10 |
| Client TCP Port | 45868 | 45868 |
| Protocol | SSH | SSH |
| User Account | Not visible in plaintext | labadmin |
| Authentication Method | Not visible in plaintext | Public key |
| Authentication Outcome | Not independently established | Accepted |
| Session Opening | Not independently established | Recorded |

The matching client IP address, source TCP port, protocol context, and closely associated timestamps provide strong evidence connecting the captured SSH connection with the documented authentication event.

The original lab documentation places the successful authentication and session-opening log entries approximately one second after the initial TCP SYN.

The timestamps are reproduced at the precision documented in the original lab notes and should not be interpreted as an exact authentication-duration measurement.

The packet capture covers only approximately 0.220 seconds. The complete authenticated session is not contained within the captured packet sequence.

### Combined Evidence

The packet capture establishes:

- Successful TCP connection establishment.
- SSH protocol identification.
- Cryptographic algorithm negotiation.
- Key exchange and transition to encrypted communication.

The documented Linux journal establishes:

- The associated user account.
- Successful public-key authentication.
- A corresponding session-opening event.

Together, these sources provide stronger evidence of successful SSH access than either source alone.

## SSH vs. HTTP Packet Visibility

The SSH capture can be compared with the unencrypted HTTP traffic examined in FND-001.

| Attribute | HTTP — FND-001 | SSH — FND-005 |
|---|---|---|
| Transport Protocol | TCP | TCP |
| Destination Port | 80 | 22 |
| TCP Handshake | Visible | Visible |
| Endpoint IP Addresses | Visible | Visible |
| Application Protocol Identification | Visible | Visible |
| Application Payload | Plaintext | Encrypted after key exchange |
| Request or Command Contents | Visible | Protected by encryption |
| Response or Command Output | Visible | Protected by encryption |

Unencrypted HTTP allows direct inspection of application requests, response headers, and returned webpage content.

SSH protects subsequent protocol and application data through negotiated encryption.

Packet metadata remains available for network troubleshooting even when application contents are encrypted.

## Capture Timing and Scope

The TCP handshake completes approximately 0.312 milliseconds after the initial SYN.

| Event | Relative Time |
|---|---:|
| Initial TCP SYN | 0.000 ms |
| TCP Handshake Completion | 0.312 ms |
| Client SSH Identification | 0.556 ms |
| Server SSH Identification | 11.489 ms |
| Client KEXINIT | 12.125 ms |
| Server KEXINIT | 12.753 ms |
| Server NEWKEYS | 125.828 ms |
| Client NEWKEYS | 159.660 ms |
| Final Captured Packet | 220.442 ms |

These timestamps describe the observed packet sequence at the capture point.

They do not represent the complete SSH login duration or the execution time of commands within the authenticated session.

No TCP FIN or RST was captured, so the connection termination behavior cannot be determined from this PCAP.

## TCP Checksum Analysis

Supplementary verification of the original PCAP included independent recalculation of TCP checksums using the IPv4 pseudo-header, TCP header, and TCP payload.

| Packet | Direction | Recorded TCP Checksum | Validation Result |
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

### Validation Summary

| Traffic Direction | Packets | Valid Checksums | Checksum Discrepancies |
|---|---:|---:|---:|
| Client to Server | 11 | 10 | 1 |
| Server to Client | 9 | 0 | 9 |
| Total | 20 | 10 | 10 |

The checksum discrepancies are concentrated in the server-to-client direction, with one additional discrepancy in the client-to-server direction.

This pattern is consistent with possible network interface checksum offloading or virtualization-related capture behavior.

Locally captured packets may contain incomplete or intermediate checksum values if captured before the final checksum calculation.

However, the capture alone does not establish the precise cause of these discrepancies.

The observed connection progresses through TCP establishment, SSH negotiation, key exchange, and encrypted communication. The documented Linux journal also records successful authentication.

Therefore, the recorded checksum discrepancies should not independently be classified as evidence of packet corruption or SSH communication failure.

### Troubleshooting Implications

Checksum validation should be interpreted in the context of:

- Packet capture location.
- Traffic direction.
- Network interface offloading features.
- Virtualization behavior.
- Subsequent protocol communication.
- Corroborating host-level evidence.

Interface offloading features can be investigated using:

```bash
sudo ethtool -k enp0s8
```

This command is a supplementary diagnostic reference and was not performed as part of the original foundational exercise.

## Wireshark Display Filters

Useful display filters for examining the captured SSH conversation include:

| Display Filter | Purpose |
|---|---|
| `tcp.port == 22` | Display TCP traffic involving the SSH service port |
| `ssh` | Display packets decoded as SSH |
| `ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display IP traffic between both lab servers |

The SSH display filter identifies packets decoded as SSH, while the TCP port filter can also display connection establishment and acknowledgment packets that do not contain SSH payloads.

### Additional Diagnostic Filters

| Display Filter | Purpose |
|---|---|
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display initial SSH-related TCP SYN packets |
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display SSH-related TCP SYN/ACK packets |
| `tcp.port == 22 && tcp.flags.reset == 1` | Display TCP resets involving port 22 |
| `tcp.port == 22 && tcp.flags.fin == 1` | Display TCP FIN packets involving port 22 |
| `tcp.port == 22 && tcp.len > 0` | Display TCP segments involving port 22 that contain payload data |
| `tcp.port == 45868 && tcp.port == 22` | Isolate traffic involving both observed TCP ports |
| `tcp.port == 22 && tcp.analysis.retransmission` | Display packets identified by Wireshark as TCP retransmissions involving port 22 |

These additional filters provide supplementary diagnostic references for investigating SSH connectivity and TCP connection behavior.

Display filters change which recorded packets are displayed without modifying the original capture.

## Findings

The packet capture demonstrated:

- Successful TCP three-way handshake.
- SSH communication over TCP port 22.
- Client and server SSH protocol identification.
- Visible initial SSH cryptographic algorithm proposals.
- Hybrid post-quantum and elliptic-curve key exchange negotiation.
- Negotiation of the Ed25519 server host key algorithm.
- Negotiation of authenticated encryption using ChaCha20-Poly1305.
- Transition to encrypted communication through NEWKEYS messages.
- Encrypted SSH traffic flowing in both directions.
- Multiple SSH protocol components within individual captured TCP segments.
- Visibility of network and transport metadata despite application encryption.
- The distinction between TCP connectivity, SSH negotiation, and user authentication.

The documented Linux journal additionally established successful public-key authentication and a corresponding session-opening event.

Supplementary PCAP verification also identified:

- Ten valid TCP checksums.
- Ten recorded TCP checksum discrepancies.
- A checksum discrepancy pattern consistent with possible offloading or virtualization-related capture behavior.

The combined packet and host-level evidence provides a known-good reference for successful SSH connectivity and authentication.

The complete TCP connection termination was not captured.

## Troubleshooting Relevance

SSH packet analysis is useful when investigating:

- TCP connection timeouts.
- TCP connection refusals.
- Missing SSH identification messages.
- SSH cryptographic negotiation failures.
- SSH key exchange failures.
- Authentication failures.
- Unexpected connection termination.
- Differences between network connectivity and application authentication.
- Apparent checksum discrepancies in locally captured traffic.

Different observed behaviors provide different troubleshooting evidence.

| Observed Behavior | Troubleshooting Interpretation |
|---|---|
| SYN without corresponding SYN/ACK or RST | Investigate reachability, routing, filtering, or service availability |
| SYN followed by RST/ACK | Investigate connection refusal, listener state, or active rejection |
| Successful TCP handshake without SSH identification | Investigate SSH service behavior and application-layer communication |
| SSH identification followed by negotiation failure | Investigate algorithm compatibility, host key verification, or protocol configuration |
| Encrypted SSH communication with failed authentication logs | Investigate credentials, public-key configuration, permissions, and authentication policy |
| Encrypted SSH communication with accepted authentication and session-opening logs | Evidence of successful SSH access |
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
| `ls -l ~/.ssh/authorized_keys` | Inspect the relevant user's authorized public-key file |
| `sudo ethtool -k enp0s8` | Inspect supported and configured interface offloading features |

These commands provide complementary host-level evidence for SSH troubleshooting.

The command table is a supplementary diagnostic reference and does not represent additional actions claimed to have been performed during this foundational capture.

## Key Troubleshooting Takeaway

Successful TCP connection establishment does not independently establish successful SSH authentication.

An SSH connection can progress through TCP establishment, protocol identification, key exchange, and encrypted communication before user authentication succeeds or fails.

Encrypted packet contents limit direct inspection of authentication messages, remote commands, and application output.

Interpret checksum discrepancies in the context of the capture location, network interface behavior, and subsequent protocol communication.

Correlate packet-level observations with client-side SSH diagnostics and server-side authentication logs before determining whether an SSH connection successfully authenticated or identifying the cause of a failure.

## Status

Completed — SSH connection establishment, cryptographic negotiation, encrypted communication, and Linux authentication log correlation analyzed and documented.
