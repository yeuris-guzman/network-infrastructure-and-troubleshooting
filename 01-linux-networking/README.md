
# Linux Networking & Services

## Overview

This project documents the deployment, configuration, security hardening, and verification of a dual-stack Linux network environment using two Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The environment provides the infrastructure for network services, remote administration, network security configuration, connectivity diagnostics, and packet-level troubleshooting.

The project emphasizes persistent network configuration, secure remote access, service availability, systematic diagnostics, and evidence-based configuration verification.

This infrastructure serves as the foundation for the separate Linux and Wireshark troubleshooting component of the broader Network Infrastructure & Troubleshooting homelab.

## Project Objectives

- Deploy and configure interconnected Ubuntu Server virtual machines.
- Establish and verify IPv4 and IPv6 network connectivity.
- Implement persistent network configurations using Netplan.
- Configure and verify routing, gateway, and DNS functionality.
- Deploy and secure network services.
- Implement SSH public-key authentication and remote administration.
- Configure and troubleshoot host-based firewall rules.
- Diagnose network interface, routing, DNS, MTU, and service connectivity issues.
- Validate configuration changes through system diagnostics and connectivity testing.
- Establish a controlled environment for subsequent packet analysis and incident troubleshooting.

## Lab Environment

### Virtual Infrastructure

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | Oracle VirtualBox |
| Virtual Machines | Ubuntu-Server01 and Ubuntu-Server02 |
| External Connectivity | VirtualBox NAT |
| Private Lab Connectivity | VirtualBox Host-Only Networking |
| Network Protocols | IPv4 and IPv6 |
| Persistent Network Configuration | Netplan |
| Remote Administration | OpenSSH |
| Web Service | Nginx |
| Host-Based Firewall Management | UFW and iptables |

### Private Lab Network

