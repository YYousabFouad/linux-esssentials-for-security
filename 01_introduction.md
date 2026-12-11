# Introduction to Linux Essentials for Ethical Hackers

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=0s) — *Introduction* (`00:00:00` – `00:01:56`)

---

## 1. Course Philosophy: The 20% You Need to Know

**From the video:**
- This series focuses on the **20% of Linux skills** that make you efficient and effective in **penetration testing** (authorized security testing to find vulnerabilities), **ethical hacking**, and **system administration**.
- Linux is foundational for information security (**InfoSec**) because most offensive security work relies on Linux-based operating systems and command-line utilities.

> **Added explanation (Pareto Principle / 80–20 Rule):** Rather than memorizing every obscure Linux flag or desktop feature, mastering the core 20% of terminal workflows—navigation, permissions, search, users, networking, SSH, firewalls, and logs—covers roughly 80% of day-to-day security and server administration work.

---

## 2. Linux Distributions Mentioned

A **Linux distribution (distro)** is an operating system built around the Linux kernel bundled with a package manager, system utilities, and optional desktop environment.

| Category | Distributions Mentioned | Typical Role in Security |
| :--- | :--- | :--- |
| **Offensive / Pentesting** *(From the video)* | **Kali Linux**, **Parrot OS** | Come pre-loaded with penetration testing tools (e.g., `nmap`, `netdiscover`, `proxychains`, `hydra`, `msfvenom`). |
| **General / Server** *(Used across the course)* | **Ubuntu**, **Debian** | Common server and workstation targets; Debian-based systems use `apt` / `apt-get` for package management. |
| **Other Families** *(Referenced later in course)* | **Arch Linux**, **CentOS / RHEL** | Useful to recognize when enumerating target servers (`systemd`, `/etc/os-release`, `/etc/redhat-release`). |

> **Added explanation:** Commands taught in this course apply across almost all Linux distributions. Only package managers (`apt` on Debian/Ubuntu vs. `dnf`/`yum` on RHEL/Fedora vs. `pacman` on Arch) and minor service or config paths differ slightly.

---

## 3. Setting Up Your Linux Lab Environment

**From the video:**
You have three practical ways to practice Linux as a beginner or penetration tester:

1. **Install Linux from scratch on a physical machine (bare-metal):**
   - HackerSploit's personal preference for daily efficiency and full hardware access.
2. **Run Linux in a Virtual Machine (VM):**
   - Ideal for experimenting safely with multiple distributions without touching your main operating system.
3. **Set up a Linux Server:**
   - Great for practicing remote administration, SSH hardening, firewalls (`ufw`), and intrusion prevention (`fail2ban`).

- **Resource mentioned:** [DistroWatch (distrowatch.com)](https://distrowatch.com/) — directory to explore and compare different Linux distributions before trying them in a VM.

> **Added explanation:** A **Virtual Machine (VM)** is software (such as VirtualBox, VMware, or KVM/QEMU) that emulates a complete computer inside your host OS. For security practice, VMs let you take **snapshots** before running risky commands (like editing `/etc/sudoers`, changing firewall rules, or testing `shred`) so you can roll back cleanly if anything breaks.

---

## Key Takeaways & Self-Check

- **Core takeaway:** Focus on terminal fluency and repeatable command-line workflows rather than GUI point-and-click administration.
- **Self-check:**
  1. Why is Linux central to InfoSec and penetration testing?
  2. Name two offensive security distributions mentioned in the course.
  3. What are three ways to spin up a Linux environment for hands-on practice?

---

[Course Index](README.md) | [Next: Useful Keyboard Shortcuts →](02_useful_shortcuts.md)
