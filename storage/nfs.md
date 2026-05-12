# NFS for Virtualization

Network File System for shared VM storage.

---

## NFS (Network File System)

**Description:** Distributed file system protocol for shared storage

**Documentation Links:**
- [Linux NFS Documentation](https://www.kernel.org/doc/html/latest/filesystems/nfs/)
- [NFS Wiki](https://linux-nfs.org/wiki/index.php/Main_Page)
- [Red Hat NFS Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_file_systems/exporting-nfs-shares_managing-file-systems)

**Topics:** NFSv3, NFSv4, NFS for VMs, performance tuning

---

## NFS for KVM/libvirt

**Description:** Using NFS storage pools with libvirt

**Documentation Links:**
- [libvirt Storage Pools](https://libvirt.org/storage.html)
- [NFS Storage Pool](https://libvirt.org/formatstorage.html#storage-pool-nfs)
- [KVM NFS Setup](https://www.linux-kvm.org/page/HOWTO1)

**Topics:** NFS storage pools, VM images on NFS, live migration

**Configuration Example:**
```xml
<pool type="netfs">
  <name>nfs-pool</name>
  <source>
    <host name="nfs-server.example.com"/>
    <dir path="/export/vms"/>
    <format type="nfs"/>
  </source>
  <target>
    <path>/var/lib/libvirt/images/nfs</path>
  </target>
</pool>
```

---

## NFS for VMware

**Description:** NFS datastores in VMware environments

**Documentation Links:**
- [VMware NFS Datastores](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-storage/GUID-1ECA1B75-A4E1-4F1D-B91C-C7BDF4DD2443.html)
- [NFS Best Practices](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-storage/GUID-8A929FE4-1207-4CC5-A086-7016D73C328F.html)

**Topics:** NFS 3.0, NFS 4.1, vaai, storage DRS

---

## NFS Performance Tuning

**Description:** Optimizing NFS for virtualization workloads

**Documentation Links:**
- [NFS Performance](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_file_systems/mounting-nfs-shares_managing-file-systems#nfs-performance-tuning_mounting-nfs-shares)
- [NFS Best Practices](https://wiki.linux-nfs.org/wiki/index.php/Performance)

**Topics:** Mount options, rsize/wsize, async vs sync, caching

**Recommended Mount Options:**
```bash
# For better performance
mount -t nfs -o vers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport nfs-server:/export /mnt/nfs

# For libvirt/KVM
vers=4.2,sync,hard,intr,rsize=262144,wsize=262144
```

---

## NFS Security

**Description:** Securing NFS for virtualization

**Documentation Links:**
- [NFSv4 Security](https://linux-nfs.org/wiki/index.php/NFSv4_security)
- [Kerberos with NFS](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_file_systems/using-nfs-with-kerberos_managing-file-systems)

**Topics:** Kerberos authentication, sec=krb5, firewalling

---

## Alternatives to NFS

### SMB/CIFS for Virtualization

**Documentation Links:**
- [Samba Documentation](https://www.samba.org/samba/docs/)
- [CIFS for KVM](https://libvirt.org/storage.html)

**Topics:** SMB3, multichannel, RDMA
