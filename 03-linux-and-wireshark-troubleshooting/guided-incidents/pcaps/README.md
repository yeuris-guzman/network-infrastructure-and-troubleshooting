# Guided Troubleshooting Packet Captures

## Overview

This directory contains eleven packet capture (PCAP) files collected during six guided Linux and Wireshark troubleshooting tickets in Homelab 2 — Network Infrastructure & Troubleshooting.

These captures provide supporting network-level evidence for connectivity diagnostics, protocol analysis, service availability, and post-remediation verification.

---

## Packet Capture Inventory

| Ticket | Packet Capture | Packets |
|---|---|---:|
| INC-001 | [TCP and HTTP Success](inc-001-tcp-http-success.pcap) | 12 |
| INC-002 | [DNS Resolution Failure](inc-002-dns-failure.pcap) | 54 |
| INC-002 | [DNS Resolution Success](inc-002-dns-success.pcap) | 4 |
| INC-003 | [SSH Authentication Failure](inc-003-ssh-authentication-failure.pcap) | 26 |
| INC-003 | [SSH Authentication Success](inc-003-ssh-authentication-success.pcap) | 472 |
| INC-004 | [HTTP 403 Forbidden](inc-004-http-403-forbidden.pcap) | 10 |
| INC-004 | [HTTP 200 OK](inc-004-http-200-ok.pcap) | 10 |
| INC-005 | [Host Reachability Failure](inc-005-arp-failure.pcap) | 3 |
| INC-005 | [Host Reachability Success](inc-005-arp-success.pcap) | 8 |
| INC-006 | [Routing Path Failure](inc-006-routing-failure.pcap) | 3 |
| INC-006 | [Routing Path Success](inc-006-routing-success.pcap) | 6 |
| **Total** | **11 packet captures** | **608** |

---

## Technical Coverage

- TCP connection establishment and HTTP service availability.
- DNS resolution failures and successful responses.
- SSH negotiation and encrypted session traffic.
- HTTP response status analysis.
- ARP address resolution and host reachability.
- Incorrect routing paths and restored external connectivity.

---

## Evidence Interpretation

INC-001 contains a successful post-remediation capture. A separate failure-state PCAP is not included.

INC-002 through INC-006 contain paired failure-state and success-state captures.

Packet captures are interpreted alongside the corresponding troubleshooting documentation, command output, service logs, and screenshot evidence.

Encrypted SSH traffic does not independently establish authentication outcomes. Host-side evidence provides additional verification.

---

## Tools

- Wireshark
- tcpdump
- Ubuntu Server
- Oracle VirtualBox

---

## Viewing the Evidence

Download the desired PCAP file and open it using Wireshark to inspect packet headers, protocol behavior, connection states, and packet sequences.

The original packet capture contents are preserved. Filenames have been standardized for repository organization.

---

## Scope

These captures represent guided troubleshooting exercises performed within a controlled homelab environment.

Foundational exercises and independent troubleshooting ticket evidence are maintained separately.

---

## Related Documentation

- [Guided Troubleshooting Tickets](../README.md)
- [Linux & Wireshark Troubleshooting](../../README.md)
- [Main Repository README](../../../README.md)
