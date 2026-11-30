
# Cisco Network Redundancy & Baseline Verification

## Overview

This document describes the network redundancy mechanisms, controlled failure testing, routing recovery, and final operational baseline established within the Cisco Packet Tracer enterprise network.

The infrastructure implements complementary Layer 2 and Layer 3 resilience mechanisms:

- Rapid PVST+ for Layer 2 loop prevention and rapid spanning-tree convergence.
- LACP EtherChannel for access-to-core link aggregation.
- OSPFv2 for dynamic IPv4 routing and path recovery.
- IPv6 floating static routes for primary and backup path selection.
- Structured regression testing following infrastructure changes.

All activities were performed within an isolated Cisco Packet Tracer environment.

## 1. Redundancy Architecture

| Network Segment | Mechanism | Purpose |
| --- | --- | --- |
| ACCESS-SW1 to CORE-SW1 | LACP EtherChannel | Link aggregation and member-link redundancy |
| Layer 2 switching | Rapid PVST+ | Loop prevention and spanning-tree convergence |
| CORE-SW1 to EDGE-R1 — IPv4 | OSPFv2 | Dynamic routing and alternate-path selection |
| CORE-SW1 to EDGE-R1 — IPv6 | Floating static routes | Preferred and backup route selection |

### Logical Redundancy Topology

```mermaid
flowchart LR
    A["ACCESS-SW1"]
    C["CORE-SW1"]
    E["EDGE-R1"]
    I["ISP-R1"]
    S["EXT-APP-SRV"]

    A <-->|"Po1: Gi0/1 - Gi1/0/1"| C
    A <-->|"Po1: Gi0/2 - Gi1/0/4"| C
    C <-->|"Primary: Gi1/0/2 - Gi0/0"| E
    C <-->|"Backup: Gi1/0/3 - Gi0/2"| E
    E <--> I
    I <--> S
```

The two ACCESS–CORE physical links operate as one logical EtherChannel interface.

The two CORE–EDGE routed links remain separate Layer 3 interfaces.

IPv4 and IPv6 use the same physical routed links but maintain independent routing tables and path-selection mechanisms.

## 2. Layer 2 Loop Prevention — Rapid PVST+

Rapid PVST+ was implemented on CORE-SW1 and ACCESS-SW1.

CORE-SW1 was deliberately selected as the spanning-tree root bridge for all five configured VLANs.

### Root Bridge Configuration

| Device | Base Bridge Priority |
| --- | --- |
| CORE-SW1 | 4096 |
| ACCESS-SW1 | 32768 |

Applicable VLANs:

- VLAN 10 — MANAGEMENT
- VLAN 20 — USERS
- VLAN 30 — SERVERS
- VLAN 40 — GUEST
- VLAN 999 — PARKING

### Configuration Reference

On both switches:

```cisco
spanning-tree mode rapid-pvst
```

On CORE-SW1:

```cisco
spanning-tree vlan 10,20,30,40,999 priority 4096
```

### Observed VLAN 10 Verification

| Parameter | Observed Value |
| --- | --- |
| Spanning-tree protocol | RSTP |
| Root bridge priority | 4106 |
| ACCESS-SW1 bridge priority | 32778 |
| ACCESS root port before EtherChannel | Gi0/1 |
| Root path cost before EtherChannel | 4 |
| ACCESS root port after EtherChannel | Po1 |
| Root path cost after EtherChannel | 3 |
| Po1 port role and state | Root Forwarding |
| Fa0/1 port role and state | Designated Forwarding |
| Fa0/1 path cost | 19 |

The observed bridge priorities include the extended system ID associated with VLAN 10.

### Verification Commands

```cisco
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree root
```

Rapid PVST+ verification confirmed the intended root bridge and forwarding topology.

The detailed spanning-tree output did not show blocked active interfaces, although an earlier summary displayed unexpected blocking counts.

The reason for that discrepancy was not conclusively established.

Rapid PVST+ prevents Layer 2 loops and supports rapid convergence when alternate Layer 2 paths exist. It does not independently create redundant physical paths.

## 3. Layer 2 Link Aggregation — LACP EtherChannel

Two physical uplinks between ACCESS-SW1 and CORE-SW1 were combined into a single Layer 2 Port-channel using LACP.

### Physical Member Interfaces

