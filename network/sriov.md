# SR-IOV for Virtualization

Single Root I/O Virtualization for high-performance networking.

---

## SR-IOV Overview

**Description:** Hardware-based I/O virtualization

**Documentation Links:**
- [PCI-SIG SR-IOV Specification](https://pcisig.com/specifications/iov/)
- [Linux SR-IOV Documentation](https://www.kernel.org/doc/html/latest/PCI/pci-iov-howto.html)
- [Red Hat SR-IOV Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/managing-sr-iov-devices_configuring-and-managing-virtualization)

**Topics:** Virtual functions, physical functions, VF passthrough

**Key Concepts:**
- **PF (Physical Function)**: Full PCIe device with SR-IOV capability
- **VF (Virtual Function)**: Lightweight PCIe function for VMs
- **Near-native Performance**: Bypass hypervisor networking stack
- **Hardware Offload**: VLAN, checksum, RSS in hardware

---

## SR-IOV for KVM/libvirt

**Description:** Configuring SR-IOV with KVM

**Documentation Links:**
- [libvirt SR-IOV](https://libvirt.org/formatdomain.html#direct-attachment-to-physical-interface)
- [KVM SR-IOV Setup](https://www.kernel.org/doc/html/latest/networking/device_drivers/ethernet/intel/ixgbe.html#sr-iov)

**Topics:** VF assignment, VF pools, VLAN configuration

**Enable SR-IOV:**
```bash
# Check if device supports SR-IOV
lspci -v | grep -i "Single Root I/O"

# Enable VFs (Intel ixgbe example)
echo 8 > /sys/class/net/eth0/device/sriov_numvfs

# Persistent configuration (RHEL/Fedora)
# /etc/sysconfig/network-scripts/ifcfg-eth0
SRIOV=yes
SRIOV_NUM_VFS=8
```

**libvirt Domain Configuration:**
```xml
<interface type='hostdev'>
  <source>
    <address type='pci' domain='0x0000' bus='0x05' slot='0x10' function='0x0'/>
  </source>
</interface>
```

**Network Pool Configuration:**
```xml
<network>
  <name>sriov-pool</name>
  <forward mode='hostdev' managed='yes'>
    <pf dev='eth0'/>
  </forward>
</network>
```

---

## SR-IOV for OpenStack

**Description:** SR-IOV in cloud environments

**Documentation Links:**
- [OpenStack SR-IOV](https://docs.openstack.org/neutron/latest/admin/config-sriov.html)
- [Nova SR-IOV Configuration](https://docs.openstack.org/nova/latest/admin/pci-passthrough.html)

**Topics:** Neutron SR-IOV, PCI passthrough, flavor configuration

---

## SR-IOV Network Devices

### Intel SR-IOV NICs

**Documentation Links:**
- [Intel 82599 (ixgbe)](https://www.kernel.org/doc/html/latest/networking/device_drivers/ethernet/intel/ixgbe.html)
- [Intel X710/XL710 (i40e)](https://www.kernel.org/doc/html/latest/networking/device_drivers/ethernet/intel/i40e.html)
- [Intel E810 (ice)](https://www.kernel.org/doc/html/latest/networking/device_drivers/ethernet/intel/ice.html)

**Common Intel NICs:**
- Intel 82599 (10GbE)
- Intel X710/XL710 (10/40GbE)
- Intel E810 (25/100GbE)

---

### Mellanox/NVIDIA SR-IOV NICs

**Documentation Links:**
- [Mellanox ConnectX SR-IOV](https://docs.nvidia.com/networking/display/MLNXOFEDv461000/SR-IOV)
- [mlx5 Driver Documentation](https://www.kernel.org/doc/html/latest/networking/device_drivers/ethernet/mellanox/mlx5.html)

**Common Mellanox NICs:**
- ConnectX-4/5/6/7 series

---

## SR-IOV Performance

**Documentation Links:**
- [SR-IOV Performance Tuning](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/index)

**Topics:** CPU pinning, NUMA affinity, interrupt handling

**Optimization Tips:**
- Pin VMs to same NUMA node as NIC
- Use CPU pinning for consistent performance
- Enable hugepages
- Configure proper queue sizes
- Use RSS (Receive Side Scaling)

---

## VFIO and Device Passthrough

**Description:** Framework for SR-IOV device assignment

**Documentation Links:**
- [VFIO Documentation](https://www.kernel.org/doc/html/latest/driver-api/vfio.html)
- [VFIO-PCI](https://docs.kernel.org/driver-api/vfio-pci-device-specific-driver-acceptance.html)

**Topics:** IOMMU, device isolation, VFIO groups

**VFIO Setup:**
```bash
# Enable IOMMU in kernel (GRUB)
intel_iommu=on iommu=pt

# Bind VF to vfio-pci
echo "8086 10ed" > /sys/bus/pci/drivers/vfio-pci/new_id
echo 0000:05:10.0 > /sys/bus/pci/devices/0000:05:10.0/driver/unbind
echo 0000:05:10.0 > /sys/bus/pci/drivers/vfio-pci/bind
```

---

## SR-IOV Limitations

**Known Issues:**
- No live migration support (VM bound to hardware)
- Limited number of VFs per PF
- Requires IOMMU support
- Guest driver required
- Not all NICs support all features in VFs

**Workarounds:**
- Use bonding with regular virtio for migration path
- Network pools for VF allocation
- Suspend-to-disk for VM mobility
