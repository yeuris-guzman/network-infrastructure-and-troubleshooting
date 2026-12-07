# Cisco Network Security Configurations

## Overview

This document describes the network security controls implemented within the Cisco Packet Tracer enterprise network.

The implementation focuses on network segmentation, IPv4 and IPv6 traffic filtering, secure remote administration, switch-port security, wireless access protection, and security policy verification.

Security controls were implemented and tested within a simulated enterprise infrastructure.

Configuration examples are organized by technical function rather than chronological implementation order.

Documented implementation results, infrastructure build troubleshooting, guided troubleshooting tickets, and supplementary technical reference material are distinguished throughout this document.

---

## 1. Security Architecture

The network uses multiple complementary security controls to protect infrastructure management, internal resources, and endpoint connectivity.

| Security Control | Implementation |
| --- | --- |
| Network segmentation | Dedicated VLANs |
| Guest network isolation | Extended IPv4 ACL 140 |
| Application traffic filtering | Extended IPv4 ACL 150 |
| Management-plane protection | Standard IPv4 ACL 10 |
| Secure remote administration | SSH version 2 |
| Endpoint port protection | Sticky MAC Port Security |
| Unused-port hardening | VLAN 999 and administrative shutdown |
| Wireless security | WPA2-PSK with AES |
| IPv6 traffic filtering | Named IPv6 ACLs |

These controls demonstrate defense in depth by applying complementary security mechanisms at different points within the network architecture.

### Security Principles

| Principle | Application Within the Lab |
| --- | --- |
| Defense in depth | Multiple complementary network security controls |
| Least privilege | Restricting management and application access according to defined policies |
| Network segmentation | Separating management, employee, server, and guest networks |
| Management-plane protection | Restricting administrative access to infrastructure devices |
| Data-plane filtering | Controlling routed endpoint and application traffic |
| Security regression testing | Verifying that security changes do not disrupt authorized services |

### Access Control Terminology

| Term | Meaning |
| --- | --- |
| ACL | Access Control List |
| ACE | Access Control Entry — an individual ACL rule |
| Standard IPv4 ACL | Filters traffic primarily by source IPv4 address |
| Extended IPv4 ACL | Can match source, destination, protocol, and applicable transport-layer ports |
| Inbound ACL | Evaluates traffic entering the associated interface |
| Outbound ACL | Evaluates traffic leaving the associated interface |
| Implicit deny | Denies traffic that does not match an applicable permit rule |
| Match counter | Records traffic matching a particular ACL entry |

Standard ACL 10 was selected for source-based administrative access restrictions.

Extended ACLs 140 and 150 were selected because their policies require matching additional traffic characteristics, including destination networks and transport-layer ports.

---

## 2. VLAN-Based Segmentation

Virtual Local Area Networks (VLANs) separate Layer 2 broadcast domains within the switching infrastructure.

| VLAN | Name | Security Purpose |
| --- | --- | --- |
| 10 | MANAGEMENT | Dedicated infrastructure administration network |
| 20 | USERS | Employee endpoint network |
| 30 | SERVERS | Internal server and printer network |
| 40 | GUEST | Restricted guest wireless network |
| 999 | PARKING | Unused-port isolation and trunk native VLAN |

VLAN membership alone does not prevent communication between networks when inter-VLAN routing is enabled.

Access control policies are required to restrict routed communication between VLANs.

CORE-SW1 provides inter-VLAN routing through Switch Virtual Interfaces (SVIs).

The IPv4 and IPv6 ACLs applied to these interfaces enforce the documented routed traffic restrictions.

VLAN 999 does not have a routed gateway or assigned endpoint IP subnet.

Detailed VLAN, trunk, and EtherChannel configurations are maintained in the separate switching documentation.

---

## 3. Guest Network Isolation — IPv4 ACL 140

### Security Objective

Guest wireless clients must be able to obtain IPv4 addressing and access the simulated external network without reaching protected internal VLANs.

### Traffic Policy

| Source | Destination or Service | Action |
| --- | --- | --- |
| DHCP clients | DHCP server traffic | Permit |
| GUEST | MANAGEMENT | Deny |
| GUEST | USERS | Deny |
| GUEST | SERVERS | Deny |
| GUEST | Other IPv4 destinations | Permit |
| Unmatched traffic | Any | Implicit deny |

### CORE-SW1 Configuration

```cisco
configure terminal

access-list 140 permit udp any eq bootpc any eq bootps
access-list 140 deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 140 deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 140 deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 140 permit ip 192.168.40.0 0.0.0.255 any

interface Vlan40
 ip access-group 140 in
exit

end
```

ACL 140 is applied inbound on the VLAN 40 SVI.

This placement filters routed IPv4 traffic entering CORE-SW1 from the guest network before it is forwarded toward other networks.

### Wildcard Mask Interpretation

The wildcard mask 0.0.0.255 identifies the variable host portion of each /24 network.

In an IPv4 ACL wildcard mask:

- A binary zero indicates that the corresponding address bit must match.
- A binary one indicates that the corresponding address bit is not required to match.

For example:

```cisco
192.168.40.0 0.0.0.255
```

This expression matches IPv4 addresses within the 192.168.40.0/24 network.

### ACL Rule Interpretation

| Rule | Purpose |
| --- | --- |
| DHCP permit | Preserves initial IPv4 address assignment |
| MANAGEMENT deny | Restricts guest access to VLAN 10 |
| USERS deny | Restricts guest access to VLAN 20 |
| SERVERS deny | Restricts guest access to VLAN 30 |
| General guest permit | Allows other traffic sourced from the guest subnet |
| Implicit deny | Denies unmatched traffic |

The policy does not independently provide Layer 2 isolation between clients within the same VLAN.

Traffic exchanged directly between endpoints within VLAN 40 may not traverse the routed SVI.

### Verification

```cisco
show access-lists 140
show ip interface Vlan40
```

### Documented Results

- Guest DHCP address assignment succeeded.
- Guest access to representative hosts in VLANs 10, 20, and 30 was blocked.
- Guest external IPv4 connectivity succeeded.
- Existing NAT/PAT functionality remained operational.
- ACL match counters confirmed enforcement of the intended rules.

NAT stands for Network Address Translation.

PAT stands for Port Address Translation.

The guest ACL controls routed traffic authorization, while PAT provides IPv4 address translation for permitted external traffic.

These mechanisms perform separate functions.

---

## 4. Guest ACL Enforcement Troubleshooting

### Initial Configuration

The original guest security policy used a named extended IPv4 ACL called GUEST-SECURITY.

Packet Tracer accepted the inbound ACL attachment on the VLAN 40 SVI.

However, the observed traffic behavior did not match the intended security policy, and the ACL match counters remained at zero.

### Investigation

The troubleshooting process examined:

- Source and destination addressing.
- Expected routed traffic paths.
- ACL definitions and rule ordering.
- Interface attachment and direction.
- ACL match counters.
- Actual permitted and prohibited traffic flows.

A temporary ACL applied to the routed CORE-SW1 Gi0/2 interface demonstrated that ACL processing was functional within the simulation.

