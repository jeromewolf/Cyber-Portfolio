# NET-002: Church Media Team Network

![Network topology](network-topology.png)

## Project Overview

This project demonstrates the design, configuration and testing of a network for a church media team using Cisco Packet Tracer. The design was made to be implemented with real equipment: one wired network that connects the projection computers, the live-streaming iMac, editors' laptops and a shared file server, with internet from the church landline.

## Client Scenario

The church media team needed its projection computers (Projection 1 and Projection 2) and the streaming iMac on the same network, with internet from the church landline. They also needed a central file server where every department uploads its work, with separate access for the Projection team and the Editors (footage, project files and finished work).

## Objectives

- Design a reliable wired network for the media team.
- Connect the network to the internet and share one public address using NAT/PAT.
- Give fixed IP addresses to servers and production machines, and automatic addresses (DHCP) to laptops.
- Build a file server with separate department accounts and permissions.
- Harden the switch by labelling used ports and disabling unused ones.
- Verify local, internet, DNS, web and file-server access.

## Network Devices

- 1 Cisco ISR 4331 Router (CHURCH-RTR)
- 1 Cisco 2960-24TT Switch (MEDIA-SW)
- 3 Desktop PCs (Projection-1, Projection-2, Streaming-iMac)
- 1 File Server (Media-Server)
- 1 Laptop (Editor-Laptop)
- 1 ISP Router and 1 Internet Server (to simulate the landline provider and the internet)

## Technologies Used

- Cisco Packet Tracer
- IPv4 addressing and subnetting (/24 LAN, /30 WAN link)
- DHCP (router-based, with excluded ranges)
- NAT/PAT (overload)
- Static default route
- DNS and HTTP
- FTP with per-user permissions
- Spanning Tree PortFast, port descriptions and port shutdown
- CDP for link verification

## IP Addressing

| Device | Port | IP Address | Gateway | Assigned |
|---|---|---|---|---|
| CHURCH-RTR (LAN) | Gig0/0/0 | 192.168.10.1/24 | – | Static |
| MEDIA-SW (management) | VLAN 1 | 192.168.10.2/24 | 192.168.10.1 | Static |
| Media-Server | Fa0 | 192.168.10.10/24 | 192.168.10.1 | Static |
| Projection-1 | Fa0 | 192.168.10.21/24 | 192.168.10.1 | Static |
| Projection-2 | Fa0 | 192.168.10.22/24 | 192.168.10.1 | Static |
| Streaming-iMac | Fa0 | 192.168.10.30/24 | 192.168.10.1 | Static |
| Editor-Laptop | Fa0 | 192.168.10.100–200 | 192.168.10.1 | DHCP |
| CHURCH-RTR (WAN) | Gig0/0/1 | 203.0.113.2/30 | 203.0.113.1 | Static |

## Department Access (File Server)

| Account | Read | Write | Delete | Rename | List |
|---|---|---|---|---|---|
| projection | Yes | Yes | No | Yes | Yes |
| editors | Yes | Yes | Yes | Yes | Yes |
| mediaadmin | Yes | Yes | Yes | Yes | Yes |

The projection account cannot delete files, which protects slides and lyrics during a service. The server's default account was removed and its unused web services were turned off.

## Skills Demonstrated

- Network Design
- IP Address Planning
- Router Configuration (interfaces, DHCP, NAT/PAT, static routing)
- Switch Configuration and Hardening
- Server Services (FTP, DNS, HTTP)
- Access Control (least privilege)
- Network Verification and Troubleshooting
- Documentation

## Testing

The following tests were successfully completed:

- Pings between all devices on the media network
- Internet access through NAT (ping 8.8.8.8)
- DNS name resolution (www.youtube.com)
- Web browsing from the Streaming-iMac
- DHCP address assignment to the Editor-Laptop
- FTP login for the projection and editors accounts
- Permission check: the projection account was denied when deleting a file (550 permission denied)
- Switch port map confirmed with the MAC address table; router links confirmed with CDP

## Troubleshooting

**Problem**

The first two pings from Projection-1 to the internet server timed out.

**Cause**

Each device along the path had to use ARP to learn the next device's MAC address before it could forward the first packets.

**Solution**

No change was needed. The remaining pings succeeded with TTL 126, confirming the traffic passed through exactly two routers.

## Lessons Learned

This project strengthened my understanding of IP address planning, DHCP, NAT/PAT, static routing and access control on a file server. It also showed how to design a lab so it can be implemented with real equipment, and the importance of verifying every link and permission after configuration.

## Files

- `Church_Media_Network.pkt` – Cisco Packet Tracer project
- `Church_Media_Network_Report.pdf` – full report: design, configurations, protocols, OSI layers and test results
- `network-topology.png` – topology screenshot

> Passwords in this project are for the lab only and are not used on real equipment.

## Project Status

✅ Completed

Version: 1.0

Author: Jerome Armah
