# Linux Networking & Services

## Overview

This project documents the deployment, configuration, security hardening, and verification of a dual-stack Linux network environment using two Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The environment provides the infrastructure for network services, remote administration, network security configuration, connectivity diagnostics, and packet-level troubleshooting.

The project emphasizes persistent network configuration, secure remote access, service availability, systematic diagnostics, and evidence-based configuration verification.

This infrastructure serves as the foundation for the separate Linux and Wireshark troubleshooting component of the broader Network Infrastructure & Troubleshooting homelab.

---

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
- Establish a controlled environment for packet analysis and structured troubleshooting.

---

## Lab Environment

### Virtual Infrastructure

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | Oracle VirtualBox |
| Virtual Machines | Ubuntu-Server01 and Ubuntu-Server02 |
| External Connectivity | VirtualBox NAT |
| Private Lab Connectivity | VirtualBox Internal Network |
| Internal Network Name | labnet |
| Network Protocols | IPv4 and IPv6 |
| Persistent Network Configuration | Netplan |
| Remote Administration | OpenSSH |
| Web Service | Nginx |
| Host-Based Firewall Management | UFW and iptables |

### Network Interface Configuration

Both Ubuntu Server virtual machines use separate interfaces for external connectivity and private server-to-server communication.

| Interface | Network Type | Purpose |
|---|---|---|
| enp0s3 | VirtualBox NAT | External connectivity |
| enp0s8 | VirtualBox Internal Network | Private lab communication |

The NAT interfaces obtain IPv4 configuration through DHCP.

The internal interfaces use persistent static IPv4 and IPv6 addressing configured through Netplan.

### Private Lab Network

| System | Private IPv4 | Private IPv6 |
|---|---|---|
| Ubuntu-Server01 | `192.168.50.10/24` | `fd00:50::10/64` |
| Ubuntu-Server02 | `192.168.50.20/24` | `fd00:50::20/64` |

| Network Parameter | Configuration |
|---|---|
| Private IPv4 Subnet | `192.168.50.0/24` |
| Private IPv6 Prefix | `fd00:50::/64` |
| IPv6 Address Type | Unique Local Address (ULA) |
| Internal Network | labnet |
| NAT Gateway | `10.0.2.2` |

The VirtualBox Internal Network provides private communication between the two virtual machines.

The NAT interfaces provide applicable external connectivity through VirtualBox.

Neither internal interface requires a default gateway to communicate with the other server across its directly connected IPv4 or IPv6 network.

The private IPv6 addresses are Unique Local Addresses and are not publicly routed Internet addresses.

### System Roles

| System | Typical Role |
|---|---|
| Ubuntu-Server01 | Client, administrative, and diagnostic endpoint |
| Ubuntu-Server02 | Network service and troubleshooting endpoint |

These roles describe the typical functions of each system. Both servers can perform different client, server, and diagnostic roles depending on the exercise.

Detailed interface assignments, addressing, and network configurations are maintained in the Network Architecture and Persistent Netplan Configuration documents.

---

## Technologies & Tools

| Technology or Tool | Application |
|---|---|
| Ubuntu Server | Linux infrastructure and service administration |
| Oracle VirtualBox | Virtual machine deployment and networking |
| Netplan | Persistent network configuration |
| OpenSSH | Secure remote administration |
| Nginx | HTTP web service deployment |
| UFW | Host-based firewall management |
| iptables | IPv4 packet filtering and rule analysis |
| systemd | Service and socket management |
| systemd-resolved | DNS resolver management and diagnostics |
| Wireshark | Packet inspection and protocol analysis |
| tcpdump | Command-line packet capture |
| iproute2 | Interface, routing, socket, and neighbor diagnostics |
| SCP | Secure file transfer |
| rsync | File synchronization |

---

## Technical Skills Demonstrated

### Network Configuration

- Dual-stack IPv4/IPv6 addressing.
- Static and dynamic IP addressing.
- Network interface configuration.
- Subnet and gateway configuration.
- Persistent network configuration using Netplan.
- Routing table interpretation.
- Default route configuration and troubleshooting.
- Destination-specific route inspection.
- DNS diagnostics and local hostname resolution.
- ARP and IPv6 Neighbor Discovery.
- MTU configuration and connectivity diagnostics.
- Runtime and persistent configuration validation.

