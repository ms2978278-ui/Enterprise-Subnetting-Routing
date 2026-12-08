
# Enterprise Network — Subnetting & Routing

## Project Overview

This project demonstrates the design, implementation, and verification of a multi-site enterprise network using Cisco Packet Tracer.

The network connects a headquarters and a branch office, implementing efficient IP addressing through VLSM, departmental segmentation using VLANs, inter-VLAN routing, static routing, WAN connectivity, and SSH-based remote administration.

## Network Topology

![Network Topology](Screenshots/01-Network-Topology.png)

## Network Infrastructure

| Device | Quantity | Model |
|---|---:|---|
| Routers | 2 | Cisco 2911 |
| Switches | 2 | Cisco 2960 |
| PCs | 8 | PC-PT |
| Servers | 2 | Server-PT |
| Total Devices | 14 | |

## Project Objectives

- Design a multi-site enterprise network.
- Implement efficient IP addressing using VLSM.
- Segment departments using VLANs.
- Configure IEEE 802.1Q trunking.
- Implement Router-on-a-Stick.
- Establish WAN connectivity between two sites.
- Configure bidirectional static routing.
- Implement SSH-based remote management.
- Verify network connectivity and routing behavior.

## VLSM & Subnetting

Base Network: `192.168.100.0/24`

| Department | VLAN | Network ID | Prefix | Subnet Mask | Usable Hosts |
|---|---:|---|---|---|---:|
| IT | 10 | 192.168.100.0 | /26 | 255.255.255.192 | 62 |
| Sales | 20 | 192.168.100.64 | /26 | 255.255.255.192 | 62 |
| HR | 30 | 192.168.100.128 | /27 | 255.255.255.224 | 30 |
| Finance | 40 | 192.168.100.160 | /28 | 255.255.255.240 | 14 |
| Servers | 50 | 192.168.100.176 | /28 | 255.255.255.240 | 14 |
| WAN | N/A | 192.168.100.192 | /30 | 255.255.255.252 | 2 |

### Address Space Utilization

- Total available addresses: 256
- Allocated addresses: 196
- Unallocated addresses: 60
- Address space allocation: 76.56%

## IP Addressing Table

| Device | Interface | IP Address | Prefix | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0.10 | 192.168.100.1 | /26 | N/A |
| R1 | G0/0.20 | 192.168.100.65 | /26 | N/A |
| R1 | G0/0.30 | 192.168.100.129 | /27 | N/A |
| R1 | G0/0.50 | 192.168.100.177 | /28 | N/A |
| R1 | G0/1 | 192.168.100.193 | /30 | N/A |
| R2 | G0/0 | 192.168.100.161 | /28 | N/A |
| R2 | G0/1 | 192.168.100.194 | /30 | N/A |
| S1 | VLAN 10 | 192.168.100.2 | /26 | 192.168.100.1 |
| S2 | VLAN 40 | 192.168.100.162 | /28 | 192.168.100.161 |
| PC1 | Fa0 | 192.168.100.3 | /26 | 192.168.100.1 |
| PC2 | Fa0 | 192.168.100.4 | /26 | 192.168.100.1 |
| PC3 | Fa0 | 192.168.100.66 | /26 | 192.168.100.65 |
| PC4 | Fa0 | 192.168.100.67 | /26 | 192.168.100.65 |
| PC5 | Fa0 | 192.168.100.130 | /27 | 192.168.100.129 |
| PC6 | Fa0 | 192.168.100.131 | /27 | 192.168.100.129 |
| PC7 | Fa0 | 192.168.100.163 | /28 | 192.168.100.161 |
| PC8 | Fa0 | 192.168.100.164 | /28 | 192.168.100.161 |
| SRV1 | Fa0 | 192.168.100.178 | /28 | 192.168.100.177 |
| SRV2 | Fa0 | 192.168.100.179 | /28 | 192.168.100.177 |

## VLAN Configuration

Five VLANs were implemented to logically separate enterprise departments and reduce broadcast domains.

| VLAN ID | Name | Switch | Access Ports |
|---:|---|---|---|
| 10 | IT | S1 | Fa0/1–2 |
| 20 | Sales | S1 | Fa0/3–4 |
| 30 | HR | S1 | Fa0/5–6 |
| 40 | Finance | S2 | Fa0/1–2 |
| 50 | Servers | S1 | Fa0/7–8 |

![VLAN Configuration](Screenshots/02-VLAN-Configuration.png)

## IEEE 802.1Q Trunking

An IEEE 802.1Q trunk was configured between S1 and R1 to carry traffic for multiple VLANs.

- Trunk Interface: GigabitEthernet0/1
- Allowed VLANs: 10, 20, 30, 50
- Encapsulation: IEEE 802.1Q
- Operational Status: Trunking

![Trunk Configuration](Screenshots/03-Trunk-Configuration.png)

## Inter-VLAN Routing

Router-on-a-Stick was implemented on R1 using four logical subinterfaces.

