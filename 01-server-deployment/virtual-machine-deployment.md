# Ubuntu Server Virtual Machine Deployment

## Overview

This document describes the deployment of an Ubuntu Server virtual machine using Oracle VirtualBox as the foundation for a Linux system administration and troubleshooting environment.

The deployment included virtual machine configuration, operating system installation, Logical Volume Manager (LVM) storage configuration, persistent network configuration, and post-installation system verification.

Installation difficulties were addressed through an offline installation approach, followed by network configuration from the installed operating system.

A separate host-side virtualization issue affecting multi-vCPU operation was also investigated and resolved.

The resulting environment supported subsequent Linux system administration, remote administration, service management, and structured troubleshooting exercises.

## Deployment Objectives

- Deploy an Ubuntu Server virtual machine in Oracle VirtualBox.
- Establish a command-line Linux server administration environment.
- Configure virtual hardware and storage resources.
- Inspect the relationship between virtual disks, partitions, logical volumes, and filesystems.
- Troubleshoot operating system installation difficulties.
- Establish persistent network connectivity.
- Verify system resources and operational readiness.
- Establish a functional baseline for subsequent administration and troubleshooting exercises.

## Lab Environment

### Host and Virtualization Platform

| Component | Configuration |
| --- | --- |
| Host operating system | Windows 10 |
| Virtualization platform | Oracle VirtualBox 7.2.14 |
| Remote administration client | Windows PowerShell |
| Environment type | Local virtualized homelab |
| Lab period | August–September 2026 |

### Virtual Machine Configuration

| Component | Configuration |
| --- | --- |
| Virtual machine name | Ubuntu-Server01 |
| Guest operating system | Ubuntu Server 24.04 LTS |
| Initial operational CPU allocation | 1 vCPU |
| Final operational CPU allocation | 2 vCPUs |
| Final memory allocation | 3 GB RAM |
| Virtual disk capacity | 30 GB |
| Storage management | LVM |
| Network adapter mode | NAT |
| Linux network interface | `enp0s3` |
| IPv4 configuration | DHCP |
| Assigned IPv4 address | `10.0.2.15/24` |
| Default gateway | `10.0.2.2` |

The virtual machine initially operated with one virtual CPU due to a host-side virtualization issue. Two-vCPU operation was subsequently restored following investigation and remediation of the Windows virtualization environment.

## Virtual Machine Architecture

```mermaid
flowchart TD
    A["Windows 10 Host"]
    B["Oracle VirtualBox 7.2.14"]
    C["Ubuntu-Server01"]
    D["Ubuntu Server 24.04 LTS"]
    E["Virtual Hardware"]
    F["2 vCPUs"]
    G["3 GB RAM"]
    H["30 GB Virtual Disk"]
    I["NAT Network Adapter"]
    J["LVM Storage"]
    K["enp0s3"]

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
    E --> G
    E --> H
    E --> I
    H --> J
    I --> K
```

The architecture represents the documented final virtual machine configuration following successful deployment and virtualization troubleshooting.

## Ubuntu Server Installation

### Operating System Selection

Ubuntu Server was selected instead of a desktop Linux distribution because the lab focused on command-line server administration and troubleshooting.

The server environment provided a foundation for practicing:

- Linux command-line administration.
- Network configuration and diagnostics.
- System resource inspection.
- User and group administration.
- Filesystem and permission management.
- Process and service administration.
- Remote administration through SSH.
- System and application log analysis.
- Scheduled task administration.

### Virtual Machine Preparation

A dedicated virtual machine named `Ubuntu-Server01` was created in Oracle VirtualBox.

A 30 GB virtual disk was assigned to the virtual machine, and the virtual network adapter was configured to use NAT.

NAT allowed the guest operating system to communicate with external network resources through the host's network connectivity without requiring a directly bridged connection to the physical network.

Ubuntu Server was then installed within the virtual machine.

## Installation Troubleshooting

### Initial Symptoms

During the initial installation attempts, the Ubuntu installer repeatedly became stuck while loading components and reading package information.

The installer also experienced difficulties while attempting to use the Ubuntu package mirror.

Although networking appeared partially functional during troubleshooting, the installation process remained unreliable.

### Troubleshooting Approach

Rather than repeatedly restarting the same unsuccessful installation process, the deployment approach was changed to reduce reliance on external package repository access.

The observed installation difficulties suggested that completing the base operating system installation without depending on the external package mirror was a reasonable alternative.

### Corrective Action

Ubuntu Server was installed using an offline installation approach.

