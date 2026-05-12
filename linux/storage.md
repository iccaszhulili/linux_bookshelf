# Storage

Comprehensive reference for Linux storage — block devices, device mapper, LVM, RAID, LUKS encryption, and I/O schedulers.

---

## Block Device Stack

```
 Filesystem        ext4 / xfs / btrfs
      │
 VFS               Virtual Filesystem Switch
      │
 Block layer       I/O scheduler, merging, plugging
      │
 Device mapper     LVM, dm-crypt (LUKS), dm-raid, dm-multipath
      │
 MD RAID           Software RAID (optional, alternative to dm-raid)
      │
 SCSI / NVMe       Driver layer
      │
 Hardware          HDD / SSD / NVMe / virtio-blk / virtio-scsi
```

### Block Device Naming

| Pattern | Type |
|---------|------|
| `/dev/sd[a-z]` | SCSI/SATA/USB/virtio-scsi |
| `/dev/nvme[0-9]n[0-9]` | NVMe |
| `/dev/vd[a-z]` | virtio-blk |
| `/dev/xvd[a-z]` | Xen virtual disk |
| `/dev/hd[a-z]` | IDE (legacy) |
| `/dev/dm-[0-9]` | Device mapper |
| `/dev/md[0-9]` | MD RAID |
| `/dev/loop[0-9]` | Loop devices |

```bash
# List block devices
lsblk
lsblk -f                   # with filesystem info
lsblk -t                   # topology (alignment, min I/O)
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,UUID,MODEL,TRAN

# Block device info
blkid                       # UUID, TYPE, LABEL
blockdev --getsize64 /dev/sda    # size in bytes
blockdev --getbsz /dev/sda      # block size
blockdev --getro /dev/sda        # read-only status

# SCSI devices
lsscsi
lsscsi -s                   # with sizes

# NVMe
nvme list
nvme id-ctrl /dev/nvme0
nvme smart-log /dev/nvme0
```

---

## LVM (Logical Volume Manager)

### Architecture

```
Physical Volumes (PV)     /dev/sda1   /dev/sdb1   /dev/sdc1
         │                    │           │           │
         └────────────────────┼───────────┼───────────┘
                              │           │
Volume Groups (VG)        ┌───┴───────────┴───┐
                          │     vg_data        │
                          │  (pool of extents) │
                          └───┬───────┬───┬────┘
                              │       │   │
Logical Volumes (LV)       lv_root lv_home lv_swap
                              │       │      │
Filesystems               ext4     xfs    swap
```

### PV (Physical Volume)

```bash
# Create PV
pvcreate /dev/sda1
pvcreate /dev/sdb1 /dev/sdc1    # multiple

# Show PVs
pvs                         # summary
pvdisplay                   # detailed
pvdisplay /dev/sda1

# Remove PV
pvremove /dev/sda1

# Move data off a PV (before removal)
pvmove /dev/sda1             # move all extents to other PVs in same VG
pvmove /dev/sda1 /dev/sdb1   # move to specific PV
```

### VG (Volume Group)

```bash
# Create VG
vgcreate vg_data /dev/sda1 /dev/sdb1
vgcreate -s 32M vg_data /dev/sda1    # 32M extent size

# Show VGs
vgs
vgdisplay
vgdisplay vg_data

# Extend VG (add disk)
vgextend vg_data /dev/sdc1

# Reduce VG (remove disk — pvmove data first)
pvmove /dev/sda1
vgreduce vg_data /dev/sda1

# Rename
vgrename vg_data vg_new

# Remove
vgremove vg_data
```

### LV (Logical Volume)

```bash
# Create LV
lvcreate -L 50G -n lv_data vg_data          # fixed size
lvcreate -l 100%FREE -n lv_data vg_data      # all remaining space
lvcreate -l 50%VG -n lv_data vg_data         # 50% of VG
lvcreate -L 10G -n lv_cache vg_data /dev/ssd  # on specific PV

# Show LVs
lvs
lvdisplay
lvdisplay /dev/vg_data/lv_data

# Extend LV
lvextend -L +10G /dev/vg_data/lv_data
lvextend -l +100%FREE /dev/vg_data/lv_data
lvextend -r -L +10G /dev/vg_data/lv_data      # -r: resize filesystem too

# Reduce LV (DANGER: resize FS first!)
# For ext4:
e2fsck -f /dev/vg_data/lv_data
resize2fs /dev/vg_data/lv_data 40G
lvreduce -L 40G /dev/vg_data/lv_data
# Or use -r (auto-resize fs):
lvreduce -r -L 40G /dev/vg_data/lv_data

# Rename
lvrename vg_data lv_data lv_newname

# Remove
lvremove /dev/vg_data/lv_data

# Thin provisioning
lvcreate --type thin-pool -L 100G -n thinpool vg_data
lvcreate -V 50G --thin -n lv_thin1 vg_data/thinpool
lvcreate -V 50G --thin -n lv_thin2 vg_data/thinpool
# Can overcommit: total thin LV size > pool size
```

