# IPTABLES

---

**Chain list per table**
- The Chain dropdown now lists only the built-in chains of the selected table:
  - `filter`: INPUT, FORWARD, OUTPUT
  - `nat`: PREROUTING, INPUT, OUTPUT, POSTROUTING
  - `mangle`: all five
  - `raw`: PREROUTING, OUTPUT
  - `security`: INPUT, FORWARD, OUTPUT
- Custom chains you create with `-N` can live in any table, so type those into "Custom chain name".

**Required vs optional**
- Each section heading now says what is optional, and fields carry a tag:
  - **Chain** reads "required" for `-A -I -D -R -C -P -N -E` and "optional" for `-L -S -F -Z -X`.
  - **Rule number** is required only for `-R`.
  - **New chain name** (`-E`) and **Default policy** (`-P`) are always required when shown.
  - **Match fields** are all optional. With none set, the rule matches every packet.
  - **Module and target fields** that must be filled, such as `--to-destination` for DNAT, `--string` for the string module and `--connlimit-above`, show a "required" tag.
- If a required field is left empty, or only one of the two TCP-flags fields is filled, a yellow warning appears in the notes.

**More examples**
- **Load an example rule** is now a grouped dropdown of about 40 rules:
  - Common rules
  - Protection and abuse control, with SYN flood limits, connection limits per IP, scan drops, SSH rate limiting, string match, time-of-day and ipset
  - NAT and forwarding, with a transparent proxy, a fixed-IP SNAT and a round-robin DNAT
  - Mangle and raw tables, with TCP MSS clamping, packet marking, DSCP, TTL and skipping connection tracking
- **Load a full script** adds a multi-command ruleset, with comments, to the Script box:
  - Web server baseline with default deny
  - SSH brute-force protection using a custom chain
  - NAT gateway for a LAN
  - Port forward to an internal server with hairpin NAT
  - Scan and flood protection
  - Put the default-deny `-P` rule last, as the baseline script does, so you don't lock yourself out over SSH.
 
  ---

These six commands manage Linux firewall rules, split across two dimensions: **IP protocol version** (IPv4 vs. IPv6) and **kernel backend** (legacy `x_tables` vs. modern `nf_tables`).

---

### 1. The Core Split: Protocol & Backend

* **IPv4 vs. IPv6:** `iptables` handles IPv4 traffic, while `ip6tables` handles IPv6 traffic. They maintain completely separate rule tables—blocking an IP in `iptables` does not block its IPv6 equivalent.
* **Legacy vs. NFT Backend:**
* **`-legacy`:** Uses the older Linux kernel subsystem (`ip_tables` / `ip6_tables`). Rules are evaluated linearly, and updating a single rule requires reloading the entire ruleset into the kernel.
* **`-nft`:** Uses the modern **`nf_tables` (nftables)** kernel subsystem while keeping the exact same `iptables` command syntax. It translates your `iptables` commands into `nftables` bytecode so older scripts work on modern Linux distributions without rewriting them.



---

### 2. Command Breakdown

| Command | IP Version | Kernel Backend | Primary Use |
| --- | --- | --- | --- |
| **`iptables`** | IPv4 | System default | Standard IPv4 firewall command. On modern distros (Ubuntu 20.04+, Debian 10+, RHEL 8+), this is usually a symlink pointing to `iptables-nft`. |
| **`ip6tables`** | IPv6 | System default | Standard IPv6 firewall command. Like `iptables`, this typically symlinks to `ip6tables-nft` on modern systems. |
| **`iptables-legacy`** | IPv4 | Old `ip_tables` | Explicitly forces IPv4 rules into the legacy kernel module. Used when running older software or containers (like older Docker/Kubernetes setups) that expect legacy kernel structures. |
| **`iptables-nft`** | IPv4 | Modern `nf_tables` | Explicitly forces IPv4 rules into the modern `nftables` kernel engine using `iptables` syntax. |
| **`ip6tables-legacy`** | IPv6 | Old `ip6_tables` | Explicitly forces IPv6 rules into the legacy kernel module. |
| **`ip6tables-nft`** | IPv6 | Modern `nf_tables` | Explicitly forces IPv6 rules into the modern `nftables` kernel engine using `ip6tables` syntax. |

---

### 3. Why Both Backends Exist on the Same System

Linux distributions include both `-legacy` and `-nft` binaries to prevent silent firewall failures during migration:

* **Invisible Rule Splits:** Rules added with `iptables-legacy` are stored in a different kernel space than rules added with `iptables-nft`. If your host firewall uses `-nft` and a container runtime uses `-legacy`, running `iptables -L` will only show rules from whichever backend `iptables` points to—hiding the other half of your active firewall rules.
* **Checking Your Default:** Run `iptables --version` in your terminal. The output will end with either `(nf_tables)` or `(legacy)`, telling you which backend the default command uses.


---


