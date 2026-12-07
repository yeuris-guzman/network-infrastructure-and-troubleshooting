
# Linux Networking Command Reference

## Overview

This reference documents Linux commands and diagnostic techniques practiced throughout the network infrastructure and troubleshooting homelab.

The commands support:

- Network interface and IP configuration verification.
- IPv4 and IPv6 routing diagnostics.
- ARP and neighbor discovery troubleshooting.
- Hostname resolution and DNS diagnostics.
- Persistent network configuration.
- Secure remote administration.
- Network service management.
- Transport-layer and application-layer verification.
- Host-based firewall administration.
- Packet capture and traffic analysis.
- Package management and security patching.
- Account security and permission auditing.
- Authentication and service log analysis.
- Structured troubleshooting and post-change verification.

Representative and supplementary command examples are included for technical reference and reproducibility.

---

## 1. Network Interfaces and Addressing

| Command | Purpose |
| --- | --- |
| `ip -br addr` | Display a concise summary of interface state and assigned IP addresses. |
| `ip addr` | Display detailed network interface and IP addressing information. |
| `ip -br addr show enp0s8` | Inspect addressing on the internal network interface. |
| `ip link show` | Inspect network interface state and link-layer information. |
| `ip -4 addr` | Display IPv4 addressing information. |
| `ip -6 addr` | Display IPv6 addressing information. |

### Documented Network Interfaces

| Interface | Network | Purpose |
| --- | --- | --- |
| `enp0s3` | VirtualBox NAT | External network connectivity |
| `enp0s8` | VirtualBox Internal Network (`labnet`) | Private server-to-server communication |

### Documented Internal Addressing

| Server | IPv4 Address | IPv6 Address |
| --- | --- | --- |
| Ubuntu-Server01 | `192.168.50.10/24` | `fd00:50::10/64` |
| Ubuntu-Server02 | `192.168.50.20/24` | `fd00:50::20/64` |

The IPv6 addresses belong to the Unique Local Address (ULA) range.

### Diagnostic Use Case

Verify interface state, assigned addresses, prefix lengths, and the expected network interface before investigating higher-layer connectivity problems.

An interface being administratively UP does not independently establish successful network communication.

---

## 2. Routing and Network Reachability

| Command | Purpose |
| --- | --- |
| `ip route` | Display the IPv4 routing table. |
| `ip -6 route` | Display the IPv6 routing table. |
| `ip route get 192.168.50.20` | Inspect the selected IPv4 route toward Server02. |
| `ip route get 8.8.8.8` | Inspect the selected route toward an external IPv4 destination. |
| `ip -6 route get fd00:50::20` | Inspect the selected IPv6 route toward Server02. |
| `ping -c 4 192.168.50.20` | Test IPv4 ICMP reachability to Server02. |
| `ping -6 -c 4 fd00:50::20` | Test IPv6 ICMP reachability to Server02. |
| `ping -c 4 8.8.8.8` | Test ICMP reachability to an external IPv4 destination. |

### Route Selection Verification

```bash
ip route get 192.168.50.20
ip -6 route get fd00:50::20
```

Route lookup commands identify the route selected by the operating system, including relevant interface, source address, and next-hop information when applicable.

A successful route lookup does not prove that the destination is reachable.

### Dual-Stack Reachability Verification

```bash
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
```

IPv4 and IPv6 connectivity must be verified independently.

Successful ICMP communication does not establish that a particular TCP or UDP service is accessible.

Unsuccessful ICMP communication does not independently establish that the destination is offline because ICMP traffic may be filtered.

---

## 3. ARP and Neighbor Discovery

| Command | Purpose |
| --- | --- |
| `ip neigh` | Display IPv4 and IPv6 neighbor cache entries. |
| `ip neigh show 192.168.50.20` | Inspect the neighbor entry associated with Server02's IPv4 address. |
| `ip -4 neigh` | Display IPv4 neighbor entries. |
| `ip -6 neigh` | Display IPv6 neighbor entries. |

IPv4 uses Address Resolution Protocol (ARP) to resolve local IPv4 addresses to link-layer addresses.

IPv6 uses Neighbor Discovery Protocol (NDP), which operates through ICMPv6.

### Neighbor Cache Removal

Documented command template:

```bash
sudo ip neigh del <IP-address> dev <interface>
```

Replace the placeholders with the intended destination address and interface.

Representative lab example:

```bash
sudo ip neigh del 192.168.50.20 dev enp0s8
```

Removing a neighbor cache entry may cause the operating system to perform address resolution again when communication resumes.

This is a configuration-changing diagnostic operation and should only be performed when justified by the available evidence.

### Neighbor State Interpretation

| State | General Meaning |
| --- | --- |
| `REACHABLE` | The neighbor has recently been confirmed reachable. |
| `STALE` | The cached address remains available but has not recently been confirmed. |
| `DELAY` | Reachability confirmation has been deferred temporarily. |
| `PROBE` | Active neighbor reachability verification is occurring. |
| `INCOMPLETE` | Address resolution has not yet completed. |
| `FAILED` | Neighbor resolution or reachability verification failed. |

