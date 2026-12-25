
# Small Company Network

## Project Overview

This project demonstrates the design and implementation of a small company network using Cisco Packet Tracer.

The network connects six computers, a server, and a printer through a Cisco router and switch.

## Network Topology

![Network Topology](./Topology.png)

## Network Diagram

![Network Diagram](./Network-Diagram.png)

## Network Devices

- Cisco 2911 Router
- Cisco 2960-24TT Switch
- 6 Computers
- 1 DHCP Server
- 1 Network Printer

## VLAN Configuration

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | The Boss / Management | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Accounting | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 1 | Shared Services | 192.168.1.0/28 | 192.168.1.1 |

## Static IP Addresses

| Device | IP Address | Subnet Mask |
|---|---|---|
| Server0 | 192.168.1.8 | 255.255.255.240 |
| Printer0 | 192.168.1.9 | 255.255.255.240 |

## Technologies Used

1. IPv4 Addressing
2. Subnetting
3. Static IP Configuration
4. DHCP Server
5. VLAN Segmentation
6. 802.1Q Trunking
7. Router-on-a-Stick
8. Inter-VLAN Routing
9. DHCP Relay
10. HTTP and HTTPS
11. Firewall Configuration
12. Network Connectivity Testing (Ping)

## Connectivity Tests

| Test | Result |
|---|---|
| DHCP Address Allocation | Successful |
| VLAN 10 to VLAN 20 | Successful |
| VLAN 10 to VLAN 30 | Successful |
| Server Connectivity | Successful |
| Printer Connectivity | Successful |

## Skills Developed

- Network Design and Implementation
- Cisco IOS Configuration
- IP Addressing and Subnetting
- VLAN Configuration
- DHCP Configuration
- Network Troubleshooting
- Network Documentation

## Tools Used

- Cisco Packet Tracer
- GitHub

## Author

**Mohsen Bandar Majrashi**

Network Systems Administration
