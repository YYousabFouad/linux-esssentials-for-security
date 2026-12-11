# `curl` Fundamentals

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=12056s) — *Curl Fundamentals* (`03:20:56` – `03:36:40`)

---

## 1. What Is `curl`?

**From the video:**
**`curl`** (*Client URL*) is a cross-platform command-line tool (Linux, macOS, Windows) for transferring data to or from a network server across many protocols, including **HTTP, HTTPS, FTP, FTPS, SFTP, TFTP, and Telnet**.

### Installation & Documentation
Most Linux distros include `curl` by default. If missing:
```bash
# Debian / Ubuntu
sudo apt-get install curl

# Arch Linux
sudo pacman -S curl

# macOS (Homebrew)
brew install curl

# Explore options and full documentation
curl --help
man curl
```

---

## 2. Fetching Web Pages & Downloading Files

**From the video:**
Always specify the **protocol** (`http://` or `https://`) accurately in `curl`.

### Fetch Page Content to Terminal (stdout)
```bash
curl https://hsploit.com
```

### Save Output with a Custom Filename (`-o` lowercase)
```bash
# Save web page HTML to a chosen path and filename
curl -o ~/Desktop/hsploit.html https://hsploit.com

# Download a binary/ISO file with a custom name (preserve the right extension!)
curl -o ubuntu_iso.iso https://releases.ubuntu.com/.../ubuntu-18.04.2-desktop-amd64.iso
```

### Download Keeping the Server's Original Filename (`-O` uppercase)
```bash
curl -O https://releases.ubuntu.com/.../ubuntu-18.04.2-desktop-amd64.iso
# Automatically saves as: ubuntu-18.04.2-desktop-amd64.iso
```

### Reading `curl`'s Progress Meter
When saving to a file, `curl` prints a transfer status table showing:
- **`% Total` / `Total`:** Total file size to transfer.
- **`% Received` / `Received`:** Bytes downloaded so far.
- **`Average Dload` / `Upload` & `Current Speed`:** Transfer speeds.
- **`Time Total` / `Spent` / `Left`:** Elapsed and estimated remaining time.

---

## 3. Following HTTP Redirects (`-L`)

**From the video:**
Many sites redirect `http://` requests to `https://` (or to another URL) using **HTTP `3xx` status codes** (such as `301 Moved Permanently` or `303`). By default, `curl` does **not** follow redirects and may return an empty response:

```bash
# Returns nothing if http:// redirects to https://
curl http://hsploit.com

# Add -L (--location) to follow redirects automatically
curl -L http://hsploit.com
```

---

## 4. Web Reconnaissance: Headers (`-I`) & Verbose TLS (`-v`)

### A. Inspecting HTTP Response Headers Only (`-I`)
**From the video:**
```bash
curl -I https://hsploit.com
```
In web penetration testing and reconnaissance, response headers immediately leak valuable **fingerprinting** details without downloading the full page:
- **Server / CDN headers:** e.g., `server: cloudflare`, `cf-ray` (Cloudflare edge/request tracing).
- **Backend stack & versions:** e.g., `X-Powered-By: PHP/...`.
- **CMS & plugins:** WordPress `wp-json` links and plugin cookies (e.g., `dwqa_anonymous` revealing the DWQA WordPress plugin).

### B. Verbose Connection & TLS Handshake (`-v`)
**From the video:**
```bash
curl -v https://hsploit.com
```
Shows **both request headers (`>`) and response headers (`<`)** plus full connection/encryption diagnostics (`*`):
- **TLS Handshake:** `Client Hello` → `Server Hello` → encrypted extensions → certificate exchange & verification.
- **Crypto details:** TLS version (e.g., `TLSv1.3`) and negotiated cipher suite.
- **Certificate metadata:** Issuer, start date, and expiration date (great for debugging SSL/TLS certificate errors).

---

## 5. Sending HTTP `POST` Requests (`--data`)

**From the video:**
`curl` can send HTTP `POST` form submissions directly from the CLI—commonly used in **CTFs** (*Capture The Flag*) and authorized login/API testing:

```bash
# Test WordPress login parameters ('log' = username, 'pwd' = password)
curl --data "log=admin&pwd=password" https://wordpress.com/wp-login.php
```

- You can supply form parameters (`--data` or `-d`), spoof cookies (`-b` / `--cookie` — *Added explanation*), or send custom headers (`-H` — *Added explanation*).
- **Tip from the video:** If parameters contain special characters that need **URL-encoding** (for instance when capturing a login request in **Burp Suite**), select the text in Burp and press **`Ctrl + U`** to URL-encode it (or use `curl --data-urlencode` directly — *Added explanation*).

---

## 6. `curl` Flag Quick Reference

| Flag | Purpose | Example |
| :---: | :--- | :--- |
| `-o <file>` | Write output to a custom local file path | `curl -o page.html https://example.com` |
| `-O` | Save file using the remote URL's original filename | `curl -O https://example.com/file.iso` |
| `-L` | Follow HTTP `3xx` redirects | `curl -L http://example.com` |
| `-I` | Fetch HTTP response headers only (`HEAD` request) | `curl -I https://example.com` |
| `-v` | Verbose output (request/response headers + TLS handshake) | `curl -v https://example.com` |
| `--data` / `-d` | Send HTTP `POST` body data | `curl --data "log=admin&pwd=pass" https://example.com/wp-login.php` |

---

## Key Takeaways & Self-Check

- Distinguish **`-o <name>`** (custom filename) from **`-O`** (keep server's filename).
- Pass **`-L`** whenever a URL redirects (such as HTTP → HTTPS).
- Use **`-I`** for fast server/CMS/cookie fingerprinting and **`-v`** to inspect full headers and TLS handshakes.
- **Self-check:**
  1. Why might `curl http://hsploit.com` return an empty response, and which flag resolves it?
  2. What security-relevant information can `curl -I` expose about a web server?
  3. How do you send a `POST` request with form fields `user=test&pass=1234` using `curl`?

---

[← Previous: SSH And SSH Security](17_ssh_and_ssh_security.md) | [Course Index](README.md) | [Next: UFW Firewall →](19_ufw_firewall.md)
