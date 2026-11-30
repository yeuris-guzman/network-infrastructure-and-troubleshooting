
# Linux Networking Command Reference

## Overview

This reference summarizes Linux commands and diagnostic techniques practiced during the deployment, configuration, verification, and troubleshooting of a two-server Ubuntu networking environment.

Commands are organized by technical function, with practical examples and diagnostic use cases relevant to network operations, Linux administration, and technical support.

The reference includes documented lab commands and clearly identified supplementary examples.

## 1. Network Interfaces and Addressing

| Command | Purpose |
| --- | --- |
| `ip -br addr` | Display interface state and assigned IP addresses in compact format. |
| `ip -br addr show enp0s8` | Inspect the internal network interface. |
| `ip -4 addr show enp0s8` | Inspect IPv4 addressing on the internal interface. |
| `ip -6 addr show enp0s8` | Inspect IPv6 addressing on the internal interface. |

### Diagnostic Use Case

Verify that the expected interface is operational and has the correct IPv4 and IPv6 addresses before investigating routing or application connectivity.

## 2. Routing and Network Reachability

| Command | Purpose |
| --- | --- |
| `ip -4 route` | Display the IPv4 routing table. |
| `ip -6 route` | Display the IPv6 routing table. |
| `ip route get 192.168.50.20` | Inspect the selected IPv4 route to Server02. |
| `ip route get 8.8.8.8` | Inspect the selected route toward an external IPv4 destination. |
| `ip -6 route get fd00:50::20` | Inspect the selected IPv6 route to Server02. |
| `ping -c 4 192.168.50.20` | Test IPv4 reachability to Server02. |
| `ping -6 -c 4 fd00:50::20` | Test IPv6 reachability to Server02. |

### Diagnostic Use Case

Distinguish addressing and routing problems from basic network reachability failures.

The `ip route get` command identifies the route selected by the kernel, including the outgoing interface, source address, and next hop when applicable. It does not independently prove that the destination is reachable.

IPv4 and IPv6 connectivity must be verified independently.

Successful ICMP or ICMPv6 connectivity does not establish that an application or TCP port is accessible.

## 3. Hostname Resolution and DNS

| Command | Purpose |
| --- | --- |
| `getent hosts ubuntu-server01` | Query the system's configured hostname-resolution sources. |
| `cat /etc/hosts` | Inspect local hostname-to-address mappings. |
| `resolvectl status` | Inspect systemd-resolved configuration, including DNS servers and associated interfaces. |
| `cat /etc/resolv.conf` | Inspect resolver configuration referenced by applications. |
| `resolvectl query google.com` | Test hostname resolution through systemd-resolved. |
| `grep '^hosts:' /etc/nsswitch.conf` | Inspect configured hostname-resolution sources and their order. |
| `resolvectl query -t A example.com` | Query an IPv4 A record. |
| `resolvectl query -t AAAA example.com` | Query an IPv6 AAAA record. |

### Diagnostic Use Case

Investigate situations where IP-based connectivity succeeds but hostname-based connectivity fails or reaches an unexpected system.

In the lab, hostname-resolution inspection helped identify an inherited hosts-file entry that caused Server02 to establish an SSH connection back to itself.

An AAAA-record lookup tests resolution of an IPv6 address record. It does not necessarily mean the DNS query itself travels over IPv6.

Successful hostname resolution may also result from local mappings or cached information rather than a new upstream DNS query.

## 4. Persistent Network Configuration — Netplan

| Command | Purpose |
| --- | --- |
| `sudo ls -l /etc/netplan/` | Inspect configuration filenames and permissions. |
| `sudo cat /etc/netplan/*.yaml` | Review matching YAML configuration files. |
| `sudo netplan get` | Display the effective merged Netplan configuration. |
| `sudo netplan generate` | Generate backend configuration and detect configuration errors without activating changes. |
| `sudo netplan try` | Temporarily apply configuration with a confirmation and rollback window. |

Inspecting individual YAML files is useful for identifying configuration conflicts. The effective merged configuration should also be inspected because Netplan can process configuration files from multiple directories.

### Configuration Maintenance

The following command was used on Server01 to disable a redundant configuration file while preserving its contents:

```bash
sudo mv /etc/netplan/60-hostonly.yaml /etc/netplan/60-hostonly.yaml.disabled
```

Configuration file permissions were restricted using the appropriate command on each server.

Server01:

```bash
sudo chmod 600 /etc/netplan/50-hostonly.yaml
```

Server02:

```bash
sudo chmod 600 /etc/netplan/50-labnet.yaml
```

Permission mode 600 grants read and write access to the file owner while denying access to the group and other users.

### Configuration Validation

```bash
sudo netplan generate
sudo netplan get
sudo netplan try
```

Review the results of each command before proceeding to the next step.

After configuration acceptance, interface addressing and IPv4/IPv6 connectivity were reverified.

