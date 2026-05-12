# Users, Groups, and Permissions

Comprehensive reference for Linux user management, file permissions, PAM, sudo, ACLs, and capabilities.

---

## Users and Groups

### User Management

```bash
# Add user
useradd username                           # create user (no home by default on some distros)
useradd -m -s /bin/bash -c "Full Name" username   # with home dir, shell, comment
useradd -m -G wheel,docker username        # with supplementary groups
useradd -r -s /sbin/nologin serviceuser    # system/service account

# Modify user
usermod -aG wheel username                 # add to group (KEEP -a or existing groups removed!)
usermod -s /bin/zsh username               # change shell
usermod -l newname oldname                 # rename
usermod -d /new/home -m username           # change home and move files
usermod -L username                        # lock account
usermod -U username                        # unlock account
usermod -e 2025-12-31 username             # set expiry date

# Delete user
userdel username                           # remove user
userdel -r username                        # remove user + home + mail spool

# Set/change password
passwd username
passwd -l username                         # lock
passwd -u username                         # unlock
passwd -e username                         # force change on next login
passwd -d username                         # remove password (passwordless)
chage -l username                          # password aging info
chage -M 90 username                       # max days between changes
chage -E 2025-12-31 username              # account expiry

# User info
id username                                # UID, GID, groups
id -u username                             # UID only
id -gn username                            # primary group name
whoami                                     # current user
w                                          # who is logged in + activity
who                                        # who is logged in
last                                       # login history
lastb                                      # failed logins
lastlog                                    # most recent login per user
finger username                            # user info (if installed)
```

### Key Files

| File | Purpose |
|------|---------|
| `/etc/passwd` | User database (name:x:uid:gid:comment:home:shell) |
| `/etc/shadow` | Encrypted passwords and aging |
| `/etc/group` | Group database (name:x:gid:members) |
| `/etc/gshadow` | Group passwords |
| `/etc/login.defs` | Login defaults (UID ranges, password policy) |
| `/etc/skel/` | Template files for new home dirs |
| `/etc/default/useradd` | useradd defaults |

```bash
# /etc/passwd format
# username:x:UID:GID:comment:home:shell
root:x:0:0:root:/root:/bin/bash
nobody:x:65534:65534:Kernel Overflow User:/:/sbin/nologin

# /etc/shadow format
# username:hash:lastchange:min:max:warn:inactive:expire:reserved
root:$6$salt$hash...:19500:0:99999:7:::

# Password hash prefixes
# $1$  = MD5 (legacy)
# $5$  = SHA-256
# $6$  = SHA-512 (most common)
# $y$  = yescrypt (newest, Fedora 40+)
# !!   = locked/no password
# *    = no login
```

### Group Management

```bash
# Add group
groupadd developers
groupadd -g 5000 developers               # specific GID

# Modify group
groupmod -n newname oldname                # rename
groupmod -g 5001 developers               # change GID

# Delete group
groupdel developers

# Group membership
groups username                            # show groups
gpasswd -a username developers            # add user to group
gpasswd -d username developers            # remove from group
gpasswd -A username developers            # set group admin
newgrp developers                          # switch primary group (current session)
```

---

## File Permissions

### Permission Bits

```
-rwxr-xr-x  1  owner  group  size  date  filename
│└──┘└──┘└──┘
│  │    │   │
│  │    │   └── Others: r-x (read + execute)
│  │    └────── Group:  r-x (read + execute)
│  └─────────── Owner:  rwx (read + write + execute)
└────────────── Type:   - (regular file)
                        d (directory)
                        l (symbolic link)
                        b (block device)
                        c (character device)
                        p (named pipe)
                        s (socket)
```

| Permission | File | Directory |
|------------|------|-----------|
| r (4) | Read contents | List contents |
| w (2) | Modify contents | Create/delete entries |
| x (1) | Execute | Enter (cd into) |

### chmod

```bash
# Symbolic mode
chmod u+x file                # owner: add execute
chmod g-w file                # group: remove write
chmod o=r file                # others: set to read only
chmod a+r file                # all: add read
chmod u+rwx,g+rx,o+r file    # combined
chmod u=rwx,g=rx,o=r file    # set exactly

# Numeric (octal) mode
chmod 755 file                # rwxr-xr-x
chmod 644 file                # rw-r--r--
chmod 600 file                # rw-------
chmod 700 dir                 # rwx------
chmod 750 dir                 # rwxr-x---

# Recursive
chmod -R 755 /path/to/dir
chmod -R u+rwX,g+rX,o+rX dir  # X = execute only if directory or already executable

# Common patterns
chmod 755 script.sh           # executable script
chmod 600 ~/.ssh/id_rsa       # private key
chmod 644 ~/.ssh/id_rsa.pub   # public key
chmod 700 ~/.ssh              # SSH directory
chmod 600 /etc/shadow         # shadow file
```

