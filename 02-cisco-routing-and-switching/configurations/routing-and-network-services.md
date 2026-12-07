# Cisco Routing & Network Services

## Overview

This document describes the Layer 3 routing and network services implemented within the Cisco Packet Tracer enterprise network.

The infrastructure provides dual-stack IPv4/IPv6 connectivity, inter-VLAN routing, dynamic IPv4 routing, static IPv6 routing, centralized IPv4 DHCP, and IPv4 NAT/PAT.

The routing infrastructure consists of:

- CORE-SW1 — Cisco 3650-24PS multilayer switch.
- EDGE-R1 — Cisco 2911 edge router.
- ISP-R1 — Cisco 2911 simulated upstream router.

Configuration examples are organized by technical function rather than chronological implementation order.

Historical configurations are distinguished from the final infrastructure design. Documented troubleshooting results are separated from supplementary technical reference material.

---

## 1. Inter-VLAN Routing

CORE-SW1 provides centralized Layer 3 routing between internal Virtual Local Area Networks (VLANs) through Switch Virtual Interfaces (SVIs).

An SVI is a logical Layer 3 interface associated with a VLAN.

Each routed SVI provides the default gateway for endpoints within its corresponding IP subnet.

Inter-VLAN routing allows communication between different VLANs, subject to configured access control policies.

Using the multilayer CORE-SW1 for inter-VLAN routing allows internal routed traffic to be forwarded without requiring it to traverse EDGE-R1.

EDGE-R1 provides upstream connectivity and IPv4 address translation for traffic destined toward the simulated external network.

### Gateway Assignments

| VLAN | IPv4 Gateway | IPv6 Gateway |
| --- | --- | --- |
| 10 — MANAGEMENT | 192.168.10.1/24 | 2001:DB8:ACAD:10::1/64 |
| 20 — USERS | 192.168.20.1/24 | 2001:DB8:ACAD:20::1/64 |
| 30 — SERVERS | 192.168.30.1/24 | 2001:DB8:ACAD:30::1/64 |
| 40 — GUEST | 192.168.40.1/24 | 2001:DB8:ACAD:40::1/64 |

VLAN 999 is used for native VLAN and unused-port isolation purposes and does not have a routed gateway.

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

### Configuration Purpose

| Command | Purpose |
| --- | --- |
| `ip routing` | Enables IPv4 routing on the multilayer switch |
| `ipv6 unicast-routing` | Enables IPv6 unicast packet forwarding |
| `interface Vlan20` | Enters the logical interface associated with VLAN 20 |
| `ip address` | Assigns IPv4 addressing |
| `ipv6 address` | Assigns IPv6 addressing |
| `no shutdown` | Administratively enables the interface |

These examples focus on gateway addressing and routing functionality.

Applied Access Control Lists (ACLs) are documented separately.

### Verification

```cisco
show ip interface brief
show ipv6 interface brief
show ip route
show ipv6 route
```

The initial IPv4 implementation verified all four SVIs in the up/up state and confirmed connected routes for all four internal IPv4 networks.

An operational SVI requires the associated VLAN and applicable Layer 2 connectivity to be operational.

Issuing `no shutdown` does not independently guarantee an operational up/up state.

---

## 2. Routed Interface Configuration

Two routed links connect CORE-SW1 and EDGE-R1.

The primary link provides the preferred forwarding path, while the secondary link provides an alternate path when the preferred route becomes unavailable.

### Transit Addressing

| Connection | IPv4 Network | IPv6 Prefix |
| --- | --- | --- |
| Primary CORE–EDGE | 10.0.0.0/30 | 2001:DB8:ACAD:100::/64 |
| Secondary CORE–EDGE | 10.0.0.4/30 | 2001:DB8:ACAD:400::/64 |
| EDGE–ISP | 203.0.113.0/30 | 2001:DB8:ACAD:200::/64 |
| External server network | 198.51.100.0/24 | 2001:DB8:ACAD:300::/64 |

The /30 IPv4 transit networks use subnet mask 255.255.255.252.

Each /30 subnet provides two usable IPv4 host addresses, which is sufficient for the two routed interfaces participating in each point-to-point connection.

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

Unlike a Layer 2 trunk, a routed interface forwards IP traffic using routing table information rather than extending VLAN membership across the connection.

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

The external IPv4 networks use documentation address ranges defined by RFC 5737.

The IPv6 addresses use the documentation prefix 2001:DB8::/32 defined by RFC 3849.

These networks represent simulated external resources rather than actual internet connectivity.

### Verification

```cisco
show ip interface brief
show ipv6 interface brief
show ip route connected
show ipv6 route
```

Directly connected neighbor reachability should be established before investigating more distant routing or application connectivity problems.

---

## 3. Historical IPv4 Static Routing

Static routing was initially implemented to establish connectivity between CORE-SW1 and EDGE-R1 before the dynamic routing implementation.

A static route is manually configured by an administrator rather than dynamically learned through a routing protocol.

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

A standard static route has a default administrative distance of 1, while OSPF has a default administrative distance of 110.

Reintroducing competing static routes for the same destination prefixes could override the intended dynamically learned routes.

### EDGE-R1 Upstream Default Route

EDGE-R1 uses a static IPv4 default route toward ISP-R1.

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

The default route provides a forwarding path for destinations that do not match a more specific routing table entry.

EDGE-R1 successfully reached the external server before PAT was implemented, establishing upstream routing functionality independently of address translation.

---

## 4. OSPFv2 Dynamic Routing

