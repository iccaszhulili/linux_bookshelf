# VM Management Tools

Tools for managing virtual machines and virtualization infrastructure.

---

## libvirt
**Description:** Virtualization API and management toolkit

**Documentation Links:**
- [Official Documentation](https://libvirt.org/docs.html)
- [API Reference](https://libvirt.org/html/index.html)
- [Wiki](https://wiki.libvirt.org/)

**Topics:** virsh, API, VM management

**In-depth coverage:** See the [libvirt/](../libvirt/) directory for comprehensive references:
- [Architecture](../libvirt/architecture.md) — daemon model, connection URIs, drivers
- [Domain XML](../libvirt/domain_xml.md) — complete VM configuration reference
- [virsh Reference](../libvirt/virsh_reference.md) — full command reference
- [Networking](../libvirt/networking.md) — virtual networks, DHCP/DNS, nwfilter
- [Storage](../libvirt/storage.md) — pools, volumes, disk formats
- [Security](../libvirt/security.md) — sVirt, AppArmor, cgroups, confidential computing
- [Hooks](../libvirt/hooks.md) — lifecycle hook scripts
- [API Bindings](../libvirt/api_bindings.md) — Python, Go, C programming
- [Advanced](../libvirt/advanced.md) — passthrough, NUMA, hugepages, backups

---

## virt-manager
**Description:** Desktop UI for managing VMs via libvirt

**Documentation Links:**
- [Official Site](https://virt-manager.org/)
- [Documentation](https://github.com/virt-manager/virt-manager/tree/main/man)

**Topics:** GUI management, virtual machine manager

---

## oVirt
**Description:** Open-source virtualization management platform

**Documentation Links:**
- [Official Documentation](https://www.ovirt.org/documentation/)
- [Installation Guide](https://www.ovirt.org/documentation/installing_ovirt_as_a_standalone_manager_with_local_databases/)
- [Admin Guide](https://www.ovirt.org/documentation/administration_guide/)

**Topics:** Datacenter virtualization, KVM management

---

## Proxmox VE
**Description:** Open-source virtualization platform

**Documentation Links:**
- [Official Documentation](https://pve.proxmox.com/pve-docs/)
- [Wiki](https://pve.proxmox.com/wiki/Main_Page)
- [API Documentation](https://pve.proxmox.com/pve-docs/api-viewer/)

**Topics:** KVM, LXC, web interface, clustering
