
# Cisco Routing & Network Services

## Overview

This document describes the Layer 3 routing and network services implemented within the Cisco Packet Tracer enterprise network.

The infrastructure provides dual-stack IPv4/IPv6 connectivity, inter-VLAN routing, dynamic IPv4 routing, static IPv6 routing, centralized IPv4 DHCP, and IPv4 NAT/PAT.

The routing infrastructure consists of:

- CORE-SW1 — Cisco 3650-24PS multilayer switch.
- EDGE-R1 — Cisco 2911 edge router.
- ISP-R1 — Cisco 2911 simulated upstream router.

Configuration examples are organized by technical function rather than chronological implementation order.

## 1. Inter-VLAN Routing

CORE-SW1 provides centralized Layer 3 routing between the internal VLANs through Switch Virtual Interfaces (SVIs).

### Gateway Assignments

| VLAN | IPv4 Gateway | IPv6 Gateway |
| --- | --- | --- |
| 10 — MANAGEMENT | 192.168.10.1/24 | 2001:DB8:ACAD:10::1/64 |
| 20 — USERS | 192.168.20.1/24 | 2001:DB8:ACAD:20::1/64 |
| 30 — SERVERS | 192.168.30.1/24 | 2001:DB8:ACAD:30::1/64 |
| 40 — GUEST | 192.168.40.1/24 | 2001:DB8:ACAD:40::1/64 |

### CORE-SW1 Configuration

```cisco
configure terminal

ip routing
ipv6 unicast-routing

interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 ipv6 address 2001:DB8:ACAD:10::1/64
 no shutdown
exit

interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 ipv6 address 2001:DB8:ACAD:20::1/64
 no shutdown
exit

interface Vlan30
 ip address 192.168.30.1 255.255.255.0
 ipv6 address 2001:DB8:ACAD:30::1/64
 no shutdown
exit

interface Vlan40
 ip address 192.168.40.1 255.255.255.0
 ipv6 address 2001:DB8:ACAD:40::1/64
 no shutdown
exit

end
```

These examples focus on gateway addressing and routing functionality. Applied access control policies are documented separately.

### Verification

```cisco
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
```

The initial IPv4 implementation verified all four SVIs in the up/up state and confirmed connected routes for all four internal IPv4 networks.

An operational SVI requires the associated VLAN and applicable Layer 2 connectivity to be operational.

## 2. Routed Interface Configuration

Two routed links connect CORE-SW1 and EDGE-R1.

### Transit Addressing

| Connection | IPv4 Network | IPv6 Prefix |
| --- | --- | --- |
| Primary CORE–EDGE | 10.0.0.0/30 | 2001:DB8:ACAD:100::/64 |
| Secondary CORE–EDGE | 10.0.0.4/30 | 2001:DB8:ACAD:400::/64 |
| EDGE–ISP | 203.0.113.0/30 | 2001:DB8:ACAD:200::/64 |
| External server network | 198.51.100.0/24 | 2001:DB8:ACAD:300::/64 |

### CORE-SW1

```cisco
configure terminal

interface GigabitEthernet1/0/2
 description ROUTED-LINK-TO-EDGE-R1
 no switchport
 ip address 10.0.0.1 255.255.255.252
 ipv6 address 2001:DB8:ACAD:100::1/64
 no shutdown
exit

interface GigabitEthernet1/0/3
 no switchport
 ip address 10.0.0.5 255.255.255.252
 ipv6 address 2001:DB8:ACAD:400::1/64
 no shutdown
exit

end
```

The `no switchport` command converts a supported multilayer switch interface into a routed Layer 3 interface.

### EDGE-R1

```cisco
configure terminal

ipv6 unicast-routing

interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 ipv6 address 2001:DB8:ACAD:100::2/64
 no shutdown
exit

interface GigabitEthernet0/2
 ip address 10.0.0.6 255.255.255.252
 ipv6 address 2001:DB8:ACAD:400::2/64
 no shutdown
exit

interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ipv6 address 2001:DB8:ACAD:200::1/64
 no shutdown
exit

end
```

### ISP-R1

```cisco
configure terminal

ipv6 unicast-routing

interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
 ipv6 address 2001:DB8:ACAD:200::2/64
 no shutdown
exit

interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
 ipv6 address 2001:DB8:ACAD:300::1/64
 no shutdown
exit

end
```

### External Server Addressing

