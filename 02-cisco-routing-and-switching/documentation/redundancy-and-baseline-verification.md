# Cisco Network Redundancy & Baseline Verification

## Overview

This document describes the network redundancy mechanisms, controlled failure testing, routing recovery, and final operational baseline established within the Cisco Packet Tracer enterprise network.

The infrastructure implements complementary Layer 2 and Layer 3 resilience mechanisms:

- Rapid PVST+ for Layer 2 loop prevention and rapid spanning-tree convergence.
- LACP EtherChannel for access-to-core link aggregation.
- OSPFv2 for dynamic IPv4 routing and alternate-path recovery.
- IPv6 floating static routes for primary and backup path selection.
- Structured regression testing following infrastructure changes.
- Known-good baseline preservation and controlled troubleshooting.

All activities were performed within an isolated Cisco Packet Tracer environment.

Documented implementation results, infrastructure build troubleshooting, guided troubleshooting tickets, and supplementary technical reference material are distinguished throughout this document.

---

## 1. Redundancy Architecture

| Network Segment | Mechanism | Purpose |
| --- | --- | --- |
| ACCESS-SW1 to CORE-SW1 | LACP EtherChannel | Link aggregation and member-link redundancy |
| Layer 2 switching | Rapid PVST+ | Loop prevention and spanning-tree convergence |
| CORE-SW1 to EDGE-R1 — IPv4 | OSPFv2 | Dynamic routing and alternate-path selection |
| CORE-SW1 to EDGE-R1 — IPv6 | Floating static routes | Preferred and backup route selection |
| EDGE-R1 to ISP-R1 | Single routed link | Simulated external network connectivity |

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

### Redundancy and Availability Terminology

| Term | Meaning |
| --- | --- |
| Redundancy | Additional components or paths that can replace unavailable components or paths |
| Failover | Transition from an unavailable preferred path to an operational alternate path |
| Failback | Restoration of the intended preferred path following recovery |
| Convergence | The process through which network devices adjust to topology or routing changes |
| HA | High Availability — an architecture designed to minimize service downtime |
| Fault tolerance | Continued operation despite specified component failures |
| SPOF | Single Point of Failure |
| SLA | Service Level Agreement |

The documented infrastructure provides link-level redundancy rather than complete device-level high availability.

CORE-SW1, ACCESS-SW1, EDGE-R1, and ISP-R1 remain single points of failure for their respective functions.

The single EDGE–ISP routed connection also remains a potential point of failure.

No production availability guarantee or SLA is associated with this simulated infrastructure.

---

## 2. Layer 2 Loop Prevention — Rapid PVST+

Rapid PVST+ was implemented on CORE-SW1 and ACCESS-SW1.

CORE-SW1 was deliberately selected as the intended spanning-tree root bridge for all five configured VLANs.

### Spanning-Tree Terminology

| Term | Meaning |
| --- | --- |
| STP | Spanning Tree Protocol |
| RSTP | Rapid Spanning Tree Protocol |
| PVST+ | Per-VLAN Spanning Tree Plus |
| Rapid PVST+ | Rapid Per-VLAN Spanning Tree Plus |
| BPDU | Bridge Protocol Data Unit |
| Bridge ID | Identifier incorporating bridge priority, extended system ID, and MAC address |
| Root bridge | Central reference bridge for a spanning-tree instance |
| Root port | Preferred switch port toward the root bridge |
| Designated port | Port selected to forward traffic toward a network segment |
| Path cost | Value used to evaluate spanning-tree paths |
| FWD | Forwarding state |
| P2p | Point-to-point link type |

Rapid PVST+ is Cisco's per-VLAN implementation of rapid spanning-tree functionality.

It allows separate spanning-tree instances for individual VLANs and supports faster convergence than traditional STP.

### Root Bridge Configuration

| Device | Base Bridge Priority |
| --- | --- |
| CORE-SW1 | 4096 |
| ACCESS-SW1 | 32768 |

Applicable VLANs:

- VLAN 10 — MANAGEMENT.
- VLAN 20 — USERS.
- VLAN 30 — SERVERS.
- VLAN 40 — GUEST.
- VLAN 999 — PARKING.

### Configuration Reference

On both switches:

```cisco
spanning-tree mode rapid-pvst
```

On CORE-SW1:

```cisco
spanning-tree vlan 10,20,30,40,999 priority 4096
```

### Design Rationale

The switch with the lowest bridge ID becomes the root bridge for the applicable spanning-tree instance.

Configuring CORE-SW1 with a lower bridge priority makes root bridge selection predictable.

This avoids relying exclusively on default bridge priorities and MAC-address-based tie-breaking.

CORE-SW1 was selected because it provides the central switching and inter-VLAN routing functions within the documented topology.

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

CORE-SW1:

```text
4096 + 10 = 4106
```

ACCESS-SW1:

```text
32768 + 10 = 32778
```

The displayed values therefore remain consistent with the configured base bridge priorities.

### Verification Commands

```cisco
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree root
```

Rapid PVST+ verification confirmed the intended root bridge and forwarding topology.

The detailed spanning-tree output did not show blocked active interfaces, although an earlier summary displayed unexpected blocking counts.

The reason for that discrepancy was not conclusively established.

### Operational Significance

Rapid PVST+ prevents Layer 2 forwarding loops and supports rapid convergence when alternate Layer 2 paths exist.

It does not independently create redundant physical paths.

The subsequent EtherChannel implementation allowed both ACCESS–CORE physical uplinks to operate as one logical spanning-tree path.

The documented implementation establishes root bridge selection and forwarding-state verification rather than a measured spanning-tree convergence benchmark.

---

## 3. Layer 2 Link Aggregation — LACP EtherChannel

Two physical uplinks between ACCESS-SW1 and CORE-SW1 were combined into a single Layer 2 Port-channel using LACP.

### Link Aggregation Terminology

| Term | Meaning |
| --- | --- |
| LACP | Link Aggregation Control Protocol |
| EtherChannel | Cisco technology for combining compatible physical links into one logical interface |
| Port-channel | Logical interface representing aggregated physical links |
| Po1 | Port-channel 1 |
| Active mode | Initiates LACP negotiation |
| Passive mode | Responds to LACP negotiation |
| IEEE 802.1Q | VLAN tagging standard used on trunk links |

