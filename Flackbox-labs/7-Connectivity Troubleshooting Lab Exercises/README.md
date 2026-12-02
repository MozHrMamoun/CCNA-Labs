# Lab: Connectivity Troubleshooting

**Source:** Flackbox CCNA course, Lab 18 — Connectivity Troubleshooting (https://www.flackbox.com/)

**Goal:** Use ping and traceroute to locate a routing fault between PC1 and PC3, fix it, and confirm connectivity is restored.

**What I configured:**
This lab starts from a broken state, so the work was diagnosis and a single fix rather than building. I began with `ping 10.1.2.10` from PC1, which failed with a mix of request timeouts and `Reply from 10.1.0.1: Destination host unreachable`, meaning R3 was the last device that could be reached and it had no path onward to PC3's subnet. Rather than checking every router hop by hop I ran `tracert 10.1.2.10` from PC1, which showed the path getting as far as 10.0.1.1 (R1), then 10.0.0.2 (R2), then 10.1.0.1 (R3), where it stopped repeating the same address and then timed out — so R3 was the last device with a working onward path and the fault was at or beyond R3. I then checked `show ip route` on R3 and confirmed the network 10.1.2.0/24 was missing from the routing table entirely. The same output also showed that this lab uses static routing rather than a dynamic protocol, since every remote network on R3 appeared as an `S` entry via 10.1.0.2, so the fix had to be a static route. R3 did have a static route to 10.1.3.0/24 via 10.1.1.1 (R4), which told me R4 was reachable over FastEthernet0/0, so I added the missing route pointing at R4 as the next hop: `ip route 10.1.2.0 255.255.255.0 10.1.1.1` on R3.

**How I verified it:**
- `ping 10.1.2.10` from PC1 before the fix returned 100 percent loss with `Destination host unreachable` from 10.1.0.1, confirming the failure.
- `tracert 10.1.2.10` from PC1 reached 10.0.1.1, 10.0.0.2 and 10.1.0.1 before stalling, which isolated the problem to R3 and beyond rather than to PC1, R1 or R2.
- `show ip route` on R3 confirmed 10.1.2.0/24 was absent while 10.0.0.0/24, 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24 and 10.1.3.0/24 were all present as static routes, so a single missing route was the cause.
- After adding the static route, `ping 10.1.2.10` from PC1 returned replies from 10.1.2.10 with TTL 124, confirming the path was restored end to end.
- I re-ran the ping after the first two packets were lost, because the initial timeouts were the route being installed and ARP being resolved rather than a remaining fault.

**What I learned / a problem I fixed:**
The traceroute did most of the work here: a ping only told me the destination was unreachable, but seeing the trace reach R3 and stop told me exactly which router to log into, which saved checking R1 and R2 at all. The other lesson was to read the routing table rather than assume the protocol — seeing only `S` entries on R3 told me immediately that the fix was a static route and not an OSPF or RIP neighbour problem, so I did not waste time on adjacency troubleshooting. I also learned not to panic at partial loss on the first test after a change, since the first packets can be lost while the route installs and ARP resolves; re-running the test confirmed the fix.

**Credit:** Lab scenario and instructions belong to the Flackbox CCNA course by Neil Anderson. The original lab guide and answer key are paid course content and are not reproduced here; this README records only what I diagnosed and fixed myself.