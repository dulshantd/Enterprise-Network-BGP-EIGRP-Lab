# 🌐 Enterprise Network Architecture Lab

### Cisco Packet Tracer | BGP | EIGRP | Frame Relay | Multi-AS Networking

<p align="center">
    <img src="[https://capsule-render.vercel.app/api?type=waving&color=0:001F3F,50:0077B6,100:00B4D8&height=200&section=header&text=Enterprise%20Networking&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Multi-AS%20WAN%20Network%20Simulation&descAlignY=58&descSize=16](https://capsule-render.vercel.app/api?type=waving\&color=0:001F3F,50:0077B6,100:00B4D8\&height=200\&section=header\&text=Enterprise%20Networking\&fontSize=38\&fontColor=ffffff\&animation=fadeIn\&fontAlignY=38\&desc=Multi-AS%20WAN%20Network%20Simulation\&descAlignY=58\&descSize=16)" width="100%" /> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge\&logo=cisco\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/BGP-AS%20Routing-00599C?style=for-the-badge](https://img.shields.io/badge/BGP-AS%20Routing-00599C?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/EIGRP-Dynamic%20Routing-2EA44F?style=for-the-badge](https://img.shields.io/badge/EIGRP-Dynamic%20Routing-2EA44F?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Network-WAN-orange?style=for-the-badge](https://img.shields.io/badge/Network-WAN-orange?style=for-the-badge)" /> \</p>

---

## 📌 Project Overview

This project explores a medium-scale enterprise network architecture designed and simulated using Cisco Packet Tracer.

The topology demonstrates how multiple Autonomous Systems (AS) communicate through Border Gateway Protocol (BGP), while internal enterprise networks utilize Enhanced Interior Gateway Routing Protocol (EIGRP).

The network includes a Data Center, ISP infrastructure, Internet connectivity, and multiple branch offices connected through a Frame Relay WAN.

## 🏗️ Network Architecture

**Main Network Components:**

- 🏢 Data Center Infrastructure
- 🌍 ISP and Internet Connectivity
- 🔀 Multiple Autonomous Systems
- 🏬 Toronto Branch Network
- 🏬 Vancouver Branch Network
- ☁️ Frame Relay WAN Connectivity
- 🖥️ Centralized Network Services

## ⚙️ Technologies & Protocols

| Technology         | Purpose                          |
| ------------------ | -------------------------------- |
| BGP                | Inter-AS routing                 |
| EIGRP              | Internal dynamic routing         |
| Frame Relay        | WAN connectivity                 |
| VLAN               | Network segmentation             |
| Inter-VLAN Routing | Communication between VLANs      |
| DHCP               | Automatic IP allocation          |
| PPP                | Point-to-point WAN encapsulation |
| PAP                | PPP authentication               |

## 🌐 Autonomous Systems

| Autonomous System | Network Role     |
| ----------------- | ---------------- |
| AS 52             | Gateway Network  |
| AS 55             | ISP Network      |
| AS 58             | Internet Network |

## 🔌 Routing Architecture

### BGP Configuration

The ISP router operates under AS 55 and establishes BGP neighbor relationships with:

- AS 52 – Gateway Router
- AS 58 – Internet Router

### EIGRP Configuration

EIGRP handles internal enterprise network routing, including branch network connectivity through the Frame Relay infrastructure.

### WAN Connectivity

Frame Relay is used to interconnect remote branch networks with the central network infrastructure.

## 🖥️ Centralized Services

- DHCP Server
- HTTP Server
- TFTP Server

## 📁 Repository Structure

```text
Enterprise-Network-BGP-EIGRP-Lab/
│
├── README.md
│
├── Packet-Tracer/
│   └── Enterprise_Network_Lab.pkt
│
├── Configurations/
│   ├── R_ISP.txt
│   ├── R_INTERNET.txt
│   ├── R_DATACENTER.txt
│   └── Branch_Routers.txt
│
├── Screenshots/
│   ├── Full_Topology.png
│   ├── BGP_Routing.png
│   ├── EIGRP_Routing.png
│   └── Connectivity_Test.png
│
└── Demo/
    └── Demo_Link.txt
```

## 🧪 Testing & Verification

The following commands are useful for examining routing and connectivity:

```cisco
show ip route
show ip bgp
show ip bgp summary
show ip eigrp neighbors
show ip protocols
```

Connectivity testing:

```bash
ping <destination-ip>
tracert <destination-ip>
```

*Testing results should be documented after verifying the actual network.*

## 📸 Screenshots

### Full Network Topology

*Add your topology screenshot here.*

### BGP Routing Table

*Add your BGP screenshot here.*

### EIGRP Routing Table

*Add your EIGRP screenshot here.*

### Connectivity Testing

*Add your successful ping screenshot here.*

## 🎥 Project Demonstration

*Add your demonstration video link here.*

## 🎯 Learning Objectives

- Understanding BGP Autonomous Systems.
- Exploring EIGRP internal routing.
- Understanding multi-protocol routing environments.
- Learning WAN connectivity using Frame Relay.
- Exploring ISP and Internet network architecture.
- Practicing network troubleshooting.

## 👨‍💻 Author

**Your Name**

ICT Undergraduate | Networking & Cloud Enthusiast

🔗 LinkedIn: [Your LinkedIn Profile](YOUR_LINKEDIN_URL)

🔗 GitHub: [Your GitHub Profile](YOUR_GITHUB_URL)

---

\<p align="center">   \<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:00B4D8,50:0077B6,100:001F3F&height=100&section=footer](https://capsule-render.vercel.app/api?type=waving\&color=0:00B4D8,50:0077B6,100:001F3F\&height=100\&section=footer)" width="100%" /> \</p>

\<p align="center">   ⭐ If you find this project interesting, consider giving it a star! \</p>

\<p align="center">
&#x20; \<b>Keep Learning | Keep Building | Keep Networking 🚀\</b>
\</p>