### Network Services and Remote Administration

- OpenSSH server configuration.
- Ed25519 SSH public-key authentication.
- Custom SSH listening port configuration.
- OpenSSH security hardening.
- SSH configuration precedence troubleshooting.
- SSH service and socket activation diagnostics.
- Secure remote administration.
- Nginx web server deployment.
- IPv4 and IPv6 HTTP connectivity testing.
- Network socket and service listener analysis.
- Secure file transfer using SCP.
- File synchronization using rsync.

### Network and System Security

- Host-based firewall configuration using UFW.
- IPv4 packet filtering and firewall rule analysis using iptables.
- Network service exposure analysis.
- SSH authentication security.
- Network access restrictions.
- Least privilege considerations.
- System security hardening and patch management.
- Security configuration validation.

### Diagnostics and Troubleshooting

- Network interface and IP address verification.
- Routing and gateway diagnostics.
- DNS resolver troubleshooting.
- Network neighbor information analysis.
- TCP service connectivity testing.
- Service, process, and log analysis.
- SSH authentication troubleshooting.
- HTTP service troubleshooting.
- Firewall rule inspection.
- MTU-related connectivity diagnostics.
- Packet capture collection and interpretation.
- Configuration validation and post-change verification.
- Structured root cause analysis.

---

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

### Persistent Netplan Configuration

Netplan provides persistent network interface and addressing configuration through YAML configuration files.

The verified configuration includes:

| System | Configuration File | Purpose |
|---|---|---|
| Server01 | `01-netcfg.yaml` | NAT interface configuration |
| Server01 | `50-hostonly.yaml` | Static internal addressing |
| Server02 | `01-netcfg.yaml` | NAT interface configuration |
| Server02 | `50-labnet.yaml` | Static internal addressing |

The historical filename `50-hostonly.yaml` is retained in the documentation because it reflects the actual configuration filename.

The associated VirtualBox private adapter operates in Internal Network mode, not Host-Only Networking mode.

### Netplan Configuration Maintenance

A redundant Server01 Netplan configuration file was identified during configuration verification.

The effective merged configuration was inspected before the redundant file was disabled.

The original file was preserved as:

`60-hostonly.yaml.disabled`

The configuration maintenance process included:

- Inspection of the effective merged Netplan configuration.
- Identification of redundant interface definitions.
- Preservation of the original redundant configuration.
- Netplan configuration generation and validation.
- Configuration verification using `netplan try`.
- IPv4 and IPv6 connectivity testing.
- HTTP connectivity verification.

The Netplan YAML file permissions were restricted to mode 600.

Post-change verification confirmed continued private IPv4 and IPv6 connectivity and successful HTTP communication with Server02.

Detailed configuration files and commands are maintained in the associated Netplan documentation.

### Verified Connectivity

| Verification Activity | Result |
|---|---|
| Private IPv4 communication | Successful |
| Private IPv6 communication | Successful |
| Bidirectional IPv4 ICMP | Verified |
| Bidirectional IPv6 ICMP | Verified |
| IPv4 HTTP connectivity | Verified |
| IPv6 HTTP connectivity | Verified |
| Persistent Netplan configuration | Verified |

These results establish the observed functionality of the tested private network and services.

They do not independently establish public IPv6 Internet connectivity or the availability of every network service.

---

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

### SSH Configuration and Verification Scope

| Configuration or Activity | Status |
|---|---|
| Ed25519 public-key authentication | Completed |
| Custom TCP port 2222 configuration | Completed historical exercise |
| SSH service and socket diagnostics | Completed |
| IPv4 SSH on TCP port 22 | Verified baseline |
| IPv6 SSH connectivity | Not established |

The custom SSH port configuration represents a completed configuration and troubleshooting exercise rather than a permanent listening-port configuration across every lab activity.

A successful TCP connection to an SSH port does not independently establish successful authentication.

