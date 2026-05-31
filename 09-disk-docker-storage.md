# Disk & Docker Storage Management on Linux

A practical reference for inspecting disk usage, finding space hogs, and reclaiming storage from Docker on Linux systems.

---

## 1. Checking Disk Usage

### Filesystem usage (human-readable)

```bash
df -h                    # all mounted filesystems, sizes in K/M/G
df -h /                  # just the root filesystem
df -h /var/lib/docker    # filesystem hosting Docker data
```

### Inode usage

```bash
df -i                    # show inode counts instead of byte counts
df -i /                  # inodes on root — can fill up even when bytes are free
```

> Inodes exhaustion causes "No space left on device" errors even with free disk space.

### Block device layout

```bash
lsblk                    # tree view of all block devices and partitions
lsblk -f                 # include filesystem type and UUID
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
```

### Mounted filesystems

```bash
findmnt                  # tree view of all mount points
findmnt -t ext4,xfs      # filter by filesystem type
findmnt /var/lib/docker  # show what backs Docker's data directory
```

---

## 2. Directory Sizes

```bash
du -sh *                 # size of each item in the current directory
du -sh /var/lib/docker   # total size of Docker's data root
du --max-depth=1 /       # top-level directory sizes from root
du --max-depth=1 /var/lib/docker   # breakdown of Docker's subdirectories
du -sh /var/log/*        # size of each log file/folder
```

| Flag | Meaning |
|------|---------|
| `-s` | Summarize (one total per argument) |
| `-h` | Human-readable sizes (K, M, G) |
| `--max-depth=N` | Recurse at most N levels deep |
| `-x` | Stay on one filesystem (skip bind mounts) |

### Sorted summary of current directory

```bash
du -sh * | sort -h       # sort ascending by human-readable size
du -sh * | sort -rh      # sort descending (largest first)
```

---

## 3. Finding Large Files

### Find files over a size threshold

```bash
find / -type f -size +100M 2>/dev/null          # files > 100 MB
find / -type f -size +1G 2>/dev/null            # files > 1 GB
find /var -type f -size +50M 2>/dev/null        # limit search to /var
```

### Find and sort by size

```bash
find / -type f -size +100M -exec du -sh {} + 2>/dev/null | sort -rh
```

### du + sort pipeline (fastest for directories)

```bash
du --max-depth=1 / 2>/dev/null | sort -rn | head -20    # top 20 by raw bytes
du --max-depth=1 / 2>/dev/null | sort -rh | head -20    # top 20 human-readable
```

### Find recently modified large files

```bash
find / -type f -size +100M -mtime -7 2>/dev/null    # modified in last 7 days
```

---

## 4. Docker Disk Usage Overview

```bash
docker system df         # summary: images, containers, volumes, build cache
docker system df -v      # verbose: per-object breakdown with names and sizes
```

### Example `docker system df` output columns

| Column | Meaning |
|--------|---------|
| TYPE | Resource type (Images, Containers, etc.) |
| TOTAL | Total objects of that type |
| ACTIVE | Objects currently in use |
| SIZE | Total disk space used |
| RECLAIMABLE | Space that can be freed by pruning |

---

## 5. Docker Images

```bash
docker images                    # list all local images (same as docker image ls)
docker image ls                  # list images with REPOSITORY, TAG, ID, SIZE
docker image ls -a               # include intermediate (dangling) layers
docker image ls --digests        # show content-addressable digests
docker image inspect <id>        # full JSON metadata for an image
```

### Pruning images

```bash
docker image prune               # remove dangling images (untagged, unreferenced)
docker image prune -a            # remove ALL unused images (not just dangling)
docker image prune -a --filter "until=72h"   # unused images older than 72 hours
docker image prune -f            # skip confirmation prompt
```

> **Dangling** = untagged images left behind after a rebuild. `-a` removes any image not referenced by a running or stopped container.

---

## 6. Docker Containers

```bash
docker ps                        # running containers
docker ps -a                     # all containers (including stopped)
docker ps -a --size              # add SIZE column: virtual size + writable layer
docker ps -a -s --format "table {{.Names}}\t{{.Size}}\t{{.Status}}"
```

### Pruning containers

```bash
docker container prune           # remove all stopped containers
docker container prune -f        # skip confirmation
docker container prune --filter "until=24h"   # stopped containers older than 24 h
```

> Stopped containers still consume space via their writable layer (shown in `--size`).

---

