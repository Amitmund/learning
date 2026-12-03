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
