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
| Tools | Linux CLI, OpenSSH, Linux Authentication Logs, Wireshark |

This guided troubleshooting exercise demonstrates a structured investigation of an SSH public-key authentication failure despite operational network connectivity and successful SSH transport negotiation.

The investigation combines verbose SSH client diagnostics, server-side authentication log analysis, authorized-key file inspection, encrypted network traffic analysis, corrective file restoration, and post-resolution remote access verification.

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

The two virtual machines communicate through the same private IPv4 subnet.

TCP port 22 represents the SSH service configuration used during this particular guided troubleshooting exercise.

---

## 1. Reported Issue

An administrator could reach Server02 from Server01 but could no longer establish the expected SSH session.

The connection reached the SSH service and progressed through protocol negotiation before failing with the following authentication error:

```text
Permission denied (publickey).
```

The troubleshooting objectives were to:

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

The failure occurred after initial network connectivity and SSH protocol negotiation.

These observations justified further investigation of the authentication process rather than immediately modifying network configuration or restarting the SSH service.

---

## 3. Troubleshooting and Investigation

### Step 1 — Network and SSH Service Reachability

The original guided troubleshooting documentation established that:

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

For similar incidents, IP configuration and route verification should be performed before investigating higher-layer failures.

Corresponding supplementary diagnostic commands are included later in this ticket.

---

### Step 2 — Verbose SSH Client Diagnostics

Verbose SSH diagnostics were used on Server01 to identify the stage at which the connection failed.

The original guided troubleshooting document explicitly identifies the use of:

```bash
ssh -v
```

This is the documented command reference rather than a complete standalone connection command.

A complete command corresponding to the documented account and destination is:

```bash
ssh -v labadmin@192.168.50.20
```

This complete command is reconstructed from the documented lab environment rather than reproduced from an exact original command transcript.

### Command Breakdown

| Component | Purpose |
|---|---|
| `ssh` | Execute the OpenSSH client |
| `-v` | Enable verbose diagnostic output |
| `labadmin` | Specify the remote administrative account |
| `192.168.50.20` | Specify Server02 as the destination |

### Observed Result

The verbose SSH diagnostics showed that:

- The client successfully contacted Server02.
- SSH protocol negotiation progressed successfully.
- The connection reached the public-key authentication stage.
- The available public-key authentication methods were exhausted.
- Authentication failed.

The client reported:

```text
Permission denied (publickey).
```

This established that the failure occurred during authentication rather than initial TCP connection establishment.

---

### Step 3 — Server-Side Authentication Log Inspection

The SSH authentication logs on Server02 were inspected.

The documented log evidence identified:

| Parameter | Observed Value |
|---|---|
| Connection Source | 192.168.50.10 |
| Affected Account | labadmin |
| Authentication Outcome | Unsuccessful |
| Log Indicator | [preauth] |
| Connection Behavior | Closed during authentication |

The server-side logs supported the client-side observation that the authentication process did not complete successfully.

The `[preauth]` indicator identifies an event occurring before successful authentication.

It does not independently establish the specific reason authentication failed.

Further inspection of the affected account's SSH configuration and authorized-key file was therefore necessary.

The exact log inspection command is not recorded in the original guided troubleshooting document.

---

### Step 4 — TCP and SSH Packet Analysis

The network traffic associated with the failed SSH connection was analyzed in Wireshark.

The original guided troubleshooting document confirms the following observations:

- Successful TCP three-way handshake.
- Successful SSH protocol exchange.
- Diffie-Hellman key exchange.
- Establishment of encryption.
- Encrypted SSHv2 traffic between both servers.
- Use of chacha20-poly1305@openssh.com.

### Documented Protocol Progression

| Stage | Observed Result |
|---|---|
| TCP Connection Establishment | Successful |
| SSH Protocol Exchange | Successful |
| SSH Key Exchange | Successful |
| SSH Encryption Establishment | Successful |
| Encrypted SSH Communication | Observed |
| User Public-Key Authentication | Failed according to host-level evidence |

The packet analysis established that the underlying TCP connection and SSH transport negotiation were operational.

The authentication failure occurred after encryption had been established.

Ordinary Wireshark inspection of encrypted SSH traffic does not normally reveal the plaintext authentication messages.

