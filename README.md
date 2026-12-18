<div align="center">

<!-- Animated Waving Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Enterprise%20Network%20Topology&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=35&desc=BGP%20%E2%80%A2%20Frame%20Relay%20%E2%80%A2%20PPP%20(PAP)%20%E2%80%A2%20VLAN%20Segmentation&descAlignY=58&descSize=18" width="100%"/>

<!-- Animated Typing Subtitle -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00F7FF&center=true&vCenter=true&multiline=true&width=720&height=65&lines=Multi-Branch+WAN+Simulation+%7C+Cisco+Packet+Tracer;Autonomous+Systems%3A+AS-52+%E2%86%94+AS-55+%E2%86%94+AS-58" alt="Typing SVG" />
</a>

<br/>

<!-- Animated Network GIF -->
<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>

<br/>

<!-- Colorful Status Badges -->
<p>
  <img src="https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer"/>
  <img src="https://img.shields.io/badge/Routing-BGP%20Peering-2ECC71?style=for-the-badge&logo=cloudflare&logoColor=white" alt="BGP"/>
  <img src="https://img.shields.io/badge/WAN-Frame%20Relay%20%26%20PPP-9B59B6?style=for-the-badge&logo=icloud&logoColor=white" alt="Frame Relay"/>
  <img src="https://img.shields.io/badge/Switching-Layer%202%20%26%20Layer%203-E67E22?style=for-the-badge&logo=gnubash&logoColor=white" alt="VLAN"/>
  <img src="https://img.shields.io/badge/Status-Active%20Lab-00C853?style=for-the-badge" alt="Status"/>
</p>

</div>

---

##<img src="https://media.giphy.com/media/iY8CRBdQXODJSCERIr/giphy.gif" width="28"> Project Overview

> **An end-to-end Enterprise Network Topology** simulating multi-branch connectivity, ISP peering via **BGP**, secure **PPP (PAP)** serial links, **Frame Relay** WAN clouds, and redundant Layer 2/Layer 3 switching architectures. click the link : https://drive.google.com/file/d/1accdLH7_3T11SRbgFqmxe5KRtU5MLHG5/view?usp=drive_link

<!-- Animated Packet Flow Terminal -->
<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=2500&pause=800&color=39FF14&background=0D1117&center=true&vCenter=true&width=760&height=42&lines=%5BPING%5D+Toronto+(VLAN+10)+--%3E+Frame+Relay+PVC+--%3E+HQ+Data+Center+%5BOK%5D;%5BBGP%5D+AS-52+(R_DATACENTER)+%3C--%3E+AS-55+(R-ISP)+%3C--%3E+AS-58+(INTERNET)+%5BUP%5D;%5BSERVICES%5D+DHCP+%7C+HTTP+%7C+TFTP+Online+%40+172.18.3.0%2F24+%5BACTIVE%5D" alt="Live Network Flow" />
</div>

<br/>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="100%"/>
</div>

---

## <img src="https://media2.giphy.com/media/QssGEmpkyEOhBCb7e1/giphy.gif?cid=ecf05e47a0n3gi1bfqntqmob8g9aid1oyj2wr3ds3mg700bl&rid=giphy.gif" width="26"> Core Features & Architecture

