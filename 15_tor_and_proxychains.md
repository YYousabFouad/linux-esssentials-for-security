# Tor & Proxychains

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=9646s) — *TOR & Proxychains* (`02:40:46` – `02:47:28`)

---

## 1. Overview: Anonymizing CLI & App Traffic

**From the video:**
Combining the **Tor service** with **Proxychains** lets you route traffic from almost any Linux TCP command-line or GUI application (such as Firefox, `ssh`, `telnet`, or `nmap`) through the Tor anonymity network or custom proxy chains.

```text
[CLI Tool / Firefox] ──> [Proxychains] ──> [Tor Local SOCKS Proxy (127.0.0.1:9050)] ──> [Tor Onion Nodes] ──> [Target]
```

*(Note from video: Neither tool is pre-installed on standard Ubuntu/Debian desktops, though they come pre-installed on offensive distributions like Kali Linux and Parrot OS.)*

---

## 2. Installing & Starting the Tor Service

**Original definition (`whatis tor` / `man tor` from video):**
> `tor` — The second-generation onion router; a connection-oriented anonymizing communication service that builds a source-routed virtual circuit through a set of nodes for TCP traffic.

**Plain-language explanation:** We are installing the **Tor background service (daemon)**—*not* the Tor Browser—so local tools can tunnel TCP connections through Tor's local **SOCKS** proxy (**SOCKS4 / SOCKS5** are general-purpose proxy protocols that forward TCP traffic).

**From the video:**
```bash
# Install the Tor service
sudo apt-get install tor

# Start and verify the Tor service using systemd
sudo systemctl start tor
sudo systemctl status tor

# Confirm Tor is listening on localhost port 9050
netstat -lt | grep 9050
# Expected: tcp  0  0  localhost:9050  0.0.0.0:*  LISTEN
```

---

## 3. Installing & Configuring Proxychains

**From the video:**
```bash
sudo apt-get install proxychains
sudo vim /etc/proxychains.conf
```
*(Added explanation: On newer Ubuntu/Debian/Kali versions, the modern actively maintained package is often `proxychains4`, configured via `/etc/proxychains4.conf`.)*

### Key Settings in `/etc/proxychains.conf`

#### A. Proxy Chain Mode *(Uncomment **only ONE** mode!)*

| Mode | Behavior (from video) | Best Use Case |
| :--- | :--- | :--- |
| `dynamic_chain` | Routes through proxies in list order, **skipping dead/offline proxies** (at least one proxy must be online). | Reliable general proxying with multiple proxies |
| `strict_chain` | Routes through **every** proxy in exact order; fails if any single proxy is down. | Enforcing a fixed multi-hop route |
| `random_chain` | Picks proxies in a **random order** for each connection *(Instructor's choice in video)*. | Testing **IDS** (*Intrusion Detection Systems*) or rotating exit routes |

#### B. Preventing DNS Leaks (`proxy_dns`)
- Ensure **`proxy_dns`** is **uncommented**.
- **Why it matters:** Without `proxy_dns`, your application may route web/TCP traffic through Tor while still sending DNS lookups directly to your ISP's DNS server—leaking your real geographic location and identity.

#### C. Adding Tor to `[ProxyList]`
At the bottom of `/etc/proxychains.conf`, Tor's default `socks4` entry is usually present; HackerSploit adds **`socks5`** right below it on `127.0.0.1 9050`:

```ini
[ProxyList]
# defaults set to "tor"
socks4  127.0.0.1 9050
socks5  127.0.0.1 9050
```
*(You can also list custom HTTP, SOCKS4, or SOCKS5 proxies here instead of Tor.)*

---

## 4. Using & Testing Proxychains

**From the video:**
Make sure the `tor` service is running, then prepend `proxychains` to any supported command:

```bash
# Launch Firefox through Tor and check IP + DNS leak status
proxychains firefox dnsleaktest.com

# Other tools you can wrap with proxychains
proxychains ssh user@target-ip
proxychains telnet target-ip 80
```

- On **dnsleaktest.com**, click **Standard test**:
  - Verify your visible IP is a Tor exit node (not your home/ISP IP).
  - Verify the resolved DNS servers belong to Tor exit infrastructure (e.g., German servers in the video) rather than your local ISP.
- Expect noticeably slower speeds through Tor compared to a direct connection or fast private proxy because traffic bounces across multiple encrypted relays.

> **Security note (Added explanation):**
> - **Close existing Firefox windows first** before running `proxychains firefox`; otherwise Firefox silently opens a tab in the existing unproxied browser process!
> - **TCP only:** Tor only anonymizes **TCP** traffic (not raw ICMP `ping` or UDP). When running `nmap` through Proxychains, use full TCP connect scans (`proxychains nmap -sT -Pn <target>`).

---

## Key Takeaways & Self-Check

- The Tor daemon listens locally on **`127.0.0.1:9050`**; verify it with `systemctl status tor` and `netstat -lt | grep 9050`.
- In `/etc/proxychains.conf`, uncomment **only one** chain mode (`dynamic_chain`, `strict_chain`, or `random_chain`), keep **`proxy_dns`** enabled, and include `socks5 127.0.0.1 9050`.
- Always test anonymity and DNS leak prevention (e.g., via `dnsleaktest.com`) before relying on a proxy chain.
- **Self-check:**
  1. Why must `proxy_dns` stay uncommented in `/etc/proxychains.conf`?
  2. What happens if you leave both `strict_chain` and `random_chain` uncommented?
  3. On which local IP and port does the Tor service listen by default?

---

[← Previous: Networking Fundamentals](14_networking_fundamentals.md) | [Course Index](README.md) | [Next: Service And Process Management →](16_service_and_process_management.md)
