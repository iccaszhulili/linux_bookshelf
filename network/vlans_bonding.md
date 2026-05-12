# VLANs and Network Bonding

Network segmentation and redundancy for virtualization.

---

## VLANs (Virtual LANs)

**Description:** Network segmentation using 802.1Q tags

**Documentation Links:**
- [VLAN Configuration Guide](https://www.kernel.org/doc/html/latest/networking/vlan.html)
- [Red Hat VLAN Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/configuring-vlan-tagging_configuring-and-managing-networking)
- [802.1Q Standard](https://www.ieee802.org/1/pages/802.1Q.html)

**Topics:** VLAN tagging, trunk ports, VLAN isolation

**VLAN Configuration:**
```bash
# Create VLAN interface
ip link add link eth0 name eth0.100 type vlan id 100
ip addr add 192.168.100.1/24 dev eth0.100
ip link set eth0.100 up

# Using nmcli
nmcli connection add type vlan con-name vlan100 ifname eth0.100 dev eth0 id 100
nmcli connection modify vlan100 ipv4.addresses 192.168.100.1/24
nmcli connection modify vlan100 ipv4.method manual
nmcli connection up vlan100
```

---

## VLANs with libvirt

**Description:** VLAN configuration for VM networking

**Documentation Links:**
- [libvirt VLAN Support](https://libvirt.org/formatnetwork.html#vlan-tag)
- [VLAN-aware Bridge](https://libvirt.org/formatdomain.html#overriding-the-target-element)

**VM Network with VLAN:**
```xml
<interface type='bridge'>
  <source bridge='br0'/>
  <vlan>
    <tag id='100'/>
  </vlan>
</interface>
```

**Bridge Network with Native VLAN:**
```xml
<network>
  <name>vlan-network</name>
  <forward mode='bridge'/>
  <bridge name='br0'/>
  <vlan trunk='yes'>
    <tag id='100' nativeMode='untagged'/>
    <tag id='200'/>
    <tag id='300'/>
  </vlan>
</network>
```

---

## Open vSwitch VLANs

**Description:** VLAN support in OVS

**Documentation Links:**
- [OVS VLAN Configuration](https://docs.openvswitch.org/en/latest/faq/configuration/)

**OVS VLAN Commands:**
```bash
# Create OVS bridge
ovs-vsctl add-br ovs-br0

# Add port with VLAN tag
ovs-vsctl add-port ovs-br0 vnet0 tag=100

# Add trunk port
ovs-vsctl add-port ovs-br0 eth0 -- set port eth0 trunks=100,200,300

# Set native VLAN
ovs-vsctl set port eth0 vlan_mode=native-untagged tag=100
```

---

## Network Bonding (NIC Teaming)

**Description:** Link aggregation for redundancy and bandwidth

**Documentation Links:**
- [Linux Bonding Documentation](https://www.kernel.org/doc/html/latest/networking/bonding.html)
- [Red Hat Bonding Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/configuring-network-bonding_configuring-and-managing-networking)

**Topics:** Active-backup, LACP, load balancing, failover

**Bonding Modes:**
- **Mode 0 (balance-rr)**: Round-robin load balancing
- **Mode 1 (active-backup)**: Active-backup failover
- **Mode 2 (balance-xor)**: XOR load balancing
- **Mode 3 (broadcast)**: Broadcast on all interfaces
- **Mode 4 (802.3ad/LACP)**: Link aggregation (requires switch support)
- **Mode 5 (balance-tlb)**: Adaptive transmit load balancing
- **Mode 6 (balance-alb)**: Adaptive load balancing

---

## Bonding Configuration

**Using ip/nmcli:**
```bash
# Create bond interface
nmcli connection add type bond con-name bond0 ifname bond0 mode active-backup
nmcli connection add type ethernet slave-type bond con-name bond0-slave1 ifname eth0 master bond0
nmcli connection add type ethernet slave-type bond con-name bond0-slave2 ifname eth1 master bond0
nmcli connection modify bond0 ipv4.addresses 192.168.1.100/24
nmcli connection modify bond0 ipv4.gateway 192.168.1.1
nmcli connection modify bond0 ipv4.method manual
nmcli connection up bond0
```

**LACP Bonding (Mode 4):**
```bash
# Create LACP bond
nmcli connection add type bond con-name bond0 ifname bond0 mode 802.3ad
nmcli connection modify bond0 bond.options "miimon=100,lacp_rate=fast,xmit_hash_policy=layer3+4"
nmcli connection add type ethernet slave-type bond con-name bond0-slave1 ifname eth0 master bond0
nmcli connection add type ethernet slave-type bond con-name bond0-slave2 ifname eth1 master bond0
```

---

## Bonding with VLANs

**Combined Configuration:**
```bash
# Create bond
nmcli connection add type bond con-name bond0 ifname bond0 mode 802.3ad

# Add slaves
nmcli connection add type ethernet slave-type bond con-name bond0-eth0 ifname eth0 master bond0
nmcli connection add type ethernet slave-type bond con-name bond0-eth1 ifname eth1 master bond0

# Create VLAN on bond
nmcli connection add type vlan con-name vlan100 ifname bond0.100 dev bond0 id 100
nmcli connection modify vlan100 ipv4.addresses 192.168.100.1/24
nmcli connection modify vlan100 ipv4.method manual
nmcli connection up vlan100
```

---

## libvirt Bridge on Bond+VLAN

**Network Stack:**
```
VM -> vnet0 -> bridge -> bond0.100 -> bond0 -> eth0/eth1
```

**Configuration:**
```bash
# Create bond
nmcli connection add type bond con-name bond0 ifname bond0 mode active-backup
nmcli connection add type ethernet slave-type bond con-name bond0-eth0 ifname eth0 master bond0
nmcli connection add type ethernet slave-type bond con-name bond0-eth1 ifname eth1 master bond0

# Create VLAN on bond
nmcli connection add type vlan con-name vlan100 ifname bond0.100 dev bond0 id 100

# Create bridge on VLAN
nmcli connection add type bridge con-name br-vlan100 ifname br-vlan100
nmcli connection add type bridge-slave con-name br-slave-vlan100 ifname bond0.100 master br-vlan100
nmcli connection modify br-vlan100 ipv4.method disabled ipv6.method ignore

# VM uses br-vlan100
```

---

## Monitoring and Troubleshooting

**Bond Status:**
```bash
# Check bond status
cat /proc/net/bonding/bond0

# Monitor with nmcli
nmcli device show bond0

# Check LACP status
cat /proc/net/bonding/bond0 | grep -A 5 "Slave Interface"
```

**VLAN Status:**
```bash
# List VLANs
cat /proc/net/vlan/config

# Show VLAN details
ip -d link show eth0.100
```
