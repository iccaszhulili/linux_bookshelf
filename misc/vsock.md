# VM Sockets (vsock) for Guest-Host Communication

virtio-vsock for efficient communication between VMs and hypervisor host.

---

## Overview

**Description:** Socket-based communication between guest and host

**Documentation Links:**
- [vsock Documentation](https://www.kernel.org/doc/html/latest/networking/vsock.html)
- [virtio-vsock Specification](https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.html)
- [libvirt vsock Configuration](https://libvirt.org/formatdomain.html#vsock)

**Topics:** Host-guest communication, socket API, virtio-vsock, CID addressing

**Key Benefits:**
- No network configuration required
- Firewall-independent communication
- Better performance than network sockets
- Automatic addressing
- Live migration support

---

## How vsock Works

**Architecture:**
- **Host**: Hypervisor provides vsock device
- **Guest**: Uses vsock kernel module
- **Transport**: virtio-vsock paravirtualized device
- **Addressing**: Context ID (CID) instead of IP

**Address Format:**
- **CID (Context ID)**: Unique identifier for each VM
- **Port**: Standard port numbers (like TCP/UDP)
- **Host CID**: Always CID 2
- **Guest CIDs**: 3 and higher (auto-assigned or manual)

---

## libvirt Configuration

### Basic vsock Device

**Automatic CID Assignment:**
```xml
<vsock model='virtio'>
  <cid auto='yes' address='3'/>
  <address type='pci' domain='0x0000' bus='0x00' slot='0x08' function='0x0'/>
</vsock>
```

**Manual CID Assignment:**
```xml
<vsock model='virtio'>
  <cid auto='no' address='5'/>
</vsock>
```

**QEMU Command Line:**
```bash
-device vhost-vsock-pci,guest-cid=3
```

---

## Guest OS Configuration

### Linux Guest Setup

**Load vsock Module:**
```bash
# Load module
modprobe vhost_vsock
modprobe vmw_vsock_virtio_transport

# Make persistent
echo "vhost_vsock" > /etc/modules-load.d/vsock.conf
echo "vmw_vsock_virtio_transport" >> /etc/modules-load.d/vsock.conf

# Verify
lsmod | grep vsock
```

**Check vsock Device:**
```bash
# Check device exists
ls -l /dev/vsock

# Check CID
cat /sys/module/vsock/parameters/local_cid
```

---

## Programming with vsock

### C Programming Example

**Server (Host or Guest):**
```c
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <linux/vm_sockets.h>
#include <unistd.h>

int main() {
    int listen_fd, client_fd;
    struct sockaddr_vm addr;
    char buffer[1024];

    // Create socket
    listen_fd = socket(AF_VSOCK, SOCK_STREAM, 0);
    if (listen_fd < 0) {
        perror("socket");
        return 1;
    }

    // Bind to any CID, port 9999
    memset(&addr, 0, sizeof(addr));
    addr.svm_family = AF_VSOCK;
    addr.svm_cid = VMADDR_CID_ANY;  // Accept from any CID
    addr.svm_port = 9999;

    if (bind(listen_fd, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
        perror("bind");
        return 1;
    }

    // Listen
    if (listen(listen_fd, 5) < 0) {
        perror("listen");
        return 1;
    }

    printf("Listening on vsock port 9999...\n");

    // Accept connection
    socklen_t len = sizeof(addr);
    client_fd = accept(listen_fd, (struct sockaddr*)&addr, &len);
    if (client_fd < 0) {
        perror("accept");
        return 1;
    }

    printf("Connection from CID %u\n", addr.svm_cid);

    // Receive data
    int n = recv(client_fd, buffer, sizeof(buffer) - 1, 0);
    if (n > 0) {
        buffer[n] = '\0';
        printf("Received: %s\n", buffer);
    }

    close(client_fd);
    close(listen_fd);
    return 0;
}
```

**Client (Guest to Host):**
```c
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <linux/vm_sockets.h>
#include <unistd.h>

#define VMADDR_CID_HOST 2  // Host is always CID 2

int main() {
    int sock;
    struct sockaddr_vm addr;
    const char *message = "Hello from guest!";

    // Create socket
    sock = socket(AF_VSOCK, SOCK_STREAM, 0);
    if (sock < 0) {
        perror("socket");
        return 1;
    }

    // Connect to host on port 9999
    memset(&addr, 0, sizeof(addr));
    addr.svm_family = AF_VSOCK;
    addr.svm_cid = VMADDR_CID_HOST;  // Connect to host
    addr.svm_port = 9999;

    if (connect(sock, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
        perror("connect");
        return 1;
    }

    printf("Connected to host\n");

    // Send data
    if (send(sock, message, strlen(message), 0) < 0) {
        perror("send");
        return 1;
    }

    printf("Message sent\n");

    close(sock);
    return 0;
}
```

**Compile:**
```bash
gcc -o vsock_server vsock_server.c
gcc -o vsock_client vsock_client.c
```

---

### Python Programming Example

**Server (Host):**
```python
#!/usr/bin/env python3
import socket

# vsock constants
VMADDR_CID_ANY = 0xFFFFFFFF
VMADDR_CID_HOST = 2
AF_VSOCK = 40
SOCK_STREAM = 1

# Create vsock socket
sock = socket.socket(AF_VSOCK, SOCK_STREAM)

# Bind to port 9999
sock.bind((VMADDR_CID_ANY, 9999))
sock.listen(5)

print("Listening on vsock port 9999...")

while True:
    conn, addr = sock.accept()
    print(f"Connection from CID {addr[0]}")
    
    data = conn.recv(1024)
    print(f"Received: {data.decode()}")
    
    conn.send(b"ACK from host")
    conn.close()
```

**Client (Guest):**
```python
#!/usr/bin/env python3
import socket

VMADDR_CID_HOST = 2
AF_VSOCK = 40

# Create vsock socket
sock = socket.socket(AF_VSOCK, socket.SOCK_STREAM)

# Connect to host on port 9999
sock.connect((VMADDR_CID_HOST, 9999))

# Send message
sock.send(b"Hello from guest!")

# Receive response
data = sock.recv(1024)
print(f"Received: {data.decode()}")

sock.close()
```

---

### Go Programming Example

**Server:**
```go
package main

import (
    "fmt"
    "log"
    "net"
    
    "github.com/mdlayher/vsock"
)

func main() {
    // Listen on vsock port 9999
    l, err := vsock.Listen(9999, nil)
    if err != nil {
        log.Fatalf("Failed to listen: %v", err)
    }
    defer l.Close()

    fmt.Println("Listening on vsock port 9999...")

    for {
        conn, err := l.Accept()
        if err != nil {
            log.Printf("Accept error: %v", err)
            continue
        }

        go handleConnection(conn)
    }
}

func handleConnection(conn net.Conn) {
    defer conn.Close()
    
    buf := make([]byte, 1024)
    n, err := conn.Read(buf)
    if err != nil {
        log.Printf("Read error: %v", err)
        return
    }

    fmt.Printf("Received: %s\n", string(buf[:n]))
    conn.Write([]byte("ACK from host"))
}
```

**Client:**
```go
package main

import (
    "fmt"
    "log"
    
    "github.com/mdlayher/vsock"
)

const VMADDR_CID_HOST = 2

func main() {
    // Connect to host on port 9999
    conn, err := vsock.Dial(VMADDR_CID_HOST, 9999, nil)
    if err != nil {
        log.Fatalf("Failed to dial: %v", err)
    }
    defer conn.Close()

    // Send message
    _, err = conn.Write([]byte("Hello from guest!"))
    if err != nil {
        log.Fatalf("Write error: %v", err)
    }

    // Receive response
    buf := make([]byte, 1024)
    n, err := conn.Read(buf)
    if err != nil {
        log.Fatalf("Read error: %v", err)
    }

    fmt.Printf("Received: %s\n", string(buf[:n]))
}
```

---

## Common Use Cases

### 1. Guest Agent Communication

**Purpose:** Host management of guest without network

**Example:** QEMU Guest Agent alternative
```bash
# Host starts vsock server
# Guest connects and receives commands
# No network configuration needed
```

### 2. Time Synchronization

**Purpose:** Sync guest time from host

**chrony with vsock:**
```bash
# Configure chrony to use vsock
# More reliable than NTP over network
```

### 3. Log Collection

**Purpose:** Stream guest logs to host

**Example:**
```python
# Guest: Send logs via vsock
# Host: Receive and aggregate logs
# No rsyslog network configuration
```

### 4. File Transfer

**Purpose:** Transfer files without network setup

```bash
# Simple file transfer over vsock
# Useful during initial VM provisioning
```

### 5. Container Communication

**Purpose:** Container to host communication

**Use with Firecracker/Kata Containers:**
- Lightweight VM containers
- Fast guest-host communication
- Lower overhead than network

### 6. Testing and Development

**Purpose:** Test applications without network

**Benefits:**
- Isolated testing environment
- No IP address conflicts
- Faster than network stack

---

## Tools and Utilities

### socat with vsock

**Install socat:**
```bash
dnf install socat  # RHEL/Fedora
apt install socat  # Ubuntu/Debian
```

**vsock Server:**
```bash
# Listen on vsock port 9999
socat VSOCK-LISTEN:9999,reuseaddr STDIO
```

**vsock Client:**
```bash
# Connect to host (CID 2) port 9999
socat STDIO VSOCK-CONNECT:2:9999
```

**File Transfer:**
```bash
# Host (receiver)
socat VSOCK-LISTEN:9999,reuseaddr OPEN:received_file,create

# Guest (sender)
socat OPEN:file_to_send VSOCK-CONNECT:2:9999
```

### nc (netcat) with vsock

**vsock-aware netcat** (if available):
```bash
# Server
nc-vsock -l 9999

# Client
nc-vsock 2 9999
```

### ncat with vsock

**Using ncat (nmap package):**
```bash
# Server
ncat --vsock -l 9999

# Client
ncat --vsock 2 9999
```

---

## Debugging and Monitoring

### Check vsock Status

**List vsock Connections:**
```bash
# View vsock connections
ss -x | grep vsock

# Or use lsof
lsof | grep vsock

# Kernel statistics
cat /proc/net/vsock
```

### Monitor vsock Traffic

**strace vsock Communication:**
```bash
strace -e socket,connect,bind,listen,accept ./vsock_client
```

### Test vsock Connectivity

**Simple Test:**
```bash
# Host: Listen
socat VSOCK-LISTEN:9999 STDIO

# Guest: Connect and send
echo "test" | socat STDIO VSOCK-CONNECT:2:9999
```

---

## Performance Considerations

**vsock vs Network Sockets:**

| Metric | vsock | TCP/IP |
|--------|-------|--------|
| Latency | Lower | Higher |
| Throughput | Higher | Lower |
| CPU Usage | Lower | Higher |
| Setup | Simple | Complex |
| Firewall | N/A | Required |

**Benchmark Results (typical):**
- **Latency**: 20-50% lower than virtio-net
- **Throughput**: 1.5-2x higher than virtio-net
- **CPU**: 30-40% less CPU usage

**Optimization Tips:**
- Use larger buffer sizes for bulk transfers
- Implement connection pooling for multiple transfers
- Consider SOCK_DGRAM for low-latency messaging
- Pin VMs to CPUs for consistent performance

---

## Security Considerations

### vsock Security Model

**Isolation:**
- Each VM has unique CID
- Only host can connect to all VMs
- VMs can only connect to host (default)
- VM-to-VM blocked by default

### Access Control

**Restrict vsock Access:**
```bash
# Control /dev/vsock permissions
chmod 600 /dev/vsock
chown root:kvm /dev/vsock
```

**SELinux Policy:**
```bash
# Example SELinux type enforcement
allow qemu_t vsock_device_t:chr_file rw_file_perms;
```

### Best Practices

1. **Authenticate connections** (vsock doesn't provide authentication)
2. **Encrypt sensitive data** (vsock doesn't encrypt)
3. **Validate input** from guest/host
4. **Implement access control** at application level
5. **Monitor vsock usage** for anomalies
6. **Use least privilege** for vsock applications

---

## Advanced Topics

### VM-to-VM Communication

**Enable VM-to-VM (if supported):**
- Requires special hypervisor configuration
- Not enabled by default for security
- Use network sockets instead if needed

### Live Migration with vsock

**Behavior:**
- CID preserved across migration
- Connections temporarily disrupted
- Applications should reconnect
- Implement retry logic in applications

### vsock with Containers

**Firecracker VMM:**
```bash
# Firecracker uses vsock for API
# Configure vsock in VM config
"vsock": {
    "guest_cid": 3,
    "uds_path": "/tmp/firecracker.sock"
}
```

**Kata Containers:**
- Uses vsock for agent communication
- Transparent to container workloads

---

## Troubleshooting

### vsock Not Working

**Check Kernel Support:**
```bash
# Check if vsock module exists
modinfo vhost_vsock
modinfo vmw_vsock_virtio_transport

# Check loaded
lsmod | grep vsock
```

**Load Modules:**
```bash
# Host
modprobe vhost_vsock

# Guest
modprobe vmw_vsock_virtio_transport
```

### Connection Refused

**Check CID:**
```bash
# In guest, verify CID
cat /sys/module/vsock/parameters/local_cid

# Verify vsock device in libvirt
virsh dumpxml vm1 | grep vsock
```

### Permission Denied

**Fix Permissions:**
```bash
# Check device permissions
ls -l /dev/vsock

# Fix if needed
chmod 666 /dev/vsock
```

---

## References and Tools

**Libraries:**
- **libc**: Native vsock support in socket API
- **mdlayher/vsock** (Go): https://github.com/mdlayher/vsock
- **python-vsock**: Native AF_VSOCK support

**Related Projects:**
- **virtiofsd**: virtio-fs uses vsock
- **vhost-user**: Can use vsock transport
- **QEMU Guest Agent**: Can use vsock

**Documentation:**
- [Linux vsock kernel docs](https://www.kernel.org/doc/html/latest/networking/vsock.html)
- [virtio spec](https://docs.oasis-open.org/virtio/virtio/v1.1/virtio-v1.1.html)
- [Firecracker vsock](https://github.com/firecracker-microvm/firecracker/blob/main/docs/vsock.md)
