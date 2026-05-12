# Filesystems

Comprehensive reference for Linux filesystem concepts — VFS, major filesystem types, mounting, partitioning, and management.

---

## VFS (Virtual Filesystem Switch)

```
 User space:     open()  read()  write()  stat()  ...
                    │       │       │        │
 ────────────── System call boundary ──────────────
                    │       │       │        │
 VFS layer:     ┌───┴───────┴───────┴────────┴───┐
                │  VFS (Virtual Filesystem Switch)│
                │  ├── dentry cache               │
                │  ├── inode cache                 │
                │  ├── page cache                  │
                │  └── superblock operations       │
                └──┬──────────┬──────────┬────────┘
                   │          │          │
 Filesystems:   ext4       xfs       btrfs    tmpfs  nfs  ...
                   │          │          │
 Block layer:   ┌──┴──────────┴──────────┴────────┐
                │  Block I/O layer                  │
                │  ├── I/O scheduler                │
                │  ├── device mapper                │
                │  └── MD RAID                      │
                └──────────────────────────────────┘
                   │
 Devices:       /dev/sda  /dev/nvme0n1  /dev/vda  ...
```

### Key VFS Objects

| Object | Purpose |
|--------|---------|
| Superblock | Filesystem metadata (type, size, status) |
| Inode | File metadata (permissions, timestamps, pointers to data) |
| Dentry | Directory entry (name → inode mapping, cached) |
| File | Open file instance (position, access mode, fd) |

---

## Filesystem Comparison

| Feature | ext4 | XFS | Btrfs |
|---------|------|-----|-------|
| Max volume | 1 EiB | 8 EiB | 16 EiB |
| Max file | 16 TiB | 8 EiB | 16 EiB |
| Journaling | Yes (metadata + data) | Yes (metadata) | CoW (no journal) |
| Copy-on-Write | No | No (reflink yes) | Yes |
| Snapshots | No | No | Yes (subvolumes) |
| Checksums | Metadata only | Metadata only | Data + metadata |
| Compression | No | No | zlib, lzo, zstd |
| Online grow | Yes | Yes | Yes |
| Online shrink | Yes | No | Yes |
| Deduplication | No | Reflink | Online + offline |
| RAID | No (use MD/LVM) | No (use MD/LVM) | Built-in (0, 1, 5, 6, 10) |
| Default on | Debian/Ubuntu | RHEL/Fedora | openSUSE, Fedora Silverblue |
| Best for | General purpose | Large files, databases | Snapshots, desktop |

---

## Partitioning

### GPT vs MBR

| Feature | GPT | MBR |
|---------|-----|-----|
| Max partitions | 128 | 4 primary (+ extended) |
| Max disk size | 8 ZiB | 2 TiB |
| Boot mode | UEFI | BIOS (legacy) |
| Redundancy | Backup header at end | None |
| Partition table | 16+ KiB | 512 bytes |

### Partition Tools

```bash
# GPT partitioning (recommended)
gdisk /dev/sda             # interactive GPT partitioner
sgdisk -n 1:0:+512M -t 1:ef00 /dev/sda    # EFI system partition
sgdisk -n 2:0:+1G -t 2:8300 /dev/sda      # Linux filesystem
sgdisk -n 3:0:0 -t 3:8e00 /dev/sda        # Linux LVM
sgdisk -p /dev/sda                          # print table

# MBR partitioning
fdisk /dev/sda             # interactive MBR partitioner

# Both GPT and MBR
parted /dev/sda print      # show partition table
parted /dev/sda mklabel gpt
parted /dev/sda mkpart primary ext4 1MiB 100%

# List block devices
lsblk                     # tree view
lsblk -f                  # with filesystem info
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID

# Partition probe (re-read table)
partprobe /dev/sda
```

---

## Creating Filesystems

```bash
# ext4
mkfs.ext4 /dev/sda1
mkfs.ext4 -L "data" -m 1 /dev/sda1          # label, 1% reserved
mkfs.ext4 -b 4096 -i 8192 /dev/sda1          # block size, bytes-per-inode

# XFS
mkfs.xfs /dev/sda1
mkfs.xfs -L "data" -f /dev/sda1              # label, force
mkfs.xfs -b size=4096 -d agcount=4 /dev/sda1

# Btrfs
mkfs.btrfs /dev/sda1
mkfs.btrfs -L "data" -m dup -d single /dev/sda1
mkfs.btrfs /dev/sda1 /dev/sdb1               # multi-device

# Other
mkfs.vfat -F 32 /dev/sda1                    # FAT32 (EFI, USB)
mkswap /dev/sda2                               # swap

# Check filesystem type
blkid /dev/sda1
file -sL /dev/sda1
```

