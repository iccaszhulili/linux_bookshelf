# Virtualization Automation

Infrastructure as Code and automation tools for virtualization.

---

## Terraform

**Description:** Infrastructure as code tool

**Documentation Links:**
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform libvirt Provider](https://registry.terraform.io/providers/dmacvicar/libvirt/latest/docs)
- [Terraform VMware Provider](https://registry.terraform.io/providers/hashicorp/vsphere/latest/docs)
- [Terraform OpenStack Provider](https://registry.terraform.io/providers/terraform-provider-openstack/openstack/latest/docs)

**Topics:** Infrastructure provisioning, state management, providers

**Example - KVM with Terraform:**
```hcl
terraform {
  required_providers {
    libvirt = {
      source = "dmacvicar/libvirt"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}

resource "libvirt_domain" "vm1" {
  name   = "vm1"
  memory = "2048"
  vcpu   = 2

  disk {
    volume_id = libvirt_volume.vm1_disk.id
  }

  network_interface {
    network_name = "default"
  }
}
```

---

## Ansible

**Description:** Configuration management and automation

**Documentation Links:**
- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Virtualization Modules](https://docs.ansible.com/ansible/latest/collections/community/libvirt/index.html)
- [Ansible VMware Modules](https://docs.ansible.com/ansible/latest/collections/community/vmware/index.html)

**Topics:** Playbooks, roles, inventory, modules

**Example - KVM VM Provisioning:**
```yaml
---
- name: Provision KVM VMs
  hosts: hypervisor
  tasks:
    - name: Create VM
      community.libvirt.virt:
        command: define
        xml: "{{ lookup('template', 'vm.xml.j2') }}"

    - name: Start VM
      community.libvirt.virt:
        name: vm1
        state: running

    - name: Clone VM from template
      community.libvirt.virt_clone:
        original: template-vm
        name: new-vm
        auto_clone: yes
```

**VMware Example:**
```yaml
---
- name: Create VMware VM
  hosts: localhost
  tasks:
    - name: Create a virtual machine
      community.vmware.vmware_guest:
        hostname: "{{ vcenter_hostname }}"
        username: "{{ vcenter_username }}"
        password: "{{ vcenter_password }}"
        name: test-vm
        state: poweredon
        guest_id: centos7_64Guest
        datacenter: DC1
        folder: /vm
        disk:
          - size_gb: 50
            type: thin
        hardware:
          memory_mb: 4096
          num_cpus: 2
        networks:
          - name: VM Network
```

---

## Vagrant

**Description:** Development environment automation

**Documentation Links:**
- [Vagrant Documentation](https://developer.hashicorp.com/vagrant/docs)
- [Vagrant libvirt Provider](https://vagrant-libvirt.github.io/vagrant-libvirt/)
- [Vagrant VMware Provider](https://developer.hashicorp.com/vagrant/docs/providers/vmware)

**Topics:** Vagrantfile, boxes, provisioners, multi-machine

**Vagrantfile Example:**
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu2204"
  
  config.vm.provider "libvirt" do |libvirt|
    libvirt.memory = 2048
    libvirt.cpus = 2
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y docker.io
  SHELL
end
```

**Multi-machine Setup:**
```ruby
Vagrant.configure("2") do |config|
  (1..3).each do |i|
    config.vm.define "node#{i}" do |node|
      node.vm.box = "generic/ubuntu2204"
      node.vm.hostname = "node#{i}"
      node.vm.network "private_network", ip: "192.168.50.#{10+i}"
      
      node.vm.provider "libvirt" do |lv|
        lv.memory = 2048
        lv.cpus = 2
      end
    end
  end
end
```

---

## Packer

**Description:** Machine image builder

**Documentation Links:**
- [Packer Documentation](https://developer.hashicorp.com/packer/docs)
- [Packer QEMU Builder](https://developer.hashicorp.com/packer/plugins/builders/qemu)
- [Packer VMware Builder](https://developer.hashicorp.com/packer/plugins/builders/vmware)

**Topics:** Image templates, builders, provisioners

**QEMU/KVM Template:**
```hcl
source "qemu" "ubuntu" {
  iso_url          = "https://releases.ubuntu.com/22.04/ubuntu-22.04.3-live-server-amd64.iso"
  iso_checksum     = "sha256:..."
  output_directory = "output"
  vm_name          = "ubuntu-22.04"
  disk_size        = "20G"
  format           = "qcow2"
  accelerator      = "kvm"
  memory           = 2048
  cpus             = 2
  
  ssh_username     = "ubuntu"
  ssh_password     = "ubuntu"
  ssh_timeout      = "20m"
  
  shutdown_command = "echo 'ubuntu' | sudo -S shutdown -P now"
}

build {
  sources = ["source.qemu.ubuntu"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y docker.io",
    ]
  }
}
```

---

## cloud-init

**Description:** Cloud instance initialization

**Documentation Links:**
- [cloud-init Documentation](https://cloudinit.readthedocs.io/)
- [cloud-init Examples](https://cloudinit.readthedocs.io/en/latest/reference/examples.html)

**Topics:** User data, meta-data, network configuration

**User Data Example:**
```yaml
#cloud-config
hostname: vm1
fqdn: vm1.example.com
manage_etc_hosts: true

users:
  - name: admin
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-rsa AAAA...

packages:
  - docker.io
  - vim
  - htop

runcmd:
  - systemctl enable docker
  - systemctl start docker
```

**libvirt cloud-init:**
```xml
<domain type='kvm'>
  ...
  <disk type='file' device='cdrom'>
    <driver name='qemu' type='raw'/>
    <source file='/var/lib/libvirt/images/cloud-init.iso'/>
    <target dev='sda' bus='sata'/>
    <readonly/>
  </disk>
</domain>
```

---

## virt-builder

**Description:** Quick VM image builder

**Documentation Links:**
- [virt-builder Documentation](https://libguestfs.org/virt-builder.1.html)

**Usage:**
```bash
# List available templates
virt-builder --list

# Build VM image
virt-builder centos-9.2 \
  --size 20G \
  --format qcow2 \
  --output centos9.qcow2 \
  --hostname vm1 \
  --root-password password:changeme \
  --install docker

# Customize existing image
virt-builder ubuntu-22.04 \
  --run-command 'apt-get update && apt-get install -y nginx' \
  --firstboot-command 'systemctl enable nginx' \
  --output ubuntu-nginx.qcow2
```

---

## virt-customize

**Description:** Customize VM images

**Documentation Links:**
- [virt-customize Documentation](https://libguestfs.org/virt-customize.1.html)

**Usage:**
```bash
# Customize existing image
virt-customize -a vm-disk.qcow2 \
  --root-password password:newpass \
  --install nginx,vim \
  --run-command 'systemctl enable nginx' \
  --upload /local/file:/etc/app/config \
  --ssh-inject root:file:/root/.ssh/id_rsa.pub

# Uninstall packages
virt-customize -a vm-disk.qcow2 --uninstall cloud-init

# SELinux relabel
virt-customize -a vm-disk.qcow2 --selinux-relabel
```

---

## Kubevirt

**Description:** Kubernetes virtualization operator

**Documentation Links:**
- [KubeVirt Documentation](https://kubevirt.io/user-guide/)
- [KubeVirt API](https://kubevirt.io/api-reference/)

**Topics:** VirtualMachine CRDs, Kubernetes integration, VM lifecycle

**VM Manifest Example:**
```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: testvm
spec:
  running: true
  template:
    spec:
      domain:
        devices:
          disks:
            - name: containerdisk
              disk:
                bus: virtio
        resources:
          requests:
            memory: 1024M
            cpu: 1
      volumes:
        - name: containerdisk
          containerDisk:
            image: quay.io/kubevirt/fedora-cloud-container-disk-demo
```

---

## Foreman / Katello

**Description:** Lifecycle management for physical and virtual servers

**Documentation Links:**
- [Foreman Documentation](https://theforeman.org/documentation.html)
- [Katello Documentation](https://theforeman.org/plugins/katello/)

**Topics:** Provisioning, configuration management, content management

---

## Pulumi

**Description:** Infrastructure as code using programming languages

**Documentation Links:**
- [Pulumi Documentation](https://www.pulumi.com/docs/)
- [Pulumi libvirt Provider](https://www.pulumi.com/registry/packages/libvirt/)

**Example (Python):**
```python
import pulumi
import pulumi_libvirt as libvirt

vm = libvirt.Domain("vm1",
    memory=2048,
    vcpu=2,
    disks=[libvirt.DomainDiskArgs(
        volume_id=volume.id,
    )],
    network_interfaces=[libvirt.DomainNetworkInterfaceArgs(
        network_name="default",
    )],
)
```

---

## CI/CD for VMs

### GitLab CI

**Example Pipeline:**
```yaml
stages:
  - build
  - deploy

build_vm_image:
  stage: build
  script:
    - packer build template.pkr.hcl
  artifacts:
    paths:
      - output/*.qcow2

deploy_vm:
  stage: deploy
  script:
    - terraform init
    - terraform apply -auto-approve
```

### GitHub Actions

**Example Workflow:**
```yaml
name: Deploy VM
on: [push]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v1
      - name: Deploy
        run: |
          terraform init
          terraform apply -auto-approve
```
