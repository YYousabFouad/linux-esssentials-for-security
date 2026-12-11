# Linux Fundamentals — File Management, Manipulation & Text Editors

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=532s) — *File Management & Manipulation* (`00:08:52` – `00:32:18`)
>
> **Focus:** Essential Linux CLI commands for navigating filesystems, managing files/directories, and editing files on servers in Cyber Security & Penetration Testing.

---

## 1. Terminal Shortcut
* **To close the terminal:**
  ```bash
  CTRL + SHIFT + W
  ```
  *(Note: `CTRL + SHIFT + Q` closes the entire terminal window, while `CTRL + D` or typing `exit` closes the current shell session.)*

---

## 2. File Management and Manipulation

### Navigation & Location
* **Where I am (`pwd` — Print Working Directory):**
  ```bash
  pwd
  ```
* **Change directory (`cd`):**
  ```bash
  cd <directory_name>
  ```
* **Take a step back (move to parent directory):**
  ```bash
  cd ..
  ```
* **Move to a directory that is not inside the current one (using an absolute path):**
  ```bash
  cd /Directory_Name
  ```
  *(Example: `cd /var/log` or `cd /etc/ssh`)*
* **Move to the home directory:**
  ```bash
  cd ~
  ```
  *(Shortcut: simply typing `cd` with no arguments also returns you to `~`.)*

---

### Listing Files (`ls`) — Essential Flags & Daily Security/Server Combinations

* **Basic command to list files in the current directory:**
  ```bash
  ls
  ```

#### A. Most Important Individual `ls` Flags
| Flag | Long Form | What It Does | Why It Matters in Linux & Security |
| :--- | :--- | :--- | :--- |
| `-l` | `--format=long` | **Long listing format** (shows permissions, owner, group, size, timestamp, and name). | Critical for checking file permissions (e.g., SUID/SGID bits, world-writable files) and ownership. |
| `-a` | `--all` | Shows **all files**, including hidden files starting with `.` (e.g., `.bashrc`, `.ssh`, `.env`). | Attackers and admins hide configs, keys, and scripts in dotfiles; always check hidden files. |
| `-A` | `--almost-all` | Shows all hidden files **except** `.` (current dir) and `..` (parent dir). | Cleaner output when inspecting hidden files in a directory. |
| `-h` | `--human-readable` | Prints file sizes in **KB, MB, GB** instead of raw bytes (used with `-l`). | Quickly spot unusually large logs, backups, or dumped files on a server. |
| `-t` | — | Sorts files by **modification time** (newest first). | Essential during incident response or log analysis to see what changed most recently. |
| `-r` | `--reverse` | **Reverses** the sorting order (e.g., oldest first when combined with `-t`). | Useful when reviewing chronological logs or oldest artifacts. |
| `-S` | — | Sorts files by **file size** (largest first). | Helps identify large archives, database dumps, or core dumps. |
| `-R` | `--recursive` | Lists subdirectories **recursively** (tree-like traversal). | Audits nested directory structures (e.g., `/var/www/html`) in one command. |
| `-d` | `--directory` | Lists **directories themselves**, not their contents (often used as `ls -ld`). | Checks permissions on a specific folder (like `/tmp` or `/root`) without listing everything inside. |
| `-i` | `--inode` | Displays the **inode number** of each file. | Useful for tracking hard links or investigating suspicious/unlinked files in forensics. |
| `-F` | `--classify` | Appends a type indicator (`/` for dirs, `*` for executables, `@` for symlinks). | Instantly distinguishes executables and symbolic links from normal files. |
| `-1` | — | Lists **one file per line**. | Ideal for piping output into scripts or commands like `grep`, `wc`, or `xargs`. |

#### B. Everyday `ls` Combinations Used on Linux Servers & in Security
1. **`ls -la` (or `ls -al`) — The #1 Daily Command:**
   ```bash
   ls -la
   ```
   * **What it does:** Lists **all** files (including hidden dotfiles) in **long** format with full permissions, owner, group, size, and timestamps.
   * **Server / Security use:** Your default enumeration command whenever you land in a directory (e.g., checking `~/.ssh`, `/var/www`, or `/tmp`).

2. **`ls -lah` (or `ls -alh`) — Human-Readable Full Listing:**
   ```bash
   ls -lah
   ```
   * **What it does:** Combines long format (`-l`), hidden files (`-a`), and human-readable file sizes (`-h`).
   * **Server / Security use:** Best all-around view when auditing server directories, backups, and log folders.

3. **`ls -latr` (or `ls -ltr`) — Chronological Activity Timeline:**
   ```bash
   ls -latr
   ```
   * **What it does:** Lists all files in long format sorted by modification time (`-t`) in reverse (`-r`), placing the **most recently modified files at the very bottom** right above your prompt.
   * **Server / Security use:** Invaluable on busy servers (like `/var/log` or web roots) to immediately see the newest files created or tampered with without scrolling up.

