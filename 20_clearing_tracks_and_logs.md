# How To Clear Tracks & Logs On Linux

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=14388s) — *How To Clear Tracks & Logs On Linux* (`03:59:48` – `04:17:43`)

---

## 1. Offensive & Defensive Perspectives

**From the video:**
- **Penetration Testing / Red Team context:** Covering tracks sits at the end of the post-exploitation stage (just before reporting). Attackers try to remove logs, artifacts, tools, backdoors, and test accounts to evade **IDS** (*Intrusion Detection Systems*), **Incident Response (IR)**, and **Digital Forensics** teams.
- **Blue Team / DFIR context:** Understanding where Linux records activity—and how attackers attempt to erase it—helps incident responders audit logs, spot tampering, and test their detection capabilities.

> **Ethics & Scope Note (Added explanation):** Never wipe or alter logs on systems you do not own or lack explicit written authorization to test. In most authorized penetration tests, clients explicitly want activity logged so Blue Teams can verify detections—always check your **Rules of Engagement (RoE)** first.

---

## 2. Critical Linux Log Locations (`/var/log`)

**From the video:**
Linux stores nearly all system, authentication, kernel, and application logs under **`/var/log`**:

```bash
cd /var/log
ls -la
```

| Log File / Directory | What It Records (from video) |
| :--- | :--- |
| `/var/log/auth.log` | **Authentication logs** — SSH logins, `sudo` usage, failed logins, PAM events (primary focus in video; `/var/log/secure` on RHEL/Fedora) |
| `/var/log/kern.log` | **Kernel logs** — hardware, driver, firewall, and kernel-level messages |
| `/var/log/boot.log` | **System boot logs** — service startup events during boot |
| `/var/log/mail.log` | **Mail server logs** (when a mail daemon is installed) |
| `/var/log/apache2/` or `/var/log/httpd/` | **Web server access & error logs** (e.g., Apache HTTP requests) |

---

## 3. Why Normal Deletion (`rm`) Is Recoverable vs. `shred`

**From the video:**
- **Standard deletion (`rm` or GUI Delete):** Does **not** erase the actual bytes on disk. The OS simply unlinks the filename and marks those disk sectors as "available to be overwritten." Until new data happens to overwrite those exact sectors, **forensic data recovery tools** can still carve the deleted file back intact.
- **`shred`:** Permanently overwrites a file's data blocks multiple times with random data (`1`s and `0`s) before optionally zeroing and removing it, making recovery extremely difficult or impossible on traditional magnetic drives.

### `shred` Options Demonstrated (`shred --help`)

| Flag | Meaning | Detail from Video |
| :---: | :--- | :--- |
| `-f` | **Force** | Changes file permissions to allow writing if needed |
| `-n <N>` | **Iterations** | Number of overwrite passes (default is **`3`**; increase for extra paranoia) |
| `-s <N>` | **Size** | Shred only a specified number of bytes |
| `-u` | **Remove (unlink)** | Truncates, renames (`0000...`), and deletes the file after overwriting |
| `-v` | **Verbose** | Displays progress of every overwrite and rename pass |
| `-x` | **Exact** | Does not round file size up to the next full filesystem block |
| `-z` | **Zero** | Adds a final pass of all **zeros** to mask the fact that `shred` ran |

### Shredding a Log File (Video Demonstration)
```bash
# Verbose (-v), force (-f), final zero pass (-z), truncate & remove (-u)
sudo shred -vfzu /var/log/auth.log
```
- **Alternative stealth note from the video:** Instead of deleting an entire log file outright (which immediately alerts a Blue Team that logs are missing!), attackers sometimes **selectively edit** only their own lines out of a log file so it still looks normal.

> **Added explanation (Modern Storage & DFIR Caveats):**
> 1. **Journaling / Copy-on-Write (CoW) filesystems & SSDs:** As documented in `man shred`, `shred` assumes files are overwritten *in place*. On journaling filesystems (`ext4` with data journaling), CoW filesystems (`Btrfs`, `ZFS`), RAID, or **SSDs with wear-leveling**, old data blocks may still reside elsewhere in flash memory or journal snapshots.
> 2. **Centralized Logging (SIEM / remote syslog):** Mature environments stream `/var/log/auth.log` in real time to an off-host SIEM server—deleting local logs does **not** erase remote copies and itself triggers a high-severity tamper alert.
> 3. **Restarting rsyslog:** Deleting `/var/log/auth.log` while `rsyslogd` holds an open file descriptor stops new entries from appearing until `rsyslog` is reloaded or the file is truncated in place (`> /var/log/auth.log`).

---

## 4. Per-User Command History (`~/.bash_history`)

**From the video:**
Every Linux user gets a **separate** hidden `.bash_history` file recording executed Bash commands:
- Normal user: `/home/<username>/.bash_history`
- Root user: `/root/.bash_history`

### What `.bash_history` Exposes to Forensics
In the video, inspecting `.bash_history` after a quick session revealed the entire attack chain verbatim:
- Navigating to Desktop, generating a payload with `msfvenom`
- Copying the payload into the Apache web root and restarting Apache
- Removing web files (`index.html`), plus even typing mistakes and misspelled commands!

### Clearing `.bash_history` Quietly (Null Redirection)
**From the video:**
HackerSploit recommends **not** `shred`ding `.bash_history` (removing the file looks suspicious). Instead, truncate it cleanly to zero bytes using **null redirection** from `/dev/null`:

```bash
# Empty ~/.bash_history while keeping the file intact
cat /dev/null > ~/.bash_history

# Also clear in-memory session history (from Chapter 10)
history -c
```

> **Added explanation (Preventing current session write-back):** Bash normally flushes its in-memory history back into `~/.bash_history` when you close the terminal. In security labs, `unset HISTFILE` or `export HISTSIZE=0` prevents the current shell from writing new commands on exit.

---

## Key Takeaways & Self-Check

- Primary Linux audit logs live in **`/var/log`** (especially `auth.log`, `kern.log`, and web server logs); per-user CLI commands live in **`~/.bash_history`** and **`/root/.bash_history`**.
- `rm` only unlinks files; **`shred -vfzu`** overwrites, zero-fills, renames, and removes files (subject to modern SSD/CoW/remote-SIEM caveats).
- Truncating `~/.bash_history` with **`cat /dev/null > ~/.bash_history`** + **`history -c`** wipes command history without deleting the file itself.
- **Self-check:**
  1. Why can a file deleted with `rm` still be recovered by a forensics team?
  2. What does each letter in `shred -vfzu` do?
  3. Where is the `root` user's Bash history file stored compared to user `alexis`?

---

[← Previous: UFW Firewall](19_ufw_firewall.md) | [Course Index](README.md) | [Next: SSH Brute Force Protection With Fail2Ban →](21_fail2ban_ssh_protection.md)