Changing the default SSH port does not replace strong authentication, appropriate access restrictions, or security maintenance.

### Secure File Transfer and Synchronization

The Linux environment supports secure server-to-server file transfer and synchronization using SSH-based authentication.

Relevant activities include:

- Secure file transfer using SCP.
- File synchronization using rsync.
- SSH public-key authentication.
- File and directory permission considerations.
- Verification of transferred files.

SCP provides secure file transfer over SSH.

rsync supports efficient file synchronization and can use SSH for remote communication.

### Nginx

Nginx provides an HTTP service for application-layer connectivity testing and troubleshooting.

Configuration and verification activities include:

- Web server deployment.
- Service configuration and verification.
- HTTP listening socket verification.
- Web content availability testing.
- IPv4 and IPv6 HTTP connectivity testing.
- Web server log analysis.
- Application-layer response interpretation.
- File and directory permission troubleshooting.

HTTP responses are evaluated alongside service status, listening sockets, firewall configuration, and relevant application logs.

Successful IP connectivity does not independently establish that an HTTP service is available or functioning correctly.

### HTTP Verification

| Verification Activity | Result |
|---|---|
| Nginx deployment | Completed |
| HTTP service availability | Verified |
| IPv4 HTTP connectivity | Verified |
| IPv6 HTTP connectivity | Verified |
| HTTP 200 OK response | Verified |
| HTTP permissions troubleshooting | Completed |

The HTTP service is used within the controlled lab environment for network service verification and troubleshooting.

The associated HTTP 403 Forbidden troubleshooting ticket is documented separately within the guided Linux and Wireshark troubleshooting section.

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

### Verified Server02 Firewall Rules

The documented Server02 baseline included an active UFW firewall with the following observed access permissions:

| Service | Address Family | Allowed Source |
|---|---|---|
| SSH — TCP 22 | IPv4 | `192.168.50.10` |
| HTTP — TCP 80 | IPv4 | `192.168.50.10` |
| HTTP — TCP 80 | IPv6 | Anywhere (v6) |

The IPv6 HTTP rule is broader than the source-restricted IPv4 HTTP rule.

Successful IPv6 HTTP connectivity was verified, but equivalent source-specific IPv6 firewall restrictions were not established.

Additional IPv6 firewall tightening would require a separate configuration change and verification.

The table summarizes the relevant observed service permissions rather than a complete firewall ruleset.

Firewall behavior is evaluated in conjunction with routing information, service listener status, connectivity tests, and packet-level evidence where applicable.

---

## Diagnostic Commands and Utilities

Representative commands relevant to the configured Linux environment include:

| Command or Utility | Purpose |
|---|---|
| `ip addr` | Inspect IPv4 and IPv6 interface addressing |
| `ip link` | Inspect interface state and MTU |
| `ip route` | Inspect IPv4 routing information |
| `ip -6 route` | Inspect IPv6 routing information |
| `ip route get` | Determine the selected IPv4 routing path |
| `ip neigh` | Inspect ARP and IPv6 neighbor information |
| `netplan get` | Inspect the effective merged configuration |
| `netplan generate` | Generate backend network configuration |
| `netplan try` | Test network configuration with rollback support |
| `resolvectl` | Inspect and troubleshoot DNS configuration |
| `ping` | Test ICMP-based reachability |
| `ss` | Inspect sockets and listening services |
| `nc` | Test TCP service connectivity |
| `curl` | Test HTTP service and application responses |
| `ssh` | Establish secure remote sessions |
| `sshd -t` | Validate SSH configuration and host key sanity |
| `sshd -T` | Display effective SSH server configuration |
| `scp` | Transfer files securely over SSH |
| `rsync` | Synchronize files locally or remotely |
| `systemctl` | Inspect and manage services and sockets |
| `journalctl` | Examine system and service logs |
| `ps` | Inspect running processes |
| `ufw` | Inspect and manage host-based firewall rules |
| `iptables` | Inspect and manage IPv4 packet filtering rules |
| `tcpdump` | Capture and inspect network traffic |
| `ls` | Inspect files and permissions |
| `namei` | Examine pathname components and permissions |