### chown / chgrp

```bash
chown user file               # change owner
chown user:group file          # change owner and group
chown :group file              # change group only
chgrp group file               # change group

chown -R user:group /path      # recursive
```

### Special Permissions

| Bit | Octal | On File | On Directory |
|-----|:-----:|---------|--------------|
| SUID | 4000 | Execute as file owner | (no effect) |
| SGID | 2000 | Execute as file group | New files inherit directory group |
| Sticky | 1000 | (no effect) | Only owner can delete their files |

```bash
# SUID
chmod u+s /usr/bin/passwd      # or chmod 4755
ls -la /usr/bin/passwd
# -rwsr-xr-x ... passwd

# SGID on directory
chmod g+s /shared/team/        # or chmod 2775
# New files created here inherit the directory's group

# Sticky bit
chmod +t /tmp                  # or chmod 1777
ls -ld /tmp
# drwxrwxrwt ... /tmp
# Users can only delete their own files

# Find SUID/SGID files
find / -perm /4000 -type f 2>/dev/null    # SUID files
find / -perm /2000 -type f 2>/dev/null    # SGID files
find / -perm /6000 -type f 2>/dev/null    # either
```

### umask

```bash
# umask subtracts from default (file: 666, dir: 777)
umask                          # show current (e.g., 0022)
umask 0022                     # files: 644, dirs: 755 (typical)
umask 0077                     # files: 600, dirs: 700 (restrictive)
umask 0002                     # files: 664, dirs: 775 (group-friendly)

# Set in ~/.bashrc or /etc/profile
# umask 0022
```

---

## ACLs (Access Control Lists)

POSIX ACLs extend basic permissions with per-user/group rules.

```bash
# Check filesystem support
mount | grep acl              # or check if acl option set
tune2fs -l /dev/sda1 | grep "Default mount options"

# View ACLs
getfacl file
getfacl -R dir                # recursive

# Set ACL
setfacl -m u:username:rwx file            # user
setfacl -m g:developers:rx file           # group
setfacl -m o::r file                      # others

# Default ACL (inherited by new files in directory)
setfacl -d -m u:username:rwx dir
setfacl -d -m g:developers:rx dir

# Remove ACL
setfacl -x u:username file               # remove specific entry
setfacl -b file                           # remove all ACLs
setfacl -k dir                            # remove default ACLs

# Copy ACLs
getfacl source | setfacl --set-file=- dest

# ACL mask (limits effective permissions of named users/groups)
setfacl -m m::rx file                     # mask to read+execute

# + sign indicates ACL
ls -la
# -rw-rwxr--+ 1 user group  file.txt
#           ^ ACL present
```

---

## sudo

### Configuration

```bash
# Edit sudoers (always use visudo!)
visudo                                    # edit /etc/sudoers
visudo -f /etc/sudoers.d/developers       # edit drop-in file

# /etc/sudoers syntax:
# user/group   host=(runas_user:runas_group)   commands

# Examples:
root            ALL=(ALL:ALL) ALL                    # root can do anything
%wheel          ALL=(ALL:ALL) ALL                    # wheel group = full sudo
%sudo           ALL=(ALL:ALL) ALL                    # Ubuntu: sudo group
username        ALL=(ALL) NOPASSWD: ALL              # no password required
deploy          ALL=(root) /usr/bin/systemctl restart httpd, /usr/bin/systemctl status httpd
%developers     ALL=(ALL) /usr/bin/docker, /usr/bin/docker-compose
username        ALL=(ALL) NOPASSWD: /usr/bin/mount, /usr/bin/umount

# Command aliases
Cmnd_Alias SERVICES = /usr/bin/systemctl start *, /usr/bin/systemctl stop *, /usr/bin/systemctl restart *
%operators      ALL=(root) SERVICES

# Defaults
Defaults        timestamp_timeout=15       # sudo timeout (minutes)
Defaults        passwd_tries=3             # password attempts
Defaults        logfile=/var/log/sudo.log  # log sudo usage
Defaults        lecture=always             # show warning
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"
Defaults:deploy !requiretty                # allow sudo without tty
```