The packet observations were therefore correlated with verbose SSH client diagnostics and server-side authentication logs.

---

### Step 5 — Authorized-Key File Inspection

The affected account's SSH directory was inspected on Server02:

```text
~/.ssh/
```

The investigation established that the expected authorized-key file was missing:

```text
~/.ssh/authorized_keys
```

The `authorized_keys` file normally contains public keys permitted to authenticate to the associated account under the applicable OpenSSH configuration.

Its absence prevented Server02 from authorizing Server01's public key through the expected authentication configuration.

### Documented Findings

| Parameter | Observed Condition |
|---|---|
| Affected Account | labadmin |
| Affected Device | Server02 |
| Expected File | ~/.ssh/authorized_keys |
| File Condition | Missing |
| Authentication Impact | Expected public key could not be authorized |

The exact directory inspection commands are not recorded in the original guided troubleshooting document.

The documented investigation identified the missing authorized-key file rather than a network connectivity failure, unavailable SSH listener, or unsuccessful SSH key exchange.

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

- Server01 retained network connectivity to Server02.
- TCP port 22 accepted the connection.
- The TCP three-way handshake completed successfully.
- SSH protocol exchange and key exchange succeeded.
- Encrypted SSH traffic was observed.
- Verbose SSH diagnostics reported Permission denied (publickey).
- Server02 logged the connection closing during authentication.
- The expected authorized-key file was missing.
- Restoring the authorized-key file enabled successful authentication.

### Root Cause Classification

| Category | Finding |
|---|---|
| Network Connectivity | Operational |
| TCP Service Availability | Operational |
| SSH Transport Negotiation | Operational |
| SSH Encryption | Established |
| User Public-Key Authentication | Failed |
| Authorized-Key File | Missing |
| Primary Root Cause | Missing authorized_keys file |

The combined host-level and packet-level evidence established that the failure was authentication-related.

The investigation did not establish a network outage or complete SSH service outage.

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
| `mv` | Move or rename the specified file |
| `~/.ssh/authorized_keys.scenario03` | Specify the existing scenario-specific authorized-key file |
| `~/.ssh/authorized_keys` | Restore the expected authorized-key filename |

The command restored the authorized-key file to the location expected by the affected account's SSH authentication configuration.

The command must be executed in the context of the affected labadmin account so that the home-directory references identify the intended files.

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

No additional corrective actions are attributed to the original exercise.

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

### Authentication Verification Results

| Verification Item | Result |
|---|---|
| Subsequent SSH Connection | Successful |
| Public-Key Authentication | Successful |
| Remote Administrative Shell | Established |
| Remote Hostname | ubuntu-server02 |
| Expected Destination System | Verified |

---

## 7. Server-Side Post-Resolution Log Verification

Server02's authentication logs were inspected following the successful SSH connection.

The original guided troubleshooting document records the following log indicators:

```text
Accepted publickey
```

```text
session opened
```

These indicators provided server-side confirmation of successful public-key authentication and session establishment.

### Authentication Log Comparison

| Verification Item | Before Resolution | After Resolution |
|---|---|---|
| Authentication Attempt | Observed | Observed |
| Authentication Outcome | Failed | Successful |
| Pre-authentication Closure | Documented | Not part of the documented successful outcome |
| Accepted Public Key | Not established | Documented |
| Session Opened | Not established | Documented |
| Remote Shell Access | Unavailable | Restored |

The original documentation records these log indicators rather than complete authentication log transcripts.

Exact timestamps, process identifiers, key fingerprints, and complete log messages are not reconstructed as verified observations.

The successful client-side connection, remote shell verification, and server-side authentication logs collectively established the successful resolution.

---

## 8. Wireshark Packet Analysis

The original guided troubleshooting document records packet observations associated with both the failed authentication attempt and the successful SSH session.

### Stage 1 — Failed Public-Key Authentication

| Observed Event | Result |
|---|---|
| TCP Three-Way Handshake | Successful |
| SSH Protocol Exchange | Successful |
| SSH Key Exchange | Successful |
| Encryption Establishment | Successful |
| Encrypted Bidirectional Traffic | Observed |
| Public-Key Authentication | Failed according to client and server diagnostics |
| Remote Administrative Shell | Not established |

