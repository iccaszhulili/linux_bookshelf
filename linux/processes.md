# Processes, Signals, and cgroups

Comprehensive reference for Linux process management, signal handling, cgroups v2, namespaces, and capabilities.

---

## Process Lifecycle

```
fork()          exec()           exit()
Parent ──────► Child ──────► Running ──────► Zombie
  │              │               │              │
  │              │               │          wait()/waitpid()
  │              │               │              │
  │              │               │              ▼
  │              │               │           Reaped
  │              │               │
  │              │          SIGSTOP/Ctrl-Z
  │              │               │
  │              │               ▼
  │              │           Stopped (T)
  │              │               │
  │              │          SIGCONT
  │              │               │
  │              │               ▼
  │              │           Running
```

### Process States

| State | Code | Meaning |
|-------|------|---------|
| Running | R | On CPU or in run queue |
| Sleeping (interruptible) | S | Waiting for event, can be signaled |
| Sleeping (uninterruptible) | D | Waiting for I/O, cannot be interrupted |
| Stopped | T | Stopped by signal (SIGSTOP/SIGTSTP) |
| Zombie | Z | Exited but parent hasn't called wait() |
| Dead | X | Being removed (transient) |
| Idle | I | Kernel thread, idle |

---

## Process Inspection

### ps

```bash
# All processes, full format
ps aux
ps -ef

# Process tree
ps auxf
ps -ejH

# Specific columns
ps -eo pid,ppid,uid,user,stat,rss,vsz,pcpu,pmem,comm
ps -eo pid,ppid,ni,pri,psr,comm         # scheduling info (nice, priority, CPU)

# By user
ps -u www-data

# Threads
ps -eLf                    # all threads
ps -T -p PID               # threads of specific process

# Custom sort
ps aux --sort=-%mem         # sort by memory descending
ps aux --sort=-pcpu         # sort by CPU descending

# Process group / session
ps -eo pid,pgid,sid,comm
```

### /proc/PID

```bash
# Process info from procfs
cat /proc/PID/status        # human-readable status
cat /proc/PID/stat          # machine-readable stats
cat /proc/PID/cmdline | tr '\0' ' '   # full command line
ls -la /proc/PID/exe        # executable path (symlink)
ls -la /proc/PID/cwd        # current working directory
ls -la /proc/PID/root       # root directory (chroot)
ls -la /proc/PID/fd/        # open file descriptors
cat /proc/PID/maps          # memory mappings
cat /proc/PID/smaps         # detailed memory maps
cat /proc/PID/io            # I/O statistics
cat /proc/PID/limits        # resource limits
cat /proc/PID/environ | tr '\0' '\n'  # environment variables
cat /proc/PID/cgroup        # cgroup membership
ls /proc/PID/ns/            # namespace inode refs
cat /proc/PID/oom_score     # OOM kill score (0-1000)
cat /proc/PID/oom_score_adj # OOM adjustment (-1000 to 1000)
```

### Other Tools

```bash
# Process tree
pstree -p                  # with PIDs
pstree -pa                 # with PIDs and arguments
pstree -u username         # for specific user

# top / htop
top -Hp PID                # threads of process
top -bn1 -o %MEM           # batch mode, sort by memory

# Real-time monitoring
pidstat 1                  # per-process CPU every 1s
pidstat -d 1               # per-process disk I/O
pidstat -r 1               # per-process memory
pidstat -t -p PID 1        # per-thread stats

# Open files
lsof -p PID               # files opened by process
lsof -i :80               # processes using port 80
lsof -u username           # files opened by user
lsof +D /var/log           # files open under directory

# File descriptors
ls -la /proc/PID/fd
cat /proc/PID/fdinfo/FD    # details about specific fd

# strace (system call tracing)
strace -p PID              # attach to running process
strace -f command          # trace + children
strace -e trace=open,read  # filter syscalls
strace -c command          # summary count
strace -o output.txt command
```

---

## Signals

