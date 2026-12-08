# Linux Command Reference

## Overview

This reference documents Linux administration, network diagnostics, service management, security configuration, and packet analysis commands associated with the Homelab 2 Linux environment.

The commands support structured troubleshooting across network, transport, application, and operating system components.

Documented lab commands and representative diagnostic examples are included. Representative examples are not presented as verbatim terminal transcripts or additional completed troubleshooting activities.

---

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | Oracle VirtualBox |
| Ubuntu-Server01 IPv4 | 192.168.50.10/24 |
| Ubuntu-Server02 IPv4 | 192.168.50.20/24 |
| Ubuntu-Server01 IPv6 | fd00:50::10/64 |
| Ubuntu-Server02 IPv6 | fd00:50::20/64 |
| External Interface | enp0s3 |
| Internal Interface | enp0s8 |
| Internal Network | labnet |
| Administrative Account | labadmin |

---

## 1. Network Interface and Address Inspection

| Command | Purpose |
|---|---|
| `ip -br addr` | Display a concise summary of network interfaces, states, and assigned addresses. |
| `ip -br addr show enp0s8` | Inspect the internal interface and its assigned addresses. |
| `ip -4 addr show enp0s8` | Inspect IPv4 addressing on the internal interface. |
| `ip -6 addr show enp0s8` | Inspect IPv6 addressing on the internal interface. |
| `ip link show` | Inspect network interface properties and operational states. |
| `cat /sys/class/net/enp0s8/carrier` | Inspect the carrier state of the internal interface. |

### Carrier State Interpretation

| Value | Meaning |
|---|---|
| 1 | Carrier detected |
| 0 | Carrier not detected |

During a guided infrastructure troubleshooting exercise, Server02 reported a carrier value of 0.

This helped isolate the connectivity failure to the virtual network link rather than the persistent Netplan configuration or SSH service.

### Diagnostic Use Case

Verify interface state, assigned IP addresses, and link availability before investigating higher-layer connectivity problems.

---

## 2. Routing and Network Reachability

| Command | Purpose |
|---|---|
| `ip route` | Display the IPv4 routing table. |
| `ip route get 192.168.50.20` | Inspect the selected IPv4 route toward Server02. |
| `ip route get 10.0.2.2` | Inspect the selected route toward the VirtualBox NAT gateway. |
| `ip route get 8.8.8.8` | Inspect the selected route toward an external IPv4 destination. |
| `ip -6 route get fd00:50::20` | Inspect the selected IPv6 route toward Server02. |
| `ping -c 4 192.168.50.20` | Test IPv4 reachability to Server02. |
| `ping -6 -c 4 fd00:50::20` | Test IPv6 reachability to Server02. |
| `ping -c 4 10.0.2.2` | Test IPv4 reachability to the VirtualBox NAT gateway. |
| `tracepath 192.168.50.20` | Investigate the network path toward Server02. |
| `tracepath 8.8.8.8` | Investigate the network path toward an external destination. |

### Route Selection

Destination-specific route inspection can identify:

- Selected outgoing interface.
- Selected source address.
- Next-hop gateway, when applicable.
- Whether the destination is directly connected.

Successful route selection does not independently establish that the destination is reachable.

Successful ICMP connectivity does not independently establish that a particular TCP or application service is available.

---

## 3. Neighbor Resolution

| Command | Purpose |
|---|---|
| `ip neigh` | Display IPv4 and IPv6 neighbor table entries. |
| `ip neigh show 192.168.50.20` | Inspect the neighbor entry associated with Server02. |
| `sudo ip neigh del <IP-address> dev <interface>` | Remove a specified neighbor entry from the selected interface. |

Replace the placeholders with the appropriate address and interface before executing the deletion command.

### Neighbor State Interpretation

| State | Meaning |
|---|---|
| REACHABLE | Neighbor reachability has recently been confirmed. |
| STALE | A mapping exists without recent reachability confirmation. |
| DELAY | Reachability confirmation is temporarily deferred before probing. |
| PROBE | Active neighbor reachability probing is occurring. |
| INCOMPLETE | Neighbor address resolution has not completed. |
| FAILED | Neighbor resolution or reachability confirmation has failed. |

These states provide a general diagnostic reference and do not imply that every state was observed during the lab.

A STALE entry is not inherently a connectivity problem.

### Address-Family Differences

| Address Family | Neighbor Resolution |
|---|---|
| IPv4 | ARP |
| IPv6 | ICMPv6 Neighbor Discovery |

Neighbor table inspection is useful when investigating local subnet connectivity, virtual network link failures, and unsuccessful address resolution.

---

