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

Bidirectional SSH connectivity was established between Ubuntu-Server01 and Ubuntu-Server02 across the private internal network.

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

Each server maintained its own key pair, with only the public key distributed to the remote account's `authorized_keys` file.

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

The word `command` represents the administrative operation to be executed.

This demonstrated the distinction between remote authentication and authorization to perform privileged operations.

---

## SSH Security Hardening

OpenSSH was hardened on Server02 to restrict direct root access and password-based SSH authentication.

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
| `sudo sshd -t` | Validate SSH configuration syntax |
| `sudo sshd -T` | Display effective SSH server configuration |

The configuration was validated before the SSH service was reloaded.

```bash
sudo systemctl reload ssh
```

A new SSH connection from Server01 successfully authenticated using the existing SSH key.

The effective authentication settings were verified rather than relying exclusively on the contents of an individual configuration file.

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
| Nginx Error Log | Investigate recorded application errors and warnings |

Process inspection identified an Nginx master process running as root and worker processes running under the less-privileged `www-data` account.

A controlled request for a nonexistent resource returned HTTP 404 and was confirmed in the Nginx access log.

No corresponding new error-log entry was observed during that test.

This demonstrated that an HTTP error response does not necessarily produce a corresponding entry in every logging source.

---

## Host-Based Firewall — UFW

UFW was configured on Server02 to control incoming network traffic.

### Default Firewall Policy

| Traffic Direction | Default Policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |

SSH access was permitted before enabling UFW to reduce the risk of remote administrative lockout.

The initial firewall activation blocked remote HTTP access because TCP/80 had not yet been permitted.

The HTTP access rule was added, and remote HTTP connectivity was restored.

### Source-Based SSH Restrictions

SSH access was subsequently restricted to Server01 using its internal IPv4 address.

```bash
sudo ufw allow from 192.168.50.10 to any port 22 proto tcp
```

The broader SSH access rule was removed.

SSH connectivity from Server01 was successfully reverified.

### Documented Firewall Baseline — October 23, 2026

| Address Family | Protocol | Destination Port | Allowed Source |
|---|---|---|---|
| IPv4 | TCP | 22 | 192.168.50.10 |
| IPv4 | TCP | 80 | 192.168.50.10 |
| IPv6 | TCP | 80 | Anywhere (v6) |

The IPv6 HTTP rule had a broader source scope than the corresponding IPv4 HTTP rule.

No firewall rule modification was performed during the documented dual-stack configuration cleanup.

IPv6 HTTP connectivity was verified successfully.

IPv6 SSH connectivity was not established by those tests.

### Firewall Inspection

```bash
sudo ufw status verbose
sudo ufw status numbered
```

These commands provide visibility into firewall status, default policies, and configured rules.

The firewall baseline represents the configuration documented at the specified stage of the lab rather than every subsequent troubleshooting configuration.

---

## TCP Connectivity and Firewall Diagnostics

Controlled TCP/8080 exercises were performed to distinguish host reachability, firewall filtering, and application listener availability.

### Remote TCP Port Verification

```bash
nc -zv 192.168.50.20 8080
```

### Temporary TCP Listener

```bash
nc -l 8080
```

Local listener verification:

```bash
sudo ss -lntp
```

The original closed-port exercise returned:

```text
Connection refused
```

After a temporary Netcat listener was created, remote TCP connectivity succeeded.

The listener was independently verified using `ss`.

After the listener was stopped, TCP/8080 returned to a refused state.

### Firewall Filtering Investigation

Additional controlled tests demonstrated the following conditions:

| Condition | Observed Behavior |
|---|---|
| Traffic silently dropped by UFW | Connection timeout |
| Traffic permitted but no listener present | Connection refused |
| Traffic permitted and listener present | Successful TCP connection |

A blocked TCP/8080 connection attempt was correlated with a UFW BLOCK event.

The recorded firewall event included source address, destination address, destination port, protocol, and timestamp information.

