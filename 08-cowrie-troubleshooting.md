# Cowrie Honeypot Troubleshooting (Docker + PostgreSQL)

Quick reference for diagnosing and fixing common Cowrie honeypot issues when running under Docker Compose with a PostgreSQL backend.

---

## 1. Reading Docker Logs

```bash
# Stream all Cowrie logs in real time
docker compose logs -f cowrie

# Show last 200 lines, then follow
docker compose logs --tail=200 -f cowrie

# Filter for errors only
docker compose logs cowrie 2>&1 | grep -i "ERROR"

# Filter for warnings and errors
docker compose logs cowrie 2>&1 | grep -iE "ERROR|WARNING|WARN"

# Show logs with timestamps
docker compose logs --timestamps cowrie

# Save logs to a file for offline review
docker compose logs cowrie > cowrie-docker.log 2>&1
```

---

## 2. Checking If Cowrie Is Actually Listening

Run these from the **host** to verify Cowrie is bound to the expected ports.

```bash
# List all listening TCP sockets and the process behind them
ss -ltnp | grep -E "2222|2223"

# Alternative using netstat (if ss is unavailable)
netstat -ltnp | grep -E "2222|2223"

# Quick TCP connectivity test (port 2222 = SSH honeypot)
telnet localhost 2222

# Non-interactive test with nc
nc -zv localhost 2222

# nc test for Telnet honeypot (port 2223)
nc -zv localhost 2223

# Test SSH banner using ssh client (will connect but not authenticate)
ssh -p 2222 -o StrictHostKeyChecking=no root@localhost
```

**Expected banner:** `SSH-2.0-OpenSSH_6.0p1 Debian-4+deb7u2` (or similar fake banner configured in `cowrie.cfg`).

If nothing is listening: the container is not running, or the port mapping in `docker-compose.yml` is missing/wrong.

---

## 3. PostgreSQL Connection Issues

### Shell into the Cowrie container

```bash
docker compose exec cowrie bash
```

### Inspect environment variables inside the container

```bash
# From inside the cowrie container
env | grep -iE "DB|POSTGRES|SQL"
```

### Test PostgreSQL connectivity from inside the container

```bash
# Using psql (install if missing: apt-get install -y postgresql-client)
psql "host=$COWRIE_OUTPUT_POSTGRES_HOST \
      port=$COWRIE_OUTPUT_POSTGRES_PORT \
      dbname=$COWRIE_OUTPUT_POSTGRES_DATABASE \
      user=$COWRIE_OUTPUT_POSTGRES_USER \
      password=$COWRIE_OUTPUT_POSTGRES_PASSWORD"

# Explicit form
psql -h 127.0.0.1 -p 5432 -U cowrie -d cowrie

# One-liner connectivity check (no interactive shell)
psql -h db -p 5432 -U cowrie -d cowrie -c "\conninfo"

# List tables to confirm schema is applied
psql -h db -U cowrie -d cowrie -c "\dt"
```

### Check that the DB service is reachable by hostname

```bash
# 'db' is the typical Compose service name for PostgreSQL
ping -c 3 db
curl -s telnet://db:5432   # will show binary response if port is open
```

### Common environment variable names used in Cowrie Docker setups

| Variable | Purpose |
|---|---|
| `COWRIE_OUTPUT_POSTGRES_HOST` | Hostname of the PostgreSQL service |
| `COWRIE_OUTPUT_POSTGRES_PORT` | Port (default `5432`) |
| `COWRIE_OUTPUT_POSTGRES_DATABASE` | Database name (e.g. `cowrie`) |
| `COWRIE_OUTPUT_POSTGRES_USER` | Database user |
| `COWRIE_OUTPUT_POSTGRES_PASSWORD` | Database password |

---

## 4. Auth Events Not Being Recorded

### Verify the `output_postgresql` section in `cowrie.cfg`

```bash
# From inside the container (default config path)
cat /cowrie/cowrie-git/etc/cowrie.cfg | grep -A 20 "\[output_postgresql\]"
```

The section must exist and be **enabled**:

```ini
[output_postgresql]
enabled = true
host = db
port = 5432
database = cowrie
username = cowrie
password = s3cr3t
connectionstring = dbname='cowrie' user='cowrie' password='s3cr3t' host='db' port='5432'
```

### Check that the database schema has been applied

```bash
psql -h db -U cowrie -d cowrie -c "\dt"
# Expected tables: sessions, auth, input, downloads, ttylog, clients, etc.

# Confirm the auth table has the right columns
psql -h db -U cowrie -d cowrie -c "\d auth"
```

### Confirm events are actually being inserted

```bash
# Watch for new rows in real time (run attack in another terminal)
psql -h db -U cowrie -d cowrie -c \
  "SELECT timestamp, username, password, success FROM auth ORDER BY timestamp DESC LIMIT 20;"
```

