
# INC-003 — SSH Public-Key Authentication Failure

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC-003 |
| Incident Category | Remote Administration and Authentication |
| Exercise Type | Guided Troubleshooting |
| Environment | Ubuntu Server / Oracle VirtualBox |
| Affected Service | OpenSSH |
| Transport Protocol | TCP |
| Destination Port | 22 |
| Authentication Method | Public-Key Authentication |
| Tools | Linux CLI, OpenSSH, journalctl, tcpdump, Wireshark |
| Status | Resolved — Controlled Lab Completed |

## Reported Issue

An administrator could reach Server02 from Server01 but could no longer establish the expected SSH session.

The connection reached the SSH service and progressed through protocol negotiation before failing with the following authentication error:

```text
Permission denied (publickey).
```

The objective was to distinguish an authentication failure from a network connectivity or SSH service availability problem, identify the underlying cause, and verify successful remote administrative access following the repair.

## Lab Environment

| Component | Configuration |
|---|---|
| SSH Client | Ubuntu-Server01 |
| Client IPv4 Address | 192.168.50.10/24 |
| SSH Server | Ubuntu-Server02 |
| Server IPv4 Address | 192.168.50.20/24 |
| Private Network | 192.168.50.0/24 |
| Private Network Interface | enp0s8 |
| SSH Destination Port | 22 |
| Administrative Account | labadmin |
| SSH Implementation | OpenSSH |
| Authentication Method | Public-Key Authentication |
| Affected File | ~/.ssh/authorized_keys |

## Initial Symptoms

- Server01 retained network connectivity to Server02.
- Server02 accepted TCP connections on port 22.
- SSH protocol negotiation progressed successfully.
- Public-key authentication failed.
- The SSH client reported Permission denied (publickey).
- Server02 recorded the connection closing during the pre-authentication stage.
- The expected remote administrative shell could not be established.

These symptoms indicated that basic network connectivity and SSH transport were operational, but authentication required further investigation.

## Investigation

### 1. Establish Network and Service Reachability

The original incident documentation established that Server01 could reach Server02 and that TCP port 22 accepted the connection.

These observations narrowed the investigation to stages beyond basic network connectivity and initial TCP connection establishment.

For similar incidents, initial IP configuration and route verification should be performed before investigating higher-layer failures.

The corresponding diagnostic commands are included in the supplementary diagnostic section.

The original incident record does not specify the exact initial IP verification commands executed.

### 2. Identify the SSH Failure Stage

Verbose SSH diagnostics were used on Server01 to determine where the connection failed.

The original documentation identifies the use of ssh -v.

A complete command corresponding to the documented account and destination is:

```bash
ssh -v labadmin@192.168.50.20
```

This command is reconstructed from the documented lab environment rather than reproduced from a complete original command transcript.

The verbose output showed that the client successfully contacted Server02 and progressed through SSH negotiation before exhausting its available public-key authentication methods.

The connection ended with:

```text
Permission denied (publickey).
```

This established that the failure occurred during authentication rather than initial TCP connection establishment.

### 3. Inspect Server-Side Authentication Logs

The SSH authentication logs on Server02 were inspected.

The documented log evidence showed:

- A connection originating from 192.168.50.10.
- An authentication attempt associated with the labadmin account.
- The connection closing during the pre-authentication stage.
- A pre-authentication indicator of [preauth].

The server-side log evidence supported the client-side observation that authentication was not completed.

The pre-authentication indicator alone did not establish the specific reason for the failure.

Further inspection of the account's SSH configuration was required.

### 4. Analyze SSH Packet Communication

The failed SSH packet capture was analyzed in Wireshark.

The original guided troubleshooting documentation recorded:

- Successful TCP three-way handshake.
- SSH protocol identification exchange.
- Successful SSH key exchange.
- Establishment of encrypted SSH communication.
- Encrypted traffic exchanged between both servers.