LACP allows compatible interfaces to negotiate membership in a logical link aggregation group.

Active-to-active and active-to-passive negotiation can establish an LACP bundle.

Passive-to-passive negotiation does not initiate bundle formation.

The documented implementation uses active mode on both switches.

### Physical Member Interfaces

| Device | Member Interfaces |
| --- | --- |
| CORE-SW1 | Gi1/0/1 and Gi1/0/4 |
| ACCESS-SW1 | Gi0/1 and Gi0/2 |

### Physical Link Mapping

| ACCESS-SW1 | CORE-SW1 |
| --- | --- |
| Gi0/1 | Gi1/0/1 |
| Gi0/2 | Gi1/0/4 |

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

### Design Rationale

Without aggregation, parallel Layer 2 links can create a switching loop unless controlled by spanning tree.

EtherChannel combines compatible physical links into one logical interface.

Spanning tree can therefore treat the aggregated uplink as a single logical forwarding path.

The design provides:

- Aggregate link-capacity potential.
- Logical uplink simplification.
- Member-link redundancy.
- Consistent trunk VLAN forwarding.
- Continued forwarding capability when an individual member fails, subject to the remaining bundle configuration and link health.

Traffic distribution across physical members depends on the supported load-balancing mechanism.

Aggregate link capacity does not mean that a single traffic flow automatically receives the combined bandwidth of every member.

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
| I | Stand-alone interface |

The final outputs confirmed that both physical interfaces were successfully bundled on each switch.

### Trunk Verification

Both switches reported:

- Po1 operating as an 802.1Q trunk.
- Native VLAN 999.
- Allowed and active VLANs 10,20,30,40,999.
- All five VLANs in spanning-tree forwarding state and not pruned.

The physical members were not listed separately as operational trunks because the logical Port-channel represented the aggregated trunk.

### Spanning-Tree Integration

The documented ACCESS-SW1 VLAN 10 output included:

```text
Po1  Root FWD  3  128.28  P2p
```

| Parameter | Interpretation |
| --- | --- |
| Po1 | Logical Port-channel interface |
| Root | Root port role |
| FWD | Forwarding state |
| 3 | Observed spanning-tree path cost |
| 128.28 | Port priority and port identifier |
| P2p | Point-to-point link type |

The output confirms that spanning tree recognized Po1 as the logical root port toward CORE-SW1.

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

The physical member-failure test was identified in the roadmap, but its completion was not separately established.

No measured EtherChannel failover time, aggregate throughput benchmark, or zero-packet-loss guarantee is claimed.

---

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

EtherChannel requires compatible member interface settings.

Configuration mismatches can prevent an interface from successfully joining the logical bundle.

### Corrective Action

The logical Port-channel trunk configuration was aligned with the physical member configuration.

The affected member remained suspended after the initial alignment.

The CORE-SW1 interface was then removed from and re-added to the channel group.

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

### Documented Recovery Sequence

1. Identify the EtherChannel VLAN mask compatibility error.
2. Inspect the physical member and logical Port-channel settings.
3. Align the intended trunk VLAN configuration.
4. Observe the persistent suspended-member state.
5. Remove and re-add the affected channel-group membership.
6. Observe the transition from suspended to down.
7. Enable the new physical interfaces.
8. Verify successful aggregation on both switches.
9. Verify trunk VLAN forwarding.
10. Verify spanning-tree recognition of the logical interface.

### Verified Outcome

- Po1 reached the SU state on both switches.
- Both physical interfaces displayed the P flag.
- Expected VLANs were forwarded through Po1.
- Rapid PVST+ recognized Po1 as the logical root path on ACCESS-SW1.

The exact reason the member remained suspended until it was removed and re-added was not independently established.

This recovery sequence represents the observed behavior in the lab rather than a universal Cisco IOS requirement.

### Related Guided Troubleshooting

Subsequent guided troubleshooting tickets INC-001 and INC-003 included trunk VLAN and EtherChannel membership findings.

These findings are documented in the individual guided troubleshooting tickets and VLAN & Switching Configurations reference.

Portfolio Screenshot #17 displays degraded EtherChannel membership rather than independently establishing complete bundle restoration.

It must not be interpreted as direct Port Security evidence.

### Troubleshooting Takeaway

An operational Port-channel does not independently prove that every intended physical member is successfully bundled.

The logical interface state, individual member flags, trunk configuration, and actual traffic forwarding must be evaluated together.

The original EtherChannel compatibility troubleshooting occurred during the infrastructure build and is not counted as an additional guided or independent troubleshooting ticket.

---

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

The primary link provides the intended preferred forwarding path.

The secondary link provides an alternate forwarding path when the preferred link becomes unavailable.

### Design Rationale

Unlike the ACCESS–CORE Layer 2 uplinks, the CORE–EDGE links remain separate routed interfaces.

This allows each routed link to maintain its own addressing and participate independently in route selection.

IPv4 uses OSPFv2 interface costs and dynamic routing behavior.

IPv6 uses preferred static routes and floating static backup routes.

Both links connect the same two infrastructure devices.

This design provides link-level redundancy rather than device-level redundancy.

---

## 6. IPv4 Redundancy — OSPFv2

IPv4 routing redundancy is provided through OSPFv2.

### OSPF Terminology

| Term | Meaning |
| --- | --- |
| OSPF | Open Shortest Path First |
| OSPFv2 | Open Shortest Path First Version 2 |
| IGP | Interior Gateway Protocol |
| SPF | Shortest Path First |
| LSA | Link-State Advertisement |
| LSDB | Link-State Database |
| DR | Designated Router |
| BDR | Backup Designated Router |
| DROTHER | OSPF router that is neither DR nor BDR on the applicable segment |
| AD | Administrative Distance |
| FULL | Fully established OSPF adjacency state |
| 2-Way | Bidirectional OSPF Hello communication state |

OSPF is a link-state Interior Gateway Protocol used to exchange routing information within an administrative routing domain.

OSPF routers exchange link-state information and use the Shortest Path First algorithm to calculate routing paths.

### Intended Routing Design

| Parameter | Configuration |
| --- | --- |
| OSPF process | 1 |
| Intended OSPF area | 0 |
| Primary CORE next hop | 10.0.0.2 |
| Secondary CORE next hop | 10.0.0.6 |
| CORE primary interface cost | 10 |
| CORE backup interface cost | 100 |
| EDGE primary interface cost | 10 |
| EDGE backup interface cost | 100 |

