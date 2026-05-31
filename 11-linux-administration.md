# Linux System Administration

A practical reference for managing users, processes, services, packages, filesystems, networking, and scheduling on Linux systems.

---

## 1. User & Group Management

### Creating and modifying users

```bash
# Add a new user with home directory and default shell
useradd -m -s /bin/bash alice

# Add user with a specific UID and primary group
useradd -m -u 1500 -g developers alice

# Set or change a user's password
passwd alice

# Modify an existing user
usermod -aG sudo alice          # Append alice to sudo group (-a is required with -G)
usermod -s /bin/zsh alice       # Change login shell
usermod -l newname alice        # Rename user
usermod -L alice                # Lock account
usermod -U alice                # Unlock account

# Delete a user (add -r to remove home directory)
userdel -r alice
```

### Groups

```bash
groupadd developers             # Create a new group
groupadd -g 2000 developers     # Create with specific GID
groupdel developers             # Delete a group

# Show current user identity
id                              # uid, gid, groups
id alice                        # identity of another user
whoami                          # effective username only
groups alice                    # groups a user belongs to
```

### Switching users

```bash
su - alice          # Switch to alice with her environment (login shell)
su alice            # Switch without loading her environment
sudo -i             # Open root login shell (if sudoers allows)
sudo -u alice cmd   # Run cmd as alice
sudo -l             # List your sudo privileges
```

### /etc/passwd structure

```
alice:x:1001:1001:Alice Smith:/home/alice:/bin/bash
  │   │  │    │       │           │           └── Login shell
  │   │  │    │       │           └── Home directory
  │   │  │    │       └── GECOS / comment field
  │   │  │    └── Primary GID
  │   │  └── UID
  │   └── Password placeholder (x = stored in /etc/shadow)
  └── Username
```

### /etc/sudoers (edit with `visudo`)

```bash
# Syntax:
# user  host=(run_as)  commands

alice   ALL=(ALL:ALL) ALL              # Full sudo access
bob     ALL=(ALL) NOPASSWD: /bin/systemctl restart nginx
%wheel  ALL=(ALL:ALL) ALL             # All members of group wheel
```

---

## 2. File Permissions

### chmod — symbolic and numeric

```bash
# Symbolic
chmod u+x script.sh             # Add execute for owner
chmod g-w file.txt              # Remove write from group
chmod o=r file.txt              # Set others to read-only
chmod a+r file.txt              # Add read for all (a = ugo)
chmod ug+rw,o-rwx shared.txt

# Numeric (octal): owner | group | others
# r=4, w=2, x=1
chmod 755 script.sh             # rwxr-xr-x
chmod 644 file.txt              # rw-r--r--
chmod 600 ~/.ssh/id_rsa         # rw------- (private key)
chmod 700 ~/.ssh                # rwx------

# Recursive
chmod -R 755 /var/www/html
```

### chown and chgrp

```bash
chown alice file.txt            # Change owner
chown alice:developers file.txt # Change owner and group
chown -R alice:alice /home/alice
chgrp developers project/       # Change group only
```

### umask

```bash
umask                   # Show current umask (e.g. 0022)
umask 027               # New files: 640, new dirs: 750
umask 002               # Collaborative: files 664, dirs 775

# umask subtracts from defaults: files=666, dirs=777
# umask 022 → files: 666-022=644, dirs: 777-022=755
```

### Special permission bits

| Bit | Name | Octal | Effect |
|-----|------|-------|--------|
| setuid | SUID | 4000 | Executable runs as file owner |
| setgid | SGID | 2000 | Executable runs as file group; on dirs, new files inherit group |
| sticky | Sticky | 1000 | On dirs: only owner can delete their own files |

```bash
chmod u+s /usr/bin/myprogram    # Set SUID
chmod g+s /var/shared           # Set SGID on directory
chmod +t /tmp                   # Set sticky bit

chmod 4755 /usr/local/bin/myapp # SUID + rwxr-xr-x
chmod 2775 /srv/team            # SGID + rwxrwxr-x
chmod 1777 /tmp                 # Sticky + full permissions

ls -l /tmp      # Shows: drwxrwxrwt (t = sticky)
ls -l /usr/bin/passwd  # Shows: -rwsr-xr-x (s = SUID)
```

---

## 3. Process Management

### Viewing processes

