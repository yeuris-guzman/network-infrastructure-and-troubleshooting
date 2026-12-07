# Linux Network Architecture

## Overview

A multi-server Linux environment designed to develop practical skills in network infrastructure, remote administration, network services, security configuration, packet analysis, and connectivity troubleshooting.

The environment consists of two Ubuntu Server virtual machines with dedicated internal network interfaces and external connectivity through VirtualBox NAT.

Ubuntu-Server02 was deployed as an independent full clone of Ubuntu-Server01 with new virtual hardware identities and a unique hostname.

---

## Lab Environment

| Component | Configuration |
| --- | --- |
| Host operating system | Windows 10 Pro |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Guest operating system | Ubuntu Server 26.04 |
| Virtual machines | Ubuntu-Server01 and Ubuntu-Server02 |
| Administrative account | labadmin |
| Internal network | labnet |
| Internal IPv4 network | 192.168.50.0/24 |
| Internal IPv6 network | fd00:50::/64 |
| Network configuration | Netplan |

---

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

Each virtual machine uses its own VirtualBox NAT connection for external connectivity and a shared Internal Network named `labnet` for private server-to-server communication.

The NAT adapters use standard VirtualBox NAT mode rather than the separate NAT Network mode.

The Internal Network provides a dedicated communication segment between the servers. Both servers retain external connectivity through their NAT interfaces.

---

## Network Interface Configuration

| Server | Interface | Network Mode | Purpose |
| --- | --- | --- | --- |
| Server01 | enp0s3 | NAT | External connectivity |
| Server01 | enp0s8 | Internal Network | Private communication |
| Server02 | enp0s3 | NAT | External connectivity |
| Server02 | enp0s8 | Internal Network | Private communication |

### Internal IP Addressing

| Server | Internal IPv4 | Internal IPv6 |
| --- | --- | --- |
| Ubuntu-Server01 | 192.168.50.10/24 | fd00:50::10/64 |
| Ubuntu-Server02 | 192.168.50.20/24 | fd00:50::20/64 |

- NAT interfaces obtain IPv4 configuration through DHCP.
- Internal interfaces use persistent static IPv4 and IPv6 addresses configured through Netplan.
- Internal interfaces do not require a default gateway to communicate across their directly connected networks.
- Internal IPv6 addresses are Unique Local Addresses (ULA) used for private network communication.

### Observed Server01 NAT Configuration

| Parameter | Observed Value |
| --- | --- |
| Interface | enp0s3 |
| IPv4 address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| Address assignment | DHCP |

These values were observed during Server01 routing and connectivity verification.

---

## Routing and Network Path Selection

Destination-specific routing decisions were examined on Server01 to determine the selected outgoing interface, source IPv4 address, and next hop.

### Verified Routing Decisions

| Destination | Interface | Source IPv4 | Next Hop |
| --- | --- | --- | --- |
| 192.168.50.20 | enp0s8 | 192.168.50.10 | Directly connected |
| 8.8.8.8 | enp0s3 | 10.0.2.15 | 10.0.2.2 |

### Diagnostic Commands

```bash
ip route
ip route get 192.168.50.20
ip route get 8.8.8.8
```

The routing investigation demonstrated that Linux selects an appropriate route, outgoing interface, and source address based on the destination and applicable routing configuration.

### Internal and External Network Paths

`tracepath` was used to compare internal and external network paths.

- Internal traffic reached Server02 directly through `labnet`.
- External traffic used the VirtualBox NAT gateway at `10.0.2.2` as its first hop.

A valid IP address alone does not establish that a usable route exists toward a destination.

Route selection was evaluated separately from actual network reachability.

---

## Neighbor Resolution

Linux neighbor tables were examined on both servers to understand the relationship between IP addressing and Ethernet communication.

The investigation confirmed IPv4-to-MAC address mappings between Server01 and Server02.

### Observed Neighbor States

| State | Meaning |
| --- | --- |
| STALE | Mapping exists without recent reachability confirmation |
| REACHABLE | Neighbor reachability recently confirmed |
| DELAY | Reachability confirmation deferred before probing |

A `STALE` neighbor entry is not inherently a connectivity fault.

Traffic generated between the servers demonstrated changes in neighbor reachability state.

ARP traffic was also observed using tcpdump on the internal `enp0s8` interface.

### Address-Family Differences

| Address Family | Neighbor Resolution |
| --- | --- |
| IPv4 | Address Resolution Protocol (ARP) |
| IPv6 | ICMPv6 Neighbor Discovery |

IPv4 and IPv6 neighbor resolution use different mechanisms and must be considered independently during troubleshooting.

Detailed packet interpretation is documented in the separate Linux and Wireshark troubleshooting section.

---

## Network Services and Tools

| Service or Tool | Purpose |
| --- | --- |
| Netplan | Persistent network configuration |
| iproute2 | Interface, route, and neighbor inspection |
| OpenSSH | Secure remote administration |
| Ed25519 SSH keys | Public-key authentication |
| Nginx | HTTP service deployment and verification |
| systemd-resolved | DNS resolution |
| /etc/hosts | Local hostname resolution |
| UFW | Host-based firewall management |
| tracepath | Network-path investigation |
| Netcat | TCP connectivity diagnostics |
| curl | HTTP functionality verification |
| tcpdump | Command-line packet capture and analysis |
| Wireshark | Graphical packet analysis |

