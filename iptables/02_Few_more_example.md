# iptables Handbook

From first rule to expert: 150+ examples and 10 annotated scripts.

```
```

## 0. Read this first

**Conventions used in every example**

- `eth0` is the internet side (WAN), `eth1` is the LAN, `eth2` is a guest or DMZ network, `lo` is loopback
- The LAN is `192.168.1.0/24`, the internal server is `192.168.1.10`, the office is `203.0.113.0/24`, a bad host is `198.51.100.23`. These are sample addresses, so replace them
- Run as root (or prefix `sudo`). Examples are IPv4; `ip6tables` takes the same syntax with IPv6 addresses
- Rules live in memory only and vanish at reboot unless you save them (see script 10)
- Examples are numbered, so you can refer to 'example 73'. Every command has a comment line above it saying what it does

**Golden rules that prevent lock-outs**

1. Rules are checked top to bottom and the first terminating match wins. `-A` adds at the bottom, `-I` adds at the top.
2. Add your allow rules first and set `-P INPUT DROP` last.
3. Keep a second SSH session open while you test.
4. Save a working copy and arm a timed rollback before risky changes:

```bash
iptables-save > /root/iptables.good
echo 'iptables-restore < /root/iptables.good' | at now + 3 minutes
# Test your change. If all is well, cancel the rollback: list jobs with atq, remove with atrm <job-id>
```

## 1. How iptables works in 60 seconds

**Tables** decide what kind of work happens: `filter` (allow or block, the default table), `nat` (rewrite addresses and ports), `mangle` (edit or mark packets), `raw` (runs before connection tracking), `security` (SELinux labels, rarely used).

**Chains** are lists of rules attached to a point in a packet's journey. Built-in chains are `PREROUTING`, `INPUT`, `FORWARD`, `OUTPUT` and `POSTROUTING`. You can add your own with `-N`.

```text
Packet arrives
  raw PREROUTING > conntrack > mangle PREROUTING > nat PREROUTING (DNAT) > routing decision
     |-- for this machine:   mangle INPUT > filter INPUT
     '-- for another host:   mangle FORWARD > filter FORWARD > mangle POSTROUTING > nat POSTROUTING (SNAT)

Packet made by this machine
  raw OUTPUT > mangle OUTPUT > nat OUTPUT > filter OUTPUT > mangle POSTROUTING > nat POSTROUTING
```

**Targets** are verdicts. Terminating targets end the journey through the chain: `ACCEPT`, `DROP`, `REJECT`, `DNAT`, `SNAT`, `MASQUERADE`, `REDIRECT`, `RETURN`. Non-terminating targets do their job and processing continues with the next rule: `LOG`, `MARK`, `CONNMARK`, `TOS`, `DSCP`, `TTL`, `TCPMSS`, `SET`.

**Anatomy of a rule**

```text
iptables  -t nat  -A POSTROUTING  -s 192.168.1.0/24 -o eth0  -j MASQUERADE
          table   command chain    matches (conditions)        target (action)
```

## 2. Level 1: Beginner (examples 1 to 30)

Goal: read the rule list, allow a few services, block a host, and undo mistakes.

### 1.1 Looking around (read-only and safe)

```bash
# 1  List the filter table
iptables -L
# 2  Numeric (no DNS lookups), verbose (packet and byte counters), with rule numbers. Your everyday view
iptables -L -n -v --line-numbers
# 3  Only one chain
iptables -L INPUT -n --line-numbers
# 4  Another table (nat, mangle or raw)
iptables -t nat -L -n -v
# 5  Print the rules as the commands that would create them
iptables -S
# 6  Show only the default policies
iptables -S | grep -- '^-P'
# 7  Does this exact rule exist? Exit code 0 means yes, nothing is changed
iptables -C INPUT -p tcp --dport 22 -j ACCEPT && echo exists
```

### 1.2 Allow the basics

```bash
# 8  Always allow loopback (many local services break without it)
iptables -A INPUT -i lo -j ACCEPT
# 9  Allow replies to connections this machine started
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# 10 Allow SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
# 11 Allow HTTP
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
# 12 Allow HTTPS
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
# 13 Allow ping (echo request)
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
# 14 Allow SSH only from one address
iptables -A INPUT -p tcp -s 203.0.113.5 --dport 22 -j ACCEPT
# 15 Allow SSH only from the office network
iptables -A INPUT -p tcp -s 203.0.113.0/24 --dport 22 -j ACCEPT
```

### 1.3 Block

```bash
# 16 Silently drop everything from one host (the sender sees a timeout)
iptables -A INPUT -s 198.51.100.23 -j DROP
# 17 Drop a whole subnet
iptables -A INPUT -s 198.51.100.0/24 -j DROP
# 18 Reject instead: the sender gets an immediate error (friendlier on a LAN)
iptables -A INPUT -s 198.51.100.23 -j REJECT
# 19 Block what this machine sends to a host
iptables -A OUTPUT -d 198.51.100.23 -j DROP
```

### 1.4 Order, insert, delete, replace

```bash
# 20 Put a rule at the very top (position 1) so it wins over later rules
iptables -I INPUT 1 -s 203.0.113.5 -j ACCEPT
# 21 Insert at position 3
iptables -I INPUT 3 -p tcp --dport 8080 -j ACCEPT
# 22 Delete by number (get numbers from example 2)
iptables -D INPUT 3
# 23 Delete by repeating the rule exactly
iptables -D INPUT -s 198.51.100.23 -j DROP
# 24 Replace rule number 2
iptables -R INPUT 2 -s 198.51.100.24 -j DROP
```

### 1.5 Policy, flush, counters, save

```bash
# 25 Default-deny incoming traffic. Do this LAST, after your allow rules
iptables -P INPUT DROP
# 26 Back to default-allow (emergency undo)
iptables -P INPUT ACCEPT
# 27 Empty one chain
iptables -F INPUT
# 28 Reset everything to wide open (policies first so you stay connected)
iptables -P INPUT ACCEPT; iptables -P FORWARD ACCEPT; iptables -P OUTPUT ACCEPT; iptables -F; iptables -t nat -F; iptables -t mangle -F; iptables -t raw -F; iptables -X
# 29 Zero the packet and byte counters
iptables -Z
# 30 Save and restore (restore is atomic, far safer than replaying many commands)
iptables-save > /root/rules.v4
iptables-restore < /root/rules.v4
```

## 3. Level 2: Intermediate (examples 31 to 66)

Goal: match precisely (ports, addresses, connection state), log, and organise rules in your own chains.

### 2.1 Ports and protocols

```bash
# 31 A UDP service (DNS server)
iptables -A INPUT -p udp --dport 53 -j ACCEPT
# 32 A port range
iptables -A INPUT -p tcp --dport 8000:8100 -j ACCEPT
# 33 Several ports in one rule (multiport takes up to 15 entries)
iptables -A INPUT -p tcp -m multiport --dports 80,443,8080 -j ACCEPT
# 34 Match the source port (what a server replies from)
iptables -A OUTPUT -p tcp --sport 22 -j ACCEPT
# 35 ! negates: drop every TCP port except 443 for one subnet
iptables -A INPUT -s 198.51.100.0/24 -p tcp ! --dport 443 -j DROP
```

### 2.2 Addresses and interfaces

```bash
# 36 Trust everything arriving from the LAN interface
iptables -A INPUT -i eth1 -j ACCEPT
# 37 Router rule using source, destination and port together
iptables -A FORWARD -s 192.168.1.0/24 -d 10.0.0.5 -p tcp --dport 5432 -j ACCEPT
# 38 Negated source: SSH from anywhere except the office is dropped
iptables -A INPUT -p tcp --dport 22 ! -s 203.0.113.0/24 -j DROP
# 39 An address range that is not a clean CIDR block
iptables -A INPUT -m iprange --src-range 192.168.1.100-192.168.1.150 -j ACCEPT
# 40 Match a hardware (MAC) address, only meaningful on the local segment
iptables -A INPUT -i eth1 -m mac --mac-source 00:11:22:33:44:55 -j ACCEPT
# 41 Anti-spoofing: LAN addresses must never arrive from the internet
iptables -A INPUT -i eth0 -s 192.168.1.0/24 -j DROP
# 42 Anti-spoofing the other way: LAN clients may only use LAN addresses
iptables -A FORWARD -i eth1 ! -s 192.168.1.0/24 -j DROP
# 43 Private ranges are not valid sources on the public side
iptables -A INPUT -i eth0 -s 10.0.0.0/8 -j DROP
```

