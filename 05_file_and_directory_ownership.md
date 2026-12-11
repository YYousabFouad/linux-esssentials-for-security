# File & Directory Ownership

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=3322s) — *File & Directory Ownership* (`00:55:22` – `00:59:35`)

---

## 1. Understanding Owner vs. Group Owner

**From the video:**
In `ls -l` output, every file and directory has **two ownership fields** immediately after the link count:

```text
-rw-r--r--  1  alexis  alexis  2401  Oct 10 12:00  test.sh
               └─┬──┘  └─┬──┘
                 │       └── Group owner (which group's permissions apply)
                 └── User owner (which single user's permissions apply)
```

Permissions (`rwx`) only make sense together with ownership:
- The **owner triplet** applies to the user listed in column 3 (`alexis`).
- The **group triplet** applies to every member of the group listed in column 4 (`alexis`).
- Changing file ownership to another user (such as `root`) requires **root / `sudo` privileges**.

---

## 2. Changing the File Owner with `chown`

**Original definition (`whatis chown` from video):**
> `chown` — change file owner and group.

**Plain-language explanation:** `chown` (*change owner*) transfers ownership of a file or directory to a specified user account (and optionally a group).

**From the video:**
Switching to `root` (or prepending `sudo`) and transferring ownership of `test.sh` from `alexis` to `root`:

```bash
# Change only the user owner to root
sudo chown root test.sh

# Verify with ls -l
ls -l test.sh
# Result: owner is now 'root', while group is STILL 'alexis'
```

---

## 3. Checking Group Memberships with `groups`

**From the video:**
Before assigning group ownership, you can inspect which groups a user belongs to:

```bash
groups root
# Output: root : root

groups alexis
# Output: alexis : alexis adm cdrom sudo ...
```

- Regular users typically have a personal group matching their username, plus supplementary system groups (like `sudo` for administrative commands or `adm` for reading system logs).

---

## 4. Changing the Group Owner with `chgrp`

**Original definition (`whatis chgrp` from video):**
> `chgrp` — change group ownership.

**Plain-language explanation:** `chgrp` (*change group*) updates only the group owner column of a file or directory.

**From the video:**
```bash
# Change group ownership of test.sh to the 'root' group
sudo chgrp root test.sh

# Verify both owner and group are now 'root'
ls -l test.sh
# -rwxr-xr-x 1 root root ... test.sh
```

---

## 5. Quick Reference & Practical Shortcuts

| Command | What It Changes | Notes |
| :--- | :--- | :--- |
| `sudo chown <user> <file>` | User owner only | Covered in video |
| `sudo chgrp <group> <file>` | Group owner only | Covered in video |
| `groups <user>` | Displays user's groups | Covered in video |
| `sudo chown <user>:<group> <file>` | **Both** user and group in one command | *Added explanation* — shorthand equivalent to `chown` + `chgrp` |
| `sudo chown -R <user>:<group> <dir>` | User and group **recursively** | *Added explanation* — updates a directory and all nested files |

> **Security note (Added explanation):** Misconfigured file ownership—for example, a script executed by `root` (such as a cron job or service unit) that is still owned by a low-privileged user—allows that user to overwrite the script and escalate privileges to `root`. Always audit both permissions (`ls -la`) and ownership (`owner:group`) together.

---

## Key Takeaways & Self-Check

- Every Linux file has a **user owner** and a **group owner**.
- Use `chown` to change the owner, `chgrp` to change the group, or `chown user:group` to update both at once.
- Changing ownership to another user requires `root` / `sudo` privileges.
- **Self-check:**
  1. After running `sudo chown root test.sh`, why was the group still `alexis`?
  2. How do you list all groups a specific user belongs to?
  3. How would you change both the owner and group of `/var/www/html` recursively to `www-data` in a single command?

---

[← Previous: File & Directory Permissions](04_file_and_directory_permissions.md) | [Course Index](README.md) | [Next: grep & Piping →](06_grep_and_piping.md)