A `STALE` entry is not necessarily an indication of a connectivity problem.

### Diagnostic Use Case

Investigate local network communication failures when interface addressing and route selection appear correct.

Correlate neighbor cache information with packet captures and actual connectivity tests before determining the root cause.

---

## 4. Hostname Resolution and DNS

| Command | Purpose |
| --- | --- |
| `getent hosts ubuntu-server01` | Inspect system hostname resolution for Server01. |
| `getent hosts ubuntu-server02` | Inspect system hostname resolution for Server02. |
| `cat /etc/hosts` | Inspect local hostname mappings. |
| `resolvectl status` | Display systemd-resolved configuration and per-interface DNS information. |
| `cat /etc/resolv.conf` | Inspect the resolver configuration referenced by applications. |
| `resolvectl query ubuntu.com` | Perform hostname resolution through systemd-resolved. |
| `resolvectl query -t A ubuntu.com` | Query IPv4 address records. |
| `resolvectl query -t AAAA ubuntu.com` | Query IPv6 address records. |
| `sudo resolvectl flush-caches` | Clear systemd-resolved's local DNS caches. |

### Local Hostname Resolution

```bash
getent hosts ubuntu-server01
getent hosts ubuntu-server02
```

These commands query the system's configured name-resolution sources.

They are useful when diagnosing incorrect local hostname mappings or unexpected destination addresses.

During the lab, hostname resolution inspection helped identify an inherited hostname mapping that caused Server02 to establish an SSH connection back to itself.

### DNS Record Verification

```bash
resolvectl query -t A ubuntu.com
resolvectl query -t AAAA ubuntu.com
```

| Record Type | Purpose |
| --- | --- |
| A | IPv4 address record |
| AAAA | IPv6 address record |

A successful AAAA record lookup does not establish that the DNS query itself was transported over IPv6.

DNS results may originate from cached information or other configured resolution sources.

### DNS Cache Management

```bash
sudo resolvectl flush-caches
```

This command clears the local caches maintained by systemd-resolved.

It does not clear upstream DNS server caches.

### Diagnostic Use Case

Distinguish hostname resolution failures from general IP connectivity failures.

Compare the results of direct IP connectivity tests with hostname-based tests and inspect the resolver configuration when appropriate.

---

## 5. Persistent Network Configuration — Netplan

| Command | Purpose |
| --- | --- |
| `ls -l /etc/netplan/` | Inspect Netplan configuration files and permissions. |
| `sudo netplan get` | Display the merged Netplan configuration. |
| `sudo netplan generate` | Generate backend network configuration and identify configuration errors. |
| `sudo netplan try` | Temporarily apply configuration changes with confirmation and rollback behavior. |
| `sudo netplan apply` | Apply the Netplan configuration. |

### Configuration File Permissions

Documented Server01 example:

```bash
sudo chmod 600 /etc/netplan/50-hostonly.yaml
```

Documented Server02 example:

```bash
sudo chmod 600 /etc/netplan/50-labnet.yaml
```

Permission mode `600` grants read and write access to the file owner while removing permissions for the group and other users.

The historical filename `50-hostonly.yaml` does not indicate that the interface was connected to a VirtualBox Host-Only Network.

The private lab interface used the VirtualBox Internal Network named `labnet`.

### Configuration Validation

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

The documented workflow included configuration generation, merged configuration inspection, and controlled application of the intended network settings.

Netplan configuration files may be merged together, making it important to inspect the effective configuration rather than reviewing only one YAML file.

### Post-Change Verification

```bash
ip -br addr show enp0s8
ip route
ip -6 route
```

From Server01:

```bash
ping -c 4 192.168.50.20
ping -6 -c 4 fd00:50::20
```

### Operational Precautions

Network configuration changes can interrupt remote administrative connectivity.

Use an available console or another recovery method when modifying critical network settings.

Although `netplan try` provides confirmation and rollback behavior, verify that the intended configuration or rollback actually occurred.

Detailed implementation information is maintained in the dedicated Netplan configuration documentation.

---

## 6. Secure Remote Administration — SSH

| Command | Purpose |
| --- | --- |
| `ssh-keygen -t ed25519` | Generate an Ed25519 SSH key pair. |
| `ssh-copy-id labadmin@ubuntu-server02` | Install the user's public key on Server02. |
| `ssh-copy-id labadmin@ubuntu-server01` | Install the user's public key on Server01. |
| `ssh labadmin@ubuntu-server02` | Establish an SSH session with Server02. |
| `ssh -v labadmin@ubuntu-server02` | Display verbose SSH connection and authentication diagnostics. |
| `sudo sshd -t` | Validate SSH daemon configuration. |
| `sudo sshd -T` | Display effective SSH daemon configuration. |
| `sudo systemctl reload ssh` | Request an SSH configuration reload. |

### SSH Verbosity Levels

```bash
ssh -v labadmin@ubuntu-server02
ssh -vv labadmin@ubuntu-server02
ssh -vvv labadmin@ubuntu-server02
```