| Parameter | Configuration |
| --- | --- |
| IPv4 address | 198.51.100.10/24 |
| IPv4 default gateway | 198.51.100.1 |
| IPv6 address | 2001:DB8:ACAD:300::10/64 |
| IPv6 default gateway | 2001:DB8:ACAD:300::1 |

The external networks use reserved documentation address ranges and represent simulated external resources rather than actual internet connectivity.

### Verification

```cisco
show ip interface brief
show ipv6 interface brief
show ip route connected
show ipv6 route
```

Directly connected neighbor reachability should be established before investigating more distant routing or application connectivity problems.

## 3. Historical IPv4 Static Routing

Static routing was initially implemented to establish connectivity between CORE-SW1 and EDGE-R1 before the dynamic routing implementation.

### Historical CORE-SW1 Default Route

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

### Historical EDGE-R1 Return Routes

```cisco
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1
ip route 192.168.30.0 255.255.255.0 10.0.0.1
ip route 192.168.40.0 255.255.255.0 10.0.0.1
```

These historical configuration examples demonstrate the original static routing implementation.

They should not be interpreted as instructions to reinstall the original static routes alongside the final OSPFv2 configuration.

### EDGE-R1 Upstream Default Route

EDGE-R1 uses a static IPv4 default route toward ISP-R1.

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

The default route provides a forwarding path for destinations that do not match a more specific routing table entry.

EDGE-R1 successfully reached the external server before PAT was implemented, establishing upstream routing functionality independently of address translation.

## 4. OSPFv2 Dynamic Routing

Single-area OSPFv2 provides dynamic IPv4 routing between CORE-SW1 and EDGE-R1.

The implementation supports internal network reachability and routing reconvergence across the two CORE–EDGE routed links.

### OSPFv2 Design

| Component | Configuration |
| --- | --- |
| Routing protocol | OSPFv2 |
| Process ID | 1 |
| Area | 0 |
| CORE-SW1 | Internal IPv4 network advertisement |
| EDGE-R1 | Upstream routing connectivity |
| Primary path | CORE Gi1/0/2 to EDGE Gi0/0 |
| Secondary path | CORE Gi1/0/3 to EDGE Gi0/2 |
| Backup interface cost | 100 on both devices |
| EDGE primary interface cost | 10 |

### Verified Path Preferences

| Path | CORE-SW1 Next Hop |
| --- | --- |
| Primary | 10.0.0.2 |
| Secondary | 10.0.0.6 |

OSPF selects paths using accumulated OSPF cost, subject to OSPF route-type preference.

The secondary link provides an alternate path when the preferred routing path becomes unavailable.

### Verified CORE-SW1 Backup Interface Configuration

```cisco
configure terminal

interface GigabitEthernet1/0/3
 ip ospf cost 100
exit

end
```

### Verified EDGE-R1 Interface Costs

```cisco
configure terminal

interface GigabitEthernet0/0
 ip ospf cost 10
exit

interface GigabitEthernet0/2
 ip ospf cost 100
exit

end
```

These settings were identified through the documented routing implementation and guided incident troubleshooting.

The complete OSPF process configuration, router IDs, network advertisements, and exact default-route advertisement statements will be consolidated separately from the original device running configurations.

### Verification

```cisco
show ip ospf neighbor
show ip ospf interface
show ip protocols
show ip route
show ip route ospf
```

Interface-specific inspection on CORE-SW1:

```cisco
show ip ospf interface GigabitEthernet1/0/2
show ip ospf interface GigabitEthernet1/0/3
```

### Documented Operational Results

- Both CORE–EDGE OSPF adjacencies reached the FULL state.
- CORE-SW1 preferred the default route through 10.0.0.2.
- During controlled primary-path failure, CORE-SW1 selected the alternate next hop 10.0.0.6.
- After primary-path restoration, CORE-SW1 returned to the preferred next hop.

These results were documented during guided incident verification.

### Routing Table Interpretation

| Route Code | Meaning |
| --- | --- |
| C | Directly connected network |
| L | Local interface address |
| S | Static route |
| O | OSPF intra-area route |
| O IA | OSPF inter-area route |
| O E2 | OSPF external type 2 route |
| * | Candidate default route |

This table provides supplementary routing reference information. Not every listed route type was necessarily present in the lab routing table.

### Administrative Distance

| Route Source | Default Administrative Distance |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| OSPF | 110 |

Administrative distance determines preference between competing route sources for the same destination prefix.

