# `find` + OverTheWire Bandit Challenges

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=5010s) — *Find + OverTheWire Bandit Challenge* (`01:23:30` – `01:39:36`)

---

## 1. What Is `find`?

**Original definition (`whatis find` from video):**
> `find` — search for files in a directory hierarchy.

**Plain-language explanation:** `find` walks through directories live on disk and locates files or folders matching **precise criteria**—such as file type, name, case-insensitive name, exact byte size, permissions, owner, or group.

Unlike [`locate`](07_finding_files_with_locate.md) (which only searches a cached filename index), `find` inspects real-time filesystem attributes.

### Basic Syntax
```bash
find <STARTING_PATH> [EXPRESSIONS / FILTERS]
```

**Common starting paths (from the video):**
- `.` — Search inside the **current working directory** and its subdirectories.
- `/` — Search the **entire Linux filesystem** (use `sudo` if you want to inspect restricted directories).
- `/etc` or `/home/alexis` — Limit the search to one specific directory tree.

> **Added explanation (Silencing `Permission denied` noise):** When searching `/` as a normal user (for example in CTFs or privilege escalation checks), redirect standard error (`2`) to `/dev/null` so valid results are not buried in error lines:
> ```bash
> find / -name "proxychains.conf" 2>/dev/null
> ```

---

## 2. Core `find` Predicates & Filters

| Option | Purpose | Example from Video | Notes |
| :--- | :--- | :--- | :--- |
| `-type f` / `-type d` | Filter by regular **file** (`f`) or **directory** (`d`) | `sudo find / -type d -name alexis` | Helps separate folders from files with the same name |
| `-name` | Exact filename or glob pattern (case-sensitive) | `find /etc -type f -name "*.conf"` | Always quote wildcards (`"*.conf"`) |
| `-iname` | **Case-insensitive** filename search | `sudo find / -type d -iname AlExIs` | Matches any capitalization |
| `-size` | Filter by file size (`+` greater, `-` less, bare exact) | `find . -type f -size 1033c` | `c` = **bytes**, `k` = KiB, `M` = MiB, `G` = GiB (e.g., `+1M`, `+100M`) |
| `-perm` | Filter by exact permission mode | `find /home -type f -perm 400` | Great for auditing misconfigured permissions (`400`, `744`, etc.) |
| `-user` | Filter by file owner | `find / -user bandit7` | Matches files owned by a specific user |
| `-group` | Filter by group owner | `find / -group bandit6` | Matches files owned by a specific group |
| `!` | Logical **NOT** operator | `find . -type f ! -executable` | Negates the test immediately following it |

### Examples Demonstrated in the Video
```bash
# Find a specific config file across the entire filesystem
sudo find / -type f -name proxychains.conf

# Find all .conf files under /etc
find /etc -type f -name "*.conf"

# Find files larger than 1 MB under /etc
sudo find /etc -name proxychains.conf -size +1M

# Audit permissions: find files with exact mode 400 or 744
touch ~/Desktop/alexis.sh && chmod 400 ~/Desktop/alexis.sh
find /home -type f -perm 400
find /home -type f -perm 744
```

---

## 3. Worked Walkthrough: OverTheWire Bandit (Levels 4 → 7)

**From the video:**
[OverTheWire Bandit](https://overthewire.org/wargames/bandit/) is a classic Linux wargame for practicing CLI skills. Here are the three `find` challenges solved in the course:

### Challenge 1: Bandit Level 4 → Level 5
- **Goal:** Find the password stored in the **only human-readable file** inside the `inhere/` directory.
- **Gotcha:** Files inside `inhere/` are named `-file00` through `-file09`. A leading hyphen (`-`) makes commands treat the filename as an option flag unless you prefix it with `./` (e.g., `cat ./-file00`).
- **Tip from Bandit:** If printing raw binary data garbles your terminal, type `reset` and press Enter to restore it.
- **Solution using `find`, `xargs`, and `file`:**
  ```bash
  cd inhere
  find . -type f | xargs file
  ```
  - **Jargon explained (`xargs` & `file`):**
    - `xargs` reads output lines from stdin (here, every filename emitted by `find`) and passes them as command-line arguments to the next program (`file`).
    - `file` inspects file headers/bytes (not just extensions) to report whether a file contains binary `data` or human-readable `ASCII text`.
  - **Result:** `./-file07: ASCII text` → read it with `cat ./-file07`.

---

### Challenge 2: Bandit Level 5 → Level 6
- **Goal:** Find a file somewhere under `inhere/` with **all three properties**:
  1. Human-readable
  2. Exactly **1033 bytes** in size
  3. **Not** executable
- **Why `c` for bytes?** As shown via `man find | grep size`, `find` uses **`c`** to denote exact bytes (`1033c`), whereas a bare number counts 512-byte blocks.
- **Solution:**
  ```bash
  cd inhere
  find . -type f -size 1033c ! -executable | xargs file
  ```
  - **Result:** `./maybehere07/.file2: ASCII text, with very long lines`
  - Read password:
    ```bash
    cat ./maybehere07/.file2
    ```

---

### Challenge 3: Bandit Level 6 → Level 7
- **Goal:** Find a file **anywhere on the server (`/`)** with **all three properties**:
  1. Owned by user **`bandit7`**
  2. Owned by group **`bandit6`**
  3. Exactly **33 bytes** in size
- **Solution:**
  ```bash
  find / -user bandit7 -group bandit6 -size 33c
  # (Added tip: append 2>/dev/null to hide Permission denied lines)
  ```
  - **Result:** `/var/lib/dpkg/info/bandit7.password`
  - Read password:
    ```bash
    cat /var/lib/dpkg/info/bandit7.password
    ```

---

## Key Takeaways & Self-Check

- `find` searches live directory trees using stackable predicates: `-type`, `-name`/`-iname`, `-size`, `-perm`, `-user`, `-group`, and `!` (NOT).
- Always use **`c`** for exact bytes (`-size 33c`) and quote wildcards (`-name "*.conf"`).
- Pair `find` with `| xargs file` to classify many unknown files quickly, and append `2>/dev/null` to drop permission noise during system-wide searches.
- **Self-check:**
  1. Why do you prefix a file named `-file07` with `./` when passing it to `cat`?
  2. What does `find . -type f -size 1033c ! -executable` search for?
  3. How would you search `/var` for all files owned by `root` with permissions `777` while hiding permission errors?

---

[← Previous: Enumerating Distribution & Kernel Information](08_enumerating_system_and_kernel_info.md) | [Course Index](README.md) | [Next: Shells & Bash Configuration →](10_shells_and_bash_configuration.md)
