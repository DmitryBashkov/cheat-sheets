# WireGuard VPN Setup on Linux

A practical reference for configuring WireGuard VPN on Linux — server provisioning, key management, peer administration, and firewall rules.

---

## 1. Installation (Ubuntu / Debian)

```bash
# Update package index and install WireGuard
sudo apt update
sudo apt install -y wireguard wireguard-tools

# Verify installation
wg --version
```

On kernel 5.6+ WireGuard is built-in; on older kernels the DKMS module is installed automatically.

---

## 2. Key Generation

WireGuard uses Curve25519 key pairs. Generate them **before** writing any config file.

```bash
# Generate a private key (keep secret, chmod 600)
wg genkey | sudo tee /etc/wireguard/server_private.key | chmod 600 /etc/wireguard/server_private.key

# Derive the matching public key
sudo cat /etc/wireguard/server_private.key | wg pubkey | sudo tee /etc/wireguard/server_public.key

# One-liner: generate a keypair for a client
wg genkey | tee client1_private.key | wg pubkey > client1_public.key
```

> **Never share or commit a private key.** The public key is safe to distribute.

---

## 3. Server Configuration (`/etc/wireguard/wg0.conf`)

```bash
# Set correct permissions on the config file before or after writing
sudo chmod 600 /etc/wireguard/wg0.conf
```

```ini
# /etc/wireguard/wg0.conf — Server

[Interface]
# The VPN IP address of this server
Address = 10.0.0.1/24

# UDP port WireGuard listens on (default: 51820)
ListenPort = 51820

# Private key of the server (output of: cat /etc/wireguard/server_private.key)
PrivateKey = <SERVER_PRIVATE_KEY>

# NAT: forward traffic from VPN clients to the internet via eth0
# Replace eth0 with your actual outbound interface (ip route | grep default)
PostUp   = iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE

# --- Peer: Client 1 ---
[Peer]
# Client's public key (output of: cat client1_public.key)
PublicKey = <CLIENT1_PUBLIC_KEY>

# VPN IP(s) this peer is allowed to use
AllowedIPs = 10.0.0.2/32

# --- Peer: Client 2 ---
[Peer]
PublicKey = <CLIENT2_PUBLIC_KEY>
AllowedIPs = 10.0.0.3/32
```

---

## 4. Client Configuration

Store this file on the client machine as `/etc/wireguard/wg0.conf` (or import into a WireGuard app).

```ini
# /etc/wireguard/wg0.conf — Client 1

[Interface]
# The VPN IP address assigned to this client
Address = 10.0.0.2/24

# Client's own private key
PrivateKey = <CLIENT1_PRIVATE_KEY>

# Optional: use the VPN as the default DNS resolver
DNS = 1.1.1.1

[Peer]
# Server's public key
PublicKey = <SERVER_PUBLIC_KEY>

# Server's public IP (or hostname) and WireGuard port
Endpoint = 203.0.113.10:51820

# Route all traffic through the VPN (full tunnel)
# For split tunnel, list only specific subnets, e.g.: 10.0.0.0/24
AllowedIPs = 0.0.0.0/0, ::/0

# Keep the session alive through NAT (sends a keepalive every 25 seconds)
PersistentKeepalive = 25
```

---

## 5. Interface Management

### Start / Stop the Interface

```bash
# Bring the interface up (reads /etc/wireguard/wg0.conf)
sudo wg-quick up wg0

# Bring the interface down (reverses PostUp rules)
sudo wg-quick down wg0
```

### Enable at Boot (systemd)

```bash
# Enable and start the WireGuard service
sudo systemctl enable --now wg-quick@wg0

# Check service status
sudo systemctl status wg-quick@wg0

# Restart after editing the config file
sudo systemctl restart wg-quick@wg0
```

---

## 6. Peer Management

### Show Current State

```bash
# Show all interfaces and peers
sudo wg show

# Show a specific interface
sudo wg show wg0
```

### Add a Peer at Runtime (no config reload)

```bash
sudo wg set wg0 peer <PEER_PUBLIC_KEY> \
    allowed-ips 10.0.0.4/32 \
    endpoint 203.0.113.20:51820
```

### Remove a Peer at Runtime

```bash
sudo wg set wg0 peer <PEER_PUBLIC_KEY> remove
```

### Sync Running Config Back to File

```bash
# Persist runtime changes to wg0.conf
sudo wg-quick save wg0
```

> Changes made with `wg set` are lost on interface restart unless saved or added to the `.conf` file manually.

---

## 7. Checking Status

```bash
# Show interface details, peers, latest handshake, and transfer stats
sudo wg show

# Confirm the wg0 interface has the right IP
ip addr show wg0

# Check the routing table for VPN routes
ip route show table main

# Ping the server from a client (or vice versa)
ping -c 4 10.0.0.1

# Ping a client from the server
ping -c 4 10.0.0.2

# Trace the path a packet takes
traceroute 10.0.0.2
```

### `wg show` Output Fields

| Field | Meaning |
|---|---|
| `public key` | This interface's public key |
| `listening port` | UDP port WireGuard is bound to |
| `peer` | Peer's public key (truncated) |
| `endpoint` | Last known IP:port of the peer |
| `allowed ips` | Subnets routed to this peer |
| `latest handshake` | Time since last successful handshake |
| `transfer` | Bytes received / sent |

