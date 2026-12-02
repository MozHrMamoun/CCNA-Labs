# Lab: The Cisco Troubleshooting Methodology

**Source:** Flackbox CCNA course, Lab 13 — The Cisco Troubleshooting Methodology (https://www.flackbox.com/)

**Goal:** Use the Cisco troubleshooting methodology to find and fix the multiple faults stopping DNS name resolution from working on the network.

**What I configured:**
This lab starts from a broken state, so the work was diagnosing and fixing rather than building. The topology has a DNS server at 10.10.10.10 on F0 connected to SW1 on F0/3, SW1 connecting to R2 on F0/2 and R1 on F0/1, R1 F0/0 at 10.10.10.1, R2 F0/0 at 10.10.10.2 and F1/0 at 10.10.20.2, and SW2 connecting R2 to R3, with R3 F0/0 at 10.10.20.1. Static routes between R1 and R3 were already in place.

I worked from the bottom up. The first test was `telnet 10.10.10.10` from R3, which returned `% Connection timed out; remote host not responding`, so the DNS service was unreachable rather than simply misconfigured. Since the problem affected every user and not just one host, I treated it as a server-side or network fault rather than a single client issue. I then used `ping 10.10.10.10` from R3, which failed with `U.U.U`, confirming a Layer 3 problem, so there was no point checking DNS at higher layers until that was fixed. Instead of hopping device by device I used `traceroute 10.10.10.10` from R3, which reached 10.10.20.2 (R2) and then returned `!H`, telling me R3 had a correct route and the fault was between R2 and the DNS server. `show ip interface brief` on R2 showed FastEthernet0/0 (10.10.10.2) as `administratively down`, so I brought it up with `interface f0/0` and `no shutdown`.

Three separate issues were causing the outage:

1. **R2 F0/0 was administratively down** — fixed with `no shutdown` on interface f0/0.
2. **R3 was pointed at the wrong DNS server** — it was using 10.10.10.1 instead of 10.10.10.10. Fixed by removing the bad entry first with `no ip name-server 10.10.10.1` and then adding the correct one with `ip name-server 10.10.10.10`.
3. **The DNS service was switched off on the server** — the A records for r1 (10.10.10.1), r2 (10.10.10.2) and r3 (10.10.20.1) were all present and correct, but the service state was set to Off in the Packet Tracer DNS server's Services → DNS tab. Turning it back On fixed the last part of the problem.

**How I verified it:**
- `telnet 10.10.10.10` from R3 timed out before the fix, confirming DNS was not operational.
- `ping 10.10.10.10` from R3 returned `U.U.U` (0/5), confirming a network-layer failure.
- `traceroute 10.10.10.10` from R3 stopped at 10.10.20.2 with `!H`, isolating the fault to the R2–DNS server segment.
- `show ip interface brief` on R2 showed F0/0 as `administratively down`, which identified the first fault.
- After bringing up F0/0, `ping 10.10.10.10` from R3 succeeded (3/5, first pings dropped while ARP resolved).
- `ping R1` from R3 still failed with `% Unrecognized host or address or protocol not running` and showed it was querying `domain server (10.10.10.1)`, which revealed the wrong name-server entry on R3.
- After correcting the name-server and enabling the DNS service, `ping R1` from R3 translated via 10.10.10.10 and succeeded with 5/5 replies — the lab's stated success condition.

**What I learned / a problem I fixed:**
The traceroute was the step that saved the most time — a timeout on Telnet told me something was unreachable, but the `!H` at R2 told me exactly which segment to look at, and `show ip interface brief` then found the shutdown interface immediately. The other lesson was to actually read the error output: `Translating "R1"...domain server (10.10.10.1)` named the wrong DNS server for me, and I would have missed it if I had only looked at the "Unrecognized host" line. Three faults in one lab was a good reminder to re-test after every fix instead of assuming one change solved everything.

**Credit:** Lab scenario and instructions belong to the Flackbox CCNA course by Neil Anderson. The original lab guide and answer key are paid course content and are not reproduced here; this README records only what I diagnosed and fixed myself.