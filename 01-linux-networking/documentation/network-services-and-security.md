
# Linux Network Services & Security

## Overview

This document describes the deployment, administration, security hardening, and verification of network services within a two-server Ubuntu Linux environment.

The project focuses on secure remote administration, hostname resolution, HTTP service deployment, host-based firewall management, authentication security, and layered service diagnostics.

## Network Services

| Service | Protocol | Port | Purpose |
| --- | --- | --- | --- |
| OpenSSH | TCP | 22 | Secure remote administration |
| Nginx | TCP | 80 | HTTP web service |

Netcat was additionally used as a temporary diagnostic tool for controlled TCP connectivity testing on port 8080.

## Local Hostname Resolution

Local hostname resolution was configured through `/etc/hosts`, allowing the servers to communicate using hostnames instead of relying exclusively on IP addresses.

| Hostname | Internal IPv4 Address |
| --- | --- |
| ubuntu-server01 | 192.168.50.10 |
| ubuntu-server02 | 192.168.50.20 |

Hostname resolution can be inspected using:

```bash
getent hosts ubuntu-server01
getent hosts ubuntu-server02
```

### Hostname Resolution Troubleshooting

During Server02-to-Server01 SSH testing, authentication succeeded, but post-login verification revealed that Server02 had connected back to itself.

An inherited `/etc/hosts` entry from the virtual machine cloning process was identified:

```text
127.0.1.1 ubuntu-server01
```

The entry on Server02 was corrected to:

```text
127.0.1.1 ubuntu-server02
```

The intended Server01 mapping was preserved:

```text
192.168.50.10 ubuntu-server01
```

Hostname resolution and SSH connectivity were successfully reverified.

This demonstrated the importance of independently verifying hostname resolution, remote system identity, and authentication.

## Secure Remote Administration — OpenSSH

Bidirectional SSH connectivity was established between both Ubuntu servers across their private IPv4 network.

Separate Ed25519 SSH key pairs were generated for public-key authentication.

### SSH Key Generation

```bash
ssh-keygen -t ed25519
```

### Public-Key Deployment

From Server01:

```bash
ssh-copy-id labadmin@ubuntu-server02
```

From Server02:

```bash
ssh-copy-id labadmin@ubuntu-server01
```

Only public keys are transferred to the remote account. Private keys remain on their originating systems.

### SSH Connectivity Verification

From Server01:

```bash
ssh labadmin@ubuntu-server02
```

From Server02:

```bash
ssh labadmin@ubuntu-server01
```

### SSH Authentication Diagnostics

```bash
ssh -v labadmin@ubuntu-server02
```

Verbose SSH diagnostics were used to verify that public-key authentication was selected and accepted.

### Remote Command Execution

SSH was used to execute administrative commands remotely without maintaining an interactive remote shell.

Example:

```bash
ssh labadmin@ubuntu-server02 "ip -br addr"
```

Remote administration included:

- Host identity and uptime verification.
- Memory and filesystem capacity inspection.
- Network interface and routing inspection.
- SSH service and listening socket verification.
- Remote file creation, modification, and verification.

### Privileged Remote Administration

An attempted modification under `/etc/` using standard-user permissions correctly returned Permission denied.

The operation was repeated successfully using authorized sudo privileges through an SSH pseudo-terminal.

Representative syntax:

```bash
ssh -t labadmin@ubuntu-server02 "sudo command"
```

The resulting root-owned test file was subsequently removed and its removal verified.

This demonstrated the distinction between authentication and authorization, as well as controlled privilege elevation.

## OpenSSH Security Hardening

Server02's effective OpenSSH configuration was inspected before applying security changes.

Public-key authentication was verified before disabling existing authentication mechanisms.

### Configuration Precedence Troubleshooting

A configuration precedence issue was identified between the administrator-created hardening configuration and the cloud-init configuration.

The original custom configuration file was:

```text
99-lab-hardening.conf
```

The cloud-init configuration file was:

```text
50-cloud-init.conf
```

The cloud-init configuration specified:

```text
PasswordAuthentication yes
```

Although the custom configuration specified PasswordAuthentication no, the effective configuration continued to permit password authentication.

For the relevant OpenSSH directives, the first obtained value takes precedence.

The custom configuration file was renamed to:

```text
00-lab-hardening.conf
```

