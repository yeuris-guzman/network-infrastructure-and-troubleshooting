# Cisco VLAN & Switching Configurations

## Overview

This document describes the Layer 2 switching infrastructure implemented within the Cisco Packet Tracer enterprise network.

The configuration focuses on Virtual Local Area Network (VLAN) segmentation, access-port assignments, IEEE 802.1Q trunking, management connectivity, Rapid PVST+, and LACP EtherChannel.

The switching infrastructure consists of:

- CORE-SW1 — Cisco 3650-24PS multilayer switch.
- ACCESS-SW1 — Cisco 2960-24TT access switch.

Configuration examples represent the established lab architecture and are organized by technical function rather than chronological implementation order.

---

## 1. VLAN Configuration

A Virtual Local Area Network (VLAN) logically separates devices into distinct Layer 2 broadcast domains.

VLANs were implemented to organize network resources, reduce unnecessary broadcast traffic between network segments, and establish a foundation for inter-VLAN access control policies.

### VLAN Assignments

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | MANAGEMENT | Administrative connectivity |
| 20 | USERS | Employee workstations |
| 30 | SERVERS | Internal servers and network printer |
| 40 | GUEST | Guest wireless connectivity |
| 999 | PARKING | Native VLAN and unused-port isolation |

VLAN segmentation provides logical separation at Layer 2. Restrictions on routed traffic between VLANs are enforced through configured Access Control Lists (ACLs).

### VLAN Creation

The following VLAN configuration applies to CORE-SW1 and ACCESS-SW1.

```cisco
configure terminal

vlan 10
 name MANAGEMENT
exit

vlan 20
 name USERS
exit

vlan 30
 name SERVERS
exit

vlan 40
 name GUEST
exit

vlan 999
 name PARKING
exit

end
```

### Verification

```cisco
show vlan brief
```

Verification objectives:

- Confirm that all required VLANs exist.
- Confirm that VLAN names match the intended design.
- Verify access-port VLAN membership.
- Identify missing or incorrectly assigned VLANs.

The required VLANs were verified before assigning endpoint access ports.

---

## 2. Access-Port Configuration

ACCESS-SW1 provides endpoint connectivity through statically assigned access ports.

An access port associates an endpoint with a single access VLAN. Ordinary untagged endpoint traffic received on the interface is classified into the configured VLAN.

### Port Assignments

| Interface | Connected Device | VLAN |
| --- | --- | --- |
| Fa0/1 | MGMT-PC | 10 |
| Fa0/2 | USER-PC1 | 20 |
| Fa0/3 | INT-SRV1 | 30 |
| Fa0/4 | NET-PRINTER1 | 30 |
| Fa0/5 | GUEST-AP1 | 40 |

### ACCESS-SW1 Configuration

Representative configuration based on the documented endpoint assignments:

```cisco
configure terminal

interface FastEthernet0/1
 description MGMT-PC
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

interface FastEthernet0/2
 description USER-PC1
 switchport mode access
 switchport access vlan 20
 no shutdown
exit

interface FastEthernet0/3
 description INT-SRV1
 switchport mode access
 switchport access vlan 30
 no shutdown
exit

interface FastEthernet0/4
 description NET-PRINTER1
 switchport mode access
 switchport access vlan 30
 no shutdown
exit

interface FastEthernet0/5
 description GUEST-AP1
 switchport mode access
 switchport access vlan 40
 no shutdown
exit

end
```

INT-SRV1 and NET-PRINTER1 intentionally share VLAN 30 as internal infrastructure resources within the compact lab design.

A production environment could separate printers and other specialized endpoints into dedicated VLANs for stronger segmentation.

Additional access-port security settings are documented separately.

### Verification

```cisco
show vlan brief
show interfaces status
show interfaces FastEthernet0/2 switchport
```

The switchport output provides detailed information about administrative mode, operational mode, and access VLAN membership.

