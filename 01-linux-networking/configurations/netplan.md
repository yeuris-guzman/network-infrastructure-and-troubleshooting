# Persistent Network Configuration — Netplan

## Overview

This document describes the persistent network configuration of two Ubuntu Server virtual machines operating in a dual-stack IPv4/IPv6 VirtualBox environment.

Netplan manages the network interfaces, providing DHCP-based external IPv4 connectivity and static internal IPv4 and IPv6 addressing.

The dual-stack integration and configuration cleanup were completed on October 23, 2026.

This infrastructure enhancement followed the historical INC-LINUX-001 exercise and is not counted as an additional troubleshooting ticket in the published portfolio.

---

## Configuration Objectives

- Maintain external connectivity through VirtualBox NAT.
- Establish persistent internal IPv4 and IPv6 addressing.
- Enable direct server-to-server communication.
- Avoid unnecessary default gateway configuration on internal interfaces.
- Inspect effective merged network configuration.
- Eliminate redundant interface definitions.
- Validate configuration changes before permanent acceptance.
- Maintain restricted configuration file permissions.
- Verify network and application connectivity after configuration changes.

---

## Network Addressing

| Server | Interface | Network Mode | IPv4 | IPv6 |
|---|---|---|---|---|
| Ubuntu-Server01 | enp0s3 | NAT | DHCP | Not documented |
| Ubuntu-Server01 | enp0s8 | Internal Network | 192.168.50.10/24 | fd00:50::10/64 |
| Ubuntu-Server02 | enp0s3 | NAT | DHCP | Not documented |
| Ubuntu-Server02 | enp0s8 | Internal Network | 192.168.50.20/24 | fd00:50::20/64 |

Both internal interfaces connect to the VirtualBox Internal Network named `labnet`.

### Internal Network Configuration

| Parameter | Configuration |
|---|---|
| Network Name | labnet |
| IPv4 Network | 192.168.50.0/24 |
| IPv6 Network | fd00:50::/64 |
| IPv4 Address Assignment | Static |
| IPv6 Address Assignment | Static |
| IPv6 Address Type | Unique Local Address (ULA) |
| Internal Default Gateway | Not required for direct server communication |

Both servers belong to the same directly connected IPv4 and IPv6 networks.

Neither internal interface requires a default gateway to communicate with the other server.

The internal IPv6 addresses are Unique Local Addresses intended for private communication rather than public Internet routing.

---

## Configuration Files

The lab's active Netplan configuration files are maintained under:

```text
/etc/netplan/
```

### Final Configuration File Organization

| Server | NAT Configuration | Internal Configuration |
|---|---|---|
| Ubuntu-Server01 | 01-netcfg.yaml | 50-hostonly.yaml |
| Ubuntu-Server02 | 01-netcfg.yaml | 50-labnet.yaml |

The YAML examples below reconstruct the documented configuration settings.

They are not verbatim exports of the original files or complete representations of every possible configuration parameter.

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

The external interface obtains its IPv4 configuration through DHCP using VirtualBox NAT.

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

No internal default gateway is required for communication with Server02.

Although the configuration file is named `50-hostonly.yaml`, the documented VirtualBox network attachment mode is Internal Network, not Host-Only.

The historical configuration filename does not determine the VirtualBox network attachment mode.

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

The external interface obtains its IPv4 configuration through DHCP using VirtualBox NAT.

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

Both servers retain separate interfaces for external connectivity and private server-to-server communication.

---

## Configuration File Permissions

Netplan YAML file permissions were restricted to mode `600` during the documented configuration activity.

The Linux Command Reference records the following permission remediation commands.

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

| Permission Category | Access |
|---|---|
| Owner | Read and write |
| Group | None |
| Other Users | None |

Restricting configuration file permissions reduces unnecessary access to network configuration information and addresses Netplan warnings about overly permissive file permissions.

---

## Configuration Inspection

The Linux Command Reference documents the following commands for inspecting Netplan files, file permissions, and effective merged configuration:

```bash
sudo ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
sudo netplan get
```

| Command | Purpose |
|---|---|
| `sudo ls -l /etc/netplan/` | Inspect configuration files and permissions |
| `sudo cat /etc/netplan/*.yaml` | Review active YAML configuration files in the specified directory |
| `sudo netplan get` | Display the effective merged Netplan configuration |

Inspecting individual configuration files alone may not reveal the complete effective configuration when multiple YAML files define the same interface.

The `netplan get` command provides visibility into the merged configuration interpreted by Netplan.

---

## Duplicate Configuration Remediation

### Identified Issue

Ubuntu-Server01 initially contained the following Netplan configuration files:

```text
01-netcfg.yaml
50-hostonly.yaml
60-hostonly.yaml
```

