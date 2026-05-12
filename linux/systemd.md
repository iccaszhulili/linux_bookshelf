# systemd

Comprehensive reference for systemd — the system and service manager for Linux.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│ systemd (PID 1)                                                 │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ .service │  │ .socket  │  │ .timer   │  │ .mount   │       │
│  │ units    │  │ units    │  │ units    │  │ units    │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ .target  │  │ .path    │  │ .device  │  │ .slice   │       │
│  │ units    │  │ units    │  │ units    │  │ (cgroups)│       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│                                                                 │
│  Components:                                                    │
│  ├── journald     (logging)                                     │
│  ├── logind       (login/session management)                    │
│  ├── networkd     (network configuration)                       │
│  ├── resolved     (DNS resolution)                              │
│  ├── timesyncd    (NTP sync)                                    │
│  ├── tmpfiles.d   (volatile/temporary file management)          │
│  ├── sysusers.d   (system user/group creation)                  │
│  └── udevd        (device management)                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Unit Types

| Type | Extension | Purpose |
|------|-----------|---------|
| Service | `.service` | Daemons, one-shot commands |
| Socket | `.socket` | IPC/network socket activation |
| Timer | `.timer` | Scheduled execution (cron replacement) |
| Mount | `.mount` | Filesystem mount points |
| Automount | `.automount` | On-demand mount |
| Target | `.target` | Grouping/synchronization point |
| Path | `.path` | Filesystem path monitoring |
| Device | `.device` | udev device exposure |
| Swap | `.swap` | Swap partition/file |
| Slice | `.slice` | cgroup resource grouping |
| Scope | `.scope` | Externally created process group |

### Unit File Locations

| Path | Priority | Purpose |
|------|----------|---------|
| `/etc/systemd/system/` | Highest | Admin overrides |
| `/run/systemd/system/` | Middle | Runtime (transient) |
| `/usr/lib/systemd/system/` | Lowest | Package defaults |

```bash
# Show where a unit file lives
systemctl show -p FragmentPath sshd.service

# List all unit file paths
systemd-analyze unit-paths

# Override a unit without editing the original
systemctl edit sshd.service          # creates drop-in at /etc/systemd/system/sshd.service.d/override.conf
systemctl edit --full sshd.service   # full copy to /etc/systemd/system/
```

---

## systemctl

### Service Management

```bash
# Basic lifecycle
systemctl start httpd.service
systemctl stop httpd.service
systemctl restart httpd.service
systemctl reload httpd.service        # reload config without restart
systemctl reload-or-restart httpd.service

# Enable/disable at boot
systemctl enable httpd.service        # create symlinks in target wants
systemctl disable httpd.service       # remove symlinks
systemctl enable --now httpd.service  # enable + start
systemctl is-enabled httpd.service

# Status
systemctl status httpd.service        # status + recent logs
systemctl is-active httpd.service
systemctl is-failed httpd.service

# Mask (prevent starting entirely)
systemctl mask httpd.service          # symlink to /dev/null
systemctl unmask httpd.service
```

### Listing Units

```bash
# Running units
systemctl list-units
systemctl list-units --type=service
systemctl list-units --state=failed

# All installed unit files
systemctl list-unit-files
systemctl list-unit-files --type=timer

# Dependencies
systemctl list-dependencies httpd.service
systemctl list-dependencies --reverse httpd.service
systemctl list-dependencies --before httpd.service
systemctl list-dependencies --after httpd.service
```

### System State

```bash
# Default target (runlevel equivalent)
systemctl get-default
systemctl set-default multi-user.target     # text mode
systemctl set-default graphical.target      # GUI

# Target isolation (switch runlevel)
systemctl isolate multi-user.target
systemctl isolate rescue.target
systemctl isolate emergency.target

# System control
systemctl reboot
systemctl poweroff
systemctl halt
systemctl suspend
systemctl hibernate
systemctl hybrid-sleep
systemctl kexec              # fast reboot via kexec

# Reload all unit files
systemctl daemon-reload

# Show system state
systemctl is-system-running   # running, degraded, maintenance, etc.
```

