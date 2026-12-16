# Windows PowerShell

**Room:** [Windows PowerShell](https://tryhackme.com/room/windowspowershell) · Easy · Walkthrough

## Why it matters
PowerShell is the main administration and automation language for Windows and Active Directory, and also a favourite tool for attackers, so defenders need to recognise its use.

## Key concepts
- **Object-oriented:** cmdlets output objects, not plain text.
- **Verb-Noun cmdlets:** Get-, Set-, New-, Remove-.
- **Pipeline:** pass objects between cmdlets, then filter, sort and select.
- **Discovery:** Get-Command, Get-Help, Get-Alias, Find-Module/Install-Module.

## Tools and commands
```powershell
Get-Help Get-Process -Examples
Get-ChildItem -Path C:\ -Recurse -Filter *.log
Get-Content file.txt
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
Get-Service | Where-Object Status -eq 'Running'
Get-NetTCPConnection
Get-FileHash file.exe -Algorithm SHA256
Get-LocalUser; Get-ComputerInfo
Invoke-Command -ComputerName PC01 -ScriptBlock { hostname }
```

## Defender's perspective
- Enable PowerShell script block and module logging; encoded commands (`-enc`) are a common malicious pattern.

## Takeaways
- `Get-FileHash` and `Get-NetTCPConnection` are quick wins during triage.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