The original roadmap identifies single-area OSPFv2 using area 0 as the intended routing design.

The process number and interface-cost settings are supported by the guided troubleshooting documentation and portfolio evidence descriptions.

These parameters do not constitute a complete captured OSPF running configuration.

### Interface Cost Design

| Device | Primary Interface | Primary Cost | Backup Interface | Backup Cost |
| --- | --- | --- | --- | --- |
| CORE-SW1 | Gi1/0/2 | 10 | Gi1/0/3 | 100 |
| EDGE-R1 | Gi0/0 | 10 | Gi0/2 | 100 |

The higher backup interface cost supports primary-path preference while retaining an alternate path.

OSPF interface costs are directional.

The costs configured on CORE-SW1 and EDGE-R1 influence their respective routing calculations.

This distinction is important when investigating asymmetric routing or unexpected return-path selection.

### OSPF Route Selection

OSPF route selection considers route type and applicable routing metrics.

For otherwise equivalent external type 2 routes, internal OSPF path cost to the advertising router or forwarding address can determine the preferred path.

The configured interface cost should not be confused with the external type 2 metric displayed in an installed route.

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

Neighbor state, interface costs, routing-table entries, and endpoint connectivity must be evaluated separately.

---

## 7. IPv4 Failover and Failback Verification

IPv4 routed-link redundancy was verified during guided troubleshooting tickets INC-002 and INC-005.

### INC-002 — Primary Link Failure

During INC-002, CORE-SW1 Gi1/0/2 was administratively disabled.

The secondary interface Gi1/0/3 remained operational.

### Observed Backup Default Route

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.0.6
```

### Route Interpretation

| Component | Meaning |
| --- | --- |
| O | OSPF-learned route |
| * | Candidate default route |
| E2 | OSPF external type 2 route |
| 0.0.0.0/0 | IPv4 default route |
| 110 | OSPF administrative distance |
| 1 | External route metric |
| 10.0.0.6 | Secondary EDGE-R1 next-hop address |

The external metric of 1 is not the configured backup interface cost of 100.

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

USER-PC1 continued experiencing external IPv4 connectivity problems.

### Additional Configuration Faults

The investigation identified three configuration faults within the guided troubleshooting ticket.

| Fault | Effect |
| --- | --- |
| Primary CORE routed interface administratively disabled | Preferred routed path unavailable |
| VLAN 20 missing from NAT ACL 1 | USERS traffic not eligible for intended PAT |
| Incorrect USERS DHCP default gateway | Client unable to use its intended default router |

NAT stands for Network Address Translation.

PAT stands for Port Address Translation.

DHCP stands for Dynamic Host Configuration Protocol.

### NAT Investigation

EDGE-R1 had the intended PAT overload configuration, but the translation eligibility ACL did not include the USERS subnet.

The missing VLAN 20 permit was restored.

```cisco
access-list 1 permit 192.168.20.0 0.0.0.255
```

This corrected NAT eligibility for USERS traffic.

However, USER-PC1 still could not reach the external server.

The remaining failure required additional endpoint addressing investigation.

### DHCP Gateway Investigation

USER-PC1 had received the following incorrect gateway configuration:

| Parameter | Observed Value |
| --- | --- |
| IPv4 address | 192.168.20.21 |
| Subnet mask | 255.255.255.0 |
| Incorrect default gateway | 192.168.20.254 |
| Intended default gateway | 192.168.20.1 |

The USERS DHCP pool was corrected on CORE-SW1.

```cisco
ip dhcp pool USERS
 default-router 192.168.20.1
```

USER-PC1 renewed its DHCP configuration.

```cmd
ipconfig /release
ipconfig /renew
ipconfig
```

### Client-Level Backup-Path Verification

Before restoring the primary routed link, the following results were documented.

| Verification | Result |
| --- | --- |
| CORE default next hop | 10.0.0.6 |
| USER-PC1 default gateway | 192.168.20.1 |
| USER-PC1 gateway connectivity | Successful |
| USER-PC1 external IPv4 ping | 4/4 |
| USER-PC1 external HTTP | Successful |
| PAT translation | Observed |

The successful application and translation tests established client-level connectivity through the alternate routed path.

### Documented TCP PAT Translation

| Translation Component | Value |
| --- | --- |
| Protocol | TCP |
| Inside local | 192.168.20.21:1027 |
| Inside global | 203.0.113.1:1027 |
| External destination | 198.51.100.10:80 |

The captured translation demonstrates that USER-PC1 traffic was translated to the EDGE-R1 external IPv4 address while the primary routed link remained unavailable.

The port number represents the documented historical connection rather than a permanently assigned client source port.

### IPv4 Floating Static Route Qualification

The guided troubleshooting documentation also identifies configured IPv4 floating static routes on EDGE-R1 using administrative distance 200.

Their presence in the running configuration establishes that the routes were configured.

It does not independently establish that those routes were installed or carried traffic during the documented failure.

The verified CORE alternate default route was OSPF-learned.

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
O*E2 0.0.0.0/0 [110/1] via 10.0.0.2, GigabitEthernet1/0/2
```

### Failback Progression

| Stage | Primary Interface | Preferred CORE Next Hop |
| --- | --- | --- |
| Primary failure | Administratively down | 10.0.0.6 |
| Immediately after restoration | Up/up with intermediate OSPF neighbor state | 10.0.0.6 |
| Following convergence | Operational | 10.0.0.2 |

The intermediate neighbor state and temporary retention of the backup route represented observed routing convergence rather than a persistent new fault.

The OSPF 2-Way state is not inherently abnormal on a broadcast network.

It must be interpreted according to the network type, neighbor roles, and expected adjacency relationships.

### Troubleshooting Takeaway

Successful infrastructure-originated connectivity does not independently establish successful end-user connectivity.

Routing, endpoint addressing, NAT eligibility, and application behavior must be verified together.

This guided troubleshooting ticket demonstrated that routing failover could operate correctly while unrelated configuration faults continued to prevent client access.

### INC-005 — Controlled Failover and Failback

INC-005 included multiple simultaneous configuration deviations.

After restoring the intended OSPF adjacency and interface-cost configuration, a controlled primary-path failure test was performed.