Open Shortest Path First Version 2 (OSPFv2) is a link-state Interior Gateway Protocol (IGP) used for dynamic IPv4 routing.

Single-area OSPFv2 provides dynamic routing between CORE-SW1 and EDGE-R1.

The implementation supports internal network reachability and routing reconvergence across the two CORE–EDGE routed links.

OSPF was selected to replace the original internal static routing design with dynamic route learning and alternate-path selection.

### OSPF Terminology

| Term | Meaning |
| --- | --- |
| IGP | Interior Gateway Protocol |
| OSPF | Open Shortest Path First |
| OSPFv2 | OSPF version used for IPv4 routing |
| Area | Logical grouping within an OSPF routing domain |
| Router ID | Identifier used to distinguish OSPF routers |
| Neighbor | Router discovered through OSPF Hello exchanges |
| Adjacency | Relationship used to exchange and synchronize routing information |
| LSA | Link-State Advertisement |
| LSDB | Link-State Database |
| SPF | Shortest Path First calculation |
| Cost | OSPF metric used during path selection |
| DR | Designated Router |
| BDR | Backup Designated Router |
| Reconvergence | Recalculation and installation of routes after a topology change |

OSPF routers exchange link-state information and calculate preferred routes using the Shortest Path First algorithm.

The terminology above provides technical context for the implemented routing environment.

It does not imply that every OSPF protocol operation was individually captured or independently configured.

### OSPFv2 Design

| Component | Configuration |
| --- | --- |
| Routing protocol | OSPFv2 |
| Process ID | 1 |
| Intended area | Area 0 |
| CORE-SW1 | Internal IPv4 network advertisement |
| EDGE-R1 | Upstream routing connectivity |
| Primary path | CORE Gi1/0/2 to EDGE Gi0/0 |
| Secondary path | CORE Gi1/0/3 to EDGE Gi0/2 |

Area 0 is identified in the original Packet Tracer roadmap as the intended single-area OSPF design.

The complete running OSPF process configuration has not been reproduced in this document.

### Documented Interface Costs

| Device | Interface | Intended Cost |
| --- | --- | --- |
| CORE-SW1 | Gi1/0/2 | 10 |
| CORE-SW1 | Gi1/0/3 | 100 |
| EDGE-R1 | Gi0/0 | 10 |
| EDGE-R1 | Gi0/2 | 100 |

The CORE primary cost of 10 is identified in the guided portfolio evidence descriptions accompanying Screenshot #43.

The remaining interface costs are supported by the documented routing implementation and guided troubleshooting findings.

### Verified Path Preferences

| Path | CORE-SW1 Next Hop |
| --- | --- |
| Primary | 10.0.0.2 |
| Secondary | 10.0.0.6 |

OSPF selects paths using accumulated OSPF cost, subject to OSPF route-type preference and applicable external-route selection rules.

The secondary link provides an alternate path when the preferred routing path becomes unavailable.

### Representative CORE-SW1 Interface Costs

```cisco
configure terminal

interface GigabitEthernet1/0/2
 ip ospf cost 10
exit

interface GigabitEthernet1/0/3
 ip ospf cost 100
exit

end
```

### Representative EDGE-R1 Interface Costs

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

These blocks represent the documented intended interface costs.

They are not complete OSPF deployment configurations.

The complete OSPF process configuration, router IDs, network advertisements, and exact default-route advertisement statements remain to be consolidated from the original device running configurations.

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

### OSPF Neighbor States

| State | General Meaning |
| --- | --- |
| DOWN | No recent valid neighbor Hello received |
| INIT | Hello received without confirmed bidirectional communication |
| 2-WAY | Bidirectional Hello communication established |
| EXSTART | Database exchange negotiation |
| EXCHANGE | Database description information exchanged |
| LOADING | Requested link-state information received |
| FULL | Link-state database synchronization completed |

The FULL state indicates that the adjacent routers have completed database synchronization.

The 2-WAY state is not universally an error. On broadcast networks, some neighbor relationships normally remain in 2-WAY depending on DR and BDR roles.

Neighbor states must be interpreted alongside the network type, intended adjacency, installed routes, and actual forwarding behavior.

### Documented Operational Results

- Both CORE–EDGE OSPF adjacencies reached the FULL state.
- CORE-SW1 preferred the default route through 10.0.0.2.
- During controlled primary-path failure, CORE-SW1 selected the alternate next hop 10.0.0.6.
- After primary-path restoration and reconvergence, CORE-SW1 returned to the preferred next hop.

These results were documented during guided troubleshooting ticket verification.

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

This table provides supplementary routing reference information.

Not every listed route type was necessarily present in the lab routing table.

### Documented OSPF Default Route

During INC-002, the primary routed interface was administratively disabled.

The installed default route used the secondary next hop.

Relevant route excerpt:

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.0.6
```

After primary-link restoration and OSPF reconvergence, the preferred next hop returned to 10.0.0.2.

Relevant route excerpt:

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.0.2
```

### Route Entry Interpretation

| Component | Meaning |
| --- | --- |
| O | OSPF-learned route |
| * | Candidate default route |
| E2 | External Type 2 OSPF route |
| 0.0.0.0/0 | IPv4 default route |
| 110 | Administrative distance |
| 1 | External route metric |
| 10.0.0.2 | Preferred next hop |
| 10.0.0.6 | Alternate next hop |

OSPF External Type 2 routes primarily use the advertised external metric.

Internal OSPF path cost can contribute to selection between otherwise equivalent external paths.

