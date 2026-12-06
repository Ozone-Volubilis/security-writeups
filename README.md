# Security Write-ups

Penetration-testing and security write-ups by **Ozone-Volubilis** — documenting my path into offensive security, with a focus on **methodology, honest reporting, and custom tooling**.

Each entry covers one machine or challenge end to end: reconnaissance, the attack path (with the *reasoning*, not just the commands), impact, and remediation. All work is performed in isolated labs or on platforms built for it.

## Machines

| Machine | Platform | Difficulty | Summary |
|---|---|---|---|
| [Basic Pentesting 1](machines/basic-pentesting-1.md) | VulnHub | Beginner | Root via a backdoored ProFTPD service, plus an independent web path through WordPress default credentials. |
| [DC-1](machines/dc-1.md) | VulnHub | Beginner | Root via unauthenticated Drupalgeddon 2 RCE, then a SUID `find` misconfiguration; the box's alternative routes explained too. |

---

*More write-ups added as I work through them. Companion tooling: [boxkit](https://github.com/Ozone-Volubilis/boxkit), a recon-notes helper I built for this workflow.*