The packet evidence confirmed that the connection progressed beyond basic TCP connectivity and SSH transport negotiation.

Because SSH user authentication occurs after encryption is established, the plaintext authentication failure was not directly visible in the encrypted packet contents.

The packet evidence was therefore correlated with verbose SSH diagnostics and server-side authentication logs.

### 5. Inspect the Authorized Public Keys

The SSH directory associated with the labadmin account was inspected on Server02.

The investigation identified that the expected authorized_keys file was missing.

```text
~/.ssh/authorized_keys
```

This file normally contains the public keys authorized to authenticate to the associated account when the default OpenSSH authorized-key configuration is used.

The missing file prevented Server02 from authorizing the public key presented by Server01 during the controlled troubleshooting exercise.

## Root Cause

The labadmin account's authorized_keys file was missing on Server02.

Network connectivity, TCP port 22, and SSH protocol negotiation remained operational.

However, the SSH server could not authorize the client's public key using the expected authorized-key file.

The root cause was established through the combination of:

- Successful network connectivity.
- Successful TCP connection establishment.
- Successful SSH key exchange.
- Failed public-key authentication.
- Server-side pre-authentication log evidence.
- Identification of the missing authorized_keys file.
- Successful authentication after restoring the file.

## Resolution

The original authorized-key file was restored on Server02 using:

```bash
mv ~/.ssh/authorized_keys.scenario03 ~/.ssh/authorized_keys
```

This restored the expected authorized-key file for the labadmin account.

The corrective action addressed the authentication configuration.

The documented resolution did not require changing network settings, restarting the SSH service, or weakening the authentication requirements.

## Post-Resolution Verification

The original SSH connection was repeated from Server01.

The following outcomes were documented:

- Public-key authentication succeeded.
- The remote Server02 shell opened.
- The hostname command confirmed the expected destination.
- Server02 recorded successful public-key authentication.
- Server02 recorded the opening of the authenticated session.
- A successful packet capture showed continued encrypted bidirectional SSH traffic.

The remote hostname was verified using:

```bash
hostname
```

Documented result:

```text
ubuntu-server02
```

The original incident documentation recorded the following successful authentication log indicators:

```text
Accepted publickey
session opened
```

These are documented log indicators rather than a reproduction of the complete original log entries.

The combined client-side and server-side evidence confirmed that the expected remote administrative session was restored.

## Supplementary PCAP Analysis

Both saved SSH captures were independently reviewed during portfolio documentation.

This supplementary analysis expands upon the original guided troubleshooting observations without representing additional troubleshooting actions as having been performed during the original exercise.

### Capture Inventory

| Capture Filename | Condition | Packets | Duration |
|---|---|---:|---:|
| Scenario_03_SSH_Authentication_Failure.pcap | Failed public-key authentication | 26 | 0.233907 seconds |
| Scenario_03_SSH_Authentication_Success.pcap | Successful SSH session | 472 | 8.446917 seconds |
| Total | — | 498 | — |

Both captures use Ethernet framing and contain IPv4 TCP traffic.

Each capture contains one TCP connection between Server01 and Server02.

### Connection Details

| Field | Failed Capture | Successful Capture |
|---|---|---|
| Client IPv4 Address | 192.168.50.10 | 192.168.50.10 |
| Server IPv4 Address | 192.168.50.20 | 192.168.50.20 |
| Client Source Port | 43940 | 58488 |
| Server Destination Port | 22 | 22 |
| Transport Protocol | TCP | TCP |
| Application Protocol | SSH | SSH |

The different client source ports identify separate TCP connections established during the failure and successful verification stages.

## Failed SSH Capture Analysis

### Packet Classification

| TCP Flags | Packet Count |
|---|---:|
| SYN | 1 |
| SYN, ACK | 1 |
| ACK only | 9 |
| PSH, ACK | 13 |
| FIN, ACK | 2 |
| Total | 26 |