This helped distinguish the observed SVI enforcement problem from a general inability to process ACL traffic.

### Corrective Action

The guest security policy was rebuilt as numbered extended ACL 140 and applied inbound on Vlan40.

The temporary routed-interface test ACL was removed.

### Verified Outcome

- Guest traffic to protected internal VLANs was blocked.
- Guest traffic toward EDGE-R1 remained permitted.
- ACL match counters confirmed that the intended rules were processing traffic.

This behavior was observed within the specific Packet Tracer environment used for the lab.

Named extended ACLs are valid Cisco IOS functionality.

The observed behavior should not be interpreted as a general limitation of named ACLs on real Cisco multilayer switches.

The precise internal cause of the original enforcement behavior was not independently established.

It is therefore documented as simulation-specific behavior rather than a conclusively diagnosed software defect.

### Troubleshooting Principle

A configuration command being accepted does not independently prove that the intended security policy is operational.

Effective verification requires actual traffic testing and examination of available operational evidence.

The investigation demonstrated the importance of comparing:

- Intended configuration.
- Actual interface attachment.
- Observed traffic behavior.
- Available ACL match counters.

This troubleshooting activity occurred during the infrastructure build and is not counted as an additional guided or independent troubleshooting ticket.

---

## 5. DHCP Compatibility and ACL Rule Ordering

During infrastructure regression testing, GUEST-LAPTOP1 failed to obtain a DHCP lease after the guest ACL was applied.

The client received an APIPA address without a valid default gateway.

### Terminology

| Term | Meaning |
| --- | --- |
| DHCP | Dynamic Host Configuration Protocol |
| APIPA | Automatic Private IP Addressing |
| UDP | User Datagram Protocol |
| bootpc | DHCP client UDP port 68 |
| bootps | DHCP server UDP port 67 |

APIPA commonly refers to automatic IPv4 link-local addressing within 169.254.0.0/16 when a client cannot obtain its expected IPv4 configuration.

An APIPA address can indicate a DHCP-related problem but does not independently establish the underlying cause.

### Investigation

The documented troubleshooting process examined:

- GUEST DHCP pool configuration.
- VLAN 40 SVI operational state.
- Trunk VLAN forwarding.
- ACCESS-SW1 Fa0/5 connectivity.
- Wireless association.
- MAC address learning.
- Client addressing and gateway configuration.

A temporary static IPv4 configuration using 192.168.40.21/24 successfully reached the VLAN 40 gateway at 192.168.40.1.

This established that basic guest network connectivity was operational and isolated the problem to dynamic address assignment.

Temporarily detaching ACL 140 from Vlan40 caused DHCP to succeed immediately.

### Root Cause

An initial DHCP client message can originate from 0.0.0.0 before the client has received an IPv4 address.

The original guest ACL permitted traffic sourced from 192.168.40.0/24 but did not explicitly permit the initial DHCP exchange.

The unmatched client traffic was subject to the implicit deny.

### Corrective Rule

```cisco
access-list 140 permit udp any eq bootpc any eq bootps
```

| DHCP Component | UDP Port |
| --- | --- |
| Client — bootpc | 68 |
| Server — bootps | 67 |

The ACL was rebuilt with the DHCP exception preceding the existing guest network restrictions.

The corrected ACL was then reapplied inbound on Vlan40.

### Verified Outcome

- Guest DHCP address assignment succeeded.
- The client received valid VLAN 40 addressing.
- The intended guest isolation policy remained operational.
- Guest external IPv4 connectivity succeeded with 4/4 replies.
- Existing PAT functionality remained operational.

The final USERS ACL 150 also contains a DHCP exception.

```cisco
access-list 150 permit udp any eq bootpc any eq bootps
```

### ACL Processing Principles

- ACL entries are evaluated from top to bottom.
- The first matching entry determines the action.
- Unmatched IPv4 traffic is subject to an implicit deny.
- Rule ordering can affect legitimate network service availability.
- Configuration changes require both positive and negative verification tests.

The individual corrective rules are not complete ACL replacement procedures.

Existing ACL entries and their ordering must be considered before modifying an operational policy.

### Troubleshooting Takeaway

The investigation demonstrated that a security policy can correctly restrict unwanted traffic while unintentionally disrupting a required network service.

The corrective action preserved DHCP functionality without removing the intended guest network restrictions.

This infrastructure build troubleshooting activity is separate from the guided INC-002 incorrect DHCP gateway ticket.

---

## 6. Service-Aware Filtering — IPv4 ACL 150

### Security Objective

Allow employee workstations to access the internal HTTP application while blocking FTP access to the same server.

Other intended employee connectivity must remain available.

### Protocol Terminology

| Term | Meaning |
| --- | --- |
| TCP | Transmission Control Protocol |
| HTTP | Hypertext Transfer Protocol |
| FTP | File Transfer Protocol |

The documented HTTP service uses TCP port 80.

The standard FTP control connection uses TCP port 21.

### Traffic Policy

| Source | Destination | Protocol or Service | Action |
| --- | --- | --- | --- |
| DHCP clients | DHCP server traffic | UDP 68 to 67 | Permit |
| USERS | INT-SRV1 | TCP 80 — HTTP | Permit |
| USERS | INT-SRV1 | TCP 21 — FTP control | Deny |
| USERS | Other destinations and services | IPv4 | Permit |
| Unmatched traffic | Any | IPv4 | Implicit deny |

### CORE-SW1 Configuration

```cisco
configure terminal

access-list 150 permit udp any eq bootpc any eq bootps
access-list 150 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 80
access-list 150 deny tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 21
access-list 150 permit ip 192.168.20.0 0.0.0.255 any

interface Vlan20
 ip access-group 150 in
exit

end
```

ACL 150 is applied inbound on the VLAN 20 SVI.

The FTP deny statement blocks connections to the standard FTP control port on INT-SRV1.

This is a transport-port filtering policy rather than application-layer inspection.

The explicit HTTP permit provides a clearly identifiable rule and associated match counter, even though the subsequent general USERS permit would otherwise allow HTTP.

The FTP deny must precede the general USERS permit because ACL processing stops at the first matching entry.

The policy does not constitute a comprehensive application-aware firewall or prevent every possible alternative FTP implementation.

### Verification

```cisco
show access-lists 150
show ip interface Vlan20
```

### Documented Before-and-After Results

| Test | Before ACL 150 | After ACL 150 |
| --- | --- | --- |
| USER-PC1 HTTP to INT-SRV1 | Successful | Successful |
| USER-PC1 FTP to INT-SRV1 | Available | Blocked |

### Regression Verification

| Test | Result |
| --- | --- |
| USER-PC1 HTTP to INT-SRV1 | Successful |
| USER-PC1 FTP to INT-SRV1 | Blocked |
| USER-PC1 DHCP renewal | Successful |
| USER-PC1 external IPv4 connectivity | Successful — 4/4 replies |
| Guest access to INT-SRV1 | Blocked |
| Guest external IPv4 connectivity | Successful — 4/4 replies |

