# QEMU Networking

Comprehensive reference for QEMU network backends, NIC emulation, and advanced networking configurations.

**Documentation Links:**
- [QEMU Networking](https://qemu.readthedocs.io/en/latest/system/net.html)
- [Networking Wiki](https://wiki.qemu.org/Documentation/Networking)

---

## Architecture

QEMU networking has two components:

1. **Frontend** (guest-facing NIC): the emulated or paravirtualized network card visible to the guest
2. **Backend** (host-facing netdev): how the NIC's traffic reaches the host or external network

```
Guest OS
  └── NIC driver (virtio-net, e1000e, etc.)
         │
         │  Frontend (-device)
         ▼
┌─────────────────────┐
│ QEMU NIC Emulation  │
│ (virtio-net-pci,    │
│  e1000e, rtl8139)   │
└────────┬────────────┘
         │
         │  Backend (-netdev)
         ▼
┌─────────────────────────────────────────────┐
│ Network Backend                              │
│                                              │
│  user     — NAT via SLIRP (no root)          │
│  tap      — Layer 2 tap device (bridged)     │
│  vhost-net — tap + kernel datapath offload   │
│  socket   — connect QEMUs together           │
│  vde      — Virtual Distributed Ethernet     │
│  vhost-user — userspace datapath (DPDK)      │
│  vmnet    — macOS vmnet framework            │
└──────────────────────────────────────────────┘
```

---

## User-Mode Networking (SLIRP)

Built-in NAT networking — no root, no tap device, no bridge. Guest can reach the internet, but external hosts cannot initiate connections (unless port-forwarded).

```bash
# Basic user networking
-netdev user,id=n0 \
-device virtio-net-pci,netdev=n0

# Custom subnet
-netdev user,id=n0,net=10.0.2.0/24,host=10.0.2.2,dhcpstart=10.0.2.15

# Port forwarding (host:port → guest:port)
-netdev user,id=n0,\
hostfwd=tcp::2222-:22,\
hostfwd=tcp::8080-:80,\
hostfwd=tcp::8443-:443,\
hostfwd=udp::5353-:53

# Port forwarding with bind address
-netdev user,id=n0,hostfwd=tcp:0.0.0.0:2222-:22
-netdev user,id=n0,hostfwd=tcp:127.0.0.1:2222-:22   # localhost only

# Custom DNS
-netdev user,id=n0,dnssearch=example.com,dns=8.8.8.8

# Guest-visible hostname
-netdev user,id=n0,hostname=my-vm

# TFTP server (for PXE/testing)
-netdev user,id=n0,tftp=/path/to/tftproot,bootfile=pxelinux.0

# SMB share (Samba, auto-configured)
-netdev user,id=n0,smb=/shared/directory

# Restrict (no outbound access, only forwarded ports)
-netdev user,id=n0,restrict=on,hostfwd=tcp::2222-:22

# Guest forwarding (guest port → host service)
-netdev user,id=n0,guestfwd=tcp:10.0.2.100:8080-tcp:127.0.0.1:8080

# IPv6
-netdev user,id=n0,ipv6-net=fec0::/64,ipv6-host=fec0::2
```

**Limitations:**
- ICMP (ping) doesn't work from guest by default
- No incoming connections without port forwarding
- Performance is lower than tap/vhost
- No multicast or broadcast
- UDP is unreliable for some protocols

**Default network:**
| Item | Address |
|------|---------|
| Guest IP | 10.0.2.15 (via DHCP) |
| Gateway | 10.0.2.2 |
| DNS | 10.0.2.3 |
| SMB host | 10.0.2.4 |
| Netmask | 255.255.255.0 |

---

## TAP Networking

Layer 2 networking via Linux tap devices. Guest appears as a regular host on the bridged network. Requires root or CAP_NET_ADMIN.

```bash
# Basic tap (scripts handle bridge attachment)
-netdev tap,id=n0,ifname=tap0,script=/etc/qemu-ifup,downscript=/etc/qemu-ifdown \
-device virtio-net-pci,netdev=n0

# No scripts (manual bridge setup)
-netdev tap,id=n0,ifname=tap0,script=no,downscript=no \
-device virtio-net-pci,netdev=n0

# Auto-create tap with bridge helper (recommended)
-netdev tap,id=n0,helper=/usr/lib/qemu/qemu-bridge-helper \
-device virtio-net-pci,netdev=n0
# Requires: echo "allow br0" >> /etc/qemu/bridge.conf

# Custom MAC address
-device virtio-net-pci,netdev=n0,mac=52:54:00:12:34:56

# Tap with FD passing (used by libvirt)
-netdev tap,id=n0,fd=3 \
-device virtio-net-pci,netdev=n0

# Tap with vnet_hdr (offloading, needed for vhost)
-netdev tap,id=n0,ifname=tap0,vnet_hdr=on,script=no
```

### Manual Bridge Setup

```bash
# Create bridge
ip link add br0 type bridge
ip addr add 192.168.1.1/24 dev br0
ip link set br0 up

# Create tap device
ip tuntap add dev tap0 mode tap
ip link set tap0 up
ip link set tap0 master br0

# Add physical NIC to bridge (careful — may lose connectivity)
ip link set enp3s0 master br0

# Standard ifup script (/etc/qemu-ifup)
#!/bin/bash
switch=br0
ip link set $1 up
ip link set $1 master ${switch}

# Standard ifdown script (/etc/qemu-ifdown)
#!/bin/bash
switch=br0
ip link set $1 nomaster
ip link set $1 down
```

---

## vhost-net (Kernel Offload)

Offloads virtio-net data path from QEMU userspace to the kernel `vhost-net` module. Dramatically reduces latency and CPU usage for networking.

```bash
# vhost-net (recommended for production)
-netdev tap,id=n0,ifname=tap0,vhost=on,script=no \
-device virtio-net-pci,netdev=n0

# vhost-net with multi-queue
-netdev tap,id=n0,ifname=tap0,vhost=on,queues=4,script=no \
-device virtio-net-pci,netdev=n0,mq=on,vectors=10

# vhost-net with fixed FDs
-netdev tap,id=n0,vhost=on,vhostfd=4,fd=3
```

```
Without vhost-net:                 With vhost-net:
Guest ←→ QEMU ←→ Kernel           Guest ←→ Kernel (vhost-net)
   (2 context switches)              (1 context switch)
```

```bash
# Verify vhost-net module is loaded
lsmod | grep vhost_net
modprobe vhost_net
ls /dev/vhost-net
```

---

## vhost-user (Userspace Datapath)

Offloads data path to a separate userspace process (e.g., DPDK OVS, SPDK). Uses shared memory for zero-copy I/O.

```bash
# vhost-user with UNIX socket
-chardev socket,id=vhostchar0,path=/tmp/vhost-user.sock \
-netdev vhost-user,id=n0,chardev=vhostchar0,queues=4 \
-device virtio-net-pci,netdev=n0,mq=on

# Requires shared memory
-object memory-backend-memfd,id=mem,size=4G,share=on \
-numa node,memdev=mem

# vhost-user for block devices (SPDK)
-chardev socket,id=vhostblk,path=/tmp/vhost-blk.sock \
-device vhost-user-blk-pci,chardev=vhostblk,num-queues=4
```

---

## Socket Networking (VM-to-VM)

Connect multiple QEMU instances directly without host network stack.

```bash
# TCP socket — server/client pair
# VM1 (server):
-netdev socket,id=n0,listen=:1234 \
-device virtio-net-pci,netdev=n0

# VM2 (client):
-netdev socket,id=n0,connect=127.0.0.1:1234 \
-device virtio-net-pci,netdev=n0

# UDP multicast — multiple VMs on same virtual LAN
# VM1:
-netdev socket,id=n0,mcast=230.0.0.1:1234 \
-device virtio-net-pci,netdev=n0,mac=52:54:00:00:00:01

# VM2:
-netdev socket,id=n0,mcast=230.0.0.1:1234 \
-device virtio-net-pci,netdev=n0,mac=52:54:00:00:00:02

# VM3:
-netdev socket,id=n0,mcast=230.0.0.1:1234 \
-device virtio-net-pci,netdev=n0,mac=52:54:00:00:00:03
```

---

## Network Packet Capture

```bash
# Dump all traffic on a netdev
-object filter-dump,id=dump0,netdev=n0,file=/tmp/vm-traffic.pcap

# With maxlen
-object filter-dump,id=dump0,netdev=n0,file=/tmp/vm.pcap,maxlen=1500

# From host side — capture on tap device
tcpdump -i tap0 -w /tmp/capture.pcap
tcpdump -i virbr0 -w /tmp/bridge-capture.pcap

# Filter mirror (send copy to another netdev for analysis)
-object filter-mirror,id=mirror0,netdev=n0,queue=tx,outdev=mirror-chr
-chardev socket,id=mirror-chr,host=monitor-host,port=12345
```

---

## Multiple NICs

```bash
# Two NICs on different networks
-netdev user,id=mgmt,hostfwd=tcp::2222-:22 \
-device virtio-net-pci,netdev=mgmt,mac=52:54:00:00:00:01 \
-netdev tap,id=data,ifname=tap0,vhost=on,script=no \
-device virtio-net-pci,netdev=data,mac=52:54:00:00:00:02

# Different NIC models (migration testing, driver testing)
-netdev user,id=n0 -device e1000e,netdev=n0 \
-netdev user,id=n1 -device virtio-net-pci,netdev=n1

# Set boot order (PXE from specific NIC)
-device virtio-net-pci,netdev=n0,bootindex=1
```

---

## NIC Models Comparison

| Model | Performance | Driver Support | Features | Use Case |
|-------|------------|----------------|----------|----------|
| `virtio-net-pci` | Best | Linux, Windows (w/ drivers) | Multi-queue, offloads, vhost | Production KVM |
| `e1000e` | Good | Universal | Reliable | Compat, no virtio drivers |
| `e1000` | Good | Universal | Older | Legacy guests |
| `rtl8139` | Fair | Very old guests | Basic | Very old OS |
| `vmxnet3` | Good | VMware guests | VMware offloads | VMware migration |
| `i82559er` | Fair | Broad | PXE | PXE boot testing |

---

## Performance Tuning

```bash
# Best performance configuration:
-netdev tap,id=n0,ifname=tap0,vhost=on,queues=4,script=no \
-device virtio-net-pci,netdev=n0,mq=on,vectors=10,\
  host_mtu=9000,\
  csum=on,guest_csum=on,\
  gso=on,guest_tso4=on,guest_tso6=on,guest_ufo=on,\
  host_tso4=on,host_tso6=on,host_ufo=on

# In guest (multi-queue RSS):
ethtool -L eth0 combined 4

# MTU 9000 (jumbo frames):
# Host:  ip link set tap0 mtu 9000
# Guest: ip link set eth0 mtu 9000

# Offload verification:
ethtool -k eth0    # in guest
```

### Performance Hierarchy

1. **SR-IOV VF passthrough** — best (near line-rate, zero QEMU overhead)
2. **vhost-user (DPDK)** — excellent (userspace offload, zero-copy)
3. **vhost-net + tap** — very good (kernel offload)
4. **tap (no vhost)** — good (QEMU handles datapath)
5. **user (SLIRP)** — acceptable (full emulation in QEMU, convenience only)

---

## No Networking

```bash
# Disable all default networking
-nic none

# Or explicitly no default NIC
-net none
```

---

## Legacy Syntax (-net)

The older `-net` syntax is still supported but `-netdev` + `-device` is preferred.

```bash
# Legacy (don't use for new setups)
-net nic,model=virtio -net user,hostfwd=tcp::2222-:22
-net nic,model=virtio -net tap,ifname=tap0,script=no
-net nic,model=virtio -net bridge,br=br0

# Equivalent modern syntax (preferred)
-netdev user,id=n0,hostfwd=tcp::2222-:22 -device virtio-net-pci,netdev=n0
-netdev tap,id=n0,ifname=tap0,script=no -device virtio-net-pci,netdev=n0
-netdev bridge,id=n0,br=br0 -device virtio-net-pci,netdev=n0
```