No TCP reset packets are present in the failed capture.

### Traffic Direction

| Direction | Packets |
|---|---:|
| Server01 → Server02 | 14 |
| Server02 → Server01 | 12 |
| Total | 26 |

Bidirectional TCP communication remained operational throughout the captured connection.

### Packet Sequence

Times are relative to the first captured packet.

TCP payload lengths are expressed in bytes.

| Packet | Relative Time (ms) | Direction | TCP Flags | TCP Payload | Observed Behavior |
|---|---:|---|---|---:|---|
| 1 | 0.000 | Client → Server | SYN | 0 | TCP connection initiation |
| 2 | 0.056 | Server → Client | SYN, ACK | 0 | TCP connection acknowledgement |
| 3 | 0.382 | Client → Server | ACK | 0 | TCP handshake completion |
| 4 | 7.865 | Client → Server | PSH, ACK | 43 | SSH client identification |
| 5 | 7.904 | Server → Client | ACK | 0 | TCP acknowledgement |
| 6 | 11.498 | Server → Client | PSH, ACK | 43 | SSH server identification |
| 7 | 11.942 | Client → Server | ACK | 0 | TCP acknowledgement |
| 8 | 12.902 | Server → Client | PSH, ACK | 1120 | Server SSH KEXINIT |
| 9 | 13.158 | Client → Server | ACK | 0 | TCP acknowledgement |
| 10 | 14.720 | Client → Server | PSH, ACK | 1536 | Client SSH KEXINIT |
| 11 | 14.822 | Server → Client | ACK | 0 | TCP acknowledgement |
| 12 | 116.597 | Client → Server | PSH, ACK | 1208 | Client key exchange initialization |
| 13 | 132.486 | Server → Client | PSH, ACK | 1532 | Server key exchange reply, NEWKEYS and encrypted data |
| 14 | 132.839 | Client → Server | ACK | 0 | TCP acknowledgement |
| 15 | 171.440 | Client → Server | PSH, ACK | 84 | Client NEWKEYS and encrypted data |
| 16 | 211.694 | Server → Client | ACK | 0 | TCP acknowledgement |
| 17 | 212.012 | Client → Server | PSH, ACK | 44 | Encrypted SSH data |
| 18 | 212.032 | Server → Client | ACK | 0 | TCP acknowledgement |
| 19 | 212.132 | Server → Client | PSH, ACK | 44 | Encrypted SSH data |
| 20 | 212.634 | Client → Server | PSH, ACK | 68 | Encrypted SSH data |
| 21 | 213.480 | Server → Client | PSH, ACK | 256 | Encrypted SSH data |
| 22 | 220.440 | Client → Server | PSH, ACK | 140 | Encrypted SSH data |
| 23 | 228.338 | Server → Client | PSH, ACK | 44 | Encrypted SSH data |
| 24 | 231.526 | Client → Server | FIN, ACK | 0 | Client initiates TCP termination |
| 25 | 233.556 | Server → Client | FIN, ACK | 0 | Server acknowledges and closes |
| 26 | 233.907 | Client → Server | ACK | 0 | Final TCP acknowledgement |

The packet sequence demonstrates successful TCP establishment, SSH negotiation, encrypted communication, and orderly TCP connection termination.

The specific plaintext contents of the encrypted SSH messages cannot be determined from this capture alone.

### TCP Three-Way Handshake

Packets 1–3 establish the TCP connection.

```text
Server01 → Server02: SYN
Server02 → Server01: SYN, ACK
Server01 → Server02: ACK
```

The successful handshake establishes that the SSH server's TCP port was reachable during the captured connection.

It does not establish that the client was authorized to authenticate.

### SSH Protocol Identification

Packets 4 and 6 contain the client and server SSH identification strings.

Both endpoints advertise:

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

Each identification string occupies 43 TCP payload bytes, including the terminating carriage return and line feed.

