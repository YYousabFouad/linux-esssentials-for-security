# Shells & Bash Configuration

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=5976s) — *Shells & Bash Configuration* (`01:39:36` – `01:49:53`)

---

## 1. What Is a Shell?

**Plain-language explanation (Added explanation):** A **shell** is the command-line interpreter that sits between you and the Linux kernel—it reads the commands you type, runs the corresponding programs, and returns their output to your terminal.

**From the video:**
- On Ubuntu and Debian, the default interactive shell is **Bash** (**B**ourne-**A**gain **SH**ell), the modern successor to the classic **Bourne shell (`sh`)**.
- Check your current default shell environment variable and list every valid login shell installed on the system:

```bash
# Print the user's configured default login shell
echo $SHELL
# Output: /bin/bash

# View all valid login shells registered on the system
cat /etc/shells

# Check the login shell assigned to your account in /etc/passwd
cat /etc/passwd | grep alexis
```

### Common Shells Shown in `/etc/shells`

| Shell | Full Name / Path | Notes from Video |
| :--- | :--- | :--- |
| `sh` | Bourne shell (`/bin/sh`) | Classic minimalist shell; often symlinked to `dash` on Debian/Ubuntu |
| `bash` | Bourne-Again Shell (`/bin/bash`) | Default on Ubuntu/Debian; most widely used shell on Linux servers |
| `rbash` | Restricted Bash (`/bin/rbash`) | Restricted shell environment limiting directory changes/commands |
| `dash` | Debian Almquist Shell (`/bin/dash`) | Lightweight, fast POSIX shell |
| `fish` | Friendly Interactive Shell (`/usr/bin/fish`) | Beginner-friendly, customizable, with built-in command suggestions/predictions; install via `sudo apt-get install fish` |

---

## 2. Switching Shells Temporarily vs. Permanently

### Temporary Switch (Current Terminal Only)
**From the video:**
Typing a shell's name (such as `sh`, `dash`, `fish`, or `bash`) starts a child shell inside your current terminal session. Notice that `echo $SHELL` still prints your configured login shell (`/bin/bash`) because switching temporarily does not change `/etc/passwd`.

```bash
sh       # Enter Bourne shell
dash     # Enter Dash
fish     # Enter Fish shell
bash     # Return to Bash (or type 'exit' to leave the nested shell)
```

### Permanent Default Login Shell (`chsh`)
**Original definition (`whatis chsh` from video):**
> `chsh` — change login shell.

**Plain-language explanation:** `chsh` updates your user's default login shell entry inside `/etc/passwd` so every future login opens that shell automatically.

**From the video:**
```bash
# Check valid full shell paths first
cat /etc/shells

# Run chsh, enter your password, then supply the full path (e.g., /usr/bin/fish)
chsh
# Changing the login shell for alexis
# Login Shell [/bin/bash]: /usr/bin/fish

# Verify the change in /etc/passwd
grep alexis /etc/passwd
# Change takes effect after logging out and logging back in
```

---

## 3. Bash Configuration Files (`~/.bash*`)

**From the video:**
Hidden configuration files (**dotfiles**, prefixed with `.`) live in your home directory (`~`). List them with:

```bash
ls -la ~ | grep bash
```

| File | Role | Key Details from Video |
| :--- | :--- | :--- |
| `~/.bashrc` | Main interactive Bash configuration | Configures environment variables, prompt colors, history size (`HISTSIZE`), and startup commands. |
| `~/.bash_history` | Persistent log of executed Bash commands | Separate file per user on disk; important in both forensics and clearing tracks. |
| `~/.bash_aliases` | Custom command shortcuts | Not always created by default; sourced by `~/.bashrc` on Ubuntu/Debian when present. |
| `~/.bash_logout` | Commands executed upon exiting a login shell | Often clears the terminal screen on logout. |

### Inspecting `~/.bashrc`
- You can inspect and customize `~/.bashrc` with `vim ~/.bashrc`.
- **Important warning from the video:** Putting `fish` at the very bottom of `~/.bashrc` forces every new Bash terminal to launch `fish`, **but this is NOT the proper way** to change your default shell (use `chsh` instead, otherwise scripts/subshells invoking Bash behave unexpectedly).

### Clearing Command History: `history` vs. `~/.bash_history`
**From the video:**
There are **two separate places** command history lives:
1. **In-memory GNU history** for your current session → viewed with `history` and cleared with:
   ```bash
   history -c
   ```
2. **On-disk `~/.bash_history` file** → cleared by redirecting `/dev/null` (a special Linux device that outputs nothing / discards input) into it:
   ```bash
   cat /dev/null > ~/.bash_history
   ```
   *(See [Chapter 20: How To Clear Tracks & Logs On Linux](20_clearing_tracks_and_logs.md) for the full forensic context.)*

### Creating Command Aliases (`~/.bash_aliases`)
**From the video:**
An **alias** maps a short custom word to a longer command so you avoid typing repetitive strings.

Create or edit `~/.bash_aliases`:
```bash
alias update='sudo apt-get update'
alias upgrade='sudo apt-get upgrade'
```

After reloading Bash (e.g., opening a new terminal or running `source ~/.bashrc` — *Added explanation*), typing `update` runs `sudo apt-get update` and typing `upgrade` runs `sudo apt-get upgrade`.

---

## Key Takeaways & Self-Check

- Check available login shells in `/etc/shells` and permanently change yours with `chsh` using the shell's full path (e.g., `/usr/bin/fish`).
- `~/.bashrc` configures interactive Bash behavior; `~/.bash_aliases` stores reusable shortcuts.
- `history -c` clears in-memory history, while `cat /dev/null > ~/.bash_history` empties the persistent history file on disk.
- **Self-check:**
  1. Why does `echo $SHELL` still output `/bin/bash` right after you type `dash` in your terminal?
  2. What is the difference between `history -c` and `cat /dev/null > ~/.bash_history`?
  3. How would you create an alias `ll` that runs `ls -lah` inside `~/.bash_aliases`?

---

[← Previous: Find + OverTheWire Bandit Challenge](09_find_and_bandit_challenges.md) | [Course Index](README.md) | [Next: Disk Usage →](11_disk_usage.md)
