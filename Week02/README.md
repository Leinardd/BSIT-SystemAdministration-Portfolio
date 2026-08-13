# ITEP 414 – System Administration and Maintenance

## Week 2 Portfolio Project
### Enterprise Infrastructure Planning for a Startup Company

**Prepared by:** [Leinard Kurt V. Esguerra]  
**Program:** Bachelor of Science in Information Technology  
**Course:** ITEP 414 – System Administration and Maintenance

---

## Project Overview

This project presents an IT infrastructure plan for **ABC Startup Solutions**, a fictional software development company with 20 employees.

The project covers the company's hardware, software, network infrastructure, system administration roles, security, backup strategy, and future expansion requirements.

---

##  Learning Objectives

Through this project, I learned how to:

- Analyze the IT requirements of a small business
- Identify appropriate hardware and software
- Prepare professional IT inventories
- Design an enterprise network topology
- Document an IT infrastructure using Markdown
- Recommend appropriate security and backup strategies

---

## Company Scenario

**ABC Startup Solutions** is a fictional software development company located in Santa Cruz, Laguna, Philippines.

The company has one office floor and 20 employees distributed among four departments.

| Department | Employees |
|---|---:|
| Information Technology | 5 |
| Human Resources | 4 |
| Finance | 5 |
| Sales | 6 |
| **Total** | **20** |

### Company Mission

To provide reliable and innovative software solutions that help businesses improve their operations through technology.

### Company Vision

To become a trusted software solutions provider recognized for innovation, quality, and excellent customer service.

---

# Hardware Inventory Summary

The proposed infrastructure includes the following equipment:

| Hardware | Quantity | Purpose |
|---|---:|---|
| Desktop Computers | 20 | Primary workstation for employees |
| Laptops | 5 | Mobile work and IT administration |
| Server | 1 | Centralized services and file storage |
| Router | 1 | Internet and network routing |
| Managed Switch | 1 | Connects wired network devices |
| Printer | 2 | Printing business documents |
| UPS | 3 | Power protection for critical equipment |
| Wireless Access Point | 3 | Provides wireless connectivity |
| NAS Storage | 1 | Centralized storage and backup |
| External Backup Drive | 2 | Offline backup |
| Monitors | 20 | Employee displays |

---

# Software Inventory Summary

| Software | Version | License | Purpose |
|---|---|---|---|
| Windows 11 Pro | Current | Commercial | Employee operating system |
| Ubuntu Server | LTS | Open Source | Server operating system |
| Microsoft 365 | Current | Subscription | Office productivity |
| Visual Studio Code | Current | Free | Software development |
| Git | Current | Open Source | Version control |
| GitHub Desktop | Current | Free | Git repository management |
| VirtualBox | Current | Free/Open Source | Virtual machines |
| Google Chrome | Current | Free | Web browsing |
| Microsoft Defender | Current | Included | Endpoint security |
| AnyDesk | Current | Commercial | Remote support |
| 7-Zip | Current | Open Source | File compression |

---

#  Enterprise Network Inventory

| Equipment | Quantity | Purpose |
|---|---:|---|
| ISP Modem/ONT | 1 | Provides internet connection |
| Router | 1 | Routes network traffic |
| Firewall | 1 | Protects the internal network |
| Managed Switch | 1 | Connects wired devices |
| Wireless Access Point | 3 | Provides Wi-Fi |
| Patch Panel | 1 | Organizes network connections |
| CAT6 Cables | 30+ | Wired network connections |
| RJ45 Connectors | 50 | Network cable termination |

---

# Enterprise Network Diagram

The network design connects the internet, ISP modem, router, firewall, managed switch, server, NAS, printers, wireless access points, and company departments.

![ABC Startup Solutions Network Topology](diagrams/ABC-Network-Topology.png)

**Network Diagram:** ABC Startup Solutions Enterprise Network Topology

[View Network Diagram PDF](diagrams/ACT2-414_Week2.pdf)

---

# 🧑‍💻 System Administration Roles

## Helpdesk Technician

### Responsibilities
- Troubleshoot employee computer problems
- Install and configure software
- Manage user support requests
- Document technical issues

### Skills
- Troubleshooting
- Customer service
- Windows administration
- Basic networking

