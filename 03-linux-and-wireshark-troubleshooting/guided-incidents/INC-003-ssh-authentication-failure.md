# INC-003 — SSH Public-Key Authentication Failure

## Incident Summary

| Parameter | Details |
|---|---|
| Ticket ID | INC-003 |
| Status | Completed — Resolution Verified |
| Incident Type | Guided Troubleshooting |
| Incident Category | Remote Administration and Authentication |
| Environment | Controlled Linux Homelab |
| Affected Device | Ubuntu-Server02 |
| Source Device | Ubuntu-Server01 |
| Affected Service | OpenSSH |
| Transport Protocol | TCP |
| Destination Port | 22 |
| Authentication Method | Public-Key Authentication |
| Root Cause | Missing Authorized-Key File |
| Tools | Linux CLI, OpenSSH, Authentication Logs, Wireshark |

This guided troubleshooting ticket demonstrates the investigation and resolution of an SSH public-key authentication failure despite operational network connectivity and successful SSH transport negotiation.

The investigation combines verbose SSH client diagnostics, server-side authentication log analysis, authorized-key file inspection, encrypted network traffic analysis, corrective file restoration, and post-resolution remote access verification.

The missing authorized-key file was identified and restored, resulting in successful public-key authentication and remote administrative access.

Subsequent raw packet capture verification confirmed the TCP connection sequences, SSH identification strings, hybrid key exchange algorithm, encryption transitions, and orderly connection termination associated with both the failed and successful authentication attempts.

---

## Lab Environment

| Component | Configuration |
|---|---|
| SSH Client | Ubuntu-Server01 |
| Client IPv4 Address | 192.168.50.10/24 |
| SSH Server | Ubuntu-Server02 |
| Server IPv4 Address | 192.168.50.20/24 |
| Internal Network | labnet |
| Internal IPv4 Subnet | 192.168.50.0/24 |
| Internal Network Interface | enp0s8 |
| SSH Destination Port | 22 |
| Administrative Account | labadmin |
| SSH Implementation | OpenSSH |
| Authentication Method | Public-Key Authentication |
| Affected File | ~/.ssh/authorized_keys |
| Virtualization Platform | Oracle VirtualBox |
| Packet Analysis Tool | Wireshark |

Both virtual machines communicate through the same private IPv4 subnet.

TCP port 22 represents the SSH service configuration used during this particular guided troubleshooting ticket.

Other Homelab 2 exercises involving alternative SSH ports represent separate configuration checkpoints.

---

## 1. Reported Issue

An administrator could reach Server02 from Server01 but could no longer establish the expected SSH session.

The connection reached the SSH service and progressed through protocol negotiation before failing with the following authentication error:

```text
Permission denied (publickey).
```

### Troubleshooting Objectives

- Verify network and SSH service reachability.
- Identify the stage at which the SSH connection failed.
- Distinguish network connectivity from authentication problems.
- Inspect verbose SSH client diagnostics.
- Review server-side authentication logs.
- Analyze TCP and SSH protocol behavior.
- Inspect the affected account's authorized-key configuration.
- Identify the underlying authentication failure.
- Restore legitimate public-key authentication.
- Verify successful remote administrative access.
- Correlate host-level and packet-level evidence.

---

## 2. Initial Assessment

### Initial Symptoms

| Verification Item | Observed Result |
|---|---|
| Basic Network Connectivity | Operational |
| TCP/22 Connectivity | Successful |
| SSH Service Reachability | Operational |
| SSH Protocol Negotiation | Successful |
| SSH Public-Key Authentication | Failed |
| Client Error | Permission denied (publickey) |
| Server Authentication Stage | Pre-authentication |
| Remote Administrative Shell | Not established |

The documented symptoms established that Server01 could communicate with Server02 and reach the SSH service.

The failure occurred after initial network connectivity and SSH transport negotiation.

These observations justified investigating the authentication process rather than immediately modifying network configuration, changing firewall rules, or restarting the SSH service.

---

## 3. Troubleshooting and Investigation

### Step 1 — Verify Network and SSH Service Reachability

The original guided troubleshooting documentation establishes that:

- Server01 could reach Server02 over the network.
- Server02 accepted TCP connections on port 22.
- The SSH client successfully contacted the remote SSH service.

### Observed Communication Endpoints

| Parameter | Value |
|---|---|
| Source Device | Server01 |
| Source IPv4 Address | 192.168.50.10 |
| Destination Device | Server02 |
| Destination IPv4 Address | 192.168.50.20 |
| Destination TCP Port | 22 |

The successful TCP connection established that the tested SSH service was reachable.

It did not independently establish that the affected account could authenticate successfully.

The original guided troubleshooting document does not specify the exact initial IP configuration, routing, or TCP connectivity verification commands.

For similar incidents, endpoint IP configuration and route verification should precede higher-layer troubleshooting.

Supplementary diagnostic commands are included later in this ticket.

---

### Step 2 — Perform Verbose SSH Client Diagnostics

Verbose SSH diagnostics were used on Server01 to identify the stage at which the connection failed.

The original guided troubleshooting documentation explicitly identifies the use of:

```bash
ssh -v
```

A complete command corresponding to the documented account and destination is:

```bash
ssh -v labadmin@192.168.50.20
```

The complete command is reconstructed from the documented lab environment rather than reproduced from an exact original command transcript.

### Command Breakdown

| Component | Purpose |
|---|---|
| ssh | Execute the OpenSSH client |
| -v | Enable verbose diagnostic output |
| labadmin | Specify the remote administrative account |
| 192.168.50.20 | Specify Server02 as the destination |

### Observed Result

The verbose SSH diagnostics showed that:

- The client successfully contacted Server02.
- SSH protocol negotiation completed successfully.
- The server host key matched the client's known host information.
- The connection reached the public-key authentication stage.
- An ED25519 user public key was offered.
- The available authentication methods were exhausted.
- Public-key authentication failed.

The client reported:

```text
No more authentication methods to try.
Permission denied (publickey).
```

### Interpretation

The verbose output established that the connection progressed beyond TCP connection establishment and SSH transport negotiation.

The failure occurred during user authentication.

Messages concerning unavailable optional identity files or known_hosts2 files were not independently established as the cause of the incident.

The investigation therefore continued with server-side authentication logs and authorized-key configuration inspection.

---

### Step 3 — Inspect Server-Side Authentication Logs

The SSH authentication logs on Server02 were inspected.

### Documented Log Findings

| Parameter | Observed Value |
|---|---|
| Connection Source | 192.168.50.10 |
| Affected Account | labadmin |
| Authentication Outcome | Unsuccessful |
| Log Indicator | [preauth] |
| Connection Behavior | Closed during authentication |

The server-side logs supported the client-side observation that authentication did not complete successfully.

### Meaning of preauth

The `[preauth]` indicator identifies an event occurring before successful authentication.

It does not independently establish why authentication failed.

Possible public-key authentication problems in other environments include:

- Missing authorized-key files.
- Incorrect public keys.
- Incorrect file ownership.
- Inappropriate file or directory permissions.
- Account restrictions.
- SSH authentication policy restrictions.
- Incorrect client identity selection.

Further inspection was required to identify the actual cause in this controlled ticket.

The exact historical journal inspection command is not recorded in the primary guided troubleshooting document.

---

### Step 4 — Analyze TCP and SSH Packet Behavior

The network traffic associated with the failed SSH connection was analyzed in Wireshark.

The corrected guided troubleshooting documentation establishes:

- Successful TCP three-way handshake.
- Successful SSH identification exchange.
- Successful SSH key exchange.
- Establishment of encryption.
- Encrypted SSHv2 traffic between both servers.
- Negotiation of a hybrid NTRU Prime/X25519 key exchange.
- Use of chacha20-poly1305@openssh.com.

### Documented Protocol Progression

| Stage | Observed Result |
|---|---|
| TCP Connection Establishment | Successful |
| SSH Identification Exchange | Successful |
| SSH Key Exchange | Successful |
| SSH Encryption Establishment | Successful |
| Encrypted SSH Communication | Observed |
| User Public-Key Authentication | Failed |

