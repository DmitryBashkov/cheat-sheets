# SSH — Secure Shell

A practical reference for connecting, configuring, tunneling, and hardening SSH.

---

## 1. Basic Connection

```bash
# Connect to a remote host
ssh user@192.168.1.10
ssh alice@webserver.example.com

# Specify a non-default port
ssh -p 2222 alice@webserver.example.com

# Use a specific private key
ssh -i ~/.ssh/id_ed25519 alice@webserver.example.com

# Verbose output (use -vvv for maximum verbosity)
ssh -v  alice@webserver.example.com   # level 1
ssh -vv alice@webserver.example.com   # level 2
ssh -vvv alice@webserver.example.com  # level 3 — shows every handshake step

# Run a single command and exit
ssh alice@webserver.example.com 'df -h'

# Force a pseudo-terminal (needed for interactive remote commands)
ssh -t alice@webserver.example.com 'htop'

# Pass X11 display to local machine
ssh -X alice@webserver.example.com
```

---

## 2. Key Management

### Generate a key pair

```bash
# ed25519 — recommended (small, fast, strong)
ssh-keygen -t ed25519 -C "alice@laptop"

# RSA — use when ed25519 is unsupported (legacy servers)
ssh-keygen -t rsa -b 4096 -C "alice@laptop"

# Specify output file and passphrase non-interactively
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_work -N "my-passphrase"

# Change passphrase on existing key
ssh-keygen -p -f ~/.ssh/id_ed25519
```

### Key types comparison

| Type      | Key size  | Security  | Speed   | Recommended? |
|-----------|-----------|-----------|---------|--------------|
| ed25519   | 256-bit   | Excellent | Fastest | Yes          |
| ecdsa     | 256–521-bit | Good    | Fast    | Acceptable   |
| rsa       | 2048–4096-bit | Good  | Slower  | Only if needed |
| dsa       | 1024-bit  | Weak      | Slow    | No — deprecated |

### Copy public key to a server

```bash
# Automated — appends to ~/.ssh/authorized_keys on the remote
ssh-copy-id -i ~/.ssh/id_ed25519.pub alice@192.168.1.10

# With a non-default port
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 alice@192.168.1.10
```

### Manual authorized_keys setup

```bash
# On the remote server:
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Append your public key
echo "ssh-ed25519 AAAAC3Nza... alice@laptop" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

---

## 3. SSH Client Config (~/.ssh/config)

The config file removes the need to type long flags on every connection.

```sshconfig
# ~/.ssh/config

# ── Default settings for all hosts ───────────────────────────────────────────
Host *
    ServerAliveInterval 60        # Send keepalive every 60 s
    ServerAliveCountMax 3         # Drop connection after 3 missed keepalives
    AddKeysToAgent yes            # Auto-add keys to ssh-agent on use
    IdentitiesOnly yes            # Only use explicitly listed keys

# ── Work web server ───────────────────────────────────────────────────────────
Host webprod
    HostName 10.0.1.50
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_work

# ── Jump through bastion to reach internal hosts ──────────────────────────────
Host bastion
    HostName bastion.example.com
    User alice
    IdentityFile ~/.ssh/id_ed25519_work

Host db-internal
    HostName 10.0.2.100
    User dbadmin
    ProxyJump bastion             # Route through bastion automatically
    IdentityFile ~/.ssh/id_ed25519_work

# ── Forward agent to trusted host (allows onward SSH hops) ───────────────────
Host devbox
    HostName dev.example.com
    User alice
    ForwardAgent yes              # Dangerous on untrusted hosts — use sparingly

# ── GitHub — avoid typing full URL ───────────────────────────────────────────
Host github.com
    IdentityFile ~/.ssh/id_ed25519_github
    User git
```

**Use it:**
```bash
ssh webprod          # equivalent to: ssh -p 2222 deploy@10.0.1.50 -i ~/.ssh/id_ed25519_work
ssh db-internal      # automatically hops through bastion
```

---

## 4. sshd_config Hardening

Location: `/etc/ssh/sshd_config` (server-side)

```sshconfig
# /etc/ssh/sshd_config — hardened baseline

