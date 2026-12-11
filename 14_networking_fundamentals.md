# Networking Fundamentals (`ip`, `ifconfig`, `netstat`, `netdiscover` & DNS)

> **Source:** [Linux Essentials for Ethical Hackers - Full InfoSec Course (HackerSploit / freeCodeCamp)](https://www.youtube.com/watch?v=1hvVcEhcbLM&t=8692s) — *Networking (ifconfig, netstat & netdiscover)* (`02:24:52` – `02:40:46`)

---

## 1. Network Interfaces & Routing (`ip` vs. `ifconfig`)

**From the video:**
While `ifconfig` (from `net-tools`) was historically popular, the modern Linux standard for viewing and managing network interfaces and routes is the **`ip`** utility (`iproute2`).

### Using `ip` (Preferred Modern Standard)
```bash
# Display the kernel routing table (shows default gateway, interface, and source IP)
ip route show

# Display all network interfaces, IPv4/IPv6 addresses, subnet masks, and MAC addresses
ip addr
```
- **`lo` (Loopback):** Virtual internal interface (`127.0.0.1` / `::1`) representing **localhost** (your own machine).
- **`enp2s0` (Ethernet):** Physical wired network adapter showing your LAN IPv4 address (e.g., `192.168.1.x/24`), IPv6 address, and hardware **MAC address**.

### Using `ifconfig` (Legacy Alternative)
```bash
# View all active interfaces
ifconfig

# Filter only IPv4/IPv6 addresses and netmasks using grep
ifconfig | grep inet
```

---

## 2. DHCP & Restarting NetworkManager

**From the video:**
- **`dhclient`** — requests/renews an IPv4 address dynamically from a **DHCP** (*Dynamic Host Configuration Protocol*) server when you are not using a static IP.
- If a network interface or `/etc/hosts` change needs a refresh, restart the **NetworkManager** service:

```bash
# SysVinit style
sudo service network-manager restart

# systemd style (preferred on modern distros)
sudo systemctl restart NetworkManager.service
```

---

## 3. Inspecting Active Connections & Open Ports (`netstat`)

**Original definition (`whatis netstat` from video):**
> `netstat` — print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships.

**Plain-language explanation:** `netstat` shows which services and ports on your machine are **listening** for incoming connections, which **established** connections are active, and which processes own them.

| Command | Flags Explained | What It Shows |
| :--- | :--- | :--- |
| `netstat -r` | `-r` (routing table) | Destination, Gateway, Genmask, Flags, and Interface |
| `netstat -t` | `-t` (TCP) | Active TCP connections (local address, foreign address, port, state) |
| `netstat -l` | `-l` (listening) | All listening sockets across protocols |
| `netstat -lt` | Listening + TCP | Only **listening TCP** ports (e.g., SSH on port `22`) |
| `netstat -lu` | Listening + UDP | Only **listening UDP** ports |
| `sudo netstat -ltp` | Listening + TCP + `-p` (**PID / Program**) | Shows listening TCP ports **and** the exact process ID (PID) and binary name |

**Example workflow from the video:**
```bash
# Start SSH, then verify it is listening with netstat + grep
sudo service ssh start
sudo netstat -ltp | grep ssh
```

> **Added explanation (Modern `ss` Replacement):** Many modern Linux distributions replace `netstat` (`net-tools`) with **`ss`** (*Socket Statistics*, pre-installed with `iproute2`). Its flags mirror `netstat` closely:
> ```bash
> sudo ss -ltupn    # Listening (-l) TCP (-t) & UDP (-u) with PIDs (-p) and numeric ports (-n)
> ```

---

## 4. Local Network Reconnaissance with `netdiscover`

**Original definition (`whatis netdiscover` from video):**
> `netdiscover` — an active/passive ARP reconnaissance tool.

**Plain-language explanation:** **ARP** (*Address Resolution Protocol*) maps IPv4 addresses to physical **MAC addresses** on a local area network (LAN). `netdiscover` sends ARP requests across your local subnet and collects replies to list every live device on the network (routers, PCs, phones, servers) along with its IP, MAC address, and hardware **MAC vendor** (e.g., TP-Link).

**From the video:**
- Pre-installed on offensive distros (Kali/Parrot); on Ubuntu/Debian install it first:
  ```bash
  sudo apt-get install netdiscover
  ```
- Run an ARP scan on your interface (requires `sudo`; press `Ctrl + C` to stop):
  ```bash
  sudo netdiscover -i enp2s0
  ```

---

## 5. DNS Resolution & `/etc/hosts`

**From the video:**
**DNS** (*Domain Name System*) translates human-readable domains (like `google.com`) into IP addresses. Linux uses two key locations:

### A. `/etc/resolv.conf` & `systemd-resolved`
- `/etc/resolv.conf` lists DNS **nameservers** (e.g., `nameserver 8.8.8.8` for Google DNS).
- On modern Ubuntu/systemd systems, `/etc/resolv.conf` is dynamically managed by **`systemd-resolved`** (pointing to the local stub resolver `127.0.0.53`), so manual edits to `/etc/resolv.conf` are temporary.
- Check active upstream DNS servers:
  ```bash
  systemd-resolve --status
  ```
  > **Added explanation:** On newer systemd versions (Ubuntu 22.04+, Fedora, Debian 12+), `systemd-resolve --status` was replaced by **`resolvectl status`**.

### B. Local Host Overrides (`/etc/hosts`)
- `/etc/hosts` maps hostnames to IPs locally **before** querying DNS (default entries map `127.0.0.1` to `localhost` and `127.0.1.1` to your hostname).
- **Sinkholing / Ad-blocking demo from the video:** Mapping a domain to an invalid/null IP (`0.0.0.0`) blocks access to it system-wide:
  ```bash
  sudo vim /etc/hosts
  # Add:
  # 0.0.0.0 google.com
  ```
  After restarting NetworkManager (and clearing browser cache), requesting `google.com` fails/redirects locally. Remember to remove test entries afterward!

---

## Key Takeaways & Self-Check

- Prefer **`ip addr`** and **`ip route show`** over legacy `ifconfig`.
- Audit listening ports and owning PIDs using **`sudo netstat -ltp`** (or modern **`sudo ss -ltupn`**).
- Use **`sudo netdiscover -i <iface>`** to discover live LAN hosts via ARP.
- Remember the difference between **`/etc/resolv.conf`** (DNS servers) and **`/etc/hosts`** (static local hostname-to-IP mappings).
- **Self-check:**
  1. Which `ip` subcommand displays your default gateway?
  2. What does the `-p` flag add to `sudo netstat -ltp`?
  3. How does adding `0.0.0.0 ads.example.com` to `/etc/hosts` block that domain?

---

[← Previous: Users And Groups & Permissions With Visudo](13_users_groups_and_visudo.md) | [Course Index](README.md) | [Next: TOR & Proxychains →](15_tor_and_proxychains.md)