## 4. DNS and Hostname Resolution

| Command | Purpose |
|---|---|
| `getent hosts ubuntu-server01` | Query configured hostname-resolution sources for Server01. |
| `getent hosts ubuntu-server02` | Query configured hostname-resolution sources for Server02. |
| `getent ahostsv4 ubuntu-server02` | Query IPv4 address information through configured system resolution sources. |
| `resolvectl status` | Inspect systemd-resolved configuration and per-interface DNS information. |
| `cat /etc/resolv.conf` | Inspect the resolver configuration file used by applications. |
| `resolvectl query google.com` | Perform a hostname lookup through systemd-resolved. |
| `grep '^hosts:' /etc/nsswitch.conf` | Inspect configured hostname-resolution sources and ordering. |
| `dig example.com` | Perform a DNS lookup using dig. |
| `dig @10.0.2.3 example.com` | Query a specified DNS server directly. |
| `dig example.com A` | Request IPv4 address records. |
| `dig example.com AAAA` | Request IPv6 address records. |
| `sudo resolvectl flush-caches` | Clear the local systemd-resolved DNS cache. |

### Documented DNS Capture Generation

The original Linux Command Reference records the following commands used to generate A and AAAA traffic for the foundational DNS capture:

```bash
resolvectl query -t A example.com
resolvectl query -t AAAA example.com
```

The local resolver cache was flushed during controlled capture generation after cached resolution prevented the expected fresh DNS traffic.

Flushing the local cache does not necessarily clear upstream resolver caches.

A and AAAA records identify the address family of the requested records, not necessarily the address family used to transport the DNS query.

### Diagnostic Use Case

Distinguish between:

- Incorrect local hostname mappings.
- Incorrect resolver configuration.
- DNS server reachability problems.
- DNS query failures.
- Cached resolution behavior.
- Application connectivity failures following successful resolution.

During the lab, `getent hosts` helped identify an inherited hostname mapping that caused Server02 to establish an SSH connection back to itself.

---

## 5. Persistent Network Configuration — Netplan

| Command | Purpose |
|---|---|
| `sudo ls -l /etc/netplan/` | Inspect Netplan configuration files and permissions. |
| `sudo cat /etc/netplan/*.yaml` | Review YAML configuration files in the specified directory. |
| `sudo netplan get` | Display the effective merged Netplan configuration. |
| `sudo netplan generate` | Generate backend configuration without activating the new configuration. |
| `sudo netplan try` | Temporarily apply configuration with a confirmation window and attempted automatic rollback. |
| `sudo netplan apply` | Apply the current Netplan configuration. |

### Documented Configuration Cleanup

The following command disabled a redundant Server01 configuration file while preserving its contents:

```bash
sudo mv /etc/netplan/60-hostonly.yaml /etc/netplan/60-hostonly.yaml.disabled
```

### Configuration File Permissions

Server01:

```bash
sudo chmod 600 /etc/netplan/50-hostonly.yaml
```

Server02:

```bash
sudo chmod 600 /etc/netplan/50-labnet.yaml
```

Mode 600 grants read and write permissions to the owner and no permissions to the group or other users.

### Configuration Validation

The documented dual-stack cleanup included:

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

The simplified configuration was accepted after validation.

Interface addressing, IPv4 and IPv6 connectivity, and HTTP functionality were subsequently verified.

The filename `50-hostonly.yaml` is historical and does not indicate that the internal interface uses VirtualBox Host-Only mode.

Detailed configuration information is maintained in the separate Netplan reference.

---

## 6. SSH Remote Administration

| Command | Purpose |
|---|---|
| `ssh labadmin@ubuntu-server02` | Establish a remote SSH session with Server02. |
| `ssh labadmin@ubuntu-server01` | Establish a remote SSH session with Server01. |
| `ssh-keygen -t ed25519` | Generate an Ed25519 SSH key pair. |
| `ssh-copy-id labadmin@ubuntu-server02` | Install the local user's public key in the remote account's authorized keys. |
| `ssh -v labadmin@ubuntu-server02` | Display verbose SSH connection and authentication diagnostics. |
| `ssh -vv labadmin@ubuntu-server02` | Increase SSH diagnostic verbosity. |
| `ssh -vvv labadmin@ubuntu-server02` | Enable the highest SSH client diagnostic verbosity. |

### Remote Command Execution

```bash
ssh labadmin@ubuntu-server02 "ip -br addr"
```

This executes a command remotely and returns its output without requiring an interactive remote shell.

### Privileged Remote Administration

Representative syntax:

```bash
ssh -t labadmin@ubuntu-server02 "sudo command"
```