---

## Writing Unit Files

### Service Unit

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
Documentation=https://example.com/docs
After=network-online.target postgresql.service
Wants=network-online.target
Requires=postgresql.service

[Service]
Type=notify
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
Environment=NODE_ENV=production
EnvironmentFile=-/etc/sysconfig/myapp
ExecStartPre=/opt/myapp/pre-start.sh
ExecStart=/opt/myapp/bin/server --config /etc/myapp/config.yaml
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/opt/myapp/bin/graceful-stop
Restart=on-failure
RestartSec=5
TimeoutStartSec=30
TimeoutStopSec=30
WatchdogSec=60

# Security hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/myapp /var/log/myapp

# Resource limits
LimitNOFILE=65536
LimitNPROC=4096
MemoryMax=2G
CPUQuota=200%

[Install]
WantedBy=multi-user.target
```

### Service Types

| Type | Behavior |
|------|----------|
| `simple` | Default. Process started by ExecStart is the main process |
| `exec` | Like simple, but service manager waits for exec() to succeed |
| `forking` | Process forks; parent exits; child is main. Use `PIDFile=` |
| `oneshot` | Short-lived. RemainAfterExit=yes keeps it "active" after exit |
| `notify` | Service sends sd_notify("READY=1") when ready |
| `dbus` | Ready when D-Bus name acquired |
| `idle` | Like simple, but delays start until all jobs dispatched |

### Restart Policies

| Restart= | On clean exit | On unclean signal | On timeout | On watchdog | On failure |
|----------|:---:|:---:|:---:|:---:|:---:|
| `no` | | | | | |
| `on-success` | X | | | | |
| `on-failure` | | X | X | X | X |
| `on-abnormal` | | X | X | X | |
| `on-watchdog` | | | | X | |
| `on-abort` | | X | | | |
| `always` | X | X | X | X | X |

### Socket Activation

```ini
# /etc/systemd/system/myapp.socket
[Unit]
Description=My Application Socket

[Socket]
ListenStream=8080
# or ListenStream=/run/myapp.sock for UNIX socket
Accept=no
# Accept=yes creates a new service instance per connection

[Install]
WantedBy=sockets.target
```

```ini
# Corresponding service (started on first connection)
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
Requires=myapp.socket

[Service]
Type=notify
ExecStart=/opt/myapp/bin/server
# Receives socket fd from systemd (fd 3+)
```

### Timer Unit

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily Backup Timer

[Timer]
OnCalendar=*-*-* 02:00:00
# or monotonic: OnBootSec=5min, OnUnitActiveSec=1h
RandomizedDelaySec=15min
Persistent=true
# Persistent=true: if missed (system off), run immediately on next boot

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Daily Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

### OnCalendar Expressions

```
*-*-* 00:00:00          every day at midnight
Mon *-*-* 09:00:00      every Monday at 9am
*-*-01 00:00:00         first of every month
*-01,07-01 00:00:00     Jan 1 and Jul 1
Mon..Fri *-*-* 08:00:00 weekdays at 8am
*-*-* *:00/15:00        every 15 minutes
hourly                   shortcut for *-*-* *:00:00
daily                    shortcut for *-*-* 00:00:00
weekly                   shortcut for Mon *-*-* 00:00:00
monthly                  shortcut for *-*-01 00:00:00
```

```bash
# Validate calendar expressions
systemd-analyze calendar "Mon..Fri *-*-* 08:00:00"
systemd-analyze calendar --iterations=5 "daily"

# List timers
systemctl list-timers --all
```

### Path Unit

```ini
# /etc/systemd/system/watch-uploads.path
[Unit]
Description=Watch /var/uploads for new files

[Path]
PathChanged=/var/uploads
# PathExists=, PathExistsGlob=, PathModified=, DirectoryNotEmpty=

[Install]
WantedBy=multi-user.target
```

### Mount Unit

```ini
# /etc/systemd/system/data.mount
# Filename must match mountpoint: data.mount → /data
[Unit]
Description=Data Partition