The identification exchange occurs before SSH encryption is established.

It identifies the SSH protocol version and advertised software implementation but does not establish the user's authentication status.

### SSH Algorithm Negotiation

Packets 8 and 10 contain the server and client SSH_MSG_KEXINIT messages.

These messages advertise supported cryptographic algorithms and preferences.

Analysis of the advertised algorithm lists, SSH algorithm selection rules, and subsequent key exchange messages supports the following negotiated configuration:

| Component | Negotiated Algorithm |
|---|---|
| Key Exchange | sntrup761x25519-sha512@openssh.com |
| Server Host Key | ssh-ed25519 |
| Client-to-Server Encryption | chacha20-poly1305@openssh.com |
| Server-to-Client Encryption | chacha20-poly1305@openssh.com |
| Compression | none |

The key exchange algorithm combines a Streamlined NTRU Prime key encapsulation mechanism with X25519 elliptic-curve Diffie-Hellman.

This is more precise than describing the observed exchange only as a generic Diffie-Hellman key exchange.

The server's key exchange reply contains an Ed25519 public host key, supporting the identified host-key algorithm.

Server host-key authentication is distinct from user public-key authentication.

The server host-key algorithm does not establish which user authentication key was presented or whether that key was authorized.

ChaCha20-Poly1305 provides authenticated encryption, combining confidentiality and integrity protection.

A separate message authentication code is not used to protect SSH packets when this authenticated-encryption construction is selected.

### Key Exchange and Encryption Establishment

Packet 12 contains the client's key exchange initialization message, identified by SSH message code 30.

Packet 13 contains the server's key exchange reply, identified by SSH message code 31, followed by SSH_MSG_NEWKEYS and encrypted data.

Packet 15 contains the client's SSH_MSG_NEWKEYS message followed by encrypted data.

SSH_MSG_NEWKEYS uses message code 21.

The NEWKEYS messages mark the transition to the newly negotiated cryptographic protection in each direction.

SSH encryption becomes active independently for each sending direction after the corresponding NEWKEYS message.

### SSH Message Boundaries

The TCP payload in packet 13 contains multiple SSH protocol components.

| Component | Length |
|---|---:|
| Server Key Exchange Reply | 1232 bytes |
| SSH_MSG_NEWKEYS | 16 bytes |
| Subsequent Encrypted Data | 284 bytes |
| Total TCP Payload | 1532 bytes |

Packet 15 contains:

| Component | Length |
|---|---:|
| SSH_MSG_NEWKEYS | 16 bytes |
| Subsequent Encrypted Data | 68 bytes |
| Total TCP Payload | 84 bytes |

These lengths include the corresponding SSH binary packet framing where applicable.

The observations demonstrate that TCP segment boundaries do not necessarily correspond to individual SSH protocol message boundaries.

A single TCP segment can carry multiple SSH messages or portions of SSH protocol data.

### Authentication Failure Interpretation

After encryption was established, additional encrypted SSH traffic was exchanged.

The original client diagnostics identified the authentication outcome as:

```text
Permission denied (publickey).
```

The original server-side logs recorded the connection closing during pre-authentication.

The packet capture independently confirms that TCP and SSH transport negotiation were operational.

However, it does not independently reveal:

- The plaintext username within encrypted authentication messages.
- The specific public key presented during user authentication.
- The plaintext authentication rejection message.
- The missing authorized_keys file.
- The precise encrypted message corresponding to the authentication failure.

These findings require correlation with the original Linux diagnostics and filesystem inspection.

### TCP Connection Termination

The failed connection ended with:

```text
Server01 → Server02: FIN, ACK
Server02 → Server01: FIN, ACK
Server01 → Server02: ACK
```

This sequence is consistent with orderly TCP connection termination.

No TCP reset was captured.

The authentication failure therefore did not require an abrupt TCP reset to terminate the connection.

## Successful SSH Capture Analysis

