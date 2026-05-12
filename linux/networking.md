# Networking

Comprehensive reference for Linux networking — ip command, routing, firewall, DNS, and TCP tuning.

---

## Network Interfaces

### ip Command (iproute2)

```bash
# Show interfaces
ip link show
ip -br link show             # brief output
ip -s link show eth0         # with statistics
ip -j link show              # JSON output

# Interface up/down
ip link set eth0 up
ip link set eth0 down

# Set MAC address
ip link set eth0 address 02:42:ac:11:00:02

# Set MTU
ip link set eth0 mtu 9000

# IP addresses
ip addr show
ip -br addr show             # brief
ip addr show dev eth0
ip addr add 192.168.1.100/24 dev eth0
ip addr add 192.168.1.101/24 dev eth0 label eth0:1    # alias
ip addr del 192.168.1.100/24 dev eth0
ip addr flush dev eth0       # remove all addresses

# Virtual interfaces
ip link add veth0 type veth peer name veth1             # veth pair
ip link add br0 type bridge                              # bridge
ip link set eth0 master br0                              # add port to bridge
ip link add bond0 type bond mode 802.3ad                 # bonding
ip link add vlan100 link eth0 type vlan id 100           # VLAN
ip link add macvlan0 link eth0 type macvlan mode bridge  # macvlan
ip link add gre0 type gre remote 10.0.0.2 local 10.0.0.1 # GRE tunnel
ip link add wg0 type wireguard                           # WireGuard

ip link del veth0            # delete interface
```

### Legacy Commands Mapping

| Legacy | iproute2 |
|--------|----------|
| `ifconfig` | `ip addr`, `ip link` |
| `ifconfig eth0 up` | `ip link set eth0 up` |
| `route` | `ip route` |
| `route add` | `ip route add` |
| `arp` | `ip neigh` |
| `netstat` | `ss` |
| `netstat -rn` | `ip route` |
| `brctl` | `ip link` (bridge) |
| `vconfig` | `ip link` (vlan) |

---

## Routing

```bash
# Show routing table
ip route show
ip route show table all
ip -6 route show             # IPv6 routes

# Add routes
ip route add 10.0.0.0/8 via 192.168.1.1
ip route add 10.0.0.0/8 via 192.168.1.1 dev eth0
ip route add default via 192.168.1.1
ip route add 192.168.2.0/24 dev eth1 src 192.168.2.1

# Delete routes
ip route del 10.0.0.0/8
ip route del default

# Replace (add or update)
ip route replace 10.0.0.0/8 via 192.168.1.1

# Blackhole/unreachable
ip route add blackhole 10.10.0.0/16
ip route add unreachable 10.10.0.0/16
ip route add prohibit 10.10.0.0/16

# Which route would be used?
ip route get 8.8.8.8

# Multipath / ECMP
ip route add default \
  nexthop via 192.168.1.1 weight 1 \
  nexthop via 192.168.2.1 weight 1

# Policy routing (multiple routing tables)
ip rule add from 192.168.1.0/24 table 100
ip route add default via 10.0.0.1 table 100
ip rule list
ip rule del from 192.168.1.0/24 table 100
```

---

## ss (Socket Statistics)

```bash
# Listening sockets
ss -tlnp                    # TCP listening, numeric, with process
ss -ulnp                    # UDP listening

# All connections
ss -tanp                    # all TCP with process info
ss -s                       # summary statistics

# Filter by state
ss -t state established
ss -t state time-wait
ss -t state close-wait

# Filter by port/address
ss -tn dport = :443
ss -tn sport = :80
ss -tn dst 10.0.0.0/8
ss -tn 'dport >= :1024'

# Show socket memory usage
ss -tm

# Show timer info
ss -to

# Show internal TCP info (cwnd, rtt, etc.)
ss -ti
```

---

## Bridges

```bash
# Create bridge
ip link add br0 type bridge
ip link set br0 up

# Add ports
ip link set eth0 master br0
ip link set eth1 master br0

# Assign IP to bridge
ip addr add 192.168.1.1/24 dev br0

# Show bridge info
bridge link show
bridge fdb show              # forwarding database (MAC table)
bridge vlan show             # VLAN info

# STP
ip link set br0 type bridge stp_state 1
bridge link set dev eth0 cost 100

# Remove port
ip link set eth0 nomaster
ip link del br0
```

---

## Bonding

