# `grep` & Piping

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=3575s) — *grep & piping* (`00:59:35` – `01:06:53`)

---

## 1. What Is `grep`?

**Original definition (`whatis grep` from video):**
> `grep` — print lines matching a pattern.

**Plain-language explanation:** `grep` (*Global Regular Expression Print*) searches through text—either inside files or from another command's output—and prints only the lines that contain the word, string, or pattern you specified. You can explore every option with `man grep`.

**From the video:**
There are **two main ways** to use `grep`:
1. **Standalone `grep`** — search directly inside a file path.
2. **Piped `grep`** — send the output of another command into `grep` using the pipe operator (`|`).

---

## 2. Method 1: Using `grep` Directly on Files

**From the video:**
Wrap your search term in double quotes (`"..."`) and follow it with the target file path:

```bash
# Search for "dynamic" in the proxychains config file (case-sensitive by default)
grep "dynamic" /etc/proxychains.conf

# Search for user "alexis" in /etc/passwd
grep "alexis" /etc/passwd
```

### Case Sensitivity (`-i`)
By default, `grep` is **case-sensitive** (`"dynamic"` will **not** match `"Dynamic"`). Use `-i` (*ignore case*) to match regardless of capitalization:

```bash
# Matches both "dynamic_chain" and "Dynamic"
grep -i "dynamic" /etc/proxychains.conf
```

---

## 3. Method 2: Piping Output into `grep` (`|`)

**From the video:**
The **pipe symbol (`|`)** redirects the standard output (**stdout**) of the command on the left and feeds it as standard input (**stdin**) to the command on the right so it can be filtered or processed further.

```bash
# Filter /etc/passwd through grep
cat /etc/passwd | grep "alexis"

# Filter /etc/proxychains.conf through grep
cat /etc/proxychains.conf | grep "dynamic"

# Filter network interface output to show only IPv4/IPv6 "inet" lines
ifconfig | grep "inet"
```

> **Added explanation:** When you already have a file path, `grep "alexis" /etc/passwd` is cleaner and faster than `cat /etc/passwd | grep "alexis"` (avoiding an extra `cat` process). Piping shines when filtering **live command output** like `ifconfig`, `netstat`, `ps aux`, `du`, or `locate`.

---

## 4. Piping (`|`) vs. Output Redirection (`>` / `>>`)

**From the video:**
Beginners often confuse the **pipe (`|`)** with the **greater-than sign (`>`)**. They serve completely different destinations:

```text
  Pipe (|):         [Command 1] ──stdout──> [Command 2] ──> Terminal screen
                    Example: ifconfig | grep "inet"

  Redirect (>):     [Command 1] ──stdout──> [File on disk] (nothing printed to terminal)
                    Example: cat /etc/passwd > ~/Desktop/test.txt
```

| Operator | Destination | Prints to Terminal? | Behavior / Example |
| :---: | :--- | :---: | :--- |
| `\|` | Another command | Yes (final command's output) | Chains commands: `ifconfig \| grep "inet"` |
| `>` | A file | No | Creates or **overwrites** file: `cat /etc/passwd > ~/Desktop/test.txt` |
| `>>` | A file | No | *Added explanation:* **Appends** to the end of the file without erasing existing content |

---

## 5. Useful Extra `grep` Flags *(Added Explanation)*

| Flag | Meaning | Example |
| :---: | :--- | :--- |
| `-i` | Ignore uppercase/lowercase *(From video)* | `grep -i "error" /var/log/syslog` |
| `-n` | Show matching line numbers | `grep -n "PermitRootLogin" /etc/ssh/sshd_config` |
| `-v` | **Invert match** (show lines that do *not* match) | `grep -v "^#" /etc/proxychains.conf` *(hides comments)* |
| `-r` / `-R` | Search recursively through a directory | `grep -rn "password" /var/www/html` |
| `-E` | Use extended regular expressions (OR with `\|`) | `grep -E "Failed\|Accepted" /var/log/auth.log` |

---

## Key Takeaways & Self-Check

- `grep` filters lines matching a pattern; searches are **case-sensitive** unless you pass `-i`.
- Use **`|`** to pass one command's output to another command; use **`>`** to save output into a file (overwriting it).
- Combining commands with `| grep` is one of the highest-leverage habits in Linux enumeration and log analysis.
- **Self-check:**
  1. What is the difference between `cat /etc/passwd | grep root` and `cat /etc/passwd > root.txt`?
  2. Which flag makes `grep` match both `Dynamic` and `dynamic`?
  3. How would you extract only `inet` lines from `ifconfig`?

---

[← Previous: File & Directory Ownership](05_file_and_directory_ownership.md) | [Course Index](README.md) | [Next: Finding Files With Locate →](07_finding_files_with_locate.md)
