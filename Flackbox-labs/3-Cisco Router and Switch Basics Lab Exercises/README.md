# Lab: Cisco Router and Switch Basics

**Source:** Flackbox CCNA course, Lab 14 — Cisco Router and Switch Basics (https://www.flackbox.com/)

**Goal:** Complete a basic configuration on two routers and a switch, verify Cisco Discovery Protocol neighbours, and analyse how interface speed and duplex settings affect link state.

**What I configured:**

*Initial configuration*
- Hostnames: `hostname R1` on R1, `hostname R2` on R2, `hostname SW1` on SW1.
- R1: `interface FastEthernet0/0`, `ip address 10.10.10.1 255.255.255.0`, `no shutdown`.
- R2: `interface FastEthernet0/0`, `ip address 10.10.10.2 255.255.255.0`, `no shutdown`.
- SW1 management address: `interface vlan1`, `ip address 10.10.10.10 255.255.255.0`, `no shutdown`.
- SW1 default gateway for out-of-band management traffic: `ip default-gateway 10.10.10.2`. On a Layer 2 switch this is a global command, not a route, because the switch only needs a gateway for its own management traffic.
- Interface descriptions: `description Link to SW1` on R1 F0/0 and R2 F0/0, `description Link to R1` on SW1 F0/1, `description Link to R2` on SW1 F0/2.

*Speed and duplex*
- SW1 F0/1 to R1 left at auto-negotiation, confirmed as `Full-duplex, 100Mb/s` with `show interface f0/1`.
- SW1 F0/2 to R2 hard-coded with `speed 100` and `duplex full`, with matching `speed 100` and `duplex full` on R2 F0/0. Both ends must match, otherwise the link breaks.
- IOS version recorded with `show version`: `Cisco IOS Software, C2960 Software (C2960-LANBASE-M), Version 12.2(25)FX, RELEASE SOFTWARE (fc1)`.

*CDP*
- Verified neighbours with `show cdp neighbors` on SW1, which showed R1 on Fas 0/1 (platform C2800, port Fas 0/0) and R2 on Fas 0/2 (platform C2800, port Fas 0/0).
- Disabled CDP toward R1 only: `interface FastEthernet 0/1`, `no cdp enable`. This stops CDP advertisements on that one interface without affecting R2.
- Flushed R1's CDP cache with `no cdp run` followed by `cdp run` in global configuration mode, then confirmed with `show cdp neighbors`.

*Switch troubleshooting*
- Shut down SW1 F0/2 with `shutdown` and observed the state change in `show ip interface brief`.
- Brought it back with `no shutdown` and re-checked speed/duplex.
- Deliberately set `duplex half` on SW1 F0/2 while R2 stayed at full duplex.
- Restored `duplex full`, then deliberately set `speed 10` on SW1 F0/2 while R2 stayed at 100 Mbps.

**How I verified it:**

| Test | Command | Result |
|------|---------|--------|
| SW1 can reach its default gateway | `ping 10.10.10.2` | 5/5, 100 percent success |
| Auto-negotiation on SW1 F0/1 | `show interface f0/1` | `Full-duplex, 100Mb/s`, description `Link to R1` |
| Hard-coded settings on SW1 F0/2 | `show interface f0/2` | `Full-duplex, 100Mb/s` after `no shutdown` |
| Switch IOS version | `show version` | C2960-LANBASE-M, Version 12.2(25)FX |
| CDP neighbours before change | `show cdp neighbors` on SW1 | R1 on Fas 0/1 and R2 on Fas 0/2, both C2800 |
| CDP after disabling on F0/1 | `show cdp neighbors` on R1 after cache flush | Empty output — R1 can no longer see SW1 |
| Port status baseline | `show ip interface brief` on SW1 | Vlan1 up/up, F0/1 up/up, F0/2 up/up |
| Port shut down | `shutdown` then `show ip interface brief` | F0/2 `administratively down/down`, plus `%LINK-5-CHANGED` and `%LINEPROTO-5-UPDOWN` syslog messages |
| Port restored | `no shutdown` | `%LINK-3-UPDOWN` and `%LINEPROTO-5-UPDOWN` back to up, F0/2 up/up |
| Duplex mismatch | `duplex half` on SW1 F0/2 only | SW1 F0/2 goes `down/down` and stops forwarding traffic |
| Duplex restored | `duplex full` | SW1 F0/2 returns to up/up |
| Speed mismatch | `speed 10` on SW1 F0/2 only | SW1 F0/2 `down/down`; R2 F0/0 shows `up/down` |

The speed and duplex results were the interesting part. A duplex mismatch took the link fully down on the configured side, and a speed mismatch left SW1 down/down while R2 showed up/down — the router's physical layer stayed up but its line protocol dropped. Either way the link stops passing traffic, which is why both ends must be set to the same values when auto-negotiation is not used.

**What I learned / a problem I fixed:**
I initially configured speed and duplex on SW1 F0/2 only and the link dropped, which is exactly the lab's point — hard-coding one side while the other auto-negotiates or stays at a different value breaks the link, so the settings must match on both ends. I also learned that `no cdp enable` on a single interface is the surgical way to stop CDP to one neighbour, whereas `no cdp run` disables it globally, and that `no cdp run` then `cdp run` is the quickest way to clear a stale CDP cache rather than waiting for the holdtime to expire.

**Credit:** Lab scenario and instructions belong to the Flackbox CCNA course by Neil Anderson. The original lab guide and answer key are paid course content and are not reproduced here; this README records only what I configured and verified myself.