[Mount]
What=/dev/vg0/data
Where=/data
Type=xfs
Options=defaults,noatime

[Install]
WantedBy=multi-user.target
```

---

## Drop-in Overrides

```bash
# Create a drop-in snippet (does NOT replace the full unit)
systemctl edit httpd.service
# Opens editor to create /etc/systemd/system/httpd.service.d/override.conf
```

```ini
# /etc/systemd/system/httpd.service.d/limits.conf
[Service]
LimitNOFILE=65536
MemoryMax=4G
```

```bash
# Show effective configuration (unit + drop-ins merged)
systemctl cat httpd.service

# Show all properties
systemctl show httpd.service
systemctl show -p MainPID,MemoryCurrent httpd.service
```

---

## journalctl

### Viewing Logs

```bash
# All logs (newest last)
journalctl

# Follow (tail -f equivalent)
journalctl -f

# Reverse (newest first)
journalctl -r

# Specific unit
journalctl -u httpd.service
journalctl -u httpd.service -u php-fpm.service    # multiple units
journalctl -u httpd.service --since today

# By time range
journalctl --since "2024-01-15 09:00" --until "2024-01-15 12:00"
journalctl --since "1 hour ago"
journalctl --since today
journalctl -b                                      # current boot
journalctl -b -1                                   # previous boot

# By priority
journalctl -p err                  # err and above (crit, alert, emerg)
journalctl -p warning..err         # range

# By PID/UID
journalctl _PID=1234
journalctl _UID=1000
journalctl _COMM=sshd

# Kernel messages (dmesg equivalent)
journalctl -k
journalctl -k -b -1               # kernel messages from previous boot

# Output formats
journalctl -o verbose              # all fields
journalctl -o json                 # JSON
journalctl -o json-pretty          # pretty JSON
journalctl -o short-iso            # timestamps in ISO format
journalctl -o cat                  # message only, no metadata

# Disk usage
journalctl --disk-usage

# Trim logs
journalctl --vacuum-time=7d        # keep only last 7 days
journalctl --vacuum-size=500M      # keep only 500MB
```

### Journal Configuration

```ini
# /etc/systemd/journald.conf
[Journal]
Storage=persistent          # persistent (survive reboot) or volatile (/run)
SystemMaxUse=500M           # max disk usage
SystemMaxFileSize=50M       # max individual file size
MaxRetentionSec=1month      # max retention time
RateLimitIntervalSec=30s    # rate limiting window
RateLimitBurst=10000        # max messages per window
Compress=yes
ForwardToSyslog=no          # forward to rsyslog
```

---

## Security Hardening Directives

Apply in `[Service]` section to sandbox processes:

| Directive | Effect |
|-----------|--------|
| `NoNewPrivileges=yes` | No privilege escalation via setuid/setgid |
| `ProtectSystem=strict` | Mount / read-only (use `ReadWritePaths=` for exceptions) |
| `ProtectHome=yes` | /home, /root, /run/user inaccessible |
| `PrivateTmp=yes` | Isolated /tmp and /var/tmp |
| `PrivateDevices=yes` | No access to physical devices |
| `PrivateNetwork=yes` | Isolated network namespace |
| `ProtectKernelTunables=yes` | /proc/sys, /sys read-only |
| `ProtectKernelModules=yes` | Cannot load kernel modules |
| `ProtectKernelLogs=yes` | No access to kernel log buffer |
| `ProtectControlGroups=yes` | /sys/fs/cgroup read-only |
| `RestrictSUIDSGID=yes` | Block creating SUID/SGID files |
| `RestrictNamespaces=yes` | Cannot create namespaces |
| `MemoryDenyWriteExecute=yes` | No W^X memory mappings |
| `SystemCallFilter=@system-service` | Allow only typical service syscalls |
| `CapabilityBoundingSet=` | Drop all capabilities (then add needed ones) |
| `ReadOnlyPaths=` | Specific read-only paths |
| `ReadWritePaths=` | Allow writes to specific paths |
| `InaccessiblePaths=` | Completely hide paths |

```bash
# Analyze security of a unit
systemd-analyze security httpd.service
# Shows exposure score (0.0 = fully locked down, 10.0 = no sandboxing)
```

---

## systemd-analyze

```bash
# Boot time analysis
systemd-analyze                        # total boot time
systemd-analyze blame                  # per-unit startup time (sorted)
systemd-analyze critical-chain         # critical path
systemd-analyze critical-chain httpd.service