### LVM Snapshots

```bash
# Create snapshot (old-style, CoW)
lvcreate -s -L 5G -n lv_data_snap /dev/vg_data/lv_data

# Thin snapshot (instant, space-efficient)
lvcreate -s -n lv_data_snap /dev/vg_data/lv_thin1

# Mount snapshot
mount -o ro /dev/vg_data/lv_data_snap /mnt/snap

# Merge snapshot back (revert)
lvconvert --merge /dev/vg_data/lv_data_snap
# Takes effect on next activation (reboot if root)

# Remove snapshot
lvremove /dev/vg_data/lv_data_snap
```

### LVM Cache

```bash
# Create cache pool on SSD
lvcreate --type cache-pool -L 20G -n cachepool vg_data /dev/ssd

# Attach cache to existing LV
lvconvert --type cache --cachepool vg_data/cachepool vg_data/lv_data

# Cache modes: writeback (faster, risk), writethrough (safer)
lvconvert --type cache --cachepool vg_data/cachepool --cachemode writethrough vg_data/lv_data

# Remove cache (uncache)
lvconvert --uncache vg_data/lv_data

# Stats
lvs -o+cache_read_hits,cache_read_misses
dmsetup status vg_data-lv_data
```

---

## Software RAID (mdadm)

### RAID Levels

| Level | Min Disks | Redundancy | Capacity | Read | Write | Use Case |
|-------|:---------:|:----------:|----------|:----:|:-----:|----------|
| 0 | 2 | None | N*disk | Fast | Fast | Scratch, temp |
| 1 | 2 | Mirror | 1 disk | Fast | Normal | Boot, OS |
| 5 | 3 | 1 disk parity | (N-1)*disk | Fast | Slower | General storage |
| 6 | 4 | 2 disk parity | (N-2)*disk | Fast | Slow | Large arrays |
| 10 | 4 | Mirror+stripe | N/2*disk | Fast | Fast | Databases, VM storage |

### mdadm Commands

```bash
# Create RAID
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sda1 /dev/sdb1
mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sd[a-c]1
mdadm --create /dev/md0 --level=10 --raid-devices=4 /dev/sd[a-d]1
mdadm --create /dev/md0 --level=5 --raid-devices=3 --spare-devices=1 /dev/sd[a-d]1

# Status
cat /proc/mdstat                    # quick status
mdadm --detail /dev/md0             # detailed info
mdadm --examine /dev/sda1          # superblock info

# Save config
mdadm --detail --scan >> /etc/mdadm.conf

# Replace failed disk
mdadm /dev/md0 --fail /dev/sda1     # mark as failed
mdadm /dev/md0 --remove /dev/sda1   # remove from array
mdadm /dev/md0 --add /dev/sde1      # add replacement (auto-rebuild)

# Grow array
mdadm --grow /dev/md0 --raid-devices=4 --add /dev/sde1

# Stop/start
mdadm --stop /dev/md0
mdadm --assemble /dev/md0 /dev/sd[a-c]1
mdadm --assemble --scan                # scan and assemble all

# Scrub (check parity)
echo check > /sys/block/md0/md/sync_action
cat /sys/block/md0/md/mismatch_cnt    # should be 0
```

---

## LUKS (dm-crypt)

### Basic Encryption

```bash
# Create LUKS volume
cryptsetup luksFormat /dev/sda2
cryptsetup luksFormat --type luks2 --cipher aes-xts-plain64 --key-size 512 /dev/sda2

# Open (decrypt)
cryptsetup luksOpen /dev/sda2 encrypted_data
# Creates /dev/mapper/encrypted_data

# Create filesystem and mount
mkfs.ext4 /dev/mapper/encrypted_data
mount /dev/mapper/encrypted_data /mnt

# Close
umount /mnt
cryptsetup luksClose encrypted_data
```

### Key Management

```bash
# Add key
cryptsetup luksAddKey /dev/sda2

# Remove key
cryptsetup luksRemoveKey /dev/sda2

# Add key from file
cryptsetup luksAddKey /dev/sda2 /path/to/keyfile

# Open with keyfile
cryptsetup luksOpen --key-file /path/to/keyfile /dev/sda2 encrypted_data

# Show key slots
cryptsetup luksDump /dev/sda2

# Kill specific slot
cryptsetup luksKillSlot /dev/sda2 1

# Change key
cryptsetup luksChangeKey /dev/sda2
```

### Auto-mount at Boot

