# Users, Groups & Permissions With `visudo`

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=7545s) — *Users And Groups & Permissions With Visudo* (`02:05:45` – `02:24:52`)

---

## 1. Principle of Least Privilege: Never Live as `root`

**From the video:**
- Operating exclusively as the **`root`** user is a major security risk because `root` has zero restrictions—one typo or compromised process has complete control over the entire server.
- Best practice is to use a **non-root user account** (e.g., `admin`) and grant only the exact administrative commands needed via **`sudo`** (configured safely with **`visudo`**) and **groups** to enforce **segregation of roles and duties**.

---

## 2. Creating, Modifying & Removing Users

### Pitfall of Bare `useradd`
**From the video:**
Running `sudo useradd alexis` without flags creates the account with defaults that are often inconvenient on Debian/Ubuntu (e.g., `/bin/sh` as default shell, no password set, and on some systems no home directory created automatically).

### Deleting a User & Their Home Directory (`userdel`)
```bash
# Remove user 'alexis' AND recursively delete their home directory (-r)
sudo userdel -r alexis
```

### Recommended `useradd` Syntax (from the video)
```bash
sudo useradd -m -c "alexis" -s /bin/bash alexis
```

| Flag | Meaning | Why Include It |
| :---: | :--- | :--- |
| `-m` | Create home directory | Ensures `/home/<username>` is created automatically |
| `-c "<comment>"` | Comment / GECOS field | Stores a human description or full name for the account |
| `-s <shell>` | Login shell | Explicitly sets `/bin/bash` instead of bare `/bin/sh` |

### Setting Passwords & Switching Users
**From the video:**
A newly added user cannot log in with a password until you set one with `passwd`:

```bash
# Change YOUR OWN password
passwd

# Set or change ANOTHER user's password (requires sudo)
sudo passwd alexis

# Switch into another user account
su alexis
```
*(Added explanation: Use `su - alexis` with a dash to load `alexis`'s full login environment and land in `/home/alexis`.)*

If a standard user who is not authorized runs a `sudo` command:
```text
alexis is not in the sudoers file. This incident will be reported.
```

---

## 3. Managing Groups

**From the video:**
Groups let administrators apply permissions collectively ("blanket" permissions) to everyone sharing a role—such as `sudo`, `admin`, or `developers`.

```bash
# View every group defined on the system
cat /etc/group

# Check which groups a specific user belongs to
groups admin
groups alexis

# Create a new group
sudo groupadd developers

# Append (-a) a user to a supplementary group (-G) by group name
sudo usermod -aG developers alexis
sudo usermod -aG admin admin
```

> **Important flag nuance (`-aG` vs. `-g` — from the video + added clarification):**
> - **`-G`** (uppercase) specifies **supplementary group(s)** by name; always pair it with **`-a`** (*append*) so you **add** the user to the new group instead of erasing their existing supplementary groups!
> - **`-g`** (lowercase) changes the user's **primary group** (accepting a group name or numeric GID).

---

## 4. Configuring `sudo` Privileges Safely with `visudo`

**From the video:**
Administrative privileges are defined in `/etc/sudoers`. **Never** edit `/etc/sudoers` directly with `nano` or `vim`—always run:

```bash
sudo visudo
```

**Why `visudo` is mandatory:**
- Before saving, `visudo` **validates syntax and logic**.
- If you introduce a typo (such as stray commas), `visudo` catches it (`syntax error near line 21`) and prompts you to press **`e`** to re-edit rather than saving a broken file that would lock everyone out of `sudo`.

### Anatomy of a `/etc/sudoers` Rule

```text
root          ALL=(ALL:ALL)   ALL
%developers   ALL=(ALL:ALL)   /usr/bin/apt
│             │    │   │      └── Allowed command(s) (full path, or ALL)
│             │    │   └── Run as which group(s)
│             │    └── Run as which user(s)
│             └── Allowed hosts (applies on all hosts/sessions)
└── Username, OR '%groupname' (% prefix denotes a group)
```

### Example 1: Restricting a Single User to One Command
**From the video:**
Under `# User privilege specification`, allow `alexis` to run **only** `apt-get` with `sudo`:

```text
alexis  ALL=(ALL)  /usr/bin/apt-get
```

- Result:
  - `sudo apt-get update` → **Allowed**
  - `sudo vim /etc/ssh/sshd_config` or `sudo cat /etc/shadow` → **Denied** (`Sorry, user alexis is not allowed to execute ... as root`)
  - `cat /etc/passwd` → Works without `sudo` because `/etc/passwd` is world-readable (unlike `/etc/shadow`, which stores password hashes and is root-only).

### Example 2: Granting Group-Based Privileges (`%developers`)
**From the video:**
Prefix a group name with **`%`** (the modulus/percent symbol):

```text
# Developer group specification
%developers  ALL=(ALL:ALL)  /usr/bin/apt
```

- **Tip from the video:** To allow multiple commands in one rule, separate full paths with commas (e.g., `/usr/bin/apt, /usr/bin/apt-get`), or define a **`Cmnd_Alias`** inside `visudo` to group related commands cleanly.

> **Security note (Added explanation — `sudo` & GTFOBins):**
> Be cautious which binaries you allow in `/etc/sudoers`! Allowing `sudo /usr/bin/vim`, `sudo /usr/bin/find`, or even `sudo /usr/bin/apt-get` (via `apt-get changelog` or `-o APT::Update::Pre-Invoke`) can allow a user to **escape to a full root shell** (documented on [GTFOBins](https://gtfobins.github.io/)). Always verify whether a delegated binary supports shell escapes before whitelisting it.

---

## Key Takeaways & Self-Check

- Create interactive Linux users cleanly with `sudo useradd -m -c "<desc>" -s /bin/bash <user>` and set their password with `sudo passwd <user>`.
- Create groups with `sudo groupadd <group>` and add members safely with `sudo usermod -aG <group> <user>`.
- Always edit `/etc/sudoers` via **`sudo visudo`** so syntax errors cannot break `sudo`; prefix group rules with **`%`**.
- **Self-check:**
  1. Why should you always pass `-a` alongside `-G` in `sudo usermod -aG developers alexis`?
  2. What happens if you make a syntax mistake while editing `/etc/sudoers` through `sudo visudo`?
  3. How do you distinguish a user rule from a group rule in `/etc/sudoers`?

---

[← Previous: File Compression & Archiving With tar](12_file_compression_and_archiving_tar.md) | [Course Index](README.md) | [Next: Networking Fundamentals →](14_networking_fundamentals.md)