OSPF cost contributes to path selection between eligible OSPF routes, subject to route-type preference.

Longest-prefix matching determines which installed route is used when forwarding a packet.

These concepts are distinct and should not be treated interchangeably.

## 5. OSPFv2 Troubleshooting

The guided troubleshooting incidents included faults affecting OSPF adjacency formation and routing path preference.

### Passive-Interface Configuration

During INC-005, the primary CORE-SW1 routed interface was incorrectly configured as passive under OSPF process 1.

The backup adjacency remained FULL, but the primary adjacency was absent.

Interface inspection identified the following condition:

```text
No Hellos (Passive interface)
```

A passive OSPF interface does not form neighbor adjacencies because OSPF Hello exchanges are suppressed on that interface.

Passive interfaces can still advertise their associated networks when those networks participate in the OSPF process.

### Corrective Configuration

```cisco
configure terminal

router ospf 1
 no passive-interface GigabitEthernet1/0/2
exit

end
```

### Verification

```cisco
show ip ospf neighbor
show ip ospf interface GigabitEthernet1/0/2
show ip route
```

The primary adjacency was restored and CORE-SW1 recovered its intended primary default-route preference.

### Incorrect OSPF Interface Costs

The guided incidents also included deviations from the intended backup interface cost.

| Incident | Device and Interface | Incorrect Cost | Intended Cost |
| --- | --- | --- | --- |
| INC-005 | EDGE-R1 Gi0/2 | 250 | 100 |
| INC-006 | CORE-SW1 Gi1/0/3 | 5 | 100 |

The incorrect CORE-SW1 backup cost of 5 caused the backup path to be preferred despite both OSPF adjacencies remaining FULL.

Restoring the intended cost of 100 recovered the preferred primary path.

An incorrect OSPF metric can alter routing preference without necessarily causing a complete connectivity failure.

Adjacency state, installed routes, and actual endpoint connectivity must be verified separately.

These examples summarize routing-specific findings from existing guided incidents and are not counted as additional incidents.

## 6. IPv6 Static and Floating Static Routing

IPv6 routing uses connected routes, preferred static routes, and floating static backup routes.

Unlike the IPv4 implementation, the IPv6 environment does not use OSPFv3.

### CORE-SW1 Default Routes

```cisco
configure terminal

ipv6 route ::/0 2001:DB8:ACAD:100::2
ipv6 route ::/0 2001:DB8:ACAD:400::2 200

end
```

### EDGE-R1 Upstream Default Route

```cisco
ipv6 route ::/0 2001:DB8:ACAD:200::2
```

### EDGE-R1 Preferred Return Routes

The final preferred return routes specify both the outgoing interface and the IPv6 next-hop address.

```cisco
ipv6 route 2001:DB8:ACAD:10::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
ipv6 route 2001:DB8:ACAD:20::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
ipv6 route 2001:DB8:ACAD:30::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
ipv6 route 2001:DB8:ACAD:40::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
```

### EDGE-R1 Floating Static Return Routes

```cisco
ipv6 route 2001:DB8:ACAD:10::/64 2001:DB8:ACAD:400::1 200
ipv6 route 2001:DB8:ACAD:20::/64 2001:DB8:ACAD:400::1 200
ipv6 route 2001:DB8:ACAD:30::/64 2001:DB8:ACAD:400::1 200
ipv6 route 2001:DB8:ACAD:40::/64 2001:DB8:ACAD:400::1 200
```

### Route Preference

| Route | Administrative Distance |
| --- | --- |
| Preferred static route | 1 |
| Floating static backup route | 200 |

The floating static route becomes eligible for installation when the preferred route is no longer available and the backup next hop remains reachable.

Successful end-to-end IPv6 connectivity also requires appropriate return routing through ISP-R1.

The complete ISP-R1 IPv6 return-route configuration will be consolidated separately from the original device running configuration.

### Verification

```cisco
show ipv6 route
show ipv6 route static
show ipv6 interface brief
show running-config | include ipv6 route
```

Detailed controlled failover and failback verification is maintained separately.

## 7. IPv6 Return-Path Troubleshooting

During controlled primary-link failure testing, CORE-SW1 successfully selected its floating IPv6 default route.

However, EDGE-R1 initially retained the preferred IPv6 return routes toward the internal VLANs.

### Investigation

The investigation compared:

- CORE-SW1 IPv6 default-route selection.
- EDGE-R1 IPv6 return-route selection.
- Primary and secondary interface states.
- Backup next-hop reachability.
- End-to-end IPv6 connectivity.