```bash
# /etc/crypttab
# <name>          <device>                <key>         <options>
encrypted_data    UUID=abc-123            none          luks
encrypted_data    UUID=abc-123            /root/keyfile luks

# Then in /etc/fstab
/dev/mapper/encrypted_data    /data    ext4    defaults    0    2
```

### LUKS2 Features

```bash
# Integrity (authenticated encryption)
cryptsetup luksFormat --type luks2 --integrity hmac-sha256 /dev/sda2

# Token management
cryptsetup token add --key-description mykey /dev/sda2
cryptsetup token export --token-id 0 /dev/sda2

# Online re-encryption
cryptsetup reencrypt /dev/sda2

# Resize
cryptsetup resize encrypted_data --size $((50*1024*1024*1024/512))
```

---

## Device Mapper

```bash
# List device mapper devices
dmsetup ls
dmsetup info
dmsetup table                # show mapping tables
dmsetup status               # runtime status
dmsetup deps                 # device dependencies

# LVM uses dm targets: linear, striped, mirror, snapshot, cache, thin
# dm-crypt: LUKS encryption
# dm-multipath: storage multipathing
```

### Multipath

```bash
# Show paths
multipath -ll                # detailed
multipathd show paths        # all paths

# Config: /etc/multipath.conf
# Key settings: path_selector, failback, no_path_retry
```

---

## I/O Schedulers

| Scheduler | Type | Best For |
|-----------|------|----------|
| `mq-deadline` | Single-queue deadline | HDD, latency-sensitive |
| `bfq` | Budget Fair Queueing | Desktop/interactive, HDD |
| `kyber` | Token-based | Fast SSD/NVMe |
| `none` | No scheduling | NVMe, VMs (host schedules) |

```bash
# Check current scheduler
cat /sys/block/sda/queue/scheduler
# [mq-deadline] kyber bfq none

# Change scheduler
echo kyber > /sys/block/sda/queue/scheduler

# Persistent (udev rule)
# /etc/udev/rules.d/60-scheduler.rules
# ACTION=="add|change", KERNEL=="sd*", ATTR{queue/scheduler}="mq-deadline"
# ACTION=="add|change", KERNEL=="nvme*", ATTR{queue/scheduler}="none"

# I/O queue parameters
cat /sys/block/sda/queue/nr_requests    # queue depth
cat /sys/block/sda/queue/read_ahead_kb  # readahead
echo 256 > /sys/block/sda/queue/read_ahead_kb
cat /sys/block/sda/queue/rotational     # 1=HDD, 0=SSD
```

---

## Loop Devices

```bash
# Create disk image
dd if=/dev/zero of=disk.img bs=1M count=1024
# or
fallocate -l 1G disk.img

# Setup loop device
losetup /dev/loop0 disk.img
losetup -f disk.img           # auto-assign first free
losetup -fP disk.img          # auto-assign + scan partitions

# List
losetup -a

# Create filesystem
mkfs.ext4 /dev/loop0
mount /dev/loop0 /mnt

# Detach
umount /mnt
losetup -d /dev/loop0
```

---

## Disk Health (SMART)

```bash
# Install
# dnf/apt install smartmontools

# Check if SMART supported
smartctl -i /dev/sda

# Health check
smartctl -H /dev/sda

# All SMART data
smartctl -a /dev/sda

# Run self-test
smartctl -t short /dev/sda     # ~2 min
smartctl -t long /dev/sda      # ~hours

# Test results
smartctl -l selftest /dev/sda

# Key attributes to watch:
# 5   Reallocated_Sector_Ct  — bad sectors remapped (>0 = concern)
# 187 Reported_Uncorrect     — uncorrectable errors
# 188 Command_Timeout        — timeout errors (cable/controller)
# 197 Current_Pending_Sector — sectors waiting to be remapped
# 198 Offline_Uncorrectable  — cannot be remapped
```

---

## Performance Testing

```bash
# Sequential read
dd if=/dev/sda of=/dev/null bs=1M count=1024 iflag=direct
hdparm -tT /dev/sda

# fio (flexible I/O tester)
# Sequential read
fio --name=seqread --rw=read --bs=1M --size=1G --numjobs=1 --runtime=30

# Random read (4K IOPS)
fio --name=randread --rw=randread --bs=4k --size=1G --numjobs=4 \
    --iodepth=32 --runtime=30 --ioengine=libaio --direct=1

# Random mixed 70/30
fio --name=mixed --rw=randrw --rwmixread=70 --bs=4k --size=1G \
    --numjobs=4 --iodepth=32 --runtime=30 --ioengine=libaio --direct=1

# Monitor I/O
iostat -xz 1               # extended stats every 1s
iotop                       # per-process I/O
```
