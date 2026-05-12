# QEMU Monitor and QMP

Comprehensive reference for the QEMU Human Monitor Protocol (HMP) and QEMU Machine Protocol (QMP) — the control interfaces for managing a running QEMU instance.

**Documentation Links:**
- [QEMU Monitor](https://qemu.readthedocs.io/en/latest/system/monitor.html)
- [QMP Reference](https://qemu.readthedocs.io/en/latest/interop/qemu-qmp-ref.html)
- [QMP Specification](https://qemu.readthedocs.io/en/latest/interop/qmp-spec.html)

---

## Overview

| Protocol | Format | Purpose | Access |
|----------|--------|---------|--------|
| **HMP** | Human-readable text | Interactive debugging, admin | `-monitor stdio`, telnet |
| **QMP** | JSON | Automation, libvirt, scripts | `-qmp` socket, `-qmp-pretty` |

```bash
# HMP on stdio
qemu-system-x86_64 ... -monitor stdio

# HMP on telnet
qemu-system-x86_64 ... -monitor telnet:localhost:4444,server,nowait
# Connect: telnet localhost 4444

# HMP on UNIX socket
qemu-system-x86_64 ... -monitor unix:/tmp/monitor.sock,server,nowait
# Connect: socat - unix-connect:/tmp/monitor.sock

# QMP on UNIX socket
qemu-system-x86_64 ... -qmp unix:/tmp/qmp.sock,server,nowait

# QMP on TCP
qemu-system-x86_64 ... -qmp tcp:localhost:4445,server,nowait

# QMP with pretty printing (human-readable JSON)
qemu-system-x86_64 ... -qmp-pretty unix:/tmp/qmp.sock,server,nowait

# Combined serial + monitor on stdio
qemu-system-x86_64 ... -serial mon:stdio
# Switch: Ctrl-A c (toggle between serial and monitor)
```

---

## HMP Commands

### General

```
help                            List all commands
help COMMAND                    Help for specific command
info version                    QEMU version
info status                     VM running state
info kvm                        KVM enabled/disabled
info name                       VM name
info uuid                       VM UUID
info cpus                       vCPU info and thread IDs
info iothreads                  I/O threads
info chardev                    Character devices
info qtree                      Device tree (QOM)
info qdm                        Device models
info qom-tree                   QOM object tree
info mtree                      Memory regions
info mtree -f                   Flat memory regions
info history                    Command history
```

### VM Lifecycle

```
system_reset                    Hard reset
system_powerdown                ACPI shutdown
stop                            Pause execution
cont                            Resume execution
quit                            Terminate QEMU
system_wakeup                   Wake from suspend
nmi 0                           Inject NMI to vCPU 0
```

### Snapshots (Internal)

```
savevm TAG                      Save VM state snapshot (memory + disk)
loadvm TAG                      Load VM state snapshot
delvm TAG                       Delete snapshot
info snapshots                  List snapshots
```

### CPU and Memory

```
info cpus                       CPU info
info registers                  CPU registers (current vCPU)
info registers -a               All vCPU registers
cpu N                           Switch to vCPU N (for register inspection)
info mem                        Virtual memory mappings
info tlb                        TLB contents
info numa                       NUMA node info

x /10i $eip                    Disassemble 10 instructions at EIP
x /16xb 0x7c00                 Dump 16 hex bytes at address
xp /16xb 0x1000                Dump physical memory

memsave ADDR SIZE FILE          Save virtual memory to file
pmemsave ADDR SIZE FILE         Save physical memory to file

# Hotplug memory
object_add memory-backend-ram,id=mem1,size=2G
device_add pc-dimm,memdev=mem1,id=dimm1

# Balloon (dynamic memory)
info balloon                    Current balloon size
balloon 2048                    Set balloon to 2048 MiB
```

### Block Devices

```
info block                      Block device summary
info block -v                   Verbose block info (backing chain, cache mode)
info block-jobs                 Running block jobs (copy, mirror, commit)

# Change media
change ide1-cd0 /path/to/new.iso
eject ide1-cd0

# Block device throttling
block_set_io_throttle DEVICE BPSRD BPSWR BPSTOTAL IOPSRD IOPSWR IOPSTOTAL
block_set_io_throttle virtio0 0 0 104857600 0 0 2000

# Block jobs
block_stream DEVICE             Flatten backing chain
block_job_cancel DEVICE         Cancel block job
block_job_pause DEVICE          Pause block job
block_job_resume DEVICE         Resume block job
block_job_complete DEVICE       Complete block job (pivot)

# Snapshots
snapshot_blkdev DEVICE NEWIMG qcow2    Live external snapshot
commit DEVICE                   Commit changes to backing file

# Resize
block_resize DEVICE SIZE        Resize block device (bytes)

# Drive add (hotplug)
drive_add 0 file=new.qcow2,format=qcow2,if=none,id=newdrv
```

### Networking

```
info network                    Network configuration
info usernet                    User-mode network connections

# Hotplug NIC
netdev_add user,id=newnet,hostfwd=tcp::3333-:22
device_add virtio-net-pci,netdev=newnet,id=newnic

# Remove NIC
device_del newnic
netdev_del newnet

# Set network link state
set_link virtio-net-pci.0 off   Disconnect NIC (simulate cable pull)
set_link virtio-net-pci.0 on    Reconnect NIC

# Port forwarding (user-mode networking, live)
hostfwd_add n0 tcp::3333-:22
hostfwd_remove n0 tcp::3333-:22
```

### Device Management

```
info pci                        PCI devices
info usb                        USB devices
info qtree                      Full device tree

# Hotplug device
device_add TYPE,PROP=VALUE,...
device_add virtio-blk-pci,drive=drv0,id=disk1
device_add usb-host,vendorid=0x1234,productid=0x5678,id=usb1
device_add vfio-pci,host=01:00.0,id=gpu0

# Hot-remove device
device_del disk1

# USB
usb_add host:1234:5678         Add USB device by vendor:product
usb_del ADDR                    Remove USB device
```

### Migration

```
info migrate                    Migration status
info migrate_parameters         Migration parameters
info migrate_capabilities       Migration capabilities

# Start migration
migrate tcp:dest-host:4446
migrate unix:/tmp/migrate.sock
migrate "exec:gzip > /tmp/vm.gz"

# Migration control
migrate_cancel                  Cancel migration
migrate_pause                   Pause migration
migrate_continue                Continue paused migration

# Migration tuning
migrate_set_speed 1G            Bandwidth limit
migrate_set_downtime 300        Max downtime (ms)
migrate_set_capability auto-converge on
migrate_set_capability xbzrle on
migrate_set_capability postcopy-ram on
migrate_set_parameter max-bandwidth 1073741824
migrate_set_parameter downtime-limit 300
migrate_set_parameter cpu-throttle-initial 20
migrate_set_parameter cpu-throttle-increment 10

# Incoming (destination)
migrate_incoming tcp:0:4446
```

### Display

```
screendump FILE                 Screenshot to PPM file
info vnc                        VNC server info
info spice                      SPICE server info
change vnc PASSWORD             Change VNC password
change vnc :0                   Change VNC display
```

### Character Devices

```
info chardev                    List char devices
chardev-add BACKEND             Add char device
chardev-remove ID               Remove char device
chardev-change ID BACKEND       Change char device backend
chardev-send-break ID           Send break
ringbuf_write ID DATA           Write to ring buffer
ringbuf_read ID SIZE            Read from ring buffer
```

### Debugging

```
log ITEMS                       Enable logging
logfile FILE                    Set log file
trace-event NAME on|off         Enable/disable trace event
info trace-events               List trace events

gdbserver [PORT]                Start GDB server
watchdog_action ACTION          Set watchdog action

# Object model
qom-list /                      List QOM root
qom-list /machine               List machine properties
qom-get /machine/peripheral/DEVICE PROPERTY
qom-set /machine/peripheral/DEVICE PROPERTY VALUE
```

---

## QMP (QEMU Machine Protocol)

JSON-based protocol for programmatic control. Used by libvirt, cockpit, and custom tooling.

### QMP Handshake

```json
// Server greeting (on connect):
{"QMP": {"version": {"qemu": {"micro": 0, "minor": 2, "major": 8}},
         "package": "(qemu-8.2.0)"},
 "capabilities": ["oob"]}

// Client must negotiate:
{"execute": "qmp_capabilities"}

// Server acknowledges:
{"return": {}}

// Now ready for commands
```

### QMP Command Format

```json
// Request:
{"execute": "COMMAND", "arguments": {"key": "value"}}

// Success response:
{"return": {}}
// or
{"return": {"key": "value"}}

// Error response:
{"error": {"class": "GenericError", "desc": "error description"}}

// Async event:
{"event": "SHUTDOWN", "data": {"guest": true, "reason": "guest-shutdown"},
 "timestamp": {"seconds": 1234567890, "microseconds": 123456}}
```

### Common QMP Commands

```json
// Query VM status
{"execute": "query-status"}
// → {"return": {"status": "running", "singlestep": false, "running": true}}

// Query CPUs
{"execute": "query-cpus-fast"}

// Query block devices
{"execute": "query-block"}
{"execute": "query-blockstats"}
{"execute": "query-block-jobs"}

// Query network
{"execute": "query-netdev"}

// Query memory
{"execute": "query-memory-size-summary"}
{"execute": "query-memdev"}

// Query NUMA
{"execute": "query-numa"}

// Query KVM
{"execute": "query-kvm"}

// Query machines
{"execute": "query-machines"}

// Query version
{"execute": "query-version"}

// Query name
{"execute": "query-name"}
{"execute": "query-uuid"}

// VM lifecycle
{"execute": "stop"}
{"execute": "cont"}
{"execute": "system_reset"}
{"execute": "system_powerdown"}
{"execute": "quit"}

// Human monitor command (run HMP from QMP)
{"execute": "human-monitor-command", "arguments": {"command-line": "info block"}}

// Screenshot
{"execute": "screendump", "arguments": {"filename": "/tmp/screen.ppm"}}
```

### Block Device Operations (QMP)

```json
// Live snapshot (external)
{"execute": "blockdev-snapshot-sync",
 "arguments": {"device": "virtio0",
                "snapshot-file": "/path/to/overlay.qcow2",
                "format": "qcow2"}}

// Block mirror (copy disk while VM runs)
{"execute": "blockdev-mirror",
 "arguments": {"device": "virtio0",
                "target": "target-node",
                "sync": "full"}}

// Drive backup
{"execute": "drive-backup",
 "arguments": {"device": "virtio0",
                "target": "/path/to/backup.qcow2",
                "format": "qcow2",
                "sync": "full"}}

// Block commit (merge overlay → base)
{"execute": "block-commit",
 "arguments": {"device": "virtio0"}}

// Block stream (flatten backing chain)
{"execute": "block-stream",
 "arguments": {"device": "virtio0"}}

// Complete block job (pivot)
{"execute": "block-job-complete",
 "arguments": {"device": "virtio0"}}

// Cancel block job
{"execute": "block-job-cancel",
 "arguments": {"device": "virtio0"}}

// Resize
{"execute": "block_resize",
 "arguments": {"device": "virtio0", "size": 42949672960}}

// I/O throttle
{"execute": "block_set_io_throttle",
 "arguments": {"device": "virtio0",
                "bps": 104857600,
                "iops": 2000,
                "bps_rd": 0, "bps_wr": 0,
                "iops_rd": 0, "iops_wr": 0}}

// Change media
{"execute": "blockdev-change-medium",
 "arguments": {"device": "ide1-cd0",
                "filename": "/path/to/new.iso"}}

// Dirty bitmap management
{"execute": "block-dirty-bitmap-add",
 "arguments": {"node": "drive0", "name": "bitmap0"}}
{"execute": "block-dirty-bitmap-remove",
 "arguments": {"node": "drive0", "name": "bitmap0"}}
{"execute": "block-dirty-bitmap-clear",
 "arguments": {"node": "drive0", "name": "bitmap0"}}
```

### Device Hotplug (QMP)

```json
// Add device
{"execute": "device_add",
 "arguments": {"driver": "virtio-net-pci",
                "netdev": "net1",
                "id": "nic1"}}

// Remove device
{"execute": "device_del",
 "arguments": {"id": "nic1"}}

// Add drive
{"execute": "blockdev-add",
 "arguments": {"driver": "qcow2",
                "node-name": "drive1",
                "file": {"driver": "file",
                         "filename": "/path/to/disk.qcow2"}}}

// Add netdev
{"execute": "netdev_add",
 "arguments": {"type": "user",
                "id": "net1",
                "hostfwd": "tcp::3333-:22"}}

// Remove netdev
{"execute": "netdev_del",
 "arguments": {"id": "net1"}}

// Set link state
{"execute": "set_link",
 "arguments": {"name": "nic0", "up": false}}

// Add char device
{"execute": "chardev-add",
 "arguments": {"id": "char1",
                "backend": {"type": "socket",
                             "data": {"addr": {"type": "unix",
                                               "data": {"path": "/tmp/sock"}},
                                      "server": true,
                                      "wait": false}}}}
```

### Migration (QMP)

```json
// Start migration
{"execute": "migrate",
 "arguments": {"uri": "tcp:dest-host:4446"}}

// Query migration status
{"execute": "query-migrate"}
// → {"return": {"status": "active",
//               "ram": {"transferred": 123456789, "remaining": 987654321,
//                       "total": 1111111110, "duplicate": 100000, ...},
//               "disk": {...}}}

// Cancel migration
{"execute": "migrate_cancel"}

// Set migration parameters
{"execute": "migrate-set-parameters",
 "arguments": {"max-bandwidth": 1073741824,
                "downtime-limit": 300}}

// Set capabilities
{"execute": "migrate-set-capabilities",
 "arguments": {"capabilities": [
   {"capability": "auto-converge", "state": true},
   {"capability": "xbzrle", "state": true},
   {"capability": "postcopy-ram", "state": true}
 ]}}

// Incoming migration
{"execute": "migrate-incoming",
 "arguments": {"uri": "tcp:0:4446"}}
```

### Events (QMP)

QMP emits async events for state changes:

```json
// VM stopped
{"event": "STOP", "timestamp": {...}}

// VM resumed
{"event": "RESUME", "timestamp": {...}}

// Guest shutdown
{"event": "SHUTDOWN", "data": {"guest": true, "reason": "guest-shutdown"}}

// Guest reset
{"event": "RESET", "data": {"guest": true, "reason": "guest-reset"}}

// Block job completed
{"event": "BLOCK_JOB_COMPLETED", "data": {"device": "virtio0", ...}}

// Device deleted
{"event": "DEVICE_DELETED", "data": {"device": "nic1", "path": "..."}}

// NIC link state change
{"event": "NIC_RX_FILTER_CHANGED", "data": {"name": "nic0", "path": "..."}}

// Guest panic
{"event": "GUEST_PANICKED", "data": {"action": "pause"}}

// Watchdog
{"event": "WATCHDOG", "data": {"action": "reset"}}

// Migration
{"event": "MIGRATION", "data": {"status": "completed"}}
{"event": "MIGRATION", "data": {"status": "failed"}}

// Memory balloon
{"event": "BALLOON_CHANGE", "data": {"actual": 2147483648}}

// RTC change
{"event": "RTC_CHANGE", "data": {"offset": 0, "qom-path": "..."}}
```

---

## QMP Tools

### qmp-shell

```bash
# Interactive QMP shell (from QEMU source: scripts/qmp/qmp-shell)
qmp-shell /tmp/qmp.sock

(QEMU) query-status
(QEMU) query-block
(QEMU) stop
(QEMU) cont
(QEMU) system_powerdown
```

### Python QMP Client

```python
import json
import socket

def qmp_command(sock_path, command, arguments=None):
    sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
    sock.connect(sock_path)

    # Read greeting
    greeting = json.loads(sock.recv(4096))

    # Negotiate capabilities
    sock.sendall(json.dumps({"execute": "qmp_capabilities"}).encode() + b'\n')
    sock.recv(4096)

    # Send command
    cmd = {"execute": command}
    if arguments:
        cmd["arguments"] = arguments
    sock.sendall(json.dumps(cmd).encode() + b'\n')

    response = json.loads(sock.recv(65536))
    sock.close()
    return response

# Usage
result = qmp_command("/tmp/qmp.sock", "query-status")
print(json.dumps(result, indent=2))

result = qmp_command("/tmp/qmp.sock", "query-block")
result = qmp_command("/tmp/qmp.sock", "system_powerdown")
```

### socat (Quick QMP Access)

```bash
# Connect to QMP socket
echo '{"execute":"qmp_capabilities"}' | socat - unix-connect:/tmp/qmp.sock

# One-liner: negotiate + command
(echo '{"execute":"qmp_capabilities"}'; echo '{"execute":"query-status"}') | \
  socat - unix-connect:/tmp/qmp.sock

# Interactive session
socat readline unix-connect:/tmp/qmp.sock
```
