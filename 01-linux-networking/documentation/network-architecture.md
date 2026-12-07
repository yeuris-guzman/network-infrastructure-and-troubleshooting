# Linux Network Architecture

## Overview

A multi-server Linux environment designed to develop practical skills in network infrastructure, remote administration, network services, security configuration, packet analysis, and connectivity troubleshooting.

The environment consists of two Ubuntu Server virtual machines with dedicated internal network interfaces and external connectivity through VirtualBox NAT.

Ubuntu-Server02 was deployed as a full clone of Ubuntu-Server01 and configured with a unique hostname and network identity.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 10 Pro |
| Virtualization Platform | Oracle VirtualBox |
| Guest Operating System | Ubuntu Server |
| Virtual Machines | Ubuntu-Server01 and Ubuntu-Server02 |
| Administrative Account | labadmin |
| Internal Network | labnet |
| Internal IPv4 Network | 192.168.50.0/24 |
| Internal IPv6 Network | fd00:50::/64 |
| Network Configuration | Netplan |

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

Each virtual machine uses two network interfaces:

- A VirtualBox NAT interface for external connectivity.
- An Internal Network interface for private server-to-server communication.

The shared Internal Network, named `labnet`, provides a dedicated communication segment between the two virtual machines.

The NAT adapters use standard VirtualBox NAT mode rather than the separate NAT Network mode.

The topology represents the documented Linux infrastructure following the dual-stack IPv4 and IPv6 integration.

---

## Network Interface Configuration

| Server | Interface | Network Mode | Purpose |
|---|---|---|---|
| Ubuntu-Server01 | enp0s3 | NAT | External connectivity |
| Ubuntu-Server01 | enp0s8 | Internal Network | Private server communication |
| Ubuntu-Server02 | enp0s3 | NAT | External connectivity |
| Ubuntu-Server02 | enp0s8 | Internal Network | Private server communication |

### Internal IP Addressing

| Server | Internal IPv4 Address | Internal IPv6 Address |
|---|---|---|
| Ubuntu-Server01 | 192.168.50.10/24 | fd00:50::10/64 |
| Ubuntu-Server02 | 192.168.50.20/24 | fd00:50::20/64 |

- NAT interfaces obtain IPv4 configuration through DHCP.
- Internal interfaces use persistent static IPv4 and IPv6 addresses configured through Netplan.
- Both servers share the directly connected internal IPv4 and IPv6 networks.
- Internal interfaces do not require a default gateway to communicate with each other.
- Internal IPv6 addresses are Unique Local Addresses (ULA).

The internal IPv6 addresses are intended for private communication and are not publicly routed addresses.

### Observed Server01 NAT Configuration

| Parameter | Observed Value |
|---|---|
| Interface | enp0s3 |
| IPv4 Address | 10.0.2.15/24 |
| Default Gateway | 10.0.2.2 |
| Address Assignment | DHCP |

These values were observed during Server01 routing and connectivity verification.

### DNS Configuration

The following DNS configuration was observed on Server01 during the original DNS investigation:

| Parameter | Observed Value |
|---|---|
| DNS Management | systemd-resolved |
| Upstream IPv4 DNS Server | 10.0.2.3 |
| DNS Interface | enp0s3 |

The internal `enp0s8` interface remained dedicated to private lab communication and did not provide a separate DNS server.

---

## Routing and Network Path Selection

Destination-specific routing decisions were examined on Server01 to determine the selected outgoing interface, source IPv4 address, and next hop.

### Verified Routing Decisions

| Destination | Outgoing Interface | Source IPv4 Address | Next Hop |
|---|---|---|---|
| 192.168.50.20 | enp0s8 | 192.168.50.10 | Directly connected |
| 10.0.2.2 | enp0s3 | 10.0.2.15 | Directly connected |
| 8.8.8.8 | enp0s3 | 10.0.2.15 | 10.0.2.2 |

