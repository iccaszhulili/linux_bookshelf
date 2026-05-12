# Input Devices for Virtual Machines

Virtual input devices for keyboard, mouse, and tablet in virtualization.

---

## Overview

**Description:** Virtual input device types for VM interaction

**Documentation Links:**
- [QEMU Input Devices](https://qemu.readthedocs.io/en/latest/system/devices/usb.html)
- [libvirt Input Devices](https://libvirt.org/formatdomain.html#input-devices)
- [virtio-input Specification](https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.html)

**Topics:** Keyboard, mouse, tablet, virtio-input, USB passthrough

---

## Input Device Types

### PS/2 Devices (Legacy)

**Description:** Traditional PC keyboard and mouse emulation

**libvirt Configuration:**
```xml
<input type='mouse' bus='ps2'/>
<input type='keyboard' bus='ps2'/>
```

**Characteristics:**
- Legacy interface
- Limited to one keyboard and one mouse
- Basic functionality
- Good compatibility with old OSes

---

### USB Input Devices

**Description:** USB HID (Human Interface Device) emulation

**Documentation Links:**
- [QEMU USB Documentation](https://qemu.readthedocs.io/en/latest/system/devices/usb.html)
- [libvirt USB Configuration](https://libvirt.org/formatdomain.html#usb-and-pci-hotplug)

**libvirt Configuration:**
```xml
<!-- USB Tablet (absolute pointer) -->
<input type='tablet' bus='usb'/>

<!-- USB Mouse (relative pointer) -->
<input type='mouse' bus='usb'/>

<!-- USB Keyboard -->
<input type='keyboard' bus='usb'/>
```

**USB Controllers:**
```xml
<!-- USB 2.0 Controller (EHCI) -->
<controller type='usb' model='ehci'/>

<!-- USB 3.0 Controller (xHCI) -->
<controller type='usb' model='qemu-xhci'>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x05' function='0x0'/>
</controller>
```

**Advantages:**
- Hot-plug support
- Multiple devices
- Better guest OS support
- Feature-rich (multimedia keys, etc.)

---

### USB Tablet Device

**Description:** Absolute positioning pointer device

**Purpose:**
- Solves mouse cursor sync issues
- Absolute coordinates instead of relative
- Better VNC/SPICE experience
- No mouse "grab" needed

**libvirt Configuration:**
```xml
<input type='tablet' bus='usb'>
  <address type='usb' bus='0' port='1'/>
</input>
```

**QEMU Command Line:**
```bash
-device usb-tablet
```

**Use Cases:**
- Remote desktop access (VNC, SPICE)
- Virtual desktop infrastructure (VDI)
- Default for QEMU/KVM VMs
- Improves user experience in graphical VMs

---

## virtio-input Devices

**Description:** Paravirtualized input devices for better performance

**Documentation Links:**
- [virtio-input Linux Kernel](https://www.kernel.org/doc/html/latest/input/input.html)
- [QEMU virtio-input](https://qemu.readthedocs.io/en/latest/system/devices/virtio-input.html)

**Types:**
- **virtio-keyboard**: Virtual keyboard
- **virtio-mouse**: Virtual mouse
- **virtio-tablet**: Virtual tablet (absolute pointer)

**libvirt Configuration:**
```xml
<!-- virtio Keyboard -->
<input type='keyboard' bus='virtio'>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
</input>

<!-- virtio Tablet -->
<input type='tablet' bus='virtio'>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x08' function='0x0'/>
</input>

<!-- virtio Mouse -->
<input type='mouse' bus='virtio'/>
```

**QEMU Command Line:**
```bash
-device virtio-keyboard-pci
-device virtio-tablet-pci
-device virtio-mouse-pci
```

**Advantages:**
- Lower CPU overhead
- Better performance
- Paravirtualized driver efficiency
- Modern Linux kernel support (4.4+)

**Requirements:**
- Guest OS virtio driver support
- Modern Linux kernel (4.4+)
- Windows with virtio drivers

---

## Multi-touch and Advanced Input

### virtio-input-host (Passthrough)

**Description:** Pass host input device to guest

**QEMU Configuration:**
```bash
-device virtio-input-host-pci,evdev=/dev/input/event4
```

**Use Cases:**
- Touch screen passthrough
- Graphics tablet passthrough
- Game controller passthrough
- Specialized input devices

**Find Input Devices:**
```bash
# List input devices
ls -l /dev/input/by-id/

# Show device info
evtest /dev/input/event4

# List all input events
cat /proc/bus/input/devices
```

---

### USB Passthrough for Input Devices

**Description:** Pass physical USB device to VM

**Documentation Links:**
- [USB Passthrough Guide](https://libvirt.org/formatdomain.html#usb-pci-pass-through)

**libvirt Configuration (by Vendor/Product ID):**
```xml
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x046d'/>  <!-- Logitech -->
    <product id='0xc52b'/> <!-- Unifying Receiver -->
  </source>
</hostdev>
```

**libvirt Configuration (by Bus/Device):**
```xml
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <address bus='1' device='3'/>
  </source>
</hostdev>
```

**Find USB Device IDs:**
```bash
# List USB devices
lsusb

# Detailed info
lsusb -v -d 046d:c52b

# Tree view
lsusb -t
```

**Example Devices:**
- Gaming mice/keyboards
- Graphics tablets (Wacom)
- Game controllers
- Barcode scanners
- Specialized HID devices

---

## Input Device Selection Guide

### When to Use Each Type

**PS/2:**
- Legacy OS support (DOS, Windows 95/98)
- Very old Linux distributions
- Minimal resource usage
- Simple compatibility testing

**USB Tablet:**
- Default choice for desktop VMs
- VNC/SPICE remote access
- VDI environments
- General purpose VMs

**USB Mouse/Keyboard:**
- When absolute positioning not needed
- Multi-device scenarios
- Specific USB emulation requirements

**virtio-input:**
- Best performance on modern Linux
- CPU-sensitive workloads
- Large-scale deployments
- Container/cloud-native workloads

**USB Passthrough:**
- Gaming peripherals
- Specialized hardware
- License dongles
- Unique device requirements

---

## Graphics and Input Interaction

### SPICE Input

**Description:** SPICE protocol integrated input

**Documentation Links:**
- [SPICE Protocol](https://www.spice-space.org/spice-protocol.html)

**libvirt Graphics Configuration:**
```xml
<graphics type='spice' autoport='yes'>
  <listen type='address'/>
  <image compression='off'/>
  <mouse mode='client'/>
</graphics>

<input type='tablet' bus='usb'/>
```

**Mouse Modes:**
- **client**: Client-side pointer (recommended)
- **server**: Server-side pointer

---

### VNC Input

**Description:** VNC protocol input handling

**libvirt Configuration:**
```xml
<graphics type='vnc' port='-1' autoport='yes' listen='0.0.0.0'>
  <listen type='address' address='0.0.0.0'/>
</graphics>

<input type='tablet' bus='usb'/>
```

---

## Input Device Troubleshooting

### Mouse Cursor Not Syncing

**Problem:** Host and guest mouse cursors out of sync

**Solutions:**
```xml
<!-- Use USB tablet device -->
<input type='tablet' bus='usb'/>

<!-- Or virtio tablet for better performance -->
<input type='tablet' bus='virtio'/>
```

### Keyboard Not Working

**Check Input Devices:**
```bash
# List VM input devices
virsh dumpxml vm1 | grep -A5 "<input"

# Inside guest, check devices
ls -l /dev/input/
cat /proc/bus/input/devices

# Test input
evtest /dev/input/event0
```

### USB Device Not Recognized

**Check USB Controllers:**
```bash
# List USB controllers in VM
virsh dumpxml vm1 | grep -A3 "controller type='usb'"

# Inside guest
lsusb
dmesg | grep -i usb
```

**Add USB Controller if Missing:**
```xml
<controller type='usb' model='qemu-xhci'>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x05' function='0x0'/>
</controller>
```

---

## Multi-Monitor and Input

**Coordinating Input Across Displays:**
```xml
<video>
  <model type='qxl' ram='65536' vram='65536' vgamem='16384' heads='2'/>
</video>

<input type='tablet' bus='virtio'/>
```

---

## Performance Considerations

**Input Latency Optimization:**

1. **Use virtio-input** for lowest latency on Linux
2. **Use USB tablet** for best compatibility
3. **Enable SPICE client mouse** for remote access
4. **Pin VM to physical CPUs** for consistent latency
5. **Use real-time kernel** for ultra-low latency requirements

**Input Polling Rate:**
```bash
# Check input device polling rate
evhz /dev/input/event0
```

---

## Security Considerations

### Input Isolation

**Prevent Input Leakage:**
- Don't share input devices between VMs
- Use separate USB controllers per VM
- Implement proper USB device permissions

**Host Input Protection:**
```bash
# Set permissions on input devices
chmod 600 /dev/input/event*
chown root:input /dev/input/event*
```

### USB Security

**Considerations:**
- USB passthrough bypasses hypervisor isolation
- Malicious guest could attack host via USB
- Consider using USB/IP instead of direct passthrough
- Implement proper SELinux/AppArmor policies

---

## Best Practices

**General Recommendations:**

1. **Use USB tablet by default** for graphical VMs
2. **Use virtio-input on Linux** for best performance
3. **Add USB 3.0 controller** for modern guests
4. **Avoid PS/2 unless legacy required**
5. **Test input lag** for latency-sensitive applications
6. **Use passthrough sparingly** (security implications)

**Configuration Examples:**

**Desktop VM (General Purpose):**
```xml
<input type='tablet' bus='usb'/>
<input type='keyboard' bus='usb'/>
<graphics type='spice' autoport='yes'/>
```

**High-Performance Linux VM:**
```xml
<input type='tablet' bus='virtio'/>
<input type='keyboard' bus='virtio'/>
<graphics type='spice' autoport='yes'>
  <mouse mode='client'/>
</graphics>
```

**Legacy OS VM:**
```xml
<input type='mouse' bus='ps2'/>
<input type='keyboard' bus='ps2'/>
<graphics type='vnc' autoport='yes'/>
```

---

## Related Technologies

**Synergy/Barrier:**
- Software KVM switch
- Share input across physical/virtual machines
- Network-based input sharing

**Looking Glass:**
- Low-latency input forwarding
- GPU passthrough scenarios
- Gaming VMs

**USB/IP:**
- Share USB devices over network
- Alternative to direct passthrough
- Better security isolation
