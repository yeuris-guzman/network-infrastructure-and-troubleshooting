
# Cisco VLAN & Switching Configurations

## Overview

This document describes the Layer 2 switching infrastructure implemented within the Cisco Packet Tracer enterprise network.

The configuration focuses on VLAN segmentation, access-port assignments, IEEE 802.1Q trunking, management connectivity, Rapid PVST+, and LACP EtherChannel.

The switching infrastructure consists of:

- CORE-SW1 — Cisco 3650-24PS multilayer switch.
- ACCESS-SW1 — Cisco 2960-24TT access switch.

Configuration examples represent the established lab architecture and are organized by technical function rather than chronological implementation order.

## 1. VLAN Configuration

### VLAN Assignments

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | MANAGEMENT | Administrative connectivity |
| 20 | USERS | Employee workstations |
| 30 | SERVERS | Internal servers and network printer |
| 40 | GUEST | Guest wireless connectivity |
| 999 | PARKING | Native VLAN and unused-port isolation |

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

## 2. Access-Port Configuration

ACCESS-SW1 provides endpoint connectivity through statically assigned access ports.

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

### Historical Configuration Change

ACCESS-SW1 Gi0/2 was originally assigned to VLAN 999 and administratively shut down.

The interface was subsequently repurposed as an active trunk and LACP EtherChannel member during the redundancy implementation.

In the final configuration, only ACCESS-SW1 Fa0/6 through Fa0/24 remain unused, parked, and administratively disabled.

### Verification

```cisco
show vlan brief
show interfaces status
```

The configuration reduces unnecessary physical access exposure and separates unused interfaces from active endpoint VLANs.

VLAN 999 does not have a routed gateway or assigned endpoint IP subnet.

## 4. IEEE 802.1Q Trunking

Trunk links carry traffic for multiple VLANs between CORE-SW1 and ACCESS-SW1.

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

### Allowed VLAN Behavior

The allowed VLAN list restricts which VLANs may traverse the trunk.

Creating a VLAN on both switches does not independently guarantee that its traffic can cross the trunk.

The VLAN must also be permitted and operational along the required switching path.

### Verification

```cisco
show interfaces trunk
show interfaces Port-channel1 switchport
```

Verification objectives:

- Confirm operational trunking.
- Confirm native VLAN 999.
- Confirm the expected allowed VLAN list.
- Confirm that required VLANs are active and forwarding where applicable.

The final trunk verification confirmed that all five required VLANs were allowed, active, and in spanning-tree forwarding state without pruning.

## 5. Access Switch Management Connectivity

ACCESS-SW1 uses a management Switch Virtual Interface in VLAN 10.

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

### Verification

```cisco
show ip interface brief
ping 192.168.10.1
```

Both switches were successfully accessed through SSH from MGMT-PC.

SSH configuration and administrative access restrictions are maintained in the separate network security documentation.

## 6. Rapid PVST+

Rapid Per-VLAN Spanning Tree Plus provides per-VLAN Layer 2 loop prevention and rapid convergence.

### Spanning Tree Design

| Device | Base Bridge Priority |
| --- | --- |
| CORE-SW1 | 4096 |
| ACCESS-SW1 | 32768 |

CORE-SW1 is configured as the preferred root bridge for VLANs 10, 20, 30, 40, and 999.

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
| ACCESS-SW1 Fa0/1 role and state | Designated Forwarding |
| ACCESS-SW1 Fa0/1 port cost | 19 |

The observed bridge priorities include the VLAN 10 extended system ID:

- CORE-SW1: 4096 + 10 = 4106.
- ACCESS-SW1: 32768 + 10 = 32778.

Spanning Tree Protocol treats an operational EtherChannel as a single logical link rather than treating each bundled member as a separate forwarding path.

### Diagnostic Observation

The spanning-tree summary previously displayed unexpected blocking counts even though detailed spanning-tree output did not identify blocked active interfaces.

The discrepancy was not conclusively explained.

Detailed per-VLAN spanning-tree output was used to inspect actual port roles and forwarding states.

## 7. LACP EtherChannel

LACP EtherChannel combines two physical switching links into one logical uplink.

The configuration provides aggregate link capacity and tolerance of a single member-link failure, subject to the health of the remaining link and traffic distribution.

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

During the actual implementation, the original trunk remained connected while the second link was prepared. The new interfaces were initially shut down and enabled after the required configuration settings were aligned.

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