### Capture Details

| Field | Observed Value |
|---|---|
| Client IPv4 Address | 192.168.50.10 |
| Server IPv4 Address | 192.168.50.20 |
| Client Source Port | 58488 |
| Server Destination Port | 22 |
| Captured Packets | 472 |
| Capture Duration | 8.446917 seconds |
| TCP Connections | 1 |

The successful capture contains SSH transport negotiation followed by substantially more encrypted bidirectional communication than the failed capture.

### Packet Classification

| TCP Flags | Packet Count |
|---|---:|
| SYN | 1 |
| SYN, ACK | 1 |
| ACK only | 21 |
| PSH, ACK | 447 |
| FIN, ACK | 2 |
| Total | 472 |

No TCP reset packets are present in the successful capture.

### Traffic Direction

| Direction | Packets |
|---|---:|
| Server01 → Server02 | 238 |
| Server02 → Server01 | 234 |
| Total | 472 |

The packet counts represent captured TCP segments, not the number of SSH commands, authentication messages, or application transactions.

### Initial SSH Packet Sequence

| Packet | Relative Time (ms) | Direction | TCP Flags | TCP Payload | Observed Behavior |
|---|---:|---|---|---:|---|
| 1 | 0.000 | Client → Server | SYN | 0 | TCP connection initiation |
| 2 | 0.054 | Server → Client | SYN, ACK | 0 | TCP connection acknowledgement |
| 3 | 0.311 | Client → Server | ACK | 0 | TCP handshake completion |
| 4 | 5.286 | Client → Server | PSH, ACK | 43 | SSH client identification |
| 5 | 5.342 | Server → Client | ACK | 0 | TCP acknowledgement |
| 6 | 12.100 | Server → Client | PSH, ACK | 43 | SSH server identification |
| 7 | 13.155 | Client → Server | ACK | 0 | TCP acknowledgement |
| 8 | 13.434 | Server → Client | PSH, ACK | 1120 | Server SSH KEXINIT |
| 9 | 13.699 | Client → Server | ACK | 0 | TCP acknowledgement |
| 10 | 14.508 | Client → Server | PSH, ACK | 1536 | Client SSH KEXINIT |
| 11 | 14.552 | Server → Client | ACK | 0 | TCP acknowledgement |
| 12 | 116.105 | Client → Server | PSH, ACK | 1208 | Client key exchange initialization |
| 13 | 131.738 | Server → Client | PSH, ACK | 1532 | Server key exchange reply, NEWKEYS and encrypted data |
| 14 | 132.099 | Client → Server | ACK | 0 | TCP acknowledgement |
| 15 | 169.907 | Client → Server | PSH, ACK | 84 | Client NEWKEYS and encrypted data |
| 16–469 | — | Bidirectional | ACK or PSH, ACK | Variable | Continued TCP acknowledgements and encrypted SSH communication |
| 470 | 8444.161 | Client → Server | FIN, ACK | 0 | Client initiates TCP termination |
| 471 | 8446.047 | Server → Client | FIN, ACK | 0 | Server acknowledges and closes |
| 472 | 8446.917 | Client → Server | ACK | 0 | Final TCP acknowledgement |

The intermediate encrypted communication is summarized rather than reproducing all 472 packet entries.

### SSH Identification and Cryptographic Negotiation

Both endpoints advertise the same SSH identification string observed in the failed capture:

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

The successful capture also supports the same negotiated cryptographic algorithms.

| Component | Negotiated Algorithm |
|---|---|
| Key Exchange | sntrup761x25519-sha512@openssh.com |
| Server Host Key | ssh-ed25519 |
| Client-to-Server Encryption | chacha20-poly1305@openssh.com |
| Server-to-Client Encryption | chacha20-poly1305@openssh.com |
| Compression | none |

Both captures contain matching algorithm preferences and an Ed25519 public server host key in the key exchange reply.

