
# Cisco Network Security Configurations

## Overview

This document describes the network security controls implemented within the Cisco Packet Tracer enterprise network.

The implementation focuses on network segmentation, IPv4 and IPv6 traffic filtering, secure remote administration, switch-port security, wireless access protection, and security policy verification.

Security controls were implemented and tested within a simulated enterprise infrastructure.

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

## 2. VLAN-Based Segmentation

| VLAN | Name | Security Purpose |
| --- | --- | --- |
| 10 | MANAGEMENT | Dedicated infrastructure administration network |
| 20 | USERS | Employee endpoint network |
| 30 | SERVERS | Internal server and printer network |
| 40 | GUEST | Restricted guest wireless network |
| 999 | PARKING | Unused-port isolation and trunk native VLAN |

VLAN segmentation separates Layer 2 broadcast domains.

VLAN membership alone does not prevent communication between networks when inter-VLAN routing is enabled.

Access control policies are required to restrict routed communication between VLANs.

Detailed VLAN and trunk configurations are maintained in the separate switching documentation.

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

```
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

This placement filters routed IPv4 traffic originating from the guest network before it is forwarded toward other networks.

The wildcard mask 0.0.0.255 identifies the variable host portion of each /24 network.

The policy does not independently provide Layer 2 isolation between clients within the same VLAN.

### Verification

```
show access-lists 140
show ip interface Vlan40
```

### Documented Results

- Guest DHCP address assignment succeeded.
- Guest access to representative hosts in VLANs 10, 20, and 30 was blocked.
- Guest external IPv4 connectivity succeeded.
- Existing NAT/PAT functionality remained operational.
- ACL match counters confirmed enforcement of the intended rules.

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

A temporary ACL applied to the routed core-to-edge interface demonstrated that ACL processing was functional within the simulation.

### Corrective Action

The guest security policy was rebuilt as numbered extended ACL 140 and applied inbound on Vlan40.

The temporary routed-interface test ACL was removed.

### Verified Outcome

- Guest traffic to protected internal VLANs was blocked.
- Guest traffic toward EDGE-R1 remained permitted.
- ACL match counters confirmed that the intended rules were processing traffic.

This behavior was observed within the specific Packet Tracer environment used for the lab.

Named extended ACLs are valid Cisco IOS functionality. The observed behavior should not be interpreted as a general limitation of named ACLs on real Cisco multilayer switches.

### Troubleshooting Principle

A configuration command being accepted does not independently prove that the intended security policy is operational.

Effective verification requires actual traffic testing and examination of available operational evidence.

## 5. DHCP Compatibility and ACL Rule Ordering

During infrastructure testing, GUEST-LAPTOP1 failed to obtain a DHCP lease after the guest ACL was applied.

The client received an APIPA address without a valid default gateway.

### Root Cause

An initial DHCP client request can originate from 0.0.0.0 before the client has received an IPv4 address.

The original guest ACL permitted traffic sourced from 192.168.40.0/24 but did not explicitly permit the initial DHCP request.

The unmatched request was subject to the implicit deny.

### Corrective Rule

```
access-list 140 permit udp any eq bootpc any eq bootps
```

| DHCP Component | UDP Port |
| --- | --- |
| Client — bootpc | 68 |
| Server — bootps | 67 |

The ACL was rebuilt with the DHCP exception preceding the existing guest network restrictions.

DHCP functionality recovered while guest isolation remained operational.

### ACL Processing Principles

- ACL entries are evaluated from top to bottom.
- The first matching entry determines the action.
- Unmatched IPv4 traffic is subject to an implicit deny.
- Rule ordering can affect legitimate network service availability.
- Configuration changes require both positive and negative verification tests.

The individual corrective rule is not a complete ACL replacement procedure.

Existing ACL entries and their ordering must be considered before modifying an operational policy.

## 6. Service-Aware Filtering — IPv4 ACL 150

### Security Objective

Allow employee workstations to access the internal HTTP application while blocking FTP access to the same server.

Other intended employee connectivity must remain available.

### Traffic Policy

| Source | Destination | Protocol or Service | Action |
| --- | --- | --- | --- |
| DHCP clients | DHCP server traffic | UDP 68 to 67 | Permit |
| USERS | INT-SRV1 | TCP 80 — HTTP | Permit |
| USERS | INT-SRV1 | TCP 21 — FTP control | Deny |
| USERS | Other destinations and services | IPv4 | Permit |
| Unmatched traffic | Any | IPv4 | Implicit deny |

### CORE-SW1 Configuration

```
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

