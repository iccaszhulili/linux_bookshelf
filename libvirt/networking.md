# libvirt Networking

Comprehensive reference for libvirt virtual networking: network modes, XML configuration, DHCP/DNS, firewall integration, and advanced topologies.

**Documentation Links:**
- [Network XML Format](https://libvirt.org/formatnetwork.html)
- [Virtual Networking](https://wiki.libvirt.org/VirtualNetworking.html)
- [Network Filters](https://libvirt.org/formatnwfilter.html)
- [Firewall and Network Filtering](https://libvirt.org/firewall.html)

---

## Network Modes Overview

```
┌──────────────────────────────────────────────────────────┐
│ Host                                                     │
│                                                          │
│  ┌───────────────┐  NAT    ┌────────────────────────┐    │
│  │ default       │────────►│ Host physical NIC       │───►Internet
│  │ (virbr0)      │  iptables│ (enp3s0)              │    │
│  │ 192.168.122.1 │         └────────────────────────┘    │
│  │  │    │    │   │                                       │
│  │ vm1  vm2  vm3  │  Routed  ┌────────────────────────┐  │
│  └───────────────┘ ────────►│ Host routes packets     │  │
│                              │ (no NAT, needs ext      │  │
│  ┌───────────────┐           │  routing config)        │  │
│  │ isolated-net  │           └────────────────────────┘  │
│  │ (virbr1)      │                                       │
│  │ 10.0.0.1      │  Bridge   ┌────────────────────────┐  │
│  │  │    │       │ ─────────►│ VMs appear directly    │  │
│  │ vm4  vm5      │           │ on physical network    │  │
│  └───────────────┘           │ (br0 bridges to NIC)   │  │
│                              └────────────────────────┘  │
│  ┌───────────────┐                                       │
│  │ host-bridge   │  Open vSwitch  ┌──────────────────┐   │
│  │ (br0)         │ ─────────────►│ SDN-managed       │   │
│  │  │    │       │               │ virtual switch     │   │
│  │ vm6  vm7      │               └──────────────────┘   │
│  └───────────────┘                                       │
└──────────────────────────────────────────────────────────┘
```

| Mode | Connectivity | DHCP/DNS | Use Case |
|------|-------------|----------|----------|
| **NAT** (default) | VMs reach outside; outside can't reach VMs | libvirt dnsmasq | Development, isolated labs |
| **Routed** | Bidirectional (needs external routing) | libvirt dnsmasq | When you control upstream routing |
| **Isolated** | VMs talk only to each other and host | libvirt dnsmasq | Internal-only services, testing |
| **Bridge** | VMs on physical LAN | External DHCP | Production, full network integration |
| **macvtap** | Direct host NIC attach | External DHCP | Simple bridging without bridge setup |
| **Open vSwitch** | SDN-managed | External / OVS | Cloud, complex topologies, VLANs |
| **Passthrough** | SR-IOV VF direct assign | External DHCP | Maximum performance |

---

## NAT Network (Default)

The default network created by libvirt. VMs can reach external networks via host NAT, but external hosts cannot initiate connections to VMs.

```xml
<network>
  <name>default</name>
  <uuid>auto-generated</uuid>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:aa:bb:cc'/>
  <domain name='default.local' localOnly='yes'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
      <host mac='52:54:00:11:22:33' name='vm1' ip='192.168.122.10'/>
      <host mac='52:54:00:44:55:66' name='vm2' ip='192.168.122.11'/>
    </dhcp>
  </ip>
  <ip family='ipv6' address='fd00::1' prefix='64'>
    <dhcp>
      <range start='fd00::100' end='fd00::1ff'/>
    </dhcp>
  </ip>
</network>
```

**NAT with specific source address (for multi-homed hosts):**
```xml
<forward mode='nat'>
  <nat>
    <address start='10.0.0.100' end='10.0.0.100'/>
    <port start='1024' end='65535'/>
  </nat>
</forward>
```

**Port forwarding with iptables hooks:**
```bash
# Forward host port 8080 to VM 192.168.122.10:80
iptables -t nat -A PREROUTING -p tcp --dport 8080 \
  -j DNAT --to-destination 192.168.122.10:80
iptables -I FORWARD -p tcp -d 192.168.122.10 --dport 80 -j ACCEPT
```

Better approach — use libvirt hooks (see hooks.md) for persistent port forwarding.

---

## Routed Network

Packets are forwarded between the virtual network and the physical network via IP routing. No NAT — VMs have routable addresses (upstream router must know how to reach them).

```xml
<network>
  <name>routed-net</name>
  <forward mode='route' dev='enp3s0'/>
  <bridge name='virbr1' stp='on' delay='0'/>
  <ip address='10.10.10.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.10.10.100' end='10.10.10.200'/>
    </dhcp>
  </ip>
</network>
```

Upstream router needs a static route: `10.10.10.0/24 via <host-ip>`.

---

## Isolated Network

VMs can only communicate with each other and the host. No forwarding to physical network.

```xml
<network>
  <name>isolated-net</name>
  <!-- No <forward> element = isolated -->
  <bridge name='virbr2' stp='on' delay='0'/>
  <ip address='10.0.0.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.0.100' end='10.0.0.200'/>
    </dhcp>
  </ip>
</network>
```

---

## Bridge Network (Host Bridge)

VMs connect directly to a pre-existing Linux bridge on the host. libvirt does not manage the bridge — it must be created separately.

```xml
<network>
  <name>host-bridge</name>
  <forward mode='bridge'/>
  <bridge name='br0'/>
</network>
```

**Host bridge setup (NetworkManager):**
```bash
# Create bridge
nmcli con add type bridge ifname br0 con-name br0 \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "8.8.8.8 8.8.4.4" \
  ipv4.method manual

# Add physical NIC as bridge port
nmcli con add type bridge-slave ifname enp3s0 master br0

# Activate
nmcli con up br0
```

**Host bridge setup (systemd-networkd):**
```ini
# /etc/systemd/network/br0.netdev
[NetDev]
Name=br0
Kind=bridge

# /etc/systemd/network/br0.network
[Match]
Name=br0
[Network]
Address=192.168.1.100/24
Gateway=192.168.1.1
DNS=8.8.8.8

# /etc/systemd/network/enp3s0.network
[Match]
Name=enp3s0
[Network]
Bridge=br0
```

**Directly use the bridge without a libvirt network definition:**
```xml
<!-- In domain XML — no libvirt network needed -->
<interface type='bridge'>
  <source bridge='br0'/>
  <model type='virtio'/>
</interface>
```

---

## Open vSwitch Network

```xml
<network>
  <name>ovs-net</name>
  <forward mode='bridge'/>
  <bridge name='ovsbr0'/>
  <virtualport type='openvswitch'/>
  <portgroup name='vlan100' default='yes'>
    <vlan>
      <tag id='100'/>
    </vlan>
  </portgroup>
  <portgroup name='vlan200'>
    <vlan>
      <tag id='200'/>
    </vlan>
  </portgroup>
  <portgroup name='trunk'>
    <vlan trunk='yes'>
      <tag id='100'/>
      <tag id='200'/>
      <tag id='300'/>
    </vlan>
  </portgroup>
</network>
```

**Domain interface using OVS portgroup:**
```xml
<interface type='network'>
  <source network='ovs-net' portgroup='vlan100'/>
  <model type='virtio'/>
</interface>
```

---

## DHCP and DNS Configuration

### Static DHCP Reservations

```xml
<ip address='192.168.122.1' netmask='255.255.255.0'>
  <dhcp>
    <range start='192.168.122.100' end='192.168.122.200'/>
    <!-- Static reservations -->
    <host mac='52:54:00:11:22:33' name='web1' ip='192.168.122.10'/>
    <host mac='52:54:00:44:55:66' name='db1'  ip='192.168.122.11'/>
    <!-- DHCP options (BOOTP) -->
    <bootp file='pxelinux.0' server='192.168.122.1'/>
  </dhcp>
</ip>
```

### DNS Configuration

```xml
<network>
  <name>my-network</name>
  <forward mode='nat'/>
  <bridge name='virbr0'/>

  <!-- DNS domain -->
  <domain name='lab.local' localOnly='yes'/>

  <dns enable='yes'>
    <!-- Forward specific domains to upstream DNS -->
    <forwarder domain='corp.example.com' addr='10.0.0.53'/>

    <!-- Static DNS entries -->
    <host ip='192.168.122.10'>
      <hostname>web1</hostname>
      <hostname>web1.lab.local</hostname>
    </host>
    <host ip='192.168.122.11'>
      <hostname>db1</hostname>
      <hostname>db1.lab.local</hostname>
    </host>

    <!-- SRV records -->
    <srv service='ldap' protocol='tcp' domain='lab.local'
         target='ldap.lab.local' port='389' priority='10' weight='100'/>

    <!-- TXT records -->
    <txt name='lab.local' value='v=spf1 a -all'/>
  </dns>

  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.100' end='192.168.122.200'/>
    </dhcp>
  </ip>
</network>
```

### Dynamic DHCP/DNS Updates

```bash
# Add static DHCP reservation live
virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:aa:bb:cc' name='new-vm' ip='192.168.122.50'/>" \
  --live --config

# Add DNS host entry live
virsh net-update default add dns-host \
  "<host ip='192.168.122.50'><hostname>new-vm</hostname></host>" \
  --live --config

# Remove entries
virsh net-update default delete ip-dhcp-host \
  "<host mac='52:54:00:aa:bb:cc'/>" --live --config

# View DHCP leases
virsh net-dhcp-leases default

# dnsmasq lease file
cat /var/lib/libvirt/dnsmasq/default.leases

# dnsmasq config (generated by libvirt)
cat /var/lib/libvirt/dnsmasq/default.conf

# Custom dnsmasq options via addnhosts/addnconf
# /var/lib/libvirt/dnsmasq/default.addnhosts  (hosts file format)
# /var/lib/libvirt/dnsmasq/default.conf        (dnsmasq conf additions)
```

---

## Network Filters (nwfilter)

nwfilter provides VM-level firewall rules using ebtables/iptables/nftables. Rules are applied to the VM's tap interface.

### Built-in Filters

```bash
virsh nwfilter-list
# Common built-in filters:
# clean-traffic       — anti-spoofing (MAC, IP, ARP)
# allow-arp           — allow ARP
# allow-dhcp          — allow DHCP client
# allow-ipv4          — allow all IPv4
# allow-incoming-ipv4 — allow incoming IPv4
# no-mac-spoofing     — prevent MAC spoofing
# no-ip-spoofing      — prevent IP spoofing
# no-arp-spoofing     — prevent ARP spoofing
# no-other-l2-traffic — drop non-IP/ARP L2
# no-other-rarp-traffic
# qemu-announce-self  — RARP for migration
```

### Applying Filters to VMs

```xml
<!-- In domain interface XML -->
<interface type='network'>
  <source network='default'/>
  <model type='virtio'/>
  <filterref filter='clean-traffic'>
    <parameter name='IP' value='192.168.122.10'/>
    <parameter name='MAC' value='52:54:00:11:22:33'/>
  </filterref>
</interface>
```

### Custom Filter Definition

```xml
<!-- Allow SSH and HTTP, deny everything else -->
<filter name='web-server-filter' chain='root'>
  <!-- Include anti-spoofing -->
  <filterref filter='clean-traffic'/>

  <!-- Allow SSH from management network -->
  <rule action='accept' direction='in' priority='500'>
    <tcp srcipaddr='10.0.0.0' srcipmask='255.255.255.0' dstportstart='22'/>
  </rule>

  <!-- Allow HTTP/HTTPS from anywhere -->
  <rule action='accept' direction='in' priority='500'>
    <tcp dstportstart='80'/>
  </rule>
  <rule action='accept' direction='in' priority='500'>
    <tcp dstportstart='443'/>
  </rule>

  <!-- Allow ICMP -->
  <rule action='accept' direction='in' priority='500'>
    <icmp/>
  </rule>

  <!-- Allow established connections -->
  <rule action='accept' direction='in' priority='500'>
    <tcp state='ESTABLISHED,RELATED'/>
  </rule>
  <rule action='accept' direction='in' priority='500'>
    <udp state='ESTABLISHED,RELATED'/>
  </rule>

  <!-- Allow all outbound -->
  <rule action='accept' direction='out' priority='500'>
    <all/>
  </rule>

  <!-- Drop everything else inbound -->
  <rule action='drop' direction='in' priority='1000'>
    <all/>
  </rule>
</filter>
```

```bash
virsh nwfilter-define web-server-filter.xml
```

### Rate Limiting

```xml
<filter name='rate-limited' chain='root'>
  <filterref filter='clean-traffic'/>
  <!-- Limit incoming connections per second -->
  <rule action='accept' direction='in' priority='500'>
    <tcp dstportstart='80' connlimit-above='50'/>
  </rule>
</filter>
```

---

## macvtap / Direct Attachment

Attach VMs directly to a host physical interface without creating a bridge. Simpler but with limitations (host-to-VM communication may not work in bridge mode).

```xml
<!-- Domain interface XML -->
<interface type='direct'>
  <source dev='enp3s0' mode='bridge'/>
  <model type='virtio'/>
</interface>
```

**macvtap modes:**

| Mode | VM↔VM | VM↔External | VM↔Host | Use Case |
|------|-------|-------------|---------|----------|
| `bridge` | Yes (same NIC) | Yes | No* | Default, simple bridging |
| `vepa` | Via ext. switch | Yes | Via switch | Requires VEPA-capable switch |
| `private` | No | Yes | No | Strict isolation |
| `passthrough` | No | Yes | No | SR-IOV VF passthrough |

*Host-to-VM in bridge mode requires a separate interface or additional macvlan on the host.

---

## Multi-Network Topologies

### Application Tier Network

```xml
<!-- Frontend network (NAT, internet-facing) -->
<network>
  <name>frontend</name>
  <forward mode='nat'/>
  <bridge name='virbr-fe'/>
  <ip address='10.0.1.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.1.100' end='10.0.1.200'/>
    </dhcp>
  </ip>
</network>

<!-- Backend network (isolated, DB tier) -->
<network>
  <name>backend</name>
  <bridge name='virbr-be'/>
  <ip address='10.0.2.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.2.100' end='10.0.2.200'/>
    </dhcp>
  </ip>
</network>

<!-- Management network (isolated, SSH/monitoring) -->
<network>
  <name>management</name>
  <bridge name='virbr-mgmt'/>
  <ip address='10.0.99.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.99.100' end='10.0.99.200'/>
    </dhcp>
  </ip>
</network>
```

**VM with multiple NICs:**
```xml
<interface type='network'>
  <source network='frontend'/>
  <model type='virtio'/>
</interface>
<interface type='network'>
  <source network='backend'/>
  <model type='virtio'/>
</interface>
<interface type='network'>
  <source network='management'/>
  <model type='virtio'/>
</interface>
```

---

## Troubleshooting Networking

```bash
# Check libvirt-managed iptables rules
iptables -L -n -v -t nat | grep virbr
iptables -L -n -v -t filter | grep virbr

# nftables (RHEL 9+ uses nftables backend)
nft list ruleset | grep -A5 libvirt

# Check bridge status
ip link show type bridge
bridge link show
brctl show                          # legacy tool

# Check dnsmasq process
ps aux | grep dnsmasq
cat /var/lib/libvirt/dnsmasq/default.conf

# DNS resolution test
nslookup vm1.default.local 192.168.122.1

# Capture traffic on virtual bridge
tcpdump -i virbr0 -n
tcpdump -i vnet0 -n                 # specific VM tap

# Check VM's tap interface
virsh domiflist vm1
ip link show vnet0

# Restart network
virsh net-destroy default && virsh net-start default

# Firewall zones (firewalld)
firewall-cmd --get-active-zones
firewall-cmd --zone=libvirt --list-all

# Common issues:
# 1. VMs can't reach internet → check iptables NAT rules, ip_forward
# 2. VMs can't reach each other → check bridge, STP, nwfilter
# 3. DHCP not working → check dnsmasq running, port 67/68
# 4. DNS not resolving → check dnsmasq, /etc/resolv.conf in VM

# Verify IP forwarding
sysctl net.ipv4.ip_forward          # must be 1
sysctl net.ipv6.conf.all.forwarding
```