The packet analysis established that the underlying TCP connection and SSH transport negotiation were operational.

The authentication failure occurred after encryption had been established.

Ordinary Wireshark inspection of encrypted SSH traffic does not normally reveal the plaintext authentication messages.

The packet observations were therefore correlated with verbose SSH client diagnostics and server-side authentication logs.

---

### Step 5 — Inspect the Authorized-Key Configuration

The affected account's SSH directory was inspected on Server02:

```text
~/.ssh/
```

The investigation established that the expected authorized-key file was missing:

```text
~/.ssh/authorized_keys
```

The authorized_keys file normally contains public keys permitted to authenticate to the associated account under the applicable OpenSSH configuration.

Its absence prevented Server02 from authorizing Server01's public key through the expected authentication configuration.

### Documented Findings

| Parameter | Observed Condition |
|---|---|
| Affected Account | labadmin |
| Affected Device | Server02 |
| Expected File | ~/.ssh/authorized_keys |
| File Condition | Missing |
| Authentication Impact | Expected public key could not be authorized |

The exact directory inspection commands are not recorded in the primary guided troubleshooting document.

The investigation identified the missing authorized-key file rather than a network connectivity failure, unavailable SSH listener, or unsuccessful SSH key exchange.

---

## 4. Root Cause Analysis

### Identified Root Cause

The labadmin account's expected authorized-key file was missing on Server02:

```text
~/.ssh/authorized_keys
```

Network connectivity and SSH transport negotiation remained operational.

However, the missing file prevented Server02 from authorizing Server01's public key through the expected account configuration.

### Supporting Evidence

- Server01 successfully reached Server02.
- TCP port 22 accepted the connection.
- The TCP three-way handshake completed successfully.
- SSH identification and key exchange completed successfully.
- Encrypted SSH communication was established.
- Verbose SSH diagnostics reported Permission denied (publickey).
- Server02 logged the connection closing during pre-authentication.
- The expected authorized_keys file was missing.
- Restoring the authorized-key file resulted in successful authentication.
- Server02 subsequently logged Accepted publickey and session opened.

### Root Cause Classification

| Category | Finding |
|---|---|
| Network Connectivity | Operational |
| TCP Connection Establishment | Operational |
| SSH Service | Reachable |
| SSH Transport Negotiation | Successful |
| SSH Encryption | Established |
| User Public-Key Authentication | Failed |
| Authorized-Key File | Missing |
| Primary Root Cause | Missing authorized_keys file |

The combined host-level and packet-level evidence established that the failure was authentication-related.

The investigation did not establish a network outage or complete SSH service outage.

### Root Cause Limitation

The error Permission denied (publickey) does not independently identify a missing authorized_keys file.

The specific cause was established through account configuration inspection and successful recovery after restoring the original file.

---

## 5. Resolution

The expected authorized-key file was restored on Server02.

### Documented Corrective Command

```bash
mv ~/.ssh/authorized_keys.scenario03 ~/.ssh/authorized_keys
```

### Command Breakdown

| Component | Purpose |
|---|---|
| mv | Move or rename the specified file |
| ~/.ssh/authorized_keys.scenario03 | Existing scenario-specific file |
| ~/.ssh/authorized_keys | Expected authorized-key filename |

The command restored the authorized-key file to the location expected by the affected account's SSH authentication configuration.

The command must be executed in the context of the affected labadmin account so that the home-directory references identify the intended files.

### Why This Corrected the Failure

The original authorized-key file contained the public-key authorization information required by the existing SSH configuration.

Restoring the expected filename allowed OpenSSH to use that information during subsequent authentication.

The repair did not require generating a replacement key pair or transferring a new public key.

### Resolution Scope

The original guided troubleshooting document establishes that the authorized-key file was restored.

It does not document additional corrective actions involving:

- Public or private key regeneration.
- SSH directory ownership changes.
- Authorized-key file permission changes.
- SSH service restart.
- SSH service reinstallation.
- Network configuration modification.
- Firewall configuration modification.
- Authentication policy weakening.
- Enabling password authentication.

No additional corrective actions are attributed to the original guided ticket.

---

## 6. Post-Resolution Authentication Testing

After restoring the authorized-key file, the original SSH connection from Server01 was repeated.

### Observed Result

Public-key authentication succeeded.

The expected remote administrative shell opened on Server02.

This established that the corrective action restored legitimate remote administrative access.

### Remote Hostname Verification

The following command was executed within the remote shell:

```bash
hostname
```

### Documented Output

```text
ubuntu-server02
```

The hostname output supported verification that the remote shell was connected to the expected destination system.

The successful session was subsequently exited cleanly, as documented in the portfolio evidence.

### Authentication Verification Results

| Verification Item | Result |
|---|---|
| Subsequent SSH Connection | Successful |
| Public-Key Authentication | Successful |
| Remote Administrative Shell | Established |
| Remote Hostname | ubuntu-server02 |
| Expected Destination System | Verified |
| Session Exit | Successful |

The verification reproduced the original remote administration workflow rather than relying exclusively on TCP port reachability.

---

## 7. Server-Side Post-Resolution Log Verification

Server02's authentication logs were inspected following the successful SSH connection.

The original guided troubleshooting documentation records the following log indicators:

```text
Accepted publickey
```

```text
session opened
```

These indicators provided server-side confirmation of successful public-key authentication and session establishment.

### Authentication Log Comparison

| Verification Item | Before Repair | After Repair |
|---|---|---|
| Authentication Attempt | Observed | Observed |
| Authentication Outcome | Failed | Successful |
| Pre-authentication Closure | Documented | Not part of successful outcome |
| Accepted Public Key | Not established | Documented |
| Session Opened | Not established | Documented |
| Remote Shell Access | Unavailable | Restored |

The original documentation records these indicators rather than complete authentication log transcripts.

Exact timestamps, process identifiers, key fingerprints, and complete log messages are not reconstructed as verified observations.

The successful client-side connection, remote shell verification, and server-side authentication logs collectively established the successful resolution.

---

## 8. Verified Raw Packet Captures

Two original packet captures were supplied for this guided troubleshooting ticket.

### Failure Capture

Actual supplied filename:

`Scenario_03_SSH_Authentication_Failure(1).pcap`

### Success Capture

Actual supplied filename:

`Scenario_03_SSH_Authentication_Success(1).pcap`

### Capture Comparison

| Attribute | Failure | Success |
|---|---|---|
| File Format | Classic PCAP | Classic PCAP |
| File Size | 8,334 bytes | 63,714 bytes |
| Packet Records | 26 | 472 |
| Client IPv4 | 192.168.50.10 | 192.168.50.10 |
| Server IPv4 | 192.168.50.20 | 192.168.50.20 |
| Client TCP Port | 43940 | 58488 |
| Server TCP Port | 22 | 22 |
| TCP Flows | 1 | 1 |
| Duration | 0.233907 s | 8.446917 s |

### Evidence Integrity

All 498 packet records across both captures were directly inspected during subsequent portfolio verification.

Both original supplied PCAPs were preserved without modification.

Their corresponding copies in the corrected master archive are byte-identical to the supplied files.

Byte-for-byte equivalence with separately retained historical capture files has not been established.

The exact commands used to save the supplied captures are not independently established.

---

## 9. TCP Packet Distribution

Both supplied captures contain bidirectional IPv4 TCP communication between Server01 and Server02.

### Verified TCP Flag Distribution

| TCP Flags | Failure | Success |
|---|---|---|
| SYN | 1 | 1 |
| SYN/ACK | 1 | 1 |
| ACK only | 9 | 21 |
| PSH/ACK | 13 | 447 |
| FIN/ACK | 2 | 2 |
| RST | 0 | 0 |
| Total | 26 | 472 |

### Directional Packet Distribution

