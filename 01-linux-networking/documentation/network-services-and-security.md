# Network Services and Security

## Overview

This document describes the network services, remote administration capabilities, host-based security controls, and service troubleshooting activities implemented within the multi-server Linux homelab.

The environment consists of two Ubuntu Server virtual machines communicating across the private VirtualBox Internal Network named `labnet`.

The lab focuses on deploying services, verifying functionality, restricting unnecessary access, investigating connectivity failures, and validating configuration changes.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | Oracle VirtualBox |
| Management Server | Ubuntu-Server01 |
| Managed Server | Ubuntu-Server02 |
| Server01 Internal IPv4 | 192.168.50.10/24 |
| Server02 Internal IPv4 | 192.168.50.20/24 |
| Server01 Internal IPv6 | fd00:50::10/64 |
| Server02 Internal IPv6 | fd00:50::20/64 |
| Administrative Account | labadmin |
| Internal Network | labnet |

The documented service configurations represent different stages of infrastructure development and security hardening.

Temporary configurations introduced during troubleshooting exercises are distinguished from the established service baseline.

---

## SSH Remote Administration

Bidirectional SSH connectivity was established between Ubuntu-Server01 and Ubuntu-Server02 across the private internal IPv4 network.

### Hostname-Based Administration

Local hostname resolution was configured through `/etc/hosts`, allowing SSH connections using hostnames rather than relying exclusively on IP addresses.

Documented connection commands:

```bash
ssh labadmin@ubuntu-server02
ssh labadmin@ubuntu-server01
```

Remote sessions were verified using:

- Remote hostname.
- Logged-in username.
- Network interface configuration.
- Internal IPv4 address.

During initial configuration, an inherited hostname mapping on Server02 caused an SSH connection intended for Server01 to connect back to Server02.

The incorrect loopback hostname entry was corrected, name resolution was revalidated, and the intended remote connection was successfully established.

This demonstrated the importance of verifying remote system identity after authentication.

---

## SSH Public-Key Authentication

Bidirectional Ed25519 SSH public-key authentication was configured between both servers.

Each server maintained its own key pair, with the public key distributed to the remote account's `authorized_keys` file.

Representative key-management commands:

```bash
ssh-keygen -t ed25519
ssh-copy-id labadmin@ubuntu-server02
ssh -v labadmin@ubuntu-server02
```

SSH verbose diagnostics were used to confirm successful public-key authentication.

The private keys remained on their respective systems.

### Remote Command Execution

Server01 was used as a management point to execute commands remotely on Server02 without maintaining an interactive shell.

Remote administration activities included:

- Hostname and uptime verification.
- Memory utilization inspection.
- Filesystem capacity inspection.
- Network interface and routing inspection.
- SSH service verification.
- TCP/22 listener verification.
- Remote file creation, modification, and content verification.

Representative remote command:

```bash
ssh labadmin@ubuntu-server02 "ip -br addr"
```

### Privileged Remote Administration

Administrative authorization boundaries were tested by attempting to modify `/etc/` using the standard privileges of the `labadmin` account.

The operation returned:

```text
Permission denied
```

The operation was repeated using sudo through an SSH pseudo-terminal.

The privileged operation succeeded and created a root-owned file.

The temporary file was subsequently removed, and its removal was verified.

Representative command syntax:

```bash
ssh -t labadmin@ubuntu-server02 "sudo command"
```

The word `command` represents the authorized administrative operation to be executed.

This demonstrated the distinction between remote authentication and authorization to perform privileged operations.

---

## SSH Security Hardening

OpenSSH was hardened on Server02 to restrict direct root access and password-based SSH authentication.

Existing public-key authentication was verified before password authentication was disabled.

### Configuration Precedence Troubleshooting

The administrator-created SSH hardening configuration was initially stored as:

```text
/etc/ssh/sshd_config.d/99-lab-hardening.conf
```

The cloud-init configuration file contained:

```text
PasswordAuthentication yes
```

The custom hardening file contained:

```text
PasswordAuthentication no
```

The effective SSH configuration continued to report password authentication as enabled because the conflicting cloud-init directive was processed first.

The custom configuration file was renamed to:

```text
/etc/ssh/sshd_config.d/00-lab-hardening.conf
```

This allowed the administrator-controlled configuration to be processed before:

