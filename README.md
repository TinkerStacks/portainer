# Portainer

Docker Compose setup for running [Portainer CE](https://www.portainer.io/) as a single, hardened container.

Two files are provided:

| File                          | Use for                                                                                                                                                                                                                                    |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `docker-compose.yml`          | Standard Docker hosts. Includes CPU, memory and PID limits.                                                                                                                                                                                |
| `docker-compose.edge.yml` | Optional override that publishes the Edge Agent tunnel port `8000`. |
| `docker-compose.synology.yml` | Override for Synology NAS (Container Manager). Use it together with `docker-compose.yml`. It mounts Synology's Docker volumes directory and removes resource limits and `start_interval`, which Synology's Docker version doesn't support. |

## Requirements

- Docker Engine with Compose v2
- Synology only: Container Manager with Compose support

## Quick start

```sh
# Optional: copy the example settings and adjust them
cp .env.example .env

# Standard host
docker compose up -d

# Synology
docker compose -f docker-compose.yml -f docker-compose.synology.yml up -d
```

Then open the UI at <https://127.0.0.1:9443> and create the admin user. Portainer's initial setup window times out after a few minutes; if it does, restart the container with `docker compose restart`.

## Accessing the UI

The web UI (port `9443`) is bound to `127.0.0.1` only, so it isn't reachable from the network. To reach it from another machine, either put it behind a reverse proxy on the host or use an SSH tunnel:

```sh
ssh -L 9443:127.0.0.1:9443 user@docker-host
# then browse to https://127.0.0.1:9443
```

Portainer uses a self-signed certificate by default, so expect a browser warning.

Port `8000` (Edge Agent tunnel) is not published by default. If you use Edge Agents, add the override: `docker compose -f docker-compose.yml -f docker-compose.edge.yml up -d`; it binds to `PORTAINER_TUNNEL_BIND` (default all addresses).

## Configuration

All settings are optional. Put overrides in `.env` next to the compose files; start from `.env.example`. `.env` is git-ignored, so local values stay out of the repo.

The **Default** column is what the compose files use when a variable is unset; `.env.example` lists the same values.

| Variable                       | Default                    | Description                                              |
|--------------------------------|----------------------------|----------------------------------------------------------|
| `TZ`                           | `Europe/Athens`            | Container timezone.                                      |
| `PORTAINER_TUNNEL_BIND`        | `0.0.0.0`                  | Host address for the Edge Agent port `8000` (only with `docker-compose.edge.yml`). |
| `PORTAINER_CPU_LIMIT`          | `1.0`                      | CPU limit (standard compose file only).                  |
| `PORTAINER_MEMORY_LIMIT`       | `512M`                     | Memory limit (standard compose file only).               |
| `PORTAINER_MEMORY_RESERVATION` | `128M`                     | Memory reservation (standard compose file only).         |
| `PORTAINER_PIDS_LIMIT`         | `200`                      | Max processes (standard compose file only).              |
| `SYNOLOGY_DOCKER_VOLUMES`      | `/volume1/@docker/volumes` | Synology's Docker volumes path (Synology override only). |

## What's included

- **Hardening:** `no-new-privileges`, `init` for signal handling and zombie reaping, UI bound to localhost.
- **Health check:** polls `/api/system/status` every 30s.
- **Log rotation:** JSON logs capped at 5 × 10 MB, compressed.
- **Persistence:** Portainer data lives in the named volume `portainer`; the network is also named `portainer`.

## Common tasks

```sh
# Upgrade (after merging a Dependabot update)
docker compose pull && docker compose up -d

# Logs
docker compose logs -f portainer

# Health status
docker inspect --format '{{.State.Health.Status}}' portainer

# Back up the data volume
docker run --rm -v portainer:/data -v "$PWD":/backup alpine \
  tar czf /backup/portainer-data-$(date +%F).tar.gz -C /data .
```

On Synology, add `-f docker-compose.yml -f docker-compose.synology.yml` to the `docker compose` commands.

## Security


Portainer mounts `/var/run/docker.sock`, which gives it root-equivalent control over the host. Keep the UI off the public internet and use a strong admin password.

## IPv6

The network is dual-stack: containers get a private (ULA) IPv6 address next to their IPv4 one, so they can reach IPv6 hosts. The range is `NETWORK_SUBNET_V6` (default `fd00:102::/64`); it must not overlap your other Docker networks (the subnet table is in the top-level README). Docker needs IPv6 firewalling for this (`ip6tables`, on by default in current releases; otherwise set `"ip6tables": true` in `/etc/docker/daemon.json`). The IPv4 range is `NETWORK_SUBNET_V4` (default `10.110.2.0/24`).

The web UI (`9443`) listens on `127.0.0.1` and `[::1]`. The Edge tunnel port `8000` is not published unless you add `docker-compose.edge.yml`; then it is on IPv4 (`PORTAINER_TUNNEL_BIND`, default all addresses) and IPv6 (`PORTAINER_TUNNEL_BIND_V6`, default all addresses).

## Updates

Image tags are pinned in `docker-compose.yml`. [Dependabot](.github/dependabot.yml) checks them weekly and opens a pull request for each new version. After merging one, run:

```sh
docker compose pull && docker compose up -d
```
