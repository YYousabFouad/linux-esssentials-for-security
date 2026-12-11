# Useful Linux Keyboard Shortcuts

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=116s) — *Useful Keyboard Shortcuts* (`00:01:56` – `00:08:52`)

These are the global desktop and terminal keyboard shortcuts covered in the course for navigating Linux efficiently and working faster in the terminal.

---

## Quick Reference

| Shortcut | Category | Action | Notes from Video |
| :--- | :--- | :--- | :--- |
| `Ctrl + Alt + T` | System / Desktop | Open a new terminal | Default on Ubuntu (customizable) |
| `Super + T` | System / Desktop | Open a new terminal | Used on Debian or other distributions |
| `Super + Arrow Keys` | Window Management | Tile / position any window | `Super + Up` maximizes; `Left` / `Right` tiles; restores previous position |
| `Ctrl + Shift + W` | Terminal Window | Close the terminal | Works universally across distributions |
| `Ctrl + Shift + +` | Terminal Display | Increase font size | Zoom in on terminal text |
| `Ctrl + -` | Terminal Display | Decrease font size | Zoom out on terminal text |
| `Ctrl + L` | Terminal Shell | Clear the terminal screen | Shortcut equivalent to typing `clear` |
| `Ctrl + C` | Process Control | Terminate running process | Stops the current process and returns to the shell prompt |
| `Ctrl + Z` | Process Control | Suspend / pause running process | Pauses the process in memory (does **not** stop/kill it) |
| `Up Arrow` | Command History | Cycle through previous commands | Also applies to arrow keys for navigating command history |
| `Tab` | Autocompletion | Autocomplete file / directory names | Completes immediately when there is a unique match |
| `Tab` × 2 (Double `Tab`) | Autocompletion | List matching file / directory suggestions | Shows candidates when multiple files/directories match |

---

## Detailed Breakdown

### 1. System & Window Management (Global)

- **Open Terminal (`Ctrl + Alt + T` / `Super + T`)**
  - On **Ubuntu**, `Ctrl + Alt + T` opens a terminal window.
  - On **Debian** or other distributions, `Super + T` may be used instead.
  - All keyboard shortcuts can be customized in system settings.
- **Window Tiling (`Super + Arrow Keys`)**
  - Works on **any window** on the system, not just the terminal.
  - `Super + Up`: Maximizes the active window.
  - `Super + Left` / `Super + Right`: Tiles the window to the left or right side of the screen.
  - Directional arrow keys can also return the window to its previous position.

### 2. Terminal Window & Display

- **Increase Font Size (`Ctrl + Shift + +`)** — Enlarges text inside the terminal (`Ctrl`, `Shift`, and the `+` key).
- **Decrease Font Size (`Ctrl + -`)** — Shrinks text inside the terminal (`Ctrl` and the `-` key).
- **Close Terminal (`Ctrl + Shift + W`)** — Closes the terminal window/tab; noted as working universally across Linux distributions.

### 3. Terminal Shell, History & Process Control

- **Clear Screen (`Ctrl + L`)** — Clears all visible output in the terminal without having to type the `clear` command.
- **Terminate a Process (`Ctrl + C`)** — Immediately ends the currently running foreground process (e.g., an active `nmap` or `netdiscover` scan) and returns you to the shell prompt.
- **Suspend a Process (`Ctrl + Z`)** — Pauses/suspends the currently running process in memory rather than stopping it completely.
- **Cycle Previous Commands (`Up Arrow`)** — Steps backward through previously executed commands so you can re-run or edit them quickly.
- **Autocomplete Paths & Files (`Tab` / Double `Tab`)**
  - Pressing **`Tab` once** autocompletes a file or directory name if the characters typed uniquely identify it.
  - Pressing **`Tab` twice** displays a list of possible matching files or directories so you can refine your input.

---

## Key Takeaways & Self-Check

- Global desktop and window shortcuts (`Ctrl + Alt + T` / `Super + T`, `Super + Arrow Keys`, `Ctrl + Shift + W`) let you launch, tile, and close terminals without reaching for the mouse.
- Terminal shell controls keep long sessions manageable: `Ctrl + L` clears the screen, `Ctrl + C` terminates a foreground process, and `Ctrl + Z` suspends a process in memory without killing it.
- Command history (`Up Arrow`) and autocompletion (`Tab` for a unique match, double `Tab` to list multiple candidates) speed up CLI navigation and prevent typos.
- **Self-check:**
  1. What is the difference between `Ctrl + C` and `Ctrl + Z` when a command is running in the foreground?
  2. What happens when you press `Tab` once versus twice while typing a file or directory path?
  3. Which keyboard shortcuts open a terminal on Ubuntu versus Debian, and how do you tile windows to the left or right?

---

[← Previous: Introduction](01_introduction.md) | [Course Index](README.md) | [Next: File Management & Manipulation →](03_file_management_and_manipulation.md)