```text
/etc/ssh/sshd_config.d/50-cloud-init.conf
```

For most OpenSSH server configuration directives, the first obtained value is used. Configuration ordering must therefore be considered when investigating conflicting settings.

### Verified SSH Configuration

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

| Security Setting | Documented Result |
|---|---|
| Direct Root SSH Login | Disabled |
| SSH Password Authentication | Disabled |
| SSH Public-Key Authentication | Enabled |
| Privileged Administration | Authorized through sudo |

### Configuration Inspection and Validation

The Linux Command Reference documents the following diagnostic commands:

```bash
grep -n '^[[:space:]]*Include' /etc/ssh/sshd_config
ls -1 /etc/ssh/sshd_config.d/
sudo grep -Rni '^[[:space:]]*PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
sudo sshd -t
sudo sshd -T
```

| Command | Purpose |
|---|---|
| `grep` | Identify active configuration directives and conflicting settings |
| `ls -1` | Inspect SSH configuration filenames and ordering |
| `sudo sshd -t` | Validate SSH configuration syntax and key sanity |
| `sudo sshd -T` | Display effective SSH server configuration |

The configuration was validated before the SSH service was reloaded.

```bash
sudo systemctl reload ssh
```

A new SSH connection from Server01 successfully authenticated using the existing SSH key.

The effective authentication settings were verified rather than relying exclusively on the contents of an individual configuration file.

Disabling password authentication does not independently establish that every other authentication method is disabled.

Successful public-key authentication was verified through the documented SSH diagnostics.

---

## Secure File Transfer and Synchronization

SCP and rsync were used to transfer files and synchronize directory contents between the Linux servers using SSH authentication.

| Tool | Purpose |
|---|---|
| SCP | Secure file and directory copying |
| rsync | Efficient file and directory synchronization |

Representative command syntax:

```bash
scp file.txt labadmin@ubuntu-server02:~/
scp -r directory/ labadmin@ubuntu-server02:~/
rsync -av source/ labadmin@ubuntu-server02:destination/
```

The documented lab activities verified:

- Individual file transfers from Server01 to Server02.
- Individual file transfers from Server02 to Server01.
- Recursive directory transfers.
- Destination file and content verification.
- Synchronization of newly created and modified files.
- Reverse synchronization from Server02 to Server01.

The command examples illustrate the documented tools and do not reproduce the exact filenames used during the original transfers.

---

## HTTP Service Deployment — Nginx

Nginx was installed and configured on Ubuntu-Server02 to provide an HTTP service across the private internal network.

### Custom Web Content

Custom Lab 2 HTML content was deployed under:

```text
/var/www/html/index.html
```

The `tee` command was combined with sudo to write content to the privileged file location.

The custom web content was successfully retrieved locally from Server02 and remotely from Server01.

### Service State Verification

```bash
systemctl is-active nginx
systemctl is-enabled nginx
```

These commands distinguish the current systemd service state from its enablement configuration.

An active service state alone does not establish that the application is functioning correctly.

### Listening Socket Verification

```bash
sudo ss -lntp
```

Listening socket information identifies local addresses, TCP ports, and associated processes when permissions allow.

Nginx was verified to be listening on TCP/80.

### HTTP Connectivity Verification

Representative IPv4 verification commands:

```bash
curl http://192.168.50.20
curl -I http://ubuntu-server02
```

The `curl -I` command sends an HTTP HEAD request to retrieve response headers.

The documented IPv6 HTTP verification command was:

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

The IPv6 HTTP test returned:

```text
HTTP/1.1 200 OK
```

Successful HTTP responses confirmed application-layer connectivity independently of basic network reachability.

IPv4 and IPv6 HTTP connectivity were verified.

IPv6 SSH reachability was not established by these tests.

---

## Service Configuration and Maintenance

Nginx configuration validation and controlled service reload procedures were practiced.

```bash
sudo nginx -t
sudo systemctl reload nginx
systemctl is-active nginx
```

Following the reload, remote HTTP connectivity and expected content delivery were reverified.

Configuration validation before reloading reduces the risk of introducing service disruption.

---

## Process and Log Analysis

Service processes and logs were examined using Linux diagnostic tools.

The Linux Command Reference includes:

```bash
pgrep -a nginx
sudo journalctl -u nginx -n 20
sudo journalctl -u nginx -b
sudo journalctl -u nginx -f
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
```

| Diagnostic Source | Purpose |
|---|---|
| pgrep | Identify matching processes |
| journalctl | Review systemd service events |
| Nginx Access Log | Examine recorded HTTP requests and response codes |
| Nginx Error Log | Investigate application errors and service-related problems |

Historical service events were distinguished from events associated with the current system boot.

The `-b` option was used to restrict journal inspection to the current boot.

Process information, service state, listening sockets, application responses, and logs provide complementary diagnostic evidence.

---

## Host-Based Firewall — UFW

Uncomplicated Firewall (UFW) was used to restrict incoming network traffic on Server02 while maintaining required administrative and application connectivity.

### Default Firewall Policies

| Traffic Direction | Policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |

The default incoming policy restricts unsolicited inbound traffic unless an applicable rule permits it.

### Firewall Inspection

```bash
sudo ufw status verbose
sudo ufw status numbered
```

These commands were used to inspect firewall state, default policies, and configured rules.

### Source-Restricted SSH Access

Incoming IPv4 SSH access was restricted to the internal IPv4 address of Server01.

```bash
sudo ufw allow from 192.168.50.10 to any port 22 proto tcp
```

This permitted the designated management server to establish SSH connections to Server02.

The source restriction reduced unnecessary SSH exposure compared with a general incoming TCP/22 allow rule.

### HTTP Access

HTTP firewall permissions were configured to maintain access to the Nginx service.

The firewall configuration evolved during infrastructure development and subsequent IPv6 integration.

The final documented dual-stack firewall inspection identified the following permissions:

| Address Family | Service | Permitted Source |
|---|---|---|
| IPv4 | SSH — TCP/22 | 192.168.50.10 |
| IPv4 | HTTP — TCP/80 | 192.168.50.10 |
| IPv6 | HTTP — TCP/80 | Anywhere (v6) |

The IPv6 HTTP permission was broader than the source-restricted IPv4 HTTP permission.

Successful IPv6 HTTP connectivity demonstrated application availability but did not establish equivalent firewall restrictions across both address families.

The broader IPv6 rule permits matching incoming IPv6 HTTP traffic from any source, subject to network reachability and other applicable controls.

Further restriction of the IPv6 HTTP rule would require a separate authorized configuration change and subsequent verification.

That additional hardening is not presented as completed work.

### Firewall Rule Management

```bash
sudo ufw status numbered
sudo ufw delete <rule-number>
```

The rule-number placeholder represents the currently selected firewall rule.

Rule numbers can change after a rule is removed. The current rule list should therefore be inspected before performing additional numbered deletions.

Required administrative connectivity should be verified before and after firewall modifications.

---

## TCP Connectivity and Firewall Troubleshooting

Controlled TCP connectivity exercises were performed to distinguish firewall filtering, unavailable service listeners, and successful transport-layer connectivity.

TCP/8080 was used as a temporary diagnostic port.

### Diagnostic Tools

```bash
nc -zv -w 3 192.168.50.20 8080
sudo ss -lntp
sudo ufw status verbose
```

| Tool | Diagnostic Purpose |
|---|---|
| nc | Test remote TCP connectivity |
| ss | Inspect local listening sockets |
| ufw | Inspect host-based firewall policy |
| tcpdump | Observe packet-level behavior |

### Condition 1 — Connection Timeout

A TCP connection attempt timed out while traffic to the diagnostic port was not permitted by the applicable firewall configuration.

The absence of a response was consistent with the controlled filtering condition.

A timeout alone does not independently establish that a firewall is responsible.

Other possible explanations include packet loss, routing problems, or an unavailable destination.

### Condition 2 — Connection Refused

A temporary source-restricted firewall permission was introduced:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

The connection attempt subsequently received a TCP reset under the documented condition in which no application was listening on TCP/8080.

The absence of a listener was established through the controlled configuration and supporting diagnostics.

A TCP reset alone does not establish whether a port is closed or traffic is being actively rejected by a firewall or another network component.

### Condition 3 — Successful TCP Connection

A temporary Netcat listener was used to establish a successful TCP connection.

Representative listener command:

```bash
nc -l 8080
```

The successful connection demonstrated transport-layer connectivity to the temporary listener.