Replace `command` with the authorized administrative operation.

The `-t` option requests a pseudo-terminal, allowing interactive remote commands to request input when necessary.

Successful SSH authentication does not automatically grant unrestricted administrative privileges.

### Remote Identity Verification

```bash
hostname
whoami
ip -br addr
```

These commands help verify that the remote session is connected to the intended system and account.

---

## 7. SSH Configuration and Security Hardening

| Command | Purpose |
|---|---|
| `grep -n '^[[:space:]]*Include' /etc/ssh/sshd_config` | Identify active Include directives in the main SSH configuration. |
| `ls -1 /etc/ssh/sshd_config.d/` | Inspect SSH configuration drop-in filenames. |
| `sudo sshd -t` | Validate SSH server configuration syntax and key sanity. |
| `sudo sshd -T` | Display effective SSH server configuration. |
| `sudo systemctl reload ssh` | Request an SSH service configuration reload. |

### Conflicting Configuration Inspection

```bash
sudo grep -Rni '^[[:space:]]*PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

This identifies matching password-authentication directives across the main configuration and drop-in files.

During the lab, conflicting cloud-init and administrator-defined directives were identified.

The administrator-defined configuration was renamed from:

```text
99-lab-hardening.conf
```

to:

```text
00-lab-hardening.conf
```

This corrected the documented configuration precedence issue.

### Verified Authentication Settings

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

### Authentication Verification

```bash
ssh -o PasswordAuthentication=no labadmin@192.168.50.20
```

This disables password authentication for the specified client invocation.

Disabling password authentication does not, by itself, restrict authentication exclusively to public-key authentication or establish which authentication method was successfully used.

Verbose client diagnostics and server authentication logs provide additional evidence of the authentication method actually used.

A successful public-key authentication event can be confirmed through an appropriate client diagnostic message or corresponding server-side authentication log.

---

## 8. Secure File Transfer and Synchronization

### SCP

Representative command syntax:

```bash
scp file.txt labadmin@ubuntu-server02:~/
scp labadmin@ubuntu-server02:~/file.txt ~/
scp -r directory/ labadmin@ubuntu-server02:~/
```

| Option | Purpose |
|---|---|
| `-r` | Recursively copy a directory and its contents. |

SCP securely transfers files between systems using SSH.

### rsync

Representative command syntax:

```bash
rsync -av source/ labadmin@ubuntu-server02:destination/
rsync -av labadmin@ubuntu-server02:source/ destination/
```

| Option | Purpose |
|---|---|
| `-a` | Archive mode, including recursive transfer and preservation of supported file attributes. |
| `-v` | Display verbose synchronization information. |

A trailing slash on the source directory indicates that its contents should be transferred rather than the directory itself.

The original lab included secure file transfer, recursive copying, and synchronization in both directions.

The example filenames and paths are representative rather than verbatim lab transcripts.

---

## 9. TCP Connectivity and Listening Sockets

| Command | Purpose |
|---|---|
| `sudo ss -lntp` | Display listening TCP sockets with numeric addresses and available process information. |
| `sudo ss -lnup` | Display listening UDP sockets with numeric addresses and available process information. |
| `ss -tunp` | Inspect TCP and UDP socket information with numeric addresses and available process information. |
| `sudo ss -lntp \| grep ':22'` | Filter TCP listener output for entries containing the specified text. |
| `sudo ss -lntp \| grep ':80'` | Filter TCP listener output for entries containing the specified text. |
| `nc -vz ubuntu-server02 22` | Test remote TCP connectivity to SSH. |
| `nc -vz ubuntu-server02 80` | Test remote TCP connectivity to HTTP. |
| `nc -zv 192.168.50.20 8080` | Test remote TCP connectivity to port 8080. |
| `nc -zv -w 3 192.168.50.20 22` | Test SSH TCP connectivity with a three-second timeout setting. |
| `nc -zv -w 3 192.168.50.20 80` | Test HTTP TCP connectivity with a three-second timeout setting. |
| `nc -l 8080` | Create a temporary Netcat listener on TCP/8080. |

### Socket Inspection Options

| Option | Purpose |
|---|---|
| `-l` | Display listening sockets. |
| `-t` | Display TCP sockets. |
| `-u` | Display UDP sockets. |
| `-n` | Display numeric addresses and port numbers. |
| `-p` | Display associated process information when available. |

### Exact-Port Socket Filtering

Supplementary diagnostic examples:

```bash
sudo ss -lntp 'sport = :22'
sudo ss -lntp 'sport = :80'
sudo ss -lntp 'sport = :8080'
```

Exact-port filtering avoids unintended substring matches, such as `grep ':80'` also matching port 8080.

### Netcat Options

| Option | Purpose |
|---|---|
| `-v` | Display verbose connection information. |
| `-z` | Test connectivity without normal application data transfer. |
| `-l` | Operate in listening mode. |
| `-w` | Configure the applicable connection or idle timeout. |

### Diagnostic Interpretation

| Observed Result | Possible Explanation |
|---|---|
| Successful connection | A TCP connection was established. |
| Connection refused | No listener exists or traffic is actively rejected. |
| Connection timeout | Traffic may be silently filtered, lost, or otherwise unanswered. |

The lab reproduced timeout, connection-refused, and successful connection conditions through controlled firewall and listener changes.

A TCP reset alone does not establish whether a destination port is closed or whether a firewall or another network component actively rejected the connection.

A successful TCP connection to a service port does not independently establish that the expected application protocol is functioning correctly.

These results provide diagnostic clues rather than definitive root-cause identification without supporting evidence.

---

## 10. Service and Socket Management

| Command | Purpose |
|---|---|
| `systemctl is-active nginx` | Inspect the current Nginx unit state. |
| `systemctl is-enabled nginx` | Inspect Nginx unit enablement configuration. |
| `systemctl is-active ssh.socket` | Inspect the SSH socket unit state. |
| `systemctl status ssh.socket` | Inspect SSH socket status and related information. |
| `sudo nginx -t` | Validate Nginx configuration and attempt to open referenced files. |
| `sudo systemctl reload nginx` | Request an Nginx configuration reload. |

### Service Inventory

```bash
systemctl list-unit-files --type=service --state=enabled
systemctl list-units --type=service --state=running --no-legend
```

### Service Counts

```bash
systemctl list-unit-files --type=service --state=enabled --no-legend | wc -l
systemctl list-units --type=service --state=running --no-legend | wc -l
```

These commands distinguish enabled service unit files from currently running service units.

An enabled service is not necessarily running, and a running service is not necessarily enabled.

### Controlled Configuration Change

Recommended sequence based on the documented Nginx validation and reload procedure:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Verify the service afterward:

```bash
systemctl is-active nginx
```

Application connectivity should also be verified rather than relying exclusively on the systemd unit state.

### SSH Socket Activation

During the lab, TCP/22 remained available while `ssh.socket` was active and `ssh.service` was inactive.

A subsequent SSH connection activated the SSH service.

This demonstrated the importance of checking service state, socket state, listening ports, and actual connectivity together.

---

## 11. HTTP Application Verification

| Command | Purpose |
|---|---|
| `curl http://ubuntu-server02` | Request and display HTTP response content. |
| `curl -I http://ubuntu-server02` | Send an HTTP HEAD request and display response headers. |
| `curl -v http://ubuntu-server02` | Display verbose HTTP connection and response information. |
| `curl http://192.168.50.20` | Test HTTP connectivity using the internal IPv4 address. |
| `curl -6 -v --max-time 5 'http://[fd00:50::20]'` | Test IPv6 HTTP connectivity with verbose output and a five-second overall time limit. |