### Conceptual Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:22

    SYN -------------------------->

        <------------------ SYN, ACK

    ACK -------------------------->

    SSH protocol negotiation <---->

    SSH key exchange <------------>

    Encrypted SSH communication <->

    Public-key authentication fails
    (confirmed by host-level evidence)
```

This diagram represents the documented protocol progression.

It does not reproduce exact packet ordering, individual SSH message boundaries, TCP termination behavior, or capture-specific timestamps.

---

### Stage 2 — Successful Public-Key Authentication

Following the authorized-key file restoration, the successful Wireshark capture showed continued encrypted bidirectional SSH communication.

| Verification Item | Documented Result |
|---|---|
| Subsequent SSH Connection | Successful |
| Public-Key Authentication | Confirmed through host-level evidence |
| Remote Administrative Shell | Established |
| Encrypted Bidirectional SSH Traffic | Observed |
| Server Authentication Logs | Successful authentication and session establishment documented |

### Conceptual Successful Communication Flow

```text
Server01                         Server02
192.168.50.10                    192.168.50.20:22

    TCP connection established

    SSH transport negotiation

    Encrypted SSH communication <->

    Public-key authentication succeeds
    (confirmed by host-level evidence)

    Remote administrative shell opens

    Continued encrypted SSH traffic <->