Each subinterface provides the default gateway for its corresponding VLAN.

The branch router uses a physical Layer 3 interface connected to an access port because the branch contains a single VLAN.

![Inter-VLAN Routing](Screenshots/04-Inter-VLAN-Routing.png)

## WAN Connectivity

A direct Ethernet connection was used to simulate a point-to-point WAN link between headquarters and the branch office.

| Parameter | Value |
|---|---|
| WAN Network | 192.168.100.192/30 |
| R1 WAN IP | 192.168.100.193 |
| R2 WAN IP | 192.168.100.194 |
| Subnet Mask | 255.255.255.252 |
| Broadcast Address | 192.168.100.195 |

## Static Routing

Bidirectional static routing was configured to enable communication between headquarters and the branch.

### R1 Static Route

```cisco
ip route 192.168.100.160 255.255.255.240 192.168.100.194
```

![R1 Routing Table](Screenshots/05-R1-Routing-Table.png)

### R2 Static Routes

```cisco
ip route 192.168.100.0 255.255.255.192 192.168.100.193
ip route 192.168.100.64 255.255.255.192 192.168.100.193
ip route 192.168.100.128 255.255.255.224 192.168.100.193
ip route 192.168.100.176 255.255.255.240 192.168.100.193
```

![R2 Routing Table](Screenshots/06-R2-Routing-Table.png)

## SSH & Remote Management

SSH version 2 was configured on both routers and both switches to provide encrypted remote administration.

### Implemented Security Features

- SSH Version 2
- RSA 2048-bit keys
- Local user authentication
- Privilege level 15
- SSH-only VTY access
- Five-minute idle session timeout
- Unauthorized access warning banners
- Switch Virtual Interfaces (SVIs)
- Switch management default gateways

### Management Addresses

| Device | Management IP |
|---|---|
| R1 | 192.168.100.1 |
| R2 | 192.168.100.161 |
| S1 | 192.168.100.2 |
| S2 | 192.168.100.162 |

![SSH Remote Access](Screenshots/09-SSH-Remote-Access.png)

![SSH Version Verification](Screenshots/10-SSH-Version-Verification.png)

## Network Verification & Testing

### End-to-End Connectivity

| Source | Destination | Result |
|---|---|---|
| PC1 | PC7 | Successful |
| PC1 | PC8 | Successful |
| PC7 | PC1 | Successful |
| PC7 | PC3 | Successful |
| PC7 | PC5 | Successful |
| PC7 | SRV1 | Successful |
| PC7 | SRV2 | Successful |

All seven connectivity tests passed.

![End-to-End Connectivity](Screenshots/07-End-to-End-Connectivity.png)

### Local Traceroute Verification

Traceroute was used to verify direct reachability to the S1 management interface.

![Local Traceroute](Screenshots/08-Local-Traceroute.png)

### SSH Connectivity Tests

| Device | Headquarters — PC1 | Branch — PC7 |
|---|---|---|
| R1 | Successful | Successful |
| R2 | Successful | Successful |
| S1 | Successful | Successful |
| S2 | Successful | Successful |

All eight SSH remote access tests passed.

## Troubleshooting & Lessons Learned

During implementation, connectivity was tested before and after configuring static routes.

The project demonstrated the importance of:

- Correct subnet masks and default gateways.
- Differentiating local and remote networks.
- Understanding connected, local, and static routes.
- Configuring both forward and return paths.
- Understanding next-hop IP addresses.
- Distinguishing Layer 2 switching from Layer 3 routing.
- Verifying configurations using Cisco IOS commands.

## Skills Demonstrated

- Enterprise Network Design
- IPv4 Addressing
- Subnetting and VLSM
- VLAN Configuration
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- WAN Connectivity
- Static Routing
- Cisco IOS Configuration
- Switch Management
- SSH Remote Administration
- Network Verification
- Network Troubleshooting

## Tools & Technologies

- Cisco Packet Tracer
- Cisco IOS
- IPv4
- IEEE 802.1Q
- ICMP
- ARP
- SSH
- TCP/IP

## Security Considerations

This project is designed for educational and laboratory purposes.

Management access currently uses existing departmental VLANs. A production deployment should implement dedicated management VLANs, restricted administrative access, stronger credential management, and centralized authentication.

## Future Improvements

- DHCP and DHCP Relay
- DNS and HTTP Services
- Dynamic Routing using OSPF
- Access Control Lists (ACLs)
- Dedicated Management VLAN
- Port Security
- EtherChannel
- Network Redundancy
- Network Address Translation (NAT)

## Project File

Download the Cisco Packet Tracer project:

[Enterprise-Subnetting-Routing.pkt](Enterprise-Subnetting-Routing.pkt)

Open the file using Cisco Packet Tracer to explore the network topology and device configurations.

## Author

**Mohammed Saeed**

Cybersecurity Student | Networking & Cybersecurity Enthusiast

This project is part of my hands-on networking portfolio focused on developing practical network engineering and troubleshooting skills.
