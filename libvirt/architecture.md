# libvirt Architecture

Comprehensive reference for libvirt's internal architecture, daemon model, driver framework, and connection management.

**Documentation Links:**
- [libvirt Architecture](https://libvirt.org/goals.html)
- [Driver Architecture](https://libvirt.org/drivers.html)
- [Connection URIs](https://libvirt.org/uri.html)
- [Internals](https://libvirt.org/internals.html)

---

## Overview

libvirt provides a stable, uniform API for managing virtualization platforms. It abstracts the differences between hypervisors (QEMU/KVM, Xen, LXC, VMware ESX, etc.) behind a single API and command-line tool (`virsh`). The library handles:

- Domain (VM) lifecycle management
- Virtual networking
- Storage management
- Device assignment and hotplug
- Migration
- Monitoring and event notifications

The core design principle is **driver-based abstraction**: each hypervisor, network backend, and storage backend is implemented as a separate driver loaded by the libvirt daemon.

---

## Daemon Architecture

### Monolithic Daemon (libvirtd)

The traditional deployment model uses a single monolithic daemon.

```
┌──────────────────────────────────────────────────┐
│                    libvirtd                       │
│                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ QEMU     │ │ Network  │ │ Storage          │ │
│  │ Driver   │ │ Driver   │ │ Driver           │ │
│  └──────────┘ └──────────┘ └──────────────────┘ │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ LXC      │ │ Nodedev  │ │ Secret           │ │
│  │ Driver   │ │ Driver   │ │ Driver           │ │
│  └──────────┘ └──────────┘ └──────────────────┘ │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ nwfilter │ │ Interface│ │ Auth             │ │
│  │ Driver   │ │ Driver   │ │ (polkit/sasl)    │ │
│  └──────────┘ └──────────┘ └──────────────────┘ │
└──────────────────────────────────────────────────┘
          │              │
    ┌─────┘              └─────┐
    ▼                          ▼
┌──────────┐            ┌──────────┐
│ QEMU/KVM │            │ dnsmasq  │
│ processes│            │ (DHCP)   │
└──────────┘            └──────────┘
```

```bash
# Status and management
systemctl status libvirtd
systemctl enable --now libvirtd

# Socket-activated (recommended for on-demand startup)
systemctl enable --now libvirtd.socket

# Configuration
/etc/libvirt/libvirtd.conf
```

**Key libvirtd.conf settings:**
```
# Logging
log_level = 1                               # 1=DEBUG 2=INFO 3=WARN 4=ERROR
log_filters="1:qemu 3:event 3:util.json"
log_outputs="1:file:/var/log/libvirt/libvirtd.log"

# TLS (for remote connections)
listen_tls = 1
listen_tcp = 0
tls_port = "16514"
key_file = "/etc/pki/libvirt/private/serverkey.pem"
cert_file = "/etc/pki/libvirt/servercert.pem"
ca_file = "/etc/pki/CA/cacert.pem"

# Access control
auth_unix_ro = "none"
auth_unix_rw = "polkit"
auth_tls = "sasl"

# Resource limits
max_clients = 5000
max_queued_clients = 1000
max_workers = 20
admin_max_workers = 5
```

### Modular Daemons (RHEL 9+ / libvirt 7.0+)

The modern deployment splits libvirtd into per-driver daemons for better isolation, security, and independent restartability.

```
┌────────────┐ ┌────────────────┐ ┌──────────────────┐
│ virtqemud  │ │ virtnetworkd   │ │ virtstoraged     │
│ (QEMU/KVM) │ │ (virt networks)│ │ (storage pools)  │
└────────────┘ └────────────────┘ └──────────────────┘
┌────────────┐ ┌────────────────┐ ┌──────────────────┐
│ virtnodedevd│ │ virtsecretd   │ │ virtnwfilterd    │
│ (node devs) │ │ (secrets)     │ │ (firewall rules) │
└────────────┘ └────────────────┘ └──────────────────┘
┌────────────┐ ┌────────────────┐
│ virtinterfaced│ │ virtproxyd  │
│ (host NICs)  │ │ (proxy/mux) │
└────────────┘ └────────────────┘
```

```bash
# Enable modular daemons (disable monolithic first)
systemctl disable --now libvirtd.service libvirtd.socket

# Enable individual daemons
for drv in qemu network nodedev nwfilter secret storage interface proxy; do
  systemctl enable --now virt${drv}d.socket
done

# Each daemon has its own config file
/etc/libvirt/virtqemud.conf
/etc/libvirt/virtnetworkd.conf
/etc/libvirt/virtstoraged.conf
# ... etc.
```

**Advantages of modular daemons:**
- Restarting one driver doesn't affect others (restart `virtnetworkd` without touching running VMs)
- Per-driver cgroup/security isolation
- Only needed drivers consume resources
- Independent logging per driver

**virtproxyd** acts as a multiplexer — clients connect to it and it routes requests to the appropriate per-driver daemon. This preserves compatibility with clients expecting a single endpoint.

### Helper Daemons

```bash
# virtlogd — handles VM console/serial log persistence
# Allows log files to survive libvirtd restart
systemctl enable --now virtlogd.socket

# virtlockd — prevents concurrent VM access to shared resources
# Protects disk images from dual-write corruption
systemctl enable --now virtlockd.socket
```

**virtlogd** is critical: it captures QEMU stdout/stderr and serial console output to `/var/log/libvirt/qemu/<domain>.log`. Without it, restarting `libvirtd` would lose running VM log streams.

**virtlockd** supports two lock backends:
- **lockd** — default file-based locking (fcntl)
- **sanlock** — distributed lock manager for shared storage (requires SAN/NFS)

```bash
# /etc/libvirt/qemu-lockd.conf
auto_disk_leases = 1
file_lockspace_dir = "/var/lib/libvirt/lockd/files"

# /etc/libvirt/qemu-sanlock.conf
auto_disk_leases = 1
disk_lease_dir = "/var/lib/libvirt/sanlock"
```

---

## Connection URIs

Every libvirt client opens a **connection** to a specific hypervisor driver via a URI. The URI determines which daemon, which driver, and which transport to use.

### URI Format

```
driver[+transport]://[user@]host[:port]/path[?param=value&...]
```

### Local Connections

```bash
# QEMU/KVM system (privileged — root access to all VMs)
qemu:///system

# QEMU/KVM session (unprivileged — per-user VMs, limited networking)
qemu:///session

# Xen
xen:///system

# LXC containers
lxc:///system

# VirtualBox
vbox:///session

# Test driver (for development/testing)
test:///default

# VMware ESX (direct to host)
esx://esxi-host/?no_verify=1
```

### Remote Connections

```bash
# SSH (most common — uses ssh transport, no extra daemon config)
qemu+ssh://root@remote-host/system
qemu+ssh://user@remote-host/system?keyfile=/path/to/key

# TLS (encrypted, certificate-authenticated)
qemu+tls://remote-host/system

# TCP (unencrypted — NOT for production)
qemu+tcp://remote-host/system

# UNIX socket (local only, used by default)
qemu+unix:///system?socket=/var/run/libvirt/libvirt-sock

# libssh (libssh2 transport, alternative to openssh)
qemu+libssh://root@remote-host/system?known_hosts=/path/to/known_hosts
```

### Connection Defaults

```bash
# Default URI (set via environment or config)
export LIBVIRT_DEFAULT_URI="qemu:///system"

# Or in /etc/libvirt/libvirt.conf (client-side)
uri_default = "qemu:///system"

# Per-host aliases in /etc/libvirt/libvirt.conf
uri_aliases = [
  "prod1=qemu+ssh://root@prod1.example.com/system",
  "staging=qemu+ssh://root@staging.example.com/system",
]
# Then: virsh -c prod1 list
```

### system vs session

| Aspect | `qemu:///system` | `qemu:///session` |
|--------|-------------------|-------------------|
| Daemon | libvirtd (root) | libvirtd (user) |
| Privileges | Full | Limited |
| Networking | Bridged, NAT, macvtap | User-mode (SLIRP) only |
| Storage pools | System-wide | Per-user |
| VM visibility | All users (with polkit) | Current user only |
| Default images path | `/var/lib/libvirt/images` | `~/.local/share/libvirt/images` |
| Migration | Full support | Limited |

---

## Driver Model

libvirt uses a pluggable driver architecture. Each functional area has an abstract driver interface with one or more implementations.

### Driver Types

| Driver Type | Purpose | Implementations |
|-------------|---------|-----------------|
| **Hypervisor** | VM lifecycle | QEMU, Xen, LXC, VirtualBox, VMware ESX, Hyper-V, bhyve |
| **Network** | Virtual networking | Bridge/NAT (default), Open vSwitch |
| **Storage** | Pool/volume management | dir, logical (LVM), netfs (NFS), iscsi, rbd (Ceph), gluster, zfs, disk |
| **Node Device** | Host hardware | udev-based |
| **Secret** | Credential management | File-based |
| **nwfilter** | Network traffic filtering | ebtables/iptables/nftables |
| **Interface** | Host NIC management | netcf, udev |

### QEMU Driver

The most feature-rich and widely used driver. Configuration in `/etc/libvirt/qemu.conf`:

```bash
# Key qemu.conf settings

# Security: dynamic user/group per VM (sVirt)
user = "+0"        # root (or specific UID)
group = "+0"
dynamic_ownership = 1

# Security driver
security_driver = "selinux"   # or "apparmor", "none"
security_default_confined = 1
security_require_confined = 1

# cgroup device ACL — devices VMs are allowed to access
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm",
    "/dev/userfaultfd",
    "/dev/vfio/vfio",
]

# VNC/SPICE TLS
vnc_tls = 1
vnc_tls_x509_cert_dir = "/etc/pki/libvirt-vnc"
spice_tls = 1
spice_tls_x509_cert_dir = "/etc/pki/libvirt-spice"

# NUMA/memory
memory_backing_dir = "/var/lib/libvirt/qemu/ram"

# Capability filters — restrict QEMU binary features
# Prevent QEMU from accessing certain device types
nographics_allow_host_audio = 0
```

---

## Object Model

libvirt manages several object types, each with XML-based configuration.

```
┌─────────────────────────────────────────────────┐
│                   Connection                     │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │ Domains (VMs)                              │  │
│  │  ├── defined (persistent, not running)     │  │
│  │  ├── running (active)                      │  │
│  │  ├── snapshots                             │  │
│  │  └── checkpoints                           │  │
│  └────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────┐  │
│  │ Networks                                   │  │
│  │  ├── defined (persistent, inactive)        │  │
│  │  └── active                                │  │
│  └────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────┐  │
│  │ Storage Pools                              │  │
│  │  ├── defined (persistent, inactive)        │  │
│  │  ├── active                                │  │
│  │  └── volumes                               │  │
│  └────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────┐  │
│  │ Node Devices                               │  │
│  │  ├── PCI devices                           │  │
│  │  ├── USB devices                           │  │
│  │  └── SCSI devices                          │  │
│  └────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────┐  │
│  │ Secrets                                    │  │
│  │  ├── volume encryption keys                │  │
│  │  ├── Ceph authentication                   │  │
│  │  └── iSCSI CHAP credentials                │  │
│  └────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────┐  │
│  │ Network Filters (nwfilter)                 │  │
│  │  └── Firewall rule chains                  │  │
│  └────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

### Object Lifecycle

All persistent objects follow a common pattern:

```
                define                  start
  (XML config) ──────► [Defined] ──────────► [Active/Running]
                          │                       │
                          │ undefine               │ destroy
                          ▼                       ▼
                       [Gone]              [Defined] or [Gone]
                                          (if persistent / transient)
```

- **Transient** objects: created with `create` (virsh), exist only while active, vanish on stop
- **Persistent** objects: created with `define` (virsh), survive stop/reboot, stored as XML in `/etc/libvirt/`

```bash
# Persistent domain — define then start
virsh define vm.xml        # saves to /etc/libvirt/qemu/vm.xml
virsh start vm

# Transient domain — create directly (gone after shutdown)
virsh create vm.xml

# Same pattern applies to networks, pools, etc.
```

### Configuration Storage

```
/etc/libvirt/
├── libvirtd.conf              # Main daemon config
├── qemu.conf                  # QEMU driver config
├── qemu/
│   ├── vm1.xml                # Persistent domain definitions
│   ├── vm2.xml
│   └── networks/
│       ├── autostart/         # Symlinks for auto-starting
│       └── default.xml
├── qemu/autostart/            # Domain autostart symlinks
├── storage/                   # Storage pool definitions
│   ├── default.xml
│   └── autostart/
├── nwfilter/                  # Network filter definitions
└── secrets/                   # Secret definitions

/var/lib/libvirt/
├── images/                    # Default storage pool
├── boot/                      # Boot images
├── qemu/
│   ├── save/                  # Saved VM states (virsh save)
│   ├── snapshot/              # Snapshot metadata
│   ├── checkpoint/            # Checkpoint metadata
│   ├── ram/                   # Memory backing files
│   └── channel/               # Guest agent sockets
├── dnsmasq/                   # Per-network DHCP leases/config
└── lockd/                     # Lock files for disk images

/var/log/libvirt/
├── libvirtd.log               # Main daemon log
└── qemu/
    ├── vm1.log                # Per-domain QEMU log
    └── vm2.log

/run/libvirt/
├── libvirt-sock               # UNIX socket (read-write)
├── libvirt-sock-ro            # UNIX socket (read-only)
└── qemu/
    ├── vm1.pid                # QEMU process PID
    └── vm1.xml                # Live (running) domain XML
```

---

## Authentication and Access Control

### polkit (default for local UNIX socket)

```bash
# Users in the 'libvirt' group get passwordless access
usermod -aG libvirt $USER

# Custom polkit rule: /etc/polkit-1/rules.d/80-libvirt.rules
polkit.addRule(function(action, subject) {
    if (action.id == "org.libvirt.unix.manage" &&
        subject.isInGroup("virtadmins")) {
        return polkit.Result.YES;
    }
});

# Read-only access for monitoring
polkit.addRule(function(action, subject) {
    if (action.id == "org.libvirt.unix.monitor" &&
        subject.isInGroup("monitoring")) {
        return polkit.Result.YES;
    }
});
```

### SASL (for TCP/TLS remote connections)

```bash
# /etc/sasl2/libvirt.conf
mech_list: digest-md5 scram-sha-256
sasldb_path: /etc/libvirt/passwd.db

# Create SASL user
saslpasswd2 -a libvirt admin

# List users
sasldblistusers2 -f /etc/libvirt/passwd.db
```

### Access Control Lists (ACLs)

libvirt supports fine-grained access control via its access driver:

```bash
# /etc/libvirt/libvirtd.conf
access_drivers = [ "polkit" ]   # or "none" to disable

# polkit actions available:
# org.libvirt.unix.monitor   — read-only access
# org.libvirt.unix.manage    — full management access
```

---

## Client Libraries and Tools

| Tool/Library | Description |
|-------------|-------------|
| `virsh` | Primary CLI for libvirt management |
| `virt-manager` | GTK-based GUI |
| `virt-install` | CLI for creating new VMs |
| `virt-clone` | Clone existing VMs |
| `virt-viewer` | VNC/SPICE console client |
| `virt-top` | top-like VM resource monitor |
| `virt-xml` | Edit libvirt domain XML |
| `libvirt-python` | Python bindings |
| `libvirt-go-module` | Go bindings |
| `libvirt-dbus` | D-Bus API |
| `cockpit-machines` | Web-based management (Cockpit plugin) |

---

## Event Loop and Notifications

libvirt provides an event-driven architecture for monitoring changes:

```
Client ◄──── Event Loop ◄──── Domain Events
                               ├── lifecycle (start, stop, crash, migrate)
                               ├── reboot
                               ├── watchdog
                               ├── I/O error
                               ├── graphics (VNC/SPICE connect/disconnect)
                               ├── block job (copy, commit, pull)
                               ├── device removed
                               ├── agent lifecycle
                               └── memory/cpu statistics
```

The event loop must be explicitly registered in API clients. The `virsh` tool supports event monitoring:

```bash
# Monitor all domain events
virsh event --all --loop

# Monitor specific event types
virsh event --event lifecycle --loop
virsh event --event reboot --loop

# Monitor specific domain
virsh event vm1 --event lifecycle --loop
```
