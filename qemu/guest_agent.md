# QEMU Guest Agent (QGA)

Comprehensive reference for the QEMU Guest Agent — a daemon running inside the VM that enables host-to-guest communication for management operations.

**Documentation Links:**
- [Guest Agent](https://qemu.readthedocs.io/en/latest/interop/qemu-ga.html)
- [Guest Agent Protocol](https://qemu.readthedocs.io/en/latest/interop/qemu-ga-ref.html)

---

## Overview

```
┌──────────────────────────┐          ┌──────────────────────────┐
│ Host                     │          │ Guest                    │
│                          │          │                          │
│  QEMU process            │          │  qemu-guest-agent        │
│  ├── virtio-serial       ├──────────┤  ├── listens on virtio   │
│  │   channel             │  virtio  │  │   serial channel      │
│  │                       │  serial  │  │                       │
│  └── UNIX socket ────────┤          │  └── executes commands   │
│      /tmp/qga.sock       │          │      in guest context    │
│                          │          │                          │
│  Management:             │          │  Capabilities:           │
│  ├── virsh (libvirt)     │          │  ├── File operations     │
│  ├── QMP commands        │          │  ├── Command execution   │
│  └── Direct socket       │          │  ├── Freeze/thaw FS     │
│                          │          │  ├── Network info        │
│                          │          │  ├── OS info             │
│                          │          │  ├── User info           │
│                          │          │  ├── Time sync           │
│                          │          │  └── Password change     │
└──────────────────────────┘          └──────────────────────────┘
```

---

## Installation

### In the Guest

```bash
# Fedora/RHEL/CentOS
dnf install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# Debian/Ubuntu
apt install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# Arch Linux
pacman -S qemu-guest-agent
systemctl enable --now qemu-guest-agent

# openSUSE
zypper install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# Windows
# Download virtio-win drivers ISO: https://fedorapeople.org/groups/virt/virtio-win/
# Install qemu-ga-x86_64.msi from the ISO
# Service starts automatically as "QEMU Guest Agent" (qemu-ga)

# Verify agent is running
systemctl status qemu-guest-agent
```

### Guest Agent Configuration

```bash
# /etc/sysconfig/qemu-ga (RHEL/Fedora)
# or /etc/default/qemu-guest-agent (Debian/Ubuntu)

TRANSPORT_METHOD="virtio-serial"
DEVPATH="/dev/virtio-ports/org.qemu.guest_agent.0"
LOGFILE="/var/log/qemu-ga.log"
PIDFILE="/var/run/qemu-ga.pid"
BLACKLIST_RPC="guest-file-open,guest-file-close,guest-file-read,guest-file-write"
FSFREEZE_HOOK_PATHNAME="/etc/qemu-ga/fsfreeze-hook"
```

---

## Host-Side Setup

### QEMU Command Line

```bash
# virtio-serial channel for guest agent
-device virtio-serial-pci \
-chardev socket,id=ga0,path=/tmp/qga.sock,server=on,wait=off \
-device virtserialport,chardev=ga0,name=org.qemu.guest_agent.0
```

### libvirt Domain XML

```xml
<channel type='unix'>
  <target type='virtio' name='org.qemu.guest_agent.0'/>
</channel>
```

libvirt auto-creates the socket at `/var/lib/libvirt/qemu/channel/target/<domain>.org.qemu.guest_agent.0`.

---

## Commands via virsh

```bash
# Test connectivity
virsh qemu-agent-command vm1 '{"execute":"guest-ping"}'
# → {"return":{}}

# Guest info (agent version, supported commands)
virsh qemu-agent-command vm1 '{"execute":"guest-info"}'

# Network interfaces
virsh qemu-agent-command vm1 '{"execute":"guest-network-get-interfaces"}'

# OS info
virsh qemu-agent-command vm1 '{"execute":"guest-get-osinfo"}'

# Hostname
virsh qemu-agent-command vm1 '{"execute":"guest-get-host-name"}'

# Timezone
virsh qemu-agent-command vm1 '{"execute":"guest-get-timezone"}'

# Logged-in users
virsh qemu-agent-command vm1 '{"execute":"guest-get-users"}'

# Filesystem info
virsh qemu-agent-command vm1 '{"execute":"guest-get-fsinfo"}'

# Memory info
virsh qemu-agent-command vm1 '{"execute":"guest-get-memory-blocks"}'
virsh qemu-agent-command vm1 '{"execute":"guest-get-memory-block-info"}'

# Disk info
virsh qemu-agent-command vm1 '{"execute":"guest-get-disks"}'

# Higher-level virsh wrappers
virsh guestinfo vm1 --os
virsh guestinfo vm1 --hostname
virsh guestinfo vm1 --timezone
virsh guestinfo vm1 --filesystem
virsh guestinfo vm1 --disks
virsh guestinfo vm1 --interfaces

# Get guest IP (via agent — most reliable method)
virsh domifaddr vm1 --source agent
```

---

## Command Reference

### System Information

```json
// Ping (connectivity test)
{"execute": "guest-ping"}
// → {"return": {}}

// Agent info
{"execute": "guest-info"}
// → {"return": {"version": "8.2.0",
//               "supported_commands": [
//                 {"name": "guest-ping", "enabled": true, "success-response": true},
//                 {"name": "guest-info", "enabled": true, ...},
//                 ...]}}

// OS info
{"execute": "guest-get-osinfo"}
// → {"return": {"id": "fedora", "name": "Fedora Linux",
//               "version-id": "39", "kernel-release": "6.6.8-200.fc39.x86_64",
//               "kernel-version": "#1 SMP ...", "machine": "x86_64"}}

// Hostname
{"execute": "guest-get-host-name"}
// → {"return": {"host-name": "my-vm"}}

// Timezone
{"execute": "guest-get-timezone"}
// → {"return": {"zone": "America/New_York", "offset": -18000}}

// Users
{"execute": "guest-get-users"}
// → {"return": [{"user": "root", "login-time": 1705300000.0}]}

// vCPUs
{"execute": "guest-get-vcpus"}
// → {"return": [{"logical-id": 0, "online": true, "can-offline": false}, ...]}

// Set vCPU online/offline
{"execute": "guest-set-vcpus",
 "arguments": {"vcpus": [{"logical-id": 3, "online": false}]}}
```

### Network

```json
// Network interfaces
{"execute": "guest-network-get-interfaces"}
// → {"return": [
//     {"name": "eth0",
//      "hardware-address": "52:54:00:aa:bb:cc",
//      "ip-addresses": [
//        {"ip-address": "192.168.122.100", "ip-address-type": "ipv4",
//         "prefix": 24},
//        {"ip-address": "fe80::5054:ff:feaa:bbcc", "ip-address-type": "ipv6",
//         "prefix": 64}
//      ],
//      "statistics": {"rx-bytes": 123456, "tx-bytes": 654321, ...}},
//     {"name": "lo", ...}
//   ]}
```

### File Operations

```json
// Open file
{"execute": "guest-file-open",
 "arguments": {"path": "/etc/hostname", "mode": "r"}}
// → {"return": 1000}    // file handle

// Read file (returns base64)
{"execute": "guest-file-read",
 "arguments": {"handle": 1000, "count": 4096}}
// → {"return": {"buf-b64": "bXktdm0K", "count": 6, "eof": true}}
// base64 decode: "my-vm\n"

// Write file
{"execute": "guest-file-write",
 "arguments": {"handle": 1001, "buf-b64": "SGVsbG8gV29ybGQK"}}
// → {"return": {"count": 12, "eof": false}}

// Seek
{"execute": "guest-file-seek",
 "arguments": {"handle": 1000, "offset": 0, "whence": 0}}

// Flush
{"execute": "guest-file-flush",
 "arguments": {"handle": 1001}}

// Close
{"execute": "guest-file-close",
 "arguments": {"handle": 1000}}
```

### Command Execution

```json
// Execute command in guest
{"execute": "guest-exec",
 "arguments": {
   "path": "/bin/ls",
   "arg": ["-la", "/tmp"],
   "env": ["HOME=/root"],
   "input-data": "",
   "capture-output": true
 }}
// → {"return": {"pid": 12345}}

// Get execution result (poll until exited=true)
{"execute": "guest-exec-status",
 "arguments": {"pid": 12345}}
// → {"return": {
//     "exited": true,
//     "exitcode": 0,
//     "out-data": "dG90YWwgMA...",     // base64 stdout
//     "err-data": ""                    // base64 stderr
//   }}
```

```bash
# Via virsh — execute command and get output
virsh qemu-agent-command vm1 '{"execute":"guest-exec","arguments":{"path":"/bin/hostname","capture-output":true}}'
# Get PID from response, then:
virsh qemu-agent-command vm1 '{"execute":"guest-exec-status","arguments":{"pid":12345}}'
# Decode output: echo "base64data" | base64 -d
```

### Filesystem Freeze/Thaw

Critical for consistent backups and snapshots of running VMs.

```json
// Freeze all mounted filesystems (quiesce I/O)
{"execute": "guest-fsfreeze-freeze"}
// → {"return": 3}    // number of frozen filesystems

// Check freeze status
{"execute": "guest-fsfreeze-status"}
// → {"return": "frozen"}    // or "thawed"

// Thaw (unfreeze)
{"execute": "guest-fsfreeze-thaw"}
// → {"return": 3}    // number of thawed filesystems

// Freeze specific filesystems
{"execute": "guest-fsfreeze-freeze-list",
 "arguments": {"mountpoints": ["/", "/data"]}}
```

```bash
# Consistent snapshot workflow:
# 1. Freeze filesystems
virsh qemu-agent-command vm1 '{"execute":"guest-fsfreeze-freeze"}'

# 2. Take snapshot
virsh snapshot-create-as vm1 consistent-snap --disk-only --atomic

# 3. Thaw filesystems
virsh qemu-agent-command vm1 '{"execute":"guest-fsfreeze-thaw"}'

# libvirt does this automatically with --quiesce flag:
virsh snapshot-create-as vm1 snap1 --disk-only --quiesce --atomic
```

### Filesystem Freeze Hook

Custom scripts that run before freeze and after thaw (e.g., flush database buffers):

```bash
# /etc/qemu-ga/fsfreeze-hook (main hook)
#!/bin/bash
case "$1" in
  freeze)
    # Called before filesystem freeze
    # Example: flush MySQL
    mysql -e "FLUSH TABLES WITH READ LOCK" &
    ;;
  thaw)
    # Called after filesystem thaw
    mysql -e "UNLOCK TABLES"
    ;;
esac

# Per-application hooks directory:
# /etc/qemu-ga/fsfreeze-hook.d/
#   mysql.sh
#   postgresql.sh
#   application.sh
```

### Time Synchronization

```json
// Get guest time
{"execute": "guest-get-time"}
// → {"return": 1705300000000000000}    // nanoseconds since epoch

// Set guest time (sync to host)
{"execute": "guest-set-time",
 "arguments": {"time": 1705300000000000000}}

// Set to current host time (via virsh)
// virsh domtime vm1 --now
```

```bash
# Sync guest time to host
virsh domtime vm1 --now
virsh domtime vm1 --sync    # via NTP in guest
virsh domtime vm1           # show current guest time
```

### Password and SSH

```json
// Set user password (base64-encoded)
{"execute": "guest-set-user-password",
 "arguments": {"username": "root",
                "password": "bmV3cGFzc3dvcmQ=",
                "crypted": false}}
// password is base64 of "newpassword"

// With pre-crypted password
{"execute": "guest-set-user-password",
 "arguments": {"username": "root",
                "password": "JDYkc2FsdCRoYXNo...",
                "crypted": true}}

// Get SSH public keys
{"execute": "guest-ssh-get-authorized-keys",
 "arguments": {"username": "root"}}

// Add SSH public key
{"execute": "guest-ssh-add-authorized-keys",
 "arguments": {"username": "root",
                "keys": ["ssh-rsa AAAA... user@host"],
                "reset": false}}

// Remove SSH keys
{"execute": "guest-ssh-remove-authorized-keys",
 "arguments": {"username": "root",
                "keys": ["ssh-rsa AAAA... user@host"]}}
```

### Disk and Device Info

```json
// Filesystem info
{"execute": "guest-get-fsinfo"}
// → {"return": [
//     {"name": "vda1", "mountpoint": "/", "type": "ext4",
//      "total-bytes": 21474836480, "used-bytes": 5368709120,
//      "disk": [{"bus-type": "virtio", "pci-controller": {...},
//                "bus": 0, "target": 0, "unit": 0, "serial": "..."}]},
//     ...
//   ]}

// Disk info
{"execute": "guest-get-disks"}
// → block devices with serial numbers, partitions, dependencies
```

---

## Troubleshooting

```bash
# Check agent is reachable
virsh qemu-agent-command vm1 '{"execute":"guest-ping"}' --timeout 5

# If timeout: check inside guest
systemctl status qemu-guest-agent
journalctl -u qemu-guest-agent

# Check virtio-serial device exists in guest
ls /dev/virtio-ports/
# Should show: org.qemu.guest_agent.0

# Check channel in domain XML
virsh dumpxml vm1 | grep -A5 channel

# Agent log (guest-side)
# /var/log/qemu-ga.log (if configured)
# journalctl -u qemu-guest-agent

# Common issues:
# 1. Agent not installed → install qemu-guest-agent package
# 2. Service not running → systemctl enable --now qemu-guest-agent
# 3. Channel missing → add <channel> to domain XML
# 4. SELinux blocking → check audit log
# 5. Agent frozen (during fsfreeze) → thaw first
# 6. Command blacklisted → check agent config BLACKLIST_RPC

# Check which commands are supported
virsh qemu-agent-command vm1 '{"execute":"guest-info"}' | python3 -m json.tool
```

---

## Security Considerations

- The guest agent runs as root inside the guest
- File read/write commands can access any file in the guest
- Command execution runs arbitrary commands as root
- **Blacklist dangerous commands** in untrusted environments:

```bash
# /etc/sysconfig/qemu-ga
BLACKLIST_RPC="guest-file-open,guest-file-close,guest-file-read,guest-file-write,guest-file-seek,guest-file-flush,guest-exec,guest-set-user-password,guest-ssh-add-authorized-keys"
```

- Consider running the agent as an unprivileged user (limited capabilities)
- The host-side socket permissions control who can issue agent commands