This is a port-based filtering policy rather than application-layer inspection.

The explicit HTTP permit provides a clearly identifiable rule and associated match counter, even though the subsequent general USERS permit would otherwise allow HTTP.

The policy does not constitute a comprehensive application-aware firewall or prevent every possible alternative FTP implementation.

### Verification

```
show access-lists 150
show ip interface Vlan20
```

### Documented Results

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

## 7. Secure Remote Administration

SSH version 2 was implemented on CORE-SW1 and ACCESS-SW1 to provide encrypted remote administrative access.

### Management Addressing

| Device | Management IPv4 Address |
| --- | --- |
| MGMT-PC | 192.168.10.10 |
| CORE-SW1 | 192.168.10.1 |
| ACCESS-SW1 | 192.168.10.2 |

### SSH Configuration

The following settings represent the final SSH transport and local authentication configuration on both switches.

Prerequisites include a configured device hostname and an authorized local administrative account.

```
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

The documented implementation used an existing local labadmin account with privilege level 15.

RSA keys were generated using a 1024-bit modulus for compatibility with the simulated Packet Tracer environment.

The modulus was selected during interactive RSA key generation.

Actual passwords, password hashes, and private key material are intentionally excluded from this repository.

### Security Considerations

The historical 1024-bit RSA configuration reflects the lab environment and should not be treated as a modern production cryptographic recommendation.

Production environments should use supported, organization-approved cryptographic settings, including RSA keys of at least 2048 bits where RSA is used.

Administrative privilege should be assigned according to operational requirements and least-privilege principles.

SSH provides encrypted remote administration, whereas Telnet transmits session data without encryption.

The transport input ssh command restricts inbound VTY connections to SSH.

### Verification

```
show ip ssh
show users
show running-config | section line vty
```

MGMT-PC successfully established SSH sessions to both switches.

Remote execution of show ip interface brief confirmed functional administrative access.

## 8. Management-Plane Protection — IPv4 ACL 10

### Security Objective

Restrict IPv4 SSH administration of CORE-SW1 and ACCESS-SW1 to the authorized management workstation.

### Traffic Policy

| Source | SSH Management Access |
| --- | --- |
| MGMT-PC — 192.168.10.10 | Permit |
| USER-PC1 | Deny |
| Other unmatched IPv4 sources | Implicit deny |

### Configuration

The following configuration applies to both switches.

```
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

The standard IPv4 ACL identifies the authorized source address.

The access-class command applies the source restriction to inbound VTY management connections.

### Management Versus Routed Traffic Filtering

| Command | Function |
| --- | --- |
| access-class | Filters access to VTY management sessions |
| ip access-group | Applies an IPv4 ACL to an interface |
| ipv6 traffic-filter | Applies an IPv6 ACL to an interface |

The management ACL does not replace interface-level traffic filtering.

An IPv4 VTY access-class should not be assumed to provide equivalent IPv6 management protection.

Source-address restrictions also do not replace administrative authentication.

### Documented Verification

Before ACL 10 was applied, USER-PC1 could initiate SSH management connections.

After ACL 10 was applied to all VTY lines:

- MGMT-PC SSH access remained successful.
- New USER-PC1 SSH connection attempts were refused.
- Both VTY ranges were restricted to SSH.