```bash
ps aux                          # All processes, BSD style
ps aux | grep nginx             # Filter by name
ps -ef                          # Full format, POSIX style
ps -u alice                     # Processes owned by alice
ps --sort=-%cpu | head -10      # Top CPU consumers

top                             # Interactive, refreshes every 3s
htop                            # Enhanced interactive viewer (install separately)
pgrep nginx                     # Get PID(s) by name
pstree -p                       # Process tree with PIDs
```

### Signals and killing processes

```bash
kill 1234               # Send SIGTERM (15) — graceful shutdown
kill -9 1234            # Send SIGKILL — immediate termination
kill -HUP 1234          # Send SIGHUP — reload config (many daemons)
killall nginx           # Kill all processes named nginx
pkill -u alice          # Kill all processes owned by alice
pkill -f "python app"   # Match against full command line
```

| Signal | Number | Meaning |
|--------|--------|---------|
| SIGTERM | 15 | Graceful termination (default) |
| SIGKILL | 9 | Force kill, cannot be caught |
| SIGHUP | 1 | Hangup / reload config |
| SIGINT | 2 | Interrupt (Ctrl+C) |
| SIGSTOP | 19 | Pause process |
| SIGCONT | 18 | Resume paused process |

### Priority (nice)

```bash
# nice values: -20 (highest priority) to 19 (lowest)
nice -n 10 ./backup.sh          # Start with lower priority
renice -n 5 -p 1234             # Change priority of running process
renice -n -5 -u alice           # Change all of alice's processes
```

### Job control

```bash
long_command &          # Run in background
jobs                    # List background jobs
fg %1                   # Bring job 1 to foreground
bg %1                   # Resume suspended job 1 in background
Ctrl+Z                  # Suspend foreground process

# Keep running after logout
nohup ./script.sh &
nohup ./script.sh > /var/log/script.log 2>&1 &
disown %1               # Detach job from shell without nohup
```

---

## 4. systemd & Services

### Basic service control

```bash
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx          # Reload config without stopping (if supported)
systemctl status nginx          # Show status, recent log lines

systemctl enable nginx          # Auto-start at boot
systemctl disable nginx         # Remove auto-start
systemctl enable --now nginx    # Enable AND start immediately
systemctl is-active nginx       # Prints "active" or "inactive"
systemctl is-enabled nginx

systemctl list-units --type=service          # All loaded services
systemctl list-units --type=service --state=failed
systemctl daemon-reload         # Re-read unit files after editing
```

### Viewing service logs

```bash
journalctl -u nginx                     # All logs for nginx
journalctl -u nginx -f                  # Follow (tail) nginx logs
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx --since "2024-01-01" --until "2024-01-02"
journalctl -p err -u nginx              # Only errors
journalctl --boot                       # Logs since last boot
journalctl --disk-usage                 # Check journal disk usage
```

### Creating a simple .service unit file

```ini
# /etc/systemd/system/myapp.service

[Unit]
Description=My Application Server
After=network.target
Requires=network.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --port 8080
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s
StandardOutput=journal
StandardError=journal
Environment=NODE_ENV=production
EnvironmentFile=/etc/myapp/env

[Install]
WantedBy=multi-user.target
```

```bash
# After creating/editing:
systemctl daemon-reload
systemctl enable --now myapp
systemctl status myapp
```

---

## 5. Package Management (apt / dpkg)

### apt — high-level package manager

```bash
apt update                          # Refresh package index
apt upgrade                         # Upgrade all upgradeable packages
apt full-upgrade                    # Upgrade, removing conflicts if needed
apt install nginx                   # Install a package
apt install -y nginx curl vim       # Install multiple, auto-confirm
apt remove nginx                    # Remove package, keep config files
apt purge nginx                     # Remove package AND config files
apt autoremove                      # Remove orphaned dependencies
apt search "web server"             # Search package descriptions
apt show nginx                      # Show package details
apt list --installed                # List all installed packages
apt list --installed | grep nginx
apt-cache policy nginx              # Show available versions and priority
```

### dpkg — low-level package tool

```bash
dpkg -i package.deb                 # Install a .deb file
dpkg -r nginx                       # Remove package
dpkg -P nginx                       # Purge package
dpkg -l                             # List all installed packages
dpkg -l | grep nginx
dpkg -L nginx                       # List files installed by package
dpkg -S /usr/bin/nginx              # Which package owns a file
dpkg --configure -a                 # Fix interrupted installations
```

---

## 6. Filesystem & Mounts