### Corrective Action

The original next-hop-only preferred return routes were replaced with fully specified static routes containing both the outgoing interface and next-hop address.

Example for VLAN 20:

```cisco
configure terminal

no ipv6 route 2001:DB8:ACAD:20::/64 2001:DB8:ACAD:100::1

ipv6 route 2001:DB8:ACAD:20::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1

end
```

The corresponding correction was applied to all four internal VLAN prefixes.

### Verified Outcome

| Verification | Documented Result |
| --- | --- |
| CORE floating default route | Selected with AD 200 |
| CORE to backup EDGE neighbor | 5/5 ICMPv6 replies |
| CORE to external IPv6 server | 5/5 ICMPv6 replies |
| EDGE return routes | All four backup VLAN routes selected |
| USER-PC1 to external IPv6 server | 4/4 ICMPv6 replies |
| Primary-link restoration | Preferred routes restored |

The precise internal route-resolution mechanism responsible for the original behavior was not independently established.

The exercise demonstrated that successful outbound routing alone does not establish correct bidirectional connectivity.

IPv6 external connectivity uses native IPv6 routing rather than the IPv4 PAT mechanism.

## 8. IPv4 DHCP

CORE-SW1 provides centralized IPv4 DHCP services for the USERS and GUEST VLANs.

### DHCP Scope Configuration

| Parameter | USERS | GUEST |
| --- | --- | --- |
| VLAN | 20 | 40 |
| Network | 192.168.20.0/24 | 192.168.40.0/24 |
| Default gateway | 192.168.20.1 | 192.168.40.1 |
| Excluded addresses | .1–.20 | .1–.20 |
| DNS server option | 8.8.8.8 | 8.8.8.8 |
| Observed client address | 192.168.20.21 | 192.168.40.21 |

### CORE-SW1 Configuration

```cisco
configure terminal

ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.40.1 192.168.40.20

ip dhcp pool USERS
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
exit

ip dhcp pool GUEST
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 8.8.8.8
exit

end
```

The DHCP pool defines the network settings clients receive.

The excluded-address statements prevent specified addresses from being dynamically assigned.

The DNS server option reflects the documented DHCP configuration. It does not establish connectivity to the actual public DNS service within the simulated environment.

### Verification

```cisco
show ip dhcp binding
show ip dhcp pool
```

Documented results:

- USER-PC1 received 192.168.20.21.
- GUEST-LAPTOP1 received 192.168.40.21.
- Both clients received their corresponding default gateways.
- DHCP bindings confirmed successful dynamic assignment.

The observed addresses represent DHCP leases rather than permanent reservations.

Because CORE-SW1 hosts the DHCP pools and the corresponding VLAN gateways, a separate DHCP relay is not required for these directly connected client networks.

## 9. DHCP and ACL Interaction Troubleshooting

### Reported Symptom

During infrastructure regression testing, GUEST-LAPTOP1 failed to obtain a DHCP lease and fell back to APIPA addressing without a default gateway.

### Investigation

The following components were inspected:

- Guest wireless association.
- ACCESS-SW1 Fa0/5 connectivity.
- VLAN 40 membership.
- Trunk VLAN forwarding.
- MAC address learning.
- VLAN 40 SVI operational state.
- GUEST DHCP pool configuration.

A temporary static configuration using 192.168.40.21/24 successfully reached the VLAN 40 gateway at 192.168.40.1.

This isolated the failure to dynamic address assignment rather than general wireless or VLAN connectivity.

Temporarily detaching ACL 140 from Vlan40 allowed DHCP to succeed.

### Root Cause

An initial DHCP client request can originate from 0.0.0.0 before the client has received an IPv4 address.

The existing ACL permit statement matched traffic sourced from 192.168.40.0/24 but did not cover the initial DHCP exchange.

The request was therefore subject to the ACL's implicit deny.

### Corrective Configuration

The ACL was rebuilt with the DHCP exception preceding the existing restrictions.

The relevant DHCP permit statement was:

```cisco
access-list 140 permit udp any eq bootpc any eq bootps
```

This permits DHCP client-to-server UDP traffic using source port 68 and destination port 67.

The complete ACL configuration and attachment are maintained in the separate network security documentation.

The individual permit statement is not a complete ACL modification procedure. Rule ordering must be preserved.

### Verified Outcome