The matching negotiation characteristics demonstrate that the original failure was not caused by an observed cryptographic algorithm incompatibility.

The authentication repair did not require changing the negotiated SSH cryptographic configuration.

### Key Exchange Message Boundaries

The successful capture contains the same initial SSH message lengths observed in the failed capture.

| Packet | SSH Component | Length |
|---|---|---:|
| 12 | Client Key Exchange Initialization | 1208 bytes |
| 13 | Server Key Exchange Reply | 1232 bytes |
| 13 | Server NEWKEYS | 16 bytes |
| 13 | Subsequent Encrypted Data | 284 bytes |
| 15 | Client NEWKEYS | 16 bytes |
| 15 | Subsequent Encrypted Data | 68 bytes |

These observations confirm that both connections progressed through the same key exchange message structure and transitioned to encrypted communication.

Matching message lengths do not imply that the cryptographic values or encrypted payload contents are identical.

### Encrypted Session Communication

Following the NEWKEYS exchange, the successful capture contains continued encrypted bidirectional SSH traffic.

The capture contains 472 packets compared with 26 packets in the failed connection.

This is consistent with the original documentation describing a successfully established remote administrative session.

However, increased packet volume and connection duration do not independently prove successful authentication.

The original client output, remote hostname verification, and documented server authentication logs establish the successful authentication outcome.

The encrypted capture provides supporting transport-level evidence.

### TCP Connection Termination

Packets 470–472 show orderly TCP connection termination.

| Packet | Direction | TCP Flags |
|---|---|---|
| 470 | Client → Server | FIN, ACK |
| 471 | Server → Client | FIN, ACK |
| 472 | Client → Server | ACK |

No TCP reset is present in the successful capture.

Both the failed and successful SSH connections therefore terminated through an orderly TCP closing sequence.

## Failure and Success Comparison

| Characteristic | Failed Capture | Successful Capture |
|---|---|---|
| Client Source Port | 43940 | 58488 |
| Destination Port | 22 | 22 |
| Captured Packets | 26 | 472 |
| Capture Duration | 233.907 ms | 8446.917 ms |
| TCP Handshake | Successful | Successful |
| SSH Identification Exchange | Successful | Successful |
| SSH Key Exchange | Successful | Successful |
| Encryption Established | Yes | Yes |
| TCP Reset Packets | 0 | 0 |
| TCP Termination | Orderly | Orderly |
| Public-Key Authentication | Failed | Successful |
| Remote Administrative Shell | Not established | Established |

Authentication and shell-access outcomes are supported by the original Linux diagnostics and documented server logs.

The packet captures independently establish TCP connection behavior, SSH negotiation, and encrypted communication.

### Observed Timing Comparison

| Measurement | Failed Capture | Successful Capture |
|---|---:|---:|
| Initial SYN to SYN/ACK | 0.056 ms | 0.054 ms |
| Initial SYN to Handshake Completion | 0.382 ms | 0.311 ms |
| Initial SYN to Server NEWKEYS Segment | 132.486 ms | 131.738 ms |
| Initial SYN to Client NEWKEYS Segment | 171.440 ms | 169.907 ms |
| First to Last Captured Packet | 233.907 ms | 8446.917 ms |

These values describe observed intervals within the saved captures.

The different capture durations do not independently establish authentication processing time or general SSH performance.

The successful connection included continued session communication, while the failed connection terminated after the unsuccessful authentication attempt.

## Wireshark Display Filters

The following filters support analysis of the documented SSH and TCP behavior.

### SSH Traffic

```wireshark
ssh
```

### TCP Port 22 Traffic

```wireshark
tcp.port == 22
```

### Traffic Between Both Lab Servers

```wireshark
ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

### Failed SSH Connection

```wireshark
tcp.port == 43940 && tcp.port == 22
```

### Successful SSH Connection

```wireshark
tcp.port == 58488 && tcp.port == 22
```

### Initial TCP SYN Packets

```wireshark
tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### TCP SYN/ACK Packets

