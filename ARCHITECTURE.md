## Overview

The lab is configured on a private, host-only network to ensure isolation from the host machine while maintaining inter-node connectivity.

## Network Topology
The lab operates within a `10.0.0.0/24` subnet managed by a dedicated VirtualBox Host-Only adapter to ensure isolation from the physical host while maintaining internal connectivity.

## Node Specifications

| Role | OS | IP Address | Primary Function |
| :--- | :--- | :--- | :--- |
| **Domain Controller** | Windows Server 2022 | `10.0.0.10` | AD DS, DNS, DHCP |
| **SIEM/Security Node** | Ubuntu 22.04 | `10.0.0.20` | Monitoring & log analysis |
| **Vulnerable Target** | Metasploitable | `10.0.0.30` | Lab exploitation target |
| **Penetration Platform** | Kali Linux | `10.0.0.40` | Security auditing & testing |


## Connectivity Logic
*   **Gateway:** The Windows Server 2022 node acts as the primary resolver for the internal domain.
*   **Segmentation:** All nodes are configured with static IP assignments in the `netplan` (Linux) or Network Adapter settings (Windows).
*   **Testing:** Connectivity is verified across the stack using ICMP (ping) tests and service-specific port checks (e.g., HTTP on 80, SSH on 22).

## Security Configuration
*   **Firewall:** All nodes are configured with host-based firewalls; traffic is permitted only between required nodes to simulate a production-hardened environment.
*   **Isolation:** The lab is strictly confined to a virtualized environment to prevent unintended interaction with the external WAN.

## Network Topology
```mermaid
graph TD
    subgraph "Internal Lab Network (10.0.0.0/24)"
        DC[Domain Controller<br/>10.0.0.10] --- Switch((Virtual Switch))
        SIEM[SIEM/Security Node<br/>10.0.0.20] --- Switch
        Target[Metasploitable<br/>10.0.0.30] --- Switch
        Kali[Kali Linux<br/>10.0.0.40] --- Switch
    end