| Direction | Failure | Success |
|---|---|---|
| Server01 to Server02 | 14 | 238 |
| Server02 to Server01 | 12 | 234 |
| Total | 26 | 472 |

### Interpretation

Both captures establish successful bidirectional TCP communication.

The successful capture contains substantially more payload-bearing TCP packets than the failed capture.

However, packet volume alone does not independently establish the authentication outcome.

The authentication outcome is established by the corresponding client diagnostics, remote shell verification, and server authentication logs.

---

## 10. TCP Connection Establishment

Both captures contain a successful TCP three-way handshake.

### Verified Initial Packet Sequence

| Frame | Direction | TCP Flags |
|---|---|---|
| 1 | Client to Server | SYN |
| 2 | Server to Client | SYN/ACK |
| 3 | Client to Server | ACK |

### Failure Capture Connection

| Parameter | Value |
|---|---|
| Client IPv4 | 192.168.50.10 |
| Client Port | 43940 |
| Server IPv4 | 192.168.50.20 |
| Server Port | 22 |

### Success Capture Connection

| Parameter | Value |
|---|---|
| Client IPv4 | 192.168.50.10 |
| Client Port | 58488 |
| Server IPv4 | 192.168.50.20 |
| Server Port | 22 |

### TCP Handshake Interpretation

- SYN initiates TCP connection establishment.
- SYN/ACK acknowledges the initial SYN and initiates the reverse sequence space.
- ACK completes the initial TCP handshake.

The completed handshake establishes transport-layer connectivity to the SSH service.

It does not independently establish successful SSH user authentication.

### Troubleshooting Significance

A completed TCP handshake shifts the investigation away from a simple connection timeout or immediate connection refusal.

The next step is to determine whether SSH negotiation and authentication complete successfully.

---

## 11. SSH Identification Exchange

Both supplied captures contain SSH identification strings from the client and server.

### Verified Identification String

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

### Verified Identification Frames

| Frame | Direction | TCP Payload |
|---|---|---|
| 4 | Client to Server | 43 bytes |
| 6 | Server to Client | 43 bytes |

The 43-byte payload includes the terminating carriage return and line feed.

### Identification String Components

| Component | Meaning |
|---|---|
| SSH-2.0 | SSH protocol version 2 |
| OpenSSH_9.6p1 | OpenSSH software identification |
| Ubuntu-3ubuntu13.19 | Ubuntu package identification |

Both endpoints advertised the same identification string in the supplied captures.

The identification exchange occurs before SSH encryption is established.

Consequently, the software identification strings are visible in the original packet captures.

### Evidence Limitation

An advertised software identification string does not independently establish the complete installed package inventory, patch status, or vulnerability status of a system.

No vulnerability assessment of the advertised OpenSSH version is attributed to this ticket.

---

## 12. SSH Key Exchange Initialization

Both captures contain SSH_MSG_KEXINIT messages.

### Verified KEXINIT Frames

| Frame | Direction | TCP Payload |
|---|---|---|
| 8 | Server to Client | 1,120 bytes |
| 10 | Client to Server | 1,536 bytes |

### Purpose of KEXINIT

SSH_MSG_KEXINIT allows both endpoints to advertise supported algorithms and preferences.

These include:

- Key exchange algorithms.
- Server host-key algorithms.
- Client-to-server encryption algorithms.
- Server-to-client encryption algorithms.
- Message authentication algorithms.
- Compression algorithms.
- Language preferences.

The endpoints select mutually supported algorithms according to SSH negotiation rules.

An algorithm appearing in a KEXINIT list does not necessarily establish that it was selected.

The negotiated algorithm must be distinguished from the complete list of advertised alternatives.

### Verified Negotiation Findings

Both supplied captures support the same selected key exchange and encryption algorithms.

The server host-key type is additionally supported by the decoded public host-key structure within the key exchange reply.

---

## 13. Verified Hybrid Key Exchange Algorithm

The negotiated key exchange algorithm was:

```text
sntrup761x25519-sha512@openssh.com
```

This algorithm is identified in the documented verbose SSH client output and supported by the raw KEXINIT algorithm lists.

### Algorithm Components

| Component | Purpose |
|---|---|
| sntrup761 | Streamlined NTRU Prime mechanism |
| x25519 | Elliptic-curve Diffie-Hellman mechanism |
| sha512 | SHA-512 hash function |
| @openssh.com | OpenSSH algorithm identifier namespace |

### Hybrid Key Exchange

The negotiated mechanism combines Streamlined NTRU Prime with X25519.

Streamlined NTRU Prime is designed to provide post-quantum cryptographic protection.

X25519 provides classical elliptic-curve Diffie-Hellman key agreement.

The hybrid construction combines the mechanisms to establish shared cryptographic material.

### Corrected Wireshark Terminology

The original Wireshark evidence labels certain key exchange packets as Diffie-Hellman messages.

These generic labels do not independently establish that a conventional finite-field Diffie-Hellman algorithm was negotiated.

The corrected documentation identifies the specific hybrid algorithm supported by the verbose client output and raw packet evidence.

### Scope

This ticket demonstrates observation and interpretation of the negotiated key exchange.

It does not independently establish a mathematical security assessment of the algorithm or verification of every cryptographic operation.

---

## 14. Server Host-Key Verification

The key exchange reply contains a public host-key structure identifying:

```text
ssh-ed25519
```

### Verified Host-Key Observation

| Attribute | Finding |
|---|---|
| Host-Key Type | ssh-ed25519 |
| Key Exchange Reply | Frame 13 |
| Public Host-Key Structure | Present |
| Host-Key Signature Verification | Not independently repeated |

The original verbose client evidence also indicates that the server host key matched the client's known host information.

### Host Key Versus User Authentication Key

| Key Type | Purpose |
|---|---|
| Server Host Key | Authenticate the SSH server |
| User Public Key | Authorize the remote user account |
| User Private Key | Prove possession of the corresponding key |

The server host key and the user's authentication key perform different functions.

Even when both use ED25519, they must not be treated as the same key or the same authentication operation.

### Troubleshooting Significance

The client successfully progressed through server identification and transport negotiation.

The failure concerned authorization of the user's public key rather than a documented server host-key mismatch.

---

## 15. SSH Key Exchange Message Analysis

Both captures contain matching initial SSH message structures and TCP payload lengths.

### Verified Initial SSH Packet Sequence

| Frame | Message | TCP Payload |
|---|---|---|
| 4 | Client Identification | 43 bytes |
| 6 | Server Identification | 43 bytes |
| 8 | Server KEXINIT | 1,120 bytes |
| 10 | Client KEXINIT | 1,536 bytes |
| 12 | Key Exchange Initialization | 1,208 bytes |
| 13 | Key Exchange Reply and NEWKEYS | 1,532 bytes |
| 15 | Client NEWKEYS | 84 bytes |

Frames 13 and 15 also contain encrypted data following their respective NEWKEYS messages.

The listed sizes represent TCP payload lengths rather than individual SSH message lengths.

### Verified SSH Message Identifiers

| Message | Numeric Identifier |
|---|---|
| SSH_MSG_KEXINIT | 20 |
| SSH_MSG_NEWKEYS | 21 |
| Method-Specific Key Exchange Initialization | 30 |
| Method-Specific Key Exchange Reply | 31 |

### Important Interpretation

SSH message identifiers 30 and 31 are interpreted within the context of the negotiated key exchange method.

They should not be treated as independent proof of a specific conventional Diffie-Hellman algorithm.

The matching initial message lengths in the failed and successful captures do not establish identical cryptographic values or identical encrypted contents.

---

## 16. SSH Encryption and NEWKEYS Analysis

The negotiated encryption algorithm was:

```text
chacha20-poly1305@openssh.com
```

### Verified Encryption Configuration

| Attribute | Failure | Success |
|---|---|---|
| Client-to-Server Encryption | ChaCha20-Poly1305 | ChaCha20-Poly1305 |
| Server-to-Client Encryption | ChaCha20-Poly1305 | ChaCha20-Poly1305 |
| Compression | none | none |