Port 2222                        # Non-default port (obscurity, not security)
AddressFamily inet               # IPv4 only; use 'any' to include IPv6

# Authentication
PermitRootLogin no               # Never allow direct root login
PasswordAuthentication no        # Force key-based auth only
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3                   # Lock after 3 failed attempts
LoginGraceTime 20                # Seconds to complete login
PermitEmptyPasswords no

# Access control
AllowUsers alice deploy          # Whitelist specific users
# AllowGroups sshusers           # Alternative: whitelist by group

# Features — disable what you don't need
X11Forwarding no
AllowAgentForwarding no          # Set to yes only if jump-host role
AllowTcpForwarding no            # Set to yes only if tunneling required
PermitTunnel no

# Logging
LogLevel VERBOSE                 # Logs fingerprint of keys used
```

**Validate and reload without dropping connections:**

```bash
# Test config syntax before reloading
sudo sshd -t

# Reload (graceful — keeps existing sessions)
sudo systemctl reload sshd

# Full restart (drops existing sessions — avoid on prod)
sudo systemctl restart sshd
```

---

## 5. SSH Tunnels

### Local port forwarding (-L)

Forwards a port on your local machine to a port on the remote side.

```
[your machine:LOCAL_PORT] → [SSH server] → [TARGET:TARGET_PORT]
```

```bash
# Access a remote database (5432) as if it were local
ssh -L 5433:localhost:5432 alice@db-gateway.example.com

# Connect via psql on your laptop
psql -h 127.0.0.1 -p 5433 -U dbadmin mydb

# Forward to a host the SSH server can reach (not just localhost)
ssh -L 8080:internal-app.example.com:80 alice@bastion.example.com

# Run in background, exit immediately after tunnel is up
ssh -fNL 5433:localhost:5432 alice@db-gateway.example.com
```

### Remote port forwarding (-R)

Forwards a port on the **remote** server back to your local machine.

```
[remote:REMOTE_PORT] → [SSH server] → [your machine:LOCAL_PORT]
```

```bash
# Expose your local web server (port 3000) on the remote at port 8080
ssh -R 8080:localhost:3000 alice@webserver.example.com

# Anyone hitting webserver.example.com:8080 reaches your local :3000
# Requires GatewayPorts yes in remote sshd_config for public binding
```

### Dynamic SOCKS proxy (-D)

Turns SSH into a SOCKS5 proxy — route all traffic through the remote.

```bash
# Start SOCKS5 proxy on local port 1080
ssh -D 1080 -fN alice@proxy.example.com

# Use with curl
curl --socks5 127.0.0.1:1080 https://ifconfig.me

# Configure browser proxy: SOCKS5 host=127.0.0.1 port=1080
```

### Common flags for tunnels

| Flag | Meaning |
|------|---------|
| `-f` | Fork to background after authentication |
| `-N` | No remote command (tunnel-only) |
| `-T` | Disable pseudo-terminal allocation |
| `-g` | Allow remote hosts to connect to local forwarded ports |

---

## 6. SCP & SFTP

### SCP — secure copy

```bash
# Local → Remote
scp file.txt alice@192.168.1.10:/home/alice/

# Remote → Local
scp alice@192.168.1.10:/var/log/app.log ./app.log

# Directory (recursive)
scp -r ./dist/ alice@192.168.1.10:/var/www/html/

# Non-default port
scp -P 2222 file.txt alice@192.168.1.10:/tmp/

# Use SSH config alias
scp file.txt webprod:/var/www/html/
```

> **Note:** SCP is deprecated in OpenSSH 9.0+. Prefer `rsync` or `sftp`.

### SFTP — interactive file transfer

```bash
# Start interactive session
sftp alice@192.168.1.10

# SFTP interactive commands
sftp> ls                   # list remote directory
sftp> lls                  # list local directory
sftp> cd /var/www          # change remote directory
sftp> lcd ~/Downloads      # change local directory
sftp> get remote-file.txt  # download file
sftp> put local-file.txt   # upload file
sftp> mget *.log           # download multiple files
sftp> mput *.css           # upload multiple files
sftp> mkdir backup         # create remote directory
sftp> rm old-file.txt      # delete remote file
sftp> bye                  # exit
```

### rsync over SSH

```bash
# Sync local dir to remote (archive mode, verbose, compress, show progress)
rsync -avz --progress ./dist/ alice@192.168.1.10:/var/www/html/