Increasing verbosity provides additional connection and authentication diagnostic information.

Begin with `-v` and increase verbosity when additional information is necessary.

### Remote Command Execution

```bash
ssh labadmin@ubuntu-server02 "ip -br addr"
```

This executes a command on the remote system without maintaining an interactive remote shell.

### Privileged Remote Administration

Representative example:

```bash
ssh -t labadmin@ubuntu-server02 "sudo command"
```

Replace `command` with the intended authorized administrative command.

The `-t` option requests a pseudo-terminal, allowing interactive programs such as sudo to request input when necessary.

SSH authentication does not automatically grant administrative privileges.

### SSH Configuration Precedence Diagnostics

```bash
sudo grep -Rni '^[[:space:]]*PasswordAuthentication' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

This command searches the main SSH configuration and configuration directory for matching `PasswordAuthentication` directives.

It identifies configured values and their locations but does not independently determine the effective setting.

Inspect the effective configuration separately:

```bash
sudo sshd -T
```

Supplementary filtered example:

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication) '
```

### Documented Security Settings

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

These settings represent the documented SSH hardening baseline.

Disabling SSH password authentication does not remove the underlying Linux account password or independently disable every alternative authentication method.

### Controlled Configuration Reload

```bash
sudo sshd -t && sudo systemctl reload ssh
```

The reload executes only if configuration validation succeeds.

Maintain an existing administrative session when modifying remote authentication settings and verify a new SSH connection before closing the original session.

### Diagnostic Use Case

Distinguish SSH transport connectivity, hostname resolution, host identity, authentication, configuration precedence, and administrative authorization problems.

The documented TCP/22 configuration represents a historical infrastructure baseline. Subsequent troubleshooting exercises may use different SSH ports.

---

## 7. Secure File Transfer — SCP and rsync

### SCP

| Command | Purpose |
| --- | --- |
| `scp file.txt labadmin@ubuntu-server02:~/` | Copy a local file to Server02. |
| `scp labadmin@ubuntu-server02:~/file.txt ~/` | Copy a remote file to the local system. |
| `scp -r directory/ labadmin@ubuntu-server02:~/` | Recursively copy a directory to Server02. |

The `-r` option recursively copies a directory and its contents.

SCP uses SSH for secure file transfer.

### rsync

Local-to-remote synchronization:

```bash
rsync -av source/ labadmin@ubuntu-server02:destination/
```

Remote-to-local synchronization:

```bash
rsync -av labadmin@ubuntu-server02:source/ destination/
```

| Option | Purpose |
| --- | --- |
| `-a` | Enable archive mode, including recursive synchronization and preservation of applicable file attributes. |
| `-v` | Display verbose synchronization information. |

A trailing slash on the source directory indicates that its contents should be synchronized rather than the source directory itself.

### Diagnostic Use Case

Verify remote file transfer, directory synchronization, destination permissions, and transferred content.

These examples use representative filenames and directory paths.

---

## 8. TCP Connectivity and Network Sockets

| Command | Purpose |
| --- | --- |
| `sudo ss -lntp` | Display listening TCP sockets and associated process information when available. |
| `sudo ss -lnup` | Display listening or unconnected UDP sockets and associated process information when available. |
| `ss -tunp` | Inspect TCP and UDP socket information beyond listening-only inspection. |
| `sudo ss -lntp \| grep ':22'` | Filter TCP listener output for entries containing the specified text. |
| `sudo ss -lntp \| grep ':80'` | Filter TCP listener output for entries containing the specified text. |
| `nc -vz ubuntu-server02 22` | Test remote TCP connectivity to SSH. |
| `nc -vz ubuntu-server02 80` | Test remote TCP connectivity to HTTP. |
| `nc -vz 192.168.50.20 8080` | Test remote TCP connectivity to port 8080. |
| `nc -l 8080` | Create a temporary TCP listener on port 8080. |

### ss Options

| Option | Purpose |
| --- | --- |
| `-l` | Display listening sockets. |
| `-n` | Display numeric addresses and ports. |
| `-t` | Display TCP sockets. |
| `-u` | Display UDP sockets. |
| `-p` | Display associated process information when available. |

UDP is connectionless and does not establish TCP-style connections.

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
| --- | --- |
| `-v` | Display verbose connection information. |
| `-z` | Test connectivity without normal application data transfer. |
| `-l` | Operate in listening mode. |

### Diagnostic Interpretation

| Observed Result | Possible Explanation |
| --- | --- |
| Successful connection | A TCP connection was established. |
| Connection refused | No listener exists or traffic is actively rejected. |
| Connection timeout | Traffic may be silently filtered, lost, or otherwise unanswered. |

These results provide diagnostic clues rather than definitive root-cause identification.

The lab reproduced timeout, connection-refused, and successful connection conditions through controlled firewall and listener changes.

### Listener Scope

A listening socket does not independently establish remote accessibility.

Inspect the listening address, firewall policy, routing, and actual remote connectivity.

A loopback-only listener is not directly accessible through the server's external or internal network interfaces.

