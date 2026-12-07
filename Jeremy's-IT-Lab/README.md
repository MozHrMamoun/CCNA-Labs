# Lab: Final Lab - Jeremy's IT Lab

**Source:** Jeremy's IT Lab CCNA course - Final Lab (https://www.jeremysitlab.com/)

**Goal:** Build, secure, and troubleshoot a complete multi-site enterprise network from scratch, incorporating Layer 2 switching, Layer 3 routing, redundancy, network services, wireless integration, and security features.

**What I configured:**
This lab was a comprehensive build across two offices (Office A and Office B), encompassing the following:

- **Initial Setup:** Configured hostnames, enable secrets (`jeremysitlab`), and created local user accounts using the username **`cisco`** with the secret **`ccna`**. Secured console lines with login, 30-minute exec-timeouts, and synchronous logging.
- **Layer 2 (VLANs, EtherChannel, and WLC):** Configured L2 EtherChannels using PAgP (Office A) and LACP (Office B). Disabled DTP and set native VLAN to 1000 on all trunks. Configured VTPv2 (domain `JeremysITLab`) with distribution switches as servers and access switches as clients to propagate VLANs 10, 20, 30, 40, and 99. Configured the connection between access switch ASW-A1 and the Wireless LAN Controller (WLC1) to support the Wi-Fi and Management VLANs, making the Management VLAN untagged and explicitly disabling DTP. Shut down all unused ports and secured active access ports.
- **Layer 3 (Routing, EtherChannel, HSRP):** Enabled IPv4 routing on core/distribution switches. Built an L3 EtherChannel using PAgP between the core switches. Configured HSRPv2 groups for VLANs 10, 20, 40, and 99 across both offices, manipulating priorities and enabling preemption to align the Active/Standby roles with the network design.
- **Spanning Tree (RSTP):** Configured Rapid PVST+ across all switches. Aligned the Spanning Tree Root Bridge for each VLAN with the HSRP Active router by manually configuring priorities. Enabled PortFast and BPDU Guard on all end-host ports (including WLC1).
- **OSPF and Static Routing:** Configured OSPFv2 (Process ID 1, Area 0) with manual Router IDs matching loopbacks. Used exact network statements, set loopback and management SVIs as passive, and configured point-to-point network types to bypass DR/BDR elections on physical links. Configured recursive static default routes on R1, including a floating static route, and originated the default route into OSPF.
- **Wireless (WLC1):** Established the wireless connection by accessing the WLC1 web GUI from a PC. Created a dynamic interface for the Wi-Fi WLAN (VLAN 40, IP 10.6.0.4, Gateway 10.6.0.1, DHCP server 10.0.0.76). Created and enabled the WLAN profile (SSID `Wi-Fi`, WPA2/AES with PSK `cisco123`). 
- **Network Services:** 
  - **DHCP:** Configured pools on R1 (including setting the WLC1 IP as `10.0.0.7` in the management pools) with excluded addresses, and set up `ip helper-address` on distribution switches for relay.
  - **DNS, NTP, Syslog:** Configured DNS A-records on SRV1, set R1 as an NTP Stratum 5 server, and configured Syslog to send all severity levels to SRV1.
  - **SNMP & FTP:** Configured a read-only SNMP string and used FTP to download a new IOS image to R1.
  - **SSH:** Enabled SSHv2 with the largest RSA modulus and restricted VTY access using a standard ACL.
  - **NAT:** Configured static NAT for SRV1 and pool-based PAT (using a standard ACL to define inside networks) for Internet access.
- **Security (ACLs and Layer 2):** Created a named extended ACL to restrict traffic between Office A and B subnets. Configured Port Security with sticky MACs and restrict violation mode. Implemented DHCP Snooping and Dynamic ARP Inspection (DAI), explicitly defining trusted ports and setting a higher DHCP rate limit (100 pps) on ASW-A1's connection to the WLC.
- **IPv6:** Enabled IPv6 routing. Configured static addresses, EUI-64 addresses, and manual interface IDs on R1 and the Core switches. Configured a recursive default route and a fully-specified floating static route.

**How I verified it:**
- **EtherChannel & WLC:** Used `show etherchannel summary` to confirm `SU` (Layer 2) and `RU` (Layer 3) flags. Verified the WLC1 connection via `show interfaces switchport` to ensure DTP was disabled and the management VLAN was untagged.
- **HSRP:** Used `show standby brief` to confirm the active and standby routers matched the STP root bridge design.
- **OSPF:** Checked `show ip ospf neighbor` to ensure full adjacencies formed, and `show ip route` to confirm the default route was propagated.
- **Wireless Connectivity:** Verified the wireless connection setup by opening a web browser on a PC, navigating to `https://10.0.0.7`, and logging into the WLC1 GUI using `admin` / `adminPW12`. Confirmed via the GUI dashboard that both Lightweight Access Points (LWAPs) successfully associated with the controller and that the SSID was actively broadcasting to ensure the wireless network was operational. *(Note: Due to a Packet Tracer limitation, wireless clients cannot lease an IP from the Wi-Fi DHCP pool, but the wireless association itself was verified as working).*
- **DHCP & NAT:** Tested end-to-end connectivity by pinging `jeremysitlab.com` from hosts and verifying translations via `show ip nat translations`.
- **Security:** Verified Port Security and DHCP Snooping status with `show port-security interface` and `show ip dhcp snooping binding`. Tested the extended ACL using pings between Office A and Office B to confirm ICMP was permitted but other traffic was blocked.
- **IPv6:** Confirmed routing tables with `show ipv6 route` and tested end-to-end IPv6 reachability.

**What I learned / a problem I fixed:**
The biggest troubleshooting challenge in this lab was dealing with Packet Tracer's limitations regarding OSPF default route failover. The lab required testing Internet link failover by shutting down R1's primary interface. In real Cisco IOS, you can configure `default-information originate always` to ensure the default route is advertised regardless of the static route's state. Because Packet Tracer doesn't support the `always` keyword, the OSPF default route dropped out of the routing table entirely when I shut down the interface. I had to manually remove and re-apply the `default-information originate` command to simulate the failover behavior, which taught me a lot about how OSPF injects external routes and how real-world gear differs from simulators.

**Credit:** Lab scenario and instructions belong to Jeremy's IT Lab (Jeremy McDowell). The original lab guide is free course content and is not reproduced here; this README records only what I configured and verified myself.