Verifying both the configured VLAN and operational interface state helps distinguish an incorrect VLAN assignment from a physical connectivity or administrative shutdown issue.

---

## 3. Unused-Port Hardening

Unused FastEthernet interfaces on ACCESS-SW1 are assigned to VLAN 999, labeled, and administratively disabled.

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

### Security Purpose

| Configuration | Purpose |
| --- | --- |
| Access mode | Establish explicit access-port behavior |
| Parking VLAN | Separate unused interfaces from active endpoint VLANs |
| Interface description | Identify intentionally unused interfaces |
| Administrative shutdown | Prevent the interfaces from providing active connectivity |

Assigning an interface to a parking VLAN does not independently disable the interface.

Administrative shutdown provides the additional protection of preventing the unused interface from becoming operational until explicitly enabled.

VLAN 999 does not have a routed gateway or assigned endpoint IP subnet.

### Historical Configuration Change

ACCESS-SW1 Gi0/2 was originally assigned to VLAN 999 and administratively shut down.

The interface was subsequently repurposed as an active trunk and LACP EtherChannel member during the redundancy implementation.

In the final configuration, only ACCESS-SW1 Fa0/6 through Fa0/24 remain unused, parked, and administratively disabled.

Both GigabitEthernet uplinks participate in the operational EtherChannel and are excluded from the unused-port range.

### Verification

```cisco
show vlan brief
show interfaces status
```

The configuration reduces unnecessary physical access exposure and separates unused interfaces from active endpoint VLANs.

---

## 4. IEEE 802.1Q Trunking

Trunk links carry traffic for multiple VLANs between CORE-SW1 and ACCESS-SW1.

IEEE 802.1Q is the VLAN tagging standard used to identify VLAN membership in Ethernet frames crossing trunk links.

Trunking allows multiple logical networks to share the same physical or logical switching connection without requiring a separate physical uplink for every VLAN.

### Trunk Parameters

| Parameter | Configuration |
| --- | --- |
| Trunk encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10, 20, 30, 40, 999 |
| Final logical uplink | Port-channel1 |

The original individual trunk uplink was subsequently incorporated into a two-member LACP EtherChannel.

The final logical trunk configuration is applied to Port-channel1 on both switches.

### Representative Logical Trunk Configuration

```cisco
configure terminal

interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
exit

end
```

### Native VLAN Behavior

IEEE 802.1Q trunks normally transmit native VLAN traffic without a VLAN tag unless native VLAN tagging is explicitly enabled.

The native VLAN must be consistent on both ends of the trunk to prevent VLAN misclassification and native VLAN mismatch conditions.

VLAN 999 was selected as the native VLAN rather than using an operational endpoint VLAN.

### Allowed VLAN Behavior

The allowed VLAN list restricts which VLANs may traverse the trunk.

Creating a VLAN on both switches does not independently guarantee that its traffic can cross the trunk.

The VLAN must also be permitted and operational along the required switching path.

Restricting the trunk to the required VLANs reduces unnecessary VLAN exposure across the switching uplink.

### Documented Native VLAN Mismatch Troubleshooting

During the original infrastructure implementation, ACCESS-SW1 was configured with native VLAN 999 before the corresponding CORE-SW1 trunk configuration was aligned.

Cisco Discovery Protocol (CDP) detected a native VLAN mismatch.

Spanning Tree Protocol (STP) temporarily blocked the inconsistent path.

The native VLAN configuration was subsequently aligned on both switches.

After both sides matched, port consistency was restored and forwarding resumed.

This troubleshooting experience demonstrated:

- The importance of verifying configuration consistency on both ends of a trunk.
- The usefulness of CDP in identifying directly connected configuration discrepancies.
- The relationship between native VLAN inconsistencies and spanning-tree forwarding behavior.
- The importance of verifying operational forwarding after configuration changes.

CDP detected the mismatch, while spanning tree provided the protective blocking behavior.

The original mismatched native VLAN number on CORE-SW1 was not explicitly established in the build documentation.