| System | Private IPv4 Address | Primary Role |
|---|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` | Client, administrative, and diagnostic endpoint |
| Ubuntu-Server02 | `192.168.50.20/24` | Network service and troubleshooting endpoint |

The host-only network provides private communication between the virtual machines and the host system.

The NAT interfaces provide applicable external connectivity through VirtualBox.

The virtual machines support IPv4 and IPv6 configuration, network service deployment, and controlled connectivity testing.

The listed system roles describe their typical functions within the lab. Individual systems may perform different client, server, and diagnostic roles depending on the exercise.

Detailed interface assignments, IPv6 addressing, and network configurations are maintained in the Network Architecture and Persistent Netplan Configuration documents.

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux network infrastructure and service administration |
| Oracle VirtualBox | Virtual machine deployment and virtual network configuration |
| Netplan | Persistent network interface and addressing configuration |
| OpenSSH | Secure remote administration and public-key authentication |
| Nginx | HTTP web service deployment and application-layer verification |
| UFW | Host-based firewall configuration and management |
| iptables | IPv4 packet filtering and firewall rule analysis |
| systemd | Service and socket management |
| systemd-resolved | DNS resolver configuration and troubleshooting |
| Wireshark | Network packet interpretation and protocol analysis |
| tcpdump | Command-line network traffic capture |
| Linux Networking Utilities | Interface, routing, socket, and neighbor discovery diagnostics |

## Technical Skills Demonstrated

### Network Configuration

- Dual-stack IPv4/IPv6 addressing
- Static and dynamic IP addressing
- Network interface configuration
- Subnet and gateway configuration
- Persistent network configuration using Netplan
- Routing table interpretation
- Default route configuration and troubleshooting
- DNS diagnostics and local hostname resolution
- ARP and IPv6 neighbor discovery
- MTU configuration and connectivity diagnostics
- Runtime and persistent configuration validation

### Network Services and Remote Administration

- OpenSSH server configuration
- Ed25519 SSH public-key authentication
- Custom SSH listening port configuration
- OpenSSH security hardening
- SSH configuration precedence troubleshooting
- SSH service and socket activation diagnostics
- Secure remote administration
- Nginx web server deployment
- IPv4 and IPv6 HTTP connectivity testing
- Network socket and service listener analysis
- Secure file transfer and synchronization

### Network and System Security

- Host-based firewall configuration using UFW
- IPv4 packet filtering and firewall rule analysis using iptables
- Network service exposure analysis
- SSH authentication security
- Network access restrictions
- Least privilege considerations
- System security hardening and patch management
- Security configuration validation

### Diagnostics and Troubleshooting

- Network interface and IP address verification
- Routing and gateway diagnostics
- DNS resolver troubleshooting
- Network neighbor information analysis
- TCP service connectivity testing
- Service, process, and log analysis
- SSH authentication troubleshooting
- HTTP service troubleshooting
- Firewall rule inspection
- MTU-related connectivity diagnostics
- Packet capture collection and interpretation
- Configuration validation and post-change verification

## Network Infrastructure Configuration

The Linux environment uses separate virtual network interfaces for private lab communication and applicable external connectivity.

Infrastructure configuration activities include:

- VirtualBox network adapter configuration.
- IPv4 and IPv6 address assignment.
- Persistent interface configuration using Netplan.
- Routing and default gateway configuration.
- DNS resolver configuration.
- Network interface state verification.
- MTU configuration and connectivity testing.
- Local and external connectivity verification where applicable.

Persistent network configurations are distinguished from temporary runtime changes.

A successful runtime configuration change does not necessarily persist after a system restart or network configuration reload.

The detailed network architecture and persistent configuration files are documented separately.

## Network Services & Security

### OpenSSH

OpenSSH provides secure remote administration within the Linux lab environment.

Configuration and troubleshooting activities include:

- SSH server deployment and configuration.
- Ed25519 public-key authentication.
- Custom SSH listening port configuration using TCP port 2222.
- SSH authentication security hardening.
- SSH configuration precedence analysis.
- SSH service and socket activation troubleshooting.
- Listening socket verification.
- Authentication log analysis.
- Remote session connectivity verification.

SSH configuration changes are evaluated using applicable service information, effective configuration, listening sockets, authentication logs, and remote connectivity tests.

SSH service and socket activation settings must be considered together when determining how the SSH listener is established.

A successful TCP connection to an SSH port does not independently establish successful authentication.

Changing the default SSH port does not replace strong authentication, appropriate access restrictions, or security maintenance.

The configured SSH listening port may vary between individual troubleshooting exercises.

### Nginx

Nginx provides an HTTP service for application-layer connectivity testing and troubleshooting.

Configuration and verification activities include:

- Web server deployment.
- Service configuration and status verification.
- HTTP listening socket verification.
- Web content availability testing.
- IPv4 and IPv6 HTTP connectivity testing.
- Web server log analysis.
- Application-layer response interpretation.
- File and directory permission troubleshooting.

HTTP responses are evaluated alongside service status, listening sockets, firewall configuration, and relevant application logs.

Successful IP connectivity does not independently establish that an HTTP service is available or functioning correctly.

The HTTP service is used within the controlled lab environment for network service verification and troubleshooting.

### Host-Based Firewall

The Linux environment uses UFW and iptables for host-based firewall configuration and packet filtering analysis.

Activities include:

- Firewall status and rule inspection.
- Network service access configuration.
- Controlled firewall rule modifications.
- Network connectivity and service exposure testing.
- Troubleshooting of traffic filtering behavior.
- Verification of applicable access restrictions.

UFW provides a firewall management interface, while iptables provides tools for configuring and inspecting IPv4 packet filtering rules.

These tools interact with the Linux packet filtering infrastructure and are not inherently independent firewall layers.

The underlying packet filtering implementation may vary according to the installed firewall backend and operating system configuration.

Firewall behavior is evaluated in conjunction with routing information, service listener status, connectivity tests, and packet-level evidence where applicable.

## Diagnostic Commands and Utilities

Representative commands relevant to the configured Linux environment include:

| Command or Utility | Purpose |
|---|---|
| `ip addr` | Inspect IPv4 and IPv6 interface addressing |
| `ip link` | Inspect and manage network interface state and MTU |
| `ip route` | Inspect IPv4 routing information |
| `ip -6 route` | Inspect IPv6 routing information |
| `ip route get` | Determine the selected IPv4 routing path for a destination |
| `ip neigh` | Inspect ARP and IPv6 neighbor information |
| `netplan` | Generate, validate, and apply network configuration as applicable |
| `resolvectl` | Inspect and troubleshoot DNS resolver configuration |
| `ping` | Test ICMP-based reachability |
| `ss` | Inspect network sockets and listening services |
| `nc` | Test TCP service connectivity |
| `curl` | Test HTTP service and application responses |
| `ssh` | Establish secure remote sessions |
| `sshd -t` | Validate SSH server configuration syntax and host key sanity |
| `sshd -T` | Display effective SSH server configuration |
| `scp` | Transfer files securely over SSH |
| `rsync` | Synchronize files locally or remotely, including through SSH |
| `systemctl` | Inspect and manage systemd services and sockets |
| `journalctl` | Examine system and service logs |
| `ps` | Inspect running processes |
| `ufw` | Inspect and manage host-based firewall rules |
| `iptables` | Inspect and manage IPv4 packet filtering rules |
| `tcpdump` | Capture and inspect network traffic |
| `ls` | Inspect files and permissions |
| `namei` | Examine pathname components and directory permissions |

The table summarizes relevant diagnostic utilities and representative commands rather than establishing that every listed command was executed during each configuration activity.

Detailed command syntax, practical examples, and configuration procedures are maintained in the Linux Networking Command Reference and associated technical documentation.

## Configuration and Verification Methodology

The infrastructure configuration and troubleshooting activities follow a structured approach.

1. Identify the configuration objective or observed connectivity issue.
2. Verify the current network interface and addressing information.
3. Examine relevant routing, gateway, and DNS configuration.
4. Inspect applicable service configuration and listening sockets.
5. Review authentication requirements and firewall rules.
6. Identify the required configuration change or corrective action.
7. Validate configuration syntax where applicable.
8. Apply the configuration change.
9. Verify the resulting interface, route, service, or firewall state.
10. Perform appropriate connectivity and application-layer tests.
11. Review relevant system logs or packet captures where necessary.
12. Document the configuration, verification results, and applicable limitations.

The specific verification procedure depends on the configuration being implemented or the issue being investigated.

The methodology emphasizes confirming expected functionality rather than assuming that successful command execution establishes operational success.

## Documentation

| Document | Description |
|---|---|
| [Network Architecture](documentation/network-architecture.md) | Virtual network topology, interface assignments, IPv4/IPv6 addressing, and infrastructure verification. |
| [Persistent Netplan Configuration](configurations/netplan.md) | Dual-stack YAML configurations, configuration maintenance, and connectivity verification. |
| [Network Services & Security](documentation/network-services-and-security.md) | OpenSSH hardening, Nginx deployment, firewall configuration, authentication security, and service diagnostics. |
| [Linux Networking Command Reference](documentation/command-reference.md) | Linux commands, diagnostic techniques, and practical networking examples organized by technical function. |

These documents provide detailed technical information supporting the infrastructure configuration and verification activities summarized in this README.

## Relationship to Linux and Wireshark Troubleshooting

The completed Linux infrastructure provides the operational foundation for the separate Linux and Wireshark troubleshooting component.

| Activity | Status |
|---|---|
| Foundational packet analysis exercises | 7 completed |
| Guided Linux and Wireshark troubleshooting tickets | 6 completed |
| Independent Linux and Wireshark troubleshooting tickets | 6 planned |
| Supporting packet captures | 17 existing captures |
| Supporting evidence publication | Pending final review |

The troubleshooting component expands upon the infrastructure configuration through controlled fault conditions, packet analysis, root cause identification, corrective actions, and remediation verification.

The seven foundational packet analysis exercises are documented separately from the troubleshooting tickets.

Detailed incident documentation and packet analysis are maintained in the separate troubleshooting section.

See [Linux and Wireshark Troubleshooting](../03-linux-and-wireshark-troubleshooting/README.md) for the corresponding exercises and incident documentation.

## Evidence and Configuration Validation

Infrastructure configuration and verification are supported by applicable technical documentation, configuration examples, diagnostic command output, screenshots, and network connectivity tests.

The documentation distinguishes between:

- Persistent network configuration and temporary runtime changes.
- Configured network services and verified service availability.
- Network-layer connectivity and application-layer functionality.
- Successful TCP connectivity and successful authentication.
- Firewall configuration and observed traffic filtering behavior.
- Directly observed evidence and technical interpretation.

Supporting evidence remains subject to the broader homelab's final technical accuracy and security review before publication.

## Professional Relevance

This infrastructure project demonstrates practical skills relevant to:

- Network Operations Center (NOC) Technician or Analyst
- Linux Support Engineer
- Technical Support Engineer
- Network Support Technician
- IT Infrastructure Support
- Junior System Administrator

The project emphasizes Linux networking, remote administration, network service configuration, connectivity diagnostics, security configuration, and systematic verification.

## Project Status

| Component | Status |
|---|---|
| Linux infrastructure deployment | Completed |
| Virtual network configuration | Completed |
| Dual-stack IPv4/IPv6 configuration and connectivity testing | Completed |
| Persistent Netplan configuration | Completed |
| Network services configuration | Completed |
| SSH configuration and authentication security | Completed |
| Host-based firewall configuration | Completed |
| Infrastructure configuration verification | Completed |
| Technical documentation | Published to repository |
| Final technical documentation review | Pending |
| Supporting evidence publication | Pending final review |

The Linux infrastructure configuration phase is complete.

The independent troubleshooting phase and final supporting evidence publication remain pending within the broader homelab.

## Project Scope and Limitations

This project documents a controlled Linux homelab using operational Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The environment supports practical network configuration, service administration, security configuration, diagnostics, and connectivity verification.

The Linux virtual machines and Cisco Packet Tracer infrastructure operate as independent lab environments.

The project does not represent administration of production enterprise infrastructure.

Successful configuration and connectivity verification establish the observed functionality of the tested infrastructure and services rather than comprehensive validation of system security, performance, or reliability.

Completion of this infrastructure section does not indicate completion of all troubleshooting activities within the broader project.

---

## Project Navigation

- [Main Project Overview](../README.md)
- [Cisco Routing and Switching](../02-cisco-routing-and-switching/README.md)
- [Linux and Wireshark Troubleshooting](../03-linux-and-wireshark-troubleshooting/README.md)
