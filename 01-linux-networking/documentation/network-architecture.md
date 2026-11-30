
# Linux Network Architecture

## Overview

A multi-server Linux environment designed to develop practical skills in network infrastructure, remote administration, network services, security configuration, and connectivity troubleshooting.

The environment consists of two Ubuntu Server virtual machines with dedicated internal network interfaces and external connectivity through VirtualBox NAT.

Ubuntu-Server02 was deployed as an independent full clone of Ubuntu-Server01 with new virtual hardware identities and a unique hostname.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Host operating system | Windows 10 Pro |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Guest operating system | Ubuntu Server 26.04 |
| Virtual machines | Ubuntu-Server01 and Ubuntu-Server02 |
| Internal network | labnet |
| Internal IPv4 network | 192.168.50.0/24 |
| Internal IPv6 network | fd00:50::/64 |
| Network configuration | Netplan |

## Network Topology

```mermaid
flowchart TD
    EXT["External Network"]
    NAT1["VirtualBox NAT"]
    NAT2["VirtualBox NAT"]
    S1["Ubuntu-Server01"]
    S2["Ubuntu-Server02"]
    LAN["Internal Network - labnet<br/>192.168.50.0/24<br/>fd00:50::/64"]

    EXT --- NAT1
    EXT --- NAT2
    NAT1 ---|enp0s3| S1
    NAT2 ---|enp0s3| S2
    S1 ---|enp0s8| LAN
    S2 ---|enp0s8| LAN
```

## Network Interface Configuration

| Server | Interface | Network Mode | Purpose |
| --- | --- | --- | --- |
| Server01 | enp0s3 | NAT | External connectivity |
| Server01 | enp0s8 | Internal Network | Private server-to-server communication |
| Server02 | enp0s3 | NAT | External connectivity |
| Server02 | enp0s8 | Internal Network | Private server-to-server communication |

## IP Addressing

| Server | Internal IPv4 | Internal IPv6 |
| --- | --- | --- |
| Ubuntu-Server01 | 192.168.50.10/24 | fd00:50::10/64 |
| Ubuntu-Server02 | 192.168.50.20/24 | fd00:50::20/64 |

- NAT interfaces obtain IPv4 configuration through DHCP.
- Internal interfaces use persistent static IPv4 and IPv6 addresses configured through Netplan.
- Internal interfaces do not require a default gateway for communication across their directly connected networks.
- Internal IPv6 addresses are Unique Local Addresses (ULA) used for private network communication.

## Network Services and Tools

| Service or Tool | Purpose |
| --- | --- |
| OpenSSH | Secure remote administration |
| Ed25519 SSH keys | Public-key authentication |
| Nginx | HTTP service deployment and verification |
| /etc/hosts | Local hostname resolution |
| UFW | Host-based firewall management |
| tcpdump | Command-line packet capture and analysis |
| Wireshark | Graphical packet analysis |

## Infrastructure Verification

| Verification | Documented Result |
| --- | --- |
| Internal network interface state | Passed |
| Persistent Netplan configuration | Passed |
| IPv4 connected routes | Verified |
| Bidirectional IPv4 ICMP connectivity | Passed |
| Bidirectional IPv6 ICMP connectivity | Passed |
| Bidirectional IPv4 SSH connectivity | Passed |
| Bidirectional Ed25519 SSH authentication | Passed |
| Local hostname resolution | Passed |
| IPv4 HTTP connectivity to Server02 | Passed |
| IPv6 HTTP connectivity to Server02 | Passed |

IPv6 SSH connectivity was not established by the documented verification tests.

Interface state, IP addressing, routing, network reachability, and application availability were verified independently to avoid assuming that a successful test at one layer established functionality at another.

## Persistent Network Configuration

| Server | NAT Configuration | Internal Network Configuration |
| --- | --- | --- |
| Ubuntu-Server01 | 01-netcfg.yaml | 50-hostonly.yaml |
| Ubuntu-Server02 | 01-netcfg.yaml | 50-labnet.yaml |

Configuration files are maintained under `/etc/netplan/`.

Netplan YAML file permissions were restricted to mode `600`.

## Dual-Stack Integration and Configuration Maintenance

The environment was enhanced with dual-stack IPv4/IPv6 connectivity on October 23, 2026.

During the enhancement, two Netplan configuration files defining the same internal interface on Server01 were identified.

The redundant `60-hostonly.yaml` file was renamed to `60-hostonly.yaml.disabled`, preserving the original file while removing it from active Netplan processing.

The simplified configuration was validated using:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

Following acceptance of the configuration, IPv4 and IPv6 connectivity were successfully reverified.

## Security Configuration

- Dedicated internal network for private server-to-server communication.
- Separate Ed25519 SSH key pairs for each server.
- Restricted Netplan configuration file permissions.
- Active UFW firewall on Server02.

### Verified Server02 Firewall Rules

| Protocol | Destination Port | Allowed Source |
| --- | --- | --- |
| IPv4 TCP | 22 (SSH) | 192.168.50.10 |
| IPv4 TCP | 80 (HTTP) | 192.168.50.10 |
| IPv6 TCP | 80 (HTTP) | Anywhere (IPv6) |

IPv6 HTTP connectivity was verified successfully. However, the IPv6 HTTP rule permits a broader source scope than the corresponding IPv4 rule.

Restricting this IPv6 rule further would require a separate configuration change and subsequent verification.

## Technical Skills Demonstrated

- Multi-interface Linux networking.
- Dual-stack IPv4/IPv6 configuration.
- Virtual network segmentation.
- Persistent network configuration management.
- Routing and connectivity verification.
- SSH remote administration and public-key authentication.
- Local hostname resolution.
- Network service deployment and verification.
- Host-based firewall configuration.
- Structured, layered connectivity diagnostics.
- Configuration validation and post-change verification.

## Project Scope

This Linux environment operates independently of the Cisco Packet Tracer infrastructure.

It provides the underlying infrastructure for the separate Linux and Wireshark troubleshooting section of this repository.
