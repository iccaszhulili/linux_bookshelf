# libvirt Hooks

Comprehensive reference for libvirt hook scripts — custom actions triggered by domain lifecycle events, network changes, and daemon operations.

**Documentation Links:**
- [Hook Scripts](https://libvirt.org/hooks.html)

---

## Overview

libvirt hooks are executable scripts placed in `/etc/libvirt/hooks/` that libvirt invokes at specific lifecycle events. They run synchronously — libvirt waits for the hook to complete before proceeding.

```
/etc/libvirt/hooks/
├── daemon        # Called when libvirtd starts/stops/reloads
├── qemu          # Called on QEMU/KVM domain events
├── lxc           # Called on LXC container events
├── libxl         # Called on Xen (libxl) domain events
└── network       # Called on virtual network events
```

Each hook script receives:
1. **Positional arguments** — object name, action, sub-action, extra
2. **Stdin** — full XML definition of the object (domain XML, network XML)

The script must be:
- Executable (`chmod +x`)
- Owned by root
- Return 0 for success (non-zero blocks the operation)

---

## Hook Arguments

### qemu Hook

```
/etc/libvirt/hooks/qemu <domain_name> <action> <sub-action> -
```

| Action | Sub-Action | When | Stdin |
|--------|-----------|------|-------|
| `prepare` | `begin` | Before VM resources are allocated | Domain XML |
| `start` | `begin` | After QEMU process started, before VM boot | Domain XML |
| `started` | `begin` | After VM is fully running | Domain XML |
| `stopped` | `end` | After QEMU process exits | Domain XML |
| `release` | `end` | After all resources released | Domain XML |
| `migrate` | `begin` | On source, before migration starts | Domain XML |
| `migrate` | `end` | On source, after migration completes | Domain XML |
| `restore` | `begin` | Before restoring saved VM | Domain XML |
| `reconnect` | `begin` | When libvirtd reconnects to running QEMU | Domain XML |
| `attach` | `begin` | When device is hot-attached | Domain XML |

**Execution order for VM lifecycle:**
```
Start:    prepare/begin → start/begin → started/begin
Stop:     stopped/end → release/end
Migrate:  (source) migrate/begin → stopped/end → release/end
          (dest)   prepare/begin → start/begin → started/begin
```

### network Hook

```
/etc/libvirt/hooks/network <network_name> <action> <sub-action> -
```

| Action | Sub-Action | When |
|--------|-----------|------|
| `start` | `begin` | Before network starts |
| `started` | `begin` | After network is active |
| `stopped` | `end` | After network stops |
| `updated` | `begin` | After network config updated |
| `plugged` | `begin` | After a VM NIC connects |
| `unplugged` | `begin` | After a VM NIC disconnects |
| `port-created` | `begin` | After port allocated |
| `port-deleted` | `begin` | After port released |

### daemon Hook

```
/etc/libvirt/hooks/daemon - <action> - -
```

| Action | When |
|--------|------|
| `start` | Daemon is starting |
| `shutdown` | Daemon is stopping |
| `reload` | Daemon config reloaded (SIGHUP) |

---

## Hook Script Structure

### Basic Template

```bash
#!/bin/bash

DOMAIN="$1"
ACTION="$2"
SUB_ACTION="$3"
EXTRA="$4"

# Read domain XML from stdin
DOMAIN_XML=$(cat)

case "$ACTION" in
  prepare)
    # Before VM resources allocated
    ;;
  start)
    # After QEMU started, before boot
    ;;
  started)
    # VM is fully running
    ;;
  stopped)
    # VM has stopped
    ;;
  release)
    # All resources released
    ;;
esac

exit 0
```

### Dispatcher Pattern (Multi-Script)

For complex setups, use a dispatcher that calls per-domain scripts:

```bash
#!/bin/bash
# /etc/libvirt/hooks/qemu

DOMAIN="$1"
ACTION="$2"
SUB_ACTION="$3"

HOOKDIR="/etc/libvirt/hooks/qemu.d"

# Run global hooks
if [ -d "$HOOKDIR/global/$ACTION" ]; then
  for script in "$HOOKDIR/global/$ACTION"/*; do
    [ -x "$script" ] && "$script" "$@"
  done
fi

# Run per-domain hooks
if [ -d "$HOOKDIR/$DOMAIN/$ACTION" ]; then
  for script in "$HOOKDIR/$DOMAIN/$ACTION"/*; do
    [ -x "$script" ] && "$script" "$@"
  done
fi

exit 0
```

Directory structure:
```
/etc/libvirt/hooks/
├── qemu                                    # dispatcher script
└── qemu.d/
    ├── global/
    │   ├── started/
    │   │   └── notify.sh                   # runs for all VMs on start
    │   └── stopped/
    │       └── cleanup.sh
    └── vm1/
        ├── prepare/
        │   └── 01-setup-network.sh
        ├── started/
        │   └── 01-port-forward.sh
        └── stopped/
            └── 01-remove-port-forward.sh
```

---

## Practical Examples

### Port Forwarding (NAT)

Forward host ports to VM on start, remove on stop:

```bash
#!/bin/bash
# /etc/libvirt/hooks/qemu

DOMAIN="$1"
ACTION="$2"

# Only handle specific VMs
if [ "$DOMAIN" != "webserver" ]; then
  exit 0
fi

GUEST_IP="192.168.122.10"
HOST_IP="0.0.0.0"

# Port mappings: host_port:guest_port
PORTS=("80:80" "443:443" "2222:22")

add_rules() {
  for mapping in "${PORTS[@]}"; do
    HOST_PORT="${mapping%%:*}"
    GUEST_PORT="${mapping##*:}"
    iptables -t nat -A PREROUTING -d "$HOST_IP" -p tcp --dport "$HOST_PORT" \
      -j DNAT --to-destination "$GUEST_IP:$GUEST_PORT"
    iptables -I FORWARD -p tcp -d "$GUEST_IP" --dport "$GUEST_PORT" \
      -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
  done
}

remove_rules() {
  for mapping in "${PORTS[@]}"; do
    HOST_PORT="${mapping%%:*}"
    GUEST_PORT="${mapping##*:}"
    iptables -t nat -D PREROUTING -d "$HOST_IP" -p tcp --dport "$HOST_PORT" \
      -j DNAT --to-destination "$GUEST_IP:$GUEST_PORT" 2>/dev/null
    iptables -D FORWARD -p tcp -d "$GUEST_IP" --dport "$GUEST_PORT" \
      -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT 2>/dev/null
  done
}

case "$ACTION" in
  started)
    add_rules
    ;;
  stopped)
    remove_rules
    ;;
esac

exit 0
```

### GPU Passthrough (VFIO Bind/Unbind)

```bash
#!/bin/bash
# /etc/libvirt/hooks/qemu

DOMAIN="$1"
ACTION="$2"

[ "$DOMAIN" != "gpu-vm" ] && exit 0

GPU_PCI="0000:01:00.0"
GPU_AUDIO="0000:01:00.1"
GPU_DRIVER="nvidia"        # or "amdgpu"

case "$ACTION" in
  prepare)
    # Unbind GPU from host driver, bind to VFIO
    echo "$GPU_PCI" > /sys/bus/pci/drivers/${GPU_DRIVER}/unbind 2>/dev/null
    echo "$GPU_AUDIO" > /sys/bus/pci/drivers/snd_hda_intel/unbind 2>/dev/null
    echo "vfio-pci" > /sys/bus/pci/devices/${GPU_PCI}/driver_override
    echo "vfio-pci" > /sys/bus/pci/devices/${GPU_AUDIO}/driver_override
    echo "$GPU_PCI" > /sys/bus/pci/drivers/vfio-pci/bind
    echo "$GPU_AUDIO" > /sys/bus/pci/drivers/vfio-pci/bind
    ;;
  release)
    # Unbind from VFIO, rebind to host driver
    echo "$GPU_PCI" > /sys/bus/pci/drivers/vfio-pci/unbind 2>/dev/null
    echo "$GPU_AUDIO" > /sys/bus/pci/drivers/vfio-pci/unbind 2>/dev/null
    echo "" > /sys/bus/pci/devices/${GPU_PCI}/driver_override
    echo "" > /sys/bus/pci/devices/${GPU_AUDIO}/driver_override
    echo 1 > /sys/bus/pci/devices/${GPU_PCI}/reset 2>/dev/null
    echo "$GPU_PCI" > /sys/bus/pci/drivers/${GPU_DRIVER}/bind 2>/dev/null
    echo "$GPU_AUDIO" > /sys/bus/pci/drivers/snd_hda_intel/bind 2>/dev/null
    ;;
esac

exit 0
```

### CPU Governor Management

Set performance CPU governor when VM starts, restore on stop:

```bash
#!/bin/bash
# /etc/libvirt/hooks/qemu

DOMAIN="$1"
ACTION="$2"

[ "$DOMAIN" != "latency-sensitive-vm" ] && exit 0

CPUS="0 2 4 6"   # pinned host CPUs
GOVERNOR_FILE="/tmp/libvirt-governor-$DOMAIN"

case "$ACTION" in
  start)
    for cpu in $CPUS; do
      cat /sys/devices/system/cpu/cpu${cpu}/cpufreq/scaling_governor \
        >> "$GOVERNOR_FILE"
      echo "performance" > /sys/devices/system/cpu/cpu${cpu}/cpufreq/scaling_governor
    done
    ;;
  release)
    if [ -f "$GOVERNOR_FILE" ]; then
      i=0
      for cpu in $CPUS; do
        governor=$(sed -n "$((i+1))p" "$GOVERNOR_FILE")
        echo "${governor:-schedutil}" > \
          /sys/devices/system/cpu/cpu${cpu}/cpufreq/scaling_governor
        i=$((i+1))
      done
      rm -f "$GOVERNOR_FILE"
    fi
    ;;
esac

exit 0
```

### Notification on VM Events

```bash
#!/bin/bash
# /etc/libvirt/hooks/qemu

DOMAIN="$1"
ACTION="$2"

WEBHOOK_URL="https://hooks.slack.com/services/xxx/yyy/zzz"
HOSTNAME=$(hostname)

notify() {
  local msg="$1"
  curl -s -X POST -H 'Content-Type: application/json' \
    -d "{\"text\": \"$msg\"}" \
    "$WEBHOOK_URL" &>/dev/null &
}

case "$ACTION" in
  started)
    notify "[${HOSTNAME}] VM *${DOMAIN}* started"
    ;;
  stopped)
    notify "[${HOSTNAME}] VM *${DOMAIN}* stopped"
    ;;
  migrate)
    notify "[${HOSTNAME}] VM *${DOMAIN}* migration started"
    ;;
esac

exit 0
```

### Hugepage Allocation

```bash
#!/bin/bash
# /etc/libvirt/hooks/qemu

DOMAIN="$1"
ACTION="$2"

[ "$DOMAIN" != "hugepage-vm" ] && exit 0

HUGEPAGES_NEEDED=2048    # 2048 x 2MiB = 4GiB
NUMA_NODE=0

case "$ACTION" in
  prepare)
    echo "$HUGEPAGES_NEEDED" > \
      /sys/devices/system/node/node${NUMA_NODE}/hugepages/hugepages-2048kB/nr_hugepages
    ;;
  release)
    echo 0 > \
      /sys/devices/system/node/node${NUMA_NODE}/hugepages/hugepages-2048kB/nr_hugepages
    ;;
esac

exit 0
```

### Network Hook — Custom Firewall Rules

```bash
#!/bin/bash
# /etc/libvirt/hooks/network

NETWORK="$1"
ACTION="$2"

[ "$NETWORK" != "default" ] && exit 0

case "$ACTION" in
  started)
    # Allow specific traffic on the bridge
    iptables -I FORWARD -i virbr0 -o virbr0 -j ACCEPT
    # Block inter-VM traffic (isolation)
    # ebtables -I FORWARD --logical-in virbr0 -j DROP
    ;;
  stopped)
    iptables -D FORWARD -i virbr0 -o virbr0 -j ACCEPT 2>/dev/null
    ;;
esac

exit 0
```

---

## Debugging Hooks

```bash
# Add logging to your hook
exec >> /var/log/libvirt/hooks.log 2>&1
echo "$(date): $0 $@"

# Test hook manually (simulate a start event)
echo '<domain type="kvm"><name>test</name></domain>' | \
  /etc/libvirt/hooks/qemu test started begin -

# Check if hook is executable
ls -la /etc/libvirt/hooks/qemu

# Check SELinux context
ls -Z /etc/libvirt/hooks/qemu
# Should be: system_u:object_r:bin_t:s0

# Fix SELinux context if needed
restorecon -v /etc/libvirt/hooks/qemu

# Hooks log (if stderr is captured)
journalctl -u libvirtd | grep -i hook

# Note: hook errors don't appear in QEMU domain logs
# They appear in libvirtd logs
tail -f /var/log/libvirt/libvirtd.log | grep hook
```

---

## Important Notes

- Hooks run as **root** — be careful with security
- Hooks are **synchronous** — long-running hooks delay VM operations
- A **non-zero exit code** blocks the operation (VM won't start, etc.)
- Hooks receive the **full domain XML** on stdin — parse carefully
- Hooks are not called for transient VMs created via the API with certain flags
- After modifying hooks, no daemon restart needed — they're invoked fresh each time
- For complex logic, consider using a proper language (Python) instead of bash
- Keep hooks fast; use backgrounding (`&`) for non-critical notifications
