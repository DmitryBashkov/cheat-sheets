# Linux Filesystem Forensics

A practical reference for investigating Linux filesystems: inodes, timestamps, logs, process state, and file integrity.

---

## Inode Basics

An **inode** (index node) is a data structure on disk that stores metadata about a file — permissions, ownership, size, timestamps, and pointers to data blocks. It does **not** store the filename; filenames live in directory entries that map a name to an inode number.

| Concept | Detail |
|---|---|
| Inode number | Unique identifier per filesystem (not globally unique) |
| Hard link | A directory entry pointing to the same inode; inode link count increments |
| Symlink | A separate inode that stores a path string; not a hard link |
| Max hard links | Filesystem-dependent (ext4: 65000 per inode) |

```bash
# Show inode number alongside listing
ls -li /var/log/syslog

# Show inode number with stat
stat /var/log/syslog

# Find all filenames sharing an inode (hard links)
find / -inum 123456 2>/dev/null

# Count hard links to a file (field 3 in stat output)
stat --format="%h hard links — inode %i" /etc/passwd
```

---

## File Timestamps

POSIX defines three timestamps per inode. Understanding what changes each is critical for timeline analysis.

| Timestamp | Name | Updated When |
|---|---|---|
| `atime` | Access time | File data is **read** (e.g., `cat`, `open()`) |
| `mtime` | Modify time | File **data** is written/changed |
| `ctime` | Change time | Inode **metadata** changes: permissions, owner, hard links, or data write |

Key rules:
- Writing data updates **both** `mtime` and `ctime`.
- `chmod`/`chown` updates only `ctime`.
- Renaming a file updates `ctime` of the inode and `mtime` of both parent directories.
- `ctime` **cannot be set by a normal user** via `touch`; only `mtime`/`atime` can.

---

## Viewing Timestamps

```bash
# Full stat output — shows atime, mtime, ctime
stat /etc/passwd

# Example stat output:
#   Access: 2024-11-01 09:14:22.123456789 +0000
#   Modify: 2024-10-15 17:03:11.000000000 +0000
#   Change: 2024-10-15 17:03:11.000000000 +0000

# ls with inode number (-i) and long format (-l)
ls -li /etc/passwd

# Full nanosecond-precision timestamps via ls
ls --full-time /var/log/auth.log

# Show only mtime in a custom format
stat --format="%n  mtime=%y  ctime=%z  atime=%x" /etc/passwd

# Recursively list with full timestamps (sorted by mtime, newest first)
ls -lt --full-time /var/log/
```

---

## Creation Time (crtime) — Why It's Hidden

**POSIX does not define a creation timestamp.** `atime`, `mtime`, and `ctime` are the standard. ext4 *does* store a 4th field called `crtime` (birth time) in the inode, but it is not exposed by `stat(2)` on most Linux kernels/distros.

```bash
# Method 1: debugfs (requires root; filesystem must be unmounted or use -R on live fs)
# Find the inode number first:
stat --format="%i" /etc/hostname

# Then query debugfs:
debugfs -R "stat <INODE_NUMBER>" /dev/sda1
# Look for: crtime field in the output

# One-liner combining both:
debugfs -R "stat <$(stat --format='%i' /etc/hostname)>" /dev/sda1 2>/dev/null | grep crtime

# Method 2: statx syscall (kernel ≥ 4.11, glibc ≥ 2.28)
# Python snippet to call statx and read stx_btime:
python3 -c "
import ctypes, os
AT_FDCWD = -100
STATX_BTIME = 0x800

class Timespec(ctypes.Structure):
    _fields_ = [('tv_sec', ctypes.c_int64), ('tv_nsec', ctypes.c_uint32), ('_pad', ctypes.c_uint32)]

class Statx(ctypes.Structure):
    _fields_ = [('stx_mask', ctypes.c_uint32), ('stx_blksize', ctypes.c_uint32),
                ('stx_attributes', ctypes.c_uint64), ('stx_nlink', ctypes.c_uint32),
                ('stx_uid', ctypes.c_uint32), ('stx_gid', ctypes.c_uint32),
                ('stx_mode', ctypes.c_uint16), ('_pad1', ctypes.c_uint16),
                ('stx_ino', ctypes.c_uint64), ('stx_size', ctypes.c_uint64),
                ('stx_blocks', ctypes.c_uint64), ('stx_attributes_mask', ctypes.c_uint64),
                ('stx_atime', Timespec), ('stx_btime', Timespec),
                ('stx_ctime', Timespec), ('stx_mtime', Timespec)]

buf = Statx()
libc = ctypes.CDLL(None, use_errno=True)
ret = libc.statx(AT_FDCWD, b'/etc/hostname', 0, STATX_BTIME, ctypes.byref(buf))
if ret == 0 and buf.stx_mask & STATX_BTIME:
    import datetime
    print('Birth time:', datetime.datetime.fromtimestamp(buf.stx_btime.tv_sec))
"
```

> **Note:** On tmpfs, XFS < v5, or FAT filesystems, `crtime` may not be stored at all.

