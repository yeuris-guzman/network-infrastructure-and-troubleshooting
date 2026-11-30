
# Persistent Network Configuration — Netplan

## Overview

This document describes the persistent network configuration of two Ubuntu Server virtual machines operating in a dual-stack IPv4/IPv6 VirtualBox environment.

Netplan manages the network interfaces, providing DHCP-based external IPv4 connectivity and static internal IPv4 and IPv6 addressing.

The dual-stack integration and configuration cleanup were completed on October 23, 2026.

## Configuration Objectives

- Maintain external connectivity through VirtualBox NAT.
- Establish persistent internal IPv4 and IPv6 addressing.
- Enable direct server-to-server communication.
- Avoid unnecessary default gateway configuration on internal interfaces.
- Validate configuration changes before permanent acceptance.
- Maintain restricted configuration file permissions.

## Network Addressing

| Server | Interface | IPv4 | IPv6 |
| --- | --- | --- | --- |
| Ubuntu-Server01 | enp0s3 | DHCP | Not documented |
| Ubuntu-Server01 | enp0s8 | 192.168.50.10/24 | fd00:50::10/64 |
| Ubuntu-Server02 | enp0s3 | DHCP | Not documented |
| Ubuntu-Server02 | enp0s8 | 192.168.50.20/24 | fd00:50::20/64 |

Both internal interfaces connect to the VirtualBox internal network named `labnet`.

## Configuration Files

The lab's active Netplan configuration files are maintained under `/etc/netplan/`.

The YAML examples below reconstruct the documented configuration settings. They are not verbatim exports of the original files or complete representations of every possible configuration parameter.

## Ubuntu-Server01

### External Interface — 01-netcfg.yaml

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

### Internal Interface — 50-hostonly.yaml

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.10/24
        - fd00:50::10/64
```

The internal interface uses static IPv4 and IPv6 addressing. No internal default gateway is required for communication with Server02.

## Ubuntu-Server02

### External Interface — 01-netcfg.yaml

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

### Internal Interface — 50-labnet.yaml

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.20/24
        - fd00:50::20/64
```

The internal interface uses static IPv4 and IPv6 addressing within the same directly connected networks as Server01.

## Configuration File Permissions

Netplan YAML file permissions were restricted to mode `600`.

```bash
sudo ls -l /etc/netplan/
```

Permission mode `600` grants read and write permissions to the file owner while granting no permissions to the group or other users.

## Configuration Inspection

The following commands can be used to inspect the configuration files, file permissions, and effective merged configuration.

```bash
sudo ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
sudo netplan get
```

| Command | Purpose |
| --- | --- |
| ls -l | Inspect configuration files and permissions |
| cat | Review YAML configuration contents |
| netplan get | Display the effective merged Netplan configuration |

## Duplicate Configuration Remediation

### Identified Issue

Ubuntu-Server01 contained two active Netplan files defining the same internal interface:

- `50-hostonly.yaml`
- `60-hostonly.yaml`

Although the effective merged configuration contained the intended addresses, the redundant definition introduced unnecessary configuration complexity.

### Corrective Action

The redundant configuration file was disabled without deleting the original.

```bash
sudo mv /etc/netplan/60-hostonly.yaml /etc/netplan/60-hostonly.yaml.disabled
```

Renaming the file removed it from active Netplan YAML processing while preserving its contents for reference.

### Configuration Validation

The following commands were used during the documented cleanup:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

| Command | Purpose |
| --- | --- |
| netplan generate | Generate backend configuration and detect configuration errors without applying the changes |
| netplan get | Inspect the effective merged configuration |
| netplan try | Temporarily apply the configuration and attempt automatic rollback if it is not confirmed |

The configuration was accepted after validation.

## Post-Change Verification

### Interface and Address Verification

The internal interface was inspected using:

```bash
ip -br addr show enp0s8
```

Additional address inspection commands include:

```bash
ip -4 addr show enp0s8
ip -6 addr show enp0s8
```

These commands allow inspection of interface state and IPv4/IPv6 address assignments.

### Routing Verification

The following commands provide additional routing diagnostics:

```bash
ip -4 route
ip -6 route
```

These commands display the IPv4 and IPv6 routing tables for inspection.

### Server01 to Server02

```bash
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
```

### Server02 to Server01

Equivalent reverse-direction verification:

```bash
ping -c 4 192.168.50.10
ping -6 -c 4 fd00:50::10
```

IPv4 ping uses ICMP, while IPv6 ping uses ICMPv6.

### Application Connectivity

From Server01, HTTP connectivity to the Nginx service on Server02 was verified over both address families.

IPv4 HTTP:

```bash
curl http://192.168.50.20
```

IPv6 HTTP:

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

Successful application-layer verification demonstrated that connectivity extended beyond basic ICMP and ICMPv6 reachability.

## Documented Verification Results

| Verification | Result |
| --- | --- |
| Netplan configuration validation | Passed |
| Redundant configuration disabled | Completed |
| Server01 internal interface state | UP |
| Server01 IPv4 address retained | Verified |
| Server01 IPv6 address retained | Verified |
| Bidirectional IPv4 ICMP connectivity | Passed |
| Bidirectional IPv6 ICMPv6 connectivity | Passed |
| Server01 post-cleanup IPv4 ping | 4/4 replies, 0% packet loss |
| Server01 post-cleanup IPv6 ping | 4/4 replies |
| IPv4 HTTP connectivity to Server02 | Passed |
| IPv6 HTTP connectivity to Server02 | HTTP/1.1 200 OK |

## Technical Skills Demonstrated

- YAML-based network configuration.
- DHCP and static IP addressing.
- Dual-stack IPv4/IPv6 networking.
- Multi-interface Linux configuration.
- Configuration file permission management.
- Effective configuration inspection.
- Duplicate configuration identification and remediation.
- Controlled configuration changes.
- Routing and connectivity diagnostics.
- Post-change network and application verification.

## Related Documentation

- [Linux Network Architecture](../documentation/network-architecture.md)
- [Linux Networking Overview](../README.md)
