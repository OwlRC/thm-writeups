# Windows Fundamentals 2

**Room:** [Windows Fundamentals 2](https://tryhackme.com/room/windowsfundamentals2x0x) · Info · Walkthrough

## Why it matters
The built-in Windows administration tools that both admins and investigators rely on.

## Key concepts
- **msconfig:** boot options, services and startup troubleshooting.
- **Computer Management (compmgmt.msc):** Task Scheduler, Event Viewer, shared folders, local users and groups, Device Manager, disk management, services.
- **System Information (msinfo32):** hardware, software and environment variables.
- **Resource Monitor (resmon):** per-process CPU, memory, disk and network.
- **Command Prompt basics:** hostname, whoami, ipconfig, netstat, net user.
- **Registry Editor (regedit):** the hierarchical configuration database (HKLM, HKCU and others).

## Defender's perspective
- Task Scheduler and Run keys in the registry are classic persistence spots.
- Event Viewer is the first stop for logon failures, service installs and crashes.

## Takeaways
- These are exactly the tools used in a service desk role. Knowing the security angle on each makes an admin a better first responder.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
