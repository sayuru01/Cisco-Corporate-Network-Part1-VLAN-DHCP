# 🏢 Multi-VLAN Corporate Network Design & Implementation (Part 1)

A complete end-to-end CCNA enterprise networking lab simulating a segmented corporate network infrastructure in **Cisco Packet Tracer**. In **Part 1** of this project, core business departments (**HR, Finance, IT, and Sales**) are isolated into separate VLANs with automated DHCP IP addressing, 802.1Q trunking, and Inter-VLAN routing via Router-on-a-Stick.

---

## 📌 Network Topology

![Network Topology](topology.png)

### Devices Used
* **1x Cisco 2911 ISR Router** (Edge Router / Inter-VLAN Routing & DHCP Server)
* **1x Cisco 2960-24TT Switch** (Core/Distribution Switch)
* **4x Cisco 2960-24TT Switches** (Departmental Access Switches)
* **8x End Devices (PCs)** (2 hosts per department)
* **1x Cloud-PT** (WAN Edge Simulation)

---

## 🌐 IP Addressing & VLAN Allocation Table

| VLAN ID | Department | Network / Interface | Subnet Mask | Default Gateway | DHCP Pool Name | Excluded IPs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | HR | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | `hr_pool` | `.1 - .10` |
| **VLAN 20** | Finance | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | `finance_pool` | `.1 - .10` |
| **VLAN 30** | IT | `192.168.30.0/24` | `255.255.255.0` | `192.168.30.1` | `it_pool` | `.1 - .10` |
| **VLAN 40** | Sales | `192.168.40.0/24` | `255.255.255.0` | `192.168.40.1` | `sales_pool` | `.1 - .10` |
| **WAN Link** | ISP / Cloud (`Gi0/1`) | `200.10.10.1/30` | `255.255.255.252` | N/A | N/A | Static |

---

## ⚙️ Key Configurations Implemented
* **VLAN Segmentation & Trunking:** Segregated HR (`10`), Finance (`20`), IT (`30`), and Sales (`40`) across access and distribution switches with 802.1Q trunking to the Edge Router (`Fa0/1` <-> `Gi0/0`).
* **Router-on-a-Stick (Inter-VLAN Routing):** Configured 802.1Q sub-interfaces (`Gi0/0.10`, `.20`, `.30`, `.40`) on the Cisco 2911 router to enable cross-departmental communication.
* **Centralized DHCP Server:** Configured dedicated DHCP pools (`hr_pool`, `finance_pool`, `it_pool`, `sales_pool`) with DNS (`8.8.8.8`) and excluded static IP ranges (`.1 - .10`).

---

## 📂 Repository Contents
* `router-config.txt` — Running configuration (`show running-config`) for the Cisco 2911 Edge Router.
* `core-switch-config.txt` — Running configuration (`show running-config`) for the Core Switch.
* `topology.png` — Network topology diagram.

---

## ✅ Verification & Testing
* **VLAN & Trunk Verification:** Verified VLAN assignments and active trunk links using `show vlan brief` and `show interfaces trunk`.
* **DHCP Leasing:** Confirmed dynamic IP assignment on all end hosts (`PC0`–`PC7`) and validated active leases on the router via `show ip dhcp binding`.
* **End-to-End Connectivity:** Executed successful ICMP `ping` tests across all departmental subnets confirming functional Inter-VLAN routing.
