# Package Management

Comprehensive reference for Linux package managers — dnf, apt, zypper, pacman, and low-level tools.

---

## Package Manager Comparison

| Operation | dnf (Fedora/RHEL) | apt (Debian/Ubuntu) | zypper (openSUSE) | pacman (Arch) |
|-----------|-------------------|---------------------|-------------------|---------------|
| Install | `dnf install pkg` | `apt install pkg` | `zypper install pkg` | `pacman -S pkg` |
| Remove | `dnf remove pkg` | `apt remove pkg` | `zypper remove pkg` | `pacman -R pkg` |
| Remove + deps | `dnf autoremove pkg` | `apt autoremove` | `zypper rm --clean-deps pkg` | `pacman -Rs pkg` |
| Update index | `dnf check-update` | `apt update` | `zypper refresh` | `pacman -Sy` |
| Upgrade all | `dnf upgrade` | `apt upgrade` | `zypper update` | `pacman -Syu` |
| Search | `dnf search term` | `apt search term` | `zypper search term` | `pacman -Ss term` |
| Info | `dnf info pkg` | `apt show pkg` | `zypper info pkg` | `pacman -Si pkg` |
| List installed | `dnf list installed` | `apt list --installed` | `zypper se -i` | `pacman -Q` |
| File owner | `dnf provides /path` | `dpkg -S /path` | `zypper se --provides /path` | `pacman -Qo /path` |
| List files | `rpm -ql pkg` | `dpkg -L pkg` | `rpm -ql pkg` | `pacman -Ql pkg` |
| Clean cache | `dnf clean all` | `apt clean` | `zypper clean` | `pacman -Sc` |

---

## dnf (Fedora / RHEL / CentOS)

```bash
# Install
dnf install httpd
dnf install httpd php php-mysqlnd         # multiple
dnf install /path/to/package.rpm          # local RPM
dnf install https://example.com/pkg.rpm   # remote RPM
dnf install @"Development Tools"          # group
dnf install --enablerepo=epel pkg         # from disabled repo

# Remove
dnf remove httpd
dnf autoremove                             # remove unused dependencies

# Update
dnf check-update                           # check for updates
dnf upgrade                                # upgrade all
dnf upgrade httpd                          # upgrade specific
dnf upgrade --security                     # security updates only
dnf distro-sync                            # sync to repo versions

# Search
dnf search httpd
dnf search all "web server"                # search in description too
dnf provides "*/httpd.conf"                # which package owns a file
dnf provides /usr/bin/dig

# Info
dnf info httpd
dnf list installed
dnf list available
dnf list updates
dnf repoquery --requires httpd             # dependencies
dnf repoquery --whatrequires httpd         # reverse dependencies
dnf repoquery -l httpd                     # list files in package

# History
dnf history
dnf history info 15
dnf history undo 15                        # undo transaction
dnf history rollback 10                    # rollback to transaction

# Groups
dnf group list
dnf group install "Development Tools"
dnf group remove "Development Tools"
dnf group info "Development Tools"

# Modules (RHEL 8+)
dnf module list
dnf module list nodejs
dnf module enable nodejs:18
dnf module install nodejs:18/development
dnf module reset nodejs

# Cache
dnf clean all
dnf clean packages
dnf clean metadata
dnf makecache
```

### Repository Management

```bash
# List repos
dnf repolist
dnf repolist all                           # including disabled
dnf repoinfo

# Add repo
dnf config-manager --add-repo https://example.com/repo.repo
dnf config-manager --set-enabled repo-name
dnf config-manager --set-disabled repo-name

# EPEL (Extra Packages for Enterprise Linux)
dnf install epel-release

# RPM Fusion (Fedora)
dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
```

```ini
# /etc/yum.repos.d/example.repo
[example]
name=Example Repository
baseurl=https://example.com/repo/$releasever/$basearch/
# or: mirrorlist=https://example.com/mirrorlist?release=$releasever&arch=$basearch
enabled=1
gpgcheck=1
gpgkey=https://example.com/RPM-GPG-KEY-example
sslverify=1
```

---

## apt (Debian / Ubuntu)

```bash
# Always update index first
apt update

# Install
apt install nginx
apt install nginx php-fpm                  # multiple
apt install ./package.deb                  # local deb
apt install -t bookworm-backports pkg      # from specific release
apt install nginx=1.24.0-1                 # specific version
apt install --no-install-recommends pkg    # minimal install

# Remove
apt remove nginx                           # remove package
apt purge nginx                            # remove + config files
apt autoremove                             # remove unused deps
apt autopurge                              # autoremove + purge

# Update
apt update                                 # refresh index
apt upgrade                                # upgrade (safe, no removals)
apt full-upgrade                           # upgrade (may remove packages)
apt dist-upgrade                           # distribution upgrade

# Search
apt search nginx
apt show nginx
apt list --installed
apt list --upgradable

# Cache
apt clean                                  # remove all cached packages
apt autoclean                              # remove obsolete cached packages

# Fix broken
apt --fix-broken install
apt --fix-missing install

# Hold version (prevent upgrade)
apt-mark hold nginx
apt-mark unhold nginx
apt-mark showhold
```

### dpkg (Low-Level)