Netplan try reduces the risk of remote lockout by attempting rollback when changes are not confirmed. Rollback behavior should still be verified if a change fails.

## 5. SSH Remote Administration

| Command | Purpose |
| --- | --- |
| `ssh-keygen -t ed25519` | Generate an Ed25519 SSH key pair. |
| `ssh-copy-id labadmin@ubuntu-server02` | Install a public key in the remote account's authorized keys. |
| `ssh labadmin@ubuntu-server02` | Establish a remote SSH session. |
| `ssh -v labadmin@ubuntu-server02` | Display verbose SSH connection and authentication diagnostics. |
| `ssh -vv labadmin@ubuntu-server02` | Increase SSH diagnostic verbosity. |
| `ssh -vvv labadmin@ubuntu-server02` | Enable the highest standard SSH client debug verbosity. |

### Remote Command Execution

```bash
ssh labadmin@ubuntu-server02 "ip -br addr"
```

This executes a command remotely and returns its output without maintaining an interactive remote shell.

### Privileged Remote Administration

Representative syntax:

```bash
ssh -t labadmin@ubuntu-server02 "sudo command"
```

The `-t` option requests a pseudo-terminal, allowing interactive commands such as sudo to request input when necessary.

The word `command` is a placeholder for an authorized administrative command.

### SSH Configuration Validation

| Command | Purpose |
| --- | --- |
| `sudo sshd -t` | Validate SSH server configuration and host-key sanity. |
| `sudo sshd -T` | Display effective SSH server configuration. |

Connection-specific Match rules may require additional connection parameters when inspecting effective settings.

Validate configuration changes and confirm that a new SSH session succeeds before closing an existing administrative connection.

Private SSH keys must remain protected on their originating systems.

## 6. Secure File Transfer and Synchronization

### SCP

Local-to-remote transfer:

```bash
scp file.txt labadmin@ubuntu-server02:~/
```

Remote-to-local transfer:

```bash
scp labadmin@ubuntu-server02:~/file.txt ~/
```

Recursive directory transfer:

```bash
scp -r directory/ labadmin@ubuntu-server02:~/
```

The `-r` option recursively copies directories and their contents.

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
| `-a` | Archive mode; recursively synchronize while preserving supported file attributes. |
| `-v` | Display verbose synchronization information. |

A trailing slash on the source directory indicates that its contents should be synchronized rather than the source directory itself.

These examples use representative filenames and directory paths.

## 7. TCP Connectivity and Listening Sockets

| Command | Purpose |
| --- | --- |
| `sudo ss -lntp` | Display listening TCP sockets numerically with associated process information when available. |
| `sudo ss -lntp \| grep ':22'` | Filter listening socket output for entries containing the specified text. |
| `sudo ss -lntp \| grep ':80'` | Filter listening socket output for entries containing the specified text. |
| `nc -vz ubuntu-server02 22` | Test remote TCP connectivity to SSH. |
| `nc -vz ubuntu-server02 80` | Test remote TCP connectivity to HTTP. |
| `nc -vz 192.168.50.20 8080` | Test remote TCP connectivity to port 8080. |
| `nc -l 8080` | Create a temporary TCP listener on port 8080. |

### Exact-Port Socket Filtering

Supplementary diagnostic examples:

```bash
sudo ss -lntp 'sport = :22'
sudo ss -lntp 'sport = :80'
sudo ss -lntp 'sport = :8080'
```

Exact-port filtering avoids unintended substring matches, such as grep ':80' also matching port 8080.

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

## 8. Service Management

| Command | Purpose |
| --- | --- |
| `systemctl is-active nginx` | Inspect the current systemd unit state. |
| `systemctl is-enabled nginx` | Inspect the unit's enablement configuration. |
| `sudo nginx -t` | Validate Nginx configuration syntax and attempt to open referenced files. |
| `sudo systemctl reload nginx` | Request a configuration reload without a complete service stop and start. |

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

## 9. HTTP Application Verification

| Command | Purpose |
| --- | --- |
| `curl http://ubuntu-server02` | Request and display HTTP response content. |
| `curl -I http://ubuntu-server02` | Send an HTTP HEAD request and display response headers. |
| `curl -v http://ubuntu-server02` | Display verbose connection and HTTP diagnostic information. |
| `curl http://192.168.50.20` | Test HTTP connectivity using the internal IPv4 address. |
| `curl -6 -g -v --max-time 5 'http://[fd00:50::20]'` | Test IPv6 HTTP connectivity with verbose output and a five-second overall time limit. |

The IPv6 example includes the supplementary `-g` option to disable curl URL globbing explicitly.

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

## 10. Process Inspection

| Command | Purpose |
| --- | --- |
| `ps aux \| grep nginx` | Inspect matching process information, including process ownership. |
| `pgrep -a nginx` | Display matching process IDs and command lines. |

