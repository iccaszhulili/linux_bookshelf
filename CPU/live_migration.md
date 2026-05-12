# Live Migration

Technologies and tools for migrating running virtual machines.

---

## KVM Live Migration

**Description:** Migrate running VMs between hosts without downtime

**Documentation Links:**
- [libvirt Migration Guide](https://libvirt.org/migration.html)
- [KVM Migration](https://www.linux-kvm.org/page/Migration)
- [Red Hat Migration Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/migrating-virtual-machines_configuring-and-managing-virtualization)

**Topics:** Live migration, offline migration, storage migration

**Migration Types:**
- **Live Migration**: Migrate running VM with minimal downtime
- **Offline Migration**: Migrate stopped VM
- **Storage Migration**: Move VM disk images between storage
- **Post-copy Migration**: Start VM on destination before full memory transfer
- **Auto-converge**: Throttle VM to ensure migration completes

---

## VMware vMotion

**Description:** VMware's live migration technology

**Documentation Links:**
- [vMotion Documentation](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vcenter-esxi-management/GUID-0540DF43-9963-4AF9-A4DB-254414DC00DA.html)
- [vMotion Requirements](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vcenter-esxi-management/GUID-25F3D08A-3BA5-4D59-938C-0996BE942FD4.html)
- [Storage vMotion](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-vcenter-esxi-management/GUID-AB266895-BAA4-4BF3-894E-47F99DC7B77F.html)

**Topics:** vMotion, Storage vMotion, Cross vCenter vMotion

**Features:**
- Live migration across hosts
- Storage vMotion for disk migration
- Cross-datacenter migration
- Enhanced vMotion Compatibility (EVC)

---

## Hyper-V Live Migration

**Description:** Microsoft's VM migration technology

**Documentation Links:**
- [Live Migration Overview](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/manage/live-migration-overview)
- [Setup Live Migration](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/deploy/set-up-hosts-for-live-migration-without-failover-clustering)
- [Storage Migration](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/manage/manage-hyper-v-minroot-2016)

**Topics:** Live Migration, Storage Migration, Shared Nothing Migration

---

## OpenStack Live Migration

**Description:** Live migration in OpenStack environments

**Documentation Links:**
- [Nova Live Migration](https://docs.openstack.org/nova/latest/admin/live-migration-usage.html)
- [Live Migration Configuration](https://docs.openstack.org/nova/latest/admin/configuration/hypervisor-kvm.html#live-migration)

**Topics:** Block migration, shared storage migration, evacuation

---

## Container Migration

**Description:** Migrating containerized workloads

**Documentation Links:**
- [CRIU (Checkpoint/Restore in Userspace)](https://criu.org/Main_Page)
- [Docker Checkpoint](https://docs.docker.com/engine/reference/commandline/checkpoint/)
- [Kubernetes Pod Migration](https://kubernetes.io/docs/concepts/scheduling-eviction/)

**Topics:** Container checkpointing, stateful migration, pod eviction