### 2.3 Connection state and ICMP

```bash
# 44 Only brand-new SSH connections (replies are covered by example 9)
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT
# 45 Drop packets that belong to no known connection
iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
# 46 Keep path-MTU and error messages working: destination unreachable
iptables -A INPUT -p icmp --icmp-type destination-unreachable -j ACCEPT
# 47 ... and time exceeded (traceroute)
iptables -A INPUT -p icmp --icmp-type time-exceeded -j ACCEPT
# 48 Ping allowed but limited to 1 per second (burst of 4), the rest dropped
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s --limit-burst 4 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
# 49 Drop IP fragments (rare in normal traffic)
iptables -A INPUT -f -j DROP
# 50 Drop packets that arrive with an implausibly low TTL
iptables -A INPUT -m ttl --ttl-lt 3 -j DROP
# 51 Drop oversized ping packets
iptables -A INPUT -p icmp -m length --length 1000:65535 -j DROP
```

### 2.4 Reject and log

```bash
# 52 Refuse telnet politely: TCP gets a reset
iptables -A INPUT -p tcp --dport 23 -j REJECT --reject-with tcp-reset
# 53 Refuse a UDP port: sender gets ICMP port unreachable
iptables -A INPUT -p udp --dport 161 -j REJECT --reject-with icmp-port-unreachable
# 54 Log with a prefix you can grep for (LOG does not stop processing)
iptables -A INPUT -j LOG --log-prefix 'IPT-INPUT: ' --log-level 4
# 55 The classic pair: log, then drop
iptables -A INPUT -j LOG --log-prefix 'DROP: '
iptables -A INPUT -j DROP
# 56 Rate-limited logging so a flood cannot fill the disk
iptables -A INPUT -m limit --limit 5/min --limit-burst 10 -j LOG --log-prefix 'IPT-DROP: '
# 57 Log every new SSH connection
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j LOG --log-prefix 'SSH-NEW: '
# 58 Leave a note inside the rule (shows in -L and -S)
iptables -A INPUT -s 203.0.113.5 -m comment --comment 'monitoring server' -j ACCEPT
```

Read the log with `journalctl -k | grep IPT-` or `dmesg | grep IPT-`.

### 2.5 Your own chains

Custom chains group related rules. Packets enter with `-j chainname`, and `RETURN` or reaching the end sends them back to the calling chain.

```bash
# 59 Create a chain, fill it, and send traffic into it
iptables -N WEB
iptables -A WEB -p tcp -m multiport --dports 80,443 -j ACCEPT
iptables -A INPUT -j WEB
# 60 Skip the rest of the chain for some sources (back to the caller)
iptables -I WEB 1 -s 203.0.113.5 -j RETURN
# 61 Rename a chain
iptables -E WEB WEBSERVER
# 62 Delete a chain: remove references first, then empty it, then delete it
iptables -D INPUT -j WEBSERVER; iptables -F WEBSERVER; iptables -X WEBSERVER
```

### 2.6 Outgoing traffic

```bash
# 63 Let this machine ask DNS questions
iptables -A OUTPUT -p udp --dport 53 -j ACCEPT
# 64 DHCP client replies
iptables -A INPUT -p udp --sport 67 --dport 68 -j ACCEPT
# 65 Time sync
iptables -A OUTPUT -p udp --dport 123 -j ACCEPT
# 66 Stop spam: only the mail relay may be contacted on port 25
iptables -A OUTPUT -p tcp --dport 25 ! -d 10.0.0.25 -j REJECT
```

## 4. Level 3: NAT and forwarding (examples 67 to 94)

Goal: turn the machine into a router, share one address, publish internal servers, and divide networks into zones. Router traffic passes through `FORWARD`, not `INPUT`.

### 3.1 Routing and source NAT

```bash
# 67 Turn forwarding on (and keep it across reboots)
sysctl -w net.ipv4.ip_forward=1
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-forward.conf
# 68 Share the WAN address with the whole LAN (address may change, e.g. DHCP or PPPoE)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
# 69 Same with a fixed public address (faster than MASQUERADE)
iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 203.0.113.10
# 70 Spread outgoing connections over a pool of public addresses
iptables -t nat -A POSTROUTING -o eth0 -j SNAT --to-source 203.0.113.10-203.0.113.14
# 71 NAT only the LAN subnet
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE
# 72 Do NOT NAT traffic to a VPN subnet (must sit above the MASQUERADE rule)
iptables -t nat -I POSTROUTING 1 -s 192.168.1.0/24 -d 10.8.0.0/24 -j RETURN
```

### 3.2 Port forwarding (DNAT)

A forward needs two parts: the `nat` rule that rewrites the destination, and a `FORWARD` rule that lets the rewritten packet through.

```bash
# 73 Public port 8080 goes to the internal web server on port 80
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80
# 74 The matching FORWARD permission
iptables -A FORWARD -i eth0 -o eth1 -p tcp -d 192.168.1.10 --dport 80 -m conntrack --ctstate NEW -j ACCEPT
# 75 Forward a port range, keeping the same port numbers
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 5000:5010 -j DNAT --to-destination 192.168.1.10
# 76 UDP works the same way (game server)
iptables -t nat -A PREROUTING -i eth0 -p udp --dport 27015 -j DNAT --to-destination 192.168.1.10
# 77 Only the office may use the forwarded port
iptables -t nat -A PREROUTING -i eth0 -s 203.0.113.0/24 -p tcp --dport 2222 -j DNAT --to-destination 192.168.1.10:22
# 78 Hairpin NAT: LAN users reach the server through the public address
iptables -t nat -A PREROUTING -i eth1 -d 203.0.113.10 -p tcp --dport 80 -j DNAT --to-destination 192.168.1.10:80
iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -d 192.168.1.10 -p tcp --dport 80 -j MASQUERADE
# 79 One-to-one NAT: public .20 is internal .20, in both directions
iptables -t nat -A PREROUTING -d 203.0.113.20 -j DNAT --to-destination 192.168.1.20
iptables -t nat -A POSTROUTING -s 192.168.1.20 -j SNAT --to-source 203.0.113.20
```

### 3.3 Redirect and proxies

`REDIRECT` sends traffic to a port on the machine itself.

```bash
# 80 Port 80 arriving here is handled by an app on 8080
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 8080
# 81 Same for connections made from this machine to itself
iptables -t nat -A OUTPUT -o lo -p tcp --dport 80 -j REDIRECT --to-ports 8080
# 82 Transparent web proxy for the LAN (Squid on 3128)
iptables -t nat -A PREROUTING -i eth1 -p tcp --dport 80 -j REDIRECT --to-ports 3128
# 83 Force all LAN DNS to the local resolver, whatever the client configured
iptables -t nat -A PREROUTING -i eth1 -p udp --dport 53 -j REDIRECT --to-ports 53
iptables -t nat -A PREROUTING -i eth1 -p tcp --dport 53 -j REDIRECT --to-ports 53
```

### 3.4 Zones and forward policy

