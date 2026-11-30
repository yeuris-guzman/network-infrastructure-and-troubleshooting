
# Linux Networking & Services

## Overview

This project documents the deployment, configuration, security hardening, and verification of a dual-stack Linux network environment using two Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The environment provides the infrastructure for network services, remote administration, security configuration, and packet-level troubleshooting.

## Technologies & Tools

- Ubuntu Server
- Oracle VirtualBox
- Netplan
- OpenSSH
- Nginx
- UFW and iptables
- Wireshark and tcpdump

## Technical Skills Demonstrated

- Dual-stack IPv4/IPv6 addressing
- Network interface and routing configuration
- Persistent network configuration using Netplan
- DNS diagnostics and local hostname resolution
- Ed25519 SSH public-key authentication
- OpenSSH security hardening and configuration precedence troubleshooting
- Web server deployment and application-layer verification
- Host-based firewall configuration and troubleshooting
- MTU diagnostics and connectivity verification
- Service, process, and log analysis
- Secure file transfer and synchronization
- System security hardening and patch management
- Configuration validation and post-change verification

## Documentation

| Document | Description |
| --- | --- |
| [Network Architecture](documentation/network-architecture.md) | Virtual network topology, interface assignments, IPv4/IPv6 addressing, and infrastructure verification. |
| [Persistent Netplan Configuration](configurations/netplan.md) | Dual-stack YAML configurations, configuration maintenance, and connectivity verification. |
| [Network Services & Security](documentation/network-services-and-security.md) | OpenSSH hardening, Nginx deployment, firewall configuration, authentication security, and service diagnostics. |
| [Linux Networking Command Reference](documentation/command-reference.md) | Linux commands, diagnostic techniques, and practical networking examples organized by technical function. |

## Project Status

| Component | Status |
| --- | --- |
| Linux infrastructure deployment | Completed |
| Dual-stack IPv4/IPv6 connectivity | Completed |
| Network services configuration | Completed |
| Security configuration | Completed |
| Technical documentation published to repository | Completed |

## Project Scope

The completed Linux infrastructure provides the foundation for the separate Linux and Wireshark troubleshooting section of this repository.

The Linux virtual machines and Cisco Packet Tracer infrastructure operate as independent lab environments.

Completion of this infrastructure section does not indicate completion of all troubleshooting activities within the broader project.

---

[Return to Main Project Overview](../README.md)
