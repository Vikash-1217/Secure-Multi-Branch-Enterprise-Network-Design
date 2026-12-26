# 🔐 Secure Multi-Branch Enterprise Network Using Cisco ASA, OSPF & DMZ

## 📌 Project Overview

This project demonstrates the design and implementation of a secure multi-branch enterprise network using Cisco Packet Tracer.
The network connects two enterprise branches through dynamic routing and implements network segmentation, firewall security, NAT/PAT, and a DMZ web server for controlled external access.

## 🎯 Project Objectives

- Design a multi-branch enterprise network.
- Implement VLAN-based network segmentation.
- Configure inter-VLAN routing.
- Establish dynamic routing using OSPF.
- Configure static routing between the ASA firewall and ISP.
- Implement NAT/PAT for network address translation.
- Deploy Cisco ASA 5505 firewall with Inside, Outside, and DMZ zones.
- Publish a DMZ web server using static NAT.

## 🏗️ Network Architecture

The network consists of:

- Two enterprise branches.
- Cisco 2911 routers.
- Cisco 2960 switches.
- Cisco ASA 5505 firewall.
- ISP router.
- DMZ web server.
- External client devices.

## 🌐 Network IP Addressing

| Network Zone | IP Address |

| ASA Inside | 10.0.10.254/24 |
| ASA Outside | 203.0.113.2/30 |
| ASA DMZ | 172.16.100.1/24 |
| Branch 1 VLANs | 192.168.10.0/24, 192.168.30.0/24, 192.168.50.0/24, 192.168.60.0/24 |
| Branch 2 VLANs | 192.168.20.0/24, 192.168.40.0/24, 192.168.70.0/24, 192.168.80.0/24 |

## 🔥 Security Implementation

- Configured Cisco ASA firewall with three security zones.
- Separated internal networks from the external network.
- Implemented a restricted DMZ configuration.
- Configured static NAT for the DMZ web server.
- Applied an outside access control list to permit HTTP access.

## 🧪 Testing and Verification

The following connectivity tests were performed:
- Branch-to-branch PC communication.
- OSPF neighbor establishment.
- Routing table verification.
- NAT/PAT translation verification.
- DMZ web server HTTP service testing.
- External PC access to the DMZ web server through the public IP address.

## 📸 Project Screenshots

Screenshots of the network topology, routing configuration, VLANs, firewall settings, NAT, and DMZ testing are included in the `Screenshots` folder.

## 📁 Project Files

- `Enterprise-Network-Topology.pkt` – Cisco Packet Tracer project file.
- `Screenshots/` – Network configuration and testing screenshots.

## 🎓 Learning Outcomes

- Practical understanding of enterprise network design.
- Hands-on experience with VLANs and OSPF.
- Understanding of firewall zones and access control lists.
- Experience configuring NAT/PAT and DMZ architecture.
- Network troubleshooting and connectivity verification.

## 👨‍💻 Author

**Vikash**

Cisco Packet Tracer Networking Project

---

⭐ If you find this project useful, feel free to explore the repository.