ACL match counters recorded traffic matching both the HTTP permit and FTP deny statements.

The regression tests confirmed that the new policy did not disrupt the existing guest ACL or PAT functionality.

### Security Takeaway

Successful HTTP access alone does not establish that FTP restrictions are operational.

Both the authorized and prohibited application traffic must be tested.

---

## 7. Secure Remote Administration

Secure Shell (SSH) version 2 was implemented on CORE-SW1 and ACCESS-SW1 to provide encrypted remote administrative access.

### Terminology

| Term | Meaning |
| --- | --- |
| SSH | Secure Shell |
| RSA | Rivest–Shamir–Adleman public-key cryptographic algorithm |
| VTY | Virtual Teletype — logical remote terminal lines |
| IOS | Internetwork Operating System |
| CLI | Command-Line Interface |

SSH provides encrypted remote administration and is preferred over unencrypted Telnet for administrative sessions.

### Management Addressing

| Device | Management IPv4 Address |
| --- | --- |
| MGMT-PC | 192.168.10.10 |
| CORE-SW1 | 192.168.10.1 |
| ACCESS-SW1 | 192.168.10.2 |

### SSH Configuration

The following settings represent the documented SSH transport and local authentication configuration on both switches.

Prerequisites include a configured device hostname and an authorized local administrative account.

```cisco
configure terminal

ip domain-name lab.local
crypto key generate rsa
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
exit

line vty 5 15
 login local
 transport input ssh
exit

end
```

The documented implementation used an existing local administrative account named labadmin with privilege level 15.

RSA keys were generated using a 1024-bit modulus for compatibility with the simulated Packet Tracer environment.

The modulus was selected during interactive RSA key generation.

Actual passwords, password hashes, and private cryptographic material are intentionally excluded.

The historical 1024-bit RSA configuration reflects the documented simulation environment and is not a modern production security recommendation.

Production environments should use supported cryptographic algorithms and key sizes that satisfy current organizational security requirements.

### Configuration Purpose

| Command | Purpose |
| --- | --- |
| `ip domain-name lab.local` | Configures the device domain name used in the documented RSA setup |
| `crypto key generate rsa` | Generates RSA key material |
| `ip ssh version 2` | Configures SSH version 2 |
| `line vty 0 4` | Selects the first documented VTY line range |
| `line vty 5 15` | Selects the remaining documented VTY line range |
| `login local` | Uses the local account database for authentication |
| `transport input ssh` | Restricts incoming VTY connections to SSH |

### Verification

```cisco
show ip ssh
show users
show running-config
```

SSH transport security and administrator authentication provide different security functions.

Encrypted transport protects the management session, while local account authentication determines whether the supplied credentials are accepted.

Source-based management access restrictions are implemented separately.

---

## 8. Management-Plane Protection — IPv4 ACL 10

### Security Objective

Restrict IPv4 SSH management access to the authorized management workstation, MGMT-PC.

The policy applies to CORE-SW1 and ACCESS-SW1.

### Authorized Management Source

```text
192.168.10.10
```

### Configuration on Both Switches

```cisco
configure terminal

access-list 10 permit host 192.168.10.10

line vty 0 4
 access-class 10 in
 login local
 transport input ssh
exit

line vty 5 15
 access-class 10 in
 login local
 transport input ssh
exit

end
```

ACL 10 is a standard IPv4 ACL because the management policy only requires identifying the authorized source IPv4 address.

Unmatched source IPv4 addresses are subject to the ACL's implicit deny.

The `host` keyword identifies a single IPv4 address.

The `access-class 10 in` statement applies the source restriction to incoming VTY management connections.

### Management Versus Routed Traffic Filtering

| Command | Function |
| --- | --- |
| `access-class 10 in` | Restricts incoming VTY management connections |
| `ip access-group 140 in` | Applies an IPv4 traffic-filtering ACL to an interface |
| `ipv6 traffic-filter USERS-IPV6 in` | Applies an IPv6 traffic-filtering ACL to an interface |

The management-plane ACL does not replace the routed IPv4 or IPv6 traffic-filtering policies.

### Documented Before-and-After Verification

| Source | Before ACL 10 | After ACL 10 |
| --- | --- | --- |
| MGMT-PC | SSH available | SSH successful |
| USER-PC1 | SSH available | SSH refused |

Before the management ACL was implemented, USER-PC1 was able to initiate SSH management connections.

This established the original management access exposure.

After ACL 10 was applied, new SSH attempts from USER-PC1 were refused while MGMT-PC retained authorized access.

Both VTY line ranges were explicitly configured for SSH-only transport on both switches.

### Verification

```cisco
show access-lists 10
show ip ssh
show users
show running-config
```

### Security Limitations

The source IPv4 address restriction does not independently authenticate the identity of the administrator.

Local account authentication remains necessary.

The documented policy establishes IPv4 management access restrictions.

Equivalent IPv6 SSH source authorization was not separately verified.

Successful IPv4 management protection must not be interpreted as proof that unauthorized IPv6 SSH access is also blocked.

---

## 9. IPv6 Security Policies

The dual-stack environment includes separate named IPv6 ACLs.

IPv4 ACLs do not automatically enforce equivalent restrictions on IPv6 traffic.

### Intended IPv6 ACL Attachments

| ACL | Interface | Direction | Security Purpose |
| --- | --- | --- | --- |
| GUEST-IPV6 | Vlan40 | Inbound | Restrict guest access to protected internal IPv6 networks |
| USERS-IPV6 | Vlan20 | Inbound | Preserve HTTP and restrict FTP access to INT-SRV1 |

### GUEST-IPV6 Configuration

```cisco
configure terminal

ipv6 access-list GUEST-IPV6
 deny ipv6 2001:DB8:ACAD:40::/64 2001:DB8:ACAD:10::/64
 deny ipv6 2001:DB8:ACAD:40::/64 2001:DB8:ACAD:20::/64
 deny ipv6 2001:DB8:ACAD:40::/64 2001:DB8:ACAD:30::/64
 permit ipv6 any any
exit

interface Vlan40
 ipv6 traffic-filter GUEST-IPV6 in
exit

end
```

### GUEST-IPV6 Policy Interpretation

| Source | Destination | Action |
| --- | --- | --- |
| VLAN 40 IPv6 prefix | VLAN 10 IPv6 prefix | Deny |
| VLAN 40 IPv6 prefix | VLAN 20 IPv6 prefix | Deny |
| VLAN 40 IPv6 prefix | VLAN 30 IPv6 prefix | Deny |
| Other matching IPv6 traffic | Any IPv6 destination | Permit |

The ACL implements the documented IPv6 guest isolation policy.

The final permit statement allows other IPv6 traffic.

### USERS-IPV6 Configuration

```cisco
configure terminal

ipv6 access-list USERS-IPV6
 permit tcp 2001:DB8:ACAD:20::/64 host 2001:DB8:ACAD:30::10 eq www
 deny tcp 2001:DB8:ACAD:20::/64 host 2001:DB8:ACAD:30::10 eq ftp
 permit ipv6 any any
exit

interface Vlan20
 ipv6 traffic-filter USERS-IPV6 in
exit

end
```

