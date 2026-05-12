# QEMU Device Emulation

Comprehensive reference for QEMU's device model: virtio family, emulated hardware, PCI topology, hotplug, and device properties.

**Documentation Links:**
- [QEMU Device Specification](https://qemu.readthedocs.io/en/latest/system/device-emulation.html)
- [virtio Specification](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)

---

## Device Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Guest OS                                                     │
│  ├── virtio drivers (fast, paravirtualized)                  │
│  └── emulated device drivers (hw compat, slower)             │
└─────────────────────────┬───────────────────────────────────┘
                          │ Guest ←→ QEMU boundary
                          │ (MMIO / PIO / virtqueue / vhost)
┌─────────────────────────▼───────────────────────────────────┐
│ QEMU Device Model                                            │
│                                                              │
│  Frontend (guest-facing)           Backend (host-facing)     │
│  ┌─────────────────────┐          ┌───────────────────────┐  │
│  │ virtio-blk-pci      │ ──────►  │ Block layer (file,    │  │
│  │ virtio-scsi-pci     │          │ rbd, nbd, iscsi...)   │  │
│  │ scsi-hd, ide-hd     │          └───────────────────────┘  │
│  └─────────────────────┘                                     │
│  ┌─────────────────────┐          ┌───────────────────────┐  │
│  │ virtio-net-pci      │ ──────►  │ Netdev (user, tap,    │  │
│  │ e1000e, rtl8139     │          │ vhost-net, socket...) │  │
│  └─────────────────────┘          └───────────────────────┘  │
│  ┌─────────────────────┐          ┌───────────────────────┐  │
│  │ virtio-serial       │ ──────►  │ Chardev (stdio, file, │  │
│  │ virtio-console      │          │ socket, pty, pipe...) │  │
│  └─────────────────────┘          └───────────────────────┘  │
│  ┌─────────────────────┐          ┌───────────────────────┐  │
│  │ VGA, QXL, virtio-gpu│ ──────►  │ Display (vnc, spice,  │  │
│  │                     │          │ gtk, sdl, egl...)     │  │
│  └─────────────────────┘          └───────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## virtio Device Family

virtio devices are paravirtualized — the guest knows it's running in a VM and uses an optimized protocol (virtqueues) instead of emulating real hardware. This gives significantly better performance than emulated devices.

### Transport Types

| Transport | Bus | Device Suffix | Use Case |
|-----------|-----|--------------|----------|
| PCI | PCI/PCIe | `-pci` | x86, ARM with PCI |
| MMIO | Memory-mapped | `-device` | ARM virt, microvm |
| CCW | Channel I/O | `-ccw` | s390x |

### virtio-blk (Block Device)

```bash
# Basic virtio-blk
-drive file=disk.qcow2,format=qcow2,if=virtio

# Explicit device syntax (more control)
-drive file=disk.qcow2,format=qcow2,if=none,id=drv0 \
-device virtio-blk-pci,drive=drv0,serial=disk0001

# With I/O thread (bypasses BQL)
-object iothread,id=iot0 \
-drive file=disk.qcow2,format=qcow2,if=none,id=drv0,cache=none,aio=native \
-device virtio-blk-pci,drive=drv0,iothread=iot0

# Multi-queue (one virtqueue per vCPU)
-device virtio-blk-pci,drive=drv0,num-queues=4,iothread=iot0

# Properties
-device virtio-blk-pci,drive=drv0,\
  num-queues=4,\
  iothread=iot0,\
  serial=DISK0001,\
  bootindex=1,\
  write-cache=on,\
  discard=on
```

### virtio-scsi (SCSI Controller)

Better than virtio-blk for many disks — uses a SCSI controller model with LUNs.

```bash
# Controller with I/O thread
-device virtio-scsi-pci,id=scsi0,iothread=iot0,num_queues=4

# Attach SCSI disks
-drive file=disk1.qcow2,format=qcow2,if=none,id=d1 \
-device scsi-hd,drive=d1,bus=scsi0.0,lun=0 \
-drive file=disk2.qcow2,format=qcow2,if=none,id=d2 \
-device scsi-hd,drive=d2,bus=scsi0.0,lun=1

# SCSI CD-ROM
-drive file=install.iso,media=cdrom,if=none,id=cd0 \
-device scsi-cd,drive=cd0,bus=scsi0.0

# SCSI passthrough (host device)
-drive file=/dev/sg0,if=none,id=sg0 \
-device scsi-generic,drive=sg0,bus=scsi0.0
```

**virtio-blk vs virtio-scsi:**

| Feature | virtio-blk | virtio-scsi |
|---------|-----------|-------------|
| Max devices | ~28 (PCI slots) | 16K+ LUNs per controller |
| Hotplug | Yes | Yes |
| SCSI commands | No | Yes (passthrough, UNMAP) |
| I/O threads | Yes | Yes |
| Multi-queue | Yes | Yes |
| Best for | Few disks, simple | Many disks, enterprise |

### virtio-net (Network)

```bash
# Basic
-device virtio-net-pci,netdev=n0 \
-netdev user,id=n0

# With vhost (kernel offload)
-device virtio-net-pci,netdev=n0 \
-netdev tap,id=n0,ifname=tap0,vhost=on,script=no

# Multi-queue
-device virtio-net-pci,netdev=n0,mq=on,vectors=10 \
-netdev tap,id=n0,ifname=tap0,vhost=on,queues=4,script=no

# Custom MAC
-device virtio-net-pci,netdev=n0,mac=52:54:00:aa:bb:cc

# Properties
-device virtio-net-pci,netdev=n0,\
  mac=52:54:00:aa:bb:cc,\
  mq=on,\
  vectors=10,\
  host_mtu=9000,\
  speed=10000,\
  duplex=full
```

### virtio-gpu (Graphics)

```bash
# virtio-gpu (Wayland/DRM, no VGA compat)
-device virtio-gpu-pci,max_outputs=1

# virtio-vga (virtio-gpu with VGA compatibility)
-device virtio-vga

# With 3D acceleration (virgl)
-device virtio-vga-gl,max_outputs=1 \
-display sdl,gl=on

# virtio-gpu properties
-device virtio-gpu-pci,\
  max_outputs=2,\
  max_hostmem=256M,\
  blob=on,\
  hostmem=256M
```

### virtio-fs (Shared Filesystem)

```bash
# Requires virtiofsd and shared memory
# Start virtiofsd:
# virtiofsd --socket-path=/tmp/vfs.sock --shared-dir=/shared

-object memory-backend-memfd,id=mem,size=4G,share=on \
-numa node,memdev=mem \
-chardev socket,id=fs0,path=/tmp/vfs.sock \
-device vhost-user-fs-pci,chardev=fs0,tag=myfs,queue-size=1024

# Guest mount:
# mount -t virtiofs myfs /mnt/shared
```

### virtio-balloon (Dynamic Memory)

```bash
-device virtio-balloon-pci,id=balloon0

# With free page reporting (return unused pages to host)
-device virtio-balloon-pci,id=balloon0,free-page-reporting=on

# With statistics (period in seconds)
-device virtio-balloon-pci,id=balloon0,stats-polling-interval=10
```

### Other virtio Devices

```bash
# virtio-rng (random number generator)
-object rng-random,id=rng0,filename=/dev/urandom \
-device virtio-rng-pci,rng=rng0,max-bytes=1024,period=1000

# virtio-serial (multiplex serial channels)
-device virtio-serial-pci,id=vs0,max_ports=4

# virtio-input (keyboard, mouse, tablet)
-device virtio-keyboard-pci
-device virtio-mouse-pci
-device virtio-tablet-pci

# virtio-crypto
-object cryptodev-backend-builtin,id=cbe0 \
-device virtio-crypto-pci,cryptodev=cbe0

# virtio-mem (flexible memory hotplug)
-device virtio-mem-pci,id=vmem0,memdev=mem0,\
  node=0,requested-size=2G,block-size=2M

# virtio-pmem (persistent memory)
-object memory-backend-file,id=pmem0,mem-path=/tmp/pmem,size=4G,share=on \
-device virtio-pmem-pci,memdev=pmem0,id=nv0

# virtio-iommu
-device virtio-iommu-pci
```

---

## Emulated Devices

For guest OSes without virtio drivers (old Windows, exotic OS).

### Storage

```bash
# IDE (very old, universal support)
-drive file=disk.qcow2,format=qcow2,if=ide

# AHCI/SATA (modern, no virtio needed)
-device ahci,id=ahci0 \
-drive file=disk.qcow2,format=qcow2,if=none,id=d0 \
-device ide-hd,drive=d0,bus=ahci0.0

# NVMe emulation
-drive file=disk.qcow2,format=qcow2,if=none,id=d0 \
-device nvme,serial=nvme-001,drive=d0

# NVMe namespace (multi-namespace)
-device nvme,id=nvme0,serial=nvme-001 \
-drive file=disk1.qcow2,format=qcow2,if=none,id=d0 \
-device nvme-ns,drive=d0,bus=nvme0,nsid=1

# USB mass storage
-device qemu-xhci,id=usb \
-drive file=usb-disk.img,format=raw,if=none,id=usbd \
-device usb-storage,drive=usbd,bus=usb.0
```

### Network

```bash
# Intel e1000e (good driver support)
-device e1000e,netdev=n0

# Intel e1000 (legacy)
-device e1000,netdev=n0

# Realtek RTL8139 (very old guests)
-device rtl8139,netdev=n0

# VMware VMXNET3 (VMware driver compat)
-device vmxnet3,netdev=n0

# Intel i82559 (PXE-capable)
-device i82559er,netdev=n0
```

### Display

```bash
# Standard VGA (16MB VRAM, universal)
-device VGA,vgamem_mb=64

# Bochs display (simpler, no VGA compat mode)
-device bochs-display

# QXL (best with SPICE, multi-head)
-device qxl-vga,ram_size=67108864,vram_size=67108864,vram64_size_mb=64

# Cirrus VGA (very old, maximum compat)
-device cirrus-vga

# ramfb (simple framebuffer, for microvm/EFI)
-device ramfb
```

### USB

```bash
# USB 3.0 controller (recommended)
-device qemu-xhci,id=usb

# USB 2.0 (EHCI + companion UHCI)
-device ich9-usb-ehci1,id=usb \
-device ich9-usb-uhci1,masterbus=usb.0,firstport=0,multifunction=on \
-device ich9-usb-uhci2,masterbus=usb.0,firstport=2 \
-device ich9-usb-uhci3,masterbus=usb.0,firstport=4

# USB devices
-device usb-tablet                      # absolute pointer (no grab)
-device usb-kbd                         # keyboard
-device usb-mouse                       # relative mouse
-device usb-audio                       # audio device
-device usb-serial                      # serial port
-device usb-ccid                        # smart card reader
```

---

## PCI Topology

### i440FX (pc) Topology

```
PCI Bus (pci.0)
├── Slot 0:  Host bridge (i440FX)
├── Slot 1:  ISA bridge (PIIX3), IDE, USB (UHCI), PM
├── Slot 2:  VGA
├── Slot 3+: Available for devices
└── Max ~28 devices
```

### Q35 Topology (PCIe)

```
PCIe Root Complex
├── Root Port 0 → PCIe device (e.g., virtio-net)
├── Root Port 1 → PCIe device (e.g., virtio-blk)
├── Root Port 2 → PCIe device
├── ...
├── DMI-to-PCI bridge → PCI bus (legacy devices)
│   ├── PCI slot → legacy device
│   └── ...
└── Integrated:
    ├── AHCI (SATA controller)
    ├── USB (xHCI or EHCI)
    └── HD Audio
```

```bash
# Add PCIe root ports (for hotplug)
-device pcie-root-port,id=rp0,bus=pcie.0,chassis=1,slot=0 \
-device pcie-root-port,id=rp1,bus=pcie.0,chassis=2,slot=1 \
-device pcie-root-port,id=rp2,bus=pcie.0,chassis=3,slot=2

# Attach device to root port
-device virtio-net-pci,bus=rp0,netdev=n0

# PCI-to-PCI bridge (more PCI slots)
-device pci-bridge,id=bridge0,chassis_nr=4

# PCIe switch (complex topologies)
-device x3130-upstream,id=sw0,bus=rp0 \
-device xio3130-downstream,id=sw0p0,bus=sw0,chassis=10,slot=0 \
-device xio3130-downstream,id=sw0p1,bus=sw0,chassis=11,slot=1

# Multifunction device (e.g., GPU + GPU audio)
-device vfio-pci,host=01:00.0,multifunction=on,addr=0x06.0 \
-device vfio-pci,host=01:00.1,addr=0x06.1
```

---

## Device Properties

```bash
# List all properties for a device
qemu-system-x86_64 -device virtio-net-pci,help
qemu-system-x86_64 -device virtio-blk-pci,help
qemu-system-x86_64 -device vfio-pci,help

# Common properties across devices:
#   addr=N.F        PCI address (slot.function)
#   bus=BUSNAME      PCI bus to attach to
#   id=NAME          Device ID (for monitor commands)
#   rombar=0|1       Enable/disable option ROM
#   romfile=PATH     Custom option ROM file
#   multifunction=on Enable multifunction PCI

# Common virtio properties:
#   ioeventfd=on     Use ioeventfd for virtqueue kicks
#   event_idx=on     Use event index optimization
#   indirect_desc=on Use indirect descriptors
#   disable-legacy=on  Disable legacy virtio interface
#   disable-modern=off Enable modern virtio interface
#   vectors=N        MSI-X vectors
```

---

## Device Hotplug

```bash
# In QEMU monitor (HMP):

# Hotplug virtio-blk disk
(qemu) drive_add 0 file=/path/to/new-disk.qcow2,format=qcow2,if=none,id=newdrv
(qemu) device_add virtio-blk-pci,drive=newdrv,id=newdisk

# Hotplug virtio-net NIC
(qemu) netdev_add user,id=newnet
(qemu) device_add virtio-net-pci,netdev=newnet,id=newnic

# Hot-unplug
(qemu) device_del newdisk
(qemu) device_del newnic

# Hotplug USB device
(qemu) device_add usb-host,vendorid=0x1234,productid=0x5678,id=usbdev1

# Hotplug PCI device (VFIO)
(qemu) device_add vfio-pci,host=03:00.0,id=gpu0

# Hotplug memory (DIMM)
(qemu) object_add memory-backend-ram,id=mem1,size=2G
(qemu) device_add pc-dimm,memdev=mem1,id=dimm1

# Change CD-ROM media
(qemu) change ide1-cd0 /path/to/new.iso
# or via blockdev:
(qemu) blockdev-change-medium drive-scsi0-0-0-0 /path/to/new.iso

# Note: requires PCIe root ports for PCI hotplug on Q35
```

---

## Character Device Backends (chardev)

Character devices connect QEMU's serial ports, monitors, guest agents, and other text streams to host I/O backends.

```bash
# stdio
-chardev stdio,id=char0

# File (output only)
-chardev file,id=char0,path=/var/log/serial.log

# UNIX socket (bidirectional)
-chardev socket,id=char0,path=/tmp/serial.sock,server=on,wait=off

# TCP socket
-chardev socket,id=char0,host=0.0.0.0,port=4321,server=on,wait=off,telnet=on

# PTY (allocate pseudo-terminal)
-chardev pty,id=char0
# QEMU prints: char device redirected to /dev/pts/N

# Pipe (named pipe)
-chardev pipe,id=char0,path=/tmp/serial-pipe

# Ring buffer (in-memory circular buffer)
-chardev ringbuf,id=char0,size=1048576

# Mux (multiplex multiple frontends on one backend)
-chardev socket,id=char0,path=/tmp/mux.sock,server=on,wait=off,mux=on

# SPICE channel
-chardev spicevmc,id=char0,name=vdagent

# Null (discard)
-chardev null,id=char0

# Connect chardev to serial port
-chardev socket,id=ser0,path=/tmp/serial.sock,server=on,wait=off \
-serial chardev:ser0

# Connect chardev to guest agent
-chardev socket,id=ga0,path=/tmp/ga.sock,server=on,wait=off \
-device virtio-serial-pci \
-device virtserialport,chardev=ga0,name=org.qemu.guest_agent.0
```

---

## Useful Device Listings

```bash
# All available devices
qemu-system-x86_64 -device help

# Filter by category
qemu-system-x86_64 -device help 2>&1 | grep -i "Storage"
qemu-system-x86_64 -device help 2>&1 | grep -i "Network"
qemu-system-x86_64 -device help 2>&1 | grep -i "Display"
qemu-system-x86_64 -device help 2>&1 | grep -i "USB"
qemu-system-x86_64 -device help 2>&1 | grep -i "Input"

# Properties of specific device
qemu-system-x86_64 -device virtio-blk-pci,help
qemu-system-x86_64 -device e1000e,help
qemu-system-x86_64 -device vfio-pci,help

# Available objects
qemu-system-x86_64 -object help
```