The external metric of 1 is not the same as the configured interface costs of 10 and 100.

This explains why the displayed external metric can remain unchanged when the selected next hop changes.

### Administrative Distance

Administrative Distance (AD) represents the preference assigned to a routing information source.

| Route Source | Default Administrative Distance |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| OSPF | 110 |

Administrative distance determines preference between competing route sources for the same destination prefix.

OSPF cost contributes to path selection between eligible OSPF routes, subject to route-type preference.

Longest-prefix matching determines which installed route is used when forwarding a packet.

These concepts are distinct and should not be treated interchangeably.

---

## 5. OSPFv2 Troubleshooting

The guided troubleshooting tickets included faults affecting OSPF adjacency formation, routing convergence, and path preference.

### INC-002 — Primary Routed Interface Administratively Disabled

During INC-002, CORE-SW1 Gi1/0/2 was administratively down while Gi1/0/3 remained operational.

The installed default route used the alternate next hop 10.0.0.6.

### Documented Investigation Results

| Verification | Result |
| --- | --- |
| CORE Gi1/0/2 | Administratively down/down |
| CORE Gi1/0/3 | Up/up |
| Alternate OSPF adjacency | FULL |
| Installed default route | Via 10.0.0.6 |
| CORE to backup EDGE interface | 5/5 successful |
| CORE to external IPv4 server | 5/5 successful |

These results established that the secondary routed path was operational.

However, successful CORE-originated connectivity did not independently establish that USER-PC1 could access external resources.

The same troubleshooting ticket also contained DHCP and NAT configuration faults.

### Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet1/0/2
 no shutdown
exit

end
```

### OSPF Reconvergence

Following primary-link restoration, an intermediate OSPF neighbor state was observed:

```text
2WAY/DROTHER
```

The installed default route initially continued using the secondary next hop.

Subsequent verification confirmed restoration of the preferred default route through 10.0.0.2.

This demonstrated the importance of allowing routing convergence to occur and checking the resulting routing table rather than immediately treating an intermediate neighbor state as an additional configuration fault.

### Verification

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
```

### INC-005 — Passive-Interface Configuration

During INC-005, the primary CORE-SW1 routed interface was incorrectly configured as passive under OSPF process 1.

The backup adjacency remained FULL, but the primary adjacency was absent.

Interface inspection identified the following condition:

```text
No Hellos (Passive interface)
```

A passive OSPF interface does not form neighbor adjacencies because OSPF Hello exchanges are suppressed on that interface.

Passive interfaces can still advertise their associated networks when those networks participate in the OSPF process.

An interface can therefore remain physically operational while failing to establish the intended OSPF adjacency.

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

The guided troubleshooting tickets also included deviations from the intended backup interface cost.

| Ticket | Device and Interface | Incorrect Cost | Intended Cost |
| --- | --- | --- | --- |
| INC-005 | EDGE-R1 Gi0/2 | 250 | 100 |
| INC-006 | CORE-SW1 Gi1/0/3 | 5 | 100 |

### INC-005 Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet0/2
 ip ospf cost 100
exit

end
```

### INC-006 Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet1/0/3
 ip ospf cost 100
exit

end
```

The incorrect CORE-SW1 backup cost of 5 caused the backup path to be preferred despite both OSPF adjacencies remaining FULL.

Restoring the intended cost of 100 recovered the preferred primary path.

An incorrect OSPF metric can alter routing preference without necessarily causing a complete connectivity failure.

In INC-006, the missing NAT outside interface designation was the established cause of the external IPv4 service failure.

The incorrect OSPF cost was a separate routing preference deviation.

### INC-005 Failover and Failback Evidence

The guided ticket narrative documents controlled primary-link failure, alternate-route selection, and restoration of the preferred path.

Portfolio Screenshot #41 establishes successful external HTTP connectivity.

That screenshot does not independently display the final OSPF routing table or neighbor state after failback.

The documented failback result is therefore distinguished from the direct application-layer evidence provided by Screenshot #41.

### Troubleshooting Takeaways

- Verify interface state before investigating routing protocols.
- A physically operational interface does not guarantee an OSPF adjacency.
- FULL neighbors do not independently establish intended path preference.
- Compare configured interface costs with installed routes.
- Allow routing reconvergence after restoring a failed link.
- Distinguish router-originated tests from client-originated service tests.
- Separate routing preference deviations from proven connectivity failures.

These examples summarize routing-specific findings from existing guided troubleshooting tickets and are not counted as additional tickets.

---

## 6. IPv6 Static and Floating Static Routing

IPv6 routing uses connected routes, preferred static routes, and floating static backup routes.

Unlike the IPv4 implementation, the IPv6 environment does not use OSPFv3.

A floating static route is configured with a higher administrative distance than the preferred route so that it can provide an alternate path when the preferred route is no longer available.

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

A configured static route is not necessarily installed in the active routing table.

The running configuration identifies configured routes, while the routing table identifies installed routes available for forwarding decisions.

Successful end-to-end IPv6 connectivity also requires appropriate return routing through ISP-R1.

The complete ISP-R1 IPv6 return-route configuration remains to be consolidated from the original device running configuration.

### Verification

```cisco
show ipv6 route
show ipv6 route static
show ipv6 interface brief
show running-config | include ipv6 route
```

Detailed controlled failover and failback verification is maintained separately.

---

## 7. IPv6 Return-Path Troubleshooting

During controlled primary-link failure testing, CORE-SW1 successfully selected its floating IPv6 default route.

