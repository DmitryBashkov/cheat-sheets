# Cowrie SSH Honeypot Setup via Docker

Deploy and operate Cowrie — a medium-interaction SSH/Telnet honeypot — using Docker Compose to capture attacker credentials, commands, and full session replays.

---

## What is Cowrie?

Cowrie is an open-source SSH and Telnet honeypot designed to log brute-force attacks and shell interaction performed by attackers. It emulates a real Unix system, accepts credentials, and records everything.

| Feature | Description |
|---|---|
| Protocol support | SSH (v1/v2) and Telnet |
| Credential logging | Logs every username/password attempt |
| Session recording | Full TTY session capture for replay with `bin/playlog` |
| Filesystem emulation | Fake filesystem; attackers can "navigate" it |
| Output plugins | JSON, MySQL, PostgreSQL, Splunk, Elasticsearch, and more |
| Language | Python 3 (Twisted framework) |

---

## Docker Compose Setup

Create the following directory structure before starting:

```bash
mkdir -p cowrie/{config,log,dl}
```

Full annotated `docker-compose.yml`:

```yaml
version: "3.8"

services:
  cowrie:
    image: cowrie/cowrie:latest          # Official Cowrie image
    container_name: cowrie
    restart: unless-stopped              # Auto-restart on failure or host reboot

    ports:
      - "2222:2222"                      # Cowrie listens here; real SSH traffic is DNAT'd to this port
      - "2223:2223"                      # Optional: Telnet honeypot port

    volumes:
      - ./cowrie/config/cowrie.cfg:/cowrie/etc/cowrie.cfg:ro   # Custom config (read-only)
      - ./cowrie/log:/cowrie/var/log/cowrie                     # Persist logs on host
      - ./cowrie/dl:/cowrie/var/lib/cowrie/downloads            # Captured attacker downloads

    environment:
      - COWRIE_TELNET_ENABLED=yes        # Enable Telnet honeypot alongside SSH

    networks:
      - honeypot-net

networks:
  honeypot-net:
    driver: bridge
```

Start the stack:

```bash
docker compose up -d
```

---

## Key Config Options in cowrie.cfg

Place your `cowrie.cfg` at `./cowrie/config/cowrie.cfg`. The file uses INI format. Only override what you need — Cowrie merges with its built-in defaults.

```ini
[honeypot]
# Hostname the attacker sees after logging in
hostname = svr04

# Timezone shown to attackers
timezone = UTC

# Endpoints Cowrie listens on inside the container
# tcp:2222 = SSH, tcp:2223 = Telnet
listen_endpoints = tcp:2222:interface=0.0.0.0

# Path to the fake filesystem pickle
filesystem_file = share/cowrie/fs.pickle

# How many seconds before an idle session is dropped
interactive_timeout = 180

# Folder where attacker-uploaded/downloaded files are saved
download_path = ${honeypot:state_path}/downloads

[output_jsonlog]
# Enable JSON log output (one JSON object per line)
enabled = true
logfile = ${honeypot:log_path}/cowrie.json

[output_postgresql]
enabled = true
host = db
port = 5432
database = cowrie
username = cowrie
password = s3cr3t
pool = 10
```

---

## Redirecting Real SSH to a Different Port

Before exposing port 22 to Cowrie, move your **real SSH daemon** to a non-standard port so you don't lose access.

### Step 1 — Move real SSH daemon

Edit `/etc/ssh/sshd_config` on the **host**:

```bash
sudo sed -i 's/^#Port 22$/Port 22222/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

Verify you can still connect on the new port before closing your existing session:

```bash
ssh -p 22222 user@host
```

### Step 2 — DNAT port 22 → 2222 with iptables

```bash
# Redirect incoming TCP port 22 to Docker-exposed port 2222
sudo iptables -t nat -A PREROUTING \
    -p tcp --dport 22 \
    -j DNAT --to-destination 127.0.0.1:2222

# Allow forwarded traffic
sudo iptables -A FORWARD -p tcp --dport 2222 -j ACCEPT
```

Make the rules persistent (Debian/Ubuntu):

```bash
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

### Port Summary

| Port | Role |
|---|---|
| 22 | Internet-facing; DNAT'd to Cowrie (honeypot) |
| 2222 | Cowrie inside Docker |
| 22222 | Real SSH daemon (your actual access) |

---

## Enabling JSON Output

JSON output is the most portable log format and is enabled in `cowrie.cfg` under the `[output_jsonlog]` section.

```ini
[output_jsonlog]
enabled = true
logfile = ${honeypot:log_path}/cowrie.json
```

Each line of `cowrie.json` is a self-contained JSON event:

```json
{
  "eventid": "cowrie.login.failed",
  "src_ip": "203.0.113.45",
  "src_port": 41022,
  "username": "root",
  "password": "123456",
  "session": "a1b2c3d4e5f6",
  "timestamp": "2024-11-01T12:34:56.789000Z",
  "sensor": "svr04"
}
```

---

## PostgreSQL Output Plugin

Cowrie can write structured events directly to a PostgreSQL database.

### cowrie.cfg

```ini
[output_postgresql]
enabled = true
host     = db           # Hostname/service name of your PostgreSQL container
port     = 5432
database = cowrie       # Database name (must exist)
username = cowrie       # DB user with INSERT privileges
password = s3cr3t
pool     = 10           # Connection pool size
```

### Required fields

| Field | Required | Notes |
|---|---|---|
| `host` | Yes | IP, hostname, or Docker service name |
| `port` | Yes | Default PostgreSQL port is 5432 |
| `database` | Yes | Must be created before starting Cowrie |
| `username` | Yes | Must have `INSERT` on all Cowrie tables |
| `password` | Yes | |
| `pool` | No | Defaults to 10 concurrent connections |