```bash
# 84 LAN may go out to the internet
iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
# 85 Return traffic may come back in
iptables -A FORWARD -i eth0 -o eth1 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# 86 Let through anything that port forwarding (DNAT) created, in one rule
iptables -A FORWARD -m conntrack --ctstate DNAT -j ACCEPT
# 87 Cut one LAN host off from the internet (insert above the allow rule)
iptables -I FORWARD 1 -s 192.168.1.50 -o eth0 -j REJECT
# 88 A LAN host may only reach one HTTPS site
iptables -I FORWARD 1 -s 192.168.1.60 -o eth0 -p tcp -d 93.184.216.34 --dport 443 -j ACCEPT
iptables -I FORWARD 2 -s 192.168.1.60 -o eth0 -j DROP
# 89 Guest network (eth2) may reach the internet but never the LAN
iptables -I FORWARD 1 -i eth2 -o eth1 -j DROP
iptables -A FORWARD -i eth2 -o eth0 -j ACCEPT
# 90 DMZ: the internet reaches the DMZ web server, the DMZ cannot reach the LAN
iptables -A FORWARD -i eth0 -o eth2 -p tcp -d 192.168.2.10 --dport 443 -j ACCEPT
iptables -A FORWARD -i eth2 -o eth1 -j DROP
# 91 Fix broken big downloads over VPN or PPPoE by clamping TCP MSS
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

### 3.5 Simple load balancing

The `nat` table only sees the first packet of each connection, so these rules spread whole connections, not single packets.

```bash
# 92 Three backends in rotation: first rule takes 1 of 3, the next 1 of the remaining 2, the last takes the rest
iptables -t nat -A PREROUTING -p tcp --dport 80 -m statistic --mode nth --every 3 --packet 0 -j DNAT --to-destination 10.0.0.11
iptables -t nat -A PREROUTING -p tcp --dport 80 -m statistic --mode nth --every 2 --packet 0 -j DNAT --to-destination 10.0.0.12
iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 10.0.0.13
# 93 Random split, 50 percent to each of two backends
iptables -t nat -A PREROUTING -p tcp --dport 443 -m statistic --mode random --probability 0.5 -j DNAT --to-destination 10.0.0.21
iptables -t nat -A PREROUTING -p tcp --dport 443 -j DNAT --to-destination 10.0.0.22
# 94 Look at live translations (needs the conntrack package)
conntrack -L -p tcp --dport 80
```

## 5. Level 4: Advanced matching and mangling (examples 95 to 144)

Goal: use extension modules (`-m`), the `mangle` and `raw` tables, and the non-terminating targets that tag, classify and log.

### 4.1 Rate and connection limits

```bash
# 95  SSH brute-force brake: remember each new connection, drop the 4th inside 60 seconds
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH --set
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH --update --seconds 60 --hitcount 4 -j DROP
# 96  Per-source rate limit (hashlimit keeps a separate bucket for every source address)
iptables -A INPUT -p tcp --dport 80 -m hashlimit --hashlimit-name http --hashlimit-mode srcip --hashlimit-above 50/sec --hashlimit-burst 100 -j DROP
# 97  Bucket per source AND destination port, so one noisy port does not hurt the others
iptables -A INPUT -p tcp -m hashlimit --hashlimit-name perport --hashlimit-mode srcip,dstport --hashlimit-above 20/sec -j DROP
# 98  At most 50 simultaneous connections per client address
iptables -A INPUT -p tcp --syn --dport 80 -m connlimit --connlimit-above 50 --connlimit-mask 32 -j REJECT --reject-with tcp-reset
# 99  Same idea per /24 network (mask 24) to stop a whole subnet hogging the server
iptables -A INPUT -p tcp --syn --dport 80 -m connlimit --connlimit-above 200 --connlimit-mask 24 -j REJECT --reject-with tcp-reset
# 100 Global cap on new HTTPS connections per second, the excess is dropped
iptables -A INPUT -p tcp --dport 443 --syn -m limit --limit 100/s --limit-burst 200 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 --syn -j DROP
# 101 Data quota: a host may send 1 GiB (bytes), then it is blocked
iptables -A FORWARD -s 192.168.1.70 -m quota --quota 1073741824 -j ACCEPT
iptables -A FORWARD -s 192.168.1.70 -j DROP
# 102 Tag connections that moved more than 10 MB (for example to slow them with tc)
iptables -t mangle -A POSTROUTING -m connbytes --connbytes 10000000: --connbytes-dir both --connbytes-mode bytes -j MARK --set-mark 9
```

### 4.2 Malformed TCP packets (port scanners and crafted traffic)

The `raw` table runs first, before connection tracking, so dropping there is the cheapest place.

```bash
# 103 NULL scan: no flags at all
iptables -t raw -A PREROUTING -p tcp --tcp-flags ALL NONE -j DROP
# 104 XMAS scans: FIN+PSH+URG, and every flag set
iptables -t raw -A PREROUTING -p tcp --tcp-flags ALL FIN,PSH,URG -j DROP
iptables -t raw -A PREROUTING -p tcp --tcp-flags ALL ALL -j DROP
# 105 SYN and FIN together (impossible in real traffic)
iptables -t raw -A PREROUTING -p tcp --tcp-flags SYN,FIN SYN,FIN -j DROP
# 106 SYN and RST together
iptables -t raw -A PREROUTING -p tcp --tcp-flags SYN,RST SYN,RST -j DROP
# 107 FIN without ACK
iptables -t raw -A PREROUTING -p tcp --tcp-flags FIN,ACK FIN -j DROP
# 108 A new connection that does not start with SYN
iptables -A INPUT -p tcp ! --syn -m conntrack --ctstate NEW -j DROP
# 109 TCP source port 0 is never legitimate
iptables -t raw -A PREROUTING -p tcp --sport 0 -j DROP
```

Read `--tcp-flags MASK COMP` as: look at the flags in MASK, and only those listed in COMP must be set.

### 4.3 Content, time and owner

```bash
# 110 Match text inside packets (bm is a fast search algorithm)
iptables -A FORWARD -p tcp -m string --string 'BitTorrent protocol' --algo bm -j DROP
# 111 Match raw bytes in hex: here the start of 'GET /admin'. Works per packet, not across a reassembled stream
iptables -A FORWARD -p tcp --dport 80 -m string --algo bm --hex-string '|47 45 54 20 2f 61 64 6d 69 6e|' -j DROP
# 112 Office hours only (the time match uses UTC unless you add --kerneltz)
iptables -A FORWARD -s 192.168.1.0/24 -p tcp --dport 443 -m time --timestart 09:00 --timestop 18:00 --weekdays Mon,Tue,Wed,Thu,Fri -j ACCEPT
# 113 Block one host overnight, in the server's own timezone
iptables -A FORWARD -s 192.168.1.80 -m time --timestart 22:00 --timestop 06:00 --kerneltz -j DROP
# 114 A date window (holiday freeze, temporary rule)
iptables -A FORWARD -s 192.168.1.90 -m time --datestart 2026-12-24T00:00 --datestop 2026-12-27T00:00 -j DROP
# 115 Block all network access of one local user (works in OUTPUT)
iptables -A OUTPUT -m owner --uid-owner 1001 -j REJECT
# 116 Allow a service account to reach only HTTPS
iptables -A OUTPUT -m owner --uid-owner www-data -p tcp --dport 443 -j ACCEPT
iptables -A OUTPUT -m owner --uid-owner www-data -j REJECT
# 117 'No network' group trick: anything run with this group has no network
iptables -A OUTPUT -m owner --gid-owner nonet -j REJECT
```

### 4.4 Address types, ipset, and other matches

```bash
# 118 Drop packets addressed to broadcast or multicast addresses
iptables -A INPUT -m addrtype --dst-type BROADCAST -j DROP
iptables -A INPUT -m addrtype --dst-type MULTICAST -j DROP
# 119 The same by link-layer packet type
iptables -A INPUT -m pkttype --pkt-type broadcast -j DROP
# 120 ipset: one rule matches a list of any size, with fast lookups
ipset create blocklist hash:ip maxelem 200000
ipset add blocklist 198.51.100.23
iptables -I INPUT -m set --match-set blocklist src -j DROP
# 121 ipset of networks used as an allow list
ipset create office hash:net
ipset add office 203.0.113.0/24
iptables -A INPUT -p tcp --dport 22 -m set --match-set office src -j ACCEPT
# 122 Match a firewall mark that an earlier rule set
iptables -A FORWARD -m mark --mark 0x2 -j ACCEPT
# 123 Match a DSCP class
iptables -A FORWARD -m dscp --dscp-class EF -j ACCEPT
# 124 Bridged traffic (load br_netfilter first so iptables sees bridge frames)
modprobe br_netfilter
iptables -A FORWARD -m physdev --physdev-in eth1 --physdev-is-bridged -j ACCEPT
# 125 u32 reads raw header bytes. This one matches protocol 1 (ICMP) at byte 9 of the IP header
iptables -A INPUT -m u32 --u32 '6&0xFF=1' -j DROP
```

### 4.5 Mangle: mark, classify, DSCP, TOS, TTL

Marks are labels stored with the packet inside the kernel. Routing rules (`ip rule`), `tc` and later iptables rules can act on them.

```bash
# 126 Mark HTTPS from the LAN with 2
iptables -t mangle -A PREROUTING -i eth1 -p tcp --dport 443 -j MARK --set-mark 2
# 127 Change only some bits of the mark: value/mask
iptables -t mangle -A PREROUTING -i eth1 -p udp --dport 53 -j MARK --set-xmark 0x4/0xff
# 128 Make the mark stick to the whole connection (restore, skip if marked, mark, save)
iptables -t mangle -A PREROUTING -j CONNMARK --restore-mark
iptables -t mangle -A PREROUTING -m mark ! --mark 0 -j ACCEPT
iptables -t mangle -A PREROUTING -p tcp --dport 443 -j MARK --set-mark 2
iptables -t mangle -A PREROUTING -j CONNMARK --save-mark
# 129 VoIP gets the EF class so upstream routers prioritise it
iptables -t mangle -A POSTROUTING -p udp --dport 5060 -j DSCP --set-dscp-class EF
# 130 Interactive SSH gets minimum-delay service type
iptables -t mangle -A OUTPUT -p tcp --dport 22 -j TOS --set-tos Minimize-Delay
# 131 Set TTL to 64 on everything leaving the WAN
iptables -t mangle -A POSTROUTING -o eth0 -j TTL --ttl-set 64
# 132 Hide this router from traceroute: raise TTL by 1 on forwarded packets
iptables -t mangle -A FORWARD -j TTL --ttl-inc 1
# 133 Force a fixed TCP MSS (alternative to example 91)
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1360
# 134 Put SSH into a tc class (tc must already have class 1:10 on eth0)
iptables -t mangle -A POSTROUTING -o eth0 -p tcp --dport 22 -j CLASSIFY --set-class 1:10
```

### 4.6 The raw table, logging variants and flags

```bash
# 135 Skip connection tracking for a busy DNS server, then allow the untracked packets
iptables -t raw -A PREROUTING -p udp --dport 53 -j CT --notrack
iptables -t raw -A OUTPUT -p udp --sport 53 -j CT --notrack
iptables -A INPUT -p udp --dport 53 -m conntrack --ctstate UNTRACKED -j ACCEPT
iptables -A OUTPUT -p udp --sport 53 -m conntrack --ctstate UNTRACKED -j ACCEPT
# 136 Attach the FTP helper explicitly (modern kernels no longer do it automatically)
iptables -t raw -A PREROUTING -p tcp --dport 21 -j CT --helper ftp
# 137 TRACE: log every table and chain one test flow passes through (read with journalctl -k)
iptables -t raw -A PREROUTING -p tcp --dport 80 -s 203.0.113.5 -j TRACE
# 138 NFLOG sends packets to a userspace logger (ulogd2, or: tcpdump -i nflog:5)
iptables -A INPUT -j NFLOG --nflog-group 5 --nflog-prefix 'DROP: '
# 139 Hand packets to a userspace program (IDS, filter); bypass keeps traffic flowing if it stops
iptables -A FORWARD -p tcp --dport 80 -j NFQUEUE --queue-num 0 --queue-bypass
# 140 Log which local user made each outgoing connection
iptables -A OUTPUT -m conntrack --ctstate NEW -j LOG --log-uid --log-prefix 'OUT: '
# 141 -g is goto: like -j to a chain but it does NOT return to the caller
iptables -A INPUT -p tcp --dport 22 -g SSH_CHECK
# 142 Wait up to 5 seconds for the lock when scripts or Docker run at the same time
iptables -w 5 -A INPUT -p tcp --dport 443 -j ACCEPT
# 143 Add a rule and preset its counters (packets, bytes)
iptables -A INPUT -s 203.0.113.5 -c 0 0 -j ACCEPT
# 144 Print counters in exact numbers for scripts
iptables -L INPUT -n -v -x
```

## 6. Level 5: Expert (examples 145 to 166)

Goal: combine tables, marks, routing, ipset and the kernel's connection tracking into complete designs.

### 5.1 Policy routing and multi-WAN

```bash
# 145 Two uplinks: eth0 (ISP A, gateway 203.0.113.1) and eth3 (ISP B, gateway 198.18.0.1).
#     First half of the LAN uses A, second half uses B: mark in mangle, route by mark
iptables -t mangle -A PREROUTING -i eth1 -s 192.168.1.0/25 -j MARK --set-mark 1
iptables -t mangle -A PREROUTING -i eth1 -s 192.168.1.128/25 -j MARK --set-mark 2
ip rule add fwmark 1 table 101
ip rule add fwmark 2 table 102
ip route add default via 203.0.113.1 dev eth0 table 101
ip route add default via 198.18.0.1 dev eth3 table 102
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -t nat -A POSTROUTING -o eth3 -j MASQUERADE