```bash
# Create bond
ip link add bond0 type bond mode 802.3ad
ip link set bond0 up

# Add slaves
ip link set eth0 down
ip link set eth1 down
ip link set eth0 master bond0
ip link set eth1 master bond0
ip link set eth0 up
ip link set eth1 up

# Assign IP
ip addr add 10.0.0.1/24 dev bond0
```

| Mode | Name | Description |
|------|------|-------------|
| 0 | balance-rr | Round-robin |
| 1 | active-backup | Only active slave |
| 2 | balance-xor | XOR of MAC addresses |
| 3 | broadcast | All slaves |
| 4 | 802.3ad | LACP (requires switch support) |
| 5 | balance-tlb | Adaptive transmit load balancing |
| 6 | balance-alb | Adaptive load balancing |

---

## VLANs

```bash
# Create VLAN interface
ip link add link eth0 name eth0.100 type vlan id 100
ip link set eth0.100 up
ip addr add 192.168.100.1/24 dev eth0.100

# Show VLAN info
cat /proc/net/vlan/config

# Delete
ip link del eth0.100
```

---

## Firewall

### nftables (modern)

```bash
# List rules
nft list ruleset
nft list table inet filter
nft list chain inet filter input

# Create table and chains
nft add table inet filter
nft add chain inet filter input { type filter hook input priority 0 \; policy drop \; }
nft add chain inet filter forward { type filter hook forward priority 0 \; policy drop \; }
nft add chain inet filter output { type filter hook output priority 0 \; policy accept \; }

# Add rules
nft add rule inet filter input ct state established,related accept
nft add rule inet filter input iif lo accept
nft add rule inet filter input tcp dport 22 accept
nft add rule inet filter input tcp dport { 80, 443 } accept
nft add rule inet filter input ip saddr 10.0.0.0/8 accept
nft add rule inet filter input icmp type echo-request accept
nft add rule inet filter input counter drop     # default drop with counter

# NAT
nft add table inet nat
nft add chain inet nat postrouting { type nat hook postrouting priority 100 \; }
nft add rule inet nat postrouting oif eth0 masquerade
nft add chain inet nat prerouting { type nat hook prerouting priority -100 \; }
nft add rule inet nat prerouting tcp dport 8080 dnat to 192.168.1.100:80

# Rate limiting
nft add rule inet filter input tcp dport 22 ct state new limit rate 3/minute accept

# Save/restore
nft list ruleset > /etc/nftables.conf
nft -f /etc/nftables.conf

# Flush
nft flush ruleset
nft flush chain inet filter input
```

### iptables (legacy)

```bash
# List rules
iptables -L -n -v
iptables -L -n -v --line-numbers
iptables -t nat -L -n -v

# Default policy
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# Allow established
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i lo -j ACCEPT

# Allow services
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT

# NAT / masquerade
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80
echo 1 > /proc/sys/net/ipv4/ip_forward

# Rate limiting
iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m limit --limit 3/min -j ACCEPT

# Delete rule
iptables -D INPUT 3                 # by line number
iptables -D INPUT -p tcp --dport 80 -j ACCEPT   # by spec

# Save/restore
iptables-save > /etc/iptables.rules
iptables-restore < /etc/iptables.rules

# Flush
iptables -F
iptables -t nat -F
```

### firewalld

```bash
# Zones
firewall-cmd --get-zones
firewall-cmd --get-default-zone
firewall-cmd --get-active-zones
firewall-cmd --set-default-zone=public

# List rules
firewall-cmd --list-all
firewall-cmd --zone=public --list-all

# Add service (runtime)
firewall-cmd --add-service=http
firewall-cmd --add-service=https
firewall-cmd --add-port=8080/tcp

# Permanent
firewall-cmd --permanent --add-service=http
firewall-cmd --reload

# Rich rules
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.0.0/8" port port="3306" protocol="tcp" accept'

# NAT / masquerade
firewall-cmd --permanent --add-masquerade
firewall-cmd --permanent --add-forward-port=port=8080:proto=tcp:toport=80:toaddr=192.168.1.100

# Remove
firewall-cmd --permanent --remove-service=http
firewall-cmd --reload
```

---

## DNS

### /etc/resolv.conf

```bash
nameserver 8.8.8.8
nameserver 8.8.4.4
search example.com internal.example.com
options timeout:2 attempts:3 rotate
```

### systemd-resolved