### curl Options

| Option | Purpose |
|---|---|
| `-I` | Send an HTTP HEAD request when using HTTP. |
| `-v` | Display verbose diagnostic information. |
| `-6` | Restrict communication to IPv6. |
| `--max-time 5` | Limit the overall operation to five seconds. |

### HTTP Status Interpretation

| Status Code | Meaning |
|---|---|
| 200 OK | The request succeeded. |
| 403 Forbidden | The server understood the request but refuses to fulfill it. |
| 404 Not Found | The requested resource was not found or its existence was not disclosed. |

An HTTP error response can demonstrate that the application responded even though the requested operation was unsuccessful.

### Privileged Content Deployment

Representative syntax:

```bash
echo '<h1>Linux Networking Lab</h1>' | sudo tee /var/www/html/index.html
```

The `tee` command writes piped input to a file while also displaying it.

Using sudo with tee permits writing to an authorized privileged location.

Without the append option, tee overwrites the destination file.

The original lab used tee to deploy custom HTML content to the Nginx document root.

---

## 12. Process Inspection

| Command | Purpose |
|---|---|
| `ps aux \| grep nginx` | Inspect matching process information and ownership. |
| `pgrep -a nginx` | Display matching process IDs and command lines. |
| `ps -ef \| grep '[n]ginx'` | Inspect matching Nginx processes while avoiding a match against the grep command itself. |

### Diagnostic Use Case

Verify whether expected processes exist and inspect their execution context.