- Guest DHCP assignment succeeded after the corrected ACL was reapplied.
- Guest access to restricted internal networks remained blocked.
- Guest external IPv4 connectivity succeeded with 4/4 replies.
- The existing guest security policy and PAT functionality remained operational.

The troubleshooting process demonstrated the importance of evaluating network service dependencies before modifying access control policies.

### Additional DHCP Diagnostic Considerations

A later USER-PC1 connectivity issue was isolated to endpoint DHCP addressing rather than Port Security because the switch port was already Secure-up.

Renewing DHCP restored valid VLAN 20 addressing.

During INC-006, an unintended DHCP relay configuration was also identified on Vlan30:

```cisco
ip helper-address 192.168.10.10
```

The unintended statement was removed:

```cisco
configure terminal

interface Vlan30
 no ip helper-address 192.168.10.10
exit

end
```

This was a configuration deviation. A separate DHCP outage caused by that relay statement was not independently established.

## 10. IPv4 NAT/PAT

EDGE-R1 provides Port Address Translation for internal IPv4 networks communicating with the simulated external network.

### NAT Interface Roles

| Interface | Network Direction | NAT Role |
| --- | --- | --- |
| Gi0/0 | Primary internal CORE link | Inside |
| Gi0/2 | Secondary internal CORE link | Inside |
| Gi0/1 | Upstream ISP link | Outside |

The NAT inside designation identifies an interface facing the internal network.

The NAT outside designation identifies an interface facing the external network.

These commands identify translation boundaries. They do not assign IP addresses or independently create routing connectivity.

### NAT Classification ACL

```cisco
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255
access-list 1 permit 192.168.40.0 0.0.0.255
access-list 1 permit host 10.0.0.1
access-list 1 permit host 10.0.0.5
```

ACL 1 identifies the internal IPv4 source addresses eligible for translation.

The four network entries cover the internal VLANs.

The two host entries allow traffic sourced from the CORE-SW1 routed interface addresses to qualify for translation.

In this context, the ACL classifies traffic for NAT rather than acting as an interface traffic-filtering policy.

### PAT Configuration

Representative configuration for the final dual-link architecture:

```cisco
configure terminal

interface GigabitEthernet0/0
 ip nat inside
exit

interface GigabitEthernet0/2
 ip nat inside
exit

interface GigabitEthernet0/1
 ip nat outside
exit

ip nat inside source list 1 interface GigabitEthernet0/1 overload

end
```

PAT allows multiple internal hosts to share the EDGE-R1 outside interface address, 203.0.113.1.

TCP and UDP translations typically use transport-layer port information to distinguish flows.

ICMP translations can use ICMP identifiers to distinguish simultaneous echo exchanges.

### NAT Terminology

| Term | Meaning |
| --- | --- |
| Inside local | Internal host address as represented inside the network |
| Inside global | Internal host address as represented outside the network |
| Outside local | External host address as represented inside the network |
| Outside global | External host address as represented outside the network |

### Verification

```cisco
show ip nat translations
show ip nat statistics
show access-lists 1
show ip route
```

### Documented Before-and-After Results

| Verification | Before PAT | After PAT |
| --- | --- | --- |
| EDGE-R1 external server connectivity | Successful | Successful |
| MGMT-PC external server connectivity | Unsuccessful | Successful |
| NAT translation table | Empty | Active translations observed |
| Inside global address | Not applicable | 203.0.113.1 |

USER-PC1 also successfully reached the simulated external server following PAT implementation.

Translation output confirmed that private inside-local addresses were represented externally by the EDGE-R1 outside interface address.

GUEST-LAPTOP1 successfully reached the external server while remaining unable to reach restricted internal resources.

This demonstrated that PAT and the guest access control policy could operate together.

## 11. NAT/PAT Troubleshooting

### Missing NAT Classification Entry

During INC-005, EDGE-R1 retained its PAT configuration, but ACL 1 omitted the USERS network.

The affected source network was 192.168.20.0/24.

Client-originated external connectivity failed, NAT misses increased, and no corresponding translation appeared.

The missing classification statement was restored:

```cisco
configure terminal

access-list 1 permit 192.168.20.0 0.0.0.255

end
```

Subsequent client testing produced visible PAT translations and restored connectivity to the ISP-facing address.

A separate ISP interface subnet-mask fault also required correction before full external server connectivity was restored.

### Missing NAT Outside Interface Role

During INC-006, EDGE-R1 could reach external destinations, but USER-PC1 could not.