The table summarizes relevant diagnostic utilities and representative commands rather than establishing that every listed command was executed during each configuration activity.

Detailed command syntax, practical examples, and configuration procedures are maintained in the Linux Networking Command Reference and associated technical documentation.

---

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

---

## Documentation

| Document | Description |
|---|---|
| [Network Architecture](documentation/network-architecture.md) | Virtual network topology, interface assignments, IPv4/IPv6 addressing, and infrastructure verification. |
| [Persistent Netplan Configuration](configurations/netplan.md) | Dual-stack YAML configurations, configuration maintenance, and connectivity verification. |
| [Network Services & Security](documentation/network-services-and-security.md) | OpenSSH hardening, Nginx deployment, firewall configuration, authentication security, and service diagnostics. |
| [Linux Networking Command Reference](documentation/command-reference.md) | Linux commands, diagnostic techniques, and practical networking examples organized by technical function. |

These documents provide detailed technical information supporting the infrastructure configuration and verification activities summarized in this README.

---

## Relationship to Linux and Wireshark Troubleshooting

The completed Linux infrastructure provides the operational foundation for the separate Linux and Wireshark troubleshooting component.

| Activity | Status |
|---|---|
| Foundational packet analysis exercises | 7 completed |
| Guided Linux and Wireshark troubleshooting tickets | 6 completed |
| Independent Linux and Wireshark troubleshooting tickets | 6 deferred |
| Original packet captures | 18 verified |
| Corrected source documentation review | Completed |
| Supporting evidence publication | Pending |

The troubleshooting component expands upon the infrastructure configuration through controlled fault conditions, packet analysis, root cause identification, corrective actions, and remediation verification.

The seven foundational packet analysis exercises are documented separately from the troubleshooting tickets.

### Foundational Packet Analysis Exercises

| Exercise | Technical Focus |
|---|---|
| FND-001 | Successful HTTP communication |
| FND-002 | ARP request and reply |
| FND-003 | ICMP Echo Request and Echo Reply |
| FND-004 | DNS A and AAAA records |
| FND-005 | SSH encrypted traffic |
| FND-006 | TCP timeout and retransmission |
| FND-007 | TCP reset and connection refusal |

### Guided Troubleshooting Tickets

| Ticket | Technical Focus |
|---|---|
| INC-001 | TCP service unreachable |
| INC-002 | DNS resolution failure |
| INC-003 | SSH public-key authentication failure |
| INC-004 | HTTP 403 Forbidden |
| INC-005 | Host reachability and ARP failure |
| INC-006 | Incorrect routing path and external connectivity failure |

All six guided tickets represent completed troubleshooting exercises within a controlled Linux homelab.

They are distinguished from the six deferred independent Linux and Wireshark troubleshooting tickets.

See [Linux and Wireshark Troubleshooting](../03-linux-and-wireshark-troubleshooting/README.md) for the corresponding exercises, troubleshooting tickets, and detailed packet analysis.

---

## Evidence and Configuration Validation

Infrastructure configuration and verification are supported by applicable technical documentation, configuration examples, diagnostic command output, screenshots, and network connectivity tests.

The documentation distinguishes between:

- Persistent network configuration and temporary runtime changes.
- Configured network services and verified service availability.
- Network-layer connectivity and application-layer functionality.
- Successful TCP connectivity and successful authentication.
- Firewall configuration and observed traffic filtering behavior.
- Directly observed evidence and technical interpretation.
- Original troubleshooting activities and subsequent evidence verification.
- Guided troubleshooting and independent troubleshooting.

### Verified Packet Capture Inventory

The Linux and Wireshark troubleshooting component is supported by 18 original packet capture files.

| Evidence Category | PCAP Files | Packet Records |
|---|---:|---:|
| Foundational exercises | 7 | 46 |
| Guided troubleshooting tickets | 11 | 608 |
| **Total** | **18** | **654** |

All 18 supplied original PCAPs were directly inspected during subsequent portfolio verification.

The original packet capture files were preserved without modification.