```

The successful packet capture supported the documented restoration of encrypted SSH communication.

The actual authentication outcome was established through client diagnostics, remote shell access, hostname verification, and server-side logs.

---

## 9. TCP Three-Way Handshake Analysis

The failed authentication capture demonstrated a successful TCP three-way handshake.

### Documented TCP Progression

| Stage | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Initiate TCP connection establishment |
| 2 | SYN, ACK | Acknowledge the client's SYN and synchronize the server's sequence number |
| 3 | ACK | Complete TCP connection establishment |

A successful TCP handshake established that transport-layer communication was operational.

It did not independently establish that SSH authentication would succeed.

### Sequence and Acknowledgment Principles

A TCP SYN consumes one sequence number.

For a conventional handshake without application data in the SYN segments:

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

This example illustrates standard TCP sequence and acknowledgment behavior.

Exact sequence numbers, acknowledgment numbers, source ports, TCP payload lengths, and individual packet measurements require original PCAP verification.

---

## 10. SSH Protocol Identification and Negotiation

SSH protocol negotiation occurs after the underlying TCP connection is established.

### SSH Identification Exchange

SSH endpoints exchange protocol identification information before establishing encrypted SSH transport.

A general SSH identification string follows this structure:

```text
SSH-protocolversion-softwareversion
```

The identification exchange can reveal information about the SSH protocol and advertised software implementation.

The original guided troubleshooting document establishes successful SSH protocol exchange.

Exact OpenSSH identification strings, software package versions, identification string lengths, and associated packet numbers require original capture verification.

---

### SSH Algorithm Negotiation

SSH endpoints negotiate cryptographic parameters used to establish and protect the connection.

These parameters can include:

- Key exchange algorithms.
- Server host-key algorithms.
- Encryption algorithms.
- Message authentication algorithms.
- Compression algorithms.

The SSH_MSG_KEXINIT message communicates supported algorithm preferences.

The negotiated algorithms depend on the compatible preferences advertised by both endpoints.

Successful algorithm negotiation does not independently establish successful user authentication.

---

## 11. SSH Key Exchange Analysis

The original guided troubleshooting document identifies Diffie-Hellman key exchange during the failed authentication connection.

SSH key exchange establishes shared cryptographic material used to protect subsequent communication.

It is distinct from the public-key authentication process used to authorize the remote administrative account.

### Historical Supplementary Algorithm Analysis

The original repository Markdown included detailed supplementary observations involving:

| Component | Historical Repository Value |
|---|---|
| Key Exchange Algorithm | sntrup761x25519-sha512@openssh.com |
| Server Host-Key Algorithm | ssh-ed25519 |
| Encryption Algorithm | chacha20-poly1305@openssh.com |
| Compression Algorithm | none |

The primary source explicitly supports the use of chacha20-poly1305@openssh.com during the documented failed authentication connection.

The exact hybrid key exchange algorithm, host-key algorithm, compression settings, and negotiated parameters in each direction and capture require separate raw PCAP verification.

### Hybrid Key Exchange Context

The sntrup761x25519-sha512@openssh.com algorithm combines Streamlined NTRU Prime with X25519 elliptic-curve Diffie-Hellman.

This hybrid construction combines post-quantum and classical key exchange mechanisms.

This explanation is supplementary cryptographic context.

It does not establish that the exact algorithm was independently verified in either original capture during the current documentation review.

---

## 12. SSH Message Types and Encryption Establishment

### Common SSH Transport Message Types

| Message | Numeric Code | Purpose |
|---|---|---|
| SSH_MSG_KEXINIT | 20 | Exchange supported algorithm preferences |
| SSH_MSG_NEWKEYS | 21 | Indicate transition to newly negotiated cryptographic protection |

Some SSH key exchange methods also use message codes 30 and 31 for method-specific initialization and reply messages.

The exact interpretation of these codes depends on the negotiated key exchange method.

They should not be treated as universally identical messages across all SSH key exchange algorithms.

### NEWKEYS Interpretation

SSH_MSG_NEWKEYS indicates that subsequent messages sent in the corresponding direction will use the newly negotiated cryptographic parameters.

Each endpoint transitions to the new protection according to the SSH transport protocol.

The original guided troubleshooting document confirms that encryption was established.

Exact NEWKEYS packet numbers, message lengths, TCP payload boundaries, and per-direction transition details require original capture verification.

### TCP and SSH Message Boundaries

TCP provides a byte-stream transport service.

An individual TCP segment does not necessarily correspond to a single SSH protocol message.

An SSH message may span multiple TCP segments, and a TCP segment may contain data associated with multiple SSH messages.

Matching message lengths across different connections do not establish identical cryptographic values or encrypted contents.

These are supplementary protocol explanations rather than independently verified packet-specific observations.

---

## 13. SSH Encryption and Authentication Analysis

### Documented Encryption Algorithm

The original guided troubleshooting document identifies:

```text
chacha20-poly1305@openssh.com
```

ChaCha20-Poly1305 provides authenticated encryption.

| Component | General Purpose |
|---|---|
| ChaCha20 | Provides encryption to protect confidentiality |
| Poly1305 | Provides message authentication protection |

Authenticated encryption combines confidentiality and integrity protection.

For this SSH authenticated-encryption construction, authentication protection is incorporated into the encryption mechanism rather than provided by a separately applied conventional SSH MAC.

The exact algorithm negotiation in each direction and both captures requires original packet verification.

---

### Server Host-Key Authentication

SSH server host keys allow clients to authenticate the server according to the client's trust configuration.

Server host-key authentication is distinct from user public-key authentication.

A server public host key is not the server's private host key.

Public host-key material may be visible during initial SSH key exchange, depending on the negotiated method and capture context.

Its exact presence and representation in these particular captures require original packet inspection.

---

### User Public-Key Authentication

Public-key authentication generally requires the client to demonstrate possession of the private key corresponding to an authorized public key.

The client's private key is not transmitted to the server as part of normal SSH public-key authentication.

The server evaluates the authentication attempt according to its authorized-key configuration and applicable authentication policies.

In this controlled exercise, the expected authorized-key file was missing.

The failure was corrected by restoring that file.

---

### Encrypted Authentication Traffic

SSH user authentication ordinarily occurs after encrypted transport has been established.

Consequently, ordinary packet inspection cannot normally reveal the plaintext contents of encrypted authentication messages.

The presence of encrypted SSH traffic does not independently establish whether user authentication succeeded or failed.

Host-level diagnostics remain necessary for determining the authentication outcome.

---

## 14. TCP Connection Termination and Capture Timing

### TCP Connection Termination

TCP endpoints may use FIN and ACK flags to perform orderly connection termination.

TCP resets can indicate connection rejection or abrupt termination, depending on the surrounding connection state.

An SSH authentication failure can be followed by orderly TCP connection closure.

The original guided troubleshooting document confirms that the failed connection closed during authentication.

It does not establish the exact TCP FIN and ACK sequence or total reset count.

Those details require original PCAP verification.

---

### Packet Timing

Packet timestamps can support measurements such as:

- TCP connection establishment duration.
- SSH identification exchange intervals.
- SSH key exchange intervals.
- Observed encrypted communication duration.
- First-to-last captured packet duration.

These measurements depend on the capture location, timestamp resolution, packet correlation, and capture boundaries.

They do not independently establish one-way network latency or isolated SSH authentication processing time.

---

### Historical Supplementary Packet Analysis

The original repository Markdown contained detailed supplementary comparisons between the failed and successful SSH captures.

These comparisons included:

- Total packet counts.
- Directional packet counts.
- TCP flag inventories.
- Client source ports.
- Exact capture durations.
- SSH identification string lengths.
- SSH key exchange message lengths.
- TCP payload lengths.
- Individual packet timestamps.
- Connection termination sequences.
- Encrypted traffic volume.

The historical numerical relationships were internally consistent during the documentation audit.

However, the original PCAP files are required to independently verify the underlying measurements.

Increased encrypted packet volume alone does not prove successful authentication or identify the commands executed within an SSH session.

---

## 15. Failed and Successful Connection Comparison

| Characteristic | Failed Authentication | Successful Authentication |
|---|---|---|
| Source Device | Server01 | Server01 |
| Destination Device | Server02 | Server02 |
| Destination TCP Port | 22 | 22 |
| Basic Network Connectivity | Operational | Operational |
| SSH Service Reachability | Operational | Operational |
| TCP Connection Establishment | Successful | Successful SSH connection documented |
| SSH Protocol Negotiation | Successful | Successful SSH session documented |
| SSH Encryption | Established | Encrypted communication observed |
| Expected Authorized-Key File | Missing | Restored |
| User Public-Key Authentication | Failed | Successful |
| Server Authentication Logs | Pre-authentication closure | Accepted publickey and session opened |
| Remote Administrative Shell | Not established | Established |
| Remote Hostname Verification | Not applicable | ubuntu-server02 |
| Exact TCP Termination Sequence | Requires PCAP verification | Requires PCAP verification |

The comparison demonstrates that network connectivity and encrypted SSH transport can remain operational while user authentication fails.

The documented corrective action restored the affected authentication configuration without requiring a documented network or SSH transport repair.

---

## 16. Wireshark Display Filters

The following twelve filters provide supplementary references for analyzing SSH and TCP communication.

| Display Filter | Purpose |
|---|---|
| `ssh` | Display traffic decoded as SSH |
| `tcp.port == 22` | Display TCP traffic involving port 22 |
| `ip.addr == 192.168.50.10 && ip.addr == 192.168.50.20` | Display IPv4 traffic involving both lab servers |
| `tcp.port == 22 && ip.src == 192.168.50.10 && ip.dst == 192.168.50.20` | Display client-to-server SSH-related TCP traffic |
| `tcp.port == 22 && ip.src == 192.168.50.20 && ip.dst == 192.168.50.10` | Display server-to-client SSH-related TCP traffic |
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 0` | Display initial SYN packets and retransmitted SYN packets without ACK |
| `tcp.port == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 1` | Display TCP SYN/ACK packets |
| `ssh.message_code == 20` | Display decoded SSH KEXINIT messages |
| `ssh.message_code == 21` | Display decoded SSH NEWKEYS messages |
| `tcp.port == 22 && tcp.len > 0` | Display TCP segments involving port 22 that contain payload data |
| `tcp.port == 22 && tcp.flags.fin == 1` | Display TCP/22 packets with the FIN flag set |
| `tcp.port == 22 && tcp.flags.reset == 1` | Display TCP/22 packets with the RST flag set |

