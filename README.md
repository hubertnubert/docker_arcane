# Arcane Docker Compose Setup

A ready-to-use Docker Compose setup for deploying [Arcane](https://github.com/getarcaneapp/arcane) backed by a PostgreSQL 17 database.

## Prerequisites

* [Docker](https://docker.com)
* [Docker Compose](https://docker.com) (v2+)

## Quick Start

1. **Clone this repository**
   ```bash
   git clone https://github.com/hubertnubert/docker_arcane.git
   cd docker_arcane
   ```

2. **Create host directories**
   Create the required directories on your host and assign ownership to match the `PUID`/`PGID` (`1000:1000`) configured in `docker-compose.yml`:
   ```bash
   sudo mkdir -p /opt/arcane/{projects,builds,backups}
   sudo chown -R 1000:1000 /opt/arcane
   ```

3. **Create your `.env` file**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables**
   Generate secure keys for the encryption key and database password:
   ```bash
   openssl rand -hex 32
   ```
   Open `.env` and set your variables:
   ```env
   ARCANE_ENCRYPTION_KEY=<your-generated-encryption-key>
   DB_NAME=arcane
   DB_USER=arcane_user
   DB_PASSWORD=<your-generated-password>
   ```
   > **Note:** Avoid special characters such as `@`, `:`, `/`, or `#` in `DB_PASSWORD` as they can break the PostgreSQL connection URI. Using `openssl rand -hex 32` ensures safe alphanumeric credentials.

5. **Start the stack**
   ```bash
   docker compose up -d
   ```

6. **Access Arcane**
   Open `http://localhost:3552` (or `http://<your-server-ip>:3552`) in your browser.

## Configuration Details

| Service | Image | Purpose |
| :--- | :--- | :--- |
| `arcane` | `ghcr.io/getarcaneapp/manager:latest` | Arcane Docker management UI & engine (exposed on port `3552`) |
| `postgres` | `postgres:17-alpine` | PostgreSQL 17 database instance |

### Persistent Volumes & Bind Mounts
* `arcane-data`: Named volume storing core application data (`/app/data`).
* `postgres-data`: Named volume storing PostgreSQL database files (`/var/lib/postgresql/data`).
* `/opt/arcane/projects`: Mapped 1:1 to `/opt/arcane/projects` so Docker resolves host bind mounts for managed stacks accurately.
* `/opt/arcane/builds`: Mounted to `/builds` for build workspaces.
* `/opt/arcane/backups`: Mounted to `/backups` for storing backups.

## Management Commands

* **View logs:**
  ```bash
  docker compose logs -f
  ```
* **Update to the latest version:**
  ```bash
  docker compose pull
  docker compose up -d
  ```
* **Stop the stack:**
  ```bash
  docker compose down
  ```

## Security & Reverse Proxy Note

Because Arcane mounts `/var/run/docker.sock`, it effectively has root-level access to your Docker host. By default, Arcane binds to `0.0.0.0:3552`. If you run a reverse proxy (such as Traefik, Nginx, or Caddy) on the same host, restrict the port binding in `docker-compose.yml` to localhost and update `ARCANE_APP_URL` to your domain:

```yaml
ports:
  - "127.0.0.1:3552:3552"
```

## License

This configuration template is provided under the MIT License. Arcane itself is licensed under the [BSD 3-Clause License](https://github.com/getarcaneapp/arcane).