## 7. Docker Volumes

```bash
docker volume ls                            # list all volumes
docker volume ls -f dangling=true           # volumes not attached to any container
docker volume inspect <volume_name>         # mountpoint, driver, labels
docker volume inspect <vol> | grep Mountpoint   # find where data lives on host
```

### Pruning volumes

```bash
docker volume prune              # remove all volumes NOT used by any container
docker volume prune -f           # skip confirmation
docker volume prune --filter "label!=keep"  # exclude labeled volumes
```

> `docker system prune` does **not** remove volumes by default. You must use `--volumes` or `docker volume prune` explicitly.

---

## 8. Docker Build Cache

```bash
docker builder prune             # remove dangling build cache layers
docker builder prune -a          # remove ALL build cache (not just dangling)
docker builder prune -a -f       # skip confirmation
docker builder prune --filter "until=48h"   # cache older than 48 hours
```

Build cache accumulates quickly with frequent `docker build` runs. It is often the largest reclaimable category shown in `docker system df`.

---

## 9. Full Cleanup

### Progressive cleanup (safest to most aggressive)

```bash
# Step 1: stopped containers + dangling images + dangling build cache
docker system prune -f

# Step 2: same as above + unused images (not just dangling)
docker system prune -af

# Step 3: same as step 2 + unused volumes (DESTRUCTIVE — data loss possible)
docker system prune -af --volumes
```

### What `docker system prune` removes by default

| Resource | Removed? |
|----------|----------|
| Stopped containers | Yes |
| Dangling images | Yes |
| Unused networks | Yes |
| Dangling build cache | Yes |
| Unused volumes | **No** (requires `--volumes`) |
| Images in use | **No** |

---

## 10. /var/lib/docker Layout

Default Docker data root. Requires root or `sudo` to browse.

```bash
ls -lh /var/lib/docker/
du --max-depth=1 /var/lib/docker/ | sort -rh
```

| Directory | Contents |
|-----------|----------|
| `overlay2/` | Overlay filesystem layers for all images and container writable layers — usually the **largest** directory |
| `images/` | Image metadata and content-addressable layer references |
| `containers/` | Per-container config, logs (`*-json.log`), and writable layer metadata |
| `volumes/` | Named volume data managed by Docker |
| `network/` | Network configurations |
| `buildkit/` | BuildKit build cache |
| `tmp/` | Temporary files during image pulls/builds |

### Checking container log sizes (frequent space hog)

```bash
# Find all Docker container log files and their sizes
find /var/lib/docker/containers/ -name "*-json.log" -exec du -sh {} + | sort -rh
```

Limit log size in `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

---

## Common Gotchas

1. **`overlay2/` dominates Docker disk usage.**
   It stores every image layer and every container's writable layer. Even after `docker rmi`, layers shared with other images are not deleted. Only `docker image prune -a` or `docker system prune -af` fully reclaims this space.

2. **`docker system prune` does NOT remove volumes.**
   Named volumes persist across `docker system prune` runs unless you explicitly pass `--volumes` or run `docker volume prune`. Data loss is irreversible — always verify with `docker volume ls` before pruning.

3. **`docker image prune -a` removes more than you might expect.**
   Without `-a`, only untagged dangling images are removed. With `-a`, any image not referenced by at least one container (running or stopped) is deleted — including base images you may want to keep for fast rebuilds.

4. **Inodes can exhaust before bytes do.**
   Overlay2 layers create many small files. On filesystems with low inode counts (common on older ext4 partitions), `df -i` may show 100% inode usage while `df -h` shows ample free space.

5. **`du` on `/var/lib/docker` may undercount.**
   Overlay2 uses hard links for shared layers. `du` counts each hard link separately and can report more space than the filesystem actually uses. The true usage is what `df` reports for the filesystem.

6. **Container logs grow unbounded by default.**
   The `json-file` log driver has no size limit unless configured. Long-running containers can silently fill a disk. Set `max-size` and `max-file` in `daemon.json` and restart Docker.

7. **Bind mounts are invisible to Docker pruning.**
   Data mounted into containers via `-v /host/path:/container/path` lives on the host filesystem and is never touched by any `docker` cleanup command. Manage it manually.

8. **Prune commands require the Docker daemon to be running.**
   You cannot prune while the daemon is stopped. If the daemon won't start due to a full disk, free space manually by deleting files under `/var/lib/docker/tmp/` or removing old log files, then restart the daemon.