| Icon | Module | Description | Status |
| :---: | :--- | :--- | :---: |
| <img src="https://cdn-icons-png.flaticon.com/512/2885/2885417.png" width="24"/> | **BGP Routing** | Autonomous System peering between Data Center (`AS-52`), ISP (`AS-55`), and Internet (`AS-58`). | ![Active](https://img.shields.io/badge/-Active-2ECC71?style=flat-square) |
| <img src="https://cdn-icons-png.flaticon.com/512/3665/3665923.png" width="24"/> | **VLAN Segmentation** | Logical isolation across departments (Admin, HR, Sales, Accounting, Shipping, CSR). | ![Segmented](https://img.shields.io/badge/-Segmented-3498DB?style=flat-square) |
| <img src="https://cdn-icons-png.flaticon.com/512/2913/2913133.png" width="24"/> | **PPP & PAP Auth** | Secure point-to-point serial link encapsulation with password authentication. | ![Secured](https://img.shields.io/badge/-Secured-F1C40F?style=flat-square) |
| <img src="https://cdn-icons-png.flaticon.com/512/4144/4144781.png" width="24"/> | **Frame Relay WAN** | Hub-and-spoke WAN connectivity linking HQ Data Center to Toronto & Vancouver branches. | ![Connected](https://img.shields.io/badge/-Connected-9B59B6?style=flat-square) |
| <img src="https://cdn-icons-png.flaticon.com/512/2920/2920277.png" width="24"/> | **Core Services** | Dedicated **DHCP**, **HTTP**, and **TFTP** servers deployed in the Data Center subnet. | ![Online](https://img.shields.io/badge/-Online-E67E22?style=flat-square) |

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="100%"/>
</div>

---

## <img src="https://cdn-icons-png.flaticon.com/512/854/854878.png" width="26"> IP Addressing & VLAN Matrix

<details open>
<summary><b>🏢 Branch Office VLANs (Click to Expand / Collapse)</b></summary>
<br/>

| Branch | VLAN ID | Department / Use | Subnet | Status |
| :---: | :---: | :--- | :---: | :---: |
| 🍁 **Toronto** | `VLAN 1` | Management / Native | `172.16.2.0/24` | 🟢 |
| 🍁 **Toronto** | `VLAN 10` | Admin & General Manager | `172.16.10.0/24` | 🟢 |
| 🍁 **Toronto** | `VLAN 20` | Accounting | `172.16.20.0/24` | 🟢 |
| 🍁 **Toronto** | `VLAN 30` | Shipping & Logistics | `172.16.30.0/24` | 🟢 |
| 🌲 **Vancouver** | `VLAN 1` | Management / Native | `172.17.2.0/24` | 🟢 |
| 🌲 **Vancouver** | `VLAN 15` | Admin & HR | `172.17.15.0/24` | 🟢 |
| 🌲 **Vancouver** | `VLAN 35` | Sales & Marketing | `172.17.35.0/24` | 🟢 |
| 🌲 **Vancouver** | `VLAN 45` | CSR & General Printers | `172.17.45.0/24` | 🟢 |

</details>

<details open>
<summary><b>🌍 WAN & Data Center Links (Click to Expand / Collapse)</b></summary>
<br/>

| Segment / Link | Nodes | Subnet / IP | Protocol |
| :--- | :--- | :---: | :---: |
| **HQ Data Center LAN** | `R_DATACENTER` – `Switch14` | `172.18.3.0/24` | `DHCP / HTTP / TFTP` |
| **DC ↔ ISP Serial** | `R_DATACENTER` ↔ `R-ISP` | `68.110.171.132/30` (`.134` ↔ `.133`) | `PPP (PAP) + BGP` |
| **ISP ↔ Internet Serial** | `R-ISP` ↔ `INTERNET` | `55.55.55.56/30` (`.57` ↔ `.58`) | `BGP (AS-55 ↔ AS-58)` |
| **Internet Space** | `INTERNET` – `Switch0` | `4.2.2.0/24` | `HTTP / Server Pool` |

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="100%"/>
</div>

---

## <img src="https://cdn-icons-png.flaticon.com/512/1055/1055687.png" width="26"> Hardware & Protocols Used

<p align="center">
  <img src="https://img.shields.io/badge/Cisco_2911-Routers-049FD9?style=for-the-badge&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Cisco_2811-Edge_Routers-049FD9?style=for-the-badge&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Cisco_3560-Multilayer_Switch-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/Cisco_2960-Access_Switch-2980B9?style=for-the-badge&logo=cisco&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/BGP-Routing-27AE60?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frame_Relay-WAN-8E44AD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PPP_(PAP)-Serial_Auth-F39C12?style=for-the-badge" />
  <img src="https://img.shields.io/badge/802.1Q-VLAN_Trunking-E74C3C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DHCP_%7C_HTTP_%7C_TFTP-Servers-16A085?style=for-the-badge" />
</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png" width="100%"/>
</div>

---

## <img src="https://cdn-icons-png.flaticon.com/512/1356/1356479.png" width="26"> Quick Start / How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/your-network-repo.git
   ```

2. **Open in Cisco Packet Tracer**
   - Launch Packet Tracer (`v8.x` or later recommended).
   - Open the `.pkt` topology file from the repository folder.

3. **Verify Connectivity**
   ```ios
   show ip bgp summary
   show interfaces trunk
   show vlan brief
   show frame-relay pvc
   show ip interface brief
   ```
   - Ping between branch PCs (**Toronto** & **Vancouver**) and the Data Center **HTTP/TFTP** servers.

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%"/>
</div>

---

## <img src="https://cdn-icons-png.flaticon.com/512/4140/4140048.png" width="26"> Author

**Dulshan Dissanayaka**  
*ICT Undergraduate | Networking & Cloud Enthusiast*

<p>
  <a href="https://www.linkedin.com/in/dulshan-dissanayaka/">
    <img src="https://img.shields.io/badge/LinkedIn-Your%20LinkedIn%20Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/dulshantd">
    <img src="https://img.shields.io/badge/GitHub-Your%20GitHub%20Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

<!-- Animated Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" width="100%"/>
