# Performance Tuning for Virtualization

Optimization techniques for virtual machine performance.

---

## KVM Performance Tuning

**Description:** Optimizing KVM/QEMU performance

**Documentation Links:**
- [KVM Tuning Guide](https://www.linux-kvm.org/page/Tuning_KVM)
- [Red Hat Virtualization Tuning](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/index)
- [QEMU Performance](https://qemu.readthedocs.io/en/latest/system/qemu-cpu-models.html)

**Topics:** CPU tuning, memory tuning, I/O optimization, network optimization

---

## CPU Optimization

### CPU Model and Features

**Documentation Links:**
- [QEMU CPU Models](https://qemu.readthedocs.io/en/latest/system/qemu-cpu-models.html)
- [libvirt CPU Configuration](https://libvirt.org/formatdomain.html#cpu-model-and-topology)

**Best Practices:**
```xml
<!-- Use host-passthrough for best performance -->
<cpu mode='host-passthrough'/>

<!-- Or host-model for migration compatibility -->
<cpu mode='host-model'/>

<!-- Specify CPU topology -->
<cpu>
  <topology sockets='1' cores='4' threads='2'/>
</cpu>
```

### CPU Pinning

**Documentation Links:**
- [CPU Pinning Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/optimizing-virtual-machine-cpu-performance_configuring-and-managing-virtualization)

**Configuration:**
```xml
<vcpu placement='static' cpuset='4-7'>4</vcpu>
<cputune>
  <vcpupin vcpu='0' cpuset='4'/>
  <vcpupin vcpu='1' cpuset='5'/>
  <vcpupin vcpu='2' cpuset='6'/>
  <vcpupin vcpu='3' cpuset='7'/>
  <emulatorpin cpuset='0-1'/>
</cputune>
```

### NUMA Tuning

**Documentation Links:**
- [libvirt NUMA Tuning](https://libvirt.org/formatdomain.html#numa-node-tuning)

**Configuration:**
```xml
<numatune>
  <memory mode='strict' nodeset='0'/>
</numatune>

<cpu>
  <numa>
    <cell id='0' cpus='0-3' memory='4' unit='GiB'/>
    <cell id='1' cpus='4-7' memory='4' unit='GiB'/>
  </numa>
</cpu>
```

---

## Memory Optimization

### Huge Pages

**Description:** Large memory pages for better TLB performance

**Documentation Links:**
- [Huge Pages Documentation](https://www.kernel.org/doc/html/latest/admin-guide/mm/hugetlbpage.html)
- [libvirt Huge Pages](https://libvirt.org/formatdomain.html#memory-backing)

**Enable Huge Pages:**
```bash
# Configure at boot (GRUB)
default_hugepagesz=1G hugepagesz=1G hugepages=16

# Runtime configuration
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Or for 1GB pages
echo 16 > /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
```

**libvirt Configuration:**
```xml
<memoryBacking>
  <hugepages>
    <page size='1' unit='GiB'/>
  </hugepages>
</memoryBacking>
```

### Memory Ballooning

**Documentation Links:**
- [Virtio Balloon](https://www.linux-kvm.org/page/Projects/auto-ballooning)

**Configuration:**
```xml
<memballoon model='virtio'>
  <stats period='10'/>
</memballoon>
```

### KSM (Kernel Samepage Merging)

**Documentation Links:**
- [KSM Documentation](https://www.kernel.org/doc/html/latest/admin-guide/mm/ksm.html)

**Enable KSM:**
```bash
# Enable KSM
echo 1 > /sys/kernel/mm/ksm/run

# Tune scanning
echo 100 > /sys/kernel/mm/ksm/sleep_millisecs
echo 200 > /sys/kernel/mm/ksm/pages_to_scan
```

---

## Storage I/O Optimization

### Disk I/O Scheduler

**Documentation Links:**
- [Linux I/O Schedulers](https://www.kernel.org/doc/html/latest/block/index.html)

**Recommended Schedulers:**
```bash
# For SSDs: none or kyber
echo none > /sys/block/sda/queue/scheduler

# For HDDs: mq-deadline
echo mq-deadline > /sys/block/sda/queue/scheduler

# Check current scheduler
cat /sys/block/sda/queue/scheduler
```

### virtio-blk vs virtio-scsi

**Documentation Links:**
- [virtio Block Devices](https://www.linux-kvm.org/page/Virtio)

**virtio-blk (faster, simpler):**
```xml
<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2' cache='none' io='native' discard='unmap'/>
  <source file='/var/lib/libvirt/images/vm.qcow2'/>
  <target dev='vda' bus='virtio'/>
</disk>
```

**virtio-scsi (more features):**
```xml
<controller type='scsi' model='virtio-scsi'>
  <driver queues='4'/>
</controller>

<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2' cache='none' io='native'/>
  <source file='/var/lib/libvirt/images/vm.qcow2'/>
  <target dev='sda' bus='scsi'/>
</disk>
```

### Cache Modes

**Cache Mode Comparison:**
- **none**: No cache, direct I/O (best for production)
- **writeback**: Write cache (fastest, data loss risk)
- **writethrough**: Read cache only (safer)
- **directsync**: Direct I/O with sync writes
- **unsafe**: Ignore sync requests (fast, very unsafe)

### I/O Threads

**Documentation Links:**
- [QEMU I/O Threads](https://qemu.readthedocs.io/en/latest/system/invocation.html#hxtool-5)

**Configuration:**
```xml
<iothreads>4</iothreads>

<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2' iothread='1'/>
  <source file='/var/lib/libvirt/images/vm.qcow2'/>
  <target dev='vda' bus='virtio'/>
</disk>
```

---

## Network Optimization

### virtio-net Optimizations

**Documentation Links:**
- [virtio-net Performance](https://www.linux-kvm.org/page/Virtio)

**Configuration:**
```xml
<interface type='bridge'>
  <source bridge='br0'/>
  <model type='virtio'/>
  <driver name='vhost' queues='4'/>
</interface>
```

### Multi-queue virtio-net

**Documentation Links:**
- [Multi-queue virtio-net](https://www.linux-kvm.org/page/Multiqueue)

**Enable Multi-queue:**
```xml
<interface type='bridge'>
  <source bridge='br0'/>
  <model type='virtio'/>
  <driver name='vhost' queues='4'/>
</interface>
```

**Guest Configuration:**
```bash
# Enable in guest
ethtool -L eth0 combined 4
```

### vhost-net

**Description:** Kernel-based backend for virtio-net

**Enable vhost-net:**
```bash
# Load module
modprobe vhost_net

# Verify
lsmod | grep vhost
```

---

## QEMU Machine Types

**Documentation Links:**
- [QEMU Machine Types](https://qemu.readthedocs.io/en/latest/system/target-i386.html)

**Use Latest Machine Type:**
```xml
<os>
  <type arch='x86_64' machine='q35'>hvm</type>
</os>
```

---

## Tuned Profiles

**Description:** Dynamic tuning daemon for RHEL/Fedora

**Documentation Links:**
- [Tuned Documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/getting-started-with-tuned_monitoring-and-managing-system-status-and-performance)

**Virtualization Profiles:**
```bash
# For hypervisor hosts
tuned-adm profile virtual-host

# For VMs
tuned-adm profile virtual-guest

# Check active profile
tuned-adm active
```

---

## Benchmarking Tools

### fio (Flexible I/O Tester)

**Documentation Links:**
- [fio Documentation](https://fio.readthedocs.io/)

**Sample Test:**
```bash
fio --name=randwrite --ioengine=libaio --iodepth=32 --rw=randwrite \
    --bs=4k --direct=1 --size=1G --numjobs=4 --runtime=60 --group_reporting
```

### iperf3 (Network Benchmark)

**Documentation Links:**
- [iperf3 Documentation](https://iperf.fr/)

**Sample Test:**
```bash
# Server
iperf3 -s

# Client
iperf3 -c server-ip -P 4 -t 30
```

---

## Performance Monitoring

**Key Metrics:**
- CPU steal time (`%st` in top)
- I/O wait (`%wa` in top)
- Context switches
- Interrupts
- Network drops and errors

**Tools:**
```bash
# CPU performance
perf top

# I/O performance
iostat -x 1

# Network performance
sar -n DEV 1

# Overall system
vmstat 1
```