4. **`ls -laSh` — Find the Largest Files Fast:**
   ```bash
   ls -laSh
   ```
   * **What it does:** Lists all files in long format sorted by **size** (`-S`) from largest to smallest, with human-readable sizes (`-h`).
   * **Server / Security use:** Quickly locates large `.sql` backups, `.zip`/`.tar.gz` archives, or bloated log files.

5. **`ls -ld <directory>` — Inspect Directory Permissions Only:**
   ```bash
   ls -ld /etc /tmp /var/www/html
   ```
   * **What it does:** Shows the permissions and ownership of the directory itself rather than listing the files inside it.

6. **`ls -laR` — Recursive Directory Audit:**
   ```bash
   ls -laR /var/www/html
   ```
   * **What it does:** Recursively lists all files and subdirectories with permissions and hidden files.

---

### Creating, Viewing, and Writing Data to Files
* **To create an empty file (or update its timestamp):**
  ```bash
  touch fileName
  ```
* **To print data/text in the terminal:**
  ```bash
  echo "data"
  ```
* **To redirect data into a file (overwrites existing content):**
  ```bash
  echo "data" > fileName
  ```
  *(Tip: Use `>>` instead of `>` to **append** data without erasing existing content: `echo "more data" >> fileName`.)*
* **To print/display the contents of a file:**
  ```bash
  cat fileName
  ```
* **To redirect data from one file into another file:**
  ```bash
  cat filepath > fileName
  ```

---

### Understanding Commands
* **To know what a command does (one-line manual description):**
  ```bash
  whatis Command_Name
  ```
  *(Example: `whatis ls` or `whatis chmod`)*

---

### Copying, Moving, Renaming, and Removing Files & Directories
* **To remove (delete) a file:**
  ```bash
  rm fileName
  ```
  *(Note: To remove a non-empty directory and everything inside it, use `rm -r directoryName`.)*
* **To create a directory:**
  ```bash
  mkdir directoryName
  ```
* **To copy a file to a folder:**
  ```bash
  cp fileName Directory_Name
  ```
  *(Note: Use `cp -r sourceDir destDir` to copy an entire directory.)*
* **To remove an empty directory (has no files inside it):**
  ```bash
  rmdir directoryName
  ```
* **To move a file to a folder:**
  ```bash
  mv fileName folderName
  ```
* **To rename a file:**
  ```bash
  mv fileOldName fileNewName
  ```

---

## 3. Terminal Text Editors (`nano` vs. `vi` / `vim`)

### Simple Terminal Editor (`nano`)
* **To edit the content of a file from the terminal:**
  ```bash
  nano fileName
  ```
  * Beginner-friendly editor where you type immediately and use shortcuts shown at the bottom (`CTRL + O` to save, `CTRL + X` to exit).

---

### Explain the Programmer's Text Editor: `vi` and `vim`

#### 1. What Are `vi` and `vim`?
* **`vi` (Visual Editor):** The classic, lightweight terminal text editor built into almost every Unix and Linux system by default.
* **`vim` (Vi IMproved):** An enhanced, modern version of `vi` known as **"the programmer's text editor."** It adds syntax highlighting, multi-level undo/redo, split windows, visual selection, macro recording, and powerful keyboard-driven editing.
* **Opening or creating a file:**
  ```bash
  vi fileName
  # or
  vim fileName
  ```

#### 2. Why `vi` / `vim` Is Essential in Linux Servers & Cyber Security
* **Universally pre-installed:** On minimal Linux servers, Docker containers, or restricted SSH shells where `nano` is not installed, `vi` is almost always available.
* **No mouse required:** Everything is controlled via fast keyboard combinations over an SSH session.
* **Privilege Escalation & Security Context:** In penetration testing (e.g., GTFOBins), if `vi` or `vim` is misconfigured with `sudo` permissions or SUID, it can be used to spawn a root shell (`:!sh` or `:!bash`), making familiarity with its command-line mode essential for security researchers.

#### 3. How `vim` Works: The 4 Core Modes
Unlike `nano` or Notepad where typing immediately inserts text, `vim` is a **modal editor**—keys behave differently depending on which mode you are in:

```text
                  +---------------------------+
                  |        NORMAL MODE        |  <-- Default mode on open
                  |  (Navigate, Copy, Delete) |      Press [Esc] from any mode
                  +---------------------------+
                    /           |           \
          Press i, a, o    Press v, V     Press :
                  /             |             \
                 v              v              v
    +----------------+  +---------------+  +-------------------+
    |  INSERT MODE   |  |  VISUAL MODE  |  | COMMAND-LINE MODE |
    | (Type/Edit     |  | (Highlight &  |  | (Save, Quit,      |
    |  text freely)  |  |  select text) |  |  Search/Replace)  |
    +----------------+  +---------------+  +-------------------+
```