---

## Mounting

### mount Command

```bash
# Basic mount
mount /dev/sda1 /mnt
mount -t ext4 /dev/sda1 /mnt
mount -o rw,noatime,discard /dev/sda1 /mnt

# By UUID (preferred — stable across reboots)
mount UUID=abcd-1234 /mnt

# By label
mount LABEL=data /mnt

# Bind mount (mount directory to another location)
mount --bind /source /dest
mount --rbind /source /dest      # recursive bind

# Remount (change options)
mount -o remount,rw /mnt
mount -o remount,ro /

# Overlay mount
mount -t overlay overlay -o lowerdir=/lower,upperdir=/upper,workdir=/work /merged

# tmpfs (RAM-based)
mount -t tmpfs -o size=2G tmpfs /mnt/ramdisk

# NFS
mount -t nfs server:/export /mnt

# Show mounted filesystems
mount | column -t
findmnt                    # tree view (preferred)
findmnt -t ext4            # filter by type
findmnt /mnt               # find mount for path
```

### Unmounting

```bash
umount /mnt
umount -l /mnt             # lazy unmount (detach, cleanup when idle)
umount -f /mnt             # force (NFS)

# Find what's using a mount
fuser -mv /mnt             # processes using mountpoint
lsof +D /mnt               # open files under mountpoint
```

### /etc/fstab

```bash
# <device>                    <mountpoint>  <type>  <options>       <dump> <fsck>
UUID=abc-123                  /             ext4    defaults        1      1
UUID=def-456                  /boot         ext4    defaults        1      2
UUID=ghi-789                  /boot/efi     vfat    umask=0077      0      1
UUID=jkl-012                  /home         xfs     defaults,noatime  0    0
UUID=mno-345                  none          swap    sw              0      0
/dev/vg0/data                 /data         ext4    defaults        0      2
server:/export                /nfs          nfs     defaults,_netdev 0     0
tmpfs                         /tmp          tmpfs   size=4G,nodev,nosuid 0 0

# Options reference:
# defaults     = rw,suid,dev,exec,auto,nouser,async
# noatime      = don't update access time (performance)
# nodiratime   = don't update directory access time
# discard      = enable TRIM for SSDs
# nofail       = don't fail boot if device missing
# _netdev      = wait for network before mounting
# x-systemd.automount = mount on first access
# x-systemd.idle-timeout=60 = unmount after 60s idle
```

```bash
# Reload fstab (mount all entries)
mount -a

# Test fstab without mounting
findmnt --verify

# Generate fstab entry
blkid /dev/sda1               # get UUID
```

---

## ext4

```bash
# Tuning
tune2fs -l /dev/sda1           # show superblock info
tune2fs -m 1 /dev/sda1         # set reserved blocks to 1%
tune2fs -L "mylabel" /dev/sda1 # set label
tune2fs -c 30 /dev/sda1        # fsck after 30 mounts
tune2fs -i 90d /dev/sda1       # fsck after 90 days
tune2fs -O ^has_journal /dev/sda1  # disable journal (offline only)

# Check/repair (unmounted)
e2fsck -f /dev/sda1            # force check
e2fsck -p /dev/sda1            # auto-repair

# Resize
resize2fs /dev/sda1            # grow to fill partition
resize2fs /dev/sda1 50G        # resize to 50G

# Debug
dumpe2fs /dev/sda1             # detailed superblock + group info
debugfs /dev/sda1              # interactive debugger
```

---

## XFS

```bash
# Info
xfs_info /dev/sda1             # filesystem info (must be mounted)

# Online maintenance
xfs_growfs /mnt                # grow to fill device (online)
xfs_fsr /mnt                  # defragment (online)
xfs_fsr -v /mnt/bigfile       # defragment specific file

# Repair (unmounted)
xfs_repair /dev/sda1
xfs_repair -L /dev/sda1       # force log zeroing (data loss risk)

# Backup/restore
xfsdump -l 0 -f /backup/full.dump /mnt
xfsrestore -f /backup/full.dump /mnt/restore

# Freeze/thaw (for snapshots)
xfs_freeze -f /mnt             # freeze
xfs_freeze -u /mnt             # unfreeze

# Quota
xfs_quota -x -c 'limit bsoft=5g bhard=6g user1' /mnt
xfs_quota -x -c 'report -h' /mnt
```

