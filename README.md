# Sid's Cybersecurity Roadmap — Month 1 Repo

**Purpose:** store deliverables, notes, screenshots and scripts for Month-1 (Systems & Networking Core).  
Follow the daily plan in the README and push progress here. This repo proves your hands-on work for internships and future Master's applications.

---

## Repo structure (recommended)
```
sid-cyber-roadmap/
├─ month1/
│  ├─ windows-log-report.md
│  ├─ bandit-notes.md
│  ├─ wireshark-capture.md
│  ├─ screenshots/         # save screenshots here (png/jpg)
│  └─ scripts/             # python/bash helper scripts
├─ .gitignore
├─ todo.md
└─ README.md
```

---

## Important links (clickable)
- TryHackMe Windows Fundamentals: https://tryhackme.com/module/windows-fundamentals  
- OverTheWire — Bandit: https://overthewire.org/wargames/bandit/  
- VirtualBox downloads: https://www.virtualbox.org/wiki/Downloads  
- Wireshark: https://www.wireshark.org/download.html  
- Cisco NetAcad / Networking basics: https://www.netacad.com  
- Apple Platform Security Guide (macOS): https://help.apple.com/pdf/security/en_US/apple-platform-security-guide.pdf

---

## Setup (Day 1)
1. Install VirtualBox & create VMs: Windows 10 (eval), Ubuntu 22.04, Kali Linux.  
2. Install Wireshark on host or VMs.  
3. Install VS Code and Git.  
4. Create a GitHub repo named **sid-cyber-roadmap** and clone it locally.

**Local git quick start:**  
```bash
# in your project folder
git init
git checkout -b main
git add .
git commit -m "Initial commit: repo structure and README"
git remote add origin https://github.com/<your-username>/sid-cyber-roadmap.git
git push -u origin main
```

---

## Month-1 plan (overview)
**Goal:** Windows + Linux + macOS basics and networking fundamentals. Deliverables at month end:
1. `month1/windows-log-report.md` (1 page)  
2. `month1/bandit-notes.md` (screenshots + notes for levels 0–10)  
3. `month1/wireshark-capture.md` (pcap + explanation)

**Daily study time:** 2–3 hours recommended.

### Week 1 — Windows fundamentals & Networking
- Install VMs and tools.
- TryHackMe: Windows Fundamentals rooms (Part I).
- Capture Event Viewer screenshots; run basic PowerShell commands.
- Wireshark: capture an HTTP flow and identify 3-way handshake.
- Deliverables: start `windows-log-report.md`, save screenshots to `month1/screenshots`.

### Week 2 — Linux fundamentals
- Start OverTheWire Bandit: solve Levels 0–6 steadily.
- Learn core commands: `ls, cd, cat, grep, chmod, chown, sudo`.
- Capture screenshots of solved levels and push to `bandit-notes.md`.

### Week 3 — AD basics (Windows) + macOS reading
- Read about Active Directory basics; identify common Windows security events (4624, 4625).
- Read Apple Platform Security Guide summary and note where macOS logs live.
- Add notes to `windows-log-report.md` and `os-comparison.md` (optional).

### Week 4 — consolidate networking & Wireshark + Nmap
- Do more Wireshark captures: DNS query, ARP exchange.
- Use nmap to scan VMs: `nmap -sS -sV -p- <vm-ip>`; document open ports.
- Finish Bandit up to Level 10.
- Finalize the three deliverables and push.

---

## How to document deliverables (template usage)
Use the markdown templates in `/month1/` (windows-log-report.md, bandit-notes.md, wireshark-capture.md). Fill them with:
- Short summary (1–2 paragraphs)
- Commands run (copy/paste)
- Screenshots (link file path e.g., `screenshots/win-event-1.png`)
- Lessons learned

**Naming screenshots:** `month1/screenshots/<date>-<topic>-<short>.png` (e.g. `2025-11-10-winevent-4625.png`)

---

## Git workflow & commit messages
- Work on `main` until comfortable, or create `work/month1` branch:
```bash
git checkout -b work/month1
# after changes
git add .
git commit -m "month1: add windows-log-report + screenshots"
git push origin work/month1
# merge or open PR to main on GitHub
```
**Good commit message examples:**
- `month1: add bandit level1 solution and screenshot`
- `month1: add wireshark pcap + explanation`
- `docs: update README with week3 tasks`

---

## Progress checklist (tick as you finish)
- [ ] VirtualBox + VMs installed
- [ ] GitHub repo created & cloned
- [ ] TryHackMe Windows Fundamentals started
- [ ] Bandit levels 0–10 (screenshots for each 5 levels)
- [ ] Wireshark pcaps (HTTP, DNS, ARP) and analysis
- [ ] `windows-log-report.md` completed and pushed

---

## If you get stuck
- Search YouTube for walkthroughs (e.g., "TryHackMe Windows fundamentals walkthrough", "Bandit walkthrough level X").  
- Post a clear issue in this repo with steps you tried and screenshots — I will review and tell you exact commands to get unstuck.

---

## Deliverable submission (example)
When ready, create a PR from `work/month1` → `main`, or push directly to `main`. In PR description include:
- Short summary of tasks completed
- Links to TryHackMe/HTB profiles (if any)
- GitHub pages paths for reports

---

You can now copy the templates below into the `/month1` folder and start filling them in.