1. **Normal Mode (Command Mode):**
   * The default mode when you open `vim`.
   * Used for moving around the file, deleting lines, copying (yanking), pasting, and undoing changes.
   * **How to return here from any mode:** Press **`Esc`**.
2. **Insert Mode:**
   * Works like a normal text editor—whatever you type is written into the file.
   * **How to enter:** Press **`i`** (insert before cursor), **`a`** (append after cursor), or **`o`** (open a new line below).
3. **Visual Mode:**
   * Used to highlight/select blocks of text to copy, delete, or indent.
   * **How to enter:** Press **`v`** (character-wise), **`V`** (line-wise), or **`Ctrl + v`** (block/column-wise).
4. **Command-Line Mode (Last-Line Mode):**
   * Used for file operations like saving, quitting, searching, replacing, and running shell commands.
   * **How to enter:** From Normal Mode, type **`:`** (a colon appears at the bottom-left of the screen).

#### 4. Essential Everyday `vi` / `vim` Cheat Sheet

##### Entering Insert Mode (From Normal Mode)
| Key | Action |
| :--- | :--- |
| `i` | Start typing **before** the cursor |
| `I` | Start typing at the **beginning** of the current line |
| `a` | Start typing **after** the cursor |
| `A` | Start typing at the **end** of the current line |
| `o` | Open a **new line below** and enter Insert Mode |
| `O` | Open a **new line above** and enter Insert Mode |

##### Fast Navigation (In Normal Mode)
| Key | Action |
| :--- | :--- |
| `h` / `j` / `k` / `l` | Move Left / Down / Up / Right (arrow keys also work) |
| `w` / `b` | Jump forward one word / backward one word |
| `0` / `$` | Jump to the start / end of the current line |
| `gg` / `G` | Jump to the **top** (first line) / **bottom** (last line) of the file |
| `:<number>` | Jump to a specific line number (e.g., `:25` jumps to line 25) |

##### Editing, Copying & Undo (In Normal Mode)
| Key | Action |
| :--- | :--- |
| `x` | Delete the single character under the cursor |
| `dd` | **Delete (cut)** the entire current line |
| `yy` | **Yank (copy)** the entire current line |
| `p` | **Paste** copied or deleted text after the cursor/line |
| `u` | **Undo** the last change |
| `Ctrl + r` | **Redo** an undone change |

##### Searching & Replacing (In Normal / Command-Line Mode)
| Command | Action |
| :--- | :--- |
| `/keyword` | Search forward for `keyword` (press `n` for next match, `N` for previous) |
| `?keyword` | Search backward for `keyword` |
| `:%s/old/new/g` | Replace **all** occurrences of `old` with `new` across the entire file |
| `:set number` | Show line numbers (`:set nonumber` hides them) |

##### Saving & Exiting (Press `Esc` first, then type `:`)
| Command | Action |
| :--- | :--- |
| `:w` | **Write (save)** changes without exiting |
| `:q` | **Quit** (only works if no unsaved changes exist) |
| `:wq` or `:x` or `ZZ` | **Save and quit** |
| `:q!` | **Force quit without saving** (discards all changes) |

---

## Key Takeaways & Self-Check

- Navigate and inspect filesystems efficiently with `pwd`, `cd` (`..`, `~`, absolute paths), and daily `ls` combinations such as `ls -la`, `ls -lah`, `ls -latr`, and `ls -ld`.
- Create, read, write, copy, move/rename, and delete files and directories using `touch`, `echo` (`>` overwrite vs. `>>` append), `cat`, `cp`, `mv`, `mkdir`, `rmdir`, and `rm` (`rm -r` for non-empty directories).
- Use `nano` (`Ctrl + O` to save, `Ctrl + X` to exit) for quick edits, and master `vi`/`vim`'s core modes (`Esc` for Normal, `i`/`a`/`o` for Insert, `:` for Command-Line) plus `:w`, `:q`, `:wq`, and `:q!` since `vi` is pre-installed on nearly every Linux server.
- **Self-check:**
  1. What is the difference between `echo "data" > fileName` and `echo "data" >> fileName`?
  2. Which `ls` flag combination lists all files (including hidden dotfiles) in long format with the most recently modified files at the bottom?
  3. In `vim`, how do you return to Normal Mode and force quit without saving changes?

---

[← Previous: Useful Keyboard Shortcuts](02_useful_shortcuts.md) | [Course Index](README.md) | [Next: File & Directory Permissions →](04_file_and_directory_permissions.md)