# Sync remote to local
rsync -avz alice@192.168.1.10:/var/backups/ ./backups/

# Dry run — show what would be transferred
rsync -avzn ./dist/ alice@192.168.1.10:/var/www/html/

# Delete files on remote that no longer exist locally
rsync -avz --delete ./dist/ alice@192.168.1.10:/var/www/html/

# Non-default port
rsync -avz -e "ssh -p 2222" ./dist/ alice@192.168.1.10:/var/www/html/
```

---

## 7. SSH Agent

The agent holds decrypted private keys in memory so you don't retype your passphrase.

```bash
# Start agent and export environment variables
eval "$(ssh-agent -s)"
# Output: Agent pid 12345

# Add default key (~/.ssh/id_ed25519, id_rsa, etc.)
ssh-add

# Add a specific key
ssh-add ~/.ssh/id_ed25519_work

# Add key with expiry (removed from agent after 1 hour)
ssh-add -t 3600 ~/.ssh/id_ed25519_work

# List keys currently loaded in agent
ssh-add -l

# Remove a specific key from agent
ssh-add -d ~/.ssh/id_ed25519_work

# Remove all keys from agent
ssh-add -D

# Show agent socket path
echo $SSH_AUTH_SOCK
```

### Agent forwarding

Forwards your local agent to the remote server so you can SSH onward without copying keys.

```bash
# Enable per-connection
ssh -A alice@bastion.example.com

# Verify agent is forwarded on the remote
ssh-add -l   # run on the remote — should list your local keys
```

> **Warning:** Only forward the agent to hosts you fully trust. A compromised remote host can use your forwarded agent to impersonate you elsewhere.

---

## 8. ProxyJump / Bastion Host

### Ad-hoc jump

```bash
# Single jump host
ssh -J alice@bastion.example.com alice@10.0.2.100

# Multiple hops (comma-separated)
ssh -J alice@bastion.example.com,alice@10.0.2.1 alice@10.0.3.50
```

### Config-based jump

```sshconfig
# ~/.ssh/config

Host bastion
    HostName bastion.example.com
    User alice
    IdentityFile ~/.ssh/id_ed25519_work

Host db-internal
    HostName 10.0.2.100
    User dbadmin
    ProxyJump bastion

Host deep-internal
    HostName 10.0.3.50
    User svcaccount
    ProxyJump db-internal         # chain: laptop → bastion → db-internal → deep-internal
```

```bash
ssh db-internal       # automatically routes through bastion
ssh deep-internal     # automatically routes through two hops
```

### SCP and rsync through jump host

```bash
# SCP through jump host
scp -o ProxyJump=alice@bastion.example.com file.txt alice@10.0.2.100:/tmp/

# rsync through jump host
rsync -avz -e "ssh -J alice@bastion.example.com" ./dist/ alice@10.0.2.100:/var/www/
```

---

## 9. Multiplexing (ControlMaster)

Multiplexing reuses an existing SSH connection for subsequent sessions — eliminating the handshake overhead.

```sshconfig
# ~/.ssh/config

Host *
    ControlMaster auto            # Create master if none exists; reuse if it does
    ControlPath ~/.ssh/sockets/%r@%h:%p   # Socket file location (%r=user, %h=host, %p=port)
    ControlPersist 10m            # Keep master alive 10 min after last session closes
```

```bash
# Create the socket directory
mkdir -p ~/.ssh/sockets
chmod 700 ~/.ssh/sockets

# First connection opens the master
ssh alice@webserver.example.com

# Subsequent connections reuse the master (near-instant)
ssh alice@webserver.example.com

# Check multiplexed connections to a host
ssh -O check alice@webserver.example.com

# Stop the master (close multiplexed connection)
ssh -O stop alice@webserver.example.com

