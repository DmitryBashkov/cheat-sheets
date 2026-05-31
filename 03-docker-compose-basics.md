# Docker Compose Basics

A quick reference for working with Docker Compose (v2 CLI: `docker compose`).

---

## File Structure

```yaml
# docker-compose.yml
services:
  app:
    image: myapp:latest           # use existing image
    build: .                      # or build from Dockerfile in current dir
    container_name: myapp-1       # explicit container name
    restart: unless-stopped       # restart policy
    ports:
      - "8080:8080"               # host:container
    environment:
      - APP_ENV=production
    env_file:
      - .env                      # load variables from file
    volumes:
      - app-data:/data            # named volume
      - ./config:/app/config      # bind mount
    networks:
      - backend
    depends_on:
      - db

  db:
    image: postgres:16
    container_name: postgres-1
    restart: unless-stopped
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend

volumes:
  app-data:
  pg-data:

networks:
  backend:
    driver: bridge
```

---

## Core Commands

### Start / Stop

```bash
docker compose up -d              # start all services in background
docker compose up -d --build      # rebuild images before starting
docker compose down               # stop and remove containers
docker compose down -v            # also remove volumes
docker compose stop               # stop without removing
docker compose start              # start stopped containers
docker compose restart            # restart all services
docker compose restart app        # restart specific service
```

### Status & Logs

```bash
docker compose ps                 # list running services
docker compose ps -a              # include stopped services
docker compose logs               # logs from all services
docker compose logs -f            # follow (tail) logs
docker compose logs -f app        # follow logs for one service
docker compose logs --tail=50 app # last 50 lines
```

### Execute & Inspect

```bash
docker compose exec app bash      # shell into running container
docker compose exec db psql -U user -d mydb  # run command in container
docker compose top                # show running processes
```

### Build

```bash
docker compose build              # build all images
docker compose build app          # build specific service
docker compose pull               # pull latest images
```

---

## Container Naming

```yaml
container_name: myservice-1       # fixed name, easier to reference
```

Without `container_name`, Docker generates: `<project>-<service>-<index>`.  
Project name defaults to the directory name, or override with:

```bash
docker compose -p myproject up -d
```

---

## Restart Policies

| Policy | Behavior |
|--------|----------|
| `no` | Never restart (default) |
| `always` | Always restart |
| `on-failure` | Restart only on non-zero exit |
| `unless-stopped` | Restart unless manually stopped |

---

## Volumes

```bash
docker volume ls                  # list all volumes
docker volume inspect pg-data     # inspect volume details
docker volume rm pg-data          # remove a volume
docker volume prune               # remove all unused volumes
```

Named volumes persist data between `docker compose down` / `up`.  
Bind mounts (`./local:/container`) sync a host directory directly.

---

## Networks

```bash
docker network ls                 # list networks
docker network inspect backend    # inspect a network
```

Services on the same network can reach each other by **service name** as hostname:

```bash
# from inside 'app' container:
psql -h db -U user -d mydb       # 'db' resolves to the db container
```

---

## Environment Variables

```bash
# .env file (auto-loaded by docker compose)
POSTGRES_PASSWORD=secret
APP_PORT=8080

# reference in docker-compose.yml
ports:
  - "${APP_PORT}:8080"
```

```bash
docker compose config             # print resolved compose file (with substituted vars)
```

---

## Useful One-liners

```bash
# Remove all stopped containers, unused images, networks, build cache
docker system prune -f

# Also remove volumes
docker system prune -f --volumes

# Show disk usage by Docker
docker system df

# Force recreate containers (apply config changes)
docker compose up -d --force-recreate

# Scale a service
docker compose up -d --scale app=3
```

---

## Common Gotchas

- **Port already in use** — another process or container is using the host port. Check with `ss -ltnp | grep <port>`.
- **Changes not applied** — run `docker compose up -d --force-recreate` or `--build` if image changed.
- **Volume data persists after `down`** — use `down -v` to also delete volumes.
- **Container can't reach another** — make sure both services are on the same named network.