### Inspecting disks and block devices

```bash
lsblk                           # List block devices as tree
lsblk -f                        # Include filesystem type and UUID
blkid                           # Show UUIDs and filesystem types
fdisk -l                        # List partition tables (requires root)
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,UUID
```

### Mounting and unmounting

```bash
mount /dev/sdb1 /mnt/data               # Mount by device
mount UUID="abc-123" /mnt/data          # Mount by UUID
mount -t ext4 /dev/sdb1 /mnt/data       # Specify filesystem type
mount -o ro /dev/sdb1 /mnt/data         # Mount read-only
mount -o remount,rw /mnt/data           # Remount read-write

umount /mnt/data                        # Unmount by mountpoint
umount /dev/sdb1                        # Unmount by device
umount -l /mnt/data                     # Lazy unmount (when busy)

mount | grep sdb                        # Show current mounts
findmnt                                 # Tree view of all mounts
```

### /etc/fstab syntax

```
# <device>              <mountpoint>    <type>  <options>           <dump> <pass>
UUID=abc-1234-5678     /mnt/data       ext4    defaults,noatime    0      2
UUID=def-5678-9012     /               ext4    errors=remount-ro   0      1
UUID=ghi-9012-3456     /boot/efi       vfat    umask=0077          0      1
tmpfs                  /tmp            tmpfs   defaults,size=2G    0      0
//server/share         /mnt/smb        cifs    credentials=/etc/smb.cred,uid=1000  0  0
```

| fstab pass field | Meaning |
|---|---|
| 0 | Do not fsck |
| 1 | Check first (root fs only) |
| 2 | Check after root |

```bash
mount -a            # Mount all entries in /etc/fstab (test after editing)
systemctl daemon-reload  # Required after changing fstab on systemd systems
```

### Disk usage

```bash
df -h               # Disk free, human-readable
df -h /home         # Usage for specific filesystem
df -i               # Inode usage (useful if "disk full" but space shows free)

du -sh /var/log             # Size of directory
du -sh /var/log/*           # Size of each item in directory
du -h --max-depth=1 /var    # One level deep
du -sh * | sort -h          # Sort by size
```

---

## 7. Networking Basics

### IP addresses and interfaces

```bash
ip addr                         # Show all interfaces and addresses
ip addr show eth0               # Specific interface
ip link set eth0 up             # Bring interface up
ip link set eth0 down           # Bring interface down

# Temporary address assignment (lost on reboot)
ip addr add 192.168.1.100/24 dev eth0
ip addr del 192.168.1.100/24 dev eth0
```

### Routing

```bash
ip route                        # Show routing table
ip route show default           # Show default gateway
ip route add default via 192.168.1.1
ip route add 10.0.0.0/8 via 192.168.1.254 dev eth0
ip route del 10.0.0.0/8
```

### Socket and port inspection

```bash
ss -ltnp                        # Listening TCP sockets with PIDs
ss -ltnp | grep :80             # Who's listening on port 80
ss -s                           # Socket statistics summary
ss -anp                         # All sockets with PIDs

netstat -tlnp                   # Alternative (net-tools, may not be installed)
```

### Connectivity and diagnostics

```bash
ping -c 4 8.8.8.8               # 4 ICMP packets
ping -c 4 -i 0.2 host           # Fast ping (0.2s interval)
traceroute 8.8.8.8              # Trace route to host
mtr 8.8.8.8                     # Combined ping + traceroute (interactive)

curl -I https://example.com               # Headers only
curl -o file.zip https://example.com/file.zip
curl -u user:pass https://api.example.com/v1/data
curl -X POST -H "Content-Type: application/json" \
     -d '{"key":"value"}' https://api.example.com/endpoint

wget https://example.com/file.tar.gz
wget -q -O - https://example.com/script.sh | bash   # Download and pipe
```

### Hostname and DNS

```bash
hostname                        # Show current hostname
hostnamectl set-hostname myserver  # Set hostname (persistent)
hostnamectl status

cat /etc/hosts                  # Static hostname mappings
# Add entry:
echo "10.0.0.5 db.internal" >> /etc/hosts

cat /etc/resolv.conf            # DNS resolver config
resolvectl status               # systemd-resolved status
dig example.com                 # DNS lookup
dig example.com MX              # MX records
nslookup example.com            # Simple DNS lookup
```

---

## 8. Cron & Scheduled Tasks