This troubleshooting activity occurred during infrastructure implementation and is not counted as an additional guided or independent troubleshooting ticket.

### Verification

```cisco
show interfaces trunk
show interfaces Port-channel1 switchport
show cdp neighbors detail
```

Verification objectives:

- Confirm operational trunking.
- Confirm native VLAN 999.
- Confirm the expected allowed VLAN list.
- Confirm that required VLANs are active and forwarding where applicable.
- Inspect neighboring device information when investigating trunk inconsistencies.

The final trunk verification confirmed that all five required VLANs were allowed, active, and in spanning-tree forwarding state without pruning.

---

## 5. Access Switch Management Connectivity

ACCESS-SW1 uses a management Switch Virtual Interface (SVI) in VLAN 10.

An SVI is a logical Layer 3 interface associated with a VLAN.

On ACCESS-SW1, the management SVI provides IP connectivity for switch administration rather than performing inter-VLAN routing.

| Parameter | Value |
| --- | --- |
| Management VLAN | 10 |
| Management IPv4 address | 192.168.10.2/24 |
| Default gateway | 192.168.10.1 |

### Management SVI Configuration

```cisco
configure terminal

interface Vlan10
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit

ip default-gateway 192.168.10.1

end
```

The management SVI provides IP connectivity for remote administration of the Layer 2 switch.

The default gateway permits management traffic destined for networks outside the local management subnet, subject to applicable security policies.

### SVI Operational Dependencies

Issuing the `no shutdown` command does not independently guarantee that an SVI will reach an operational up/up state.

The associated VLAN must exist and normally requires at least one operational Layer 2 interface carrying that VLAN in a forwarding state.

When investigating an unavailable management SVI, relevant checks include:

- VLAN existence.
- SVI administrative state.
- SVI operational state.
- Active access-port or trunk connectivity for the management VLAN.
- IPv4 address and subnet mask.
- Default gateway configuration.

### Verification

```cisco
show ip interface brief
show vlan brief
show interfaces trunk
ping 192.168.10.1
```

Both switches were successfully accessed through Secure Shell (SSH) from MGMT-PC.

SSH configuration and administrative access restrictions are maintained in the separate network security documentation.

---

## 6. Rapid PVST+

Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+) provides per-VLAN Layer 2 loop prevention and rapid convergence.

Spanning Tree Protocol prevents switching loops by establishing a loop-free logical forwarding topology.

Rapid Spanning Tree Protocol (RSTP) improves convergence behavior compared with traditional STP.

Rapid PVST+ is Cisco's per-VLAN rapid spanning-tree implementation, allowing separate spanning-tree instances for individual VLANs.

### Spanning Tree Terminology

| Term | Meaning |
| --- | --- |
| STP | Spanning Tree Protocol |
| RSTP | Rapid Spanning Tree Protocol |
| Rapid PVST+ | Rapid Per-VLAN Spanning Tree Plus |
| Root bridge | Central reference point for spanning-tree path selection |
| Root port | Preferred path from a non-root switch toward the root bridge |
| Designated port | Port selected to provide forwarding toward a network segment |
| Path cost | Metric used during spanning-tree path selection |
| BPDU | Bridge Protocol Data Unit used to exchange spanning-tree information |

### Spanning Tree Design

| Device | Base Bridge Priority |
| --- | --- |
| CORE-SW1 | 4096 |
| ACCESS-SW1 | 32768 |

CORE-SW1 is configured as the preferred root bridge for VLANs 10, 20, 30, 40, and 999.

The lower configured bridge priority makes CORE-SW1 preferable during root bridge election within the documented topology.

This places the spanning-tree root at the multilayer switch responsible for centralized inter-VLAN routing.

The listed base bridge priorities exclude the VLAN-specific extended system ID.

### CORE-SW1 Configuration

```cisco
configure terminal

spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40,999 priority 4096

end
```

### ACCESS-SW1 Configuration