The configuration demonstrates source-based management authorization and reduction of unnecessary administrative exposure.

## 9. IPv6 Security Policies

The infrastructure was expanded to support dual-stack IPv4 and IPv6 connectivity.

IPv4 ACLs do not automatically filter IPv6 traffic.

IPv6 security policies must therefore be configured and verified independently.

### Documented IPv6 Policies

| Policy | Intended Function |
| --- | --- |
| USERS-IPV6 | IPv6 traffic filtering for the USERS network, including the internal FTP restriction |
| GUEST-IPV6 | IPv6 traffic restrictions for GUEST network sources |

### Documented USERS Policy Attachment

```
interface Vlan20
 ipv6 traffic-filter USERS-IPV6 in
```

The attachment identifies an inbound IPv6 traffic-filtering policy for VLAN 20.

The complete IPv6 ACL definitions and individual rule ordering are not reproduced in this technical reference.

### IPv6 Security Considerations

- IPv6 traffic filtering must account for the intended network segmentation policy.
- IPv6 Neighbor Discovery depends on ICMPv6.
- ICMPv6 also supports essential functions such as Path MTU Discovery.
- Indiscriminate ICMPv6 blocking can disrupt IPv6 functionality.
- IPv4 security verification does not establish equivalent IPv6 security.
- Successful IPv6 ICMP does not independently establish application-specific ACL enforcement.

### Diagnostic Commands

```
show ipv6 access-list
show ipv6 interface Vlan20
show ipv6 interface Vlan40
show running-config
```

These commands provide a reference for inspecting IPv6 ACL definitions and interface-level policy attachments.

Complete IPv6 policy statements will be consolidated from the preserved Packet Tracer baseline during the deployment documentation phase.

## 10. IPv4 and IPv6 ACL Attachment Troubleshooting

### INC-004 — Incorrect IPv4 ACL Placement

During a guided internal application outage, the investigation identified multiple configuration faults affecting server connectivity and security policy enforcement.

The server-facing ACCESS-SW1 Fa0/3 interface was administratively disabled.

Additional security policy deviations included:

- Guest ACL 140 incorrectly attached inbound on Vlan30.
- Missing inbound USERS ACL 150 attachment on Vlan20.

The server-facing interface shutdown was sufficient to explain the simultaneous initial IPv4 and IPv6 connectivity failure.

The ACL deviations represented separate security policy faults and were not automatically attributed as the cause of the entire outage.

### Corrective Configuration

The inappropriate IPv4 ACL attachment was removed from Vlan30.

The intended IPv4 USERS ACL was restored on Vlan20.

```
configure terminal

interface Vlan30
 no ip access-group 140 in
exit

interface Vlan20
 ip access-group 150 in
exit

end
```

The existing USERS-IPV6 attachment on Vlan20 was retained.

The server-facing access interface was also restored.

### Verified Outcome

- CORE-SW1 reached INT-SRV1 over IPv4 and IPv6 with 5/5 replies for each protocol.
- USER-PC1 reached INT-SRV1 over IPv4 and IPv6 with 4/4 replies for each protocol.
- Internal IPv4 HTTP connectivity succeeded.
- Internal IPv4 FTP connectivity timed out as intended.
- The final Vlan20 configuration contained both ACL 150 and USERS-IPV6 inbound.
- The inappropriate ACL 140 attachment was absent from Vlan30.

### INC-005 — Incorrect IPv6 ACL Attachment

During a guided WAN troubleshooting incident, Vlan20 was identified with GUEST-IPV6 applied inbound instead of USERS-IPV6.

The available evidence included a controlled recreation of the incorrect attachment, IPv6 ACL definitions, and application-level testing.

The GUEST-IPV6 policy was designed for VLAN 40 sources and did not provide the intended USERS FTP restriction.

USER-PC1 successfully initiated an IPv6 FTP session to INT-SRV1 before the policy correction.