The listener was independently verified using `ss`.

It did not independently establish HTTP or another application protocol's functionality.

### Cleanup

The temporary diagnostic listener and firewall permission were removed following the controlled exercise.

The established service and firewall configuration was maintained.

### Diagnostic Interpretation

| Observed Result | Possible Explanation |
|---|---|
| Connection timeout | Silent filtering, packet loss, or another unanswered connection attempt |
| Connection refused | No listening application or active rejection |
| Successful connection | TCP connectivity established |

The exercise demonstrated why connectivity symptoms must be correlated with firewall policy, service listeners, and packet-level evidence.

---

## Packet Capture and Network Diagnostics

tcpdump was used to observe network traffic associated with connectivity and service troubleshooting.

Representative capture commands:

```bash
sudo tcpdump -ni enp0s8 icmp
sudo tcpdump -ni enp0s8 arp
sudo tcpdump -nni enp0s8 'tcp port 8080'
sudo tcpdump -nni enp0s8 'host 192.168.50.10 and tcp port 80'
```

These commands support inspection of:

- IPv4 ICMP connectivity.
- ARP address resolution.
- TCP connection attempts.
- TCP resets and unanswered connection attempts.
- HTTP traffic between the Linux servers.

Packet visibility depends on the selected interface, capture filter, observation interval, and capture point.

### Verified Packet Capture Collection

| Capture Category | PCAP Files | Verified Packets |
|---|---:|---:|
| Foundational packet analysis | 7 | 46 |
| Guided troubleshooting tickets | 11 | 608 |
| **Total** | **18** | **654** |

All 18 supplied PCAP files were checked for packet-record integrity and packet counts during the portfolio evidence audit.

The original supplied captures were preserved without modification.

### Historical HTTP Capture

The original Linux documentation references a capture named `lab-http.pcap` and reports:

- 10 matching captured packets.
- 0 packets dropped by the kernel.

The historical `lab-http.pcap` has not been established as identical to any subsequently supplied capture.

These statistics remain historical observations and should not be attributed to another capture without supporting evidence.

Historical tcpdump kernel-drop statistics cannot be independently reconstructed from the packet records in the supplied classic PCAP files.

### Evidence Scope

The verified captures support the documented foundational packet analysis exercises and guided troubleshooting tickets.

Packet-record verification does not independently establish that every capture is suitable for unrestricted public distribution.

The original captures are retained in the master evidence collection. Public repository availability should not be assumed from their inclusion in that collection.

Detailed packet analysis and guided troubleshooting tickets are maintained in the separate Linux and Wireshark troubleshooting section.

---

## Linux User and Group Administration

Linux user identities, group memberships, and administrative authorization boundaries were examined.

The documented activities included:

- Inspecting the administrative account.
- Inspecting a standard user account.
- Inspecting service account information.
- Creating an administrative group.
- Assigning supplementary group membership.
- Verifying user privileges.

Representative inspection commands:

```bash
id labadmin
groups labadmin
sudo -l
getent passwd labadmin
getent passwd junior1
getent passwd www-data
```

### Administrative Group Configuration

The `linuxadmins` group was created to support group-based access control.

```bash
sudo groupadd linuxadmins
sudo usermod -aG linuxadmins labadmin
getent group linuxadmins
```

The `-aG` options append supplementary group membership without replacing existing supplementary memberships.

A new login session may be required before updated group membership becomes effective.

Group membership and sudo authorization are separate access-control mechanisms.

---

## File and Directory Access Control

A restricted administrative directory was configured to demonstrate Linux ownership and permission management.

### Administrative Directory

```bash
sudo mkdir /srv/linuxadmin-share
sudo chown root:linuxadmins /srv/linuxadmin-share
sudo chmod 770 /srv/linuxadmin-share
```

The documented permission configuration granted access to the directory owner and administrative group while denying access to other users.

### Permission Interpretation

| Identity | Permissions |
|---|---|
| Owner | Read, write, execute |
| Group | Read, write, execute |
| Others | None |

For directories, execute permission controls traversal and access to entries when the applicable permissions allow it.

### Standard-User Access Verification

```bash
sudo -u junior1 touch /srv/linuxadmin-share/junior1-test.txt
```

The documented test demonstrated that the unauthorized standard user could not create a file in the restricted administrative directory.

