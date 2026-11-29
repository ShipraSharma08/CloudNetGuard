# Phase 1: ARP & Neighbor Discovery Lab

## Objective

Understand how devices discover Layer 2 addresses of neighboring devices and how IP-to-MAC mappings are maintained.

## Lab Environment

- OS: Kali Linux
- Virtualization: Oracle VirtualBox
- Network Adapter: NAT
- Interface: eth0

## Network Configuration

| Component | Value |
|---|---|
| Kali IPv4 | 10.0.2.15 |
| Subnet | 10.0.2.0/24 |
| Default Gateway | 10.0.2.2 |
| Kali MAC | 08:00:27:b9:79:f6 |
| Gateway MAC | 52:55:0a:00:02:02 |

## 1. Interface Verification

Command:

```bash
ip -br addr