# FND-005 — SSH Encrypted Traffic

## Objective

Analyze a successful Secure Shell (SSH) connection between two Ubuntu Server virtual machines to understand:

- TCP connection establishment.
- SSH protocol identification.
- Cryptographic algorithm negotiation.
- Hybrid key exchange.
- Server host-key authentication.
- Authenticated encryption.
- Transition to encrypted communication.
- Encrypted application traffic.
- Network and transport metadata visibility.
- TCP segmentation and SSH message boundaries.
- Linux public-key authentication.
- Linux authentication log correlation.
- Layered SSH troubleshooting.

This exercise establishes a known-good reference for SSH connectivity, cryptographic negotiation, encrypted communication, and authentication troubleshooting.

It is part of the seven completed Wireshark foundational packet analysis activities.

---

## 1. Lab Environment

| Component | Configuration |
|---|---|
| SSH client | Ubuntu-Server01 |
| Client IPv4 address | 192.168.50.10/24 |
| Client TCP port | 45868 |
| SSH server | Ubuntu-Server02 |
| Server IPv4 address | 192.168.50.20/24 |
| SSH service port | 22 |
| SSH protocol version | 2.0 |
| SSH implementation | OpenSSH 9.6p1 |
| Ubuntu package revision | 3ubuntu13.19 |
| Internal network | labnet |
| Virtualization platform | Oracle VirtualBox |
| Packet capture tool | tcpdump |
| Packet analysis tool | Wireshark |
| Host-level evidence | Linux systemd journal |

Both virtual machines operate within the same private IPv4 subnet:

    192.168.50.0/24

### Communication Path

    Ubuntu-Server01
    192.168.50.10:45868
            |
       Internal Network
            |
    Ubuntu-Server02
    192.168.50.20:22

Server01 initiated the SSH connection.

Server02 provided the SSH service through TCP port 22.

The advertised SSH software identifiers represent historical observations from the captured communication.

They do not establish the software versions currently installed on either server.

---

## 2. Relevant Technical Terminology

| Term | Full Meaning |
|---|---|
| SSH | Secure Shell |
| TCP | Transmission Control Protocol |
| IP | Internet Protocol |
| IPv4 | Internet Protocol Version 4 |
| SYN | Synchronize |
| ACK | Acknowledgment |
| PSH | Push |
| FIN | Finish |
| RST | Reset |
| KEX | Key Exchange |
| KEXINIT | Key Exchange Initialization |
| NEWKEYS | SSH New Keys Message |
| DH | Diffie-Hellman |
| ECDH | Elliptic-Curve Diffie-Hellman |
| KEM | Key Encapsulation Mechanism |
| PQC | Post-Quantum Cryptography |
| SHA | Secure Hash Algorithm |
| MAC | Message Authentication Code |
| HMAC | Hash-Based Message Authentication Code |
| AEAD | Authenticated Encryption with Associated Data |
| RSA | Rivest-Shamir-Adleman |
| ECC | Elliptic-Curve Cryptography |
| UID | User Identifier |
| PAM | Pluggable Authentication Modules |
| PCAP | Packet Capture |
| UFW | Uncomplicated Firewall |
| CLI | Command-Line Interface |
| NOC | Network Operations Center |

### Secure Shell

SSH is a network protocol used to establish protected communication between systems.

Common SSH uses include:

- Remote Linux administration.
- Remote command execution.
- Secure file transfers.
- Network device management.
- Secure tunneling.
- Automated administrative tasks.

SSH commonly operates over TCP port 22.

Unlike plaintext remote administration protocols, SSH protects application communication through negotiated cryptographic mechanisms.

### OpenSSH

OpenSSH is an implementation of the SSH protocol.

It provides client and server software for secure remote administration and related services.

The captured client and server both advertised OpenSSH 9.6p1.

### Transmission Control Protocol

TCP provides reliable, connection-oriented byte-stream communication.

SSH uses TCP to transport its protocol messages.

TCP connection establishment occurs before SSH protocol identification, cryptographic negotiation, and user authentication.

### Cryptographic Key Exchange

Key exchange allows communicating endpoints to establish shared cryptographic material.

SSH uses this material to derive keys for protecting subsequent communication.

Key exchange does not independently establish that user authentication succeeded.

### Server Host Key

An SSH server host key represents the server's cryptographic identity.

During key exchange, the server uses its host private key to sign relevant exchange information.

The client can verify the signature using the corresponding public host key.

The client must also establish whether that host key belongs to the intended server.

### Public-Key User Authentication

Public-key authentication allows a user to authenticate by demonstrating possession of a private key corresponding to an authorized public key.

The user's private key does not need to be transmitted to the SSH server.

Server-side authorization and account policies must also permit the authentication attempt.

### Authenticated Encryption

Authenticated encryption provides confidentiality together with integrity and authenticity protection for protected messages.

The supplied capture supports negotiation of the OpenSSH ChaCha20-Poly1305 authenticated encryption construction.

---

## 3. Capture Generation

The original Foundation documentation confirms that a fresh SSH connection was generated from Server01 to Server02.

The resulting capture was analyzed in Wireshark to examine:

- TCP connection establishment.
- SSH identification strings.
- Cryptographic algorithm negotiation.
- Key exchange.
- NEWKEYS messages.
- Encrypted SSH communication.
- Linux authentication log correlation.

### Historical Capture Filename

    05-ssh-encrypted-server01-server02.pcap

### Standardized Portfolio Filename

    Foundation_05_SSH_Encrypted_Server01_Server02.pcap

### Actual Supplied Filename

    Foundation_05_SSH_Encrypted_Server01_Server02(2).pcap

The exact tcpdump command and capture interface used during this specific exercise are not established by the exercise-specific source documentation.

### Supplementary Capture Command

The following command illustrates how similar SSH traffic could be captured on the internal network interface:

```bash
sudo tcpdump -nni enp0s8 \
  'host 192.168.50.10 and host 192.168.50.20 and tcp port 22' \
  -w ssh-analysis.pcap
```

This command is a supplementary reference.

It is not presented as the exact historical command used to generate the supplied capture.

### Why an Interface-Specific Capture Is Useful

Selecting the appropriate interface helps isolate traffic associated with the intended communication path.

Restricting the capture to the relevant endpoints and TCP port reduces unrelated network traffic.

### Supplementary SSH Connection Command

From Server01:

```bash
ssh labadmin@192.168.50.20
```

This illustrates how a connection to the documented account and server can be initiated.

The original Foundation document confirms that a fresh SSH connection was generated.

The exact client command used during that original capture is not independently established.

---

## 4. Verified Capture Details

| Attribute | Verified or Documented Value |
|---|---|
| File format | PCAP |
| File size | 7,658 bytes |
| Captured packet records | 20 |
| Network protocol | IPv4 |
| Transport protocol | TCP |
| Application protocol | SSH |
| TCP packets involving port 22 | 20 |
| Client IPv4 address | 192.168.50.10 |
| Client TCP port | 45868 |
| Server IPv4 address | 192.168.50.20 |
| Server TCP port | 22 |
| Exact capture duration | 0.220442 seconds |
| Rounded documented duration | 0.220 seconds |
| TCP handshake | Observed |
| SSH identification | Observed |
| SSH key exchange | Observed |
| SSH NEWKEYS | Observed |
| Encrypted communication | Observed |

Both server IPv4 addresses appeared in all twenty captured packet records.

### Raw Capture Verification

During subsequent portfolio verification, the supplied PCAP was directly inspected to confirm:

- Total packet count.
- Packet timestamps.
- TCP endpoint addresses.
- TCP source and destination ports.
- TCP flags.
- TCP payload lengths.
- SSH identification strings.
- Client KEXINIT algorithm lists.
- Server KEXINIT algorithm lists.
- Hybrid key exchange message structure.
- Server public host-key algorithm.
- Negotiated encryption algorithm.
- Negotiated compression setting.
- Directional NEWKEYS progression.
- Encrypted payloads.
- Complete capture duration.

The original uploaded PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original supplied file.

Byte-for-byte equivalence with a separately retained historical capture has not been established.

---

## 5. Complete Packet Analysis

### Verified Packet Sequence

| Packet | Direction | Observed Behavior |
|---|---|---|
| 1 | Client to server | TCP SYN |
| 2 | Server to client | TCP SYN/ACK |
| 3 | Client to server | TCP ACK |
| 4 | Client to server | SSH identification |
| 5 | Server to client | TCP ACK |
| 6 | Server to client | SSH identification |
| 7 | Client to server | TCP ACK |
| 8 | Client to server | SSH KEXINIT |
| 9 | Server to client | SSH KEXINIT |
| 10 | Client to server | TCP ACK |
| 11 | Client to server | Hybrid key exchange initiation |
| 12 | Server to client | Key exchange reply, NEWKEYS, encrypted bytes |
| 13 | Client to server | TCP ACK |
| 14 | Client to server | NEWKEYS and encrypted bytes |
| 15 | Server to client | TCP ACK |
| 16 | Client to server | Encrypted payload |
| 17 | Server to client | TCP ACK |
| 18 | Server to client | Encrypted payload |
| 19 | Server to client | Encrypted payload |
| 20 | Server to client | Encrypted payload |

