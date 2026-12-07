
# Linux Network Services & Security

## Overview

This document describes the deployment, administration, security hardening, maintenance, and verification of network services within a two-server Ubuntu Linux environment.

The project focuses on:

- Secure remote administration.
- Local hostname resolution.
- HTTP service deployment.
- Host-based firewall management.
- Authentication security.
- Package management and security patching.
- Least-privilege verification.
- Service and network listener auditing.
- Authentication and application log analysis.
- Layered network and service troubleshooting.

The configurations and verification results represent documented infrastructure exercises and historical lab baselines.

These exercises are not counted as additional independent troubleshooting tickets in the published incident portfolio.

---

## Network Services

| Service | Protocol | Port | Purpose |
| --- | --- | --- | --- |
| OpenSSH | TCP | 22 | Secure remote administration |
| Nginx | TCP | 80 | HTTP web service |

Netcat was additionally used as a temporary diagnostic tool for controlled TCP connectivity testing on port 8080.

The service ports listed above represent the documented infrastructure baseline rather than a guarantee of the configuration used during subsequent troubleshooting exercises.

---

## Local Hostname Resolution

Local hostname resolution was configured through `/etc/hosts`, allowing the servers to communicate using hostnames instead of relying exclusively on IP addresses.

| Hostname | Internal IPv4 Address |
| --- | --- |
| `ubuntu-server01` | `192.168.50.10` |
| `ubuntu-server02` | `192.168.50.20` |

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

---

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

Only public keys are transferred to the remote account during public-key deployment. Private keys remain on their originating systems.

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

Representative example:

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

An attempted modification under `/etc/` without elevated privileges correctly returned `Permission denied`.

The operation was repeated successfully using authorized sudo privileges through an SSH pseudo-terminal.

Representative syntax:

```bash
ssh -t labadmin@ubuntu-server02 "sudo command"
```

The resulting root-owned test file was subsequently removed and its removal verified.

This demonstrated the distinction between authentication and authorization, as well as controlled privilege elevation.

---

## OpenSSH Security Hardening

Server02's effective OpenSSH configuration was inspected before applying security changes.

Public-key authentication was verified before disabling SSH password authentication to reduce the risk of administrative lockout.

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

Although the custom configuration specified `PasswordAuthentication no`, the effective configuration continued to permit password authentication.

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

```bash
sudo sshd -t
sudo sshd -T
```

| Command | Purpose |
| --- | --- |
| `sshd -t` | Validate SSH daemon configuration |
| `sshd -T` | Display effective SSH daemon configuration |

The service was reloaded after validation, and a new SSH connection from Server01 successfully authenticated using the existing SSH key.

This demonstrated controlled SSH hardening, configuration precedence troubleshooting, and post-change authentication verification.

### SSH Authentication and Linux Account Passwords

Disabling SSH password authentication does not remove or disable the underlying Linux account password.

The documented account password inspection confirmed that both `labadmin` and `junior1` retained configured account passwords.

The following directive disables the SSH password authentication method:

```text
PasswordAuthentication no
```

It does not independently establish that every alternative SSH authentication method is disabled.

Linux account authentication, SSH authentication methods, and administrative authorization must be evaluated separately.

---

## SSH Socket Activation

During service inspection on Server02, `ssh.service` was inactive even though TCP/22 remained in a listening state.

Further investigation identified that systemd was maintaining the listening socket through `ssh.socket`.

### Diagnostic Commands

```bash
systemctl is-active ssh
systemctl is-active ssh.socket
systemctl status ssh.socket
sudo ss -lntp
```

### Documented Observations

| Verification | Result |
| --- | --- |
| SSH service before incoming connection | Inactive |
| SSH socket unit | Active |
| TCP/22 listening socket | Present |
| Listening socket owner | systemd |
| Incoming SSH connection | Successful |
| SSH service after incoming connection | Activated |

A new SSH connection from Server01 successfully triggered on-demand activation of the SSH service.

This demonstrated that an inactive service unit does not necessarily indicate a service outage when socket activation is in use.

Service state, socket state, listening ports, and actual application connectivity must be evaluated together.