```cisco
configure terminal

spanning-tree mode rapid-pvst

end
```

ACCESS-SW1 retains the default base bridge priority of 32768.

### Verification

```cisco
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 999
```

### Documented VLAN 10 Verification

| Parameter | Observed Result |
| --- | --- |
| Spanning-tree protocol | RSTP |
| Root bridge | CORE-SW1 |
| Root bridge priority | 4106 |
| ACCESS-SW1 bridge priority | 32778 |
| ACCESS-SW1 root port before EtherChannel | Gi0/1 |
| Root path cost before EtherChannel | 4 |
| ACCESS-SW1 root port after EtherChannel | Po1 |
| Root path cost after EtherChannel | 3 |
| Final logical port number | 28 |
| ACCESS-SW1 Fa0/1 role and state | Designated Forwarding |
| ACCESS-SW1 Fa0/1 port cost | 19 |

The observed bridge priorities include the VLAN 10 extended system ID:

- CORE-SW1: 4096 + 10 = 4106.
- ACCESS-SW1: 32768 + 10 = 32778.

Spanning Tree Protocol treats an operational EtherChannel as a single logical link rather than treating each bundled member as a separate forwarding path.

The documented path costs represent observed lab values and are not presented as universal values for every switch platform or link configuration.

### Diagnostic Observation

The spanning-tree summary previously displayed unexpected blocking counts even though detailed spanning-tree output did not identify blocked active interfaces.

The discrepancy was not conclusively explained.

Detailed per-VLAN spanning-tree output was used to inspect actual port roles and forwarding states.

The unexplained summary counters are not presented as a confirmed Packet Tracer defect.

---

## 7. LACP EtherChannel

EtherChannel combines compatible physical switching links into one logical interface.

Link Aggregation Control Protocol (LACP) provides standards-based negotiation for establishing and maintaining link aggregation groups.

The configuration provides aggregate link capacity and is designed to tolerate a single member-link failure, subject to the health and available capacity of the remaining link.

### LACP Negotiation Modes

| Mode | Behavior |
| --- | --- |
| Active | Initiates LACP negotiation |
| Passive | Responds to LACP negotiation |

Compatible negotiation combinations include:

- Active and active.
- Active and passive.

Passive and passive does not initiate LACP negotiation and therefore does not establish an LACP bundle by itself.

The implemented lab configuration uses active mode on both switches.

Passive mode is included here for technical reference and was not the selected lab configuration.

### Physical Interface Assignments

| Device | Member Interface 1 | Member Interface 2 |
| --- | --- | --- |
| CORE-SW1 | Gi1/0/1 | Gi1/0/4 |
| ACCESS-SW1 | Gi0/1 | Gi0/2 |

### Physical Link Mapping

| CORE-SW1 Interface | ACCESS-SW1 Interface |
| --- | --- |
| Gi1/0/1 | Gi0/1 |
| Gi1/0/4 | Gi0/2 |

The two parallel switching links were implemented using copper-crossover connections within Cisco Packet Tracer.

### EtherChannel Parameters

| Parameter | Configuration |
| --- | --- |
| Logical interface | Port-channel1 |
| Negotiation protocol | LACP |
| Negotiation mode | Active on both switches |
| Layer | Layer 2 |
| Trunk native VLAN | 999 |
| Allowed VLANs | 10, 20, 30, 40, 999 |

### CORE-SW1 Configuration

Representative configuration of the final member and logical interface settings:

```cisco
configure terminal

interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
 channel-group 1 mode active
 no shutdown
exit

interface GigabitEthernet1/0/4
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
 channel-group 1 mode active
 no shutdown
exit

interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
exit

end
```

### ACCESS-SW1 Configuration

```cisco
configure terminal

interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
 channel-group 1 mode active
 no shutdown
exit

interface GigabitEthernet0/2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
 channel-group 1 mode active
 no shutdown
exit

interface Port-channel1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,999
exit

end
```