### Protocol Progression

    TCP Connection Establishment
                |
       SSH Identification
                |
       Algorithm Negotiation
                |
         Hybrid Key Exchange
                |
         SSH NEWKEYS
                |
       Encrypted Communication

The packet sequence establishes successful progression through TCP connection establishment, SSH identification, cryptographic negotiation, and encrypted communication.

Successful user authentication is established separately through correlated Linux journal evidence.

### Protocol Distribution

| Protocol | Packet Count |
|---|---|
| Ethernet | 20 |
| IPv4 | 20 |
| TCP | 20 |

All twenty packets belong to the observed TCP conversation involving port 22.

Some packets contain only TCP control or acknowledgment information.

Therefore, twenty TCP packets involving SSH do not necessarily represent twenty individual SSH protocol messages.

---

## 6. TCP Connection Establishment

The beginning of the capture demonstrates a successful TCP three-way handshake.

### Packet 1 — SYN

    192.168.50.10:45868
              |
              v
    192.168.50.20:22

Server01 initiated a TCP connection toward Server02.

The SYN flag was set.

### Packet 2 — SYN/ACK

    192.168.50.20:22
              |
              v
    192.168.50.10:45868

Server02 responded with SYN and ACK flags set.

This establishes that a corresponding response returned from the observed server endpoint.

### Packet 3 — ACK

    192.168.50.10:45868
              |
              v
    192.168.50.20:22

Server01 acknowledged the server's response.

The TCP three-way handshake was completed.

### Handshake Summary

| Packet | TCP Flags | Purpose |
|---|---|---|
| 1 | SYN | Initiate connection |
| 2 | SYN, ACK | Respond and acknowledge |
| 3 | ACK | Complete handshake |

### Verified Handshake Interval

The interval between the initial SYN and the final handshake ACK was approximately:

    0.312 milliseconds

This measurement represents the observed TCP connection-establishment interval at the capture point.

It is not the complete SSH negotiation or authentication duration.

### Troubleshooting Interpretation

The successful TCP handshake establishes that the observed endpoints could establish TCP communication through port 22.

It does not independently establish:

- Successful SSH protocol negotiation.
- Successful cryptographic key exchange.
- Trusted server identity.
- Successful user authentication.
- Successful shell access.
- Successful remote command execution.

These stages require additional evidence.

---

## 7. SSH Protocol Identification

Following TCP connection establishment, both endpoints transmitted SSH identification strings.

### Packet 4 — Client Identification

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

### Packet 6 — Server Identification

```text
SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.19
```

Both identification messages contained 43 bytes of TCP payload, including their terminating carriage return and line feed.

### Identification String Breakdown

| Component | Meaning |
|---|---|
| SSH-2.0 | Advertised SSH protocol version |
| OpenSSH_9.6p1 | Advertised OpenSSH version |
| Ubuntu-3ubuntu13.19 | Advertised Ubuntu package revision |

### Why the Identification Strings Are Visible

SSH identification strings are exchanged before the negotiated session encryption becomes active.

They are therefore visible as plaintext within the supplied capture.

### Security Interpretation

The identification strings provide information about the advertised SSH implementation.

However, they do not independently establish:

- Complete software patch status.
- Installed security updates.
- Exploitable vulnerabilities.
- Server identity.
- Successful authentication.

Advertised software versions should be interpreted together with host-level software inventory and relevant security advisories when conducting vulnerability assessments.

---

## 8. SSH Cryptographic Negotiation

Following SSH protocol identification, both endpoints exchanged KEXINIT messages.

### Verified KEXINIT Packets

| Packet | Direction | TCP Payload |
|---|---|---|
| 8 | Client to server | 1,536 bytes |
| 9 | Server to client | 1,120 bytes |

Both messages contained SSH message code 20.

### Purpose of KEXINIT

KEXINIT allows the client and server to advertise supported cryptographic algorithms.

The endpoints use their advertised preference lists to determine mutually supported algorithms.

### Negotiation Categories

| Category | Purpose |
|---|---|
| Key exchange | Establish shared cryptographic material |
| Server host key | Support server identity authentication |
| Encryption | Protect communication confidentiality |
| Integrity protection | Detect unauthorized modification |
| Compression | Determine compression behavior |

Separate algorithm lists are advertised for client-to-server and server-to-client communication where applicable.

### Algorithm Selection

SSH generally selects the first algorithm in the client's preference list that is also supported by the server for the relevant negotiation category.

The first algorithm advertised by the server is not necessarily the selected algorithm.

This distinction is important when interpreting KEXINIT messages.

### Verified Negotiated Algorithms

| Category | Selected Algorithm |
|---|---|
| Key exchange | sntrup761x25519-sha512@openssh.com |
| Server host key | ssh-ed25519 |
| Client-to-server encryption | chacha20-poly1305@openssh.com |
| Server-to-client encryption | chacha20-poly1305@openssh.com |
| Client-to-server compression | none |
| Server-to-client compression | none |
| Integrity protection | Integrated authenticated encryption |

These selections are supported by the advertised algorithm preferences and corresponding subsequent key exchange messages.

The original Foundation document explicitly identified ChaCha20-Poly1305 encryption but did not independently establish the complete negotiated algorithm suite.

The additional algorithm details were identified during subsequent raw PCAP verification.

---

## 9. Advertised Cryptographic Algorithms

### Key Exchange Preferences

Both endpoints advertised the following hybrid algorithm as their first key exchange preference:

```text
sntrup761x25519-sha512@openssh.com
```

Both endpoints also advertised other supported key exchange algorithms, including:

- curve25519-sha256
- curve25519-sha256@libssh.org
- ecdh-sha2-nistp256
- ecdh-sha2-nistp384
- ecdh-sha2-nistp521
- diffie-hellman-group-exchange-sha256
- diffie-hellman-group16-sha512
- diffie-hellman-group18-sha512
- diffie-hellman-group14-sha256

These are advertised alternatives.

Their presence in the preference lists does not establish that they were all used.

### Encryption Preferences

Both endpoints advertised the following encryption algorithms in both directions:

- chacha20-poly1305@openssh.com
- aes128-ctr
- aes192-ctr
- aes256-ctr
- aes128-gcm@openssh.com
- aes256-gcm@openssh.com

ChaCha20-Poly1305 was the first mutually supported encryption preference.

### Server Host-Key Preferences

The client advertised multiple host-key algorithms, including certificate-based and non-certificate-based alternatives.

The server advertised:

- rsa-sha2-512
- rsa-sha2-256
- ecdsa-sha2-nistp256
- ssh-ed25519

The first mutually supported algorithm according to the client's preference order was ssh-ed25519.

The server's subsequent key exchange reply also contained an ssh-ed25519 public host-key structure.

### Compression Preferences

The client advertised:

- none
- zlib@openssh.com
- zlib

The server advertised:

- none
- zlib@openssh.com

The first mutually supported compression preference was none in both directions.

### Integrity Algorithm Preferences

Both endpoints advertised separate MAC algorithm lists containing alternatives such as HMAC-SHA2 and UMAC.

However, the selected ChaCha20-Poly1305 construction provides integrated message authentication.

The separately advertised MAC alternatives should not be interpreted as additional integrity algorithms actively applied to the selected authenticated encryption construction.

---

## 10. Hybrid SSH Key Exchange

The original Foundation documentation identifies key exchange packets using Wireshark protocol labels.

It does not independently establish the exact negotiated key exchange algorithm.

Subsequent raw PCAP verification supports the following specific algorithm:

```text
sntrup761x25519-sha512@openssh.com
```

### Algorithm Components

| Component | Purpose |
|---|---|
| sntrup761 | Post-quantum key encapsulation |
| X25519 | Elliptic-curve key agreement |
| SHA-512 | Cryptographic hashing |
| @openssh.com | OpenSSH-specific algorithm identifier |

### sntrup761

sntrup761 is a Streamlined NTRU Prime key encapsulation mechanism.

It is designed to provide resistance against known attacks involving both classical and quantum computing capabilities.

It contributes the post-quantum component of the negotiated hybrid key exchange.

### X25519

X25519 is an elliptic-curve Diffie-Hellman key agreement function based on Curve25519.

It provides the classical key agreement component of the hybrid construction.

### SHA-512

SHA-512 is a cryptographic hash function that produces a 512-bit digest.