---

## Secure File Transfer

SCP and rsync were used for secure file transfer and synchronization between the Linux servers using SSH authentication.

| Tool | Purpose |
| --- | --- |
| `scp` | Secure file and directory copying |
| `rsync` | Efficient file and directory synchronization |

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

---

## HTTP Service Deployment — Nginx

Nginx was installed and configured on Ubuntu-Server02 to provide an HTTP service across the private `labnet` network.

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

The documented IPv6 HTTP test returned:

```text
HTTP/1.1 200 OK
```

Successful HTTP responses confirmed application-layer connectivity beyond basic network reachability.

Successful IPv6 HTTP connectivity does not establish IPv6 SSH connectivity.

---

## Service Configuration and Maintenance

Nginx configuration validation and controlled service reload procedures were practiced.

```bash
sudo nginx -t
sudo systemctl reload nginx
systemctl is-active nginx
```

Following the reload, remote HTTP connectivity and expected content delivery were successfully reverified.

Configuration validation before reloading reduces the risk of introducing service disruption.

---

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
| `pgrep` | Identify matching processes |
| `journalctl` | Review systemd service events |
| Nginx access log | Examine recorded HTTP requests and response codes |
| Nginx error log | Investigate recorded web-server errors and warnings |

Process inspection identified an Nginx master process running as root and worker processes running under the less-privileged `www-data` account.

A controlled request for a nonexistent resource returned HTTP 404 and was confirmed in the Nginx access log.

No corresponding new error-log entry was observed.

This demonstrated that an HTTP error response does not necessarily produce a matching entry in every logging source.

---

## Host-Based Firewall — UFW

UFW was configured on Server02 to control incoming network traffic.

### Default Firewall Policy

| Traffic Direction | Default Policy |
| --- | --- |
| Incoming | Deny |
| Outgoing | Allow |

SSH access was permitted before enabling the firewall to reduce the risk of remote administrative lockout.

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

### HTTP Firewall Troubleshooting

After UFW was enabled, SSH connectivity remained functional, but remote HTTP connectivity timed out.

Local service inspection confirmed that Nginx remained active and TCP/80 was listening.

The firewall configuration was inspected, identifying that incoming HTTP traffic was not permitted.

The required HTTP firewall permission was added:

```bash
sudo ufw allow 80/tcp
```

Remote transport-layer and application-layer connectivity were subsequently reverified.

```bash
nc -vz 192.168.50.20 80
curl http://192.168.50.20
```

| Diagnostic Step | Documented Result |
| --- | --- |
| SSH connectivity after enabling UFW | Successful |
| Remote HTTP connectivity | Timeout |
| Local Nginx service | Active |
| Local TCP/80 listener | Present |
| Firewall inspection | HTTP traffic not permitted |
| HTTP firewall permission | Added |
| Remote TCP connectivity | Restored |
| Remote HTTP connectivity | Restored |

This demonstrated the importance of distinguishing application availability from network accessibility.

### Source-Based SSH Access Restrictions

The initial unrestricted SSH permission was subsequently replaced with a source-restricted IPv4 firewall rule.

```bash
sudo ufw allow from 192.168.50.10 to any port 22 proto tcp
```

The broader SSH permission was removed, and the resulting firewall configuration was inspected.

The source-restricted rule permitted incoming IPv4 SSH traffic from Server01.

### Documented Firewall Baseline — October 23, 2026

| Address Family | Protocol | Destination Port | Allowed Source |
| --- | --- | --- | --- |
| IPv4 | TCP | 22 | `192.168.50.10` |
| IPv4 | TCP | 80 | `192.168.50.10` |
| IPv6 | TCP | 80 | Anywhere (IPv6) |

### Firewall Inspection

```bash
sudo ufw status verbose
sudo ufw status numbered
```

The documented IPv4 SSH and HTTP rules restrict access to Server01.

The IPv6 HTTP rule has a broader source scope than the corresponding IPv4 rule.

Further restriction would require a separate configuration change and subsequent verification.

The broader IPv6 HTTP rule was not remediated during the documented Netplan cleanup.