The lab identified an Nginx master process running as root and worker processes running under the less-privileged `www-data` account.

Process existence alone does not establish application availability.

---

## 13. Service and Application Log Analysis

| Command | Purpose |
|---|---|
| `sudo journalctl -u nginx -n 20` | Display recent Nginx journal entries. |
| `sudo journalctl -u nginx -f` | Follow new Nginx journal entries in real time. |
| `sudo journalctl -u nginx -b` | Display Nginx journal entries from the current boot. |
| `sudo tail -n 10 /var/log/nginx/access.log` | Inspect recent HTTP request records. |
| `sudo tail -n 10 /var/log/nginx/error.log` | Inspect recent Nginx error-log entries. |

### Journal Options

| Option | Purpose |
|---|---|
| `-u` | Filter entries by systemd unit. |
| `-n` | Display the specified number of recent journal entries. |
| `-f` | Follow new journal entries. |
| `-b` | Filter entries to the specified boot, or the current boot when no boot identifier is supplied. |
| `--since` | Filter entries beginning at a specified time. |
| `--no-pager` | Display output without an interactive pager. |

### Diagnostic Use Case

Correlate client-side symptoms with server-side events, timestamps, HTTP response codes, and service behavior.

---

## 14. Authentication and Login History

| Command | Purpose |
|---|---|
| `who` | Display recorded current login sessions. |
| `last -n 10` | Inspect recent recorded login history. |
| `sudo lastb -n 10` | Inspect recent failed-login records from btmp. |
| `sudo journalctl -u ssh --since "10 minutes ago"` | Inspect recent SSH service events. |

### Successful Public-Key Authentication

```bash
sudo journalctl -u ssh --since "30 minutes ago" | grep 'Accepted publickey'
```

### Failed Password Authentication

```bash
sudo journalctl -u ssh | grep 'Failed password' | tail
```

### Current-Day SSH Events

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

The current-day SSH journal command was used during foundational packet analysis to correlate a successful public-key authentication event with the corresponding SSH network connection.

Historical authentication events should be distinguished from events associated with the current investigation.

An empty btmp database does not independently establish that no authentication failures have occurred.

---

## 15. Host-Based Firewall — UFW

| Command | Purpose |
|---|---|
| `sudo ufw status verbose` | Inspect firewall status, default policies, and rules. |
| `sudo ufw status numbered` | Display firewall rules with rule numbers. |
| `sudo ufw allow 22/tcp` | Permit incoming TCP/22 traffic. |
| `sudo ufw allow 80/tcp` | Permit incoming TCP/80 traffic. |
| `sudo ufw allow 8080/tcp` | Permit incoming TCP/8080 traffic. |
| `sudo ufw enable` | Enable UFW. |
| `sudo ufw delete <rule-number>` | Delete the currently selected numbered firewall rule. |

The broad allow rules above represent documented commands and historical configuration examples, not a recommendation to expose services unnecessarily.

### Source-Restricted SSH Access

```bash
sudo ufw allow from 192.168.50.10 to any port 22 proto tcp
```

This permits incoming TCP/22 traffic from the specified Server01 IPv4 address.

### Temporary TCP Connectivity Testing

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

This rule was used during a controlled TCP connectivity exercise.

After the traffic was permitted, Server02 returned a TCP reset under the documented condition in which no application was listening on the destination port.

The absence of a listener was established through the controlled test configuration and supporting diagnostics, not solely from the TCP reset.

The temporary rule was removed after testing.

### Firewall Log Inspection

```bash
sudo journalctl -k | grep UFW | tail
```

### UFW Log Fields

| Field | Meaning |
|---|---|
| SRC | Source IP address |
| DST | Destination IP address |
| SPT | Source port |
| DPT | Destination port |
| PROTO | Transport or network protocol |
| IN | Incoming interface |
| OUT | Outgoing interface |
| UFW BLOCK | Logged blocked traffic |
| UFW ALLOW | Logged permitted traffic |

Not every firewall decision necessarily produces a log entry.

### Configuration Safety

Inspect existing firewall rules before making changes.

Rule numbers can change after a numbered rule is deleted.

Recheck the current rule list before performing additional numbered deletions.

Verify that required administrative access is permitted before enabling or modifying firewall policies.

---

## 16. User and Group Administration

