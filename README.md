# Linux Virtualization Bookshelf

A curated collection of public virtualization and Linux documentation organized by category.

Last Updated: 2026-05-12

## Directory Structure

```
linux_bookshelf/
├── CPU/                      # Compute and virtualization resources
│   ├── hypervisors.md        # KVM, QEMU, Xen, VirtualBox, VMware, Hyper-V
│   ├── management_tools.md   # libvirt, virt-manager, oVirt, Proxmox
│   ├── containers.md         # Docker, Podman, LXC, containerd
│   ├── orchestration.md      # Kubernetes, OpenShift, Mesos
│   ├── cloud.md              # OpenStack, AWS EC2, Azure, GCP
│   ├── cpu_features.md       # Intel VT-x, AMD-V, NUMA, CPU pinning
│   ├── live_migration.md     # KVM migration, vMotion, Live Migration
│   ├── snapshots_backups.md  # VM snapshots, backup solutions
│   └── vdi_solutions.md      # Citrix, VMware Horizon, Apache Guacamole
├── qemu/                     # QEMU internals and usage
│   ├── architecture.md       # Execution modes, subsystems
│   ├── command_line.md       # qemu-system-x86_64 options reference
│   ├── devices.md            # virtio, PCI topology, hotplug
│   ├── disk_images.md        # qemu-img, backing chains, snapshots, NBD
│   ├── guest_agent.md        # QEMU Guest Agent (QGA)
│   ├── monitor_qmp.md        # HMP and QMP control interfaces
│   └── networking.md         # Network backends, NIC emulation
├── libvirt/                  # libvirt management framework
│   ├── architecture.md       # Daemon model, driver framework, connections
│   ├── virsh_reference.md    # virsh command-line reference
│   ├── domain_xml.md         # Domain (VM) XML configuration format
│   ├── networking.md         # Virtual networking, DHCP/DNS, firewall
│   ├── storage.md            # Storage pools, volumes, disk images
│   ├── hooks.md              # Hook scripts, lifecycle events
│   ├── security.md           # Confinement, isolation, confidential computing
│   ├── api_bindings.md       # C, Python, Go API bindings
│   └── advanced.md           # Passthrough, NUMA tuning, hugepages
├── linux/                    # Linux fundamentals
│   ├── kernel.md             # Kernel architecture, modules, /proc, /sys
│   ├── systemd.md            # systemd service and system manager
│   ├── processes.md          # Processes, signals, cgroups, namespaces
│   ├── users_permissions.md  # Users, groups, permissions, PAM, ACLs
│   ├── networking.md         # ip command, routing, firewall, DNS, TCP tuning
│   ├── storage.md            # Block devices, device mapper, LVM, RAID, LUKS
│   ├── filesystems.md        # VFS, filesystem types, mounting, partitioning
│   ├── boot_grub.md          # Boot process, UEFI, GRUB2, Secure Boot
│   ├── package_management.md # dnf, apt, zypper, pacman
│   ├── performance.md        # CPU/memory/disk/network analysis, sysctl
│   └── shell_scripting.md    # Bash scripting, text processing, CLI tools
├── storage/                  # Storage systems
│   ├── ceph.md               # Ceph distributed storage
│   ├── glusterfs.md          # GlusterFS network filesystem
│   ├── nfs.md                # NFS for virtualization
│   ├── iscsi.md              # iSCSI storage, LIO target
│   ├── lvm.md                # LVM, thin provisioning, snapshots
│   └── zfs.md                # ZFS, zvols, snapshots, replication
├── network/                  # Network virtualization
│   ├── open_vswitch.md       # Open vSwitch (OVS)
│   ├── linux_bridge.md       # Linux Bridge
│   ├── sriov.md              # SR-IOV, VF passthrough, VFIO
│   ├── vlans_bonding.md      # VLANs, network bonding, LACP
│   ├── macvlan_ipvlan.md     # Macvlan, IPvlan networking
│   └── vdpa_dpdk.md          # vDPA, DPDK high-performance networking
└── misc/                     # Miscellaneous
    ├── security.md           # SELinux, AppArmor, AMD SEV, Intel TDX
    ├── monitoring.md         # Prometheus, Grafana, Nagios, Zabbix
    ├── performance_tuning.md # CPU, memory, I/O, network optimization
    ├── automation.md         # Terraform, Ansible, Vagrant, Packer
    ├── troubleshooting.md    # Debugging, common issues, log analysis
    ├── input_devices.md      # Keyboard, mouse, tablet, USB passthrough
    ├── watchdog.md           # Watchdog timers, automatic recovery
    └── vsock.md              # VM sockets, guest-host communication
```