| Device | Member Interfaces |
| --- | --- |
| CORE-SW1 | Gi1/0/1 and Gi1/0/4 |
| ACCESS-SW1 | Gi0/1 and Gi0/2 |

### Logical Interface Configuration

| Parameter | Setting |
| --- | --- |
| Port-channel | Po1 |
| Negotiation protocol | LACP |
| Negotiation mode | Active on both switches |
| Interface type | Layer 2 trunk |
| Encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10,20,30,40,999 |

### Documented CORE-SW1 Output

```text
1  Po1(SU)  LACP  Gig1/0/4(P) Gig1/0/1(P)
```

### Documented ACCESS-SW1 Output

```text
1  Po1(SU)  LACP  Gig0/2(P) Gig0/1(P)
```

### EtherChannel Flag Interpretation

| Flag | Meaning |
| --- | --- |
| S | Layer 2 Port-channel |
| U | Port-channel in use |
| P | Physical interface bundled in Port-channel |
| s | Suspended member |
| D | Down interface |

The final outputs confirmed that both physical interfaces were successfully bundled on each switch.

### Trunk Verification

Both switches reported:

- Po1 operating as an 802.1Q trunk.
- Native VLAN 999.
- Allowed and active VLANs 10,20,30,40,999.
- All five VLANs in spanning-tree forwarding state and not pruned.

Spanning tree treated Po1 as a single logical forwarding path rather than two independent physical trunks.

### Verification Commands

```cisco
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
show interfaces status
```

### Redundancy Scope

The two-member EtherChannel provides the architectural capability to tolerate a single member-link failure while another operational member remains available.

However, the documented build verification establishes successful aggregation and forwarding rather than a separately recorded physical member-link failure test.

No measured EtherChannel failover time or throughput improvement is claimed.

## 4. EtherChannel Compatibility Troubleshooting

During initial EtherChannel implementation, CORE-SW1 reported the following compatibility error:

```text
%EC-5-CANNOT_BUNDLE2: Gig1/0/4 is not compatible with Po1 and will be suspended (vlan mask is different).
```

### Investigation

The physical member interface had the intended trunk settings:

- Native VLAN 999.
- Allowed VLANs 10,20,30,40,999.

However, the logical Port-channel configuration had not yet been fully aligned.

The physical member entered a suspended state.

### Corrective Action

The logical Port-channel trunk configuration was aligned with the physical member configuration.

The affected CORE-SW1 interface was then removed from and re-added to the channel group.

```cisco
configure terminal

interface GigabitEthernet1/0/4
 no channel-group 1
 channel-group 1 mode active
exit

end
```

The interface transitioned from suspended to down while administratively disabled.

After the new physical interfaces were enabled, both members successfully joined the Port-channel.

### Verified Outcome

- Po1 reached the SU state on both switches.
- Both physical interfaces displayed the P flag.
- Expected VLANs were forwarded through Po1.
- Rapid PVST+ recognized Po1 as the logical root path on ACCESS-SW1.

The exact reason the member remained suspended until it was removed and re-added was not independently established.

This recovery sequence represents the observed behavior in the lab rather than a universal Cisco IOS requirement.

## 5. Layer 3 Routed-Link Redundancy

CORE-SW1 and EDGE-R1 are connected through two independent routed links.

### Primary Routed Link

| Parameter | CORE-SW1 | EDGE-R1 |
| --- | --- | --- |
| Interface | Gi1/0/2 | Gi0/0 |
| IPv4 address | 10.0.0.1/30 | 10.0.0.2/30 |
| IPv6 address | 2001:DB8:ACAD:100::1/64 | 2001:DB8:ACAD:100::2/64 |

### Secondary Routed Link

| Parameter | CORE-SW1 | EDGE-R1 |
| --- | --- | --- |
| Interface | Gi1/0/3 | Gi0/2 |
| IPv4 address | 10.0.0.5/30 | 10.0.0.6/30 |
| IPv6 address | 2001:DB8:ACAD:400::1/64 | 2001:DB8:ACAD:400::2/64 |

The primary link provides the preferred forwarding path.

The secondary link provides an alternate forwarding path when the preferred link becomes unavailable.

Both links connect the same two infrastructure devices.

This design provides link-level redundancy rather than device-level redundancy.

## 6. IPv4 Redundancy — OSPFv2

IPv4 routing redundancy is provided through single-area OSPFv2.

### Intended Routing Design

