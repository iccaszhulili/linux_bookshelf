# libvirt API and Language Bindings

Comprehensive reference for programmatic interaction with libvirt via C, Python, and Go bindings.

**Documentation Links:**
- [API Reference](https://libvirt.org/html/index.html)
- [Python Bindings](https://libvirt.org/python.html)
- [Go Bindings](https://pkg.go.dev/libvirt.org/go/libvirt)
- [Application Development Guide](https://libvirt.org/devguide.html)

---

## API Architecture

```
┌──────────────────────────────────────────────┐
│ Application                                  │
│  (Python / Go / C / virsh / virt-manager)    │
└───────────────┬──────────────────────────────┘
                │ API calls
                ▼
┌──────────────────────────────────────────────┐
│ libvirt client library (libvirt.so)          │
│  - Connection management                     │
│  - RPC serialization                         │
│  - Event loop                                │
└───────────────┬──────────────────────────────┘
                │ RPC (UNIX socket / TLS / SSH)
                ▼
┌──────────────────────────────────────────────┐
│ libvirtd / virtqemud                         │
│  - Authentication                            │
│  - Authorization (polkit)                    │
│  - Driver dispatch                           │
│  - Object management                         │
└──────────────────────────────────────────────┘
```

### Core API Objects

| Object | C Type | Description |
|--------|--------|-------------|
| Connection | `virConnectPtr` | Connection to hypervisor |
| Domain | `virDomainPtr` | Virtual machine |
| Network | `virNetworkPtr` | Virtual network |
| Storage Pool | `virStoragePoolPtr` | Pool of storage volumes |
| Storage Volume | `virStorageVolPtr` | Disk image / block device |
| Node Device | `virNodeDevicePtr` | Host hardware device |
| Secret | `virSecretPtr` | Credential / key |
| Network Filter | `virNWFilterPtr` | Firewall rule chain |
| Snapshot | `virDomainSnapshotPtr` | Domain snapshot |
| Stream | `virStreamPtr` | Data streaming (console, migration) |

---

## Python Bindings (libvirt-python)

### Installation

```bash
# Fedora/RHEL
dnf install python3-libvirt

# Debian/Ubuntu
apt install python3-libvirt

# pip (builds from source — needs libvirt-dev headers)
pip install libvirt-python
```

### Connection Management

```python
import libvirt
import sys

# Local QEMU/KVM system connection
conn = libvirt.open('qemu:///system')

# Read-only connection (for monitoring)
conn = libvirt.openReadOnly('qemu:///system')

# Remote connection via SSH
conn = libvirt.open('qemu+ssh://root@remote-host/system')

# Custom auth callback (for SASL/password auth)
def auth_callback(credentials, user_data):
    for cred in credentials:
        if cred[0] == libvirt.VIR_CRED_AUTHNAME:
            cred[4] = 'admin'
        elif cred[0] == libvirt.VIR_CRED_PASSPHRASE:
            cred[4] = 'password'
    return 0

auth = [[libvirt.VIR_CRED_AUTHNAME, libvirt.VIR_CRED_PASSPHRASE],
        auth_callback, None]
conn = libvirt.openAuth('qemu+tcp://remote-host/system', auth, 0)

# Connection info
print(f"Hostname: {conn.getHostname()}")
print(f"URI: {conn.getURI()}")
print(f"Lib version: {conn.getLibVersion()}")
print(f"Type: {conn.getType()}")

# Host info
info = conn.getInfo()
print(f"CPUs: {info[2]}, Memory: {info[1]} MB")

# Always close when done
conn.close()
```

### Domain Operations

```python
import libvirt
import xml.etree.ElementTree as ET

conn = libvirt.open('qemu:///system')

# List all domains
for dom_id in conn.listDomainsID():
    dom = conn.lookupByID(dom_id)
    print(f"Running: {dom.name()} (ID: {dom.ID()})")

for name in conn.listDefinedDomains():
    print(f"Defined (stopped): {name}")

# List with flags (more flexible)
domains = conn.listAllDomains(0)
for dom in domains:
    state, reason = dom.state()
    states = {0: 'nostate', 1: 'running', 2: 'blocked', 3: 'paused',
              4: 'shutdown', 5: 'shutoff', 6: 'crashed', 7: 'suspended'}
    print(f"{dom.name()}: {states.get(state, 'unknown')}")

# Lookup domain
dom = conn.lookupByName('vm1')
dom = conn.lookupByUUIDString('a1b2c3d4-e5f6-...')
dom = conn.lookupByID(5)

# Domain info
info = dom.info()
# [state, max_mem_kb, mem_kb, num_vcpus, cpu_time_ns]

# Domain XML
xml_str = dom.XMLDesc(0)
xml_str = dom.XMLDesc(libvirt.VIR_DOMAIN_XML_INACTIVE)   # persistent config
xml_str = dom.XMLDesc(libvirt.VIR_DOMAIN_XML_SECURE)      # include secrets

# Parse XML
root = ET.fromstring(xml_str)
disks = root.findall('.//disk')
for disk in disks:
    source = disk.find('source')
    target = disk.find('target')
    if source is not None and target is not None:
        print(f"Disk {target.get('dev')}: {source.get('file', source.get('dev', 'network'))}")

# Lifecycle
dom.create()          # start (if defined but stopped)
dom.shutdown()        # ACPI shutdown
dom.destroy()         # force stop
dom.reboot()          # reboot
dom.suspend()         # pause
dom.resume()          # unpause
dom.reset()           # hard reset

# Define new domain from XML
xml = """<domain type='kvm'>
  <name>new-vm</name>
  <memory unit='GiB'>2</memory>
  <vcpu>2</vcpu>
  <os><type arch='x86_64'>hvm</type></os>
  <devices>
    <disk type='file' device='disk'>
      <source file='/var/lib/libvirt/images/new-vm.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>
  </devices>
</domain>"""
dom = conn.defineXML(xml)

# Undefine
dom.undefine()
dom.undefineFlags(libvirt.VIR_DOMAIN_UNDEFINE_MANAGED_SAVE |
                  libvirt.VIR_DOMAIN_UNDEFINE_SNAPSHOTS_METADATA |
                  libvirt.VIR_DOMAIN_UNDEFINE_NVRAM)

# Autostart
dom.setAutostart(True)
print(f"Autostart: {dom.autostart()}")

# Save/restore
dom.save('/tmp/vm1.save')
conn.restore('/tmp/vm1.save')
dom.managedSave(0)

# CPU/memory tuning
dom.setVcpusFlags(4, libvirt.VIR_DOMAIN_AFFECT_LIVE)
dom.setMemoryFlags(4 * 1024 * 1024, libvirt.VIR_DOMAIN_AFFECT_LIVE)  # KiB

# Pin vCPU
dom.pinVcpu(0, [True, False, True, False])  # pin vCPU 0 to host CPUs 0,2

# Get guest IP addresses (via agent)
ifaces = dom.interfaceAddresses(
    libvirt.VIR_DOMAIN_INTERFACE_ADDRESSES_SRC_AGENT, 0)
for name, val in ifaces.items():
    print(f"Interface {name}: MAC={val['hwaddr']}")
    for addr in val['addrs']:
        print(f"  {addr['addr']}/{addr['prefix']} (type={addr['type']})")

# Screenshots
stream = conn.newStream(0)
mime = dom.screenshot(stream, 0, 0)
with open('/tmp/screenshot.ppm', 'wb') as f:
    while True:
        data = stream.recv(65536)
        if not data:
            break
        f.write(data)
stream.finish()
```

### Statistics and Monitoring

```python
# CPU stats
stats = dom.getCPUStats(True)   # total
print(f"CPU time: {stats[0]['cpu_time']} ns")

# Memory stats (requires balloon driver)
mem = dom.memoryStats()
print(f"RSS: {mem.get('rss', 0)} KiB")
print(f"Available: {mem.get('available', 0)} KiB")
print(f"Unused: {mem.get('unused', 0)} KiB")

# Block stats
block = dom.blockStats('vda')
# (rd_req, rd_bytes, wr_req, wr_bytes, errors)

# Interface stats
net = dom.interfaceStats('vnet0')
# (rx_bytes, rx_packets, rx_errors, rx_drops,
#  tx_bytes, tx_packets, tx_errors, tx_drops)

# Block info
info = dom.blockInfo('vda')
# (capacity, allocation, physical) in bytes

# Job info (migration progress, etc.)
job = dom.jobInfo()
job = dom.jobStats()
```

### Snapshot Management

```python
# Create snapshot
snap_xml = """<domainsnapshot>
  <name>snap1</name>
  <description>Before update</description>
</domainsnapshot>"""
snap = dom.snapshotCreateXML(snap_xml, 0)

# List snapshots
snapshots = dom.listAllSnapshots(0)
for snap in snapshots:
    print(f"Snapshot: {snap.getName()}")

# Revert
snap = dom.snapshotLookupByName('snap1')
dom.revertToSnapshot(snap, 0)

# Delete
snap.delete(0)
```

### Migration

```python
# Live migration
dest_conn = libvirt.open('qemu+ssh://dest-host/system')
dom.migrate(dest_conn,
            libvirt.VIR_MIGRATE_LIVE |
            libvirt.VIR_MIGRATE_PERSISTENT |
            libvirt.VIR_MIGRATE_UNDEFINE_SOURCE,
            None, None, 0)

# Migration with bandwidth limit
dom.migrate(dest_conn,
            libvirt.VIR_MIGRATE_LIVE |
            libvirt.VIR_MIGRATE_PEER2PEER |
            libvirt.VIR_MIGRATE_TUNNELLED,
            None, None, 100)  # 100 MiB/s

# Peer-to-peer migration (dest URI instead of connection)
dom.migrate2(dest_conn, None,
             libvirt.VIR_MIGRATE_LIVE |
             libvirt.VIR_MIGRATE_PEER2PEER,
             None, 'qemu+ssh://dest-host/system', 0)
```

### Event Loop and Callbacks

```python
import libvirt
import time
import threading

# Register the default event loop implementation
libvirt.virEventRegisterDefaultImpl()

def lifecycle_callback(conn, dom, event, detail, opaque):
    events = {0: 'Defined', 1: 'Undefined', 2: 'Started', 3: 'Suspended',
              4: 'Resumed', 5: 'Stopped', 6: 'Shutdown', 7: 'PMSuspended',
              8: 'Crashed'}
    print(f"Domain {dom.name()}: {events.get(event, 'unknown')} (detail={detail})")

def reboot_callback(conn, dom, opaque):
    print(f"Domain {dom.name()}: reboot requested")

def watchdog_callback(conn, dom, action, opaque):
    actions = {0: 'none', 1: 'pause', 2: 'reset', 3: 'poweroff',
               4: 'shutdown', 5: 'debug', 6: 'inject-nmi'}
    print(f"Domain {dom.name()}: watchdog {actions.get(action, 'unknown')}")

def io_error_callback(conn, dom, src_path, dev_alias, action, opaque):
    actions = {0: 'none', 1: 'pause', 2: 'report'}
    print(f"Domain {dom.name()}: I/O error on {dev_alias} ({src_path})")

conn = libvirt.open('qemu:///system')

# Register callbacks
conn.domainEventRegisterAny(None, libvirt.VIR_DOMAIN_EVENT_ID_LIFECYCLE,
                            lifecycle_callback, None)
conn.domainEventRegisterAny(None, libvirt.VIR_DOMAIN_EVENT_ID_REBOOT,
                            reboot_callback, None)
conn.domainEventRegisterAny(None, libvirt.VIR_DOMAIN_EVENT_ID_WATCHDOG,
                            watchdog_callback, None)
conn.domainEventRegisterAny(None, libvirt.VIR_DOMAIN_EVENT_ID_IO_ERROR_REASON,
                            io_error_callback, None)

# Run event loop (blocking — run in a thread for production)
def event_loop():
    while True:
        libvirt.virEventRunDefaultImpl()

event_thread = threading.Thread(target=event_loop, daemon=True)
event_thread.start()

# Keep alive
conn.setKeepAlive(5, 3)   # 5 second interval, 3 retries

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    pass
finally:
    conn.close()
```

### Storage Operations

```python
# List storage pools
pools = conn.listAllStoragePools(0)
for pool in pools:
    info = pool.info()
    # [state, capacity, allocation, available]
    print(f"Pool {pool.name()}: {info[3] / (1024**3):.1f} GiB free")

# Get pool and list volumes
pool = conn.storagePoolLookupByName('default')
pool.refresh(0)
vols = pool.listAllVolumes(0)
for vol in vols:
    info = vol.info()
    # [type, capacity, allocation]
    print(f"  {vol.name()}: {info[1] / (1024**3):.1f} GiB")

# Create volume
vol_xml = """<volume type='file'>
  <name>new-vol.qcow2</name>
  <capacity unit='GiB'>20</capacity>
  <target><format type='qcow2'/></target>
</volume>"""
vol = pool.createXML(vol_xml, 0)

# Clone volume
pool.createXMLFrom(vol_xml, source_vol, 0)

# Delete volume
vol = pool.storageVolLookupByName('old-vol.qcow2')
vol.delete(0)

# Upload/download via stream
stream = conn.newStream(0)
vol.upload(stream, 0, 0, 0)
with open('/path/to/local/file', 'rb') as f:
    while True:
        data = f.read(65536)
        if not data:
            break
        stream.send(data)
stream.finish()
```

### Network Operations

```python
# List networks
networks = conn.listAllNetworks(0)
for net in networks:
    print(f"Network {net.name()}: active={net.isActive()}")

# Get network info
net = conn.networkLookupByName('default')
xml = net.XMLDesc(0)
print(f"Bridge: {net.bridgeName()}")

# DHCP leases
leases = net.DHCPLeases()
for lease in leases:
    print(f"  {lease['mac']} -> {lease['ipaddr']} ({lease['hostname']})")

# Define new network
net_xml = """<network>
  <name>test-net</name>
  <bridge name='virbr-test'/>
  <forward mode='nat'/>
  <ip address='10.0.0.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.0.100' end='10.0.0.200'/>
    </dhcp>
  </ip>
</network>"""
net = conn.networkDefineXML(net_xml)
net.create()
net.setAutostart(True)
```

### Error Handling

```python
import libvirt

# Global error handler
def error_handler(ctx, err):
    pass   # suppress default stderr output

libvirt.registerErrorHandler(error_handler, None)

# Exception-based handling
try:
    conn = libvirt.open('qemu:///system')
    dom = conn.lookupByName('nonexistent')
except libvirt.libvirtError as e:
    print(f"Error code: {e.get_error_code()}")
    print(f"Error domain: {e.get_error_domain()}")
    print(f"Message: {e.get_error_message()}")

    # Common error codes
    # VIR_ERR_NO_DOMAIN = 42
    # VIR_ERR_OPERATION_DENIED = 60
    # VIR_ERR_OPERATION_INVALID = 55
    # VIR_ERR_INTERNAL_ERROR = 1
    # VIR_ERR_NO_CONNECT = 5
```

---

## Go Bindings (libvirt-go-module)

### Installation

```bash
# Install C library and headers
dnf install libvirt-devel     # Fedora/RHEL
apt install libvirt-dev       # Debian/Ubuntu

# Go module
go get libvirt.org/go/libvirt
```

### Basic Usage

```go
package main

import (
    "fmt"
    "log"

    libvirt "libvirt.org/go/libvirt"
)

func main() {
    conn, err := libvirt.NewConnect("qemu:///system")
    if err != nil {
        log.Fatalf("Failed to connect: %v", err)
    }
    defer conn.Close()

    // Host info
    hostname, _ := conn.GetHostname()
    fmt.Printf("Hostname: %s\n", hostname)

    // List domains
    domains, err := conn.ListAllDomains(libvirt.CONNECT_LIST_DOMAINS_ACTIVE |
        libvirt.CONNECT_LIST_DOMAINS_INACTIVE)
    if err != nil {
        log.Fatal(err)
    }

    for _, dom := range domains {
        name, _ := dom.GetName()
        state, _, _ := dom.GetState()
        active, _ := dom.IsActive()
        fmt.Printf("Domain: %s, state=%d, active=%v\n", name, state, active)
        dom.Free()
    }
}
```

### Domain Operations

```go
// Lookup domain
dom, err := conn.LookupDomainByName("vm1")
if err != nil {
    log.Fatal(err)
}
defer dom.Free()

// Get info
info, err := dom.GetInfo()
fmt.Printf("State: %d, Memory: %d KiB, vCPUs: %d\n",
    info.State, info.Memory, info.NrVirtCpu)

// Lifecycle
dom.Create()
dom.Shutdown()
dom.Destroy()

// Get XML
xml, err := dom.GetXMLDesc(0)

// Define domain
xml := `<domain type='kvm'>...</domain>`
dom, err := conn.DomainDefineXML(xml)

// Get interface addresses
ifaces, err := dom.ListAllInterfaceAddresses(
    libvirt.DOMAIN_INTERFACE_ADDRESSES_SRC_AGENT)
for _, iface := range ifaces {
    fmt.Printf("Interface %s (MAC: %s)\n", iface.Name, iface.Hwaddr)
    for _, addr := range iface.Addrs {
        fmt.Printf("  %s/%d\n", addr.Addr, addr.Prefix)
    }
}
```

### Event Loop

```go
package main

import (
    "fmt"
    "os"
    "os/signal"

    libvirt "libvirt.org/go/libvirt"
)

func main() {
    // Register event loop
    if err := libvirt.EventRegisterDefaultImpl(); err != nil {
        panic(err)
    }

    conn, _ := libvirt.NewConnect("qemu:///system")
    defer conn.Close()

    // Lifecycle callback
    callback := func(c *libvirt.Connect, d *libvirt.Domain,
        event *libvirt.DomainEventLifecycle) {
        name, _ := d.GetName()
        fmt.Printf("Domain %s: event=%d detail=%d\n",
            name, event.Event, event.Detail)
    }

    callbackID, err := conn.DomainEventLifecycleRegister(nil, callback)
    if err != nil {
        panic(err)
    }
    defer conn.DomainEventDeregister(callbackID)

    // Run event loop in goroutine
    go func() {
        for {
            if err := libvirt.EventRunDefaultImpl(); err != nil {
                fmt.Fprintf(os.Stderr, "Event loop error: %v\n", err)
                return
            }
        }
    }()

    // Wait for signal
    sig := make(chan os.Signal, 1)
    signal.Notify(sig, os.Interrupt)
    <-sig
}
```

---

## C API Essentials

```c
#include <libvirt/libvirt.h>
#include <libvirt/virterror.h>
#include <stdio.h>

int main() {
    virConnectPtr conn = virConnectOpen("qemu:///system");
    if (conn == NULL) {
        fprintf(stderr, "Failed to connect\n");
        return 1;
    }

    /* List active domains */
    int *ids;
    int count = virConnectListDomains(conn, ids, 100);
    /* ... or use virConnectListAllDomains for the modern API */

    virDomainPtr *domains;
    unsigned int flags = VIR_CONNECT_LIST_DOMAINS_ACTIVE |
                         VIR_CONNECT_LIST_DOMAINS_INACTIVE;
    int n = virConnectListAllDomains(conn, &domains, flags);
    for (int i = 0; i < n; i++) {
        const char *name = virDomainGetName(domains[i]);
        printf("Domain: %s\n", name);
        virDomainFree(domains[i]);
    }
    free(domains);

    virConnectClose(conn);
    return 0;
}
```

```bash
# Compile
gcc -o vm-list vm-list.c $(pkg-config --cflags --libs libvirt)
```

---

## Common Patterns

### VM Provisioning Script (Python)

```python
#!/usr/bin/env python3
import libvirt
import subprocess
import sys

def create_vm(name, memory_gb=2, vcpus=2, disk_gb=20, network='default'):
    conn = libvirt.open('qemu:///system')

    # Create disk image
    pool = conn.storagePoolLookupByName('default')
    pool_path = '/var/lib/libvirt/images'
    disk_path = f"{pool_path}/{name}.qcow2"
    subprocess.run([
        'qemu-img', 'create', '-f', 'qcow2', disk_path, f'{disk_gb}G'
    ], check=True)
    pool.refresh(0)

    # Define domain
    xml = f"""<domain type='kvm'>
      <name>{name}</name>
      <memory unit='GiB'>{memory_gb}</memory>
      <vcpu>{vcpus}</vcpu>
      <os firmware='efi'>
        <type arch='x86_64' machine='q35'>hvm</type>
        <boot dev='hd'/>
      </os>
      <features><acpi/><apic/></features>
      <cpu mode='host-passthrough'/>
      <devices>
        <disk type='file' device='disk'>
          <driver name='qemu' type='qcow2' cache='none' io='native'/>
          <source file='{disk_path}'/>
          <target dev='vda' bus='virtio'/>
        </disk>
        <interface type='network'>
          <source network='{network}'/>
          <model type='virtio'/>
        </interface>
        <channel type='unix'>
          <target type='virtio' name='org.qemu.guest_agent.0'/>
        </channel>
        <rng model='virtio'>
          <backend model='random'>/dev/urandom</backend>
        </rng>
        <memballoon model='virtio'/>
      </devices>
    </domain>"""

    dom = conn.defineXML(xml)
    dom.setAutostart(True)
    print(f"Created VM: {name}")
    conn.close()

if __name__ == '__main__':
    create_vm(sys.argv[1] if len(sys.argv) > 1 else 'test-vm')
```

### Health Monitor (Python)

```python
#!/usr/bin/env python3
import libvirt
import json
import time

def collect_stats():
    conn = libvirt.openReadOnly('qemu:///system')
    stats = []
    for dom in conn.listAllDomains(libvirt.CONNECT_LIST_DOMAINS_ACTIVE):
        name = dom.name()
        info = dom.info()
        mem = dom.memoryStats()
        entry = {
            'name': name,
            'state': info[0],
            'memory_used_kb': info[2],
            'vcpus': info[3],
            'cpu_time_ns': info[4],
            'memory_rss_kb': mem.get('rss', 0),
            'memory_available_kb': mem.get('available', 0),
        }
        try:
            ifaces = dom.interfaceAddresses(
                libvirt.VIR_DOMAIN_INTERFACE_ADDRESSES_SRC_AGENT, 0)
            entry['interfaces'] = {
                k: v['addrs'] for k, v in ifaces.items()
            }
        except libvirt.libvirtError:
            entry['interfaces'] = {}
        stats.append(entry)
        dom.free()
    conn.close()
    return stats

if __name__ == '__main__':
    print(json.dumps(collect_stats(), indent=2))
```
