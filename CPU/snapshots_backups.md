# VM Snapshots and Backups

Tools and technologies for VM backup and snapshot management.

---

## VM Snapshots

**Description:** Point-in-time copies of virtual machine state

**Documentation Links:**
- [libvirt Snapshots](https://libvirt.org/formatsnapshot.html)
- [QEMU Snapshots](https://wiki.qemu.org/Features/Snapshots)
- [VMware Snapshots](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vm-administration/GUID-CA948C69-7F58-4519-AEB1-739545EA94E5.html)

**Topics:** Internal snapshots, external snapshots, memory snapshots

**Snapshot Types:**
- **Internal Snapshots**: Stored within the VM disk image
- **External Snapshots**: Separate files for each snapshot
- **Memory Snapshots**: Include VM memory state
- **Disk-only Snapshots**: Only disk state, no memory
- **Live Snapshots**: Created while VM is running

---

## Backup Solutions

### Veeam Backup & Replication

**Description:** Enterprise backup for virtual environments

**Documentation Links:**
- [Veeam Documentation](https://www.veeam.com/documentation-guides-datasheets.html)
- [Veeam for VMware](https://helpcenter.veeam.com/docs/backup/vsphere/)
- [Veeam for Hyper-V](https://helpcenter.veeam.com/docs/backup/hyperv/)

**Topics:** Incremental backups, replication, instant recovery

---

### Proxmox Backup Server

**Description:** Backup solution for Proxmox VE

**Documentation Links:**
- [Proxmox Backup Server Docs](https://pbs.proxmox.com/docs/)
- [Backup and Restore](https://pve.proxmox.com/wiki/Backup_and_Restore)

**Topics:** Deduplication, encryption, incremental backups

---

### Bacula

**Description:** Open-source backup solution

**Documentation Links:**
- [Bacula Documentation](https://www.bacula.org/documentation/documentation/)
- [Bacula Main Reference](https://www.bacula.org/manuals/en/main/Main_Reference.html)

**Topics:** Enterprise backup, network backup, VM backup

---

### Restic

**Description:** Fast, secure backup program

**Documentation Links:**
- [Restic Documentation](https://restic.readthedocs.io/)
- [Restic GitHub](https://github.com/restic/restic)

**Topics:** Encrypted backups, deduplication, cloud backends

---

## Image Management

### virsh Snapshot Commands

**Documentation Links:**
- [virsh Snapshot Commands](https://libvirt.org/manpages/virsh.html#snapshot-commands)

**Common Commands:**
```bash
# Create snapshot
virsh snapshot-create-as vm1 snapshot1

# List snapshots
virsh snapshot-list vm1

# Revert to snapshot
virsh snapshot-revert vm1 snapshot1

# Delete snapshot
virsh snapshot-delete vm1 snapshot1
```

---

### QEMU Image Tools

**Documentation Links:**
- [QEMU Image Tool](https://qemu.readthedocs.io/en/latest/tools/qemu-img.html)

**Common Commands:**
```bash
# Create snapshot
qemu-img snapshot -c snapshot1 vm.qcow2

# List snapshots
qemu-img snapshot -l vm.qcow2

# Apply snapshot
qemu-img snapshot -a snapshot1 vm.qcow2

# Delete snapshot
qemu-img snapshot -d snapshot1 vm.qcow2
```

---

## Backup Best Practices

**Documentation Links:**
- [VM Backup Best Practices](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/backing-up-and-restoring-virtual-machines_configuring-and-managing-virtualization)
- [VMware Backup Guide](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vm-administration/GUID-53F65726-A23B-4CF0-A7D5-48E584B88613.html)

**Topics:** 3-2-1 rule, incremental backups, offsite storage
