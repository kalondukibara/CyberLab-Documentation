# CyberLab Network Architecture

## Overview
The **CyberLab** is an enterprise-grade virtualized environment designed for penetration testing, infrastructure management, and security monitoring. The lab simulates a segmented corporate network to facilitate testing of defensive configurations and offensive security techniques.

## Network Topology
The lab operates within a `10.0.0.0/24` subnet managed by a dedicated VirtualBox Host-Only adapter to ensure isolation from the physical host while maintaining internal connectivity.

## Node Specifications

| Role | OS | IP Address | Primary Function |
| :--- | :--- | :--- | :--- |
| **Domain Controller** | Windows Server 2022 | `10.0.0.10` | AD DS, DNS, DHCP |
| **Penetration Platform** | Kali Linux | `192.168.10.40` | Security auditing & testing |
| **SIEM/Security Node** | Ubuntu 22.04 | `10.0.0.20` | Monitoring & log analysis |

## Connectivity Logic
*   **Gateway:** The Windows Server 2022 node acts as the primary resolver for the internal domain.
*   **Segmentation:** All nodes are configured with static IP assignments in the `netplan` (Linux) or Network Adapter settings (Windows).
*   **Testing:** Connectivity is verified across the stack using ICMP (ping) tests and service-specific port checks (e.g., LDAP on 389, SSH on 22).

## Security Configuration
*   **Firewall:** All nodes are configured with host-based firewalls; traffic is permitted only between required nodes to simulate a production-hardened environment.
*   **Isolation:** The lab is strictly confined to a virtualized environment to prevent unintended interaction with the external WAN.