### Corrective Configuration

```
configure terminal

interface Vlan20
 no ipv6 traffic-filter GUEST-IPV6 in
 ipv6 traffic-filter USERS-IPV6 in
exit

end
```

### Verified Outcome

- USERS-IPV6 was restored inbound on Vlan20.
- IPv6 ICMP connectivity remained successful.
- A repeated FTP connection to 2001:DB8:ACAD:30::10 timed out as intended.

IPv6 HTTP was not independently tested during this specific policy correction.

### Troubleshooting Principle

ACL definitions, interface attachments, traffic direction, and application behavior must be evaluated as separate facts.

A correct ACL definition does not protect the intended network if it is missing from the interface or attached to the wrong interface.

These examples summarize existing guided incidents rather than additional troubleshooting tickets.

## 11. Switch Port Security

Port Security was implemented on ACCESS-SW1 Fa0/2, the access interface connected to USER-PC1.

### Security Objective

Limit the number of permitted source MAC addresses on the employee workstation access port.

### Configuration Parameters

| Parameter | Setting |
| --- | --- |
| Device | ACCESS-SW1 |
| Interface | Fa0/2 |
| Access VLAN | 20 |
| Maximum secure MAC addresses | 1 |
| MAC learning method | Sticky |
| Violation mode | Shutdown |

### ACCESS-SW1 Configuration

```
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

Sticky MAC learning allows the switch to dynamically learn a secure source MAC address and add it to the running configuration.

Saving the running configuration can preserve the learned sticky MAC address across a restart.

The shutdown violation mode places the interface into an error-disabled state when an applicable Port Security violation occurs.

### Verification

```
show port-security
show port-security interface FastEthernet0/2
show port-security address
show interfaces status
```

### Documented Baseline Results

| Parameter | Observed State |
| --- | --- |
| Port Security | Enabled |
| Port status | Secure-up |
| Maximum MAC addresses | 1 |
| Sticky MAC addresses | 1 |
| Violation mode | Shutdown |
| Security violations | 0 |

These values represent the documented operational baseline following configuration and regression testing.

Port Security provides MAC-based access restrictions but is not equivalent to identity-based authentication such as IEEE 802.1X.

## 12. Controlled Port Security Violation Test

A controlled violation test was performed during the infrastructure build to verify that Port Security actively enforced the configured MAC restriction.

### Test Procedure

1. Confirmed that USER-PC1 was connected to Fa0/2.
2. Generated endpoint traffic to establish the sticky secure MAC address.
3. Verified Secure-up status and the maximum of one secure MAC address.
4. Temporarily disconnected USER-PC1.
5. Connected MGMT-PC to Fa0/2 as the unauthorized test endpoint.
6. Generated traffic from the replacement endpoint.
7. Verified that the port entered Secure-shutdown.
8. Restored the intended physical topology.
9. Administratively reset Fa0/2.
10. Verified recovery of the authorized endpoint.

The replacement endpoint had to generate traffic before the switch detected the unauthorized source MAC address.

### Recovery Configuration

After restoring the authorized endpoint:

```
configure terminal

interface FastEthernet0/2
 shutdown
 no shutdown
exit

end
```

### Verified Outcome

- The authorized endpoint was initially permitted.
- Traffic from the unauthorized source triggered Port Security enforcement.
- The interface entered Secure-shutdown.
- Restoring the intended endpoint and resetting the interface recovered connectivity.

This test demonstrated actual enforcement rather than relying exclusively on configuration inspection.

The test was performed within an isolated, authorized simulation.

## 13. Port Security Troubleshooting

### INC-003 — Administrative Shutdown Versus Security Violation

During a guided multi-alert troubleshooting incident, USER-PC1 experienced both IPv4 and IPv6 gateway connectivity failures.

Inspection of ACCESS-SW1 Fa0/2 identified:

| Parameter | Observed State |
| --- | --- |
| Interface | Administratively disabled |
| Port Security | Enabled |
| Port Security status | Secure-down |
| Security violation count | 0 |

The evidence identified an administrative shutdown rather than a Port Security violation.

The interface was restored to its intended operational state.

```
configure terminal