### Packet-Level Verification

A representative tcpdump command for observing TCP/8080 traffic on Server02 is:

```bash
sudo tcpdump -i enp0s8 -nn 'tcp port 8080'
```

Packet analysis distinguished unanswered TCP SYN retransmissions from TCP reset responses.

Temporary firewall permissions and diagnostic listeners were removed following their respective exercises.

These foundational infrastructure activities are not counted as additional independent troubleshooting tickets.

---

## Authentication and Firewall Log Analysis

SSH journal entries and UFW logs were examined to distinguish authentication events from network filtering events.

Documented diagnostic commands include:

```bash
sudo journalctl -u ssh --since "10 minutes ago"
sudo journalctl -u ssh | grep 'Failed password' | tail
sudo journalctl -k | grep UFW | tail
```

The documented successful SSH authentication evidence included:

```text
Accepted publickey
User: labadmin
Source: 192.168.50.10
```

Older failed password authentication events involving `junior1` and source address `10.0.2.2` were also identified.

Their timestamps established that they occurred at least five days earlier and were unrelated to the current security-hardening activity.

These historical events were not classified as evidence of an active security incident.

| Log Source | Evidence |
|---|---|
| SSH Journal | Authentication and SSH service events |
| UFW Logs | Network traffic filtering events |
| Nginx Access Log | HTTP requests and response codes |
| Nginx Error Log | Recorded application warnings and errors |

The investigation demonstrated the importance of correlating timestamps, usernames, source addresses, authentication methods, and event details.

---

## Least Privilege and Account Security

Administrative and standard-user privileges were examined on Server02.

### User Privilege Verification

| Account | Documented Role |
|---|---|
| labadmin | Administrative account with sudo authorization |
| junior1 | Standard account without sudo group membership |
| www-data | Service account |

The `labadmin` account was confirmed to belong to the sudo group.

Its administrative authorization was verified using:

```bash
sudo -l
```

The `junior1` account was confirmed not to belong to the sudo group.

### Restricted System File Access

Access to `/etc/shadow` was tested using standard and elevated privileges.

| Access Context | Observed Result |
|---|---|
| Standard labadmin privileges | Permission denied |
| Elevated sudo privileges | Successful access |

The file was identified as belonging to:

```text
root:shadow
```

with restricted permissions.

This demonstrated that an administrative user normally operates with standard-user privileges and elevates when authorized administrative access is required.

No password hashes or credential contents are reproduced in this documentation.

---

## Group-Based Access Control

A dedicated administrative group was created:

```text
linuxadmins
```

The `labadmin` account was added as a supplementary member.

A shared administrative directory was created:

```text
/srv/linuxadmin-share
```

### Documented Configuration Commands

```bash
sudo groupadd linuxadmins
sudo usermod -aG linuxadmins labadmin
sudo mkdir /srv/linuxadmin-share
sudo chown root:linuxadmins /srv/linuxadmin-share
sudo chmod 770 /srv/linuxadmin-share
```

### Initial Directory Permissions

| Permission Category | Access |
|---|---|
| Owner — root | Read, write, execute |
| Group — linuxadmins | Read, write, execute |
| Other Users | None |

A new SSH login was established so the administrative session would receive the updated supplementary group membership.

Access testing confirmed:

| Account | File Creation Result |
|---|---|
| labadmin | Successful |
| junior1 | Permission denied |

### setgid Configuration

Initially, files created by `labadmin` inherited the user's primary group rather than the shared directory group.

The directory was configured with setgid:

```bash
sudo chmod g+s /srv/linuxadmin-share
```

The resulting directory permissions were:

```text
drwxrws--- root linuxadmins
```

Equivalent numeric permission mode:

```text
2770
```

Newly created files subsequently inherited the `linuxadmins` group.

### umask Verification

The current user umask was inspected:

```text
0002
```

A newly created file displayed:

```text
-rw-rw-r--
```

This demonstrated how umask influences the initial permissions assigned to newly created files.

