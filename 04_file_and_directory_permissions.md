# File & Directory Permissions

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=1938s) — *File & Directory Permissions* (`00:32:18` – `00:55:22`)

---

## 1. Reading `ls -l` Output & Terminal Colors

**From the video:**
- Setting your terminal color palette to **Linux console** (or **xterm**) gives consistent visual cues:
  - **Blue** = Directories
  - **Green** = Executable files
- Running `ls -l` (or `ls -lh` for human-readable file sizes) prints a structured table:

```bash
ls -lh
```

```text
-rw-r--r--  1  alexis  alexis  2.4K  Oct 10 12:00  test.sh
drwxr-xr-x  2  alexis  alexis  4.0K  Oct 10 12:01  test
│└┬┘└┬┘└┬┘  │    │       │      │         │          │
│ │  │  │   │    │       │      │         │          └── File or directory name
│ │  │  │   │    │       │      │         └── Last modified date/time
│ │  │  │   │    │       │      └── File size
│ │  │  │   │    │       └── Group owner
│ │  │  │   │    └── User owner
│ │  │  │   └── Hard link count
│ │  │  └── Others (o) permissions (all other system users)
│ │  └── Group (g) permissions
│ └── Owner / User (u) permissions
└── File type: '-' = regular file, 'd' = directory
```

> **Added explanation:** Other file-type prefixes you will encounter in Linux include `l` for a **symbolic link** (a pointer/shortcut to another path), `b` for block devices (disks), and `c` for character devices (terminals, `/dev/null`).

---

## 2. The Three Core Permissions (`r`, `w`, `x`)

**From the video:**
Every file or directory tracks three basic permissions across three audiences (**Owner**, **Group**, and **Others**):

| Symbol | Name | Meaning on a Regular File | Meaning on a Directory |
| :---: | :--- | :--- | :--- |
| `r` | **Read** | View/read the file's contents (e.g., `cat test.sh`). | List the filenames inside the directory (`ls`). |
| `w` | **Write** | Modify or overwrite the file's contents. | Create, rename, move, or delete files inside the directory. |
| `x` | **Execute** | Run the file as a program or script (`./test.sh`). | Enter/traverse the directory (`cd dir`) and access items inside it. |
| `-` | **None** | Permission is not granted. | Permission is not granted. |

### Why Execute (`x`) Matters on Directories
**From the video:**
When the `test/` directory was set to `644` (`drw-r--r--` — read and write for the owner, **no execute bit**), trying to move `test.sh` into it failed with a permission error even though `test.sh` itself had `755` permissions:

```bash
chmod 644 test
mv test.sh test/        # Permission denied! Directory lacks execute ('x') bit
chmod 755 test
mv test.sh test/        # Succeeds because owner now has rwx (7) on 'test/'
```

> **Added explanation:** On a directory, `w` alone is not enough to add or move files inside it; Linux requires the **execute (`x`) bit** ("traverse" permission) to resolve paths inside the directory.

---

## 3. Changing Permissions with `chmod`

**Original definition (`whatis chmod` from video):**
> `chmod` — change file mode bits.

**Plain-language explanation:** `chmod` (*change mode*) lets you grant, remove, or set `r`, `w`, and `x` permissions on files and directories.

Basic syntax:
```bash
chmod [OPTIONS] <MODE> <FILE_OR_DIRECTORY>
```

Linux supports **two ways** to write `<MODE>`:
1. **Symbolic Mode** (letters and operators like `u=rwx`, `g+x`, `go-wx`).
2. **Octal / Numeric Mode** (3-digit numbers like `755`, `644`, `400`).

---

### Method A: Symbolic Mode

**From the video:**
Combine a **target audience**, an **operator**, and **permission letters**:

| Audience | Meaning | Operator | Meaning |
| :---: | :--- | :---: | :--- |
| `u` | **User** (owner of the file) | `+` | Add permission(s) without touching existing ones |
| `g` | **Group** | `-` | Remove permission(s) |
| `o` | **Others** (all other users) | `=` | Explicitly set exact permission(s), replacing previous bits |
| `a` | **All** (`u`, `g`, and `o` combined) | | |

**Examples demonstrated in the video:**
```bash
# Create an executable shell script demo
echo "echo hello world" > test.sh
./test.sh                         # Permission denied (not executable yet)

# Set owner permissions explicitly to read, write, and execute
chmod u=rwx test.sh
./test.sh                         # Prints: hello world

# Give group and others rwx (NOT recommended in real environments)
chmod go=rwx test.sh

# Remove write and execute from group and others
chmod go-wx test.sh

# Add execute permission to group, then remove it again
chmod g+x test.sh
chmod g-x test.sh

# Set rwx for user, group, and others on a directory
chmod ugo=rwx test
```