This allowed the administrator-controlled settings to be processed before the conflicting cloud-init settings.

### Verified SSH Security Configuration

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

| Security Setting | Documented Result |
| --- | --- |
| Direct root SSH login | Disabled |
| SSH password authentication | Disabled |
| SSH public-key authentication | Enabled |
| Administrative privilege elevation | Authorized through sudo |

### Configuration Validation

The SSH configuration was validated before reloading the service.

Representative validation commands:

```bash
sudo sshd -t
sudo sshd -T
```

The service was reloaded after validation, and a new SSH connection from Server01 successfully authenticated using the existing SSH key.

This demonstrated controlled SSH hardening, configuration precedence troubleshooting, and post-change authentication verification.

## Secure File Transfer

SCP and rsync were used for secure file transfer and synchronization between the Linux servers using SSH authentication.

| Tool | Purpose |
| --- | --- |
| SCP | Secure file and directory copying |
| rsync | Efficient file and directory synchronization |

Representative command syntax:

```bash
scp file.txt labadmin@ubuntu-server02:~/
scp -r directory/ labadmin@ubuntu-server02:~/
rsync -av source/ labadmin@ubuntu-server02:destination/
```

The lab verified:

- Bidirectional file transfers.
- Recursive directory transfers.
- Synchronization of new and modified files.
- Destination file and content verification.

The examples illustrate the documented tools rather than reproducing specific transferred files.

## HTTP Service Deployment — Nginx

Nginx was installed and configured on Ubuntu-Server02 to provide an HTTP service across the private labnet network.

### Custom Web Content

Custom Lab 2 HTML content was deployed under:

```text
/var/www/html/index.html
```

The `tee` command was combined with sudo to write content to the privileged file location.

Representative syntax:

```bash
echo '<h1>Linux Networking Lab</h1>' | sudo tee /var/www/html/index.html
```

The custom content was successfully retrieved locally from Server02 and remotely from Server01.

### Service State Verification

```bash
systemctl is-active nginx
systemctl is-enabled nginx
```

These commands distinguish the current systemd unit state from its enablement configuration.

An active service state alone does not establish that the application is functioning correctly.

### Listening Socket Verification

```bash
sudo ss -lntp
```

Listening socket information identifies local addresses, TCP ports, and associated processes when permissions allow.

### HTTP Connectivity Verification

From Server01:

```bash
curl http://192.168.50.20
curl -I http://ubuntu-server02
```

The `curl -I` command sends an HTTP HEAD request to retrieve response headers.

IPv6 HTTP verification:

```bash
curl -6 -v --max-time 5 'http://[fd00:50::20]'
```

Successful HTTP responses confirmed application-layer connectivity independently of basic network reachability.

The documented IPv6 HTTP test returned HTTP/1.1 200 OK.

## Service Configuration and Maintenance

Nginx configuration validation and controlled service reload procedures were practiced.

```bash
sudo nginx -t
sudo systemctl reload nginx
systemctl is-active nginx
```

Following the reload, remote HTTP connectivity and expected content delivery were successfully reverified.

Configuration validation before reloading reduces the risk of introducing service disruption.

## Process and Log Analysis

Service processes and logs were examined using Linux diagnostic tools.

```bash
pgrep -a nginx
sudo journalctl -u nginx -n 20
sudo journalctl -u nginx -b
sudo journalctl -u nginx -f
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
```

| Diagnostic Source | Purpose |
| --- | --- |
| pgrep | Identify matching processes |
| journalctl | Review systemd service events |
| Nginx access log | Examine recorded HTTP requests and response codes |
| Nginx error log | Investigate recorded web-server errors and warnings |

Process inspection identified an Nginx master process running as root and worker processes running under the less-privileged www-data account.

A controlled request for a nonexistent resource returned HTTP 404 and was confirmed in the Nginx access log.

No corresponding new error-log entry was observed, demonstrating that an HTTP error response does not necessarily produce a matching entry in every logging source.

## Host-Based Firewall — UFW

UFW was configured on Server02 to control incoming network traffic.

### Default Firewall Policy

| Traffic Direction | Default Policy |
| --- | --- |
| Incoming | Deny |
| Outgoing | Allow |

SSH access was permitted before enabling the firewall to reduce the risk of remote administrative lockout.