The NAT translation table did not contain the expected client translations.

Inspection identified that EDGE-R1 Gi0/1 was missing its NAT outside designation.

### Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet0/1
 ip nat outside
exit

end
```

The existing inside interface roles and PAT overload configuration were retained.

### Verified Outcome

- PAT translations appeared for USER-PC1.
- Inside-local address 192.168.20.21 translated to 203.0.113.1.
- Client external IPv4 connectivity recovered.
- External HTTP connectivity was successfully verified.

### Diagnostic Principle

Router-originated external connectivity does not independently prove that inside-source NAT is functioning for internal clients.

When the edge router can reach an external destination but an internal client cannot, relevant diagnostic areas include:

- Internal and return routing.
- NAT inside and outside interface roles.
- NAT classification ACLs.
- PAT overload configuration.
- Translation and statistics output.
- Applicable traffic-filtering policies.

These examples summarize existing guided incidents rather than additional troubleshooting tickets.

## 12. Routing and Network Services Troubleshooting Reference

| Reported Symptom | Diagnostic Commands |
| --- | --- |
| IPv4 gateway unreachable | show ip interface brief |
| IPv6 gateway unreachable | show ipv6 interface brief |
| Destination network unreachable | show ip route |
| IPv6 destination unreachable | show ipv6 route |
| OSPF adjacency unavailable | show ip ospf neighbor |
| Unexpected OSPF path | show ip ospf interface |
| Client fails to obtain IPv4 address | show ip dhcp pool |
| Unexpected DHCP assignment | show ip dhcp binding |
| Internal host cannot reach external IPv4 network | show ip nat translations |
| NAT translation unavailable | show ip nat statistics, show access-lists 1 |
| Suspected return-path problem | show ip route, show ipv6 route |
| Suspected intermediate forwarding failure | ping, traceroute |

### Structured Diagnostic Workflow

1. Establish the reported symptom and affected scope.
2. Verify interface state and local addressing.
3. Test default gateway reachability.
4. Inspect connected and learned routes.
5. Verify next-hop reachability.
6. Inspect applicable DHCP, NAT, or ACL configuration.
7. Verify the return path.
8. Determine the required corrective action.
9. Apply authorized configuration changes.
10. Repeat the original connectivity or application test.
11. Document the root cause, corrective action, and outcome.

This workflow represents a reusable troubleshooting reference rather than a claim that every command was executed during every incident.

## 13. Configuration Persistence

After successful configuration and operational verification, the intended running configuration is saved.

```cisco
copy running-config startup-config
```

The final dual-stack infrastructure configurations and known-good Packet Tracer baseline were saved during Step 42 of the infrastructure build.

Saving should follow successful validation rather than preserving an unverified or faulty configuration.

## Technical Skills Demonstrated

- Layer 3 switching and inter-VLAN routing.
- IPv4 and IPv6 interface configuration.
- Routed transit network implementation.
- Static and default routing.
- Single-area OSPFv2 routing.
- OSPF adjacency troubleshooting.
- OSPF interface-cost and path-preference analysis.
- Administrative distance and routing metric interpretation.
- IPv6 floating static routing.
- Bidirectional routing and return-path troubleshooting.
- Centralized IPv4 DHCP configuration.
- DHCP lease and pool verification.
- DHCP and ACL dependency troubleshooting.
- IPv4 NAT/PAT configuration.
- NAT classification ACL analysis.
- NAT interface-role troubleshooting.
- NAT translation table and statistics analysis.
- Layer 3 fault isolation.
- Configuration validation and persistence.

## Scope and Safety

All implementation and troubleshooting activities were performed within a simulated Cisco Packet Tracer environment.

The configurations are organized as technical references rather than complete device configurations or production deployment procedures.

Historical configuration examples are identified separately from the final architecture.

Recorded verification results represent documented lab observations rather than newly executed commands.

The IPv6 return-path and DHCP/ACL troubleshooting occurred during the infrastructure build.

The OSPFv2 and NAT/PAT incident examples summarize findings from existing guided incidents.

These examples are not counted as additional guided or independent incidents.

Detailed network security policies, controlled redundancy verification, and complete guided incident reports are maintained separately.

Complete sanitized device configurations and deployment instructions are planned as a future enhancement using the preserved Packet Tracer baseline.

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](../documentation/network-architecture.md)
- [VLAN & Switching Configurations](vlan-and-switching.md)
- [Main Project Overview](../../README.md)