# 146 Balance NEW connections randomly across both uplinks, but keep every packet of a connection on its link
iptables -t mangle -A PREROUTING -i eth1 -j CONNMARK --restore-mark
iptables -t mangle -A PREROUTING -i eth1 -m mark ! --mark 0 -j ACCEPT
iptables -t mangle -A PREROUTING -i eth1 -m statistic --mode random --probability 0.5 -j MARK --set-mark 1
iptables -t mangle -A PREROUTING -i eth1 -m mark --mark 0 -j MARK --set-mark 2
iptables -t mangle -A PREROUTING -i eth1 -j CONNMARK --save-mark

# 147 Answer on the link the request arrived on (needed for servers behind two uplinks)
iptables -t mangle -A PREROUTING -i eth0 -m conntrack --ctstate NEW -j CONNMARK --set-mark 1
iptables -t mangle -A PREROUTING -i eth3 -m conntrack --ctstate NEW -j CONNMARK --set-mark 2
iptables -t mangle -A PREROUTING -j CONNMARK --restore-mark
iptables -t mangle -A OUTPUT -j CONNMARK --restore-mark
```

### 5.2 Proxies and DDoS defence

```bash
# 148 TPROXY: a transparent proxy that sees the real destination (Squid, Envoy). Needs port 3129 listening with IP_TRANSPARENT
iptables -t mangle -N DIVERT
iptables -t mangle -A PREROUTING -p tcp -m socket -j DIVERT
iptables -t mangle -A DIVERT -j MARK --set-mark 1
iptables -t mangle -A DIVERT -j ACCEPT
iptables -t mangle -A PREROUTING -p tcp --dport 80 -j TPROXY --tproxy-mark 0x1/0x1 --on-port 3129
ip rule add fwmark 1 lookup 100
ip route add local 0.0.0.0/0 dev lo table 100

# 149 SYNPROXY: the firewall answers the TCP handshake itself, so a SYN flood never reaches your server's backlog
sysctl -w net.ipv4.tcp_syncookies=1
sysctl -w net.ipv4.tcp_timestamps=1
sysctl -w net.netfilter.nf_conntrack_tcp_loose=0
iptables -t raw -A PREROUTING -p tcp -m tcp --syn -j CT --notrack
iptables -A INPUT -p tcp -m tcp -m conntrack --ctstate INVALID,UNTRACKED -j SYNPROXY --sack-perm --timestamps --wscale 7 --mss 1460
iptables -A INPUT -m conntrack --ctstate INVALID -j DROP

# 150 A raw-table chain that logs (rate limited) and then drops scanners
iptables -t raw -N SCAN_DROP
iptables -t raw -A SCAN_DROP -m limit --limit 2/min -j LOG --log-prefix 'SCAN: '
iptables -t raw -A SCAN_DROP -j DROP
iptables -t raw -A PREROUTING -p tcp --tcp-flags ALL NONE -j SCAN_DROP

# 151 Tune the connection-tracking table for a busy gateway, and watch how full it is
sysctl -w net.netfilter.nf_conntrack_max=262144
cat /proc/sys/net/netfilter/nf_conntrack_count
```

### 5.3 Self-defending rules

```bash
# 152 Port knocking: connect to 7000, 8000, 9000 in order (each within 10 s), then SSH opens for 30 s for that source
iptables -A INPUT -p tcp --dport 7000 -m recent --name K1 --set -j DROP
iptables -A INPUT -p tcp --dport 8000 -m recent --name K1 --rcheck --seconds 10 -m recent --name K2 --set -j DROP
iptables -A INPUT -p tcp --dport 9000 -m recent --name K2 --rcheck --seconds 10 -m recent --name K3 --set -j DROP
iptables -A INPUT -p tcp --dport 22 -m recent --name K3 --rcheck --seconds 30 -j ACCEPT

# 153 Auto-ban: offenders go into an ipset for one hour. Add the --set rule from example 95 first
ipset create banned hash:ip timeout 3600
iptables -I INPUT 1 -m set --match-set banned src -j DROP
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH --update --seconds 60 --hitcount 4 -j SET --add-set banned src --exist
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --name SSH --update --seconds 60 --hitcount 4 -j DROP

# 154 Redirect everything one user runs into a local transparent proxy (for example Tor or a tunnel on 12345)
iptables -t nat -A OUTPUT -p tcp -m owner --uid-owner 1001 -j REDIRECT --to-ports 12345
```

### 5.4 Accounting, egress control, Docker

```bash
# 155 Accounting: rules with NO target only count packets. Read the numbers with -L -n -v -x
iptables -N ACCT
iptables -I FORWARD 1 -j ACCT
iptables -A ACCT -s 192.168.1.50
iptables -A ACCT -d 192.168.1.50
iptables -L ACCT -n -v -x