# Exit all sessions and stop master
ssh -O exit alice@webserver.example.com
```

**Benefit:** Subsequent `ssh`, `scp`, and `rsync` to the same host connect in milliseconds.

---

## 10. Permissions

Wrong permissions cause silent authentication failures — SSH refuses to use keys or authorized_keys files with overly permissive modes.

### Required permissions

| Path | Permission | Octal | Reason |
|------|-----------|-------|--------|
| `~/.ssh/` | `drwx------` | `700` | Only owner can read/write/enter |
| `~/.ssh/config` | `-rw-------` | `600` | Config must not be world-readable |
| `~/.ssh/authorized_keys` | `-rw-------` | `600` | Must not be group/world writable |
| `~/.ssh/id_ed25519` (private) | `-rw-------` | `600` | SSH refuses to use world-readable private keys |
| `~/.ssh/id_ed25519.pub` (public) | `-rw-r--r--` | `644` | Can be world-readable |
| `~` (home dir) | `drwx--x--x` or stricter | `≤755` | Must not be group-writable |

### Fix permissions

```bash
# Fix ~/.ssh directory and all contents at once
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519 ~/.ssh/config ~/.ssh/authorized_keys
chmod 644 ~/.ssh/id_ed25519.pub

# Check what SSH is complaining about
ssh -vvv user@host 2>&1 | grep -i perm
```

### On the server

```bash
# Verify correct ownership and permissions on the server
ls -la ~/.ssh/
stat ~/.ssh/authorized_keys

# Fix ownership (common issue after sudo/root copies)
chown -R alice:alice ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

## 11. Common Gotchas

### Host key changed warning

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

**Cause:** The server was rebuilt, you're hitting a different host, or (worst case) MITM attack.

```bash
# Remove the stale key for that host
ssh-keygen -R 192.168.1.10
ssh-keygen -R webserver.example.com

# Then reconnect — verify the new fingerprint with the server admin before accepting
ssh alice@192.168.1.10
```

---

### Agent not forwarded

**Symptom:** `ssh-add -l` on remote shows `The agent has no identities`.

**Fixes:**
- Use `ssh -A` or add `ForwardAgent yes` in `~/.ssh/config` for that host.
- Ensure the local agent is running: `echo $SSH_AUTH_SOCK` must be non-empty.
- Only works if the server allows it: `AllowAgentForwarding yes` in `sshd_config`.

---

### Wrong key permissions silently break auth

SSH will fall back to password auth (or fail entirely) without printing a clear error.

```bash
# Diagnose
ssh -vvv user@host 2>&1 | grep -E "key|perm|bad"

# Common fix
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh
```

---

### sshd not reloaded after config change

Changes to `/etc/ssh/sshd_config` have no effect until sshd is reloaded.

```bash
sudo sshd -t && sudo systemctl reload sshd
```

Always validate with `sshd -t` first — a syntax error can lock you out on restart.

---

### IPv4 vs IPv6 binding

If sshd binds to `::` (IPv6 wildcard), it may or may not also accept IPv4 depending on the OS.

```sshconfig
# Explicitly bind to both
ListenAddress 0.0.0.0    # IPv4
ListenAddress ::          # IPv6
```

Check what sshd is actually listening on:

```bash
ss -tlnp | grep sshd
```

---

### ProxyJump auth issues

**Symptom:** Jump works but final destination rejects key.

**Checks:**
1. The key for the final destination is loaded in your local agent (`ssh-add -l`).
2. `ForwardAgent yes` is set for the bastion in `~/.ssh/config`, **or** the final host's `authorized_keys` includes your public key.
3. `AllowAgentForwarding yes` is set in the bastion's `sshd_config`.
4. The private key for the destination is in `~/.ssh/` and listed in the config's `IdentityFile`.

---

### Multiplexing socket permission denied

```bash
# Wrong permissions on socket directory cause silent failures
ls -la ~/.ssh/sockets/

# Fix
chmod 700 ~/.ssh/sockets
```

---

### Forgotten passphrase locks you out of keys

If you lose your key passphrase, the private key is unrecoverable. Always:
- Store the passphrase in a password manager.
- Keep the `authorized_keys` entry on the server from at least two separate key pairs.

---

*See also:* `man ssh`, `man ssh_config`, `man sshd_config`, `man ssh-keygen`
