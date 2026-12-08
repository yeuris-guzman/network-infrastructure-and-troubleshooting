# Foundational Wireshark Packet Captures

## Overview

This directory contains seven packet capture (PCAP) files collected during the foundational Wireshark exercises in Homelab 2 — Network Infrastructure & Troubleshooting.

These captures provide supporting network-level evidence for protocol analysis, connectivity diagnostics, and TCP connection troubleshooting within a controlled Linux virtual machine environment.

---

## Packet Capture Inventory

| Exercise | Packet Capture | Packets |
|---|---|---:|
| FND-001 | [HTTP Success](fnd-001-http-success.pcap) | 10 |
| FND-002 | [ARP Request and Reply](fnd-002-arp-request-reply.pcap) | 2 |
| FND-003 | [ICMP Echo](fnd-003-icmp-echo.pcap) | 2 |
| FND-004 | [DNS Resolution](fnd-004-dns-resolution.pcap) | 8 |
| FND-005 | [SSH Encrypted Traffic](fnd-005-ssh-encrypted-traffic.pcap) | 20 |
| FND-006 | [TCP Timeout](fnd-006-tcp-timeout.pcap) | 2 |
| FND-007 | [TCP Reset](fnd-007-tcp-reset.pcap) | 2 |
| **Total** | **7 packet captures** | **46** |

---

## Technical Coverage

- HTTP request and response analysis.
- ARP address resolution.
- ICMP echo requests and replies.
- DNS A and AAAA record resolution.
- SSH negotiation and encrypted traffic.
- TCP connection establishment.
- Unanswered TCP SYN packets.
- TCP reset responses.

---

## Tools

- Wireshark
- tcpdump
- Ubuntu Server
- Oracle VirtualBox

---

## Viewing the Evidence

Download the desired PCAP file and open it using Wireshark to inspect packet headers, protocol behavior, addressing, connection states, and packet sequences.

The original packet capture contents are preserved. Filenames have been standardized for repository organization.

---

## Scope

These captures represent foundational exercises performed within a controlled homelab environment.

Guided and independent troubleshooting ticket evidence is maintained separately.

---

## Related Documentation

- [Foundational Wireshark Exercises](../README.md)
- [Linux & Wireshark Troubleshooting](../../README.md)
- [Main Repository README](../../../README.md)