| Signal | Number | Default | Purpose |
|--------|--------|---------|---------|
| SIGHUP | 1 | Terminate | Hangup / reload config |
| SIGINT | 2 | Terminate | Interrupt (Ctrl-C) |
| SIGQUIT | 3 | Core dump | Quit (Ctrl-\\) |
| SIGKILL | 9 | Terminate | Force kill (uncatchable) |
| SIGTERM | 15 | Terminate | Graceful termination |
| SIGSTOP | 19 | Stop | Pause process (uncatchable) |
| SIGTSTP | 20 | Stop | Terminal stop (Ctrl-Z) |
| SIGCONT | 18 | Continue | Resume stopped process |
| SIGUSR1 | 10 | Terminate | User-defined |
| SIGUSR2 | 12 | Terminate | User-defined |
| SIGCHLD | 17 | Ignore | Child status changed |
| SIGPIPE | 13 | Terminate | Broken pipe |
| SIGALRM | 14 | Terminate | Timer expired |
| SIGSEGV | 11 | Core dump | Segmentation fault |
| SIGBUS | 7 | Core dump | Bus error |
| SIGABRT | 6 | Core dump | Abort |

```bash
# Send signals
kill PID                   # SIGTERM (default)
kill -9 PID                # SIGKILL
kill -HUP PID              # SIGHUP (reload)
kill -USR1 PID             # SIGUSR1
kill -STOP PID             # pause
kill -CONT PID             # resume

# By name
kill -s SIGTERM PID
killall process_name       # by process name
pkill -f "pattern"         # by command line pattern
pkill -u username          # by user
pkill -P PPID              # by parent PID

# List signals
kill -l
```

---

## Job Control

```bash
# Background / foreground
command &                  # start in background
Ctrl-Z                     # suspend foreground process
bg                         # resume in background
bg %2                      # resume job 2 in background
fg                         # bring to foreground
fg %1                      # bring job 1 to foreground
jobs                       # list jobs
jobs -l                    # with PIDs

# Disown (detach from terminal)
disown                     # disown last job
disown %1                  # disown job 1
disown -a                  # disown all
nohup command &            # immune to hangup + redirect stdout

# Wait
wait                       # wait for all background jobs
wait PID                   # wait for specific process
wait -n                    # wait for any single job
```

---

## Process Priority

### nice / renice

```bash
# Nice values: -20 (highest priority) to 19 (lowest)
nice -n 10 command         # start with lower priority
nice -n -5 command         # higher priority (needs root)

renice -n 5 -p PID         # change running process
renice -n 5 -u username    # all processes of user
renice -n -10 -g PGID      # all processes in group
```

### Scheduling Policies

```bash
# View scheduling
chrt -p PID

# Set real-time priority (needs root)
chrt -f 50 command         # SCHED_FIFO, priority 50
chrt -r 50 command         # SCHED_RR, priority 50
chrt -o 0 command          # SCHED_OTHER (normal)
chrt -b 0 command          # SCHED_BATCH
chrt -i 0 command          # SCHED_IDLE

# CPU affinity
taskset -c 0,2 command     # run on CPUs 0 and 2
taskset -cp 0-3 PID        # set affinity of running process
taskset -p PID             # show current affinity
```

### ionice

```bash
# I/O scheduling classes: 1=realtime, 2=best-effort, 3=idle
ionice -c 3 command        # idle class
ionice -c 2 -n 4 command   # best-effort, priority 4 (0-7)
ionice -c 2 -n 0 -p PID   # set on running process
ionice -p PID              # show current
```

---

## cgroups v2

### Hierarchy

```
/sys/fs/cgroup/              (root cgroup)
├── system.slice/            (system services)
│   ├── httpd.service/
│   └── sshd.service/
├── user.slice/              (user sessions)
│   ├── user-1000.slice/
│   │   └── session-1.scope/
│   └── user-0.slice/
└── machine.slice/           (VMs and containers)
    └── qemu-vm1.scope/
```

### Controllers