| Command | Purpose |
|---|---|
| `id labadmin` | Inspect the user's UID, GID, and group memberships. |
| `groups labadmin` | Display group memberships. |
| `sudo -l` | Display permitted sudo operations for the current user. |
| `getent passwd labadmin` | Inspect the user's account database entry. |
| `getent passwd junior1` | Inspect the standard user's account database entry. |
| `getent passwd www-data` | Inspect the service account database entry. |
| `ls -l /etc/shadow` | Inspect password database file ownership and permissions without displaying its contents. |
| `sudo groupadd linuxadmins` | Create the administrative group. |
| `getent group linuxadmins` | Inspect the administrative group database entry. |
| `sudo usermod -aG linuxadmins labadmin` | Append labadmin to the supplementary group. |

### Supplementary Group Membership

The `-aG` combination adds the specified supplementary group without replacing existing supplementary memberships.

A new login session may be required before updated group membership becomes effective within the user's session.

The lab verified administrative and standard-user authorization boundaries.

---

## 17. File and Directory Access Control

### Shared Administrative Directory

The original Linux Command Reference documents the following configuration commands:

```bash
sudo mkdir /srv/linuxadmin-share
sudo chown root:linuxadmins /srv/linuxadmin-share
sudo chmod 770 /srv/linuxadmin-share
```

### Permission Inspection

```bash
ls -ld /srv/linuxadmin-share
ls -l /srv/linuxadmin-share/
```

### Standard-User Access Testing

```bash
sudo -u junior1 touch /srv/linuxadmin-share/junior1-test.txt
```

The documented test demonstrated that the unauthorized standard user could not create a file in the restricted administrative directory.

### Group Inheritance

```bash
sudo chmod g+s /srv/linuxadmin-share
```

The setgid bit on a directory causes newly created files to inherit the directory's group ownership.

The documented directory permission mode became 2770.

### umask Inspection

```bash
umask
```

The umask influences the initial permissions assigned to newly created files and directories.

### Permission-Path Inspection

```bash
namei -l /srv/linuxadmin-share/setgid-test2.txt
```

This displays ownership and permissions for individual path components.

A user may be unable to access a file even when its file-level permissions permit reading if a parent directory does not permit traversal.

---

## 18. Account and Password Security

| Command | Purpose |
|---|---|
| `getent passwd <username>` | Inspect account database information, including home directory and login shell. |
| `sudo passwd -S <username>` | Inspect account password status. |
| `sudo chage -l <username>` | Display password and account aging information. |

Replace the username placeholder with the intended account.

### Password Status Interpretation

| Status | Meaning |
|---|---|
| P | A usable password is set. |
| L | The password is locked. |
| NP | No password is set. |

These values describe password status and do not independently establish whether every authentication method is permitted.

Disabling SSH password authentication does not remove the user's Linux account password.

### Service Account Security

The `www-data` account was inspected as part of the documented service account review.

Its configured non-login shell demonstrated the distinction between an application service identity and a normal interactive user account.

---

## 19. Package and Security Update Management

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh available package information. |
| `apt list --upgradable` | Display packages with available upgrades. |
| `apt policy openssh-server` | Inspect installed and candidate OpenSSH package versions. |
| `sudo apt upgrade --simulate` | Simulate the proposed package upgrade without applying package changes. |
| `sudo apt upgrade` | Apply available package upgrades according to apt upgrade behavior. |

### Security Update Inspection

```bash
apt list --upgradable 2>/dev/null | grep -- '-security'
```

This filters the available upgrade listing for entries containing the specified security repository text.

It is a useful preliminary inspection but does not independently identify every package affected by a security vulnerability.

### Documented Update Workflow

1. Refresh package information.
2. Review available upgrades.
3. Inspect relevant security updates and package versions.
4. Simulate the upgrade.
5. Apply the upgrade.
6. Check for remaining upgrades.
7. Determine whether a reboot is required.
8. Verify service availability and security controls after reboot.

The original lab documented package upgrades and subsequent reboot verification.

---

## 20. Reboot and Post-Patch Verification