Within this hybrid key exchange construction, SHA-512 participates in the processing of shared cryptographic material and exchange hashing.

SHA-512 is not the session encryption cipher.

### Why the Algorithm Is Hybrid

The construction combines:

- A post-quantum key encapsulation mechanism.
- A classical elliptic-curve key agreement mechanism.

This approach is designed to retain protection if one component becomes vulnerable, subject to the security properties of the combined construction and its implementation.

It should not be described as conventional Diffie-Hellman alone.

### Security Scope

The negotiated hybrid key exchange provides evidence of the selected cryptographic mechanism.

It does not establish:

- That every component of the SSH connection is post-quantum resistant.
- That the implementation contains no vulnerabilities.
- That the endpoints are uncompromised.
- That the connection is immune to every possible attack.

The server host-key algorithm remains a separate cryptographic function.

---

## 11. Verified Key Exchange Message Structure

### Packet 11 — Client Key Exchange Initiation

| Field | Verified Value |
|---|---|
| Direction | Client to server |
| SSH message code | 30 |
| TCP payload length | 1,208 bytes |
| Hybrid public-key material | 1,190 bytes |

The client key exchange message contains public material consistent with the negotiated hybrid algorithm.

The 1,190-byte field corresponds to:

- 1,158 bytes of sntrup761 public-key material.
- 32 bytes of X25519 public-key material.

These are public exchange values.

They are not the client's private keys.

### Packet 12 — Server Key Exchange Reply

| Field | Verified Value |
|---|---|
| Direction | Server to client |
| SSH message code | 31 |
| TCP payload length | 1,532 bytes |
| Server host-key blob | 51 bytes |
| Hybrid response material | 1,071 bytes |
| Server signature blob | 83 bytes |

The server's hybrid response material is consistent with:

- 1,039 bytes of sntrup761 ciphertext.
- 32 bytes of X25519 public-key material.

The server reply also contains the public host-key structure and signature structure.

### Message-Code Interpretation

SSH key exchange message codes can have algorithm-specific meanings.

Message codes 30 and 31 alone do not establish which key exchange algorithm was negotiated.

The algorithm preference lists and message structures must also be examined.

### Verification Conclusion

The matching hybrid algorithm preferences and corresponding key exchange field lengths provide consistent evidence for:

    sntrup761x25519-sha512@openssh.com

The exact algorithm identification is based on subsequent raw PCAP analysis rather than the original Wireshark label alone.

No shared session secret was reconstructed.

No private key was extracted.

---

## 12. Server Host-Key Authentication

The verified server host-key algorithm is:

```text
ssh-ed25519
```

### Ed25519

Ed25519 is a digital signature algorithm based on Edwards-curve cryptography.

SSH can use Ed25519 host keys to support server identity authentication.

### Observed Host-Key Structure

The server key exchange reply contains a 51-byte public host-key blob.

This structure includes:

- The ssh-ed25519 algorithm identifier.
- A 32-byte Ed25519 public key.
- Associated SSH string-length fields.

The server reply also contains an 83-byte signature blob consistent with an Ed25519 signature structure.

### Why the Server Host Key Matters

Encryption alone does not establish that the client is communicating with the intended server.

Server host-key verification helps protect against server impersonation and man-in-the-middle attacks.

### Host-Key Verification

SSH clients commonly maintain trusted server host-key information in:

    ~/.ssh/known_hosts

When a server presents a host key, the client can compare it with previously trusted information.

An unexpected host-key change requires investigation.

Possible legitimate causes include:

- Server reinstallation.
- Host-key rotation.
- Infrastructure replacement.

An unexpected change can also indicate a security problem.

### Evidence Limitation

The supplied capture establishes the observed server host-key algorithm and signature structure.

The signature was not independently cryptographically verified during subsequent raw PCAP analysis.

The capture does not independently establish the contents of the client's known_hosts file or its host-key trust decisions.

### Server Host Key Versus User Authentication Key

| Key Type | Purpose |
|---|---|
| Server host key | Supports server identity authentication |
| User authentication key | Supports connecting user authentication |

These keys serve different functions.

The observed Ed25519 server host key does not independently establish that the user's authentication key also used Ed25519.

---

## 13. Negotiated Encryption

The original Foundation document identifies the following negotiated encryption algorithm:

```text
chacha20-poly1305@openssh.com
```

Subsequent raw PCAP verification confirms that both endpoints advertised this algorithm as their first encryption preference in both communication directions.

### Verified Encryption Directions

| Direction | Selected Encryption |
|---|---|
| Client to server | ChaCha20-Poly1305 |
| Server to client | ChaCha20-Poly1305 |

### ChaCha20

ChaCha20 is a symmetric stream cipher.

It protects communication confidentiality by transforming plaintext into ciphertext using cryptographic key material.

### Poly1305

Poly1305 is a message authentication mechanism.

It provides integrity and authenticity protection for messages within the selected authenticated encryption construction.

### Authenticated Encryption

The OpenSSH ChaCha20-Poly1305 construction combines encryption and message authentication.

It provides:

- Confidentiality.
- Message integrity protection.
- Message authenticity protection.

### Symmetric Encryption

Symmetric encryption uses shared secret key material for encryption and decryption.

SSH derives session protection keys during key exchange.

Separate key material is used for the respective communication directions.

### Encryption Versus Key Exchange

| Function | Observed Mechanism |
|---|---|
| Key exchange | sntrup761/X25519 hybrid |
| Exchange hashing | SHA-512 |
| Server digital signature | Ed25519 |
| Session encryption | ChaCha20 |
| Message authentication | Poly1305 |

These mechanisms serve complementary but distinct cryptographic purposes.

SHA-512 does not encrypt the session.

Ed25519 does not act as the session encryption cipher.

X25519 establishes shared cryptographic material rather than directly encrypting application traffic.

---

## 14. Negotiated Compression

The verified compression setting was:

    none

This setting was selected for both communication directions.

### Compression Preferences

| Endpoint | First Preference |
|---|---|
| Client | none |
| Server | none |

Both endpoints advertised additional compression alternatives.

However, the presence of an advertised compression algorithm does not establish that compression was used.

The first mutually supported compression preference was none.

### Interpretation

The observed negotiation does not support a claim that SSH application traffic was compressed.

Compression and encryption are separate functions.

Compression reduces data representation size.

Encryption protects confidentiality.

---

## 15. Transition to Encrypted Communication

SSH uses NEWKEYS messages to indicate the transition to newly established cryptographic protection.

### Verified NEWKEYS Messages

| Packet | Direction | Observation |
|---|---|---|
| 12 | Server to client | Server NEWKEYS |
| 14 | Client to server | Client NEWKEYS |

Both NEWKEYS messages use SSH message code 21.

### Packet 12 — Server Encryption Transition

Packet 12 contains:

1. The server key exchange reply.
2. The server NEWKEYS message.
3. Subsequent encrypted bytes.

The server begins using the newly negotiated outbound protection after transmitting its NEWKEYS message.

### Packet 14 — Client Encryption Transition

Packet 14 contains:

1. The client NEWKEYS message.
2. Subsequent encrypted bytes.

The client begins using the newly negotiated outbound protection after transmitting its NEWKEYS message.

### Directional Key Activation

In standard SSH operation:

- An endpoint sends NEWKEYS before using newly negotiated outbound protection.
- An endpoint activates the corresponding new inbound protection after receiving the peer's NEWKEYS message.

The transition occurs independently in each communication direction.

### Verified Encryption Boundary

| Direction | Transition Packet |
|---|---|
| Server to client | Packet 12 |
| Client to server | Packet 14 |

A single TCP segment can contain both the final unencrypted negotiation messages and subsequent encrypted bytes.

Therefore, encryption boundaries should be interpreted using SSH message structure rather than TCP packet numbers alone.

---

## 16. TCP Segmentation and SSH Message Structure

TCP provides a reliable byte stream.

It does not preserve application message boundaries.

### Possible Message Relationships

An SSH protocol message can:

- Fit within one TCP segment.
- Span multiple TCP segments.
- Share a TCP segment with another SSH message.

The supplied capture demonstrates the third behavior.

Packet 12 contains multiple SSH messages followed by encrypted bytes.

Packet 14 contains NEWKEYS followed by encrypted bytes.

### Verified TCP Payload Lengths

| Packet | TCP Payload Length |
|---|---|
| 1 | 0 bytes |
| 2 | 0 bytes |
| 3 | 0 bytes |
| 4 | 43 bytes |
| 5 | 0 bytes |
| 6 | 43 bytes |
| 7 | 0 bytes |
| 8 | 1,536 bytes |
| 9 | 1,120 bytes |
| 10 | 0 bytes |
| 11 | 1,208 bytes |
| 12 | 1,532 bytes |
| 13 | 0 bytes |
| 14 | 84 bytes |
| 15 | 0 bytes |
| 16 | 44 bytes |
| 17 | 0 bytes |
| 18 | 44 bytes |
| 19 | 68 bytes |
| 20 | 256 bytes |