This allowed the base operating system installation to complete without requiring successful access to the external package mirror during setup.

Following installation, networking was configured directly from the installed Ubuntu Server operating system.

### Documented Result

The offline installation approach successfully allowed the operating system deployment to complete.

The server was subsequently configured with persistent network connectivity and used for the remaining Linux administration exercises.

The successful workaround established that external package mirror access was not required to complete the selected base installation procedure.

However, the available documentation does not establish the exact underlying cause of the original installation failure. The package mirror difficulties are therefore documented as observed symptoms rather than a conclusively verified root cause.

## Virtualization Compatibility and Recovery

### Multi-vCPU Boot Issue

During deployment, Ubuntu Server operated successfully with one virtual CPU but experienced boot failures or unreliable behavior when configured with two virtual CPUs.

Investigation included inspection of the VirtualBox environment, VirtualBox logs, and the Windows host virtualization configuration.

The investigation identified interference involving the Microsoft hypervisor/VBS environment and VirtualBox's hardware virtualization access on the tested host.

The Windows hypervisor configuration was changed, the host was rebooted, and the virtual machine was restored to two virtual CPUs.

Ubuntu Server subsequently booted successfully.

The result was verified using:

```bash
nproc
```

Documented result:

```text
2
```

This confirmed that two processing units were available to the command within the guest operating system, consistent with the restored two-vCPU configuration.

The finding applies to the tested host configuration and does not establish that VirtualBox is universally incompatible with the Microsoft hypervisor or VBS.

### Host Functionality Tradeoff

Changing the Windows hypervisor configuration affected WSL2 functionality.

The decision was made to prioritize VirtualBox for the current Linux homelab environment.

This demonstrated that virtualization-related configuration changes can affect other applications and platform capabilities that depend on the Windows virtualization stack.

### Extension Pack Compatibility

A version mismatch was also identified between Oracle VirtualBox and its installed Extension Pack.

The mismatched Extension Pack was removed and replaced with a version matching the installed VirtualBox release.

This demonstrated the importance of checking compatibility between a virtualization platform and its associated extensions.

The Extension Pack mismatch was an additional compatibility issue. It was not independently established as the cause of the multi-vCPU boot failure.

## Storage Configuration

### Logical Volume Manager

During installation, Ubuntu configured the virtual disk using Logical Volume Manager (LVM).

The resulting storage architecture demonstrated that the total virtual disk capacity does not necessarily equal the capacity immediately allocated to the root filesystem.

LVM organizes storage through physical volumes, volume groups, and logical volumes, allowing logical storage allocation to be managed separately from the underlying storage devices.

### Documented Storage Layout

| Storage component | Approximate capacity |
| --- | ---: |
| Virtual disk | 30 GB |
| LVM partition (`/dev/sda3`) | 28 GB |
| Volume group (`ubuntu-vg`) | 28 GB |
| Logical volume (`ubuntu-lv`) | 14 GB |
| Unallocated volume group capacity | 14 GB |

The capacities above are approximate values recorded in the original lab documentation. They are not exact measurements reconstructed from raw command output.

### LVM Storage Architecture

```mermaid
flowchart TD
    A["Virtual Disk - 30 GB"]
    B["/dev/sda3 - Approximately 28 GB"]
    C["LVM Physical Volume"]
    D["ubuntu-vg - Approximately 28 GB"]
    E["ubuntu-lv - Approximately 14 GB"]
    F["Unallocated VG Capacity - Approximately 14 GB"]
    G["Root Filesystem /"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
```

The diagram represents the documented LVM allocation rather than a complete partition inventory.

Unallocated volume group capacity is distinct from available space within an existing filesystem.

To make additional volume group capacity available to the root filesystem, the logical volume and its filesystem would need to be expanded appropriately.

### Storage Verification

The following commands were used to inspect the storage configuration:

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

| Command | Verification purpose |
| --- | --- |
| `lsblk` | Inspect block devices, partitions, logical volumes, and mount points. |
| `df -h` | Inspect mounted filesystem capacity and utilization. |
| `sudo pvs` | Inspect LVM physical volumes. |
| `sudo vgs` | Inspect volume groups and available allocation capacity. |
| `sudo lvs` | Inspect logical volumes and their allocated capacity. |

Using these commands together provided visibility into both the underlying storage architecture and the capacity available to mounted filesystems.

## Network Architecture

The virtual machine used VirtualBox NAT networking.