# 156 Egress allow-list: a server may only reach DNS, web and its own replies, everything else is blocked
iptables -A OUTPUT -o lo -j ACCEPT
iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -p udp --dport 53 -j ACCEPT
iptables -A OUTPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
iptables -P OUTPUT DROP

# 157 Docker publishes ports with its own rules that bypass INPUT. DOCKER-USER is the chain meant for you.
#     Only the office may reach containers from outside, but replies to the container's own outgoing traffic must pass
iptables -I DOCKER-USER -i eth0 ! -s 203.0.113.0/24 -j DROP
iptables -I DOCKER-USER -i eth0 -m conntrack --ctstate RELATED,ESTABLISHED -j RETURN

# 158 Docker rewrites the destination port before DOCKER-USER sees it, so match the ORIGINAL port (the one users typed)
iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 8080 --ctdir ORIGINAL ! -s 203.0.113.0/24 -j DROP

# 159 Match on the address and port before DNAT changed them
iptables -A FORWARD -m conntrack --ctorigdst 203.0.113.10 --ctorigdstport 8080 -j ACCEPT
```

### 5.5 IPv6, atomic changes, live inspection

```bash
# 160 IPv6 minimum: ICMPv6 is REQUIRED (neighbour discovery, router advertisements), never block it wholesale
ip6tables -A INPUT -p ipv6-icmp -j ACCEPT
ip6tables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# 161 DHCPv6 client replies from link-local servers
ip6tables -A INPUT -s fe80::/10 -p udp --dport 546 -j ACCEPT
# 162 SSH over IPv6 from one prefix
ip6tables -A INPUT -p tcp -s 2001:db8:abcd::/48 --dport 22 -j ACCEPT
# 163 Syntax-check a saved ruleset without applying it
iptables-restore --test < /root/rules.v4
# 164 Add rules from a file to the running set instead of replacing it (--noflush)
iptables-restore --noflush < /root/extra.rules
# 165 Watch connection tracking events live (needs the conntrack package)
conntrack -E -p tcp --dport 22
# 166 Count how many packets each rule has seen in the last minute: zero, wait, read
iptables -Z; sleep 60; iptables -L -n -v
```

## 7. Annotated scripts (1 to 10)

Each script is complete and meant to be read before it is run. Save it, read the comments, change the variables at the top (interface names, addresses), then test with script 1. All scripts are IPv4 unless the title says otherwise.

### Script 1: Safe apply with automatic rollback

**What it does:** applies a rules file, then waits for you to confirm. If you do not answer YES within 30 seconds (for example because you locked yourself out), it restores the previous rules.

```bash
#!/bin/bash
# safe-apply.sh <rules-file>
RULES=${1:?usage: safe-apply.sh rules-file}
BACKUP=/root/iptables.before.$(date +%s)

iptables-save > $BACKUP                       # 1. keep a copy of what works now
iptables-restore --test < $RULES || { echo 'Syntax error, nothing applied'; exit 1; }   # 2. check before touching anything
iptables-restore < $RULES                     # 3. apply atomically

echo 'Rules applied. Type YES within 30 seconds to keep them.'
read -t 30 ANSWER                             # 4. if SSH is cut, you cannot answer, and the timeout fires
if [[ $ANSWER == YES ]]; then
  echo 'Kept.'
else
  iptables-restore < $BACKUP                  # 5. automatic rollback
  echo 'Rolled back to the previous rules.'
fi
```

**How it works:** `iptables-restore` loads a whole ruleset in one step, so there is no half-applied state. `--test` only parses the file. The timeout is the safety net: a locked-out session cannot type YES, so the script restores the backup by itself.

**Use it:** `./safe-apply.sh /root/new-rules.v4`. Run it inside `screen` or `tmux` so the script survives if your SSH session drops.

### Script 2: Single server baseline (default deny)

**What it does:** protects one web server. Everything inbound is blocked except SSH from your admin network and web traffic.

```bash
#!/bin/bash
# server-baseline.sh
IPT=/sbin/iptables
ADMIN=203.0.113.0/24            # who may use SSH

# 1. Start clean but stay connected: open the policies BEFORE flushing
$IPT -P INPUT ACCEPT; $IPT -P FORWARD ACCEPT; $IPT -P OUTPUT ACCEPT
$IPT -F; $IPT -X; $IPT -Z

# 2. Traffic that is always fine
$IPT -A INPUT -i lo -j ACCEPT
$IPT -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
$IPT -A INPUT -m conntrack --ctstate INVALID -j DROP

# 3. ICMP: ping is limited, error messages stay allowed (path MTU discovery needs them)
$IPT -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s --limit-burst 5 -j ACCEPT
$IPT -A INPUT -p icmp --icmp-type destination-unreachable -j ACCEPT
$IPT -A INPUT -p icmp --icmp-type time-exceeded -j ACCEPT

# 4. Services
$IPT -A INPUT -p tcp -s $ADMIN --dport 22 -m conntrack --ctstate NEW -j ACCEPT
$IPT -A INPUT -p tcp -m multiport --dports 80,443 -m conntrack --ctstate NEW -j ACCEPT

# 5. Log a little of what is left, so you can see what got blocked
$IPT -A INPUT -m limit --limit 5/min -j LOG --log-prefix 'IPT-INPUT-DROP: '

# 6. Default deny LAST. This server is not a router, so FORWARD is closed too
$IPT -P INPUT DROP
$IPT -P FORWARD DROP
```

**How it works:** rules are read top to bottom. Established traffic is accepted first because it is the bulk of all packets (fast path). Anything that reaches the end matches no allow rule, gets logged, and is dropped by the policy. OUTPUT stays open; use example 156 to restrict it as well.

**Check:** `iptables -L -n -v --line-numbers`, then `journalctl -k | grep IPT-INPUT-DROP`.

### Script 3: SSH brute-force guard with auto-ban

**What it does:** a client that opens 4 new SSH connections within 60 seconds is logged and banned for one hour. Your admin network is exempt. It is safe to run repeatedly.

```bash
#!/bin/bash
# ssh-guard.sh
ADMIN=203.0.113.0/24
ipset create -exist banned hash:ip timeout 3600      # list of banned addresses, entries expire after 1 hour

# Banned addresses are dropped before anything else
iptables -C INPUT -m set --match-set banned src -j DROP 2>/dev/null || iptables -I INPUT 1 -m set --match-set banned src -j DROP

# A dedicated chain for new SSH connections (rebuilt on every run)
iptables -N SSH_GUARD 2>/dev/null
iptables -F SSH_GUARD
iptables -A SSH_GUARD -s $ADMIN -j ACCEPT                       # never ban the admins
iptables -A SSH_GUARD -m recent --name SSH --set                 # note this attempt
iptables -A SSH_GUARD -m recent --name SSH --update --seconds 60 --hitcount 4 -j LOG --log-prefix 'SSH-BAN: '
iptables -A SSH_GUARD -m recent --name SSH --update --seconds 60 --hitcount 4 -j SET --add-set banned src --exist
iptables -A SSH_GUARD -m recent --name SSH --update --seconds 60 --hitcount 4 -j DROP

# Send new SSH connections through the chain (the allow rule for port 22 comes after this)
SPEC='-p tcp --dport 22 -m conntrack --ctstate NEW -j SSH_GUARD'
iptables -C INPUT $SPEC 2>/dev/null || iptables -A INPUT $SPEC
```

**How it works:** `recent` keeps a per-address list of timestamps. The 4th hit within 60 seconds matches the three identical rules in turn: log it, add the address to the `banned` ipset (the `SET` target does not stop processing), then drop. Later packets from that address die in the first rule. Remember that `-C` checks whether a rule already exists, which makes the script repeatable.

**Check:** `ipset list banned` shows who is banned; remove one with `ipset del banned 198.51.100.23`.

### Script 4: Home or office gateway (NAT, guest network, web server)

**What it does:** turns a Linux box into a router with three zones: internet (`eth0`), LAN (`eth1`) and guest Wi-Fi (`eth2`). Guests reach the internet only. A web server in the LAN is published, and LAN users can still reach it by its public name.

```bash
#!/bin/bash
# gateway.sh
WAN=eth0; LAN=eth1; GUEST=eth2
LANNET=192.168.1.0/24
WEB=192.168.1.10
PUBIP=203.0.113.10               # your public address (for hairpin NAT)
IPT=iptables