| Parameter | Configuration |
| --- | --- |
| OSPF process | 1 |
| OSPF area | 0 |
| Primary CORE next hop | 10.0.0.2 |
| Secondary CORE next hop | 10.0.0.6 |
| CORE backup interface cost | 100 |
| EDGE primary interface cost | 10 |
| EDGE backup interface cost | 100 |

OSPF route selection considers route type and applicable routing metrics.

For equivalent external type 2 routes, internal OSPF path cost to the advertising router or forwarding address can determine the preferred path.

The higher backup interface cost supports primary-path preference while retaining an alternate path.

### Normal Operational State

- Both routed links are operational.
- Both CORE–EDGE OSPF adjacencies reach the FULL state.
- CORE-SW1 installs its preferred default route through 10.0.0.2.
- The secondary adjacency remains available.

### Verification Commands

```cisco
show ip ospf neighbor
show ip ospf interface
show ip route
show ip route ospf
show ip interface brief
```

### Important Distinction

An OSPF neighbor reaching the FULL state does not independently establish that the intended route is selected.

Neighbor state, routing-table entries, and endpoint connectivity must be evaluated separately.

## 7. IPv4 Failover and Failback Verification

IPv4 routed-link redundancy was verified during guided incidents INC-002 and INC-005.

### INC-002 — Primary Link Failure

During the incident, CORE-SW1 Gi1/0/2 was administratively disabled.

The secondary interface Gi1/0/3 remained operational.

### Observed Backup Default Route

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.0.6
```

### Documented Backup-Path Verification

| Test | Observed Result |
| --- | --- |
| Primary CORE interface | Administratively down |
| Secondary CORE interface | Up/up |
| Backup OSPF adjacency | FULL/DR |
| Installed default next hop | 10.0.0.6 |
| CORE ping to backup EDGE interface | 5/5 |
| CORE ping to external IPv4 server | 5/5 |

These results confirmed an operational alternate path for CORE-originated traffic.

They did not independently prove that all internal clients could reach external destinations.

Separate DHCP and NAT configuration faults also required correction during the incident.

### Primary Interface Restoration

```cisco
configure terminal

interface GigabitEthernet1/0/2
 no shutdown
exit

end
```

Immediately after restoration, the primary OSPF neighbor briefly displayed 2WAY/DROTHER while the default route continued using the secondary path.

A subsequent routing-table inspection confirmed preferred-path restoration.

### Observed Restored Default Route

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.0.2
```

The intermediate neighbor state and temporary retention of the backup route represented observed routing convergence rather than a persistent new fault.

### INC-005 — Controlled Failover and Failback

After restoring the intended OSPF adjacency and interface-cost configuration, a controlled primary-path failure test was performed.

| Test Stage | CORE Default Next Hop |
| --- | --- |
| Normal operation | 10.0.0.2 |
| Primary path unavailable | 10.0.0.6 |
| Primary path restored | 10.0.0.2 |

The test confirmed alternate-path selection and restoration of the preferred path.

No precise convergence duration or production availability measurement was recorded.

## 8. OSPF Path-Preference Troubleshooting

The guided incidents also included incorrect OSPF interface costs.

| Incident | Interface | Incorrect Cost | Intended Cost |
| --- | --- | --- | --- |
| INC-005 | EDGE-R1 Gi0/2 | 250 | 100 |
| INC-006 | CORE-SW1 Gi1/0/3 | 5 | 100 |

During INC-006, both OSPF adjacencies were FULL, but CORE-SW1 incorrectly preferred the secondary path.

The backup interface cost was restored to 100.

```cisco
configure terminal

interface GigabitEthernet1/0/3
 ip ospf cost 100
exit

end
```

The preferred primary default route was restored.

The incorrect cost represented a routing-policy deviation rather than the established cause of the separate external IPv4 connectivity outage.

This demonstrated the distinction between routing availability and intended routing preference.

## 9. IPv6 Redundancy — Floating Static Routes

IPv6 redundancy uses preferred static routes and floating static backup routes.

### Administrative Distance

| Route Type | Administrative Distance |
| --- | --- |
| Preferred static route | 1 |
| Floating static backup route | 200 |

The preferred route is selected while it remains eligible for installation.

The floating static route becomes eligible when the preferred route is unavailable and the backup next hop remains reachable.

The backup route remains configured even when it is absent from the active routing table.

