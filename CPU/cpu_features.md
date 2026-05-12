# CPU Virtualization Features

Hardware-assisted virtualization technologies and CPU features.

---

## Intel VT-x (Intel Virtualization Technology)

**Description:** Hardware virtualization extensions for Intel processors

**Documentation Links:**
- [Intel VT-x Specification](https://www.intel.com/content/www/us/en/virtualization/virtualization-technology/intel-virtualization-technology.html)
- [Software Developer Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [Linux KVM Documentation](https://www.kernel.org/doc/html/latest/virt/kvm/intel.html)

**Topics:** Hardware virtualization, VMX, EPT, VT-d

**Key Features:**
- **VMX (Virtual Machine Extensions)**: Core virtualization support
- **EPT (Extended Page Tables)**: Hardware-assisted memory virtualization
- **VT-d (Virtualization Technology for Directed I/O)**: IOMMU support
- **VT-c**: Network virtualization features
- **VPID**: Virtual processor identifiers for TLB optimization

---

## AMD-V (AMD Virtualization)

**Description:** AMD's hardware virtualization technology

**Documentation Links:**
- [AMD Virtualization](https://www.amd.com/en/technologies/virtualization)
- [AMD64 Architecture Programmer's Manual](https://www.amd.com/en/support/tech-docs)
- [Linux KVM AMD Documentation](https://www.kernel.org/doc/html/latest/virt/kvm/amd.html)

**Topics:** SVM, NPT, AMD-Vi, SEV

**Key Features:**
- **SVM (Secure Virtual Machine)**: AMD virtualization extensions
- **NPT (Nested Page Tables)**: Hardware memory virtualization
- **AMD-Vi (AMD I/O Virtualization)**: IOMMU technology
- **SEV (Secure Encrypted Virtualization)**: Memory encryption for VMs
- **SEV-ES**: Encrypted state for register protection
- **SEV-SNP**: Secure Nested Paging with integrity protection

---

## Nested Virtualization

**Description:** Running hypervisors inside virtual machines

**Documentation Links:**
- [KVM Nested Virtualization](https://www.kernel.org/doc/html/latest/virt/kvm/nested-vmx.html)
- [Red Hat Nested Virt Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/feature-support-and-limitations-in-rhel-9-virtualization_configuring-and-managing-virtualization#nested-virtualization_feature-support-and-limitations-in-rhel-9-virtualization)
- [VMware Nested ESXi](https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-esxi-host-client/GUID-8D47B84E-4A51-46BB-A684-E202BDA1D875.html)

**Topics:** L1/L2 hypervisors, nested VMX, performance

**Use Cases:**
- Development and testing environments
- Training and education
- Running Kubernetes on VMs
- Cloud provider infrastructure

---

## NUMA (Non-Uniform Memory Access)

**Description:** Memory architecture optimization for multi-socket systems

**Documentation Links:**
- [Linux NUMA Documentation](https://www.kernel.org/doc/html/latest/vm/numa.html)
- [libvirt NUMA Configuration](https://libvirt.org/formatdomain.html#cpu-numa-topology)
- [QEMU NUMA](https://qemu.readthedocs.io/en/latest/system/numa.html)

**Topics:** NUMA topology, CPU pinning, memory locality

**Tools:**
- `numactl` - NUMA control utility
- `numastat` - NUMA statistics
- `lstopo` - Display hardware topology

---

## CPU Pinning and Affinity

**Description:** Dedicating physical CPU cores to virtual machines

**Documentation Links:**
- [libvirt CPU Tuning](https://libvirt.org/formatdomain.html#cpu-tuning)
- [OpenStack CPU Pinning](https://docs.openstack.org/nova/latest/admin/cpu-topologies.html)
- [Linux CPU Affinity](https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html)

**Topics:** vcpu pinning, emulator pinning, isolcpus

**Use Cases:**
- High-performance computing
- Real-time workloads
- Latency-sensitive applications
- Database servers
