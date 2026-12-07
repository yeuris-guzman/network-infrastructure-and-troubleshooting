
# Persistent Network Configuration — Netplan

## Overview

This document describes the persistent network configuration of two Ubuntu Server virtual machines operating in a dual-stack IPv4/IPv6 VirtualBox environment.

Netplan manages the network interfaces, providing DHCP-based external IPv4 connectivity and static internal IPv4 and IPv6 addressing.

The dual-stack integration and configuration cleanup were completed on October 23, 2026, as a post-INC-LINUX-001 infrastructure enhancement.

This historical infrastructure exercise is not counted in the published incident portfolio and is not classified as an additional guided or independent troubleshooting ticket.

---

## Configuration Objectives

- Maintain external connectivity through VirtualBox NAT.
- Establish persistent internal IPv4 and IPv6 addressing.
- Enable direct server-to-server communication.
- Avoid unnecessary default gateway configuration on internal interfaces.
- Validate configuration changes before permanent acceptance.
- Maintain restricted configuration file permissions.
- Eliminate redundant network configuration definitions.
- Verify network-layer and application-layer connectivity after configuration changes.

---

## Network Addressing

| Server | Interface | IPv4 | IPv6 |
| --- | --- | --- | --- |
| Ubuntu-Server01 | `enp0s3` | DHCP | Not documented |
| Ubuntu-Server01 | `enp0s8` | `192.168.50.10/24` | `fd00:50::10/64` |
| Ubuntu-Server02 | `enp0s3` | DHCP | Not documented |
| Ubuntu-Server02 | `enp0s8` | `192.168.50.20/24` | `fd00:50::20/64` |

Both external interfaces connect through VirtualBox NAT.

Both internal interfaces connect to the VirtualBox internal network named `labnet`.

The internal IPv4 addresses belong to the private `192.168.50.0/24` network.

The internal IPv6 addresses are Unique Local Addresses (ULA) within the `fd00:50::/64` network and are not publicly routed addresses.

Neither internal interface requires a default gateway for server-to-server communication because both servers belong to the same directly connected IPv4 and IPv6 networks.

---

## Configuration Files

The lab's active Netplan configuration files are maintained under `/etc/netplan/`.

The YAML examples below reconstruct the documented configuration settings. They are not verbatim exports of the original files or complete representations of every possible configuration parameter.

---

## Ubuntu-Server01

### External Interface — 01-netcfg.yaml

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

The external interface obtains its IPv4 configuration through DHCP provided by the VirtualBox NAT environment.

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

The internal interface uses persistent static IPv4 and IPv6 addressing.

The filename `50-hostonly.yaml` is retained from the documented configuration. Despite its name, the interface connects to the VirtualBox internal network `labnet`, not a VirtualBox Host-Only network.

No internal default gateway is required for direct communication with Server02.

---

## Ubuntu-Server02

### External Interface — 01-netcfg.yaml

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

The external interface obtains its IPv4 configuration through DHCP provided by the VirtualBox NAT environment.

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

The internal interface uses persistent static IPv4 and IPv6 addressing within the same directly connected networks as Server01.

No internal default gateway is required for direct communication with Server01.

---

## Configuration File Permissions

Netplan YAML file permissions were restricted to mode `600` to address warnings regarding overly permissive configuration files.

### Ubuntu-Server01

```bash
sudo chmod 600 /etc/netplan/50-hostonly.yaml
```

### Ubuntu-Server02

```bash
sudo chmod 600 /etc/netplan/50-labnet.yaml
```

### Permission Verification

```bash
sudo ls -l /etc/netplan/
```

Permission mode `600` grants read and write permissions to the file owner while granting no permissions to the group or other users.

Restricting configuration file permissions reduces unnecessary access to persistent network configuration files.

---

## Configuration Inspection

The following commands can be used to inspect configuration files, file permissions, and the effective merged Netplan configuration.

```bash
sudo ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
sudo netplan get
```

| Command | Purpose |
| --- | --- |
| `ls -l` | Inspect configuration files and permissions |
| `cat` | Review active YAML configuration contents |
| `netplan get` | Display the effective merged Netplan configuration |

Inspecting the effective merged configuration is particularly useful when multiple YAML files define the same network interface.

---

## Duplicate Configuration Remediation

### Identified Issue

Ubuntu-Server01 initially contained the following Netplan configuration files:

- `01-netcfg.yaml`
- `50-hostonly.yaml`
- `60-hostonly.yaml`

Both `50-hostonly.yaml` and `60-hostonly.yaml` defined the same internal interface, `enp0s8`.

Although the effective merged configuration contained the intended IPv4 and IPv6 addresses, the redundant definition introduced unnecessary configuration complexity.

### Corrective Action

The redundant configuration file was disabled without deleting the original.

```bash
sudo mv /etc/netplan/60-hostonly.yaml /etc/netplan/60-hostonly.yaml.disabled
```