### Common Tools
- AnyDesk
- Microsoft Defender
- Windows tools
- Ticketing systems

### Certifications
- CompTIA A+
- ITIL Foundation

---

## Network Administrator

### Responsibilities
- Configure and maintain network devices
- Monitor network performance
- Manage IP addresses and VLANs
- Troubleshoot connectivity problems

### Skills
- TCP/IP
- Routing and switching
- Network security
- Network troubleshooting

### Common Tools
- Cisco IOS
- Wireshark
- Ping
- Traceroute

### Certifications
- CompTIA Network+
- Cisco CCNA

---

## Linux System Administrator

### Responsibilities
- Maintain Linux servers
- Manage users and permissions
- Install and update software
- Monitor server performance

### Skills
- Linux command line
- Bash scripting
- File permissions
- Server security

### Common Tools
- Ubuntu Server
- SSH
- Bash
- systemctl

### Certifications
- Linux+
- LPIC-1

---

## Cloud Administrator

### Responsibilities
- Manage cloud resources
- Monitor cloud services
- Configure cloud security
- Manage backups and virtual machines

### Skills
- Cloud computing
- Networking
- Security
- Virtualization

### Common Tools
- Microsoft Azure
- Amazon Web Services
- Google Cloud

### Certifications
- Microsoft Azure Administrator
- AWS Certified Cloud Practitioner

### Collaboration

These four professionals work together to maintain reliable IT operations. Helpdesk technicians support employees and handle technical issues, while network administrators maintain connectivity and network security. Linux system administrators manage servers and backend services, while cloud administrators manage cloud resources and services. Working together allows the organization to provide secure, reliable, and efficient IT services.

---

#  Infrastructure Recommendations

## Internet Provider

A reliable business-grade fiber internet connection is recommended. The company should choose a provider that offers sufficient bandwidth, good uptime, and technical support.

## Server Specifications

A suitable starting server should have:

- Intel Xeon or equivalent processor
- 32 GB RAM
- 2 TB or more storage
- RAID-supported storage
- Gigabit Ethernet
- Ubuntu Server LTS

The server should be capable of supporting file sharing, internal services, backups, and future applications.

## Backup Strategy

A **3-2-1 backup strategy** is recommended:

- 3 copies of important data
- 2 different storage media
- 1 copy stored off-site

The NAS and external backup drives can be used together with a cloud or off-site backup.

## Security Recommendations

The company should implement:

- Firewall protection
- VLAN network segmentation
- Regular security updates
- Multi-factor authentication
- Regular backups
- Restricted access to sensitive files
- Secure Wi-Fi passwords
- Regular security monitoring

## Antivirus

Microsoft Defender should be enabled and kept updated on Windows computers. Security updates and malware scans should be performed regularly.

## Password Policy

Employees should use strong and unique passwords. Passwords should not be shared, and multi-factor authentication should be enabled for important accounts.

## Expansion Plan

The infrastructure should allow the company to add more employees and devices in the future. Additional switches, access points, storage, server resources, and internet bandwidth can be added as the company grows.

---

# Challenges Encountered

The most challenging part of this project was designing the network topology because I had to determine how the router, firewall, switch, server, access points, and departments should be connected.

Another challenge was selecting appropriate hardware and software while considering both current requirements and future expansion.

---

#  Personal Reflection

This project taught me that proper planning is important in system administration. I learned how to identify hardware, software, networking, security, and backup requirements.

The most challenging task was designing the network topology because I had to determine how the different devices and departments should be connected.

Planning before deployment helps prevent mistakes, unnecessary expenses, and security problems. It also ensures that the infrastructure can support the company's current needs and future growth.

This project improved my skills in infrastructure planning, networking, documentation, and security. It also helped me understand how a System Administrator must consider the needs of the entire organization.

---

#  Technologies Used

- Windows 11 Pro
- Ubuntu Server
- Microsoft 365
- Visual Studio Code
- Git
- GitHub
- VirtualBox
- CAT6 Ethernet
- TCP/IP
- Wi-Fi
- Draw.io / diagrams.net
- Markdown

---

#  Project Structure

```text
Week02/
├── README.md
├── diagrams/
│   ├── ABC-Network-Topology.drawio
│   ├── ABC-Network-Topology.png
│   └── ABC-Network-Topology.pdf
├── images/
└── references/