| Controller | File Prefix | Purpose |
|------------|-------------|---------|
| cpu | `cpu.` | CPU time distribution |
| memory | `memory.` | Memory limits and accounting |
| io | `io.` | Block I/O limits |
| pids | `pids.` | Process count limits |
| cpuset | `cpuset.` | CPU and memory node pinning |
| rdma | `rdma.` | RDMA resource limits |

### Key Files

```bash
# CPU
cat /sys/fs/cgroup/system.slice/httpd.service/cpu.weight       # relative weight (1-10000)
cat /sys/fs/cgroup/system.slice/httpd.service/cpu.max           # quota period_us
cat /sys/fs/cgroup/system.slice/httpd.service/cpu.stat          # usage statistics

# Memory
cat memory.current           # current usage in bytes
cat memory.min               # guaranteed minimum
cat memory.low               # best-effort minimum
cat memory.high              # throttling threshold
cat memory.max               # hard limit (OOM on exceed)
cat memory.stat              # detailed stats (anon, file, slab, etc.)
cat memory.swap.current      # current swap usage
cat memory.swap.max           # swap limit
cat memory.events            # OOM events, etc.
cat memory.pressure          # PSI (pressure stall information)

# I/O
cat io.weight                # relative weight
cat io.max                   # per-device bandwidth/IOPS limits
cat io.stat                  # per-device I/O stats
cat io.pressure              # PSI

# PIDs
cat pids.current             # current count
cat pids.max                 # limit

# CPU set
cat cpuset.cpus              # allowed CPUs
cat cpuset.mems              # allowed memory nodes
cat cpuset.cpus.effective    # effective CPUs

# Common
cat cgroup.controllers       # available controllers
cat cgroup.subtree_control   # enabled controllers for children
cat cgroup.procs             # PIDs in this cgroup
cat cgroup.threads           # TIDs in this cgroup
cat cgroup.type              # domain, threaded, domain threaded
```

### Manual cgroup Management

```bash
# Create a cgroup
mkdir /sys/fs/cgroup/my_group

# Enable controllers for children
echo "+cpu +memory +io +pids" > /sys/fs/cgroup/my_group/cgroup.subtree_control

# Create child group
mkdir /sys/fs/cgroup/my_group/task1

# Set limits
echo "200000 100000" > /sys/fs/cgroup/my_group/task1/cpu.max    # 200% CPU
echo 536870912 > /sys/fs/cgroup/my_group/task1/memory.max       # 512MB
echo 100 > /sys/fs/cgroup/my_group/task1/pids.max               # max 100 processes

# Move process into cgroup
echo PID > /sys/fs/cgroup/my_group/task1/cgroup.procs
```

### PSI (Pressure Stall Information)

```bash
# System-wide
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
# Output: some avg10=0.50 avg60=1.20 avg300=0.80 total=12345678
#         full avg10=0.10 avg60=0.30 avg300=0.20 total=2345678
# "some" = at least one task stalled
# "full" = all tasks stalled (not available for cpu)

# Per-cgroup
cat /sys/fs/cgroup/system.slice/httpd.service/cpu.pressure
cat /sys/fs/cgroup/system.slice/httpd.service/memory.pressure
cat /sys/fs/cgroup/system.slice/httpd.service/io.pressure
```

---

## Namespaces

| Namespace | Flag | Isolates |
|-----------|------|----------|
| Mount | `CLONE_NEWNS` | Filesystem mount points |
| PID | `CLONE_NEWPID` | Process ID numbers |
| Network | `CLONE_NEWNET` | Network stack (interfaces, routes, iptables) |
| UTS | `CLONE_NEWUTS` | Hostname and domain name |
| IPC | `CLONE_NEWIPC` | System V IPC, POSIX message queues |
| User | `CLONE_NEWUSER` | UIDs/GIDs (unprivileged containers) |
| Cgroup | `CLONE_NEWCGROUP` | Cgroup root view |
| Time | `CLONE_NEWTIME` | Boot and monotonic clocks |