These filters are supplementary analysis references.

The original guided troubleshooting document does not explicitly identify the execution of any particular Wireshark display filter.

Their inclusion does not imply that all twelve filters were executed during the original exercise.

### Individual Connection Isolation

For captures containing multiple SSH connections, Wireshark's Follow TCP Stream functionality can be used to isolate an individual TCP connection.

The applicable TCP stream index must be identified from the capture being analyzed.

Exact client source ports and TCP stream indices should not be assumed across separate captures.

### Filter Interpretation

SSH-specific filters depend on successful protocol dissection and the availability of the corresponding unencrypted protocol fields.

The SSH message-code filters cannot normally reveal the plaintext contents of encrypted authentication or session messages.

Display filters change which recorded packets are displayed without modifying the original capture.

---

## 17. Supplementary Linux Diagnostic Commands

The following commands provide additional diagnostic options for similar SSH authentication incidents.

| Diagnostic Command | Purpose |
|---|---|
| `ip addr show` | Verify local IP configuration |
| `ip route get 192.168.50.20` | Inspect the selected route toward Server02 |
| `nc -zv -w 3 192.168.50.20 22` | Test TCP/22 connection availability |
| `ssh -v labadmin@192.168.50.20` | Inspect verbose SSH connection and authentication diagnostics |
| `systemctl status ssh` | Inspect SSH service status |
| `sudo ss -lntp 'sport = :22'` | Inspect listening TCP sockets on port 22 |
| `sudo journalctl -u ssh --no-pager -n 50` | Inspect recent SSH service logs |
| `ls -ld ~/.ssh` | Inspect SSH directory existence, ownership, and permissions |
| `ls -l ~/.ssh/authorized_keys` | Inspect authorized-key file existence, ownership, and permissions |
| `sudo sshd -T` | Inspect effective SSH daemon configuration |
| `sudo tcpdump -i enp0s8 -nn 'tcp port 22'` | Capture TCP traffic involving SSH port 22 |

