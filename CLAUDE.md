# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is an Odoo 18 learning environment running via Docker Compose. Custom modules are developed in `addons/` and mounted into the Odoo container at `/mnt/extra-addons`.

## Initial Setup

The `odoo_pg_pass` file is not tracked by git and must be created manually before starting services:

```bash
echo "your_password" > odoo_pg_pass
```

After starting services, create a database at **http://localhost:8070/web/database/manager** using the `admin_passwd` from `config/odoo.conf` as the master password.

To enable PDF styling (required for `wkhtmltopdf` to load CSS/logos), add a system parameter via **Settings → Technical → Parameters → System Parameters** (enable developer mode with `?debug=1`):

| Key | Value |
|---|---|
| `report.url` | `http://localhost:8069` |

## Common Commands

```bash
# Start all services
docker compose up -d

# Stop all services (preserves data volumes)
docker compose down

# Stop and delete all data (wipes the database)
docker compose down -v

# View Odoo logs
docker compose logs -f web

# Restart Odoo after Python file changes
docker compose restart web

# Upgrade a specific module (use after XML/CSV-only changes)
docker compose exec web odoo -u <module_name> --stop-after-init
```

## Custom Addon Development

Place custom modules in `addons/`. Each module requires at minimum:
- `__manifest__.py` — module metadata (name, version, depends, data files)
- `__init__.py` — Python package init

After creating a new module, update the app list in the Odoo UI (**Apps → Update App List**) and install from there.

**When to restart vs. upgrade:**
- Modified Python files → `docker compose restart web`
- Modified XML/CSV only → `docker compose exec web odoo -u <module_name> --stop-after-init`

## Configuration

- Odoo config: `config/odoo.conf`
- `odoo_pg_pass` — plain-text file with the DB password, used as a Docker secret (not in git)
- DB user: `odoo`, DB name: `postgres` (internal container name), port mapped to host via Docker
- Odoo host port: `8070` → container port `8069`
- Extra addons path inside the container: `/mnt/extra-addons`

## Architecture

Two Docker services defined in `docker-compose.yml`:
- **`web`** — Odoo 18 (`odoo:18`), mounts `./addons` and `./config`
- **`db`** — PostgreSQL 15, data persisted in `odoo-db-data` named volume

See `docs/` for known issues and troubleshooting notes.