# Plot boot as SVG
systemd-analyze plot > boot.svg

# Verify unit files
systemd-analyze verify myapp.service

# Show default target
systemd-analyze default

# Security audit
systemd-analyze security
systemd-analyze security httpd.service

# Show unit file search paths
systemd-analyze unit-paths

# Calendar expression test
systemd-analyze calendar weekly
systemd-analyze calendar --iterations=10 "*-*-* 02:00:00"

# Condition testing
systemd-analyze condition 'ConditionPathExists=/etc/myapp/config.yaml'
```

---

## Targets (Runlevel Equivalents)

| Target | SysV Runlevel | Purpose |
|--------|:---:|---------|
| `poweroff.target` | 0 | Halt |
| `rescue.target` | 1 | Single-user |
| `multi-user.target` | 3 | Multi-user, no GUI |
| `graphical.target` | 5 | Multi-user + GUI |
| `reboot.target` | 6 | Reboot |
| `emergency.target` | — | Emergency shell (minimal) |

---

## Resource Control (cgroups)

```ini
# In [Service] or [Slice] sections
[Service]
# CPU
CPUWeight=100              # relative weight (1-10000, default 100)
CPUQuota=150%              # hard limit (150% = 1.5 cores)
AllowedCPUs=0-3            # pin to specific CPUs

# Memory
MemoryMin=256M             # guaranteed minimum
MemoryLow=512M             # best-effort minimum (soft)
MemoryHigh=1G              # throttle above this
MemoryMax=2G               # hard OOM limit
MemorySwapMax=0            # no swap

# I/O
IOWeight=100               # relative weight (1-10000)
IOReadBandwidthMax=/dev/sda 100M
IOWriteBandwidthMax=/dev/sda 50M
IOReadIOPSMax=/dev/sda 2000
IOWriteIOPSMax=/dev/sda 1000

# Tasks
TasksMax=512               # max number of processes
```

```bash
# Check runtime resource usage
systemctl show httpd.service -p MemoryCurrent,CPUUsageNSec,TasksCurrent

# Set transient limits (no unit file change)
systemctl set-property httpd.service MemoryMax=1G CPUQuota=50%
# Creates /etc/systemd/system/httpd.service.d/50-*.conf

# Show cgroup hierarchy
systemd-cgls
systemd-cgtop                     # top-like view for cgroups
```

---

## Transient Units

```bash
# Run a one-off command as a transient service
systemd-run --unit=my-backup /usr/local/bin/backup.sh
systemd-run --unit=my-backup --on-calendar="daily" /usr/local/bin/backup.sh

# With resource limits
systemd-run --scope -p MemoryMax=512M -p CPUQuota=50% -- make -j4

# Interactive shell in a scope
systemd-run --shell -p MemoryMax=1G

# Timer
systemd-run --on-active=30min /usr/local/bin/cleanup.sh
systemd-run --on-boot=5min --timer-property=Persistent=true /usr/local/bin/startup-check.sh
```

---

## Troubleshooting

```bash
# Show failed units
systemctl --failed

# Reset failed state
systemctl reset-failed httpd.service

# Show full logs for a unit
journalctl -xeu httpd.service

# Show dependencies and ordering
systemctl list-dependencies --after httpd.service
systemctl list-dependencies --before httpd.service

# Debug a unit startup
systemctl start httpd.service --no-block
journalctl -f -u httpd.service

# Show environment
systemctl show-environment

# Boot into rescue/emergency
# Add to kernel cmdline: systemd.unit=rescue.target
# or: systemd.unit=emergency.target

# Check if systemd is running
pidof systemd && echo "systemd" || echo "not systemd"
```
