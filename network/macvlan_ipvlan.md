# Macvlan and IPvlan

Advanced virtual networking modes for containers and VMs.

---

## Macvlan

**Description:** Multiple MAC addresses on a single NIC

**Documentation Links:**
- [Linux Macvlan Documentation](https://www.kernel.org/doc/html/latest/networking/macvlan.html)
- [Docker Macvlan Networks](https://docs.docker.com/network/macvlan/)
- [Macvlan Driver](https://developers.redhat.com/blog/2018/10/22/introduction-to-linux-interfaces-for-virtual-networking#macvlan)

**Topics:** Macvlan modes, bridge mode, private mode, passthru mode

**Macvlan Modes:**
- **Private**: Interfaces cannot communicate with each other
- **VEPA**: Virtual Ethernet Port Aggregator (hairpin mode)
- **Bridge**: Interfaces can communicate via software bridge
- **Passthru**: Single MAC address, exclusive use
- **Source**: Source-based filtering

---

## Macvlan Configuration

**Creating Macvlan Interfaces:**
```bash
# Create macvlan interface (bridge mode)
ip link add macvlan0 link eth0 type macvlan mode bridge
ip addr add 192.168.1.100/24 dev macvlan0
ip link set macvlan0 up

# Create private mode macvlan
ip link add macvlan1 link eth0 type macvlan mode private

# Create VEPA mode macvlan
ip link add macvlan2 link eth0 type macvlan mode vepa
```

---

## Macvlan with Docker

**Docker Macvlan Networks:**
```bash
# Create macvlan network
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  macvlan-net

# Run container with macvlan
docker run -d --network=macvlan-net \
  --ip=192.168.1.100 \
  --name=container1 \
  nginx

# 802.1Q VLAN with macvlan
docker network create -d macvlan \
  --subnet=192.168.100.0/24 \
  --gateway=192.168.100.1 \
  -o parent=eth0.100 \
  macvlan-vlan100
```

---

## Macvlan with libvirt

**libvirt Macvlan Configuration:**
```xml
<interface type='direct'>
  <source dev='eth0' mode='bridge'/>
  <model type='virtio'/>
</interface>
```

**Macvlan Modes in libvirt:**
- `mode='vepa'` - VEPA mode
- `mode='bridge'` - Bridge mode
- `mode='private'` - Private mode
- `mode='passthrough'` - Passthrough mode

---

## IPvlan

**Description:** Virtual network interface with same MAC address

**Documentation Links:**
- [Linux IPvlan Documentation](https://www.kernel.org/doc/html/latest/networking/ipvlan.html)
- [Docker IPvlan Networks](https://docs.docker.com/network/ipvlan/)
- [IPvlan Driver](https://developers.redhat.com/blog/2018/10/22/introduction-to-linux-interfaces-for-virtual-networking#ipvlan)

**Topics:** IPvlan L2 mode, IPvlan L3 mode, MAC address sharing

**Key Differences from Macvlan:**
- **Same MAC Address**: All IPvlan interfaces share parent's MAC
- **No MAC Table Overhead**: Reduces switch MAC table usage
- **Layer 3 Mode**: Route between networks
- **Better for Containers**: Avoids MAC address exhaustion

---

## IPvlan Modes

**L2 Mode (Layer 2):**
- Behaves like macvlan bridge mode
- All interfaces on same broadcast domain
- Uses same MAC address

**L3 Mode (Layer 3):**
- Routes between different subnets
- No broadcast/multicast support
- More efficient than L2

**L3S Mode (Layer 3 Symmetric):**
- L3 mode with symmetric routing
- Better for multi-host scenarios

---

## IPvlan Configuration

**Creating IPvlan Interfaces:**
```bash
# Create IPvlan L2 interface
ip link add ipvlan0 link eth0 type ipvlan mode l2
ip addr add 192.168.1.100/24 dev ipvlan0
ip link set ipvlan0 up

# Create IPvlan L3 interface
ip link add ipvlan1 link eth0 type ipvlan mode l3
ip addr add 192.168.2.100/24 dev ipvlan1
ip link set ipvlan1 up
ip route add 192.168.2.0/24 dev ipvlan1

# Create IPvlan L3S interface
ip link add ipvlan2 link eth0 type ipvlan mode l3s
```

---

## IPvlan with Docker

**Docker IPvlan Networks:**
```bash
# Create IPvlan L2 network
docker network create -d ipvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  -o ipvlan_mode=l2 \
  ipvlan-l2

# Create IPvlan L3 network
docker network create -d ipvlan \
  --subnet=192.168.100.0/24 \
  -o parent=eth0 \
  -o ipvlan_mode=l3 \
  ipvlan-l3

# Run container with ipvlan
docker run -d --network=ipvlan-l2 \
  --ip=192.168.1.100 \
  --name=container2 \
  nginx
```

---

## Macvlan vs IPvlan Comparison

| Feature | Macvlan | IPvlan |
|---------|---------|--------|
| MAC Address | Unique per interface | Shared with parent |
| Switch MAC Table | Grows with interfaces | No growth |
| Broadcast Support | Yes (L2 modes) | L2: Yes, L3: No |
| Modes | Private, VEPA, Bridge, Passthru | L2, L3, L3S |
| Use Case | Traditional networks | Container-dense environments |
| Performance | Slightly higher overhead | Lower overhead |

---

## Use Cases

**When to Use Macvlan:**
- Need unique MAC addresses
- Legacy systems expecting different MACs
- DHCP reservations based on MAC
- Small number of interfaces

**When to Use IPvlan:**
- High density container environments
- Limited switch MAC table
- Layer 3 routing scenarios
- Modern cloud-native applications
- Want to avoid MAC address management

---

## Limitations and Considerations

**Macvlan Limitations:**
- Parent interface promiscuous mode required
- Cannot communicate with host without workaround
- MAC table size limits on switches
- Some cloud providers block multiple MACs

**IPvlan Limitations:**
- L3 mode: No broadcast/multicast
- Cannot communicate with host in L3 mode
- Requires modern kernel (3.19+)
- Some features require newer kernels

**Workaround for Host Communication:**
```bash
# Create additional macvlan/ipvlan for host
ip link add host-macvlan link eth0 type macvlan mode bridge
ip addr add 192.168.1.254/24 dev host-macvlan
ip link set host-macvlan up
```