### Documented Firewall Baseline — October 23, 2026

| Address Family | Protocol | Destination Port | Allowed Source |
| --- | --- | --- | --- |
| IPv4 | TCP | 22 | 192.168.50.10 |
| IPv4 | TCP | 80 | 192.168.50.10 |
| IPv6 | TCP | 80 | Anywhere (IPv6) |

### Firewall Inspection

```bash
sudo ufw status verbose
sudo ufw status numbered
```

The documented IPv4 SSH and HTTP rules restrict access to Server01.

The IPv6 HTTP rule has a broader source scope than the corresponding IPv4 rule. Further restriction would require a separate configuration change and subsequent verification.

IPv6 SSH connectivity was not established by the documented tests.

## TCP Connectivity and Firewall Diagnostics

Controlled TCP/8080 exercises were performed to distinguish firewall filtering from the absence of a listening application.

### Remote Port Verification

```bash
nc -vz 192.168.50.20 8080
```

### Temporary TCP Listener

```bash
nc -l 8080
```

Local listener verification:

```bash
sudo ss -lntp | grep ':8080'
```

The temporary listener exercise demonstrated that TCP connectivity succeeded when a listener was present and returned to a refused state after the listener was stopped.

Additional firewall exercises demonstrated the following conditions:

| Condition | Observed Behavior |
| --- | --- |
| Traffic silently dropped by firewall | Connection timeout |
| Traffic permitted but no listener present | Connection refused |
| Traffic permitted and listener present | Successful TCP connection |

### Packet-Level Verification

Representative capture command on Server02:

```bash
sudo tcpdump -nni enp0s8 'tcp port 8080'
```

Packet captures were used to distinguish unanswered SYN retransmissions from active TCP resets.

Temporary firewall rules and diagnostic listeners were removed after their respective exercises to restore the established configuration.

These exercises are infrastructure verification activities and are not counted as additional incidents in the published troubleshooting portfolio.

## Authentication and Firewall Log Analysis

SSH journal entries and UFW logs were examined to distinguish authentication activity from network filtering events.

The documented SSH authentication evidence included:

- Accepted public-key authentication.
- Administrative username.
- Source IPv4 address.
- Event timestamp.

UFW logging provided evidence of blocked TCP traffic, including source address, destination address, destination port, and protocol.

Historical authentication failures were distinguished from current activity by correlating timestamps and event details.

| Log Source | Evidence |
| --- | --- |
| SSH journal | Authentication and service events |
| UFW logs | Network traffic filtering events |
| Nginx access log | HTTP requests and response codes |
| Nginx error log | Recorded application warnings and errors |

## Layered Service Verification

The following diagnostic workflow summarizes the techniques practiced throughout the lab.

| Diagnostic Area | Tools | Verification |
| --- | --- | --- |
| Network interface | ip -br addr | Interface state and addressing |
| Routing | ip route, ip route get | Routing table and selected network path |
| Network reachability | ping | IPv4 and IPv6 reachability |
| Hostname resolution | getent hosts | System hostname resolution |
| Transport connectivity | nc -vz | Remote TCP port accessibility |
| Listening sockets | ss -lntp | Local service listeners |
| Service management | systemctl | Unit state and enablement |
| Application connectivity | curl | HTTP response and content |
| Firewall configuration | ufw | Traffic filtering rules |
| Process analysis | pgrep | Running service processes |
| Log analysis | journalctl, tail | Service and application events |
| Packet analysis | tcpdump | Observed network traffic |

Successful verification in one diagnostic area does not guarantee functionality in another.

The workflow serves as a troubleshooting framework rather than a rigid sequence. Existing evidence can justify beginning closer to the suspected failure.

## Technical Skills Demonstrated

- SSH remote administration.
- Ed25519 public-key authentication.
- OpenSSH security hardening.
- SSH configuration precedence troubleshooting.
- Controlled administrative privilege elevation.
- Secure file transfer and synchronization.
- Local hostname resolution and diagnostics.
- Nginx web service deployment.
- Linux service and process management.
- Application and authentication log analysis.
- Host-based firewall configuration.
- Source-based network access restrictions.
- TCP connectivity and packet-level diagnostics.
- Dual-stack application verification.
- Configuration validation and post-change verification.
- Structured network and service troubleshooting.

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
