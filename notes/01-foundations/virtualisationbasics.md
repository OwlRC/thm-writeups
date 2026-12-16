# Virtualisation Basics

**Room:** [Virtualisation Basics](https://tryhackme.com/room/virtualisationbasics) · Easy · Walkthrough

## Why it matters
Virtualisation powers data centres, cloud services and security labs. A home lab built on a hypervisor is the easiest way to practise safely.

## Key concepts
- **Hypervisors:** Type 1 (bare metal: ESXi, Hyper-V, Proxmox) and Type 2 (hosted: VirtualBox, VMware Workstation).
- **Benefits:** consolidation, isolation, snapshots, fast provisioning.
- **Containers vs VMs:** containers share the host kernel; VMs run a full OS.
- **Isolation for security:** test malware or exploits in a VM, revert with a snapshot.

## Takeaways
- Snapshots before risky changes are the virtual equivalent of a backup. Use them in every lab.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