However, EDGE-R1 initially retained the preferred IPv6 return routes toward the internal VLANs.

This created a return-path concern even though CORE-SW1 had successfully selected its alternate outbound route.

### Investigation

The investigation compared:

- CORE-SW1 IPv6 default-route selection.
- EDGE-R1 IPv6 return-route selection.
- Primary and secondary interface states.
- Backup next-hop reachability.
- End-to-end IPv6 connectivity.

The primary EDGE interface was observed in an up/down state, and the corresponding directly connected primary IPv6 transit prefix was no longer present in the routing table.

Despite this condition, EDGE-R1 initially retained the preferred next-hop-only return routes.

### Recursive Next-Hop Resolution

A next-hop-only static route may require the routing device to perform an additional routing lookup to determine how the specified next hop can be reached.

This process is known as recursive next-hop resolution.

The observed behavior suggested that route-resolution behavior warranted investigation.

However, the precise internal mechanism responsible for the original retained routes was not independently established.

Recursive resolution is therefore presented as a possible explanation rather than a confirmed root cause.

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

Specifying the outgoing interface explicitly associated the preferred return routes with the intended primary connection.

### Verified Outcome

| Verification | Documented Result |
| --- | --- |
| CORE floating default route | Selected with AD 200 |
| CORE to backup EDGE neighbor | 5/5 ICMPv6 replies |
| CORE to external IPv6 server | 5/5 ICMPv6 replies |
| EDGE return routes | All four backup VLAN routes selected |
| USER-PC1 to external IPv6 server | 4/4 ICMPv6 replies |
| Primary-link restoration | Preferred routes restored |

The exercise demonstrated that successful outbound routing alone does not establish correct bidirectional connectivity.

Both outbound and return paths must be considered when troubleshooting routed connectivity.

IPv6 external connectivity uses native IPv6 routing rather than the IPv4 PAT mechanism.

This troubleshooting activity occurred during the infrastructure build and is not counted as an additional guided or independent troubleshooting ticket.

---

## 8. IPv4 DHCP

Dynamic Host Configuration Protocol (DHCP) automatically provides IPv4 network configuration to client devices.

CORE-SW1 provides centralized IPv4 DHCP services for the USERS and GUEST VLANs.

DHCP reduces manual endpoint configuration and helps maintain consistent IP addressing, subnet masks, default gateways, and DNS settings.

### DHCP Terminology

| Term | Meaning |
| --- | --- |
| DHCP pool | Configuration defining available client network settings |
| Lease | Time-limited assignment of an IP address and related settings |
| Exclusion | Address prevented from being dynamically assigned |
| Reservation | Configuration associating a specific address with an identified client |
| DNS | Domain Name System |
| APIPA | Automatic Private IP Addressing |
| DHCP relay | Mechanism for forwarding DHCP messages between networks |

### DHCP Lease Acquisition

The typical initial IPv4 DHCP lease acquisition process is commonly represented by DORA.

| Stage | Purpose |
| --- | --- |
| Discover | Client searches for available DHCP servers |
| Offer | Server proposes an address and network configuration |
| Request | Client requests the offered configuration |
| Acknowledge | Server confirms the lease |

DORA is included as general protocol reference information.

The documented lab results establish successful DHCP assignment rather than individual packet captures of every DHCP message.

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

Address .21 is the first non-excluded usable address in each documented client subnet.

This does not guarantee that every client will receive that address.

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

---

## 9. DHCP Troubleshooting

### DHCP and ACL Interaction During Infrastructure Build

#### Reported Symptom

During infrastructure regression testing, GUEST-LAPTOP1 failed to obtain a DHCP lease and fell back to APIPA addressing without a default gateway.

APIPA commonly refers to automatic IPv4 link-local addressing within 169.254.0.0/16 when a client cannot obtain normal DHCP configuration.

An APIPA address is an indication that expected dynamic addressing may have failed.

It does not independently identify the underlying cause.

#### Investigation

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

#### Root Cause

An initial DHCP client message can originate from 0.0.0.0 before the client has received an IPv4 address.

The existing ACL permit statement matched traffic sourced from 192.168.40.0/24 but did not cover the initial DHCP exchange.

The DHCP client traffic was therefore subject to the ACL's implicit deny.

#### Corrective Configuration

The ACL was rebuilt with the DHCP exception preceding the existing restrictions.

The relevant DHCP permit statement was:

```cisco
access-list 140 permit udp any eq bootpc any eq bootps
```

| Component | Meaning |
| --- | --- |
| UDP | User Datagram Protocol |
| bootpc | DHCP client port 68 |
| bootps | DHCP server port 67 |
| any | Matches any address in the applicable source or destination field |

This statement permits DHCP client-to-server UDP traffic using source port 68 and destination port 67.

The final VLAN 20 policy also includes the corresponding DHCP exception:

```cisco
access-list 150 permit udp any eq bootpc any eq bootps
```

ACL 140 is associated with the GUEST VLAN policy.

ACL 150 is associated with the USERS VLAN policy.

The complete ACL configurations and interface attachments are maintained in the separate network security documentation.

These individual permit statements are not complete ACL modification procedures.

ACL rule ordering must be preserved because an earlier matching rule can determine whether traffic is permitted or denied.

#### Verified Outcome

- Guest DHCP assignment succeeded after the corrected ACL was reapplied.
- Guest access to restricted internal networks remained blocked.
- Guest external IPv4 connectivity succeeded with 4/4 replies.
- The existing guest security policy and PAT functionality remained operational.

