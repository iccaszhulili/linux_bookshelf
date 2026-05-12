# LVM for Virtualization

Logical Volume Manager for flexible VM storage management.

---

## LVM Basics

**Description:** Linux Logical Volume Manager

**Documentation Links:**
- [LVM Documentation](https://www.kernel.org/doc/html/latest/admin-guide/device-mapper/index.html)
- [Red Hat LVM Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/)
- [LVM HOWTO](https://tldp.org/HOWTO/LVM-HOWTO/)

**Topics:** Physical volumes, volume groups, logical volumes, snapshots

**Key Concepts:**
- **PV (Physical Volume)**: Physical disk or partition
- **VG (Volume Group)**: Pool of physical volumes
- **LV (Logical Volume)**: Virtual partition from VG
- **Thin Provisioning**: Overcommit storage allocation

---

## LVM for KVM/libvirt

**Description:** Using LVM storage pools for VMs

**Documentation Links:**
- [libvirt LVM Storage](https://libvirt.org/storage.html#logical-volume-pools)
- [LVM Storage Pool](https://libvirt.org/formatstorage.html#lvm-volume-group-pool)

**Topics:** LVM storage pools, thin provisioning, snapshots

**Configuration Example:**
```xml
<pool type="logical">
  <name>vms-lvm</name>
  <source>
    <name>vg-vms</name>
  </source>
  <target>
    <path>/dev/vg-vms</path>
  </target>
</pool>
```

**Creating LVM Storage:**
```bash
# Create physical volume
pvcreate /dev/sdb

# Create volume group
vgcreate vg-vms /dev/sdb

# Create logical volume for VM
lvcreate -L 50G -n vm1-disk vg-vms

# Create thin pool
lvcreate -L 500G --thinpool thinpool vg-vms

# Create thin volume
lvcreate -V 50G --thin -n vm2-disk vg-vms/thinpool
```

---

## LVM Snapshots

**Description:** Point-in-time copies using LVM

**Documentation Links:**
- [LVM Snapshots](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/snapshot-of-logical-volumes_configuring-and-managing-logical-volumes)
- [Thin Snapshots](https://www.kernel.org/doc/html/latest/admin-guide/device-mapper/thin-provisioning.html)

**Topics:** COW snapshots, thin snapshots, merging

**Snapshot Commands:**
```bash
# Create snapshot (traditional)
lvcreate -L 10G -s -n vm1-snap /dev/vg-vms/vm1-disk

# Create thin snapshot
lvcreate -s -n vm2-snap vg-vms/vm2-disk

# List snapshots
lvs vg-vms

# Remove snapshot
lvremove /dev/vg-vms/vm1-snap

# Merge snapshot (revert)
lvconvert --merge /dev/vg-vms/vm1-snap
```

---

## Thin Provisioning

**Description:** Allocate storage on-demand

**Documentation Links:**
- [Thin Provisioning Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/creating-and-managing-thin-provisioned-volumes_configuring-and-managing-logical-volumes)
- [Device Mapper Thin](https://www.kernel.org/doc/html/latest/admin-guide/device-mapper/thin-provisioning.html)

**Topics:** Overprovisioning, thin pools, monitoring

**Benefits:**
- Storage overcommitment
- Fast snapshot creation
- Efficient space utilization
- Copy-on-write performance

---

## LVM Caching

**Description:** Use SSDs to cache slower storage

**Documentation Links:**
- [LVM Cache](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/creating-and-managing-lvm-logical-volumes_configuring-and-managing-logical-volumes#lvm-cache_creating-and-managing-lvm-logical-volumes)
- [dm-cache Documentation](https://www.kernel.org/doc/html/latest/admin-guide/device-mapper/cache.html)

**Topics:** SSD caching, writeback, writethrough

**Cache Configuration:**
```bash
# Create cache pool on SSD
lvcreate -L 100G -n cachepool vg-vms /dev/nvme0n1

# Convert to cache pool
lvconvert --type cache-pool vg-vms/cachepool

# Add cache to existing LV
lvconvert --type cache --cachepool vg-vms/cachepool vg-vms/vm1-disk
```

---

## LVM RAID

**Description:** Software RAID with LVM

**Documentation Links:**
- [LVM RAID](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/assembly_configure-mange-raid-configuring-and-managing-logical-volumes)

**Topics:** RAID 0, RAID 1, RAID 5, RAID 6, RAID 10

**RAID Commands:**
```bash
# Create RAID1 LV
lvcreate --type raid1 -m 1 -L 100G -n vm-raid1 vg-vms

# Create RAID10 LV
lvcreate --type raid10 -i 2 -m 1 -L 500G -n vm-raid10 vg-vms

# Check RAID status
lvs -a -o +devices,raid_sync_action
```