### crontab

```bash
crontab -e          # Edit current user's crontab
crontab -l          # List current user's crontab
crontab -r          # Remove current user's crontab
crontab -u alice -l # List alice's crontab (root only)
crontab -u alice -e # Edit alice's crontab (root only)
```

### Cron expression syntax

```
┌───────────── minute (0–59)
│ ┌─────────── hour (0–23)
│ │ ┌───────── day of month (1–31)
│ │ │ ┌─────── month (1–12 or Jan–Dec)
│ │ │ │ ┌───── day of week (0–7, 0 and 7 = Sunday)
│ │ │ │ │
* * * * *  command to execute
```

| Expression | Meaning |
|---|---|
| `0 * * * *` | Every hour at minute 0 |
| `0 2 * * *` | Daily at 02:00 |
| `0 2 * * 0` | Every Sunday at 02:00 |
| `0 2 1 * *` | First of every month at 02:00 |
| `*/15 * * * *` | Every 15 minutes |
| `0 9-17 * * 1-5` | Every hour 9am–5pm, Mon–Fri |
| `@reboot` | Run once at startup |
| `@daily` | Equivalent to `0 0 * * *` |

```bash
# Example crontab entries
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
*/5 * * * * /usr/local/bin/healthcheck.sh
0 0 1 * * /usr/bin/find /tmp -type f -mtime +30 -delete
@reboot /opt/myapp/start.sh
```

### /etc/cron.d and system cron directories

```bash
ls /etc/cron.d/         # Per-package/app drop-in cron files
ls /etc/cron.daily/     # Scripts run daily by run-parts
ls /etc/cron.weekly/
ls /etc/cron.hourly/
```

```
# /etc/cron.d/myapp — format requires username field
# minute hour dom month dow user  command
0 4 * * * root /opt/myapp/maintenance.sh >> /var/log/myapp-maint.log 2>&1
```

### systemd timers (modern alternative to cron)

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Daily Backup Timer

[Timer]
OnCalendar=daily
Persistent=true         # Run missed jobs after boot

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

```bash
systemctl enable --now backup.timer
systemctl list-timers --all        # Show all timers and next run time
```

---

## 9. Logs & Monitoring

### journalctl

```bash
journalctl                          # All logs (oldest first)
journalctl -r                       # Reverse (newest first)
journalctl -f                       # Follow new entries
journalctl -n 100                   # Last 100 lines
journalctl -u sshd -f               # Follow SSH daemon logs
journalctl --since "2024-06-01" --until "2024-06-02 12:00"
journalctl -p err                   # Priority: emerg/alert/crit/err/warning/notice/info/debug
journalctl -k                       # Kernel messages only (like dmesg)
journalctl --no-pager | grep "error"
```

### Traditional log files

```bash
tail -f /var/log/syslog             # Follow syslog
tail -f /var/log/auth.log           # Auth events (sudo, ssh, login)
tail -f /var/log/kern.log           # Kernel messages
grep "Failed password" /var/log/auth.log
zcat /var/log/syslog.2.gz | grep error   # Read compressed rotated log
```

### Kernel and boot messages

```bash
dmesg                               # Kernel ring buffer
dmesg -T                            # With human-readable timestamps
dmesg | grep -i error
dmesg | grep -i "usb\|disk\|nvme"
dmesg -w                            # Follow new kernel messages
```

### System resource monitoring

```bash
uptime                              # Load averages (1, 5, 15 min) and uptime
free -h                             # RAM and swap usage
free -h -s 2                        # Refresh every 2 seconds

vmstat 2 10                         # System stats, 2s interval, 10 samples
vmstat -s                           # Summary stats

iostat -x 2                         # Extended disk I/O stats, 2s interval
iostat -xz 2 5                      # Skip idle devices, 5 samples

sar -u 5 3                          # CPU usage, 5s interval, 3 samples (sysstat)
sar -r                              # Memory report
sar -b                              # I/O report

watch -n 2 'free -h && df -h'       # Refresh command every 2 seconds
```

---

## 10. Environment & Shell

### PATH and environment variables

```bash
echo $PATH                          # Show current PATH
export PATH="$PATH:/opt/myapp/bin"  # Add to PATH for current session

env                                 # Show all environment variables
printenv HOME                       # Print specific variable
printenv | sort | grep -i proxy

export EDITOR=vim
export HTTP_PROXY=http://proxy.example.com:8080
unset HTTP_PROXY                    # Remove variable
```

