# Nginx Proxy Manager (NPM) via Docker

A web UI for managing Nginx reverse proxy hosts, SSL certificates (Let's Encrypt), access lists, and custom locations — no manual Nginx config required.

---

## What is Nginx Proxy Manager?

Nginx Proxy Manager is a Docker-based reverse proxy with a web GUI built on top of Nginx. It lets you route traffic from a single public IP to multiple backend services using domain names, issue and renew Let's Encrypt SSL certificates automatically, enforce HTTPS and HSTS, restrict access via IP whitelists or basic auth, and inject custom Nginx directives — all without editing config files by hand. It is ideal for self-hosted homelab setups and small-to-medium production environments where you want a low-maintenance proxy layer.

---

## Docker Compose Setup

Full annotated `docker-compose.yml` for NPM with a MariaDB backend:

```yaml
version: "3.8"

services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - "80:80"       # HTTP — must be free on the host
      - "443:443"     # HTTPS — must be free on the host
      - "81:81"       # NPM web UI
    environment:
      DB_MYSQL_HOST: "npm-db"
      DB_MYSQL_PORT: 3306
      DB_MYSQL_USER: "npm"
      DB_MYSQL_PASSWORD: "npm_password"   # change this
      DB_MYSQL_NAME: "npm"
    volumes:
      - npm_data:/data               # proxy host configs, access lists, settings
      - npm_letsencrypt:/etc/letsencrypt  # SSL certificates
    depends_on:
      - npm-db
    networks:
      - npm_net

  npm-db:
    image: mariadb:10.11
    container_name: npm-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: "root_password"  # change this
      MYSQL_DATABASE: "npm"
      MYSQL_USER: "npm"
      MYSQL_PASSWORD: "npm_password"        # must match npm service above
    volumes:
      - npm_db_data:/var/lib/mysql
    networks:
      - npm_net

volumes:
  npm_data:
  npm_letsencrypt:
  npm_db_data:

networks:
  npm_net:
    driver: bridge
```

**Start the stack:**

```bash
docker compose up -d
```

**Verify containers are running:**

```bash
docker compose ps
```

---

## Default Credentials and First Login

1. Open the NPM UI in your browser: `http://<host-ip>:81`
2. Log in with the default credentials:

| Field    | Default value         |
|----------|-----------------------|
| Email    | `admin@example.com`   |
| Password | `changeme`            |

3. You are immediately prompted to set a new email address and password. **Do this before exposing port 81 to the internet.**
4. Optionally lock down port 81 to a VPN/LAN IP using a firewall rule after initial setup.

---

## Adding a Proxy Host

Navigate to **Hosts → Proxy Hosts → Add Proxy Host**.

### Details Tab

| Field                   | Description                                                                 | Example                  |
|-------------------------|-----------------------------------------------------------------------------|--------------------------|
| Domain Names            | One or more FQDNs that NPM will accept traffic for                          | `app.example.com`        |
| Scheme                  | Protocol used to talk to the backend (`http` or `https`)                    | `http`                   |
| Forward Hostname / IP   | Backend hostname (Docker service name if on same network) or IP             | `192.168.1.50` or `app`  |
| Forward Port            | Port the backend service listens on                                         | `3000`                   |
| Cache Assets            | Enable Nginx static asset caching (optional)                                | off by default           |
| Block Common Exploits   | Adds basic WAF rules to the Nginx config                                    | recommended on           |
| Websockets Support      | Adds `Upgrade` and `Connection` headers for WebSocket proxying              | enable if needed         |

### Access List Tab

Assign an access list (basic auth or IP whitelist) — see [Access Lists](#access-lists) section.

### SSL Tab

Configure certificate issuance — see [SSL with Let's Encrypt](#ssl-with-lets-encrypt) section.

### Advanced Tab

Paste raw Nginx directives that are injected into the `location /` block — see [Custom Locations / Advanced Config](#custom-locations--advanced-config).

**Save** the host. NPM writes and reloads the Nginx config automatically.

---

## SSL with Let's Encrypt

### Issuing a Certificate via the UI

1. Open the proxy host → **SSL** tab.
2. Select **Request a new SSL certificate**.
3. Enable **Force SSL** to redirect all HTTP traffic to HTTPS.
4. Enable **HTTP/2 Support** for performance (recommended).
5. Enable **HSTS** if you want browsers to cache the HTTPS upgrade (sets `Strict-Transport-Security` header).
6. Enter your email address for Let's Encrypt expiry notifications.
7. Agree to the Let's Encrypt ToS → **Save**.

NPM uses the **HTTP-01** challenge by default (port 80 must be publicly reachable and DNS must already point to the server).

### DNS Challenge (Wildcard Certificates)

For wildcard certs (`*.example.com`) or servers not reachable on port 80, use a DNS challenge:

1. Go to **SSL Certificates → Add SSL Certificate → Let's Encrypt**.
2. Enter `*.example.com` as the domain.
3. Enable **Use a DNS Challenge**.
4. Select your DNS provider (Cloudflare, Route 53, etc.) and supply the API token.
5. NPM creates a `_acme-challenge` TXT record automatically and issues the certificate.

### Certificate Renewal

Let's Encrypt certificates expire after 90 days. NPM auto-renews them — no manual action required. Check renewal status under **SSL Certificates**.

---

## Access Lists

Access lists restrict who can reach a proxy host. Assign one per host on the **Access List** tab.

### Creating an Access List

Navigate to **Access Lists → Add Access List**.

#### Basic Auth

Add username/password pairs in the **Authorization** tab:

| Username | Password (plaintext, stored hashed) |
|----------|--------------------------------------|
| `alice`  | `s3cr3t`                             |

NPM hashes the password with bcrypt before storing it.

#### IP Whitelist / Blacklist

In the **Access** tab:

```
# Allow only specific CIDRs
allow 192.168.1.0/24;
allow 10.0.0.0/8;
deny  all;
```

Enter each rule as a separate line. Rules are evaluated top-to-bottom.

#### Combining Both

Enable **Satisfy Any** to allow access if *either* the IP is whitelisted *or* valid credentials are supplied. Leave it off to require *both*.

---

## Custom Locations / Advanced Config

### Custom Locations

In the proxy host → **Custom locations** tab you can route sub-paths to different backends:

| Field             | Example value     |
|-------------------|-------------------|
| location          | `/api`            |
| Scheme            | `http`            |
| Forward Host/IP   | `api-service`     |
| Forward Port      | `8080`            |

This generates:

```nginx
location /api {
    proxy_pass http://api-service:8080;
}
```

### Advanced Nginx Config Snippets

Paste raw directives in the **Advanced** tab of a proxy host. They are injected inside the `server {}` block.

**Add custom headers:**

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

**Increase proxy timeouts for long-running requests:**

```nginx
proxy_connect_timeout 600s;
proxy_send_timeout    600s;
proxy_read_timeout    600s;
```

**Limit request body size (e.g. for file upload services):**

```nginx
client_max_body_size 100m;
```

**Rate limiting:**

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
limit_req zone=api_limit burst=20 nodelay;
```

---

## Useful File Paths Inside the Container

| Path inside container                        | Contents                                              |
|----------------------------------------------|-------------------------------------------------------|
| `/data/nginx/`                               | Generated Nginx config files for each proxy host      |
| `/data/nginx/proxy_host/`                    | Per-host `.conf` files (read-only reference)          |
| `/data/logs/`                                | NPM application logs                                  |
| `/var/log/nginx/`                            | Nginx access and error logs                           |
| `/etc/letsencrypt/live/<domain>/`            | Active certificates (`fullchain.pem`, `privkey.pem`)  |
| `/etc/letsencrypt/renewal/`                  | Certbot renewal config                                |
| `/data/database.sqlite`                      | SQLite DB (only present when *not* using MariaDB)     |

**Tail Nginx error log in real time:**

```bash
docker exec nginx-proxy-manager tail -f /var/log/nginx/error.log
```

**Tail NPM application log:**

```bash
docker logs -f nginx-proxy-manager
```

**Copy a certificate to the host for use elsewhere:**

```bash
docker cp nginx-proxy-manager:/etc/letsencrypt/live/app.example.com/fullchain.pem ./fullchain.pem
docker cp nginx-proxy-manager:/etc/letsencrypt/live/app.example.com/privkey.pem   ./privkey.pem
```

---

## Upgrading NPM

NPM does not auto-update. Pull the new image and recreate the container — data is preserved in named volumes.

```bash
# Pull the latest image
docker compose pull

# Recreate the container (zero-downtime is not guaranteed during restart)
docker compose up -d --force-recreate npm

# Confirm the new version is running
docker exec nginx-proxy-manager nginx-proxy-manager --version 2>/dev/null || \
  docker inspect nginx-proxy-manager | grep -i image
```

**Check the changelog before upgrading** — NPM occasionally has breaking DB migrations:
`https://github.com/NginxProxyManager/nginx-proxy-manager/releases`

To pin a specific version instead of `latest`:

```yaml
image: jc21/nginx-proxy-manager:2.11.3
```

---

## Common Gotchas

### Ports 80 and 443 Must Be Free on the Host

If another process (Apache, a local Nginx, another Docker container) is already bound to port 80 or 443, NPM will fail to start.

```bash
# Find what is using port 80
sudo ss -tlnp | grep ':80'
sudo lsof -i :80
```

Stop the conflicting service before starting NPM, or remap NPM ports (note: Let's Encrypt HTTP-01 challenge requires public port 80).

### DNS Must Point to Your Server Before Requesting SSL

Let's Encrypt verifies ownership by sending an HTTP request to `http://<your-domain>/.well-known/acme-challenge/`. If DNS does not yet resolve to your server's public IP, certificate issuance will fail with a `connection refused` or `timeout` error. Always verify DNS propagation first:

```bash
dig +short app.example.com
# Must return your server's public IP
```

### Container Networking — Use the Right Hostname

If the backend service is a Docker container on the **same Docker network as NPM**, use the **service name** (not `localhost` or `127.0.0.1`) as the forward hostname.

```yaml
# docker-compose.yml — attach backend to the same network
services:
  myapp:
    image: myapp:latest
    networks:
      - npm_net   # same network as NPM

networks:
  npm_net:
    external: true   # if NPM was started in a separate compose file
```

Then in NPM's proxy host, set:
- Forward Hostname/IP: `myapp`
- Forward Port: `3000`

If the backend is **on the host** (not in Docker), use the host's Docker bridge IP, not `localhost`:

```bash
# Find the host's Docker bridge IP (typically 172.17.0.1)
ip addr show docker0 | grep 'inet '
```

Set the forward hostname to that IP (e.g. `172.17.0.1`) and the correct port.

### Port 81 (Admin UI) Should Not Be Publicly Exposed

Restrict access to the UI using a firewall or bind it to a LAN interface:

```yaml
ports:
  - "127.0.0.1:81:81"   # UI only reachable from localhost / via SSH tunnel
  - "80:80"
  - "443:443"
```

### Let's Encrypt Rate Limits

Let's Encrypt allows **5 duplicate certificate requests per week** per domain. Use the **Staging** environment when testing to avoid hitting limits. NPM does not expose a staging toggle in the UI; use the DNS challenge method and a manual Certbot invocation for staging tests.

### Database Connection Errors on First Start

The NPM container starts faster than MariaDB. If you see `ER_ACCESS_DENIED_ERROR` in the logs on first boot, wait 15–30 seconds and restart only the NPM container:

```bash
docker compose restart npm
```

This is a known race condition; adding a `healthcheck` to the `npm-db` service and a `condition: service_healthy` dependency on `npm` resolves it permanently:

```yaml
npm-db:
  image: mariadb:10.11
  healthcheck:
    test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
    interval: 10s
    timeout: 5s
    retries: 5
    start_period: 30s

npm:
  depends_on:
    npm-db:
      condition: service_healthy
```
