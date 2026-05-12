# iSCSI Storage

Internet Small Computer Systems Interface for block-level storage.

---

## iSCSI Overview

**Description:** IP-based storage networking protocol

**Documentation Links:**
- [Linux iSCSI Documentation](https://www.kernel.org/doc/html/latest/scsi/index.html)
- [Open-iSCSI](https://www.open-iscsi.com/)
- [Red Hat iSCSI Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_storage_devices/configuring-an-iscsi-target_managing-storage-devices)

**Topics:** iSCSI initiator, iSCSI target, LUNs, multipathing

---

## Linux iSCSI Initiator

**Description:** Connecting to iSCSI storage from Linux

**Documentation Links:**
- [open-iscsi Documentation](https://github.com/open-iscsi/open-iscsi/blob/master/README)
- [iscsiadm Man Page](https://linux.die.net/man/8/iscsiadm)

**Common Commands:**
```bash
# Discover targets
iscsiadm -m discovery -t st -p iscsi-server:3260

# Login to target
iscsiadm -m node -T iqn.2024-01.com.example:target1 -p iscsi-server -l

# List sessions
iscsiadm -m session

# Logout
iscsiadm -m node -T iqn.2024-01.com.example:target1 -u
```

---

## Linux iSCSI Target (LIO)

**Description:** Linux kernel iSCSI target implementation

**Documentation Links:**
- [LIO Target Documentation](http://linux-iscsi.org/wiki/Main_Page)
- [targetcli Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_storage_devices/configuring-an-iscsi-target_managing-storage-devices)
- [targetcli Man Page](https://linux.die.net/man/8/targetcli)

**Topics:** LIO, targetcli, backstores, ACLs

**Configuration Example:**
```bash
# Enter targetcli
targetcli

# Create backstore
/backstores/block create block1 /dev/sdb

# Create target
/iscsi create iqn.2024-01.com.example:target1

# Create LUN
/iscsi/iqn.2024-01.com.example:target1/tpg1/luns create /backstores/block/block1

# Configure ACL (allow initiator)
/iscsi/iqn.2024-01.com.example:target1/tpg1/acls create iqn.2024-01.com.example:initiator1

# Save config
saveconfig
exit
```

---

## iSCSI for KVM/libvirt

**Description:** Using iSCSI storage pools with libvirt

**Documentation Links:**
- [libvirt iSCSI Storage](https://libvirt.org/storage.html#iscsi-pools)
- [iSCSI Pool Configuration](https://libvirt.org/formatstorage.html#iscsi-pool)

**Topics:** iSCSI storage pools, direct LUN attachment

**Configuration Example:**
```xml
<pool type="iscsi">
  <name>iscsi-pool</name>
  <source>
    <host name="iscsi-server.example.com"/>
    <device path="iqn.2024-01.com.example:target1"/>
    <auth type='chap' username='myuser'>
      <secret type='iscsi' usage='libvirtiscsi'/>
    </auth>
  </source>
  <target>
    <path>/dev/disk/by-path</path>
  </target>
</pool>
```

---

## iSCSI for VMware

**Description:** iSCSI storage in VMware environments

**Documentation Links:**
- [VMware iSCSI Storage](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-storage/GUID-6887E1DD-A5E9-4667-9628-2C2961D4B665.html)
- [iSCSI Adapter Configuration](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-storage/GUID-D47E2239-07C5-4F8C-A6C1-413C5B59C7F4.html)

**Topics:** Software iSCSI, hardware iSCSI, dependent hardware iSCSI

---

## Multipathing

**Description:** Multiple paths to iSCSI storage for redundancy

**Documentation Links:**
- [Linux Device Mapper Multipath](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_device_mapper_multipath/)
- [multipathd](https://linux.die.net/man/8/multipathd)

**Topics:** DM-Multipath, path failover, load balancing

**Configuration Example:**
```bash
# /etc/multipath.conf
defaults {
    user_friendly_names yes
    path_grouping_policy multibus
    failback immediate
    no_path_retry queue
}
```

---

## iSCSI Performance Tuning

**Documentation Links:**
- [iSCSI Performance Best Practices](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_storage_devices/configuring-an-iscsi-initiator_managing-storage-devices#optimizing-iscsi-performance_configuring-an-iscsi-initiator)

**Topics:** Jumbo frames, queue depth, network tuning

**Recommended Settings:**
- Enable jumbo frames (MTU 9000)
- Increase queue depth: `node.session.queue_depth = 128`
- Dedicated network for iSCSI traffic
- Network bonding for redundancy