### ChaCha20

ChaCha20 is a stream cipher used to provide confidentiality.

It protects the contents of encrypted SSH communication from ordinary plaintext inspection.

### Poly1305

Poly1305 provides message authentication protection within the authenticated-encryption construction.

It helps detect unauthorized modification of protected communication.

### Authenticated Encryption

ChaCha20-Poly1305 combines confidentiality and integrity protection.

Because the negotiated OpenSSH cipher incorporates authentication protection, a separately applied conventional SSH Message Authentication Code is not used for protecting those encrypted packets.

MAC algorithm names advertised in KEXINIT should not be confused with a separately applied MAC for the selected authenticated-encryption cipher.

### Verified NEWKEYS Transition

| Direction | Frame |
|---|---|
| Server02 to Server01 | 13 |
| Server01 to Server02 | 15 |

Both frames contain a NEWKEYS message followed by additional encrypted data.

SSH_MSG_NEWKEYS indicates the transition to using the negotiated cryptographic protection for subsequent messages in the applicable direction.

### Troubleshooting Significance

Both the failed and successful authentication attempts established encryption.

Encryption therefore did not distinguish the authentication outcomes.

The investigation required host-level authentication evidence to determine whether the user successfully logged in.

---

## 17. Failed SSH Authentication Capture

The failure capture contains 26 TCP packet records.

### Verified Protocol Progression

| Stage | Result |
|---|---|
| TCP Three-Way Handshake | Successful |
| SSH Identification Exchange | Successful |
| SSH KEXINIT Exchange | Successful |
| Hybrid Key Exchange | Successful |
| NEWKEYS Transition | Observed |
| Encrypted Bidirectional Traffic | Observed |
| User Authentication | Failed according to host evidence |
| Remote Shell | Not established |
| TCP Connection Closure | Orderly |

### Failure Capture Interpretation

The underlying TCP connection and SSH transport negotiation were operational.

Encrypted communication continued after the NEWKEYS transition.

The corresponding verbose SSH client output and server logs established that public-key authentication failed.

### Important Evidence Limitation

The encrypted packets do not independently reveal:

- The plaintext authentication request.
- The plaintext authentication failure response.
- The exact encrypted message containing the failure.
- The contents of the missing authorized_keys file.
- The user's private authentication key.

The root cause was identified through server-side file inspection and confirmed through successful recovery after restoring the file.

---

## 18. Successful SSH Authentication Capture

The successful capture contains 472 TCP packet records.

### Verified Protocol Progression

| Stage | Result |
|---|---|
| TCP Three-Way Handshake | Successful |
| SSH Identification Exchange | Successful |
| SSH KEXINIT Exchange | Successful |
| Hybrid Key Exchange | Successful |
| NEWKEYS Transition | Observed |
| Encrypted Bidirectional Traffic | Observed |
| User Authentication | Successful according to host evidence |
| Remote Shell | Established |
| Remote Hostname | ubuntu-server02 |
| TCP Connection Closure | Orderly |

### Successful Capture Interpretation

The successful capture contains substantially more encrypted bidirectional communication than the failed capture.

This is consistent with the authenticated remote shell session documented in the portfolio evidence.

The successful authentication outcome is independently supported by:

- Successful client-side remote shell access.
- Execution of the hostname command.
- Output identifying ubuntu-server02.
- Server-side Accepted publickey log evidence.
- Server-side session opened log evidence.
- Clean session exit.

### Important Evidence Limitation

The encrypted capture does not independently expose the plaintext hostname command or its output.

Those observations are established by the documented remote shell evidence.

The increased packet count alone is not treated as proof of successful authentication.

---

## 19. TCP Connection Termination

Both captures contain an orderly TCP connection termination sequence.

### Verified Termination Frames

| Event | Failure Frame | Success Frame |
|---|---|---|
| Client FIN/ACK | 24 | 470 |
| Server FIN/ACK | 25 | 471 |
| Client ACK | 26 | 472 |

### TCP Flag Interpretation

FIN indicates that the sender has finished transmitting data in the applicable direction.

ACK acknowledges received TCP sequence information.

The observed FIN/ACK exchanges and final ACK support orderly termination of both captured connections.

### Reset Verification

| Capture | TCP Reset Packets |
|---|---|
| Failure | 0 |
| Success | 0 |

Neither supplied capture contains a TCP RST packet.

### Troubleshooting Significance

An application-layer authentication failure does not necessarily result in a TCP reset.

A TCP connection may terminate normally even when the associated SSH authentication attempt fails.

Consequently, an orderly TCP closure does not independently establish successful authentication or successful application operation.

---

## 20. Capture Timing Analysis

### Verified Capture Durations

| Capture | Duration |
|---|---|
| Failed Authentication | 0.233907 seconds |
| Successful Authentication | 8.446917 seconds |

### Packet Count Comparison

| Capture | Packets |
|---|---|
| Failed Authentication | 26 |
| Successful Authentication | 472 |

The successful capture contains approximately 18.2 times as many packets as the failed capture.

The successful capture also spans a substantially longer recorded interval.

These observations are consistent with continued communication during the documented authenticated session.

### Timing Limitations

The capture durations represent the intervals between the first and last recorded packets.

They do not independently establish:

- Exact user authentication duration.
- Exact key exchange processing time.
- Isolated network latency.
- Exact remote shell execution time.
- Cryptographic processing performance.
- Long-term SSH service performance.

The exact authentication outcome and remote shell activity remain supported by host-level documentation rather than encrypted packet timing alone.

---

## 21. Failed Versus Successful Authentication

### Complete Comparison

| Attribute | Failure | Success |
|---|---|---|
| Client TCP Port | 43940 | 58488 |
| Destination TCP Port | 22 | 22 |
| TCP Handshake | Successful | Successful |
| SSH Identification | Successful | Successful |
| Hybrid Key Exchange | Successful | Successful |
| Server Host-Key Type | ED25519 | ED25519 |
| Encryption | Established | Established |
| Encrypted Traffic | Observed | Observed |
| Authorized-Key File | Missing | Restored |
| Public-Key Authentication | Failed | Successful |
| Remote Shell | Not established | Established |
| Captured Packets | 26 | 472 |
| TCP Resets | 0 | 0 |
| Orderly TCP Closure | Observed | Observed |

### Main Diagnostic Distinction

Both connections successfully established the underlying transport and cryptographic protection.

The difference was the user's authentication outcome.

The missing authorized-key file prevented the expected public key from being authorized during the failed attempt.

Restoring the file allowed the subsequent authentication attempt to succeed.

### Evidence Correlation

| Evidence | What It Establishes |
|---|---|
| TCP Handshake | Transport-layer connectivity |
| SSH Identification | SSH protocol exchange |
| KEXINIT | Advertised algorithm preferences |
| Key Exchange Reply | Key exchange and host-key structure |
| NEWKEYS | Encryption transition |
| Encrypted Traffic | Continued protected communication |
| Verbose Client Output | Authentication failure |
| File Inspection | Missing authorized-key file |
| Corrective Command | Restoration of expected file |
| Accepted publickey | Successful public-key authentication |
| session opened | Successful session establishment |
| Remote hostname | Access to intended remote system |

The combined evidence establishes the complete troubleshooting and resolution sequence.

---

## 22. Wireshark Display Filters

The following filters provide reusable diagnostic references for analyzing the supplied SSH captures.

Unless explicitly documented in the original source materials, these are supplementary filters rather than filters confirmed to have been executed during the original ticket.

### Display SSH Protocol Traffic

```wireshark
ssh
```

Displays packets identified by Wireshark as SSH.

The displayed packet count may differ from the complete TCP flow because acknowledgment-only packets and other TCP control packets may not be classified as SSH protocol messages.

---

### Display All TCP Port 22 Traffic

```wireshark
tcp.port == 22
```

Expected packet counts based on the verified raw packet fields:

| Capture | Packets |
|---|---|
| Failure | 26 |
| Success | 472 |