### USERS-IPV6 Policy Interpretation

| Source | Destination | Protocol or Service | Action |
| --- | --- | --- | --- |
| VLAN 20 IPv6 prefix | INT-SRV1 | TCP 80 — HTTP | Permit |
| VLAN 20 IPv6 prefix | INT-SRV1 | TCP 21 — FTP control | Deny |
| Other matching IPv6 traffic | Any IPv6 destination | IPv6 | Permit |

The `www` service keyword represents TCP port 80.

The `ftp` service keyword represents TCP port 21.

As with IPv4 ACL 150, the explicit HTTP permit provides an identifiable policy entry and associated match counter.

### Configuration Evidence

The seven explicit IPv6 ACL entries are documented in Portfolio Screenshot #36, Panel 2.

The captured command output displays:

```cisco
show ipv6 access-list
```

The GUEST-IPV6 final permit statement displayed 28 matches in that historical capture.

This counter represents the captured observation and is not a claim about the current device counter value.

The ACL definitions establish the policy content.

Separate interface configuration evidence and operational testing establish the actual attachment and enforcement.

### Verification

```cisco
show ipv6 access-list
show ipv6 interface Vlan20
show ipv6 interface Vlan40
```

### Documented IPv6 Security Results

- Guest IPv6 access to representative destinations in VLANs 10, 20, and 30 was blocked.
- Guest external IPv6 connectivity succeeded.
- USER-PC1 successfully loaded the internal IPv6 HTTP application.
- USER-PC1 IPv6 FTP access to INT-SRV1 was blocked under the intended policy.
- USER-PC1 external IPv6 connectivity succeeded with 4/4 replies.
- IPv6 ACL match counters were observed.

These results were documented across the infrastructure build and subsequent verification activities.

### IPv4 and IPv6 Policy Comparison

| Security Function | IPv4 | IPv6 |
| --- | --- | --- |
| Guest isolation | ACL 140 | GUEST-IPV6 |
| Users service filtering | ACL 150 | USERS-IPV6 |
| HTTP authorization | TCP 80 | TCP 80 |
| FTP restriction | TCP 21 | TCP 21 |
| Address assignment considerations | IPv4 DHCP exceptions | IPv6 addressing and control traffic |
| SSH source restriction | ACL 10 verified | Not separately verified |
| External connectivity | NAT/PAT | Native IPv6 routing |

### Security Policy Limitations

The final `permit ipv6 any any` statements are broader than the source-subnet-specific permits used in the corresponding IPv4 ACLs.

The IPv6 policies implement the documented guest isolation and service-filtering objectives.

They do not establish comprehensive source-address validation or complete security parity with IPv4.

IPv6 connectivity uses native IPv6 routing rather than the IPv4 PAT mechanism.

---

## 10. IPv6 Neighbor Discovery and ICMPv6

IPv6 security policies must account for required network control traffic in addition to application traffic.

### Technical Terminology

| Term | Meaning |
| --- | --- |
| ICMPv6 | Internet Control Message Protocol for IPv6 |
| NDP | Neighbor Discovery Protocol |
| SLAAC | Stateless Address Autoconfiguration |
| NS | Neighbor Solicitation |
| NA | Neighbor Advertisement |
| RS | Router Solicitation |
| RA | Router Advertisement |
| MTU | Maximum Transmission Unit |
| PMTUD | Path Maximum Transmission Unit Discovery |

### Neighbor Discovery

IPv6 Neighbor Discovery uses ICMPv6 messages to support functions including:

- Local-link neighbor address resolution.
- Router discovery.
- Neighbor reachability detection.
- Duplicate address detection.

Neighbor Discovery performs functions that include the IPv6 equivalent of IPv4 ARP-based address resolution.

ARP stands for Address Resolution Protocol.

### IPv6 Address Configuration

SLAAC allows an IPv6 endpoint to configure addressing using information advertised by a router.

SLAAC behavior was observed during the infrastructure implementation.

Predictable static IPv6 endpoint addresses were subsequently used for repeatable connectivity and security testing.

The original roadmap identifies detailed packet-by-packet Neighbor Discovery simulation as pending.

### ICMPv6 Security Considerations

Indiscriminately blocking ICMPv6 can disrupt essential IPv6 functionality.

ICMPv6 also supports Path MTU Discovery through Packet Too Big messages.

IPv6 routers do not fragment forwarded packets in the same manner as IPv4 routers.

Appropriate control traffic must therefore be considered when designing IPv6 security policies.

These protocol explanations provide supplementary technical context.

They do not represent additional completed packet captures or independently verified protocol-specific exercises.

---

## 11. IPv4 ACL Troubleshooting

### INC-001 — Incorrect ACL Applied to the USERS VLAN

During INC-001, USER-PC1 experienced IPv4 connectivity problems while IPv6 connectivity remained available.

Inspection identified that the guest IPv4 ACL was incorrectly applied inbound on the USERS SVI.

| Parameter | Incorrect | Intended |
| --- | --- | --- |
| Interface | Vlan20 | Vlan20 |
| Inbound IPv4 ACL | 140 | 150 |
| Policy purpose | Guest isolation | Users application filtering |

ACL 140 was designed for traffic sourced from VLAN 40.

Applying it inbound on Vlan20 caused legitimate USERS IPv4 traffic to encounter an inappropriate filtering policy.

### Corrective Configuration

```cisco
configure terminal

interface Vlan20
 no ip access-group 140 in
 ip access-group 150 in
exit

end
```

The intended USERS policy was restored.

The same guided troubleshooting ticket also contained a separate trunk and EtherChannel configuration fault involving VLAN 20 forwarding.

The ACL-related IPv4 filtering problem must be distinguished from the separate switching and redundancy findings.

IPv6 connectivity provided a useful diagnostic comparison because the incorrect IPv4 ACL did not directly filter IPv6 packets.

The switching-related findings are documented separately.

### Troubleshooting Takeaway

An ACL can be correctly defined but incorrectly attached.

Inspect both the policy content and the interface on which it is enforced.

### INC-004 — Incorrect Server VLAN ACL Attachment

During INC-004, USER-PC1 could not reach INT-SRV1 through either IPv4 or IPv6.

The guided troubleshooting ticket identified three configuration faults.

| Finding | Configuration Effect |
| --- | --- |
| ACCESS-SW1 Fa0/3 administratively disabled | Server access-port connectivity interrupted |
| ACL 140 incorrectly attached inbound on Vlan30 | Inappropriate IPv4 filtering of server-originated routed traffic |
| ACL 150 missing from Vlan20 | Intended USERS IPv4 policy not enforced |

### Investigation

The investigation examined:

- Endpoint addressing and reachability.
- Server access-port state.
- VLAN membership.
- CORE-SW1 SVI state.
- IPv4 ACL definitions.
- IPv4 ACL interface attachments.
- IPv6 connectivity and policy behavior.

The administratively disabled server access port affected both IPv4 and IPv6 connectivity.

The IPv4 ACL findings represented additional traffic-filtering and policy configuration problems.