### CORE-SW1 Default Routes

```cisco
ipv6 route ::/0 2001:DB8:ACAD:100::2
ipv6 route ::/0 2001:DB8:ACAD:400::2 200
```

### EDGE-R1 Return Routing

EDGE-R1 maintains preferred and floating static return routes for all four internal VLAN prefixes.

The preferred return routes use the primary interface and next-hop address.

The floating return routes use the secondary CORE-SW1 next-hop address with administrative distance 200.

EDGE-R1 maintains a separate upstream IPv6 default route toward ISP-R1.

Detailed route configurations are maintained in the Routing & Network Services documentation.

### Failure Detection Limitations

Floating static routes provide backup-path selection when the preferred route becomes ineligible for installation.

Without additional reachability tracking, floating static routes do not necessarily detect every upstream forwarding failure when the preferred interface and next hop remain operational.

## 10. IPv6 Controlled Failure and Return-Path Troubleshooting

### Initial Controlled Failure

The primary CORE-SW1 routed interface was administratively disabled.

```cisco
configure terminal

interface GigabitEthernet1/0/2
 shutdown
exit

end
```

CORE-SW1 successfully selected its floating IPv6 default route through the secondary link.

### Initial Observed Results

| Verification | Observed Result |
| --- | --- |
| CORE floating default route | Selected with AD 200 |
| CORE backup next-hop ping | 5/5 |
| CORE external IPv6 server ping | 5/5 |
| EDGE primary interface | Up/down |
| EDGE secondary interface | Up/up |
| EDGE internal VLAN return routes | Primary routes incorrectly retained |

The successful CORE-originated pings did not independently establish correct return routing for all internal VLAN clients.

### Investigation

EDGE-R1 retained the original preferred VLAN routes through the primary IPv6 next-hop address despite the loss of the directly connected primary transit network.

The original preferred static routes specified only a global IPv6 next-hop address.

The precise internal route-resolution mechanism was not independently proven.

### Corrective Action

The preferred EDGE-R1 return routes were replaced with fully specified static routes containing both the outgoing interface and the IPv6 next-hop address.

Example for VLAN 20:

```cisco
configure terminal

no ipv6 route 2001:DB8:ACAD:20::/64 2001:DB8:ACAD:100::1

ipv6 route 2001:DB8:ACAD:20::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1

end
```

The corresponding correction was applied to all four internal VLAN prefixes.

The existing floating static routes remained unchanged.

### Verified Backup Return Routes

With the primary link still unavailable, EDGE-R1 installed all four internal VLAN return routes through the secondary next hop:

```text
2001:DB8:ACAD:400::1
```

The backup routes were installed with administrative distance 200.

### Client Verification

USER-PC1 successfully reached the external IPv6 server with 4/4 replies after the return-path correction.

This established client-level IPv6 connectivity through the corrected backup routing configuration.

### Primary-Link Restoration

The primary CORE-SW1 routed interface was restored.

```cisco
configure terminal

interface GigabitEthernet1/0/2
 no shutdown
exit

end
```

The preferred IPv6 routes were restored.

### Verification Commands

```cisco
show ipv6 route
show ipv6 interface brief
show ip interface brief
show running-config | include ipv6 route
```

### Troubleshooting Principle

Successful outbound routing alone does not establish correct bidirectional connectivity.

Both forwarding and return-path selection must be verified before declaring redundancy operational.

## 11. Dual-Stack Redundancy Comparison

| Characteristic | IPv4 | IPv6 |
| --- | --- | --- |
| Routing mechanism | OSPFv2 | Static and floating static routes |
| Preferred-path selection | OSPF route selection and cost | Administrative distance |
| Primary CORE next hop | 10.0.0.2 | 2001:DB8:ACAD:100::2 |
| Backup CORE next hop | 10.0.0.6 | 2001:DB8:ACAD:400::2 |
| Backup preference mechanism | Higher OSPF interface cost | Higher administrative distance |
| External address translation | IPv4 PAT | Not used |
| Controlled failover | Verified | Verified |
| Preferred-path restoration | Verified | Verified |

IPv4 and IPv6 redundancy must be evaluated independently.

Successful IPv4 failover does not establish equivalent IPv6 failover behavior.

The IPv6 return-path issue demonstrated why independent protocol verification is necessary.

## 12. Final Dual-Stack Known-Good Baseline