These configuration blocks represent the intended final settings rather than a complete chronological migration procedure.

During the actual implementation, the original trunk remained connected while the second link was prepared.

The new interfaces were initially shut down and enabled after the required configuration settings were aligned.

Existing access VLAN 999 statements on the repurposed interfaces were retained. Explicit trunk mode governs their operational VLAN behavior.

### EtherChannel Consistency

Member interfaces must have compatible configuration settings to participate successfully in the same Layer 2 EtherChannel.

Relevant settings include:

- Interface speed and duplex.
- Access or trunk mode.
- Native VLAN.
- Allowed VLAN list.
- Compatible EtherChannel negotiation settings.

Configuration inconsistencies can prevent interfaces from bundling or cause member interfaces to become suspended.

Both physical member settings and the logical Port-channel configuration should be inspected when investigating EtherChannel compatibility issues.

---

## 8. EtherChannel Compatibility Troubleshooting

### Reported Configuration Error

During the initial CORE-SW1 EtherChannel implementation, Cisco Internetwork Operating System (IOS) reported the following error:

```text
%EC-5-CANNOT_BUNDLE2: Gig1/0/4 is not compatible with Po1 and will be suspended (vlan mask is different).
```

CORE-SW1 Gi1/0/4 had native VLAN 999 and allowed VLANs 10, 20, 30, 40, and 999.

The logical Port-channel configuration had not yet been fully aligned with the physical member configuration.

### Investigation and Corrective Action

The logical Port-channel trunk settings were corrected to match the physical member interfaces.

However, Gi1/0/4 remained suspended after the settings were aligned.

The affected interface was removed from the channel-group and subsequently re-added.

```cisco
configure terminal

interface GigabitEthernet1/0/4
 no channel-group 1
 channel-group 1 mode active
exit

end
```

The interface transitioned from suspended to down, clearing the suspended state while the new link remained disabled.

After both new member interfaces were enabled, they successfully joined their respective EtherChannel bundles.

The observed results confirm that the configuration mismatch was resolved and membership recovered.

The precise reason the interface remained suspended until its channel-group membership was recreated was not independently established.

This recovery sequence should not be interpreted as a universal requirement for every EtherChannel compatibility error.

### Final EtherChannel Verification

```cisco
show etherchannel summary
show interfaces trunk
show interfaces Port-channel1
show spanning-tree vlan 10
```

Documented CORE-SW1 output excerpt:

```text
1  Po1(SU)  LACP  Gig1/0/4(P) Gig1/0/1(P)
```

Documented ACCESS-SW1 output excerpt:

```text
1  Po1(SU)  LACP  Gig0/2(P) Gig0/1(P)
```

### EtherChannel Status Interpretation

| Indicator | Meaning |
| --- | --- |
| S | Layer 2 Port-channel |
| U | Port-channel in use |
| P | Physical interface bundled in Port-channel |
| I | Stand-alone interface |
| s | Suspended interface |
| D | Down |

The Po1(SU) flags confirmed an operational Layer 2 EtherChannel.

The P flags confirmed successful membership of both physical interfaces on each switch.

EtherChannel status flags are case-sensitive and must be interpreted according to their documented meanings.

### Final Trunk Verification

Both switches reported the following operational Port-channel settings:

| Parameter | Verified Result |
| --- | --- |
| Logical trunk | Po1 |
| Encapsulation | 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10, 20, 30, 40, 999 |
| Active VLANs | 10, 20, 30, 40, 999 |
| STP forwarding and not pruned | 10, 20, 30, 40, 999 |

The physical member interfaces were not listed separately as operational trunks because they participated in the logical Port-channel.

### Final Spanning-Tree Verification

Documented ACCESS-SW1 VLAN 10 output excerpt:

```text
Spanning tree enabled protocol rstp
Root ID Priority 4106
Cost 3
Port 28 (Port-channel1)
Bridge ID Priority 32778

Po1  Root FWD  3  128.28  P2p
```

