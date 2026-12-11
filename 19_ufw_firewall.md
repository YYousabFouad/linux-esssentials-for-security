# UFW Firewall (Uncomplicated Firewall)

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=13000s) — *UFW Firewall (Uncomplicated Firewall)* (`03:36:40` – `03:59:48`)

---

## 1. What Is UFW?

**From the video:**
- **UFW** (**U**ncomplicated **F**irewall) is a beginner-friendly command-line frontend for **`iptables`** (Linux's powerful, flexible, but syntax-heavy low-level packet-filtering framework).
- UFW simplifies configuring host and server firewalls: allowing or blocking **incoming** and **outgoing** traffic by **port**, **service name**, **protocol (TCP/UDP)**, **source IP address**, or **CIDR subnet**.

```bash
# Pre-installed on Ubuntu; install on Debian/other apt distros with:
sudo apt-get install ufw
```

---

## 2. Checking Status & Firewall Lifecycle

**From the video:**
Always prepend `sudo` to `ufw` commands when running as a non-root user.

```bash
# Basic status (active/inactive + rule summary)
sudo ufw status

# Detailed status: shows logging level, default policies, and full rule directions (Instructor's favorite)
sudo ufw status verbose

# Numbered status: indexes every rule ([1], [2], ...) so you can delete specific rules safely
sudo ufw status numbered
```

### Enable, Disable & Reset
```bash
# Activate firewall AND enable it automatically on system boot
sudo ufw enable

# Stop firewall and disable on boot
sudo ufw disable

# Wipe ALL rules back to installed defaults (USE WITH CAUTION!)
sudo ufw reset
```

> **Warning (from the video + Added explanation):**
> - **Never** run `sudo ufw reset` just to delete one rule—use `sudo ufw status numbered` + `sudo ufw delete <number>` instead.
> - **Remote SSH lockout warning *(Added explanation)*:** On a remote server, **always run `sudo ufw allow ssh` BEFORE running `sudo ufw enable`**, otherwise the default deny-incoming policy can immediately lock you out of your server!

---

## 3. Default Firewall Policies

**From the video:**
Out of the box, UFW uses a secure host baseline:
- **Deny all incoming** connections (blocks unsolicited traffic hitting your ports).
- **Allow all outgoing** connections (lets your server download updates and reach external services).

Explicitly set or restore default policies:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```
*(Avoid `default allow incoming` on any server exposed to untrusted networks.)*

---

## 4. Allowing & Denying Services and Ports

**From the video:**
UFW recognizes common services either by **name** (mapped from `/etc/services`) or by **port number**, and automatically updates rules for both **IPv4** and **IPv6**.

| Service | Port / Protocol | Allow Command | Deny Command |
| :--- | :--- | :--- | :--- |
| **SSH** | `22/tcp` | `sudo ufw allow ssh` (or `allow 22`) | `sudo ufw deny ssh` |
| **HTTP** | `80/tcp` | `sudo ufw allow http` (or `allow 80`) | `sudo ufw deny http` |
| **HTTPS** | `443/tcp` | `sudo ufw allow https` (or `allow 443`) | `sudo ufw deny https` |
| **FTP** | `21/tcp` | `sudo ufw allow ftp` (or `allow 21/tcp`) | `sudo ufw deny 21/tcp` |
| **MySQL** | `3306/tcp` | `sudo ufw allow 3306` | `sudo ufw deny 3306` |

### Combining Multiple Ports in One Rule
```bash
# Allow both HTTP (80) and HTTPS (443) over TCP in a single command
sudo ufw allow proto tcp from any to any port 80,443

# Deny both HTTP and HTTPS over TCP
sudo ufw deny proto tcp from any to any port 80,443

# Explicitly block external TCP access to MySQL (port 3306)
sudo ufw deny proto tcp from any to any port 3306
```

> **Security note (from the video):** Leaving database ports like MySQL (`3306`) exposed publicly is a major reason open databases get discovered on **Shodan** (a search engine for internet-connected devices/services) and breached. Always deny external access to database ports unless restricted to trusted internal IPs.

---

## 5. Filtering by Specific IP Addresses & Subnets

**From the video:**
Restricting sensitive ports (like SSH) to only trusted admin IP addresses or internal LAN subnets dramatically shrinks your attack surface.

```bash
# Allow all incoming traffic from a specific trusted IP (e.g., local router/gateway)
sudo ufw allow from 192.168.1.1

# Allow ONLY one workstation IP to reach SSH (port 22)
sudo ufw allow from 192.168.1.103 to any port 22

# Allow an entire /24 CIDR subnet (192.168.1.0 – 192.168.1.255)
sudo ufw allow from 192.168.1.0/24

# Allow the local /24 subnet to access SSH (port 22) ONLY
sudo ufw allow from 192.168.1.0/24 to any port 22
```
*(Note from video: When typing a `/24` subnet rule, use the network address `.0/24`—e.g., `192.168.1.0/24`; as HackerSploit noted when UFW printed `Rule changed after normalization`, typing `.1/24` gets normalized to `.0/24` automatically.)*

---

## 6. Deleting Specific Rules Safely

**From the video:**
1. List all rules with their index numbers:
   ```bash
   sudo ufw status numbered
   ```
2. Delete a specific rule by its number and confirm (`y`):
   ```bash
   sudo ufw delete 1
   ```
   *(Added explanation: Deleting rule `[1]` shifts the remaining rule numbers up! Always re-run `sudo ufw status numbered` before deleting subsequent rules—or delete from the highest index downward.)*

---

## Key Takeaways & Self-Check

- UFW is a clean interface over `iptables` with safe defaults (**deny incoming**, **allow outgoing**).
- Always allow SSH (`sudo ufw allow ssh` or from your trusted IP) before running `sudo ufw enable`.
- Use **`sudo ufw status verbose`** to audit active policy and **`sudo ufw status numbered`** + **`sudo ufw delete <N>`** to remove individual rules cleanly.
- **Self-check:**
  1. Why is `sudo ufw allow from 192.168.1.103 to any port 22` much safer than `sudo ufw allow 22`?
  2. What does `sudo ufw reset` do, and why should you avoid it when removing just one rule?
  3. Write one UFW command that allows TCP traffic from any source to ports `80` and `443`.

---

[← Previous: Curl Fundamentals](18_curl_fundamentals.md) | [Course Index](README.md) | [Next: How To Clear Tracks & Logs On Linux →](20_clearing_tracks_and_logs.md)