---

## 9. Service Management and Socket Activation

| Command | Purpose |
| --- | --- |
| `systemctl is-active nginx` | Inspect the current Nginx unit state. |
| `systemctl is-enabled nginx` | Inspect Nginx unit enablement configuration. |
| `systemctl is-active ssh` | Inspect the current SSH service state. |
| `systemctl is-active ssh.socket` | Inspect the SSH socket unit state. |
| `systemctl status ssh.socket` | Display SSH socket status and associated information. |
| `sudo nginx -t` | Validate Nginx configuration syntax and attempt to open referenced files. |
| `sudo systemctl reload nginx` | Request an Nginx configuration reload. |

### Systemd Service Auditing

Display enabled service unit files:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Display currently running service units:

```bash
systemctl list-units --type=service --state=running
```

Count enabled service unit files:

```bash
systemctl list-unit-files --type=service --state=enabled --no-legend | wc -l
```

Count running service units:

```bash
systemctl list-units --type=service --state=running --no-legend | wc -l
```

### Documented Service Counts

| Classification | Observed Count |
| --- | --- |
| Enabled service unit files | 49 |
| Running services | 18 |

These counts represent observations made during the documented exercise rather than permanent characteristics of the server.

An enabled service is not necessarily currently running.

A running service does not necessarily expose a network listener.

### SSH Socket Activation Diagnostics

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
systemctl status ssh.socket
sudo ss -lntp
```

The lab demonstrated that `ssh.service` could be inactive while systemd maintained the TCP/22 listening socket through `ssh.socket`.

An incoming SSH connection successfully activated the service.

An inactive service unit does not necessarily establish a service outage when socket activation is in use.

### Controlled Configuration Change

Recommended command sequence based on the documented validation and reload procedure:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Verify the service state afterward:

```bash
systemctl is-active nginx
```

The conditional operator prevents the reload from executing if configuration validation fails.

Verify application connectivity after the reload rather than relying exclusively on the systemd unit state.

---

## 10. HTTP Application Verification

| Command | Purpose |
| --- | --- |
| `curl http://ubuntu-server02` | Request and display HTTP response content. |
| `curl -I http://ubuntu-server02` | Send an HTTP HEAD request and display response headers. |
| `curl -v http://ubuntu-server02` | Display verbose connection and HTTP diagnostic information. |
| `curl http://192.168.50.20` | Test HTTP connectivity using the internal IPv4 address. |

### IPv6 HTTP Verification

Documented diagnostic example:

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

Supplementary example with explicit URL globbing suppression:

```bash
curl -6 -g -v --max-time 5 'http://[fd00:50::20]'
```

| Option | Purpose |
| --- | --- |
| `-6` | Use IPv6 for the connection. |
| `-g` | Disable curl URL globbing. |
| `-v` | Display verbose diagnostic information. |
| `--max-time 5` | Limit the overall operation to five seconds. |

The documented IPv6 HTTP test returned `HTTP/1.1 200 OK`.

Successful IPv6 HTTP connectivity does not establish IPv6 SSH connectivity.

### HTTP Status Interpretation

| Status Code | Meaning |
| --- | --- |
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

Using sudo with tee permits writing to an authorized privileged file location.

Without the append option, tee overwrites the destination file.

### Diagnostic Use Case

Verify application-layer connectivity, HTTP response codes, expected content delivery, and differences between transport connectivity and application functionality.

---

## 11. Process Inspection

| Command | Purpose |
| --- | --- |
| `ps aux \| grep nginx` | Inspect matching process information, including process ownership. |
| `pgrep -a nginx` | Display matching process IDs and command lines. |

The ps and grep combination may also display the grep process itself.

### Diagnostic Use Case

Verify whether expected processes exist and inspect their execution context.

The lab identified an Nginx master process running as root and worker processes running under the less-privileged `www-data` account.

Process existence alone does not establish that the application is healthy or remotely accessible.

---

## 12. Service and Application Log Analysis

| Command | Purpose |
| --- | --- |
| `sudo journalctl -u nginx -n 20` | Display recent Nginx journal entries. |
| `sudo journalctl -u nginx -f` | Follow new Nginx journal entries in real time. |
| `sudo journalctl -u nginx -b` | Display Nginx journal entries from the current boot. |
| `sudo tail -n 10 /var/log/nginx/access.log` | Inspect recent HTTP request records. |
| `sudo tail -n 10 /var/log/nginx/error.log` | Inspect recent Nginx error-log entries. |

### journalctl Options

| Option | Purpose |
| --- | --- |
| `-u` | Filter journal entries by systemd unit. |
| `-n` | Display a specified number of recent entries. |
| `-f` | Follow new journal entries. |
| `-b` | Restrict entries to the current boot when no other boot is specified. |
| `--since` | Restrict entries to a specified starting time. |
| `--no-pager` | Display output without invoking a pager. |

### Diagnostic Use Case

Correlate client-side symptoms with server-side events, timestamps, service state, HTTP response codes, and application behavior.