| Test Stage | CORE Default Next Hop |
| --- | --- |
| Normal operation | 10.0.0.2 |
| Primary path unavailable | 10.0.0.6 |
| Primary path restored | 10.0.0.2 |

The documented test established alternate-path selection and reported restoration of the preferred path.

### Evidence Qualification

Portfolio Screenshot #41 displays successful external HTTP access following recovery.

The final preferred-route and neighbor recovery checks were reported by the operator.

The browser screenshot does not independently display the final OSPF routing table or neighbor state.

The documented failback result is retained with this evidence qualification.

No precise convergence duration or production availability measurement was recorded.

These examples summarize existing guided troubleshooting tickets and are not counted as additional tickets.

---

## 8. OSPF Adjacency and Path-Preference Troubleshooting

The guided troubleshooting tickets included both OSPF adjacency problems and incorrect routing preference.

### INC-005 — Incorrect Passive Interface

CORE-SW1 Gi1/0/2 was incorrectly configured as a passive OSPF interface.

A passive OSPF interface suppresses OSPF Hello exchanges and prevents neighbor adjacency formation on that interface.

This does not necessarily mean that the physical interface is down.

The primary routed interface required restoration of active OSPF participation.

### Corrective Configuration

```cisco
configure terminal

router ospf 1
 no passive-interface GigabitEthernet1/0/2
exit

end
```

The intended primary OSPF adjacency was restored.

### INC-005 — Incorrect EDGE Backup Cost

EDGE-R1 Gi0/2 had an incorrect OSPF interface cost.

| Parameter | Incorrect | Intended |
| --- | --- | --- |
| Interface | Gi0/2 | Gi0/2 |
| OSPF cost | 250 | 100 |

### Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet0/2
 ip ospf cost 100
exit

end
```

The intended backup interface cost was restored.

Both OSPF adjacencies remained available following the relevant corrections.

The excessive backup cost represented a routing-policy deviation rather than an independently established cause of the external IPv4 outage.

### Additional INC-005 Findings

| Configuration Deviation | Classification |
| --- | --- |
| Primary OSPF interface configured as passive | Primary adjacency failure |
| VLAN 20 missing from NAT ACL 1 | NAT eligibility fault |
| Incorrect ISP IPv4 subnet mask | External network addressing fault |
| Incorrect IPv6 ACL attachment | Security policy deviation |
| EDGE backup OSPF cost of 250 | Routing metric deviation |

The NAT and ISP addressing findings are documented in the Routing & Network Services reference.

The IPv6 ACL finding is documented in the Network Security Configurations reference.

### INC-006 — Incorrect CORE Backup Cost

During INC-006, both OSPF adjacencies were FULL, but CORE-SW1 incorrectly preferred the secondary path.

| Parameter | Before Correction | After Correction |
| --- | --- | --- |
| CORE primary interface | Gi1/0/2 | Gi1/0/2 |
| Primary cost | 10 | 10 |
| CORE backup interface | Gi1/0/3 | Gi1/0/3 |
| Backup cost | 5 | 100 |
| OSPF adjacency state | FULL | FULL |
| Preferred next hop | 10.0.0.6 | 10.0.0.2 |

The backup interface cost was restored to 100.

### Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet1/0/3
 ip ospf cost 100
exit

end
```

The preferred primary default route was restored.

### Documented OSPF Cost Corrections

| Ticket | Interface | Incorrect Cost | Intended Cost |
| --- | --- | --- | --- |
| INC-005 | EDGE-R1 Gi0/2 | 250 | 100 |
| INC-006 | CORE-SW1 Gi1/0/3 | 5 | 100 |

### Service-Impact Classification

The incorrect CORE backup cost caused an unintended routing preference.

It did not independently establish a loss of routing availability.

The missing `ip nat outside` designation on EDGE-R1 was directly substantiated as the cause of the separate external IPv4 service failure during INC-006.

The remaining configuration deviations are documented in the applicable routing, switching, and security references.

### Troubleshooting Takeaways

- A physical interface can be operational without forming the intended OSPF adjacency.
- A FULL OSPF adjacency does not independently establish correct route preference.
- Incorrect routing preference does not necessarily mean that all forwarding is unavailable.
- Routing availability and application availability must be evaluated separately.
- Configuration deviations should not automatically be classified as the cause of every reported symptom.

These findings summarize existing guided troubleshooting tickets.

They do not represent additional completed tickets.

---

## 9. IPv6 Redundancy — Floating Static Routes

IPv6 redundancy uses preferred static routes and floating static backup routes.

### Administrative Distance

Administrative distance expresses the local preference between eligible routing information sources for the same destination prefix.

A lower administrative distance is generally preferred.

| Route Type | Administrative Distance |
| --- | --- |
| Preferred static route | 1 |
| Floating static backup route | 200 |

The preferred route is selected while it remains eligible for installation.

The floating static route becomes eligible when the preferred route is unavailable and the backup next hop remains reachable.

The backup route remains configured even when it is absent from the active routing table.

### Administrative Distance Versus Longest-Prefix Matching

Administrative distance determines preference between eligible route sources for the same destination prefix.

Longest-prefix matching determines which installed route best matches a packet's destination.

These are separate routing decisions.

A more specific installed route can be selected for forwarding even when a less specific route has a lower administrative distance.

### CORE-SW1 Default Routes

```cisco
ipv6 route ::/0 2001:DB8:ACAD:100::2
ipv6 route ::/0 2001:DB8:ACAD:400::2 200
```

| Route | Next Hop | Administrative Distance |
| --- | --- | --- |
| Preferred IPv6 default | 2001:DB8:ACAD:100::2 | 1 |
| Floating IPv6 default | 2001:DB8:ACAD:400::2 | 200 |

### EDGE-R1 Return Routing

EDGE-R1 maintains preferred and floating static return routes for all four internal VLAN prefixes.

| VLAN | IPv6 Prefix |
| --- | --- |
| 10 | 2001:DB8:ACAD:10::/64 |
| 20 | 2001:DB8:ACAD:20::/64 |
| 30 | 2001:DB8:ACAD:30::/64 |
| 40 | 2001:DB8:ACAD:40::/64 |

The preferred return routes use the primary interface and next-hop address.