### Auth table schema (reference)

| Column | Type | Description |
|---|---|---|
| `id` | SERIAL | Primary key |
| `session` | CHAR(32) | Session ID (FK → sessions) |
| `success` | BOOLEAN | Login succeeded? |
| `username` | VARCHAR(767) | Attempted username |
| `password` | VARCHAR(767) | Attempted password |
| `timestamp` | TIMESTAMP | Event time |

---

## 5. `cowrie.cfg` Changes Not Applied

### Symptoms
- Config edits appear saved but behaviour is unchanged.
- Cowrie still uses old hostnames, banners, or credentials.

### Causes and fixes

```bash
# 1. Verify the config file Cowrie is actually reading
#    (check the container's entrypoint or startup log)
docker compose logs cowrie | grep -i "config"

# 2. Confirm the file path inside the container
docker compose exec cowrie bash -c "ls -la /cowrie/cowrie-git/etc/"

# 3. Check the mounted volume path in docker-compose.yml
#    The host path must map to the correct container path:
#    volumes:
#      - ./cowrie.cfg:/cowrie/cowrie-git/etc/cowrie.cfg

# 4. Validate the section header exists (common typo: missing brackets)
grep "\[output_postgresql\]" /path/to/your/cowrie.cfg

# 5. After any config change, restart the container (NOT just the process)
docker compose restart cowrie

# 6. Confirm the restarted container is using the updated file
docker compose exec cowrie bash -c \
  "grep -A5 '\[output_postgresql\]' /cowrie/cowrie-git/etc/cowrie.cfg"
```

### Config path precedence (Cowrie reads in this order)

1. `/cowrie/cowrie-git/etc/cowrie.cfg` (primary)
2. `/cowrie/cowrie-git/cowrie.cfg.dist` (default fallback — **do not edit**)

---

## 6. Container Keeps Restarting

### Read the exit code

```bash
# Show container state and exit code
docker compose ps
docker inspect cowrie_container_name --format='{{.State.ExitCode}} {{.State.Error}}'

# Watch the restart loop in real time
watch -n 2 docker compose ps

# Get the last 50 lines before the crash
docker compose logs --tail=50 cowrie
```

### Common exit codes

| Exit Code | Meaning |
|---|---|
| `0` | Clean exit — entrypoint finished normally (check CMD logic) |
| `1` | General Python/application error — check logs for traceback |
| `126` | Permission denied on entrypoint script |
| `127` | Entrypoint binary not found |
| `137` | Killed by OOM or `docker kill` |
| `139` | Segfault |

### Volume permission issues

```bash
# Check ownership of mounted volumes from the host
ls -la ./data/cowrie/

# Fix: match UID inside container (Cowrie typically runs as UID 1000)
sudo chown -R 1000:1000 ./data/cowrie/

# Or fix inside the running container (if it starts briefly)
docker compose run --rm cowrie chown -R cowrie:cowrie /cowrie/var
```

### Entrypoint errors

```bash
# Run the container with a shell override to bypass the entrypoint
docker compose run --rm --entrypoint bash cowrie

# Then manually run the entrypoint to see where it fails
/cowrie/cowrie-git/docker/entrypoint.sh
```

---

## 7. Session / TTY Playback Not Working

### Locate the ttylog directory

```bash
# Default location inside the container
docker compose exec cowrie bash -c "ls -lh /cowrie/var/lib/cowrie/tty/"

# Check disk space — tty files accumulate quickly
docker compose exec cowrie df -h /cowrie/var/
```

### Play back a session

```bash
# From inside the container
docker compose exec cowrie bash

# List recorded sessions
ls /cowrie/var/lib/cowrie/tty/

# Play a session (replace <filename> with actual .ttylog file)
python /cowrie/cowrie-git/bin/playlog /cowrie/var/lib/cowrie/tty/<filename>.ttylog

# Control playback speed (0.5 = half speed)
python /cowrie/cowrie-git/bin/playlog -m 0.5 \
  /cowrie/var/lib/cowrie/tty/<filename>.ttylog
```

### TTY logging not enabled

```bash
# Confirm ttylog output plugin is enabled in cowrie.cfg
grep -A5 "\[output_ttylog\]" /cowrie/cowrie-git/etc/cowrie.cfg
# Must show: enabled = true

# Also check cowrie.cfg [honeypot] section
grep "^ttylog" /cowrie/cowrie-git/etc/cowrie.cfg
# Should be: ttylog = true (this is the default)
```

---

## 8. Cowrie Log Files

Cowrie writes two log formats simultaneously inside the container.

### File locations

| File | Format | Purpose |
|---|---|---|
| `/cowrie/var/log/cowrie/cowrie.log` | Plain text | Human-readable, good for `grep` |
| `/cowrie/var/log/cowrie/cowrie.json` | JSON lines | Machine-readable, one event per line |