A controlled HTTP 404 response was recorded in the Nginx access log without a corresponding new error-log entry.

Different logging sources may contain different evidence.

Historical log entries should be distinguished from events associated with the current troubleshooting exercise.

---

## 13. Host-Based Firewall — UFW

| Command | Purpose |
| --- | --- |
| `sudo ufw status verbose` | Inspect firewall status, policies, and rules. |
| `sudo ufw status numbered` | Display firewall rules with rule numbers. |
| `sudo ufw allow 22/tcp` | Permit incoming TCP/22 traffic. |
| `sudo ufw allow 80/tcp` | Permit incoming TCP/80 traffic. |
| `sudo ufw enable` | Enable UFW. |

The unrestricted SSH and HTTP rules represent historical configuration steps rather than the final documented source-restricted IPv4 baseline.

### Default Firewall Policies

Documented policy configuration:

| Direction | Policy |
| --- | --- |
| Incoming | Deny |
| Outgoing | Allow |

Representative policy configuration commands:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

### Source-Based Access Restrictions

Documented source-restricted SSH rule:

```bash
sudo ufw allow from 192.168.50.10 to any port 22 proto tcp
```

This permits incoming IPv4 SSH traffic from Server01.

Representative source-restricted HTTP rule:

```bash
sudo ufw allow from 192.168.50.10 to any port 80 proto tcp
```

### Documented Firewall Baseline — October 23, 2026

| Address Family | Protocol | Destination Port | Allowed Source |
| --- | --- | --- | --- |
| IPv4 | TCP | 22 | `192.168.50.10` |
| IPv4 | TCP | 80 | `192.168.50.10` |
| IPv6 | TCP | 80 | Anywhere (IPv6) |

The IPv6 HTTP rule had a broader source scope than the corresponding IPv4 rule.

The broader IPv6 HTTP permission was not remediated during the documented Netplan cleanup.

IPv6 SSH connectivity was not established by the documented tests.

These rules represent a historical infrastructure baseline and may differ from configurations used in subsequent troubleshooting exercises.

### Controlled TCP Connectivity Testing

The following rule was used during a temporary diagnostic exercise on Server02:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

The rule permitted TCP/8080 traffic from Server01.

After allowing the traffic, a connection attempt received a TCP reset because no application was listening on the destination port.

The temporary rule was removed after testing.

### Numbered Rule Removal

```bash
sudo ufw status numbered
```

Documented command template:

```bash
sudo ufw delete <rule-number>
```

Replace the placeholder with the currently displayed number of the intended rule.

Firewall rule numbers may change following deletion.

Inspect the numbered rule list again before removing another rule.

### Firewall Log Inspection

```bash
sudo journalctl -k | grep UFW | tail
```

This filters recorded kernel journal output for matching UFW entries and displays the final output lines.

Firewall logs may contain source addresses, destination addresses, protocols, destination ports, and filtering actions.

The absence of a matching log entry does not independently establish that traffic was permitted.

### Operational Precautions

Review existing firewall rules and preserve authorized administrative access before enabling or modifying firewall policies.

Verify connectivity and the intended firewall configuration after making changes.

### Diagnostic Use Case

Distinguish firewall filtering from application availability, listener configuration, routing, and authentication problems.

---

## 14. Packet Capture — tcpdump

### Representative TCP Capture

```bash
sudo tcpdump -nni enp0s8 'tcp port 8080'
```

### IPv4 ICMP Capture

```bash
sudo tcpdump -nni enp0s8 icmp
```

### ARP Capture

```bash
sudo tcpdump -nni enp0s8 arp
```

### DNS-Port Traffic Capture

```bash
sudo tcpdump -nni enp0s8 'port 53'
```

The `port 53` filter matches traffic involving port 53.

It does not independently establish that the captured traffic contains valid DNS messages.

### HTTP Traffic Direction Filtering

Traffic destined for TCP/80:

```bash
sudo tcpdump -nni enp0s8 'tcp dst port 80'
```

Traffic originating from TCP/80:

```bash
sudo tcpdump -nni enp0s8 'tcp src port 80'
```

### Host-Based Capture Filtering

```bash
sudo tcpdump -nni enp0s8 'host 192.168.50.10'
```

### Packet Count Limitation

```bash
sudo tcpdump -nni enp0s8 -c 10 'tcp port 80'
```

### Save a Packet Capture

```bash
sudo tcpdump -nni enp0s8 -c 10 -w ~/lab-http.pcap 'host 192.168.50.10 and tcp port 80'
```

### Verify Capture File

```bash
ls -lh ~/lab-http.pcap
```

This displays capture file information, including its size.

File existence and size do not independently establish that the intended traffic was captured.

### Read a Saved Capture

```bash
tcpdump -nn -r ~/lab-http.pcap
```

Read permissions on the capture file are required.

### Filter a Saved Capture

```bash
sudo tcpdump -nn -r ~/lab-http.pcap 'tcp dst port 80'
```

### tcpdump Options and Filters