## Quick Navigation

### CPU (Compute Resources)

| File | Description |
|------|-------------|
| [hypervisors.md](CPU/hypervisors.md) | KVM, QEMU, Xen, VirtualBox, VMware, Hyper-V |
| [management_tools.md](CPU/management_tools.md) | libvirt, virt-manager, oVirt, Proxmox VE |
| [containers.md](CPU/containers.md) | Docker, Podman, LXC/LXD, containerd |
| [orchestration.md](CPU/orchestration.md) | Kubernetes, OpenShift, Apache Mesos |
| [cloud.md](CPU/cloud.md) | OpenStack, AWS EC2, Azure VMs, GCP Compute Engine |
| [cpu_features.md](CPU/cpu_features.md) | Intel VT-x, AMD-V, nested virtualization, NUMA, CPU pinning |
| [live_migration.md](CPU/live_migration.md) | KVM live migration, VMware vMotion, Hyper-V migration |
| [snapshots_backups.md](CPU/snapshots_backups.md) | VM snapshots, Veeam, Proxmox Backup, Bacula, Restic |
| [vdi_solutions.md](CPU/vdi_solutions.md) | Citrix, VMware Horizon, Apache Guacamole, SPICE, RDS |

### QEMU

| File | Description |
|------|-------------|
| [architecture.md](qemu/architecture.md) | QEMU internal architecture, execution modes, subsystems |
| [command_line.md](qemu/command_line.md) | `qemu-system-x86_64` command-line options reference |
| [devices.md](qemu/devices.md) | virtio device family, PCI topology, hotplug, device properties |
| [disk_images.md](qemu/disk_images.md) | qemu-img, backing chains, snapshots, encryption, NBD |
| [guest_agent.md](qemu/guest_agent.md) | QEMU Guest Agent (QGA), host-to-guest management |
| [monitor_qmp.md](qemu/monitor_qmp.md) | QEMU Human Monitor (HMP) and Machine Protocol (QMP) |
| [networking.md](qemu/networking.md) | Network backends, NIC emulation, advanced configurations |

### libvirt

| File | Description |
|------|-------------|
| [architecture.md](libvirt/architecture.md) | Daemon model, driver framework, connection management |
| [virsh_reference.md](libvirt/virsh_reference.md) | virsh command-line tool reference |
| [domain_xml.md](libvirt/domain_xml.md) | Domain (VM) XML configuration format |
| [networking.md](libvirt/networking.md) | Virtual networking, DHCP/DNS, firewall integration |
| [storage.md](libvirt/storage.md) | Storage pools, volumes, disk image management |
| [hooks.md](libvirt/hooks.md) | Hook scripts, domain lifecycle events |
| [security.md](libvirt/security.md) | Confinement drivers, isolation, confidential computing |
| [api_bindings.md](libvirt/api_bindings.md) | C, Python, Go API bindings |
| [advanced.md](libvirt/advanced.md) | Device passthrough, NUMA tuning, hugepages |

### Linux Fundamentals

