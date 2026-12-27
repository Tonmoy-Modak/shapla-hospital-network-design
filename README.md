# shapla-hospital-network-design
Multi-building hospital network simulation in Cisco Packet Tracer using VLSM, Static Routing, AD 200 Failover, and Application Layer services (DNS, HTTP, Email).
# Shapla Hospital: Enterprise Network Design & Simulation

An intermediate-level enterprise network simulation built in **Cisco Packet Tracer** for **Shapla Hospital** (Course: **SE 226 – Data Communication and Computer Networking Lab**, Daffodil International University).

The network connects four hospital buildings using **VLSM subnetting**, **Static Routing**, **Floating Static Routing (AD 200)** for link redundancy/failover, and core **Application Layer services** (DNS, HTTP, Email, and Network Printing).

---

## Network Architecture & Hardware

* **Base Network Block:** `172.20.40.0/21` (2,048 total IP addresses)
* **Subnets Created:** 10 (4 Building LANs + 5 Primary Serial Links + 1 Backup Serial Link)
* **Routers:** 4 × Cisco 2911 (`MAIN`, `OPD`, `DIAG`, `BLD`) with `HWIC-2T` serial modules
* **Switches:** 4 × Cisco 2960 (Layer 2)
* **End Devices:** 8 PCs (2 per building), 3 Servers (`MAIN-DNS`, `DIAG-Mail`, `BLD-Web`), 1 Printer (`OPD-Printer`)
* **WAN Link Redundancy:** Dedicated backup serial link between `OPD` and `BLD` using a **Floating Static Route (Administrative Distance = 200)**

---

## VLSM Subnet Allocation Table

| Subnet / Link | Hosts Needed | Network Address | Subnet Mask (CIDR) | First Usable | Last Usable | Broadcast |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MAIN LAN** | 600 | `172.20.40.0` | `255.255.252.0` (`/22`) | `172.20.40.1` | `172.20.43.254` | `172.20.43.255` |
| **OPD LAN** | 300 | `172.20.44.0` | `255.255.254.0` (`/23`) | `172.20.44.1` | `172.20.45.254` | `172.20.45.255` |
| **DIAG LAN** | 120 | `172.20.46.0` | `255.255.255.128` (`/25`) | `172.20.46.1` | `172.20.46.126` | `172.20.46.127` |
| **BLD LAN** | 60 | `172.20.46.128` | `255.255.255.128` (`/25`) | `172.20.46.129` | `172.20.46.254` | `172.20.46.255` |
| **MAIN – OPD** | 2 | `172.20.47.0` | `255.255.255.252` (`/30`) | `172.20.47.1` | `172.20.47.2` | `172.20.47.3` |
| **MAIN – BLD** | 2 | `172.20.47.4` | `255.255.255.252` (`/30`) | `172.20.47.5` | `172.20.47.6` | `172.20.47.7` |
| **OPD – DIAG** | 2 | `172.20.47.8` | `255.255.255.252` (`/30`) | `172.20.47.9` | `172.20.47.10` | `172.20.47.11` |
| **BLD – DIAG** | 2 | `172.20.47.12` | `255.255.255.252` (`/30`) | `172.20.47.13` | `172.20.47.14` | `172.20.47.15` |
| **OPD – BLD (Primary)** | 2 | `172.20.47.16` | `255.255.255.252` (`/30`) | `172.20.47.17` | `172.20.47.18` | `172.20.47.19` |
| **OPD – BLD (Backup)** | 2 | `172.20.47.20` | `255.255.255.252` (`/30`) | `172.20.47.21` | `172.20.47.22` | `172.20.47.23` |

---

## Application Layer Services

| Device | IP Address | Service / Role | Details |
| :--- | :--- | :--- | :--- |
| **MAIN-DNS** | `172.20.40.2` | DNS Server | A Records for `www.shaplahospital.com` and `mail.shaplahospital.com` |
| **OPD-Printer** | `172.20.44.2` | Network Printer | Accessible within the OPD LAN |
| **DIAG-Mail** | `172.20.46.2` | Mail Server (SMTP/POP3) | Domain: `shaplahospital.com` (8 user accounts: `main1`–`bld2`) |
| **BLD-Web** | `172.20.46.130` | Web Server (HTTP) | Hosts `shapla.html` portal |

---

## Failover & Recovery Verification (Task 4)

To ensure high availability between **OPD** and **BLD**, a **Floating Static Route (AD 200)** was configured on both routers:

* **OPD:** `ip route 172.20.46.128 255.255.255.128 172.20.47.22 200`
* **BLD:** `ip route 172.20.44.0 255.255.254.0 172.20.47.21 200`

Verified from `OPD-PC1` using `tracert 172.20.46.130`:
* **Failover (Primary `Serial0/1/0` shut down):** Traffic automatically shifted to the backup next-hop **`172.20.47.22`**.
* **Recovery (Primary `Serial0/1/0` restored with `no shutdown`):** Traffic automatically returned to the primary next-hop **`172.20.47.18`**.

---

## Repository Structure

```text
shapla-hospital-network-design/
├── topology/
│   └── shapla-hospital-network.pkt         # Cisco Packet Tracer simulation file
├── docs/
│   ├── Group4 Project Report.pdf           # Complete Lab Report & Test Outputs
│   └── Shapla Hospital_ Network Lab Project.docx
└── README.md
