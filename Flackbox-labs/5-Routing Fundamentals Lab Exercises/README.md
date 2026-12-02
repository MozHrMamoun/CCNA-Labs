# Lab: Routing Fundamentals

**Source:** Flackbox CCNA course, Lab 16 — Routing Fundamentals (https://www.flackbox.com/)

**Goal:** Configure and verify connected, local, static, summary and default routes, and see how longest prefix match decides which route a router actually uses.

**What I configured:**

*Connected and local routes*
Set hostnames on R1–R4 and addresses on R1's four interfaces (F0/0 10.0.0.1/24, F0/1 10.0.1.1/24, F1/0 10.0.2.1/24, F1/1 10.0.3.1/24), each with `no shutdown`. Checked `show ip route` before configuring anything else.

Only two of the four networks appeared: 10.0.1.0/24 and 10.0.2.0/24, each with both a connected (`C`) and a local (`L /32`) entry. The links to R2 (10.0.0.0/24) and R5 (10.0.3.0/24) were missing because R2 and R5 were still unconfigured, so their interfaces were administratively down. **A router does not install a connected route for a link that is down — both ends must be up.** The switch-facing links were present because switch ports are not shut down by default.

*Static routes*
Configured R2 (F0/0 10.0.0.2/24, F0/1 10.1.0.2/24), R3 (F0/1 10.1.0.1/24, F0/0 10.1.1.2/24) and R4 (F0/0 10.1.1.1/24, F0/1 10.1.2.1/24, F1/0 10.1.3.1/24). Deliberately left R4's Internet interface F1/1 unconfigured and R5 untouched at this stage. Confirmed PC3 could ping its gateway 10.1.2.1.

Then added a static route on each router for every remote subnet, using `/24` prefixes and pointing at the next hop on the path toward that subnet. Ping between PC1, PC2 and PC3 then succeeded in both directions.

*Summary routes*
Removed all four static routes on R1 with `no ip route`, confirmed PC1 lost connectivity to PC3, then replaced them with a single summary:
R1(config)#ip route 10.1.0.0 255.255.0.0 10.0.0.2

`show ip route` on R1 then showed one `S 10.1.0.0/16` entry instead of individual `/24` routes, and PC1 could reach PC3 again.

*Longest prefix match*
Configured R5 (F0/0 10.1.3.2/24, F0/1 10.0.3.2/24) with no routes. PC1 could not reach 10.1.3.2: the summary route on R1 forwarded the traffic R1 > R2 > R3 > R4, but R5 had no route back toward PC1. Added a summary on R5:
R5(config)#ip route 10.0.0.0 255.255.0.0 10.0.3.1


That fixed the return path, but the traceroute from PC1 to 10.1.3.2 still went the long way round (R1 > R2 > R3 > R4 > R5), while R5's own traceroute back to PC1 went directly R5 > R1. This is the asynchronous routing case: each router makes an independent forwarding decision from its own table.

To force the direct path in both directions I added a more specific route on R1:
R1(config)#ip route 10.1.3.0 255.255.255.0 10.0.3.2


R1's table now held two candidates for 10.1.3.0/24 traffic — `S 10.1.0.0/16` and `S 10.1.3.0/24` — and the `/24` won because **longest prefix match beats administrative distance, metric and route type**. The traceroute then showed only two hops: R1 > R5.

*Default route and load balancing*
Configured R4 F1/1 as 203.0.113.1/24, then added `ip route 0.0.0.0 0.0.0.0` on all five routers pointing at the next hop toward the Internet: R1 via 10.0.0.2, R2 via 10.1.0.1, R3 via 10.1.1.1, R4 via 203.0.113.2, R5 via 10.1.3.1. R4's `show ip route` then reported `Gateway of last resort is 203.0.113.2 to network 0.0.0.0`.

**How I verified it:**

| Test | Command | Result |
|------|---------|--------|
| Connected and local routes appear | `show ip route` on R1 | `C` and `L` entries for 10.0.1.0/24 and 10.0.2.0/24 only, because R2 and R5 interfaces were down |
| PC1 to PC2 | `ping 10.0.2.10` on PC1 | 4/4 replies, TTL 127 |
| Traffic path PC1 to PC2 | `tracert 10.0.2.10` on PC1 | Via R1 at 10.0.1.1 |
| PC1 to PC3 before static routes | `ping 10.1.2.10` on PC1 | 100 percent loss, `Destination host unreachable` from R1 |
| PC3 to its gateway | `ping 10.1.2.1` on PC3 | 4/4 replies, TTL 255 |
| PC1 to PC2 and PC3 after statics | `ping 10.0.2.10`, `ping 10.1.2.10` on PC1 | 4/4 replies each, TTL 127 and 124 |
| Full path to PC3 | `tracert 10.1.2.10` on PC1 | R1 > R2 > R3 > R4 > PC3 |
| Connectivity lost after removing statics | `ping 10.1.2.10` on PC1 | 100 percent loss |
| Summary route replaces four statics | `show ip route` on R1 | Single `S 10.1.0.0/16 [1/0] via 10.0.0.2` |
| Summary restores connectivity | `ping 10.1.2.10` on PC1 | 4/4 replies |
| One-way failure to R5 | `ping 10.1.3.2` on PC1 | 100 percent loss; `tracert` reached R4 then timed out |
| Return path after R5 summary | `traceroute 10.0.1.10` on R5 | R5 > R1, the direct path |
| Longest prefix match | `tracert 10.1.3.2` on PC1 after adding the /24 | Two hops: R1 > R5 |
| Default route installed | `show ip route` on R4 | `Gateway of last resort is 203.0.113.2 to network 0.0.0.0` |

**What I learned / a problem I fixed:**
The missing connected routes for 10.0.0.0/24 and 10.0.3.0/24 confused me at first until I realised the other end of each link was still shut down — a connected route only appears when the interface is up/up, not merely configured. The one-way failure to R5 was the other useful lesson: a ping can fail because of the return path even when the outbound path is fine, and `traceroute` run from both ends was what showed me that each router was choosing independently. Seeing the summary and the /24 sit in the same table and watching the /24 win made longest prefix match concrete rather than theoretical.

**Credit:** Lab scenario and instructions belong to the Flackbox CCNA course by Neil Anderson. The original lab guide and answer key are paid course content and are not reproduced here; this README records only what I configured and verified myself.