# Performance Analysis and Tuning

Comprehensive reference for Linux performance — CPU, memory, disk, network analysis, sysctl tuning, and observability tools.

---

## Methodology: USE Method

For every resource, check **Utilization**, **Saturation**, and **Errors**.

| Resource | Utilization | Saturation | Errors |
|----------|-------------|------------|--------|
| CPU | `mpstat`, `top`, `vmstat` (us+sy) | `vmstat` (r > CPU count), load avg | `perf stat` (hw errors) |
| Memory | `free`, `vmstat` (used) | `vmstat` (si/so > 0), OOM | `dmesg` (MCE, ECC) |
| Disk I/O | `iostat` (%util) | `iostat` (avgqu-sz) | `iostat` (errors), `smartctl` |
| Network | `sar -n DEV` (rx/tx %) | `ss -tm` (send-Q), `netstat -s` (retrans) | `ip -s link` (errors, drops) |
| File descriptors | `/proc/sys/fs/file-nr` | — | "too many open files" |

---

## CPU Analysis

### Overview Tools

```bash
# Load average (1, 5, 15 min)
uptime
cat /proc/loadavg
# Load > number of CPUs → saturation

# Per-CPU statistics
mpstat -P ALL 1                # all CPUs, every 1s
# Key columns: %usr, %sys, %iowait, %idle
# High %sys → kernel overhead, context switches
# High %iowait → waiting for I/O

# vmstat (virtual memory statistics)
vmstat 1                       # every 1s
# r  = run queue (saturation if > CPU count)
# b  = blocked (waiting for I/O)
# us = user time, sy = system time
# id = idle, wa = I/O wait, st = steal (VM)

# top
top
# Press 1 to show per-CPU
# Press P to sort by CPU
# Press M to sort by memory
# Press H to show threads
# Press c to show full command

# htop (interactive, better UX)
htop
```

### CPU Profiling

```bash
# perf — hardware performance counters
perf stat command              # count events during command
perf stat -d command           # detailed counters
perf top                       # live CPU profiling (system-wide)
perf record -g command         # record call graph
perf report                    # display recorded data
perf record -F 99 -ag -- sleep 30    # system-wide 30s sample

# CPU flame graph workflow
perf record -F 99 -ag -- sleep 30
perf script > perf.data.txt
# Use brendangregg/FlameGraph tools:
# stackcollapse-perf.pl perf.data.txt | flamegraph.pl > flame.svg

# strace (system call tracing)
strace -c command              # syscall summary
strace -T -p PID               # time per syscall on running process
strace -e trace=read,write -p PID

# Context switches
pidstat -w 1                   # per-process context switches
vmstat 1                       # system-wide (cs column)
```

### CPU Scheduling

```bash
# View scheduler info
cat /proc/sched_debug
cat /sys/kernel/debug/sched/debug    # if debugfs mounted

# Tunable
sysctl kernel.sched_min_granularity_ns    # min timeslice
sysctl kernel.sched_latency_ns            # scheduling period
sysctl kernel.sched_migration_cost_ns     # migration threshold
```

---

## Memory Analysis

```bash
# Overview
free -h                        # human-readable
# Key: "available" = memory available for new allocations (includes reclaimable cache)

# Detailed
cat /proc/meminfo
# MemTotal, MemFree, MemAvailable, Buffers, Cached, SwapTotal, SwapFree
# Slab, SReclaimable, SUnreclaim, Committed_AS, HugePages_*

# vmstat
vmstat 1
# si = swap in (pages from swap), so = swap out (pages to swap)
# si/so > 0 sustained → memory pressure

# Per-process
ps aux --sort=-%mem | head -20
top -o %MEM
pidstat -r 1                   # per-process memory stats

# Detailed process memory
pmap -x PID                    # detailed memory map
cat /proc/PID/smaps_rollup     # summary of all mappings
cat /proc/PID/status | grep -i vm   # VmRSS, VmSize, etc.

# Slab allocator (kernel memory)
slabtop
cat /proc/slabinfo

# Page cache
cat /proc/meminfo | grep -E "^(Cached|Buffers|Dirty|Writeback)"

# NUMA
numastat
numastat -p PID
numactl --hardware
```

### Memory Tuning

