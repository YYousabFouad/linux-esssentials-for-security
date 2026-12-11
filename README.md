# Linux Essentials for Ethical Hackers — Course Notes

> **Source Course:** [Linux Essentials for Ethical Hackers - Full InfoSec Course](https://www.youtube.com/watch?v=1hvVcEhcbLM)  
> **Instructor & Publisher:** HackerSploit via freeCodeCamp.org (`4:41:23` | 21 Chapters)  
> **Philosophy:** Built around the **Pareto Principle (80/20 rule)** — mastering the core 20% of Linux CLI skills used 80% of the time in cybersecurity, penetration testing, and system administration.

---

## Course Index (All 21 Chapters)

### 1. Foundations & Filesystem
| # | Topic & Notes | Video Timestamp | Key Tools & Concepts |
| :-: | :--- | :---: | :--- |
| 01 | [Introduction](01_introduction.md) | [00:00:00](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=0s) | Pareto 80/20 approach, Kali/Parrot/Ubuntu, VM & server lab setup |
| 02 | [Useful Keyboard Shortcuts](02_useful_shortcuts.md) | [00:01:56](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=116s) | `Ctrl+Alt+T`, `Super+Arrows`, `Ctrl+L`, `Ctrl+C`, `Ctrl+Z`, `Tab` completion |
| 03 | [File Management & Manipulation](03_file_management_and_manipulation.md) | [00:08:52](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=532s) | `pwd`, `cd`, `ls` flags, `touch`, `echo`, `cat`, `cp`, `mv`, `rm`, `mkdir`, `nano`, `vi`/`vim` |
| 04 | [File & Directory Permissions](04_file_and_directory_permissions.md) | [00:32:18](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=1938s) | `rwx` triplets, symbolic vs. octal `chmod`, recursive `-R`, directory `x` bit |
| 05 | [File & Directory Ownership](05_file_and_directory_ownership.md) | [00:55:22](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=3322s) | `chown`, `chgrp`, `groups`, user vs. group ownership auditing |

### 2. Search & System Enumeration
| # | Topic & Notes | Video Timestamp | Key Tools & Concepts |
| :-: | :--- | :---: | :--- |
| 06 | [`grep` & Piping](06_grep_and_piping.md) | [00:59:35](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=3575s) | `grep`, `-i`, piping (`\|`) vs. redirection (`>`, `>>`) |
| 07 | [Finding Files With `locate`](07_finding_files_with_locate.md) | [01:06:53](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=4013s) | `locate`, `-a`, `-c`, `-i`, wildcards, piping into `grep`, `updatedb` |
| 08 | [Enumerating Distribution & Kernel Info](08_enumerating_system_and_kernel_info.md) | [01:14:36](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=4476s) | `whoami`, `who`, `id`, `hostname`, `lsb_release`, `/etc/os-release`, `lscpu`, `uname` |
| 09 | [`find` + OverTheWire Bandit Challenges](09_find_and_bandit_challenges.md) | [01:23:30](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=5010s) | `find` (`-type`, `-name`, `-iname`, `-size`, `-perm`, `-user`, `-group`), `xargs file`, Bandit L4–L6 |

### 3. Shell, Storage & Users
| # | Topic & Notes | Video Timestamp | Key Tools & Concepts |
| :-: | :--- | :---: | :--- |
| 10 | [Shells & Bash Configuration](10_shells_and_bash_configuration.md) | [01:39:36](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=5976s) | `/etc/shells`, `bash`/`sh`/`dash`/`fish`, `chsh`, `.bashrc`, `.bash_aliases`, `.bash_history` |
| 11 | [Disk Usage](11_disk_usage.md) | [01:49:53](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=6593s) | `du -shc *`, `df -h`, `df -ht ext4`, mount points & storage auditing |
| 12 | [File Compression & Archiving With `tar`](12_file_compression_and_archiving_tar.md) | [01:58:41](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=7121s) | `.tar` vs. `.tar.gz`, `tar -cvf`, `tar -xvf`, `tar -czf`, `tar -xzf`, `file` |
| 13 | [Users, Groups & Permissions With `visudo`](13_users_groups_and_visudo.md) | [02:05:45](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=7545s) | `useradd`, `userdel`, `passwd`, `groupadd`, `usermod -aG`, `visudo`, `/etc/sudoers` |

### 4. Networking, Anonymity & Services
| # | Topic & Notes | Video Timestamp | Key Tools & Concepts |
| :-: | :--- | :---: | :--- |
| 14 | [Networking Fundamentals](14_networking_fundamentals.md) | [02:24:52](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=8692s) | `ip addr`, `ip route`, `ifconfig`, `dhclient`, `netstat`, `netdiscover`, `/etc/resolv.conf`, `/etc/hosts` |
| 15 | [Tor & Proxychains](15_tor_and_proxychains.md) | [02:40:46](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=9646s) | `tor` daemon (`127.0.0.1:9050`), `/etc/proxychains.conf`, `proxy_dns`, `dnsleaktest.com` |
| 16 | [Service & Process Management](16_service_and_process_management.md) | [02:47:28](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=10048s) | `top`, `htop`, `free -h`, `ps aux`, `kill`, `systemctl` (`start`/`stop`/`enable`/`reload`), `service` |

### 5. Hardening, Web & Post-Exploitation
| # | Topic & Notes | Video Timestamp | Key Tools & Concepts |
| :-: | :--- | :---: | :--- |
| 17 | [SSH & SSH Security](17_ssh_and_ssh_security.md) | [03:04:58](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=11098s) | `openssh-server`, `sshd_config`, `PermitRootLogin no`, `passwd -l root`, `ssh-keygen`, `ssh-copy-id`, `scp` |
| 18 | [`curl` Fundamentals](18_curl_fundamentals.md) | [03:20:56](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=12056s) | `curl -o`/`-O`, `-L` redirects, `-I` headers, `-v` TLS handshake, `--data` `POST` requests |
| 19 | [UFW Firewall (Uncomplicated Firewall)](19_ufw_firewall.md) | [03:36:40](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=13000s) | `ufw enable`/`reset`, default policies, port/service/IP/subnet rules, `status numbered`, `delete` |
| 20 | [How To Clear Tracks & Logs On Linux](20_clearing_tracks_and_logs.md) | [03:59:48](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=14388s) | `/var/log/auth.log`, `shred -vfzu`, null-redirecting `~/.bash_history`, Red vs. Blue Team DFIR |
| 21 | [SSH Brute Force Protection With Fail2Ban](21_fail2ban_ssh_protection.md) | [04:17:43](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=15463s) | `/etc/fail2ban/jail.local`, `[sshd]` jail, `maxretry`, `bantime`, Hydra testing, `fail2ban-client` |

---

## How These Notes Are Structured

- **Source Provenance:** Each file links directly to its exact timestamp in the source video and preserves definitions (`whatis` / `man`) and commands demonstrated by the instructor (**From the video**).
- **Added Context:** Modern caveats, security best practices, and plain-language explanations of jargon are explicitly separated under **Added explanation** or **Security note** blocks.
- **Navigation:** Every chapter ends with a concise **Key Takeaways & Self-Check** section and Previous / Index / Next links for linear study in GitHub or Obsidian.
