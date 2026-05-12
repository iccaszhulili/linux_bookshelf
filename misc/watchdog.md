# Watchdog Devices for Virtual Machines

Hardware watchdog timers for VM health monitoring and automatic recovery.

---

## Overview

**Description:** Watchdog timers detect and recover from VM hangs and crashes

**Documentation Links:**
- [Linux Watchdog Documentation](https://www.kernel.org/doc/html/latest/watchdog/watchdog-api.html)
- [libvirt Watchdog](https://libvirt.org/formatdomain.html#watchdog-device)
- [QEMU Watchdog Devices](https://qemu.readthedocs.io/en/latest/system/watchdog.html)

**Topics:** Watchdog devices, automatic recovery, health monitoring, failover

---

## How Watchdog Works

**Mechanism:**
1. Hypervisor provides virtual watchdog hardware
2. Guest OS watchdog daemon (watchdogd) periodically "kicks" the watchdog
3. If guest stops responding, watchdog timer expires
4. Hypervisor takes configured action (reset, poweroff, etc.)

**Use Cases:**
- Automatic recovery from kernel panics
- Detect and recover from deadlocks
- High-availability systems
- Unattended servers
- Critical infrastructure

---

## Watchdog Device Types

### i6300esb (Default)

**Description:** Intel 6300ESB PCI watchdog timer

**Documentation Links:**
- [i6300esb Specification](https://www.intel.com/content/www/us/en/products/sku/31472/intel-6300esb-io-controller-hub/specifications.html)

**libvirt Configuration:**
```xml
<watchdog model='i6300esb' action='reset'>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x0'/>
</watchdog>
```

**Characteristics:**
- PCI device
- Well-supported in Linux
- Default choice for most VMs
- Wide guest OS compatibility

---

### ib700 (ISA Watchdog)

**Description:** ISA-based watchdog device

**libvirt Configuration:**
```xml
<watchdog model='ib700' action='reset'/>
```

**Characteristics:**
- ISA bus device (legacy)
- Simpler than PCI
- Limited functionality
- Use for older systems

---

### diag288 (s390x only)

**Description:** Watchdog for IBM System z

**libvirt Configuration:**
```xml
<watchdog model='diag288' action='reset'/>
```

**Characteristics:**
- S390x architecture only
- IBM mainframe virtualization
- Native watchdog support

---

### virtio-watchdog

**Description:** Paravirtualized watchdog device

**Documentation Links:**
- [virtio-watchdog Specification](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)

**libvirt Configuration:**
```xml
<watchdog model='virtio' action='reset'>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
</watchdog>
```

**QEMU Command Line:**
```bash
-device virtio-watchdog-pci
```

**Advantages:**
- Better performance
- Lower overhead
- Modern paravirtualized design
- Requires virtio drivers in guest

**Requirements:**
- QEMU 7.2+
- Linux kernel 5.19+
- libvirt 8.7+

---

## Watchdog Actions

### Available Actions

**action='reset'** (Recommended)
- Force reset the VM
- Equivalent to hardware reset button
- VM restarts automatically
- Best for automatic recovery

**action='shutdown'**
- Graceful shutdown attempt
- ACPI shutdown signal
- VM stays stopped
- Manual intervention required

**action='poweroff'**
- Hard power off
- Immediate stop, no cleanup
- VM stays stopped
- Use for critical failures

**action='pause'**
- Suspend VM execution
- Preserves VM state
- Allows manual investigation
- Resume with `virsh resume`

**action='none'**
- No automatic action
- Log event only
- External monitoring can detect
- Manual intervention required

**action='dump'**
- Trigger core dump
- Then continue configured action
- Useful for debugging
- Requires core dump configuration

**action='inject-nmi'**
- Inject NMI (Non-Maskable Interrupt)
- Trigger kernel crash dump
- Continue VM after dump
- Debugging kernel issues

---

## Configuration Examples

### High Availability VM

**Automatic recovery with reset:**
```xml
<domain type='kvm'>
  <name>ha-vm</name>
  <memory unit='GiB'>4</memory>
  <vcpu>2</vcpu>
  
  <devices>
    <watchdog model='i6300esb' action='reset'/>
  </devices>
  
  <on_reboot>restart</on_reboot>
  <on_poweroff>destroy</on_poweroff>
  <on_crash>restart</on_crash>
</domain>
```

### Debug-Enabled VM

**Capture crash dump before reset:**
```xml
<watchdog model='i6300esb' action='dump'/>

<!-- Configure crash kernel -->
<os>
  <type arch='x86_64' machine='q35'>hvm</type>
  <kernel>/boot/vmlinuz</kernel>
  <initrd>/boot/initramfs</initrd>
  <cmdline>crashkernel=128M</cmdline>
</os>
```

### Development VM

**Pause for investigation:**
```xml
<watchdog model='i6300esb' action='pause'/>
```

---

## Guest OS Configuration

### Linux Configuration

**Install Watchdog Daemon:**
```bash
# RHEL/CentOS/Fedora
dnf install watchdog

# Ubuntu/Debian
apt install watchdog

# Arch Linux
pacman -S watchdog
```

**Configure Watchdog (/etc/watchdog.conf):**
```bash
# Watchdog device
watchdog-device = /dev/watchdog

# Timeout before action (seconds)
watchdog-timeout = 60

# Test interval (seconds)
interval = 10

# Logging
logtick = 60
log-dir = /var/log/watchdog

# Realtime priority
realtime = yes
priority = 1

# Health checks
max-load-1 = 24
max-load-5 = 18
max-load-15 = 12

# Monitor processes
#pidfile = /var/run/sshd.pid

# Check network interface
#interface = eth0

# Check disk space
#min-memory = 1
```

**Enable and Start:**
```bash
# Enable on boot
systemctl enable watchdog

# Start service
systemctl start watchdog

# Check status
systemctl status watchdog

# View logs
journalctl -u watchdog -f
```

**Test Watchdog:**
```bash
# Verify device exists
ls -l /dev/watchdog*

# Check watchdog capability
wdctl

# Trigger watchdog (DANGEROUS - will reset VM!)
# pkill -9 watchdog
```

---

### systemd Watchdog

**Description:** Built-in systemd watchdog support

**Documentation Links:**
- [systemd Watchdog](https://www.freedesktop.org/software/systemd/man/systemd.service.html#WatchdogSec=)

**Enable System-Wide:**
```bash
# /etc/systemd/system.conf
RuntimeWatchdogSec=60
RebootWatchdogSec=10min
```

**Per-Service Watchdog:**
```ini
# /etc/systemd/system/myapp.service
[Service]
Type=notify
WatchdogSec=30
NotifyAccess=main
ExecStart=/usr/bin/myapp
Restart=always
```

**Application Integration:**
```c
#include <systemd/sd-daemon.h>

// Notify systemd we're alive
sd_notify(0, "WATCHDOG=1");
```

---

### Windows Configuration

**Windows Watchdog Driver:**
- Install virtio-win drivers package
- Watchdog driver included with virtio drivers
- Automatic configuration in most cases

**Check Watchdog:**
```powershell
# Device Manager -> System devices
# Look for "Red Hat VirtIO Watchdog"

# Event Viewer
# Application and Services Logs -> Red Hat -> VirtIO
```

---

## Monitoring and Logging

### Check Watchdog Events

**Host Logs:**
```bash
# libvirt logs
tail -f /var/log/libvirt/qemu/vm1.log

# System logs
journalctl -u libvirtd | grep watchdog

# QEMU monitor
virsh qemu-monitor-command vm1 --hmp "info watchdog"
```

**Guest Logs:**
```bash
# Watchdog daemon logs
journalctl -u watchdog

# Kernel messages
dmesg | grep -i watchdog

# Check reboot reason
last reboot
uptime
```

---

## Advanced Watchdog Features

### Soft-dog (Software Watchdog)

**Description:** Software-only watchdog (no hardware required)

**Load Module:**
```bash
# Load softdog module
modprobe softdog soft_margin=60

# Make persistent
echo "softdog" > /etc/modules-load.d/softdog.conf
```

**Use Cases:**
- Testing watchdog configuration
- Fallback when hardware watchdog unavailable
- Development environments

---

### Hardware Watchdog on Host

**Purpose:** Monitor hypervisor host itself

```bash
# Install watchdog on host
dnf install watchdog

# Configure to monitor host health
# /etc/watchdog.conf
watchdog-device = /dev/watchdog
max-load-1 = 24
interface = eth0

# Enable
systemctl enable --now watchdog
```

---

## Troubleshooting

### Watchdog Not Working

**Check Device Exists:**
```bash
# In guest
ls -l /dev/watchdog*

# Check kernel support
cat /proc/devices | grep watchdog

# Verify module loaded
lsmod | grep -E "i6300esb|softdog"
```

**Load Watchdog Module:**
```bash
# For i6300esb
modprobe i6300esb

# Make persistent
echo "i6300esb" > /etc/modules-load.d/watchdog.conf
```

### Unwanted Reboots

**Problem:** VM reboots unexpectedly

**Debug:**
```bash
# Check watchdog timeout
wdctl /dev/watchdog

# View watchdog logs
journalctl -u watchdog -n 100

# Check system load
uptime
top

# Review reboot history
last reboot
journalctl --list-boots
```

**Solutions:**
- Increase watchdog timeout
- Reduce system load
- Fix hung processes
- Adjust watchdog interval

### Watchdog Timeout Too Short

**Adjust Timeout:**
```bash
# /etc/watchdog.conf
watchdog-timeout = 120  # Increase to 120 seconds
interval = 30           # Check every 30 seconds
```

---

## High Availability Integration

### Pacemaker/Corosync

**Watchdog with Cluster:**
```bash
# /etc/sysconfig/pacemaker
PCMK_watchdog=true

# Configure stonith with watchdog
pcs stonith create watchdog-fencing fence_watchdog
```

### Kubernetes/KubeVirt

**VM Watchdog in Kubernetes:**
```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: vm-with-watchdog
spec:
  template:
    spec:
      domain:
        devices:
          watchdog:
            name: watchdog0
            i6300esb:
              action: "reset"
```

---

## Best Practices

**Recommendations:**

1. **Use i6300esb** for most Linux VMs (best compatibility)
2. **Use virtio-watchdog** for modern Linux (best performance)
3. **Set action='reset'** for automatic recovery
4. **Configure reasonable timeout** (60-120 seconds typical)
5. **Test watchdog** in non-production first
6. **Monitor watchdog events** via logging
7. **Combine with cluster HA** for critical systems
8. **Set appropriate health checks** in watchdog.conf
9. **Don't set timeout too short** (avoid false positives)
10. **Document recovery procedures** for watchdog events

**Timeout Guidelines:**
- **Development**: 300+ seconds (avoid interruptions)
- **Production**: 60-120 seconds (balance recovery speed vs false positives)
- **Critical Systems**: 30-60 seconds (fast recovery)
- **High-Load Systems**: 120-300 seconds (accommodate spikes)

---

## Security Considerations

**Watchdog as DoS Vector:**
- Guest can trigger watchdog to cause reboot
- Malicious guest could abuse watchdog
- Set appropriate timeout to prevent rapid reboots
- Monitor watchdog trigger frequency

**Recommendations:**
- Implement rate limiting on restarts
- Alert on frequent watchdog triggers
- Use `action='pause'` in untrusted environments
- Combine with other security measures (SELinux, etc.)
