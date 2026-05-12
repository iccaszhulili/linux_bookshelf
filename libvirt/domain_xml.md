# libvirt Domain XML Reference

Comprehensive reference for the libvirt domain (VM) XML configuration format used with QEMU/KVM.

**Documentation Links:**
- [Domain XML Format](https://libvirt.org/formatdomain.html)
- [Domain Capabilities](https://libvirt.org/formatdomaincaps.html)
- [QEMU command mapping](https://libvirt.org/drvqemu.html#pass-through-of-arbitrary-qemu-commands)

---

## Complete Domain XML Structure

```xml
<domain type='kvm'>
  <name>example-vm</name>
  <uuid>a1b2c3d4-e5f6-7890-abcd-ef1234567890</uuid>
  <title>Example Virtual Machine</title>
  <description>Development server</description>
  <metadata>
    <!-- Custom metadata namespace -->
  </metadata>

  <memory unit='GiB'>4</memory>
  <currentMemory unit='GiB'>4</currentMemory>
  <vcpu placement='static'>4</vcpu>

  <os>...</os>
  <features>...</features>
  <cpu>...</cpu>
  <clock>...</clock>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <devices>...</devices>
  <seclabel>...</seclabel>
</domain>
```

---

## Memory Configuration

```xml
<!-- Basic memory allocation -->
<memory unit='GiB'>8</memory>
<currentMemory unit='GiB'>4</currentMemory>

<!-- Memory balloon — allows dynamic memory adjustment -->
<!-- currentMemory can be adjusted live without exceeding memory -->

<!-- Memory units: b, KB, KiB, MB, MiB, GB, GiB, TB, TiB -->

<!-- Hugepage-backed memory -->
<memoryBacking>
  <hugepages>
    <page size='2048' unit='KiB'/>
  </hugepages>
  <nosharepages/>     <!-- disable KSM (Kernel Same-page Merging) -->
  <locked/>           <!-- prevent swapping -->
  <source type='memfd'/>  <!-- or 'file', 'anonymous' -->
  <access mode='shared'/> <!-- for virtiofs, vhost-user -->
  <allocation mode='immediate'/> <!-- or 'ondemand' -->
  <discard/>          <!-- punch holes on balloon deflate -->
</memoryBacking>

<!-- NUMA-aware hugepages — different sizes per NUMA node -->
<memoryBacking>
  <hugepages>
    <page size='1' unit='GiB' nodeset='0'/>
    <page size='2' unit='MiB' nodeset='1'/>
  </hugepages>
</memoryBacking>

<!-- Memory hotplug -->
<maxMemory slots='16' unit='GiB'>64</maxMemory>
<memory unit='GiB'>8</memory>
<currentMemory unit='GiB'>8</currentMemory>

<!-- Memory devices for hotplug -->
<devices>
  <memory model='dimm'>
    <target>
      <size unit='GiB'>2</size>
      <node>0</node>
    </target>
  </memory>
</devices>
```

---

## vCPU Configuration

```xml
<!-- Static vCPU count -->
<vcpu placement='static'>4</vcpu>

<!-- vCPU hotplug — set current below maximum -->
<vcpu placement='static' current='2'>8</vcpu>
<!-- Start with 2 active, can hotplug up to 8 -->

<!-- Per-vCPU state control -->
<vcpus>
  <vcpu id='0' enabled='yes' hotpluggable='no' order='1'/>
  <vcpu id='1' enabled='yes' hotpluggable='yes' order='2'/>
  <vcpu id='2' enabled='no'  hotpluggable='yes'/>
  <vcpu id='3' enabled='no'  hotpluggable='yes'/>
</vcpus>
```

---

## CPU Model and Topology

```xml
<!-- Host passthrough — expose exact host CPU to guest (best performance) -->
<cpu mode='host-passthrough' check='none' migratable='on'>
  <topology sockets='1' dies='1' cores='4' threads='2'/>
</cpu>

<!-- Host model — use closest named model to host CPU (migration-safe) -->
<cpu mode='host-model' check='partial'>
  <topology sockets='1' cores='2' threads='1'/>
</cpu>

<!-- Custom CPU model — explicit feature control -->
<cpu mode='custom' match='exact' check='full'>
  <model fallback='forbid'>Skylake-Server-v4</model>
  <vendor>Intel</vendor>
  <topology sockets='1' dies='1' cores='4' threads='2'/>
  <feature policy='require' name='vmx'/>     <!-- nested virt -->
  <feature policy='require' name='aes'/>
  <feature policy='require' name='avx2'/>
  <feature policy='disable' name='hypervisor'/>
  <cache level='3' mode='emulate'/>
</cpu>

<!-- Common CPU models:
     Intel: Westmere, SandyBridge, IvyBridge, Haswell, Broadwell,
            Skylake-Client, Skylake-Server, Cascadelake-Server,
            Icelake-Server, SapphireRapids
     AMD:   Opteron_G5, EPYC, EPYC-Milan, EPYC-Genoa
-->

<!-- NUMA topology (multi-socket guest) -->
<cpu>
  <topology sockets='2' cores='4' threads='1'/>
  <numa>
    <cell id='0' cpus='0-3' memory='4' unit='GiB' memAccess='shared'/>
    <cell id='1' cpus='4-7' memory='4' unit='GiB' memAccess='shared'/>
  </numa>
</cpu>
```

---

## CPU Tuning

```xml
<cputune>
  <!-- Pin each vCPU to specific host CPUs -->
  <vcpupin vcpu='0' cpuset='0'/>
  <vcpupin vcpu='1' cpuset='2'/>
  <vcpupin vcpu='2' cpuset='4'/>
  <vcpupin vcpu='3' cpuset='6'/>

  <!-- Pin emulator threads (QEMU main thread) -->
  <emulatorpin cpuset='1,3'/>

  <!-- Pin I/O threads -->
  <iothreadpin iothread='1' cpuset='5'/>
  <iothreadpin iothread='2' cpuset='7'/>

  <!-- CPU shares (relative weight, like cgroup cpu.shares) -->
  <shares>2048</shares>

  <!-- Hard CPU limit (microseconds per period) -->
  <period>100000</period>       <!-- 100ms period -->
  <quota>50000</quota>          <!-- 50ms max CPU time per period = 50% cap -->

  <!-- Global period for emulator threads -->
  <global_period>100000</global_period>
  <global_quota>50000</global_quota>

  <!-- I/O threads period -->
  <iothread_period>100000</iothread_period>
  <iothread_quota>50000</iothread_quota>

  <!-- vCPU scheduler policies -->
  <vcpusched vcpus='0-3' scheduler='fifo' priority='1'/>
  <iothreadsched iothreads='1-2' scheduler='fifo' priority='1'/>
  <emulatorsched scheduler='idle'/>

  <!-- Cache allocation (Intel CAT / AMD CDP) -->
  <cachetune vcpus='0-1'>
    <cache id='0' level='3' type='both' size='3' unit='MiB'/>
    <monitor level='3' vcpus='0-1'/>
  </cachetune>

  <!-- Memory bandwidth allocation (Intel MBA) -->
  <memorytune vcpus='0-1'>
    <node id='0' bandwidth='60'/>
  </memorytune>
</cputune>

<!-- I/O threads (dedicated threads for virtio-blk/virtio-scsi) -->
<iothreads>2</iothreads>
```

---

## OS Boot Configuration

```xml
<!-- BIOS boot (legacy, default) -->
<os>
  <type arch='x86_64' machine='pc-q35-8.2'>hvm</type>
  <boot dev='hd'/>
  <boot dev='cdrom'/>
  <boot dev='network'/>
  <bootmenu enable='yes' timeout='3000'/>
</os>

<!-- UEFI boot (recommended for modern guests) -->
<os firmware='efi'>
  <type arch='x86_64' machine='q35'>hvm</type>
  <firmware>
    <feature enabled='yes' name='enrolled-keys'/>
    <feature enabled='yes' name='secure-boot'/>
  </firmware>
  <loader readonly='yes' secure='yes' type='pflash'>/usr/share/edk2/ovmf/OVMF_CODE.secboot.fd</loader>
  <nvram template='/usr/share/edk2/ovmf/OVMF_VARS.secboot.fd'>/var/lib/libvirt/qemu/nvram/vm1_VARS.fd</nvram>
  <boot dev='hd'/>
</os>

<!-- Direct kernel boot (for testing, PXE-less provisioning) -->
<os>
  <type arch='x86_64' machine='q35'>hvm</type>
  <kernel>/var/lib/libvirt/boot/vmlinuz</kernel>
  <initrd>/var/lib/libvirt/boot/initrd.img</initrd>
  <cmdline>root=/dev/vda1 console=ttyS0</cmdline>
</os>

<!-- UEFI firmware paths by distro:
     Fedora/RHEL:  /usr/share/edk2/ovmf/OVMF_CODE.fd
     Debian/Ubuntu: /usr/share/OVMF/OVMF_CODE.fd
     Arch:         /usr/share/edk2-ovmf/x64/OVMF_CODE.fd
     AAVMF (ARM):  /usr/share/AAVMF/AAVMF_CODE.fd
-->

<!-- Machine types:
     pc       — i440FX chipset (legacy, broadly compatible)
     q35      — ICH9/Q35 chipset (modern, PCIe native, recommended)
     virt     — ARM/AArch64 virtual platform
     Use: virsh capabilities | grep machine   to list available types
-->
```

---

## Features and Hypervisor Features

```xml
<features>
  <acpi/>                        <!-- ACPI support (required for clean shutdown) -->
  <apic/>                        <!-- APIC (interrupt controller) -->
  <pae/>                         <!-- Physical Address Extension (32-bit) -->
  <hap/>                         <!-- Hardware Assisted Paging (EPT/NPT) -->
  <vmport state='off'/>          <!-- VMware I/O port emulation -->
  <smm state='on'/>              <!-- System Management Mode (needed for Secure Boot) -->

  <!-- KVM-specific features -->
  <kvm>
    <hidden state='on'/>          <!-- Hide KVM signature (for GPU passthrough) -->
    <hint-dedicated state='on'/>  <!-- Tell guest vCPUs are pinned (yields less) -->
    <poll-control state='on'/>    <!-- Let guest control halt-polling -->
  </kvm>

  <!-- Hyper-V enlightenments (improve Windows guest performance) -->
  <hyperv mode='custom'>
    <relaxed state='on'/>         <!-- Relaxed timing -->
    <vapic state='on'/>           <!-- Virtual APIC -->
    <spinlocks state='on' retries='8191'/>
    <vpindex state='on'/>         <!-- VP index MSR -->
    <synic state='on'/>           <!-- Synthetic interrupt controller -->
    <stimer state='on'>           <!-- Synthetic timers -->
      <direct state='on'/>
    </stimer>
    <reset state='on'/>           <!-- Hypervisor reset -->
    <frequencies state='on'/>     <!-- TSC/APIC frequency MSRs -->
    <reenlightenment state='on'/> <!-- Migration re-enlightenment -->
    <tlbflush state='on'/>        <!-- PV TLB flush -->
    <ipi state='on'/>             <!-- PV IPI -->
    <evmcs state='on'/>           <!-- Enlightened VMCS (nested Hyper-V) -->
  </hyperv>

  <!-- PVPanic — notify host of guest kernel panic -->
  <pvpanic state='on'/>
</features>
```

---

## Clock and Timers

```xml
<!-- UTC clock (Linux guests) -->
<clock offset='utc'>
  <timer name='rtc' tickpolicy='catchup'/>
  <timer name='pit' tickpolicy='delay'/>
  <timer name='hpet' present='no'/>
  <timer name='kvmclock' present='yes'/>   <!-- paravirt clock (recommended) -->
  <timer name='tsc' frequency='3000000000' mode='native'/>
</clock>

<!-- Localtime (Windows guests) -->
<clock offset='localtime'>
  <timer name='rtc' tickpolicy='catchup'/>
  <timer name='pit' tickpolicy='delay'/>
  <timer name='hpet' present='no'/>
  <timer name='hypervclock' present='yes'/> <!-- Windows Hyper-V reference clock -->
</clock>

<!-- Timer tick policies:
     delay    — deliver ticks late (default)
     catchup  — deliver missed ticks in burst
     merge    — merge missed ticks into one
     discard  — drop missed ticks
-->
```

---

## Disk Devices

```xml
<devices>
  <!-- virtio disk (best performance for KVM guests) -->
  <disk type='file' device='disk'>
    <driver name='qemu' type='qcow2' cache='none' io='native' discard='unmap'
            detect_zeroes='unmap' iothread='1'/>
    <source file='/var/lib/libvirt/images/vm1.qcow2'/>
    <backingStore/>    <!-- empty = no backing file chain -->
    <target dev='vda' bus='virtio'/>
    <address type='pci' domain='0x0000' bus='0x04' slot='0x00' function='0x0'/>
  </disk>

  <!-- SCSI disk via virtio-scsi controller (recommended for many disks) -->
  <disk type='file' device='disk'>
    <driver name='qemu' type='qcow2' cache='writeback' io='threads'/>
    <source file='/var/lib/libvirt/images/data.qcow2'/>
    <target dev='sda' bus='scsi'/>
    <address type='drive' controller='0' bus='0' target='0' unit='0'/>
  </disk>

  <!-- CD-ROM / ISO -->
  <disk type='file' device='cdrom'>
    <driver name='qemu' type='raw'/>
    <source file='/var/lib/libvirt/boot/ubuntu-22.04.iso'/>
    <target dev='sdb' bus='sata'/>
    <readonly/>
  </disk>

  <!-- Network-backed disk (Ceph RBD) -->
  <disk type='network' device='disk'>
    <driver name='qemu' type='raw' cache='none'/>
    <auth username='libvirt'>
      <secret type='ceph' uuid='a1b2c3d4-...'/>
    </auth>
    <source protocol='rbd' name='pool/volume'>
      <host name='mon1.example.com' port='6789'/>
      <host name='mon2.example.com' port='6789'/>
    </source>
    <target dev='vdb' bus='virtio'/>
  </disk>

  <!-- Network-backed disk (iSCSI) -->
  <disk type='network' device='disk'>
    <driver name='qemu' type='raw'/>
    <source protocol='iscsi' name='iqn.2024-01.com.example:storage/1'>
      <host name='iscsi-server.example.com' port='3260'/>
    </source>
    <auth username='myuser'>
      <secret type='iscsi' usage='iscsi-secret'/>
    </auth>
    <target dev='vdc' bus='virtio'/>
  </disk>

  <!-- Block device passthrough -->
  <disk type='block' device='disk'>
    <driver name='qemu' type='raw' cache='none' io='native'/>
    <source dev='/dev/sdb'/>
    <target dev='vdd' bus='virtio'/>
  </disk>

  <!-- LVM logical volume -->
  <disk type='block' device='disk'>
    <driver name='qemu' type='raw'/>
    <source dev='/dev/vg0/vm1-data'/>
    <target dev='vde' bus='virtio'/>
  </disk>

  <!-- virtio-scsi controller (needed for SCSI disks) -->
  <controller type='scsi' index='0' model='virtio-scsi'>
    <driver iothread='1' queues='4'/>
  </controller>

  <!-- Floppy disk (legacy) -->
  <disk type='file' device='floppy'>
    <source file='/path/to/floppy.img'/>
    <target dev='fda' bus='fdc'/>
  </disk>
</devices>
```

**Disk cache modes:**

| Mode | Data Integrity | Performance | Use Case |
|------|---------------|-------------|----------|
| `none` | Best (host page cache bypassed) | Best with `io='native'` | Production, databases |
| `writeback` | Good (writes cached, flushed on fsync) | Good | General purpose |
| `writethrough` | Best (writes go through immediately) | Moderate | Safety-critical |
| `unsafe` | None (no fsync honored) | Best | Throwaway VMs, testing |
| `directsync` | Best | Lowest | Paranoid safety |

**Disk I/O modes:**
- `native` — Linux AIO (requires `cache='none'`), best for dedicated storage
- `threads` — QEMU thread pool, works with any cache mode
- `io_uring` — modern Linux io_uring (QEMU 6.0+), best throughput

---

## Network Interfaces

```xml
<devices>
  <!-- virtio NIC on virtual network (NAT) -->
  <interface type='network'>
    <source network='default'/>
    <model type='virtio'/>
    <driver name='vhost' queues='4'/>   <!-- multi-queue for performance -->
    <mac address='52:54:00:aa:bb:cc'/>
    <address type='pci' domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
  </interface>

  <!-- Direct attach to host bridge -->
  <interface type='bridge'>
    <source bridge='br0'/>
    <model type='virtio'/>
    <mac address='52:54:00:dd:ee:ff'/>
  </interface>

  <!-- macvtap direct (no bridge needed) -->
  <interface type='direct'>
    <source dev='enp3s0' mode='bridge'/>  <!-- bridge, vepa, private, passthrough -->
    <model type='virtio'/>
  </interface>

  <!-- SR-IOV VF passthrough -->
  <interface type='hostdev' managed='yes'>
    <source>
      <address type='pci' domain='0x0000' bus='0x03' slot='0x10' function='0x0'/>
    </source>
    <mac address='52:54:00:11:22:33'/>
    <vlan>
      <tag id='100'/>
    </vlan>
  </interface>

  <!-- Open vSwitch bridge -->
  <interface type='bridge'>
    <source bridge='ovsbr0'/>
    <virtualport type='openvswitch'>
      <parameters profileid='vm-profile'/>
    </virtualport>
    <vlan>
      <tag id='200'/>
    </vlan>
    <model type='virtio'/>
  </interface>

  <!-- User-mode networking (SLIRP, qemu:///session) -->
  <interface type='user'>
    <model type='virtio'/>
  </interface>

  <!-- Bandwidth limits -->
  <interface type='network'>
    <source network='default'/>
    <model type='virtio'/>
    <bandwidth>
      <inbound average='1000' peak='5000' burst='1024'/>   <!-- kbps -->
      <outbound average='1000' peak='5000' burst='1024'/>
    </bandwidth>
  </interface>

  <!-- Network filter (firewall rules) -->
  <interface type='network'>
    <source network='default'/>
    <model type='virtio'/>
    <filterref filter='clean-traffic'>
      <parameter name='IP' value='192.168.122.10'/>
    </filterref>
  </interface>
</devices>
```

**NIC models:**
- `virtio` — paravirtualized, best performance
- `e1000e` — Intel e1000e emulation, broad guest support
- `rtl8139` — Realtek emulation, legacy
- `vmxnet3` — VMware paravirtual (VMware guests)

---

## Graphics and Display

```xml
<devices>
  <!-- SPICE (recommended for Linux desktop VMs) -->
  <graphics type='spice' autoport='yes' listen='127.0.0.1'>
    <listen type='address' address='127.0.0.1'/>
    <image compression='auto_glz'/>
    <streaming mode='filter'/>
    <clipboard copypaste='yes'/>
    <mouse mode='client'/>
    <gl enable='yes' rendernode='/dev/dri/renderD128'/>  <!-- GPU acceleration -->
  </graphics>

  <!-- VNC -->
  <graphics type='vnc' port='-1' autoport='yes' listen='0.0.0.0' keymap='en-us'>
    <listen type='address' address='0.0.0.0'/>
  </graphics>

  <!-- VNC with password and TLS -->
  <graphics type='vnc' port='-1' autoport='yes' passwd='secret' keymap='en-us'>
    <listen type='address' address='0.0.0.0'/>
  </graphics>

  <!-- egl-headless (for GPU-accelerated rendering without display) -->
  <graphics type='egl-headless'>
    <gl rendernode='/dev/dri/renderD128'/>
  </graphics>

  <!-- No graphics (headless server) -->
  <!-- Simply omit <graphics/> element -->

  <!-- Video devices -->
  <!-- QXL (best with SPICE) -->
  <video>
    <model type='qxl' ram='65536' vram='65536' vgamem='16384' heads='1' primary='yes'/>
  </video>

  <!-- VGA (basic, universal) -->
  <video>
    <model type='vga' vram='16384' heads='1' primary='yes'/>
  </video>

  <!-- virtio-gpu (modern, good with Wayland guests) -->
  <video>
    <model type='virtio' heads='1' primary='yes'>
      <acceleration accel3d='yes'/>
    </model>
  </video>

  <!-- None (headless, serial-only) -->
  <video>
    <model type='none'/>
  </video>
</devices>
```

---

## Serial, Console, and Channel Devices

```xml
<devices>
  <!-- Serial console (for virsh console access) -->
  <serial type='pty'>
    <target type='isa-serial' port='0'>
      <model name='isa-serial'/>
    </target>
  </serial>
  <console type='pty'>
    <target type='serial' port='0'/>
  </console>

  <!-- virtio serial console (better performance) -->
  <serial type='pty'>
    <target type='virtio' port='0'/>
  </serial>

  <!-- Serial log to file -->
  <serial type='file'>
    <source path='/var/log/libvirt/qemu/vm1-serial.log'/>
    <target port='1'/>
  </serial>

  <!-- QEMU Guest Agent channel (required for guest agent) -->
  <channel type='unix'>
    <target type='virtio' name='org.qemu.guest_agent.0'/>
  </channel>

  <!-- SPICE agent channel (clipboard, resolution) -->
  <channel type='spicevmc'>
    <target type='virtio' name='com.redhat.spice.0'/>
  </channel>

  <!-- virtio-serial controller -->
  <controller type='virtio-serial' index='0'/>
</devices>
```

---

## Input Devices

```xml
<devices>
  <!-- Tablet input (absolute positioning, avoids mouse capture) -->
  <input type='tablet' bus='usb'>
    <address type='usb' bus='0' port='1'/>
  </input>

  <!-- Keyboard -->
  <input type='keyboard' bus='usb'/>

  <!-- Mouse -->
  <input type='mouse' bus='ps2'/>

  <!-- virtio input (modern, multi-touch capable) -->
  <input type='tablet' bus='virtio'/>
  <input type='keyboard' bus='virtio'/>

  <!-- Passthrough evdev (for GPU passthrough setups) -->
  <input type='evdev'>
    <source dev='/dev/input/by-id/usb-keyboard-event-kbd'/>
  </input>
  <input type='evdev'>
    <source dev='/dev/input/by-id/usb-mouse-event-mouse'/>
  </input>
</devices>
```

---

## PCI and USB Controllers

```xml
<devices>
  <!-- Q35 machine typical PCI topology -->
  <controller type='pci' index='0' model='pcie-root'/>           <!-- Root complex -->
  <controller type='pci' index='1' model='pcie-root-port'>       <!-- Slot for devices -->
    <model name='pcie-root-port'/>
    <target chassis='1' port='0x10'/>
  </controller>
  <controller type='pci' index='2' model='pcie-root-port'>
    <model name='pcie-root-port'/>
    <target chassis='2' port='0x11'/>
  </controller>
  <!-- Add more root ports for hotpluggable devices -->
  <controller type='pci' index='3' model='pcie-to-pci-bridge'/>  <!-- Legacy PCI bus -->

  <!-- USB controllers -->
  <controller type='usb' index='0' model='qemu-xhci' ports='8'/> <!-- USB 3.0 -->
  <controller type='usb' index='0' model='ich9-ehci1'/>          <!-- USB 2.0 -->

  <!-- SATA controller (Q35 has built-in AHCI) -->
  <controller type='sata' index='0'/>

  <!-- virtio-scsi controller -->
  <controller type='scsi' index='0' model='virtio-scsi'>
    <driver iothread='1' queues='4'/>
  </controller>
</devices>
```

---

## Special Devices

```xml
<devices>
  <!-- Watchdog (reboot/reset VM on hang) -->
  <watchdog model='i6300esb' action='reset'/>
  <!-- actions: reset, shutdown, poweroff, pause, none, dump, inject-nmi -->

  <!-- RNG (random number generator) -->
  <rng model='virtio'>
    <backend model='random'>/dev/urandom</backend>
    <rate bytes='1024' period='1000'/>   <!-- rate limit -->
  </rng>

  <!-- virtio RNG backed by host EGD -->
  <rng model='virtio'>
    <backend model='egd' type='tcp'>
      <source host='127.0.0.1' service='1234'/>
    </backend>
  </rng>

  <!-- Memory balloon (dynamic memory management) -->
  <memballoon model='virtio'>
    <stats period='10'/>  <!-- collect stats every 10 seconds -->
    <address type='pci' domain='0x0000' bus='0x05' slot='0x00' function='0x0'/>
  </memballoon>

  <!-- Disable memory balloon -->
  <memballoon model='none'/>

  <!-- TPM (Trusted Platform Module) -->
  <tpm model='tpm-crb'>
    <backend type='emulator' version='2.0'>
      <active_pcr_banks>
        <sha256/>
      </active_pcr_banks>
    </backend>
  </tpm>

  <!-- TPM passthrough (host TPM) -->
  <tpm model='tpm-tis'>
    <backend type='passthrough'>
      <device path='/dev/tpm0'/>
    </backend>
  </tpm>

  <!-- Shared filesystem (virtiofs, best performance) -->
  <filesystem type='mount' accessmode='passthrough'>
    <driver type='virtiofs' queue='1024'/>
    <source dir='/shared/data'/>
    <target dir='shared-tag'/>    <!-- mount tag in guest -->
  </filesystem>
  <!-- Guest mount: mount -t virtiofs shared-tag /mnt/shared -->

  <!-- 9p shared filesystem (legacy alternative) -->
  <filesystem type='mount' accessmode='mapped'>
    <source dir='/shared/data'/>
    <target dir='shared-tag'/>
  </filesystem>
  <!-- Guest mount: mount -t 9p -o trans=virtio shared-tag /mnt/shared -->

  <!-- vsock (host-guest socket communication) -->
  <vsock model='virtio'>
    <cid auto='yes'/>   <!-- or <cid auto='no' value='3'/> -->
  </vsock>

  <!-- IOMMU -->
  <iommu model='intel'>
    <driver intremap='on' caching_mode='on' eim='on' iotlb='on' aw_bits='48'/>
  </iommu>

  <!-- Sound device -->
  <sound model='ich9'>
    <codec type='micro'/>
  </sound>

  <!-- Panic device -->
  <panic model='pvpanic'/>

  <!-- Redirection (USB) -->
  <redirdev bus='usb' type='tcp'>
    <source host='127.0.0.1' service='4000'/>
  </redirdev>
</devices>
```

---

## PCI/USB Device Passthrough

```xml
<devices>
  <!-- PCI device passthrough (VFIO) -->
  <hostdev mode='subsystem' type='pci' managed='yes'>
    <source>
      <address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
    </source>
    <rom bar='on' file='/path/to/vbios.rom'/>  <!-- optional custom ROM -->
  </hostdev>

  <!-- GPU passthrough with multifunction -->
  <hostdev mode='subsystem' type='pci' managed='yes'>
    <source>
      <address domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
    </source>
    <address type='pci' domain='0x0000' bus='0x06' slot='0x00' function='0x0'
             multifunction='on'/>
  </hostdev>
  <!-- Audio function of the same GPU -->
  <hostdev mode='subsystem' type='pci' managed='yes'>
    <source>
      <address domain='0x0000' bus='0x01' slot='0x00' function='0x1'/>
    </source>
    <address type='pci' domain='0x0000' bus='0x06' slot='0x00' function='0x1'/>
  </hostdev>

  <!-- USB device passthrough by vendor/product -->
  <hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
      <vendor id='0x1234'/>
      <product id='0x5678'/>
    </source>
  </hostdev>

  <!-- USB device passthrough by bus/device -->
  <hostdev mode='subsystem' type='usb' managed='yes'>
    <source>
      <address bus='1' device='5'/>
    </source>
  </hostdev>

  <!-- SCSI device passthrough -->
  <hostdev mode='subsystem' type='scsi' managed='yes'>
    <source>
      <adapter name='scsi_host0'/>
      <address bus='0' target='0' unit='0'/>
    </source>
  </hostdev>

  <!-- Mediated device (vGPU — NVIDIA, Intel GVT-g) -->
  <hostdev mode='subsystem' type='mdev' managed='no' model='vfio-pci'>
    <source>
      <address uuid='a1b2c3d4-...'/>
    </source>
  </hostdev>
</devices>
```

---

## Power Management and Lifecycle

```xml
<!-- Lifecycle actions -->
<on_poweroff>destroy</on_poweroff>    <!-- destroy, restart, preserve, rename-restart -->
<on_reboot>restart</on_reboot>
<on_crash>destroy</on_crash>          <!-- destroy, restart, preserve, coredump-destroy,
                                           coredump-restart -->
<on_lockfailure>poweroff</on_lockfailure> <!-- poweroff, restart, pause, ignore -->

<!-- Power management (ACPI S3/S4) -->
<pm>
  <suspend-to-mem enabled='yes'/>     <!-- S3 (suspend to RAM) -->
  <suspend-to-disk enabled='yes'/>    <!-- S4 (hibernate) -->
</pm>
```

---

## Security Labels

```xml
<!-- SELinux (sVirt) — automatic dynamic labeling -->
<seclabel type='dynamic' model='selinux' relabel='yes'/>

<!-- SELinux — static label -->
<seclabel type='static' model='selinux' relabel='yes'>
  <label>system_u:system_r:svirt_t:s0:c100,c200</label>
  <imagelabel>system_u:object_r:svirt_image_t:s0:c100,c200</imagelabel>
</seclabel>

<!-- AppArmor -->
<seclabel type='dynamic' model='apparmor' relabel='yes'/>

<!-- DAC (POSIX ownership) -->
<seclabel type='dynamic' model='dac' relabel='yes'>
  <label>+107:+107</label>   <!-- qemu:qemu UID:GID -->
</seclabel>

<!-- Disable confinement -->
<seclabel type='none' model='selinux'/>

<!-- Multiple security drivers -->
<seclabel type='dynamic' model='selinux' relabel='yes'/>
<seclabel type='dynamic' model='dac' relabel='yes'>
  <label>+107:+107</label>
</seclabel>
```

---

## Resource Partitioning

```xml
<!-- cgroup resource limits (blkio) -->
<blkiotune>
  <weight>500</weight>                     <!-- relative I/O weight (100-1000) -->
  <device>
    <path>/dev/sda</path>
    <weight>200</weight>
    <read_bytes_sec>10485760</read_bytes_sec>   <!-- 10 MB/s read limit -->
    <write_bytes_sec>5242880</write_bytes_sec>  <!-- 5 MB/s write limit -->
    <read_iops_sec>1000</read_iops_sec>
    <write_iops_sec>500</write_iops_sec>
  </device>
</blkiotune>

<!-- Memory tuning -->
<memtune>
  <hard_limit unit='GiB'>8</hard_limit>     <!-- hard memory cap (OOM if exceeded) -->
  <soft_limit unit='GiB'>6</soft_limit>     <!-- memory reclaim target -->
  <swap_hard_limit unit='GiB'>16</swap_hard_limit>
  <min_guarantee unit='GiB'>2</min_guarantee>
</memtune>
```

---

## Useful virsh XML Commands

```bash
# Dump current (live) domain XML
virsh dumpxml vm1

# Dump inactive (persistent) config
virsh dumpxml --inactive vm1

# Edit domain XML (opens $EDITOR)
virsh edit vm1

# Validate domain XML
virt-xml-validate vm1.xml domain

# Modify domain XML from CLI
virt-xml vm1 --edit --disk cache=none
virt-xml vm1 --add-device --network network=default,model=virtio
virt-xml vm1 --remove-device --disk target=vdb

# Build new domain XML
virt-xml --create --name vm2 --memory 4096 --vcpus 2 \
  --disk /var/lib/libvirt/images/vm2.qcow2 \
  --network network=default

# Compare domain XML
virsh dumpxml --inactive vm1 > /tmp/inactive.xml
virsh dumpxml vm1 > /tmp/live.xml
diff /tmp/inactive.xml /tmp/live.xml
```