The final operational baseline was established during Step 42 of the infrastructure build.

Rapid PVST+ and LACP had already been verified during Steps 40 and 41.

The Step 42 regression focused on endpoint connectivity, addressing, security policies, and network service functionality.

### ACCESS-SW1 VLAN Verification

| Interface | VLAN | Purpose |
| --- | --- | --- |
| Fa0/1 | 10 | Management workstation |
| Fa0/2 | 20 | User workstation |
| Fa0/3–Fa0/4 | 30 | Internal server and printer |
| Fa0/5 | 40 | Guest wireless access point |
| Fa0/6–Fa0/24 | 999 | Unused and administratively disabled |
| Gi0/1–Gi0/2 | Trunk | EtherChannel members |

### USER-PC1 Addressing

| Parameter | Verified Value |
| --- | --- |
| IPv4 address | 192.168.20.21/24 |
| IPv4 gateway | 192.168.20.1 |
| IPv6 address | 2001:DB8:ACAD:20::21/64 |
| IPv6 gateway | 2001:DB8:ACAD:20::1 |

The IPv4 address was assigned through DHCP.

## 13. Final Connectivity Regression

### USER-PC1 Connectivity

| Test | Destination | Documented Result |
| --- | --- | --- |
| IPv4 gateway ping | 192.168.20.1 | 4/4 |
| External IPv4 ping — initial test | 198.51.100.10 | 3/4 |
| External IPv4 ping — retest | 198.51.100.10 | 4/4 |
| IPv6 gateway ping | 2001:DB8:ACAD:20::1 | 4/4 |
| External IPv6 ping | 2001:DB8:ACAD:300::10 | 4/4 |

The initial external IPv4 result is retained alongside the successful retest.

The cause of the initial missed reply was not conclusively established.

### GUEST-LAPTOP1 Connectivity

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| Ping MGMT-PC — 192.168.10.10 | Blocked | 0/4 |
| Ping INT-SRV1 — 192.168.30.10 | Blocked | 0/4 |
| Ping EXT-APP-SRV — 198.51.100.10 | Permitted | 4/4 |

The guest internal connectivity tests returned unreachable responses from the VLAN 40 gateway.

The external IPv4 test confirmed that guest isolation did not prevent intended external connectivity.

## 14. Final Security Regression

### Application and Management Access

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| USER-PC1 HTTP to INT-SRV1 | Permit | Successful |
| USER-PC1 FTP to INT-SRV1 | Deny | Failed as intended |
| MGMT-PC SSH to CORE-SW1 | Permit | Successful |
| USER-PC1 SSH to CORE-SW1 | Deny | Blocked |

### ACCESS-SW1 Port Security

| Parameter | Verified State |
| --- | --- |
| Interface | Fa0/2 |
| Port Security | Enabled |
| Port status | Secure-up |
| Violation mode | Shutdown |
| Maximum secure MAC addresses | 1 |
| Sticky MAC addresses | 1 |
| Security violations | 0 |

The final regression confirmed that intended network services and security controls remained operational after the infrastructure changes.

The Step 42 verification does not independently establish every possible IPv6 security policy outcome.

Detailed security policy verification is maintained separately.

## 15. Baseline Configuration Persistence

Following successful regression testing, the startup configurations were saved on all four Cisco infrastructure devices.

| Device | Startup Configuration |
| --- | --- |
| CORE-SW1 | Saved |
| ACCESS-SW1 | Saved |
| EDGE-R1 | Saved |
| ISP-R1 | Saved |

### Configuration Save Command

```cisco
copy running-config startup-config
```

Saving the device configurations and preserving the Packet Tracer project file are separate operations.

Both were completed at the final baseline checkpoint.

### Packet Tracer File Separation

| File | Purpose |
| --- | --- |
| Lab2_DualStack_KnownGood_Baseline.pkt | Preserved operational baseline |
| Lab2_PacketTracer_Troubleshooting_Working.pkt | Controlled fault injection and troubleshooting |

The known-good baseline is preserved separately from the troubleshooting working copy.

This separation allows controlled troubleshooting exercises without intentionally modifying the preserved reference environment.

The filenames identify the locally maintained simulation files and do not imply that those files are currently available in this repository.

## 16. Operational Verification Reference

