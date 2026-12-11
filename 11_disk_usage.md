# Disk Usage (`du` & `df`)

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=6593s) — *Disk Usage* (`01:49:53` – `01:58:41`)

---

## 1. Why CLI Disk Monitoring Matters

**From the video:**
On headless Linux servers accessed over SSH, you have no graphical disk-usage viewer. System administrators and penetration testers rely on two complementary terminal utilities:
- **`du`** (*disk usage*) — measures how much space **specific files and directories** consume.
- **`df`** (*disk free*) — reports total, used, and available space across **mounted filesystems and drives**.

---

## 2. Estimating Directory Space with `du`

**Original definition (`whatis du` from video):**
> `du` — estimate file space usage.

**Plain-language explanation:** `du` calculates the disk space taken up by directories and files. Running bare `du` walks recursively through every nested subdirectory and prints raw block sizes—which is usually too noisy to read directly.

### Essential `du` Commands from the Video

```bash
# Summarize (-s) each item in the current directory in human-readable units (-h: K, M, G)
du -sh *

# Filter only directories consuming gigabytes (e.g., VirtualBox VMs)
du -sh * | grep G

# Audit top-level directories across the entire Linux filesystem (requires sudo for restricted folders)
sudo du -sh /* | grep G

# Include a grand total (-c) at the bottom of the listing
du -shc *
```

| Flag | Meaning | Why Use It |
| :---: | :--- | :--- |
| `-s` | **Summarize** | Displays only the total size for each top-level argument instead of listing every nested subdirectory |
| `-h` | **Human-readable** | Prints sizes in `K`, `M`, `G` instead of raw kilobyte blocks |
| `-c` | **Grand total** | Adds a final `total` row summing all listed entries |

---

## 3. Checking Mounted Drives & Free Space with `df`

**Original definition (`whatis df` from video):**
> `df` — report file system disk space usage.

**Plain-language explanation:** `df` answers *"How full are my hard drives/partitions, how much space is left, and where is each drive mounted?"*

### Essential `df` Commands from the Video

```bash
# Human-readable report for all mounted filesystems
df -h

# Filter for physical SCSI/SATA storage devices (e.g., /dev/sdc1, /dev/sdd1)
df -h | grep sd

# Filter by a specific filesystem format (-t), such as Linux ext4 or Windows ntfs
df -ht ext4
```

### Reading `df -h` Columns
```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdc1       117G   18G   94G  16% /
/dev/sdd1       932G  410G  522G  44% /media/alexis/External
```

- **Filesystem:** The device node or virtual filesystem (e.g., `/dev/sdc1` is partition 1 on storage device `c`; *Added explanation:* modern NVMe SSDs appear as `/dev/nvme0n1p1`).
- **Size / Used / Avail / Use%:** Total capacity, consumed space, free space, and percentage full.
- **Mounted on (Mount point):** The directory where that drive attaches to the Linux filesystem tree (`/` for the root OS partition, `/media/...` for external USB drives).

---

## 4. `du` vs. `df` Quick Comparison

| Aspect | `du` (Disk Usage) | `df` (Disk Free) |
| :--- | :--- | :--- |
| **Scope** | Individual files & directories | Whole mounted filesystems / partitions |
| **Question answered** | *"Which folder is eating all my disk space?"* | *"How full is my drive and where is it mounted?"* |
| **Go-to command** | `du -shc *` | `df -h` or `df -ht ext4` |

> **Added explanation (Sysadmin Tip):** Combining `du` with `sort -h` ranks the largest directories cleanly at the bottom without needing `grep G`:
> ```bash
> du -sh * | sort -h
> ```

---

## Key Takeaways & Self-Check

- Use **`du -sh *`** (or **`du -shc *`** for a grand total) to pinpoint large directories.
- Use **`df -h`** to inspect total/available storage and mount points across drives, and **`df -ht ext4`** to filter by filesystem type.
- Pipe either command into `grep` to isolate gigabyte folders (`| grep G`) or physical drives (`| grep sd`).
- **Self-check:**
  1. Why is running bare `du` in your home directory usually unhelpful compared to `du -sh *`?
  2. What does the `-c` flag add to `du -shc *`?
  3. Which command shows only `ext4` partitions with human-readable sizes?

---

[← Previous: Shells & Bash Configuration](10_shells_and_bash_configuration.md) | [Course Index](README.md) | [Next: File Compression & Archiving With tar →](12_file_compression_and_archiving_tar.md)