IPv6 SSH connectivity was not established by the documented tests.

This firewall configuration represents a historical infrastructure baseline and should not be interpreted as the configuration used during every subsequent troubleshooting exercise.

---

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

These observations reflect the documented controlled lab conditions. Other network or host configurations can produce similar symptoms.

### Packet-Level Verification

Representative capture command on Server02:

```bash
sudo tcpdump -nni enp0s8 'tcp port 8080'
```

Packet captures were used to distinguish unanswered SYN retransmissions from active TCP resets.

Temporary firewall rules and diagnostic listeners were removed after their respective exercises to restore the established configuration.

These exercises are infrastructure verification activities and are not counted as additional incidents in the published troubleshooting portfolio.

---

## Package Management and Security Patching

Package management and controlled system maintenance were performed on Ubuntu-Server02.

The maintenance process included reviewing available package upgrades, inspecting installed and candidate OpenSSH versions, simulating the upgrade, applying updates, and verifying the resulting system state.

### Package Information and Upgrade Review

```bash
sudo apt update
apt list --upgradable
apt-cache policy openssh-server
```

The documented package inspection identified 33 available package upgrades.

Installed and candidate OpenSSH package versions were compared before applying updates.

### Upgrade Simulation and Installation

The upgrade was simulated before the actual package installation.

Representative commands for this workflow:

```bash
sudo apt upgrade --simulate
sudo apt upgrade
```

The package upgrade was completed, and the available-upgrade list was inspected again.

No remaining upgradable packages were reported at the time of verification.

This result represents the package state at the time of inspection and does not establish that the system was free of all vulnerabilities.