The troubleshooting process demonstrated the importance of evaluating network service dependencies before modifying access control policies.

### USER-PC1 DHCP Recovery During Infrastructure Build

A separate USER-PC1 connectivity issue occurred after the access-port security testing.

The switch port was observed in the Secure-up state, but the client did not have valid VLAN 20 addressing.

Renewing DHCP restored valid client addressing.

The Secure-up state supported the conclusion that the port was not in a Port Security shutdown condition at that time.

However, that state alone would not conclusively eliminate every possible Layer 2 connectivity problem.

The successful DHCP renewal established recovery of the client addressing issue.

### INC-002 — Incorrect DHCP Default Gateway

During INC-002, USER-PC1 received an incorrect default gateway through the USERS DHCP pool.

| Parameter | Incorrect Value | Intended Value |
| --- | --- | --- |
| Default gateway | 192.168.20.254 | 192.168.20.1 |

The troubleshooting ticket also contained a missing NAT classification entry and an administratively disabled primary routed interface.

Restoring the NAT classification entry alone did not restore complete client connectivity.

Further endpoint addressing inspection identified the incorrect DHCP gateway.

#### Corrective Configuration

```cisco
configure terminal

ip dhcp pool USERS
 default-router 192.168.20.1
exit

end
```

The client DHCP lease was subsequently renewed.

```text
ipconfig /release
ipconfig /renew
ipconfig
```

After correcting the DHCP gateway and NAT eligibility, USER-PC1 successfully reached the local gateway and external server.

HTTP connectivity and PAT translations were also verified.

#### Troubleshooting Takeaway

A client can receive a valid IPv4 address and subnet mask through DHCP while still receiving an incorrect default gateway.

Receiving a DHCP lease does not independently establish that every assigned network parameter is correct.

Endpoint addressing must be checked before concluding that an upstream routing or NAT configuration is responsible for a connectivity failure.

### INC-006 — Unintended DHCP Relay Configuration

During INC-006, an unintended DHCP relay configuration was identified on Vlan30:

```cisco
ip helper-address 192.168.10.10
```

The `ip helper-address` command can be used to forward DHCP broadcasts and certain other UDP broadcasts toward a configured destination.

The established USERS and GUEST DHCP pools reside on CORE-SW1 for their directly connected client VLANs.

The unintended relay statement on VLAN 30 was not required for the documented design.

#### Corrective Configuration

```cisco
configure terminal

interface Vlan30
 no ip helper-address 192.168.10.10
exit

end
```

This was a configuration deviation.

A separate DHCP outage caused by that relay statement was not independently established.

The guest DHCP failure, USER-PC1 DHCP renewal, INC-002 incorrect gateway, and INC-006 unintended relay were separate troubleshooting experiences.

They are not combined into a single event or counted as additional troubleshooting tickets.

---

## 10. IPv4 NAT/PAT

Network Address Translation (NAT) translates IP addressing information between networks.

Port Address Translation (PAT), also known as NAT overload, allows multiple internal hosts to share a translated IPv4 address.

EDGE-R1 provides PAT for internal IPv4 networks communicating with the simulated external network.

### NAT Interface Roles

| Interface | Network Direction | NAT Role |
| --- | --- | --- |
| Gi0/0 | Primary internal CORE link | Inside |
| Gi0/2 | Secondary internal CORE link | Inside |
| Gi0/1 | Upstream ISP link | Outside |

The NAT inside designation identifies an interface facing the internal network.

The NAT outside designation identifies an interface facing the external network.

These commands identify translation boundaries.

They do not assign IP addresses or independently create routing connectivity.

The initial PAT implementation used the original single CORE–EDGE routed connection.

The final dual-link architecture includes both internal routed interfaces as NAT inside interfaces.

### NAT Classification ACL

The following entries represent the documented expanded NAT classification policy:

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

The entries are supported by the original infrastructure build and guided troubleshooting documentation.

The displayed order is a representative configuration listing rather than a claim that the exact final running-configuration sequence was independently verified.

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
| NAT | Network Address Translation |
| PAT | Port Address Translation |
| ACL | Access Control List |
| Inside local | Internal host address as represented inside the network |
| Inside global | Internal host address as represented outside the network |
| Outside local | External host address as represented inside the network |
| Outside global | External host address as represented outside the network |
| Overload | Translation allowing multiple internal flows to share an address |

The translated IPv4 address 203.0.113.1 belongs to a documentation address range.

It represents the simulated outside address and is not an actual publicly routable internet address.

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

---

## 11. NAT/PAT Troubleshooting

### INC-002 — Missing NAT Classification Entry

During INC-002, ACL 1 omitted the USERS network, 192.168.20.0/24.

The primary routed interface was also unavailable, and CORE-SW1 was using its secondary path.

CORE-originated connectivity established that the backup path was operational.

MGMT-PC successfully reached the external server while USER-PC1 failed.

NAT configuration inspection identified the missing USERS classification entry.

#### Corrective Configuration

```cisco
configure terminal

access-list 1 permit 192.168.20.0 0.0.0.255

end
```

Restoring NAT eligibility alone did not resolve complete USER-PC1 connectivity.

Further investigation identified the incorrect DHCP default gateway.

After correcting the DHCP pool and renewing the client lease, gateway connectivity, external IPv4 connectivity, HTTP, and PAT translations were successfully verified.

### Documented TCP PAT Translation

