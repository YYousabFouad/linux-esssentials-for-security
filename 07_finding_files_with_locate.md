# Finding Files With `locate`

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=4013s) — *Finding Files With Locate* (`01:06:53` – `01:14:36`)

---

## 1. What Is `locate`?

**Original definition (`whatis locate` from video):**
> `locate` — find files by name.

**Plain-language explanation:** `locate` quickly searches your entire system for file and directory paths matching a name or pattern. Unlike [`find`](09_find_and_bandit_challenges.md), which walks live directories in real time, `locate` queries a pre-built filename index, making lookups nearly instant.

> **Added explanation (How the index works):** `locate` (provided by packages like `mlocate` or modern `plocate`) reads a cached database normally updated daily by a cron job or systemd timer. If you just created or installed a file and `locate` cannot see it yet, run `sudo updatedb` to refresh the index.

---

## 2. Basic Searches & Narrowing Down Output

**From the video:**
Searching a common word like `passwd` returns hundreds of paths across the filesystem:

```bash
# Broad search — prints every path containing "passwd"
locate passwd

# Match all specified patterns (-a)
locate -a passwd

# Include part of the path to narrow results
locate /etc/passwd
```

### Combining `locate` with `grep`
Because `locate` can return noisy output for files without extensions (like `/etc/passwd`), piping into [`grep`](06_grep_and_piping.md) highlights and isolates the exact path you want:

```bash
# Filter results to paths under /etc
locate passwd | grep "/etc"

# Isolate the exact /etc/passwd entries
locate passwd | grep "/etc/passwd"
```

---

## 3. Searching by Extension & Wildcards (`*`)

**From the video:**
When you know a file's extension (such as `.conf` for configuration files like `/etc/resolv.conf` or `/etc/proxychains.conf`), use a **wildcard (`*`)** inside quotes to match any prefix:

```bash
# Find files named resolv.conf
locate resolv.conf

# Find all .conf files, then filter for "resolv" using grep
locate -a "*.conf" | grep "resolv"

# Unique names return concise results directly
locate proxychains
locate proxychains.conf
```

> **Added explanation:** Putting `"*.conf"` in quotes stops the Bash shell from expanding `*` against files in your current directory before passing the pattern to `locate`.

---

## 4. Essential `locate` Flags Demonstrated

| Flag | Purpose | Example from Video | What It Returns |
| :---: | :--- | :--- | :--- |
| `-a` | Match **all** patterns supplied (AND logic) | `locate -a "*.conf" \| grep "resolv"` | Only paths matching every pattern given |
| `-c` | **Count** matching entries instead of printing paths | `locate -c proxychains` | Prints total match count (e.g., `25`; or `2` for `proxychains.conf`) |
| `-i` | **Ignore case** (case-insensitive search) | `locate -i ProxyChains` | Matches `proxychains` regardless of uppercase/lowercase |

**Combining flags (from the video):**
```bash
# Count how many files match "proxychains"
locate -c proxychains
locate -c proxychains.conf

# Case-sensitive search fails when casing differs:
locate ProxyChains          # 0 results

# Add -i to ignore case:
locate -i ProxyChains
locate -i proxychains.conf
```

---

## 5. When to Use `locate` vs. `find` *(Added Explanation)*

- Use **`locate`** when you want an **instant** filename lookup for established system files (configs, wordlists, binaries, scripts).
- Use **[`find`](09_find_and_bandit_challenges.md)** when you need **real-time** results (brand-new files) or filtering by **size, permissions, owner, group, or file type**.

---

## Key Takeaways & Self-Check

- `locate` searches a pre-indexed filename database—fast, simple, and case-sensitive by default.
- Pipe `locate` into `grep` to pinpoint exact directories (e.g., `locate passwd | grep "/etc/passwd"`).
- Remember `-i` (ignore case), `-c` (count matches), and `sudo updatedb` if newly created files do not show up.
- **Self-check:**
  1. Why might `locate` miss a file you created 10 seconds ago, and how do you fix that?
  2. How do you count how many `.conf` files match `proxychains` without printing their full paths?
  3. Why did `locate ProxyChains` return nothing until `-i` was added?

---

[← Previous: grep & Piping](06_grep_and_piping.md) | [Course Index](README.md) | [Next: Enumerating Distribution & Kernel Information →](08_enumerating_system_and_kernel_info.md)
