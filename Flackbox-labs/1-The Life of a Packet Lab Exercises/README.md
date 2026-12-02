# Lab: The Life of a Packet

**Source:** Flackbox CCNA course, Lab 12 — The Life of a Packet (https://www.flackbox.com/)

**Goal:** Trace how a packet travels through the network by configuring Cisco routers as DNS clients and examining the ARP cache.

**What I configured:**
Configured R1, R2 and R3 as DNS clients pointing to the server at 10.10.10.10 using `ip domain-lookup` and `ip name-server 10.10.10.10`. No domain name or domain list was needed because the DNS server resolves the short hostnames `R1`, `R2` and `R3`. Routers cannot act as DNS servers in Packet Tracer, so the server device at 10.10.10.10 does the resolving. Static routes between R1 and R3 were already present in the startup configuration.

**How I verified it:**
- `show run | include name-server` on R1, R2 and R3 confirms `ip name-server 10.10.10.10` is configured on all three.
- From R1: `ping R2` and `ping R3`, both resolving through DNS and receiving replies from 10.10.10.2 and 10.10.20.1.
- From R3: `ping R1` and `ping R2`, both resolving through DNS and receiving replies from 10.10.10.1 and 10.10.10.2.
- `show ip arp` on R1 shows an entry for R2 (10.10.10.2) but not for R3.
- `show ip arp` on R2 shows entries for both R1 and R3.
- `show ip arp` on R3 shows an entry for R2 (10.10.20.2) but not for R1.

On the lab question of whether R3 should appear in R1's ARP cache, the answer is no. R1 only resolves the MAC address of the next hop, which is R2, because R1 reaches R3 through R2. The IP header carries R3's address end to end, but the Layer 2 header is rewritten at every hop, so R1 never needs R3's MAC address. R3's cache mirrors this by holding R2 but not R1.

**What I learned / a problem I fixed:**
The first `ping R3` from R1 timed out while the DNS server resolved the name, and re-running it worked, which reminded me that a single dropped ping is not automatically a routing fault. I had also assumed R1's ARP cache would list every device it could reach, but seeing only the next hop made the difference between the routing table (end to end) and the ARP cache (per hop) concrete.

**Credit:** Lab scenario and instructions belong to the Flackbox CCNA course by Neil Anderson. The original lab guide is paid course content and is not reproduced here; this README records only what I configured and verified myself.