### Group Ownership Inheritance

```bash
sudo chmod g+s /srv/linuxadmin-share
```

The setgid bit was configured to make newly created files inherit the directory's group ownership.

The resulting documented directory permission mode was:

```text
2770
```

Group ownership inheritance does not automatically grant every group member write permission to newly created files.

File creation permissions remain influenced by the creating application's requested permissions, the applicable umask, and any relevant access-control configuration.

### umask and Permission Inspection

```bash
umask
ls -ld /srv/linuxadmin-share
ls -l /srv/linuxadmin-share/
```

The umask influences the initial permissions assigned to newly created files and directories.

### Permission-Path Analysis

```bash
namei -l /srv/linuxadmin-share/setgid-test2.txt
```

The `namei -l` command displays ownership and permissions for individual components of a filesystem path.

This helps investigate access failures caused by parent-directory permissions rather than the target file's permissions alone.

---

## Least-Privilege Security Verification

Administrative and standard-user authorization boundaries were examined to verify that privileged resources were not unnecessarily writable.

Representative inspection commands:

```bash
find /srv/linuxadmin-share -type f -perm -002 -ls
find /srv/linuxadmin-share -type d -perm -002 -ls
find /srv/linuxadmin-share -perm 0777 -ls
```

These commands inspect world-writable files, world-writable directories, and entries with the specified exact permission mode.

They are targeted permission checks rather than a comprehensive filesystem security audit.

### SSH Configuration Write-Access Test

```bash
sudo -u junior1 test -w /etc/ssh/sshd_config && echo "WRITABLE" || echo "NOT WRITABLE"
```

The documented access test examined whether the standard user could modify the main SSH server configuration file.

The result applies to the specified account and tested path.

It does not independently establish the permissions of every SSH configuration file or parent directory.

---

## Account and Password Security

Linux account information and password status were examined to understand account-level security controls.

Representative commands:

```bash
getent passwd labadmin
getent passwd junior1
getent passwd www-data
sudo passwd -S labadmin
sudo chage -l labadmin
```

### Account Security Inspection

The documented activities examined:

- Account identity.
- Group membership.
- Home directory configuration.
- Login shell configuration.
- Password status.
- Password aging information.
- Administrative privileges.

Disabling SSH password authentication does not remove the user's Linux account password.

Password status and permitted remote authentication methods must be evaluated separately.

### Service Account Security

The `www-data` account was examined as part of the service security review.

Its configured non-login shell demonstrated the distinction between a service identity and a normal interactive user account.

---

## Authentication Log Analysis

Authentication records were examined to investigate successful and unsuccessful login activity.

```bash
who
last -n 10
sudo lastb -n 10
sudo journalctl -u ssh --since "10 minutes ago"
```

### Public-Key Authentication Verification

```bash
sudo journalctl -u ssh --since "30 minutes ago" | grep 'Accepted publickey'
```

This command searches recent SSH service events for successful public-key authentication records.

### Failed Password Authentication Inspection

```bash
sudo journalctl -u ssh | grep 'Failed password' | tail
```

The documented inspection identified historical failed password events in the SSH journal.

Server02's btmp database contained no recorded entries at the time of inspection.

However, older failed password events were present in the SSH journal.

This demonstrated that different authentication logging sources can contain different information.

An empty failed-login history does not independently establish that no authentication failures have occurred.

Historical authentication events should not automatically be attributed to the current configuration or troubleshooting session.

---

## Package and Update Security

Server02's package information was refreshed, and available updates were reviewed.

The initial package review identified:

```text
33 packages can be upgraded
```

Security-related updates were examined, including available OpenSSH updates.

The installed OpenSSH package version was compared against the available candidate version.

### Documented Update Workflow

1. Refresh package information.
2. Review available package upgrades.
3. Identify security-related updates.
4. Inspect relevant package versions.
5. Simulate the upgrade.
6. Apply the upgrade.
7. Verify remaining available upgrades.
8. Reboot when required.
9. Reverify network connectivity and security controls.

The Linux Command Reference includes package-management commands such as:

```bash
sudo apt update
apt list --upgradable
apt policy openssh-server
sudo apt upgrade --simulate
sudo apt upgrade
```

The upgrade was simulated before the actual package changes were applied.