### .bashrc vs .bash_profile

| File | When loaded | Typical use |
|---|---|---|
| `~/.bash_profile` | Login shells (SSH, console login) | PATH, environment exports |
| `~/.bashrc` | Interactive non-login shells (new terminal window) | Aliases, functions, prompt |
| `~/.profile` | Login shell if .bash_profile absent; read by sh/dash too | Portable env vars |
| `/etc/environment` | System-wide, all users, no shell syntax | Simple KEY=VALUE only |
| `/etc/profile` | System-wide login shell | System-wide PATH, env |
| `/etc/profile.d/*.sh` | Sourced by /etc/profile | Per-package env setup |

```bash
# Apply changes to current session without logging out
source ~/.bashrc
. ~/.bashrc         # Equivalent shorthand
```

### Aliases

```bash
# Define in ~/.bashrc
alias ll='ls -lah'
alias gs='git status'
alias update='sudo apt update && sudo apt upgrade -y'
alias grep='grep --color=auto'

alias                               # List all current aliases
type ll                             # Show what 'll' resolves to
unalias ll                          # Remove alias for session
```

### Locating commands

```bash
which python3           # Path of the first match in PATH
which -a python3        # All matches in PATH
whereis python3         # Binary, source, and man page locations
type ls                 # Built-in, alias, or file?
command -v python3      # POSIX-compatible; returns path or empty
```

---

## 11. Common Gotchas

### `sudo` vs `su`

- `sudo command` runs a single command as root (or another user), requiring your own password.
- `su - root` opens a root shell requiring the root password (disabled by default on Ubuntu).
- `sudo -i` or `sudo -s` opens a root shell via sudo — prefer this over enabling root's password.
- Using `su` without `-` does not load the target user's environment; `su -` gives a proper login shell.

### `rm -rf` has no trash

```bash
# There is no undo. Double-check before running:
echo rm -rf /path/to/dir    # Dry-run: just prints the command
ls /path/to/dir             # Verify the target first

# Safer alternative for interactive use:
apt install trash-cli
trash-put file              # Moves to ~/.local/share/Trash
trash-list
trash-restore
```

### Wrong umask for shared directories

```bash
# Default umask 022 creates files as 644, dirs as 755 — group cannot write.
# For shared project directories, set umask 002 (files: 664, dirs: 775).

# Set in /etc/profile.d/shared.sh or in the user's .bashrc:
umask 002

# Also set SGID on the shared directory so new files inherit the group:
chmod g+s /srv/team
chown :developers /srv/team
```

### `service` vs `systemctl`

- On modern systemd-based systems, `service nginx start` is a compatibility wrapper — it calls `systemctl` internally.
- Use `systemctl` directly for full control: status with logs, dependency management, enabling on boot.
- `service --status-all` shows SysV init scripts; some services may only appear there, not in `systemctl list-units`.

### Forgetting to reload after editing /etc/fstab

```bash
# Editing /etc/fstab does NOT automatically mount or unmount anything.
# After editing, test without rebooting:
mount -a           # Attempts to mount all entries in fstab
findmnt --verify   # Verify fstab for errors

# On systemd, also run:
systemctl daemon-reload
```

### Editing /etc/sudoers directly (never do this)

```bash
# Always use visudo — it validates syntax before saving.
# A syntax error in /etc/sudoers can lock out ALL sudo access.
visudo                          # Correct
visudo -f /etc/sudoers.d/myapp  # Edit a drop-in file safely
# WRONG: nano /etc/sudoers
```

### Killing with -9 as the first choice

- `SIGKILL (-9)` bypasses the process's cleanup handlers — open files may not be flushed, locks not released, temp files not cleaned.
- Always try `kill` (SIGTERM) first and wait a few seconds before escalating to `kill -9`.

### iptables rules lost on reboot

```bash
# Raw iptables rules are not persistent by default.
apt install iptables-persistent
iptables-save > /etc/iptables/rules.v4
# Or use ufw / firewalld which handle persistence automatically.
ufw enable
ufw allow 22/tcp
ufw status verbose
```

### Confusing `>>` and `>` in cron

```bash
# Using > overwrites the log file on every run:
0 3 * * * /usr/local/bin/backup.sh > /var/log/backup.log 2>&1

# Use >> to append:
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1

# And rotate with logrotate to prevent the file growing unbounded.
```