### sudo Usage

```bash
sudo command                   # run as root
sudo -u username command       # run as specific user
sudo -i                        # root login shell
sudo -s                        # root shell (keep env)
sudo -l                        # list allowed commands
sudo -v                        # extend timeout
sudo -k                        # invalidate cached credentials
sudo su -                      # switch to root (legacy)

# Environment
sudo -E command                # preserve user environment
sudo env VAR=value command     # set environment variable
```

---

## PAM (Pluggable Authentication Modules)

### Configuration

```
/etc/pam.d/              PAM configuration directory
├── system-auth          System-wide authentication
├── password-auth        Password-based auth
├── sshd                 SSH authentication
├── login                Console login
├── su                   su command
├── sudo                 sudo command
└── common-auth          (Debian-style shared config)
```

### PAM Stack Format

```
type    control    module              [options]
```

| Type | Purpose |
|------|---------|
| `auth` | Verify identity (password, key, biometric) |
| `account` | Authorization checks (expiry, access time, host) |
| `password` | Password changes (complexity, history) |
| `session` | Session setup/teardown (limits, env, logging) |

| Control | Behavior |
|---------|----------|
| `required` | Must succeed, but continue checking |
| `requisite` | Must succeed, fail immediately if not |
| `sufficient` | If succeeds, stop (no more modules) |
| `optional` | Result ignored unless only module |
| `include` | Include another config file |

### Example PAM Config

```
# /etc/pam.d/sshd
auth       required     pam_sepermit.so
auth       substack     password-auth
auth       include      postlogin
account    required     pam_nologin.so
account    include      password-auth
password   include      password-auth
session    required     pam_selinux.so close
session    required     pam_loginuid.so
session    optional     pam_keyinit.so force revoke
session    include      password-auth
session    include      postlogin
```

### Common PAM Modules

| Module | Purpose |
|--------|---------|
| `pam_unix.so` | Traditional password authentication |
| `pam_pwquality.so` | Password complexity checks |
| `pam_faillock.so` | Account lockout after failed attempts |
| `pam_limits.so` | Set resource limits (from limits.conf) |
| `pam_nologin.so` | Block non-root login when /etc/nologin exists |
| `pam_securetty.so` | Restrict root login to listed terminals |
| `pam_tally2.so` | Login counter (deprecated, use faillock) |
| `pam_google_authenticator.so` | TOTP 2FA |
| `pam_sss.so` | SSSD (LDAP/AD/IPA) authentication |
| `pam_ldap.so` | Direct LDAP authentication |

### Account Lockout

```bash
# Using pam_faillock (modern)
# /etc/security/faillock.conf
deny = 5                   # lock after 5 failures
unlock_time = 600          # unlock after 10 minutes
fail_interval = 900        # count failures within 15 minutes

# View failed attempts
faillock --user username

# Unlock user
faillock --user username --reset
```

### Password Complexity

```bash
# /etc/security/pwquality.conf
minlen = 12                # minimum length
dcredit = -1               # require at least 1 digit
ucredit = -1               # require at least 1 uppercase
lcredit = -1               # require at least 1 lowercase
ocredit = -1               # require at least 1 special char
minclass = 3               # minimum character classes
maxrepeat = 3              # max consecutive same chars
dictcheck = 1              # dictionary check
```

---

## Security Hardening

```bash
# Restrict root login
# /etc/securetty — list allowed terminals for root (remove all to block)
# /etc/ssh/sshd_config: PermitRootLogin no

# Login banners
# /etc/issue          — pre-login banner (local)
# /etc/issue.net      — pre-login banner (SSH)
# /etc/motd           — post-login message

# Password aging policy
# /etc/login.defs
PASS_MAX_DAYS   90
PASS_MIN_DAYS   7
PASS_WARN_AGE   14
LOGIN_RETRIES   3

# Find accounts with no password
awk -F: '($2 == "" || $2 == "!") {print $1}' /etc/shadow

# Find UID 0 accounts (should only be root)
awk -F: '$3 == 0 {print $1}' /etc/passwd

# Find world-writable files
find / -xdev -type f -perm -0002 -ls 2>/dev/null

# Find files with no owner
find / -xdev -nouser -o -nogroup 2>/dev/null
```