The ps and grep combination may also display the grep process itself.

### Diagnostic Use Case

Verify whether expected processes exist and inspect their execution context.

The lab identified an Nginx master process running as root and worker processes running under the less-privileged www-data account.

## 11. Service and Authentication Log Analysis

| Command | Purpose |
| --- | --- |
| `sudo journalctl -u nginx -n 20` | Display recent Nginx journal entries. |
| `sudo journalctl -u nginx -f` | Follow new Nginx journal entries in real time. |
| `sudo journalctl -u nginx -b` | Display Nginx journal entries from the current boot. |
| `sudo tail -n 10 /var/log/nginx/access.log` | Inspect recent HTTP request records. |
| `sudo tail -n 10 /var/log/nginx/error.log` | Inspect recent Nginx error-log entries. |

### SSH Authentication Log Inspection

```bash
sudo journalctl -u ssh --since "today" --no-pager | tail -20
```

This command displays the final 20 output lines from SSH service journal entries recorded during the current day.

### Diagnostic Use Case

Correlate client-side symptoms with server-side events, timestamps, source addresses, authentication results, and HTTP response codes.

Historical log entries should be distinguished from events associated with the current incident.

## 12. Host-Based Firewall — UFW

| Command | Purpose |
| --- | --- |
| `sudo ufw status verbose` | Inspect firewall status, policies, and rules. |
| `sudo ufw status numbered` | Display firewall rules with rule numbers. |

### Controlled TCP Connectivity Testing

The following rule was used during a temporary diagnostic exercise on Server02:

```bash
sudo ufw allow from 192.168.50.10 to any port 8080 proto tcp
```

The rule permitted TCP/8080 traffic from Server01.

After allowing the traffic, a connection attempt received a TCP reset because no application was listening on the destination port.

The temporary rule was removed after testing.

### Diagnostic Use Case

Distinguish firewall filtering from application availability problems.

Review existing rules before making changes and verify connectivity after restoring the intended firewall configuration.

## 13. Packet Capture — tcpdump

Representative TCP capture:

```bash
sudo tcpdump -nni enp0s8 'tcp port 8080'
```

### Packet Count Limitation

```bash
sudo tcpdump -nni enp0s8 -c 10 'tcp port 80'
```

### Save a Packet Capture

```bash
sudo tcpdump -nni enp0s8 -c 10 -w ~/lab-http.pcap 'host 192.168.50.10 and tcp port 80'
```

### Read a Saved Capture

Supplementary example:

```bash
tcpdump -nn -r ~/lab-http.pcap
```

Read permissions on the capture file are required.

| Option or Filter | Purpose |
| --- | --- |
| `-nn` | Disable hostname and service-name resolution. |
| `-i enp0s8` | Capture traffic on the internal network interface. |
| `-c 10` | Stop after processing ten matching packets. |
| `-w` | Write captured packets to a capture file. |
| `-r` | Read packets from an existing capture file. |
| `tcp port 8080` | Restrict capture to TCP traffic involving port 8080. |
| `host 192.168.50.10` | Match traffic involving the specified host. |

### Diagnostic Use Case

Inspect TCP connection attempts and distinguish unanswered SYN packets from TCP resets and successful connection establishment.

Detailed packet captures, Wireshark display filters, and incident-specific analysis are maintained separately within the Linux and Wireshark troubleshooting portion of the project.

## 14. Shell Command Chaining

The `&&` shell operator executes the next command only if the previous command exits successfully.

```bash
hostname && uptime && df -h
```

This is useful for sequential administrative checks and controlled command execution.

## 15. Structured Troubleshooting Reference

| Diagnostic Area | Primary Tools |
| --- | --- |
| Interface state and addressing | ip addr |
| Routing and path selection | ip route |
| Network reachability | ping |
| Hostname resolution | getent, resolvectl |
| Persistent network configuration | netplan |
| Remote administration | ssh |
| TCP connectivity | nc |
| Listening sockets | ss |
| Service management | systemctl |
| HTTP application verification | curl |
| Process inspection | ps, pgrep |
| Log analysis | journalctl, tail |
| Firewall inspection | ufw |
| Packet analysis | tcpdump |

Troubleshooting should follow available evidence rather than a rigid command sequence.

The objective is to identify the affected component, establish the root cause, implement an appropriate corrective action, and verify that the original symptom has been resolved.

## Scope and Safety

This reference is based on commands and concepts documented during the Linux networking homelab.

Representative and supplementary examples are included for readability and reuse. They are not presented as verbatim terminal transcripts or additional completed lab exercises.

Configuration-changing commands should only be executed in authorized environments after reviewing their potential impact.

Packet captures, configuration files, and diagnostic logs should be reviewed for sensitive information before being shared or published.

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
- [Linux Network Services & Security](network-services-and-security.md)