| Option or Filter | Purpose |
| --- | --- |
| `-nn` | Disable hostname and service-name resolution. |
| `-i enp0s8` | Capture traffic on the internal network interface. |
| `-c 10` | Stop after processing ten matching packets. |
| `-w` | Write captured packets to a capture file. |
| `-r` | Read packets from an existing capture file. |
| `icmp` | Match IPv4 ICMP traffic. |
| `arp` | Match ARP traffic. |
| `port 53` | Match traffic involving port 53. |
| `tcp port 8080` | Match TCP traffic involving port 8080. |
| `tcp dst port 80` | Match TCP traffic destined for port 80. |
| `tcp src port 80` | Match TCP traffic originating from port 80. |
| `host 192.168.50.10` | Match traffic involving the specified host. |

### Diagnostic Use Case

Inspect TCP connection attempts and distinguish unanswered SYN packets from TCP resets and successful connection establishment.

Packet captures provide evidence of observed traffic at the selected capture location.

The absence of a packet in a capture does not independently establish that the packet was never transmitted elsewhere in the network.

Detailed packet captures, Wireshark display filters, and incident-specific analysis are maintained separately within the Linux and Wireshark troubleshooting portion of the project.

---

## 15. Package Management and Security Patching

| Command | Purpose |
| --- | --- |
| `sudo apt update` | Refresh available package metadata. |
| `apt list --upgradable` | Display installed packages with available upgrades. |
| `apt policy openssh-server` | Inspect installed and candidate OpenSSH package versions. |
| `sudo apt upgrade --simulate` | Simulate the proposed package upgrade. |
| `sudo apt upgrade` | Apply available package upgrades subject to APT's upgrade behavior. |

### Security-Related Package Inspection

```bash
apt list --upgradable 2>/dev/null | grep -- '-security'
```

This filters available-upgrade output for entries containing `-security`.

The `2>/dev/null` redirection suppresses standard error output.

The `--` argument prevents grep from interpreting the search pattern as an option.

This filtering technique is useful for inspection but does not constitute a comprehensive vulnerability assessment or guarantee that every security-related update has been identified.

### Documented Maintenance Workflow

```bash
sudo apt update
apt list --upgradable
apt policy openssh-server
sudo apt upgrade --simulate
sudo apt upgrade
apt list --upgradable
```

The documented exercise identified 33 available package upgrades before maintenance.

The upgrade was simulated, applied, and followed by another available-upgrade inspection.

No remaining upgradable packages were reported at the time of verification.

### Operational Precautions

Review proposed package changes before installation.

Package upgrades may restart services, modify dependencies, or require a system reboot.

An empty available-upgrade list does not establish that the system is free of vulnerabilities.

---

## 16. Reboot and Kernel Verification

### Reboot Requirement Inspection

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"
```

This command checks for the reboot-required flag and displays its contents when present and readable.

The absence of the flag does not independently establish that the system has no outstanding security issues.

### Running Kernel Inspection

```bash
uname -r
```

This displays the currently running kernel release.

### Controlled System Reboot

```bash
sudo reboot
```

Rebooting is a disruptive administrative operation that interrupts active services and remote sessions.

Verify authorization, service impact, and recovery access before execution.

### Post-Reboot Verification

```bash
uname -r
```

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"
```

From Server01:

```bash
ping -c 4 192.168.50.20
ssh labadmin@ubuntu-server02
```

On Server02:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

The documented maintenance exercise verified the updated kernel, cleared reboot-required flag, restored network connectivity, successful SSH key authentication, and persistent firewall configuration.

### Diagnostic Use Case

Verify that system maintenance completed successfully and that critical network services and security controls remain functional after reboot.

---

## 17. Account Security and Administrative Authorization

| Command | Purpose |
| --- | --- |
| `id labadmin` | Display user identity and group membership information. |
| `groups labadmin` | Display group memberships. |
| `sudo -l` | Inspect sudo privileges available to the invoking user. |
| `getent passwd labadmin` | Retrieve administrative account information. |
| `getent passwd junior1` | Retrieve standard-user account information. |
| `getent passwd www-data` | Retrieve service account information. |
| `sudo passwd -S labadmin` | Inspect administrative account password status. |
| `sudo passwd -S junior1` | Inspect standard-user account password status. |
| `sudo chage -l junior1` | Inspect password and account expiration settings. |
| `ls -l /etc/shadow` | Inspect password database ownership and permissions. |

The `passwd -S` command reports password status without displaying the account password.

### Password Status Interpretation

| Status | General Meaning |
| --- | --- |
| P | Account has a usable password. |
| L | Account password is locked. |
| NP | Account has no password. |

A locked password does not necessarily disable every other authentication mechanism available to an account.

### Service Account Inspection

```bash
getent passwd www-data
```

The documented Nginx service account used:

```text
/usr/sbin/nologin
```

This prevents normal interactive shell login through mechanisms that invoke the account's configured login shell.

It does not independently prevent every possible method of executing a process under that account.

### Administrative Group Configuration

Documented group creation and membership commands:

```bash
sudo groupadd linuxadmins
sudo usermod -aG linuxadmins labadmin
```

