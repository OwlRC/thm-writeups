# Windows Command Line

**Room:** [Windows Command Line](https://tryhackme.com/room/windowscommandline) · Easy · Walkthrough

## Why it matters
Command-line tools are faster than the GUI for gathering system and network information, and they work over remote sessions.

## Key concepts and commands
```cmd
set                   :: environment variables
ver / systeminfo      :: OS version and system details
ipconfig /all         :: network configuration
ping, tracert, nslookup
netstat -abno         :: connections with owning processes and PIDs
dir, cd, tree, type, more, copy, move, del, mkdir
tasklist, taskkill /PID n
chkdsk, driverquery, sfc /scannow
help, COMMAND /?
```

## Defender's perspective
- `netstat -abno` plus `tasklist` quickly shows which process owns a suspicious connection.

## Takeaways
- These are bread-and-butter help desk commands that double as first-response triage tools.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
