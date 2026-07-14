# CyberLabNet Security Environment

## Overview
This repository documents the setup, configuration and routing of a custom 4-node cybersecurity lab designed for SIEM monitoring and penetration testing.

## Infrastructure
The lab is completely isolated using VirtualBox internal networking ('CyberLabNet') and consistes of the following nodes:
**Windows Server 2022:** Active Directory Domain Controller
**Ubuntu:** SIEM (Watchtower)
**Kali Linux:** Attack simulation node
**Metasploitable:** Insecure target dummy

##Routing Configuration
To ensure a predictable and stable environment for log ingestion and targeting, **static routing** is employed across all interfaces. 