| Option | Purpose |
| --- | --- |
| `-a` | Append supplementary group membership when used with `-G`. |
| `-G` | Specify supplementary groups. |

Using `-G` without `-a` can replace existing supplementary group memberships.

Group membership changes may require a new login session before becoming effective in the user's active session.

### Diagnostic Use Case

Distinguish user identity, group membership, password status, service account restrictions, and administrative authorization.

Inspect password database metadata without displaying or publishing password hashes.

---

## 18. Group-Based Access and Filesystem Permissions

### Protected Administrative Directory

Documented configuration commands:

```bash
sudo mkdir /srv/linuxadmin-share
sudo chown root:linuxadmins /srv/linuxadmin-share
sudo chmod 770 /srv/linuxadmin-share
sudo chmod g+s /srv/linuxadmin-share
```

### Permission Configuration

| Setting | Purpose |
| --- | --- |
| `root:linuxadmins` | Assign root ownership and linuxadmins group ownership. |
| `770` | Grant full permissions to the owner and group while denying access to others. |
| `g+s` | Set the setgid permission bit. |

On a directory, the setgid bit generally causes newly created files and directories to inherit the parent directory's group ownership.

The resulting directory permission mode is `2770`.

Setgid inheritance does not independently guarantee that newly created files will be group-writable.

File creation permissions also depend on the requested creation mode, umask, and applicable access control settings.

### Permission Inspection

```bash
ls -ld /srv/linuxadmin-share
ls -l /srv/linuxadmin-share/
umask
```

Representative permission-path diagnostic example:

```bash
namei -l /srv/linuxadmin-share
```

| Command | Purpose |
| --- | --- |
| `ls -ld` | Inspect directory ownership and permissions without listing its contents. |
| `ls -l` | Display detailed file and directory metadata. |
| `umask` | Display the current file creation permission mask. |
| `namei -l` | Inspect permissions and ownership along a filesystem path. |

Directory traversal requires appropriate search permission on the relevant path components.

### World-Writable File Inspection

```bash
find /srv/linuxadmin-share -type f -perm -002 -ls
```

### World-Writable Directory Inspection

```bash
find /srv/linuxadmin-share -type d -perm -002 -ls
```

### Exact Permission Mode Inspection

```bash
find /srv/linuxadmin-share -perm 0777 -ls
```

| Expression | Meaning |
| --- | --- |
| `-type f` | Match regular files. |
| `-type d` | Match directories. |
| `-perm -002` | Match objects with the write permission bit for others set. |
| `-perm 0777` | Match objects with exact permission mode `0777`. |
| `-ls` | Display detailed information for matching objects. |

The exact `0777` permission check does not identify every potentially insecure permission configuration.

### Documented Verification Results

| Verification | Result |
| --- | --- |
| Files writable by others | None detected |
| Directories writable by others | None detected |
| Objects with exact `0777` permissions | None detected |

These findings apply to the inspected directory tree rather than the entire filesystem.

### Diagnostic Use Case

Investigate unauthorized access, incorrect ownership, supplementary group membership, directory traversal failures, and unexpected file creation permissions.

---

## 19. Configuration File Access Verification

### SSH Configuration File Inspection

```bash
ls -l /etc/ssh/sshd_config
ls -l /etc/ssh/sshd_config.d/00-lab-hardening.conf
```

### Documented Ownership and Permissions

| Configuration File | Ownership | Permissions |
| --- | --- | --- |
| `/etc/ssh/sshd_config` | `root:root` | `644` |
| `/etc/ssh/sshd_config.d/00-lab-hardening.conf` | `root:root` | `644` |

Permission mode `644` grants read and write access to the owner and read-only access to the group and other users.

### Standard-User Write-Access Test

```bash
sudo -u junior1 test -w /etc/ssh/sshd_config && echo "WRITABLE" || echo "NOT WRITABLE"
```

Documented result:

```text
NOT WRITABLE
```

The `test -w` expression checks whether the specified file is writable by the effective user.

The `sudo -u junior1` command executes the permission test under the standard-user account.

The test does not modify the configuration file.

This documented test directly verifies write access to `sshd_config`. It is not presented as a separate write-access test against every SSH configuration file.

### Diagnostic Use Case

Verify that standard users cannot modify protected administrative configuration files under the tested permissions.

---

## 20. Authentication Logs and Login History

### Recent SSH Journal Entries

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

This displays the final 20 output lines from SSH service journal entries recorded during the current day.

### Time-Based SSH Log Inspection

```bash
sudo journalctl -u ssh --since "10 minutes ago"
```

### Failed Password Authentication Filtering

```bash
sudo journalctl -u ssh | grep 'Failed password' | tail
```

### Accepted Public-Key Authentication Filtering

```bash
sudo journalctl -u ssh --since "30 minutes ago" | grep 'Accepted publickey'
```

These commands identify matching recorded events.

They do not necessarily identify every successful or failed authentication attempt.

### Login History and Active Sessions