interface FastEthernet0/2
 no shutdown
exit

end
```

Following restoration of the relevant infrastructure faults:

- Fa0/2 returned to connected status.
- Port Security returned to Secure-up.
- Security violation count remained zero.
- USER-PC1 successfully reached its IPv4 and IPv6 gateways with 4/4 replies each.

### INC-006 — Incorrect Maximum Secure MAC Addresses

During a guided external connectivity incident, ACCESS-SW1 Fa0/2 was identified with a Port Security maximum of two secure MAC addresses instead of the intended maximum of one.

This was a security configuration deviation rather than the established cause of the external IPv4 outage.

The intended maximum was restored.

```
configure terminal

interface FastEthernet0/2
 switchport port-security maximum 1
exit

end
```

Final verification confirmed Secure-up status, one sticky secure MAC address, and zero security violations.

### DHCP Versus Port Security

A separate endpoint connectivity issue during the infrastructure build was investigated after USER-PC1 failed to communicate normally.

Fa0/2 was already Secure-up, but USER-PC1 had APIPA addressing and no valid default gateway.

Renewing DHCP restored valid VLAN 20 addressing and connectivity.

This demonstrated that an endpoint connectivity failure does not automatically indicate a Port Security violation.

### Diagnostic Commands

```
show interfaces status
show vlan brief
show port-security interface FastEthernet0/2
show port-security address
show mac address-table
```

Before recovering an error-disabled interface, determine whether the connected endpoint is authorized and identify the underlying cause.

An administrative interface reset does not independently resolve an unauthorized MAC address or an incorrect sticky MAC configuration.

These guided incident examples are not counted as additional troubleshooting tickets.

## 14. Unused-Port Hardening

Unused ACCESS-SW1 FastEthernet interfaces are assigned to the parking VLAN and administratively disabled.

```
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

The final EtherChannel member interfaces are excluded from this unused-port configuration.

Port Security protects selected active access ports, while unused-port hardening reduces exposure from interfaces that are not required.

Detailed switching and EtherChannel configurations are maintained separately.

## 15. Guest Wireless Security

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

The wireless passphrase is not included in the public-facing documentation.

The guest access point connects to a dedicated VLAN 40 access port.

Guest wireless authentication and routed guest network isolation are separate security controls.

### Documented Verification

- GUEST-LAPTOP1 successfully associated with GUEST-WIFI.
- The client received 192.168.40.21/24 through DHCP.
- The client received default gateway 192.168.40.1.
- Gateway connectivity succeeded with 4/4 replies.
- Restricted internal resources remained inaccessible after ACL enforcement.
- Simulated external IPv4 connectivity remained available.

WPA2-PSK with AES reflects the implemented lab configuration.

Modern production wireless deployments should evaluate WPA3 and enterprise authentication where supported and appropriate.

## 16. Security Policy Regression Testing

Security changes were verified against both authorized and unauthorized traffic flows.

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

### Documented IPv6 Verification Matrix

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| USER-PC1 IPv6 ICMP to INT-SRV1 | Permit | Successful |
| USER-PC1 IPv6 FTP to INT-SRV1 | Deny | Timed out after policy correction |
| USER-PC1 external IPv6 ICMP | Permit | Successful |

### Documented Port Security Verification Matrix

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| Authorized endpoint on Fa0/2 | Permit | Secure-up |
| Unauthorized source MAC traffic | Deny | Secure-shutdown |
| Authorized endpoint restored and port reset | Recover | Successful |
| Final operational baseline | Secure-up | Verified |
| Final maximum secure MAC addresses | 1 | Verified |

These matrices consolidate documented verification performed during the infrastructure build and guided incident exercises.