```bash
# Status
resolvectl status
resolvectl query example.com

# Configure
# /etc/systemd/resolved.conf
# [Resolve]
# DNS=8.8.8.8 8.8.4.4
# FallbackDNS=1.1.1.1
# Domains=~. example.com
# DNSSEC=allow-downgrade
# DNSOverTLS=opportunistic

# Per-interface DNS
resolvectl dns eth0 10.0.0.1 10.0.0.2
resolvectl domain eth0 internal.example.com

# Flush cache
resolvectl flush-caches
resolvectl statistics
```

### DNS Lookup Tools

```bash
# dig
dig example.com
dig example.com A
dig example.com MX
dig @8.8.8.8 example.com     # specific server
dig +short example.com        # short output
dig +trace example.com        # trace delegation
dig -x 8.8.8.8               # reverse lookup

# host
host example.com
host -t MX example.com

# nslookup
nslookup example.com
nslookup -type=NS example.com
```

---

## Network Diagnostics

```bash
# Connectivity
ping -c 4 example.com
ping6 -c 4 example.com
ping -I eth0 example.com      # specific interface

# Traceroute
traceroute example.com
traceroute -T example.com     # TCP (useful when ICMP blocked)
traceroute -n example.com     # no DNS resolution
mtr example.com               # continuous traceroute

# Port testing
nc -zv host 22                # TCP connect test
nc -zvu host 53               # UDP test
curl -v telnet://host:port    # telnet-style test

# Packet capture
tcpdump -i eth0               # all traffic
tcpdump -i eth0 port 80       # specific port
tcpdump -i eth0 host 10.0.0.1
tcpdump -i eth0 -w capture.pcap   # save to file
tcpdump -r capture.pcap           # read from file
tcpdump -i eth0 'tcp[tcpflags] & (tcp-syn) != 0'   # SYN packets

# ARP / neighbor
ip neigh show                  # ARP table
ip neigh flush all             # clear ARP cache
arping -I eth0 192.168.1.1    # ARP ping

# Network statistics
nstat                          # kernel SNMP counters
netstat -s                     # protocol statistics
ethtool eth0                   # NIC info
ethtool -S eth0                # NIC statistics
ethtool -i eth0                # driver info
ethtool -k eth0                # offload features
```

---

## Network Namespaces

```bash
# Create
ip netns add ns1

# List
ip netns list

# Execute commands inside
ip netns exec ns1 ip addr show
ip netns exec ns1 bash

# Connect namespaces with veth
ip link add veth0 type veth peer name veth1
ip link set veth1 netns ns1
ip addr add 10.0.0.1/24 dev veth0
ip link set veth0 up
ip netns exec ns1 ip addr add 10.0.0.2/24 dev veth1
ip netns exec ns1 ip link set veth1 up
ip netns exec ns1 ip link set lo up

# Delete
ip netns del ns1
```

---

## TCP Tuning

```bash
# Buffer sizes
sysctl net.core.rmem_max=16777216
sysctl net.core.wmem_max=16777216
sysctl net.ipv4.tcp_rmem="4096 87380 16777216"    # min default max
sysctl net.ipv4.tcp_wmem="4096 65536 16777216"

# Connection handling
sysctl net.core.somaxconn=65535                    # listen backlog
sysctl net.ipv4.tcp_max_syn_backlog=65535
sysctl net.core.netdev_max_backlog=65535           # NIC rx queue

# TIME_WAIT
sysctl net.ipv4.tcp_tw_reuse=1                     # reuse TIME_WAIT for outgoing
sysctl net.ipv4.tcp_fin_timeout=15                 # FIN-WAIT-2 timeout

# Keepalive
sysctl net.ipv4.tcp_keepalive_time=600
sysctl net.ipv4.tcp_keepalive_intvl=60
sysctl net.ipv4.tcp_keepalive_probes=3

# Congestion control
sysctl net.ipv4.tcp_congestion_control=bbr         # use BBR
sysctl net.core.default_qdisc=fq                   # fair queueing for BBR
sysctl net.ipv4.tcp_available_congestion_control    # list available

# Forwarding
sysctl net.ipv4.ip_forward=1
sysctl net.ipv6.conf.all.forwarding=1

# Port range
sysctl net.ipv4.ip_local_port_range="1024 65535"

# SYN cookies (SYN flood protection)
sysctl net.ipv4.tcp_syncookies=1

# Reverse path filtering
sysctl net.ipv4.conf.all.rp_filter=1
```