---

## Finding Files by Time

`find` time flags use **days** as the unit (rounded down to 24-hour blocks from now) unless using `-newer`.

```bash
# Files modified in the last 7 days
find /var -mtime -7

# Files modified more than 30 days ago
find /home -mtime +30

# Files accessed in the last 24 hours
find /tmp -atime -1

# Files whose metadata changed in the last 2 days
find /etc -ctime -2

# Files newer than a reference file (precise, not day-rounded)
find /var/log -newer /var/log/syslog.1

# Combine with type and permissions filters
find /var/www -type f -mtime -1 -name "*.php"

# Find SUID binaries modified recently (common persistence check)
find / -perm /4000 -mtime -30 -ls 2>/dev/null

# Output with timestamps for timeline building
find /home -printf "%T+ %p\n" | sort

# find with -newer for a specific timestamp: create a reference file first
touch -t 202401011200 /tmp/ref && find /etc -newer /tmp/ref
```

| Flag | Meaning |
|---|---|
| `-mtime -N` | Modified **less than** N days ago |
| `-mtime +N` | Modified **more than** N days ago |
| `-mtime N` | Modified **exactly** N days ago (rarely useful) |
| `-newer FILE` | Modified more recently than FILE's mtime |
| `-anewer FILE` | Accessed more recently than FILE's mtime |
| `-cnewer FILE` | ctime more recent than FILE's mtime |

---

## journald Basics

`journald` collects logs from the kernel, systemd units, and syslog. Logs are stored in binary format under `/var/log/journal/` (persistent) or `/run/log/journal/` (volatile, lost on reboot).

```bash
# Show all logs, newest first
journalctl -r

# Follow live output
journalctl -f

# Filter by time range (ISO 8601 or relative)
journalctl --since "2024-11-01 00:00:00" --until "2024-11-01 23:59:59"
journalctl --since "1 hour ago"
journalctl --since yesterday

# Filter by systemd unit
journalctl -u sshd
journalctl -u nginx --since "2024-10-01"

# Filter by syslog priority (0=emerg … 7=debug)
journalctl -p err          # errors and above
journalctl -p warning..err

# Filter by process or PID
journalctl _PID=1234
journalctl _COMM=sshd

# Show kernel messages only (equivalent to dmesg)
journalctl -k

# Show logs for previous boot
journalctl -b -1

# List available boots
journalctl --list-boots

# Output as JSON for parsing
journalctl -u sshd -o json | jq '.MESSAGE'

# Check journal disk usage
journalctl --disk-usage

# Verify journal integrity
journalctl --verify
```

---

## TTY and Login Records

Login activity is recorded in binary files read by standard utilities.

| File | Contains | Tool |
|---|---|---|
| `/var/run/utmp` | Currently logged-in users | `who`, `w` |
| `/var/log/wtmp` | Historical login/logout events | `last` |
| `/var/log/btmp` | Failed login attempts | `lastb` (root only) |
| `/var/log/lastlog` | Last login per user (indexed by UID) | `lastlog` |

```bash
# Currently logged-in users (reads utmp)
who
who -a          # all fields including run-level and boot time

# Who is logged in + what they're doing
w

# Login history from wtmp (newest first)
last
last -F         # full timestamps (nanosecond precision)
last -n 20      # limit to 20 entries

# Login history for a specific user
last alice

# System reboots from wtmp
last reboot
last shutdown

# Failed login attempts (requires root)
lastb
lastb -F -n 50

# Per-user last login timestamps
lastlog
lastlog -u alice

# Read wtmp directly with utmpdump for raw analysis
utmpdump /var/log/wtmp | grep "pts"

# Read btmp directly
utmpdump /var/log/btmp
```

> **Tip:** Attackers may truncate or edit `wtmp`/`btmp`. Correlate with `journalctl -u sshd` and `/var/log/auth.log` for consistency.

---

## File Integrity Checking

```bash
# Compute hashes
md5sum /bin/ls
sha256sum /bin/ls
sha512sum /etc/passwd

# Hash multiple files and save baseline
sha256sum /bin/* /usr/bin/* > /root/baseline.sha256

# Verify against baseline later
sha256sum -c /root/baseline.sha256

# Hash a directory tree (find + sha256sum)
find /etc -type f -exec sha256sum {} \; | sort > /root/etc_baseline.sha256

# Compare two directories for differences (hash-based)
diff <(find /etc -type f -exec sha256sum {} \; | sort) \
     <(cat /root/etc_baseline.sha256 | sort)

# Find files newer than a known-good reference
find /bin /usr/bin /sbin -newer /root/baseline.sha256 -ls

# Detect recently modified ELF binaries (possible trojanized tools)
find /bin /usr/bin /sbin /usr/sbin -type f -newer /var/log/dpkg.log \
  -exec file {} \; | grep ELF

# Check for setuid files not in a known list
find / -perm /4000 -type f -exec sha256sum {} \; 2>/dev/null
```

---