---

### Method B: Octal (Numeric / Binary) Mode

**From the video:** *(Instructor's preferred method)*
Each permission maps to a binary bit value (an **octal bitmask**, where each of the 3 bits is either `1` = on or `0` = off):

- **Read (`r`)** = `4` (binary `100`)
- **Write (`w`)** = `2` (binary `010`)
- **Execute (`x`)** = `1` (binary `001`)
- **No permission (`-`)** = `0` (binary `000`)

Add the values together for each triplet (**Owner**, **Group**, **Others**) to form a 3-digit number:

| Octal Digit | Binary | Symbolic | Permissions Granted |
| :---: | :---: | :---: | :--- |
| `0` | `000` | `---` | None |
| `1` | `001` | `--x` | Execute only |
| `2` | `010` | `-w-` | Write only |
| `3` | `011` | `-wx` | Write + Execute (`2 + 1`) |
| `4` | `100` | `r--` | Read only |
| `5` | `101` | `r-x` | Read + Execute (`4 + 1`) |
| `6` | `110` | `rw-` | Read + Write (`4 + 2`) |
| `7` | `111` | `rwx` | Read + Write + Execute (`4 + 2 + 1`) |

**Common permission modes (from the video + standard usage):**

| Command | Resulting Mode | Owner | Group | Others | Common Use Case |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `chmod 400 id_rsa` | `-r--------` | `r--` | `---` | `---` | SSH private keys (strict owner read-only) |
| `chmod 444 test.sh` | `-r--r--r--` | `r--` | `r--` | `r--` | Read-only for everyone |
| `chmod 644 file.txt` | `-rw-r--r--` | `rw-` | `r--` | `r--` | Standard regular files / configs |
| `chmod 744 test.sh` | `-rwxr--r--` | `rwx` | `r--` | `r--` | Scripts only the owner can run/edit |
| `chmod 755 test.sh` | `-rwxr-xr-x` | `rwx` | `r-x` | `r-x` | Executables and directories |
| `chmod 766 test.sh` | `-rwxrw-rw-` | `rwx` | `rw-` | `rw-` | Owner full; group/others read & write |
| `chmod 777 test` | `drwxrwxrwx` | `rwx` | `rwx` | `rwx` | Full access for everyone (**insecure**) |

---

## 4. Recursive Permissions (`chmod -R`)

**From the video:**
To apply permissions to a directory **and every file and subdirectory inside it**, pass the uppercase `-R` (*recursive*) flag:

```bash
chmod -R 777 test
ls -ld test        # drwxrwxrwx
ls -l test/        # test.sh inside is now also -rwxrwxrwx
```

> **Security note (Added explanation):**
> - **Avoid `chmod 777` in production.** Giving `others` write and execute access lets any local user modify or replace scripts/binaries, which is a classic **privilege escalation** vector if a privileged user or cron job runs that file.
> - **Special permission bits** (beyond the 3 standard digits): In penetration testing you will also see a 4th leading octal digit for **SUID (`4`)**, **SGID (`2`)**, and the **Sticky Bit (`1`)**—for example, `4755` (`-rwsr-xr-x`) executes a binary with the file owner's privileges, and `1777` (`drwxrwxrwt` on `/tmp`) prevents users from deleting other users' files.

---

## Key Takeaways & Self-Check

- `ls -l` shows file type + three permission triplets: **Owner (`u`)**, **Group (`g`)**, **Others (`o`)**.
- **Symbolic mode** (`u/g/o/a` with `+`, `-`, `=`) is ideal for targeted tweaks like `chmod +x script.sh`; **octal mode** (`r=4, w=2, x=1`) is faster for setting all three triplets cleanly (`chmod 755`, `chmod 400`).
- Directories need the **`x` bit** to be entered or to move files into them.
- **Self-check:**
  1. What symbolic permissions correspond to `chmod 754 script.sh`?
  2. Why did `mv test.sh test/` fail when `test/` had mode `644`?
  3. Which flag applies `chmod` changes to a directory and all nested files?

---

[← Previous: File Management & Manipulation](03_file_management_and_manipulation.md) | [Course Index](README.md) | [Next: File & Directory Ownership →](05_file_and_directory_ownership.md)