### Diagnostic Commands

```bash
ip route
ip route get 192.168.50.20
ip route get 10.0.2.2
ip route get 8.8.8.8
```

The routing investigation demonstrated how Linux selects an outgoing interface, source address, and next hop according to the destination and applicable routing configuration.

### Internal and External Network Paths

`tracepath` was used to compare internal and external network paths.

- Internal traffic reached Server02 directly through `labnet`.
- External traffic used the VirtualBox NAT gateway at `10.0.2.2` as its first hop.

A valid IP address does not independently establish that a usable route exists toward a destination.

Route selection and actual network reachability must be verified separately.

---

## Neighbor Resolution

Linux neighbor tables were examined to understand the relationship between IP addressing and Ethernet communication.

The investigation confirmed IPv4-to-MAC address mappings between Server01 and Server02.

### Observed Neighbor States

| State | Meaning |
|---|---|
| STALE | A mapping exists without recent reachability confirmation |
| REACHABLE | Neighbor reachability has recently been confirmed |
| DELAY | Reachability confirmation is temporarily deferred before probing |
| FAILED | Neighbor resolution or reachability confirmation has failed |

A `STALE` neighbor entry is not inherently a connectivity fault.

Traffic generated between the servers demonstrated changes in neighbor reachability state.

ARP traffic was also observed using tcpdump on the internal `enp0s8` interface.

### Address-Family Differences

| Address Family | Neighbor Resolution Mechanism |
|---|---|
| IPv4 | Address Resolution Protocol (ARP) |
| IPv6 | ICMPv6 Neighbor Discovery |

IPv4 and IPv6 neighbor resolution use different mechanisms and must be considered independently during troubleshooting.

Detailed packet analysis is documented in the separate Linux and Wireshark troubleshooting section.

---

## Network Services and Tools

| Service or Tool | Purpose |
|---|---|
| Netplan | Persistent network configuration |
| iproute2 | Interface, route, and neighbor inspection |
| OpenSSH | Secure remote administration |
| Ed25519 SSH Keys | Public-key authentication |
| SCP | Secure file transfer |
| rsync | File synchronization |
| Nginx | HTTP service deployment and verification |
| systemd-resolved | DNS resolution |
| /etc/hosts | Local hostname resolution |
| UFW | Host-based firewall management |
| tracepath | Network-path investigation |
| Netcat | TCP connectivity diagnostics |
| curl | HTTP functionality verification |
| tcpdump | Command-line packet capture and analysis |
| Wireshark | Graphical packet analysis |

Detailed service configuration, security controls, and administrative procedures are documented in the [Network Services and Security](network-services-and-security.md) reference.

---

## Persistent Network Configuration

The final documented dual-stack configuration uses the following Netplan files:

| Server | NAT Configuration | Internal Configuration |
|---|---|---|
| Ubuntu-Server01 | 01-netcfg.yaml | 50-hostonly.yaml |
| Ubuntu-Server02 | 01-netcfg.yaml | 50-labnet.yaml |

Configuration files are maintained under:

```text
/etc/netplan/
```

Although Server01's internal configuration file is named `50-hostonly.yaml`, the documented VirtualBox network mode is Internal Network, not Host-Only.

The historical filename does not determine the VirtualBox network attachment mode.

### Configuration File Permissions

Netplan YAML file permissions were restricted to mode `600` during the documented dual-stack configuration activity.

These permissions restrict file access to owner read and write operations.

Detailed configuration definitions, validation procedures, and remediation commands are documented in the [Netplan Configuration](../configurations/netplan.md) reference.

---

## Foundational Infrastructure Troubleshooting

The following troubleshooting activities were performed during infrastructure development and controlled lab practice.

They demonstrate foundational troubleshooting experience and are not counted as additional independent troubleshooting tickets.

### Hostname Resolution After Cloning

During Server02-to-Server01 SSH testing, authentication succeeded, but post-login verification unexpectedly identified Server02 rather than Server01.

