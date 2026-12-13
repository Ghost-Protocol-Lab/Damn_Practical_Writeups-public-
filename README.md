<div align="center">

# 👻 Damn Practical Write-Ups

**Practical, hands-on write-ups across every field of cybersecurity.**

*Break it. Understand it. Write it down.*

[Ghost Protocol Labs](https://github.com/Ghost-Protocol-Lab) · [Workflow](https://github.com/Ghost-Protocol-Lab/Damn_Practical_Workflow) · [Activities](https://github.com/Ghost-Protocol-Lab/Damn_Practical_Activities) · [EventHub](https://github.com/Ghost-Protocol-Lab/Damn_Practical_EventHub)

</div>

---

## 🪦 About

This is the graveyard of everything we have broken, analyzed, and learned. Each write-up walks through a real, practical exercise from start to finish: what we tried, what worked, what failed, and how to defend against it.

The goal is simple: no theory-only fluff. If it's here, someone actually did it.

## 🗂️ What's Covered

| Domain | Examples |
|---|---|
| 🌐 Web Application Security | Injection, auth flaws, access control, API testing |
| 🛰️ Network & Infrastructure | Recon, service enumeration, pivoting, tunneling |
| 🏰 Active Directory & Windows | Enumeration, Kerberos attacks, lateral movement |
| 🐧 Linux & Privilege Escalation | Misconfigurations, SUID, services, kernel issues |
| 🕶️ Red Team Operations | Tradecraft, evasion concepts, post-exploitation |
| 🧬 Malware Analysis & Reverse Engineering | Static and dynamic analysis, unpacking |
| 🔍 Digital Forensics & Incident Response | Disk, memory, and log analysis |
| 🕵️ OSINT | Investigation techniques and methodology |
| ☁️ Cloud Security | Misconfigurations, IAM, cloud pentesting |
| 📱 Mobile & IoT / Hardware | Android, iOS, firmware, embedded devices |
| 🔐 Cryptography | Weak implementations, attacks, CTF crypto |
| 📡 Wireless | Wi-Fi, Bluetooth, RF basics |
| 🛡️ Defensive / Blue Team | Detection engineering, hardening, logging |
| 🚩 CTF Challenges | Machines and challenges from CTFs and labs |

> This is a living list. If a field of cyber is missing, add it.

## 📁 Repository Structure

<!-- TODO: adjust this to match your real folders -->

```
Damn_Practical_Write_Ups/
├── web/
├── network/
├── active-directory/
├── linux/
├── red-team/
├── malware-and-reversing/
├── forensics-and-ir/
├── osint/
├── cloud/
├── mobile-and-iot/
├── cryptography/
├── wireless/
├── blue-team/
├── ctf/
└── TEMPLATE.md
```

Each write-up lives in its own folder: `category/write-up-name/README.md`, with images and files in an `assets/` subfolder.

## ✍️ Write-Up Format

Every write-up should include:

1. **Title, category, difficulty, and platform or source**
2. **Summary**: what the exercise is and what you learned, in a few lines
3. **Recon / Enumeration**: how you approached it
4. **Exploitation or Analysis**: the steps, with commands and screenshots
5. **Post-Exploitation** (if applicable)
6. **Key Takeaways**: the lessons that stick
7. **Mitigation / Detection**: how a defender would stop or spot this
8. **References**: credit every source and tool

## 🤝 Contributing

1. Fork the repo and create a branch: `writeup/<category>-<short-name>`
2. Add your write-up following the format above
3. Open a pull request and describe what it covers

See [Damn Practical Workflow](https://github.com/Ghost-Protocol-Lab/Damn_Practical_Workflow) for how we review and merge work.

### Ground rules

- ✅ Only publish work done on systems you own, lab environments, or authorized targets
- ✅ Redact IPs, hostnames, credentials, tokens, and any client or personal data
- ✅ Respect platform rules: do not publish write-ups for active or unretired challenges unless the platform allows it
- ✅ Credit original authors and tools
- ❌ No live targets, no real victim data, no weaponized, ready-to-abuse tooling

## ⚠️ Disclaimer

Everything here is for **education and authorized security testing only**. Never test systems you do not own or do not have explicit written permission to test. The authors are not responsible for misuse.

---

<div align="center">

👻 *Part of [Ghost Protocol Labs](https://github.com/Ghost-Protocol-Lab). We haunt systems so attackers can't.*

</div>
