# Cisco Packet Tracer — Network Topology

## Project Overview

A simulated small-to-medium-sized business (SMB) network built and configured using Cisco Packet Tracer, representing the type of client infrastructure a Managed Service Provider (MSP) might deploy, maintain, secure, and troubleshoot.

The project focuses on network segmentation, routing and switching, redundancy, network services, security, and structured troubleshooting.

## Network Topology

![Cisco Packet Tracer Network Topology](./packet-tracer-topology.png)

The topology incorporates a hierarchical switching architecture, redundant network links, segmented internal networks, guest wireless connectivity, and simulated external application access.

## Network Architecture

### Infrastructure Devices

- **CORE-SW1:** Cisco multilayer switch responsible for inter-VLAN routing, Layer 3 connectivity, and network access policies.
- **ACCESS-SW1:** Cisco access-layer switch providing endpoint connectivity, VLAN segmentation, and redundant uplinks.
- **EDGE-R1:** Edge router responsible for external network connectivity, routing, and NAT/PAT.
- **ISP-R1:** Router simulating Internet Service Provider connectivity.

### Endpoints and Network Resources

- User workstation
- Management workstation
- Internal server
- Network printer
- Guest wireless access point
- Guest laptop
- External application server

## Technologies Implemented

### Switching and Network Segmentation

- Virtual Local Area Networks (VLANs 10, 20, 30, and 40)
- Native VLAN 999
- IEEE 802.1Q trunking
- Inter-VLAN routing
- Switch Virtual Interfaces (SVIs)

### Routing and Network Connectivity

- Open Shortest Path First version 2 (OSPFv2)
- Single-area dynamic IPv4 routing
- Static and floating static routes
- Dual-stack IPv4 and IPv6 addressing
- Internal and external network connectivity

### Network Redundancy

- Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+)
- Link Aggregation Control Protocol (LACP)
- EtherChannel
- Redundant switch uplinks
- Redundant routed links
- Routing failover and recovery

### Network Services

- Dynamic Host Configuration Protocol (DHCP)
- Network Address Translation (NAT)
- Port Address Translation (PAT)

### Network Security

- IPv4 and IPv6 Access Control Lists (ACLs)
- Switch port security
- Secure Shell (SSH) management access
- Restricted administrative access
- Guest network isolation and access restrictions

## Network Design Objectives

- Separate users, management devices, internal services, and guest devices into logical network segments.
- Enable controlled communication between VLANs and external network resources.
- Improve network availability through link redundancy and routing failover.
- Reduce Layer 2 loop risks through spanning tree.
- Enforce network access restrictions through ACLs and switch port security.
- Restrict administrative access to authorized management devices.
- Establish a known-good network baseline for troubleshooting and verification.

## Troubleshooting and Validation

After establishing a functional network baseline, six guided troubleshooting tickets were completed within the simulated environment.

The troubleshooting methodology included:

1. Verifying client IP addressing and default gateways.
2. Reproducing reported connectivity issues.
3. Isolating faults by network layer, protocol, and traffic path.
4. Inspecting routing, switching, and security configurations.
5. Identifying root causes and implementing corrective actions.
6. Retesting connectivity, network services, and redundancy.
7. Documenting findings, resolutions, and supporting evidence.

The troubleshooting exercises reinforced the importance of verifying both service restoration and the underlying network configuration before considering an issue resolved.

## Skills and Knowledge Gained

This project strengthened my practical understanding of:

- Cisco IOS configuration and diagnostic commands.
- Business network architecture and end-to-end traffic flow.
- Layer 2 and Layer 3 network troubleshooting.
- IPv4 and IPv6 routing and connectivity.
- VLAN segmentation and inter-VLAN communication.
- Link aggregation, redundancy, and routing failover.
- Network security policies and access restrictions.
- Structured incident troubleshooting and root cause analysis.
- Technical documentation and post-resolution verification.

## Related Documentation

- [Cisco Routing and Switching Overview](../README.md)
- [Network Architecture](../documentation/network-architecture.md)
- [Redundancy and Baseline Verification](../documentation/redundancy-and-baseline-verification.md)
- [VLAN and Switching Configurations](../configurations/vlan-and-switching.md)
- [Routing and Network Services](../configurations/routing-and-network-services.md)
- [Network Security Configurations](../configurations/network-security.md)
- [Guided Troubleshooting Tickets](../guided-incidents/)

## Lab Environment

- Cisco Packet Tracer
- Cisco IOS
- Simulated SMB network infrastructure

All configurations, testing, and troubleshooting activities were performed within a controlled homelab environment rather than a production network.