These eleven commands provide supplementary diagnostic references across ten troubleshooting categories.

### Execution Context

Network path, TCP connectivity, and SSH client diagnostics should be performed from the initiating client when investigating client-to-server communication.

SSH service status, listener inspection, server-side logs, and effective daemon configuration should be inspected on the destination server.

SSH directory and authorized-key file inspection should be performed in the context of the affected account.

The packet capture command should be executed on the appropriate system and interface for the intended observation point.

### Effective SSH Configuration

The `sshd -T` command displays effective SSH daemon configuration.

Account-specific or connection-specific Match conditions may require additional connection parameters to evaluate the configuration applicable to a particular authentication attempt.

### Evidence Attribution

The original guided troubleshooting document explicitly records the use of verbose SSH diagnostics.

The complete SSH command shown in this section is reconstructed from the documented account and destination.

The remaining commands are supplementary references unless separately established by the original troubleshooting documentation.

---

## 18. Post-Resolution Verification

| Verification Item | Documented Result |
|---|---|
| Basic Network Connectivity | Operational |
| TCP/22 Availability | Successful |
| TCP Three-Way Handshake | Documented |
| SSH Protocol Exchange | Successful |
| SSH Key Exchange | Successful |
| SSH Encryption Establishment | Documented |
| Public-Key Authentication Failure | Confirmed |
| Missing Authorized-Key File | Identified |
| Authorized-Key File Restoration | Completed |
| Subsequent Public-Key Authentication | Successful |
| Remote Administrative Shell | Restored |
| Remote Hostname | ubuntu-server02 |
| Accepted publickey Log Indicator | Documented |
| session opened Log Indicator | Documented |
| Continued Encrypted SSH Communication | Documented |
| Exact TCP Connection Termination | Raw PCAP verification pending |

The combined client-side diagnostics, server-side authentication logs, authorized-key file inspection, and documented packet observations established that the original failure was authentication-related.

Successful authentication and remote administrative access were verified following the corrective action.

Exact packet-specific measurements remain subject to original capture verification.

---

## 19. Supplementary Security Considerations

### Confidentiality

SSH protects authentication and session data through encryption after key exchange.

However, the initial SSH identification exchange and algorithm negotiation can expose information about the advertised SSH implementation and supported cryptographic algorithms.

Network endpoint information and communication timing may also remain observable.

Server public host-key material may be visible during the initial key exchange.

A public host key is not a private key or authentication secret.

The original guided troubleshooting document establishes encrypted SSH communication.

The original packet captures require separate inspection before determining the exact information visible in their unencrypted protocol fields.

No claim is made that the captures have been independently verified as free of plaintext credentials, private keys, or other sensitive information.

No decryption of encrypted SSH application data is established by the original guided troubleshooting document.

---

### Integrity

The authorized-key file is a security-sensitive configuration component.

Unauthorized modification could potentially permit unintended remote access.

Accidental removal can prevent legitimate administrators from authenticating.

The documented controlled exercise involved a missing authorized-key file rather than an observed unauthorized key insertion or malicious modification.

The original authorized-key filename was restored using the documented corrective action.

The source confirms successful authentication after restoration.

