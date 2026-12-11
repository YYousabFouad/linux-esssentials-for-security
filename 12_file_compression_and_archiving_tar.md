# File Compression & Archiving With `tar`

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=7121s) — *File Compression & Archiving With tar* (`01:58:41` – `02:05:45`)

---

## 1. Archiving vs. Compression

**From the video:**
Creating archives on Linux saves storage space, packages multiple files/directories into one portable file, and powers automated backups (especially when paired with shell scripts).

> **Added explanation (Crucial distinction):**
> - **Archiving (`tar` — Tape Archive):** Bundles multiple files and directories into a **single `.tar` file** while preserving directory structure and permissions, **without compressing** the data.
> - **Compression (`gzip`, `bzip2`, `xz`):** Shrinks data size. Pairing `tar` with `gzip` produces a compressed **`.tar.gz`** (or `.tgz`) archive.

---

## 2. Standard `.tar` Archives (Uncompressed)

**From the video:**
Suppose you have a directory named `file/` containing `test.txt`:

### Creating a `.tar` Archive
```bash
# Create an archive silently
tar -cf file.tar file/

# Create an archive with verbose (-v) output showing every file added
tar -cvf file.tar file/

# Verify the archive type
file file.tar
# Output: file.tar: POSIX tar archive (GNU)
```

### Extracting a `.tar` Archive
```bash
# Extract (-x) with verbose (-v) output from file (-f)
tar -xvf file.tar
```
- **Note from video:** The leading hyphen (`-`) before flags (e.g., `tar -xvf` vs. `tar xvf`) is optional in `tar`, though using `-` keeps command syntax consistent and readable. If the target directory already exists, extracting overwrites matching files.

---

## 3. Compressed `.tar.gz` Archives (`tar` + `gzip`)

**From the video:**
Adding the **`-z`** flag instructs `tar` to pass the archive through **`gzip`** compression automatically:

### Creating a `.tar.gz` Archive
```bash
# Create a gzip-compressed archive (add 'v' as -czvf if you want verbose output)
tar -czf file.tar.gz file/

# Verify with the 'file' utility
file file.tar.gz
# Output: file.tar.gz: gzip compressed data, ...
```

### Extracting a `.tar.gz` Archive
```bash
# Extract a gzip-compressed archive (or -xzvf for verbose output)
tar -xzf file.tar.gz
```

---

## 4. `tar` Flag Quick Reference

| Flag | Meaning | Role |
| :---: | :--- | :--- |
| `-c` | **Create** | Builds a new archive |
| `-x` | **Extract** | Unpacks an existing archive |
| `-v` | **Verbose** | Prints each filename as it is archived or extracted |
| `-f <name>` | **File** | Specifies the archive filename (**must come right before the filename**) |
| `-z` | **gzip** | Compresses/decompresses using `gzip` (`.tar.gz`) |
| `-j` | **bzip2** *(Added explanation — `bzip2` mentioned at end of chapter)* | Compresses/decompresses using `bzip2` (`.tar.bz2`) |
| `-t` | **List** *(Added explanation)* | Previews contents inside an archive without extracting (`tar -tzf file.tar.gz`) |
| `-C <dir>` | **Change directory** *(Added explanation)* | Extracts archive into a chosen destination directory (`tar -xzf file.tar.gz -C /tmp`) |

### Handy Mnemonic *(Added Explanation)*
- **Create:** `tar -czvf archive.tar.gz folder/` → **"Create Zee Vebose File"**
- **Extract:** `tar -xzvf archive.tar.gz` → **"eXtract Zee Verbose File"**

---

## Key Takeaways & Self-Check

- `.tar` bundles files together; `.tar.gz` bundles **and** compresses them with `gzip` (`-z`).
- Always place `-f` immediately before the archive filename, followed by the source directory when creating.
- Verify archive format anytime with `file <archive>`.
- **Self-check:**
  1. What is the difference between `tar -cvf backup.tar docs/` and `tar -czvf backup.tar.gz docs/`?
  2. Why does the `-f` flag need to appear right before the archive name?
  3. What command extracts `logs.tar.gz` verbosely?

---

[← Previous: Disk Usage](11_disk_usage.md) | [Course Index](README.md) | [Next: Users And Groups & Permissions With Visudo →](13_users_groups_and_visudo.md)
