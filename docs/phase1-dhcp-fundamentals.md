# Phase 1: DHCP Fundamentals & Practical Investigation

## 1. Objective

Understand DHCPv4 operation and investigate how a DHCP server dynamically assigns IPv4 configuration to a client.

## 2. DHCP Fundamentals

DHCP (Dynamic Host Configuration Protocol) automatically provides network configuration to client devices.

DHCPv4 uses:
- UDP port 67 — DHCP Server
- UDP port 68 — DHCP Client

### DORA Process

1. **Discover:** Client broadcasts a request to find DHCP servers.
2. **Offer:** Server offers an available IP address.
3. **Request:** Client requests the offered address.
4. **Acknowledgment (ACK):** Server confirms the lease.

### Important DHCP Concepts

- **Lease:** Duration for which a client can use an assigned IP address.
- **Scope/Pool:** Range of IP addresses available for allocation.
- **Reservation:** Assigning a consistent IP address to a particular client.
- **T1:** Renewal timer, normally 50% of the lease duration.
- **T2:** Rebinding timer, normally 87.5% of the lease duration.
- **DHCP Relay:** Forwards DHCP messages between different network segments.

## 3. Lab Environment

Two VirtualBox virtual machines were connected through the same Internal Network.

| Component | Configuration |
|---|---|
| Network name | CDRP-LAB |
| DHCP Server | Kali Linux |
| DHCP Client | Ubuntu (shipraa) |
| Kali interface | eth0 |
| Kali IP | 192.168.50.10/24 |
| Ubuntu interface | enp0s3 |
| DHCP-assigned IP | 192.168.50.101/24 |
| DHCP pool | 192.168.50.100–192.168.50.150 |
| Lease duration | 12 hours |

The Ubuntu VM also had an existing static interface, enp0s8, configured with 192.168.50.20/24. This configuration was preserved.

## 4. DHCP Server Configuration

The standalone dnsmasq executable available on Kali was used as a DHCP server.

Configuration file: `/tmp/cloudnetguard-dhcp.conf`

```ini
interface=eth0
bind-interfaces
port=0
dhcp-authoritative
dhcp-range=192.168.50.100,192.168.50.150,255.255.255.0,12h
log-dhcp
dhcp-option=3
```

Explanation:

- `interface=eth0`: Bind DHCP service to Kali's eth0 interface.
- `bind-interfaces`: Bind service to the specified interface.
- `port=0`: Disable DNS service while retaining DHCP functionality.
- `dhcp-authoritative`: Declare this server authoritative for the lab subnet.
- `dhcp-range`: Define the available address pool and 12-hour lease.
- `log-dhcp`: Enable DHCP logging.
- `dhcp-option=3`: Suppress the DHCP router option.

Configuration validation:

```bash
sudo dnsmasq --test --conf-file=/tmp/cloudnetguard-dhcp.conf
```

Result: `dnsmasq: syntax check OK`

The DHCP server was started in the foreground:

```bash
sudo dnsmasq --no-daemon --conf-file=/tmp/cloudnetguard-dhcp.conf
```

## 5. DHCP Investigation

### 5.1 Initial DHCPNAK Observation

During the initial exchange, Ubuntu requested its previous NAT-network address, `10.0.2.15`.

The Kali DHCP server responded with DHCPNAK because that address did not belong to the lab subnet `192.168.50.0/24`.

This was expected behavior when moving a client between different networks.

### 5.2 Successful DORA Exchange

The dnsmasq server logs confirmed the complete DORA process:

| Stage | Observation |
|---|---|
| Discover | Ubuntu client requested DHCP configuration |
| Offer | Kali offered 192.168.50.101 |
| Request | Ubuntu requested 192.168.50.101 |
| ACK | Kali acknowledged the lease |

Client MAC address: `08:00:27:1e:dd:f4`

Client hostname: `shipraa`

### 5.3 Packet Capture

DHCP traffic was investigated using tcpdump:

```bash
sudo tcpdump -ni eth0 -vvv -s 0 'udp port 67 or udp port 68'
```

The capture independently showed:

- DHCPREQUEST from the client.
- DHCPACK from the server.
- Requested IP address: `192.168.50.101`.
- DHCP server identifier: `192.168.50.10`.
- Lease duration: 43200 seconds.
- Subnet mask: `255.255.255.0`.
- Broadcast address: `192.168.50.255`.

**Capture limitation:** The packet capture did not contain the initial DHCPDISCOVER and DHCPOFFER packets. The complete DORA sequence was confirmed through dnsmasq server logs, while tcpdump independently verified the REQUEST and ACK stages.

## 6. Client-Side Verification

The Ubuntu client received its DHCP address dynamically.

Command:

```bash
ip -4 addr show enp0s3
```

Observed address:

`192.168.50.101/24`

DHCP lease information was inspected using:

```bash
nmcli -f DHCP4.OPTION device show enp0s3
```

Verified values:

| DHCP Parameter | Observed Value |
|---|---|
| IP address | 192.168.50.101 |
| DHCP server identifier | 192.168.50.10 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 192.168.50.255 |
| Lease time | 43200 seconds |
| Hostname | shipraa |

## 7. Default Gateway Verification

The DHCP router option was suppressed using:

```ini
dhcp-option=3
```

After reconnecting the Ubuntu DHCP interface, its IPv4 routing table was checked:

```bash
ip -4 route
```

Observed routes:

```text
192.168.50.0/24 dev enp0s8 proto kernel scope link src 192.168.50.20 metric 101
192.168.50.0/24 dev enp0s3 proto kernel scope link src 192.168.50.101 metric 102
```

No default route was present.

This confirmed that the client did not receive a default gateway through the DHCP configuration.

## 8. Security Considerations

DHCP-related security threats include:

- **Rogue DHCP Server:** An unauthorized server distributes malicious network settings.
- **DHCP Starvation:** An attacker exhausts the available address pool by generating many DHCP requests.
- **Malicious Configuration:** Clients receive incorrect gateway or DNS settings.

Possible network defenses include:

- DHCP Snooping on supported managed switches.
- Port security and access control.
- Monitoring unauthorized DHCP servers.
- Restricting access to trusted network infrastructure.

## 9. Key Learnings

- Understood DHCPv4 and the DORA process.
- Identified the roles of UDP ports 67 and 68.
- Configured a standalone dnsmasq DHCP server.
- Observed DHCPNAK when a client requested an address from its previous network.
- Verified successful DHCP address allocation.
- Investigated DHCP traffic using tcpdump.
- Verified lease duration and DHCP options.
- Confirmed that the DHCP client received no default gateway.

## 10. Lab Status

**Status:** Completed

The DHCP server successfully assigned an IPv4 address to the Ubuntu client, and the lease and routing configuration were independently verified.