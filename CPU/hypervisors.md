# Hypervisors

Collection of hypervisor documentation for virtualization platforms.

---

## KVM (Kernel-based Virtual Machine)
**Description:** Linux kernel virtualization infrastructure

**Documentation Links:**
- [Official Documentation](https://www.linux-kvm.org/page/Documents)
- [Kernel Documentation](https://www.kernel.org/doc/html/latest/virt/kvm/)
- [Red Hat KVM Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/)

**Topics:** Full virtualization, paravirtualization, hardware acceleration

---

## QEMU
**Description:** Generic machine emulator and virtualizer

**Documentation Links:**
- [Official Documentation](https://www.qemu.org/documentation/)
- [QEMU Wiki](https://wiki.qemu.org/Main_Page)
- [User Guide](https://qemu.readthedocs.io/en/latest/)

**Topics:** Emulation, virtualization, system emulation

**In-depth coverage:** See the [qemu/](../qemu/) directory for comprehensive references:
- [Architecture](../qemu/architecture.md) — KVM vs TCG, machine types, block layer, firmware
- [Command Line](../qemu/command_line.md) — full option reference
- [Disk Images](../qemu/disk_images.md) — qemu-img, formats, backing chains, encryption, NBD
- [Devices](../qemu/devices.md) — virtio family, emulated hardware, PCI topology, hotplug
- [Networking](../qemu/networking.md) — user-mode, tap, vhost-net, vhost-user
- [Monitor / QMP](../qemu/monitor_qmp.md) — HMP, QMP JSON protocol, block jobs
- [Guest Agent](../qemu/guest_agent.md) — QGA commands, fsfreeze, file ops, exec

---

## Xen
**Description:** Type-1 hypervisor for x86 virtualization

**Documentation Links:**
- [Official Documentation](https://wiki.xenproject.org/wiki/Category:Developers)
- [Admin Guide](https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview)
- [User Manual](https://xenbits.xen.org/docs/)

**Topics:** Paravirtualization, dom0, domU

---

## VirtualBox
**Description:** Oracle's x86 and AMD64/Intel64 virtualization product

**Documentation Links:**
- [Official Documentation](https://www.virtualbox.org/wiki/Documentation)
- [User Manual](https://www.virtualbox.org/manual/UserManual.html)
- [Technical Documentation](https://www.virtualbox.org/wiki/Technical_documentation)

**Topics:** Desktop virtualization, cross-platform, guest additions

---

## VMware
**Description:** Enterprise virtualization platform

**Documentation Links:**
- [VMware Documentation](https://docs.vmware.com/)
- [ESXi Documentation](https://docs.vmware.com/en/VMware-vSphere/index.html)
- [Workstation Documentation](https://docs.vmware.com/en/VMware-Workstation-Pro/index.html)

**Topics:** vSphere, ESXi, vCenter, vMotion

---

## Microsoft Hyper-V
**Description:** Windows native hypervisor

**Documentation Links:**
- [Official Documentation](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/)
- [Server Documentation](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/hyper-v-on-windows-server)
- [Virtualization TechNet](https://learn.microsoft.com/en-us/virtualization/)

**Topics:** Windows virtualization, live migration, replica
