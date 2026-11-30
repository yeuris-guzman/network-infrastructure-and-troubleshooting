# Network Infrastructure & Troubleshooting

## Project Overview

A hands-on IT infrastructure homelab focused on network deployment, configuration, diagnostics, packet analysis, and structured incident troubleshooting.

The project consists of two complementary environments:

- **Linux:** Ubuntu Server virtual machines running in Oracle VirtualBox.
- **Cisco:** Simulated enterprise network infrastructure built using Cisco Packet Tracer.

This project demonstrates practical skills relevant to Network Operations Center (NOC), technical support, and IT infrastructure roles.

## Technologies & Tools

- Ubuntu Server
- Oracle VirtualBox
- Cisco Packet Tracer
- Wireshark
- tcpdump
- Netplan
- Nginx
- OpenSSH
- UFW and iptables

## Technical Skills Demonstrated

### Cisco Routing & Switching

- VLAN configuration and network segmentation
- 802.1Q trunking and native VLAN configuration
- Inter-VLAN routing
- Single-area OSPFv2 dynamic routing
- Static and floating static routing
- Rapid PVST+
- LACP EtherChannel
- DHCP configuration
- Access Control Lists (ACLs)
- Switch port security
- SSH management access restrictions
- IPv4 NAT/PAT configuration and troubleshooting
- Dual-stack IPv4/IPv6 addressing and connectivity
- IPv4/IPv6 routed-link redundancy and failover verification

### Linux Networking & Services

- Dual-stack IPv4/IPv6 configuration
- Network interface management
- Routing and gateway configuration
- DNS resolution and troubleshooting
- SSH connectivity and authentication
- Nginx web server administration
- Firewall configuration and troubleshooting
- MTU and connectivity diagnostics
- Service, process, and log analysis
- System security hardening and patch management

### Packet Analysis & Network Diagnostics

- TCP handshake and connection analysis
- TCP timeout and reset identification
- DNS query and response analysis
- ARP, ICMP, and IPv6 neighbor discovery
- HTTP request and response analysis
- SSH traffic and authentication-log correlation
- Wireshark capture and display filters
- Live packet capture using tcpdump
- Correlation of Linux system behavior with network packet evidence

## Network Architecture

### Linux Environment

Two Ubuntu Server virtual machines configured for dual-stack network connectivity, remote administration, network services, security hardening, and packet-level troubleshooting using Wireshark and tcpdump.

### Cisco Environment

A simulated enterprise network consisting of core and access switches, edge and ISP routers, segmented VLANs, internal services, and external network resources.

The Linux and Cisco environments operate independently and demonstrate complementary infrastructure and troubleshooting skills.

## Project Directory

| Project | Focus |
| --- | --- |
| Linux Networking | Dual-stack network deployment, network services, and security configuration |
| Cisco Routing & Switching | Enterprise network configuration and structured incident troubleshooting |
| Linux & Wireshark Troubleshooting | Linux system diagnostics, packet analysis, and incident resolution |

## Troubleshooting Methodology

Documented troubleshooting incidents follow a structured workflow:

1. Identify and reproduce the reported issue.
2. Establish the scope and impact.
3. Collect and analyze technical evidence.
4. Identify the root cause.
5. Implement an appropriate corrective action.
6. Verify service restoration.
7. Perform relevant regression and security checks.
8. Document findings and escalation considerations.

## Troubleshooting Portfolio

### Completed

- 6 guided Cisco Packet Tracer troubleshooting incidents
- 6 guided Linux and Wireshark troubleshooting incidents
- 7 foundational packet capture exercises

### Planned Independent Troubleshooting

- 6 independent Cisco Packet Tracer troubleshooting tickets
- 6 independent Linux and Wireshark troubleshooting tickets

Independent troubleshooting assessments will reinforce diagnostic reasoning, root cause identification, corrective actions, and service restoration without step-by-step guidance.

Individual incident reports document symptoms, diagnostic commands, technical findings, root causes, corrective actions, and verification results.

## Technical Evidence

Supporting materials are being organized for publication and include:

- Network topology diagrams
- Sanitized configuration documentation
- Command-line outputs
- Packet capture evidence
- Numbered troubleshooting screenshots
- Technical incident reports

## Project Status

| Component | Status |
| --- | --- |
| Linux dual-stack network infrastructure | Completed |
| Cisco dual-stack network infrastructure | Completed |
| Foundational packet analysis | Completed |
| Guided Cisco troubleshooting | Completed |
| Guided Linux and Wireshark troubleshooting | Completed |
| Independent Cisco troubleshooting | Planned |
| Independent Linux and Wireshark troubleshooting | Planned |
| Network monitoring extensions | Planned |

## Future Development

### Network Monitoring Extensions

- **PRTG Network Monitor:** Planned hands-on practice with device monitoring, sensors, availability, and alerts.
- **Zabbix:** Planned hands-on practice with host monitoring, items, triggers, performance metrics, and incident detection.

These monitoring tools have not yet been implemented.

This project also provides a foundation for additional homelabs involving Active Directory, log analysis, backup and recovery, application support, and infrastructure automation.

## Disclaimer

All activities were performed in controlled homelab or simulated environments for educational and professional development purposes. This repository represents hands-on lab experience rather than production employment.
