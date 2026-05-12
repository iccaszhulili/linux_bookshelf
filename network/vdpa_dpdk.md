# vDPA and DPDK for Virtualization

virtio Data Path Acceleration (vDPA) with DPDK for high-performance virtualized networking.

---

## vDPA Overview

**Description:** Hardware-accelerated virtio devices with kernel framework

**Documentation Links:**
- [Linux vDPA Documentation](https://www.kernel.org/doc/html/latest/networking/vdpa.html)
- [DPDK vDPA Guide](https://doc.dpdk.org/guides/vdpadevs/index.html)
- [virtio Specification](https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.html)

**Topics:** virtio acceleration, hardware offload, vhost-vdpa

**Key Concepts:**
- **vDPA Device**: Hardware device implementing virtio data plane
- **vhost-vdpa**: Kernel driver for vDPA device control
- **Live Migration**: Supports VM migration (unlike SR-IOV)
- **virtio Compatibility**: Standard virtio interface to guest
- **Hardware Acceleration**: Data plane in hardware, control plane in software

**vDPA vs Other Technologies:**
| Feature | vDPA | SR-IOV | virtio-net | vhost-user DPDK |
|---------|------|--------|------------|-----------------|
| Performance | High | Highest | Medium | High |
| Live Migration | Yes | No | Yes | Yes |
| Guest Driver | virtio | VF driver | virtio | virtio |
| Hardware Offload | Yes | Yes | No | Partial |
| Flexibility | Medium | Low | High | High |

---

## DPDK and vDPA Architecture

**Description:** How DPDK integrates with vDPA

**Documentation Links:**
- [DPDK vDPA Architecture](https://doc.dpdk.org/guides/prog_guide/vdpa.html)
- [DPDK vhost Library](https://doc.dpdk.org/guides/prog_guide/vhost_lib.html)

**Topics:** vDPA drivers, PMDs, vhost-vdpa integration

**Architecture Components:**
```
┌──────────────────────────────────────┐
│          Guest VM (virtio)           │
└──────────────┬───────────────────────┘
               │ virtio protocol
┌──────────────┴───────────────────────┐
│         vhost-vdpa (kernel)          │
│     Control Path & Device Mgmt       │
└──────────────┬───────────────────────┘
               │
┌──────────────┴───────────────────────┐
│      DPDK vDPA Driver (optional)     │
│         or Vendor Driver             │
└──────────────┬───────────────────────┘
               │
┌──────────────┴───────────────────────┐
│      Hardware vDPA Device            │
│   (NIC with virtio acceleration)     │
└──────────────────────────────────────┘
```

**Data Path Options:**
1. **Kernel vhost-vdpa**: Direct kernel to hardware
2. **DPDK vDPA**: DPDK application manages vDPA device
3. **Hardware Direct**: vDPA device handles virtqueue directly

---

## vDPA Device Drivers

### NVIDIA/Mellanox ConnectX vDPA

**Description:** vDPA support on NVIDIA ConnectX NICs

**Documentation Links:**
- [NVIDIA vDPA Driver](https://doc.dpdk.org/guides/vdpadevs/mlx5.html)
- [NVIDIA SNAP](https://docs.nvidia.com/networking/display/snapv111)
- [Mellanox OFED vDPA](https://docs.nvidia.com/networking/display/MLNXOFEDv24010331/vDPA)

**Supported Hardware:**
- ConnectX-6 Dx and later
- BlueField DPU series

**Topics:** mlx5_vdpa driver, SNAP framework, live migration

**Enable vDPA on ConnectX:**
```bash
# Load mlx5_vdpa kernel module
modprobe mlx5_core
modprobe mlx5_vdpa

# Check PCI device
lspci -nn | grep Mellanox

# Create vDPA device
vdpa dev add name vdpa0 mgmtdev pci/0000:03:00.2

# List vDPA devices
vdpa dev show

# Get device details
vdpa dev config show vdpa0
```

---

### Intel IFC/IFCVF vDPA

**Description:** Intel FPGA-based vDPA device

**Documentation Links:**
- [DPDK IFCVF vDPA Driver](https://doc.dpdk.org/guides/vdpadevs/ifcvf.html)
- [Intel IFC Documentation](https://www.intel.com/content/www/us/en/products/details/fpga.html)

**Topics:** IFCVF driver, C4xxx acceleration

**Supported Hardware:**
- Intel FPGA IPU (Infrastructure Processing Unit)
- Intel C4xxx Acceleration Cards

---

### Virtio vDPA (vdpa_sim)

**Description:** Software vDPA device for testing

**Documentation Links:**
- [vdpa_sim Documentation](https://www.kernel.org/doc/html/latest/networking/vdpa.html#vdpa-simulator)

**Topics:** Testing, development, simulation

**Enable vdpa_sim:**
```bash
# Load simulator module
modprobe vdpa_sim_net

# Create simulated vDPA device
vdpa dev add name vdpa_sim0 mgmtdev vdpasim_net

# Verify
vdpa dev show vdpa_sim0
```

---

## DPDK vDPA Application

**Description:** Building and running DPDK vDPA applications

**Documentation Links:**
- [DPDK vdpa Sample App](https://doc.dpdk.org/guides/sample_app_ug/vdpa.html)
- [DPDK API Documentation](https://doc.dpdk.org/api/)

**Topics:** vDPA PMD, device management, forwarding

**Build DPDK with vDPA:**
```bash
# Install dependencies
dnf install numactl-devel libbpf-devel libpcap-devel

# Build DPDK
git clone https://github.com/DPDK/dpdk.git
cd dpdk
meson build
ninja -C build
ninja -C build install

# Build vDPA sample app
meson configure build -Dexamples=vdpa
ninja -C build
```

**Run vDPA Sample Application:**
```bash
# Setup hugepages
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Run vDPA app
./build/examples/dpdk-vdpa -l 0-1 -n 4 \
    --vdev=vhost-vdpa0,iface=/dev/vhost-vdpa-0 \
    -- --interactive
```

---

## vDPA with QEMU/KVM

**Description:** Configuring vDPA devices for virtual machines

**Documentation Links:**
- [QEMU vhost-vdpa](https://www.qemu.org/docs/master/system/devices/vhost-vdpa.html)
- [libvirt vDPA Support](https://libvirt.org/formatdomain.html#vdpa-devices)

**Topics:** QEMU configuration, libvirt XML, device assignment

**QEMU Command Line:**
```bash
# Create vDPA device first
vdpa dev add name vdpa0 mgmtdev pci/0000:03:00.2

# Launch QEMU with vhost-vdpa
qemu-system-x86_64 \
    -enable-kvm \
    -cpu host \
    -m 4G \
    -smp 4 \
    -chardev socket,id=char0,path=/dev/vhost-vdpa-0 \
    -netdev type=vhost-vdpa,chardev=char0,id=net0 \
    -device virtio-net-pci,netdev=net0,mac=52:54:00:12:34:56 \
    -drive file=/path/to/disk.qcow2
```

**libvirt Domain XML:**
```xml
<domain type='kvm'>
  <name>vdpa-guest</name>
  <memory unit='GiB'>4</memory>
  <vcpu placement='static'>4</vcpu>
  
  <devices>
    <!-- vDPA Network Interface -->
    <interface type='vdpa'>
      <source dev='/dev/vhost-vdpa-0'/>
      <model type='virtio'/>
      <driver iommu='on' ats='on'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
  </devices>
  
  <cpu mode='host-passthrough'>
    <numa>
      <cell id='0' cpus='0-3' memory='4' unit='GiB'/>
    </numa>
  </cpu>
</domain>
```

**Create VM with virsh:**
```bash
# Start VM with vDPA device
virsh define vdpa-guest.xml
virsh start vdpa-guest

# Verify interface
virsh domiflist vdpa-guest
```

---

## vDPA Management

**Description:** Managing vDPA devices with standard tools

**Documentation Links:**
- [vdpa Tool Documentation](https://man7.org/linux/man-pages/man8/vdpa.8.html)
- [iproute2 vdpa Commands](https://git.kernel.org/pub/scm/network/iproute2/iproute2.git/tree/man/man8/vdpa.8)

**Topics:** Device creation, monitoring, troubleshooting

**vDPA Device Management:**
```bash
# List management devices
vdpa mgmtdev show

# Create vDPA device with MAC
vdpa dev add name vdpa1 mgmtdev pci/0000:03:00.3 \
    mac 52:54:00:12:34:57

# Configure max VQ pairs
vdpa dev add name vdpa2 mgmtdev pci/0000:03:00.4 \
    max_vqp 4

# Show device configuration
vdpa dev config show vdpa1

# Show device statistics
vdpa dev vstats show vdpa1

# Delete vDPA device
vdpa dev del vdpa1
```

**Device Information:**
```bash
# Get detailed device info
vdpa dev show -jp  # JSON output

# Monitor device events
vdpa mon dev

# Check vendor-specific features
cat /sys/bus/vdpa/devices/vdpa0/features
```

---

## vDPA Live Migration

**Description:** Migrating VMs using vDPA devices

**Documentation Links:**
- [QEMU Live Migration](https://www.qemu.org/docs/master/devel/migration.html)
- [vDPA Live Migration Support](https://lore.kernel.org/all/20200608040322.23220-1-jasowang@redhat.com/)

**Topics:** State tracking, dirty page tracking, migration protocol

**Key Features:**
- **Device State Tracking**: vDPA tracks virtqueue state
- **Dirty Page Logging**: Hardware-assisted dirty tracking
- **Seamless Migration**: VM unaware of hardware change
- **Post-copy Support**: Available on some devices

**Migration Prerequisites:**
```bash
# Ensure vDPA device supports migration
vdpa dev config show vdpa0 | grep -i migrate

# Check kernel support (5.13+)
uname -r

# Verify QEMU version (6.0+)
qemu-system-x86_64 --version
```

**Perform Migration:**
```bash
# On source host
virsh migrate --live vdpa-guest \
    qemu+ssh://desthost/system \
    --verbose --persistent

# Monitor migration
virsh domjobinfo vdpa-guest --completed
```

---

## Performance Tuning

**Description:** Optimizing vDPA performance

**Documentation Links:**
- [DPDK Performance Optimization](https://doc.dpdk.org/guides/linux_gsg/nic_perf_intel_platform.html)
- [Red Hat Performance Tuning](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/index)

**Topics:** NUMA, CPU pinning, queue configuration, hugepages

**Optimization Checklist:**
```bash
# 1. Enable IOMMU
# Add to kernel cmdline: intel_iommu=on iommu=pt

# 2. Configure hugepages
echo 2048 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# 3. CPU isolation (isolate CPUs 2-7)
# Kernel cmdline: isolcpus=2-7 nohz_full=2-7 rcu_nocbs=2-7

# 4. Disable power management
cpupower frequency-set -g performance

# 5. Tune IRQ affinity
echo 2 > /proc/irq/<irq_num>/smp_affinity_list
```

**NUMA Awareness:**
```xml
<!-- Pin VM to same NUMA node as NIC -->
<numatune>
  <memory mode='strict' nodeset='0'/>
</numatune>

<cputune>
  <vcpupin vcpu='0' cpuset='2'/>
  <vcpupin vcpu='1' cpuset='3'/>
  <vcpupin vcpu='2' cpuset='4'/>
  <vcpupin vcpu='3' cpuset='5'/>
  <emulatorpin cpuset='0-1'/>
</cputune>
```

**Queue Configuration:**
```bash
# Set number of queue pairs for vDPA device
vdpa dev add name vdpa0 mgmtdev pci/0000:03:00.2 max_vqp 8

# Match VM vCPU count to queue pairs
# In guest: ethtool -L eth0 combined 8
```

---

## vDPA with OVS-DPDK

**Description:** Integrating vDPA with Open vSwitch DPDK

**Documentation Links:**
- [OVS-DPDK Documentation](http://docs.openvswitch.org/en/latest/topics/dpdk/)
- [OVS vhost-vdpa Support](http://docs.openvswitch.org/en/latest/topics/dpdk/vhost-user.html)

**Topics:** OVS configuration, vDPA ports, bridging

**Setup OVS-DPDK with vDPA:**
```bash
# Install OVS with DPDK
dnf install openvswitch dpdk

# Configure OVS for DPDK
ovs-vsctl --no-wait set Open_vSwitch . other_config:dpdk-init=true
ovs-vsctl --no-wait set Open_vSwitch . other_config:dpdk-socket-mem="2048,2048"

# Restart OVS
systemctl restart openvswitch

# Create bridge
ovs-vsctl add-br br0 -- set bridge br0 datapath_type=netdev

# Add vDPA port to bridge
ovs-vsctl add-port br0 vdpa0 -- \
    set Interface vdpa0 type=dpdk \
    options:dpdk-devargs=/dev/vhost-vdpa-0
```

---

## Troubleshooting vDPA

**Description:** Common issues and solutions

**Topics:** Device detection, performance issues, migration failures

**Check vDPA Status:**
```bash
# Verify kernel module loaded
lsmod | grep vdpa

# Check for vDPA devices
vdpa dev show

# Verify management device
vdpa mgmtdev show

# Check dmesg for errors
dmesg | grep -i vdpa

# Verify vhost-vdpa char device
ls -l /dev/vhost-vdpa-*
```

**Common Issues:**

**1. Device Not Created:**
```bash
# Check if hardware supports vDPA
lspci -vv | grep -i "virtio"

# Verify driver loaded
lspci -k -s 03:00.2

# Check management device available
vdpa mgmtdev show
```

**2. Poor Performance:**
```bash
# Check NUMA affinity
numactl --hardware
lspci -v | grep "NUMA node"

# Verify hugepages configured
cat /proc/meminfo | grep Huge

# Check CPU frequency governor
cpupower frequency-info
```

**3. Migration Failures:**
```bash
# Verify migration capability
vdpa dev config show vdpa0 | grep features

# Check QEMU logs
journalctl -u libvirtd -f

# Enable debug logging
export LIBVIRT_DEBUG=1
```

---

## Comparison: vDPA vs vhost-user DPDK

**vDPA Advantages:**
- Standard kernel interface
- Vendor driver in kernel
- Easier management (vdpa tool)
- Less CPU overhead (hardware offload)
- Better live migration support

**vhost-user DPDK Advantages:**
- More flexible (full DPDK programmability)
- Better for custom packet processing
- Mature ecosystem
- More deployment examples

**Use Cases:**
- **Choose vDPA**: Standard virtualization, live migration required, minimal host CPU usage
- **Choose vhost-user DPDK**: Custom packet processing, NFV, advanced filtering

---

## References and Resources

**Specifications:**
- [virtio 1.1 Specification](https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.html)
- [vDPA Kernel Documentation](https://www.kernel.org/doc/html/latest/networking/vdpa.html)

**Vendor Documentation:**
- [NVIDIA vDPA Guide](https://docs.nvidia.com/networking/display/MLNXOFEDv24010331/vDPA)
- [Intel vDPA Resources](https://www.intel.com/content/www/us/en/developer/topic-technology/open/dpdk/overview.html)

**Community Resources:**
- [DPDK Mailing Lists](https://mails.dpdk.org/archives/)
- [virtio-dev Mailing List](https://lists.oasis-open.org/archives/virtio-dev/)
- [Linux Virtualization Mailing List](https://lists.linuxfoundation.org/mailman/listinfo/virtualization)

**Conference Talks:**
- [KVM Forum vDPA Presentations](https://kvmforum.org/)
- [DPDK Summit Videos](https://www.dpdk.org/events/)