---

## 8. Firewall Rules (iptables NAT)

### Embedded in `wg0.conf` (recommended)

```ini
[Interface]
PostUp   = iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE; \
           iptables -A FORWARD -i wg0 -j ACCEPT; \
           iptables -A FORWARD -o wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE; \
           iptables -D FORWARD -i wg0 -j ACCEPT; \
           iptables -D FORWARD -o wg0 -j ACCEPT
```

### Enable IP Forwarding (required for NAT/routing)

```bash
# Enable immediately (not persistent)
sudo sysctl -w net.ipv4.ip_forward=1

# Make persistent across reboots
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl -p /etc/sysctl.d/99-wireguard.conf
```

### UFW (if active on the server)

```bash
# Allow the WireGuard UDP port through UFW
sudo ufw allow 51820/udp

# Allow forwarded traffic (edit /etc/default/ufw first)
# Set DEFAULT_FORWARD_POLICY="ACCEPT" in /etc/default/ufw

# Then reload
sudo ufw reload
sudo ufw status
```

### iptables — Useful Diagnostic Commands

```bash
# View NAT table rules
sudo iptables -t nat -L -n -v

# View FORWARD chain
sudo iptables -L FORWARD -n -v
```

---

## 9. Multiple Peers

Each client gets its own `[Peer]` block in the server config and its own key pair.

```bash
# Generate keys for three clients in a loop
for i in 1 2 3; do
    wg genkey | tee client${i}_private.key | wg pubkey > client${i}_public.key
    echo "Client $i public key: $(cat client${i}_public.key)"
done
```

```ini
# /etc/wireguard/wg0.conf — Server with three clients

[Interface]
Address    = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>
PostUp     = iptables -t nat -A POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE
PostDown   = iptables -t nat -D POSTROUTING -s 10.0.0.0/24 -o eth0 -j MASQUERADE

[Peer]
# Client 1 — laptop
PublicKey  = <CLIENT1_PUBLIC_KEY>
AllowedIPs = 10.0.0.2/32

[Peer]
# Client 2 — phone
PublicKey  = <CLIENT2_PUBLIC_KEY>
AllowedIPs = 10.0.0.3/32

[Peer]
# Client 3 — desktop
PublicKey  = <CLIENT3_PUBLIC_KEY>
AllowedIPs = 10.0.0.4/32
```

### Reload Config Without Downtime

```bash
# Sync the running interface with the updated config file
sudo wg syncconf wg0 <(sudo wg-quick strip wg0)
```

`wg syncconf` applies changes to `[Peer]` sections without tearing down the interface or disrupting active sessions.

---

## 10. Common Gotchas

### Private Key File Permissions

```bash
# Symptom: "Warning: /etc/wireguard/wg0.conf is world accessible"
# Fix: restrict permissions
sudo chmod 600 /etc/wireguard/wg0.conf
sudo chmod 600 /etc/wireguard/server_private.key
```

WireGuard refuses to use keys readable by other users. Always `chmod 600` before running `wg-quick up`.

---

### UFW Blocking UDP Port 51820

```bash
# Check whether UFW is active
sudo ufw status verbose

# Open the WireGuard port
sudo ufw allow 51820/udp

# Also check that DEFAULT_FORWARD_POLICY in /etc/default/ufw is ACCEPT, not DROP
grep DEFAULT_FORWARD_POLICY /etc/default/ufw

# Edit and reload if needed
sudo sed -i 's/DEFAULT_FORWARD_POLICY="DROP"/DEFAULT_FORWARD_POLICY="ACCEPT"/' /etc/default/ufw
sudo ufw reload
```

---

### IP Forwarding Not Enabled

```bash
# Symptom: clients connect but cannot reach the internet or other hosts
# Check current value (1 = enabled, 0 = disabled)
cat /proc/sys/net/ipv4/ip_forward

# Enable immediately
sudo sysctl -w net.ipv4.ip_forward=1

# Make permanent
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

---

### Handshake Never Completes

| Cause | Check | Fix |
|---|---|---|
| Wrong public key in config | `sudo wg show` → verify keys match | Regenerate and re-paste the correct key |
| Server UDP port blocked | `sudo ufw status` / cloud security group | Open port 51820/udp |
| Client clock skew | `timedatectl status` | Sync with NTP: `sudo timedatectl set-ntp true` |
| Wrong `Endpoint` IP | `ping <server-public-ip>` | Correct the IP/hostname in client config |
| Missing `AllowedIPs` | `sudo wg show` | Add the peer's VPN IP to `AllowedIPs` |

---

### Peer Loses Connection After NAT Timeout

```ini
# Add to the [Peer] block on the client side
PersistentKeepalive = 25
```

Sends a keepalive packet every 25 seconds, preventing NAT mappings from expiring. Use only on clients behind NAT; unnecessary on servers.

---

### Interface Already Exists on `wg-quick up`

```bash
# Symptom: "RTNETLINK answers: File exists"
# Fix: bring down first
sudo wg-quick down wg0
sudo wg-quick up wg0
```
