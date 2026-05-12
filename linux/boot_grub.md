# Boot Process and GRUB

Comprehensive reference for the Linux boot sequence — BIOS vs UEFI, GRUB2, kernel command line, rescue mode, and Secure Boot.

---

## Boot Sequence

### BIOS Boot

```
Power On
   │
   ▼
BIOS POST (Power-On Self-Test)
   │ — hardware init, memory check
   ▼
MBR (Master Boot Record) — first 512 bytes of disk
   │ — contains bootloader stage 1
   ▼
GRUB Stage 1 → Stage 1.5 (MBR gap) → Stage 2 (/boot/grub2/)
   │
   ▼
Kernel + initramfs loaded into memory
   │
   ▼
Kernel starts → mounts initramfs as temporary root
   │ — loads drivers, finds real root filesystem
   ▼
switch_root → mount real root filesystem
   │
   ▼
systemd (PID 1) → default.target
   │
   ▼
System ready
```

### UEFI Boot

```
Power On
   │
   ▼
UEFI firmware — hardware init, Secure Boot verification
   │
   ▼
EFI System Partition (ESP) — /boot/efi (FAT32, ~512MB)
   │ — loads EFI application: /EFI/fedora/shimx64.efi
   │   or /EFI/ubuntu/shimx64.efi (shim → grubx64.efi)
   ▼
GRUB2 EFI — reads /boot/grub2/grub.cfg
   │
   ▼
Kernel + initramfs loaded
   │
   ▼
Kernel → initramfs → switch_root → systemd → system ready
```

### BIOS vs UEFI

| Feature | BIOS | UEFI |
|---------|------|------|
| Partition table | MBR | GPT (and MBR) |
| Max disk size | 2 TiB | 8+ ZiB |
| Boot partition | None required | ESP (EFI System Partition) |
| Secure Boot | No | Yes |
| Boot programs | 16-bit | 64-bit EFI apps |
| Speed | Slower | Faster |
| Boot entries | Disk order | NVRAM boot variables |

```bash
# Check if running UEFI or BIOS
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "BIOS"

# UEFI boot entries
efibootmgr -v                  # list boot entries
efibootmgr -n 0002             # set next boot
efibootmgr -o 0001,0002,0003   # set boot order
efibootmgr -b 0004 -B          # delete entry
efibootmgr -c -d /dev/sda -p 1 -L "Custom" -l '\EFI\custom\bootx64.efi'
```

---

## GRUB2

### Configuration

```bash
# Config file (DO NOT edit directly — generated)
/boot/grub2/grub.cfg                    # BIOS (RHEL/Fedora)
/boot/grub/grub.cfg                     # BIOS (Debian/Ubuntu)
/boot/efi/EFI/fedora/grub.cfg          # UEFI (Fedora)
/boot/efi/EFI/ubuntu/grub.cfg          # UEFI (Ubuntu)

# Edit defaults, then regenerate:
# /etc/default/grub                     # main config
# /etc/grub.d/*                         # script fragments

# Regenerate grub.cfg
grub2-mkconfig -o /boot/grub2/grub.cfg           # RHEL/Fedora
update-grub                                       # Debian/Ubuntu (wrapper)
grub-mkconfig -o /boot/grub/grub.cfg             # Debian/Ubuntu (direct)
```

### /etc/default/grub

```bash
GRUB_TIMEOUT=5                          # menu timeout (seconds, -1 = wait)
GRUB_DEFAULT=0                          # default entry (0=first, "saved"=last used)
GRUB_SAVEDEFAULT=true                   # remember last boot (needs GRUB_DEFAULT=saved)
GRUB_DISABLE_SUBMENU=true               # flat menu
GRUB_CMDLINE_LINUX="rd.lvm.lv=vg/root rd.lvm.lv=vg/swap rhgb quiet"
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"   # additional args (normal boot only)
GRUB_DISABLE_RECOVERY=false             # show recovery entries
GRUB_TERMINAL_OUTPUT="console"          # console, serial, gfxterm
GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"
GRUB_GFXMODE="auto"                     # resolution for graphical menu
GRUB_DISABLE_OS_PROBER=false            # detect other OS
```

### GRUB Menu Operations

