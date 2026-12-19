<div align="center">
<img src="https://github.com/user-attachments/assets/9220f51d-b11c-4138-b21e-34102498f159" height="150"></img>
</div>

<div align="center">

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00)
![Focus](https://img.shields.io/badge/Focus-Penetration%20Testing-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-brightgreen)
![Machines](https://img.shields.io/badge/Machines-26-blueviolet)
![Challenges](https://img.shields.io/badge/Challenges-58-orange)
![License](https://img.shields.io/github/license/Esther7171/HackTheBox-Writeups-Walkthroughs)

</div>

---

# Hack The Box Write-ups & Walkthroughs

My Hack The Box write-ups: 26 machines and 58 challenges, the steps I took, the commands that worked and what I learned along the way. Each one has its own folder under [`Write-ups/`](./Write-ups) with a step-by-step writeup, flags and any supporting files.

They cover web exploitation, CVE research, Active Directory, Linux and Windows privilege escalation, reverse engineering, forensics and Sherlock-style DFIR, from easy boxes to hard CTF challenges. Every machine covered is retired.

---

## Machines

| Icon | Machine | Difficulty | OS | Exploitation Techniques |
|:---:|:---|:---:|:---:|---|
| <img src="./Write-ups/Machines/Artificial/images/01-banner.png" width="60" /> | [Artificial](./Write-ups/Machines/Artificial/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | TensorFlow model upload RCE, Backrest/Restic privesc |
| | [BoardLight](./Write-ups/Machines/BoardLight/exploit.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | CVE-2023-30253 |
| | [Canvas](./Write-ups/Machines/Canvas/Canvas.md) | ${\color{#d29922}\textsf{Medium}}$ | Linux | Web app exploitation, LFI, SQLi |
| <img src="./Write-ups/Machines/CodePartTwo/images/01-banner.png" width="60" /> | [CodePartTwo](./Write-ups/Machines/CodePartTwo/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | js2py sandbox escape (CVE-2024-28397), npbackup-cli sudo |
| <img src="./Write-ups/Machines/Conversor/images/01-banner.png" width="60" /> | [Conversor](./Write-ups/Machines/Conversor/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | XSLT injection, needrestart privesc (CVE-2024-48990) |
| | [Curling](./Write-ups/Machines/Curling/Curling.md) | ${\color{#d29922}\textsf{Medium}}$ | Linux | Network exploitation |
| | [Editor](./Write-ups/Machines/Editor/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Windows | Password attacks |
| | [Eternal-Loop](./Write-ups/Machines/Eternal-Loop/Eternal-Loop.md) | ${\color{#f85149}\textsf{Hard}}$ | Linux | Privilege escalation |
| <img src="./Write-ups/Machines/Expressway/images/01-banner.png" width="60" /> | [Expressway](./Write-ups/Machines/Expressway/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | IKE/IPsec PSK cracking, hostname sudo bypass |
| <img src="./Write-ups/Machines/Fluffy/images/01-banner.png" width="60" /> | [Fluffy](./Write-ups/Machines/Fluffy/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Windows | AD enumeration, shadow credentials, ESC16 |
| <img src="./Write-ups/Machines/Outbound/images/01-banner.png" width="60" /> | [Outbound](./Write-ups/Machines/Outbound/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Roundcube RCE (CVE-2025-49113), Below privesc (CVE-2025-27591) |
| <img src="./Write-ups/Machines/Planning/images/01-banner.png" width="60" /> | [Planning](./Write-ups/Machines/Planning/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Grafana RCE (CVE-2024-9264), Crontab UI privesc |
| <img src="./Write-ups/Machines/Soulmate/images/01-banner.png" width="60" /> | [Soulmate](./Write-ups/Machines/Soulmate/readme.md) | ${\color{#3fb950}\textsf{Easy}}$ | Linux | CrushFTP bypass (CVE-2025-31161), Erlang SSH root |
| | … | … | … | … |
| | [Triangles](./Write-ups/Machines/Triangles/Triangles.md) | ${\color{#f85149}\textsf{Hard}}$ | Linux | Advanced pivoting & post-exploitation |

## Challenges

| Challenge | Category | Description |
|:---|:---|:---|
| [0ld is g0ld](./Write-ups/Challanges/0ld%20is%20g0ld/readme.md) | Linux | Beginner-friendly CTF |
| [ArtificialUniversity](./Write-ups/Challanges/ArtificialUniversity/readme.md) | Exploitation | Exploitation and enumeration |
| [baby nginxatsu](./Write-ups/Challanges/baby%20nginxatsu/readme.md) | Web | Nginx configuration exploitation |
| [Baby RE](./Write-ups/Challanges/Baby%20RE/readme.md) | Reverse engineering | Binary analysis |
| [Baby Time Capsule](./Write-ups/Challanges/Baby%20Time%20Capsule/readme.md) | Forensics | File recovery and timeline analysis |
| … | … | … |
| [Under Construction](./Write-ups/Challanges/Under%20Construction/readme.md) | Various | Placeholder for future challenges |

Each folder holds the write-up, flags and any supporting files.