The guided ticket records the following translation while the secondary CORE–EDGE path remained operational and the primary path was unavailable.

| Translation Field | Documented Value |
| --- | --- |
| Protocol | TCP |
| Inside local | 192.168.20.21:1027 |
| Inside global | 203.0.113.1:1027 |
| External destination | 198.51.100.10:80 |
| Application | HTTP |

TCP stands for Transmission Control Protocol.

HTTP stands for Hypertext Transfer Protocol.

The translation demonstrates that USER-PC1 traffic was successfully represented externally by the EDGE-R1 outside interface address.

This evidence, combined with successful application testing, established client service connectivity over the secondary routed path.

The primary routed interface was subsequently restored, and OSPF reconvergence was verified.

### INC-002 Troubleshooting Sequence

The documented multi-fault investigation involved:

1. Inspecting CORE interface states and installed routes.
2. Confirming backup-path connectivity.
3. Inspecting NAT translations, statistics, and classification entries.
4. Restoring the missing USERS NAT classification entry.
5. Identifying the remaining incorrect DHCP gateway.
6. Correcting the DHCP pool and renewing the client lease.
7. Verifying client gateway, external IPv4, HTTP, and PAT functionality.
8. Restoring the primary routed interface.
9. Verifying OSPF reconvergence and preferred-route restoration.

The troubleshooting sequence demonstrated that restoring one faulty configuration does not necessarily resolve every fault affecting the reported service.

### INC-005 — Missing NAT Classification Entry

During INC-005, EDGE-R1 retained its PAT configuration, but ACL 1 again omitted the USERS network.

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

### INC-006 — Missing NAT Outside Interface Role

During INC-006, EDGE-R1 could reach external destinations, but USER-PC1 could not.

The NAT translation table did not contain the expected client translations.

Inspection identified that EDGE-R1 Gi0/1 was missing its NAT outside designation.

#### Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet0/1
 ip nat outside
exit

end
```

The existing inside interface roles and PAT overload configuration were retained.

#### Verified Outcome

- PAT translations appeared for USER-PC1.
- Inside-local address 192.168.20.21 translated to 203.0.113.1.
- Client external IPv4 connectivity recovered.
- External HTTP connectivity was successfully verified.

The missing NAT outside designation was directly established as the cause of the external IPv4 service failure in INC-006.

### NAT Troubleshooting Comparison

| Ticket | NAT Fault | Additional Findings |
| --- | --- | --- |
| INC-002 | Missing USERS classification entry | Incorrect DHCP gateway and unavailable primary path |
| INC-005 | Missing USERS classification entry | Incorrect ISP subnet mask, passive OSPF interface, IPv6 ACL deviation, and backup OSPF cost deviation |
| INC-006 | Missing NAT outside designation | Incorrect OSPF path preference and additional configuration deviations |

These were separate guided troubleshooting tickets involving different combinations of configuration faults.

### Diagnostic Principles

Router-originated external connectivity does not independently prove that inside-source NAT is functioning for internal clients.

An empty NAT translation table does not independently establish a NAT configuration fault.

Translations may be absent because no eligible traffic has reached the translation device, existing entries have expired, or another upstream dependency is preventing traffic from reaching the NAT boundary.

When the edge router can reach an external destination but an internal client cannot, relevant diagnostic areas include:

- Client IP configuration and default gateway.
- Internal and return routing.
- NAT inside and outside interface roles.
- NAT classification ACLs.
- PAT overload configuration.
- Translation and statistics output.
- Applicable traffic-filtering policies.
- External destination reachability.

The NAT configuration should be evaluated alongside actual traffic generation and end-to-end service testing.

These examples summarize existing guided troubleshooting tickets rather than additional completed tickets.

---

## 12. ISP Addressing Troubleshooting

### INC-005 — Incorrect IPv4 Subnet Mask

During INC-005, the ISP-R1 interface connected to the external server network was configured with an incorrect subnet mask.

| Parameter | Incorrect Value | Intended Value |
| --- | --- | --- |
| Interface | Gi0/1 | Gi0/1 |
| IPv4 address | 198.51.100.1 | 198.51.100.1 |
| Subnet mask | 255.255.255.252 | 255.255.255.0 |
| Prefix length | /30 | /24 |

The external server uses IPv4 address 198.51.100.10/24.

With the incorrect /30 mask, ISP-R1 treated 198.51.100.0/30 as its directly connected network.

The external server address 198.51.100.10 was outside that directly connected subnet.

Restoring the intended /24 mask reestablished the correct connected network.

### Representative Corrective Configuration

```cisco
configure terminal

interface GigabitEthernet0/1
 ip address 198.51.100.1 255.255.255.0
exit