The corrected master archive contains byte-identical copies of the supplied original captures.

The packet counts describe the supplied evidence files rather than every packet generated during the original lab activities.

### Supporting Source Documentation

The infrastructure documentation is supported by the corrected versions of:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`
- `Lab_2_Wireshark_Foundation(1).docx`
- `Wireshark_Guided_Incident_Documentation_FINAL.docx`
- `Wireshark_Guided_Portfolio_Evidence_FINAL.docx`

The corrected source documentation and original packet captures are available within the corrected master archive.

Availability within the master archive does not independently establish that the files have been published to GitHub.

Technical evidence verification and public publication suitability are separate considerations.

Final evidence placement and publication verification remain pending.

---

## Professional Relevance

This infrastructure project demonstrates practical skills relevant to:

- Network Operations Center (NOC) Technician or Analyst.
- Linux Support Engineer.
- Technical Support Engineer.
- Network Support Technician.
- IT Infrastructure Support.
- Junior System Administrator.

### Network Operations

- Network connectivity verification.
- Routing and gateway diagnostics.
- Network service availability testing.
- Structured troubleshooting.
- Packet capture interpretation.
- Root cause analysis.
- Post-resolution verification.

### Linux and Infrastructure Support

- Linux server networking.
- Persistent network configuration.
- Remote system administration.
- Service and socket management.
- System and application log analysis.
- Secure file transfer.
- Configuration validation.

### Security and Technical Support

- SSH authentication security.
- Host-based firewall management.
- Network service exposure analysis.
- Access restriction verification.
- Evidence-based troubleshooting.
- Technical documentation.

The project emphasizes practical Linux networking, remote administration, network service configuration, connectivity diagnostics, security configuration, and systematic verification.

---

## Project Status

| Component | Status |
|---|---|
| Linux infrastructure deployment | Completed |
| Virtual network configuration | Completed |
| Dual-stack IPv4/IPv6 configuration | Completed |
| Persistent Netplan configuration | Completed |
| Network services configuration | Completed |
| SSH configuration and authentication security | Completed |
| Host-based firewall configuration | Completed |
| Infrastructure configuration verification | Completed |
| Foundational Wireshark exercises | 7 of 7 completed |
| Guided Linux and Wireshark tickets | 6 of 6 completed |
| Independent Linux and Wireshark tickets | 6 deferred |
| Original PCAP verification | 18 of 18 verified |
| Corrected source documentation review | Completed |
| Repository documentation reconciliation | In progress |
| Supporting evidence publication | Pending |

The Linux infrastructure configuration phase is complete.

The foundational Wireshark exercises and guided Linux and Wireshark troubleshooting tickets are also complete.

The independent troubleshooting phase has been deferred.

Final repository documentation reconciliation, supporting evidence placement, and publication verification remain pending within the broader homelab.

---

## Project Scope and Limitations

This project documents a controlled Linux homelab using operational Ubuntu Server virtual machines hosted in Oracle VirtualBox.

The environment supports practical network configuration, service administration, security configuration, diagnostics, and connectivity verification.

The Linux virtual machines and Cisco Packet Tracer infrastructure operate as separate lab environments.

The project does not represent administration of production enterprise infrastructure.

Successful configuration and connectivity verification establish the observed functionality of the tested infrastructure and services rather than comprehensive validation of system security, performance, or reliability.

Verified private IPv6 connectivity does not establish public IPv6 Internet connectivity.

Verified IPv6 HTTP communication does not independently establish IPv6 SSH connectivity or equivalent IPv4 and IPv6 firewall restrictions.

Historical configuration exercises are distinguished from the verified infrastructure baseline.

The completed guided troubleshooting tickets are not represented as independently completed or production incidents.

Completion of this infrastructure section does not indicate completion of all troubleshooting activities within the broader project.

---

## Project Navigation

- [Main Project Overview](../README.md)
- [Cisco Routing and Switching](../02-cisco-routing-and-switching/README.md)
- [Linux and Wireshark Troubleshooting](../03-linux-and-wireshark-troubleshooting/README.md)
