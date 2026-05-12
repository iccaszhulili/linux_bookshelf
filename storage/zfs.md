# ZFS for Virtualization

ZFS filesystem for VM storage with advanced features.

---

## OpenZFS

**Description:** Advanced filesystem with volume management

**Documentation Links:**
- [OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/)
- [OpenZFS on Linux](https://zfsonlinux.org/)
- [Ubuntu ZFS Guide](https://ubuntu.com/tutorials/setup-zfs-storage-pool)

**Topics:** ZFS pools, datasets, snapshots, clones, compression

**Key Features:**
- **Data Integrity**: Checksumming and self-healing
- **Snapshots**: Instant, space-efficient snapshots
- **Clones**: Writable snapshots
- **Compression**: Built-in compression (LZ4, ZSTD)
- **Deduplication**: Block-level deduplication
- **RAID-Z**: Software RAID with parity

---

## ZFS for KVM/libvirt

**Description:** Using ZFS with virtual machines

**Documentation Links:**
- [Proxmox ZFS Guide](https://pve.proxmox.com/wiki/ZFS_on_Linux)
- [ZFS Best Practices for VMs](https://openzfs.github.io/openzfs-docs/Performance%20and%20Tuning/Workload%20Tuning.html)

**Topics:** ZFS zvols, dataset storage, ARC tuning

**ZFS Volume (zvol) for VM:**
```bash
# Create pool
zpool create tank mirror /dev/sda /dev/sdb

# Create zvol for VM disk
zfs create -V 50G tank/vm1-disk

# Zvol appears as block device
/dev/zvol/tank/vm1-disk
```

**ZFS Dataset for VM images:**
```bash
# Create dataset
zfs create tank/vms

# Set properties
zfs set compression=lz4 tank/vms
zfs set atime=off tank/vms
zfs set recordsize=64k tank/vms

# Store VM images
/tank/vms/vm1.qcow2
```

---

## ZFS Snapshots and Clones

**Description:** Fast VM backup and cloning

**Documentation Links:**
- [ZFS Snapshots](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Snapshot.html)
- [ZFS Clones](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Clone.html)

**Snapshot Commands:**
```bash
# Create snapshot
zfs snapshot tank/vm1-disk@backup1

# List snapshots
zfs list -t snapshot

# Rollback to snapshot
zfs rollback tank/vm1-disk@backup1

# Clone snapshot (creates new VM)
zfs clone tank/vm1-disk@backup1 tank/vm2-disk

# Destroy snapshot
zfs destroy tank/vm1-disk@backup1
```

---

## ZFS Send/Receive

**Description:** Replicate VMs between systems

**Documentation Links:**
- [ZFS Send/Receive](https://openzfs.github.io/openzfs-docs/man/8/zfs-send.8.html)
- [ZFS Replication](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Send%20Receive.html)

**Replication Commands:**
```bash
# Send full snapshot
zfs send tank/vm1-disk@snap1 | ssh remote zfs receive pool/vm1-disk

# Send incremental
zfs send -i tank/vm1-disk@snap1 tank/vm1-disk@snap2 | ssh remote zfs receive pool/vm1-disk

# Send with compression
zfs send tank/vm1-disk@snap1 | gzip | ssh remote "gunzip | zfs receive pool/vm1-disk"
```

---

## ZFS Performance Tuning

**Documentation Links:**
- [ZFS Performance Tuning](https://openzfs.github.io/openzfs-docs/Performance%20and%20Tuning/index.html)
- [ZFS on Linux Tuning](https://www.kernel.org/doc/html/latest/admin-guide/zfs.html)

**Topics:** ARC cache, L2ARC, ZIL, recordsize

**Tuning for VMs:**
```bash
# Set recordsize for VM workloads
zfs set recordsize=64k tank/vms          # General VMs
zfs set recordsize=16k tank/vms/db       # Database VMs

# Disable atime
zfs set atime=off tank/vms

# Enable compression
zfs set compression=lz4 tank/vms

# Set ARC size (in /etc/modprobe.d/zfs.conf)
options zfs zfs_arc_max=17179869184      # 16GB

# Add L2ARC (SSD cache)
zpool add tank cache /dev/nvme0n1

# Add ZIL device (SLOG)
zpool add tank log mirror /dev/nvme0n2 /dev/nvme0n3
```

---

## ZFS RAID Types

**Description:** ZFS redundancy options

**RAID-Z Levels:**
- **RAID-Z1**: Single parity (like RAID5)
- **RAID-Z2**: Double parity (like RAID6)
- **RAID-Z3**: Triple parity
- **Mirror**: N-way mirroring

**Creating RAID Pools:**
```bash
# RAID-Z1 (single parity)
zpool create tank raidz /dev/sda /dev/sdb /dev/sdc

# RAID-Z2 (double parity)
zpool create tank raidz2 /dev/sda /dev/sdb /dev/sdc /dev/sdd

# Mirror
zpool create tank mirror /dev/sda /dev/sdb

# Striped mirrors (RAID10)
zpool create tank mirror /dev/sda /dev/sdb mirror /dev/sdc /dev/sdd
```