Investigation identified an inherited local hostname mapping in Server02's `/etc/hosts` file:

```text
127.0.1.1 ubuntu-server01
```

Server02 therefore associated the intended remote hostname with its own loopback address in addition to the intended internal IPv4 mapping.

The inherited entry was corrected to:

```text
127.0.1.1 ubuntu-server02
```

The intended remote hostname mapping was retained:

```text
192.168.50.10 ubuntu-server01
```

Name resolution was revalidated before reconnecting.

Subsequent SSH verification confirmed:

| Verification | Result |
|---|---|
| Remote Hostname | ubuntu-server01 |
| Remote Internal IPv4 Address | 192.168.50.10 |
| SSH Connectivity | Successful |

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

The effective configuration was rechecked and returned to the intended state:

| Interface | Restored Configuration |
|---|---|
| enp0s3 | DHCP IPv4 |
| enp0s8 | Static 192.168.50.10/24 |

Following configuration validation and application, the default route through `10.0.2.2` was restored.

Verification confirmed:

- DHCP configuration restored.
- Default route restored.
- External route selection restored.
- External IPv4 connectivity restored.
- External hostname connectivity restored.
- Internal server connectivity preserved.

This troubleshooting encounter was separate from the later dual-stack configuration cleanup.

### Controlled Virtual Network Link Failure

A controlled failure was introduced to Server02's internal virtual network link, preventing Server01 from establishing an SSH connection.

The investigation identified:

- Server01's internal interface was operational.
- Server01's internal IPv4 address was present.
- Server01 selected the correct route toward Server02.
- Server01's neighbor entry for Server02 showed `FAILED`.
- Server02's internal interface was down.
- Server02's internal IPv4 address was missing.
- Server02's persistent Netplan configuration remained correct.
- Server02's internal interface reported a carrier value of `0`.

After the virtual network link was restored, the internal interface returned to an operational state and its IPv4 address was restored.

Subsequent verification confirmed:

| Verification | Result |
|---|---|
| Server02 Internal Interface | UP |
| Server02 Internal IPv4 Address | Restored |
| IPv4 Ping | Successful |
| Neighbor Resolution | Restored |
| TCP/22 Connectivity | Successful |
| SSH Connectivity | Successful |

The controlled SSH connectivity problem was resolved.

This exercise demonstrated how a virtual network link failure can affect interface addressing, neighbor resolution, transport connectivity, and application availability.

---

## Dual-Stack Integration and Configuration Maintenance

On October 23, 2026, the internal Linux network was enhanced with persistent IPv6 addressing alongside its existing IPv4 configuration.

This was a historical infrastructure enhancement following INC-LINUX-001 and is not counted as an additional published troubleshooting ticket.

### Dual-Stack Addressing

| Server | IPv4 Address | IPv6 Address |
|---|---|---|
| Ubuntu-Server01 | 192.168.50.10/24 | fd00:50::10/64 |
| Ubuntu-Server02 | 192.168.50.20/24 | fd00:50::20/64 |

Both servers retained their NAT interfaces for external connectivity and their internal interfaces for direct private communication.

### Redundant Netplan Configuration

Server01 contained two Netplan files defining the same internal interface:

```text
50-hostonly.yaml
60-hostonly.yaml
```

Inspection of the effective merged configuration confirmed that the intended IPv4 and IPv6 addresses were present.

The redundant configuration file was renamed rather than deleted:

```bash
sudo mv /etc/netplan/60-hostonly.yaml /etc/netplan/60-hostonly.yaml.disabled
```

The simplified configuration was validated and applied using:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

The configuration was accepted after validation.

Renaming the redundant file preserved the original configuration as a backup while preventing it from being processed as an active Netplan YAML file.

### Post-Configuration Verification

The original lab documentation confirms the following results:

