# Virtualization Troubleshooting

Common issues and debugging techniques for virtual environments.

---

## General Debugging Tools

**Description:** Essential tools for troubleshooting VMs

**Documentation Links:**
- [libguestfs Tools](https://libguestfs.org/)
- [virt-tools Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/index)

**Tools:**
- `virsh` - libvirt management
- `virt-top` - VM resource monitoring
- `virt-viewer` - VM console access
- `virt-rescue` - VM rescue system
- `guestfish` - VM filesystem access
- `virt-log` - View VM logs

---

## KVM/QEMU Troubleshooting

### VM Won't Start

**Documentation Links:**
- [libvirt Debugging](https://libvirt.org/kbase/debuglogs.html)

**Enable Debug Logging:**
```bash
# Edit /etc/libvirt/libvirtd.conf
log_level = 1
log_outputs="1:file:/var/log/libvirt/libvirtd.log"

# Restart libvirtd
systemctl restart libvirtd

# Check logs
tail -f /var/log/libvirt/libvirtd.log
```

**Common Issues:**
```bash
# Check VM definition
virsh dumpxml vm1

# Validate XML
virt-xml-validate vm1.xml

# Check QEMU command line
ps aux | grep qemu

# Test QEMU manually
/usr/bin/qemu-system-x86_64 -m 2048 -smp 2 -drive file=/path/to/disk.qcow2
```

### VM Performance Issues

**Check CPU Steal Time:**
```bash
# On host
virsh cpu-stats vm1

# In guest
top  # Look at %st (steal time)
vmstat 1  # Check 'st' column
```

**Check I/O Issues:**
```bash
# Block device stats
virsh domblkstat vm1 vda

# Inside guest
iostat -x 1

# Check for I/O wait
top  # Look at %wa
```

**Check Memory:**
```bash
# Memory stats
virsh dommemstat vm1

# Inside guest
free -h
vmstat -s
```

### Networking Issues

**Debug Network Configuration:**
```bash
# List networks
virsh net-list --all

# Check network details
virsh net-dumpxml default

# List interfaces
virsh domiflist vm1

# Interface statistics
virsh domifstat vm1 vnet0

# On host
brctl show
ip link show
```

**Test Connectivity:**
```bash
# Ping from host to VM
ping vm-ip

# Check firewall
iptables -L -n -v
firewall-cmd --list-all

# Check bridge
bridge link show
```

---

## Console Access Issues

### Serial Console

**libvirt Configuration:**
```xml
<serial type='pty'>
  <target port='0'/>
</serial>
<console type='pty'>
  <target type='serial' port='0'/>
</console>
```

**Access Serial Console:**
```bash
virsh console vm1
```

**Guest Configuration (GRUB):**
```bash
# /etc/default/grub
GRUB_CMDLINE_LINUX="console=tty0 console=ttyS0,115200n8"

# Update GRUB
grub2-mkconfig -o /boot/grub2/grub.cfg

# For systemd
systemctl enable serial-getty@ttyS0.service
```

### VNC/SPICE Access

**Check Graphics Configuration:**
```bash
virsh domdisplay vm1
```

**libvirt Graphics Config:**
```xml
<graphics type='vnc' port='-1' autoport='yes' listen='0.0.0.0'/>
```

---

## Storage Issues

### Disk Image Corruption

**Check Image:**
```bash
# Check qcow2 image
qemu-img check /path/to/disk.qcow2

# Repair image (backup first!)
qemu-img check -r all /path/to/disk.qcow2

# Get image info
qemu-img info /path/to/disk.qcow2
```

### Disk Performance

**Documentation Links:**
- [QEMU Block Device Options](https://qemu.readthedocs.io/en/latest/system/images.html)

**Check Cache Mode:**
```bash
virsh dumpxml vm1 | grep cache
```

**Recommended Settings:**
```xml
<driver name='qemu' type='qcow2' cache='none' io='native'/>
```

### Access VM Filesystem

**Using guestfish:**
```bash
# Interactive mode
guestfish -a /path/to/disk.qcow2

# Mount filesystem
><fs> run
><fs> mount /dev/sda1 /

# List files
><fs> ls /etc

# Download file
><fs> download /etc/fstab /tmp/fstab

# Upload file
><fs> upload /tmp/file /etc/file

# Exit
><fs> exit
```

**Using guestmount:**
```bash
# Mount VM disk
guestmount -a /path/to/disk.qcow2 -m /dev/sda1 /mnt

# Access files
ls /mnt
cat /mnt/etc/fstab

# Unmount
guestunmount /mnt
```

---

## Migration Issues

**Debug Live Migration:**
```bash
# Enable migration logging
virsh migrate --verbose --live vm1 qemu+ssh://dest-host/system

# Check migration capabilities
virsh migrate-getcapabilities

# Manual migration with options
virsh migrate --live --persistent --undefinesource \
  --copy-storage-all --verbose \
  vm1 qemu+ssh://dest-host/system

# Monitor migration
virsh domjobinfo vm1 --completed
```

**Common Migration Failures:**
- Network connectivity issues
- Storage not accessible on destination
- Different CPU models
- Insufficient resources on destination
- Firewall blocking migration ports (49152-49215)

---

## Resource Exhaustion

### Out of Memory

**Check Host Memory:**
```bash
free -h
cat /proc/meminfo
vmstat -s

# Check for OOM kills
dmesg | grep -i "out of memory"
grep -i "killed process" /var/log/messages
```

**Adjust VM Memory:**
```bash
# Set maximum memory
virsh setmaxmem vm1 4G --config

# Set current memory
virsh setmem vm1 2G
```

### CPU Overcommitment

**Check CPU Usage:**
```bash
# Host CPU usage
top
mpstat -P ALL 1

# Per-VM CPU usage
virt-top --sort-cpu
```

### Disk Space Issues

**Check Disk Usage:**
```bash
# Thin-provisioned disk usage
qemu-img info /path/to/disk.qcow2 | grep "disk size"

# Actual allocation
du -h /path/to/disk.qcow2

# Free space in image
virt-df -a /path/to/disk.qcow2
```

---

## QEMU Guest Agent Issues

**Check Agent Status:**
```bash
# Test agent
virsh qemu-agent-command vm1 '{"execute":"guest-ping"}'

# Get guest info
virsh qemu-agent-command vm1 '{"execute":"guest-info"}'

# Inside guest, check service
systemctl status qemu-guest-agent
```

**Install Agent:**
```bash
# RHEL/CentOS/Fedora
dnf install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# Ubuntu/Debian
apt install qemu-guest-agent
systemctl enable --now qemu-guest-agent
```

---

## SELinux Issues

**Check SELinux Denials:**
```bash
# Check audit log
ausearch -m AVC -ts recent

# Use sealert
sealert -a /var/log/audit/audit.log

# Check SELinux contexts
ls -Z /var/lib/libvirt/images/
```

**Fix SELinux Context:**
```bash
# Restore context
restorecon -Rv /var/lib/libvirt/images/

# Set context manually
chcon -t virt_image_t /path/to/disk.qcow2

# Set context persistently
semanage fcontext -a -t virt_image_t '/custom/path(/.*)?'
restorecon -Rv /custom/path
```

---

## Useful Diagnostic Commands

**System Information:**
```bash
# Verify KVM support
lscpu | grep Virtualization
ls -l /dev/kvm

# Check loaded modules
lsmod | grep kvm

# Verify IOMMU
dmesg | grep -i iommu

# Check libvirt version
virsh version

# List capabilities
virsh capabilities

# Node info
virsh nodeinfo
```

**Debugging Resources:**
```bash
# Enable core dumps
ulimit -c unlimited

# Collect sosreport (RHEL)
sosreport

# Capture network traffic
tcpdump -i virbr0 -w capture.pcap

# Trace system calls
strace -p $(pgrep qemu)
```

---

## Log Locations

**Important Log Files:**
```bash
# libvirt logs
/var/log/libvirt/libvirtd.log
/var/log/libvirt/qemu/vm1.log

# QEMU logs
/var/log/libvirt/qemu/

# Audit logs
/var/log/audit/audit.log

# System logs
journalctl -u libvirtd
journalctl -u virtlogd

# VM console output
virsh console vm1
```