---

## Persistent Network Configuration

| Server | NAT Configuration | Internal Configuration |
| --- | --- | --- |
| Ubuntu-Server01 | 01-netcfg.yaml | 50-hostonly.yaml |
| Ubuntu-Server02 | 01-netcfg.yaml | 50-labnet.yaml |

Configuration files are maintained under `/etc/netplan/`.

Although Server01's internal configuration file is named `50-hostonly.yaml`, its final documented VirtualBox network mode is Internal Network, not Host-Only.

### Configuration File Permissions

The following Netplan files were explicitly restricted to mode `600`:

**Server01:**

```text
/etc/netplan/50-hostonly.yaml
```

**Server02:**

```text
/etc/netplan/50-labnet.yaml
```

These permissions restrict file access to owner read and write operations.

Detailed configuration definitions, validation procedures, and remediation commands are documented in the [Netplan configuration reference](../configurations/netplan.md).

---

## Foundational Infrastructure Troubleshooting

The following activities were performed during infrastructure development and guided troubleshooting practice.

They are documented as foundational infrastructure experience rather than additional independently completed troubleshooting tickets.

### Hostname Resolution After Cloning

Server02 inherited an incorrect local hostname mapping from Server01:

```text
127.0.1.1 ubuntu-server01
```

This caused an SSH connection intended for Server01 to connect to Server02 itself.

The local hostname mapping was corrected to:

```text
127.0.1.1 ubuntu-server02
```

The intended remote hostname mapping was retained:

```text
192.168.50.10 ubuntu-server01
```

Subsequent SSH verification confirmed the expected remote hostname and internal IPv4 address.

This demonstrated the importance of verifying destination identity rather than assuming that successful authentication establishes a connection to the intended server.

### Missing Default Route

During external connectivity testing, Server01 returned:

```text
Network is unreachable
```

The directly connected routes remained present, but the default route was missing.

Inspection of the effective Netplan configuration identified a leftover troubleshooting file:

```text
99-ticket001.yaml
```

This file overrode the intended DHCP configuration on `enp0s3`, leaving the interface with a static IPv4 address but without its DHCP-provided default route.

The leftover configuration was moved out of `/etc/netplan/`.

Following configuration validation and application, the default route through `10.0.2.2` was restored.

Verification confirmed:

- DHCP configuration restored.
- Default route restored.
- External route selection restored.
- External IPv4 connectivity restored.
- External hostname connectivity restored.
- Internal server connectivity preserved.

This encounter was separate from the later dual-stack configuration cleanup.

### Controlled Virtual Network Link Failure

A controlled failure was introduced to Server02's internal virtual network link, preventing Server01 from establishing an SSH connection.

The investigation identified:

- Server01 interface, IPv4 addressing, and route selection were correct.
- Server01's neighbor entry for Server02 showed `FAILED`.
- Server02's internal interface was down.
- Server02's internal IPv4 address was missing.
- Persistent Netplan configuration remained correct.
- Server02's internal interface reported a carrier value of `0`.

After the virtual link was restored, the internal interface returned to an operational state and its IPv4 address was restored.

Subsequent verification confirmed:

| Verification | Result |
| --- | --- |
| Server02 internal interface | UP |
| Server02 internal IPv4 address | Restored |
| IPv4 ping | Successful |
| Neighbor entry | Valid / STALE |
| TCP/22 connectivity | Successful |
| SSH connection | Successful |

The original reported SSH connectivity problem was confirmed resolved.

---

## Dual-Stack Integration and Configuration Maintenance

The environment was enhanced with dual-stack IPv4/IPv6 connectivity on October 23, 2026.

During the enhancement, two Netplan configuration files defining the same internal interface on Server01 were identified:

```text
50-hostonly.yaml
60-hostonly.yaml
```

Inspection of the effective merged configuration confirmed that the intended IPv4 and IPv6 addresses were already present.

The redundant configuration file was renamed to `60-hostonly.yaml.disabled`, preserving the original file while removing it from active Netplan processing.

```bash
sudo mv /etc/netplan/60-hostonly.yaml \
  /etc/netplan/60-hostonly.yaml.disabled
```

The simplified configuration was validated using:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

Following acceptance of the configuration, IPv4 and IPv6 connectivity were successfully reverified.

This activity was completed as infrastructure configuration maintenance rather than remediation of a documented connectivity outage.

A separate reboot-persistence test following this specific cleanup was not documented.

---

## Infrastructure Verification

### Foundational Infrastructure Verification

The following results were established during the original infrastructure deployment and subsequent practical exercises.