The Root Forwarding state confirmed that ACCESS-SW1 recognized Port-channel1 as its forwarding path toward the root bridge.

### Troubleshooting Takeaways

This implementation demonstrated the importance of:

- Comparing logical and physical interface configurations.
- Interpreting EtherChannel operational status flags.
- Distinguishing configured interfaces from successfully bundled interfaces.
- Applying targeted configuration corrections.
- Verifying both switches after restoring bundle membership.
- Confirming logical trunk forwarding and spanning-tree operation.

This troubleshooting activity occurred during the infrastructure build and is not counted as an additional guided or independent troubleshooting ticket.

---

## 9. Link Resilience and Capacity

The final verification confirmed two operational physical members within each logical EtherChannel bundle.

The architecture is designed to maintain switching connectivity if one member becomes unavailable and the remaining member continues operating.

EtherChannel distributes traffic across available member links according to its load-balancing mechanism.

This does not guarantee that an individual traffic flow will use the combined bandwidth of all member interfaces.

The implementation provides link-level resilience rather than full device-level high availability.

### Verified Results and Design Capabilities

| Capability | Status |
| --- | --- |
| Two operational EtherChannel members | Verified |
| Logical trunk forwarding | Verified |
| Spanning-tree operation over Po1 | Verified |
| Aggregate link capacity | Design capability |
| Single member-link failure resilience | Design capability |
| Dedicated physical member-link failure test | Not independently established |
| Switch-level high availability | Not implemented |

The documented build verification establishes successful bundling and forwarding.

It does not independently establish a completed physical member-link failure test.

The original uplink was observed operating at 100 Mbps. The final negotiated speeds of both bundled member interfaces were not established by the reviewed verification excerpts.

Therefore, no specific aggregate throughput or verified 2 Gbps connection is claimed.

CORE-SW1 and ACCESS-SW1 remain single points of failure for their respective network functions.

---

## 10. MAC Address Table and Neighbor Discovery

### MAC Address Table Inspection

A Media Access Control (MAC) address identifies a network interface at the Ethernet data-link layer.

Switches learn source MAC addresses from received Ethernet frames and associate them with the corresponding VLAN and ingress interface.

```cisco
show mac address-table
show mac address-table dynamic
```

The MAC address table associates learned source MAC addresses with VLANs and switch interfaces.

A physically connected interface does not guarantee that a dynamic MAC address entry currently exists.

Dynamic entries are learned from received Ethernet frames and may age out when no qualifying traffic is observed.

This information assists in locating endpoints and investigating Layer 2 forwarding behavior.

### MAC Address Table Versus ARP

Address Resolution Protocol (ARP) resolves IPv4 addresses to local-link MAC addresses.

| Information Source | Purpose |
| --- | --- |
| Switch MAC address table | Associates MAC addresses with VLANs and switch interfaces |
| ARP table | Associates IPv4 addresses with local-link MAC addresses |

These tables provide complementary information during endpoint connectivity troubleshooting.

### Cisco Discovery Protocol

Cisco Discovery Protocol (CDP) is a Cisco Layer 2 neighbor discovery protocol.

```cisco
show cdp neighbors
show cdp neighbors detail
```

CDP provides information about directly connected CDP-enabled devices, including local and remote interface relationships.

Detailed neighbor information can include platform, software version, capabilities, and management addressing when available.

Because CDP operates at Layer 2, neighbor discovery does not require configured IPv4 addressing between the connected devices.

### Documented Initial Neighbor Discovery

During the original infrastructure build:

- ACCESS-SW1 Fa0/1 through Fa0/5 were connected.
- ACCESS-SW1 Gi0/1 was the active uplink toward CORE-SW1.
- MGMT-PC did not yet have configured IPv4 addressing or ARP entries.
- CDP identified the neighboring switch and local and remote interface relationships.