sysctl -w net.ipv4.ip_forward=1 > /dev/null
$IPT -P INPUT ACCEPT; $IPT -P FORWARD ACCEPT; $IPT -P OUTPUT ACCEPT
$IPT -F; $IPT -X; $IPT -Z; $IPT -t nat -F; $IPT -t mangle -F

# --- Traffic to the router itself (INPUT) ---
$IPT -A INPUT -i lo -j ACCEPT
$IPT -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
$IPT -A INPUT -m conntrack --ctstate INVALID -j DROP
$IPT -A INPUT -i $LAN -p tcp --dport 22 -j ACCEPT                         # SSH only from the LAN
$IPT -A INPUT -i $LAN -p udp -m multiport --dports 53,67 -j ACCEPT        # DNS and DHCP
$IPT -A INPUT -i $LAN -p tcp --dport 53 -j ACCEPT
$IPT -A INPUT -i $GUEST -p udp -m multiport --dports 53,67 -j ACCEPT      # guests get DNS and DHCP only
$IPT -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/s -j ACCEPT

# --- Traffic through the router (FORWARD) ---
$IPT -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
$IPT -A FORWARD -m conntrack --ctstate INVALID -j DROP
$IPT -A FORWARD -i $LAN -o $WAN -j ACCEPT                                 # LAN to internet
$IPT -A FORWARD -i $GUEST -o $WAN -j ACCEPT                               # guest to internet, and no rule to the LAN
$IPT -A FORWARD -m conntrack --ctstate DNAT -j ACCEPT                     # anything the port forwards below created

# --- NAT ---
$IPT -t nat -A POSTROUTING -o $WAN -j MASQUERADE
$IPT -t nat -A PREROUTING -i $WAN -p tcp -m multiport --dports 80,443 -j DNAT --to-destination $WEB
$IPT -t nat -A PREROUTING -i $LAN -d $PUBIP -p tcp -m multiport --dports 80,443 -j DNAT --to-destination $WEB   # hairpin
$IPT -t nat -A POSTROUTING -o $LAN -s $LANNET -d $WEB -j MASQUERADE                                         # hairpin return path

# --- Fix big packets over tunnels ---
$IPT -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu

# --- Default deny last ---
$IPT -P INPUT DROP; $IPT -P FORWARD DROP
```

**How it works:** the policy `FORWARD DROP` plus only two allow rules is what isolates the guest zone: nothing permits `eth2` to `eth1`. The `DNAT` ctstate rule lets through exactly the connections the port forwards produced, so you do not maintain a second list of forwarded ports. The two hairpin rules make `http://203.0.113.10` work from inside the LAN: the second rule rewrites the source so the web server answers through the router instead of replying directly to the client.

### Script 5: Layered DDoS and scan hardening

**What it does:** cheap early drops, then rate and connection limits, then SYNPROXY for the web ports. Run it before your allow rules (script 2).

```bash
#!/bin/bash
# ddos-hardening.sh
WAN=eth0
PORTS=80,443

# Kernel settings the rules rely on
sysctl -w net.ipv4.tcp_syncookies=1 net.ipv4.tcp_timestamps=1 net.netfilter.nf_conntrack_tcp_loose=0 net.ipv4.conf.all.rp_filter=1 > /dev/null

# Layer 1: raw table, runs before connection tracking, so these drops cost almost nothing
iptables -t raw -A PREROUTING -i $WAN -f -j DROP
iptables -t raw -A PREROUTING -i $WAN -p tcp --tcp-flags ALL NONE -j DROP
iptables -t raw -A PREROUTING -i $WAN -p tcp --tcp-flags ALL ALL -j DROP
iptables -t raw -A PREROUTING -i $WAN -p tcp --tcp-flags SYN,FIN SYN,FIN -j DROP
iptables -t raw -A PREROUTING -i $WAN -p tcp --tcp-flags SYN,RST SYN,RST -j DROP
# Private and loopback sources cannot be real on the public side (skip these 4 lines if your WAN address is private)
iptables -t raw -A PREROUTING -i $WAN -s 10.0.0.0/8 -j DROP
iptables -t raw -A PREROUTING -i $WAN -s 172.16.0.0/12 -j DROP
iptables -t raw -A PREROUTING -i $WAN -s 192.168.0.0/16 -j DROP
iptables -t raw -A PREROUTING -i $WAN -s 127.0.0.0/8 -j DROP

# Layer 2: one source address may not open more than 30 new connections per second
iptables -A INPUT -p tcp -m multiport --dports $PORTS --syn -m hashlimit --hashlimit-name syn --hashlimit-mode srcip --hashlimit-above 30/sec --hashlimit-burst 60 -j DROP

# Layer 3: and may not hold more than 80 open connections
iptables -A INPUT -p tcp -m multiport --dports $PORTS --syn -m connlimit --connlimit-above 80 --connlimit-mask 32 -j REJECT --reject-with tcp-reset

# Layer 4: SYNPROXY, the firewall completes the handshake and only passes real clients on
iptables -t raw -A PREROUTING -p tcp -m multiport --dports $PORTS --syn -j CT --notrack
iptables -A INPUT -p tcp -m multiport --dports $PORTS -m conntrack --ctstate INVALID,UNTRACKED -j SYNPROXY --sack-perm --timestamps --wscale 7 --mss 1460
iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
```

**How it works:** attacks are filtered from cheapest to most expensive. Layer 1 never touches connection tracking. Layers 2 and 3 only inspect SYN packets of your public ports. Layer 4 stops spoofed floods because a forged source never answers the proxy's challenge. After this script, add your normal allow rules: the `ESTABLISHED,RELATED` accept, then the port accepts.

**Watch out:** SYNPROXY needs the sysctl values above, and `nf_conntrack_tcp_loose=0` changes how the kernel treats connections it did not see start. Test on a staging host first.

### Script 6: Dual-WAN load balancing with failover

**What it does:** a LAN (`eth1`) uses two internet links. New connections are spread randomly over both, every packet of one connection stays on the same link, and replies to inbound connections leave through the link they arrived on. A failover check moves traffic to the survivor if one link dies.

```bash
#!/bin/bash
# dual-wan.sh
LAN=eth1
A=eth0; A_GW=203.0.113.1        # uplink A
B=eth3; B_GW=198.18.0.1         # uplink B

# Loose reverse-path filtering, otherwise replies on the 'wrong' interface are dropped
sysctl -w net.ipv4.conf.all.rp_filter=2 > /dev/null

# One routing table per uplink. Keep a normal default route in the main table for the router itself
ip route replace default via $A_GW dev $A table 101
ip route replace default via $B_GW dev $B table 102
ip rule del fwmark 1 table 101 2>/dev/null; ip rule add fwmark 1 table 101 priority 100
ip rule del fwmark 2 table 102 2>/dev/null; ip rule add fwmark 2 table 102 priority 101

# Choose an uplink per NEW connection and remember it on the connection
iptables -t mangle -A PREROUTING -i $LAN -j CONNMARK --restore-mark                # known connection: copy its mark to the packet
iptables -t mangle -A PREROUTING -i $LAN -m mark ! --mark 0 -j ACCEPT              # already decided, stop here
iptables -t mangle -A PREROUTING -i $LAN -m statistic --mode random --probability 0.5 -j MARK --set-mark 1
iptables -t mangle -A PREROUTING -i $LAN -m mark --mark 0 -j MARK --set-mark 2      # the other half
iptables -t mangle -A PREROUTING -i $LAN -j CONNMARK --save-mark                   # store the decision on the connection

# Inbound connections: tag them with their uplink so replies leave the same way
iptables -t mangle -A PREROUTING -i $A -m conntrack --ctstate NEW -j CONNMARK --set-mark 1
iptables -t mangle -A PREROUTING -i $B -m conntrack --ctstate NEW -j CONNMARK --set-mark 2
iptables -t mangle -A OUTPUT -j CONNMARK --restore-mark                              # answers made by the router itself

# Each uplink hides the LAN behind its own address
iptables -t nat -A POSTROUTING -o $A -j MASQUERADE
iptables -t nat -A POSTROUTING -o $B -j MASQUERADE
```

**Failover (run every minute from cron):**

```bash
#!/bin/bash
# wan-check.sh: if link A stops answering, table 101 uses link B instead
A=eth0; A_GW=203.0.113.1; B=eth3; B_GW=198.18.0.1
if ping -c2 -W2 -I $A 1.1.1.1 > /dev/null; then
  ip route replace default via $A_GW dev $A table 101
else
  ip route replace default via $B_GW dev $B table 101
fi
```

