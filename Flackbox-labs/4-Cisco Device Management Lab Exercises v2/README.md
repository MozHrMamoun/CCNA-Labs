# Lab: Cisco Device Management

**Source:** Flackbox CCNA course, Lab 15 — Cisco Device Management (https://www.flackbox.com/)

**Goal:** Practise the operational side of device management — factory reset, password recovery, configuration backup, IOS image backup and recovery, and an IOS upgrade on a switch.

**What I configured:**

*Factory reset*
- Confirmed R1 had a hostname and GigabitEthernet0/0 at 10.10.10.1/24, then wiped it with `write erase` and `reload`.
- Watched the boot process (Bootstrap 15.1(4)M4), declined the Setup Wizard, and confirmed `show start` returned `startup-config is not present`.
- Pasted the saved R1 configuration back in and saved it with `copy run start`.

*Password recovery*
- Set `enable secret Flackbox1` and saved.
- Changed the config register with `config-register 0x2120` and reloaded to land in rommon.
- In rommon, ran `confreg 0x2142` and `reset` to boot while ignoring the startup config.
- Confirmed the expected split: `show run` was empty (default hostname `Router`), while `show start` still held the full R1 configuration including the secret.
- Restored with `copy start run` — this step matters, because skipping it and saving would have wiped the startup config permanently.
- Found GigabitEthernet0/0 administratively down after the restore, brought it up with `no shutdown`, removed the secret with `no enable secret`, set `config-register 0x2102`, saved, reloaded, and confirmed the configuration survived intact.

*Configuration backup*
- Backed up the running config to flash: `copy run flash`, destination `Backup-1`, verified with `show flash`.
- Backed up the startup config to the TFTP server at 10.10.10.10: `copy start tftp`, destination `Backup-2`, verified in the TFTP server's Services tab.

*IOS image backup and recovery*
- Backed up the image to TFTP: `copy flash tftp`, source `c2900-universalk9-mz.SPA.151-4.M4.bin`, server 10.10.10.10.
- Deleted the image with `delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin` and reloaded, which dropped the router into rommon with "Boot process failed".
- Recovered using `tftpdnld` in rommon. The required variables, all in capitals, were `IP_ADDRESS=10.10.10.1`, `IP_SUBNET_MASK=255.255.255.0`, `DEFAULT_GATEWAY=10.10.10.1`, `TFTP_SERVER=10.10.10.10` and `TFTP_FILE=c2900-universalk9-mz.SPA.151-4.M4.bin`, then `tftpdnld` and `reset`.
- Recovered using the Cisco 2900 rommon recovery documentation found via search for "Cisco 2900 rommon recovery".

*IOS upgrade on SW1*
- Confirmed the switch was on C2960-LANBASE-M, Version 12.2(25)FX with `show version`.
- Copied the new image from TFTP: `copy tftp flash`, source `c2960-lanbasek9-mz.150-2.SE4.bin`, server 10.10.10.10.
- Verified the file in `show flash`, pointed the boot variable at it with `boot system c2960-lanbasek9-mz.150-2.SE4.bin`, saved, reloaded, and confirmed Version 15.0(2)SE4 running as C2960-LANBASEK9-M.

**How I verified it:**

| Test | Command | Result |
|------|---------|--------|
| Startup config cleared | `show start` | `startup-config is not present` |
| Config register set to rommon | `show version` after `config-register 0x2120` | Router boots to rommon prompt |
| Password recovery split | `show run` / `show start` | Running config empty, startup config intact with R1 settings |
| Interface after restore | `show ip interface brief` | G0/0 `administratively down/down`, fixed with `no shutdown` |
| Config survives reload | `show run` and `show ip interface brief` after reload with 0x2102 | Hostname R1, G0/0 up/up at 10.10.10.1 |
| Config backup to flash | `show flash` | `Backup-1` present |
| Config backup to TFTP | TFTP server Services tab | `Backup-2` present, 698 bytes |
| Image deleted | `reload` | Boot fails, drops to rommon |
| Image recovered | `tftpdnld` then `reset` | Image downloaded, router boots normally |
| Switch upgrade | `show version` after reload | C2960-LANBASEK9-M, Version 15.0(2)SE4 |
| New image on flash | `show flash` | Both old and new images present, boot variable set to the new one |

**What I learned / a problem I fixed:**
The interface coming up administratively down after `copy start run` caught me out — router interfaces are shut down by default, and because `no shutdown` is the default it never appears in the startup config, so restoring the config leaves the interface down until I re-apply it. The other lesson was that `copy start run` after a 0x2142 boot is mandatory, not optional: the running config is empty at that point and saving it would have erased the startup config I was trying to recover. On the image side, `tftpdnld` in rommon requires every variable in capitals, and a missing one only shows up when you run the command, not when you set the variables.

**Credit:** Lab scenario and instructions belong to the Flackbox CCNA course by Neil Anderson. The original lab guide and answer key are paid course content and are not reproduced here; this README records only what I configured and verified myself.