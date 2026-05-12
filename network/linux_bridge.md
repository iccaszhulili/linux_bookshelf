# Linux Bridge

Linux kernel network bridging for virtual networking.

---

## Linux Bridge
**Description:** Linux kernel network bridging

**Documentation Links:**
- [Kernel Documentation](https://www.kernel.org/doc/Documentation/networking/bridge.txt)
- [Wiki](https://wiki.linuxfoundation.org/networking/bridge)

**Topics:** Network bridges, virtual networking

---

## Key Features

- **Layer 2 Bridging**: Connect network segments at the data link layer
- **MAC Learning**: Automatically learns MAC addresses
- **STP Support**: Spanning Tree Protocol for loop prevention
- **VLAN Filtering**: 802.1Q VLAN tag filtering
- **Lightweight**: Minimal overhead, kernel-based

## Use Cases

- VM networking (libvirt default)
- Container networking
- Network isolation
- VLAN trunking
- Simple virtual network setups

## Common Commands

```bash
# Create a bridge
ip link add name br0 type bridge

# Add interface to bridge
ip link set eth0 master br0

# Bring up bridge
ip link set br0 up

# Show bridge details
bridge link show
```

## Integration

- libvirt (default networking)
- KVM/QEMU
- LXC containers
- systemd-networkd
- NetworkManager