Renaming the file removed it from active Netplan YAML processing while preserving its contents for reference or potential rollback.

### Configuration Validation

The following commands were used during the documented cleanup:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

| Command | Purpose |
| --- | --- |
| `netplan generate` | Generate backend configuration and detect configuration errors without activating the changes |
| `netplan get` | Inspect the effective merged configuration |
| `netplan try` | Temporarily apply the configuration with a confirmation and rollback window |

The simplified configuration was validated and accepted after confirming that network connectivity remained functional.

---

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

The documented post-cleanup verification confirmed that the Server01 internal interface remained UP and retained both intended IP addresses.

### Routing Verification

The following commands provide additional routing diagnostics:

```bash
ip -4 route
ip -6 route
```

These commands display the IPv4 and IPv6 routing tables for inspection.

The documented command reference also includes the following destination-specific IPv6 route lookup:

```bash
ip -6 route get fd00:50::20
```

This command displays the selected IPv6 route and outgoing interface for reaching Server02.

Direct communication between the servers uses their connected IPv4 and IPv6 networks through `enp0s8`.

### Server01 to Server02

The following commands were documented during post-cleanup connectivity verification:

```bash
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
```

### Server02 to Server01

The source documentation confirms successful reverse-direction IPv4 and IPv6 connectivity.

The following commands are equivalent verification examples for reproducing those tests and are not presented as verbatim recorded commands:

```bash
ping -c 4 192.168.50.10
ping -6 -c 4 fd00:50::10
```

IPv4 ping uses ICMP, while IPv6 ping uses ICMPv6.

Both address families must be tested independently because successful IPv4 connectivity does not establish successful IPv6 connectivity.

---

## Application Connectivity

From Server01, HTTP connectivity to the Nginx service on Server02 was verified over both address families.

### IPv4 HTTP

```bash
curl http://192.168.50.20
```

### IPv6 HTTP

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

The IPv6 HTTP request returned:

```text
HTTP/1.1 200 OK
```

Successful application-layer verification demonstrated that connectivity extended beyond basic ICMP and ICMPv6 reachability.

IPv6 literal addresses must be enclosed in square brackets when used within HTTP URLs.

---

## Firewall Scope and Verification Limitations

Ubuntu-Server02 had an active UFW firewall configuration during connectivity verification.

The documented firewall rules included:

| Protocol | Destination Port | Allowed Source |
| --- | --- | --- |
| IPv4 TCP | 22 (SSH) | `192.168.50.10` |
| IPv4 TCP | 80 (HTTP) | `192.168.50.10` |
| IPv6 TCP | 80 (HTTP) | Anywhere (v6) |

The firewall rules can be inspected using:

```bash
sudo ufw status numbered
```

The IPv6 HTTP allow rule was broader than the source-restricted IPv4 HTTP rule.

Although HTTP connectivity was successfully verified over IPv6, the broader IPv6 firewall rule was not remediated during this infrastructure enhancement.

No firewall configuration changes were performed during the documented Netplan cleanup.

Successful IPv6 HTTP connectivity does not establish that IPv6 SSH connectivity is permitted or functional.

IPv6 SSH reachability was not established by these tests.

---

## Documented Verification Results

| Verification | Result |
| --- | --- |
| Netplan configuration validation | Passed |
| Redundant configuration disabled | Completed |
| Configuration acceptance | Completed |
| Server01 internal interface state | UP |
| Server01 IPv4 address retained | Verified |
| Server01 IPv6 address retained | Verified |
| Bidirectional IPv4 ICMP connectivity | Passed |
| Bidirectional IPv6 ICMPv6 connectivity | Passed |
| Server01 post-cleanup IPv4 ping | 4/4 replies, 0% packet loss |
| Server01 post-cleanup IPv6 ping | 4/4 replies |
| IPv4 HTTP connectivity to Server02 | Passed |
| IPv6 HTTP connectivity to Server02 | `HTTP/1.1 200 OK` |
| IPv6 SSH connectivity | Not established |
| Firewall configuration changes | Not performed |

These results reflect the documented infrastructure enhancement and post-change verification.

The reconstructed YAML configurations and equivalent diagnostic examples are provided for technical reference and reproducibility.

---

## Technical Skills Demonstrated

- YAML-based network configuration.
- DHCP and static IP addressing.
- Dual-stack IPv4/IPv6 networking.
- Multi-interface Linux configuration.
- VirtualBox NAT and internal networking.
- Configuration file permission management.
- Effective configuration inspection.
- Duplicate configuration identification and remediation.
- Controlled configuration changes and rollback awareness.
- IPv4 and IPv6 routing diagnostics.
- ICMP and ICMPv6 connectivity verification.
- Application-layer connectivity testing.
- Firewall rule inspection and scope analysis.
- Post-change network and application verification.
- Technical documentation and evidence classification.

---

## Related Documentation

- [Linux Network Architecture](../documentation/network-architecture.md)
- [Linux Networking Overview](../README.md)