**How it works:** marking happens in `mangle PREROUTING` because the routing decision comes right after it. `ip rule` sends packets carrying mark 1 to table 101 and mark 2 to table 102. `CONNMARK` is the glue that makes a decision permanent for a connection, which matters because websites and banks dislike a session whose source address changes mid-way.

### Script 7: Transparent web proxy with a bypass list

**What it does:** sends all HTTP from the LAN into a proxy (Squid listening on port 3128 on this machine), except for the destinations and hosts you exclude.

```bash
#!/bin/bash
# transparent-proxy.sh
LAN=eth1

iptables -t nat -N PROXY 2>/dev/null
iptables -t nat -F PROXY
iptables -t nat -A PROXY -d 192.168.0.0/16 -j RETURN          # local destinations go direct
iptables -t nat -A PROXY -s 192.168.1.10 -j RETURN            # this server bypasses the proxy
iptables -t nat -A PROXY -p tcp --dport 80 -j REDIRECT --to-ports 3128

# Only LAN web traffic enters the chain
iptables -t nat -C PREROUTING -i $LAN -p tcp --dport 80 -j PROXY 2>/dev/null || iptables -t nat -A PREROUTING -i $LAN -p tcp --dport 80 -j PROXY

# HTTPS cannot be proxied transparently without interception. Refusing QUIC (UDP 443) makes browsers fall back to TCP
iptables -I FORWARD 1 -i $LAN -p udp --dport 443 -j REJECT --reject-with icmp-port-unreachable
```

**How it works:** a custom chain in the `nat` table keeps the exceptions in one place. `RETURN` leaves the chain without a verdict, so the packet continues unchanged. Only unmatched port-80 traffic reaches `REDIRECT`, which changes the destination to this machine, port 3128. For the real destination address (needed by some proxies), see `TPROXY` in example 148.

### Script 8: Docker host guard

**What it does:** Docker publishes container ports by writing its own rules, which bypass your `INPUT` rules. This script uses the chain Docker reserves for you, `DOCKER-USER`, so only the people you choose can reach containers from the internet.

```bash
#!/bin/bash
# docker-guard.sh (run after Docker starts, and after every Docker restart)
WAN=eth0
OFFICE=203.0.113.0/24

iptables -N DOCKER-USER 2>/dev/null      # Docker creates it; this is only a safety net
iptables -F DOCKER-USER
iptables -A DOCKER-USER -i $WAN -m conntrack --ctstate RELATED,ESTABLISHED -j RETURN         # replies to the containers' own outbound traffic
iptables -A DOCKER-USER -i $WAN -s $OFFICE -j RETURN                                        # the office may reach any published port
iptables -A DOCKER-USER -i $WAN -p tcp -m conntrack --ctorigdstport 443 --ctdir ORIGINAL -j RETURN   # everyone may use HTTPS
iptables -A DOCKER-USER -i $WAN -j DROP                                                     # everything else from the internet is refused
iptables -A DOCKER-USER -j RETURN                                                           # traffic from other interfaces continues as before
```

**How it works:** Docker applies DNAT first, so by the time `DOCKER-USER` runs the destination port is the container's internal port. `--ctorigdstport` looks at the port the client originally asked for. Never write rules into Docker's own chains (`DOCKER`, `DOCKER-ISOLATION-*`); Docker rebuilds those and your changes disappear.

### Script 9: IPv6 baseline

**What it does:** a default-deny IPv6 firewall that keeps IPv6 itself working. Blocking ICMPv6 wholesale breaks neighbour discovery and addressing, so it is allowed selectively.

```bash
#!/bin/bash
# ipv6-baseline.sh
IP6=ip6tables
$IP6 -P INPUT ACCEPT; $IP6 -P FORWARD ACCEPT; $IP6 -F; $IP6 -X

$IP6 -A INPUT -i lo -j ACCEPT
$IP6 -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
$IP6 -A INPUT -m conntrack --ctstate INVALID -j DROP

# Neighbour discovery and router advertisements are only valid with hop limit 255 (proves they came from the local link)
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type neighbour-solicitation -m hl --hl-eq 255 -j ACCEPT
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type neighbour-advertisement -m hl --hl-eq 255 -j ACCEPT
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type router-advertisement -s fe80::/10 -m hl --hl-eq 255 -j ACCEPT

# Error messages and path MTU discovery (IPv6 routers never fragment, so packet-too-big is essential)
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type destination-unreachable -j ACCEPT
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type packet-too-big -j ACCEPT
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type time-exceeded -j ACCEPT
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type parameter-problem -j ACCEPT
$IP6 -A INPUT -p ipv6-icmp --icmpv6-type echo-request -m limit --limit 5/s -j ACCEPT

# DHCPv6 client and your services
$IP6 -A INPUT -s fe80::/10 -p udp --dport 546 -j ACCEPT
$IP6 -A INPUT -p tcp -m multiport --dports 22,80,443 -m conntrack --ctstate NEW -j ACCEPT

$IP6 -P INPUT DROP; $IP6 -P FORWARD DROP
```

**How it works:** the structure matches the IPv4 baseline, but `ip6tables` has its own tables and rules, so a server with both protocols needs both scripts. There is no NAT in this script because IPv6 normally routes real addresses end to end.

### Script 10: Persistence, backups and rule-hit reports

**What it does:** makes the rules survive a reboot, keeps dated backups, and shows which rules are used.

**Debian or Ubuntu:**

```bash
apt install iptables-persistent        # asks to save the current rules
netfilter-persistent save              # writes /etc/iptables/rules.v4 and rules.v6
```

**Any systemd distribution (including ipset lists):**

```bash
ipset save > /etc/ipset.conf           # save sets first: rules refer to them
iptables-save > /etc/iptables/rules.v4
```

```ini
# /etc/systemd/system/firewall.service
[Unit]
Description=Restore ipset and iptables rules
Before=network-pre.target
Wants=network-pre.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/sbin/ipset restore -exist -file /etc/ipset.conf
ExecStart=/sbin/iptables-restore /etc/iptables/rules.v4

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload && systemctl enable firewall.service
```

**Daily backup, kept for 30 days** (save as `/etc/cron.daily/iptables-backup` and make it executable):

```bash
#!/bin/sh
mkdir -p /root/backup
iptables-save > /root/backup/iptables-$(date +%F).rules
find /root/backup -name 'iptables-*.rules' -mtime +30 -delete
```

**Which rules are busy, and which are never used?**

```bash
# Top 10 rules of INPUT by packet count
iptables -L INPUT -n -v -x --line-numbers | awk 'NR>2' | sort -k2 -nr | head -10
# Rules that have never matched a packet (candidates for removal, or a sign of a wrong order)
iptables -L INPUT -n -v -x --line-numbers | awk 'NR>2 && $2==0'
```

**How it works:** the service runs before the network comes up, so there is no unprotected window at boot. `iptables-restore` replaces the full ruleset atomically. The `ipset` line comes first because a rule that mentions a set which does not exist fails to load.

## 8. Debugging and operations

### Why is my packet dropped? A routine that works

1. **Is the service even listening?** `ss -tlnp` (TCP) or `ss -ulnp` (UDP). A closed port looks just like a firewall block.
2. **Watch the counters.** Run `iptables -Z`, repeat the failing action once, then `iptables -L -n -v --line-numbers`. The rule whose packet count went up is the one that handled it. If the counter of the final policy rose, no rule matched.
3. **Look from the wire.** `tcpdump -ni eth0 port 22 and host 203.0.113.5` shows whether packets arrive and whether replies leave.
4. **Insert a temporary LOG rule at the top for that source only:** `iptables -I INPUT 1 -s 203.0.113.5 -j LOG --log-prefix 'DEBUG: '`, then read `journalctl -k`. Delete it afterwards.
5. **Trace the full path** with example 137 (`-j TRACE` in the raw table). It prints every table and chain the packet visits.
6. **Check connection tracking:** `conntrack -L | grep 203.0.113.5`, and the routing decision: `ip route get 192.168.1.10`.
7. **Look for a second firewall.** `ufw status`, `firewall-cmd --list-all`, `nft list ruleset`, Docker, Kubernetes and fail2ban all write netfilter rules and can fight yours.

### The most common mistakes

