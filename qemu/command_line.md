# QEMU Command-Line Reference

Comprehensive reference for `qemu-system-x86_64` command-line options, organized by category.

**Documentation Links:**
- [QEMU Invocation](https://qemu.readthedocs.io/en/latest/system/invocation.html)
- [QEMU Options](https://qemu.readthedocs.io/en/latest/system/qemu-manpage.html)

---

## Quick-Start Examples

```bash
# Minimal KVM VM
qemu-system-x86_64 -accel kvm -m 2G -smp 2 \
  -drive file=disk.qcow2,format=qcow2 \
  -nographic

# Full-featured VM
qemu-system-x86_64 \
  -name "my-vm" \
  -machine q35,accel=kvm \
  -cpu host \
  -smp 4,sockets=1,cores=2,threads=2 \
  -m 8G \
  -drive file=disk.qcow2,format=qcow2,if=virtio,cache=none,aio=native \
  -cdrom install.iso \
  -boot d \
  -netdev user,id=net0,hostfwd=tcp::2222-:22 \
  -device virtio-net-pci,netdev=net0 \
  -display vnc=:0 \
  -monitor unix:/tmp/qemu-monitor.sock,server,nowait \
  -qmp unix:/tmp/qemu-qmp.sock,server,nowait \
  -pidfile /tmp/qemu.pid \
  -daemonize

# Boot from ISO for installation
qemu-system-x86_64 -accel kvm -m 4G -smp 4 \
  -machine q35 -cpu host \
  -drive file=new-disk.qcow2,format=qcow2,if=virtio \
  -cdrom ubuntu-22.04.iso \
  -boot d \
  -device virtio-net-pci,netdev=n0 \
  -netdev user,id=n0

# Headless server (serial console only)
qemu-system-x86_64 -accel kvm -m 2G -smp 2 \
  -drive file=server.qcow2,format=qcow2,if=virtio \
  -nographic \
  -serial mon:stdio

# ARM64 emulation on x86 host
qemu-system-aarch64 -accel tcg -M virt -cpu cortex-a72 \
  -m 2G -smp 2 \
  -bios /usr/share/edk2/aarch64/QEMU_EFI.fd \
  -drive file=arm-disk.qcow2,format=qcow2,if=virtio \
  -device virtio-net-pci,netdev=n0 \
  -netdev user,id=n0 \
  -nographic
```

---

## Machine and Accelerator

```bash
# Machine type
-machine TYPE[,prop=value,...]
-machine q35                           # Modern x86 (PCIe, AHCI)
-machine pc                            # Legacy x86 (PCI, PIIX)
-machine q35,accel=kvm                 # With accelerator inline
-machine q35,kernel-irqchip=split      # Split IRQ chip (for VT-d)
-machine q35,smm=on                    # System Management Mode (Secure Boot)
-machine microvm,x-option-roms=off     # Ultra-lightweight
-M virt                                # ARM/RISC-V virtual platform

# Accelerator
-accel kvm                             # KVM (Linux)
-accel kvm,dirty-ring-size=65536       # KVM with dirty ring (faster migration)
-accel tcg                             # Software emulation
-accel tcg,thread=multi                # Multi-threaded TCG
-accel tcg,tb-size=2048                # Translation buffer size (MiB)
-accel hvf                             # macOS Hypervisor.framework
-accel whpx                            # Windows Hypervisor Platform

# Legacy KVM shorthand
-enable-kvm                            # equivalent to -accel kvm
```

---

## CPU Configuration

```bash
# CPU model
-cpu host                              # Pass through host CPU (KVM, best perf)
-cpu max                               # Maximum features (TCG or KVM)
-cpu qemu64                            # Default QEMU CPU model
-cpu Skylake-Server-v4                  # Specific named model
-cpu EPYC-Milan                        # AMD EPYC model

# CPU with feature flags
-cpu host,+vmx                         # Enable nested virtualization
-cpu host,-aes                         # Disable AES-NI
-cpu host,+avx2,+avx512f              # Enable AVX extensions
-cpu host,host-phys-bits=on            # Expose real physical address bits
-cpu host,migratable=on                # Only use migratable features
-cpu host,hv-relaxed,hv-vapic,hv-spinlocks=0x1FFF   # Hyper-V enlightenments

# List available CPU models
-cpu help

# SMP topology
-smp N                                 # N vCPUs, auto topology
-smp 8,sockets=1,cores=4,threads=2    # Explicit topology
-smp 4,sockets=2,dies=1,cores=2,threads=1  # Multi-socket
-smp 4,maxcpus=8                       # CPU hotplug (start with 4, max 8)

# NUMA topology
-smp 8 \
-numa node,nodeid=0,cpus=0-3,memdev=m0 \
-numa node,nodeid=1,cpus=4-7,memdev=m1 \
-object memory-backend-ram,id=m0,size=4G \
-object memory-backend-ram,id=m1,size=4G \
-numa dist,src=0,dst=1,val=20
```

---

## Memory

```bash
# Basic memory
-m 4G                                  # 4 GiB RAM
-m 4096M                               # Same, in MiB
-m 4G,slots=4,maxmem=16G              # Memory hotplug support

# Hugepages
-m 4G \
-object memory-backend-file,id=mem0,size=4G,mem-path=/dev/hugepages,share=on \
-numa node,memdev=mem0

# memfd-backed (shared, for virtiofs/vhost-user)
-object memory-backend-memfd,id=mem0,size=4G,share=on \
-numa node,memdev=mem0

# Per-NUMA-node hugepages
-object memory-backend-file,id=m0,size=2G,mem-path=/dev/hugepages-1G,prealloc=on \
-object memory-backend-file,id=m1,size=2G,mem-path=/dev/hugepages-2M,prealloc=on \
-numa node,nodeid=0,memdev=m0 \
-numa node,nodeid=1,memdev=m1

# Memory preallocation (avoid page faults at runtime)
-object memory-backend-ram,id=m0,size=4G,prealloc=on,prealloc-threads=4
```

---

## Storage (Drives and Block Devices)

```bash
# Modern syntax: -blockdev + -device (preferred)
-blockdev driver=file,node-name=disk0-file,filename=/path/to/disk.qcow2 \
-blockdev driver=qcow2,node-name=disk0,file=disk0-file \
-device virtio-blk-pci,drive=disk0

# Legacy syntax: -drive (simpler, still widely used)
-drive file=disk.qcow2,format=qcow2,if=virtio
-drive file=disk.qcow2,format=qcow2,if=virtio,cache=none,aio=native
-drive file=disk.raw,format=raw,if=virtio,cache=none,aio=io_uring

# IDE disk (legacy guest OS)
-drive file=disk.qcow2,format=qcow2,if=ide

# SCSI disk (via virtio-scsi)
-device virtio-scsi-pci,id=scsi0 \
-drive file=disk.qcow2,format=qcow2,if=none,id=drv0 \
-device scsi-hd,drive=drv0,bus=scsi0.0

# Multiple virtio-scsi disks with I/O threads
-object iothread,id=iot0 \
-device virtio-scsi-pci,id=scsi0,iothread=iot0,num_queues=4 \
-drive file=disk1.qcow2,format=qcow2,if=none,id=d1,cache=none,aio=native \
-device scsi-hd,drive=d1,bus=scsi0.0 \
-drive file=disk2.qcow2,format=qcow2,if=none,id=d2,cache=none,aio=native \
-device scsi-hd,drive=d2,bus=scsi0.0

# CD-ROM
-cdrom image.iso
# or explicitly:
-drive file=image.iso,media=cdrom,if=ide,readonly=on

# Block device passthrough (raw disk/partition)
-drive file=/dev/sdb,format=raw,if=virtio,cache=none,aio=native

# Network block devices
# NBD
-drive file=nbd://server:10809/export,format=raw,if=virtio
# Ceph RBD
-drive file=rbd:pool/image:conf=/etc/ceph/ceph.conf,format=raw,if=virtio
# iSCSI
-drive file=iscsi://server/iqn.2024-01.com.example:storage/0,format=raw,if=virtio
# SSH/SFTP
-drive file=ssh://user@server/path/to/disk.qcow2,format=qcow2,if=virtio
# HTTP (read-only)
-drive file=https://example.com/disk.qcow2,format=qcow2,if=virtio,readonly=on

# Floppy
-drive file=floppy.img,format=raw,if=floppy

# pflash (UEFI firmware)
-drive if=pflash,format=raw,readonly=on,file=OVMF_CODE.fd \
-drive if=pflash,format=raw,file=OVMF_VARS.fd

# Drive properties
#   cache=none|writeback|writethrough|unsafe|directsync
#   aio=threads|native|io_uring
#   discard=unmap|ignore
#   detect-zeroes=off|on|unmap
#   throttling.iops-total=1000
#   throttling.bps-total=104857600    (100 MB/s)

# I/O throttling
-drive file=disk.qcow2,format=qcow2,if=virtio,\
throttling.iops-total=2000,\
throttling.bps-total=209715200,\
throttling.iops-total-max=5000,\
throttling.bps-total-max=524288000

# Shared throttle group
-object throttle-group,id=tg0,\
x-iops-total=2000,x-bps-total=209715200 \
-drive file=disk1.qcow2,format=qcow2,if=none,id=d1,throttle-group=tg0 \
-drive file=disk2.qcow2,format=qcow2,if=none,id=d2,throttle-group=tg0
```

### Cache and I/O Mode Summary

| Cache | Write Behavior | Read Cache | Data Safety | Performance |
|-------|---------------|------------|-------------|-------------|
| `none` | O_DIRECT | No | Safe | Best (with `aio=native`) |
| `writeback` | Host page cache | Yes | flush on fsync | Good |
| `writethrough` | Immediate write | Yes | Safest | Moderate |
| `unsafe` | No fsync | Yes | None | Fastest (test only) |
| `directsync` | O_DIRECT + O_SYNC | No | Safest | Slowest |

---

## Networking

```bash
# User-mode networking (NAT, no root needed)
-netdev user,id=n0 -device virtio-net-pci,netdev=n0
-netdev user,id=n0,hostfwd=tcp::2222-:22,hostfwd=tcp::8080-:80

# TAP networking (bridged, requires root)
-netdev tap,id=n0,ifname=tap0,script=no,downscript=no \
-device virtio-net-pci,netdev=n0,mac=52:54:00:aa:bb:cc

# TAP with bridge helper (auto-bridge, less privilege)
-netdev tap,id=n0,helper=/usr/lib/qemu/qemu-bridge-helper \
-device virtio-net-pci,netdev=n0

# vhost-net (kernel offload for tap)
-netdev tap,id=n0,ifname=tap0,vhost=on,script=no \
-device virtio-net-pci,netdev=n0

# Multi-queue networking
-netdev tap,id=n0,ifname=tap0,vhost=on,queues=4,script=no \
-device virtio-net-pci,netdev=n0,mq=on,vectors=10

# Socket networking (connect multiple QEMUs)
# VM1: -netdev socket,id=n0,listen=:1234
# VM2: -netdev socket,id=n0,connect=127.0.0.1:1234

# No networking
-nic none

# Legacy shorthand (not recommended)
-net nic,model=virtio -net user,hostfwd=tcp::2222-:22

# See qemu/networking.md for full network reference
```

---

## Display and Graphics

```bash
# VNC
-display vnc=:0                        # Listen on port 5900
-display vnc=0.0.0.0:5                # Port 5905, all interfaces
-display vnc=:0,password=on            # Password protected
-display vnc=:0,tls-creds=tls0        # TLS encrypted

# SPICE
-display spice-app                     # Auto-launch SPICE client
-spice port=5930,disable-ticketing=on  # SPICE on port 5930
-spice port=5930,tls-port=5931,x509-dir=/etc/pki/qemu-spice

# SDL (local window)
-display sdl
-display sdl,gl=on                     # With OpenGL acceleration

# GTK (local window)
-display gtk
-display gtk,gl=on,zoom-to-fit=on

# EGL headless (GPU rendering without display)
-display egl-headless,rendernode=/dev/dri/renderD128

# D-Bus display
-display dbus

# No display (headless)
-display none
-nographic                             # Also redirects serial to stdio

# Video device
-device VGA                            # Standard VGA (default for pc)
-device virtio-vga                     # virtio-gpu with VGA compat
-device virtio-vga-gl,max_outputs=1   # With 3D acceleration
-device qxl-vga                        # QXL (best with SPICE)
-device virtio-gpu-pci                 # virtio-gpu (no VGA compat)
-device ramfb                          # Simple framebuffer (microvm)
-device bochs-display                  # Bochs VBE
-device none                           # No display device

# VGA memory
-device VGA,vgamem_mb=64
-device qxl-vga,ram_size=67108864,vram_size=67108864

# Multiple displays (multi-head)
-device virtio-vga,max_outputs=2
-display vnc=:0 -display vnc=:1
```

---

## Boot Configuration

```bash
# Boot order
-boot c                                # c=first hard disk
-boot d                                # d=first CD-ROM
-boot n                                # n=network (PXE)
-boot order=dc                         # CD first, then disk
-boot menu=on,splash-time=3000        # Boot menu with timeout

# Direct kernel boot (bypass bootloader)
-kernel /path/to/vmlinuz \
-initrd /path/to/initrd.img \
-append "root=/dev/vda1 console=ttyS0 quiet"

# UEFI firmware
-drive if=pflash,format=raw,readonly=on,file=OVMF_CODE.fd \
-drive if=pflash,format=raw,file=OVMF_VARS.fd

# BIOS file (custom)
-bios /path/to/bios.bin

# No default boot ROMs (faster boot)
-option-rom ""
```

---

## Serial, Parallel, and Character Devices

```bash
# Serial console
-serial stdio                          # Serial 0 → terminal
-serial mon:stdio                      # Serial 0 + monitor → terminal
-serial unix:/tmp/serial.sock,server,nowait
-serial tcp:localhost:4321,server,nowait
-serial file:/var/log/qemu-serial.log

# Redirect serial to null
-serial none

# Multiple serial ports
-serial stdio -serial file:/tmp/serial1.log

# Parallel port
-parallel /dev/parport0
-parallel none

# Chardev (modern, named backends)
-chardev stdio,id=char0 -serial chardev:char0
-chardev socket,id=char0,path=/tmp/serial.sock,server=on,wait=off
-chardev file,id=charlog,path=/var/log/serial.log
-chardev pty,id=char0                  # Allocate PTY

# No default serial/parallel
-nodefaults                            # Remove all default devices
```

---

## Monitor and Management

```bash
# HMP monitor (human-readable)
-monitor stdio                         # Monitor → terminal
-monitor unix:/tmp/monitor.sock,server,nowait
-monitor telnet:localhost:4444,server,nowait

# QMP (JSON protocol for automation)
-qmp unix:/tmp/qmp.sock,server,nowait
-qmp tcp:localhost:4445,server,nowait

# Combined serial + monitor on stdio
-serial mon:stdio

# Chardev-based monitor
-chardev socket,id=mon0,path=/tmp/monitor.sock,server=on,wait=off \
-mon chardev=mon0,mode=readline

# PID file
-pidfile /var/run/qemu-vm1.pid

# Daemonize (background)
-daemonize

# No default monitor
-nodefaults -serial none -parallel none -monitor none

# See qemu/monitor_qmp.md for monitor command reference
```

---

## Special Devices

```bash
# Watchdog
-device i6300esb -watchdog-action reset

# RNG
-object rng-random,id=rng0,filename=/dev/urandom \
-device virtio-rng-pci,rng=rng0,max-bytes=1024,period=1000

# TPM (emulated)
-chardev socket,id=chrtpm,path=/tmp/swtpm-sock \
-tpmdev emulator,id=tpm0,chardev=chrtpm \
-device tpm-crb,tpmdev=tpm0

# Balloon (dynamic memory)
-device virtio-balloon-pci

# vsock (host-guest sockets)
-device vhost-vsock-pci,guest-cid=3

# IOMMU
-device intel-iommu,intremap=on,caching-mode=on

# USB controller
-device qemu-xhci,id=usb                  # USB 3.0
-device ich9-usb-ehci1,id=usb             # USB 2.0

# USB tablet (absolute pointer, avoids mouse grab)
-device usb-tablet

# Shared filesystem (virtiofs)
-object memory-backend-memfd,id=mem,size=4G,share=on \
-numa node,memdev=mem \
-chardev socket,id=fs0,path=/tmp/virtiofs.sock \
-device vhost-user-fs-pci,chardev=fs0,tag=shared \
# Requires virtiofsd running separately

# 9p shared filesystem (simpler, slower)
-fsdev local,id=fs0,path=/shared,security_model=mapped-xattr \
-device virtio-9p-pci,fsdev=fs0,mount_tag=shared

# Guest agent channel
-chardev socket,id=ga0,path=/tmp/qga.sock,server=on,wait=off \
-device virtio-serial-pci \
-device virtserialport,chardev=ga0,name=org.qemu.guest_agent.0

# SPICE agent channel
-device virtio-serial-pci \
-device virtserialport,chardev=spicechannel0,name=com.redhat.spice.0 \
-chardev spicevmc,id=spicechannel0,name=vdagent
```

---

## PCI/USB Device Passthrough

```bash
# PCI passthrough (VFIO)
-device vfio-pci,host=01:00.0          # PCI device
-device vfio-pci,host=01:00.0,x-vga=on # GPU passthrough
-device vfio-pci,host=01:00.0,rombar=1,romfile=/path/to/vbios.rom

# Multi-function PCI device (e.g., GPU + audio)
-device vfio-pci,host=01:00.0,multifunction=on,addr=0x06.0 \
-device vfio-pci,host=01:00.1,addr=0x06.1

# USB passthrough
-device usb-host,vendorid=0x1234,productid=0x5678
-device usb-host,hostbus=1,hostaddr=5

# SCSI passthrough
-device scsi-generic,drive=scsidrv \
-drive file=/dev/sg0,if=none,id=scsidrv,format=raw
```

---

## Debugging and Tracing

```bash
# GDB server (debug guest kernel)
-gdb tcp::1234                         # Listen on port 1234
-s                                     # Shorthand for -gdb tcp::1234
-S                                     # Freeze at startup (wait for GDB)

# QEMU logging
-d cpu_reset,int,guest_errors          # Log categories
-d help                                # List all log categories
-D /tmp/qemu.log                       # Log file

# Common log categories:
#   cpu_reset    — CPU reset events
#   int          — interrupts
#   exec         — executed instructions
#   in_asm       — guest assembly
#   out_asm      — translated host assembly
#   guest_errors — guest error conditions
#   unimp        — unimplemented features
#   mmu          — MMU operations
#   op_opt       — TCG optimizations

# Tracing
-trace enable=qemu_*                   # Enable trace events by pattern
-trace events=/path/to/trace-events    # File listing events to enable
-trace file=/tmp/trace.log             # Trace output file

# Single-step mode (very slow, for debugging)
-singlestep

# Dump VM state on crash
-action panic=pause                    # Pause on triple fault
```

---

## Migration

```bash
# Source: initiate migration
# In monitor: migrate tcp:dest:4446

# Destination: listen for incoming
qemu-system-x86_64 [same options as source] \
  -incoming tcp:0:4446

# Migration via UNIX socket
# Dest: -incoming unix:/tmp/migrate.sock
# Source monitor: migrate unix:/tmp/migrate.sock

# Migration via fd (libvirt uses this)
# -incoming fd:N

# Migration via exec
# -incoming "exec:cat /tmp/vm.state"

# Deferred incoming (libvirt pattern)
-incoming defer
# Then via QMP: {"execute":"migrate-incoming","arguments":{"uri":"tcp:0:4446"}}

# Migration tuning (in monitor)
# migrate_set_speed 1G
# migrate_set_downtime 300
# migrate_set_parameter max-bandwidth 1073741824
```

---

## Miscellaneous Options

```bash
# VM name
-name "my-vm",debug-threads=on        # Thread names visible in top/htop

# UUID
-uuid a1b2c3d4-e5f6-7890-abcd-ef1234567890

# RTC / clock
-rtc base=utc                          # UTC clock (Linux)
-rtc base=localtime                    # Local time (Windows)
-rtc base=utc,clock=host,driftfix=slew # Minimal drift

# No reboot on guest shutdown
-no-reboot

# No guest shutdown (ignore ACPI shutdown)
-no-shutdown

# Restrict QEMU process (sandbox)
-sandbox on,obsolete=deny,elevateprivileges=deny,spawn=deny,resourcecontrol=deny

# Disable defaults (for minimal custom config)
-nodefaults

# Overcommit
-overcommit mem-lock=on                # Lock memory pages (no swap)
-overcommit cpu-pm=on                  # CPU power management

# seccomp sandbox
-sandbox on

# SEV (AMD Secure Encrypted Virtualization)
-machine q35,confidential-guest-support=sev0 \
-object sev-guest,id=sev0,cbitpos=47,reduced-phys-bits=1,policy=0x3

# Readahead / preallocation
-mem-prealloc                          # Preallocate all memory at start
```
