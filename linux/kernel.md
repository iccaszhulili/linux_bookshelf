# Linux Kernel

Fundamentals of the Linux kernel: architecture, modules, /proc, /sys, sysctl, and kernel management.

**Documentation Links:**
- [Kernel Documentation](https://www.kernel.org/doc/html/latest/)
- [Kernel Parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)
- [sysctl Reference](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/)

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│ User Space                                                       │
│  Applications → glibc → System Call Interface                    │
└──────────────────────────┬───────────────────────────────────────┘
                           │ syscall (int 0x80 / syscall / svc)
┌──────────────────────────▼───────────────────────────────────────┐
│ Kernel Space                                                     │
│                                                                  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐ │
│  │ Process     │ │ Memory      │ │ VFS         │ │ Network   │ │
│  │ Scheduler   │ │ Management  │ │ (Virtual    │ │ Stack     │ │
│  │ (CFS/EEVDF)│ │ (VMM, slab, │ │  Filesystem │ │ (TCP/IP,  │ │
│  │            │ │  page alloc) │ │  Switch)    │ │  netfilter)│ │
│  └─────────────┘ └─────────────┘ └──────┬──────┘ └───────────┘ │
│  ┌─────────────┐ ┌─────────────┐ ┌──────▼──────┐ ┌───────────┐ │
│  │ IPC        │ │ Security    │ │ Filesystems │ │ Device    │ │
│  │ (pipes,    │ │ (SELinux,   │ │ (ext4, xfs, │ │ Drivers   │ │
│  │  sockets,  │ │  caps,      │ │  btrfs, nfs)│ │ (block,   │ │
│  │  shmem)    │ │  seccomp)   │ │             │ │  char,    │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ │  net)     │ │
│                                                   └───────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ Architecture-specific: x86, ARM, RISC-V, s390x, ppc, ...  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                           │
                     Hardware (CPU, RAM, devices)
```

The Linux kernel is **monolithic with loadable modules**: the core runs in a single address space for performance, but functionality can be extended at runtime via kernel modules (`.ko` files).

---

## Kernel Version and Information

```bash
# Kernel version
uname -r                              # 6.8.5-301.fc40.x86_64
uname -a                              # full system info
cat /proc/version

# Version components: major.minor.patch-localversion
# 6.8.5-301.fc40.x86_64
# │ │ │  │    │
# │ │ │  │    └── architecture
# │ │ │  └── distro build number
# │ │ └── patch
# │ └── minor
# └── major

# Kernel configuration (what was compiled in)
cat /boot/config-$(uname -r)
zcat /proc/config.gz                   # if CONFIG_IKCONFIG_PROC=y

# Check if a feature is compiled in
grep CONFIG_KVM /boot/config-$(uname -r)
# =y  → built into kernel
# =m  → available as loadable module
# not set → disabled

# Kernel command line (what was passed at boot)
cat /proc/cmdline
```

---

## Kernel Modules

```bash
# List loaded modules
lsmod
lsmod | grep kvm

# Module info
modinfo kvm
modinfo -p kvm                        # parameters only
modinfo -F depends kvm                # dependencies

# Load module
modprobe vfio-pci                     # load with dependencies
insmod /path/to/module.ko             # load without dependency resolution

# Unload module
modprobe -r vfio-pci                  # unload with dependencies
rmmod vfio-pci                        # direct unload

# Module parameters
modprobe kvm_intel nested=1           # load with parameter
echo 1 > /sys/module/kvm_intel/parameters/nested   # change at runtime (if writable)
cat /sys/module/kvm_intel/parameters/nested         # read current value

# Persistent module loading
echo "vfio-pci" > /etc/modules-load.d/vfio.conf

# Persistent module parameters
echo "options kvm_intel nested=1" > /etc/modprobe.d/kvm.conf

# Blacklist a module (prevent loading)
echo "blacklist nouveau" > /etc/modprobe.d/blacklist-nouveau.conf
echo "install nouveau /bin/false" >> /etc/modprobe.d/blacklist-nouveau.conf

# Rebuild initramfs after module config changes
dracut -f                              # Fedora/RHEL
update-initramfs -u                    # Debian/Ubuntu
mkinitcpio -P                          # Arch

# Module dependencies database
depmod -a                              # rebuild module dependency database

# Find module file
modinfo -F filename kvm
find /lib/modules/$(uname -r) -name 'kvm*.ko*'
```

---

## /proc Filesystem

Virtual filesystem exposing kernel and process information. Read-only for most entries; some are writable for tuning.

### System-Wide

```bash
# CPU info
cat /proc/cpuinfo                      # CPU details, flags, cache
nproc                                  # number of processing units
lscpu                                  # structured CPU info

# Memory
cat /proc/meminfo                      # detailed memory stats
free -h                                # human-readable summary

# Key meminfo fields:
# MemTotal, MemFree, MemAvailable (what apps can use)
# Buffers (raw disk cache), Cached (page cache)
# SwapTotal, SwapFree
# Dirty (waiting for writeback)
# AnonPages, Mapped, Shmem
# HugePages_Total, HugePages_Free

# Disk I/O stats
cat /proc/diskstats
cat /proc/partitions

# Network stats
cat /proc/net/dev                      # per-interface stats
cat /proc/net/tcp                      # TCP connections
cat /proc/net/udp                      # UDP sockets
cat /proc/net/arp                      # ARP table

# Filesystem mounts
cat /proc/mounts                       # current mounts
cat /proc/filesystems                  # supported filesystem types

# Kernel information
cat /proc/version
cat /proc/cmdline                      # boot parameters
cat /proc/modules                      # loaded modules (raw)
cat /proc/interrupts                   # IRQ counters per CPU
cat /proc/softirqs                     # soft IRQ counters
cat /proc/loadavg                      # 1/5/15 min load average
cat /proc/uptime                       # uptime in seconds
cat /proc/stat                         # CPU time breakdown
cat /proc/vmstat                       # virtual memory stats
cat /proc/zoneinfo                     # NUMA zone info
cat /proc/buddyinfo                    # memory fragmentation
cat /proc/slabinfo                     # kernel slab allocator
```

### Per-Process (/proc/PID)

```bash
# Process info
cat /proc/$$/status                    # process status (human-readable)
cat /proc/$$/stat                      # raw process stats
cat /proc/$$/statm                     # memory usage
cat /proc/$$/cmdline                   # command line (null-separated)
cat /proc/$$/environ                   # environment (null-separated)
cat /proc/$$/cgroup                    # cgroup membership
cat /proc/$$/maps                      # memory mappings
cat /proc/$$/smaps                     # detailed memory map
cat /proc/$$/fd/                       # open file descriptors (symlinks)
ls -l /proc/$$/fd/                     # see what files are open
cat /proc/$$/limits                    # resource limits
cat /proc/$$/io                        # I/O stats
readlink /proc/$$/exe                  # executable path
readlink /proc/$$/cwd                  # current working directory
readlink /proc/$$/root                 # root directory
cat /proc/$$/mountinfo                 # mount namespace view
cat /proc/$$/ns/                       # namespace references
cat /proc/$$/oom_score                 # OOM killer score
echo -1000 > /proc/$$/oom_score_adj    # protect from OOM killer
```

---

## /sys Filesystem (sysfs)

Exposes kernel objects, device topology, and driver parameters.

```bash
# Device classes
ls /sys/class/net/                     # network interfaces
ls /sys/class/block/                   # block devices
ls /sys/class/tty/                     # terminals

# Block device info
cat /sys/block/sda/queue/scheduler     # I/O scheduler
cat /sys/block/sda/queue/nr_requests   # queue depth
cat /sys/block/sda/size                # size in 512-byte sectors

# Change I/O scheduler
echo mq-deadline > /sys/block/sda/queue/scheduler
# Options: none, mq-deadline, bfq, kyber

# CPU topology
ls /sys/devices/system/cpu/
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/topology/core_id

# CPU frequency governor
echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
# Available: performance, powersave, ondemand, conservative, schedutil

# NUMA
ls /sys/devices/system/node/
cat /sys/devices/system/node/node0/meminfo

# PCI devices
lspci
lspci -v                              # verbose
lspci -nn                             # with vendor:device IDs
lspci -t                              # tree view
ls /sys/bus/pci/devices/

# USB devices
lsusb
lsusb -t                              # tree view
ls /sys/bus/usb/devices/

# Hugepages
cat /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Transparent hugepages
cat /sys/kernel/mm/transparent_hugepage/enabled
echo madvise > /sys/kernel/mm/transparent_hugepage/enabled
# Options: always, madvise, never

# Power management
cat /sys/power/state                   # available sleep states
cat /sys/power/mem_sleep               # suspend mode
```

---

## sysctl (Kernel Parameters)

Runtime-tunable kernel parameters via `/proc/sys/`.

```bash
# List all parameters
sysctl -a

# Read a parameter
sysctl net.ipv4.ip_forward
sysctl vm.swappiness

# Set a parameter (runtime, not persistent)
sysctl -w net.ipv4.ip_forward=1
sysctl -w vm.swappiness=10

# Persistent configuration
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.d/99-custom.conf
sysctl -p /etc/sysctl.d/99-custom.conf   # apply now
sysctl --system                           # reload all sysctl files
```

### Essential sysctl Parameters

```bash
# --- Networking ---
net.ipv4.ip_forward = 1                   # IP forwarding (routing, VMs, containers)
net.ipv6.conf.all.forwarding = 1          # IPv6 forwarding
net.ipv4.conf.all.rp_filter = 1           # reverse path filtering (anti-spoof)
net.ipv4.tcp_syncookies = 1               # SYN flood protection
net.core.somaxconn = 4096                  # max listen() backlog
net.core.netdev_max_backlog = 5000        # NIC receive queue size
net.ipv4.tcp_max_syn_backlog = 8096       # SYN queue size
net.ipv4.tcp_fin_timeout = 15             # FIN-WAIT-2 timeout
net.ipv4.tcp_keepalive_time = 600         # keepalive probe interval
net.ipv4.tcp_tw_reuse = 1                 # reuse TIME-WAIT sockets
net.ipv4.ip_local_port_range = 1024 65535 # ephemeral port range
net.core.rmem_max = 16777216              # max receive buffer
net.core.wmem_max = 16777216              # max send buffer
net.ipv4.tcp_rmem = 4096 87380 16777216   # TCP receive buffer (min/default/max)
net.ipv4.tcp_wmem = 4096 65536 16777216   # TCP send buffer
net.ipv4.tcp_congestion_control = bbr     # congestion control algorithm
net.core.default_qdisc = fq              # queueing discipline (for bbr)

# --- Memory ---
vm.swappiness = 10                        # swap tendency (0-200, lower=prefer RAM)
vm.dirty_ratio = 20                       # % RAM for dirty pages before sync
vm.dirty_background_ratio = 5             # % RAM before background writeback
vm.overcommit_memory = 0                  # 0=heuristic, 1=always, 2=never
vm.overcommit_ratio = 50                  # max commit % (when overcommit_memory=2)
vm.min_free_kbytes = 65536                # reserve for kernel
vm.vfs_cache_pressure = 100              # inode/dentry cache reclaim (lower=cache more)
vm.zone_reclaim_mode = 0                  # 0=off (NUMA, let allocator cross nodes)
vm.max_map_count = 262144                 # max memory maps (increase for many-thread apps)
vm.panic_on_oom = 0                       # 0=kill process, 1=panic

# --- Kernel ---
kernel.pid_max = 4194304                  # max PID value
kernel.threads-max = 500000               # max threads system-wide
kernel.panic = 10                         # reboot N seconds after panic (0=no reboot)
kernel.sysrq = 1                          # enable SysRq key (1=all, 0=none)
kernel.core_pattern = /tmp/core.%e.%p     # core dump location
kernel.dmesg_restrict = 1                 # restrict dmesg to root

# --- Filesystem ---
fs.file-max = 2097152                     # max open files system-wide
fs.inotify.max_user_watches = 524288      # inotify watches (IDEs, file watchers)
fs.aio-max-nr = 1048576                   # max AIO requests
```

---

## dmesg (Kernel Ring Buffer)

```bash
# View kernel messages
dmesg
dmesg -H                              # human-readable timestamps, pager
dmesg -T                              # human timestamps
dmesg -w                              # follow (watch new messages)
dmesg -l err,warn                     # filter by level
dmesg -f kern,daemon                  # filter by facility
dmesg -c                              # read and clear
dmesg --since "1 hour ago"            # time filter (systemd)

# Log levels: emerg, alert, crit, err, warn, notice, info, debug

# Common things to check
dmesg | grep -i error
dmesg | grep -i "out of memory"       # OOM kills
dmesg | grep -i iommu
dmesg | grep -iE "kvm|vfio"
dmesg | grep -i "link up\|link down"  # NIC events

# Persistent kernel logs via journald
journalctl -k                         # kernel messages
journalctl -k -b -1                   # from previous boot
journalctl -k -p err                  # kernel errors only
```

---

## Kernel Compilation (Custom Kernel)

```bash
# Install build dependencies
# Fedora:
dnf install gcc make flex bison openssl-devel elfutils-libelf-devel \
  ncurses-devel bc perl dwarves

# Debian/Ubuntu:
apt install build-essential libncurses-dev flex bison libssl-dev \
  libelf-dev bc dwarves

# Get source
# Option 1: kernel.org tarball
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.8.5.tar.xz
tar xf linux-6.8.5.tar.xz && cd linux-6.8.5

# Option 2: distro source
# Fedora: dnf download --source kernel
# Debian: apt source linux

# Configure
make menuconfig                        # ncurses UI
make xconfig                           # Qt UI
make oldconfig                         # use existing .config, prompt for new options
make olddefconfig                      # use existing, accept defaults for new
cp /boot/config-$(uname -r) .config   # start from running kernel config
make localmodconfig                    # config using only currently loaded modules

# Build
make -j$(nproc)                        # compile kernel + modules
make modules                           # compile modules only

# Install
make modules_install                   # install to /lib/modules/
make install                           # install kernel to /boot/
# Auto-runs: depmod, update-grub / grub2-mkconfig

# Cleanup
make clean                             # remove build artifacts
make mrproper                          # remove config too
```

---

## initramfs / initrd

The initial RAM filesystem loaded by the bootloader, containing drivers and scripts needed to mount the real root filesystem.

```bash
# List contents
lsinitrd /boot/initramfs-$(uname -r).img             # Fedora/RHEL (dracut)
lsinitramfs /boot/initrd.img-$(uname -r)              # Debian/Ubuntu

# Rebuild initramfs
# dracut (Fedora/RHEL):
dracut -f                                              # force rebuild current
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
dracut -f --add "lvm dm" --add-drivers "virtio_blk"   # add specific modules

# mkinitcpio (Arch):
mkinitcpio -P                                          # rebuild all presets

# update-initramfs (Debian/Ubuntu):
update-initramfs -u                                    # update current
update-initramfs -u -k all                             # update all kernels

# Common reasons to rebuild:
# - Added new kernel modules (VFIO, filesystem drivers)
# - Changed /etc/modprobe.d/ configs
# - Changed /etc/dracut.conf.d/ configs
# - Changed LVM/LUKS/RAID configuration
# - Changed /etc/crypttab
```

---

## Kernel Hardening

```bash
# Security-related sysctl
kernel.kptr_restrict = 2               # hide kernel pointers
kernel.dmesg_restrict = 1              # restrict dmesg to root
kernel.perf_event_paranoid = 3         # restrict perf
kernel.yama.ptrace_scope = 1           # restrict ptrace
kernel.unprivileged_bpf_disabled = 1   # restrict BPF
kernel.kexec_load_disabled = 1         # disable kexec
net.core.bpf_jit_harden = 2           # BPF JIT hardening

# Kernel cmdline hardening
# GRUB_CMDLINE_LINUX additions:
# init_on_alloc=1              — zero pages on allocation
# init_on_free=1               — zero pages on free
# page_alloc.shuffle=1         — randomize page allocator
# slab_nomerge                 — prevent slab merging
# pti=on                       — page table isolation (Meltdown)
# spectre_v2=on                — Spectre v2 mitigation
# spec_store_bypass_disable=on — Spectre v4
# randomize_kstack_offset=on   — kernel stack randomization
# lockdown=confidentiality     — lockdown mode (blocks kexec, /dev/mem, etc.)

# Kernel lockdown
cat /sys/kernel/security/lockdown
# Options: none, integrity, confidentiality
```

---

## SysRq (Magic System Request Key)

Emergency kernel commands via keyboard (Alt+SysRq+key) or `/proc/sysrq-trigger`.

```bash
# Enable
echo 1 > /proc/sys/kernel/sysrq       # enable all
# Or: sysctl -w kernel.sysrq=1

# Common keys:
echo b > /proc/sysrq-trigger          # reboot immediately
echo o > /proc/sysrq-trigger          # poweroff
echo s > /proc/sysrq-trigger          # sync all filesystems
echo u > /proc/sysrq-trigger          # remount all read-only
echo e > /proc/sysrq-trigger          # SIGTERM to all processes (except init)
echo i > /proc/sysrq-trigger          # SIGKILL to all processes (except init)
echo f > /proc/sysrq-trigger          # trigger OOM killer
echo t > /proc/sysrq-trigger          # dump task states
echo m > /proc/sysrq-trigger          # dump memory info
echo p > /proc/sysrq-trigger          # dump registers
echo w > /proc/sysrq-trigger          # dump blocked (D-state) tasks

# Safe reboot sequence (REISUB):
# R — unRaw (take keyboard from X)
# E — tErminate (SIGTERM all)
# I — kIll (SIGKILL all)
# S — Sync filesystems
# U — Unmount (remount read-only)
# B — reBoot
```