```mermaid
flowchart TD
    A["Ubuntu-Server01"]
    B["enp0s3 - 10.0.2.15/24"]
    C["VirtualBox NAT Gateway - 10.0.2.2"]
    D["Windows Host / Physical Network"]
    E["Internet"]

    A --> B
    B --> C
    C --> D
    D --> E
```

The guest operating system received its IPv4 configuration through DHCP.

Following the offline installation, persistent network configuration was established using Netplan.

### Network Configuration Summary

| Parameter | Documented value |
| --- | --- |
| Network interface | `enp0s3` |
| Address assignment | DHCP |
| IPv4 address | `10.0.2.15` |
| Network prefix | `/24` |
| Default gateway | `10.0.2.2` |
| Network mode | VirtualBox NAT |
| Persistent configuration | Netplan |

The assigned IPv4 address represents the documented DHCP lease rather than a manually configured static address.

### Persistent Network Configuration

The network interface was identified and inspected using:

```bash
ip link
ip addr
```

A Netplan configuration was created for `enp0s3` using DHCP.

The following YAML reconstructs the documented interface configuration. It is not a verbatim export of the original configuration file.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

The documented configuration procedure involved generating and applying the Netplan configuration.

The corresponding standard Netplan commands are:

```bash
sudo netplan generate
sudo netplan apply
```

After the configuration was applied, the interface successfully received the documented IPv4 address and network prefix.

The network configuration was subsequently verified following a system reboot.

This established that the configuration was persistent rather than dependent on temporary runtime interface settings.

## Post-Installation Verification

Following deployment, the operating system, virtual hardware, storage configuration, and network connectivity were inspected to establish a functional system baseline.

### System Identification

```bash
hostnamectl
```

This command was used to inspect system identification information, including the hostname, operating system, kernel, architecture, and virtualization environment.

System identification helped establish that subsequent administrative operations were being performed on the intended server.

### CPU Verification

```bash
lscpu
nproc
```

The `lscpu` command was used to inspect CPU architecture and the processors visible to the guest operating system.

The `nproc` command was used following remediation of the host virtualization issue to verify that two processing units were available.

### Memory Verification

```bash
free -h
```

This command was used to inspect memory and swap utilization in human-readable units.

Particular attention was given to available memory rather than interpreting the free memory column alone.

Available memory provides an estimate of memory that can be used by additional applications without requiring swapping.

### Storage Verification

The virtual disk, partition structure, LVM allocation, and mounted filesystem capacity were inspected using the storage verification commands documented in the Storage Configuration section.

This established the initial storage baseline for subsequent capacity-related administration and troubleshooting exercises.

### Network Interface and Routing Verification

```bash
ip link
ip addr
ip route
```

These commands were used to inspect:

- Network interface availability and state.
- Assigned IPv4 configuration.
- Local network configuration.
- Default routing information.

The documented network configuration included:

- Interface: `enp0s3`
- IPv4 address: `10.0.2.15/24`
- Default gateway: `10.0.2.2`

The default route established a configured forwarding path for destinations outside the local subnet. Actual reachability was verified separately.

### Gateway Connectivity Verification

```bash
ping -c 4 10.0.2.2
```

Successful responses established connectivity between the Ubuntu Server virtual machine and the VirtualBox NAT gateway.

### External IPv4 Connectivity Verification

```bash
ping -c 4 8.8.8.8
```

Successful responses established external IPv4 connectivity to the tested destination without relying on hostname resolution.

This helped distinguish basic IP connectivity from DNS-related problems.

Successful ICMP connectivity to this destination did not independently establish that every external destination, protocol, or application was reachable.

### DNS Verification

```bash
resolvectl status
resolvectl query google.com
```

These commands were used to inspect DNS resolver configuration and test hostname resolution.

The source also records successful hostname-based connectivity testing following external IPv4 connectivity verification.

DNS verification was performed separately from basic IP connectivity testing to support a structured network troubleshooting methodology.

### Network Verification Sequence

