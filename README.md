<div align="center">
<img src="https://github.com/user-attachments/assets/9220f51d-b11c-4138-b21e-34102498f159" height="150"></img>
</div>

<div align="center">

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00)
![Focus](https://img.shields.io/badge/Focus-Penetration%20Testing-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-brightgreen)
![Machines](https://img.shields.io/badge/Machines-18-blueviolet)
![Challenges](https://img.shields.io/badge/Challenges-58-orange)
![License](https://img.shields.io/github/license/Esther7171/HackTheBox-Writeups-Walkthroughs)

</div>

---

# Hack The Box Write-ups & Walkthroughs

My Hack The Box write-ups: 18 machines and 58 challenges, the steps I took, the commands that worked and what I learned along the way. Each one has its own folder under [`Write-ups/`](./Write-ups) with a step-by-step writeup, flags and any supporting files.

They cover web exploitation, CVE research, Active Directory, Linux and Windows privilege escalation, reverse engineering, forensics and Sherlock-style DFIR, from easy boxes to hard CTF challenges. Every machine covered is retired.

---

## Machines

| Machine | Icon | Difficulty | OS | Exploitation Techniques |
|:---|:---:|:---:|:---:|---|
| [Artificial](./Write-ups/Machines/Artificial/readme.md) | <img src="./Write-ups/Machines/Artificial/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | TensorFlow model upload RCE, Backrest/Restic privesc |
| [BoardLight](./Write-ups/Machines/BoardLight/readme.md) | <img src="./Write-ups/Machines/BoardLight/images/01-banner.jpeg" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Dolibarr CVE-2023-30253, enlightenment privesc |
| [CodePartTwo](./Write-ups/Machines/CodePartTwo/readme.md) | <img src="./Write-ups/Machines/CodePartTwo/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | js2py sandbox escape (CVE-2024-28397), npbackup-cli sudo |
| [Conversor](./Write-ups/Machines/Conversor/readme.md) | <img src="./Write-ups/Machines/Conversor/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | XSLT injection, needrestart privesc (CVE-2024-48990) |
| [Curling](./Write-ups/Machines/Curling/readme.md) | | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Joomla template PHP RCE, curl -K cron to root |
| [Editor](./Write-ups/Machines/Editor/readme.md) | <img src="./Write-ups/Machines/Editor/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | XWiki RCE (CVE-2025-24893), Netdata ndsudo privesc (CVE-2024-32019) |
| [Expressway](./Write-ups/Machines/Expressway/readme.md) | <img src="./Write-ups/Machines/Expressway/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | IKE/IPsec PSK cracking, hostname sudo bypass |
| [Fluffy](./Write-ups/Machines/Fluffy/readme.md) | <img src="./Write-ups/Machines/Fluffy/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Windows | AD enumeration, shadow credentials, ESC16 |
| [GreenHorn](./Write-ups/Machines/GreenHorn/readme.md) | <img src="./Write-ups/Machines/GreenHorn/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Pluck CMS RCE, Depix pixelated password recovery |
| [Laboratory](./Write-ups/Machines/Laboratory/readme.md) | <img src="./Write-ups/Machines/Laboratory/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | GitLab RCE, PATH hijack privesc |
| [Lame](./Write-ups/Machines/Lame/readme.md) | <img src="./Write-ups/Machines/Lame/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Samba usermap_script (CVE-2007-2447) |
| [Openadmin](./Write-ups/Machines/Openadmin/readme.md) | <img src="./Write-ups/Machines/Openadmin/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | OpenNetAdmin RCE, credential reuse, sudo nano privesc |
| [Outbound](./Write-ups/Machines/Outbound/readme.md) | <img src="./Write-ups/Machines/Outbound/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Roundcube RCE (CVE-2025-49113), Below privesc (CVE-2025-27591) |
| [PermX](./Write-ups/Machines/PermX/readme.md) | <img src="./Write-ups/Machines/PermX/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Chamilo LMS upload (CVE-2023-4220), sudo ACL privesc |
| [Planning](./Write-ups/Machines/Planning/readme.md) | <img src="./Write-ups/Machines/Planning/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Grafana RCE (CVE-2024-9264), Crontab UI privesc |
| [RedPanda](./Write-ups/Machines/RedPanda/readme.md) | <img src="./Write-ups/Machines/RedPanda/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | Spring Boot SSTI, XXE via image metadata to root SSH key |
| [Reddish](./Write-ups/Machines/Reddish/readme.md) | <img src="./Write-ups/Machines/Reddish/images/01-banner.png" width="55" /> | ${\color{#a371f7}\textsf{Insane}}$ | Linux | Node-RED RCE, pivoting, cron privesc |
| [Soulmate](./Write-ups/Machines/Soulmate/readme.md) | <img src="./Write-ups/Machines/Soulmate/images/01-banner.png" width="55" /> | ${\color{#3fb950}\textsf{Easy}}$ | Linux | CrushFTP bypass (CVE-2025-31161), Erlang SSH root |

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