| Command | Purpose |
| --- | --- |
| `last -n 10` | Display up to ten recent recorded login-history entries. |
| `sudo lastb -n 10` | Display up to ten recent recorded failed-login entries. |
| `who` | Display current recorded login sessions. |

### Authentication Evidence Interpretation

The documented security review identified successful public-key authentication records and historical failed authentication attempts in the SSH journal.

No failed-login entries were recorded in the btmp database at the time of inspection.

An empty failed-login history does not establish that no failed authentication attempts ever occurred.

Different logging sources may contain different records depending on configuration, retention, and event coverage.

### Diagnostic Use Case

Correlate authentication events, source addresses, timestamps, active sessions, and firewall filtering evidence.

Distinguish historical authentication events from activity associated with the current troubleshooting exercise.

---

## 21. Shell Command Chaining

The `&&` and `||` operators control conditional command execution based on exit status.

### Conditional Success

```bash
hostname && uptime && df -h
```

The next command executes only if the preceding command exits successfully.

### Conditional Failure

Representative example:

```bash
test -f /var/run/reboot-required || echo "No reboot-required flag"
```

The command following `||` executes when the preceding command returns a nonzero exit status.

### Pipelines

```bash
sudo journalctl -u ssh | grep 'Accepted publickey' | tail
```

The pipe operator passes standard output from one command to the standard input of the next command.

### Output Redirection

```bash
apt list --upgradable 2>/dev/null
```

The `2>` operator redirects standard error.

Redirecting standard error to `/dev/null` suppresses that output and may hide useful diagnostic information.

### Diagnostic Use Case

Combine administrative checks, filter diagnostic output, and conditionally execute configuration changes.

Shell operators are command execution mechanisms rather than standalone Linux diagnostic utilities.

---

## 22. Structured Troubleshooting Reference

| Diagnostic Area | Primary Tools |
| --- | --- |
| Interface state and addressing | `ip addr`, `ip link` |
| Routing and path selection | `ip route` |
| Network reachability | `ping` |
| ARP and neighbor discovery | `ip neigh` |
| Hostname resolution | `getent`, `resolvectl` |
| DNS cache management | `resolvectl` |
| Persistent network configuration | `netplan` |
| Remote administration | `ssh` |
| SSH configuration validation | `sshd`, `grep` |
| Secure file transfer | `scp`, `rsync` |
| TCP connectivity | `nc` |
| TCP and UDP socket inspection | `ss` |
| Service management | `systemctl` |
| Socket activation | `systemctl`, `ss` |
| HTTP application verification | `curl` |
| Process inspection | `ps`, `pgrep` |
| Service and application logs | `journalctl`, `tail` |
| Firewall administration | `ufw` |
| Firewall log analysis | `journalctl`, `grep` |
| Packet analysis | `tcpdump` |
| Package management | `apt` |
| Security update inspection | `apt`, `grep` |
| Kernel and reboot verification | `uname`, `test` |
| Account information | `id`, `groups`, `getent` |
| Account password status | `passwd`, `chage` |
| Administrative authorization | `sudo` |
| Filesystem permission inspection | `ls`, `find`, `namei` |
| Ownership and permission management | `chown`, `chmod`, `umask` |
| Configuration access verification | `sudo`, `test` |
| Authentication history | `journalctl`, `last`, `lastb` |
| Active session inspection | `who` |

### General Diagnostic Workflow

1. Identify the reported symptom and affected system.
2. Verify interface state and IP configuration.
3. Inspect routing and neighbor resolution.
4. Verify network reachability and hostname resolution.
5. Test the affected transport-layer connection.
6. Inspect service state and listening sockets.
7. Review firewall rules and applicable security controls.
8. Verify application behavior.
9. Correlate relevant logs and packet captures.
10. Identify the root cause using available evidence.
11. Implement an authorized corrective action.
12. Verify restoration of the original functionality.
13. Document the results and any remaining limitations.

This workflow provides a structured diagnostic framework rather than a rigid command sequence.

Available evidence may justify beginning closer to the suspected failure.

The objective is to identify the affected component, establish the root cause, implement an appropriate corrective action, and verify that the original symptom has been resolved.

---

## Scope and Safety

This reference is based on commands and concepts documented during the Linux networking homelab.

Representative and supplementary examples are included for readability, technical explanation, and reuse.

They are not presented as verbatim terminal transcripts or additional completed lab exercises.

Configuration-changing commands should only be executed in authorized environments after reviewing their potential impact.

Administrative access and recovery options should be preserved when modifying network configuration, firewall rules, SSH settings, package installations, or system services.

Packet captures, configuration files, and diagnostic logs should be reviewed for sensitive information before being shared or published.

Private SSH keys, passwords, password hashes, authentication tokens, and other sensitive credentials should not be published.

Historical service configurations and firewall rules may differ from configurations used during subsequent troubleshooting exercises.

The infrastructure exercises documented in this reference remain separate from the guided and independent troubleshooting tickets maintained in the incident portfolio.

No additional independent troubleshooting work or unperformed remediation is claimed.

---

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
- [Linux Network Services & Security](network-services-and-security.md)
