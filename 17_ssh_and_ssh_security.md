# SSH & SSH Security

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=11098s) — *SSH And SSH Security* (`03:04:58` – `03:20:56`)

---

## 1. OpenSSH Client–Server Model

**From the video:**
**SSH** (*Secure Shell*) provides encrypted remote command-line access and file transfer over a **client–server model**. The standard open-source implementation (developed by the OpenBSD project) is **OpenSSH**:

| Role | Package (Ubuntu/Debian) | System-Wide Config File |
| :--- | :--- | :--- |
| **SSH Client** (your workstation) | `openssh-client` | `/etc/ssh/ssh_config` |
| **SSH Server** (remote Linux server) | `openssh-server` | `/etc/ssh/sshd_config` |

```bash
# On the client workstation
sudo apt-get install openssh-client

# On the remote server
sudo apt-get install openssh-server

# Connect to a remote server as user 'admin'
ssh admin@192.168.1.113
```

---

## 2. Hardening the SSH Server (`/etc/ssh/sshd_config`)

**From the video:**
Whenever you set up a remote Linux server, harden `/etc/ssh/sshd_config` first, then restart the SSH daemon (`sshd.service`):

```bash
sudo vim /etc/ssh/sshd_config
```

### Recommended Hardening Directives Discussed in Video

| Directive | Recommended Value | Purpose |
| :--- | :--- | :--- |
| `Port` | e.g., `2220` *(optional)* | Moves SSH off default port `22` (frees port `22` if running a honeypot and cuts automated scanner noise) |
| `ListenAddress` | Specific IP *(optional)* | Restricts which network interface SSH listens on |
| `PermitRootLogin` | **`no`** | **Blocks direct remote login as `root`** — mandatory first hardening step |
| `LoginGraceTime` | e.g., `30s` / `1m` | Limits how long an unauthenticated connection may stay open |
| `StrictModes` | **`yes`** | Ensures SSH refuses keys if `~/.ssh` permissions are dangerously loose |
| `MaxAuthTries` | **`4`** | Limits authentication attempts per connection |
| `MaxSessions` | **`3`** | Limits concurrent multiplexed sessions per connection |
| `PubkeyAuthentication` | **`yes`** | Enables asymmetric SSH key login |
| `PasswordAuthentication` | **`no`** *(after copying key!)* | Disables password login completely, neutralizing SSH password brute-force attacks |

Apply changes after editing `/etc/ssh/sshd_config`:
```bash
sudo systemctl restart sshd.service
```

> **Added explanation (Preventing Lockout):** Always keep your current working SSH session open while testing your new SSH key login in a **second terminal window** before closing out, in case a typo in `sshd_config` blocks new connections. Validate syntax beforehand with `sudo sshd -t`.

---

## 3. Locking the `root` Account Password Locally

**From the video:**
Disabling `PermitRootLogin` stops someone from SSHing directly as `root`, **but** if an attacker compromises `admin` and already knows the `root` password, they could still run `su root`. Locking the `root` password prevents password-based login into `root` while still allowing authorized `sudo` administration:

```bash
# Lock (-l) the root account password
sudo passwd -l root

# Check status (-S) — 'L' confirms the password is locked
sudo passwd -S root
```

---

## 4. Asymmetric SSH Key-Based Authentication

### How SSH Key Authentication Works
**From the video:**
Asymmetric cryptography uses a mathematically linked **key pair**:
- **Public key (`id_rsa.pub`)** — copied onto the **remote server** (`~/.ssh/authorized_keys`). Safe to share.
- **Private key (`id_rsa`)** — stays strictly secret on your **client machine** (always keep a secure backup; if you lose it with password auth disabled, you lose server access).

```mermaid
sequenceDiagram
    participant Client as SSH Client (holds id_rsa)
    participant Server as SSH Server (holds id_rsa.pub)
    Client->>Server: Request SSH login (admin)
    Server->>Client: Send random challenge
    Client->>Client: Prove possession of private key (sign challenge)
    Client->>Server: Send cryptographic proof
    Server->>Server: Verify proof using stored id_rsa.pub
    Server-->>Client: Access granted (no server password needed)
```

> **Added explanation (Cryptographic accuracy note):** In the video, HackerSploit informally describes the client "encrypting a random string with the private key and the server decrypting with the public key." Technically, SSH public-key authentication uses a **digital signature**: the client **signs** session data with its private key, and the server **verifies** that signature using the client's public key—proving the client owns the private key without ever transmitting it.

### Step-by-Step Setup (from the video)

1. **Generate the key pair on your client** *(always set a strong passphrase for extra protection)*:
   ```bash
   ssh-keygen -t rsa
   # Saves private key to ~/.ssh/id_rsa and public key to ~/.ssh/id_rsa.pub
   ```
   *(Added explanation: On modern OpenSSH, `ssh-keygen -t ed25519` is also widely recommended as a faster, modern default alongside `rsa`.)*

2. **Copy your public key to the remote server:**
   ```bash
   ssh-copy-id admin@192.168.1.113
   # Enter admin's password once; appends id_rsa.pub to ~/.ssh/authorized_keys on the server
   ```

3. **Disable password login on the server:**
   Edit `/etc/ssh/sshd_config` → set `PasswordAuthentication no` → `sudo systemctl restart sshd.service`.

4. **Connect using your key:**
   ```bash
   # Default key location (~/.ssh/id_rsa)
   ssh admin@192.168.1.113

   # Custom private key path (-i) — ensure strict 400 permissions first!
   chmod 400 ~/Desktop/id_rsa
   ssh -i ~/Desktop/id_rsa admin@192.168.1.113
   ```

---

## 5. Secure File Transfer with `scp`

**From the video:**
**`scp`** (*Secure Copy*) transfers files securely between your local machine and a remote server over the encrypted SSH protocol.

```bash
# Copy a local file (test.txt) to /home/admin on the remote server
scp test.txt admin@192.168.1.113:/home/admin
```

> **Added explanation (Additional `scp` patterns):**
> - Copy **from remote to local**: `scp admin@192.168.1.113:/home/admin/report.txt .`
> - Copy an entire **directory recursively (`-r`)**: `scp -r ./project admin@192.168.1.113:/home/admin/`
> - Custom SSH port uses **uppercase `-P`**: `scp -P 2220 test.txt admin@192.168.1.113:/home/admin`

---

## Key Takeaways & Self-Check

- Edit `/etc/ssh/sshd_config` (not `ssh_config`) to harden the SSH server, then run `sudo systemctl restart sshd.service`.
- Best baseline SSH hardening: **`PermitRootLogin no`**, lock root password (`sudo passwd -l root`), deploy **`ssh-keygen` + `ssh-copy-id`**, protect private key with **`chmod 400`**, and set **`PasswordAuthentication no`**.
- Use **`scp`** for quick encrypted file transfers over SSH.
- **Self-check:**
  1. What is the difference between `/etc/ssh/ssh_config` and `/etc/ssh/sshd_config`?
  2. Why should you run `chmod 400 id_rsa` on an SSH private key?
  3. Which command copies a local file `backup.tar.gz` to `/tmp` on `192.168.1.113` as user `admin`?

---

[← Previous: Service And Process Management](16_service_and_process_management.md) | [Course Index](README.md) | [Next: Curl Fundamentals →](18_curl_fundamentals.md)
