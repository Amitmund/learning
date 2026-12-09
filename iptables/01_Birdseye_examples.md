This comprehensive field manual covers Linux firewalling across all six binaries (`iptables`, `ip6tables`, `iptables-legacy`, `iptables-nft`, `ip6tables-legacy`, `ip6tables-nft`), organized from fundamental inspection to kernel-level packet manipulation and complete production scripts.

---

![Netfilter-packate-traversal1](https://cdn.jsdelivr.net/gh/Amitmund/amitmund.github.io@main/docs/iptables/images/netfilter-packate-traversal1.png)

And Anoter view:

![Netfilter-packate-traversal2](https://cdn.jsdelivr.net/gh/Amitmund/amitmund.github.io@main/docs/iptables/images/netfilter-packate-traversal2.png)


---

## Tier 1: Beginner — Inspection, Defaults, and Basic Filtering (1–25)

*Focus: Viewing rules, setting policies, allowing basic services, and managing rule positions.*

1. **List IPv4 rules with line numbers and numeric IPs/ports (no DNS lookups):**
`sudo iptables -L -v -n --line-numbers`
2. **List IPv6 rules with counters:**
`sudo ip6tables -L -v -n`
3. **Print active IPv4 rules in copy-pasteable command syntax:**
`sudo iptables -S`
4. **Print active rules specifically in the NAT table:**
`sudo iptables -t nat -S`
5. **Check whether the default `iptables` binary uses the `nf_tables` or `legacy` backend:**
`iptables --version`
6. **List rules explicitly from the legacy IPv4 kernel backend (crucial when debugging older Docker/K8s setups):**
`sudo iptables-legacy -L -v -n`
7. **List rules explicitly from the modern `nf_tables` IPv4 backend:**
`sudo iptables-nft -L -v -n`
8. **List rules explicitly from the legacy IPv6 backend:**
`sudo ip6tables-legacy -L -v -n`
9. **List rules explicitly from the modern `nf_tables` IPv6 backend:**
`sudo ip6tables-nft -L -v -n`
10. **Allow all traffic on the local loopback interface (`lo`):**
`sudo iptables -A INPUT -i lo -j ACCEPT`
11. **Allow IPv6 loopback traffic:**
`sudo ip6tables -A INPUT -i lo -j ACCEPT`
12. **Allow incoming SSH (TCP port 22):**
`sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT`
13. **Allow incoming HTTP (TCP port 80) and HTTPS (TCP port 443) in a single rule:**
`sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT`
14. **Allow incoming DNS queries (UDP port 53):**
`sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT`
15. **Block a specific malicious IPv4 address at the top of the chain (`-I`):**
`sudo iptables -I INPUT 1 -s 203.0.113.50 -j DROP`
16. **Block an entire IPv4 subnet (CIDR block):**
`sudo iptables -A INPUT -s 198.51.100.0/24 -j DROP`
17. **Block a specific IPv6 address:**
`sudo ip6tables -I INPUT 1 -s 2001:db8:dead:beef::1 -j DROP`
18. **Block an IPv6 `/64` prefix:**
`sudo ip6tables -A INPUT -s 2001:db8:bad:cafe::/64 -j DROP`
19. **Block outbound traffic to a specific destination IP:**
`sudo iptables -A OUTPUT -d 192.0.2.99 -j REJECT`
20. **Reject traffic actively with a TCP Reset instead of silently dropping it:**
`sudo iptables -A INPUT -p tcp --dport 23 -j REJECT --reject-with tcp-reset`
21. **Delete rule number 3 from the `INPUT` chain:**
`sudo iptables -D INPUT 3`
22. **Delete a rule by matching its exact specification:**
`sudo iptables -D INPUT -s 203.0.113.50 -j DROP`
23. **Replace rule number 2 in `INPUT` with a new rule:**
`sudo iptables -R INPUT 2 -p tcp --dport 2222 -j ACCEPT`
24. **Zero out packet and byte counters on all chains:**
`sudo iptables -Z`
25. **Flush (delete) all rules in the `filter` table (ensure default policy is `ACCEPT` first to avoid SSH lockout):**
`sudo iptables -F`

---

## Tier 2: Intermediate — Stateful Tracking, ICMPv6, Logging, and Custom Chains (26–55)

*Focus: Connection tracking (`conntrack`), IPv6 neighbor discovery survival, rate-limiting, and custom chains.*

26. **Allow established and related return traffic (core of every stateful firewall):**
`sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`
27. **Allow established and related IPv6 traffic:**
`sudo ip6tables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`
28. **Drop malformed/invalid packets that do not belong to any valid connection:**
`sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP`
29. **Allow IPv4 ping (`echo-request`) with a rate limit of 2 per second:**
`sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 2/sec --limit-burst 5 -j ACCEPT`
30. **Allow essential ICMPv6 Neighbor Discovery and Path MTU Discovery (mandatory for IPv6 connectivity):**
`sudo ip6tables -A INPUT -p icmpv6 -m icmpv6 --icmpv6-type neighbor-solicitation -j ACCEPT`
31. **Allow ICMPv6 Neighbor Advertisement:**
`sudo ip6tables -A INPUT -p icmpv6 -m icmpv6 --icmpv6-type neighbor-advertisement -j ACCEPT`
32. **Allow ICMPv6 Router Advertisement:**
`sudo ip6tables -A INPUT -p icmpv6 -m icmpv6 --icmpv6-type router-advertisement -j ACCEPT`
33. **Allow ICMPv6 Packet Too Big (prevents IPv6 blackhole connections):**
`sudo ip6tables -A INPUT -p icmpv6 -m icmpv6 --icmpv6-type packet-too-big -j ACCEPT`
34. **Allow DHCPv6 client responses on UDP port 546:**
`sudo ip6tables -A INPUT -p udp --sport 547 --dport 546 -j ACCEPT`
35. **Create a new user-defined custom chain named `SSH_GUARD`:**
`sudo iptables -N SSH_GUARD`
36. **Jump new TCP port 22 connections into the `SSH_GUARD` custom chain:**
`sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j SSH_GUARD`
37. **Return from a custom chain back to the calling chain (`RETURN`):**
`sudo iptables -A SSH_GUARD -s 10.0.0.0/8 -j RETURN`
38. **Rename a custom chain from `SSH_GUARD` to `SSH_FILTER`:**
`sudo iptables -E SSH_GUARD SSH_FILTER`
39. **Delete an empty custom chain:**
`sudo iptables -X SSH_FILTER`
40. **Allow traffic only from a specific physical MAC address:**
`sudo iptables -A INPUT -m mac --mac-source 00:1A:2B:3C:4D:5E -j ACCEPT`
41. **Allow access to internal web app only during business hours (UTC):**
`sudo iptables -A INPUT -p tcp --dport 8443 -m time --timestart 09:00 --timestop 17:00 --weekdays Mon,Tue,Wed,Thu,Fri --utc -j ACCEPT`
42. **Log dropped packets with a custom kernel log prefix and rate limit (prevents disk-filling log floods):**
`sudo iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "FW-DROP: " --log-level 4`
43. **Allow traffic from any interface EXCEPT the public WAN interface (`eth0`):**
`sudo iptables -A INPUT ! -i eth0 -j ACCEPT`
44. **Restrict outbound SMTP (port 25) to only the `postfix` local system user (`uid 108`):**
`sudo iptables -A OUTPUT -p tcp --dport 25 -m owner ! --uid-owner 108 -j REJECT`
45. **Force legacy backend for a specific rate-limit rule on a legacy host:**
`sudo iptables-legacy -A INPUT -p tcp --dport 80 -m limit --limit 25/sec --limit-burst 100 -j ACCEPT`
46. **Force `nf_tables` backend for IPv6 HTTP/HTTPS filtering:**
`sudo ip6tables-nft -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT`
47. **Block packets with IPv6 Routing Header Type 0 (deprecated source-routing attack vector):**
`sudo ip6tables -A INPUT -m rt --rt-type 0 -j DROP`
48. **Match packets by IPv4 address type (drop packets claiming to be from broadcast addresses):**
`sudo iptables -A INPUT -m addrtype --src-type BROADCAST -j DROP`
49. **Allow a contiguous port range (e.g., passive FTP or WebRTC media ports):**
`sudo iptables -A INPUT -p udp --dport 10000:20000 -j ACCEPT`
50. **Drop fragmented IPv4 packets after the first fragment:**
`sudo iptables -A INPUT -f -j DROP`
51. **Check programmatically (in scripts) whether a rule already exists (`-C` returns exit code `0` if present):**
`sudo iptables -C INPUT -p tcp --dport 22 -j ACCEPT`
52. **Insert a rule with custom initial packet/byte counters (`-c`):**
`sudo iptables -I INPUT 1 -p tcp --dport 443 -c 0 0 -j ACCEPT`
53. **Use `-w` (wait) to avoid `xtables` lock contention when multiple scripts modify rules concurrently:**
`sudo iptables -w 5 -A INPUT -p tcp --dport 8080 -j ACCEPT`
54. **Set default `INPUT` policy to `DROP`:**
`sudo iptables -P INPUT DROP`
55. **Set default `FORWARD` policy to `DROP` on both IPv4 and IPv6:**
`sudo iptables -P FORWARD DROP && sudo ip6tables -P FORWARD DROP`

---

## Tier 3: Advanced — NAT, Port Forwarding, Load Balancing, and Anti-Abuse (56–85)

*Focus: `nat` table (`PREROUTING`, `POSTROUTING`), `hashlimit`, `connlimit`, `recent`, and `ipset`.*

56. **Enable dynamic source NAT (`MASQUERADE`) for a LAN (`eth1`) sharing a dynamic WAN IP (`eth0`):**
`sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`
57. **Enable static Source NAT (`SNAT`) for a LAN using a fixed public IPv4 address:**
`sudo iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -o eth0 -j SNAT --to-source 203.0.113.10`
58. **Port-forward external TCP port 8080 on `eth0` to internal server `10.10.0.50:80` (`DNAT`):**
`sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 8080 -j DNAT --to-destination 10.10.0.50:80`
59. **Allow the forwarded `DNAT` traffic through the `FORWARD` chain:**
`sudo iptables -A FORWARD -i eth0 -o eth1 -p tcp -d 10.10.0.50 --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`
60. **Hairpin NAT (NAT loopback) so internal LAN clients can reach the forwarded public IP:**
`sudo iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -d 10.10.0.50 -p tcp --dport 80 -j MASQUERADE`
61. **Transparent HTTP proxy redirection (redirect local outbound port 80 to local Squid proxy on 3128):**
`sudo iptables -t nat -A PREROUTING -i eth1 -p tcp --dport 80 -j REDIRECT --to-ports 3128`
62. **Force all LAN DNS queries to use a local DNS resolver (`10.10.0.1`) regardless of client DNS settings:**
`sudo iptables -t nat -A PREROUTING -i eth1 -p udp --dport 53 -j DNAT --to-destination 10.10.0.1:53`
63. **IPv6 NAT66 Masquerade (used in specific container/overlay networks via `ip6tables-nft`):**
`sudo ip6tables-nft -t nat -A POSTROUTING -o eth0 -j MASQUERADE`
64. **Distribute incoming HTTP connections across 3 backend servers using `nth` packet round-robin:**
`sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -m statistic --mode nth --every 3 --packet 0 -j DNAT --to-destination 10.10.0.11:80`
65. **Distribute traffic probabilistically (33% weight to one backend):**
`sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -m statistic --mode random --probability 0.33 -j DNAT --to-destination 10.10.0.12:80`
66. **Limit concurrent TCP connections per single IPv4 host to 30 on port 443 (`connlimit`):**
`sudo iptables -A INPUT -p tcp --syn --dport 443 -m connlimit --connlimit-above 30 --connlimit-mask 32 -j REJECT --reject-with tcp-reset`
67. **Limit concurrent IPv6 connections per `/64` prefix (prevents attackers rotating through trillions of IPs in one `/64`):**
`sudo ip6tables -A INPUT -p tcp --syn --dport 443 -m connlimit --connlimit-above 50 --connlimit-mask 64 -j DROP`
68. **Per-IP SYN flood protection using `hashlimit`:**
`sudo iptables -A INPUT -p tcp --syn -m hashlimit --hashlimit-name syn_flood --hashlimit-mode srcip --hashlimit-above 15/sec --hashlimit-burst 30 -j DROP`
69. **Per-`/64` subnet UDP flood protection for IPv6:**
`sudo ip6tables -A INPUT -p udp -m hashlimit --hashlimit-name v6_udp --hashlimit-mode srcip --hashlimit-srcmask 64 --hashlimit-above 100/sec --hashlimit-burst 200 -j DROP`
70. **SSH brute-force mitigation — Step 1: record new SSH connection attempts in `recent` list:**
`sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH_BRUTE --set`
71. **SSH brute-force mitigation — Step 2: drop IPs making 4 or more attempts within 60 seconds:**
`sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH_BRUTE --update --seconds 60 --hitcount 4 -j DROP`
72. **Match millions of blacklisted IPs in $O(1)$ constant time using `ipset`:**
`sudo iptables -I INPUT 1 -m set --match-set threat_feed src -j DROP`
73. **Match IPv6 `ipset` blacklist using `ip6tables-nft`:**
`sudo ip6tables-nft -I INPUT 1 -m set --match-set threat_feed_v6 src -j DROP`
74. **Block BitTorrent handshake strings in forwarded traffic using Boyer-Moore (`bm`) payload inspection:**
`sudo iptables -A FORWARD -p tcp -m string --string "BitTorrent protocol" --algo bm -j DROP`
75. **Drop DNS queries for a specific domain using hex-encoded DNS wire format (`\x07example\x03com`):**
`sudo iptables -A INPUT -p udp --dport 53 -m string --hex-string "|07|example|03|com|" --algo kmp -j DROP`
76. **Drop spoofed private RFC1918 source addresses arriving on the public WAN interface (`eth0`):**
`sudo iptables -A INPUT -i eth0 -s 10.0.0.0/8 -j DROP`
77. **Drop IPv6 Unique Local Addresses (`fc00::/7`) arriving from the public internet:**
`sudo ip6tables -A INPUT -i eth0 -s fc00::/7 -j DROP`
78. **Drop abnormally tiny TCP SYN packets (potential crafted scan/exploit packets):**
`sudo iptables -A INPUT -p tcp --syn -m length --length 0:40 -j DROP`
79. **Drop Ping of Death / oversized ICMP packets:**
`sudo iptables -A INPUT -p icmp --icmp-type echo-request -m length --length 1000:65535 -j DROP`
80. **Map an entire `/24` subnet to another `/24` subnet 1-to-1 using `NETMAP`:**
`sudo iptables -t nat -A PREROUTING -d 198.51.100.0/24 -j NETMAP --to 10.50.0.0/24`
81. **Force `iptables-legacy` SNAT for legacy container bridges (`docker0`):**
`sudo iptables-legacy -t nat -A POSTROUTING -s 172.17.0.0/16 ! -o docker0 -j MASQUERADE`
82. **Force `iptables-nft` DNAT for modern Kubernetes/CNI service routing:**
`sudo iptables-nft -t nat -A PREROUTING -p tcp -d 10.96.0.1 --dport 443 -j DNAT --to-destination 192.168.1.20:6443`
83. **Allow only original-direction packets on a custom policy chain (`--ctdir ORIGINAL`):**
`sudo iptables -A FORWARD -m conntrack --ctdir ORIGINAL -i eth1 -o eth0 -j ACCEPT`
84. **Protect against port-scan reconnaissance by dropping TCP packets with FIN set without ACK:**
`sudo iptables -A INPUT -p tcp --tcp-flags ACK,FIN FIN -j DROP`
85. **Protect against XMAS tree port scans (`FIN,PSH,URG` all set):**
`sudo iptables -A INPUT -p tcp --tcp-flags ALL FIN,PSH,URG -j DROP`

---

## Tier 4: God-Like Expert — `raw`, `mangle`, `security` Tables, `NFQUEUE`, `TPROXY`, and Policy Routing (86–110)

*Focus: Pre-conntrack filtering (`raw`), packet mangling (`mangle`), SELinux labels (`security`), userspace IDS/IPS (`NFQUEUE`), and kernel debugging (`TRACE`).*

86. **Drop TCP NULL scans in the `raw` table BEFORE `conntrack` allocates state memory (DDoS resilience):**
`sudo iptables -t raw -A PREROUTING -p tcp --tcp-flags ALL NONE -j DROP`
87. **Drop invalid `SYN,FIN` combinations in the `raw` table at earliest hook (`PREROUTING`):**
`sudo iptables -t raw -A PREROUTING -p tcp --tcp-flags SYN,FIN SYN,FIN -j DROP`
88. **Bypass connection tracking (`NOTRACK`) for high-volume authoritative DNS traffic to prevent `nf_conntrack` table exhaustion:**
`sudo iptables -t raw -A PREROUTING -p udp --dport 53 -j CT --notrack`
89. **Pair outbound `NOTRACK` for DNS replies so `conntrack` doesn't treat them as `INVALID`:**
`sudo iptables -t raw -A OUTPUT -p udp --sport 53 -j CT --notrack`
90. **Enable live packet-by-packet kernel netfilter tracing for debugging complex rulesets (`TRACE`):**
`sudo iptables -t raw -A PREROUTING -p tcp --dport 443 -s 203.0.113.5 -j TRACE`
91. **Enable live IPv6 netfilter tracing in the `raw` table:**
`sudo ip6tables-nft -t raw -A PREROUTING -p tcp --dport 443 -j TRACE`
92. **Clamp TCP Maximum Segment Size (MSS) to Path MTU in `mangle` (fixes broken HTTPS over VPNs/PPPoE/WireGuard):**
`sudo iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`
93. **Clamp IPv6 TCP MSS to Path MTU for IPv6-over-IPv4 tunnels:**
`sudo ip6tables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu`
94. **Mark packets (`fwmark 0x1`) for policy-based routing (`ip rule add fwmark 0x1 table 100`) to route specific traffic over a VPN:**
`sudo iptables -t mangle -A OUTPUT -p tcp --dport 443 -m owner --uid-owner 1001 -j MARK --set-mark 0x1`
95. **Save packet mark onto the connection tracking entry (`CONNMARK --save-mark`) so all packets in the flow inherit it:**
`sudo iptables -t mangle -A POSTROUTING -j CONNMARK --save-mark`
96. **Restore connection mark back onto incoming reply packets (`CONNMARK --restore-mark`) for symmetric multi-WAN routing:**
`sudo iptables -t mangle -A PREROUTING -j CONNMARK --restore-mark`
97. **Mark VoIP SIP/RTP packets with DSCP `EF` (Expedited Forwarding `0x2e`) for QoS priority queuing:**
`sudo iptables -t mangle -A POSTROUTING -p udp -m multiport --dports 5060,10000:20000 -j DSCP --set-dscp 0x2e`
98. **Normalize outbound IPv4 TTL to `64` to hide behind-NAT router topology:**
`sudo iptables -t mangle -A POSTROUTING -o eth0 -j TTL --ttl-set 64`
99. **Normalize outbound IPv6 Hop Limit to `64` (`HL` target in `ip6tables`):**
`sudo ip6tables -t mangle -A POSTROUTING -o eth0 -j HL --hl-set 64`
100. **Send suspicious HTTP traffic to a userspace Intrusion Prevention System (Suricata/Snort) via `NFQUEUE` with fail-open bypass:**
`sudo iptables -A INPUT -p tcp --dport 80 -j NFQUEUE --queue-num 0 --queue-bypass`
101. **Load-balance `NFQUEUE` across 4 CPU cores (`queues 0..3`) for multi-threaded Suricata inspection:**
`sudo iptables -A FORWARD -j NFQUEUE --queue-balance 0:3 --queue-bypass`
102. **Transparently intercept traffic without modifying destination IP (`TPROXY` in `mangle` for Envoy/HAProxy):**
`sudo iptables -t mangle -A PREROUTING -p tcp --dport 443 -j TPROXY --on-port 15001 --tproxy-mark 0x1/0x1`
103. **Apply SELinux security context marks (`SECMARK`) in the `security` table for mandatory access control:**
`sudo iptables -t security -A INPUT -p tcp --dport 22 -j SECMARK --selctx system_u:object_r:ssh_packet_t:s0`
104. **Save the connection's SELinux mark (`CONNSECMARK`) so return packets carry the same security label:**
`sudo iptables -t security -A INPUT -m state --state NEW -j CONNSECMARK --save`
105. **Match traffic using eBPF cgroup v2 paths (`--path`) to filter specific systemd services or containers:**
`sudo iptables -A OUTPUT -m cgroup --path "system.slice/nginx.service" -p tcp --dport 443 -j ACCEPT`
106. **Match packets using a pinned eBPF program (`--object-pinned`) inside an `iptables` rule (bridging `iptables` and eBPF):**
`sudo iptables -A INPUT -m bpf --object-pinned /sys/fs/bpf/packet_filter -j DROP`
107. **Inspect `iptables-nft` rules translated into native `nftables` syntax to audit kernel bytecode:**
`sudo nft list ruleset`
108. **Migrate a full legacy ruleset directly into `nf_tables` format cleanly:**
`iptables-legacy-save | iptables-nft-restore`
109. **Atomically restore a large ruleset without dropping packets mid-load (`--noflush` or single-transaction restore):**
`sudo iptables-nft-restore < /etc/iptables/rules.v4`
110. **Watch real-time packet/byte hit counters across all chains every 1 second to pinpoint active rules:**
`watch -n 1 'sudo iptables -L -v -n'`

---

## Tier 5: Production Ready-to-Run Scripts with Explanations

### Script 1: Dual-Stack Production Web Server Hardening (`iptables-nft` + `ip6tables-nft`)

**What it solves:** Secures a public-facing Linux server on both IPv4 and IPv6 simultaneously, prevents SSH lockout, mitigates SYN floods and SSH brute-force attacks, and ensures IPv6 Neighbor Discovery does not break.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Explicitly use the modern nf_tables backend for both IPv4 and IPv6
IPT4="iptables-nft -w 5"
IPT6="ip6tables-nft -w 5"

# 1. Reset policies to ACCEPT before flushing so existing SSH sessions don't drop
for cmd in "$IPT4" "$IPT6"; do
    $cmd -P INPUT ACCEPT
    $cmd -P FORWARD ACCEPT
    $cmd -P OUTPUT ACCEPT
    $cmd -F
    $cmd -X
    $cmd -t raw -F
done

# 2. Early drop of malformed TCP scans in RAW table (before conntrack memory is used)
for cmd in "$IPT4" "$IPT6"; do
    $cmd -t raw -A PREROUTING -p tcp --tcp-flags ALL NONE -j DROP
    $cmd -t raw -A PREROUTING -p tcp --tcp-flags ALL FIN,PSH,URG -j DROP
    $cmd -t raw -A PREROUTING -p tcp --tcp-flags SYN,FIN SYN,FIN -j DROP
done

# 3. Loopback & Stateful Connection Tracking
for cmd in "$IPT4" "$IPT6"; do
    $cmd -A INPUT -i lo -j ACCEPT
    $cmd -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
    $cmd -A INPUT -m conntrack --ctstate INVALID -j DROP
done

# 4. ICMP (v4) and mandatory ICMPv6 Neighbor/Path MTU Discovery
$IPT4 -A INPUT -p icmp --icmp-type echo-request -m limit --limit 2/sec --limit-burst 5 -j ACCEPT
for type in destination-unreachable packet-too-big time-exceeded parameter-problem \
            echo-request echo-reply router-solicitation router-advertisement \
            neighbor-solicitation neighbor-advertisement; do
    $IPT6 -A INPUT -p icmpv6 --icmpv6-type "$type" -j ACCEPT
done

# 5. Anti-DDoS SYN Flood protection per source (per IP for v4, per /64 for v6)
$IPT4 -A INPUT -p tcp --syn -m hashlimit --hashlimit-name syn4 \
      --hashlimit-mode srcip --hashlimit-above 20/sec --hashlimit-burst 40 -j DROP
$IPT6 -A INPUT -p tcp --syn -m hashlimit --hashlimit-name syn6 \
      --hashlimit-mode srcip --hashlimit-srcmask 64 --hashlimit-above 20/sec --hashlimit-burst 40 -j DROP

# 6. SSH with Brute-Force Protection (max 4 new connections per 60s)
for cmd in "$IPT4" "$IPT6"; do
    $cmd -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH --set
    $cmd -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH --update --seconds 60 --hitcount 4 -j DROP
    $cmd -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
done

# 7. Public Web Traffic (HTTP/HTTPS)
for cmd in "$IPT4" "$IPT6"; do
    $cmd -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT
done

# 8. Rate-limited logging + Default DROP Policy
for cmd in "$IPT4" "$IPT6"; do
    $cmd -A INPUT -m limit --limit 5/min -j LOG --log-prefix "FW-INPUT-DROP: " --log-level 4
    $cmd -P INPUT DROP
    $cmd -P FORWARD DROP
done

echo "Dual-stack firewall applied successfully."

```

---

### Script 2: Dual-WAN Policy Routing & MSS Clamping (`mangle` + `nat`)

**What it solves:** Routes regular office traffic over a primary ISP (`eth0`) while forcing backup/HTTPS traffic from a specific subnet (`10.20.0.0/24`) over a secondary WireGuard VPN tunnel (`wg0`), preserving connection symmetry with `CONNMARK` and preventing VPN MTU blackholes with `TCPMSS`.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Enable IPv4 forwarding in the kernel
sysctl -w net.ipv4.ip_forward=1 >/dev/null

# 1. Clamp TCP MSS to Path MTU so packets don't fragment or stall inside WireGuard
iptables -t mangle -A FORWARD -o wg0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu

# 2. Restore existing connection marks on incoming packets
iptables -t mangle -A PREROUTING -j CONNMARK --restore-mark

# 3. Mark new connections from subnet 10.20.0.0/24 with fwmark 0x2 (routed to wg0 via `ip rule`)
iptables -t mangle -A PREROUTING -s 10.20.0.0/24 -m conntrack --ctstate NEW -j MARK --set-mark 0x2

# 4. Save the packet mark onto the conntrack entry so replies stick to the same interface
iptables -t mangle -A POSTROUTING -j CONNMARK --save-mark

# 5. Masquerade outbound traffic on both WAN and VPN interfaces
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -t nat -A POSTROUTING -o wg0 -j MASQUERADE

# 6. Forward rules for LAN -> WAN/VPN and established return traffic
iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
iptables -A FORWARD -i eth1 -o wg0 -j ACCEPT
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -P FORWARD DROP

```

---

### Script 3: Backend Audit & Conflict Detector (`legacy` vs. `nft`)

**What it solves:** Diagnoses "ghost firewall rules" when mixing tools that call `iptables-legacy` (like older Docker/CRI-O installations) and tools that call `iptables-nft` (like `ufw` or `firewalld`).

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== Default Binary Resolution ==="
for bin in iptables ip6tables; do
    printf "%-12s -> %s (%s)\n" "$bin" "$(readlink -f "$(command -v $bin)")" "$($bin --version)"
done

echo -e "\n=== Active Rule Count Comparison (filter table) ==="
for bin in iptables-legacy iptables-nft ip6tables-legacy ip6tables-nft; do
    if command -v "$bin" >/dev/null 2>&1; then
        # Count lines starting with -A (active rules)
        count=$(sudo "$bin" -S 2>/dev/null | grep -c "^-A" || true)
        printf "%-18s : %s active rules\n" "$bin" "$count"
    fi
done

echo -e "\n=== Warning Check ==="
leg_v4=$(sudo iptables-legacy -S 2>/dev/null | grep -c "^-A" || true)
nft_v4=$(sudo iptables-nft -S 2>/dev/null | grep -c "^-A" || true)

if [[ "$leg_v4" -gt 0 && "$nft_v4" -gt 0 ]]; then
    echo "CRITICAL: Split-brain IPv4 firewall detected! Both iptables-legacy ($leg_v4 rules) and iptables-nft ($nft_v4 rules) are active simultaneously."
else
    echo "OK: No IPv4 split-brain backend conflict detected."
fi

```
