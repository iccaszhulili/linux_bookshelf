# Virtualization Security

Security frameworks and tools for securing virtual environments.

---

## SELinux for Virtualization
**Description:** Security-Enhanced Linux for VMs

**Documentation Links:**
- [Red Hat SELinux Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/)
- [libvirt SELinux](https://libvirt.org/kbase/launch_security_sev.html)

**Topics:** VM security, mandatory access control

### Key Features

- **Mandatory Access Control (MAC)**: Enforce security policies
- **VM Isolation**: Prevent VMs from accessing each other's resources
- **sVirt**: SELinux support for virtualization
- **Dynamic Labeling**: Automatic security context assignment
- **Multi-Category Security (MCS)**: Isolate VMs with categories

### Use Cases

- Multi-tenant virtualization environments
- Secure VM isolation
- Compliance requirements
- Defense-in-depth security
- Container security (with sVirt)

---

## AppArmor
**Description:** Linux security module

**Documentation Links:**
- [Official Wiki](https://gitlab.com/apparmor/apparmor/-/wikis/home)
- [Ubuntu Guide](https://ubuntu.com/server/docs/apparmor)

**Topics:** Container security, VM isolation

### Key Features

- **Path-Based MAC**: Access control based on file paths
- **Profile-Based**: Security policies per application
- **Learning Mode**: Automatically generate profiles
- **Complain Mode**: Log violations without enforcement
- **Lightweight**: Minimal performance impact

### Use Cases

- Container security (Docker, LXC)
- VM isolation on Ubuntu/Debian systems
- Application sandboxing
- Restricting privileged processes
- Defense against zero-day exploits

### Common Commands

```bash
# Check AppArmor status
aa-status

# Set profile to enforce mode
aa-enforce /path/to/profile

# Set profile to complain mode
aa-complain /path/to/profile

# Reload all profiles
systemctl reload apparmor
```

---

## Additional Security Resources

### AMD SEV (Secure Encrypted Virtualization)
- Encrypts VM memory to protect from hypervisor access
- [AMD SEV Documentation](https://developer.amd.com/sev/)

### Intel TDX (Trust Domain Extensions)
- Hardware-based VM isolation
- [Intel TDX Overview](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-trust-domain-extensions.html)

### Virtual TPM (vTPM)
- Virtual Trusted Platform Module for VMs
- [libvirt TPM Documentation](https://libvirt.org/formatdomain.html#tpm-device)