| Verification | Documented Result |
| --- | --- |
| Internal network interface state | Passed |
| Persistent Netplan configuration | Verified |
| IPv4 connected routes | Verified |
| Destination-specific route selection | Verified |
| Internal and external network paths | Verified |
| IPv4 neighbor resolution | Verified |
| Bidirectional IPv4 ICMP connectivity | Passed |
| Bidirectional IPv4 SSH connectivity | Passed |
| Bidirectional Ed25519 SSH authentication | Passed |
| Local hostname resolution | Passed |
| IPv4 HTTP connectivity to Server02 | Passed |

These results represent documented verification activities performed during infrastructure development and do not imply that every test was repeated during the final dual-stack enhancement.

### Final Dual-Stack Verification

The following results were documented during the October 23, 2026, enhancement and configuration cleanup.

| Verification | Documented Result |
| --- | --- |
| Server01 internal interface | UP |
| Internal IPv4 and IPv6 addressing | Verified |
| Bidirectional IPv4 ICMP connectivity | Passed |
| Bidirectional IPv6 ICMP connectivity | Passed |
| Server01 to Server02 IPv4 ping | 4/4 replies, 0% loss |
| Server01 to Server02 IPv6 ping | 4/4 replies |
| IPv4 HTTP connectivity to Server02 | Passed |
| IPv6 HTTP connectivity to Server02 | HTTP/1.1 200 OK |
| IPv6 SSH connectivity | Not established |

### Documented Verification Commands

```bash
ip -br addr show enp0s8
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
curl -6 -v --max-time 5 http://[fd00:50::20]
```

For reusable command examples, quoting the IPv6 URL avoids potential shell globbing issues:

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

Interface state, IP addressing, routing, network reachability, and application availability were evaluated separately.

Successful connectivity in one address family does not establish successful connectivity in the other.

Similarly, successful ICMP or HTTP communication does not independently establish SSH availability.

---

## Security Configuration

The documented infrastructure security controls include:

- Dedicated internal network for private server-to-server communication.
- Separate Ed25519 SSH key pairs for each server.
- Restricted permissions on the specified Netplan configuration files.
- Active UFW firewall on Server02.
- Source-restricted IPv4 SSH and HTTP access.

### Verified Server02 Firewall Rules

| Protocol | Destination Port | Allowed Source |
| --- | --- | --- |
| IPv4 TCP | 22 (SSH) | 192.168.50.10 |
| IPv4 TCP | 80 (HTTP) | 192.168.50.10 |
| IPv6 TCP | 80 (HTTP) | Anywhere (IPv6) |

IPv6 HTTP connectivity was verified successfully. However, the IPv6 HTTP rule permits a broader source scope than the corresponding IPv4 rule.

No firewall configuration change was made during the final Netplan cleanup.

Restricting the IPv6 HTTP rule further would require a separate configuration change and subsequent verification.

The documented network segmentation and firewall configuration provide specific infrastructure security controls rather than proof of comprehensive system security.

Detailed service configuration and security verification are documented in [Network Services and Security](network-services-and-security.md).

---

## Technical Skills Demonstrated

- Multi-interface Linux networking.
- VirtualBox NAT and Internal Network configuration.
- Dual-stack IPv4/IPv6 configuration.
- Virtual network segmentation.
- Persistent Netplan configuration management.
- Destination-specific route and source-address selection.
- Directly connected and default-gateway communication.
- IPv4 neighbor-table and ARP investigation.
- Network-path and connectivity verification.
- SSH remote administration and public-key authentication.
- Hostname-resolution troubleshooting.
- Persistent network configuration conflict isolation.
- Virtual interface and carrier-state troubleshooting.
- Network service deployment and verification.
- Address-family-specific application verification.
- Host-based firewall configuration and rule-scope comparison.
- Structured, layered connectivity diagnostics.
- Configuration validation and post-change verification.

---

## Project Scope

This Linux environment operates independently of the Cisco Packet Tracer infrastructure.

It provides the underlying infrastructure for the separate Linux and Wireshark troubleshooting section of this repository.

### Separate Host-Only Capture Environment

A separate live Wireshark exercise used Server01's Host-Only IPv4 address:

```text
192.168.56.10
```

This exercise is distinct from the final Internal Network architecture using `192.168.50.0/24`.

The Host-Only address is not represented as an additional interface in the final topology because simultaneous configuration was not established by the source documentation.

### Activity Classification

| Activity | Status |
| --- | --- |
| Linux infrastructure deployment | Completed |
| Foundational infrastructure troubleshooting | Completed |
| Dual-stack infrastructure enhancement | Completed |
| Foundational Wireshark exercises | Documented separately |
| Guided Linux and Wireshark tickets | Documented separately |
| Six independent Linux and Wireshark tickets | Planned |

The historical infrastructure exercise `INC-LINUX-001` is excluded from the published troubleshooting ticket count.

The October 23 dual-stack enhancement and configuration cleanup are infrastructure maintenance activities and are not additional troubleshooting tickets.

---

## Documentation Sources

This document is based on the original Homelab 2 technical documentation:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

Documented configuration values, practical activities, verification results, and limitations are preserved from the original lab records.

---

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Netplan Configuration](../configurations/netplan.md)
- [Network Services and Security](network-services-and-security.md)
- [Linux Command Reference](command-reference.md)