```bash
# Install local package
dpkg -i package.deb
dpkg -i --force-depends package.deb        # ignore deps (then apt --fix-broken install)

# Remove
dpkg -r package                            # remove
dpkg -P package                            # purge

# Query
dpkg -l                                    # list all installed
dpkg -l 'nginx*'                           # pattern match
dpkg -L nginx                              # list files in package
dpkg -S /usr/bin/curl                      # which package owns file
dpkg -s nginx                              # package status/info
dpkg --contents package.deb                # list files in deb

# Reconfigure
dpkg-reconfigure package
dpkg-reconfigure tzdata                    # example: reconfigure timezone
```

### Repository Management

```bash
# /etc/apt/sources.list (or files in /etc/apt/sources.list.d/)

# Modern deb822 format (Debian 12+, Ubuntu 24.04+)
# /etc/apt/sources.list.d/debian.sources
Types: deb deb-src
URIs: https://deb.debian.org/debian
Suites: bookworm bookworm-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

# Classic one-line format
deb https://deb.debian.org/debian bookworm main contrib non-free
deb-src https://deb.debian.org/debian bookworm main contrib non-free

# Add third-party repo
curl -fsSL https://example.com/gpg.key | gpg --dearmor -o /usr/share/keyrings/example.gpg
echo "deb [signed-by=/usr/share/keyrings/example.gpg] https://example.com/repo stable main" \
  > /etc/apt/sources.list.d/example.list
apt update

# Pin preferences (/etc/apt/preferences.d/)
Package: *
Pin: release a=bookworm-backports
Pin-Priority: 100
```

---

## zypper (openSUSE / SLES)

```bash
# Install
zypper install nginx
zypper install -t pattern devel_basis      # install pattern

# Remove
zypper remove nginx
zypper remove --clean-deps nginx           # remove unused deps

# Update
zypper refresh                             # refresh repos
zypper update                              # update packages
zypper dist-upgrade                        # distribution upgrade
zypper patch                               # apply patches

# Search
zypper search nginx
zypper search -d "web server"              # search in descriptions
zypper info nginx
zypper what-provides /usr/bin/curl

# Repos
zypper repos
zypper addrepo URL alias
zypper removerepo alias
zypper modifyrepo --enable alias

# Locks (prevent upgrade)
zypper addlock nginx
zypper removelock nginx
zypper locks
```

---

## pacman (Arch Linux)

```bash
# Sync + install
pacman -S nginx                            # install
pacman -S --needed nginx                   # skip if up-to-date
pacman -Syu                                # full system upgrade (always do -Syu, never -Sy alone)

# Remove
pacman -R nginx                            # remove
pacman -Rs nginx                           # remove + unused deps
pacman -Rns nginx                          # remove + deps + config

# Search
pacman -Ss nginx                           # search remote
pacman -Qs nginx                           # search installed
pacman -Si nginx                           # info (remote)
pacman -Qi nginx                           # info (installed)
pacman -Ql nginx                           # list files
pacman -Qo /usr/bin/curl                   # file owner

# Query
pacman -Q                                  # list installed
pacman -Qe                                 # explicitly installed
pacman -Qd                                 # installed as dependency
pacman -Qdt                                # orphans (unused deps)
pacman -Qm                                 # foreign (AUR)

# Cache
pacman -Sc                                 # remove old cached packages
pacman -Scc                                # remove all cached packages

# Database
pacman -Fy                                 # sync file database
pacman -F /usr/bin/curl                    # search file in all packages
```

---

## rpm (Low-Level for RPM-Based)

```bash
# Query
rpm -qa                                    # all installed packages
rpm -qi httpd                              # info
rpm -ql httpd                              # list files
rpm -qf /usr/sbin/httpd                    # which package owns file
rpm -qR httpd                              # dependencies
rpm -q --changelog httpd                   # changelog
rpm -qp package.rpm -l                     # list files in RPM (not installed)

# Install/upgrade (prefer dnf)
rpm -ivh package.rpm                       # install
rpm -Uvh package.rpm                       # upgrade (or install)
rpm -Fvh package.rpm                       # freshen (upgrade only)

# Remove
rpm -e httpd

# Verify
rpm -V httpd                               # verify installed package
rpm -Va                                    # verify all
rpm --import https://example.com/GPG-KEY   # import GPG key
rpm -K package.rpm                         # verify GPG signature

# Rebuild database
rpm --rebuilddb
```

---

## Building Packages

### RPM (rpmbuild)

```bash
# Install build tools
dnf install rpm-build rpmdevtools

# Setup tree
rpmdev-setuptree
# Creates ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}

# Build from spec
rpmbuild -ba ~/rpmbuild/SPECS/mypackage.spec

# Build from SRPM
rpmbuild --rebuild mypackage-1.0-1.src.rpm
```

### Debian (dpkg-buildpackage)

```bash
# Install build tools
apt install build-essential devscripts debhelper

# Build from source
cd package-source/
dpkg-buildpackage -us -uc         # unsigned
debuild                            # with lintian checks
```

---

## Flatpak / Snap

```bash
# Flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub org.mozilla.firefox
flatpak run org.mozilla.firefox
flatpak update
flatpak list
flatpak uninstall org.mozilla.firefox

# Snap
snap install firefox
snap list
snap refresh                       # update all
snap remove firefox
snap info firefox
```
