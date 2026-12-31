# AKZ College Campus Wireless Network Design \& WLC Simulation



!\[Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco\_Packet\_Tracer-blue?style=flat-square\&logo=cisco)
!\[Wireless Standard](https://img.shields.io/badge/Standard-Wi--Fi\_6\_(802.11ax)-green?style=flat-square)
!\[Network Security](https://img.shields.io/badge/Security-WPA2--PSK\_%7C\_802.1X\_(Design)-orange?style=flat-square)



## Project Overview

This repository presents a comprehensive **Wireless Site Survey**, enterprise network architecture design, and **Cisco Packet Tracer simulation** for the 3-floor **AKZ College Building** (Ground, First, and Second floors).

The primary objective was to ensure seamless, high-density wireless coverage across administrative offices, classrooms, specialized laboratories, and research centers, while enforcing strict logical segmentation and centralized wireless management using a **Cisco Wireless LAN Controller (WLC)**.



## Site Survey \& Access Point (AP) Distribution

Each floor was systematically divided into three functional zones (**Right Wing**, **Center**, and **Left Wing**) to match the physical layout of the building and eliminate dead zones.

|Floor|Right Wing|Center|Left Wing|Total APs (Planned)|
|-|:-:|:-:|:-:|:-:|
|**Ground Floor** (Admin, Services \& Labs)|3 APs|3 APs|11 APs|**17 APs**|
|**First Floor** (Classrooms \& Labs)|9 APs|3 APs|11 APs|**23 APs**|
|**Second Floor** (Research \& Advanced Labs)|9 APs|4 APs|9 APs|**20 APs**|
|**Total Building Coverage**|**21 APs**|**10 APs**|**31 APs**|**60 APs**|

> \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*Note:\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\*\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\* Detailed room-by-room AP placement tables and physical coverage justification are documented in the project report (`docs/WLC.docx`).



## Network Architecture \& Enterprise Hardware

The production design incorporates enterprise-class networking gear to handle high user density, mobility (roaming), and layered security:

* **Wireless Access Points:** Wi-Fi 6 (802.11ax) dual-band APs supporting \~25–40 clients per zone.
* **Wireless LAN Controller (WLC):** Cisco 3504 WLC for centralized AP provisioning, rogue AP detection, and seamless roaming.
* **Core / Access Switching:** Cisco Catalyst 9300 series (Multilayer Core Switch + Floor Access Switches).
* **Security \& Authentication:** Cisco Firepower Firewall (IPS/Guest isolation) and RADIUS Server (Cisco ISE / FreeRADIUS for 802.1X RBAC).



## Simulation Implementation (Cisco Packet Tracer)

To validate the architecture, a functional **Proof of Concept (PoC)** was built and tested in Cisco Packet Tracer with **21 Lightweight APs** (7 APs per floor) connected across 3 floor switches and centrally managed by a Cisco 3504 WLC.



### Key Configurations Implemented:

1. **VLAN Segmentation:**

   * `VLAN 10` — **Students** (`192.168.10.0/24`)
   * `VLAN 20` — **Staff / Management** (`192.168.20.0/24`) — *Native VLAN on Trunks*
   * `VLAN 30` — **Guests** (`192.168.30.0/24`)
2. **Core Switch \& DHCP Services:**

   * Configured DHCP pools for all three subnets on the Ground Floor Multilayer Switch with static **excluded addresses** to prevent IP conflicts with gateways and the WLC management interface (`192.168.20.254`).
3. **Inter-VLAN Routing:**

   * Implemented **Router-on-a-Stick** using 802.1Q encapsulation sub-interfaces (`g0/0/0.10`, `g0/0/0.20`, `g0/0/0.30`).
4. **VTP Synchronization \& Trunking:**

   * Configured the Ground Floor Core Switch as **VTP Server** (`Domain: AKZ`) and the 1st \& 2nd floor switches as **VTP Clients**, dynamically propagating VLANs across all trunk links.
5. **Cisco 3504 WLC Setup:**

   * Configured management, student, and guest interfaces mapped to their respective VLANs.
   * Created dedicated WLAN profiles with **FlexConnect Local Switching \& Local Auth** enabled.
   * Verified end-to-end ICMP connectivity between wireless clients across all three floors.



## Design vs. Simulation Scope (Engineering Justification)

A deliberate engineering distinction was maintained between the **physical site survey** and the **Packet Tracer simulation**:

* **AP Scaling (60 Planned vs. 21 Simulated):** Adding the remaining 39 APs in Packet Tracer does not introduce new routing, switching, or wireless protocols—it is purely repetitive cabling. A **21-AP Proof of Concept** accurately validates the exact VTP, trunking, DHCP, and WLC architecture while keeping the simulation responsive within Packet Tracer's resource limits.
* **Security Protocols (WPA3/802.1X vs. WPA2-PSK):** While the full enterprise security design specifies **WPA3-Enterprise**, **802.1X/RADIUS**, and **PMF**, the simulation utilizes **WPA2-PSK (AES)** in accordance with Cisco Packet Tracer's built-in WLC capabilities.



## Visual Proof \& Diagrams

*(Upload your screenshots to the `images/` folder and update the filenames below)*

### Logical Wireless Network Design

!\[AKZ Wireless Network Diagram](images/network\_diagram.png)

### Packet Tracer Topology \& Connectivity Verification

!\[Packet Tracer Topology](images/packet\_tracer\_topology.png)

### Cisco 3504 WLC Configuration Interface

!\[WLC Management Interface](images/wlc\_interface.png)



## Repository Structure

```text
├── packet\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_tracer\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_files/
│   └── AKZ\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_College\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_WLC\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_Simulation.pkt   # Full Packet Tracer simulation file
├── images/
│   ├── network\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_diagram.png              # Architectural diagram (3 floors)
│   ├── packet\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_tracer\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_topology.png       # Completed PT topology + ICMP proof
│   └── wlc\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_interface.png                # Cisco 3504 WLC dashboard screenshot
├── docs/
│   └── WLC.docx                         # Full site survey report \\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\& tables
└── README.md                            # Project documentation
```



## Author

**Almoatasembeallah Ahmed Ramadan**  
Final-Year B.Eng. (Hons) Computer Engineering (Networking) Student  
Middle East College — Muscat, Oman *(Coventry University Partner Program)*

* **LinkedIn:** [Almoatasembeallah Ramadan](https://www.linkedin.com/in/almoatasem-beallah-ramadan-9a51a6343)
* **Credly Badges:** [Verified Certifications](https://www.credly.com/users/almoatasembeallah-ramadan)