| Verification Area | Diagnostic Commands |
| --- | --- |
| Physical switch interface state | show interfaces status |
| IPv4 interface state | show ip interface brief |
| IPv6 interface state | show ipv6 interface brief |
| VLAN membership | show vlan brief |
| Trunk forwarding | show interfaces trunk |
| EtherChannel membership | show etherchannel summary |
| Spanning-tree root and forwarding | show spanning-tree vlan 10 |
| OSPF neighbor state | show ip ospf neighbor |
| OSPF interface costs | show ip ospf interface |
| IPv4 route selection | show ip route |
| IPv6 route selection | show ipv6 route |
| DHCP assignment | show ip dhcp binding |
| IPv4 security policy | show access-lists |
| IPv6 security policy | show ipv6 access-list |
| NAT/PAT functionality | show ip nat translations |
| Port Security | show port-security interface |
| Endpoint connectivity | ping, traceroute |

This table provides a reusable operational reference.

Commands should be executed on the appropriate infrastructure device or endpoint.

It does not imply that every listed command was executed during every verification stage.

## 17. Structured Failover Verification Workflow

The following workflow consolidates the operational lessons demonstrated during the lab.

1. Establish the expected primary and backup topology.
2. Record the known-good interface and routing state.
3. Verify normal endpoint and application connectivity.
4. Perform an authorized, controlled primary-link failure.
5. Inspect interface states and routing protocol behavior.
6. Verify that the alternate route is installed.
7. Verify return-path selection.
8. Test connectivity from an actual client.
9. Restore the primary link.
10. Allow routing convergence to complete.
11. Verify restoration of the preferred route.
12. Repeat relevant connectivity and security tests.
13. Document the results and any remaining deviations.
14. Preserve the validated operational baseline.

In a production environment, disruptive testing and configuration changes require appropriate authorization and change-control procedures.

## 18. Infrastructure and Troubleshooting Status

| Component | Status |
| --- | --- |
| Cisco infrastructure build | Complete |
| IPv4 and IPv6 implementation | Complete |
| Rapid PVST+ configuration and verification | Complete |
| LACP EtherChannel configuration and verification | Complete |
| IPv4 routed-link failover and failback | Verified |
| IPv6 routed-link failover and failback | Verified |
| Step 42 operational baseline | Verified and saved |
| Guided Cisco troubleshooting incidents | 6/6 complete |
| Independent Cisco troubleshooting incidents | 0/6 complete |

The infrastructure build and guided troubleshooting phase are complete.

Independent troubleshooting tickets remain pending and are tracked separately.

## Technical Skills Demonstrated

- Layer 2 and Layer 3 resilience design.
- Rapid PVST+ configuration and verification.
- Root bridge selection and path-cost interpretation.
- LACP EtherChannel implementation.
- EtherChannel compatibility troubleshooting.
- OSPFv2 neighbor and routing-table analysis.
- Dynamic IPv4 route failover and failback.
- OSPF interface-cost troubleshooting.
- IPv6 floating static route configuration.
- Bidirectional IPv6 return-path troubleshooting.
- Controlled infrastructure failure testing.
- Routing reconvergence verification.
- Dual-stack connectivity testing.
- Positive and negative security policy testing.
- Operational baseline documentation.
- Configuration persistence.
- Separation of baseline and troubleshooting environments.

## Scope and Limitations

All implementation and troubleshooting activities were performed within a simulated Cisco Packet Tracer environment.

The redundancy design provides alternate links between existing infrastructure devices.

It does not provide redundant core switches, redundant edge routers, redundant ISP connections, or complete device-level high availability.

Rapid PVST+ and EtherChannel were operationally verified, but a separately documented physical EtherChannel member failure test is not claimed.

The original Gigabit-capable ACCESS–CORE uplink was observed operating at 100 Mbps/full duplex without interface errors. The cause of that negotiated speed was not conclusively established.

No production SLA, measured convergence time, zero-packet-loss guarantee, or throughput benchmark is claimed.

Recorded verification results represent documented lab observations rather than newly executed commands.

The guided incident examples are summaries of existing incidents and are not counted as additional troubleshooting tickets.

Complete sanitized device configurations and deployment validation are planned as a future enhancement.

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](network-architecture.md)
- [VLAN & Switching Configurations](../configurations/vlan-and-switching.md)
- [Routing & Network Services](../configurations/routing-and-network-services.md)
- [Network Security Configurations](../configurations/network-security.md)
- [Main Project Overview](../../README.md)