### Reboot Requirement Verification

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"
```

A reboot requirement was identified following the package and kernel-related updates.

Server02 was subsequently rebooted:

```bash
sudo reboot
```

---

## Post-Reboot Persistence Verification

Following the reboot, network connectivity, remote authentication, kernel state, and firewall configuration were reverified.

### Kernel and Reboot Status

```bash
uname -r
```

```bash
test -f /var/run/reboot-required && cat /var/run/reboot-required || echo "No reboot required"
```

The updated kernel was verified, and the reboot-required flag was no longer present.

### Network and Authentication Verification

From Server01:

```bash
ping -c 4 192.168.50.20
ssh labadmin@ubuntu-server02
```

### Firewall Persistence Verification

```bash
sudo ufw status verbose
sudo ufw status numbered
```

### Documented Maintenance Results

| Verification | Result |
| --- | --- |
| Available package upgrades reviewed | Completed |
| OpenSSH package versions compared | Completed |
| Upgrade simulation | Completed |
| Package upgrades applied | Completed |
| Remaining upgradable packages | None at time of inspection |
| Reboot requirement identified | Confirmed |
| Server02 reboot | Completed |
| Updated kernel | Verified |
| Reboot-required flag | Cleared |
| Network connectivity | Restored |
| SSH connectivity | Restored |
| SSH public-key authentication | Verified |
| UFW firewall | Active |
| Default incoming deny policy | Persisted |
| Default outgoing allow policy | Persisted |
| HTTP firewall permission | Persisted |
| Source-restricted SSH permission | Persisted |

This maintenance workflow demonstrated the importance of validating system functionality and security configuration after package installation and reboot.

---

## Service and Network Listener Auditing

Systemd service units and network listening sockets were inspected to identify active services and their associated network exposure.

### Enabled Service Inspection

```bash
systemctl list-unit-files --type=service --state=enabled --no-legend | wc -l
```

### Running Service Inspection

```bash
systemctl list-units --type=service --state=running --no-legend | wc -l
```

### Documented Service Counts

| Service Classification | Observed Count |
| --- | --- |
| Enabled service unit files | 49 |
| Running services | 18 |

These counts represent observations made during the documented lab exercise and are not permanent characteristics of the server.

### TCP and UDP Listener Inspection

```bash
sudo ss -lntp
sudo ss -lnup
```

| Service | Protocol and Port | Observed Scope |
| --- | --- | --- |
| OpenSSH | TCP/22 | Remote access subject to firewall policy |
| Nginx | TCP/80 | Lab HTTP service |
| systemd-resolved | TCP/53 | Loopback |
| systemd-resolved | UDP/53 | Loopback |
| cron | — | No TCP listener identified |
| rsyslog | — | No TCP listener identified |

Loopback-only DNS listeners were distinguished from services listening on addresses accessible through network interfaces.

The inspection demonstrated three important distinctions:

- An enabled service is not necessarily running.
- A running service does not necessarily expose a network listener.
- A listening network socket does not necessarily establish remote accessibility.

Firewall policy, listening addresses, routing, and application behavior must also be evaluated.

---

## Least-Privilege Verification

Linux account permissions and administrative authorization were inspected to verify separation between privileged and standard-user access.

### Account Classification

| Account | Documented Role |
| --- | --- |
| `labadmin` | Administrative user |
| `junior1` | Standard user |
| `www-data` | Nginx service account |

Administrative sudo authorization was inspected, and standard-user access restrictions were tested.

### Protected Administrative Directory

The protected administrative directory was located at:

```text
/srv/linuxadmin-share
```

An attempted file creation using the standard-user account was performed:

```bash
sudo -u junior1 touch /srv/linuxadmin-share/junior1-test.txt
```

The documented result was `Permission denied`.

This confirmed that the standard-user account could not create the test file within the protected directory under the tested permissions.

### World-Writable Permission Inspection

```bash
find /srv/linuxadmin-share -type f -perm -002 -ls
```

```bash
find /srv/linuxadmin-share -type d -perm -002 -ls
```

```bash
find /srv/linuxadmin-share -perm 0777 -ls
```

| Verification | Documented Result |
| --- | --- |
| Files writable by others | None detected |
| Directories writable by others | None detected |
| Objects with exact `0777` permissions | None detected |

These results apply specifically to the inspected directory tree and do not represent a comprehensive filesystem permission audit.

---

## Service Account Security

The Nginx service account was inspected as part of the Linux security baseline review.

The documented `www-data` account used the following login shell:

```text
/usr/sbin/nologin
```

This shell prevents normal interactive shell login through mechanisms that invoke the account's configured login shell.

Nginx worker processes operated under the less-privileged `www-data` account, while the master process operated as root.

This demonstrated the separation of service execution privileges and interactive user access.

The configured login shell does not independently establish that every possible method of executing processes under the service account is disabled.

---

## SSH Configuration File Security

SSH configuration file ownership and permissions were inspected.

### Documented Configuration Permissions

| Configuration File | Ownership | Permissions |
| --- | --- | --- |
| `/etc/ssh/sshd_config` | `root:root` | `644` |
| `/etc/ssh/sshd_config.d/00-lab-hardening.conf` | `root:root` | `644` |

Permission mode `644` grants:

- Read and write access to the file owner.
- Read-only access to the group.
- Read-only access to other users.

### Standard-User Write-Access Verification

```bash
sudo -u junior1 test -w /etc/ssh/sshd_config && echo "WRITABLE" || echo "NOT WRITABLE"
```

The documented result was:

```text
NOT WRITABLE
```

This directly verified that the standard-user account did not have write permission to the main SSH daemon configuration file.

The test was performed against `sshd_config` and is not presented as a separate write-access test against every SSH configuration file.

---

## Authentication and Firewall Log Analysis

SSH journal entries, login history, and UFW logs were examined to distinguish authentication activity from network filtering events.

### SSH Authentication Evidence

The documented SSH authentication evidence included:

- Accepted public-key authentication.
- Administrative username.
- Source IPv4 address.
- Event timestamp.

### Firewall Log Inspection

```bash
sudo journalctl -k | grep UFW | tail
```

UFW logging provided evidence of blocked TCP traffic, including:

- Source address.
- Destination address.
- Destination port.
- Transport protocol.
- Firewall action.

Firewall log entries were correlated with controlled connectivity tests to distinguish network filtering from application and authentication failures.

### Login History Inspection

```bash
last
sudo lastb
```

| Command | Purpose |
| --- | --- |
| `last` | Inspect recorded login history |
| `lastb` | Inspect failed-login records stored in the btmp database |

No failed-login entries were recorded in the btmp database at the time of inspection.

However, older failed authentication attempts were present in the SSH journal.

Historical authentication failures were distinguished from current activity by correlating timestamps and event details.

An empty failed-login history does not establish that no failed authentication attempts ever occurred.

Different logging sources can contain different records depending on their configuration, retention, and event coverage.

### Log Source Summary

| Log Source | Evidence |
| --- | --- |
| SSH journal | Authentication and service events |
| UFW logs | Network traffic filtering events |
| Login history | Recorded login sessions |
| Failed-login history | Recorded failed-login entries |
| Nginx access log | HTTP requests and response codes |
| Nginx error log | Recorded application warnings and errors |

---

## Layered Service Verification

The following diagnostic workflow summarizes the techniques practiced throughout the lab.

| Diagnostic Area | Tools | Verification |
| --- | --- | --- |
| Network interface | `ip -br addr` | Interface state and addressing |
| Routing | `ip route`, `ip route get` | Routing table and selected network path |
| Network reachability | `ping` | IPv4 and IPv6 reachability |
| Hostname resolution | `getent hosts` | System hostname resolution |
| Transport connectivity | `nc -vz` | Remote TCP port accessibility |
| TCP listeners | `ss -lntp` | Local TCP listening sockets |
| UDP listeners | `ss -lnup` | Local UDP listening sockets |
| Service management | `systemctl` | Unit state and enablement |
| Socket activation | `systemctl status ssh.socket` | SSH socket state |
| Application connectivity | `curl` | HTTP response and content |
| Firewall configuration | `ufw` | Traffic filtering rules |
| Process analysis | `pgrep` | Running service processes |
| Log analysis | `journalctl`, `tail` | Service and application events |
| Authentication history | `last`, `lastb` | Recorded login activity |
| Packet analysis | `tcpdump` | Observed network traffic |
| Package management | `apt`, `apt-cache` | Package and upgrade status |
| Kernel verification | `uname -r` | Running kernel version |
| Permission auditing | `find`, `test` | Filesystem access restrictions |

Successful verification in one diagnostic area does not guarantee functionality in another.

The workflow serves as a troubleshooting framework rather than a rigid sequence. Existing evidence can justify beginning closer to the suspected failure.

---

## Evidence Scope and Exercise Classification

The configurations and verification results presented in this document reflect the documented Linux infrastructure exercises.

The October 23, 2026 firewall and SSH configuration represents a historical baseline. Subsequent troubleshooting exercises may involve different service ports, firewall rules, or network configurations.

Representative commands are provided for technical reference and reproducibility where applicable.

The documented security checks demonstrate specific controls and observed system behavior within a controlled homelab environment.

They do not constitute a comprehensive production security assessment.

These infrastructure exercises remain separate from the guided and independent troubleshooting tickets documented in the incident portfolio.

No unperformed remediation or independent troubleshooting work is claimed.

---

## Technical Skills Demonstrated

- SSH remote administration.
- Ed25519 public-key authentication.
- OpenSSH security hardening.
- SSH configuration precedence troubleshooting.
- Systemd socket activation diagnostics.
- Controlled administrative privilege elevation.
- Secure file transfer and synchronization.
- Local hostname resolution and diagnostics.
- Nginx web service deployment.
- Linux service and process management.
- TCP and UDP listener auditing.
- Application and authentication log analysis.
- Host-based firewall configuration.
- Source-based network access restrictions.
- TCP connectivity and packet-level diagnostics.
- Dual-stack application verification.
- Package management and security patching.
- Upgrade simulation and controlled maintenance.
- Kernel and reboot verification.
- Post-reboot configuration persistence testing.
- Least-privilege verification.
- Service account security inspection.
- Filesystem ownership and permission auditing.
- Configuration validation and post-change verification.
- Structured network and service troubleshooting.
- Technical documentation and evidence classification.

---

## Related Documentation

- [Linux Networking Overview](../README.md)
- [Linux Network Architecture](network-architecture.md)
- [Persistent Netplan Configuration](../configurations/netplan.md)