The floating return routes use the secondary CORE-SW1 next-hop address with administrative distance 200.

| Route Type | Outgoing Path | Next Hop |
| --- | --- | --- |
| Preferred return route | EDGE Gi0/0 | 2001:DB8:ACAD:100::1 |
| Floating return route | Secondary routed link | 2001:DB8:ACAD:400::1 |

EDGE-R1 maintains a separate upstream IPv6 default route toward ISP-R1.

```cisco
ipv6 route ::/0 2001:DB8:ACAD:200::2
```

### Documented IPv6 Static Route Inventory

| Route Category | Number of Entries |
| --- | --- |
| CORE preferred default | 1 |
| CORE floating default | 1 |
| EDGE upstream default | 1 |
| EDGE preferred internal VLAN return routes | 4 |
| EDGE floating internal VLAN return routes | 4 |
| Total | 11 |

Detailed configurations for all eleven routes are maintained in the Routing & Network Services documentation.

### Failure Detection Limitations

Floating static routes provide backup-path selection when the preferred route becomes ineligible for installation.

Without additional reachability tracking, floating static routes do not necessarily detect every upstream forwarding failure when the preferred interface and next hop remain operational.

Technologies such as IP SLA and object tracking can provide additional reachability-based route tracking on supported platforms.

IP SLA stands for Internet Protocol Service Level Agreement.

IP SLA and object tracking are included as supplementary technical reference material.

They were not implemented or independently tested within this documented redundancy configuration.

---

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
| CORE backup next hop | 2001:DB8:ACAD:400::2 |
| CORE backup next-hop ping | 5/5 |
| CORE external IPv6 server ping | 5/5 |
| EDGE primary interface | Up/down |
| EDGE secondary interface | Up/up |
| EDGE connected primary transit prefix | Disappeared |
| EDGE internal VLAN return routes | Primary routes incorrectly retained |

The successful CORE-originated pings did not independently establish correct return routing for all internal VLAN clients.

### Routing-Table Observations

| Route State | Documented Value |
| --- | --- |
| CORE floating IPv6 default | [200/0] |
| EDGE incorrectly retained primary VLAN routes | [1/0] |
| EDGE corrected floating VLAN routes | [200/0] |

The first value represents administrative distance.

The second value represents the displayed static-route metric.

### Investigation

EDGE-R1 retained the original preferred VLAN routes through the primary IPv6 next-hop address despite the loss of the directly connected primary transit network.

The original preferred static routes specified only a global IPv6 next-hop address.

Recursive next-hop resolution was identified as a possible explanation for the observed behavior.

Recursive resolution occurs when a router uses additional routing-table information to determine how to reach a configured next hop.

The precise internal route-resolution mechanism was not independently proven within the simulation.

The observed routing behavior and successful corrective action are documented without presenting the possible explanation as a conclusively established internal cause.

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

### Corrected Preferred Return Routes

```cisco
ipv6 route 2001:DB8:ACAD:10::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
ipv6 route 2001:DB8:ACAD:20::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
ipv6 route 2001:DB8:ACAD:30::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
ipv6 route 2001:DB8:ACAD:40::/64 GigabitEthernet0/0 2001:DB8:ACAD:100::1
```

The existing floating static routes remained unchanged.

### Why the Correction Was Applied

The original routes identified only the primary IPv6 next-hop address.

The corrected routes explicitly associated the next hop with the intended primary outgoing interface.

When that interface became unusable, the corrected preferred routes no longer remained selected in the tested topology.

This allowed the floating backup return routes to become active.

### Verified Backup Return Routes

With the primary link still unavailable, EDGE-R1 installed all four internal VLAN return routes through the secondary next hop:

```text
2001:DB8:ACAD:400::1
```

The backup routes were installed with administrative distance 200.

| Internal VLAN | Backup Return Route |
| --- | --- |
| VLAN 10 | Installed through secondary next hop |
| VLAN 20 | Installed through secondary next hop |
| VLAN 30 | Installed through secondary next hop |
| VLAN 40 | Installed through secondary next hop |

### Client Verification

USER-PC1 successfully reached the external IPv6 server with 4/4 replies after the return-path correction.

| Parameter | Value |
| --- | --- |
| Source endpoint | USER-PC1 |
| Destination | 2001:DB8:ACAD:300::10 |
| Primary routed link | Unavailable |
| External IPv6 ping | 4/4 |

This established client-level IPv6 connectivity through the corrected backup routing configuration.

The result is stronger evidence of internal client recovery than relying exclusively on CORE-originated pings.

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

The preferred static routes again used administrative distance 1.

### Verification Commands

```cisco
show ipv6 route
show ipv6 interface brief
show ip interface brief
show running-config | include ipv6 route
```

### Troubleshooting Principles

- Verify the actual installed route rather than relying only on the running configuration.
- Verify the outgoing interface and next-hop reachability.
- Investigate both forwarding and return-path selection.
- Distinguish infrastructure-originated traffic from client-originated traffic.
- Test actual client connectivity while the primary path remains unavailable.
- Restore the preferred path and repeat the required verification.

Successful outbound routing alone does not establish correct bidirectional connectivity.

Both forwarding and return-path selection must be verified before declaring redundancy operational.

This controlled failure and return-path correction occurred during the infrastructure build.

It is not counted as an additional guided or independent troubleshooting ticket.

---

## 11. Dual-Stack Redundancy Comparison

| Characteristic | IPv4 | IPv6 |
| --- | --- | --- |
| Routing mechanism | OSPFv2 | Static and floating static routes |
| Preferred-path selection | OSPF route selection and cost | Administrative distance |
| Primary CORE next hop | 10.0.0.2 | 2001:DB8:ACAD:100::2 |
| Backup CORE next hop | 10.0.0.6 | 2001:DB8:ACAD:400::2 |
| Backup preference mechanism | Higher OSPF interface cost | Higher administrative distance |
| Intended backup preference setting | Cost 100 | AD 200 |
| External address translation | IPv4 PAT | Not used |
| Controlled failover | Verified | Verified |
| Preferred-path restoration | Verified | Verified |

IPv4 and IPv6 redundancy must be evaluated independently.

Successful IPv4 failover does not establish equivalent IPv6 failover behavior.

The IPv6 return-path issue demonstrated why independent protocol verification is necessary.

### Dynamic Versus Static Routing