The simulation identified packages that would be upgraded or configured, including OpenSSH and kernel-related packages.

After the actual upgrade, no remaining upgradable packages were reported by the documented package check.

Ubuntu subsequently reported that a reboot was required.

The absence of remaining available upgrades at the time of inspection does not independently establish that the system contains no security vulnerabilities.

---

## SSH Socket Activation

Before rebooting Server02, critical service and listener states were inspected.

The following conditions were observed:

| Component | Observed State |
|---|---|
| Nginx | Active |
| TCP/80 | Listening |
| TCP/22 | Listening |
| ssh.service | Inactive |
| ssh.socket | Active |

Further investigation identified systemd as the process maintaining the TCP/22 listening socket.

A real SSH connection from Server01 succeeded.

Following the connection, `ssh.service` showed an active state.

The observed behavior demonstrated systemd socket activation:

```text
ssh.socket active
        |
        v
systemd listens on TCP/22
        |
        v
Incoming SSH connection
        |
        v
ssh.service activated
```

An inactive `ssh.service` does not necessarily indicate that SSH connectivity is unavailable when socket activation is configured.

Service state, socket state, listener information, and actual connectivity must be considered together.

---

## Post-Patch Reboot Verification

Server02 was rebooted following the package upgrades.

The original lab documentation confirms:

| Verification | Documented Result |
|---|---|
| Network Connectivity | Restored |
| SSH Connectivity | Restored |
| SSH Public-Key Authentication | Successful |
| Reboot-Required Flag | Cleared |
| Updated Kernel | Running |
| UFW | Active |
| Default Incoming Policy | Deny |
| Default Outgoing Policy | Allow |
| TCP/80 Firewall Permission | Persisted |
| TCP/22 Source Restriction | Persisted |

These checks demonstrated that the documented network connectivity and security controls remained operational following patching and reboot.

The verification applies to the configuration and services tested during the documented maintenance activity.

It does not establish the persistence of every configuration introduced during later stages of the lab.

---

## Process and Service Security Review

Server02's listening network services were examined to identify expected service exposure.

### Documented TCP Listeners

| Port | Associated Service |
|---|---|
| TCP/22 | OpenSSH |
| TCP/80 | Nginx |
| TCP/53 | systemd-resolved on loopback |

Listener information was inspected using:

```bash
ss -lntp
```

### Listening Address Interpretation

| Listening Address | Interpretation |
|---|---|
| 127.0.0.0/8 | IPv4 loopback range |
| 0.0.0.0 | IPv4 wildcard listener |
| [::] | IPv6 wildcard listener |

A wildcard listener does not independently establish that the service is reachable from every remote system.

Firewall policy, routing, and service configuration must also be considered.

The loopback DNS listener does not independently establish that the system provides DNS service to remote hosts.

### Nginx Privilege Separation

The Nginx process inspection identified:

| Process | Account |
|---|---|
| Master Process | root |
| Worker Processes | www-data |

The worker processes operated under a less-privileged service account.

This demonstrated process-level privilege separation within the web service.

---

## Dual-Stack Service Verification

IPv6 was subsequently integrated into the private Linux network alongside the established IPv4 configuration.

The internal IPv6 addresses use Unique Local Address (ULA) space.

| Server | Internal IPv6 Address |
|---|---|
| Ubuntu-Server01 | fd00:50::10/64 |
| Ubuntu-Server02 | fd00:50::20/64 |

The documented dual-stack validation included:

- IPv4 interface addressing.
- IPv6 interface addressing.
- Bidirectional IPv4 ICMP reachability.
- Bidirectional IPv6 ICMP reachability.
- IPv4 HTTP connectivity.
- IPv6 HTTP connectivity.
- Persistent Netplan configuration.
- Host-based firewall inspection.

### Post-Configuration Connectivity Verification

Following the documented Netplan cleanup, Server01 successfully reached Server02 using both address families.

| Verification | Documented Result |
|---|---|
| IPv4 ICMP to Server02 | 4/4 replies, 0% packet loss |
| IPv6 ICMP to Server02 | 4/4 replies |
| IPv4 HTTP | Successful |
| IPv6 HTTP | HTTP/1.1 200 OK |
| Internal Interface | UP with IPv4 and IPv6 addresses |

### Address-Family Security Considerations

IPv6 HTTP connectivity was successfully verified.

