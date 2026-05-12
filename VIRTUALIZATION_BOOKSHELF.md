# Virtualization Documentation Bookshelf

A curated collection of public virtualization and Linux documentation for reference and learning.

Last Updated: 2026-05-12

## Table of Contents
- [Hypervisors](#hypervisors)
- [Management Tools](#management-tools)
- [**libvirt Deep Dive**](#libvirt-deep-dive)
- [**QEMU Deep Dive**](#qemu-deep-dive)
- [**Linux General Knowledge**](#linux-general-knowledge)
- [Containers](#containers)
- [Orchestration](#orchestration)
- [Cloud Virtualization](#cloud-virtualization)
- [Networking](#networking)
- [Storage](#storage)
- [Security](#security)

---

## Hypervisors

### KVM (Kernel-based Virtual Machine)
**Description:** Linux kernel virtualization infrastructure

**Documentation Links:**
- [Official Documentation](https://www.linux-kvm.org/page/Documents)
- [Kernel Documentation](https://www.kernel.org/doc/html/latest/virt/kvm/)
- [Red Hat KVM Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/)

**Topics:** Full virtualization, paravirtualization, hardware acceleration

---

### QEMU
**Description:** Generic machine emulator and virtualizer

**Documentation Links:**
- [Official Documentation](https://www.qemu.org/documentation/)
- [QEMU Wiki](https://wiki.qemu.org/Main_Page)
- [User Guide](https://qemu.readthedocs.io/en/latest/)

**Topics:** Emulation, virtualization, system emulation

**In-depth coverage:** See the [qemu/](qemu/) directory for comprehensive references.

---

### Xen
**Description:** Type-1 hypervisor for x86 virtualization

**Documentation Links:**
- [Official Documentation](https://wiki.xenproject.org/wiki/Category:Developers)
- [Admin Guide](https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview)
- [User Manual](https://xenbits.xen.org/docs/)

**Topics:** Paravirtualization, dom0, domU

---

### VirtualBox
**Description:** Oracle's x86 and AMD64/Intel64 virtualization product

**Documentation Links:**
- [Official Documentation](https://www.virtualbox.org/wiki/Documentation)
- [User Manual](https://www.virtualbox.org/manual/UserManual.html)
- [Technical Documentation](https://www.virtualbox.org/wiki/Technical_documentation)

**Topics:** Desktop virtualization, cross-platform, guest additions

---

### VMware
**Description:** Enterprise virtualization platform

**Documentation Links:**
- [VMware Documentation](https://docs.vmware.com/)
- [ESXi Documentation](https://docs.vmware.com/en/VMware-vSphere/index.html)
- [Workstation Documentation](https://docs.vmware.com/en/VMware-Workstation-Pro/index.html)

**Topics:** vSphere, ESXi, vCenter, vMotion

---

### Microsoft Hyper-V
**Description:** Windows native hypervisor

**Documentation Links:**
- [Official Documentation](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/)
- [Server Documentation](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/hyper-v-on-windows-server)
- [Virtualization TechNet](https://learn.microsoft.com/en-us/virtualization/)

**Topics:** Windows virtualization, live migration, replica

---

## Management Tools

### libvirt
**Description:** Virtualization API and management toolkit

**Documentation Links:**
- [Official Documentation](https://libvirt.org/docs.html)
- [API Reference](https://libvirt.org/html/index.html)
- [Wiki](https://wiki.libvirt.org/)

**Topics:** virsh, API, VM management

---

### virt-manager
**Description:** Desktop UI for managing VMs via libvirt

**Documentation Links:**
- [Official Site](https://virt-manager.org/)
- [Documentation](https://github.com/virt-manager/virt-manager/tree/main/man)

**Topics:** GUI management, virtual machine manager

---

### oVirt
**Description:** Open-source virtualization management platform

**Documentation Links:**
- [Official Documentation](https://www.ovirt.org/documentation/)
- [Installation Guide](https://www.ovirt.org/documentation/installing_ovirt_as_a_standalone_manager_with_local_databases/)
- [Admin Guide](https://www.ovirt.org/documentation/administration_guide/)

**Topics:** Datacenter virtualization, KVM management

---

### Proxmox VE
**Description:** Open-source virtualization platform

**Documentation Links:**
- [Official Documentation](https://pve.proxmox.com/pve-docs/)
- [Wiki](https://pve.proxmox.com/wiki/Main_Page)
- [API Documentation](https://pve.proxmox.com/pve-docs/api-viewer/)

**Topics:** KVM, LXC, web interface, clustering

---

## libvirt Deep Dive

Comprehensive libvirt documentation covering architecture, configuration, and operations.

| Topic | File | Description |
|-------|------|-------------|
| Architecture | [libvirt/architecture.md](libvirt/architecture.md) | Daemon model, connection URIs, driver framework, object lifecycle |
| Domain XML | [libvirt/domain_xml.md](libvirt/domain_xml.md) | Complete VM configuration reference: CPU, memory, disks, NICs, devices |
| virsh Reference | [libvirt/virsh_reference.md](libvirt/virsh_reference.md) | Comprehensive virsh command reference by category |
| Networking | [libvirt/networking.md](libvirt/networking.md) | Virtual networks, NAT/bridge/isolated modes, DHCP/DNS, nwfilter |
| Storage | [libvirt/storage.md](libvirt/storage.md) | Storage pools (dir, LVM, NFS, Ceph, iSCSI, ZFS), volumes, encryption |
| Security | [libvirt/security.md](libvirt/security.md) | sVirt/SELinux, AppArmor, DAC, cgroups, seccomp, AMD SEV, Intel TDX |
| Hooks | [libvirt/hooks.md](libvirt/hooks.md) | Lifecycle hook scripts with practical examples |
| API Bindings | [libvirt/api_bindings.md](libvirt/api_bindings.md) | Python, Go, and C API usage with examples |
| Advanced | [libvirt/advanced.md](libvirt/advanced.md) | PCI/USB passthrough, NUMA, hugepages, virt-install, backups |

---

## QEMU Deep Dive

Comprehensive QEMU documentation covering architecture, command-line, disk images, devices, networking, and management interfaces.

| Topic | File | Description |
|-------|------|-------------|
| Architecture | [qemu/architecture.md](qemu/architecture.md) | Emulation vs KVM, TCG, machine types, block layer, memory model, firmware |
| Command Line | [qemu/command_line.md](qemu/command_line.md) | Full qemu-system-x86_64 option reference by category |
| Disk Images | [qemu/disk_images.md](qemu/disk_images.md) | qemu-img reference, formats, backing chains, encryption, NBD |
| Devices | [qemu/devices.md](qemu/devices.md) | virtio family, emulated hardware, PCI topology, hotplug, chardevs |
| Networking | [qemu/networking.md](qemu/networking.md) | User-mode, tap, vhost-net, vhost-user, socket, multi-queue |
| Monitor / QMP | [qemu/monitor_qmp.md](qemu/monitor_qmp.md) | HMP commands, QMP JSON protocol, block jobs, migration control |
| Guest Agent | [qemu/guest_agent.md](qemu/guest_agent.md) | QGA setup, all commands, fsfreeze, file ops, exec, security |

---

## Linux General Knowledge

Comprehensive Linux system administration references covering kernel internals, system services, and core tools.

| Topic | File | Description |
|-------|------|-------------|
| Kernel | [linux/kernel.md](linux/kernel.md) | Architecture, modules, /proc, /sys, sysctl, dmesg, compilation, SysRq |
| systemd | [linux/systemd.md](linux/systemd.md) | Units, systemctl, journalctl, unit file writing, timers, targets, cgroups |
| Processes | [linux/processes.md](linux/processes.md) | Process lifecycle, signals, cgroups v2, namespaces, capabilities, OOM |
| Filesystems | [linux/filesystems.md](linux/filesystems.md) | VFS, ext4/xfs/btrfs, mounting, fstab, partitioning, quotas, TRIM |
| Networking | [linux/networking.md](linux/networking.md) | ip command, routing, bridges, bonds, VLANs, nftables/iptables, firewalld, DNS, TCP tuning |
| Storage | [linux/storage.md](linux/storage.md) | Block devices, LVM, mdadm RAID, LUKS encryption, I/O schedulers, SMART |
| Users & Permissions | [linux/users_permissions.md](linux/users_permissions.md) | Users, groups, PAM, sudo, POSIX permissions, ACLs, capabilities |
| Package Management | [linux/package_management.md](linux/package_management.md) | dnf/apt/zypper/pacman, rpm/dpkg, repositories, Flatpak/Snap |
| Shell Scripting | [linux/shell_scripting.md](linux/shell_scripting.md) | Bash variables, control flow, functions, arrays, text processing, CLI tools |
| Boot & GRUB | [linux/boot_grub.md](linux/boot_grub.md) | BIOS vs UEFI, GRUB2, kernel cmdline, initramfs, rescue mode, Secure Boot |
| Performance | [linux/performance.md](linux/performance.md) | CPU/memory/disk/network analysis, USE method, BPF/bpftrace, tuning |

---

## Containers

### Docker
**Description:** Container platform for developing and running applications

**Documentation Links:**
- [Official Documentation](https://docs.docker.com/)
- [Get Started](https://docs.docker.com/get-started/)
- [Reference](https://docs.docker.com/reference/)

**Topics:** Containerization, Docker Engine, Dockerfile, Docker Compose

---

### Podman
**Description:** Daemonless container engine

**Documentation Links:**
- [Official Documentation](https://docs.podman.io/)
- [Tutorials](https://github.com/containers/podman/tree/main/docs/tutorials)
- [Getting Started](https://podman.io/get-started)

**Topics:** Rootless containers, Docker alternative, OCI

---

### LXC/LXD
**Description:** Linux containers system

**Documentation Links:**
- [LXC Documentation](https://linuxcontainers.org/lxc/documentation/)
- [LXD Documentation](https://linuxcontainers.org/lxd/docs/latest/)
- [Getting Started](https://linuxcontainers.org/lxd/getting-started-cli/)

**Topics:** System containers, Linux containers

---

### containerd
**Description:** Industry-standard container runtime

**Documentation Links:**
- [Official Documentation](https://containerd.io/docs/)
- [Getting Started](https://github.com/containerd/containerd/blob/main/docs/getting-started.md)

**Topics:** Container runtime, CNCF, OCI

---

## Orchestration

### Kubernetes
**Description:** Container orchestration platform

**Documentation Links:**
- [Official Documentation](https://kubernetes.io/docs/)
- [Concepts](https://kubernetes.io/docs/concepts/)
- [Tutorials](https://kubernetes.io/docs/tutorials/)
- [Reference](https://kubernetes.io/docs/reference/)

**Topics:** Container orchestration, pods, services, deployments

---

### OpenShift
**Description:** Kubernetes platform by Red Hat

**Documentation Links:**
- [Official Documentation](https://docs.openshift.com/)
- [Container Platform](https://docs.openshift.com/container-platform/latest/welcome/index.html)

**Topics:** Enterprise Kubernetes, PaaS

---

### Apache Mesos
**Description:** Distributed systems kernel

**Documentation Links:**
- [Official Documentation](https://mesos.apache.org/documentation/latest/)
- [Getting Started](https://mesos.apache.org/gettingstarted/)

**Topics:** Cluster management, resource scheduling

---

## Cloud Virtualization

### OpenStack
**Description:** Cloud computing platform

**Documentation Links:**
- [Official Documentation](https://docs.openstack.org/)
- [Install Guide](https://docs.openstack.org/install/)
- [User Documentation](https://docs.openstack.org/user/)

**Topics:** IaaS, cloud infrastructure, Nova, Neutron

---

### AWS EC2
**Description:** Amazon Elastic Compute Cloud

**Documentation Links:**
- [Official Documentation](https://docs.aws.amazon.com/ec2/)
- [User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/)
- [API Reference](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/)

**Topics:** Cloud VMs, instances, AMI

---

### Azure Virtual Machines
**Description:** Microsoft Azure compute service

**Documentation Links:**
- [Official Documentation](https://learn.microsoft.com/en-us/azure/virtual-machines/)
- [Linux VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/)
- [Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/)

**Topics:** Azure VMs, cloud infrastructure

---

### Google Compute Engine
**Description:** Google Cloud virtual machines

**Documentation Links:**
- [Official Documentation](https://cloud.google.com/compute/docs)
- [Quickstart](https://cloud.google.com/compute/docs/quickstart)

**Topics:** GCP VMs, instances

---

## Networking

### Open vSwitch
**Description:** Production quality virtual switch

**Documentation Links:**
- [Official Documentation](https://docs.openvswitch.org/)
- [Getting Started](https://docs.openvswitch.org/en/latest/intro/install/)

**Topics:** Virtual networking, SDN, network virtualization

---

### Linux Bridge
**Description:** Linux kernel network bridging

**Documentation Links:**
- [Kernel Documentation](https://www.kernel.org/doc/Documentation/networking/bridge.txt)
- [Wiki](https://wiki.linuxfoundation.org/networking/bridge)

**Topics:** Network bridges, virtual networking

---

## Storage

### Ceph
**Description:** Distributed storage system

**Documentation Links:**
- [Official Documentation](https://docs.ceph.com/)
- [Architecture](https://docs.ceph.com/en/latest/architecture/)

**Topics:** Distributed storage, RBD, object storage

---

### GlusterFS
**Description:** Scalable network filesystem

**Documentation Links:**
- [Official Documentation](https://docs.gluster.org/)
- [Quick Start Guide](https://docs.gluster.org/en/latest/Quick-Start-Guide/Quickstart/)

**Topics:** Distributed filesystem, storage virtualization

---

## Security

### SELinux for Virtualization
**Description:** Security-Enhanced Linux for VMs

**Documentation Links:**
- [Red Hat SELinux Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/)
- [libvirt SELinux](https://libvirt.org/kbase/launch_security_sev.html)

**Topics:** VM security, mandatory access control

---

### AppArmor
**Description:** Linux security module

**Documentation Links:**
- [Official Wiki](https://gitlab.com/apparmor/apparmor/-/wikis/home)
- [Ubuntu Guide](https://ubuntu.com/server/docs/apparmor)

**Topics:** Container security, VM isolation

---

## How to Use This Bookshelf

This bookshelf is designed to help you quickly find documentation for various virtualization technologies. Each entry includes:

1. **Name** - The technology name
2. **Description** - Brief overview
3. **Documentation Links** - Direct links to official documentation
4. **Topics** - Key concepts and features

### Suggested Search Patterns

- **By Technology Type**: Browse the category (Hypervisors, Containers, etc.)
- **By Use Case**: Look for keywords in topics (e.g., "orchestration", "security")
- **By Platform**: Find platform-specific docs (Linux, Windows, Cloud)

### Contributing

This is a living document. Links and technologies should be verified periodically for accuracy.