OSPFv2 dynamically exchanges IPv4 routing information and adjusts routing paths following applicable topology changes.

IPv6 floating static routes use explicitly configured preferred and backup routes.

IPv6 can also use dynamic routing protocols such as OSPFv3.

However, the documented IPv6 implementation uses static and floating static routes.

OSPFv3 was outside the implemented lab scope.

The different routing mechanisms demonstrate two approaches to alternate-path selection rather than a requirement that IPv6 use static routing.

---

## 12. Final Dual-Stack Known-Good Baseline

The final operational baseline was established during Step 42 of the infrastructure build.

Rapid PVST+ and LACP had already been verified during Steps 40 and 41.

### Verification Chronology

| Step | Verification Scope |
| --- | --- |
| Step 40 | Rapid PVST+ configuration and forwarding verification |
| Step 41 | LACP EtherChannel aggregation and trunk verification |
| Step 42 | Final dual-stack connectivity, security regression, and baseline preservation |

The Step 42 regression focused on endpoint connectivity, addressing, security policies, and network service functionality.

The earlier Rapid PVST+ and LACP verification remained valid.

Those earlier results are not represented as newly repeated Step 42 tests.

### ACCESS-SW1 VLAN Verification

| Interface | VLAN | Purpose |
| --- | --- | --- |
| Fa0/1 | 10 | Management workstation |
| Fa0/2 | 20 | User workstation |
| Fa0/3–Fa0/4 | 30 | Internal server and printer |
| Fa0/5 | 40 | Guest wireless access point |
| Fa0/6–Fa0/24 | 999 | Unused and administratively disabled |
| Gi0/1–Gi0/2 | Trunk | EtherChannel members |

The Gigabit uplinks were verified as EtherChannel members rather than ordinary access ports.

### USER-PC1 Addressing

| Parameter | Verified Value |
| --- | --- |
| IPv4 address | 192.168.20.21/24 |
| IPv4 gateway | 192.168.20.1 |
| IPv6 address | 2001:DB8:ACAD:20::21/64 |
| IPv6 gateway | 2001:DB8:ACAD:20::1 |

The IPv4 address was assigned through DHCP.

The predictable IPv6 endpoint addressing supported repeatable connectivity and security testing.

### Baseline Verification Objective

The known-good baseline establishes the expected operational state before controlled troubleshooting faults are introduced.

It provides a reference for:

- Correct endpoint addressing.
- Expected interface configuration.
- Intended routing behavior.
- Network service availability.
- Security policy enforcement.
- Post-repair regression testing.

---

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

It is not attributed to ARP resolution, routing convergence, or simulator behavior without supporting evidence.

ARP stands for Address Resolution Protocol.

### GUEST-LAPTOP1 Connectivity

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| Ping MGMT-PC — 192.168.10.10 | Blocked | 0/4 |
| Ping INT-SRV1 — 192.168.30.10 | Blocked | 0/4 |
| Ping EXT-APP-SRV — 198.51.100.10 | Permitted | 4/4 |

The guest internal connectivity tests returned unreachable responses from the VLAN 40 gateway at 192.168.40.1.

The external IPv4 test confirmed that guest isolation did not prevent intended external connectivity.

### Verification Interpretation

Successful gateway connectivity establishes basic reachability to the endpoint's default router.

Successful external connectivity establishes reachability to the tested simulated external destination.

Neither result independently establishes that every application or security policy is functioning correctly.

Additional application and security tests are required.

---

## 14. Final Security Regression

### Application and Management Access

| Test | Expected Result | Documented Result |
| --- | --- | --- |
| USER-PC1 HTTP to INT-SRV1 | Permit | Successful |
| USER-PC1 FTP to INT-SRV1 | Deny | Failed as intended |
| MGMT-PC SSH to CORE-SW1 | Permit | Successful |
| USER-PC1 SSH to CORE-SW1 | Deny | Blocked |

### Protocol Terminology

| Term | Meaning |
| --- | --- |
| HTTP | Hypertext Transfer Protocol |
| FTP | File Transfer Protocol |
| SSH | Secure Shell |
| ACL | Access Control List |
| MAC | Media Access Control |

The documented HTTP and FTP tests verified the intended service-filtering behavior.

The SSH tests verified the documented IPv4 management access restrictions.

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

### Positive and Negative Testing

Positive testing verifies that authorized traffic and required services remain available.

Negative testing verifies that prohibited traffic remains blocked.

Both are necessary when validating security-related configuration changes.

### Security Verification Scope

The Step 42 verification does not independently establish every possible IPv6 security policy outcome.

Equivalent IPv6 SSH source authorization was not separately established.

Detailed IPv4 and IPv6 security policy verification is maintained in the Network Security Configurations documentation.

Broader security tests documented during other implementation stages are not retroactively attributed to Step 42.

---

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

The running configuration represents the active device configuration.

The startup configuration preserves the saved configuration used during normal device startup.

Saving the device configurations and preserving the Packet Tracer project file are separate operations.

Both were documented as completed at the final baseline checkpoint.

### Configuration Save Chronology

| Checkpoint | Documented Save Status |
| --- | --- |
| Step 41 — EtherChannel verification | Saving requested; completion not yet explicitly confirmed |
| Step 42 — Final baseline verification | All four startup configurations and known-good baseline saved |

The final Step 42 confirmation establishes the completed baseline preservation.

### Packet Tracer File Separation

| File | Purpose |
| --- | --- |
| `Lab2_DualStack_KnownGood_Baseline.pkt` | Preserved operational baseline |
| `Lab2_PacketTracer_Troubleshooting_Working.pkt` | Controlled fault injection and troubleshooting |

The known-good baseline is preserved separately from the troubleshooting working copy.

This separation allows controlled troubleshooting exercises without intentionally modifying the preserved reference environment.

At the historical Step 42 baseline checkpoint, no troubleshooting faults had yet been injected into the newly created working copy.

### Operational Significance

Maintaining separate baseline and troubleshooting environments supports:

- Configuration comparison.
- Controlled change management.
- Repeatable fault injection.
- Post-repair verification.
- Recovery to an expected operational state.
- Preservation of the validated reference environment.

The filenames identify the locally maintained simulation files and do not imply that those files are currently available in this repository.

The creation and preservation of these files are documented in the original infrastructure build.