Both `50-hostonly.yaml` and `60-hostonly.yaml` defined the internal `enp0s8` interface.

Inspection using:

```bash
sudo netplan get
```

confirmed that the effective merged configuration contained the intended IPv4 and IPv6 addresses.

Although the intended addresses were present, the redundant interface definition introduced unnecessary configuration complexity.

The duplicate definition was identified during infrastructure maintenance rather than as the cause of a documented connectivity outage.

### Corrective Action

The redundant configuration file was disabled without deleting the original.

The following command was executed on Server01:

```bash
sudo mv /etc/netplan/60-hostonly.yaml /etc/netplan/60-hostonly.yaml.disabled
```

Renaming the file removed it from active Netplan YAML processing while preserving its contents for reference.

### Configuration File Organization After Cleanup

```text
/etc/netplan/
├── 01-netcfg.yaml
├── 50-hostonly.yaml
└── 60-hostonly.yaml.disabled
```

The `.yaml.disabled` file is retained as an inactive configuration backup.

### Configuration Validation

The following commands were executed during the documented cleanup:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

| Command | Purpose |
|---|---|
| `sudo netplan generate` | Validate and generate backend network configuration without activating the new configuration |
| `sudo netplan get` | Inspect the effective merged Netplan configuration |
| `sudo netplan try` | Temporarily apply the configuration with a confirmation window and attempted automatic rollback if not accepted |

The simplified configuration was accepted after validation.

Using `netplan try` reduces the risk of losing network access during configuration changes by providing an opportunity for automatic rollback.

---

## Post-Change Verification

### Interface and Address Verification

Server01's internal interface was inspected using:

```bash
ip -br addr show enp0s8
```

The interface remained operational with both expected addresses:

```text
192.168.50.10/24
fd00:50::10/64
```

The original documentation confirms that `enp0s8` remained UP following the configuration cleanup.

### Server01 to Server02

The following commands were executed to verify internal IPv4 and IPv6 connectivity:

```bash
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
```

| Verification | Documented Result |
|---|---|
| IPv4 ICMP | 4/4 replies, 0% packet loss |
| IPv6 ICMPv6 | 4/4 replies |

Both address families remained operational following the configuration cleanup.

### Server02 to Server01

The original lab documentation also confirms successful reverse-direction IPv4 and IPv6 connectivity.

Equivalent verification commands are:

```bash
ping -c 4 192.168.50.10
ping -6 -c 4 fd00:50::10
```

These commands illustrate the reverse-direction tests.

The original dual-stack verification summary confirms successful bidirectional connectivity but does not reproduce the exact reverse-direction command invocations.

---

## Application Connectivity

HTTP connectivity to the Nginx service on Server02 was verified over both IPv4 and IPv6.

### IPv4 HTTP Verification

An equivalent IPv4 HTTP verification command is:

```bash
curl http://192.168.50.20
```

The original documentation confirms successful IPv4 HTTP connectivity.

### IPv6 HTTP Verification

The documented IPv6 HTTP verification command was:

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

The observed response included:

```text
HTTP/1.1 200 OK
```

| Command Component | Purpose |
|---|---|
| `-6` | Restrict curl to IPv6 communication |
| `-v` | Display verbose connection and response information |
| `--max-time 5` | Limit the operation to five seconds |
| `[fd00:50::20]` | Specify an IPv6 literal address within the URL |

Square brackets are required when specifying an IPv6 literal address in an HTTP URL.

Successful application-layer verification demonstrated that connectivity extended beyond basic ICMP and ICMPv6 reachability.

---

## Documented Verification Results

| Verification | Result |
|---|---|
| Netplan configuration validation | Passed |
| Redundant configuration disabled | Completed |
| Simplified configuration accepted | Completed |
| Server01 internal interface state | UP |
| Server01 IPv4 address retained | Verified |
| Server01 IPv6 address retained | Verified |
| Bidirectional IPv4 ICMP connectivity | Passed |
| Bidirectional IPv6 ICMPv6 connectivity | Passed |
| Server01 post-cleanup IPv4 ping | 4/4 replies, 0% packet loss |
| Server01 post-cleanup IPv6 ping | 4/4 replies |
| IPv4 HTTP connectivity to Server02 | Passed |
| IPv6 HTTP connectivity to Server02 | HTTP/1.1 200 OK |

The documented results confirm that the redundant configuration was removed from active processing without disrupting the verified internal IPv4, IPv6, and HTTP connectivity.

---

## Firewall Configuration and Address-Family Scope

UFW was active on Server02 during the documented dual-stack verification.

The following access rules were observed:

| Address Family | Service | Permitted Source |
|---|---|---|
| IPv4 | SSH — TCP/22 | 192.168.50.10 |
| IPv4 | HTTP — TCP/80 | 192.168.50.10 |
| IPv6 | HTTP — TCP/80 | Anywhere (v6) |

The Linux Command Reference documents the following command for inspecting numbered firewall rules:

```bash
sudo ufw status numbered
```

The IPv6 HTTP rule was broader than the source-restricted IPv4 HTTP rule.

No firewall rule modification was performed during the documented Netplan cleanup.

IPv6 HTTP connectivity was successfully verified.

IPv6 SSH connectivity was not established by these tests.

The observed firewall rules represent the configuration at the time of the documented October 23, 2026 verification.

They do not represent every subsequent troubleshooting configuration.

---

## Additional Network Diagnostic Commands

The following commands provide complementary network diagnostics for inspecting and troubleshooting the documented configuration.

### Address Inspection

```bash
ip -4 addr show enp0s8
ip -6 addr show enp0s8
```

### Routing Table Inspection

```bash
ip -4 route
ip -6 route
```

### Destination-Specific Route Inspection

```bash
ip -6 route get fd00:50::20
```

| Command | Purpose |
|---|---|
| `ip -4 addr show enp0s8` | Inspect IPv4 addressing on the internal interface |
| `ip -6 addr show enp0s8` | Inspect IPv6 addressing on the internal interface |
| `ip -4 route` | Display the IPv4 routing table |
| `ip -6 route` | Display the IPv6 routing table |
| `ip -6 route get fd00:50::20` | Inspect the selected IPv6 route toward Server02 |

These commands are diagnostic references.

They are not presented as additional post-cleanup tests with independently documented output.

---

## Troubleshooting Considerations

Dual-stack network troubleshooting requires independent verification of IPv4 and IPv6 configuration and connectivity.

| Component | IPv4 | IPv6 |
|---|---|---|
| Internal Addressing | Static IPv4 | Static IPv6 |
| Internal Network Prefix | /24 | /64 |
| Neighbor Resolution | ARP | ICMPv6 Neighbor Discovery |
| Reachability Testing | ICMP Echo | ICMPv6 Echo |
| Routing Inspection | IPv4 routing table | IPv6 routing table |
| Firewall Verification | IPv4 rules | IPv6 rules |
| Application Verification | IPv4 service connectivity | IPv6 service connectivity |

Successful IPv4 connectivity does not independently establish successful IPv6 connectivity.

Likewise, successful IPv6 HTTP connectivity does not establish that IPv6 SSH access is permitted or operational.

When investigating a connectivity problem, verify:

1. Interface addressing and configuration.
2. Interface operational state.
3. Effective Netplan configuration.
4. Route selection.
5. Neighbor resolution.
6. Address-family-specific firewall policy.
7. Destination service availability.
8. Application-layer connectivity.
9. Post-remediation functionality.

This sequence provides a general troubleshooting framework rather than an additional investigation claimed to have been performed during the configuration cleanup.

---

## Technical Skills Demonstrated

- YAML-based network configuration.
- DHCP and static IP addressing.
- Dual-stack IPv4/IPv6 networking.
- Multi-interface Linux configuration.
- VirtualBox NAT and Internal Network configuration.
- Configuration file permission management.
- Effective merged configuration inspection.
- Duplicate configuration identification and remediation.
- Reversible configuration changes.
- Netplan configuration validation.
- IPv4 and IPv6 connectivity verification.
- HTTP application-layer verification.
- IPv4 and IPv6 firewall policy interpretation.
- Configuration maintenance and technical documentation.

---

## Source Documentation

This configuration reference is based on the original Homelab 2 Linux documentation:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The configuration examples reconstruct documented settings.

The remediation commands and verification results are based on the original documented infrastructure activity.

Supplementary diagnostic commands are distinguished from explicitly documented execution and results.

---

## Related Documentation

- [Linux Network Architecture](../documentation/network-architecture.md)
- [Network Services and Security](../documentation/network-services-and-security.md)
- [Linux Command Reference](../documentation/command-reference.md)
- [Linux Networking Overview](../README.md)

---

## Status

**Configuration Status:** Completed

**Dual-Stack Integration:** Completed

**Redundant Configuration Cleanup:** Completed

**Configuration File Permissions:** Restricted

**IPv4 Internal Connectivity:** Verified

**IPv6 Internal Connectivity:** Verified

**IPv4 HTTP Connectivity:** Verified

**IPv6 HTTP Connectivity:** Verified

**Classification:** Historical infrastructure enhancement

This configuration provides the persistent network foundation for subsequent Linux networking, Wireshark packet analysis, and structured troubleshooting activities.