### Reboot Requirement

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"
```

This checks for the reboot-required marker and displays its contents when the preceding operations succeed.

The fallback message can also appear if reading an existing marker fails, so unexpected results should be investigated.

### Controlled Reboot

```bash
sudo reboot
```

### Running Kernel Verification

```bash
uname -r
```

### Post-Reboot Checks

```bash
ip -br addr
systemctl is-active nginx
systemctl is-active ssh.socket
sudo ss -lntp
sudo ufw status verbose
```

Remote SSH and HTTP connectivity should also be verified from the appropriate client.

These checks help confirm that network configuration, expected listeners, service availability, and firewall policy remain operational following maintenance.

---

## 21. Permission and Exposure Auditing

### World-Writable File Inspection

```bash
find /srv/linuxadmin-share -type f -perm -002 -ls
```

### World-Writable Directory Inspection

```bash
find /srv/linuxadmin-share -type d -perm -002 -ls
```

The `-perm -002` condition matches entries with the other-write permission bit set.

### Exact Permission Inspection

```bash
find /srv/linuxadmin-share -perm 0777 -ls
```

This searches for entries with the specified exact permission mode.

It is not a comprehensive search for every possible insecure permission configuration.

### Standard-User Configuration Write Test

```bash
sudo -u junior1 test -w /etc/ssh/sshd_config && echo "WRITABLE" || echo "NOT WRITABLE"
```

This checks whether the standard account can write to the specified main SSH configuration file.

The result applies to the tested path and account.

It does not independently establish the permissions of every SSH configuration drop-in or parent directory.

---

## 22. Terminal Session Management — tmux

| Command | Purpose |
|---|---|
| `tmux new -s <session-name>` | Create a named terminal session. |
| `tmux attach -t <session-name>` | Attach to an existing named session. |
| `tmux ls` | List available tmux sessions. |

Replace the session-name placeholder with the intended session name.

Terminal multiplexing is useful for maintaining separate diagnostic sessions while monitoring packet captures, service logs, and connectivity tests.

---

## 23. Packet Capture — tcpdump

### Protocol-Specific Capture

| Command | Purpose |
|---|---|
| `sudo tcpdump -ni enp0s8 icmp` | Capture IPv4 ICMP traffic on the internal interface. |
| `sudo tcpdump -ni enp0s8 arp` | Capture ARP traffic on the internal interface. |
| `sudo tcpdump -ni enp0s3 port 53` | Capture traffic involving DNS service port 53 on the external interface. |
| `sudo tcpdump -nni enp0s8 'tcp port 8080'` | Capture TCP traffic involving port 8080. |
| `sudo tcpdump -nni enp0s8 'tcp dst port 80'` | Capture TCP traffic destined for port 80. |
| `sudo tcpdump -nni enp0s8 'tcp src port 80'` | Capture TCP traffic originating from port 80. |

### Direction-Specific ICMP Capture

```bash
sudo tcpdump -nni enp0s8 'icmp and src host 192.168.50.10' -c 1
sudo tcpdump -nni enp0s8 'icmp and dst host 192.168.50.10' -c 1
```

These filters distinguish traffic sourced from and destined for Server01.

### Host and Port Filtering

```bash
sudo tcpdump -nni enp0s8 'host 192.168.50.10 and tcp port 80'
```

This restricts the capture to TCP/80 traffic involving Server01.

### Historical HTTP Capture Generation

The original Linux Command Reference documents:

```bash
sudo tcpdump -nni enp0s8 'host 192.168.50.10 and tcp port 80' -c 10 -w ~/lab-http.pcap
```

This saves the documented HTTP traffic capture to a PCAP file.

The historical `lab-http.pcap` has not been established as identical to the subsequently supplied foundational HTTP capture.

The original capture statistics remain historical observations and should not be attributed to a different capture solely because the protocol and packet count are similar.

### Save the Foundational DNS Capture

```bash
sudo tcpdump -nni enp0s3 port 53 -c 8 -w ~/04-dns-a-aaaa-server02-resolver.pcap
```

The original command reference records eight captured DNS packets containing A and AAAA query-and-response traffic.

### Inspect Saved Capture Files

```bash
ls -lh ~/lab-http.pcap
file ~/lab-http.pcap
sudo tcpdump -nn -r ~/lab-http.pcap
sudo tcpdump -nn -r ~/lab-http.pcap 'tcp dst port 80'
```

These commands reference the historically documented capture filename.

They do not establish that the original file is present in the current evidence collection.

### tcpdump Options and Filters

| Option or Filter | Purpose |
|---|---|
| `-n` | Disable address-to-name conversion. |
| `-nn` | Disable address and service-name conversion. |
| `-i` | Select the capture interface. |
| `-c` | Limit the number of packets processed. |
| `-w` | Write captured packets to a capture file. |
| `-r` | Read packets from an existing capture file. |
| `host` | Match traffic involving the specified host. |
| `src host` | Match the specified source host. |
| `dst host` | Match the specified destination host. |
| `tcp port` | Match TCP traffic involving the specified port. |
| `tcp src port` | Match the specified TCP source port. |
| `tcp dst port` | Match the specified TCP destination port. |

### Raw Packet Capture Verification

The verified Homelab 2 packet capture collection includes:

| Capture Category | PCAP Files | Verified Packets |
|---|---:|---:|
| Foundational packet analysis | 7 | 46 |
| Guided troubleshooting tickets | 11 | 608 |
| **Total** | **18** | **654** |

All 18 supplied PCAP files were checked for packet-record integrity and packet counts during the portfolio evidence audit.

The original capture files were preserved without modification.

Historical tcpdump kernel-drop statistics cannot be independently reconstructed from the packet records in the supplied classic PCAP files.

The verified capture collection supports the documented foundational exercises and guided troubleshooting tickets.

Packet capture verification does not represent additional completed independent troubleshooting tickets.

Verification of packet-record integrity does not independently establish that every capture is suitable for unrestricted public distribution.

### Diagnostic Use Case

Packet capture provides evidence for investigating:

- ARP and neighbor resolution.
- ICMP connectivity.
- DNS query and response behavior.
- TCP connection establishment.
- TCP retransmissions and resets.
- HTTP application communication.
- Firewall filtering and service listener availability.

Packet visibility depends on the selected interface, capture filter, capture point, and observation interval.

Detailed Wireshark analysis is maintained in the separate Linux and Wireshark troubleshooting section.

---

## 24. Shell Command Chaining

The `&&` shell operator executes the next command only when the preceding command exits successfully.

```bash
hostname && uptime && df -h
```

The `||` operator executes the next command when the preceding command or command list exits unsuccessfully.

These operators support conditional administrative checks and controlled command execution.

They are shell operators rather than standalone Linux commands.

---

## 25. Structured Troubleshooting Reference

| Diagnostic Area | Primary Tools |
|---|---|
| Interface state and addressing | ip addr, ip link |
| Routing and path selection | ip route, tracepath |
| Network reachability | ping |
| Neighbor resolution | ip neigh |
| Hostname resolution | getent, resolvectl, dig |
| Persistent network configuration | netplan |
| Remote administration | ssh |
| SSH configuration validation | sshd |
| Secure file transfer | scp, rsync |
| TCP connectivity | nc |
| Listening sockets | ss |
| Service management | systemctl |
| HTTP application verification | curl |
| Process inspection | ps, pgrep |
| Log analysis | journalctl, tail |
| Firewall inspection | ufw |
| User and group administration | id, groups, getent |
| File and directory permissions | ls, chmod, chown, namei |
| Account security | passwd, chage |
| Permission auditing | find, test |
| Package management | apt |
| Terminal session management | tmux |
| Packet analysis | tcpdump, Wireshark |

### General Troubleshooting Methodology

1. Verify IP addressing and interface configuration.
2. Inspect interface operational state.
3. Verify route selection and neighbor resolution.
4. Test network-layer reachability.
5. Verify hostname and DNS resolution when applicable.
6. Inspect firewall policy and transport-layer connectivity.
7. Verify destination listeners and service state.
8. Test application functionality.
9. Correlate packet captures and logs when additional evidence is required.
10. Implement an appropriate corrective action.
11. Verify that the original symptom has been resolved.

Troubleshooting should follow available evidence rather than a rigid command sequence.

This methodology is a general diagnostic framework rather than an additional completed troubleshooting ticket.

---

## Skills Demonstrated

- Linux command-line administration.
- Network interface and addressing diagnostics.
- IPv4 and IPv6 route analysis.
- Neighbor resolution troubleshooting.
- DNS and hostname-resolution diagnostics.
- Persistent Netplan configuration.
- SSH remote administration and authentication.
- SSH configuration validation and hardening.
- Secure file transfer and synchronization.
- TCP connectivity and socket inspection.
- Linux service and process management.
- HTTP application verification.
- Authentication and service log analysis.
- Host-based firewall administration.
- Linux user and group management.
- File and directory access control.
- Account and password status inspection.
- Least-privilege security verification.
- Package and security update management.
- Post-reboot service verification.
- Command-line packet capture.
- Structured troubleshooting and technical documentation.

---

## Source Documentation

This reference is based on the original Homelab 2 Linux Command Reference:

`Linux_Command_Reference_FINAL.docx`

Representative and supplementary diagnostic examples are included for readability and reuse.

These examples are not presented as verbatim terminal transcripts or additional completed lab exercises.

Detailed infrastructure configurations, observed results, and troubleshooting activities are maintained in their corresponding documentation.

---

## Scope and Safety

Configuration-changing commands should only be executed within authorized environments after reviewing their potential impact.

Temporary diagnostic listeners and firewall permissions should be removed when testing is complete.

Packet captures, configuration files, and diagnostic logs should be reviewed for sensitive information before being shared or published.

No passwords, private keys, password hashes, or authentication secrets are reproduced in this reference.

The documented activities were performed within a controlled homelab environment and do not represent production infrastructure administration or production incident response.

---

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
- [Network Services and Security](network-services-and-security.md)