### Payload Interpretation

A TCP payload length does not necessarily represent the length of a single SSH protocol message.

For example, the 1,532-byte TCP payload in Packet 12 contains more than one SSH message.

Encrypted SSH payload lengths also include protocol and cryptographic overhead.

They should not be interpreted as the exact length of a remote command or its output.

### Virtual Networking Considerations

Locally captured TCP segments may reflect network interface offloading or virtual networking behavior.

The captured segment sizes should not automatically be treated as proof of the physical on-wire Ethernet frame sizes.

The original exercise does not independently establish the interface offloading configuration.

---

## 17. Encrypted SSH Communication

The capture demonstrates encrypted communication in both directions following the respective NEWKEYS messages.

### Subsequent Encrypted Traffic

| Packet | Direction | TCP Payload |
|---|---|---|
| 16 | Client to server | 44 bytes |
| 18 | Server to client | 44 bytes |
| 19 | Server to client | 68 bytes |
| 20 | Server to client | 256 bytes |

Encrypted bytes are also present after NEWKEYS within packets 12 and 14.

Packet 17 contains a TCP acknowledgment without application payload.

### Original Exercise Observation

The original Foundation documentation confirms that the actual command entered during the SSH session and its output were not visible as plaintext within Wireshark.

This demonstrates the confidentiality protection provided by the negotiated SSH encryption.

### Encrypted Payload Limitations

The encrypted payloads cannot be reliably interpreted as specific SSH authentication messages, shell commands, or command output without the necessary decryption material.

The subsequent raw PCAP verification did not decrypt the SSH session.

No specific encrypted application message is assigned an unsupported meaning.

### Session Completion

The supplied capture ends during encrypted communication.

It does not contain a TCP FIN or RST terminating the observed connection.

Therefore, the capture does not independently establish:

- The complete SSH session duration.
- The exact session termination time.
- The complete command sequence.
- The complete authentication message sequence.
- A graceful TCP connection closure.

---

## 18. Information Visible During Packet Analysis

Encryption protects application contents but does not conceal all network and transport metadata.

| Information | Visibility |
|---|---|
| Source IPv4 address | Visible |
| Destination IPv4 address | Visible |
| TCP source port | Visible |
| TCP destination port | Visible |
| TCP flags | Visible |
| Packet timestamps | Visible |
| Packet lengths | Visible |
| Initial SSH identification | Visible |
| Initial algorithm preferences | Visible |
| Initial key exchange messages | Visible |
| Server public host key | Visible |
| Server private host key | Not visible |
| Shared session secrets | Not visible |
| Authenticated username | Not directly visible |
| Authentication result | Not directly visible |
| Remote commands | Not visible as plaintext |
| Command output | Not visible as plaintext |

The username and successful authentication result are supported by the documented Linux journal.

They were not recovered from encrypted packet contents.

### Security Monitoring Relevance

Even when application traffic is encrypted, network monitoring can still identify information such as:

- Communicating endpoints.
- Connection frequency.
- Connection timing.
- Destination services.
- Traffic volume.
- TCP connection behavior.
- Initial protocol negotiation.

Host-level logs provide additional context when encrypted application contents cannot be directly inspected.

---

## 19. Comparison with Plaintext HTTP

The foundational HTTP exercise provides a useful comparison with encrypted SSH communication.

| Characteristic | FND-001 HTTP | FND-005 SSH |
|---|---|---|
| Transport | TCP | TCP |
| Observed port | 80 | 22 |
| IP addresses | Visible | Visible |
| TCP ports | Visible | Visible |
| TCP flags | Visible | Visible |
| Packet timing | Visible | Visible |
| Application contents | Plaintext | Encrypted after negotiation |
| Application analysis | Direct inspection | Metadata and log correlation |

### Plaintext HTTP

In FND-001, Wireshark could directly display:

- HTTP GET requests.
- HTTP response status codes.
- HTTP headers.
- Returned webpage content.

### Encrypted SSH

In FND-005, Wireshark could display:

- TCP connection establishment.
- SSH identification strings.
- Initial algorithm negotiation.
- Initial key exchange messages.
- Encrypted traffic progression.

However, remote command contents and command output were not visible as plaintext.

This comparison applies specifically to the unencrypted HTTP traffic observed in FND-001.

It does not imply that HTTPS communication is unencrypted.

---

## 20. Linux Authentication Log Correlation

The original Foundation documentation correlates the SSH packet capture with Server02's Linux systemd journal.

### Documented Journal Inspection Command

Device: Ubuntu-Server02

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

This command is documented in the Linux Command Reference.

It was used to inspect recent SSH service journal entries associated with the successful connection.

### Command Breakdown

| Component | Purpose |
|---|---|
| sudo | Execute with elevated privileges |
| journalctl | Inspect systemd journal entries |
| -u ssh | Filter entries associated with the SSH service |
| --since "today" | Restrict entries to the current day |
| --no-pager | Disable the interactive pager |
| pipe operator | Pass output to another command |
| tail -20 | Display the final twenty lines |

### Why the Journal Was Examined

After SSH encryption becomes active, packet inspection cannot directly reveal the user authentication result.

The server-side journal provides application-level evidence about authentication and session events.

Correlating both evidence sources allows a more complete interpretation of the observed connection.

### Evidence Scope

The original journal entries are preserved in the Foundation document.

The subsequent portfolio verification reviewed those documented entries.

It did not independently access the original live journal on Server02.

---

## 21. Packet-Level Connection Evidence

The original Foundation documentation records the initial connection at:

```text
Sep 9, 2026 14:57:17
```

The observed network connection was:

    192.168.50.10:45868
              |
              v
    192.168.50.20:22

### Verified Connection Fields

| Field | Value |
|---|---|
| Source IPv4 address | 192.168.50.10 |
| Source TCP port | 45868 |
| Destination IPv4 address | 192.168.50.20 |
| Destination TCP port | 22 |
| Transport protocol | TCP |
| Application protocol | SSH |

These fields identify the observed SSH conversation.

The original documented timestamp provides the time context used to correlate the network connection with the server-side authentication event.

---

## 22. Successful Public-Key Authentication

Server02's documented Linux journal contains the following authentication event:

```text
Sep 09 14:57:18

Accepted publickey for labadmin from 192.168.50.10 port 45868 ssh2
```

### Authentication Event Interpretation

| Field | Documented Value |
|---|---|
| Authentication result | Accepted |
| Authentication method | Public key |
| User account | labadmin |
| Source IPv4 address | 192.168.50.10 |
| Source TCP port | 45868 |
| SSH protocol | SSH2 |

The documented journal establishes that Server02 accepted public-key authentication for the labadmin account.

The source IPv4 address and TCP source port match the observed client endpoint in the supplied packet capture.

### Public-Key Authentication Process

In a typical SSH public-key authentication configuration:

1. The user possesses a private key.
2. The server has the corresponding authorized public key.
3. The client demonstrates possession of the private key through a digital signature.
4. The server verifies the signature.
5. Applicable account and authorization policies are evaluated.
6. Authentication is accepted or rejected.

The user's private key does not need to be transmitted to the server.

### Common SSH Key Locations

| Location | Purpose |
|---|---|
| ~/.ssh/authorized_keys | Authorized user public keys |
| ~/.ssh/known_hosts | Trusted server host keys |
| ~/.ssh/id_ed25519 | Example user private-key location |
| ~/.ssh/id_ed25519.pub | Corresponding example public key |

These paths provide standard SSH configuration context.

The supplied foundational capture does not independently establish the exact filename or algorithm of the user's authentication key.

No private-key contents are reproduced.

---

## 23. Session-Opening Evidence

Server02's documented journal also contains:

```text
Sep 09 14:57:18

session opened for user labadmin(uid=1000)
```

### Session Event Interpretation

| Field | Documented Value |
|---|---|
| Session event | Session opened |
| User account | labadmin |
| User identifier | 1000 |

The documented event provides additional host-level evidence that a session was opened for the authenticated account.

### User Identifier

Linux uses numeric user identifiers to associate accounts with system ownership and access-control information.

The documented account had UID 1000.

### Session Scope

The session-opening entry does not independently establish whether the session was:

- An interactive shell.
- A noninteractive remote command.
- Another permitted SSH session type.

The original Foundation document records that a command was entered and its output was not visible as plaintext in Wireshark.

No specific command or output is reconstructed from the encrypted packet contents.

---

## 24. Packet and Log Evidence Correlation