### Permission-Path Troubleshooting

Although a shared file included read permission for other users, `junior1` could not access it.

The parent directory did not grant the account execute permission, preventing directory traversal.

The `namei -l` command was used to inspect individual path components and identify the restrictive parent directory.

This demonstrated that file permissions alone do not determine whether a user can access a file.

---

## Service Account and Password Security

Linux account information was inspected using the system account database.

### Login Shell Verification

| Account | Documented Login Shell |
|---|---|
| labadmin | /bin/bash |
| junior1 | /bin/bash |
| www-data | /usr/sbin/nologin |

The `www-data` account provides a service identity without requiring a normal interactive login shell.

### Password Status

Both human user accounts displayed password status:

```text
P
```

This indicated that usable passwords were set at the Linux account level.

The account-level password status was compared against the SSH configuration:

```text
PasswordAuthentication no
```

Disabling SSH password authentication does not remove or lock the user's Linux account password.

The administrative account retained its authorized sudo capabilities.

### Account Aging

Password and account aging information was inspected for `junior1`.

The documented results showed:

| Attribute | Observed Result |
|---|---|
| Password Expiration | Never |
| Account Expiration | Never |

No expiration condition was preventing use of the account at the time of inspection.

These values represent observed account settings rather than a recommended production password policy.

---

## Login History Investigation

Successful and failed-login history was examined using Linux authentication records.

Recent `labadmin` sessions originating from Server01 were identified.

An active session displayed:

```text
still logged in
```

The failed-login history stored in the system's btmp database contained no recorded entries at the time of inspection.

However, older failed password events were present in the SSH journal.

This demonstrated that different authentication logging sources can contain different information.

An empty failed-login history does not independently establish that no authentication failures have occurred.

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
sudo apt upgrade
```

The upgrade was simulated before the actual package changes were applied.

The simulation identified packages that would be upgraded or configured, including OpenSSH and kernel-related packages.

After the actual upgrade, no remaining upgradable packages were reported by the documented package check.

Ubuntu subsequently reported that a reboot was required.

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
| 127.0.0.0/8 | IPv4 loopback |
| 0.0.0.0 | IPv4 wildcard listener |
| [::] | IPv6 wildcard listener |

A wildcard listener does not independently establish that the service is reachable from every remote system.

Firewall policy, routing, and service configuration must also be considered.

### Nginx Privilege Separation

The Nginx process inspection identified:

| Process | Account |
|---|---|
| Master Process | root |
| Worker Processes | www-data |

The worker processes operated under a less-privileged service account.

This demonstrated process-level privilege separation within the web service.

---

## Layered Service Troubleshooting

The following diagnostic framework summarizes the techniques practiced throughout the lab.

| Diagnostic Area | Tools | Verification |
|---|---|---|
| Network Interfaces | ip addr, ip link | Interface state and addressing |
| Routing | ip route, ip route get | Routing table and selected network path |
| Network Reachability | ping | IPv4 and IPv6 reachability |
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

This reference is based on the original Homelab 2 Linux documentation:

- `Linux_Primary_Lab_Document_FINAL.docx`
- `Linux_Command_Reference_FINAL.docx`

Representative command examples are distinguished from specifically documented execution and observed results.

The activities were performed within a controlled homelab environment and are not presented as production infrastructure incidents.

---

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
- [Linux Command Reference](command-reference.md)

---

## Status

**Network Services Deployment:** Completed

**SSH Remote Administration:** Verified

**SSH Public-Key Authentication:** Verified

**SSH Security Hardening:** Completed

**Secure File Transfer:** Verified

**IPv4 and IPv6 HTTP Connectivity:** Verified

**Host-Based Firewall Configuration:** Completed

**Least-Privilege Access Control:** Configured and tested

**Package Updates and Reboot Verification:** Completed

**Service and Security Diagnostics:** Completed

These activities establish the service administration and security foundation for subsequent Linux and Wireshark troubleshooting tickets.
