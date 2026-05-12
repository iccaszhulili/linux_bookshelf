# QEMU Disk Images

Comprehensive reference for QEMU disk image formats, `qemu-img` tool, backing chains, snapshots, encryption, and NBD.

**Documentation Links:**
- [qemu-img man page](https://qemu.readthedocs.io/en/latest/tools/qemu-img.html)
- [Disk Images](https://qemu.readthedocs.io/en/latest/system/images.html)
- [qcow2 Specification](https://github.com/qemu/qemu/blob/master/docs/interop/qcow2.txt)

---

## Image Formats

| Format | Extension | Thin Prov. | Snapshots | Encryption | Compression | Perf | Notes |
|--------|-----------|-----------|-----------|------------|-------------|------|-------|
| **qcow2** | `.qcow2` | Yes | Yes | LUKS | Yes | Good | QEMU native, most features |
| **raw** | `.img`, `.raw` | No* | No | No | No | Best | Simplest, fastest I/O |
| **vmdk** | `.vmdk` | Varies | Yes | No | Yes | Good | VMware compat |
| **vdi** | `.vdi` | Yes | Yes | No | No | Good | VirtualBox compat |
| **vpc/vhd** | `.vhd` | Yes | No | No | No | Good | Hyper-V compat |
| **vhdx** | `.vhdx` | Yes | No | No | No | Good | Modern Hyper-V |
| **qed** | `.qed` | Yes | No | No | No | Good | Deprecated, use qcow2 |
| **luks** | `.luks` | No | No | LUKS | No | Good | Raw + encryption |
| **dmg** | `.dmg` | No | No | No | Yes | — | macOS image (read-only) |

*Raw on thin-provisioned storage (LVM thin, ZFS, btrfs) is effectively thin.

---

## qemu-img Command Reference

### Create Images

```bash
# Basic qcow2
qemu-img create -f qcow2 disk.qcow2 20G

# qcow2 with options
qemu-img create -f qcow2 \
  -o compat=1.1,lazy_refcounts=on,preallocation=metadata,cluster_size=65536 \
  disk.qcow2 50G

# Raw (sparse by default)
qemu-img create -f raw disk.raw 20G

# Raw fully preallocated (no sparse)
qemu-img create -f raw -o preallocation=full disk.raw 20G

# Raw with fallocate preallocation (fast, filesystem-level)
qemu-img create -f raw -o preallocation=falloc disk.raw 20G

# qcow2 with backing file (linked clone / overlay)
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 overlay.qcow2

# qcow2 with specific backing file size (overlay can be larger)
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 overlay.qcow2 100G

# VMDK
qemu-img create -f vmdk disk.vmdk 20G
qemu-img create -f vmdk -o subformat=streamOptimized disk.vmdk 20G

# qcow2 preallocation modes:
#   off       — default, sparse (allocate on write)
#   metadata  — preallocate metadata tables (best balance)
#   falloc    — fallocate space (fast, fs-level)
#   full      — write zeros to entire file (slowest, most portable)
```

### qcow2 Creation Options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| `compat` | `0.10`, `1.1` | `1.1` | qcow2 version (1.1 has lazy refcounts) |
| `cluster_size` | 512 to 2M | 65536 | Cluster size in bytes |
| `preallocation` | off/metadata/falloc/full | off | Space preallocation |
| `lazy_refcounts` | on/off | off | Faster writes, needs repair on crash |
| `extended_l2` | on/off | off | Track sub-cluster allocation (QEMU 5.2+) |
| `compression_type` | zlib/zstd | zlib | Compression algorithm |
| `data_file` | path | — | External data file (metadata separation) |
| `data_file_raw` | on/off | off | External data file is raw (no qcow2 headers) |
| `encrypt.format` | luks/aes | — | Encryption format |

### Image Information

```bash
# Basic info
qemu-img info disk.qcow2

# Output:
# image: disk.qcow2
# file format: qcow2
# virtual size: 20 GiB (21474836480 bytes)
# disk size: 1.2 GiB
# cluster_size: 65536
# Format specific information:
#     compat: 1.1
#     compression type: zlib
#     lazy refcounts: false
#     refcount bits: 16
#     corrupt: false
#     extended l2: false

# JSON output (scriptable)
qemu-img info --output=json disk.qcow2

# Show backing chain
qemu-img info --backing-chain disk.qcow2

# Map allocated regions
qemu-img map disk.qcow2
qemu-img map --output=json disk.qcow2

# Measure required size for conversion
qemu-img measure -f raw -O qcow2 disk.raw
qemu-img measure -f qcow2 -O qcow2 --size 20G    # estimate without source
```

### Image Conversion

```bash
# qcow2 → raw
qemu-img convert -f qcow2 -O raw disk.qcow2 disk.raw

# raw → qcow2
qemu-img convert -f raw -O qcow2 disk.raw disk.qcow2

# VMware → qcow2
qemu-img convert -f vmdk -O qcow2 disk.vmdk disk.qcow2

# VHD → qcow2
qemu-img convert -f vpc -O qcow2 disk.vhd disk.qcow2

# qcow2 → VMDK (for VMware)
qemu-img convert -f qcow2 -O vmdk -o subformat=streamOptimized disk.qcow2 disk.vmdk

# With compression
qemu-img convert -f qcow2 -O qcow2 -c disk.qcow2 disk-compressed.qcow2

# With progress bar
qemu-img convert -p -f raw -O qcow2 disk.raw disk.qcow2

# Sparse-aware conversion (preserve sparseness)
qemu-img convert -f qcow2 -O raw -S 4k disk.qcow2 disk.raw

# Flatten backing chain during conversion
qemu-img convert -f qcow2 -O qcow2 overlay-with-backing.qcow2 flat.qcow2

# Convert with specific target options
qemu-img convert -f raw -O qcow2 \
  -o compat=1.1,lazy_refcounts=on,preallocation=metadata \
  disk.raw disk.qcow2

# In-place conversion (modify format without copy) — limited
# Use for re-encrypting, not format change
qemu-img amend -f qcow2 -o compat=1.1,lazy_refcounts=on disk.qcow2
```

### Resize

```bash
# Grow image
qemu-img resize disk.qcow2 +10G
qemu-img resize disk.qcow2 40G        # absolute size

# Shrink image (DANGEROUS — data loss if filesystem not shrunk first)
qemu-img resize --shrink disk.qcow2 -5G
qemu-img resize --shrink disk.qcow2 15G

# After resize, inside the guest:
# 1. Grow partition: growpart /dev/vda 1
# 2. Grow filesystem:
#    ext4: resize2fs /dev/vda1
#    xfs:  xfs_growfs /
#    btrfs: btrfs filesystem resize max /
```

### Check and Repair

```bash
# Check image integrity
qemu-img check disk.qcow2

# Output:
# No errors were found on the image.
# Image end offset: 1234567890

# Check with leak detection
qemu-img check -r leaks disk.qcow2    # fix reference count leaks

# Full repair (BACKUP FIRST)
qemu-img check -r all disk.qcow2

# Check specific format
qemu-img check -f qcow2 disk.qcow2
```

### Compare

```bash
# Compare two images (byte-for-byte content comparison)
qemu-img compare img1.qcow2 img2.qcow2

# Compare with different formats
qemu-img compare -f qcow2 -F raw img.qcow2 img.raw

# Strict comparison (also compare metadata)
qemu-img compare -s img1.qcow2 img2.qcow2

# Exit codes:
# 0 — identical
# 1 — different
# 2 — error
```

---

## Backing Files and Overlays

Backing files (also called "backing chains" or "overlay images") enable copy-on-write cloning.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ base.qcow2   │◄────│ overlay1.qcow2│◄────│ overlay2.qcow2│
│ (read-only)  │     │ (changes)    │     │ (active)     │
│              │     │              │     │              │
│ Original data│     │ Δ changes    │     │ Δ changes    │
└──────────────┘     └──────────────┘     └──────────────┘
                      backing_file=        backing_file=
                      base.qcow2           overlay1.qcow2

Reads:  overlay2 → overlay1 → base (first hit wins)
Writes: always go to overlay2 (active layer)
```

### Create Overlay

```bash
# Create overlay (linked clone)
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 overlay.qcow2

# Create from template (golden image pattern)
cp base-template.qcow2 base-template.qcow2.bak   # safety
qemu-img create -f qcow2 -b base-template.qcow2 -F qcow2 vm1.qcow2
qemu-img create -f qcow2 -b base-template.qcow2 -F qcow2 vm2.qcow2
# vm1 and vm2 share the base template, only storing their own changes
```

### Rebase (Change Backing File)

```bash
# Unsafe rebase (just change pointer, no data copy)
qemu-img rebase -u -b new-base.qcow2 -F qcow2 overlay.qcow2

# Safe rebase (copy data that differs between old and new base)
qemu-img rebase -b new-base.qcow2 -F qcow2 overlay.qcow2

# Remove backing file (make standalone — copies all needed data)
qemu-img rebase -b "" overlay.qcow2
```

### Commit (Merge Overlay → Base)

```bash
# Commit overlay changes back into base
qemu-img commit overlay.qcow2
# After commit, overlay is empty — base has all data

# Commit specific file in chain
qemu-img commit -b base.qcow2 overlay2.qcow2
```

### Flatten (Merge Entire Chain)

```bash
# Convert with full chain resolution
qemu-img convert -f qcow2 -O qcow2 overlay-with-chain.qcow2 flat.qcow2
# flat.qcow2 has no backing file — all data is self-contained
```

---

## Snapshots (Internal)

Internal snapshots store point-in-time state within a single qcow2 file.

```bash
# Create snapshot
qemu-img snapshot -c snap1 disk.qcow2

# List snapshots
qemu-img snapshot -l disk.qcow2
# Output:
# Snapshot list:
# ID   TAG    VM SIZE    DATE       VM CLOCK
# 1    snap1  0 B        2024-01-15 12:30:00  00:00:00.000

# Apply/revert snapshot
qemu-img snapshot -a snap1 disk.qcow2

# Delete snapshot
qemu-img snapshot -d snap1 disk.qcow2
```

**Note:** These are disk-only snapshots. For full VM state snapshots (including memory), use the QEMU monitor `savevm`/`loadvm` commands or libvirt `virsh snapshot-create-as`.

---

## Dirty Bitmaps (Incremental Backup)

Dirty bitmaps track which clusters have been written since the bitmap was created, enabling incremental backups.

```bash
# Add a bitmap to an image
qemu-img bitmap --add disk.qcow2 backup-bitmap

# Add bitmap with specific granularity
qemu-img bitmap --add -g 65536 disk.qcow2 backup-bitmap

# List bitmaps
qemu-img info disk.qcow2
# Look for "bitmaps" in format-specific info

# Remove bitmap
qemu-img bitmap --remove disk.qcow2 backup-bitmap

# Clear bitmap (reset tracking)
qemu-img bitmap --clear disk.qcow2 backup-bitmap

# Merge bitmaps
qemu-img bitmap --merge source-bitmap -b disk.qcow2 -F qcow2 \
  disk.qcow2 target-bitmap
```

Bitmaps are primarily managed at runtime via QMP for live backup workflows.

---

## Encryption

### LUKS Encryption (Recommended)

```bash
# Create LUKS-encrypted qcow2
qemu-img create -f qcow2 \
  --object secret,id=sec0,data=my-password \
  -o encrypt.format=luks,encrypt.key-secret=sec0 \
  encrypted.qcow2 20G

# Create with specific cipher
qemu-img create -f qcow2 \
  --object secret,id=sec0,data=my-password \
  -o encrypt.format=luks,encrypt.key-secret=sec0,\
encrypt.cipher-alg=aes-256,encrypt.cipher-mode=xts,\
encrypt.hash-alg=sha256,encrypt.ivgen-alg=plain64 \
  encrypted.qcow2 20G

# Open encrypted image (for info, check, etc.)
qemu-img info --object secret,id=sec0,data=my-password \
  --image-opts driver=qcow2,file.filename=encrypted.qcow2,encrypt.key-secret=sec0

# Convert unencrypted → encrypted
qemu-img convert -f qcow2 -O qcow2 \
  --object secret,id=sec0,data=my-password \
  -o encrypt.format=luks,encrypt.key-secret=sec0 \
  plain.qcow2 encrypted.qcow2

# Convert encrypted → unencrypted
qemu-img convert \
  --object secret,id=sec0,data=my-password \
  --image-opts driver=qcow2,file.filename=encrypted.qcow2,encrypt.key-secret=sec0 \
  -O qcow2 plain.qcow2

# Use encrypted image with QEMU
qemu-system-x86_64 \
  -object secret,id=sec0,data=my-password \
  -drive file=encrypted.qcow2,format=qcow2,encrypt.key-secret=sec0 \
  ...

# Secret from file (more secure)
echo -n "my-password" > /tmp/secret.txt
qemu-img create -f qcow2 \
  --object secret,id=sec0,file=/tmp/secret.txt \
  -o encrypt.format=luks,encrypt.key-secret=sec0 \
  encrypted.qcow2 20G

# Secret from base64
qemu-img create -f qcow2 \
  --object secret,id=sec0,data=$(echo -n my-password | base64),format=base64 \
  -o encrypt.format=luks,encrypt.key-secret=sec0 \
  encrypted.qcow2 20G

# Raw LUKS format (no qcow2 layer)
qemu-img create -f luks \
  --object secret,id=sec0,data=my-password \
  -o key-secret=sec0 \
  encrypted.luks 20G
```

### Add/Change LUKS Keys

```bash
# Add a new key (slot)
qemu-img amend -f qcow2 \
  --object secret,id=sec0,data=old-password \
  --object secret,id=sec1,data=new-password \
  -o encrypt.key-secret=sec0,encrypt.new-secret=sec1,encrypt.state=active \
  encrypted.qcow2

# Remove a key
qemu-img amend -f qcow2 \
  --object secret,id=sec0,data=remaining-password \
  --object secret,id=sec1,data=password-to-remove \
  -o encrypt.key-secret=sec0,encrypt.old-secret=sec1,encrypt.state=inactive \
  encrypted.qcow2
```

---

## NBD (Network Block Device)

Export and access disk images over the network using the NBD protocol.

### qemu-nbd (Server)

```bash
# Export image via NBD (TCP)
qemu-nbd -p 10809 -f qcow2 disk.qcow2

# Export via UNIX socket
qemu-nbd -k /tmp/nbd.sock -f qcow2 disk.qcow2

# Read-only export
qemu-nbd -r -p 10809 -f qcow2 disk.qcow2

# Export specific snapshot
qemu-nbd -p 10809 -f qcow2 -l snap1 disk.qcow2

# Export with bitmap (for incremental backup)
qemu-nbd -p 10809 -f qcow2 -B backup-bitmap disk.qcow2

# Export as persistent daemon
qemu-nbd -p 10809 -f qcow2 --fork --pid-file=/tmp/nbd.pid disk.qcow2

# Disconnect
qemu-nbd -d /dev/nbd0
```

### NBD Client

```bash
# Load kernel module
modprobe nbd max_part=16

# Connect to NBD server
qemu-nbd -c /dev/nbd0 -f qcow2 disk.qcow2        # local
nbd-client server 10809 /dev/nbd0                   # remote

# Access partitions
fdisk -l /dev/nbd0
mount /dev/nbd0p1 /mnt

# Disconnect
umount /mnt
qemu-nbd -d /dev/nbd0
```

### Using NBD with QEMU

```bash
# Use NBD-exported image as disk
qemu-system-x86_64 \
  -drive file=nbd://server:10809/export,format=raw,if=virtio

# NBD over UNIX socket
qemu-system-x86_64 \
  -drive file=nbd+unix:///export?socket=/tmp/nbd.sock,format=raw,if=virtio
```

### nbdcopy / nbdinfo (libnbd tools)

```bash
# Copy from NBD to local file
nbdcopy nbd://server:10809 disk.raw

# Copy with progress
nbdcopy --progress nbd://server:10809 disk.raw

# Copy specific bitmap (dirty blocks only — incremental backup)
nbdcopy --from=nbd://server:10809 --destination-is-zero \
  nbd://server:10809 incremental.qcow2

# Get NBD server info
nbdinfo nbd://server:10809
nbdinfo --list nbd://server:10809      # list exports
nbdinfo --size nbd://server:10809
```

---

## dd-style Operations

```bash
# Write zeros to first 1MB (clear partition table)
qemu-img dd -f raw -O raw bs=1M count=1 if=/dev/zero of=disk.raw

# Convert raw to qcow2 using dd
qemu-img dd -f raw -O qcow2 if=disk.raw of=disk.qcow2

# Extract from specific offset
qemu-img dd -f qcow2 -O raw bs=512 skip=2048 count=1024 if=disk.qcow2 of=mbr.bin
```

---

## Best Practices

### Production Disk Configuration

```bash
# Create optimized production image
qemu-img create -f qcow2 \
  -o compat=1.1,lazy_refcounts=on,preallocation=metadata,cluster_size=65536 \
  prod-disk.qcow2 100G

# QEMU launch with optimal settings
qemu-system-x86_64 \
  -drive file=prod-disk.qcow2,format=qcow2,if=virtio,\
cache=none,aio=native,discard=unmap,detect-zeroes=unmap
```

### Template/Golden Image Workflow

```bash
# 1. Build base image (install OS, configure, clean up)
qemu-img create -f qcow2 base.qcow2 20G
# ... install OS, configure, sysprep ...

# 2. Compact the image
qemu-img convert -f qcow2 -O qcow2 -c base.qcow2 base-compacted.qcow2
mv base-compacted.qcow2 base.qcow2

# 3. Mark base read-only
chmod 444 base.qcow2

# 4. Create VMs as overlays
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 vm1.qcow2
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 vm2.qcow2
# Each VM only stores its changes — fast clone, space efficient
```

### Filesystem Recommendations

| Filesystem | CoW-on-CoW Issue | Recommendation |
|-----------|-----------------|----------------|
| ext4 | No | Good for qcow2 |
| XFS | No | Good for qcow2, excellent large files |
| btrfs | Yes | Disable CoW: `chattr +C /var/lib/libvirt/images/` |
| ZFS | Yes | Use raw volumes (zvol) instead of qcow2 |