```bash
# At GRUB menu:
# ↑↓           Select entry
# e            Edit selected entry (temporary, one-time)
# c            GRUB command line
# Ctrl-x       Boot edited entry
# Esc          Return to menu

# GRUB command line
grub> ls                                # list devices/partitions
grub> ls (hd0,gpt1)/                    # list files
grub> set                               # show variables
grub> set root=(hd0,gpt2)              # set root partition
grub> linux /vmlinuz root=/dev/sda2     # load kernel
grub> initrd /initramfs.img             # load initramfs
grub> boot                              # boot

# Useful for rescue:
grub> set pager=1                       # enable paging
grub> cat (hd0,gpt2)/etc/fstab         # read files
```

### Install/Reinstall GRUB

```bash
# BIOS
grub2-install /dev/sda                           # RHEL/Fedora
grub-install /dev/sda                            # Debian/Ubuntu

# UEFI
grub2-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=fedora
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu

# After install, regenerate config
grub2-mkconfig -o /boot/grub2/grub.cfg
```

---

## Kernel Command Line

Parameters passed to the kernel at boot time.

### Viewing and Setting

```bash
# Current boot parameters
cat /proc/cmdline

# Temporary: edit GRUB entry at boot (press 'e', modify linux line, Ctrl-x)

# Permanent: edit /etc/default/grub
# GRUB_CMDLINE_LINUX="parameter1 parameter2"
# then: grub2-mkconfig -o /boot/grub2/grub.cfg
```

### Common Parameters

| Parameter | Purpose |
|-----------|---------|
| `root=/dev/sda2` | Root filesystem device |
| `root=UUID=xxx` | Root by UUID |
| `ro` / `rw` | Mount root read-only / read-write |
| `quiet` | Suppress most boot messages |
| `splash` | Show splash screen |
| `rhgb` | Red Hat graphical boot |
| `single` / `1` | Single-user mode |
| `init=/bin/bash` | Boot directly to bash (bypass init) |
| `systemd.unit=rescue.target` | Boot to rescue mode |
| `systemd.unit=emergency.target` | Emergency mode |
| `rd.break` | Break into initramfs shell (before root mount) |
| `rd.lvm.lv=vg/root` | LVM root volume |
| `resume=/dev/sda3` | Hibernate resume device |
| `nomodeset` | Disable kernel mode setting (GPU troubleshooting) |
| `acpi=off` | Disable ACPI |
| `noapic` | Disable APIC |
| `pci=nomsi` | Disable MSI interrupts |
| `console=ttyS0,115200` | Serial console |
| `crashkernel=auto` | Reserve memory for kdump |
| `enforcing=0` | SELinux permissive mode |
| `selinux=0` | Disable SELinux |
| `audit=1` | Enable auditing |
| `iommu=pt` | IOMMU passthrough mode |
| `intel_iommu=on` | Enable Intel IOMMU |
| `amd_iommu=on` | Enable AMD IOMMU |
| `mitigations=off` | Disable CPU vulnerability mitigations |
| `mem=4G` | Limit usable memory |
| `maxcpus=2` | Limit CPUs |
| `net.ifnames=0` | Disable predictable network interface names |
| `biosdevname=0` | Disable BIOS-based device naming |

---

## initramfs

Initial RAM filesystem — a temporary root used by the kernel to find and mount the real root.

```bash
# List contents
lsinitrd                                        # RHEL/Fedora
lsinitrd /boot/initramfs-$(uname -r).img
lsinitramfs /boot/initrd.img-$(uname -r)        # Debian/Ubuntu

# Rebuild
dracut -f                                        # RHEL/Fedora (rebuild current)
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
update-initramfs -u                              # Debian/Ubuntu (update current)
update-initramfs -c -k $(uname -r)              # create new
mkinitcpio -P                                    # Arch Linux

# dracut modules
dracut --list-modules
dracut --add "module1 module2" -f
dracut --omit "module1" -f

# Include extra drivers
dracut --add-drivers "virtio_blk virtio_scsi" -f

# Troubleshoot initramfs
# Add rd.break to kernel cmdline → drops to initramfs shell
# Add rd.shell → shell on failure
# Add rd.debug → verbose initramfs logging
```

### Rebuild Scenarios