### Tailing both logs

```bash
# Tail the plain text log
docker compose exec cowrie tail -f /cowrie/var/log/cowrie/cowrie.log

# Tail the JSON log
docker compose exec cowrie tail -f /cowrie/var/log/cowrie/cowrie.json

# Tail both simultaneously (from host using docker exec)
docker compose exec cowrie bash -c \
  "tail -f /cowrie/var/log/cowrie/cowrie.log \
         /cowrie/var/log/cowrie/cowrie.json"

# Pretty-print JSON events as they arrive (requires jq in container)
docker compose exec cowrie bash -c \
  "tail -f /cowrie/var/log/cowrie/cowrie.json | jq ."

# Filter JSON log for login attempts only
docker compose exec cowrie bash -c \
  "grep 'login attempt' /cowrie/var/log/cowrie/cowrie.log"

# Filter JSON log for a specific source IP
docker compose exec cowrie bash -c \
  "grep '192.168.1.100' /cowrie/var/log/cowrie/cowrie.json | jq ."
```

---

## 9. Upgrading the Cowrie Docker Image

```bash
# 1. Pull the latest image from Docker Hub
docker compose pull cowrie

# 2. Stop running containers (do NOT use 'down' yet — preserve volumes)
docker compose stop cowrie

# 3. Rebuild if using a local Dockerfile (skip if using pre-built image)
docker compose build --no-cache cowrie

# 4. Bring the service back up
docker compose up -d cowrie

# 5. If using 'down' (removes containers but keeps named volumes)
docker compose down
docker compose up -d

# 6. Verify the new image is running
docker compose images
docker compose exec cowrie python --version
docker compose exec cowrie bash -c \
  "cd /cowrie/cowrie-git && git log --oneline -5"

# --- Database Schema Migrations ---

# Check current schema version (if Cowrie uses Alembic or migration scripts)
docker compose exec cowrie bash -c \
  "ls /cowrie/cowrie-git/docs/sql/"

# Apply any new SQL migration files
psql -h db -U cowrie -d cowrie \
  -f /cowrie/cowrie-git/docs/sql/cowrie-mysql-migration-*.sql

# For PostgreSQL-specific migration files
psql -h db -U cowrie -d cowrie \
  -f /cowrie/cowrie-git/docs/sql/cowrie-pgsql.sql
```

> **Note:** Always check the [Cowrie changelog](https://github.com/cowrie/cowrie/blob/master/CHANGELOG.rst) for breaking changes or schema additions before upgrading.

---

## 10. Common Gotchas

| Symptom | Likely Cause | Fix |
|---|---|---|
| No events appearing in the `auth` table | `output_postgresql` section missing or `enabled = false` in `cowrie.cfg` | Add/enable the section; restart the container |
| No events in DB but `cowrie.log` shows logins | DB connection failing silently; wrong host/password | Run `psql` from inside the container to test; verify env vars and `cowrie.cfg` credentials match |
| Container exits immediately (exit code 1) | Python import error, missing dependency, or bad config syntax | Run `docker compose run --rm --entrypoint bash cowrie` and execute startup manually |
| Port 2222 already in use | Another service (e.g. real sshd, another honeypot instance) is bound to 2222 | `ss -ltnp | grep 2222` to identify; change `docker-compose.yml` port mapping or stop the conflicting service |
| Wrong DB password in `cowrie.cfg` | Password set in `cowrie.cfg` does not match the PostgreSQL user's actual password | Update both the PostgreSQL user password and `cowrie.cfg`; restart Cowrie |
| `cowrie.cfg` edits have no effect | File is not mounted into the container, or wrong path | Verify `volumes:` mapping in `docker-compose.yml`; use `docker compose exec cowrie cat /path/to/cowrie.cfg` to confirm |
| TTY logs not created | `ttylog = false` in `[honeypot]` section, or tty directory has wrong permissions | Set `ttylog = true`; fix permissions with `chown -R 1000:1000 ./data/cowrie/tty/` |
| `playlog` shows garbled output | Terminal encoding mismatch or corrupted `.ttylog` file | Run `TERM=xterm python bin/playlog <file>` or check file size (0-byte = no data recorded) |
| Cowrie shows "Connection refused" on 2222 from outside host | Firewall blocking the port, or Docker published only on `127.0.0.1` | Check `docker-compose.yml`: use `"0.0.0.0:2222:2222"` not `"127.0.0.1:2222:2222"` |
| Duplicate session rows in DB | Cowrie restarted mid-session without cleanup | Add unique constraints or deduplicate with `DELETE FROM sessions WHERE id NOT IN (SELECT MIN(id) FROM sessions GROUP BY starttime, src_ip)` |
