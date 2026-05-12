# libvirt Security

Comprehensive reference for libvirt security architecture: confinement drivers, resource isolation, confidential computing, and hardening.

**Documentation Links:**
- [Security Model](https://libvirt.org/securityprocess.html)
- [sVirt / SELinux](https://libvirt.org/drvqemu.html#selinux-svirt-confinement)
- [AppArmor](https://libvirt.org/drvqemu.html#apparmor-confinement)
- [DAC](https://libvirt.org/drvqemu.html#posix-dac-confinement)
- [Launch Security (SEV)](https://libvirt.org/kbase/launch_security_sev.html)

---

## Security Architecture Overview

libvirt applies multiple layers of defense to confine QEMU processes:

```
┌──────────────────────────────────────────────────────────┐
│ Layer 1: MAC (Mandatory Access Control)                  │
│   SELinux (sVirt) or AppArmor                            │
│   Prevents QEMU from accessing files/resources outside   │
│   its assigned security context                          │
├──────────────────────────────────────────────────────────┤
│ Layer 2: DAC (Discretionary Access Control)              │
│   POSIX user/group isolation                             │
│   Each QEMU process runs as a unique UID:GID pair or    │
│   a dedicated qemu user                                  │
├──────────────────────────────────────────────────────────┤
│ Layer 3: cgroups (Resource Control)                      │
│   CPU, memory, I/O limits                                │
│   Device access control (/dev/kvm, /dev/vfio, etc.)     │
├──────────────────────────────────────────────────────────┤
│ Layer 4: seccomp (System Call Filtering)                 │
│   Restrict which syscalls QEMU can invoke                │
│   Blocks dangerous/unnecessary syscalls                  │
├──────────────────────────────────────────────────────────┤
│ Layer 5: Namespace Isolation (optional)                  │
│   PID, mount, network namespaces for QEMU               │
├──────────────────────────────────────────────────────────┤
│ Layer 6: Hardware Security (optional)                    │
│   AMD SEV / SEV-ES / SEV-SNP                             │
│   Intel TDX                                              │
│   vTPM                                                   │
└──────────────────────────────────────────────────────────┘
```

---

## SELinux / sVirt

sVirt integrates SELinux with libvirt to provide per-VM mandatory access control. Each VM gets a unique security label, preventing cross-VM access.

### How It Works

```
VM1 label: system_u:system_r:svirt_t:s0:c100,c200
VM1 image: system_u:object_r:svirt_image_t:s0:c100,c200
                                             ▲
                                             │ Categories match → access allowed
                                             │
VM2 label: system_u:system_r:svirt_t:s0:c300,c400
VM2 image: system_u:object_r:svirt_image_t:s0:c300,c400
                                             ▲
                                             │ Different categories → VM1 cannot
                                               access VM2's images
```

### Dynamic Labeling (Default)

libvirt automatically assigns unique MCS (Multi-Category Security) categories to each VM.

```xml
<!-- Automatic — libvirt picks unique categories -->
<seclabel type='dynamic' model='selinux' relabel='yes'/>
```

When a VM starts, libvirt:
1. Picks two random MCS categories (e.g., `c100,c200`)
2. Labels the QEMU process as `svirt_t:s0:c100,c200`
3. Relabels all disk images to `svirt_image_t:s0:c100,c200`
4. On VM stop, restores original labels

### Static Labeling

Assign fixed labels — useful for shared resources or specific policies.

```xml
<seclabel type='static' model='selinux' relabel='yes'>
  <label>system_u:system_r:svirt_t:s0:c100,c200</label>
  <imagelabel>system_u:object_r:svirt_image_t:s0:c100,c200</imagelabel>
</seclabel>
```

### Per-Device Label Override

Override the VM's base label for specific devices (e.g., shared read-only ISO):

```xml
<disk type='file' device='cdrom'>
  <source file='/var/lib/libvirt/boot/install.iso'>
    <seclabel model='selinux' relabel='no'/>   <!-- don't relabel this file -->
  </source>
  <target dev='sdb' bus='sata'/>
  <readonly/>
</disk>
```

### Configuration

```bash
# /etc/libvirt/qemu.conf
security_driver = "selinux"
security_default_confined = 1     # all VMs confined by default
security_require_confined = 1     # refuse to start unconfined VMs

# Check VM's security label
virsh dumpxml vm1 | grep -A3 seclabel

# Check running QEMU process context
ps -eZ | grep qemu

# Check image labels
ls -Z /var/lib/libvirt/images/

# Fix labels for custom image paths
semanage fcontext -a -t virt_image_t '/custom/vm-images(/.*)?'
restorecon -Rv /custom/vm-images

# SELinux booleans for virtualization
getsebool -a | grep virt
setsebool -P virt_use_nfs on          # allow VMs to use NFS storage
setsebool -P virt_use_samba on        # allow VMs to use CIFS
setsebool -P virt_sandbox_use_all_caps on  # for containers
setsebool -P virt_use_comm on         # serial port communication

# Troubleshoot SELinux denials
ausearch -m AVC -ts recent | grep qemu
sealert -a /var/log/audit/audit.log
```

---

## AppArmor

Default security driver on Ubuntu/Debian. Each VM gets a per-domain AppArmor profile.

### How It Works

```
libvirt generates: /etc/apparmor.d/libvirt/libvirt-<uuid>
Loaded profile: libvirt-<uuid>

Profile grants access to:
  - Specific disk image paths
  - /dev/kvm, /dev/net/tun, /dev/vhost-*
  - Shared libraries, QEMU binary
  - Deny everything else
```

### Configuration

```bash
# /etc/libvirt/qemu.conf
security_driver = "apparmor"
security_default_confined = 1
security_require_confined = 1

# Check VM profile
aa-status | grep libvirt

# Generated profiles
ls /etc/apparmor.d/libvirt/

# Custom template for all VMs
# /etc/apparmor.d/abstractions/libvirt-qemu
# Add custom rules here — they apply to all VM profiles

# Allow access to custom paths for all VMs
# Add to /etc/apparmor.d/abstractions/libvirt-qemu:
#   /custom/images/** rwk,
#   /custom/isos/** r,

# Reload profiles
systemctl reload apparmor

# Debug AppArmor denials
journalctl -k | grep DENIED
aa-logprof   # interactive profile builder
```

### Per-VM Profile Override

```xml
<seclabel type='static' model='apparmor'>
  <label>libvirt-custom-profile</label>
</seclabel>
```

---

## DAC (POSIX User/Group Isolation)

Controls which UNIX user/group the QEMU process runs as.

### Dynamic Ownership (Default)

```bash
# /etc/libvirt/qemu.conf
user = "+0"                    # or "qemu", or specific UID
group = "+0"                   # or "qemu", or specific GID
dynamic_ownership = 1          # libvirt chowns images at start, restores at stop
remember_owner = 1             # remember original owner for restoration
```

With `dynamic_ownership = 1`:
1. VM start → libvirt chowns disk images to `qemu:qemu`
2. VM stop → libvirt restores original ownership

### Per-VM DAC Override

```xml
<seclabel type='static' model='dac' relabel='yes'>
  <label>+107:+107</label>     <!-- UID:GID -->
</seclabel>
```

### Running Each VM as a Unique User

For maximum isolation (used in multi-tenant environments):

```bash
# /etc/libvirt/qemu.conf
user = "+0"
group = "+0"
dynamic_ownership = 1

# Combine with SELinux dynamic labeling — each VM gets:
# - Unique UID:GID (DAC)
# - Unique MCS categories (MAC)
```

---

## cgroups Resource Control

libvirt automatically places each QEMU process in cgroups for resource control.

### cgroup Hierarchy

```
/sys/fs/cgroup/
└── machine.slice/
    └── machine-qemu\x2d1\x2dvm1.scope/
        ├── emulator/         # QEMU main/emulator threads
        ├── vcpu0/            # vCPU 0 thread
        ├── vcpu1/            # vCPU 1 thread
        └── iothread1/        # I/O thread 1
```

### Device Access Control

```bash
# /etc/libvirt/qemu.conf
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm",
    "/dev/userfaultfd",
    "/dev/vfio/vfio",
]
# Devices NOT in this list are blocked for QEMU processes
```

### Runtime Resource Limits

```bash
# CPU limits
virsh schedinfo vm1
virsh schedinfo vm1 --set cpu_shares=2048
virsh schedinfo vm1 --set vcpu_quota=50000 vcpu_period=100000

# Memory limits
virsh memtune vm1
virsh memtune vm1 --hard-limit 4194304   # KiB

# Block I/O limits
virsh blkiotune vm1
virsh blkiotune vm1 --weight 500

# Per-disk I/O throttling
virsh blkdeviotune vm1 vda --read-bytes-sec 10485760 --write-bytes-sec 5242880
```

---

## seccomp Sandbox

QEMU uses seccomp to filter system calls. libvirt configures this automatically.

```bash
# /etc/libvirt/qemu.conf
seccomp_sandbox = 1     # 0=disable, 1=enable (default), 2=die on violation

# When enabled, QEMU process can only use a whitelist of syscalls
# Blocks: mount, reboot, kexec_load, init_module, etc.
```

The seccomp filter is applied by QEMU itself (via `-sandbox` flag) based on libvirt configuration. You cannot customize the syscall whitelist via libvirt — it's maintained in QEMU source.

---

## Confidential Computing

### AMD SEV (Secure Encrypted Virtualization)

Encrypts VM memory with a per-VM key managed by the AMD Secure Processor. The hypervisor cannot read guest memory.

```xml
<domain type='kvm'>
  <launchSecurity type='sev'>
    <policy>0x0003</policy>        <!-- SEV policy flags -->
    <cbitpos>47</cbitpos>           <!-- C-bit position (from CPUID) -->
    <reducedPhysBits>1</reducedPhysBits>
    <dhCert>...</dhCert>            <!-- optional: DH certificate -->
    <session>...</session>          <!-- optional: session blob -->
  </launchSecurity>
  <memoryBacking>
    <locked/>                       <!-- required: prevent swapping -->
  </memoryBacking>
  <os firmware='efi'>
    <type arch='x86_64' machine='q35'>hvm</type>
  </os>
</domain>
```

**SEV policy flags:**
- Bit 0: `0x01` — Debugging disallowed
- Bit 1: `0x02` — Key sharing disallowed
- Bit 2: `0x04` — SEV-ES required
- Bit 3: `0x08` — No send allowed (no migration)
- Bit 4: `0x10` — Domain not allowed

```bash
# Check SEV support
virsh domcapabilities | grep -A10 sev
dmesg | grep -i sev
cat /sys/module/kvm_amd/parameters/sev

# Enable SEV
echo 1 > /sys/module/kvm_amd/parameters/sev
# Or in kernel cmdline: mem_encrypt=on kvm_amd.sev=1

# Check available SEV ASIDs
cat /sys/fs/cgroup/misc/sev/current
cat /sys/fs/cgroup/misc/sev/max
```

### AMD SEV-SNP (Secure Nested Paging)

Adds integrity protection on top of SEV encryption. Prevents hypervisor from tampering with guest memory.

```xml
<launchSecurity type='sev'>
  <policy>0x30000</policy>         <!-- SNP policy flags -->
  <guestVisibleWorkarounds>...</guestVisibleWorkarounds>
</launchSecurity>
```

### Intel TDX (Trust Domain Extensions)

```xml
<launchSecurity type='tdx'>
  <policy>0x0</policy>
</launchSecurity>
<memoryBacking>
  <locked/>
</memoryBacking>
```

```bash
# Check TDX support
virsh domcapabilities | grep -A10 tdx
dmesg | grep -i tdx
```

### Virtual TPM (vTPM)

```xml
<!-- Emulated TPM 2.0 (swtpm) -->
<tpm model='tpm-crb'>
  <backend type='emulator' version='2.0'>
    <encryption secret='tpm-encryption-secret-uuid'/>
    <active_pcr_banks>
      <sha256/>
      <sha384/>
    </active_pcr_banks>
  </backend>
</tpm>
```

```bash
# swtpm is required
dnf install swtpm swtpm-tools    # Fedora/RHEL
apt install swtpm swtpm-tools    # Debian/Ubuntu

# TPM state stored in:
/var/lib/libvirt/swtpm/<domain-uuid>/
```

---

## Hardening Checklist

### Daemon Configuration

```bash
# /etc/libvirt/libvirtd.conf

# Use TLS for remote, never plain TCP
listen_tls = 1
listen_tcp = 0

# Require authentication
auth_unix_rw = "polkit"
auth_tls = "sasl"

# Limit resources
max_clients = 100
max_queued_clients = 50
max_workers = 20
```

### QEMU Configuration

```bash
# /etc/libvirt/qemu.conf

# Security confinement
security_driver = "selinux"        # or "apparmor"
security_default_confined = 1
security_require_confined = 1

# Run QEMU as unprivileged user
user = "qemu"
group = "qemu"
dynamic_ownership = 1

# seccomp sandbox
seccomp_sandbox = 1

# Restrict device access
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm",
]

# Disable unnecessary features
vnc_allow_host_audio = 0
nographics_allow_host_audio = 0
```

### Guest Hardening

- Use UEFI with Secure Boot (`<os firmware='efi'>` + `secure='yes'`)
- Enable vTPM for measured boot
- Use virtio-rng for entropy (`/dev/urandom` backend)
- Disable unneeded serial ports and graphics
- Use nwfilter for network isolation
- Use `<memoryBacking><nosharepages/></memoryBacking>` to disable KSM between VMs
- Set memory `<locked/>` for sensitive workloads (prevents swap)
- Use disk encryption (LUKS) for data at rest
- Enable IOMMU in guest for defense-in-depth with passthrough devices

### Network Hardening

- Use nwfilter `clean-traffic` on all VM interfaces (anti-spoofing)
- Use isolated networks for inter-VM communication
- Restrict VNC/SPICE to localhost: `listen='127.0.0.1'`
- Use TLS for SPICE/VNC if exposed
- Apply firewalld zones to libvirt bridges