## /proc Filesystem for Forensics

`/proc` is a virtual filesystem exposing live kernel and process state. It is **not persistent** — everything is generated on read.

### Useful Per-Process Entries (`/proc/PID/`)

| Path | Contains |
|---|---|
| `cmdline` | Full command line (null-delimited args) |
| `exe` | Symlink to the executable binary |
| `fd/` | Directory of symlinks to open file descriptors |
| `maps` | Memory map: libraries, heap, stack, anonymous regions |
| `smaps` | Detailed per-region memory stats |
| `environ` | Environment variables at process start (null-delimited) |
| `status` | Human-readable process status (UID, GID, state, threads) |
| `net/tcp` | Open TCP sockets for this PID's namespace |
| `cwd` | Symlink to current working directory |
| `root` | Symlink to filesystem root (chroot detection) |

```bash
# Read the command line of PID 1234 (replace nulls with spaces)
tr '\0' ' ' < /proc/1234/cmdline; echo

# Resolve the actual executable (even if binary was deleted)
ls -la /proc/1234/exe
# If deleted: /proc/1234/exe -> /usr/bin/python3 (deleted)

# Copy a deleted-but-still-running binary
cp /proc/1234/exe /tmp/recovered_binary

# List all open file descriptors
ls -la /proc/1234/fd/

# Show which files are open (resolve symlinks)
ls -la /proc/1234/fd/ | awk '{print $NF}'

# Dump environment variables
tr '\0' '\n' < /proc/1234/environ

# Show memory maps (libraries loaded, suspicious anonymous regions)
cat /proc/1234/maps

# Look for anonymous executable regions (shellcode/injection indicator)
awk '$2 ~ /r-xp/ && $6 == "" {print}' /proc/1234/maps

# Iterate all running PIDs
for pid in /proc/[0-9]*/; do
  pid="${pid%/}"; pid="${pid##*/}"
  exe=$(readlink /proc/$pid/exe 2>/dev/null)
  cmd=$(tr '\0' ' ' < /proc/$pid/cmdline 2>/dev/null)
  echo "$pid | $exe | $cmd"
done

# System-wide useful /proc entries
cat /proc/version          # kernel version
cat /proc/cmdline          # kernel boot parameters
cat /proc/mounts           # currently mounted filesystems
cat /proc/net/tcp          # all TCP connections (hex addresses)
cat /proc/net/unix         # Unix domain sockets
ls /proc/net/              # full list of network tables
```

### Decoding /proc/net/tcp

```bash
# Convert hex local address to human-readable IP:port
awk 'NR>1 {split($2,a,":"); printf "%d.%d.%d.%d:%d\n",
  strtonum("0x"substr(a[1],7,2)),
  strtonum("0x"substr(a[1],5,2)),
  strtonum("0x"substr(a[1],3,2)),
  strtonum("0x"substr(a[1],1,2)),
  strtonum("0x"a[2])}' /proc/net/tcp
```

---

## Common Gotchas

| Gotcha | Detail |
|---|---|
| **`noatime` mount option** | Most modern Linux systems mount with `noatime` or `relatime` — `atime` is either never updated or only updated if `atime < mtime`. Do not rely on `atime` for timeline reconstruction without confirming mount options via `/proc/mounts` or `mount`. |
| **`ctime` ≠ creation time** | `ctime` is the inode *change* time, not *creation* time. It resets on `chmod`, `chown`, `link`, and data writes. Confusing the two leads to incorrect timelines. |
| **`stat` timestamps are local timezone** | `stat` renders times in the system's local timezone. When building cross-system timelines, convert to UTC with `TZ=UTC stat` or compare raw epoch values. |
| **Log rotation gaps** | `logrotate` renames or compresses logs on a schedule. Events between the last rotation and a system compromise may be missing from `syslog`/`auth.log`. Check `.gz` archives and journal for coverage. |
| **tmpfs is not persistent** | `/tmp`, `/run`, and `/dev/shm` are typically tmpfs — they vanish on reboot. Artifacts (sockets, temp binaries, lock files) are lost. Capture before reboot. |
| **`/proc` disappears after process exits** | Once a process terminates, its `/proc/PID/` directory is gone. Capture `fd/`, `maps`, `cmdline`, and `exe` from live suspicious processes immediately. |
| **Timestamps can be forged** | `touch -t` can set arbitrary `atime` and `mtime`. Only `ctime` is harder to fake (requires root + clock manipulation). Treat timestamps as evidence, not proof. |
| **Hard link count anomalies** | A file with link count > 1 has hard links elsewhere. Use `find -inum` to locate all names. Attackers sometimes hard-link binaries to hide them in unusual directories. |
| **ext4 journal overwrites `crtime`** | On some ext4 configurations, the inode `crtime` field may be zeroed or unreliable if the filesystem has been through heavy journal cycling. Verify with `debugfs` before trusting it. |
| **`journalctl` requires log group membership** | Non-root users need to be in the `systemd-journal` group to read all journal entries. Missing this causes silently incomplete results. |