### ACL Direction

An inbound ACL on Vlan30 evaluates applicable routed traffic entering CORE-SW1 from the server network.

This can include server-originated response traffic.

It is not equivalent to an inbound client ACL on Vlan20.

The direction of an ACL must be interpreted relative to the interface on which it is applied.

### Representative Corrective Configuration — ACCESS-SW1

```cisco
configure terminal

interface FastEthernet0/3
 no shutdown
exit

end
```

### Representative Corrective Configuration — CORE-SW1

```cisco
configure terminal

interface Vlan30
 no ip access-group 140 in
exit

interface Vlan20
 ip access-group 150 in
exit

end
```

These configuration blocks represent the corrective actions described in the original guided troubleshooting ticket.

They are not presented as a complete verbatim command transcript.

The intended GUEST policy on Vlan40 was preserved.

The existing USERS-IPV6 attachment on Vlan20 was retained.

### Documented Verification

| Test | Result |
| --- | --- |
| CORE-SW1 to INT-SRV1 IPv4 | 5/5 replies |
| CORE-SW1 to INT-SRV1 IPv6 | 5/5 replies |
| USER-PC1 to INT-SRV1 IPv4 | 4/4 replies |
| USER-PC1 to INT-SRV1 IPv6 | 4/4 replies |
| Internal IPv4 HTTP | Successful |
| Internal IPv4 FTP | Timed out |
| ACL 150 on Vlan20 | Restored |
| USERS-IPV6 on Vlan20 | Retained |
| Incorrect ACL 140 on Vlan30 | Removed |

### Evidence Qualification

Portfolio Screenshot #23 displays ACCESS-SW1 Fa0/3 in the connected state within VLAN 30.

It does not independently establish the original administratively disabled state.

The original shutdown is documented in the guided troubleshooting narrative.

The connected-state capture must not be described as direct evidence of the original shutdown condition.

### Troubleshooting Takeaway

Restoring basic server connectivity does not independently establish that the intended security policy has been restored.

Application-specific permit and deny tests are required after repairing the underlying connectivity problem.

These examples summarize existing guided troubleshooting tickets and are not counted as additional tickets.

---

## 12. IPv6 ACL Troubleshooting

### INC-005 — Incorrect IPv6 ACL Applied to the USERS VLAN

During INC-005, CORE-SW1 Vlan20 was configured with the wrong inbound IPv6 ACL.

| Parameter | Incorrect | Intended |
| --- | --- | --- |
| Interface | Vlan20 | Vlan20 |
| IPv6 ACL | GUEST-IPV6 | USERS-IPV6 |
| Direction | Inbound | Inbound |

GUEST-IPV6 restricts traffic sourced from the VLAN 40 IPv6 prefix.

USERS-IPV6 explicitly restricts FTP traffic sourced from VLAN 20 and destined for INT-SRV1.

Applying GUEST-IPV6 to Vlan20 did not enforce the intended USERS FTP restriction.

The broader final permit statement allowed VLAN 20 traffic that did not match the guest-specific deny entries.

### Pre-Correction Application Evidence

USER-PC1 initiated an IPv6 FTP connection to:

```text
2001:DB8:ACAD:30::10
```

The client received the FTP server's `220` greeting.

This established that the client reached the FTP service before the intended policy was restored.

It did not establish successful FTP authentication or file transfer.

### Corrective Configuration

```cisco
configure terminal

interface Vlan20
 no ipv6 traffic-filter GUEST-IPV6 in
 ipv6 traffic-filter USERS-IPV6 in
exit

end
```

### Verification

```cisco
show ipv6 interface Vlan20
show ipv6 access-list
```

### Documented Outcome

| Verification | Result |
| --- | --- |
| USERS-IPV6 attachment | Restored inbound on Vlan20 |
| USER-PC1 IPv6 ICMP to INT-SRV1 | Successful |
| USER-PC1 IPv6 FTP to INT-SRV1 | Timed out |
| Intended FTP restriction | Restored |

Successful IPv6 HTTP was documented during the earlier infrastructure build.

IPv6 HTTP was not separately established during this specific ticket and should not be attributed to the INC-005 verification sequence.

### Evidence Qualification

Portfolio Screenshot #36 includes:

- A controlled recreation of the incorrect pre-repair IPv6 ACL attachment.
- Captured IPv6 ACL definitions.
- A captured FTP connection that received the server greeting before correction.

The recreated configuration panel must remain distinguished from an original pre-repair capture.

Portfolio Screenshot #37 documents the restored USERS-IPV6 attachment and the subsequent FTP timeout.

### Troubleshooting Takeaway

Successful IPv6 ping does not independently establish that a service-specific security policy is operational.

The affected application and transport port must be tested directly.

The incorrect IPv6 ACL attachment was a security policy deviation.

It was not an established general IPv6 connectivity outage.

INC-005 also included routing, NAT, and ISP addressing deviations documented in the routing and network services reference.

This example summarizes an existing guided troubleshooting ticket and is not counted as an additional ticket.

---

## 13. Sticky MAC Port Security

Port Security was implemented on ACCESS-SW1 Fa0/2, the active access port for USER-PC1.

The security objective was to restrict the port to one authorized source MAC address and place the interface into the configured shutdown violation state when an unauthorized source MAC was observed.

MAC stands for Media Access Control.

### ACCESS-SW1 Configuration

```cisco
configure terminal

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
exit

end
```

### Configuration Purpose

| Command | Purpose |
| --- | --- |
| `switchport mode access` | Configures the interface as an access port |
| `switchport access vlan 20` | Assigns the interface to the USERS VLAN |
| `switchport port-security` | Enables Port Security |
| `switchport port-security maximum 1` | Limits the number of secure MAC addresses |
| `switchport port-security mac-address sticky` | Enables sticky MAC learning |
| `switchport port-security violation shutdown` | Configures shutdown violation behavior |

Sticky learning allows dynamically learned secure MAC addresses to be added to the running configuration.

Saving the intended configuration preserves the learned sticky MAC configuration in startup-config.

### Documented Baseline

| Parameter | Value |
| --- | --- |
| Interface | ACCESS-SW1 Fa0/2 |
| Access VLAN | 20 |
| Port Security | Enabled |
| Maximum secure MAC addresses | 1 |
| Sticky secure MAC addresses | 1 |
| Learned simulated MAC address | 0001.4201.ACAC |
| Violation mode | Shutdown |
| Normal operational status | Secure-up |
| Final baseline violations | 0 |

### Verification

```cisco
show port-security
show port-security interface FastEthernet0/2
show port-security address
show mac address-table
```

### Port Security Violation Modes

| Mode | General Behavior |
| --- | --- |
| Protect | Drops unauthorized source traffic without incrementing the violation counter |
| Restrict | Drops unauthorized source traffic and records violation information |
| Shutdown | Places the affected interface into an error-disabled condition |

Shutdown mode was implemented and tested in the documented environment.

Protect and restrict modes are included as supplementary Cisco technical reference material.

They are not presented as separately implemented or tested configurations.

### Security Limitations

