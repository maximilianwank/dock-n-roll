# :whale2: dock-n-roll

Setup for my "[homelab](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)" with docker containers.

> **⚠️ Note:** This repository contains the setup of my personal homelab. It is tailored to my specific needs and environment. Feel free to use it as inspiration, but you might need to adapt it to your own setup.

## :package: Services

This setup includes the following services:

- **Pi-hole** (port 314) - Network-wide ad blocking
- **Vaultwarden** (port 315) - Self-hosted password manager
- **Odoo** (port 316) - Business management software
- **MeTube** (port 317) - YouTube downloader web UI
- **Radicale** (port 318) - CalDAV/CardDAV server for calendars and contacts
- **Beszel** (port 319) - Server and other clients monitoring
- **Speedtest** (port 320) - Self-hosted internet speed test
- **Forgejo** (port 321) - Self-hosted Git forge (web on 321, SSH on 222)
- **Caddy** - Reverse proxy with automatic HTTPS
- **PostgreSQL** - Database for Odoo

## :construction_worker_man: Setup

1. Clone the repository
2. Copy `.env.template` to `.env`
3. Modify `.env` with your settings (domain, email, passwords)
4. Create the Docker volumes directory: `mkdir -p ~/docker_volumes`
5. Copy `Caddyfile` to the docker volumes: `cp Caddyfile ~/docker_volumes/caddy/`
6. Run `docker compose up -d`

## :information_source: Tips & Tricks

### :arrows_counterclockwise: Updating Containers

To update all containers to their latest images:

```bash
docker compose pull
docker compose up -d
```

To clean up old/unused images afterwards:

```bash
docker image prune -f
```

### :floppy_disk: Backup & Restore

#### Creating Backups

The backup script creates encrypted, compressed archives of your Docker volumes:

```bash
sudo ./scripts/create_backup.sh
```

**Note:** The script requires `sudo` to access all Docker volume files (which are owned by root/container users).

**What it does:**
- Stops all containers
- Creates a `tar.gz` archive of your Docker volumes (excludes MeTube downloads)
- Restarts containers to minimize downtime
- Encrypts the archive with GPG using `BACKUP_PASSWORD` from `.env`
- Saves as `{weekday}.tar.gz.gpg` in your `BACKUP_DIR`

**Automate with cron:**

Add this line to your **root** crontab (`sudo crontab -e`) to run backups daily at 4 AM:

```text
0 4 * * * cd /path/to/dock-n-roll && ./scripts/create_backup.sh
```

#### Restoring Backups

The restore script decrypts and extracts backup archives:

```bash
./scripts/restore_backup.sh /path/to/monday.tar.gz.gpg
```

**What it does:**
- Prompts for the restore destination path (defaults to `./docker_volumes` in the repository root)
- Asks for confirmation before overwriting existing data
- Decrypts the GPG-encrypted backup (prompts for password)
- Extracts the archive to the specified location

**Manual restore steps:**

1. Stop containers (if needed):
   ```bash
   docker compose down
   ```

2. Run the restore script:
   ```bash
   ./scripts/restore_backup.sh monday.tar.gz.gpg
   ```

3. Follow the prompts to enter destination path and password

4. Start containers again:
   ```bash
   docker compose up -d
   ```

### :truck: Caddy

Reload the config file via

```bash
docker exec -it caddy caddy reload -c /etc/caddy/Caddyfile
```

### :hole: Pi-hole

Set the admin password via running

```bash
docker exec -it pihole pihole -a -p
```

on the host.

### :books: Odoo

To generate PDFs, it might be necessary to set the system parameter `report.url` to `http://0.0.0.0:8069`, see [here](https://github.com/odoo/docker/issues/238#issuecomment-457216876).

### :arrow_down: MeTube

MeTube is a web-based YouTube downloader.

**Note:** Downloads are stored in `${DOCKER_VOLUMES}/metube/downloads` and are **excluded** from backups to save space.

### :calendar: Radicale

Radicale is a CalDAV and CardDAV server for calendar and contact synchronization.

**Authentication:** Radicale is protected by HTTP Basic Authentication via Caddy. To set up authentication:

1. Generate a password hash:
   ```bash
   docker run --rm caddy:2 caddy hash-password --plaintext your_password
   ```

2. Add the username and hash to your `.env` file:
   ```
   RADICALE_USER=your_username
   RADICALE_PASSWORD_HASH=JDJhJDE0J... (paste the output from step 1)
   ```

3. Restart Caddy to apply the changes:
   ```bash
   docker compose restart caddy
   ```

### :chart_with_upwards_trend: Beszel

If the Docker container charts are empty or missing, see [this guide](https://beszel.dev/guide/common-issues#docker-container-charts-are-empty-or-missing) for common issues and solutions.

### :octocat: Forgejo

Self-hosted Git forge, reachable at `${DOMAIN}:321`. Web traffic goes through Caddy; Git over SSH connects directly to host port `222`.

**First start:** the data directory must be writable by the UID/GID in `FORGEJO_UID`/`FORGEJO_GID`:

```bash
mkdir -p "$DOCKER_VOLUMES/forgejo"
sudo chown -R "$FORGEJO_UID:$FORGEJO_GID" "$DOCKER_VOLUMES/forgejo"
```

Then open `${DOMAIN}:321` and finish the onboarding form (SQLite is preconfigured; registration is disabled, so create the admin account there).

**Git over SSH:** clone URLs use `ssh://git@${FORGEJO_HOSTNAME}:222/...`. Add the host key fingerprint from the Forgejo admin panel to your client before the first push.

**Upgrades:** Forgejo only supports one major version jump at a time. Renovate is configured to skip major bumps — upgrade manually following the [upgrade guide](https://forgejo.org/docs/latest/admin/upgrade/).
