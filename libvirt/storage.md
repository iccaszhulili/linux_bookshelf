# libvirt Storage Management

Comprehensive reference for libvirt storage pools, volumes, and disk image management.

**Documentation Links:**
- [Storage Pool XML](https://libvirt.org/formatstorage.html)
- [Storage Management](https://libvirt.org/storage.html)
- [Volume Encryption](https://libvirt.org/formatstorageencryption.html)

---

## Storage Architecture

```
┌────────────────────────────────────────────────────────┐
│ libvirt Storage Management                             │
│                                                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Storage Pool (container/namespace for volumes)  │   │
│  │                                                 │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐          │   │
│  │  │ Volume  │ │ Volume  │ │ Volume  │          │   │
│  │  │ vm1.qcow2│ │ vm2.raw │ │ data.img│          │   │
│  │  └─────────┘ └─────────┘ └─────────┘          │   │
│  └─────────────────────────────────────────────────┘   │
│                                                        │
│  Pool types:                                           │
│  dir, logical, netfs, iscsi, iscsi-direct, rbd,       │
│  gluster, zfs, disk, sheepdog, vstorage, mpath         │
└────────────────────────────────────────────────────────┘
```

---

## Pool Types

### Directory Pool (dir)

The simplest pool type — a directory on a local filesystem.

```xml
<pool type='dir'>
  <name>default</name>
  <target>
    <path>/var/lib/libvirt/images</path>
    <permissions>
      <mode>0711</mode>
      <owner>0</owner>
      <group>0</group>
      <label>system_u:object_r:virt_image_t:s0</label>
    </permissions>
  </target>
</pool>
```

```bash
virsh pool-define-as default dir --target /var/lib/libvirt/images
virsh pool-build default
virsh pool-start default
virsh pool-autostart default
```

### LVM Logical Volume Pool (logical)

Uses LVM volume group. Volumes are logical volumes.

```xml
<pool type='logical'>
  <name>vg-pool</name>
  <source>
    <name>vg_vms</name>                    <!-- existing VG name -->
    <device path='/dev/sdb'/>              <!-- optional: PV devices -->
    <format type='lvm2'/>
  </source>
  <target>
    <path>/dev/vg_vms</path>
  </target>
</pool>
```

```bash
# Create the VG first
pvcreate /dev/sdb
vgcreate vg_vms /dev/sdb

# Define the pool
virsh pool-define-as vg-pool logical \
  --source-name vg_vms --target /dev/vg_vms
virsh pool-start vg-pool
virsh pool-autostart vg-pool

# Create LV volumes
virsh vol-create-as vg-pool vm1-root 20G
virsh vol-create-as vg-pool vm1-data 50G

# Thin provisioning with LVM thin pools
lvcreate -L 200G --thinpool thin_pool vg_vms
# Use thin LV in domain XML
```

**Advantages:** Near-native I/O performance, LVM snapshots, thin provisioning.
**Disadvantages:** No qcow2 features (snapshots via LVM instead), harder to move between hosts.

### NFS Pool (netfs)

Mount an NFS export and use it as a storage pool.

```xml
<pool type='netfs'>
  <name>nfs-pool</name>
  <source>
    <host name='nfs-server.example.com'/>
    <dir path='/exports/vms'/>
    <format type='nfs'/>                   <!-- or 'auto', 'glusterfs', 'cifs' -->
  </source>
  <target>
    <path>/mnt/nfs-vms</path>
    <permissions>
      <mode>0755</mode>
    </permissions>
  </target>
</pool>
```

```bash
virsh pool-define-as nfs-pool netfs \
  --source-host nfs-server.example.com \
  --source-path /exports/vms \
  --target /mnt/nfs-vms
virsh pool-build nfs-pool
virsh pool-start nfs-pool
virsh pool-autostart nfs-pool
```

**CIFS/SMB variant:**
```xml
<pool type='netfs'>
  <name>smb-pool</name>
  <source>
    <host name='smb-server'/>
    <dir path='/share/vms'/>
    <format type='cifs'/>
    <auth type='ceph' username='user'>     <!-- CIFS auth -->
      <secret uuid='...'/>
    </auth>
  </source>
  <target>
    <path>/mnt/smb-vms</path>
  </target>
</pool>
```

### iSCSI Pool

Represents an iSCSI target. Each LUN appears as a volume.

```xml
<pool type='iscsi'>
  <name>iscsi-pool</name>
  <source>
    <host name='iscsi-server.example.com' port='3260'/>
    <device path='iqn.2024-01.com.example:storage'/>
    <auth type='chap' username='myuser'>
      <secret usage='iscsi-chap-secret'/>
    </auth>
  </source>
  <target>
    <path>/dev/disk/by-path</path>
  </target>
</pool>
```

```bash
# Set up CHAP secret first
virsh secret-define /dev/stdin <<EOF
<secret ephemeral='no' private='no'>
  <usage type='iscsi'>
    <target>iscsi-chap-secret</target>
  </usage>
</secret>
EOF
virsh secret-set-value <UUID> $(echo -n 'password' | base64)

# Define pool
virsh pool-define-as iscsi-pool iscsi \
  --source-host iscsi-server.example.com \
  --source-dev iqn.2024-01.com.example:storage
virsh pool-start iscsi-pool
```

### iSCSI Direct Pool (iscsi-direct)

Uses libiscsi for direct iSCSI access (no host iSCSI initiator needed).

```xml
<pool type='iscsi-direct'>
  <name>iscsi-direct-pool</name>
  <source>
    <host name='iscsi-server.example.com' port='3260'/>
    <device path='iqn.2024-01.com.example:storage'/>
    <initiator>
      <iqn name='iqn.2024-01.com.client:initiator'/>
    </initiator>
  </source>
</pool>
```

### Ceph RBD Pool

Direct access to Ceph RADOS Block Devices.

```xml
<pool type='rbd'>
  <name>ceph-pool</name>
  <source>
    <name>libvirt-pool</name>              <!-- Ceph pool name -->
    <host name='mon1.example.com' port='6789'/>
    <host name='mon2.example.com' port='6789'/>
    <host name='mon3.example.com' port='6789'/>
    <auth type='ceph' username='libvirt'>
      <secret uuid='a1b2c3d4-e5f6-...'/>
    </auth>
  </source>
</pool>
```

```bash
# Create Ceph auth secret
virsh secret-define /dev/stdin <<EOF
<secret ephemeral='no' private='no'>
  <uuid>a1b2c3d4-e5f6-7890-abcd-ef1234567890</uuid>
  <usage type='ceph'>
    <name>client.libvirt secret</name>
  </usage>
</secret>
EOF

# Get the key from Ceph
CEPH_KEY=$(ceph auth get-key client.libvirt)
virsh secret-set-value a1b2c3d4-e5f6-7890-abcd-ef1234567890 "$CEPH_KEY"

# Define pool
virsh pool-define-as ceph-pool rbd \
  --source-host mon1:6789,mon2:6789,mon3:6789 \
  --source-name libvirt-pool \
  --auth-type ceph --auth-username libvirt \
  --secret-uuid a1b2c3d4-e5f6-7890-abcd-ef1234567890
virsh pool-start ceph-pool
virsh pool-autostart ceph-pool

# Create RBD volume
virsh vol-create-as ceph-pool vm1-root 20G --format raw
```

**Domain disk using RBD (without pool):**
```xml
<disk type='network' device='disk'>
  <driver name='qemu' type='raw' cache='none'/>
  <auth username='libvirt'>
    <secret type='ceph' uuid='a1b2c3d4-...'/>
  </auth>
  <source protocol='rbd' name='libvirt-pool/vm1-root'>
    <host name='mon1.example.com' port='6789'/>
    <host name='mon2.example.com' port='6789'/>
    <host name='mon3.example.com' port='6789'/>
  </source>
  <target dev='vda' bus='virtio'/>
</disk>
```

### GlusterFS Pool

```xml
<pool type='gluster'>
  <name>gluster-pool</name>
  <source>
    <host name='gluster-server.example.com'/>
    <name>gv0</name>                       <!-- Gluster volume name -->
    <dir path='/'/>
  </source>
</pool>
```

### ZFS Pool

```xml
<pool type='zfs'>
  <name>zfs-pool</name>
  <source>
    <name>zpool/vms</name>                 <!-- ZFS dataset -->
  </source>
  <target>
    <path>/dev/zvol/zpool/vms</path>
  </target>
</pool>
```

```bash
# Create ZFS dataset
zfs create zpool/vms

# Define pool
virsh pool-define-as zfs-pool zfs --source-name zpool/vms
virsh pool-start zfs-pool
```

### Disk Pool (whole disk partition table)

Uses a whole disk and creates volumes as partitions.

```xml
<pool type='disk'>
  <name>disk-pool</name>
  <source>
    <device path='/dev/sdc'/>
    <format type='gpt'/>                   <!-- or 'dos', 'dvh', 'mac' -->
  </source>
  <target>
    <path>/dev</path>
  </target>
</pool>
```

### Multipath Pool

Represents multipath devices.

```xml
<pool type='mpath'>
  <name>mpath-pool</name>
  <target>
    <path>/dev/mapper</path>
  </target>
</pool>
```

---

## Volume Management

### Creating Volumes

```bash
# qcow2 (most common — supports snapshots, thin provisioning)
virsh vol-create-as default vm1.qcow2 20G --format qcow2

# qcow2 with preallocation (better performance, more space used initially)
virsh vol-create-as default vm1.qcow2 20G --format qcow2 --prealloc-metadata

# raw (best I/O performance, no qcow2 features)
virsh vol-create-as default vm1.raw 20G --format raw

# Fully preallocated raw
virsh vol-create-as default vm1.raw 20G --format raw --allocation 20G

# From XML definition
virsh vol-create default vol.xml
```

**Volume XML:**
```xml
<volume type='file'>
  <name>vm1.qcow2</name>
  <capacity unit='GiB'>20</capacity>
  <allocation unit='GiB'>0</allocation>
  <target>
    <format type='qcow2'/>
    <permissions>
      <mode>0600</mode>
      <owner>107</owner>
      <group>107</group>
      <label>system_u:object_r:svirt_image_t:s0</label>
    </permissions>
    <compat>1.1</compat>
    <features>
      <lazy_refcounts/>
    </features>
  </target>
</volume>
```

**Volume with backing file (linked clone):**
```xml
<volume type='file'>
  <name>vm1-linked.qcow2</name>
  <capacity unit='GiB'>20</capacity>
  <target>
    <format type='qcow2'/>
  </target>
  <backingStore>
    <path>/var/lib/libvirt/images/base-template.qcow2</path>
    <format type='qcow2'/>
  </backingStore>
</volume>
```

### Cloning Volumes

```bash
# Full clone
virsh vol-clone --pool default template.qcow2 vm1.qcow2

# Or using qemu-img directly for more control
qemu-img create -f qcow2 -b /path/to/base.qcow2 -F qcow2 /path/to/vm1.qcow2
```

### Resizing Volumes

```bash
# Grow volume
virsh vol-resize vm1.qcow2 --pool default 40G
virsh vol-resize vm1.qcow2 --pool default +10G   # relative

# After growing, resize filesystem inside VM:
# (via guest agent or console)
# growpart /dev/vda 1       # grow partition
# resize2fs /dev/vda1       # ext4
# xfs_growfs /               # xfs
```

### Volume Upload/Download

```bash
# Download (export volume)
virsh vol-download --pool default vm1.qcow2 /backup/vm1.qcow2

# Upload (import volume)
virsh vol-upload --pool default vm1.qcow2 /backup/vm1.qcow2

# Upload with sparse detection
virsh vol-upload --pool default vm1.qcow2 /backup/vm1.qcow2 --sparse
```

---

## Disk Image Formats

| Format | Thin Prov. | Snapshots | Performance | Features |
|--------|-----------|-----------|-------------|----------|
| **qcow2** | Yes | Yes | Good | Compression, encryption, backing files |
| **raw** | No* | No | Best | Simple, highest I/O throughput |
| **vmdk** | Varies | Yes | Good | VMware compatibility |
| **vdi** | Yes | Yes | Good | VirtualBox format |
| **vpc/vhd** | Yes | No | Good | Hyper-V format |
| **qed** | Yes | No | Good | Deprecated (use qcow2) |

*Raw with fallocate/preallocation uses full space; raw on thin-provisioned storage (LVM thin, ZFS) can be thin.

### qcow2 Image Management

```bash
# Create with specific compat level and features
qemu-img create -f qcow2 -o compat=1.1,lazy_refcounts=on,preallocation=metadata \
  vm1.qcow2 20G

# Create backing file image (linked clone)
qemu-img create -f qcow2 -b base.qcow2 -F qcow2 vm1.qcow2

# Get image info
qemu-img info vm1.qcow2
qemu-img info --backing-chain vm1.qcow2

# Check image integrity
qemu-img check vm1.qcow2
qemu-img check -r all vm1.qcow2            # repair

# Convert between formats
qemu-img convert -f qcow2 -O raw vm1.qcow2 vm1.raw
qemu-img convert -f raw -O qcow2 vm1.raw vm1.qcow2
qemu-img convert -f vmdk -O qcow2 vm1.vmdk vm1.qcow2
qemu-img convert -f qcow2 -O qcow2 -c vm1.qcow2 vm1-compressed.qcow2  # compress

# Resize image
qemu-img resize vm1.qcow2 +10G
qemu-img resize vm1.qcow2 40G

# Flatten backing chain (merge all layers)
qemu-img convert -f qcow2 -O qcow2 vm1-with-backing.qcow2 vm1-flat.qcow2

# Rebase (change backing file)
qemu-img rebase -b new-base.qcow2 -F qcow2 vm1.qcow2

# Commit changes back to backing file
qemu-img commit vm1-overlay.qcow2

# Compare two images
qemu-img compare img1.qcow2 img2.qcow2

# Map allocated blocks
qemu-img map --output=json vm1.qcow2

# Measure required size for conversion
qemu-img measure -f raw -O qcow2 vm1.raw

# Bitmap operations (for incremental backup)
qemu-img bitmap --add vm1.qcow2 backup-bitmap
qemu-img bitmap --remove vm1.qcow2 backup-bitmap
```

### Encrypted Volumes (LUKS)

```xml
<!-- Volume with LUKS encryption -->
<volume type='file'>
  <name>encrypted-vm.qcow2</name>
  <capacity unit='GiB'>20</capacity>
  <target>
    <format type='qcow2'/>
  </target>
  <encryption format='luks'>
    <secret type='passphrase' uuid='secret-uuid'/>
    <cipher name='aes' size='256' mode='xts'/>
    <ivgen name='plain64' hash='sha256'/>
  </encryption>
</volume>
```

```bash
# Create LUKS secret
virsh secret-define /dev/stdin <<EOF
<secret ephemeral='no' private='yes'>
  <uuid>$(uuidgen)</uuid>
  <usage type='volume'>
    <volume>/var/lib/libvirt/images/encrypted-vm.qcow2</volume>
  </usage>
</secret>
EOF
virsh secret-set-value <UUID> $(echo -n 'encryption-password' | base64)

# Create encrypted volume
qemu-img create -f qcow2 --object secret,id=sec0,data=encryption-password \
  -o encrypt.format=luks,encrypt.key-secret=sec0 \
  /var/lib/libvirt/images/encrypted-vm.qcow2 20G
```

**Domain disk with encryption:**
```xml
<disk type='file' device='disk'>
  <driver name='qemu' type='qcow2'/>
  <source file='/var/lib/libvirt/images/encrypted-vm.qcow2'/>
  <target dev='vda' bus='virtio'/>
  <encryption format='luks'>
    <secret type='passphrase' uuid='secret-uuid'/>
  </encryption>
</disk>
```

---

## Storage Migration Patterns

### Copy disk to different pool

```bash
# Using virsh blockcopy (online)
virsh blockcopy vm1 vda /new-pool/vm1.qcow2 \
  --format qcow2 --wait --verbose --pivot

# Using vol-download/upload (offline)
virsh vol-download --pool source-pool vm1.qcow2 /tmp/vm1.qcow2
virsh vol-upload --pool dest-pool vm1.qcow2 /tmp/vm1.qcow2

# Using qemu-img (offline, with format conversion)
qemu-img convert -p -f qcow2 -O qcow2 \
  /old-pool/vm1.qcow2 /new-pool/vm1.qcow2
```

### Flatten snapshot chain

```bash
# Online (VM running) — commit all overlays into base
virsh blockcommit vm1 vda --active --wait --verbose --pivot

# Offline
qemu-img convert -f qcow2 -O qcow2 vm1-with-snapshots.qcow2 vm1-flat.qcow2
```

---

## Storage Pool Best Practices

- Use `qcow2` with `cache='none'` and `io='native'` for production
- Put VM images on XFS or ext4 (not btrfs — CoW-on-CoW causes fragmentation with qcow2)
- Enable `prealloc-metadata` for better qcow2 sequential write performance
- Use separate pools for OS disks vs. data disks
- Use LVM thin pools or ZFS for raw volumes when you want thin provisioning without qcow2
- Set appropriate SELinux labels on custom storage paths: `semanage fcontext -a -t virt_image_t '/custom/path(/.*)?'`
- Monitor pool usage with `virsh pool-info <pool>` and set alerts before it fills
- For shared storage (NFS, Ceph, iSCSI), use virtlockd or sanlock to prevent dual-write corruption
