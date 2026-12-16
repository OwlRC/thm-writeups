# Lateral Movement and Pivoting

**Room:** [Lateral Movement and Pivoting](https://tryhackme.com/room/lateralmovementandpivoting) · Easy · Walkthrough

## Why it matters
After compromising one host, attackers move to others. Understanding how helps defenders detect and limit it.

## Key concepts
- **Remote process creation:** PsExec, WinRM, sc.exe services, scheduled tasks.
- **WMI** for remote execution.
- **Alternate authentication material:** pass-the-hash, pass-the-ticket, overpass-the-hash.
- **Abusing user behaviour:** writable shares, RDP session hijacking.
- **Port forwarding and pivoting:** SSH tunnelling, socat, chisel.

## Defender's perspective
- Network segmentation, LAPS, restricted admin rights, credential guard, and monitoring of remote service creation and logon type 3/10 events.

## Takeaways
- Lateral movement mostly uses legitimate admin tools. Detection depends on context, not tool names.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