Their actual Packet Tracer binary contents have not been independently inspected during the repository documentation audit.

---

## 16. Operational Verification Reference

### Diagnostic Command Reference

| Verification Area | Diagnostic Commands |
| --- | --- |
| Physical switch interface state | `show interfaces status` |
| IPv4 interface state | `show ip interface brief` |
| IPv6 interface state | `show ipv6 interface brief` |
| VLAN membership | `show vlan brief` |
| Trunk forwarding | `show interfaces trunk` |
| EtherChannel membership | `show etherchannel summary` |
| Spanning-tree root selection | `show spanning-tree root` |
| VLAN-specific spanning-tree forwarding | `show spanning-tree vlan 10` |
| Spanning-tree summary | `show spanning-tree summary` |
| OSPF neighbor state | `show ip ospf neighbor` |
| OSPF interface costs | `show ip ospf interface` |
| IPv4 route selection | `show ip route` |
| Installed OSPF routes | `show ip route ospf` |
| IPv6 route selection | `show ipv6 route` |
| DHCP assignment | `show ip dhcp binding` |
| IPv4 security policy | `show access-lists` |
| IPv6 security policy | `show ipv6 access-list` |
| NAT/PAT functionality | `show ip nat translations` |
| Port Security | `show port-security interface` |
| Active configuration | `show running-config` |
| Endpoint connectivity | `ping`, `traceroute` |

### Command Interpretation

| Command | Primary Verification Purpose |
| --- | --- |
| `show interfaces status` | Displays switch-port operational status |
| `show ip interface brief` | Displays IPv4 interface addressing and interface/protocol state |
| `show ipv6 interface brief` | Displays IPv6 interface information and operational state |
| `show vlan brief` | Displays VLAN information and access-port membership |
| `show interfaces trunk` | Displays operational trunks and VLAN forwarding information |
| `show etherchannel summary` | Displays logical aggregation and physical member status |
| `show spanning-tree root` | Displays root bridge and root-path information |
| `show spanning-tree vlan 10` | Displays VLAN-specific spanning-tree roles, states, and costs |
| `show spanning-tree summary` | Displays spanning-tree operating mode and summarized information |
| `show ip ospf neighbor` | Displays OSPF neighbor and adjacency information |
| `show ip ospf interface` | Displays interface-specific OSPF parameters |
| `show ip route` | Displays installed IPv4 routes |
| `show ip route ospf` | Displays installed OSPF-learned IPv4 routes |
| `show ipv6 route` | Displays installed IPv6 routes |
| `show ip dhcp binding` | Displays DHCP address assignments |
| `show access-lists` | Displays IPv4 ACL definitions and available match counters |
| `show ipv6 access-list` | Displays IPv6 ACL definitions and available match counters |
| `show ip nat translations` | Displays active IPv4 NAT/PAT translation entries |
| `show port-security interface` | Displays interface-specific Port Security information |
| `show running-config` | Displays the active device configuration |
| `ping` | Tests IP reachability using ICMP |
| `traceroute` | Helps identify the observed routed path toward a destination |

ICMP stands for Internet Control Message Protocol.

These tables provide reusable operational references.

Commands should be executed on the appropriate infrastructure device or endpoint.

Command syntax and availability can vary by Cisco IOS platform and Packet Tracer implementation.

The reference does not imply that every listed command was executed during every verification stage.

### Verification Layers

| Verification Layer | Diagnostic Objective |
| --- | --- |
| Physical | Establish operational interface and link state |
| Data link | Verify VLAN membership, trunks, STP, and EtherChannel |
| Network | Verify addressing, next hops, routing tables, and return paths |
| Transport and application | Verify required service connectivity |
| Security | Verify intended permit and deny behavior |
| Persistence | Confirm preservation of the intended configuration |

The verification layers provide a structured troubleshooting reference.

They help prevent premature conclusions based on a single successful command or connectivity test.

---

## 17. Structured Failover Verification Workflow

The following workflow consolidates the operational lessons demonstrated during the lab.

### Pre-Failure Verification

1. Establish the expected primary and backup topology.
2. Verify the affected endpoint's IP configuration.
3. Record the known-good interface and routing state.
4. Verify normal endpoint and application connectivity.
5. Confirm the intended security policy and relevant service dependencies.

### Controlled Failure Verification

6. Perform an authorized, controlled primary-link failure.
7. Inspect interface states and routing protocol behavior.
8. Verify that the alternate route is installed.
9. Verify return-path selection.
10. Test connectivity from an actual client.
11. Verify required application and network service functionality.
12. Investigate any remaining connectivity or security policy deviations.

### Recovery and Failback Verification

13. Restore the primary link.
14. Allow the applicable routing convergence process to complete.
15. Verify restoration of the preferred route.
16. Verify neighbor and interface operational states.
17. Repeat relevant connectivity and security tests.
18. Document the results and any remaining deviations.
19. Preserve the validated operational baseline.

This workflow provides a reusable operational reference rather than a claim that every listed step was executed in exactly this sequence during every troubleshooting ticket.

### Change-Control Considerations

In a production environment, disruptive testing and configuration changes require appropriate authorization and change-control procedures.

Controlled failure testing should consider:

- Potential service impact.
- Approved maintenance windows.
- Known-good configuration references.
- Recovery and rollback procedures.
- Required stakeholder communication.
- Post-change verification.

These considerations are supplementary operational reference material.

The documented testing occurred within a controlled homelab environment.

---

## 18. Redundancy and Availability Limitations

The infrastructure demonstrates multiple complementary resilience mechanisms.

However, the implemented design does not eliminate every potential point of failure.

### Remaining Single Points of Failure

| Component | Limitation |
| --- | --- |
| ACCESS-SW1 | No redundant access switch |
| CORE-SW1 | No redundant core switch |
| EDGE-R1 | No redundant edge router |
| ISP-R1 | No redundant simulated provider router |
| EDGE–ISP routed link | No alternate upstream connection |
| EXT-APP-SRV | No redundant external application server |

### EtherChannel Verification Limitation

The documented EtherChannel results establish:

- Successful logical aggregation.
- Successful physical member bundling.
- Correct trunk VLAN forwarding.
- Spanning-tree recognition of the logical interface.

A separately recorded physical member-link failure test was not established.