Port Security restricts the number or identity of permitted source MAC addresses on a switch port.

It does not provide strong cryptographic endpoint identity authentication.

It is not a replacement for IEEE 802.1X network access control.

The documented implementation protects the selected active access port rather than every endpoint-facing interface in the network.

---

## 14. Controlled Port Security Violation Testing

### Test Objective

Verify that an unauthorized source MAC address causes the configured shutdown violation behavior and that the authorized endpoint can subsequently recover connectivity.

### Documented Test Procedure

1. Connect USER-PC1 to ACCESS-SW1 Fa0/2.
2. Generate traffic from USER-PC1.
3. Verify that the authorized MAC address is learned through sticky learning.
4. Confirm Secure-up status and the intended maximum of one secure MAC address.
5. Temporarily disconnect USER-PC1.
6. Connect MGMT-PC to Fa0/2 as the unauthorized replacement endpoint.
7. Generate traffic from the replacement endpoint.
8. Observe the Secure-shutdown condition.
9. Restore USER-PC1 and the intended physical topology.
10. Reset the interface and verify recovery.

The unauthorized replacement endpoint needed to generate traffic before the switch observed the new source MAC address.

Connecting the replacement endpoint alone did not independently establish a violation.

### Interface Recovery

```cisco
configure terminal

interface FastEthernet0/2
 shutdown
 no shutdown
exit

end
```

### Verification

```cisco
show interfaces status
show port-security interface FastEthernet0/2
show port-security address
```

### Documented Outcome

- The authorized endpoint operated with one learned sticky MAC address.
- Unauthorized source traffic triggered Secure-shutdown.
- The authorized endpoint was restored.
- The interface recovered after the administrative reset.
- The intended Port Security configuration remained in place.

Before recovering an error-disabled interface, the underlying violation condition must be investigated.

An interface reset does not independently correct an unauthorized endpoint or an incorrect sticky MAC configuration.

This controlled violation test occurred during the infrastructure build.

It is not counted as an additional guided or independent troubleshooting ticket.

---

## 15. Port Security Troubleshooting

### INC-003 — Administrative Shutdown Versus Port Security Violation

During INC-003, USER-PC1 experienced connectivity problems involving its access interface and additional switching configuration faults.

ACCESS-SW1 Fa0/2 was identified as administratively disabled.

### Documented Findings

| Parameter | Result |
| --- | --- |
| Interface | Fa0/2 |
| Administrative state | Disabled |
| Port Security status | Secure-down |
| Violation count | 0 |
| Corrective action | Administratively enable the interface |
| Recovered status | Secure-up |

The observed Secure-down state did not establish a Port Security violation.

The administrative interface state and zero violation count supported the documented administrative shutdown finding.

### Corrective Configuration

```cisco
configure terminal

interface FastEthernet0/2
 no shutdown
exit

end
```

The interface was restored without removing the intended Port Security configuration.

Following the relevant ticket corrections, USER-PC1 successfully reached its IPv4 and IPv6 gateways with 4/4 replies each.

The same guided troubleshooting ticket included additional VLAN trunk and SVI faults.

Those findings are documented in the switching and network architecture references.

### Interface and Port Security State Interpretation

| Condition | General Interpretation |
| --- | --- |
| Secure-up | Port Security operational |
| Secure-down | Secure port not operational; investigate interface state |
| Secure-shutdown | Port Security shutdown condition |
| Administratively down | Interface manually disabled |

These states must be interpreted alongside the interface configuration, operational status, learned MAC addresses, and violation counters.

### Evidence Qualification

Portfolio Screenshot #17 displays EtherChannel membership information rather than direct Port Security command output.

It must not be used as independent proof of the original Fa0/2 Secure-down state or a Port Security violation.

The Port Security findings are supported by the guided troubleshooting narrative and applicable security evidence.

### INC-006 — Incorrect Maximum Secure MAC Addresses

During INC-006, ACCESS-SW1 Fa0/2 was identified with a Port Security maximum of two secure MAC addresses instead of the intended maximum of one.

| Parameter | Incorrect | Intended |
| --- | --- | --- |
| Maximum secure MAC addresses | 2 | 1 |
| Learned sticky MAC addresses | 1 | 1 |
| Violation count | 0 | 0 |

The intended maximum was restored.

```cisco
configure terminal

interface FastEthernet0/2
 switchport port-security maximum 1
exit

end
```

### Final Verification

- Port Security status remained Secure-up.
- Maximum secure MAC addresses returned to one.
- One sticky secure MAC address remained present.
- Zero security violations were recorded.

The incorrect maximum was a security configuration deviation rather than the established cause of the external IPv4 outage.

The missing NAT outside interface designation on EDGE-R1 was directly substantiated as causing that external IPv4 service failure.

The routing and NAT findings are documented separately.

### DHCP Versus Port Security

A separate endpoint connectivity issue occurred during the infrastructure build after the controlled Port Security testing.

Fa0/2 was already Secure-up, but USER-PC1 had APIPA addressing and no valid default gateway.

Renewing DHCP restored valid VLAN 20 addressing and connectivity.

The Secure-up state supported the conclusion that the interface was not in a Port Security shutdown condition at that time.

However, Secure-up alone does not conclusively eliminate every possible Layer 2 connectivity problem.

The successful DHCP renewal established recovery of the addressing problem.

### Diagnostic Commands

```cisco
show interfaces status
show vlan brief
show port-security interface FastEthernet0/2
show port-security address
show mac address-table
```

### Troubleshooting Takeaways

- Distinguish administrative shutdown from a security-triggered shutdown.
- Inspect violation counters before attributing a failure to Port Security.
- Verify endpoint addressing even when the switch port is operational.
- Preserve intended security settings during connectivity recovery.
- Distinguish a security policy deviation from an established service outage.

The controlled violation test, subsequent DHCP failure, INC-003 administrative shutdown, and INC-006 secure MAC limit deviation are separate troubleshooting experiences.

They are not combined into a single event or counted as additional tickets.

---

## 16. Unused-Port Hardening

Unused ACCESS-SW1 FastEthernet interfaces are assigned to the parking VLAN and administratively disabled.

### ACCESS-SW1 Configuration

```cisco
configure terminal

interface range FastEthernet0/6 - 24
 description UNUSED-PARKING
 switchport mode access
 switchport access vlan 999
 shutdown
exit

end
```

VLAN 999 does not have a routed gateway or assigned endpoint IP subnet.

Administrative shutdown prevents unused interfaces from providing active network connectivity.

The final Gigabit EtherChannel member interfaces are excluded from this unused-port configuration.

### Security Control Comparison

| Control | Purpose |
| --- | --- |
| Parking VLAN | Assigns unused interfaces to a designated VLAN |
| Administrative shutdown | Prevents active connectivity through unused interfaces |
| Port Security | Restricts source MAC addresses on selected active ports |
| Native VLAN | Identifies the VLAN associated with untagged traffic on the configured 802.1Q trunk |

Port Security protects selected active access ports.

Unused-port hardening reduces exposure from interfaces that are not required.