```bash
# View namespaces of a process
ls -la /proc/PID/ns/
lsns                       # list all namespaces
lsns -t net                # only network namespaces
lsns -p PID                # namespaces of specific process

# Create and enter namespaces
unshare --mount --pid --fork --mount-proc bash    # new mount + PID ns
unshare --net bash                                 # new network ns
unshare --user --map-root-user bash                # user ns (become root inside)

# Enter existing namespace
nsenter -t PID --mount --pid --net    # enter PID's namespaces
nsenter -t PID -a                      # all namespaces

# Network namespaces (ip netns)
ip netns add test
ip netns list
ip netns exec test ip addr             # run command in netns
ip link add veth0 type veth peer name veth1
ip link set veth1 netns test           # move interface to netns
ip netns del test
```

---

## Capabilities

Fine-grained root privilege decomposition.

| Capability | Allows |
|------------|--------|
| `CAP_NET_BIND_SERVICE` | Bind to ports < 1024 |
| `CAP_NET_RAW` | Use raw sockets (ping) |
| `CAP_NET_ADMIN` | Network configuration |
| `CAP_SYS_ADMIN` | Broad sysadmin (mount, sethostname, etc.) |
| `CAP_SYS_PTRACE` | Trace any process |
| `CAP_SYS_TIME` | Set system clock |
| `CAP_SYS_RESOURCE` | Override resource limits |
| `CAP_DAC_OVERRIDE` | Bypass file permission checks |
| `CAP_CHOWN` | Change file ownership |
| `CAP_KILL` | Send signals to any process |
| `CAP_SETUID` / `CAP_SETGID` | Change UID/GID |
| `CAP_FOWNER` | Bypass ownership checks on files |
| `CAP_SYS_NICE` | Set nice/scheduling priority |
| `CAP_SYS_BOOT` | Reboot |
| `CAP_AUDIT_WRITE` | Write audit log |

```bash
# View capabilities
getpcaps PID               # process capabilities
cat /proc/PID/status | grep Cap

# File capabilities
getcap /usr/bin/ping
# /usr/bin/ping cap_net_raw=ep

setcap 'cap_net_bind_service=+ep' /usr/bin/myapp
setcap -r /usr/bin/myapp   # remove all capabilities

# Decode capability hex from /proc/PID/status
capsh --decode=00000000a80425fb

# Run with specific capabilities
capsh --caps="cap_net_bind_service+eip" -- -c "/usr/bin/myapp"

# In systemd units
# [Service]
# CapabilityBoundingSet=CAP_NET_BIND_SERVICE
# AmbientCapabilities=CAP_NET_BIND_SERVICE
```

---

## Resource Limits (ulimit / prlimit)

```bash
# View limits
ulimit -a                  # all limits (soft)
ulimit -Ha                 # all limits (hard)

# Set limits (current shell)
ulimit -n 65536            # max open files
ulimit -u 4096             # max user processes
ulimit -l unlimited        # max locked memory
ulimit -c unlimited        # core dump size

# View/set limits for running process
prlimit --pid PID
prlimit --pid PID --nofile=65536:65536    # soft:hard
```

```bash
# /etc/security/limits.conf
# <user/group>  <type>  <item>  <value>
*               soft    nofile  65536
*               hard    nofile  131072
@developers     soft    nproc   4096
www-data        hard    as      4194304    # 4GB address space
```

---

## OOM Killer

```bash
# View OOM score (higher = more likely to be killed)
cat /proc/PID/oom_score

# Adjust OOM priority (-1000 to 1000)
echo -1000 > /proc/PID/oom_score_adj    # never kill (e.g., sshd)
echo 1000 > /proc/PID/oom_score_adj     # kill first
echo 0 > /proc/PID/oom_score_adj        # default

# systemd unit
# [Service]
# OOMScoreAdjust=-900

# Disable OOM killer for a cgroup
echo 1 > /sys/fs/cgroup/my_group/memory.oom.group

# Check OOM events
dmesg | grep -i "out of memory"
journalctl -k | grep -i oom
```