| Verification | Result |
|---|---|
| Bidirectional IPv4 ICMP | Successful |
| Bidirectional IPv6 ICMP | Successful |
| Server01-to-Server02 IPv4 Ping | 4/4 replies, 0% packet loss |
| Server01-to-Server02 IPv6 Ping | 4/4 replies |
| Server01 Internal Interface | UP |
| Server01 Internal IPv4 Address | Present |
| Server01 Internal IPv6 Address | Present |
| IPv4 HTTP Connectivity | Successful |
| IPv6 HTTP Connectivity | HTTP/1.1 200 OK |

The documented post-cleanup verification commands included:

```bash
ip -br addr show enp0s8
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
curl -6 -v --max-time 5 http://[fd00:50::20]
```

The results confirmed that internal IPv4 and IPv6 connectivity remained operational following the Netplan cleanup.

---

## Network Security Considerations

UFW was active on Server02 during the documented dual-stack verification.

The following firewall access rules were observed:

| Address Family | Service | Permitted Source |
|---|---|---|
| IPv4 | SSH — TCP/22 | 192.168.50.10 |
| IPv4 | HTTP — TCP/80 | 192.168.50.10 |
| IPv6 | HTTP — TCP/80 | Anywhere (v6) |

The IPv6 HTTP rule was broader than the source-restricted IPv4 HTTP rule.

No firewall rule modification was performed as part of the documented dual-stack configuration cleanup.

IPv6 HTTP connectivity was verified successfully.

IPv6 SSH connectivity was not established by these tests.

These observations demonstrate why IPv4 and IPv6 firewall policies must be evaluated independently when deploying dual-stack infrastructure.

The firewall rules above represent the documented configuration at the time of the October 23 dual-stack verification rather than a claim about every subsequent troubleshooting configuration.

---

## Troubleshooting Methodology

The Linux infrastructure provides a practical environment for investigating connectivity failures using a structured approach:

1. Verify IP addressing and interface configuration.
2. Inspect interface operational state.
3. Verify route selection and default gateway configuration.
4. Inspect neighbor resolution.
5. Test network-layer reachability.
6. Inspect firewall policy and destination service listeners.
7. Test transport-layer connectivity.
8. Verify application functionality and destination identity.
9. Use packet captures and system logs when additional evidence is required.
10. Validate connectivity after remediation.

This methodology provides a general troubleshooting framework for the environment.

The exact investigation sequence and commands used during individual troubleshooting tickets are documented separately.

---

## Skills Demonstrated

- Multi-server Linux infrastructure deployment.
- VirtualBox virtual network configuration.
- NAT and Internal Network configuration.
- Persistent static IPv4 addressing.
- DHCP-based external IPv4 configuration.
- Dual-stack IPv4 and IPv6 integration.
- Netplan configuration and validation.
- Routing table inspection.
- Destination-specific route analysis.
- Default gateway troubleshooting.
- ARP and neighbor table analysis.
- Local hostname resolution troubleshooting.
- SSH remote administration.
- Virtual network link troubleshooting.
- HTTP service connectivity verification.
- IPv4 and IPv6 firewall policy interpretation.
- Configuration backup and maintenance.
- Structured network troubleshooting.
- Post-remediation verification.
- Technical infrastructure documentation.

---

## Source Documentation

This architecture reference is based on the original Homelab 2 Linux documentation:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The documented configuration, troubleshooting activities, and verification results represent work performed within the controlled homelab environment.

---

## Status

**Infrastructure Status:** Completed

**IPv4 Internal Connectivity:** Verified

**IPv6 Internal Connectivity:** Verified

**External IPv4 Connectivity:** Verified

**SSH Remote Administration:** Verified over IPv4

**HTTP Service Connectivity:** Verified over IPv4 and IPv6

**Persistent Network Configuration:** Configured and validated

This infrastructure provides the foundation for the Linux and Wireshark packet analysis exercises and subsequent guided and independent troubleshooting tickets.