| Field | Packet Evidence | Journal Evidence |
|---|---|---|
| Source IPv4 | 192.168.50.10 | 192.168.50.10 |
| Source port | 45868 | 45868 |
| Destination IPv4 | 192.168.50.20 | Server02 context |
| Destination port | 22 | SSH service context |
| Protocol | TCP/SSH | SSH2 |
| Initial connection | 14:57:17 | Not applicable |
| Authentication event | Not directly visible | 14:57:18 |
| Authentication method | Not directly visible | Public key |
| Authentication result | Not directly visible | Accepted |
| Session opened | Not directly visible | Recorded |

### Correlation Method

The network connection and documented authentication event were correlated using:

- Matching source IPv4 address.
- Matching temporary client TCP port.
- Destination server context.
- SSH service context.
- Protocol information.
- Closely associated timestamps.

### Why the Source Port Matters

A client can establish multiple SSH connections to the same server.

Matching only the client IPv4 address may not distinguish between those connections.

The temporary source port provides additional connection-specific context.

Combining the source port with endpoint addresses, timestamps, and protocol information strengthens the correlation.

### Authentication Evidence Conclusion

The combined packet and documented journal evidence supports:

- Successful TCP connection establishment.
- Successful SSH protocol negotiation.
- Progression to encrypted communication.
- Accepted public-key authentication.
- A corresponding session-opening event.

The encrypted packet contents alone do not establish the authentication result.

---

## 25. Capture Timing Analysis

### Verified Timing Measurements

| Measurement | Result |
|---|---|
| TCP handshake interval | Approximately 0.312 ms |
| Complete capture duration | 0.220442 seconds |
| Rounded capture duration | 0.220 seconds |
| Documented initial connection | 14:57:17 |
| Documented authentication event | 14:57:18 |
| Documented session-opening event | 14:57:18 |

### Capture Duration

The complete capture duration was:

    220.442 milliseconds

This represents the interval between the first and final captured packet timestamps.

It does not represent the complete SSH session duration.

### Authentication Timing

The original Foundation document records that the initial SYN occurred approximately one second before the documented authentication and session-opening events.

The journal timestamps have second-level precision.

Therefore, the difference should not be interpreted as an exact authentication latency measurement.

### Timing Limitations

The capture does not independently establish:

- Exact authentication processing time.
- Complete SSH session duration.
- Exact shell initialization time.
- Exact remote command execution time.
- Long-term SSH service performance.
- Production service-level agreement compliance.

The observed timing measurements apply to the captured connection interval.

---

## 26. TCP Checksum and Capture Environment Considerations

TCP uses a checksum to detect certain forms of corruption affecting its header and payload.

Locally captured traffic can display apparent checksum discrepancies when checksum calculations occur after packets pass the capture point.

### Possible Explanations

Apparent checksum discrepancies can be associated with:

- Transmit checksum offloading.
- Receive-side offloading behavior.
- Virtual networking implementations.
- Capture-point characteristics.
- Actual packet corruption.

Additional evidence is required to distinguish among these possibilities.

### Supplementary Offloading Diagnostic

```bash
sudo ethtool -k enp0s8
```

This command displays supported and configured network interface offloading features.

It is included as a supplementary diagnostic reference.

No execution of this command is attributed to the original foundational SSH exercise.

The exact capture interface and offloading configuration are not independently established.

### Interpretation

Continued protocol progression and successful host-level authentication provide useful context when investigating apparent checksum warnings.

They do not independently prove the exact cause of a checksum discrepancy.

No new packet-by-packet TCP checksum validation result is asserted in this revision.

### Checksum Versus Cryptographic Integrity

TCP checksum validation is an error-detection mechanism.

SSH cryptographic message authentication provides stronger protection against unauthorized modification of protected application messages.

These mechanisms serve different purposes.

---

## 27. Documented Wireshark Display Filters

The original Foundation document identifies three useful display filters.

### SSH Service Port

```wireshark
tcp.port == 22
```

Displays TCP packets involving source or destination port 22.

Expected result for the supplied capture:

    All 20 packets

### SSH Protocol

```wireshark
ssh
```

Displays packets decoded by Wireshark as SSH.

This filter may exclude TCP handshake and acknowledgment packets that do not contain SSH application data.