---

## Btrfs

```bash
# Subvolumes (lightweight filesystem partitions)
btrfs subvolume create /mnt/@home
btrfs subvolume list /mnt
btrfs subvolume delete /mnt/@old
btrfs subvolume show /mnt/@home
btrfs subvolume set-default ID /mnt

# Snapshots
btrfs subvolume snapshot /mnt/@home /mnt/@home-snap
btrfs subvolume snapshot -r /mnt/@home /mnt/@home-snap-ro   # read-only

# Mount subvolume
mount -o subvol=@home /dev/sda1 /home
mount -o subvolid=257 /dev/sda1 /home

# Balance (redistribute data across devices)
btrfs balance start /mnt
btrfs balance start -dconvert=raid1 -mconvert=raid1 /mnt
btrfs balance status /mnt
btrfs balance cancel /mnt

# Scrub (verify checksums)
btrfs scrub start /mnt
btrfs scrub status /mnt

# Compression
mount -o compress=zstd /dev/sda1 /mnt
mount -o compress=zstd:3 /dev/sda1 /mnt    # level 3
btrfs property set /mnt/dir compression zstd

# Defragment
btrfs filesystem defragment -r /mnt

# Device management
btrfs device add /dev/sdb1 /mnt
btrfs device remove /dev/sda1 /mnt
btrfs device stats /mnt

# Filesystem info
btrfs filesystem show
btrfs filesystem df /mnt
btrfs filesystem usage /mnt

# Send/receive (incremental backup)
btrfs send /mnt/@snap-ro | btrfs receive /backup/
btrfs send -p /mnt/@snap1 /mnt/@snap2 | btrfs receive /backup/
```

---

## Special Filesystems

| Filesystem | Mount | Purpose |
|------------|-------|---------|
| procfs | `/proc` | Process and kernel information |
| sysfs | `/sys` | Kernel objects, devices, drivers |
| devtmpfs | `/dev` | Device nodes |
| tmpfs | `/tmp`, `/run` | RAM-based volatile storage |
| cgroup2 | `/sys/fs/cgroup` | Control groups |
| debugfs | `/sys/kernel/debug` | Kernel debugging |
| configfs | `/sys/kernel/config` | Kernel configuration |
| securityfs | `/sys/kernel/security` | Security modules (LSM) |
| hugetlbfs | `/dev/hugepages` | Huge page allocation |
| efivarfs | `/sys/firmware/efi/efivars` | UEFI variables |

---

## Disk Usage

```bash
# Filesystem usage
df -h                      # human-readable
df -hT                     # with filesystem type
df -i                      # inode usage

# Directory size
du -sh /var/log             # total size
du -sh /var/log/*           # per subdirectory
du -sh --max-depth=1 /      # top-level directory sizes

# ncdu (interactive)
ncdu /                      # interactive disk usage explorer

# Find large files
find / -xdev -type f -size +100M -exec ls -lh {} \;
find / -xdev -type f -size +100M -printf '%s %p\n' | sort -rn | head -20
```

---

## TRIM (SSD)

```bash
# Manual TRIM
fstrim /                   # trim root filesystem
fstrim -av                 # trim all mounted, verbose

# Continuous TRIM (mount option)
# In /etc/fstab: add "discard" option
# Note: periodic fstrim (timer) is generally preferred over continuous discard

# Enable periodic TRIM timer
systemctl enable --now fstrim.timer
systemctl list-timers fstrim*
```

---

## Swap

```bash
# Partition swap
mkswap /dev/sda2
swapon /dev/sda2
# fstab: UUID=xxx none swap sw 0 0

# File swap
dd if=/dev/zero of=/swapfile bs=1M count=4096
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
# fstab: /swapfile none swap sw 0 0

# Swapoff
swapoff /dev/sda2
swapoff -a                 # disable all swap

# Status
swapon --show
cat /proc/swaps
free -h

# Swappiness (0-200, default 60, lower = prefer RAM)
sysctl vm.swappiness=10
```

---

## Quotas

```bash
# ext4 quotas
# Mount with usrquota,grpquota
mount -o remount,usrquota,grpquota /home

# Initialize
quotacheck -cugm /home
quotaon /home

# Set limits
edquota -u username           # edit user quota
edquota -g groupname          # edit group quota
setquota -u username 5G 6G 0 0 /home   # soft hard (blocks) soft hard (inodes)

# Report
repquota -a                   # all filesystems
quota -u username             # user quota
```