```mermaid
flowchart TD
    A["Verify Network Interface"]
    B["Verify IP Address"]
    C["Verify Default Route"]
    D["Test Gateway Connectivity"]
    E["Test External IPv4 Connectivity"]
    F["Verify DNS and Hostname Connectivity"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

The sequence established a structured approach to isolating network failures instead of immediately assuming that a connectivity problem was caused by DNS.

### Performance Baseline

```bash
top
uptime
```

These commands were used to inspect system activity and establish an initial performance baseline.

The inspection included:

- CPU idle percentage.
- Available memory.
- Swap utilization.
- System load averages.
- Running and sleeping process states.
- Processes consuming CPU or memory resources.

System load averages were considered separately from CPU utilization because Linux load averages include runnable tasks and tasks in uninterruptible sleep.

Swap utilization was also inspected as part of the baseline rather than treated as independent proof of active memory pressure.

The baseline provided a reference for subsequent system performance investigations.

## Deployment Verification Summary

| Verification area | Documented result |
| --- | --- |
| Ubuntu Server installation | Successful |
| Virtual machine boot | Successful |
| Final two-vCPU operation | Verified using `nproc` |
| Final memory allocation | Documented as 3 GB |
| Extension Pack version mismatch | Corrected |
| Virtual disk recognition | Verified |
| LVM storage configuration | Inspected |
| Root filesystem availability | Verified |
| Network interface recognition | Verified |
| DHCP address assignment | Successful |
| Default gateway configuration | Verified |
| Gateway connectivity | Successful |
| External IPv4 connectivity | Successful to the tested destination |
| DNS resolution | Successful |
| Persistent network configuration | Verified following reboot |
| System resource baseline | Established |

## Technical Considerations

### Installation Dependency Isolation

The installation issue demonstrated the value of changing a deployment approach when the original procedure repeatedly fails.

Reducing reliance on external package repositories allowed the base operating system installation to complete.

The successful workaround did not independently establish the exact cause of the original installation difficulties.

### Virtualization Troubleshooting

The multi-vCPU boot issue demonstrated that symptoms observed within a virtual machine can originate from the virtualization platform or host operating system.

Investigating the complete virtualization stack helped avoid incorrectly treating the issue as an Ubuntu CPU limitation.

The WSL2 functionality tradeoff also demonstrated the importance of evaluating dependencies before changing host virtualization settings.

### Storage Allocation

The LVM configuration demonstrated the distinction between:

- Total virtual disk capacity.
- Partition capacity.
- Physical volume capacity.
- Volume group capacity.
- Logical volume allocation.
- Mounted filesystem capacity.

Understanding these relationships is important when investigating storage utilization and capacity-related incidents.

### Network Persistence

Successful network connectivity immediately following configuration does not independently establish persistence.

The documented reboot verification established that the Netplan configuration was retained and that networking remained functional following system startup.

## Supplementary Security Considerations

### Network Exposure

The virtual machine was deployed using NAT networking rather than a directly bridged connection.

NAT generally limits unsolicited inbound connections to the guest unless additional access mechanisms, such as port forwarding, are configured.

NAT should not be treated as a replacement for host-based firewall rules, secure service configuration, or appropriate access controls.

### Operating System Updates

An offline installation does not establish that the operating system contains all available security updates.

Package availability and update status should be evaluated after network connectivity has been established.

### Host Virtualization Security

Changes involving the Microsoft hypervisor or VBS can affect host security capabilities and applications that depend on virtualization.

Such changes should be evaluated against operational requirements, security requirements, and application dependencies before implementation outside a controlled lab environment.

These considerations describe the security implications of the deployment architecture and troubleshooting decisions rather than additional security controls verified during this deployment exercise.

## Technical Skills Demonstrated

- Ubuntu Server deployment.
- Oracle VirtualBox administration.
- Virtual machine hardware configuration.
- Operating system installation troubleshooting.
- Deployment dependency isolation.
- Host virtualization troubleshooting.
- Virtualization component compatibility verification.
- LVM storage architecture inspection.
- Linux filesystem capacity inspection.
- Linux network interface configuration.
- DHCP and routing verification.
- Gateway and external IPv4 connectivity testing.
- DNS resolver inspection.
- Persistent network configuration verification.
- Linux system identification.
- CPU and memory resource inspection.
- System performance baseline establishment.
- Structured troubleshooting and post-resolution verification.

## Documentation and Evidence

This document is based on the original written Homelab 1 implementation and troubleshooting records.

The configuration tables, commands, and documented results represent the recorded lab environment and activities.

The Mermaid diagrams and Netplan YAML are reconstructed technical representations of the documented environment rather than captured screenshots or verbatim configuration exports.

Dedicated screenshots and raw terminal-output captures are not available for this deployment exercise.

Verification statements therefore reflect the recorded lab results rather than independently reproduced command output.

## Final Status

Ubuntu-Server01 was successfully deployed and established as a functional Linux server administration environment.

The final configuration supported two virtual CPUs, 3 GB RAM, LVM-based storage, and persistent NAT-based network connectivity.

The completed deployment provided the foundation for subsequent exercises involving system administration, storage management, networking, remote administration, service management, log analysis, and structured incident troubleshooting.