```bash
# Swappiness (0-200, lower = prefer evicting cache over swapping)
sysctl vm.swappiness=10

# Dirty page writeback
sysctl vm.dirty_ratio=20                      # % of total memory before sync write
sysctl vm.dirty_background_ratio=5            # % before background writeback
sysctl vm.dirty_expire_centisecs=3000         # age before writeback (30s)
sysctl vm.dirty_writeback_centisecs=500       # writeback check interval (5s)

# Overcommit
sysctl vm.overcommit_memory=0                 # 0=heuristic, 1=always, 2=never
sysctl vm.overcommit_ratio=50                 # if overcommit_memory=2

# Drop caches (debugging, not production tuning)
echo 1 > /proc/sys/vm/drop_caches            # page cache
echo 2 > /proc/sys/vm/drop_caches            # slab
echo 3 > /proc/sys/vm/drop_caches            # both

# Transparent huge pages
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never
echo madvise > /sys/kernel/mm/transparent_hugepage/enabled   # recommended for DBs
echo never > /sys/kernel/mm/transparent_hugepage/enabled     # disable completely

# OOM
sysctl vm.panic_on_oom=0                      # 0=kill process, 1=kernel panic
sysctl vm.oom_kill_allocating_task=1          # kill the allocating process
```

---

## Disk I/O Analysis

```bash
# iostat
iostat -xz 1                   # extended stats, every 1s
# Key columns:
# r/s, w/s       — reads/writes per second
# rkB/s, wkB/s   — throughput
# await           — average I/O latency (ms), includes queue time
# r_await, w_await — read/write latency separately
# %util           — device utilization (100% = saturated for single-queue)
# avgqu-sz        — average queue depth

# iotop (per-process I/O)
iotop
iotop -oP                      # only processes with I/O, per-process (not per-thread)
iotop -a                       # accumulated I/O

# Per-process I/O stats
pidstat -d 1                   # disk I/O per process
cat /proc/PID/io               # read_bytes, write_bytes, etc.

# Block device stats
cat /proc/diskstats

# blktrace (detailed block I/O tracing)
blktrace -d /dev/sda -o trace
blkparse -i trace -d combined.bin
btt -i combined.bin            # analyze latencies

# ioping (latency measurement)
ioping /dev/sda                # sequential latency
ioping -R /dev/sda             # random read IOPS
```

### I/O Tuning

```bash
# Readahead
blockdev --getra /dev/sda                     # current (in 512-byte sectors)
blockdev --setra 4096 /dev/sda                # set to 2MB (4096 * 512)

# Queue depth
echo 128 > /sys/block/sda/queue/nr_requests

# I/O scheduler (see storage.md for details)
cat /sys/block/sda/queue/scheduler
echo mq-deadline > /sys/block/sda/queue/scheduler

# Disable atime updates
mount -o remount,noatime /
```

---

## Network Analysis

```bash
# Bandwidth
sar -n DEV 1                   # per-interface stats every 1s
# rxpck/s, txpck/s — packets per second
# rxkB/s, txkB/s   — throughput
# %ifutil           — utilization

# iftop (live bandwidth per connection)
iftop -i eth0

# nload (per-interface bandwidth graph)
nload eth0

# Connection stats
ss -s                          # summary (TCP states, etc.)
ss -ti                         # TCP internal info (cwnd, rtt, retransmits)

# Errors and drops
ip -s link show eth0           # RX/TX errors, drops, overruns
ethtool -S eth0                # detailed NIC counters
cat /proc/net/snmp             # protocol-level stats

# Retransmits
nstat -az | grep -i retrans
# TcpRetransSegs: total retransmissions
# TcpExtTCPLostRetransmit: retransmit not recovered

# TCP connection tracking
conntrack -L                   # list tracked connections
conntrack -S                   # statistics

# Network throughput test
iperf3 -s                      # server
iperf3 -c server_ip            # client
iperf3 -c server_ip -R         # reverse direction
iperf3 -c server_ip -P 4      # 4 parallel streams
```

---

## System-Wide Tools

### sar (System Activity Reporter)

