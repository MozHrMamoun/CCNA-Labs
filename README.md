# CCNA & Networking Portfolio

Welcome to my networking portfolio. This repository contains a collection of hands-on labs and capstone projects that I have built, configured, and troubleshot using Cisco Packet Tracer. 

These projects represent my practical preparation for the Cisco Certified Network Associate (CCNA) exam and demonstrate my understanding of routing, switching, network security, and enterprise network design.

**Note on Originality:** These are educational labs and projects based on course materials and provided topologies, not original proprietary designs. I have credited the sources below. Every `.pkt` file, device configuration, and troubleshooting note in this repository is my own work.

---

## 📂 Repository Structure

The repository is divided into three main project folders:

CCNA-Labs/
├── README.md                     (This file)
├── flackbox-labs/                (Core CCNA topic labs)
├── jeremys-it-lab-final/         (Comprehensive multi-site final lab)
└── al-rawabi-hotel-project/      (Enterprise hotel network capstone)

🚀 The Projects
1. Flackbox CCNA Labs (/flackbox-labs)
A series of targeted labs covering the core CCNA syllabus. Each lab folder contains my Packet Tracer file, device configurations, and a dedicated README explaining the concepts and troubleshooting steps.

Key Technologies Covered:

Layer 2: VLANs, Trunking, VTP, STP (PVST+ / Rapid PVST+), EtherChannel (LACP / PAgP).

Layer 3: Inter-VLAN routing (ROAS, SVIs), OSPF, EIGRP, HSRP, Static Routing.

Services: DHCP (Router & External Server), NAT/PAT, NTP, Syslog, SNMP, WLC Configuration.

Security: Port Security, Standard/Extended ACLs, SSH, DHCP Snooping, DAI.

IPv6: Dual-stack configuration, EUI-64, IPv6 routing.

Source: Flackbox CCNA Course

2. Jeremy's IT Lab Final Lab (/jeremys-it-lab-final)
A comprehensive, multi-site enterprise network build. This project required integrating nearly every CCNA topic into a single, cohesive topology with strict design requirements.

Highlights:

Multi-office topology with complex Layer 2 (EtherChannel, VTP) and Layer 3 (OSPF, HSRP) designs.

Full wireless integration using a Wireless LAN Controller (WLC) and Lightweight APs.

Advanced security implementation (Port Security, DHCP Snooping, DAI, extended ACLs).

Centralized network services (DHCP relay, NTP, Syslog, FTP IOS upgrades).

Source: Jeremy's IT Lab

3. Al-Rawabi Hotel Network Capstone (/al-rawabi-hotel-project)
A practical, business-oriented network design for a 3-floor hotel. This project focused heavily on department segmentation, strict access control, and WAN routing.

Highlights:

Departmental VLAN segmentation (Reception, Store, Finance, HR, Marketing, IT, Servers).

Router-on-a-Stick (ROAS) configuration for inter-VLAN routing across three floors.

Strict ACL implementation (e.g., Finance is isolated except for IT and DHCP).

Hardened device access via SSH with specific ACL restrictions on VTY lines.

Source: SATECH Capstone Project Scenario

🛠️ How to View These Labs
To open the topologies, you will need Cisco Packet Tracer (version 8.x or later is recommended).

Download and install Packet Tracer from Cisco NetAcad (requires a free Skills for All account).

Clone this repository or download the ZIP.

Navigate to the specific project folder and open the .pkt file.

🔒 Security & Passwords
To protect sensitive information and adhere to best practices, no real passwords or secrets are used in this repository.

Any passwords found in the configurations (e.g., cisco, class, jeremysitlab, adminPW12) are standard dummy lab values used solely for the purpose of the exercises.
