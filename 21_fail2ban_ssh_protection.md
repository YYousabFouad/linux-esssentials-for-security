# SSH Brute Force Protection With Fail2Ban

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=15463s) — *SSH Brute Force Protection With Fail2Ban* (`04:17:43` – `04:41:23`)

---

## 1. What Is Fail2Ban?

**From the video:**
- **Fail2Ban** is a free, open-source **intrusion prevention framework** written in Python that automatically protects Linux servers against **brute-force attacks** (repeated automated login attempts).
- While Fail2Ban can protect many services (SSH, FTP, Apache, Nginx, Postfix, etc.), this chapter focuses on defending **OpenSSH (`sshd`)**.
- **How it works:** Fail2Ban continuously watches log files (like `/var/log/auth.log`) using **filters** (regex patterns matching failed login attempts). Once a source IP hits your configured failure threshold (`maxretry`), Fail2Ban automatically bans that IP via firewall rules for a chosen duration (`bantime`).

```mermaid
flowchart LR
    A["Attacker IP (SSH Brute Force / Hydra)"] --> B["sshd logs failure to /var/log/auth.log"]
    B --> C["Fail2Ban monitors auth.log with 'sshd' filter"]
    C -->|"Failed attempts >= maxretry"| D["Fail2Ban Jail bans IP via Firewall for bantime"]
```

---

## 2. Installation & Enabling on Startup

**From the video:**
```bash
# Update package repositories and install fail2ban
sudo apt-get update
sudo apt-get install fail2ban

# Ensure Fail2Ban starts automatically after server reboots
sudo systemctl enable fail2ban.service
```

---

## 3. Configuration Architecture (`/etc/fail2ban`)

**From the video:**
Explore `/etc/fail2ban/`:
```bash
ls -la /etc/fail2ban
```
- **`fail2ban.conf`** — Core daemon settings (rarely edited directly).
- **`jail.conf`** — Default template containing pre-configured **jails** for common services (e.g., `[sshd]`, FTP, web servers).
  - **What is a jail? (Original definition from video):** A configuration block combining a **filter** (what log pattern to detect) and **actions/parameters** (when and how long to ban an offending IP) to protect a specific service.
- **Golden Rule:** **NEVER edit `/etc/fail2ban/jail.conf` directly** because package upgrades will overwrite your changes! Instead, create **`/etc/fail2ban/jail.local`** (or drop-in `.conf` files under `/etc/fail2ban/jail.d/`), which override `jail.conf` cleanly and survive updates.

---

## 4. Configuring the `[sshd]` Jail in `/etc/fail2ban/jail.local`

**From the video:**
Create `/etc/fail2ban/jail.local` with `sudo vim /etc/fail2ban/jail.local`:

```ini
[sshd]
enabled  = true
port     = ssh
filter   = sshd
logpath  = /var/log/auth.log
maxretry = 3
bantime  = 3600
# Optional:
# bantime  = 86400        ; 24 hours (60 * 60 * 24 seconds)
# findtime = 600          ; Time window (seconds) in which maxretry triggers a ban
# ignoreip = 127.0.0.1/8 <your-admin-ip>
```

### Parameter Breakdown

| Option | Purpose (from video) | Recommended / Example Value |
| :--- | :--- | :--- |
| `[sshd]` | Target service jail name | OpenSSH server daemon |
| `enabled` | Turns the jail on (`true`) or off (`false`) | `true` (`false` while testing baseline) |
| `port` | Port or service name to protect | `ssh` (or custom SSH port if changed in `sshd_config`) |
| `filter` | Regex filter matching `sshd` authentication entries in logs | `sshd` |
| `logpath` | Path to the log file Fail2Ban monitors | `/var/log/auth.log` (Debian/Ubuntu) |
| `maxretry` | Number of failed login attempts allowed before banning the IP | `3` |
| `bantime` | Ban duration **in seconds** | `3600` (1 hour) or `86400` (24 hours; *Added note:* `-1` bans permanently) |
| `findtime` | Time window (in seconds) within which `maxretry` failures must occur | e.g., `600` (10 minutes) |
| `ignoreip` | Whitelisted IPs/CIDRs that Fail2Ban will **never** ban | Add your static admin IP so you never lock yourself out |

### Restart & Verify Syntax
**From the video:**
After every edit to `jail.local`, restart and verify the service is `active (running)` with no syntax errors:

```bash
sudo systemctl restart fail2ban.service
sudo systemctl status fail2ban.service
```

---

## 5. Testing & Auditing Bans (`fail2ban-client`)

### Simulating an Attack (from the video)
In the video, HackerSploit tests protection from an attacking VM (Parrot OS via Anonsurf / Tor + Proxychains so his real IP is not banned) using both manual wrong SSH passwords and **Hydra** (an automated network login brute-forcer):

```bash
# Example Hydra brute-force test demonstrated against a lab server
sudo proxychains hydra -l root -P /usr/share/wordlists/metasploit/common_roots.txt ssh://<TARGET_IP> -V
```
- **Before enabling `[sshd]` jail (`enabled = false`):** SSH disconnects after 3 wrong passwords per session, **but** the attacker can immediately reconnect and keep trying indefinitely.
- **After enabling `[sshd]` jail (`enabled = true`):** After 3 failed attempts, the attacking IP is automatically blocked (`Connection refused` / connection closed).

### Monitoring Active Jails & Banned IPs
**From the video:**
```bash
# List all active Fail2Ban jails
sudo fail2ban-client status

# Inspect detailed metrics and banned IP addresses for the sshd jail
sudo fail2ban-client status sshd
```

Example output structure from `sudo fail2ban-client status sshd`:
```text
Status for the jail: sshd
|- Filter
|  |- Currently failed: 0
|  |- Total failed:     38
|  `- File list:        /var/log/auth.log
`- Actions
   |- Currently banned: 3
   |- Total banned:     3
   `- Banned IP list:   <IP_1> <IP_2> <IP_3>
```
- **Blue Team tip from the video:** Exporting the banned IP list lets defenders map attack trends and geographic origins (even from botnets) and tune `bantime` accordingly.

> **Added explanation (Manually Unbanning an IP):** If you or a teammate accidentally trip Fail2Ban, unban the IP immediately without disabling the jail:
> ```bash
> sudo fail2ban-client set sshd unbanip <IP_ADDRESS>
> ```

---

## Key Takeaways & Self-Check

- Fail2Ban watches `/var/log/auth.log` and dynamically bans IPs exceeding `maxretry` failures for `bantime` seconds.
- Always configure custom jails in **`/etc/fail2ban/jail.local`**—never modify `jail.conf` directly—and restart `fail2ban.service` after edits.
- Audit live failed attempts and banned IPs with **`sudo fail2ban-client status sshd`**, and whitelist admin IPs with `ignoreip`.
- **Self-check:**
  1. Why should you create `/etc/fail2ban/jail.local` instead of editing `/etc/fail2ban/jail.conf`?
  2. What `bantime` value (in seconds) bans an offending IP for 24 hours?
  3. Which command displays the total failed SSH logins and list of currently banned IPs for the `sshd` jail?

---

[← Previous: How To Clear Tracks & Logs On Linux](20_clearing_tracks_and_logs.md) | [Course Index](README.md)