```wireshark
tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

### SSH Algorithm Negotiation

```wireshark
ssh.message_code == 20
```

### SSH NEWKEYS Messages

```wireshark
ssh.message_code == 21
```

### TCP Segments Carrying SSH Data

```wireshark
tcp.port == 22 && tcp.len > 0
```

### TCP Connection Termination

```wireshark
tcp.port == 22 && tcp.flags.fin == 1
```

### TCP Reset Packets

```wireshark
tcp.port == 22 && tcp.flags.reset == 1
```

These filters are provided as supplementary analysis references.

Their inclusion does not imply that every filter was executed during the original guided exercise.

SSH-specific filters depend on successful protocol dissection and the availability of unencrypted SSH message fields.

The SSH message-code filters cannot reveal the plaintext contents of encrypted authentication or session messages.

## Supplementary Diagnostic Commands

The following commands provide additional diagnostic options for similar SSH authentication incidents.

### Verify IP Configuration

```bash
ip addr show
```

### Verify the Selected Network Path

```bash
ip route get 192.168.50.20
```

### Verify TCP Port Availability

```bash
nc -zv -w 3 192.168.50.20 22
```

### Inspect Verbose SSH Authentication Diagnostics

```bash
ssh -v labadmin@192.168.50.20
```

### Inspect SSH Service Status

```bash
systemctl status ssh
```

### Verify the SSH Listener

```bash
sudo ss -lntp 'sport = :22'
```

### Inspect Recent SSH Service Logs

```bash
sudo journalctl -u ssh --no-pager -n 50
```

### Inspect SSH Directory and Authorized-Key Permissions

Run on Server02 as the affected labadmin account:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

### Inspect Effective SSH Configuration

```bash
sudo sshd -T
```

Account-specific Match conditions may require additional connection parameters when evaluating the effective configuration.

### Capture SSH Traffic

```bash
sudo tcpdump -i enp0s8 -nn 'tcp port 22'
```

These commands are provided as supplementary troubleshooting references.

Commands not explicitly identified in the original investigation are not represented as actions performed during the guided exercise.

## Verification Summary

| Verification Item | Result |
|---|---|
| Basic Network Connectivity | Documented as successful |
| TCP Port 22 Availability | Verified |
| TCP Three-Way Handshake | Verified |
| SSH Protocol Identification | Verified |
| SSH Key Exchange | Verified |
| SSH Encryption Establishment | Verified |
| Public-Key Authentication Failure | Confirmed by original diagnostics |
| Missing Authorized-Key File | Identified in original investigation |
| Authorized-Key File Restoration | Documented as completed |
| Successful Public-Key Authentication | Confirmed by original diagnostics |
| Remote Administrative Shell | Documented as restored |
| Remote Hostname | Verified during original exercise |
| Server Authentication Log Indicators | Documented |
| Continued Encrypted SSH Communication | Verified |
| TCP Connection Termination | Verified |

The combined host-level diagnostics and packet-level evidence confirmed that the original failure was authentication-related and that remote administrative access was restored.

## Supplementary Security Considerations

### Confidentiality

SSH protects authentication and session data through encryption after key exchange.

However, the initial SSH identification exchange and algorithm negotiation expose information about the advertised SSH implementation and supported cryptographic algorithms.

The captures also contain network endpoint information, server public host-key material, and observable communication timing.

The server public host key is not a private key or authentication secret.

No plaintext password or private key was identified within the decoded, unencrypted SSH negotiation fields.

The encrypted application data was not decrypted.

The original captures and associated screenshots remain subject to publication suitability review.

### Integrity

The authorized_keys file controls which public keys may authenticate to the associated account under the applicable OpenSSH configuration.

Unauthorized modification of this file could potentially permit unintended remote access.

Accidental removal can prevent legitimate administrators from authenticating.

This controlled exercise involved a missing authorized-key file rather than an observed unauthorized key insertion or malicious modification.

The file was restored using the documented corrective action.

The original packet captures are retained unchanged to preserve evidence integrity.

### Availability

The missing authorized-key file prevented the administrator from establishing the expected SSH session.

The underlying network and SSH transport remained operational.

This represents a controlled availability failure affecting legitimate remote administrative access rather than a complete network or SSH service outage.

Restoring the expected authorized-key file resolved the documented authentication failure.

### Recommended Improvements

In managed environments:

- Restrict access to SSH private keys.
- Maintain appropriate ownership and permissions on SSH directories and authorized-key files.
- Review authorized public keys periodically.
- Remove obsolete or unauthorized keys through approved procedures.
- Monitor authentication failures and unexpected authorized-key changes.
- Maintain an approved recovery method for administrative access.
- Avoid enabling weaker authentication methods solely to bypass a public-key authentication failure.

These recommendations are supplementary security considerations rather than additional corrective actions performed during the original exercise.

No separate ownership or permissions repair is documented as part of this incident.

## Key Troubleshooting Findings

- Successful network connectivity does not establish successful SSH authentication.
- A successful TCP handshake confirms transport connectivity but not user authorization.
- SSH protocol negotiation and user authentication are separate stages.
- Server host-key authentication is distinct from user public-key authentication.
- Verbose SSH diagnostics help identify the stage at which a connection fails.
- Server authentication logs provide context unavailable in encrypted packet contents.
- A missing authorized_keys file can prevent legitimate public-key authentication.
- Encrypted packet contents cannot normally reveal plaintext SSH authentication failures.
- An authentication failure can terminate through an orderly TCP closing sequence.
- Increased encrypted traffic volume alone does not prove successful authentication.
- Post-resolution verification should include actual remote shell access and server-side authentication evidence.
- Authentication failures should be corrected without unnecessarily weakening security controls.

## Skills Demonstrated

- Structured network and authentication troubleshooting.
- Linux remote administration.
- SSH public-key authentication troubleshooting.
- Verbose OpenSSH client diagnostics.
- Linux authentication log interpretation.
- Authorized-key file inspection and restoration.
- TCP connection behavior analysis.
- SSH protocol identification analysis.
- SSH cryptographic algorithm negotiation analysis.
- SSH key exchange and NEWKEYS interpretation.
- Encrypted traffic analysis.
- Wireshark packet analysis.
- Transport-layer and application-layer failure isolation.
- Host-level and packet-level evidence correlation.
- Secure administrative access verification.
- Evidence-based root-cause identification.
- Technical incident documentation.

## Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #5 | SSH Public-Key Authentication Failure |
| Screenshot #6 | Successful SSH Session Verification |
| Screenshot #7 | SSH Failure Packet Analysis |
| Screenshot #8 | Successful Encrypted SSH Session Verification |
| Scenario_03_SSH_Authentication_Failure.pcap | Failed authentication connection with successful TCP and SSH transport negotiation |
| Scenario_03_SSH_Authentication_Success.pcap | Successful SSH session with continued encrypted bidirectional communication |

The screenshot descriptions and numbering follow the original portfolio documentation.

Both failure and success PCAP files are available for supplementary analysis.

Screenshot review and PCAP publication remain deferred.

## Final Status

The guided troubleshooting exercise was completed successfully.

The missing authorized_keys file was identified and restored, public-key authentication succeeded, and the expected remote administrative shell was verified.

Supplementary packet analysis confirmed that TCP connectivity, SSH protocol negotiation, key exchange, and encryption were operational in both captures.

The original Linux diagnostics and documented server logs established the different authentication outcomes.

The incident demonstrates the importance of correlating encrypted network traffic with host-level evidence when troubleshooting authentication failures.

## Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [Linux and Wireshark Troubleshooting](../README.md)