1. Setting `-P INPUT DROP` before the allow rules, which cuts your own SSH session.
2. Forgetting the loopback rule (example 8) or the `ESTABLISHED,RELATED` rule (example 9).
3. Appending a rule after a catch-all `DROP` or `REJECT`. The packet never gets that far, so use `-I`.
4. A port forward (DNAT) without the matching `FORWARD` permission, or without `net.ipv4.ip_forward=1`.
5. Expecting `-F` to reset the policies. It empties rules only; `-P` is separate.
6. Blocking all ICMP. This breaks path MTU discovery, and in IPv6 it breaks the protocol itself.
7. Using `DROP` on your own LAN where `REJECT` gives instant, readable errors instead of timeouts.
8. Believing the `nat` table sees every packet. It only sees the first packet of each connection; the rest follow the tracked translation.
9. Using hostnames in rules. They are resolved once, when the rule is added, and never again.
10. Expecting persistence. Without script 10, a reboot returns you to the old rules (or none).
11. Running iptables, ufw, firewalld and Docker together without knowing who owns which chain.
12. Testing on a remote machine without the rollback from script 1.

### iptables and nftables

On current distributions the `iptables` command is usually `iptables-nft`: the familiar syntax, but the rules are stored in nftables. Check with `iptables -V`; the output says `(nf_tables)` or `(legacy)`. Do not mix the two backends on one machine.

```bash
# Translate a rule into nftables syntax
iptables-translate -A INPUT -p tcp --dport 22 -j ACCEPT
# Translate a whole saved ruleset
iptables-restore-translate -f /root/rules.v4
```

### Practice safely in a lab

Network namespaces give you a private network stack, so you can break the firewall without touching your real connection.

```bash
ip netns add lab1; ip netns add lab2
ip link add v1 type veth peer name v2
ip link set v1 netns lab1; ip link set v2 netns lab2
ip -n lab1 addr add 10.9.0.1/24 dev v1; ip -n lab2 addr add 10.9.0.2/24 dev v2
ip -n lab1 link set v1 up; ip -n lab2 link set v2 up
ip -n lab1 link set lo up; ip -n lab2 link set lo up

ip netns exec lab1 iptables -P INPUT DROP           # this firewall exists only inside lab1
ip netns exec lab2 ping -c1 -W1 10.9.0.1            # fails
ip netns exec lab1 iptables -A INPUT -p icmp -j ACCEPT
ip netns exec lab2 ping -c1 -W1 10.9.0.1            # works

ip netns del lab1; ip netns del lab2                # clean up
```

## 9. Cheat sheet

### Find an example by task

- **Block an address or network:** 16 to 19, 120, 153
- **Open a port or service:** 10 to 12, 31 to 35
- **Rate limits and connection limits:** 48, 56, 95 to 102
- **Logging:** 54 to 57, 137 to 140
- **Share the internet (NAT):** 67 to 72
- **Port forwarding:** 73 to 79
- **Proxies and redirects:** 80 to 83, 148, script 7
- **Zones, guest and DMZ networks:** 84 to 91, script 4
- **Load balancing and multi-WAN:** 92, 93, 145 to 147, script 6
- **Port scans and malformed packets:** 103 to 109, 150
- **DDoS and SYN floods:** 100, 149, script 5
- **Time-based rules:** 112 to 114
- **Per-user rules:** 115 to 117, 154
- **Marks, QoS, DSCP, TTL:** 126 to 134
- **Docker:** 157 to 159, script 8
- **IPv6:** 160 to 162, script 9
- **Save, restore, back up:** 7, 30, 163, 164, script 10
- **Debugging:** 137, 144, 155, 165, 166, section 8

### Commands (the letter after iptables)

- `-A chain` append a rule, `-I chain [n]` insert at position n (default 1)
- `-D chain n` or `-D chain rule` delete, `-R chain n rule` replace
- `-C chain rule` check that a rule exists
- `-L` list, `-S` print as commands, `-F` flush, `-Z` zero counters
- `-N chain` new chain, `-X chain` delete chain, `-E old new` rename chain
- `-P chain target` set the default policy (`ACCEPT` or `DROP`)

### General options

- `-t table` choose the table (default `filter`)
- `-p protocol`, `-s source`, `-d destination`, `-i in-interface`, `-o out-interface`, `-f` fragments
- `!` before an option negates it, for example `! -s 10.0.0.0/8`
- `-m module` loads a match extension, `-j target` jumps to a target, `-g chain` goes to a chain without returning
- `-n` numeric, `-v` verbose, `-x` exact counters, `--line-numbers`, `-w [seconds]` wait for the lock, `-c pkts bytes` preset counters

### Match options

- **tcp:** `--sport`, `--dport`, `--tcp-flags MASK COMP`, `--syn`, `--tcp-option`
- **udp:** `--sport`, `--dport`
- **icmp:** `--icmp-type` (list the names with `iptables -p icmp -h`); **icmpv6** in `ip6tables`
- **multiport:** `--sports`, `--dports`, `--ports` (comma lists and ranges)
- **conntrack:** `--ctstate NEW,ESTABLISHED,RELATED,INVALID,UNTRACKED,DNAT,SNAT`, `--ctorigdst`, `--ctorigdstport`, `--ctreplsrc`, `--ctstatus`, `--ctdir`
- **limit:** `--limit rate`, `--limit-burst n`; **hashlimit:** per-key limits with `--hashlimit-above`, `--hashlimit-mode`, `--hashlimit-name`
- **connlimit:** `--connlimit-above n`, `--connlimit-mask bits`; **quota:** `--quota bytes`; **connbytes:** `--connbytes from:to`
- **recent:** `--name`, `--set`, `--rcheck`, `--update`, `--remove`, `--seconds`, `--hitcount`
- **set:** `--match-set name src|dst`; **iprange:** `--src-range`, `--dst-range`; **mac:** `--mac-source`
- **string:** `--string`, `--hex-string`, `--algo bm|kmp`, `--from`, `--to`; **u32:** raw header bytes; **length:** `--length min:max`
- **time:** `--timestart`, `--timestop`, `--weekdays`, `--datestart`, `--datestop`, `--kerneltz`
- **owner:** `--uid-owner`, `--gid-owner`; **addrtype:** `--src-type`, `--dst-type`; **pkttype:** `--pkt-type`
- **mark / connmark:** `--mark value[/mask]`; **dscp:** `--dscp`, `--dscp-class`; **ttl / hl:** `--ttl-eq|lt|gt`, `--hl-eq|lt|gt`
- **statistic:** `--mode random|nth`, `--probability`, `--every`, `--packet`; **physdev:** `--physdev-in`, `--physdev-out`, `--physdev-is-bridged`
- **comment:** `--comment text`; **socket**, **policy** (IPsec), **bpf** and **cgroup** for special cases

### Targets

- **Verdicts:** `ACCEPT`, `DROP`, `REJECT --reject-with type`, `RETURN`, a chain name
- **NAT:** `DNAT --to-destination ip[:port]`, `SNAT --to-source ip[-ip]`, `MASQUERADE [--to-ports]`, `REDIRECT --to-ports`, `TPROXY`
- **Logging:** `LOG --log-prefix --log-level`, `NFLOG --nflog-group`, `NFQUEUE --queue-num`, `TRACE`
- **Tagging:** `MARK --set-mark`, `CONNMARK --save-mark|--restore-mark`, `CLASSIFY --set-class`, `DSCP`, `TOS`, `TTL`
- **Tuning and tracking:** `TCPMSS --clamp-mss-to-pmtu`, `CT --notrack|--helper`, `SYNPROXY`, `SET --add-set|--del-set`

### Which table and chain for which job

- Allow or block traffic **to this machine**: `filter` table, `INPUT`
- Allow or block traffic **routed through** this machine: `filter`, `FORWARD`
- Allow or block traffic **made by** this machine: `filter`, `OUTPUT`
- Share one public address: `nat`, `POSTROUTING`, `MASQUERADE` or `SNAT`
- Publish an internal server: `nat`, `PREROUTING`, `DNAT`, plus a `filter FORWARD` rule
- Send traffic to a local program: `nat`, `PREROUTING` or `OUTPUT`, `REDIRECT` (or `mangle` with `TPROXY`)
- Mark traffic for routing or shaping: `mangle`, `PREROUTING` (before the routing decision) or `OUTPUT`
- Change TTL, DSCP, TOS or MSS: `mangle`
- Drop attacks cheaply or skip tracking: `raw`, `PREROUTING`

### Learning path

1. Do examples 1 to 30 in the lab above until the rule list reads like a sentence to you.
2. Add examples 31 to 66, and read your own logs.
3. Build script 4 in a lab with three namespaces and make the guest zone fail on purpose.
4. Move to examples 95 to 144 one module at a time, checking counters after each rule.
5. Combine them in the Level 5 designs and the remaining scripts. Always keep script 1 close.