They do not imply that every test was performed simultaneously.

The IPv6 matrix is limited to independently documented protocol and application tests and does not establish complete IPv6 security policy coverage.

## 17. Security Troubleshooting Reference

| Reported Symptom | Diagnostic Commands |
| --- | --- |
| Guest cannot obtain DHCP addressing | show access-lists 140 |
| Employee application unexpectedly blocked | show access-lists 150 |
| Incorrect IPv4 ACL attachment | show ip interface |
| Incorrect IPv6 ACL attachment | show ipv6 interface |
| Unexpected IPv6 traffic filtering | show ipv6 access-list |
| Authorized SSH connection refused | show ip ssh |
| Active management sessions | show users |
| Incorrect management source restriction | show access-lists 10 |
| Incorrect VTY configuration | show running-config |
| Endpoint Port Security violation | show port-security interface |
| Incorrect secure MAC limit | show port-security interface |
| Incorrect access VLAN | show vlan brief |
| Unexpected interface shutdown | show interfaces status |
| Guest external connectivity failure | show ip nat translations |

### Structured Security Troubleshooting

1. Identify the affected endpoint and reported symptom.
2. Determine the intended security policy.
3. Verify endpoint addressing and network connectivity.
4. Inspect ACL definitions, ordering, and interface attachments.
5. Review available match counters and security status.
6. Identify the configuration deviation.
7. Distinguish service-impacting faults from policy deviations.
8. Apply the required authorized corrective change.
9. Verify authorized traffic.
10. Verify that prohibited traffic remains blocked.
11. Confirm that unrelated network services remain operational.
12. Document the corrective action and verification results.

Successful connectivity alone does not establish that a security policy is functioning correctly.

Both permitted and denied traffic must be evaluated.

## 18. Configuration Persistence

Following successful configuration and regression testing, the intended running configuration is saved.

```
copy running-config startup-config
```

The final infrastructure regression included IPv4 and IPv6 connectivity, guest isolation, application traffic filtering, SSH management restrictions, and Port Security verification.

All four Cisco infrastructure device startup configurations and the known-good Packet Tracer baseline were saved.

Configuration changes should be validated before being preserved as the operational baseline.

## Technical Skills Demonstrated

- Network segmentation and defense in depth.
- Standard and extended IPv4 ACL configuration.
- Source-based management-plane restrictions.
- Service-specific TCP traffic filtering.
- ACL rule ordering and implicit deny analysis.
- ACL match-counter interpretation.
- ACL attachment and direction troubleshooting.
- DHCP and ACL dependency troubleshooting.
- IPv6 traffic-filter verification.
- Dual-stack security policy troubleshooting.
- Secure SSH administration.
- Sticky MAC Port Security.
- Controlled Port Security violation testing.
- Error-disabled interface recovery.
- Administrative shutdown versus security violation analysis.
- Unused switch-port hardening.
- WPA2 wireless security configuration.
- Security policy regression testing.
- Authorized and unauthorized traffic verification.
- Security-related network fault isolation.
- Configuration validation and persistence.

## Scope and Safety

All implementation and troubleshooting activities were performed within a simulated Cisco Packet Tracer environment.

Configuration blocks are organized as technical references rather than complete production deployment procedures.

Historical cryptographic settings are identified separately from modern production recommendations.

Passwords, password hashes, wireless passphrases, and private cryptographic material are intentionally excluded.

Recorded verification results represent documented lab observations rather than newly executed commands.

Infrastructure build troubleshooting and summaries of existing guided incidents are not counted as additional guided or independent incidents.

Complete sanitized device configurations and deployment instructions are planned as a future enhancement using the preserved Packet Tracer baseline.

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](../documentation/network-architecture.md)
- [VLAN & Switching Configurations](vlan-and-switching.md)
- [Routing & Network Services](routing-and-network-services.md)
- [Main Project Overview](../../README.md)