VLAN 999 serves both the documented parking and native VLAN purposes.

This does not independently establish protection against every VLAN-related attack.

### Verification

```cisco
show interfaces status
show vlan brief
show interfaces trunk
show etherchannel summary
```

Detailed switching and EtherChannel configurations are maintained separately.

---

## 17. Guest Wireless Security

GUEST-AP1 provides wireless connectivity to the guest network through ACCESS-SW1 Fa0/5.

### Wireless Configuration

| Parameter | Setting |
| --- | --- |
| Access point | GUEST-AP1 |
| SSID | GUEST-WIFI |
| Wireless channel | 6 |
| Security mode | WPA2-PSK |
| Encryption | AES |
| Connected switch interface | ACCESS-SW1 Fa0/5 |
| Access VLAN | 40 |
| Client wireless adapter | WPC300N |
| Passphrase | Intentionally omitted |

### Wireless Security Terminology

| Term | Meaning |
| --- | --- |
| AP | Access Point |
| SSID | Service Set Identifier |
| WPA2 | Wi-Fi Protected Access 2 |
| PSK | Pre-Shared Key |
| AES | Advanced Encryption Standard |

The wireless passphrase is not included in the public-facing Markdown documentation.

The guest access point connects to a dedicated VLAN 40 access port.

Wireless authentication controls access to the wireless network.

The routed guest ACL controls access from the guest network to other IP networks.

These are separate and complementary security controls.

### Documented Verification

- GUEST-LAPTOP1 successfully associated with GUEST-WIFI.
- The client received 192.168.40.21/24 through DHCP.
- The client received default gateway 192.168.40.1.
- Gateway connectivity succeeded with 4/4 replies.
- Restricted internal resources remained inaccessible after ACL enforcement.
- Simulated external IPv4 connectivity remained available.

WPA2-PSK with AES reflects the implemented lab configuration.

Modern production wireless deployments should evaluate WPA3 and enterprise authentication where supported and appropriate.

These production considerations are supplementary security reference material rather than additional implemented lab configurations.

---

## 18. Security Policy Regression Testing

Security changes were verified against both authorized and unauthorized traffic flows.

Regression testing determines whether a configuration change has disrupted previously operational services or weakened an existing security policy.

### Documented IPv4 Verification Matrix

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| MGMT-PC SSH to CORE-SW1 | Permit | Successful |
| MGMT-PC SSH to ACCESS-SW1 | Permit | Successful |
| USER-PC1 SSH to managed switches | Deny | Blocked |
| USER-PC1 HTTP to INT-SRV1 | Permit | Successful |
| USER-PC1 FTP to INT-SRV1 | Deny | Blocked |
| USER-PC1 DHCP | Permit | Successful |
| GUEST-LAPTOP1 DHCP | Permit | Successful |
| Guest access to management network | Deny | Blocked |
| Guest access to users network | Deny | Blocked |
| Guest access to servers network | Deny | Blocked |
| Guest external IPv4 connectivity | Permit | Successful |
| USER-PC1 external IPv4 connectivity | Permit | Successful |

### Documented IPv6 Verification Matrix

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| Guest access to MANAGEMENT IPv6 network | Deny | Blocked |
| Guest access to USERS IPv6 network | Deny | Blocked |
| Guest access to SERVERS IPv6 network | Deny | Blocked |
| Guest external IPv6 connectivity | Permit | Successful |
| USER-PC1 IPv6 HTTP to INT-SRV1 | Permit | Successful during infrastructure build |
| USER-PC1 IPv6 FTP to INT-SRV1 | Deny | Blocked under intended policy |
| USER-PC1 IPv6 ICMP to INT-SRV1 | Permit | Successful |
| USER-PC1 external IPv6 ICMP | Permit | Successful |
| Authorized IPv6 SSH management | Permit | Not separately verified |
| Unauthorized IPv6 SSH management | Deny | Not separately verified |

### Documented Port Security Verification Matrix

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| Authorized endpoint on Fa0/2 | Permit | Secure-up |
| Unauthorized source MAC traffic | Deny | Secure-shutdown |
| Authorized endpoint restored and port reset | Recover | Successful |
| Final operational baseline | Secure-up | Verified |
| Final maximum secure MAC addresses | 1 | Verified |
| Final sticky secure MAC addresses | 1 | Verified |
| Final baseline security violations | 0 | Verified |

These matrices consolidate documented verification performed during the infrastructure build and guided troubleshooting tickets.

They do not imply that every test was performed simultaneously or during the same ticket.

The IPv6 results establish the documented traffic-filtering objectives but do not establish complete dual-stack security policy coverage.

### Verification Principles

- Verify authorized traffic remains available.
- Verify prohibited traffic remains blocked.
- Verify required network services remain operational.
- Compare intended configuration with actual interface attachments.
- Generate relevant traffic before interpreting ACL counters.
- Verify application-specific behavior rather than relying exclusively on ping.
- Preserve a known-good configuration after successful regression testing.

ACL match counters represent traffic matching particular rules.

Historical counters do not independently establish the current operational state of a device.

---

## 19. Security-Related Guided Troubleshooting Ticket Summary

The following table summarizes security-related findings from existing guided troubleshooting tickets.

| Ticket | Security-Related Finding | Classification |
| --- | --- | --- |
| INC-001 | ACL 140 incorrectly attached to Vlan20 | Incorrect IPv4 traffic-filtering policy |
| INC-003 | Fa0/2 administratively disabled with zero Port Security violations | Administrative shutdown rather than an established security violation |
| INC-004 | ACL 140 incorrectly attached to Vlan30 and ACL 150 missing from Vlan20 | Incorrect filtering and missing intended security policy |
| INC-005 | GUEST-IPV6 incorrectly attached to Vlan20 | IPv6 service-filtering policy deviation |
| INC-006 | Port Security maximum configured as two instead of one | Security configuration deviation |

These tickets also included switching, routing, DHCP, NAT, or addressing findings where applicable.

Security-related configuration deviations should not automatically be classified as the root cause of every reported connectivity problem.

The security findings were evaluated alongside the other documented faults.

### Operational Security Troubleshooting Principles

- Establish the intended policy before making changes.
- Verify endpoint configuration and connectivity.
- Identify the relevant interface and traffic direction.
- Compare ACL definitions with actual attachments.
- Inspect match counters alongside traffic testing.
- Distinguish administrative shutdown from security-triggered shutdown.
- Distinguish application reachability from authentication and successful data transfer.
- Separate proven service-impacting faults from configuration deviations.
- Verify both authorized and unauthorized traffic after corrective changes.
- Preserve unrelated security controls and network services.

These summaries reference existing guided troubleshooting tickets.

They do not represent additional completed tickets.

---

## 20. Security Troubleshooting Reference

### Diagnostic Command Reference