### Communication Between Both Servers

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20
```

Displays IPv4 packets involving both lab servers.

Expected result for the supplied capture:

    All 20 packets

### Filter Interpretation

The TCP port filter identifies the transport conversation.

The SSH protocol filter identifies packets decoded as SSH.

These filters do not necessarily display the same number of packets.

Display filters change which recorded packets are displayed.

They do not modify the original packet capture.

The subsequent raw PCAP verification did not involve rerunning these filters in Wireshark.

---

## 28. Supplementary Wireshark Display Filters

The following filters provide reusable diagnostic references.

They are not presented as additional filters confirmed to have been executed during the original exercise.

### Isolate the Client Port

```wireshark
tcp.port == 45868
```

Displays TCP communication involving the documented temporary client port.

### Isolate Both TCP Ports

```wireshark
tcp.port == 45868 &&
tcp.port == 22
```

Displays traffic involving both observed TCP ports.

Endpoint addresses should also be considered when identifying a unique conversation.

### Isolate the Complete SSH Conversation

```wireshark
ip.addr == 192.168.50.10 &&
ip.addr == 192.168.50.20 &&
tcp.port == 45868 &&
tcp.port == 22
```

Expected result:

    All 20 packets

### Initial TCP SYN

```wireshark
tcp.port == 22 &&
tcp.flags.syn == 1 &&
tcp.flags.ack == 0
```

Expected matching packet:

    Packet 1

### TCP SYN/ACK

```wireshark
tcp.port == 22 &&
tcp.flags.syn == 1 &&
tcp.flags.ack == 1
```

Expected matching packet:

    Packet 2

### TCP Reset

```wireshark
tcp.port == 22 &&
tcp.flags.reset == 1
```

No TCP reset is present in the supplied capture.

### TCP FIN

```wireshark
tcp.port == 22 &&
tcp.flags.fin == 1
```

No TCP FIN is present in the supplied capture.

### TCP Segments Containing Payload

```wireshark
tcp.port == 22 &&
tcp.len > 0
```

Displays TCP segments containing payload data.

### SSH KEXINIT

```wireshark
ssh.message_code == 20
```

Intended to identify decoded SSH KEXINIT messages.

The corresponding raw message codes were verified in packets 8 and 9.

### SSH NEWKEYS

```wireshark
ssh.message_code == 21
```

Intended to identify decoded SSH NEWKEYS messages.

The corresponding raw message codes were verified in packets 12 and 14.

### TCP Retransmission Analysis

```wireshark
tcp.port == 22 &&
tcp.analysis.retransmission
```

Displays packets classified by Wireshark as TCP retransmissions.

Retransmission classification is a Wireshark analysis feature rather than a TCP header flag.

### Filter Verification Scope

Expected packet matches are based on verified raw packet fields.

SSH protocol dissection and TCP analysis results can depend on Wireshark's version, configuration, and reassembly behavior.

No subsequent Wireshark execution is claimed for these supplementary filters.

---

## 29. Findings

The original exercise and subsequent raw PCAP verification established:

- Twenty captured TCP packet records.
- SSH communication between Server01 and Server02.
- Client TCP source port 45868.
- Server TCP destination port 22.
- Successful TCP three-way handshake.
- An observed handshake interval of approximately 0.312 milliseconds.
- Client and server SSH identification strings.
- Matching advertised OpenSSH software identifiers.
- Client and server KEXINIT messages.
- Mutually supported cryptographic algorithm preferences.
- Hybrid sntrup761/X25519 key exchange.
- SHA-512-based hybrid key exchange construction.
- Ed25519 server host-key negotiation.
- ChaCha20-Poly1305 encryption in both directions.
- Integrated authenticated encryption.
- No negotiated compression.
- Client and server hybrid key exchange message structures.
- Server NEWKEYS in Packet 12.
- Client NEWKEYS in Packet 14.
- Directional transition to encrypted communication.
- Multiple SSH messages within individual TCP segments.
- Encrypted traffic flowing in both directions.
- Protection of remote command contents from plaintext inspection.
- Continued visibility of network and transport metadata.
- A complete capture duration of 0.220442 seconds.
- No captured TCP connection termination.

The documented Linux journal additionally establishes:

- Successful public-key authentication for labadmin.
- Authentication originating from 192.168.50.10.
- Authentication associated with TCP source port 45868.
- A corresponding session-opening event.
- Correlation between network and host-level evidence.

The combined evidence establishes a known-good reference for SSH connectivity, cryptographic negotiation, encrypted communication, and public-key authentication.

---

## 30. Troubleshooting Relevance

SSH packet analysis and authentication log correlation are useful when investigating:

- TCP connection timeouts.
- TCP connection refusals.
- Missing SSH identification messages.
- Cryptographic algorithm incompatibility.
- SSH key exchange failures.
- Server host-key verification problems.
- Public-key authentication failures.
- SSH authorization problems.
- Unexpected connection termination.
- Firewall filtering.
- SSH listener availability.
- Differences between TCP connectivity and user authentication.
- Apparent checksum discrepancies.

### Diagnostic Interpretation

| Observation | Investigation Area |
|---|---|
| SYN without response | Reachability, routing, filtering |
| SYN followed by RST/ACK | Listener state or active rejection |
| Handshake without SSH identification | SSH service behavior |
| Identification followed by failure | Protocol or negotiation compatibility |
| Key exchange failure | Cryptographic configuration |
| Host-key warning | Server identity and trust |
| Encrypted traffic with rejected login | Authentication and authorization |
| Accepted public-key log | Successful authentication |
| Session-opening log | Session establishment |
| Unexpected FIN or RST | Connection termination |
| Apparent checksum warning | Capture point and offloading |

These observations provide diagnostic clues.

They do not independently establish a precise root cause without supporting evidence.

### TCP Connectivity Versus SSH Authentication

An SSH connection can successfully complete:

1. TCP connection establishment.
2. SSH protocol identification.
3. Cryptographic negotiation.
4. Key exchange.
5. Transition to encrypted communication.

User authentication can still fail afterward.

This distinction is particularly relevant to the subsequent guided SSH authentication failure ticket.

### SSH Authentication Failure

When TCP connectivity and cryptographic negotiation succeed but authentication fails, relevant investigation areas include:

- Incorrect username.
- Incorrect private key.
- Missing authorized public key.
- Incorrect SSH directory ownership.
- Incorrect authorized_keys permissions.
- Account restrictions.
- SSH authentication policy.
- Server-side authorization configuration.

Packet evidence should be correlated with client diagnostics and server-side logs.

---

## 31. Complementary Linux Diagnostics

The following commands provide supplementary troubleshooting references unless explicitly identified as documented original activities.

### Verify IP Addressing

```bash
ip addr show
```

Displays interface addressing information.

This is a useful first step when investigating network connectivity.

### Verify Interface State

```bash
ip link show
```

Displays network interface information and operational state.

### Verify the Selected Route

From Server01:

```bash
ip route get 192.168.50.20
```

Displays the selected route toward Server02.

It can help identify the outgoing interface and selected source address.

### Test IPv4 Reachability

From Server01:

```bash
ping -c 4 192.168.50.20
```

Tests ICMP reachability.

Successful ping does not independently establish SSH service availability.

### Test TCP Port 22

From Server01:

```bash
nc -zv -w 3 192.168.50.20 22
```

Tests TCP connection establishment toward the SSH service.

A successful result does not independently establish successful SSH authentication.

### Inspect Listening TCP Sockets

On Server02:

```bash
sudo ss -lntp
```

Displays listening TCP sockets and associated process information when available.

| Option | Purpose |
|---|---|
| -l | Display listening sockets |
| -n | Display numeric addresses and ports |
| -t | Display TCP sockets |
| -p | Display process information |

### Inspect SSH Service Status

On Server02:

```bash
systemctl status ssh
```

Displays SSH service status.

### Inspect SSH Socket Activation

```bash
systemctl status ssh.socket
```

Displays SSH socket activation status when applicable.

On systems using socket activation, the listening socket and SSH service process may have different activation states.

Both should be interpreted in the context of the actual system configuration.

### Inspect SSH Client Diagnostics

From Server01:

```bash
ssh -v labadmin@192.168.50.20
```

Displays verbose SSH connection diagnostics.

Additional verbosity can be requested with:

```bash
ssh -vvv labadmin@192.168.50.20
```

Verbose output can provide information about:

- Selected destination.
- TCP connection establishment.
- SSH protocol negotiation.
- Key exchange selection.
- Host-key verification.
- Offered authentication keys.
- Authentication methods.
- Authentication failures.

### Inspect SSH Service Logs

On Server02:

```bash
sudo journalctl -u ssh --no-pager
```

Displays SSH service journal entries.

### Documented Original Journal Command

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

This command is supported by the original Linux Command Reference.

### Inspect Host-Based Firewall Policy

On Server02:

```bash
sudo ufw status verbose
```

Displays UFW firewall status and configured policy information.

### Inspect SSH Directory Permissions

In the relevant user account context:

```bash
ls -ld ~/.ssh
```

### Inspect Authorized Public Keys File

```bash
ls -l ~/.ssh/authorized_keys
```

These commands help identify ownership and permission problems.

The commands must be executed in the correct account context.

The root user's SSH directory is not necessarily the directory associated with the account experiencing the authentication failure.

### Inspect Effective SSH Server Configuration

```bash
sudo sshd -T
```

Displays effective SSH server configuration values.

Connection-specific Match conditions may require additional context when interpreting the effective configuration.

### Validate SSH Configuration Syntax

```bash
sudo sshd -t
```

Checks SSH server configuration syntax.

A successful syntax check does not independently establish that the intended authentication policy is correct.

### Inspect Interface Offloading

```bash
sudo ethtool -k enp0s8
```

Displays interface offloading configuration.

### Recommended Troubleshooting Sequence

1. Verify endpoint IP addressing.
2. Verify interface state.
3. Inspect the selected route.
4. Test network reachability.
5. Test TCP connectivity.
6. Verify the SSH listener.
7. Inspect SSH service and socket state.
8. Inspect relevant firewall policy.
9. Generate verbose SSH client diagnostics.
10. Investigate protocol negotiation if necessary.
11. Verify server host-key trust.
12. Inspect server-side authentication logs.
13. Verify account and key configuration.
14. Verify ownership and permissions.
15. Retest the connection.
16. Confirm successful authentication and session behavior.
17. Document findings and remaining limitations.

The appropriate sequence depends on the observed symptoms and available evidence.

---

## 32. Technical Interview Review

### How Would You Explain This Exercise During an Interview?

I captured and analyzed a successful SSH connection between two Ubuntu Server virtual machines.

Server01 connected from 192.168.50.10 using temporary TCP port 45868 to Server02 at 192.168.50.20 on TCP port 22.

I used Wireshark to examine the TCP three-way handshake, SSH identification strings, cryptographic negotiation, key exchange, and transition to encrypted communication.

The original analysis identified ChaCha20-Poly1305 encryption.

Subsequent raw PCAP verification established that the negotiated key exchange was the hybrid sntrup761/X25519 construction and that the server host-key algorithm was Ed25519.

The most important troubleshooting lesson was that encrypted SSH communication does not independently prove successful user authentication.

I correlated the connection's source IP address, temporary source port, and timestamp with Server02's documented Linux journal.

The journal recorded accepted public-key authentication for labadmin and a corresponding session-opening event.

This demonstrated how packet-level evidence and host-level logs can be combined to verify SSH connectivity and authentication.

### What Is SSH?

SSH stands for Secure Shell.

It is a protocol used for protected remote administration, remote command execution, secure file transfers, and related communication.

### What Port Does SSH Use?

SSH commonly uses TCP port 22.

An administrator can configure SSH to listen on another port.

This exercise used TCP port 22.

### What Is the TCP Three-Way Handshake?

It consists of:

1. SYN.
2. SYN/ACK.
3. ACK.

It establishes a TCP connection before application-layer communication begins.

### Does a Successful TCP Handshake Prove SSH Authentication Succeeded?

No.

The handshake establishes TCP connectivity.

SSH identification, cryptographic negotiation, server identity verification, and user authentication occur afterward.

### What Is an SSH Identification String?

It is an initial protocol identification message that advertises the SSH protocol version and software implementation.

Both endpoints in this capture advertised OpenSSH 9.6p1.

### Why Are SSH Identification Strings Visible?

They are exchanged before the negotiated session encryption becomes active.

The initial identification messages are therefore visible as plaintext.

### What Is KEXINIT?

KEXINIT is the SSH key exchange initialization message.

It advertises supported cryptographic algorithms and preferences.

The client and server use these lists to determine mutually supported algorithms.

### Does an Advertised Algorithm Mean It Was Used?

No.

An advertised algorithm is a supported option.

The actual selected algorithm depends on negotiation between the endpoints.

### How Does SSH Select an Algorithm?

SSH generally selects the first algorithm in the client's preference list that is also supported by the server for the relevant category.

The server's first preference is not necessarily the selected algorithm.

### What Key Exchange Algorithm Was Negotiated?

The subsequent raw PCAP verification supports:

```text
sntrup761x25519-sha512@openssh.com
```

This combines a post-quantum key encapsulation mechanism with classical elliptic-curve key agreement.

### What Is Diffie-Hellman?

Diffie-Hellman is a cryptographic key agreement method that allows communicating endpoints to establish shared secret material over an untrusted communication channel.

It is not itself a symmetric session encryption cipher.

### What Is X25519?

X25519 is an elliptic-curve Diffie-Hellman key agreement function based on Curve25519.

It provides the classical key agreement component of the observed hybrid construction.

### What Is sntrup761?

sntrup761 is a Streamlined NTRU Prime key encapsulation mechanism.

It provides the post-quantum component of the observed hybrid key exchange.

### Why Is the Negotiated Algorithm Considered Hybrid?

It combines two different cryptographic mechanisms:

- Post-quantum key encapsulation.
- Classical elliptic-curve key agreement.

The combined construction is designed to retain protection if one component becomes vulnerable, subject to its security assumptions.

### Does Hybrid Key Exchange Make the Entire SSH Session Quantum-Proof?

No.

The observed hybrid mechanism addresses key exchange.

Other components, including the server's digital signature algorithm and implementation security, have separate security properties.

### What Is SHA-512?

SHA-512 is a cryptographic hash function that produces a 512-bit digest.

It participates in the observed hybrid key exchange construction.

It does not directly encrypt SSH application traffic.

### What Is Ed25519?

Ed25519 is a digital signature algorithm.

In this capture, it was negotiated as the server host-key algorithm.

### What Is the Difference Between X25519 and Ed25519?

X25519 is used for key agreement.

Ed25519 is used for digital signatures.

They serve different cryptographic purposes.

### What Is a Server Host Key?

A server host key represents the server's cryptographic identity.

It supports verification that the client is communicating with the intended SSH server.

### What Is known_hosts?

The known_hosts file stores server host-key information trusted or previously recorded by an SSH client.

An unexpected host-key change should be investigated before accepting the new key.

### What Is authorized_keys?

The authorized_keys file commonly contains public keys permitted to authenticate to a particular SSH user account.

The corresponding private key remains with the client.

### What Is the Difference Between a Host Key and a User Authentication Key?

A host key supports server identity authentication.

A user authentication key supports verification of the connecting user's identity.

The observed Ed25519 host key does not independently establish the user's authentication key algorithm.

### What Encryption Algorithm Was Negotiated?

The observed encryption algorithm was:

```text
chacha20-poly1305@openssh.com
```

It was selected for both communication directions.

### What Is ChaCha20?

ChaCha20 is a symmetric stream cipher used to protect communication confidentiality.

### What Is Poly1305?

Poly1305 is a message authentication mechanism used to provide integrity and authenticity protection.

### What Is Authenticated Encryption?

Authenticated encryption combines confidentiality with message integrity and authenticity protection.

The observed OpenSSH ChaCha20-Poly1305 construction provides these properties.

### What Is the Difference Between Encryption and Hashing?

Encryption transforms plaintext into ciphertext using cryptographic key material and supports recovery of the original plaintext through decryption.

Hashing produces a digest and is not designed to be reversed into the original input.

### What Is the Difference Between Hashing and Digital Signatures?

Hashing produces a digest of input data.

Digital signatures use asymmetric cryptographic keys to support integrity and authenticity verification.

Digital signature schemes commonly incorporate hashing as part of their operation.

### Was SSH Compression Used?

The verified compression setting was none in both directions.

Other compression algorithms were advertised but were not selected.

### What Does NEWKEYS Mean?

NEWKEYS is an SSH message indicating the transition to newly negotiated cryptographic protection.

An endpoint begins using its new outbound protection after sending NEWKEYS.

### Does Encryption Begin Simultaneously in Both Directions?

Not necessarily.

The client and server activate their corresponding protection independently.

In this capture, server NEWKEYS appeared in Packet 12 and client NEWKEYS appeared in Packet 14.

### Can One TCP Segment Contain Multiple SSH Messages?

Yes.

TCP provides a byte stream rather than preserving application message boundaries.

Packet 12 contained the server key exchange reply, NEWKEYS, and subsequent encrypted bytes.

### Can Wireshark Read Encrypted SSH Commands?

Not as ordinary plaintext without the necessary decryption material.

Wireshark can still display packet metadata, TCP behavior, and initial SSH negotiation information.

### What Information Remains Visible After Encryption?

IP addresses, TCP ports, TCP flags, packet sizes, packet timing, and communication direction remain observable.

Encryption protects application contents but does not conceal all network metadata.

### Does Encrypted SSH Traffic Prove Authentication Succeeded?

No.

SSH encryption becomes active before user authentication is completed.

An unsuccessful authentication attempt can therefore generate encrypted SSH traffic.

### How Did You Verify Successful Authentication?

I correlated the packet capture with Server02's documented Linux journal.

The journal recorded accepted public-key authentication for labadmin from 192.168.50.10 using TCP source port 45868.

Those connection details matched the packet capture.

### Why Was the Source Port Important?

A client may establish multiple connections to the same SSH server.

The temporary source port helps distinguish between connections.

I used it together with the client address, destination context, protocol, and timestamp.

### What Command Did You Use to Inspect the SSH Journal?

The documented command was:

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

It filters journal entries associated with the SSH service and displays the final twenty lines from the selected period.

### What Does Accepted Publickey Mean?

It indicates that the SSH server accepted public-key authentication for the specified user account.

It provides host-level evidence of the authentication result.

### Does Public-Key Authentication Transmit the Private Key?

No.

The client demonstrates possession of the private key through a cryptographic signature.

The private key does not need to be transmitted to the server.

### What Does Session Opened Mean?

It indicates that a session was opened for the authenticated account.

It does not independently establish the exact session type or commands executed.

### How Long Did the TCP Handshake Take?

The observed interval between the initial SYN and final handshake ACK was approximately 0.312 milliseconds.

This is not the complete SSH authentication duration.

### How Long Did the SSH Session Last?

The supplied capture lasted 0.220442 seconds.

It ended during encrypted communication and did not contain the complete connection termination.

The full SSH session duration is therefore not established.

### Did Authentication Take Exactly One Second?

No.

The documented initial connection and authentication events occurred in adjacent displayed seconds.

The journal timestamps have second-level precision.

This does not establish an exact authentication latency.

### What Would You Check If SSH Timed Out?

I would verify endpoint addressing, interface state, routing, destination reachability, firewall policy, and SSH listener availability.

A packet capture could help determine whether the connection attempt received a response.

### What Would You Check If SSH Returned Connection Refused?

I would investigate whether the SSH service was listening on the requested port and whether a firewall or other component actively rejected the connection.

A TCP reset alone does not establish the exact root cause.

### What Would You Check If TCP Port 22 Was Reachable but Authentication Failed?

I would inspect verbose SSH client output and server-side authentication logs.

I would then verify the username, offered authentication key, authorized_keys configuration, file ownership, permissions, and applicable authentication policies.

### What Would You Do If SSH Reported a Host-Key Change?

I would verify whether the server was reinstalled, replaced, or had its host key legitimately rotated.

I would confirm the new host key through a trusted source before accepting it.

I would not automatically bypass the warning.

### Why Is This Exercise Relevant to NOC Work?

SSH is commonly used for remote administration of Linux servers and network infrastructure.

Understanding the difference between network connectivity, cryptographic negotiation, and user authentication helps identify the actual failing communication stage.

Correlating packet captures with host-level logs improves troubleshooting accuracy and supports appropriate escalation.

### Why Is This Exercise Relevant to Security Operations?

Encrypted network traffic limits direct inspection of application contents.

Security analysts can still examine connection metadata and correlate it with authentication logs.

This helps investigate access attempts, authentication failures, unusual connections, and potential security events without making unsupported conclusions from encrypted traffic alone.

---

## 33. Skills Demonstrated

### TCP and Network Analysis

- TCP three-way handshake analysis.
- TCP endpoint identification.
- TCP flag interpretation.
- TCP payload interpretation.
- Temporary client port identification.
- Network and transport metadata analysis.
- Connection timing interpretation.

### SSH Protocol Analysis

- SSH identification string inspection.
- SSH protocol version identification.
- SSH cryptographic negotiation analysis.
- KEXINIT interpretation.
- Key exchange progression.
- NEWKEYS interpretation.
- Encrypted application traffic analysis.
- SSH message boundary interpretation.

### Cryptographic Concepts

- Symmetric encryption.
- Asymmetric cryptography.
- Digital signatures.
- Cryptographic hashing.
- Key agreement.
- Key encapsulation.
- Hybrid key exchange.
- Authenticated encryption.
- Server host-key authentication.
- Public-key user authentication.

### Linux Administration

- SSH service investigation.
- Linux journal inspection.
- Public-key authentication event analysis.
- Session-opening event analysis.
- Account identifier interpretation.
- Network and host-level evidence correlation.

### Wireshark

- Packet capture inspection.
- TCP connection analysis.
- SSH protocol analysis.
- Endpoint filtering.
- TCP port filtering.
- Protocol display filtering.
- Plaintext and encrypted communication differentiation.

### Subsequent Raw PCAP Verification

- Direct packet record inspection.
- SSH identification string verification.
- KEXINIT algorithm preference analysis.
- Negotiated algorithm identification.
- Hybrid key exchange structure verification.
- Public host-key structure interpretation.
- NEWKEYS message verification.
- TCP payload length verification.
- Capture timing verification.
- Original evidence integrity preservation.

These subsequent verification activities are distinguished from the original foundational exercise.

### IT Operations and Troubleshooting

- Layered SSH troubleshooting.
- Connectivity and authentication differentiation.
- Known-good baseline establishment.
- Network and application evidence correlation.
- Evidence-based diagnostic reasoning.
- Security-conscious troubleshooting.
- Structured technical documentation.

---

## 34. Key Troubleshooting Lessons

- Verify endpoint addressing before investigating application authentication.
- Verify interface state and routing.
- Successful ping does not establish SSH service availability.
- Successful TCP connection establishment does not establish SSH authentication.
- SSH identification strings are visible before encryption.
- Advertised algorithms are not necessarily selected algorithms.
- Key exchange and session encryption serve different purposes.
- Server host-key authentication differs from user authentication.
- Hybrid key exchange should not be described as conventional Diffie-Hellman alone.
- X25519 provides key agreement.
- Ed25519 provides digital signatures.
- SHA-512 provides cryptographic hashing.
- ChaCha20 provides encryption.
- Poly1305 provides message authentication.
- NEWKEYS marks a directional transition to negotiated protection.
- TCP segments do not necessarily correspond to individual SSH messages.
- Encrypted SSH traffic alone does not establish successful authentication.
- Correlate packet evidence with host-level authentication logs.
- Use source addresses, source ports, timestamps, and service context for correlation.
- Distinguish capture duration from complete session duration.
- Investigate unexpected host-key changes before trusting them.
- Interpret apparent checksum discrepancies in the context of the capture environment.
- Preserve original packet captures.
- Distinguish documented execution from supplementary diagnostic guidance.
- State only what the available evidence supports.

---

## 35. Supporting Evidence

### Raw Packet Capture

The original supplied packet capture is:

    Foundation_05_SSH_Encrypted_Server01_Server02(2).pcap

### Verified Evidence Summary

| Attribute | Verified Result |
|---|---|
| File size | 7,658 bytes |
| Packet count | 20 |
| TCP client port | 45868 |
| TCP server port | 22 |
| TCP handshake | Successful |
| Handshake interval | Approximately 0.312 ms |
| SSH protocol version | 2.0 |
| SSH implementation | OpenSSH 9.6p1 |
| Client KEXINIT | Packet 8 |
| Server KEXINIT | Packet 9 |
| Client key exchange initiation | Packet 11 |
| Server key exchange reply | Packet 12 |
| Key exchange | Hybrid sntrup761/X25519 |
| Server host key | Ed25519 |
| Encryption | ChaCha20-Poly1305 |
| Compression | None |
| Server NEWKEYS | Packet 12 |
| Client NEWKEYS | Packet 14 |
| Encrypted communication | Both directions |
| Capture duration | 0.220442 seconds |
| TCP termination | Not captured |

### Host-Level Evidence

The original Foundation document preserves:

- Accepted public-key authentication for labadmin.
- Source IPv4 address 192.168.50.10.
- Source TCP port 45868.
- SSH2 authentication context.
- A corresponding session-opening event.
- Associated timestamp information.

### Evidence Preservation

The original supplied PCAP was preserved without modification.

The corresponding copy in the corrected master archive is byte-identical to the original uploaded file.

### Evidence Publication

The raw capture is available within the corrected master archive.

Final repository placement and publication verification remain part of the portfolio evidence phase.

No unverified GitHub download path is provided.

---

## 36. Source Documentation

This exercise is supported by the following corrected Homelab 2 documentation:

- `Lab_2_Wireshark_Foundation(1).docx`
- `Linux_Command_Reference_FINAL.docx`

### Raw Evidence Source

    Foundation_05_SSH_Encrypted_Server01_Server02(2).pcap

The corrected Foundation document establishes:

- The twenty-packet SSH conversation.
- The documented capture duration.
- Client and server endpoint information.
- TCP connection establishment.
- SSH identification strings.
- Key exchange progression.
- Negotiated ChaCha20-Poly1305 encryption.
- Encrypted communication in both directions.
- Successful public-key authentication.
- The documented session-opening event.
- Packet and Linux journal correlation.
- Useful Wireshark display filters.

The Linux Command Reference supports the documented SSH journal inspection command.

The supplied raw PCAP independently establishes additional packet-level details, including:

- Complete packet sequence.
- TCP flags.
- TCP payload lengths.
- KEXINIT algorithm preferences.
- Hybrid key exchange selection.
- Server public host-key structure.
- Negotiated encryption preferences.
- Negotiated compression setting.
- Directional NEWKEYS progression.
- TCP handshake timing.
- Exact capture duration.

The exact hybrid key exchange and server host-key algorithm were identified during subsequent raw PCAP verification.

They are not attributed solely to the original Wireshark protocol labels.

Standard protocol explanations and supplementary diagnostic commands are distinguished from documented original exercise execution.

No private keys, passwords, or session secrets are reproduced.

---

## 37. Related Documentation

- [FND-001 — HTTP Success](FND-001-http-success.md)

The HTTP foundational exercise provides a comparison between directly inspectable plaintext application communication and encrypted SSH communication.

---

## 38. Scope and Limitations

This exercise represents completed foundational packet analysis within a controlled Linux networking homelab.

It does not represent a production incident or an independently completed troubleshooting ticket.

### Established by the Supplied PCAP

- Successful TCP connection establishment.
- Client and server SSH identification.
- SSH cryptographic algorithm negotiation.
- Hybrid key exchange progression.
- Ed25519 server host-key structure.
- ChaCha20-Poly1305 encryption selection.
- No negotiated compression.
- Directional NEWKEYS progression.
- Encrypted communication in both directions.
- Verified TCP payload lengths.
- Verified TCP handshake timing.
- Verified complete capture duration.

### Established by Documented Host-Level Evidence

- Accepted public-key authentication.
- Authentication for the labadmin account.
- Authentication originating from 192.168.50.10.
- Authentication associated with TCP source port 45868.
- A corresponding session-opening event.
- Correlation between network and host-level evidence.

### Not Independently Established

The supplied evidence does not independently establish:

- The exact historical capture-generation command.
- The exact historical capture interface.
- Current SSH software versions.
- Complete software patch status.
- Absence of software vulnerabilities.
- Independent cryptographic verification of the server signature.
- The client's complete host-key trust configuration.
- The exact user authentication key algorithm.
- The user's private-key contents.
- Shared session secrets.
- Decrypted SSH authentication messages.
- Decrypted remote commands.
- Decrypted command output.
- Exact authentication latency.
- Complete SSH session duration.
- Complete TCP connection termination.
- Exact interface offloading configuration.
- Long-term SSH service availability.
- Production SSH performance.
- Production service-level agreement compliance.
- Byte-for-byte equivalence with a separately retained historical capture.

The subsequent raw PCAP verification confirms packet-level details without claiming that the original Wireshark exercise was performed again.

Supplementary commands and interview explanations do not represent additional completed troubleshooting activities.

---

## Status

| Category | Status |
|---|---|
| Foundation exercise | Completed |
| Classification | Foundational Packet Analysis |
| Original documentation | Reviewed |
| Raw PCAP | Available and verified |
| Original PCAP integrity | Preserved |
| Packet count | 20 — verified |
| TCP connection establishment | Verified |
| SSH identification | Verified |
| Algorithm negotiation | Verified |
| Hybrid key exchange | Verified through packet evidence |
| Server host-key algorithm | Ed25519 |
| Negotiated encryption | ChaCha20-Poly1305 |
| Negotiated compression | None |
| NEWKEYS progression | Verified |
| Encrypted communication | Verified |
| Public-key authentication | Supported by documented journal |
| Session-opening event | Supported by documented journal |
| Packet and log correlation | Completed |
| Repository evidence publication | Pending final verification |
| Technical outcome | Successful SSH communication |

This exercise establishes a known-good reference for subsequent Linux and Wireshark troubleshooting activities.

It demonstrates TCP connection analysis, SSH protocol identification, cryptographic negotiation, hybrid key exchange, authenticated encryption, encrypted traffic analysis, Linux public-key authentication, and packet-to-log evidence correlation within a controlled homelab environment.

It is not classified as a guided or independent troubleshooting ticket.