IPv6 SSH connectivity was not established by the documented dual-stack tests.

The observed IPv6 HTTP firewall permission was broader than the source-restricted IPv4 HTTP permission.

Equivalent application availability does not necessarily indicate equivalent security policy across IPv4 and IPv6.

IPv4 uses ARP for local address resolution, while IPv6 uses ICMPv6 Neighbor Discovery.

A successful connectivity test using one address family does not independently establish that the other address family, its firewall rules, or its application listener is operational.

---

## Layered Service Troubleshooting

The following diagnostic framework summarizes the techniques practiced throughout the lab.

| Diagnostic Area | Tools | Verification |
|---|---|---|
| Network Interfaces | ip addr, ip link | Interface state and addressing |
| Routing | ip route, ip route get | Routing table and selected network path |
| Network Reachability | ping | IPv4 and IPv6 reachability |
| Neighbor Resolution | ip neigh | IPv4 and IPv6 neighbor information |
| Hostname Resolution | getent hosts | System hostname resolution |
| Transport Connectivity | nc | Remote TCP port accessibility |
| Listening Sockets | ss | Local service listeners |
| Service Management | systemctl | Service and socket states |
| Application Connectivity | curl | HTTP response and content |
| Firewall Configuration | ufw | Traffic filtering rules |
| Process Analysis | pgrep, ps | Running service processes |
| Log Analysis | journalctl, tail | Service and application events |
| Packet Analysis | tcpdump | Observed network traffic |
| Access Control | id, groups, namei | User privileges and permission boundaries |

Successful verification at one layer does not guarantee functionality at another.

This framework provides a structured troubleshooting reference rather than an additional troubleshooting ticket.

---

## Skills Demonstrated

- SSH remote administration.
- Ed25519 public-key authentication.
- OpenSSH security hardening.
- SSH configuration precedence troubleshooting.
- SSH socket activation diagnostics.
- Authorized administrative privilege elevation.
- Secure file transfer and synchronization.
- Local hostname resolution troubleshooting.
- Nginx web service deployment.
- Linux service and process management.
- Application and authentication log analysis.
- Host-based firewall configuration.
- Source-based network access restrictions.
- TCP connectivity diagnostics.
- Packet-level network troubleshooting.
- Dual-stack HTTP connectivity verification.
- IPv4 and IPv6 firewall policy interpretation.
- Linux user and group administration.
- Group-based access control.
- File and directory permission management.
- setgid and umask interpretation.
- Service account security.
- Account status and aging inspection.
- Package and security update management.
- Post-patch reboot verification.
- Structured network and service troubleshooting.
- Technical documentation.

---

## Source Documentation

This reference is based on the corrected Homelab 2 Linux documentation:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

The verified packet capture collection provides additional supporting evidence for the documented foundational packet analysis exercises and guided troubleshooting tickets.

Representative command examples are distinguished from specifically documented execution and observed results.

The activities were performed within a controlled homelab environment and are not presented as production infrastructure incidents.

Historical infrastructure troubleshooting exercises are not counted as additional completed independent troubleshooting tickets.

---

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
- [Linux Command Reference](command-reference.md)

---

## Status

| Activity | Status |
|---|---|
| Network Services Deployment | Completed |
| IPv4 SSH Remote Administration | Verified |
| SSH Public-Key Authentication | Verified |
| Documented SSH Security Hardening | Completed |
| Secure File Transfer | Verified |
| IPv4 HTTP Connectivity | Verified |
| IPv6 HTTP Connectivity | Verified |
| IPv6 SSH Connectivity | Not established by documented tests |
| Host-Based Firewall Configuration | Completed |
| Equivalent IPv4 and IPv6 HTTP Source Restrictions | Not established |
| Least-Privilege Access Control | Configured and tested |
| Package Updates and Reboot Verification | Completed |
| Service and Security Diagnostics | Completed |
| Supplied PCAP Record Verification | Completed |
| Six Independent Linux and Wireshark Tickets | Deferred |

These activities establish the service administration and security foundation for subsequent Linux and Wireshark troubleshooting tickets.

The six independent Linux and Wireshark troubleshooting tickets remain deferred as of December 7, 2026.

Completed infrastructure configuration, foundational exercises, and guided troubleshooting activities are not represented as completed independent tickets.