```bash
# Collect data (runs via cron, stored in /var/log/sa/)
# Configure: /etc/sysconfig/sysstat or /etc/default/sysstat

# CPU
sar -u 1 5                    # CPU usage, 1s interval, 5 times
sar -u ALL 1                  # detailed CPU (usr, nice, sys, iowait, steal, etc.)

# Memory
sar -r 1                      # memory utilization
sar -S 1                      # swap utilization

# Disk
sar -d 1                      # block device activity
sar -b 1                      # I/O transfer rates

# Network
sar -n DEV 1                  # network device stats
sar -n SOCK 1                 # socket stats
sar -n TCP 1                  # TCP stats

# Historical data
sar -u -f /var/log/sa/sa15    # CPU from 15th of month
sar -r -s 09:00 -e 12:00 -f /var/log/sa/sa15   # time range
```

### dstat (vmstat + iostat + netstat combined)

```bash
dstat                          # default: cpu, disk, net, paging, sys
dstat -cdnm                    # cpu, disk, net, memory
dstat --top-cpu --top-mem      # top processes
dstat -t --output report.csv   # timestamped CSV output
```

### /proc/stat Quick Reference

```bash
cat /proc/stat                 # system-wide CPU stats
cat /proc/loadavg              # load + running/total processes
cat /proc/vmstat               # virtual memory stats (pgfault, pswpin, etc.)
cat /proc/diskstats            # disk I/O stats
cat /proc/net/dev              # network interface stats
cat /proc/interrupts           # IRQ counts per CPU
cat /proc/softirqs             # softirq counts per CPU
```

---

## BPF / bpftrace

### bpftrace (high-level BPF tracing)

```bash
# One-liners
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args.filename)); }'
bpftrace -e 'tracepoint:block:block_rq_issue { @[comm] = count(); }'
bpftrace -e 'profile:hz:99 { @[kstack] = count(); }'          # CPU profiling
bpftrace -e 'tracepoint:sched:sched_process_exec { printf("%s pid=%d\n", str(args.filename), pid); }'
bpftrace -e 'kretprobe:vfs_read { @bytes = hist(retval); }'   # read size histogram

# Tools (from bpftrace/tools/)
biolatency.bt                  # block I/O latency histogram
biosnoop.bt                    # per-event block I/O
tcpconnect.bt                  # TCP connect events
tcpaccept.bt                   # TCP accept events
opensnoop.bt                   # file open events
execsnoop.bt                   # process exec events
runqlat.bt                     # CPU run queue latency
```

### BCC Tools

```bash
# Install: dnf install bcc-tools (tools in /usr/share/bcc/tools/)

# CPU
runqlat                        # run queue latency
runqlen                        # run queue length
cpudist                        # on/off CPU time distribution
profile                        # CPU profiling (stack traces)
offcputime                     # off-CPU analysis
funccount 'vfs_*'              # count kernel function calls

# Memory
memleak -p PID                 # memory leak detection
cachestat                      # page cache hit/miss
slabratetop                    # slab allocation rates

# Disk
biolatency                     # block I/O latency
biosnoop                       # per-I/O tracing
biotop                         # top-like for block I/O
ext4slower 1                   # slow ext4 operations
fileslower 1                   # slow file operations

# Network
tcpconnect                     # TCP connect tracing
tcpaccept                      # TCP accept tracing
tcplife                        # TCP session lifetimes
tcpretrans                     # TCP retransmissions
tcptop                         # TCP throughput by connection

# General
trace 'sys_read (size_t)arg2'  # trace with arguments
argdist -H 'r::vfs_read():int:$retval'  # histogram of return values
funclatency ext4_file_write_iter  # function latency
```

---

## Performance Checklist

```bash
# 60-second analysis (Brendan Gregg's checklist)
uptime                         # load averages
dmesg -T | tail                # kernel errors
vmstat 1                       # overall stats
mpstat -P ALL 1                # per-CPU
pidstat 1                      # per-process CPU
iostat -xz 1                   # disk I/O
free -m                        # memory
sar -n DEV 1                   # network
sar -n TCP,ETCP 1              # TCP stats
top                            # overview
```

---

## Benchmarking

```bash
# CPU
sysbench cpu --threads=4 run

# Memory
sysbench memory --threads=4 run

# Disk
fio --name=test --rw=randread --bs=4k --size=1G --numjobs=4 \
    --iodepth=32 --runtime=30 --ioengine=libaio --direct=1

# Network
iperf3 -s                      # server side
iperf3 -c server_ip -t 30      # client, 30 second test

# Filesystem
bonnie++ -d /mnt/test -u root

# System-wide
stress-ng --cpu 4 --vm 2 --vm-bytes 1G --timeout 60s
```
