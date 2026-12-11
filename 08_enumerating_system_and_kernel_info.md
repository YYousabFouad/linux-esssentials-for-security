# Enumerating Distribution & Kernel Information

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=4476s) — *Enumerating Distribution & Kernel Information* (`01:14:36` – `01:23:30`)

---

## 1. User & Host Enumeration

**From the video:**
When you first land on a Linux workstation or remote server—especially during a penetration test—you need to establish **who you are**, **which host you are on**, and **what privileges/groups you hold**.

| Command | What It Displays | Example / Notes from Video |
| :--- | :--- | :--- |
| `whoami` | Current effective username | Returns `alexis` |
| `who` | All currently logged-in user sessions | Shows active logged-in users (e.g., `alexis`) |
| `hostname` | Machine's network name | Returns `alexis-ws` (stored persistently in `/etc/hostname`) |
| `id` | Current **UID** (User ID), **GID** (primary Group ID), and all supplementary groups | Quickly checks if you have `uid=0(root)` or belong to `sudo` |
| `groups <user>` | Every group a specific user belongs to | `groups alexis` → `alexis adm cdrom sudo ...` |

```bash
whoami
who
hostname
cat /etc/hostname     # Edit this file (with root privileges) to rename the host
id
groups alexis
```

> **Added explanation (UID & GID):** Every user and group in Linux is tracked internally by a numeric ID. **`uid=0`** is always `root` (full administrative control). Supplementary groups such as `sudo`, `wheel`, `docker`, or `adm` grant elevated access to specific services or logs.

---

## 2. Enumerating the Linux Distribution & Version

**From the video:**
Different Linux families store OS release metadata in slightly different files and tools:

### Debian & Ubuntu Systems
```bash
# Detailed distributor ID, description, release number, and codename
lsb_release -a
# Example output: Ubuntu 18.04.3 LTS (Codename: bionic)

# Quick login banner file with distro name and version
cat /etc/issue
```
*(Note from video: `lsb_release` is pre-installed on Ubuntu/Debian, though minimal servers may not include it.)*

### systemd & Cross-Distribution Systems (Arch, CentOS, RHEL, Debian, Ubuntu)
```bash
# Standard systemd OS metadata file (includes name, version, URLs)
cat /etc/os-release

# Wildcard trick to print every *-release file under /etc
cat /etc/*release*
```

### Red Hat Enterprise Linux (RHEL) / CentOS / Fedora
```bash
cat /etc/redhat-release
```

---

## 3. Enumerating CPU & Hardware Information

**From the video:**
Use `lscpu` to inspect the processor without needing a graphical tool:

```bash
lscpu
```

Key fields highlighted in the video:
- **Architecture & CPU op-mode(s):** Instruction set (e.g., `x86_64`, 32-bit / 64-bit).
- **Topology:** Total CPUs, threads per core, cores per socket, number of sockets.
- **Model details:** Vendor ID, CPU family, model name (e.g., Intel `i5-8400`), stepping.
- **Clock speeds:** Current, max, and min frequency in MHz (e.g., `4000 MHz` max / `800 MHz` min).
- **Virtualization & Caches:** Hardware virtualization support (VT-x / AMD-V) and `L1`, `L2`, `L3` cache sizes.

---

## 4. Enumerating Kernel Information with `uname`

**Original definition (`whatis uname` from video):**
> `uname` — print system information.

**Plain-language explanation:** `uname` (*Unix name*) queries the running **kernel** (the core of the OS that talks directly to hardware and manages processes) for its name, release version, hostname, and CPU architecture.

| Command | Flag Meaning | Example Output (from video) |
| :--- | :--- | :--- |
| `uname -a` | **All** kernel & system info | Kernel name, hostname, release, build date, architecture, OS |
| `uname -s` | Kernel name | `Linux` |
| `uname -r` | Kernel **release** version | `4.15.0-...` |
| `uname -p` | Processor type / instruction set | `x86_64` |
| `uname -i` | Hardware platform | `x86_64` |
| `uname -o` | Operating system | `GNU/Linux` |

> **Security note (Added explanation — Why Kernel & Arch Enumeration Matters):**
> In penetration testing and vulnerability assessment, **`uname -a`**, **`uname -r`**, and **`cat /etc/os-release`** are among the first post-exploitation commands run on a target. Knowing the exact **kernel release** and **architecture** (`x86_64` vs. `i686` vs. `aarch64`) tells you:
> 1. Whether the kernel is unpatched against known local **privilege escalation** exploits (CVEs).
> 2. Which CPU architecture to compile payloads or binaries for.

---

## Key Takeaways & Self-Check

- Start user/host orientation with `whoami`, `id`, `groups`, `who`, and `hostname`.
- Identify the distro cleanly across Linux families using `cat /etc/os-release` (or `lsb_release -a` / `cat /etc/*release*`).
- Use `lscpu` for processor specs and `uname -a` / `uname -r` for kernel version and CPU architecture.
- **Self-check:**
  1. Which file stores a Linux system's persistent hostname?
  2. What single `cat` command works across Ubuntu, Arch, CentOS, and RHEL to print OS release details?
  3. Which two `uname` outputs are most critical when checking for kernel vulnerabilities?

---

[← Previous: Finding Files With Locate](07_finding_files_with_locate.md) | [Course Index](README.md) | [Next: Find + OverTheWire Bandit Challenge →](09_find_and_bandit_challenges.md)