- After adding kernel modules needed at boot (e.g., RAID, LVM, NVMe, encryption)
- After changing `/etc/dracut.conf` or `/etc/dracut.conf.d/*`
- After modifying `/etc/crypttab` (LUKS)
- After changing `/etc/mdadm.conf` (RAID)
- After modifying `/etc/lvm/lvm.conf`

---

## Rescue and Recovery

### Rescue Mode (systemd)

```bash
# At GRUB menu, edit kernel line and append:
systemd.unit=rescue.target
# → Single-user mode with root filesystem mounted
# → Prompts for root password
```

### Emergency Mode

```bash
# Append to kernel line:
systemd.unit=emergency.target
# → Minimal shell, root filesystem mounted read-only
# → mount -o remount,rw /    to make writable
```

### Break into initramfs

```bash
# Append to kernel line:
rd.break
# → Drops to shell before root mount
# → Real root available at /sysroot (if LVM/LUKS accessible)

# Reset root password from rd.break:
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel           # if SELinux enabled
exit
exit                           # continue boot
```

### Boot from init=/bin/bash

```bash
# Append to kernel line (replace init= if present):
init=/bin/bash
# → Direct shell, no init system
# → mount -o remount,rw /    to make writable
# → exec /sbin/init           to continue normal boot
```

### Live USB Rescue

```bash
# Boot from live USB/ISO, then:
# 1. Find root partition
lsblk -f
# 2. Mount root
mount /dev/sda2 /mnt
mount /dev/sda1 /mnt/boot         # if separate /boot
mount /dev/sda1 /mnt/boot/efi     # if UEFI
# 3. Mount special filesystems
mount --bind /dev /mnt/dev
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /run /mnt/run
# 4. Chroot
chroot /mnt
# 5. Fix things (reinstall GRUB, fix fstab, reset password, etc.)
# 6. Exit and reboot
exit
umount -R /mnt
reboot
```

---

## Secure Boot

```bash
# Check Secure Boot status
mokutil --sb-state
# SecureBoot enabled/disabled

# List enrolled keys
mokutil --list-enrolled

# RHEL/Fedora boot chain with Secure Boot:
# UEFI → shim (signed by Microsoft) → GRUB (signed by Red Hat) → kernel (signed)

# Enroll MOK (Machine Owner Key) for custom modules
# 1. Generate key pair
openssl req -new -x509 -newkey rsa:2048 -keyout mok.priv -outform DER -out mok.der -days 36500 -subj "/CN=Custom MOK" -nodes

# 2. Sign kernel module
/usr/src/kernels/$(uname -r)/scripts/sign-file sha256 mok.priv mok.der module.ko

# 3. Enroll MOK
mokutil --import mok.der
# Prompts for password, then reboot → MOK Manager → Enroll MOK → enter password

# List MOK keys
mokutil --list-enrolled

# Disable validation (not recommended)
mokutil --disable-validation
```

---

## systemd-boot (Alternative Bootloader)

```bash
# Install (UEFI only)
bootctl install                             # install to ESP
bootctl status                              # show status
bootctl update                              # update bootloader

# Configuration: /boot/loader/loader.conf
default fedora-*
timeout 5
editor yes

# Boot entries: /boot/loader/entries/*.conf
# /boot/loader/entries/fedora.conf
title    Fedora Linux
linux    /vmlinuz-6.6.8-200.fc39.x86_64
initrd   /initramfs-6.6.8-200.fc39.x86_64.img
options  root=UUID=xxx ro quiet
```

---

## Kernel Install / Management

```bash
# List installed kernels
rpm -qa kernel                              # RHEL/Fedora
dpkg --list | grep linux-image              # Debian/Ubuntu

# Install specific kernel
dnf install kernel-6.6.8                    # RHEL/Fedora
apt install linux-image-6.1.0-17-amd64     # Debian/Ubuntu

# Remove old kernels
dnf remove --oldinstallonly --setopt installonly_limit=3 kernel   # keep 3
apt autoremove --purge                      # Debian auto-clean

# Set default kernel
grubby --default-kernel                     # show current default
grubby --set-default /boot/vmlinuz-6.6.8-200.fc39.x86_64
grubby --info=ALL                           # all entries

# grubby (RHEL/Fedora kernel cmdline tool)
grubby --update-kernel=ALL --args="quiet"
grubby --update-kernel=ALL --remove-args="rhgb"
grubby --info /boot/vmlinuz-$(uname -r)
```
