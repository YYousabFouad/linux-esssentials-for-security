# Service & Process Management (`top`, `htop`, `ps`, `kill` & `systemctl`)

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=10048s) — *Service And Process Management (HTOP & systemctl)* (`02:47:28` – `03:04:58`)

---

## 1. Processes vs. Services (Daemons)

**From the video:**
It is critical to separate **processes** from **services**:
- **Process:** Any running instance of a program, identified by a unique numeric **PID** (*Process ID*).
- **Service (Daemon):** A background process managed by the system's service manager (**`systemd`** or legacy **SysVinit**). If you simply `kill` a managed service's PID (as demonstrated with `tor` in the video), the service manager may keep the unit active or automatically respawn it—so you should start, stop, and restart services through **`systemctl`** instead.

---

## 2. Live Resource & Process Monitoring (`top`, `htop`, `free`)

### A. `free` — Checking RAM & Swap Usage
**Original definition (`man free` from video):**
> `free` — display amount of free and used memory in the system.

```bash
# Human-readable RAM and swap summary (total, used, free, shared, buff/cache, available)
free -h
```

### B. `top` — Built-in Dynamic Process Monitor
**Original definition (`whatis top` from video):**
> `top` — display Linux processes.

- Pre-installed on every Linux system. Shows live CPU/RAM consumption, **PID**, **USER**, **%CPU**, **%MEM**, **TIME+**, and **COMMAND**. Press `q` to quit.

### C. `htop` — Interactive Process Viewer *(Instructor's Favorite)*
**Original definition (`whatis htop` from video):**
> `htop` — interactive process viewer.

```bash
sudo apt-get install htop
htop
```

**Why `htop` improves on `top` (from the video):**
- Visual per-core CPU bars (e.g., all 6 cores), RAM bar, swap bar, task count, load average, and system uptime.
- Interactive sorting by clicking column headers (`PID`, `USER`, `CPU%`, `MEM%`).
- Built-in process management shortcuts:
  - **`F3` (Search):** Find processes by name without piping through `grep`.
  - **`F9` (Kill):** Highlight a process and send any POSIX signal (e.g., **`9` `SIGKILL`** to force-terminate immediately, or `15` `SIGTERM` to request graceful exit).
  - **`F10` / `q`:** Quit `htop`.

---

## 3. Static Process Snapshots (`ps`) & Termination (`kill`)

**From the video:**
Unlike `top` / `htop` (dynamic live views), **`ps`** captures a **one-time snapshot** of active processes.

```bash
# Bare 'ps' ONLY shows processes attached to your current shell (bash + ps)
ps

# BSD syntax: snapshot of EVERY running process on the system
ps aux

# Filter snapshot for a specific program using grep
ps aux | grep tor
ps aux | grep ssh
```

- **Terminating by PID:**
  ```bash
  sudo kill <PID>
  # Example from video: stopping sshd PID 5687 caused 'systemctl status ssh' to report inactive (dead)
  sudo kill 5687
  ```
  > **Added explanation (`kill` signals):** `kill <PID>` sends **`SIGTERM` (signal 15)** by default, asking the process to clean up and exit gracefully. If a process hangs and ignores `SIGTERM`, `sudo kill -9 <PID>` sends **`SIGKILL` (signal 9)** to terminate it unconditionally at the kernel level.

---

## 4. Managing Services with `systemd` (`systemctl`)

**Original definition (`man systemctl` from video):**
> `systemctl` — control the systemd system and service manager.

**From the video:**
`systemd` is the modern Linux standard for controlling background services and startup behavior.

### Core `systemctl` Commands

| Task | Command | Notes from Video |
| :--- | :--- | :--- |
| **List loaded units** | `systemctl` (or `systemctl \| grep ssh`) | Scroll with arrow keys; press `q` to quit |
| **Start a service** | `sudo systemctl start ssh.service` | Launches the service immediately (requires root privileges) |
| **Stop a service** | `sudo systemctl stop ssh.service` | Stops the running service cleanly |
| **Check status & logs** | `sudo systemctl status ssh.service` | Shows `Loaded`, `Active` (`active (running)` vs. `inactive (dead)`), PID, and recent timestamped log lines |
| **Restart service** | `sudo systemctl restart tor` | Stops and starts the service cleanly |
| **Reload config** | `sudo systemctl reload tor` | Reloads configuration files without tearing down the service where supported |
| **Reload systemd itself** | `sudo systemctl daemon-reload` | Reloads systemd manager configuration after modifying unit files |
| **Check boot startup** | `systemctl is-enabled ssh.service` | Returns `enabled` or `disabled` |
| **Enable on boot** | `sudo systemctl enable ssh.service` | Automatically creates a **symlink** (*symbolic link*) so the service launches on startup |
| **Disable on boot** | `sudo systemctl disable ssh.service` | Removes the startup symlink so the service does not auto-start (good security hygiene on desktops) |

---

## 5. Legacy SysVinit (`service`) Comparison

**From the video:**
Older Debian/Ubuntu guides and SysVinit systems use the `service` wrapper command, where the **service name comes before the action**:

```bash
sudo service tor start
sudo service tor status
sudo service tor restart
sudo service tor stop
```

| Action | Modern `systemd` (`systemctl`) | Legacy SysVinit (`service`) |
| :--- | :--- | :--- |
| Start | `sudo systemctl start tor` | `sudo service tor start` |
| Stop | `sudo systemctl stop tor` | `sudo service tor stop` |
| Restart | `sudo systemctl restart tor` | `sudo service tor restart` |
| Status | `sudo systemctl status tor` | `sudo service tor status` |

*(Notice the reversed word order: `systemctl <ACTION> <SERVICE>` vs. `service <SERVICE> <ACTION>`.)*

---

## Key Takeaways & Self-Check

- Use **`free -h`** for memory, **`htop`** for live interactive process inspection (`F3` search, `F9` kill), and **`ps aux | grep <name>`** for static PID lookup.
- Manage background daemons through **`systemctl`** (`start`, `stop`, `restart`, `reload`, `status`, `enable`, `disable`) rather than manually killing daemon PIDs.
- Disable unneeded network services on boot (`sudo systemctl disable ssh.service`) to shrink your attack surface.
- **Self-check:**
  1. Why did running `ps` without arguments only return `bash` and `ps`?
  2. What is the difference between `systemctl start ssh` and `systemctl enable ssh`?
  3. How does `systemctl reload` differ from `systemctl restart`?

---

[← Previous: TOR & Proxychains](15_tor_and_proxychains.md) | [Course Index](README.md) | [Next: SSH And SSH Security →](17_ssh_and_ssh_security.md)
