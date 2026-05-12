# libvirt Advanced Topics

Advanced libvirt configuration: device passthrough, NUMA tuning, hugepages, memory backing, QEMU driver internals, and specialized features.

**Documentation Links:**
- [PCI Passthrough](https://libvirt.org/formatdomain.html#host-device-assignment)
- [NUMA Tuning](https://libvirt.org/formatdomain.html#cpu-numa-topology)
- [Memory Backing](https://libvirt.org/kbase/memorydevices.html)
- [Nodedev](https://libvirt.org/formatnode.html)
- [QEMU Driver](https://libvirt.org/drvqemu.html)

---

## PCI Passthrough (VFIO)

Pass physical PCI devices directly to VMs for near-native performance. Used for GPUs, network cards, NVMe drives, and other hardware.

### Prerequisites

```bash
# 1. Enable IOMMU in kernel cmdline
# Intel:
GRUB_CMDLINE_LINUX="intel_iommu=on iommu=pt"
# AMD:
GRUB_CMDLINE_LINUX="amd_iommu=on iommu=pt"

# Update GRUB and reboot
grub2-mkconfig -o /boot/grub2/grub.cfg

# 2. Verify IOMMU is active
dmesg | grep -i iommu
# Look for: "IOMMU enabled"

# 3. Load VFIO modules
modprobe vfio-pci
echo "vfio-pci" > /etc/modules-load.d/vfio.conf

# 4. Find IOMMU groups
find /sys/kernel/iommu_groups/ -type l | sort -V
# All devices in the same IOMMU group must be passed through together
# (or use ACS override patch for poor IOMMU grouping)

# 5. Identify device
lspci -nn | grep -i nvidia
# 01:00.0 VGA compatible controller [0300]: NVIDIA Corporation ... [10de:2684]
# 01:00.1 Audio device [0403]: NVIDIA Corporation ... [10de:22ba]

# 6. Check IOMMU group for the device
ls /sys/bus/pci/devices/0000:01:00.0/iommu_group/devices/
```

### Static VFIO Binding (at boot)

```bash
# /etc/modprobe.d/vfio.conf
options vfio-pci ids=10de:2684,10de:22ba

# Ensure vfio-pci loads before vendor driver
# /etc/dracut.conf.d/vfio.conf (Fedora/RHEL)
add_drivers+=" vfio vfio_iommu_type1 vfio_pci "
force_drivers+=" vfio_pci "
dracut -f

# /etc/modules (Debian/Ubuntu — add these)
vfio
vfio_iommu_type1
vfio_pci
```

### Dynamic VFIO Binding (via virsh/hooks)

```bash
# Detach from host driver
virsh nodedev-detach pci_0000_01_00_0
virsh nodedev-detach pci_0000_01_00_1

# Reattach to host
virsh nodedev-reattach pci_0000_01_00_0
```

### Domain XML for GPU Passthrough

```xml
<domain type='kvm'>
  <name>gpu-vm</name>
  <memory unit='GiB'>16</memory>
  <vcpu>8</vcpu>

  <os firmware='efi'>
    <type arch='x86_64' machine='q35'>hvm</type>
  </os>

  <features>
    <acpi/><apic/>
    <kvm><hidden state='on'/></kvm>           <!-- hide KVM from guest -->
    <hyperv mode='custom'>
      <vendor_id state='on' value='1234567890ab'/>  <!-- fake vendor ID -->
    </hyperv>
    <ioapic driver='kvm'/>
  </features>

  <cpu mode='host-passthrough'>
    <topology sockets='1' cores='4' threads='2'/>
    <feature policy='disable' name='hypervisor'/>   <!-- hide hypervisor CPUID -->
  </cpu>

  <devices>
    <!-- GPU -->
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <source>
        <address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
      </source>
      <rom bar='on'/>
      <address type='pci' domain='0x0000' bus='0x06' slot='0x00' function='0x0'
               multifunction='on'/>
    </hostdev>
    <!-- GPU Audio -->
    <hostdev mode='subsystem' type='pci' managed='yes'>
      <source>
        <address domain='0x0000' bus='0x01' slot='0x00' function='0x1'/>
      </source>
      <address type='pci' domain='0x0000' bus='0x06' slot='0x00' function='0x1'/>
    </hostdev>

    <!-- Remove emulated VGA when using GPU passthrough -->
    <video><model type='none'/></video>
  </devices>
</domain>
```

### Mediated Devices (vGPU)

For NVIDIA vGPU, Intel GVT-g — share a single GPU across multiple VMs.

```bash
# List supported mdev types
ls /sys/bus/pci/devices/0000:01:00.0/mdev_supported_types/

# Check available instances
cat /sys/bus/pci/devices/0000:01:00.0/mdev_supported_types/nvidia-256/available_instances

# Create mdev via virsh
virsh nodedev-define mdev.xml
virsh nodedev-start <mdev-uuid>

# Or create directly
echo "<uuid>" > /sys/bus/pci/devices/0000:01:00.0/mdev_supported_types/nvidia-256/create
```

```xml
<!-- mdev device XML -->
<device>
  <name>mdev_0000_01_00_0_<uuid></name>
  <parent>pci_0000_01_00_0</parent>
  <capability type='mdev'>
    <type id='nvidia-256'/>
    <uuid>a1b2c3d4-...</uuid>
  </capability>
</device>

<!-- Domain XML -->
<hostdev mode='subsystem' type='mdev' managed='no' model='vfio-pci'
         display='on'>
  <source>
    <address uuid='a1b2c3d4-...'/>
  </source>
</hostdev>
```

---

## USB Passthrough

```bash
# List USB devices
virsh nodedev-list --cap usb_device
lsusb

# Get device details
virsh nodedev-dumpxml usb_1_5
```

```xml
<!-- By vendor/product ID (survives reconnection) -->
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x1234'/>
    <product id='0x5678'/>
  </source>
</hostdev>

<!-- By bus/device (specific port) -->
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <address bus='1' device='5'/>
  </source>
</hostdev>

<!-- USB redirect over SPICE (client USB to VM) -->
<redirdev bus='usb' type='spicevmc'/>
<redirdev bus='usb' type='spicevmc'/>
<!-- USB filter to restrict which devices can be redirected -->
<redirfilter>
  <usbdev class='0x08' vendor='0x1234' product='0x5678' allow='yes'/>
  <usbdev allow='no'/>  <!-- deny everything else -->
</redirfilter>
```

**Hotplug USB devices:**
```bash
virsh attach-device vm1 /dev/stdin --live <<EOF
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x1234'/>
    <product id='0x5678'/>
  </source>
</hostdev>
EOF

virsh detach-device vm1 usb-device.xml --live
```

---

## NUMA Tuning

### Host NUMA Topology

```bash
# View NUMA topology
numactl --hardware
lstopo                           # graphical topology (hwloc)
virsh capabilities | grep -A20 topology

# NUMA stats
numastat
numastat -c qemu-system-x86     # per-QEMU-process
```

### Guest NUMA Configuration

```xml
<!-- Pin VM to specific NUMA node -->
<numatune>
  <memory mode='strict' nodeset='0'/>       <!-- allocate from node 0 only -->
  <!-- modes: strict, preferred, interleave -->
</numatune>

<!-- Map guest NUMA nodes to host NUMA nodes -->
<numatune>
  <memory mode='strict' nodeset='0-1'/>
  <memnode cellid='0' mode='strict' nodeset='0'/>
  <memnode cellid='1' mode='strict' nodeset='1'/>
</numatune>

<!-- Guest NUMA topology -->
<cpu>
  <topology sockets='2' cores='4' threads='1'/>
  <numa>
    <cell id='0' cpus='0-3' memory='4' unit='GiB' memAccess='shared'/>
    <cell id='1' cpus='4-7' memory='4' unit='GiB' memAccess='shared'/>
    <!-- Optional: inter-cell distances -->
    <interconnects>
      <latency initiator='0' target='0' type='access' value='10'/>
      <latency initiator='0' target='1' type='access' value='20'/>
      <latency initiator='1' target='0' type='access' value='20'/>
      <latency initiator='1' target='1' type='access' value='10'/>
    </interconnects>
  </numa>
</cpu>
```

### CPU Pinning with NUMA Awareness

```xml
<!-- Pin vCPUs to same NUMA node as their memory -->
<cputune>
  <!-- Node 0 CPUs: 0-3 on host -->
  <vcpupin vcpu='0' cpuset='0'/>
  <vcpupin vcpu='1' cpuset='1'/>
  <vcpupin vcpu='2' cpuset='2'/>
  <vcpupin vcpu='3' cpuset='3'/>
  <!-- Node 1 CPUs: 4-7 on host -->
  <vcpupin vcpu='4' cpuset='4'/>
  <vcpupin vcpu='5' cpuset='5'/>
  <vcpupin vcpu='6' cpuset='6'/>
  <vcpupin vcpu='7' cpuset='7'/>
  <!-- Pin emulator and I/O threads to spare cores -->
  <emulatorpin cpuset='8,9'/>
  <iothreadpin iothread='1' cpuset='8'/>
  <iothreadpin iothread='2' cpuset='9'/>
</cputune>
```

---

## Hugepages

Hugepages improve TLB efficiency for memory-intensive workloads. Essential for high-performance VMs and DPDK/vDPA.

### Host Hugepage Setup

```bash
# Allocate 2 MiB hugepages (persistent)
echo 'vm.nr_hugepages=2048' >> /etc/sysctl.d/hugepages.conf
sysctl -p /etc/sysctl.d/hugepages.conf

# Allocate 1 GiB hugepages (requires kernel cmdline)
# Add to GRUB: hugepagesz=1G hugepages=16 default_hugepagesz=2M
GRUB_CMDLINE_LINUX="hugepagesz=1G hugepages=16"

# Per-NUMA-node allocation
echo 1024 > /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 1024 > /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages

# Check allocation
cat /proc/meminfo | grep -i huge
hugeadm --pool-list

# Mount hugetlbfs (usually auto-mounted)
mount -t hugetlbfs hugetlbfs /dev/hugepages
```

### Domain XML with Hugepages

```xml
<!-- Uniform hugepage size -->
<memoryBacking>
  <hugepages>
    <page size='2048' unit='KiB'/>
  </hugepages>
  <locked/>                               <!-- prevent swapping -->
</memoryBacking>

<!-- 1 GiB hugepages -->
<memoryBacking>
  <hugepages>
    <page size='1' unit='GiB'/>
  </hugepages>
  <locked/>
</memoryBacking>

<!-- Per-NUMA-node hugepage sizes -->
<memoryBacking>
  <hugepages>
    <page size='1' unit='GiB' nodeset='0'/>       <!-- 1G pages for node 0 -->
    <page size='2' unit='MiB' nodeset='1'/>       <!-- 2M pages for node 1 -->
  </hugepages>
  <locked/>
</memoryBacking>
```

---

## Memory Backing

### Shared Memory (for virtiofs, vhost-user)

```xml
<memoryBacking>
  <source type='memfd'/>               <!-- memory-backed file descriptor -->
  <access mode='shared'/>              <!-- required for virtiofs -->
</memoryBacking>

<!-- Or file-backed memory -->
<memoryBacking>
  <source type='file'/>
  <access mode='shared'/>
</memoryBacking>
```

### Memory Hotplug

```xml
<!-- Reserve slots for future DIMMs -->
<maxMemory slots='16' unit='GiB'>64</maxMemory>
<memory unit='GiB'>8</memory>
<currentMemory unit='GiB'>8</currentMemory>

<!-- DIMM devices (can be hotplugged) -->
<devices>
  <memory model='dimm'>
    <target>
      <size unit='GiB'>2</size>
      <node>0</node>                    <!-- attach to NUMA node -->
    </target>
    <address type='dimm' slot='0'/>
  </memory>
</devices>
```

```bash
# Hotplug a DIMM
virsh attach-device vm1 /dev/stdin --live <<EOF
<memory model='dimm'>
  <target>
    <size unit='GiB'>2</size>
    <node>0</node>
  </target>
</memory>
EOF

# Hotunplug (guest kernel must support memory offlining)
virsh detach-device vm1 dimm-device.xml --live
```

### virtio-mem (Flexible Memory)

More granular than DIMM — can add/remove memory in arbitrary chunks.

```xml
<memory model='virtio-mem'>
  <target>
    <size unit='GiB'>8</size>          <!-- maximum plugged size -->
    <node>0</node>
    <block unit='MiB'>2</block>        <!-- granularity -->
    <requested unit='GiB'>4</requested> <!-- currently plugged -->
  </target>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x0'/>
</memory>
```

```bash
# Adjust plugged memory dynamically
virsh update-memory-device vm1 --alias virtio-mem0 --requested-size 6GiB --live
```

---

## I/O Threads

Dedicated threads for virtio-blk and virtio-scsi I/O, avoiding the main QEMU thread bottleneck.

```xml
<!-- Define I/O threads -->
<iothreads>4</iothreads>

<!-- Assign disks to I/O threads -->
<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2' cache='none' io='native' iothread='1'/>
  <source file='/var/lib/libvirt/images/vm1.qcow2'/>
  <target dev='vda' bus='virtio'/>
</disk>

<!-- Or with virtio-scsi controller -->
<controller type='scsi' index='0' model='virtio-scsi'>
  <driver iothread='2' queues='4'/>
</controller>

<!-- Pin I/O threads to specific CPUs -->
<cputune>
  <iothreadpin iothread='1' cpuset='8'/>
  <iothreadpin iothread='2' cpuset='9'/>
  <iothreadpin iothread='3' cpuset='10'/>
  <iothreadpin iothread='4' cpuset='11'/>
</cputune>
```

---

## virt-install Reference

`virt-install` is the standard CLI for creating new VMs. It generates domain XML and handles installation.

```bash
# Basic VM from ISO
virt-install \
  --name vm1 \
  --memory 4096 \
  --vcpus 4 \
  --disk size=20,format=qcow2,bus=virtio \
  --cdrom /var/lib/libvirt/boot/ubuntu-22.04.iso \
  --os-variant ubuntu22.04 \
  --network network=default,model=virtio \
  --graphics vnc,listen=0.0.0.0 \
  --boot uefi

# From cloud image (no interactive install)
virt-install \
  --name cloud-vm \
  --memory 2048 \
  --vcpus 2 \
  --import \
  --disk /var/lib/libvirt/images/ubuntu-cloud.qcow2,bus=virtio \
  --disk /var/lib/libvirt/images/cloud-init.iso,device=cdrom \
  --os-variant ubuntu22.04 \
  --network network=default,model=virtio \
  --graphics none \
  --noautoconsole

# PXE boot
virt-install \
  --name pxe-vm \
  --memory 4096 \
  --vcpus 2 \
  --disk size=20 \
  --pxe \
  --network network=default,model=virtio \
  --boot network,hd

# Fully automated (kickstart/preseed)
virt-install \
  --name auto-vm \
  --memory 4096 \
  --vcpus 4 \
  --disk size=40,format=qcow2,bus=virtio \
  --location /var/lib/libvirt/boot/RHEL-9.iso \
  --os-variant rhel9.0 \
  --network network=default \
  --initrd-inject /path/to/kickstart.cfg \
  --extra-args "inst.ks=file:/kickstart.cfg console=ttyS0" \
  --graphics none

# With PCI passthrough
virt-install \
  --name gpu-vm \
  --memory 16384 \
  --vcpus 8 \
  --cpu host-passthrough \
  --disk size=100 \
  --host-device 01:00.0 \
  --host-device 01:00.1 \
  --boot uefi \
  --features kvm_hidden=on

# With NUMA pinning
virt-install \
  --name numa-vm \
  --memory 8192 \
  --vcpus 8 \
  --cpu host-passthrough,topology.sockets=1,topology.cores=4,topology.threads=2 \
  --numatune 0,mode=strict \
  --disk size=40 \
  --os-variant generic

# Headless server (serial console only)
virt-install \
  --name headless-vm \
  --memory 2048 \
  --vcpus 2 \
  --disk size=20 \
  --location /path/to/iso \
  --os-variant generic \
  --graphics none \
  --console pty,target_type=serial \
  --extra-args "console=ttyS0,115200n8"

# With cloud-init (NoCloud datasource)
virt-install \
  --name cloud-vm \
  --memory 2048 \
  --vcpus 2 \
  --import \
  --disk /images/base.qcow2 \
  --cloud-init user-data=/path/to/user-data.yaml,meta-data=/path/to/meta-data.yaml \
  --os-variant ubuntu22.04

# List available OS variants
virt-install --osinfo list
osinfo-query os | grep -i ubuntu
```

---

## QEMU Guest Agent (Advanced)

The guest agent enables host-to-guest communication for operations that require guest cooperation.

### Agent Capabilities

```bash
# File operations
virsh qemu-agent-command vm1 '{"execute":"guest-file-open","arguments":{"path":"/etc/hostname","mode":"r"}}'

# Execute command in guest
virsh qemu-agent-command vm1 '{"execute":"guest-exec","arguments":{"path":"/bin/hostname","capture-output":true}}'
# Get result
virsh qemu-agent-command vm1 '{"execute":"guest-exec-status","arguments":{"pid":1234}}'

# Filesystem freeze/thaw (for consistent snapshots)
virsh qemu-agent-command vm1 '{"execute":"guest-fsfreeze-freeze"}'
virsh qemu-agent-command vm1 '{"execute":"guest-fsfreeze-thaw"}'
virsh qemu-agent-command vm1 '{"execute":"guest-fsfreeze-status"}'

# Set guest time
virsh qemu-agent-command vm1 '{"execute":"guest-set-time","arguments":{"time":'$(date +%s000000000)'}}'

# Guest OS info
virsh qemu-agent-command vm1 '{"execute":"guest-get-osinfo"}'
virsh qemu-agent-command vm1 '{"execute":"guest-get-host-name"}'
virsh qemu-agent-command vm1 '{"execute":"guest-get-timezone"}'
virsh qemu-agent-command vm1 '{"execute":"guest-get-users"}'
virsh qemu-agent-command vm1 '{"execute":"guest-get-memory-blocks"}'

# Shutdown/reboot via agent (more reliable than ACPI)
virsh shutdown vm1 --mode agent
virsh reboot vm1 --mode agent

# Higher-level guestinfo wrapper
virsh guestinfo vm1 --os
virsh guestinfo vm1 --timezone
virsh guestinfo vm1 --hostname
virsh guestinfo vm1 --filesystem
virsh guestinfo vm1 --disks
virsh guestinfo vm1 --interfaces
```

---

## QEMU Command Line Passthrough

For features not yet exposed by libvirt, pass arguments directly to QEMU.

```xml
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
  <!-- ... normal domain XML ... -->

  <qemu:commandline>
    <!-- Add QEMU arguments -->
    <qemu:arg value='-device'/>
    <qemu:arg value='virtio-balloon-pci,id=balloon0,free-page-reporting=on'/>

    <!-- Set QEMU environment variables -->
    <qemu:env name='DISPLAY' value=':0'/>
    <qemu:env name='QEMU_AUDIO_DRV' value='pa'/>
  </qemu:commandline>

  <!-- Override capabilities for specific devices -->
  <qemu:capabilities>
    <qemu:del capability='incoming'/>
  </qemu:capabilities>

  <!-- Override QEMU binary -->
  <qemu:override>
    <qemu:device alias='net0'>
      <qemu:frontend>
        <qemu:property name='vectors' type='unsigned' value='6'/>
      </qemu:frontend>
    </qemu:device>
  </qemu:override>
</domain>
```

**Warning:** `qemu:commandline` bypasses libvirt's security model. SELinux may block custom arguments. Use sparingly.

---

## Incremental Backup (Pull Mode)

libvirt supports pull-mode incremental backups using dirty bitmaps and NBD export.

```bash
# 1. Create a checkpoint (tracks dirty blocks)
virsh checkpoint-create-as vm1 chk-base "Base checkpoint"

# 2. Start a pull-mode backup (exports dirty blocks via NBD)
cat <<EOF > backup-job.xml
<domainbackup mode='pull'>
  <server transport='unix' socket='/tmp/backup-vm1.sock'/>
  <disks>
    <disk name='vda' backup='yes' type='file'>
      <target file='/tmp/vm1-backup-full.qcow2'/>
    </disk>
  </disks>
</domainbackup>
EOF

virsh backup-begin vm1 backup-job.xml

# 3. Pull the data via NBD
nbdcopy --destination-is-zero nbd+unix:///vda?socket=/tmp/backup-vm1.sock \
  /tmp/vm1-backup-full.qcow2

# 4. End the backup job
virsh domjobinfo vm1
virsh domjobabort vm1

# Incremental backup (after checkpoint)
cat <<EOF > backup-incr.xml
<domainbackup mode='pull'>
  <server transport='unix' socket='/tmp/backup-vm1.sock'/>
  <incremental>chk-base</incremental>
  <disks>
    <disk name='vda' backup='yes' type='file'>
      <target file='/tmp/vm1-backup-incr1.qcow2'/>
    </disk>
  </disks>
</domainbackup>
EOF

virsh backup-begin vm1 backup-incr.xml chk-incr1.xml
nbdcopy --destination-is-zero nbd+unix:///vda?socket=/tmp/backup-vm1.sock \
  /tmp/vm1-backup-incr1.qcow2
```

---

## Performance Tuning Quick Reference

| Area | Setting | Impact |
|------|---------|--------|
| CPU | `host-passthrough` mode | Best CPU perf, limits migration |
| CPU | vCPU pinning + `<emulatorpin>` | Reduces cache thrashing |
| CPU | `<hint-dedicated state='on'/>` | Guest yields less aggressively |
| Memory | Hugepages (2M or 1G) | Reduces TLB misses |
| Memory | `<nosharepages/>` | Disables KSM (improves latency) |
| Memory | `<locked/>` | Prevents page-out |
| Disk | `cache='none' io='native'` | Best raw I/O performance |
| Disk | I/O threads + multi-queue | Reduces I/O bottleneck |
| Disk | `io='io_uring'` (QEMU 6.0+) | Best async I/O engine |
| Disk | virtio-scsi over virtio-blk | Better for many disks |
| Disk | `discard='unmap'` | Reclaims space on thin storage |
| Network | `<driver name='vhost' queues='N'/>` | Multi-queue networking |
| Network | SR-IOV VF passthrough | Near-native network performance |
| Timer | `<kvmclock/>` (Linux) | Accurate paravirt clock |
| Timer | `<hypervclock/>` (Windows) | Windows Hyper-V enlightenment |
| Topology | Match guest NUMA to host NUMA | Memory locality |
| General | Q35 machine type | PCIe native, modern features |