### Initialize the schema

Cowrie ships SQL schema files in the container:

```bash
docker exec -it cowrie bash -c "cat /cowrie/doc/sql/cowrie.sql" \
  | psql -h localhost -U cowrie -d cowrie
```

### Add PostgreSQL to Docker Compose

```yaml
services:
  db:
    image: postgres:16
    container_name: cowrie-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: cowrie
      POSTGRES_USER: cowrie
      POSTGRES_PASSWORD: s3cr3t
    volumes:
      - pg_data:/var/lib/postgresql/data
    networks:
      - honeypot-net

volumes:
  pg_data:
```

---

## Viewing Logs

### Container logs (stdout/stderr)

```bash
# Follow live output from the cowrie container
docker compose logs -f cowrie
```

### Tail the JSON log file

```bash
# On the host (mounted volume)
tail -f ./cowrie/log/cowrie.json

# Pretty-print with jq
tail -f ./cowrie/log/cowrie.json | jq '.'

# Filter only failed logins
tail -f ./cowrie/log/cowrie.json | jq 'select(.eventid == "cowrie.login.failed")'

# Filter by source IP
tail -f ./cowrie/log/cowrie.json | jq 'select(.src_ip == "203.0.113.45")'
```

### Inside the container

```bash
docker exec -it cowrie bash
tail -f /cowrie/var/log/cowrie/cowrie.json
```

---

## Testing the Honeypot

Use a second terminal (not your real SSH session) to test Cowrie.

```bash
# Connect to the honeypot on port 2222
ssh -p 2222 root@localhost

# Cowrie accepts any password by default — try common ones
# Password: 123456
# Password: password
# Password: admin
```

You should see a fake shell prompt. Commands like `ls`, `whoami`, `cat /etc/passwd` return emulated output.

```bash
# Replay a captured session (run inside the container)
docker exec -it cowrie python3 bin/playlog var/lib/cowrie/tty/<session-file>
```

Verify events are being logged:

```bash
tail -1 ./cowrie/log/cowrie.json | jq '.'
```

---

## Log Structure — What Cowrie Logs

Cowrie emits one JSON object per event. Key fields:

| Field | Type | Description |
|---|---|---|
| `eventid` | string | Event type identifier (see table below) |
| `src_ip` | string | Attacker's source IP address |
| `src_port` | integer | Attacker's source port |
| `dst_ip` | string | Honeypot IP the connection arrived on |
| `username` | string | Username supplied by attacker |
| `password` | string | Password supplied by attacker |
| `session` | string | Unique hex session ID (links all events in one connection) |
| `timestamp` | string | ISO 8601 UTC timestamp |
| `sensor` | string | Value of `hostname` in `cowrie.cfg` |
| `input` | string | Command entered by attacker (shell events) |
| `outfile` | string | Path of downloaded/uploaded file |
| `shasum` | string | SHA-256 of captured file |

### Common event IDs

| eventid | Meaning |
|---|---|
| `cowrie.session.connect` | New connection established |
| `cowrie.login.failed` | Authentication attempt rejected |
| `cowrie.login.success` | Authentication accepted (honeypot always allows after N fails) |
| `cowrie.command.input` | Attacker typed a command |
| `cowrie.command.failed` | Command not found in emulated shell |
| `cowrie.session.file_download` | Attacker downloaded a file |
| `cowrie.session.file_upload` | Attacker uploaded a file |
| `cowrie.session.closed` | Connection terminated |

---

## Common Gotchas

### 1. Port 22 binding conflict with real SSH

**Symptom:** Docker fails to bind port 22, or you lock yourself out.

**Fix:** Always move `sshd` to a different port (e.g. 22222) **and verify you can connect on that port** before applying the iptables DNAT rule. Never bind Cowrie directly to port 22 on the host if `sshd` is still using it.

```bash
# Confirm sshd is listening on 22222 before cutting over
ss -tlnp | grep sshd
```

---

### 2. cowrie.cfg permissions

**Symptom:** Cowrie ignores your config or fails to start with a permissions error.

**Fix:** The config file must be readable by UID 1000 (the `cowrie` user inside the container). If you mount it as `:ro`, ensure the host file is world-readable or owned by UID 1000.

```bash
chmod 644 ./cowrie/config/cowrie.cfg
# Or explicitly set ownership
sudo chown 1000:1000 ./cowrie/config/cowrie.cfg
```

---

### 3. PostgreSQL connection refused

**Symptom:** Cowrie logs `psycopg2.OperationalError: could not connect to server`.

**Causes and fixes:**

```bash
# 1. Ensure the db service is healthy before cowrie starts
#    Add a depends_on with condition in docker-compose.yml:
#    depends_on:
#      db:
#        condition: service_healthy

# 2. Confirm the db container is actually running
docker compose ps db

# 3. Check the host value in cowrie.cfg matches the Docker service name
#    If your service is named 'db', host must be 'db', not 'localhost'

# 4. Verify the schema was loaded
docker exec -it cowrie-db psql -U cowrie -d cowrie -c '\dt'
```

---

### 4. Config change requires container restart

**Symptom:** Changes to `cowrie.cfg` have no effect.

**Fix:** Cowrie reads its configuration only at startup. Any change to `cowrie.cfg` requires a full container restart — a `SIGHUP` is not sufficient.

```bash
docker compose restart cowrie
# Or for a clean reload:
docker compose down && docker compose up -d
```

---

### 5. Attacker sees "Permission denied" on first attempt

This is intentional default behavior. Cowrie rejects the first N login attempts (configurable) to mimic a real server before accepting. Adjust in `cowrie.cfg`:

```ini
[honeypot]
# Number of times auth fails before success is allowed (0 = always accept)
auth_class_parameters = 0
```
