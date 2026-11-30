
# Cisco Routing & Switching

## Overview

This project documents the design, deployment, configuration, security hardening, and troubleshooting of a simulated enterprise network built using Cisco Packet Tracer.

The environment includes multilayer and access switches, routers, internal and external servers, wired workstations, a network printer, and wireless guest infrastructure.

The network provides dual-stack IPv4/IPv6 connectivity, VLAN segmentation, inter-VLAN routing, dynamic and static routing, network access controls, and redundant network paths.

The project combines infrastructure implementation with structured, NOC-style incident troubleshooting.

## Technologies & Tools

- Cisco Packet Tracer
- Cisco IOS
- IPv4 and IPv6
- VLANs and IEEE 802.1Q trunking
- Switch Virtual Interfaces (SVIs)
- OSPFv2
- Static and floating static routing
- Rapid PVST+
- LACP EtherChannel
- DHCP
- IPv4 NAT/PAT
- Access Control Lists (ACLs)
- Cisco Port Security
- SSH
- Cisco Discovery Protocol (CDP)
- WPA2-AES wireless security

## Network Segmentation

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | MANAGEMENT | Administrative access and network management |
| 20 | USERS | Employee workstation connectivity |
| 30 | SERVERS | Internal servers and shared network resources |
| 40 | GUEST | Restricted guest network access |
| 999 | PARKING | Native VLAN and unused-port isolation |

## Technical Skills Demonstrated

### Switching

- VLAN creation and access-port assignment
- IEEE 802.1Q trunk configuration
- Native VLAN configuration and mismatch troubleshooting
- Restricted trunk allowed-VLAN lists
- Rapid PVST+ configuration and verification
- LACP EtherChannel configuration and troubleshooting
- Redundant switching uplink verification
- MAC address table and CDP analysis

### Routing and Network Services

- Dual-stack IPv4/IPv6 addressing
- Layer 3 switching and inter-VLAN routing
- Single-area OSPFv2 dynamic IPv4 routing
- Static IPv4 and IPv6 routing
- Floating static routes and routed-link failover verification
- IPv4 DHCP configuration for Users and Guest VLANs
- DHCP lease verification and troubleshooting
- IPv4 NAT/PAT configuration and translation verification
- Internal and simulated external network connectivity

### Network Security

- IPv4 and IPv6 access control policies
- Guest network isolation from internal networks
- WPA2-AES guest wireless connectivity
- SSH-based network device administration
- Management access restrictions
- Cisco Port Security with sticky MAC learning
- Port security violation testing and interface recovery
- Unused switch-port hardening
- Security policy verification following configuration changes

### Network Troubleshooting

- Structured incident investigation
- Layer 2 and Layer 3 fault isolation
- IPv4 and IPv6 connectivity comparison
- Routing table and interface analysis
- DHCP and NAT/PAT diagnostics
- ACL configuration and rule analysis
- EtherChannel and trunk consistency verification
- Root cause identification
- Corrective configuration changes
- Post-remediation connectivity and security verification
- NOC escalation and change-control considerations

## Project Status

| Component | Status |
| --- | --- |
| Enterprise network topology | Completed |
| Dual-stack IPv4/IPv6 infrastructure | Completed |
| Switching and routing configuration | Completed |
| Network services configuration | Completed |
| Network security configuration | Completed |
| Layer 2 uplink redundancy verification | Completed |
| Layer 3 routed-link failover verification | Completed |
| Dual-stack known-good baseline | Completed |
| Guided troubleshooting incidents | 6 of 6 completed |
| Independent troubleshooting incidents | 0 of 6 completed |
| GitHub technical documentation | In progress |

## Troubleshooting Portfolio

The troubleshooting portfolio consists of two tracks:

### Guided Incidents

Six completed troubleshooting scenarios involving simulated network faults, structured investigation, corrective actions, and post-remediation verification.

### Independent Incidents

Six planned troubleshooting tickets designed to evaluate independent diagnostic and problem-solving skills.

Incident documentation includes:

- Reported symptoms
- Investigation steps
- Technical evidence
- Root cause
- Corrective actions
- Post-remediation verification
- Escalation considerations

All incidents are performed in a simulated lab environment rather than a production enterprise network.

## Project Scope

The Cisco Packet Tracer environment operates independently of the Ubuntu Linux virtual machines documented elsewhere in this repository.

Layer 2 redundancy testing focuses on LACP EtherChannel switching uplinks, while Layer 3 redundancy testing focuses on primary and backup routed network paths.

These redundancy mechanisms provide link-level resilience rather than full device-level high availability.

The completed dual-stack network build serves as the verified known-good baseline for subsequent troubleshooting exercises.

Completion of the infrastructure build and guided incidents does not indicate completion of the independent troubleshooting track.

---

[Return to Main Project Overview](../README.md)
