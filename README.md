# Firewall Security Configuration & Testing Project

![Cybersecurity](https://img.shields.io/badge/Focus-Network%20Security-red)
![pfSense](https://img.shields.io/badge/Firewall-pfSense-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📋 Project Overview
This project focuses on the implementation and validation of advanced security rules using the **pfSense** firewall in a virtualized network environment. The goal was to establish a secure multi-zone architecture (WAN, LAN, DMZ) and implement industry-standard security policies including remote access VPNs, strict access controls, and content filtering.

Additionally, the project explores offensive security through attack simulations from a **Kali Linux** machine, followed by the implementation of defensive mitigations like rate limiting and advanced logging.

---

## 🏗️ Minimum Required Architecture
The infrastructure was built using VMware Workstation, consisting of the following nodes:

| Machine | Role | Network/IP |
| :--- | :--- | :--- |
| **pfSense** | Unified Threat Management | LAN: `192.168.11.1`, DMZ: `192.168.12.1` |
| **Windows Server 2019** | Web + SSH Server | DMZ: `192.168.12.10` |
| **Windows 10 Admin** | Administrative Station | LAN: `192.168.11.11` |
| **Windows 10 Client** | End-User Station | LAN: `192.168.11.10` |
| **Kali Linux** | External Attacker | WAN |

---

## 🔒 Mandatory Security Rules

### 1. Remote VPN Access (OpenVPN)
*   **Objective**: Securely connect remote clients to internal resources.
*   **Configuration**:
    *   Implemented an **OpenVPN** server with **SSL/TLS + User Authentication**.
    *   Configured an internal Certificate Authority (CA) and server certificates.
    *   Tunnel Network: `10.8.0.0/24`.
*   **Validation**: Remote clients successfully obtained an IP and could ping/access the DMZ web server via the encrypted tunnel.

### 2. Administrative SSH Access Control
*   **Objective**: Restrict administrative access to the DMZ server.
*   **Configuration**:
    *   Created pfSense Aliases for `ADMIN_PC` and `DMZ_SERVER`.
    *   Implemented a **Top-Down Rule Order**:
        1.  **ALLOW** SSH (Port 22) from `ADMIN_PC` to `DMZ_SERVER`.
        2.  **BLOCK** SSH (Port 22) from `LAN net` to `DMZ_SERVER`.
*   **Validation**: SSH connection successful from the Admin PC, while others resulted in a "Connection Timed Out".

### 3. Content Filtering (Blocking Social Networks)
*   **Objective**: Restrict employee access to non-work-related platforms.
*   **Method**: **DNS Resolver Host Overrides**.
*   **Implemented Blocks**: Facebook, YouTube, TikTok, Instagram.
*   **Mechanism**: All requests for these domains are redirected to `0.0.0.0` at the DNS level.
*   **Validation**: `nslookup` confirmed `0.0.0.0` resolution; browsers displayed a "Site unreachable" error.

---

## ⚡ Bonus: Attack Simulation & Mitigation

### 🛡️ Offensive Scenarios (Kali Linux)
1.  **Reconnaissance (Nmap)**:
    *   Performed an external scan of the pfSense WAN IP.
    *   Identified exposed services: SSH (22), HTTP (80), HTTPS (443).
2.  **Brute-Force Attack (Hydra)**:
    *   Launched a password-guessing attack against the SSH service using the `rockyou.txt` wordlist.
    *   Generated significant security traces in the system logs.

### 🛡️ Defensive Mitigations
1.  **NAT Minimization**: Forwarded only strictly necessary ports to the DMZ.
2.  **WAN Logging & Blocking**: Configured a "Log & Block" policy for all unauthorized attempts on non-allowed ports.
3.  **SSH Rate Limiting**:
    *   Configured **Advanced Options** in the pfSense firewall rules.
    *   Limited the maximum number of new connections per source within a specific time window to thwart automated brute-force attempts.

---

## 🛠️ Tools & Technologies Used
*   **Virtualization**: VMware Workstation
*   **Firewall**: pfSense 2.x
*   **Operating Systems**: Windows Server 2019, Windows 10, Kali Linux
*   **Tools**: OpenVPN, Hydra, Nmap, DNS Resolver (Unbound), Snort (Conceptual)

---

## 🎓 Conclusion
This project demonstrates the practical application of the **Principle of Least Privilege** and **Defense in Depth**. By combining robust firewall rules, encrypted tunnels, and proactive rate-limiting, we successfully secured an enterprise-grade virtual infrastructure against internal and external threats.

---
*Created as part of the 4th Year Cybersecurity Engineering program @ Meriam Taher.*