This filter includes SSH payload traffic and TCP connection-control packets.

---

### Isolate Communication Between Both Servers

```wireshark
ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20
```

Displays traffic involving both lab servers.

---

### Isolate the Failed SSH Connection

```wireshark
tcp.port == 43940 && tcp.port == 22
```

Expected result in the failure capture:

```text
26 packets
```

---

### Isolate the Successful SSH Connection

```wireshark
tcp.port == 58488 && tcp.port == 22
```

Expected result in the successful capture:

```text
472 packets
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

### Display SSH Key Exchange Initialization

```wireshark
ssh.message_code == 20
```

Targets decoded SSH_MSG_KEXINIT messages.

The raw packet evidence identifies KEXINIT messages in frames 8 and 10 of both captures.

---

### Display SSH NEWKEYS Messages

```wireshark
ssh.message_code == 21
```

Targets decoded SSH_MSG_NEWKEYS messages.

The raw packet evidence identifies NEWKEYS messages in frames 13 and 15 of both captures.

---

### Display TCP Payload-Bearing Packets

```wireshark
tcp.len > 0
```

Displays TCP segments containing payload data.

This filter includes SSH identification strings, key exchange messages, and encrypted communication.

It does not exclusively identify encrypted application data.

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

### Display Filter Scope

The expected packet counts are based on verified raw packet fields.

The supplementary display filters were not independently rerun in Wireshark during subsequent portfolio verification.

SSH-specific dissector behavior may depend on Wireshark version, protocol preferences, and TCP reassembly settings.

---

## 23. Security Considerations

### Public-Key Authentication

SSH public-key authentication allows a user to prove possession of a private key corresponding to an authorized public key.

The private key should remain protected on the client system.

The corresponding public key may be stored in the server account's authorized_keys file.

### Authorized-Key File Integrity

The authorized_keys file is security-sensitive because it controls which public keys may authenticate to an account.

Unauthorized modification could:

- Prevent legitimate administrative access.
- Introduce unauthorized public keys.
- Alter permitted remote access.
- Affect administrative availability.

The documented incident involved a missing authorized-key file in a controlled lab.

It does not establish malicious modification or unauthorized access.

### SSH File Permissions

Common OpenSSH configurations use restrictive ownership and permission settings for SSH-related files.

Typical reference permissions include:

| Resource | Common Permission |
|---|---|
| ~/.ssh directory | 700 |
| ~/.ssh/authorized_keys | 600 |
| Private authentication key | 600 |

These are general security references.

The original ticket does not establish that incorrect permissions caused the failure or that permissions were modified during the repair.

### Host-Key Verification

Server host-key verification helps protect against connecting to an unexpected or impersonated SSH server.

A server host-key mismatch should be investigated rather than automatically bypassed.

No host-key verification bypass is attributed to this ticket.

### Authentication Policy

The documented resolution restored the expected public-key authorization file.

The repair did not require weakening authentication policy or enabling password-based access.

### Evidence Confidentiality

The supplied SSH captures expose observable protocol metadata, including:

- Private lab IP addresses.
- TCP port numbers.
- SSH software identification strings.
- Advertised cryptographic algorithms.
- Public host-key information.
- Packet lengths and timing.
- Encrypted communication patterns.

The encrypted authentication and shell contents were not decrypted.

Original evidence was preserved without modification.

Technical evidence verification and public publication suitability remain separate considerations.

Final publication should follow the portfolio's evidence confidentiality review.

---

## 24. Key Technical Terminology

| Term | Full Meaning |
|---|---|
| SSH | Secure Shell |
| SSHv2 | Secure Shell Protocol Version 2 |
| TCP | Transmission Control Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| KEX | Key Exchange |
| KEXINIT | Key Exchange Initialization |
| ECDH | Elliptic-Curve Diffie-Hellman |
| SHA | Secure Hash Algorithm |
| MAC | Message Authentication Code |
| AEAD | Authenticated Encryption with Associated Data |
| SYN | Synchronize |
| ACK | Acknowledgment |
| PSH | Push |
| FIN | Finish |
| RST | Reset |
| PCAP | Packet Capture |
| CLI | Command-Line Interface |
| NOC | Network Operations Center |

### SSH

Secure Shell is a protocol used for protected remote administration and other secure network communication.

This ticket used SSH to establish a remote administrative shell on Server02.

### OpenSSH

OpenSSH is an implementation of the SSH protocol.

It provides SSH client and server functionality.

### sshd

The OpenSSH server daemon accepts and processes incoming SSH connections.

On Ubuntu, the associated systemd service is commonly named ssh.service.

### Public-Key Authentication

An authentication mechanism in which a client proves possession of a private key associated with an authorized public key.

### authorized_keys

A file commonly used by OpenSSH to identify public keys permitted to authenticate to a particular user account.

The missing authorized_keys file was the documented root cause of this ticket.

### Private Key

The confidential component of a cryptographic key pair.

The private key must remain protected and is not normally transmitted to the SSH server during public-key authentication.

### Public Key

The corresponding non-secret component of a cryptographic key pair.

It can be installed in an authorized-key configuration to permit authentication.

### ED25519

A digital signature algorithm used by OpenSSH for supported host keys and user authentication keys.

The supplied packet captures identify an ED25519 server host-key structure.

The original verbose client evidence also identifies an offered ED25519 user authentication key.

These are distinct cryptographic roles.

### Key Exchange

A process used to establish shared cryptographic material between communicating endpoints.

Successful key exchange does not independently establish successful user authentication.

### X25519

An elliptic-curve Diffie-Hellman mechanism used for key agreement.

It forms part of the hybrid key exchange negotiated in this ticket.

### Streamlined NTRU Prime

A cryptographic mechanism designed to provide post-quantum protection.

The negotiated hybrid SSH key exchange combines it with X25519.

### ChaCha20-Poly1305

An authenticated-encryption construction providing confidentiality and message authentication protection.

It was the negotiated encryption mechanism in both supplied SSH captures.

### NEWKEYS

An SSH protocol message indicating the transition to using negotiated cryptographic protection.

### preauth

A log indicator identifying an event occurring before successful authentication.

### known_hosts

A client-side file commonly used to store SSH server host-key information.

It serves a different purpose from authorized_keys.

### journalctl

A Linux command-line utility used to inspect logs maintained by the systemd journal.

It can assist with SSH authentication and service troubleshooting.

### Wireshark

A graphical network protocol analyzer used to inspect TCP connection establishment, SSH negotiation, and observable encrypted traffic behavior.

---

## 25. Key Troubleshooting Findings

- Successful IP connectivity does not establish successful SSH authentication.
- An open TCP port does not prove that a user can log in.
- Successful TCP connection establishment shifts troubleshooting toward higher-layer protocol behavior.
- Verbose SSH diagnostics help identify the stage at which communication fails.
- Server authentication logs provide information unavailable through ordinary encrypted packet inspection.
- The preauth indicator does not independently establish the specific authentication failure.
- Permission denied (publickey) can have multiple underlying causes.
- Authorized-key configuration should be inspected when public-key authentication fails.
- Server host-key authentication differs from user public-key authentication.
- SSH key exchange differs from user authentication.
- Successful encryption does not prove successful login.
- Generic Wireshark message labels should not replace verified algorithm identification.
- The negotiated hybrid key exchange combines classical and post-quantum mechanisms.
- ChaCha20-Poly1305 provides authenticated encryption.
- Advertised MAC algorithms do not necessarily indicate a separately applied MAC.
- A missing authorized-key file can prevent an otherwise operational SSH connection from authenticating.
- Restoring an existing authorized-key file can resolve the failure without generating new keys.
- An authentication failure can be followed by orderly TCP connection termination.
- Increased encrypted traffic alone does not establish successful authentication.
- Remote shell access and server logs provide stronger authentication verification.
- Reproducing the original administrative workflow provides meaningful post-resolution testing.
- Original packet evidence should be preserved without unsupported modification.

---

## 26. Recommended Troubleshooting Methodology

The following methodology provides a reusable approach for investigating SSH connectivity and authentication failures.

It is a supplementary diagnostic reference rather than a claim that every listed command was executed during the original guided ticket.

### Step 1 — Verify Endpoint IP Configuration

```bash
ip addr show
```

Confirm the relevant IPv4 or IPv6 addresses and subnet configuration.

### Step 2 — Verify Interface State

```bash
ip link show
```

Confirm that the relevant network interface is operational.

### Step 3 — Verify Route Selection

```bash
ip route get 192.168.50.20
```

Confirm the selected route, interface, and source address toward the SSH server.

### Step 4 — Verify Basic Reachability

```bash
ping -c 2 192.168.50.20
```

Test ICMP reachability to the remote server.

An unsuccessful ICMP test does not independently establish that TCP port 22 is unavailable.

### Step 5 — Verify TCP Port Reachability

```bash
nc -zv -w 3 192.168.50.20 22
```

Test whether a TCP connection can be established to the SSH service.

A successful result does not establish successful SSH authentication.

### Step 6 — Perform Verbose SSH Diagnostics

```bash
ssh -v labadmin@192.168.50.20
```

Identify whether the connection fails during:

- TCP connection establishment.
- SSH identification exchange.
- Key exchange.
- Server host-key verification.
- User authentication.
- Session establishment.

Additional verbosity can be requested when necessary:

```bash
ssh -vvv labadmin@192.168.50.20
```

### Step 7 — Verify the Server Listener

On Server02:

```bash
sudo ss -lntp 'sport = :22'
```

Inspect TCP listeners associated with port 22.

### Step 8 — Inspect SSH Service Status

```bash
systemctl status ssh --no-pager
```

Inspect the SSH service state on Ubuntu.

### Step 9 — Inspect Authentication Logs

```bash
sudo journalctl -u ssh --since "today" --no-pager
```

Review recent SSH service log entries.

Correlate log information with the affected account, source address, and connection attempt.

### Step 10 — Inspect the Authorized-Key Configuration

Execute in the context of the affected account:

```bash
ls -ld ~/.ssh
```

```bash
ls -l ~/.ssh/
```

```bash
ls -l ~/.ssh/authorized_keys
```

Verify that the expected directory and authorized-key file exist.

Inspect ownership and permissions when relevant.

### Step 11 — Inspect Effective SSH Configuration

```bash
sudo sshd -T
```

Inspect effective SSH server configuration values.

Account-specific or connection-specific Match conditions may require additional context when evaluating the effective configuration.

### Step 12 — Capture SSH Traffic

```bash
sudo tcpdump -nni enp0s8 'tcp port 22'
```

Capture observable TCP and SSH communication on the relevant internal interface.

Analyze connection establishment, protocol negotiation, encryption transitions, and connection termination.

### Step 13 — Apply the Identified Correction

For the missing authorized-key file documented in this controlled ticket:

```bash
mv ~/.ssh/authorized_keys.scenario03 ~/.ssh/authorized_keys
```

This command is appropriate for the documented scenario-specific file restoration.

It is not a universal repair for every SSH authentication failure.

### Step 14 — Repeat the Original Connection

```bash
ssh labadmin@192.168.50.20
```

Verify that the affected account can authenticate successfully.

### Step 15 — Verify the Remote System

```bash
hostname
```

Confirm that the remote shell is associated with the expected destination system.

### Step 16 — Correlate Post-Resolution Evidence

Verify:

- Successful client authentication.
- Remote shell establishment.
- Expected remote hostname.
- Successful server authentication log entries.
- Continued encrypted communication.
- Appropriate session termination.

### Step 17 — Document the Ticket

Record:

- Initial symptoms.
- Diagnostic commands.
- Observed results.
- Authentication failure stage.
- Identified root cause.
- Corrective action.
- Post-resolution verification.
- Supporting packet evidence.
- Remaining evidence limitations.

---

## 27. Technical Interview Review

### How Would You Explain This Ticket During an Interview?

I completed a guided troubleshooting ticket involving an SSH public-key authentication failure between two Ubuntu Server virtual machines.

Server01 could reach Server02, and TCP port 22 accepted the connection, but the SSH client reported Permission denied (publickey).

I used verbose SSH diagnostics to identify the stage at which the connection failed.

The client successfully completed SSH negotiation before failing during public-key authentication.

I reviewed the server authentication logs and found that the connection closed during the pre-authentication stage.

Wireshark confirmed successful TCP connection establishment, SSH key exchange, and encrypted communication.

This helped establish that the problem was not a complete network outage or unavailable SSH listener.

I then inspected the affected account's SSH directory and identified that the expected authorized_keys file was missing.

I restored the original file using the mv command and repeated the SSH connection.

Public-key authentication succeeded, and I reached the remote shell.

I executed hostname to confirm that I was connected to ubuntu-server02.

The server authentication logs also recorded Accepted publickey and session opened.

During subsequent portfolio verification, the original packet captures were examined in greater detail.

The failure capture contained 26 packets, while the successful capture contained 472 packets.

Both captures used the same hybrid NTRU Prime/X25519 key exchange and ChaCha20-Poly1305 encryption.

The main lesson was that successful network connectivity, SSH negotiation, and encryption do not independently establish successful user authentication.

---

### Why Did You Verify Network Connectivity First?

I needed to determine whether the client could reach the SSH server before investigating authentication.

A network outage, incorrect route, or unavailable listener could prevent the SSH connection from reaching the authentication stage.

The documented connection successfully reached TCP port 22.

### Why Did You Use ssh -v?

Verbose SSH output provides diagnostic information about connection establishment, protocol negotiation, host-key verification, and authentication.

It helped identify that the failure occurred during public-key authentication rather than initial network communication.

### What Does Permission denied (publickey) Mean?

It means that the SSH connection did not successfully authenticate using the applicable public-key authentication process.

The error alone does not identify the exact cause.

Further client and server investigation is required.

### What Does preauth Mean?

It identifies an event occurring before successful authentication.

The server logs showed that the connection closed while the user was still in the authentication stage.

### What Was the Root Cause?

The labadmin account's expected authorized_keys file was missing on Server02.

The server could establish SSH communication but could not authorize the client's public key through the expected configuration.

### What Is the Purpose of authorized_keys?

It identifies public keys permitted to authenticate to the associated user account under the applicable SSH configuration.

### What Is the Difference Between authorized_keys and known_hosts?

The authorized_keys file is used by the server to authorize user public keys.

The known_hosts file is used by the client to retain and verify server host-key information.

### Why Did You Use the mv Command?

The original authorized-key file already existed under a scenario-specific filename.

I restored it to the expected authorized_keys filename rather than generating a new key pair or replacing the existing authorization information.

### Did You Generate a New SSH Key Pair?

No.

The documented repair restored the existing authorized-key file.

A new key pair was unnecessary for the identified failure.

### Did You Restart the SSH Service?

No SSH service restart was documented as part of the repair.

The issue concerned the missing authorized-key file rather than a stopped SSH service.

### Did You Change Firewall Rules?

No firewall configuration changes were documented.

The TCP connection and SSH negotiation were already successful.

### Could Incorrect File Permissions Also Cause This Error?

Yes.

Incorrect ownership or permissions can interfere with public-key authentication under applicable OpenSSH security settings.

However, the documented root cause in this ticket was the missing authorized-key file.

### What Is the Difference Between a Server Host Key and a User Authentication Key?

The server host key helps authenticate the SSH server to the client.

The user authentication key helps authorize the user to access the remote account.

They perform different functions even when they use the same signature algorithm.

### What Is ED25519?

ED25519 is a digital signature algorithm used by OpenSSH for supported host keys and user authentication keys.

The supplied captures identify an ED25519 server host-key structure.

### What Is SSH Key Exchange?

It is the process used to establish shared cryptographic material for protecting SSH communication.

Successful key exchange does not mean that the remote user has successfully authenticated.

### Which Key Exchange Algorithm Was Negotiated?

The verified algorithm was:

```text
sntrup761x25519-sha512@openssh.com
```

It combines Streamlined NTRU Prime and X25519.

### Why Did Wireshark Refer to Diffie-Hellman?

Wireshark used generic key exchange message labels.

The specific negotiated algorithm was identified through the verbose client output and raw algorithm negotiation evidence.

The negotiated mechanism was a hybrid construction rather than conventional finite-field Diffie-Hellman alone.

### What Is X25519?

X25519 is an elliptic-curve Diffie-Hellman mechanism used for key agreement.

### What Is ChaCha20-Poly1305?

It is an authenticated-encryption construction.

ChaCha20 provides confidentiality, while Poly1305 provides message authentication protection.

Both supplied captures negotiated this encryption mechanism.

### What Does NEWKEYS Mean?

It indicates the transition to using the negotiated cryptographic protection for subsequent SSH messages in the applicable direction.

### Could Wireshark Directly Display the Authentication Failure?

Not normally in plaintext.

SSH authentication occurs after encryption has been established.

The actual authentication failure was established through verbose client diagnostics and server logs.

### Why Did Both Captures Show Successful Encryption?

SSH transport negotiation and user authentication are separate stages.

Both connections established encryption before the user authentication outcome was determined.

### Why Did the Successful Capture Contain More Packets?

The successful capture contained substantially more encrypted communication, consistent with the documented remote shell session.

However, packet count alone does not independently prove successful authentication.

### Why Did Neither Capture Contain TCP Resets?

An SSH authentication failure does not necessarily require abrupt TCP termination.

Both captured connections ended through orderly FIN/ACK exchanges.

### How Did You Verify That Authentication Was Restored?

I repeated the original SSH connection and successfully reached the remote shell.

The server logs also recorded Accepted publickey and session opened.

### Why Did You Execute hostname?

I wanted to confirm that the remote shell was connected to the intended server.

The output identified ubuntu-server02.

### Why Is This Ticket Relevant to NOC Work?

It demonstrates how to distinguish network reachability, TCP connection establishment, service negotiation, encryption, and authentication failures.

These distinctions help prevent unnecessary escalation or unrelated network changes.

### Why Is This Ticket Relevant to Technical Support?

It demonstrates structured diagnostics, configuration inspection, root-cause isolation, controlled remediation, and verification of the original user workflow.

### Why Is This Ticket Relevant to Linux Administration?

It demonstrates OpenSSH troubleshooting, authentication log interpretation, authorized-key configuration, remote shell verification, and preservation of secure authentication practices.

### Why Is This Ticket Relevant to Security Operations?

It demonstrates public-key authentication concepts, cryptographic negotiation analysis, authentication log correlation, and the limitations of encrypted network traffic inspection.

It also reinforces the importance of distinguishing an authentication configuration failure from an unsupported claim of malicious activity.

---

## 28. Skills Demonstrated

### Network Troubleshooting

- Network reachability verification.
- TCP service reachability analysis.
- Transport-layer connection verification.
- Network versus authentication failure isolation.
- TCP handshake interpretation.
- TCP connection termination analysis.

### Linux Administration

- OpenSSH client diagnostics.
- SSH authentication troubleshooting.
- Server-side authentication log inspection.
- Authorized-key file inspection.
- File restoration using mv.
- Remote administrative shell verification.
- Remote hostname verification.

### Authentication and Security

- Public-key authentication concepts.
- Authorized-key configuration troubleshooting.
- Server host-key versus user-key differentiation.
- Authentication failure-stage identification.
- Secure authentication configuration preservation.
- Authentication log correlation.

### SSH Protocol Analysis

- SSH identification exchange analysis.
- KEXINIT message interpretation.
- Hybrid key exchange identification.
- ED25519 host-key structure identification.
- ChaCha20-Poly1305 encryption interpretation.
- NEWKEYS transition analysis.
- Encrypted communication interpretation.

### Packet Analysis

- Wireshark protocol inspection.
- TCP flag interpretation.
- Bidirectional communication analysis.
- TCP source-port identification.
- SSH transport negotiation verification.
- Orderly TCP connection closure verification.
- Correlation of encrypted traffic with host-level evidence.

### Subsequent Portfolio Evidence Verification

- Direct raw PCAP inspection.
- Complete packet-count reconciliation.
- TCP flag distribution verification.
- Directional packet-count verification.
- SSH identification string verification.
- KEXINIT algorithm list inspection.
- SSH message identifier verification.
- Public host-key structure inspection.
- Encryption transition verification.
- Capture timing verification.
- Original packet capture preservation.

These subsequent evidence-verification activities are distinguished from the original guided troubleshooting exercise.

### IT Operations

- Structured troubleshooting methodology.
- Evidence-based root-cause analysis.
- Controlled corrective changes.
- Post-resolution verification.
- Technical troubleshooting ticket documentation.
- Evidence confidentiality and integrity awareness.

---

## 29. Portfolio Evidence

The original guided portfolio evidence document contains four numbered screenshots associated with this ticket.

### Screenshot #5 — SSH Public-Key Authentication Failure

This exhibit demonstrates:

- Verbose SSH client diagnostics.
- Successful connection to the SSH server.
- Server host-key verification.
- Negotiated hybrid key exchange.
- An offered ED25519 user public key.
- Exhaustion of available authentication methods.
- Permission denied (publickey).

### Evidence Attribution

The screenshot establishes that the connection progressed to user authentication before failing.

Messages concerning unavailable optional identity files are not independently established as the root cause.

The missing authorized-key file was identified through subsequent server-side inspection.

---

### Screenshot #6 — Successful SSH Session Verification

This exhibit demonstrates:

- Successful remote SSH access.
- Remote shell establishment.
- Execution of hostname.
- Output identifying ubuntu-server02.
- Clean session exit.

### Evidence Attribution

The successful remote shell establishes that the original administrative workflow was restored.

The hostname command verifies access to the expected remote system.

---

### Screenshot #7 — SSH Failure Packet Analysis

This exhibit demonstrates:

- SSH identification exchange.
- SSH key exchange.
- Transition to negotiated encryption keys.
- Encrypted bidirectional communication.
- SSHv2 communication using ChaCha20-Poly1305.

### Corrected Algorithm Attribution

Wireshark labels certain key exchange packets as Diffie-Hellman messages.

The negotiated hybrid algorithm is:

```text
sntrup761x25519-sha512@openssh.com
```

The specific algorithm is supported by Screenshot #5 and the supplied raw packet capture.

The SSH display filter does not show every TCP packet associated with the connection.

The complete failure capture contains 26 packets.

### Evidence Limitation

The encrypted packet evidence does not independently reveal the plaintext authentication failure.

The actual failure is established by the client diagnostics and server authentication logs.

---

### Screenshot #8 — Successful Encrypted SSH Session Verification

This exhibit demonstrates:

- Successful SSH negotiation.
- Continued encrypted bidirectional communication.
- Traffic consistent with the documented authenticated shell session.

The complete successful capture contains 472 packets.

### Evidence Attribution

The packet evidence complements the successful remote shell documented in Screenshot #6.

The encrypted traffic does not independently expose the remote commands or establish the authentication outcome without corresponding host-level evidence.

---

### Raw Evidence Files

- `Scenario_03_SSH_Authentication_Failure(1).pcap`
- `Scenario_03_SSH_Authentication_Success(1).pcap`

### Evidence Summary

| Evidence | Supported Observation |
|---|---|
| Guided Incident Documentation | Troubleshooting sequence |
| Screenshot #5 | Public-key authentication failure |
| Screenshot #6 | Successful remote shell |
| Screenshot #7 | Failed-attempt SSH negotiation |
| Screenshot #8 | Continued encrypted communication |
| Failure PCAP | Complete 26-packet sequence |
| Success PCAP | Complete 472-packet sequence |
| Both PCAPs | Successful TCP handshakes |
| Both PCAPs | Hybrid SSH key exchange |
| Both PCAPs | ChaCha20-Poly1305 encryption |
| Both PCAPs | Orderly TCP connection closure |
| Server Authentication Logs | Authentication outcomes |

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Documentation | Reviewed |
| Repository Markdown | Reviewed and reconciled |
| Screenshots #5–8 | Previously visually reviewed |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Total Packet Records | 498 — verified |
| Final Repository Evidence Placement | Pending verification |

The original supplied PCAPs remain available within the corrected master archive.

No unverified GitHub evidence download path is provided.

---

## 30. Source Documentation

This ticket is supported by the following corrected Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

### Raw Evidence Sources

- `Scenario_03_SSH_Authentication_Failure(1).pcap`
- `Scenario_03_SSH_Authentication_Success(1).pcap`

### Guided Incident Documentation

The guided incident document establishes:

- Successful network connectivity.
- Successful TCP port 22 connectivity.
- Verbose SSH client diagnostics.
- Public-key authentication failure.
- Server-side pre-authentication log evidence.
- Successful SSH key exchange.
- Encrypted SSH communication.
- Missing authorized_keys file.
- Exact authorized-key restoration command.
- Successful subsequent authentication.
- Accepted publickey and session opened log evidence.

### Guided Portfolio Evidence Documentation

The portfolio evidence document establishes:

- Screenshot #5 — SSH Public-Key Authentication Failure.
- Screenshot #6 — Successful SSH Session Verification.
- Screenshot #7 — SSH Failure Packet Analysis.
- Screenshot #8 — Successful Encrypted SSH Session Verification.
- Specific hybrid key exchange identification.
- ChaCha20-Poly1305 encryption.
- Successful remote hostname verification.
- Clean remote session exit.
- The distinction between packet evidence and host-level authentication evidence.

### Subsequent Raw PCAP Verification

The supplied captures independently establish:

- Complete packet counts.
- TCP communication endpoints.
- TCP source ports.
- TCP flag distributions.
- Directional packet distributions.
- Successful TCP handshakes.
- SSH identification strings.
- KEXINIT algorithm lists.
- Hybrid key exchange negotiation.
- ED25519 public host-key structure.
- ChaCha20-Poly1305 encryption negotiation.
- Compression algorithm selection.
- SSH message identifiers.
- NEWKEYS transitions.
- Encrypted communication.
- Capture durations.
- Orderly TCP termination.
- Absence of TCP resets.

General protocol explanations, supplementary diagnostic commands, additional display filters, and interview preparation material are distinguished from explicitly documented troubleshooting actions.

---

## 31. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-005 — SSH Encrypted Traffic](../foundational-exercises/FND-005-ssh-encrypted-traffic.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [Linux and Wireshark Troubleshooting](../README.md)

### Relationship to FND-005

FND-005 demonstrates foundational SSH negotiation and encrypted traffic analysis.

INC-003 applies those concepts to a guided troubleshooting ticket involving unsuccessful public-key authentication despite successful transport negotiation.

Both exercises reinforce the distinction between visible SSH transport behavior and encrypted authentication or application contents.

### Relationship to INC-001

INC-001 demonstrates TCP connection timeout, connection refusal, and successful transport-layer communication.

INC-003 demonstrates a different failure condition in which the TCP connection succeeds but user authentication fails.

### Relationship to INC-002

INC-002 demonstrates that successful IP connectivity does not establish successful DNS resolution.

INC-003 applies the same layered troubleshooting principle by demonstrating that successful TCP connectivity does not establish successful SSH authentication.

The foundational exercises and guided troubleshooting tickets remain separately classified.

---

## 32. Scope and Limitations

This ticket represents completed guided troubleshooting within a controlled Linux homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by Original Documentation

- Successful network connectivity.
- Successful TCP port 22 connectivity.
- Failed public-key authentication.
- Verbose SSH client diagnostics.
- Server-side pre-authentication log evidence.
- Missing authorized_keys file.
- Restoration of the original authorized-key file.
- Successful subsequent public-key authentication.
- Successful remote shell access.
- Remote hostname verification.
- Successful server authentication log indicators.

### Established by Supplied Raw PCAPs

- Twenty-six failure packet records.
- Four hundred seventy-two success packet records.
- Successful TCP connection establishment.
- Client source ports 43940 and 58488.
- Complete TCP flag distributions.
- Directional packet distributions.
- SSH identification strings.
- KEXINIT algorithm preferences.
- Hybrid key exchange negotiation.
- ED25519 server host-key structure.
- ChaCha20-Poly1305 encryption negotiation.
- No negotiated compression.
- NEWKEYS transitions.
- Encrypted bidirectional communication.
- Capture durations.
- Orderly TCP connection termination.
- No captured TCP reset packets.

### Not Independently Established

The available evidence does not independently establish:

- Exact historical initial connectivity commands.
- Exact historical journal inspection commands.
- Exact historical directory inspection commands.
- Exact commands used to save the supplied PCAPs.
- Complete original authentication log transcripts.
- Exact authentication timestamps.
- Exact encrypted authentication message boundaries.
- Plaintext encrypted authentication messages.
- Plaintext remote shell commands within the PCAPs.
- Independent mathematical verification of cryptographic signatures.
- Independent mathematical validation of every packet checksum.
- Incorrect SSH file permissions as the root cause.
- SSH service restart during the repair.
- SSH key regeneration during the repair.
- Firewall modification during the repair.
- Authentication policy changes during the repair.
- Isolated network latency.
- Exact authentication processing duration.
- Long-term SSH service availability.
- Current live SSH configuration.
- Production SSH service performance.
- Malicious modification of the authorized-key file.
- Unauthorized access or system compromise.
- Byte-for-byte equivalence with separately retained historical captures.

The supplied PCAPs were directly inspected during subsequent portfolio verification.

The original Wireshark exercise was not repeated.

Encrypted SSH traffic was not decrypted.

Supplementary diagnostic commands, protocol explanations, and interview preparation material do not represent additional completed troubleshooting activities.

---

## 33. Final Status

| Category | Status |
|---|---|
| Ticket Status | Completed — Resolution Verified |
| Classification | Guided Troubleshooting |
| Environment | Controlled Linux Homelab |
| Root Cause | Missing Authorized-Key File |
| Network Connectivity | Operational |
| TCP Port 22 | Operational |
| SSH Transport Negotiation | Successful |
| Authorized-Key File Restoration | Completed |
| Public-Key Authentication | Restored |
| Remote Administrative Shell | Established |
| Remote Hostname | ubuntu-server02 |
| Server Authentication Logs | Successful authentication documented |
| Failure PCAP | Available and verified |
| Success PCAP | Available and verified |
| Original PCAP Integrity | Preserved |
| Failure Packet Count | 26 — verified |
| Success Packet Count | 472 — verified |
| Hybrid Key Exchange | Verified |
| ED25519 Host-Key Structure | Verified |
| ChaCha20-Poly1305 Encryption | Verified |
| NEWKEYS Transitions | Verified |
| TCP Resets | 0 in both captures |
| Repository Evidence Publication | Pending final verification |

### Technical Outcome

The missing authorized-key file was identified as the underlying cause of the SSH public-key authentication failure.

Network connectivity, TCP connection establishment, SSH transport negotiation, and encryption remained operational.

Restoring the original authorized-key file allowed the affected account to authenticate successfully.

The subsequent remote shell, hostname verification, and server authentication logs established that legitimate remote administrative access was restored.

The supplied packet captures independently confirm successful TCP and SSH transport negotiation during both the failed and successful authentication attempts.

They also establish the negotiated hybrid key exchange, encryption transitions, continued encrypted communication, and orderly TCP connection termination.

This ticket demonstrates structured, evidence-based troubleshooting across network connectivity, transport-layer communication, cryptographic negotiation, user authentication, Linux configuration, and remote administrative access.

It represents a completed guided homelab troubleshooting ticket rather than an independent or production incident.
