# QEMU Architecture

Comprehensive reference for QEMU's internal architecture, execution modes, and subsystems.

**Documentation Links:**
- [QEMU Documentation](https://www.qemu.org/documentation/)
- [QEMU Internals](https://qemu.readthedocs.io/en/latest/devel/index.html)
- [QEMU Wiki](https://wiki.qemu.org/Main_Page)

---

## What Is QEMU

QEMU (Quick EMUlator) is a generic, open-source machine emulator and virtualizer. It can:

1. **Full system emulation** — emulate an entire machine (CPU, memory, devices) for any architecture
2. **Hardware-accelerated virtualization** — partner with KVM/Xen/HVF for near-native speed on matching architectures
3. **User-mode emulation** — run binaries compiled for a different CPU architecture on Linux

```
┌─────────────────────────────────────────────────────────────────────┐
│ QEMU Execution Modes                                               │
│                                                                     │
│  System Emulation              User-Mode Emulation                 │
│  ┌───────────────────────┐     ┌────────────────────────────────┐  │
│  │ qemu-system-x86_64    │     │ qemu-x86_64                   │  │
│  │ qemu-system-aarch64   │     │ qemu-aarch64                  │  │
│  │ qemu-system-riscv64   │     │ qemu-riscv64                  │  │
│  │ qemu-system-ppc64     │     │ qemu-arm                      │  │
│  │ qemu-system-s390x     │     │                                │  │
│  │ qemu-system-arm       │     │ Runs single Linux binaries     │  │
│  │ qemu-system-mips      │     │ compiled for another arch      │  │
│  │                       │     │ using host kernel (no VM)       │  │
│  │ Emulates full machine │     │                                │  │
│  │ (CPU + devices + fw)  │     │ Used for cross-compilation,    │  │
│  └───────────────────────┘     │ testing, binfmt_misc           │  │
│                                └────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Accelerators

QEMU supports multiple acceleration backends that determine how guest code executes.

| Accelerator | Flag | Platform | Performance | Use Case |
|------------|------|----------|-------------|----------|
| **KVM** | `-accel kvm` | Linux | Near-native | Production virtualization |
| **Xen** | `-accel xen` | Linux (Xen dom0) | Near-native | Xen HVM guests |
| **HVF** | `-accel hvf` | macOS | Near-native | macOS virtualization |
| **WHPX** | `-accel whpx` | Windows | Near-native | Windows Hyper-V platform |
| **NVMM** | `-accel nvmm` | NetBSD | Near-native | NetBSD virtualization |
| **TCG** | `-accel tcg` | All | Slow (5-20x) | Cross-arch emulation, no KVM |

### KVM (Kernel-based Virtual Machine)

The primary production accelerator on Linux. QEMU acts as the userspace component while KVM provides the kernel-level VMX/SVM instruction handling.

```
┌────────────────────────────────────────────┐
│ Guest VM                                   │
│  ├── Guest kernel                          │
│  └── Guest applications                   │
└──────────────┬─────────────────────────────┘
               │ VM Exit (I/O, HLT, MMIO, etc.)
               ▼
┌────────────────────────────────────────────┐
│ KVM (kernel module)                        │
│  ├── kvm.ko          (common)              │
│  ├── kvm-intel.ko    (VMX)                 │
│  └── kvm-amd.ko      (SVM)                │
│                                            │
│  Handles: VM entry/exit, EPT/NPT,         │
│  interrupt injection, timer, vCPU sched    │
└──────────────┬─────────────────────────────┘
               │ ioctl(/dev/kvm)
               ▼
┌────────────────────────────────────────────┐
│ QEMU (userspace)                           │
│  ├── Device emulation                      │
│  ├── Disk I/O (block layer)                │
│  ├── Network I/O                           │
│  ├── Display (VNC/SPICE/GTK/SDL)           │
│  ├── Migration                             │
│  ├── Monitor (HMP/QMP)                     │
│  └── Management (libvirt, etc.)            │
└────────────────────────────────────────────┘
```

```bash
# Check KVM availability
ls -l /dev/kvm
lsmod | grep kvm
# kvm_intel or kvm_amd must be loaded

# Run with KVM
qemu-system-x86_64 -accel kvm ...
# or shorthand:
qemu-system-x86_64 -enable-kvm ...
```

### TCG (Tiny Code Generator)

QEMU's software-based binary translation engine. Translates guest instructions to host instructions at runtime. Used when KVM is unavailable or for cross-architecture emulation.

```
Guest instructions (e.g., ARM)
        │
        ▼
┌──────────────────┐
│ TCG Frontend     │ ← target-specific (arm/, x86/, riscv/, etc.)
│ (guest → IR)     │
└────────┬─────────┘
         │  TCG Intermediate Representation (IR)
         ▼
┌──────────────────┐
│ TCG Backend      │ ← host-specific (tcg/x86_64/, tcg/aarch64/, etc.)
│ (IR → host)      │
└────────┬─────────┘
         │  Native host code
         ▼
   Host CPU executes translated code
```

```bash
# Explicit TCG (cross-architecture emulation)
qemu-system-aarch64 -accel tcg -M virt -cpu cortex-a72 ...

# TCG with multi-threading (one host thread per vCPU)
qemu-system-x86_64 -accel tcg,thread=multi ...

# Single-threaded TCG (default, simpler but slower for SMP guests)
qemu-system-x86_64 -accel tcg,thread=single ...
```

---

## Supported Architectures

### System Emulation Targets

| Binary | Architecture | Common Machines |
|--------|-------------|-----------------|
| `qemu-system-x86_64` | x86-64 | `pc` (i440FX), `q35`, `microvm` |
| `qemu-system-i386` | x86 (32-bit) | `pc`, `q35` |
| `qemu-system-aarch64` | ARM 64-bit | `virt`, `sbsa-ref`, `raspi3b` |
| `qemu-system-arm` | ARM 32-bit | `virt`, `versatile`, `raspi2b` |
| `qemu-system-riscv64` | RISC-V 64-bit | `virt`, `sifive_u` |
| `qemu-system-riscv32` | RISC-V 32-bit | `virt`, `sifive_e` |
| `qemu-system-ppc64` | PowerPC 64-bit | `pseries`, `powernv`, `mac99` |
| `qemu-system-s390x` | IBM z/Architecture | `s390-ccw-virtio` |
| `qemu-system-mips64el` | MIPS 64-bit LE | `malta`, `loongson3-virt` |
| `qemu-system-loongarch64` | LoongArch | `virt` |
| `qemu-system-avr` | AVR (Arduino) | `arduino-mega-2560-v3` |

```bash
# List all supported machines for an architecture
qemu-system-x86_64 -machine help
qemu-system-aarch64 -machine help

# List supported CPUs
qemu-system-x86_64 -cpu help
qemu-system-aarch64 -cpu help
```

---

## Machine Types

Machine types define the chipset, buses, and default devices of the emulated platform.

### x86 Machine Types

| Type | Chipset | PCIe | IOMMU | Notes |
|------|---------|------|-------|-------|
| `pc` (i440FX) | i440FX + PIIX3 | No (PCI) | No | Legacy default, max compat |
| `q35` | ICH9 / Q35 | Yes | Yes (VT-d) | Modern, recommended for KVM |
| `microvm` | Minimal | No | No | Fast boot, minimal footprint (cloud/serverless) |

```bash
# q35 with specific version (pin for migration compatibility)
qemu-system-x86_64 -machine q35,accel=kvm

# List machine type versions
qemu-system-x86_64 -machine help | grep q35
# pc-q35-8.2, pc-q35-8.1, pc-q35-8.0, ...
# Pin to a version for stable migration: -machine pc-q35-8.2

# microvm (ultra-lightweight)
qemu-system-x86_64 -machine microvm,accel=kvm,x-option-roms=off,rtc=on \
  -no-acpi -nodefaults ...
```

### ARM Machine Types

| Type | Description | Use Case |
|------|-------------|----------|
| `virt` | Generic ARM virtual platform | KVM on ARM, general emulation |
| `sbsa-ref` | Server Base System Architecture | UEFI server emulation |
| `raspi3b` / `raspi4b` | Raspberry Pi emulation | Development, testing |

```bash
# ARM64 with KVM (on ARM host)
qemu-system-aarch64 -machine virt,accel=kvm -cpu host ...

# ARM64 with TCG (on x86 host)
qemu-system-aarch64 -machine virt -cpu cortex-a72 ...
```

---

## QEMU Internal Architecture

### Thread Model

```
┌──────────────────────────────────────────────────────────────────┐
│ QEMU Process                                                     │
│                                                                  │
│  Main Thread (event loop)                                        │
│  ├── QMP/HMP monitor                                             │
│  ├── Timer callbacks                                             │
│  ├── Character device I/O                                        │
│  └── Management operations                                       │
│                                                                  │
│  vCPU Thread 0 ─── KVM_RUN ioctl (guest execution)              │
│  vCPU Thread 1 ─── KVM_RUN ioctl                                │
│  vCPU Thread N ─── KVM_RUN ioctl                                │
│                                                                  │
│  I/O Thread 1 ── virtio-blk / virtio-scsi I/O                   │
│  I/O Thread 2 ── (optional, for parallel disk I/O)               │
│                                                                  │
│  Worker Thread Pool                                              │
│  ├── AIO (async I/O) workers                                    │
│  ├── Thread-pool I/O (when io=threads)                           │
│  └── Cryptographic operations                                    │
│                                                                  │
│  vhost-net Thread (if vhost=on) ── kernel-level net I/O          │
│                                                                  │
│  VNC/SPICE Server Thread (if graphics enabled)                   │
└──────────────────────────────────────────────────────────────────┘
```

### Big QEMU Lock (BQL)

The BQL (formerly "QEMU global mutex") serializes access to most device state. Understanding it is key to QEMU performance:

- vCPU threads release the BQL during `KVM_RUN` (guest execution)
- vCPU threads acquire the BQL on VM exits to process I/O
- The main loop thread holds the BQL when processing events
- I/O threads (`-object iothread`) bypass the BQL for virtio-blk/scsi
- `vhost-net` moves network processing to kernel, avoiding BQL entirely

**Performance implications:**
- Without I/O threads: all disk I/O serializes through the BQL
- With I/O threads: disk I/O runs in parallel, bypassing BQL
- `vhost=on` for networking: avoids BQL for network I/O

### Block Layer Architecture

```
┌───────────────────────────────────────────────────────┐
│ Guest                                                 │
│  └── virtio-blk / virtio-scsi / ide / ahci driver     │
└──────────────────────┬────────────────────────────────┘
                       │ (I/O requests)
┌──────────────────────▼────────────────────────────────┐
│ QEMU Block Layer                                      │
│                                                       │
│  BlockDriverState (BDS) chain:                        │
│  ┌─────────┐   ┌──────────┐   ┌──────────────────┐   │
│  │ Format  │──►│ Filter   │──►│ Protocol         │   │
│  │ (qcow2) │   │ (throttle│   │ (file, nbd,      │   │
│  │         │   │  copy-on │   │  rbd, gluster,   │   │
│  │         │   │  -read)  │   │  iscsi, ssh,     │   │
│  └─────────┘   └──────────┘   │  http, nvme-vfio)│   │
│                               └──────────────────┘   │
│  I/O path:                                            │
│  ├── AIO (Linux AIO / io_uring / thread pool)         │
│  ├── Coroutine-based async I/O                        │
│  └── Optional: I/O throttling, dirty bitmaps          │
└───────────────────────────────────────────────────────┘
```

**Block drivers:**

| Type | Driver | Description |
|------|--------|-------------|
| Format | `qcow2` | QEMU native, snapshots, compression, encryption |
| Format | `raw` | No metadata, direct access |
| Format | `vmdk` | VMware format |
| Format | `vdi` | VirtualBox format |
| Format | `vpc` | Hyper-V VHD format |
| Format | `luks` | LUKS encryption wrapper |
| Protocol | `file` | Local file access |
| Protocol | `host_device` | Block device passthrough |
| Protocol | `nbd` | Network Block Device |
| Protocol | `rbd` | Ceph RADOS Block Device |
| Protocol | `gluster` | GlusterFS |
| Protocol | `iscsi` | iSCSI via libiscsi |
| Protocol | `ssh` | SFTP remote access |
| Protocol | `http`/`https` | HTTP(S) remote images |
| Protocol | `nvme` | NVMe via VFIO (userspace driver) |
| Filter | `throttle` | I/O rate limiting |
| Filter | `copy-on-read` | Cache reads to local file |
| Filter | `compress` | Transparent compression |
| Filter | `mirror` | Block mirroring |

### I/O Backends

| Backend | Flag | Mechanism | Best For |
|---------|------|-----------|----------|
| Thread pool | `aio=threads` | POSIX worker threads | Compatible with all cache modes |
| Linux AIO | `aio=native` | `io_submit` / `io_getevents` | Production (requires `cache=none`) |
| io_uring | `aio=io_uring` | `io_uring_enter` | Modern Linux 5.1+, best throughput |

---

## Memory Architecture

```
┌─────────────────────────────────────────────────┐
│ Guest Physical Address Space                     │
│  0x0000_0000 ─ Low memory (below 3.5G)          │
│  0xE000_0000 ─ PCI MMIO window                  │
│  0xFEC0_0000 ─ I/O APIC                         │
│  0xFEE0_0000 ─ Local APIC                       │
│  0x1_0000_0000 ─ High memory (above 4G)         │
└──────────────────────┬──────────────────────────┘
                       │ GPA → HPA translation
                       │ (EPT/NPT with KVM, shadow page tables with TCG)
┌──────────────────────▼──────────────────────────┐
│ QEMU Memory Model                                │
│                                                  │
│  RAMBlock ── mmap'd host memory for guest RAM    │
│  ├── anonymous mmap (default)                    │
│  ├── file-backed mmap (memory-backend-file)      │
│  ├── memfd (memory-backend-memfd)                │
│  └── hugepage-backed (hugetlbfs mount)           │
│                                                  │
│  Memory Regions (MR) tree:                       │
│  ├── system_memory (root)                        │
│  │   ├── ram-below-4g                            │
│  │   ├── ram-above-4g                            │
│  │   ├── pci-mmio                                │
│  │   └── device MMIO regions                     │
│  └── system_io (root for port I/O)               │
│      ├── 0x60-0x6F (keyboard controller)         │
│      ├── 0x1F0-0x1F7 (IDE)                       │
│      └── ...                                     │
└──────────────────────────────────────────────────┘
```

### Memory Backends

```bash
# Anonymous memory (default)
-m 4G

# File-backed memory (for virtiofs shared memory, DPDK)
-object memory-backend-file,id=mem0,size=4G,mem-path=/dev/hugepages,share=on
-numa node,memdev=mem0

# memfd (recommended for shared memory without hugetlbfs mount)
-object memory-backend-memfd,id=mem0,size=4G,share=on
-numa node,memdev=mem0

# EPC memory (Intel SGX)
-object memory-backend-epc,id=epc0,size=64M
-M sgx-epc.0.memdev=epc0
```

---

## Firmware

| Firmware | Arch | Description | Typical Path |
|----------|------|-------------|--------------|
| SeaBIOS | x86 | Legacy BIOS | Built into QEMU |
| OVMF (EDK2) | x86_64 | UEFI firmware | `/usr/share/edk2/ovmf/OVMF_CODE.fd` |
| AAVMF (EDK2) | AArch64 | UEFI for ARM | `/usr/share/edk2/aarch64/QEMU_EFI.fd` |
| OpenSBI | RISC-V | SBI firmware | Built into QEMU |
| SLOF | ppc64 | Open firmware | Built into QEMU |
| U-Boot | Various | Bootloader | External |

```bash
# UEFI boot
qemu-system-x86_64 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/edk2/ovmf/OVMF_CODE.fd \
  -drive if=pflash,format=raw,file=OVMF_VARS.fd \
  ...

# UEFI with Secure Boot
qemu-system-x86_64 \
  -machine q35,smm=on \
  -global driver=cfi.pflash01,property=secure,value=on \
  -drive if=pflash,format=raw,readonly=on,file=OVMF_CODE.secboot.fd \
  -drive if=pflash,format=raw,file=OVMF_VARS.secboot.fd \
  ...

# ARM64 UEFI
qemu-system-aarch64 -machine virt -cpu cortex-a72 \
  -bios /usr/share/edk2/aarch64/QEMU_EFI.fd \
  ...
```

---

## User-Mode Emulation

Run foreign-architecture binaries directly on the host kernel without a full VM.

```bash
# Run an ARM binary on x86
qemu-aarch64 ./arm-binary

# With library path for cross-compiled libs
qemu-aarch64 -L /usr/aarch64-linux-gnu ./arm-binary

# Register with binfmt_misc (auto-run foreign binaries)
# Usually handled by qemu-user-binfmt or qemu-user-static packages

# Check registered formats
ls /proc/sys/fs/binfmt_misc/

# Common use: build ARM containers on x86
# Install: dnf install qemu-user-static
# Then:    podman run --platform linux/arm64 ubuntu:22.04 uname -m
# Output:  aarch64
```

**Use cases:**
- Cross-compilation testing without target hardware
- Running multi-architecture containers (Docker buildx, Podman)
- Debugging foreign binaries with gdb
- CI/CD for multiple architectures

---

## QEMU Object Model (QOM)

QEMU uses a type-based object system for devices, backends, and machine configuration.

```bash
# List all device types
qemu-system-x86_64 -device help

# Info about a specific device
qemu-system-x86_64 -device virtio-net-pci,help

# List object types
qemu-system-x86_64 -object help

# Common objects:
#   memory-backend-file    — file-backed RAM
#   memory-backend-memfd   — memfd-backed RAM
#   iothread               — dedicated I/O thread
#   secret                 — encrypted secret
#   tls-creds-x509         — TLS credentials
#   filter-dump            — network packet capture
#   throttle-group         — shared I/O throttle
#   rng-random             — RNG backed by /dev/(u)random
#   rng-egd                — RNG backed by entropy daemon
#   cryptodev-backend      — crypto device backend
```

---

## Installation

```bash
# Fedora/RHEL
dnf install qemu-kvm qemu-img               # minimal KVM
dnf install qemu-system-x86-core             # x86 system emulation
dnf install qemu-system-aarch64-core         # ARM64 system emulation
dnf install qemu-user-static                 # user-mode (static, for containers)
dnf install @virtualization                   # full virtualization stack

# Debian/Ubuntu
apt install qemu-system-x86 qemu-utils      # x86 + qemu-img
apt install qemu-system-arm                   # ARM
apt install qemu-user-static                  # user-mode (static)
apt install qemu-kvm                          # KVM metapackage

# Arch Linux
pacman -S qemu-full                           # everything
pacman -S qemu-base                           # system emulation only

# Build from source
git clone https://gitlab.com/qemu-project/qemu.git
cd qemu && mkdir build && cd build
../configure --target-list=x86_64-softmmu,aarch64-softmmu --enable-kvm
make -j$(nproc)
sudo make install

# Version check
qemu-system-x86_64 --version
qemu-img --version
```