| Reported Symptom | Diagnostic Commands |
| --- | --- |
| Guest cannot obtain DHCP addressing | `show access-lists 140`, `show ip dhcp pool` |
| Employee application unexpectedly blocked | `show access-lists 150` |
| Incorrect IPv4 ACL attachment | `show ip interface` |
| Incorrect IPv6 ACL attachment | `show ipv6 interface` |
| Unexpected IPv6 traffic filtering | `show ipv6 access-list` |
| Authorized SSH connection refused | `show ip ssh` |
| Active management sessions | `show users` |
| Incorrect management source restriction | `show access-lists 10` |
| Incorrect VTY configuration | `show running-config` |
| Endpoint Port Security violation | `show port-security interface FastEthernet0/2` |
| Incorrect secure MAC limit | `show port-security interface FastEthernet0/2` |
| Incorrect access VLAN | `show vlan brief` |
| Unexpected interface shutdown | `show interfaces status` |
| Unexpected MAC address learning | `show mac address-table` |
| Guest external connectivity failure | `show ip nat translations` |

### Command Interpretation

| Command | Primary Verification Purpose |
| --- | --- |
| `show access-lists` | Displays IPv4 ACL definitions and available match counters |
| `show ip interface` | Displays IPv4 interface information and ACL attachments |
| `show ipv6 access-list` | Displays IPv6 ACL definitions and available match counters |
| `show ipv6 interface` | Displays IPv6 interface information and applied traffic filters |
| `show ip ssh` | Displays SSH configuration and operational information |
| `show users` | Displays active terminal sessions |
| `show running-config` | Displays the active device configuration |
| `show port-security` | Displays Port Security summary information |
| `show port-security interface` | Displays interface-specific security state and violation information |
| `show port-security address` | Displays secure MAC address information |
| `show interfaces status` | Displays switch-port operational status |
| `show vlan brief` | Displays VLAN information and access-port membership |
| `show mac address-table` | Displays learned Layer 2 forwarding information |
| `show ip dhcp pool` | Displays DHCP pool information |
| `show ip dhcp binding` | Displays DHCP address assignments |
| `show ip nat translations` | Displays active NAT translation entries |

Interface identifiers should be adjusted to match the affected device and network segment.

Command syntax and availability can vary by Cisco IOS platform and Packet Tracer implementation.

### Structured Security Troubleshooting

1. Identify the affected endpoint and reported symptom.
2. Verify the endpoint's IP configuration.
3. Determine the intended security policy.
4. Establish basic network connectivity.
5. Inspect ACL definitions, ordering, and interface attachments.
6. Review available match counters and security status.
7. Identify the configuration deviation.
8. Distinguish service-impacting faults from policy deviations.
9. Apply the required authorized corrective change.
10. Verify authorized traffic.
11. Verify that prohibited traffic remains blocked.
12. Confirm that unrelated network services remain operational.
13. Document the root cause, corrective action, and verification results.

Successful connectivity alone does not establish that a security policy is functioning correctly.

Both permitted and denied traffic must be evaluated.

This workflow provides a reusable troubleshooting reference rather than a claim that every listed command was executed during every troubleshooting ticket.

---

## 21. Configuration Persistence

Following successful configuration and regression testing, the intended running configuration is saved.

```cisco
copy running-config startup-config
```

The running configuration represents the currently active device configuration.

The startup configuration preserves the saved configuration used during normal device startup.

The final infrastructure regression included IPv4 and IPv6 connectivity, guest isolation, application traffic filtering, SSH management restrictions, and Port Security verification.

The final known-good infrastructure configurations were documented as saved during Step 42 of the infrastructure build.

All four Cisco infrastructure device startup configurations were documented as saved:

- CORE-SW1.
- ACCESS-SW1.
- EDGE-R1.
- ISP-R1.

### Baseline File Preservation

| File | Purpose |
| --- | --- |
| `Lab2_DualStack_KnownGood_Baseline.pkt` | Preserved known-good infrastructure configuration |
| `Lab2_PacketTracer_Troubleshooting_Working.pkt` | Separate working copy for controlled troubleshooting |

Configuration changes should be validated before being preserved as the operational baseline.

The creation and preservation of these files are documented in the original infrastructure build reference.

The actual Packet Tracer binary files have not been independently inspected during the repository documentation audit.

---

## Technical Skills Demonstrated

- Network segmentation and defense in depth.
- Least-privilege network access policies.
- Standard and extended IPv4 ACL configuration.
- IPv4 wildcard mask interpretation.
- Source-based management-plane restrictions.
- Service-specific TCP traffic filtering.
- ACL rule ordering and implicit deny analysis.
- ACL match-counter interpretation.
- ACL attachment and direction troubleshooting.
- DHCP and ACL dependency troubleshooting.
- Named IPv6 ACL configuration.
- IPv6 guest isolation.
- IPv6 service-specific traffic filtering.
- Dual-stack security policy troubleshooting.
- Secure SSH administration.
- Local administrative authentication.
- VTY management access restrictions.
- Sticky MAC Port Security.
- Controlled Port Security violation testing.
- Error-disabled interface recovery.
- Administrative shutdown versus security violation analysis.
- Secure MAC limit verification.
- Unused switch-port hardening.
- WPA2 wireless security configuration.
- Security policy regression testing.
- Authorized and unauthorized traffic verification.
- Security-related network fault isolation.
- Multi-fault troubleshooting.
- Service-impact and policy-deviation classification.
- Configuration validation and persistence.
- Known-good baseline preservation.

---

## Scope and Safety

All implementation and troubleshooting activities were performed within a simulated Cisco Packet Tracer environment.

Configuration blocks are organized as technical references rather than complete production deployment procedures.

Historical cryptographic settings are identified separately from modern production recommendations.

Passwords, password hashes, wireless passphrases, and private cryptographic material are intentionally excluded from this Markdown document.

Recorded verification results represent documented lab observations rather than newly executed commands.

Supplementary protocol explanations and production security considerations are distinguished from implemented and tested lab configurations.

Equivalent IPv6 SSH source authorization has not been separately verified.

Detailed packet-by-packet IPv6 Neighbor Discovery simulation remains outside the completed verification scope.

Infrastructure build troubleshooting and summaries of existing guided troubleshooting tickets are not counted as additional guided or independent tickets.

The Cisco environment includes six completed guided troubleshooting tickets and six planned independent troubleshooting tickets.

Complete sanitized device configurations and deployment instructions are planned as a future enhancement using the preserved Packet Tracer baseline.

The documented activities represent controlled homelab experience rather than production infrastructure or professional employment experience.

---

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](../documentation/network-architecture.md)
- [VLAN & Switching Configurations](vlan-and-switching.md)
- [Routing & Network Services](routing-and-network-services.md)
- [Redundancy and Baseline Verification](../documentation/redundancy-and-baseline-verification.md)
- [Guided Troubleshooting Ticket — INC-001](../guided-incidents/INC-001.md)
- [Guided Troubleshooting Ticket — INC-003](../guided-incidents/INC-003.md)
- [Guided Troubleshooting Ticket — INC-004](../guided-incidents/INC-004.md)
- [Guided Troubleshooting Ticket — INC-005](../guided-incidents/INC-005.md)
- [Guided Troubleshooting Ticket — INC-006](../guided-incidents/INC-006.md)
- [Main Project Overview](../../README.md)