The architectural redundancy capability is therefore distinguished from an independently verified physical member-failure result.

### Historical Uplink Speed Observation

The original Gigabit-capable ACCESS–CORE uplink was observed operating at 100 Mbps/full duplex without interface errors.

Manual 1000 Mbps speed configuration was not available in the tested Packet Tracer CLI.

The exact cause of the negotiated speed was not conclusively established.

It is not presented as a confirmed Packet Tracer software limitation.

In a production environment, an unexpected negotiated link speed would warrant investigation of applicable physical media, interface settings, negotiation behavior, and platform capabilities.

These investigation considerations are supplementary technical reference material.

### Availability Measurement Limitations

The documented testing does not establish:

- Complete device-level high availability.
- Comprehensive fault tolerance.
- Measured routing convergence duration.
- Measured EtherChannel failover duration.
- Aggregate throughput benchmarks.
- Zero-packet-loss failover.
- Guaranteed application session continuity.
- Production SLA compliance.

The results establish the documented routing, switching, and connectivity behavior under the tested conditions.

They do not establish uninterrupted operation under every possible failure scenario.

---

## 19. Infrastructure and Troubleshooting Status

| Component | Status |
| --- | --- |
| Cisco infrastructure build | Complete |
| IPv4 and IPv6 implementation | Complete |
| Rapid PVST+ configuration and verification | Complete |
| LACP EtherChannel configuration and verification | Complete |
| Separate physical EtherChannel member-failure test | Not independently established |
| IPv4 routed-link failover and failback | Verified |
| IPv6 routed-link failover and failback | Verified |
| Step 42 operational baseline | Verified and saved |
| Guided Cisco troubleshooting tickets | 6/6 complete |
| Independent Cisco troubleshooting tickets | 0/6 complete |

The infrastructure build and guided troubleshooting phase are complete.

Independent troubleshooting tickets remain pending and are tracked separately.

### Redundancy-Related Guided Troubleshooting Summary

| Ticket | Relevant Finding |
| --- | --- |
| INC-001 | VLAN trunk and EtherChannel membership configuration faults |
| INC-002 | Primary routed-link failure, backup-path verification, and preferred-path restoration |
| INC-003 | VLAN trunk, EtherChannel, access-port, and SVI troubleshooting |
| INC-005 | Primary OSPF adjacency failure, incorrect backup cost, and controlled failover/failback |
| INC-006 | Incorrect OSPF backup cost and unintended route preference |

These entries summarize relevant findings from existing guided troubleshooting tickets.

They do not represent additional completed tickets.

The infrastructure build troubleshooting activities are also maintained separately from the guided and independent ticket counts.

---

## Technical Skills Demonstrated

- Layer 2 and Layer 3 resilience design.
- Link-level redundancy architecture.
- Rapid PVST+ configuration and verification.
- Root bridge selection.
- Spanning-tree bridge priority and extended system ID interpretation.
- Spanning-tree port-role and path-cost interpretation.
- LACP EtherChannel implementation.
- Physical and logical interface verification.
- IEEE 802.1Q trunk verification.
- EtherChannel member-state interpretation.
- EtherChannel compatibility troubleshooting.
- OSPFv2 neighbor and routing-table analysis.
- OSPF passive-interface troubleshooting.
- OSPF interface-cost troubleshooting.
- Dynamic IPv4 route failover and failback.
- OSPF external type 2 route interpretation.
- IPv6 floating static route configuration.
- Administrative distance interpretation.
- Fully specified IPv6 static route configuration.
- Bidirectional IPv6 return-path troubleshooting.
- Controlled infrastructure failure testing.
- Routing reconvergence verification.
- Routing preference versus routing availability analysis.
- Client-level alternate-path verification.
- DHCP and NAT/PAT dependency troubleshooting.
- Dual-stack connectivity testing.
- Application-level connectivity verification.
- Positive and negative security policy testing.
- Service-impact and configuration-deviation classification.
- Operational baseline documentation.
- Configuration persistence.
- Separation of baseline and troubleshooting environments.
- Structured regression testing.
- Evidence-based troubleshooting documentation.

---

## Scope and Limitations

All implementation and troubleshooting activities were performed within a simulated Cisco Packet Tracer environment.

The redundancy design provides alternate links between existing infrastructure devices.

It does not provide redundant core switches, redundant edge routers, redundant ISP connections, or complete device-level high availability.

Rapid PVST+ and EtherChannel were operationally verified, but a separately documented physical EtherChannel member failure test is not claimed.

The original Gigabit-capable ACCESS–CORE uplink was observed operating at 100 Mbps/full duplex without interface errors.

The cause of that negotiated speed was not conclusively established.

The original IPv6 return-route behavior was corrected using fully specified static routes, but the precise internal route-resolution mechanism was not independently proven.

Historical route outputs, interface states, and application results represent documented lab observations rather than newly executed commands.

Reported verification and captured screenshot evidence are distinguished where applicable.

The actual Packet Tracer baseline and troubleshooting binary files have not been independently inspected during the repository documentation audit.

No production SLA, measured convergence time, zero-packet-loss guarantee, or throughput benchmark is claimed.

Supplementary protocol explanations and production operational considerations are distinguished from implemented and tested lab configurations.

The guided troubleshooting examples are summaries of existing tickets and are not counted as additional troubleshooting tickets.

The Cisco environment includes six completed guided troubleshooting tickets and six planned independent troubleshooting tickets.

Complete sanitized device configurations and deployment validation are planned as a future enhancement.

The documented activities represent controlled homelab experience rather than production infrastructure or professional employment experience.

---

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](network-architecture.md)
- [VLAN & Switching Configurations](../configurations/vlan-and-switching.md)
- [Routing & Network Services](../configurations/routing-and-network-services.md)
- [Network Security Configurations](../configurations/network-security.md)
- [Guided Troubleshooting Ticket — INC-001](../guided-incidents/INC-001.md)
- [Guided Troubleshooting Ticket — INC-002](../guided-incidents/INC-002.md)
- [Guided Troubleshooting Ticket — INC-003](../guided-incidents/INC-003.md)
- [Guided Troubleshooting Ticket — INC-005](../guided-incidents/INC-005.md)
- [Guided Troubleshooting Ticket — INC-006](../guided-incidents/INC-006.md)
- [Main Project Overview](../../README.md)