It does not independently establish the file's cryptographic hash, complete contents, or binary integrity.

Original packet captures should be preserved as evidence.

Any sanitized or recreated publication artifact should be clearly identified and must not be represented as an unchanged original capture.

The binary integrity and preservation status of the original captures have not been independently established during the current documentation review.

---

### Availability

The missing authorized-key file prevented legitimate remote administrative access.

The underlying network and SSH transport remained operational.

This represented a controlled availability failure affecting the expected administrative authentication method rather than a complete network or SSH service outage.

Restoring the expected authorized-key file resolved the documented authentication failure.

---

### Recommended Improvements

In managed environments:

- Restrict access to SSH private keys.
- Maintain appropriate SSH directory and authorized-key file ownership.
- Maintain appropriate SSH directory and authorized-key file permissions.
- Review authorized public keys periodically.
- Remove obsolete or unauthorized keys through approved procedures.
- Monitor repeated authentication failures.
- Monitor unexpected authorized-key file changes.
- Maintain an approved administrative access recovery method.
- Preserve appropriate SSH server identity verification.
- Avoid enabling weaker authentication methods solely to bypass public-key authentication failures.

These recommendations are supplementary security considerations.

They are not presented as additional corrective actions performed during the original guided exercise.

The original screenshots and packet captures require confidentiality, integrity, and publication suitability review before public release.

---

## 20. Key Troubleshooting Findings

- Successful network connectivity does not establish successful SSH authentication.
- A successful TCP handshake confirms transport connectivity but not user authorization.
- SSH transport negotiation and user authentication are separate stages.
- SSH key exchange is distinct from user public-key authentication.
- Server host-key authentication is distinct from user public-key authentication.
- Verbose SSH diagnostics help identify the stage at which a connection fails.
- Server authentication logs provide context unavailable from ordinary encrypted packet inspection.
- A pre-authentication log indicator does not independently establish the precise root cause.
- A missing authorized-key file can prevent legitimate public-key authentication.
- Encrypted SSH traffic alone does not establish successful user authentication.
- TCP segment boundaries do not necessarily correspond to SSH message boundaries.
- Increased encrypted traffic volume does not independently prove successful authentication.
- Post-resolution verification should include actual remote shell access and server-side authentication evidence.
- Authentication failures should be corrected without unnecessarily weakening security controls.
- Packet-level conclusions should remain within the scope of the available evidence.

---

## 21. Skills Demonstrated

- Structured network and authentication troubleshooting.
- Linux remote administration.
- SSH public-key authentication troubleshooting.
- Verbose OpenSSH client diagnostics.
- Network connectivity and authentication failure isolation.
- Linux authentication log interpretation.
- Pre-authentication event interpretation.
- Authorized-key file inspection.
- Authorized-key file restoration.
- TCP connection behavior analysis.
- TCP three-way handshake analysis.
- SSH protocol exchange interpretation.
- SSH key exchange interpretation.
- Encrypted SSH traffic analysis.
- Wireshark packet analysis.
- Host-level and packet-level evidence correlation.
- Secure remote administrative access verification.
- Remote hostname verification.
- Evidence-based root-cause identification.
- Controlled corrective configuration changes.
- Post-resolution authentication verification.
- Structured troubleshooting ticket documentation.

### Supplementary Technical Analysis Topics

The ticket also includes supporting technical references covering:

- SSH algorithm negotiation.
- SSH protocol identification strings.
- Hybrid cryptographic key exchange.
- Server host-key authentication.
- Authenticated encryption.
- SSH KEXINIT and NEWKEYS messages.
- TCP sequence and acknowledgment principles.
- TCP connection termination.
- SSH message and TCP segment boundaries.
- Packet timing interpretation.
- SSH confidentiality, integrity, and availability considerations.

These supplementary topics are distinguished from packet-specific observations established by the original guided troubleshooting documentation.

---

## 22. Portfolio Evidence

| Evidence | Description |
|---|---|
| Screenshot #5 | SSH Public-Key Authentication Failure |
| Screenshot #6 | Successful SSH Session Verification |
| Screenshot #7 | SSH Failure Packet Analysis |
| Screenshot #8 | Successful Encrypted SSH Session Verification |
| `Scenario_03_SSH_Authentication_Failure.pcap` | Failed authentication connection with successful TCP and SSH transport negotiation |
| `Scenario_03_SSH_Authentication_Success.pcap` | Successful SSH session with continued encrypted bidirectional communication |