## 8. EtherChannel Compatibility Troubleshooting

### Reported Configuration Error

During the initial CORE-SW1 EtherChannel implementation, IOS reported the following error:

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

## 9. Link Resilience and Capacity

The final verification confirmed two operational physical members within each logical EtherChannel bundle.

The architecture is designed to maintain switching connectivity if one member becomes unavailable and the remaining member continues operating.

EtherChannel load distribution does not guarantee that an individual traffic flow will use the combined bandwidth of all member interfaces.

The implementation provides link-level resilience rather than full device-level high availability.

The documented build verification establishes successful bundling and forwarding. It does not independently establish a completed physical member-link failure test.

## 10. MAC Address Table and Neighbor Discovery

### MAC Address Table Inspection

```cisco
show mac address-table
show mac address-table dynamic
```

The MAC address table associates learned source MAC addresses with VLANs and switch interfaces.

A physically connected interface does not guarantee that a dynamic MAC address entry currently exists.

Dynamic entries are learned from received Ethernet frames and may age out when no qualifying traffic is observed.

This information assists in locating endpoints and investigating Layer 2 forwarding behavior.

### Cisco Discovery Protocol

```cisco
show cdp neighbors
show cdp neighbors detail
```

CDP provides information about directly connected Cisco devices, including local and remote interface relationships.

Detailed neighbor information can include platform, software version, capabilities, and management addressing when available.

The initial lab verification demonstrated that CDP neighbor discovery can operate before IPv4 management addressing is configured.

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

In a production environment, an unexpected 100 Mbps uplink would warrant further investigation of interface capabilities, cabling, negotiation settings, and physical-layer conditions.

## 12. Switching Troubleshooting Reference

| Reported Symptom | Diagnostic Commands |
| --- | --- |
| Endpoint assigned to incorrect VLAN | show vlan brief |
| Interface unavailable | show interfaces status |
| Unexpected speed or duplex | show interfaces |
| Incorrect access-port configuration | show interfaces switchport |
| VLAN traffic cannot cross uplink | show interfaces trunk |
| Native VLAN mismatch | show interfaces trunk, show cdp neighbors detail |
| Unexpected spanning-tree behavior | show spanning-tree vlan |
| EtherChannel member not bundled | show etherchannel summary |
| EtherChannel VLAN inconsistency | show interfaces trunk, show interfaces switchport |
| Endpoint location uncertain | show mac address-table |
| Unexpected device connection | show cdp neighbors |
| Management SVI unavailable | show ip interface brief |

Troubleshooting should follow the available evidence and include verification of both ends of the affected switching link when applicable.

Configuration corrections should be followed by operational verification and confirmation that the original symptom has been resolved.

## 13. Configuration Persistence

After configuration and connectivity verification, the intended running configuration is saved to startup configuration.

```cisco
copy running-config startup-config
```

Saving should follow successful validation rather than preserving an unverified or faulty configuration.

Rapid PVST+ and LACP EtherChannel were verified during Steps 40 and 41 of the infrastructure build.

The final Step 42 regression confirmed the expected access VLAN assignments and broader dual-stack infrastructure functionality.

All four Cisco infrastructure device startup configurations and the known-good Packet Tracer baseline were subsequently saved.

## Technical Skills Demonstrated

- Cisco IOS switching configuration.
- VLAN segmentation and access-port assignment.
- IEEE 802.1Q trunking.
- Native VLAN and allowed VLAN configuration.
- Layer 2 switch management connectivity.
- Unused-port hardening.
- Rapid PVST+ configuration and verification.
- Spanning-tree root bridge and port-role analysis.
- LACP EtherChannel implementation.
- EtherChannel compatibility troubleshooting.
- Logical and physical interface consistency verification.
- MAC address table and CDP analysis.
- Interface speed, duplex, and error-counter inspection.
- Layer 2 fault isolation.
- Configuration validation and persistence.

## Scope and Safety

The configurations were developed within a simulated Cisco Packet Tracer environment.

Representative configuration blocks are provided for technical documentation and reference. They are not complete device configurations or production deployment procedures.

Recorded output excerpts represent documented lab observations rather than newly executed commands.

The EtherChannel compatibility troubleshooting described here occurred during the infrastructure build and is not counted as an additional guided or independent troubleshooting incident.

Detailed routing, network services, access control policies, SSH security, and Port Security configurations are documented separately.

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](../documentation/network-architecture.md)
- [Main Project Overview](../../README.md)
