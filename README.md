# Local Network Port Scanning & Reconnaissance (Task 1)

**Internship:** Elevate Labs — Cyber Security Internship  
**System:** Arch Linux (`wlp0s20f3`)  
**Tools:** `Nmap 7.993`, `Wireshark`, `xsltproc`, `sed`  

##  Objective
Learn to discover open ports on devices in your local network to understand network exposure. 

## Overview
For the first task of the internship, I scanned my local `/24` home network to find active devices, check which TCP ports were open, identify the services running behind them, and verify how Nmap detects port states at the packet level. After documenting the findings and potential security risks, I sanitized all IP and MAC addresses before uploading the reports and screenshots here.

---

## What I Did

1. **Setup & Workspace**  
   Installed Nmap, Wireshark, and `libxslt` on Arch Linux (`sudo pacman -S nmap wireshark-qt libxslt`) and set up `scans/` and `screenshots/` folders to keep the outputs organized.

2. **Finding the Local Subnet**  
   Ran `ip a` to check my network interfaces. Ignoring the virtual Docker and VMware bridges, my active Wi-Fi interface (`wlp0s20f3`) was on `192.168.X.X/XX` (a standard `/24` subnet).

3. **Running the TCP SYN Scan**  
   Ran `sudo nmap -sS 192.168.X.X/XX -oN scans/syn_scan_redacted.txt` to sweep all 256 addresses on the local network. The scan picked up two live hosts: my gateway router (`192.168.X.X`) and my Arch Linux machine (`192.168.X.X`).

4. **Checking Service Versions & Exporting to HTML**  
   To see what software was actually behind the discovered ports, I ran a targeted version scan (`-sV`) on ports `22, 23, 53, 80, 443, 3306` and saved the output as XML (`-oX service_scanoutput.xml`). I then converted that XML file into a clean HTML report using `xsltproc`.

5. **Inspecting Packets in Wireshark**  
   To verify what Nmap was doing on the wire, I started a capture on `wlp0s20f3` with the display filter `ip.addr == 192.168.X.X && tcp` and ran `sudo nmap -sS -p 22,53,80 192.168.X.X`. Watching the frames confirmed how Nmap handles open versus filtered ports without completing a full TCP handshake.

6. **Redacting Sensitive Info**  
   Before pushing anything to GitHub, I used `sed` to replace all IP octets with `192.168.X.X` and the router's MAC address with `XX:XX:XX:XX:XX:XX` across the text and HTML reports. I also removed the raw `.xml` and `.pcapng` files and blacked out any visible IPs/MACs in the screenshots.

---

## Commands & Flags Breakdown

### Nmap Options Used
* **`sudo`** — Runs Nmap with root privileges so it can open raw sockets and craft custom SYN packets. Without `sudo`, Nmap falls back to a standard TCP connect scan (`-sT`).
* **`-sS` (TCP SYN Scan)** — Sends a single `SYN` packet and checks the response without finishing the 3-way handshake. Because the connection is never fully opened, it is faster and leaves fewer application-level logs.
* **`-sV` (Service Version Detection)** — Connects to open ports and sends service probes to read banners, giving the exact software name and version (like `dnsmasq 2.84rc2` or `mini_httpd 1.27`).
* **`-p <ports>`** — Tells Nmap to scan only the listed ports (`22,23,53,80,443,3306`) instead of the default top 1,000, keeping the follow-up scans fast and focused.
* **`-oN <file>`** — Saves the normal terminal output straight to a `.txt` file.
* **`-oX <file>`** — Exports the scan data in XML format so tools like `xsltproc` can render it as HTML.
* **`192.168.X.X/XX`** — CIDR notation for a `/24` subnet (`255.255.255.0`), covering all 256 IPv4 addresses on the local network.

### Other Utilities & Filters
* **`ip a`** — Displays network interfaces and IP assignments on Linux (`iproute2`).
* **`xsltproc <in.xml> -o <out.html>`** — Transforms Nmap's raw XML output into a readable HTML report using Nmap's default XSLT stylesheet.
* **`ip.addr == 192.168.X.X && tcp`** — Wireshark display filter used to isolate only TCP packets moving to or from the gateway.
* **`sed -i -E 's/.../.../g'`** — In-place regex text replacement used to scrub real IP octets and MAC addresses from the report files.

---

## What Wireshark Showed (Port States)

During the capture on `wlp0s20f3`, the packet sequences matched how TCP SYN scanning classifies ports:

* **Open ports (`53`, `80`):** My machine sent `[SYN]`, the gateway replied with `[SYN, ACK]`, and Nmap immediately sent `[RST]` to tear down the half-open connection.
* **Closed ports:** The host sends `[SYN]`, and the target replies immediately with `[RST, ACK]` because nothing is listening on that port.
* **Filtered ports (`22`):** My machine sent `[SYN]` followed by retransmissions, with no reply coming back—meaning the router's firewall silently dropped the packets.

---

## Scan Results

| Host (Redacted) | Port | State | Service & Version | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `192.168.X.X` (Gateway) | `22/tcp` | `filtered` | SSH | Blocked by router firewall |
| `192.168.X.X` (Gateway) | `23/tcp` | `filtered` | Telnet | Blocked by router firewall |
| `192.168.X.X` (Gateway) | `53/tcp` | `open` | DNS (`dnsmasq 2.84rc2`) | Local DNS forwarder/cache |
| `192.168.X.X` (Gateway) | `80/tcp` | `open` | HTTP (`mini_httpd 1.27`) | Unencrypted router web panel |
| `192.168.X.X` (Gateway) | `443/tcp` | `open` | HTTPS (`mini_httpd 1.27`) | Encrypted router web panel |
| `192.168.X.X` (Arch Linux) | `3306/tcp` | `open` | MySQL (`MariaDB`) | Listening on LAN interface |

---

## Security Risks & How to Fix Them

### 1. Ports `22/tcp` (SSH) & `23/tcp` (Telnet) — `filtered`
* **Why it matters:** Telnet sends everything—including usernames and passwords—in plain text, so anyone sniffing local traffic can read credentials easily. SSH is encrypted, though exposed SSH ports are constantly targeted by brute-force scripts.
* **Fix:** Keep Telnet disabled permanently in the router settings. If SSH is ever enabled on local machines, disable password logins (`PasswordAuthentication no`), use SSH keys instead, and restrict access to trusted devices.

### 2. Port `53/tcp` (DNS — `dnsmasq 2.84rc2`) — `open`
* **Why it matters:** Port 53 handles DNS lookups (TCP is used for larger DNS replies and zone transfers). If a DNS resolver is accidentally exposed to the WAN side, attackers can abuse it for DNS amplification DDoS attacks. Also, `dnsmasq 2.84rc2` is an older build missing patches for DNS cache poisoning (`CVE-2021-3448`) and DoS bugs (`CVE-2022-0934`).
* **Fix:** Make sure DNS queries are only accepted on the internal LAN interface and blocked on the WAN side, and check for a router firmware update that ships a newer `dnsmasq` release (`2.90+`).

### 3. Ports `80/tcp` & `443/tcp` (Web Admin — `mini_httpd 1.27`) — `open`
* **Why it matters:** Logging into the router over HTTP (`80/tcp`) sends credentials unencrypted across the Wi-Fi network. On top of that, `mini_httpd 1.27` is dated and carries known issues like an arbitrary file read vulnerability (`CVE-2018-18778`).
* **Fix:** Force HTTPS-only access (or redirect port 80 to 443), confirm **Remote WAN Management** is turned off so the login page isn't exposed to the internet, use a strong admin password, and update the router firmware if a newer version is available.

### 4. Port `3306/tcp` (MariaDB) — `open`
* **Why it matters:** On my Arch Linux machine, MariaDB is bound to the local network IP (`192.168.X.X`) rather than `127.0.0.1`. That means any other device connected to the same Wi-Fi network can reach the database port and attempt logins or banner enumeration.
* **Fix:**
  * Restrict MariaDB to localhost by adding `bind-address = 127.0.0.1` under `[mysqld]` in `/etc/my.cnf.d/server.cnf`, then restart it (`sudo systemctl restart mariadb`).
  * Block inbound port `3306` on the host firewall (`nftables` or `ufw`).
  * Run `sudo mariadb-secure-installation` to remove test databases, anonymous users, and remote root access.

---

## Files in This Repo
* `README.md` — Write-up of the workflow, flags, findings, and mitigations.
* `scans/syn_scan_redacted.txt` — Sanitized Nmap TCP SYN scan output.
* `scans/service_scan_report_redacted.html` — Sanitized HTML service version report.
* `screenshots/01_nmap_syn_scan.png` — Redacted Nmap scan screenshot.
* `screenshots/02_wireshark_syn_handshake.png` — Redacted Wireshark TCP SYN capture screenshot.