end
```

### Documented Verification

| Verification Stage | Result |
| --- | --- |
| After NAT classification repair | ISP-facing IPv4 address reachable, 4/4 |
| External server before mask correction | Unreachable, 0/4 |
| External server after mask correction | Reachable, 4/4 |
| External HTTP after correction | Successful |

This troubleshooting experience demonstrated the importance of comparing destination addressing with connected route information.

Successful connectivity to an intermediate router does not independently establish reachability to the final destination network.

### INC-006 — ISP IPv6 Addressing Deviation

During INC-006, ISP-R1 Gi0/1 contained an IPv6 address that differed from the intended baseline.

| Parameter | Value |
| --- | --- |
| Incorrect IPv6 address | 2001:DB8:ACAD:300::2/64 |
| Intended IPv6 address | 2001:DB8:ACAD:300::1/64 |

The interface addressing was corrected to match the intended baseline.

However, IPv6 connectivity was already functioning before the correction.

The finding is therefore classified as an addressing deviation rather than a proven IPv6 outage.

The exact corrective command sequence is not reproduced here because the documented resolution establishes the corrected address rather than a complete verbatim command transcript.

---

## 13. Multi-Fault Troubleshooting Summary

The guided troubleshooting tickets demonstrated the importance of separating proven service-impacting faults from configuration deviations.

### INC-002 — Three Configuration Faults

| Finding | Established Effect |
| --- | --- |
| Missing USERS NAT classification entry | Incorrect NAT eligibility |
| Incorrect DHCP default gateway | Incorrect client off-subnet forwarding configuration |
| Primary routed interface disabled | Preferred path unavailable |

The backup routed path remained operational.

Complete client service recovery required both NAT and DHCP correction.

The primary interface was subsequently restored to recover the intended routing preference.

### INC-005 — Five Configuration Deviations

| Finding | Corrective Action |
| --- | --- |
| Primary OSPF interface passive | Restore nonpassive operation |
| Missing USERS NAT classification entry | Restore VLAN 20 permit |
| Incorrect ISP IPv4 subnet mask | Restore /24 mask |
| Incorrect IPv6 ACL attachment | Restore USERS-IPV6 |
| EDGE backup OSPF cost 250 | Restore cost 100 |

The missing NAT classification entry and incorrect ISP subnet mask required separate corrections before external IPv4 server connectivity recovered.

The OSPF and IPv6 policy findings were investigated and verified separately.

Detailed IPv6 ACL configuration and FTP policy verification are maintained in the network security documentation.

### INC-006 — Five Configuration Deviations

| Finding | Classification |
| --- | --- |
| CORE backup OSPF cost 5 instead of 100 | Incorrect path preference |
| EDGE Gi0/1 missing NAT outside role | Established external IPv4 service failure cause |
| Unintended DHCP relay on VLAN 30 | Configuration deviation |
| Incorrect ISP IPv6 interface address | Addressing deviation |
| Port Security maximum 2 instead of 1 | Security policy deviation |

The missing NAT outside designation was directly substantiated as causing the external IPv4 service failure.

The incorrect OSPF cost caused selection of the unintended backup path, but that path remained operational.

No separate DHCP outage was established from the unintended relay statement.

IPv6 connectivity was already operational before the ISP IPv6 addressing correction.

The Port Security maximum was corrected to the intended baseline without establishing a separate Port Security-related outage.

### Operational Troubleshooting Principles

- Identify the affected service and scope.
- Verify endpoint configuration before assuming an upstream fault.
- Distinguish physical connectivity from routing adjacency.
- Distinguish routing adjacency from intended path preference.
- Distinguish intermediate-hop connectivity from destination reachability.
- Distinguish router-originated traffic from client-originated traffic.
- Verify NAT eligibility and translation boundaries.
- Investigate application connectivity separately from ICMP reachability.
- Separate confirmed service-impacting faults from design and policy deviations.
- Perform targeted corrections and verify the original reported symptom.
- Perform regression checks before preserving the corrected configuration.

These summaries reference existing guided troubleshooting tickets.

They are not additional tickets and do not represent independently completed troubleshooting scenarios.

---

## 14. Routing and Network Services Troubleshooting Reference

### Diagnostic Protocol Terminology

| Term | Meaning |
| --- | --- |
| ICMP | Internet Control Message Protocol |
| ICMPv6 | Internet Control Message Protocol for IPv6 |
| ARP | Address Resolution Protocol |
| NDP | Neighbor Discovery Protocol |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| HTTP | Hypertext Transfer Protocol |
| FTP | File Transfer Protocol |

ICMP and ICMPv6 support network diagnostics and control messages.

Ping commonly uses ICMP or ICMPv6 Echo Request and Echo Reply messages to test reachability.

ARP resolves IPv4 addresses to local-link MAC addresses.

IPv6 Neighbor Discovery uses ICMPv6 messages for functions including neighbor address resolution and router discovery.

TCP provides connection-oriented transport.

UDP provides connectionless transport and is used by services such as DHCP.

HTTP and FTP provide application-specific verification beyond basic IP reachability.

Successful ping does not independently establish that an application is available or that a protocol-specific access control policy is functioning as intended.

### Diagnostic Command Reference

| Reported Symptom | Diagnostic Commands |
| --- | --- |
| IPv4 gateway unreachable | `show ip interface brief` |
| IPv6 gateway unreachable | `show ipv6 interface brief` |
| IPv4 destination unreachable | `show ip route` |
| IPv6 destination unreachable | `show ipv6 route` |
| OSPF adjacency unavailable | `show ip ospf neighbor` |
| Unexpected OSPF path | `show ip ospf interface` |
| OSPF interface configuration concern | `show ip ospf interface GigabitEthernet1/0/2` |
| Unexpected dynamic routing behavior | `show ip protocols` |
| Client fails to obtain IPv4 address | `show ip dhcp pool` |
| Unexpected DHCP assignment | `show ip dhcp binding` |
| Internal host cannot reach external IPv4 network | `show ip nat translations` |
| NAT translation unavailable | `show ip nat statistics`, `show access-lists 1` |
| Suspected return-path problem | `show ip route`, `show ipv6 route` |
| IPv4 neighbor resolution concern | `show ip arp` |
| IPv6 neighbor resolution concern | `show ipv6 neighbors` |
| Suspected intermediate forwarding failure | `ping`, `traceroute` |

### Command Interpretation

| Command | Primary Verification Purpose |
| --- | --- |
| `show ip interface brief` | IPv4 addressing and interface state |
| `show ipv6 interface brief` | IPv6 addressing and interface state |
| `show ip route` | Installed IPv4 routes |
| `show ipv6 route` | Installed IPv6 routes |
| `show ip route ospf` | OSPF-learned IPv4 routes |
| `show ip ospf neighbor` | OSPF neighbor relationships and states |
| `show ip ospf interface` | OSPF interface settings, cost, and protocol behavior |
| `show ip protocols` | Dynamic routing protocol information |
| `show ip dhcp binding` | DHCP address assignments |
| `show ip dhcp pool` | DHCP pool information and utilization |
| `show ip nat translations` | Active NAT translation entries |
| `show ip nat statistics` | NAT interface roles and translation statistics |
| `show access-lists 1` | NAT classification ACL entries |
| `show ip arp` | IPv4-to-MAC neighbor mappings |
| `show ipv6 neighbors` | IPv6 neighbor information |
| `traceroute` | Intermediate routed path investigation |

Interface identifiers and destination addresses should be adjusted to match the affected device and network segment.

Command syntax and availability can vary by Cisco IOS platform and Packet Tracer implementation.

### Structured Diagnostic Workflow

1. Establish the reported symptom and affected scope.
2. Verify the affected endpoint's IP configuration.
3. Verify interface state and local connectivity.
4. Test default gateway reachability.
5. Inspect connected and learned routes.
6. Verify next-hop reachability.
7. Inspect applicable DHCP, NAT, or ACL configuration.
8. Verify the return path.
9. Determine the required corrective action.
10. Apply authorized configuration changes.
11. Repeat the original connectivity or application test.
12. Perform relevant regression checks.
13. Document the root cause, corrective action, and outcome.

This workflow represents a reusable troubleshooting reference rather than a claim that every command was executed during every troubleshooting ticket.

---

## 15. Configuration Persistence

After successful configuration and operational verification, the intended running configuration is saved.

```cisco
copy running-config startup-config
```

The running configuration represents the currently active device configuration.

The startup configuration preserves the saved configuration used during normal device startup.

Saving should follow successful validation rather than preserving an unverified or faulty configuration.

The final dual-stack infrastructure configurations and known-good Packet Tracer baseline were documented as saved during Step 42 of the infrastructure build.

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

- Layer 3 switching and inter-VLAN routing.
- Switch Virtual Interface configuration.
- IPv4 and IPv6 interface configuration.
- Routed transit network implementation.
- IPv4 subnetting and subnet-mask analysis.
- Static and default routing.
- Single-area OSPFv2 routing.
- OSPF adjacency troubleshooting.
- OSPF passive-interface diagnosis.
- OSPF interface-cost and path-preference analysis.
- OSPF neighbor-state and reconvergence verification.
- Administrative distance and routing metric interpretation.
- IPv6 floating static routing.
- Bidirectional routing and return-path troubleshooting.
- Interface-qualified IPv6 static routing.
- Centralized IPv4 DHCP configuration.
- DHCP lease and pool verification.
- Incorrect DHCP gateway diagnosis.
- DHCP and ACL dependency troubleshooting.
- DHCP relay configuration analysis.
- IPv4 NAT/PAT configuration.
- NAT classification ACL analysis.
- NAT interface-role troubleshooting.
- NAT translation table and statistics analysis.
- ISP interface addressing troubleshooting.
- Router-originated versus client-originated connectivity analysis.
- Layer 3 fault isolation.
- Multi-fault troubleshooting.
- Service-impact and configuration-deviation classification.
- ICMP and application-layer verification.
- Configuration validation and persistence.
- Known-good baseline preservation.

---

## Scope and Safety

All implementation and troubleshooting activities were performed within a simulated Cisco Packet Tracer environment.

The configurations are organized as technical references rather than complete device configurations or production deployment procedures.

Historical configuration examples are identified separately from the final architecture.

Recorded verification results represent documented lab observations rather than newly executed commands.

The IPv6 return-path and DHCP/ACL troubleshooting occurred during the infrastructure build.

The OSPFv2, DHCP, NAT/PAT, and ISP addressing examples summarize findings from existing guided troubleshooting tickets.

These examples are not counted as additional guided or independent troubleshooting tickets.

The Cisco environment includes six completed guided troubleshooting tickets and six planned independent troubleshooting tickets.

Detailed network security policies, controlled redundancy verification, and complete guided troubleshooting ticket documentation are maintained separately.

Complete sanitized device configurations and deployment instructions remain planned as a future enhancement using the preserved Packet Tracer baseline.

The documented activities represent controlled homelab experience rather than production infrastructure or professional employment experience.

---

## Related Documentation

- [Cisco Routing & Switching Overview](../README.md)
- [Cisco Network Architecture & Topology](../documentation/network-architecture.md)
- [VLAN & Switching Configurations](vlan-and-switching.md)
- [Network Security](network-security.md)
- [Redundancy and Baseline Verification](../documentation/redundancy-and-baseline-verification.md)
- [Guided Troubleshooting Ticket — INC-002](../guided-incidents/INC-002.md)
- [Guided Troubleshooting Ticket — INC-005](../guided-incidents/INC-005.md)
- [Guided Troubleshooting Ticket — INC-006](../guided-incidents/INC-006.md)
- [Main Project Overview](../../README.md)