The screenshot descriptions and numbering follow the original guided troubleshooting documentation.

The PCAP filenames follow the existing repository documentation.

### Evidence Verification Status

| Evidence Component | Status |
|---|---|
| Original Guided Troubleshooting Documentation | Reviewed |
| Repository Markdown | Reviewed and Updated |
| Screenshot #5 | Visual verification pending |
| Screenshot #6 | Visual verification pending |
| Screenshot #7 | Visual verification pending |
| Screenshot #8 | Visual verification pending |
| Failed SSH Authentication PCAP | Raw packet verification pending |
| Successful SSH Authentication PCAP | Raw packet verification pending |
| PCAP Confidentiality Review | Pending |
| PCAP Integrity Verification | Pending |
| PCAP Publication Suitability | Pending |

No standalone PCAP or PCAPNG files were present in the supplied master and repository ZIP archives during the current documentation review.

The current availability and contents of the original standalone capture files require separate verification.

The historical supplementary packet analysis remains preserved in the original repository Markdown contained in the supplied repository ZIP.

Screenshot and PCAP publication remain subject to the separate evidence verification process.

---

## 23. Source Documentation

This ticket is based on the original Homelab 2 documentation:

- `Wireshark_Guided_Incident_Documentation_FINAL.docx`

The original guided troubleshooting document establishes:

- The reported SSH public-key authentication failure.
- Operational network connectivity.
- Successful TCP/22 connection establishment.
- Verbose SSH client diagnostics.
- The Permission denied (publickey) error.
- The affected labadmin account.
- The server-side pre-authentication log indicator.
- Successful TCP three-way handshake.
- Successful SSH protocol exchange.
- Diffie-Hellman key exchange.
- Establishment of SSH encryption.
- Use of chacha20-poly1305@openssh.com.
- The missing authorized-key file.
- The documented authorized-key file restoration command.
- Successful subsequent public-key authentication.
- Successful remote administrative shell access.
- Remote hostname verification.
- Accepted publickey and session opened log indicators.
- Continued encrypted bidirectional SSH communication.
- Portfolio screenshot references #5 through #8.

Standard protocol explanations, reconstructed commands, supplementary diagnostic references, display filters, and security recommendations are distinguished from explicitly documented troubleshooting actions and packet observations.

Exact packet-specific measurements requiring raw PCAP verification are not presented as independently verified evidence.

---

## 24. Related Documentation

- [Guided Linux and Wireshark Troubleshooting](README.md)
- [Foundational Wireshark Exercises](../foundational-exercises/README.md)
- [FND-005 — SSH Encrypted Traffic](../foundational-exercises/FND-005-ssh-encrypted-traffic.md)
- [INC-001 — TCP Service Unreachable](INC-001-tcp-service-unreachable.md)
- [INC-002 — DNS Resolution Failure](INC-002-dns-resolution-failure.md)
- [Linux and Wireshark Troubleshooting](../README.md)

---

## 25. Final Status

**Ticket Status:** Completed — Resolution Verified

**Classification:** Guided Troubleshooting

**Environment:** Controlled Linux Homelab

**Root Cause:** Missing authorized_keys file for the labadmin account on Server02

**Basic Network Connectivity:** Operational

**TCP/22 Availability:** Operational

**SSH Transport Negotiation:** Successful

**SSH Encryption:** Established

**Authorized-Key File Restoration:** Completed

**Public-Key Authentication Restoration:** Successful

**Remote Administrative Shell:** Restored

**Remote Hostname Verification:** ubuntu-server02

**Server-Side Authentication Verification:** Successful

**Technical Outcome:** The missing authorized-key file was identified and restored. Public-key authentication succeeded, the expected remote administrative shell was established, and successful authentication was verified through client diagnostics, remote hostname verification, and server-side authentication logs.

This ticket demonstrates structured, evidence-based troubleshooting of SSH authentication failures through Linux remote administration, authentication log analysis, authorized-key file inspection, encrypted network traffic analysis, and post-resolution verification.

It represents a completed guided homelab troubleshooting exercise rather than an independent or production incident.
