# Lab: Al-Rawabi Hotel Network

**Source:** SATECH Capstone Project - Al-Rawabi Hotel Network Document

**Goal:** Design, implement, and secure a multi-floor enterprise network for a hotel, featuring VLAN segmentation, inter-VLAN routing, WAN connectivity, centralized DHCP, and strict access control lists (ACLs).

**What I configured:**
This project involved building a complete three-floor network topology from scratch based on a provided addressing and requirements table:

- **VLANs and Layer 2 Switching:** Configured VLANs across the three floor switches to segment departments (VLAN 10 Reception, VLAN 20 Store, VLAN 30 Finance, VLAN 40 HR, VLAN 50 Marketing, VLAN 60 IT, VLAN 70 Server Room). Configured 802.1Q trunk links (Giga Ethernet 0/1) between the switches and the floor routers.
- **Inter-VLAN Routing:** Configured Router-on-a-Stick (ROAS) using subinterfaces on each floor router (e.g., `G0/1.10`, `G0/1.20`) to act as the default gateways for the respective VLANs, using the provided 192.168.1.x/27 subnets.
- **WAN Connectivity:** Configured Serial DCE connections between the three routers (First Floor, Second Floor, Third Floor) using the 10.10.10.x/30 subnets. Configured routing (OSPF/Static) to allow full end-to-end connectivity across the hotel network.
- **DHCP Services:** Configured a dedicated DHCP server in the Server Room (VLAN 70) to dynamically assign IPs to PCs, printers, laptops, and smartphones. Per best practices and project requirements, I excluded the Wireless Routers and the Test-PC from DHCP so they could be assigned static IP addresses.
- **Security (Device Hardening):** Configured all routers and switches with an encrypted enable secret (`cisco`). Restricted VTY lines to SSH only and created a local user account `Test-PC` with the password `project`.
- **Security (ACLs):** Created an extended ACL to enforce the strict rule: "Access denied to Finance Department except for IT Department and DHCP Server." Applied the ACL as close to the source as possible (inbound on the Finance VLAN 30 interface). Created a standard ACL applied to the VTY lines to ensure that *only* the Test-PC (192.168.1.165) can SSH into the routers remotely.

**How I verified it:**
- **VLAN & Routing:** Used `show vlan brief` to confirm ports were assigned to the correct departments, and `show ip route` to verify that routers had learned paths to all LAN and WAN subnets.
- **DHCP:** Checked `show ip dhcp binding` to confirm that end devices (like Finance PCs and Marketing printers) successfully received dynamic IPs, and used `ipconfig` on the end devices to verify they had the correct default gateways.
- **ACL (Finance Restriction):** Attempted to ping from a Finance PC to a Marketing PC (failed as expected). Then pinged from a Finance PC to an IT PC and the DHCP server (succeeded as expected).
- **SSH Restriction:** Opened the command prompt on the Test-PC and successfully connected using `ssh -l Test-PC <router_ip>`. Then attempted the same SSH command from a Reception PC, which was rejected due to the access-class ACL on the VTY lines.
- **Static vs Dynamic:** Confirmed via `ipconfig` that the Test-PC and Wireless Routers retained their static IPs while other devices received leases from the DHCP server.

**What I learned / a problem I fixed:**
The main challenge in this project was the precise placement and logic of the extended ACL for the Finance Department. Because the requirement was to block Finance from everything *except* IT and the DHCP server, I had to carefully order the ACL entries (permit IT, permit DHCP, deny any) and apply it inbound on the Finance subinterface (`G0/1.30`). I also learned the importance of combining a local user database with a standard ACL on the VTY lines to achieve the specific "Test-PC only" SSH requirement, which is a very realistic corporate security scenario. Finally, knowing when to use DHCP versus static addressing (for wireless routers and admin workstations) was a good lesson in practical network design.