| File | Description |
|------|-------------|
| [kernel.md](linux/kernel.md) | Kernel architecture, modules, /proc, /sys, sysctl |
| [systemd.md](linux/systemd.md) | systemd service and system manager |
| [processes.md](linux/processes.md) | Processes, signals, cgroups v2, namespaces, capabilities |
| [users_permissions.md](linux/users_permissions.md) | Users, groups, permissions, PAM, sudo, ACLs |
| [networking.md](linux/networking.md) | ip command, routing, firewall, DNS, TCP tuning |
| [storage.md](linux/storage.md) | Block devices, device mapper, LVM, RAID, LUKS encryption |
| [filesystems.md](linux/filesystems.md) | VFS, filesystem types, mounting, partitioning |
| [boot_grub.md](linux/boot_grub.md) | Boot process, UEFI, GRUB2, Secure Boot |
| [package_management.md](linux/package_management.md) | dnf, apt, zypper, pacman |
| [performance.md](linux/performance.md) | CPU, memory, disk, network analysis, sysctl tuning |
| [shell_scripting.md](linux/shell_scripting.md) | Bash scripting, text processing, CLI tools |

### Storage

| File | Description |
|------|-------------|
| [ceph.md](storage/ceph.md) | Ceph distributed storage system (RBD, CephFS, object storage) |
| [glusterfs.md](storage/glusterfs.md) | GlusterFS scalable network filesystem |
| [nfs.md](storage/nfs.md) | NFS storage for VMs, performance tuning, security |
| [iscsi.md](storage/iscsi.md) | iSCSI initiator/target, LIO, multipathing |
| [lvm.md](storage/lvm.md) | LVM for VMs, thin provisioning, snapshots, caching |
| [zfs.md](storage/zfs.md) | ZFS filesystem, zvols, snapshots, send/receive, RAID-Z |

### Network

| File | Description |
|------|-------------|
| [open_vswitch.md](network/open_vswitch.md) | Open vSwitch virtual switch, SDN, OpenFlow |
| [linux_bridge.md](network/linux_bridge.md) | Linux Bridge kernel networking, STP, VLAN filtering |
| [sriov.md](network/sriov.md) | SR-IOV, VF passthrough, VFIO, high-performance networking |
| [vlans_bonding.md](network/vlans_bonding.md) | VLANs (802.1Q), network bonding, LACP, failover |
| [macvlan_ipvlan.md](network/macvlan_ipvlan.md) | Macvlan and IPvlan advanced networking modes |
| [vdpa_dpdk.md](network/vdpa_dpdk.md) | vDPA and DPDK high-performance virtualized networking |

### Misc

| File | Description |
|------|-------------|
| [security.md](misc/security.md) | SELinux, AppArmor, AMD SEV, Intel TDX, vTPM |
| [monitoring.md](misc/monitoring.md) | Prometheus, Grafana, Nagios, Zabbix, virt-top, Netdata |
| [performance_tuning.md](misc/performance_tuning.md) | CPU, memory, I/O, network optimization, huge pages, tuned |
| [automation.md](misc/automation.md) | Terraform, Ansible, Vagrant, Packer, cloud-init, KubeVirt |
| [troubleshooting.md](misc/troubleshooting.md) | Debugging tools, common issues, log analysis, guestfish |
| [input_devices.md](misc/input_devices.md) | Virtual keyboard, mouse, tablet, USB passthrough, virtio-input |
| [watchdog.md](misc/watchdog.md) | Watchdog timers, i6300esb, virtio-watchdog, automatic recovery |
| [vsock.md](misc/vsock.md) | VM sockets (vsock), guest-host communication, virtio-vsock |

## How to Use

1. **Browse by category**: Navigate to the appropriate directory based on your needs
2. **Search by technology**: Use the quick navigation tables above
3. **Follow links**: Each file contains direct links to official documentation

## Data Format

The bookshelf is also available in JSON format for programmatic access:
- `virtualization_docs.json` - Complete structured data

## For Chatbot Integration

To integrate this bookshelf into a chatbot:
1. Load the JSON file: `virtualization_docs.json`
2. Parse categories and search by name, topic, or description
3. Return relevant documentation links based on user queries

## Contributing

To add new documentation:
1. Identify the correct category (CPU/qemu/libvirt/linux/storage/network/misc)
2. Add entry to the appropriate markdown file
3. Update the JSON file
4. Update this README if adding new files

## License

This bookshelf contains links to public documentation. Please refer to individual documentation sources for their respective licenses.
