# virsh Command Reference

Comprehensive reference for the `virsh` command-line tool — the primary interface for libvirt management.

**Documentation Links:**
- [virsh man page](https://libvirt.org/manpages/virsh.html)
- [virsh command reference](https://libvirt.org/sources/virshcmdref/html/)

---

## Connection and General

```bash
# Connect to local QEMU/KVM (system)
virsh -c qemu:///system

# Connect to remote host via SSH
virsh -c qemu+ssh://root@remote-host/system

# Interactive shell
virsh
virsh # list --all

# Run single command
virsh list --all

# With custom connection URI
virsh --connect qemu:///system list

# Version info
virsh version
virsh version --daemon

# Host info
virsh nodeinfo
virsh nodecpustats
virsh nodememstats
virsh nodesuspend mem 60          # suspend host for 60s

# Hypervisor capabilities
virsh capabilities                 # full XML capabilities
virsh domcapabilities              # domain-specific capabilities
virsh domcapabilities --machine q35 --arch x86_64

# sysinfo (host DMI/SMBIOS data)
virsh sysinfo

# URI of current connection
virsh uri

# Hostname
virsh hostname
```

---

## Domain Lifecycle

```bash
# List domains
virsh list                         # running only
virsh list --all                   # all (including stopped)
virsh list --state-shutoff         # only stopped
virsh list --state-running         # only running
virsh list --autostart             # autostart-enabled
virsh list --with-snapshot         # domains with snapshots
virsh list --name                  # names only (scriptable)

# Define (persistent, from XML)
virsh define vm.xml                # register VM config
virsh define /dev/stdin <<EOF      # inline XML
<domain type='kvm'>...</domain>
EOF

# Create (transient, runs immediately, gone after shutdown)
virsh create vm.xml

# Start / stop / reboot
virsh start vm1
virsh shutdown vm1                 # ACPI graceful shutdown
virsh destroy vm1                  # force stop (like pulling power)
virsh reboot vm1                   # ACPI reboot
virsh reset vm1                    # hard reset (like reset button)

# Shutdown with agent (more reliable for Linux guests)
virsh shutdown vm1 --mode agent
virsh reboot vm1 --mode agent

# Suspend / resume
virsh suspend vm1                  # pause (freeze CPU, keep memory)
virsh resume vm1

# Save / restore (hibernate to disk)
virsh save vm1 /var/lib/libvirt/qemu/save/vm1.save
virsh restore /var/lib/libvirt/qemu/save/vm1.save
virsh save vm1 /tmp/vm1.save --bypass-cache --running  # resume running after restore

# Managed save (save state, auto-restore on next start)
virsh managedsave vm1
virsh start vm1                    # resumes from saved state
virsh managedsave-remove vm1       # discard saved state

# Undefine (remove persistent config)
virsh undefine vm1
virsh undefine vm1 --remove-all-storage    # also delete disk images
virsh undefine vm1 --nvram                 # also remove UEFI NVRAM
virsh undefine vm1 --managed-save          # also remove managed save
virsh undefine vm1 --snapshots-metadata    # also remove snapshot metadata

# Autostart
virsh autostart vm1                # start on host boot
virsh autostart --disable vm1

# Rename
virsh domrename old-name new-name  # domain must be shut off

# Domain ID, UUID, info
virsh domid vm1
virsh domuuid vm1
virsh domname 5                    # name from ID
virsh dominfo vm1
virsh domstate vm1
virsh domstate vm1 --reason        # state with reason
```

---

## Domain Configuration

```bash
# Dump XML
virsh dumpxml vm1                  # live (running) config
virsh dumpxml --inactive vm1       # persistent config (ignoring live changes)
virsh dumpxml --security-info vm1  # include security-sensitive data
virsh dumpxml --migratable vm1     # migration-safe version

# Edit XML (opens $EDITOR)
virsh edit vm1

# Set memory
virsh setmem vm1 4G                # set current memory (balloon)
virsh setmem vm1 4G --live         # apply to running VM
virsh setmem vm1 4G --config       # apply to persistent config
virsh setmem vm1 4G --live --config # both
virsh setmaxmem vm1 8G --config    # set maximum memory (requires restart)

# Set vCPUs
virsh setvcpus vm1 4               # set active vCPU count
virsh setvcpus vm1 4 --live
virsh setvcpus vm1 4 --config
virsh setvcpus vm1 8 --maximum --config  # set max vCPU count

# CPU pinning
virsh vcpupin vm1 0 2              # pin vCPU 0 to host CPU 2
virsh vcpupin vm1 1 4-7            # pin vCPU 1 to CPUs 4-7
virsh vcpupin vm1                  # show current pinning
virsh emulatorpin vm1 0,1          # pin emulator threads

# CPU info
virsh vcpuinfo vm1
virsh vcpucount vm1

# Get/set scheduler parameters (CPU limits)
virsh schedinfo vm1
virsh schedinfo vm1 --set cpu_shares=2048
virsh schedinfo vm1 --set vcpu_quota=50000 --set vcpu_period=100000

# Get/set block I/O parameters
virsh blkiotune vm1
virsh blkiotune vm1 --weight 500

# Get/set memory parameters
virsh memtune vm1
virsh memtune vm1 --hard-limit 8388608   # in KiB

# Set NUMA parameters
virsh numatune vm1 --mode strict --nodeset 0-1

# Set metadata
virsh metadata vm1 --uri "http://example.com/custom" --set "<mydata>foo</mydata>"
virsh metadata vm1 --uri "http://example.com/custom" --get
virsh desc vm1 "Production web server"       # set description
virsh desc vm1                                # get description
```

---

## Device Hotplug

```bash
# Attach disk
virsh attach-disk vm1 /var/lib/libvirt/images/data.qcow2 vdb \
  --driver qemu --subdriver qcow2 --targetbus virtio --live

# Detach disk
virsh detach-disk vm1 vdb --live

# Attach network interface
virsh attach-interface vm1 network default --model virtio --live

# Detach network interface
virsh detach-interface vm1 network --mac 52:54:00:aa:bb:cc --live

# Attach device from XML file
virsh attach-device vm1 disk-device.xml --live
virsh attach-device vm1 disk-device.xml --config     # persistent
virsh attach-device vm1 disk-device.xml --live --config  # both

# Detach device from XML
virsh detach-device vm1 disk-device.xml --live

# Update device (change existing device config)
virsh update-device vm1 updated-nic.xml --live

# Attach USB device
virsh attach-device vm1 /dev/stdin --live <<EOF
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x1234'/>
    <product id='0x5678'/>
  </source>
</hostdev>
EOF

# Attach PCI device (VFIO passthrough)
virsh attach-device vm1 /dev/stdin --live <<EOF
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address domain='0x0000' bus='0x03' slot='0x00' function='0x0'/>
  </source>
</hostdev>
EOF

# Change media (CD-ROM)
virsh change-media vm1 sdb /path/to/new.iso --live
virsh change-media vm1 sdb --eject --live
virsh change-media vm1 sdb --insert /path/to/new.iso --live
```

---

## Monitoring and Statistics

```bash
# Domain info summary
virsh dominfo vm1

# CPU statistics
virsh cpu-stats vm1
virsh cpu-stats vm1 --total

# Memory statistics (requires balloon driver)
virsh dommemstat vm1

# Block device statistics
virsh domblkstat vm1 vda
virsh domblklist vm1               # list block devices
virsh domblkinfo vm1 vda           # capacity/allocation/physical

# Network interface statistics
virsh domifstat vm1 vnet0
virsh domiflist vm1                # list interfaces
virsh domifaddr vm1                # get guest IP addresses
virsh domifaddr vm1 --source agent # via guest agent (most reliable)
virsh domifaddr vm1 --source lease # from DHCP leases
virsh domifaddr vm1 --source arp   # from ARP table

# Job info (for long-running operations like migration)
virsh domjobinfo vm1
virsh domjobinfo vm1 --completed   # last completed job
virsh domjobabort vm1              # cancel running job

# Display URL (VNC/SPICE)
virsh domdisplay vm1

# Screenshot
virsh screenshot vm1 /tmp/vm1-screenshot.ppm

# Time (requires guest agent)
virsh domtime vm1
virsh domtime vm1 --now            # sync to host time
virsh domtime vm1 --sync           # sync via NTP in guest

# Guest agent commands
virsh qemu-agent-command vm1 '{"execute":"guest-info"}'
virsh qemu-agent-command vm1 '{"execute":"guest-ping"}'
virsh qemu-agent-command vm1 '{"execute":"guest-network-get-interfaces"}'
virsh qemu-agent-command vm1 '{"execute":"guest-get-osinfo"}'
virsh qemu-agent-command vm1 '{"execute":"guest-exec","arguments":{"path":"/bin/ls","arg":["-la","/tmp"]}}'

# Guest filesystem info
virsh guestinfo vm1 --os
virsh guestinfo vm1 --filesystem
virsh guestinfo vm1 --hostname
virsh guestinfo vm1 --timezone

# QEMU monitor (direct QEMU commands — advanced)
virsh qemu-monitor-command vm1 '{"execute":"query-status"}'
virsh qemu-monitor-command vm1 --hmp 'info block'
virsh qemu-monitor-command vm1 --hmp 'info chardev'
virsh qemu-monitor-command vm1 --hmp 'info pci'
```

---

## Snapshot Management

```bash
# Create snapshot
virsh snapshot-create-as vm1 snap1 "Description of snapshot"

# Create disk-only snapshot (live, no memory)
virsh snapshot-create-as vm1 snap1 --disk-only --atomic

# Create snapshot with memory state
virsh snapshot-create-as vm1 snap1 --memspec file=/tmp/vm1-snap-mem

# Create snapshot from XML
virsh snapshot-create vm1 snap.xml

# List snapshots
virsh snapshot-list vm1
virsh snapshot-list vm1 --tree     # tree view
virsh snapshot-list vm1 --name     # names only

# Snapshot info
virsh snapshot-info vm1 snap1
virsh snapshot-dumpxml vm1 snap1

# Revert to snapshot
virsh snapshot-revert vm1 snap1
virsh snapshot-revert vm1 snap1 --running   # revert and start
virsh snapshot-revert vm1 snap1 --paused    # revert and pause

# Delete snapshot
virsh snapshot-delete vm1 snap1
virsh snapshot-delete vm1 snap1 --children          # delete with children
virsh snapshot-delete vm1 snap1 --children-only     # delete only children
virsh snapshot-delete vm1 snap1 --metadata           # metadata only

# Current snapshot
virsh snapshot-current vm1
virsh snapshot-current vm1 snap1   # set current snapshot

# Parent snapshot
virsh snapshot-parent vm1 snap1

# Edit snapshot
virsh snapshot-edit vm1 snap1      # opens $EDITOR
```

---

## Block Device Operations

```bash
# Block copy (copy disk to new image while VM runs)
virsh blockcopy vm1 vda /var/lib/libvirt/images/vm1-copy.qcow2 \
  --wait --verbose --finish

# Block copy with format conversion
virsh blockcopy vm1 vda /new/path/vm1.qcow2 \
  --format qcow2 --wait --verbose --pivot

# Block commit (flatten snapshot chain)
virsh blockcommit vm1 vda --active --wait --verbose --pivot

# Block pull (flatten backing chain into active layer)
virsh blockpull vm1 vda --wait --verbose

# Block resize
virsh blockresize vm1 vda 100G

# Block job info
virsh blockjob vm1 vda --info
virsh blockjob vm1 vda --abort     # cancel
virsh blockjob vm1 vda --bandwidth 50  # limit speed (MiB/s)

# Disk I/O throttling
virsh blkdeviotune vm1 vda --read-bytes-sec 10485760    # 10 MB/s
virsh blkdeviotune vm1 vda --write-bytes-sec 5242880    # 5 MB/s
virsh blkdeviotune vm1 vda --read-iops-sec 1000
virsh blkdeviotune vm1 vda --write-iops-sec 500
virsh blkdeviotune vm1 vda         # show current settings
```

---

## Network Management

```bash
# List networks
virsh net-list --all

# Network info
virsh net-info default
virsh net-dumpxml default
virsh net-uuid default

# Create/define network
virsh net-define network.xml       # persistent
virsh net-create network.xml       # transient

# Start/stop network
virsh net-start default
virsh net-destroy default

# Autostart
virsh net-autostart default
virsh net-autostart --disable default

# Edit network
virsh net-edit default

# Undefine network
virsh net-undefine isolated-net

# DHCP leases
virsh net-dhcp-leases default

# Update network (add/modify/delete elements live)
virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:aa:bb:cc' name='vm1' ip='192.168.122.100'/>" \
  --live --config

virsh net-update default delete ip-dhcp-host \
  "<host mac='52:54:00:aa:bb:cc'/>" \
  --live --config

# Add port forwarding
virsh net-update default add forward-nat-rules \
  "<rule>" --live --config

# Network event monitoring
virsh net-event --event lifecycle --loop
```

---

## Storage Pool Management

```bash
# List pools
virsh pool-list --all
virsh pool-list --type dir         # filter by type

# Pool info
virsh pool-info default
virsh pool-dumpxml default
virsh pool-uuid default

# Define pool
virsh pool-define-as mypool dir --target /data/vms
virsh pool-define pool.xml

# Create/build/start pool
virsh pool-build mypool
virsh pool-start mypool
virsh pool-autostart mypool

# Refresh pool (rescan contents)
virsh pool-refresh mypool

# Stop/delete pool
virsh pool-destroy mypool          # deactivate
virsh pool-delete mypool           # remove underlying storage
virsh pool-undefine mypool         # remove pool definition

# Define common pool types
virsh pool-define-as lvm-pool logical \
  --source-name vg_vms --target /dev/vg_vms

virsh pool-define-as nfs-pool netfs \
  --source-host nfs-server --source-path /exports/vms --target /mnt/nfs-vms

virsh pool-define-as iscsi-pool iscsi \
  --source-host iscsi-server --source-dev iqn.2024-01.com.example:storage

virsh pool-define-as rbd-pool rbd \
  --source-host mon1,mon2,mon3 --source-name libvirt-pool \
  --auth-type ceph --auth-username libvirt --secret-uuid UUID

# Pool event monitoring
virsh pool-event --event lifecycle --loop
```

---

## Storage Volume Management

```bash
# List volumes
virsh vol-list default
virsh vol-list default --details

# Volume info
virsh vol-info /var/lib/libvirt/images/vm1.qcow2
virsh vol-info vm1.qcow2 --pool default
virsh vol-dumpxml vm1.qcow2 --pool default

# Create volume
virsh vol-create-as default vm1.qcow2 20G --format qcow2
virsh vol-create-as default vm1-data.raw 50G --format raw
virsh vol-create-as default vm1-thin.qcow2 100G --format qcow2 --prealloc-metadata

# Create volume from XML
virsh vol-create default vol.xml

# Clone volume
virsh vol-clone --pool default vm1.qcow2 vm2.qcow2

# Resize volume
virsh vol-resize vm1.qcow2 --pool default 40G
virsh vol-resize vm1.qcow2 --pool default +10G   # grow by 10G

# Download/upload volume
virsh vol-download --pool default vm1.qcow2 /backup/vm1.qcow2
virsh vol-upload --pool default vm1.qcow2 /backup/vm1.qcow2

# Wipe volume (secure erase)
virsh vol-wipe vm1.qcow2 --pool default
virsh vol-wipe vm1.qcow2 --pool default --algorithm dod  # DoD 5220.22-M

# Delete volume
virsh vol-delete vm1.qcow2 --pool default

# Volume path
virsh vol-path vm1.qcow2 --pool default
virsh vol-key vm1.qcow2 --pool default
```

---

## Migration

```bash
# Live migration (shared storage)
virsh migrate --live vm1 qemu+ssh://dest-host/system

# Live migration with options
virsh migrate --live --persistent --undefinesource \
  --verbose --abort-on-error \
  vm1 qemu+ssh://dest-host/system

# Live migration with storage copy (no shared storage needed)
virsh migrate --live --copy-storage-all \
  --verbose vm1 qemu+ssh://dest-host/system

# Offline migration (copy config only)
virsh migrate --offline --persistent \
  vm1 qemu+ssh://dest-host/system

# Post-copy migration (start on dest before complete transfer)
virsh migrate --live --postcopy --postcopy-after-precopy \
  vm1 qemu+ssh://dest-host/system

# Migration with bandwidth limit
virsh migrate --live --bandwidth 100 \    # MiB/s
  vm1 qemu+ssh://dest-host/system

# Migration with auto-converge (throttle guest CPU to converge)
virsh migrate --live --auto-converge \
  vm1 qemu+ssh://dest-host/system

# Migration with compression
virsh migrate --live --compressed \
  vm1 qemu+ssh://dest-host/system

# Migration with TLS
virsh migrate --live --tls \
  vm1 qemu+tls://dest-host/system

# Monitor migration progress
virsh domjobinfo vm1
virsh domjobinfo vm1 --completed

# Cancel migration
virsh domjobabort vm1

# Set migration speed
virsh migrate-setspeed vm1 200    # MiB/s
virsh migrate-getspeed vm1

# Set/get migration downtime
virsh migrate-setmaxdowntime vm1 500   # milliseconds
virsh migrate-getmaxdowntime vm1

# Migration capabilities
virsh migrate-compcache vm1       # get compression cache size
virsh migrate-compcache vm1 256   # set to 256 MiB
```

---

## Node Device Management

```bash
# List all node devices
virsh nodedev-list
virsh nodedev-list --cap pci       # PCI devices only
virsh nodedev-list --cap usb_device
virsh nodedev-list --cap net
virsh nodedev-list --cap scsi
virsh nodedev-list --cap storage
virsh nodedev-list --tree          # hierarchical tree view

# Device details
virsh nodedev-dumpxml pci_0000_01_00_0
virsh nodedev-info pci_0000_01_00_0

# Detach device from host (for VFIO passthrough)
virsh nodedev-detach pci_0000_01_00_0
virsh nodedev-detach pci_0000_01_00_0 --driver vfio

# Reattach device to host
virsh nodedev-reattach pci_0000_01_00_0

# Reset device
virsh nodedev-reset pci_0000_01_00_0

# Create mediated device (vGPU)
virsh nodedev-define mdev.xml
virsh nodedev-start mdev_uuid
virsh nodedev-destroy mdev_uuid

# Node device events
virsh nodedev-event --event lifecycle --loop

# Autostart node device
virsh nodedev-autostart mdev_uuid
```

---

## Secret Management

```bash
# List secrets
virsh secret-list

# Define secret
virsh secret-define secret.xml

# Set secret value
virsh secret-set-value UUID $(echo -n 'password' | base64)

# Get secret value
virsh secret-get-value UUID

# Delete secret
virsh secret-undefine UUID

# Dump secret XML
virsh secret-dumpxml UUID

# Common secret types:
# Ceph authentication:
cat <<EOF | virsh secret-define /dev/stdin
<secret ephemeral='no' private='no'>
  <uuid>a1b2c3d4-...</uuid>
  <usage type='ceph'>
    <name>client.libvirt secret</name>
  </usage>
</secret>
EOF
virsh secret-set-value a1b2c3d4-... $(cat /etc/ceph/ceph.client.libvirt.keyring | grep key | awk '{print $3}')

# iSCSI CHAP:
cat <<EOF | virsh secret-define /dev/stdin
<secret ephemeral='no' private='no'>
  <usage type='iscsi'>
    <target>iscsi-chap-secret</target>
  </usage>
</secret>
EOF

# Volume encryption (LUKS):
cat <<EOF | virsh secret-define /dev/stdin
<secret ephemeral='no' private='no'>
  <usage type='volume'>
    <volume>/var/lib/libvirt/images/encrypted.qcow2</volume>
  </usage>
</secret>
EOF
```

---

## Network Filter (nwfilter)

```bash
# List filters
virsh nwfilter-list

# Dump filter XML
virsh nwfilter-dumpxml clean-traffic

# Define filter
virsh nwfilter-define filter.xml

# Delete filter
virsh nwfilter-undefine my-filter

# Edit filter
virsh nwfilter-edit clean-traffic

# List filter bindings
virsh nwfilter-binding-list
virsh nwfilter-binding-dumpxml vnet0
```

---

## Event Monitoring

```bash
# Monitor all domain events
virsh event --all --loop

# Monitor specific event type
virsh event --event lifecycle --loop
virsh event --event reboot --loop
virsh event --event watchdog --loop
virsh event --event io-error --loop
virsh event --event graphics --loop
virsh event --event block-job --loop
virsh event --event device-removal-failed --loop
virsh event --event agent-lifecycle --loop

# Monitor specific domain
virsh event vm1 --event lifecycle --loop

# Timeout
virsh event --event lifecycle --timeout 60   # seconds, 0 = forever

# Network events
virsh net-event --event lifecycle --loop

# Storage pool events
virsh pool-event --event lifecycle --loop
virsh pool-event --event refresh --loop

# Node device events
virsh nodedev-event --event lifecycle --loop
virsh nodedev-event --event update --loop

# Secret events
virsh secret-event --event lifecycle --loop
```

---

## Backup and Checkpoint

```bash
# Create checkpoint (incremental backup tracking)
virsh checkpoint-create-as vm1 chk1 "Checkpoint 1"

# List checkpoints
virsh checkpoint-list vm1
virsh checkpoint-list vm1 --tree

# Dump checkpoint info
virsh checkpoint-dumpxml vm1 chk1
virsh checkpoint-info vm1 chk1

# Delete checkpoint
virsh checkpoint-delete vm1 chk1

# Backup (pull mode — access via NBD)
virsh backup-begin vm1 backup.xml
# Then connect with: qemu-nbd / nbdcopy / nbdinfo

# Backup with checkpoint for incremental
virsh backup-begin vm1 backup.xml checkpointxml.xml

# Check backup job
virsh domjobinfo vm1
```

---

## Useful Scripting Patterns

```bash
# Get IP address of a domain
virsh domifaddr vm1 --source agent | awk 'NR>2{print $4}' | cut -d/ -f1

# Wait for domain to shut off
while virsh domstate vm1 2>/dev/null | grep -q running; do sleep 1; done

# List all domains with their states
virsh list --all --name | while read name; do
  [ -z "$name" ] && continue
  state=$(virsh domstate "$name")
  echo "$name: $state"
done

# Bulk shutdown all running VMs
virsh list --name --state-running | xargs -I{} virsh shutdown {}

# Export domain config for backup
virsh list --all --name | while read name; do
  [ -z "$name" ] && continue
  virsh dumpxml "$name" > "/backup/xml/${name}.xml"
done

# Get total vCPU and memory allocation
virsh list --name --state-running | while read name; do
  [ -z "$name" ] && continue
  vcpus=$(virsh vcpucount "$name" --current)
  mem=$(virsh dominfo "$name" | awk '/Used memory/{print $3}')
  echo "$name: ${vcpus} vCPUs, ${mem} KiB"
done

# Find domains using a specific disk image
virsh list --all --name | while read name; do
  [ -z "$name" ] && continue
  if virsh domblklist "$name" | grep -q "target-image.qcow2"; then
    echo "$name uses target-image.qcow2"
  fi
done
```