The original CDP detail output identified the Cisco 3560 platform before its subsequent replacement with the Cisco 3650-24PS.

The management address field was blank because management IPv4 addressing had not yet been configured.

This historical observation demonstrated that Layer 2 neighbor discovery could be verified before implementing Layer 3 management connectivity.

The final infrastructure uses the Cisco 3650-24PS as CORE-SW1.

---

## 11. Interface Diagnostics

### Diagnostic Commands

```cisco
show interfaces status
show interfaces GigabitEthernet0/1
show interfaces GigabitEthernet1/0/1
```

Run interface-specific commands on the switch containing the corresponding interface.

Interface inspection can identify:

- Administrative and operational state.
- Negotiated speed and duplex.
- Interface error counters.
- Unexpected physical-link behavior.

### Documented Uplink Observation

The original GigabitEthernet-capable ACCESS-SW1 to CORE-SW1 uplink was observed operating at 100 Mbps and full duplex without interface errors.

Manual configuration of 1000 Mbps was unavailable in the tested Packet Tracer CLI.

The reason for the unexpected negotiated speed was not conclusively established.

The observation is not presented as a confirmed Packet Tracer limitation.

### Production Troubleshooting Considerations

In a production environment, an unexpected 100 Mbps uplink would warrant further investigation of:

- Interface hardware capabilities.
- Ethernet cable condition and supported specifications.
- Speed and duplex negotiation settings.
- Configuration consistency at both ends of the link.
- Interface error counters.
- Physical-layer connectivity conditions.

These are general troubleshooting considerations rather than additional actions claimed as completed during the documented homelab exercise.

---

## 12. Switching Troubleshooting Reference

The following commands provide a technical reference for investigating common Layer 2 connectivity and switching issues.

| Reported Symptom | Diagnostic Commands |
| --- | --- |
| Endpoint assigned to incorrect VLAN | `show vlan brief` |
| Interface unavailable | `show interfaces status` |
| Unexpected speed or duplex | `show interfaces GigabitEthernet0/1` |
| Incorrect access-port configuration | `show interfaces FastEthernet0/2 switchport` |
| VLAN traffic cannot cross uplink | `show interfaces trunk` |
| Native VLAN mismatch | `show interfaces trunk`, `show cdp neighbors detail` |
| Unexpected spanning-tree summary | `show spanning-tree summary` |
| Incorrect spanning-tree port role | `show spanning-tree vlan 10` |
| EtherChannel member not bundled | `show etherchannel summary` |
| EtherChannel VLAN inconsistency | `show interfaces trunk`, `show interfaces Port-channel1 switchport` |
| Unexpected interface configuration | `show running-config interface GigabitEthernet0/1` |
| Endpoint location uncertain | `show mac address-table dynamic` |
| Unexpected device connection | `show cdp neighbors detail` |
| Management SVI unavailable | `show ip interface brief` |

### Diagnostic Interpretation

| Command | Primary Verification Purpose |
| --- | --- |
| `show vlan brief` | VLAN existence and access-port membership |
| `show interfaces status` | Port connectivity, VLAN, speed, and duplex |
| `show interfaces trunk` | Operational trunking and allowed, active, and forwarding VLANs |
| `show spanning-tree vlan 10` | Root bridge, port roles, forwarding states, and path costs |
| `show etherchannel summary` | Logical bundle and physical member status |
| `show mac address-table dynamic` | Dynamically learned MAC addresses |
| `show cdp neighbors detail` | Neighboring devices and interface relationships |
| `show ip interface brief` | Interface addressing and administrative and operational states |

Interface identifiers and VLAN numbers should be adjusted to match the affected device and network segment.

Command syntax and availability can vary by Cisco IOS platform and Packet Tracer implementation.

Where an interface-specific running configuration command is unavailable, the relevant interface section can be inspected using `show running-config`.

### Troubleshooting Methodology

A structured switching investigation should:

1. Identify the reported connectivity issue.
2. Verify the affected endpoint's IP configuration when applicable.
3. Confirm physical and administrative interface state.
4. Verify access VLAN membership.
5. Inspect trunk configuration and VLAN forwarding.
6. Inspect spanning-tree roles and states.
7. Verify EtherChannel membership when applicable.
8. Compare configuration settings on both ends of the affected link.
9. Apply a targeted corrective action.
10. Verify that the original symptom has been resolved.
11. Perform relevant regression checks before preserving the corrected configuration.

Troubleshooting should follow the available evidence rather than assuming that every possible configuration is responsible for the reported symptom.

The command reference and methodology include general technical guidance and are not presented as a record proving that every listed command or diagnostic action was executed during every lab activity.

---

## 13. Configuration Persistence

After configuration and connectivity verification, the intended running configuration is saved to startup configuration.

```cisco
copy running-config startup-config
```

The running configuration represents the currently active device configuration.

The startup configuration preserves the saved configuration used during normal device startup.

Saving should follow successful validation rather than preserving an unverified or faulty configuration.

### Documented Implementation Milestones

| Milestone | Documented Status |
| --- | --- |
| Step 40 — Rapid PVST+ | Completed and verified |
| Step 41 — LACP EtherChannel | Completed and verified |
| Step 41 configuration save | Requested but not confirmed at that checkpoint |
| Step 42 — Final regression | Completed and verified |
| Step 42 configuration save | Confirmed in build documentation |
| Known-good Packet Tracer baseline | Documented as saved |
| Separate troubleshooting working copy | Documented as created |

The final Step 42 regression confirmed the expected access VLAN assignments and broader dual-stack infrastructure functionality.

Earlier Rapid PVST+ and EtherChannel verification results remain supporting baseline evidence and are not represented as separate tests repeated during Step 42.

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

Preserving the known-good baseline separately from the troubleshooting working copy provides a stable configuration reference for identifying and correcting deliberately introduced faults.

The creation and preservation of these files are documented in the original infrastructure build reference.

The actual Packet Tracer binary files have not been independently inspected during the repository documentation audit.

---

## Technical Skills Demonstrated

- Cisco IOS switching configuration.
- VLAN segmentation and access-port assignment.
- IEEE 802.1Q trunking.
- Native VLAN and allowed VLAN configuration.
- Native VLAN mismatch identification and correction.
- Layer 2 switch management connectivity.
- Management SVI configuration.
- Unused-port hardening.
- Rapid PVST+ configuration and verification.
- Spanning-tree root bridge and port-role analysis.
- Spanning-tree path cost interpretation.
- LACP EtherChannel implementation.
- EtherChannel compatibility troubleshooting.
- EtherChannel status flag interpretation.
- Logical and physical interface consistency verification.
- MAC address table and CDP analysis.
- Interface speed, duplex, and error-counter inspection.
- Layer 2 fault isolation.
- Configuration validation and persistence.
- Known-good baseline preservation.

---

## Scope and Safety

The configurations were developed within a simulated Cisco Packet Tracer environment.

Representative configuration blocks are provided for technical documentation and reference. They are not complete device configurations or production deployment procedures.

Recorded output excerpts represent documented lab observations rather than newly executed commands.

The native VLAN mismatch and EtherChannel compatibility troubleshooting described here occurred during the infrastructure build and are not counted as additional guided or independent troubleshooting tickets.

The Cisco environment includes six completed guided troubleshooting tickets and six planned independent troubleshooting tickets.

Detailed routing, network services, access control policies, SSH security, and Port Security configurations are documented separately.

The documented implementation and troubleshooting activities represent controlled homelab experience rather than production infrastructure or professional employment experience.

---

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](../documentation/network-architecture.md)
- [Routing and Network Services](routing-and-network-services.md)
- [Network Security](network-security.md)
- [Redundancy and Baseline Verification](../documentation/redundancy-and-baseline-verification.md)
- [Main Project Overview](../../README.md)
