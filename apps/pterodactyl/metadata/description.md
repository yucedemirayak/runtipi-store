# Pterodactyl (Panel + Wings)

This app bundles Pterodactyl Panel and Wings daemon into a single deployment for single-node setups. Everything is pre-configured — just fill in admin credentials and you're ready to go.

- **Panel** — Web interface for managing game servers
- **Wings** — Node daemon that runs game server containers
- **MariaDB** — Dedicated database (built-in)
- **Redis** — Cache and queue backend (built-in)

## Setup

1. Fill in admin email, username, and password in the form.
2. Install the app — everything else is automatic:
   - APP_KEY is generated on first boot
   - Database and Redis are pre-configured
   - A default node and Wings config are created automatically
3. Open the Panel and log in with your admin credentials.

## Creating a game server

1. Go to **Admin → Nodes → Default Node → Allocation**
2. Add an allocation: IP `0.0.0.0`, port as needed (e.g. `25565` for Minecraft)
3. Go to **Admin → Servers → Create Server** and select the allocation
4. Connect to your game server via `<your-ip>:<port>`

## Ports

| Service | Host Port | Container Port |
|---------|-----------|---------------|
| Panel | 8800 (app port) | 80 |
| Wings API | Wings Port (default 8801) | same as host port |
| SFTP | SFTP Port (default 2022) | 2022 |

The Wings and SFTP ports are configurable in the install form — pick free ports if
the defaults are taken on your host. Wings listens on the same port inside the
container as it does on the host, because the node's `daemonListen` value drives
both what Wings binds to and what the browser dials.

**Wings must be reachable from your browser.** The server console, file manager and
backup downloads connect straight from the browser to Wings, not through the Panel.
An internal Docker address is not enough.

**Changing the ports after install** does not update the node. The node is only
created on first boot; afterwards, edit it under **Admin → Nodes → Default Node →
Configuration** and restart Wings so it picks up the new `config.yml`.

## Credentials

Database passwords are generated randomly on first install and stored in the app's
`app.env`. They are kept across updates, so the database stays reachable — but if you
delete the app and reinstall it while keeping the old `db-data` directory, the new
password will not match. Remove `db-data` too, or restore the old `app.env`.

## Security note

Wings needs access to the Docker socket to create game server containers. This is
equivalent to root on the host — only install this app if you trust it with that
level of access.

Game server data lives outside the app data directory, under `/var/lib/pterodactyl`
on the host. Uninstalling the app does not remove it; delete it manually if you want
the disk space back.
