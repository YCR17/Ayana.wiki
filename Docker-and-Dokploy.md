# Docker and Dokploy

One container, `ayana`, with the proxy, the firewall, HTTPS, the API and the dashboard in it. It
joins Docker's `dokploy-network`, so on a Dokploy server it can reach the other apps by name.

## Install with the installer

```bash
curl -fsSL https://raw.githubusercontent.com/YCR17/Ayana/main/install.sh | sh -s -- --mode docker
```

This builds the image from the source on the server, publishes the ports and keeps the data in
the Docker volume `ayana_ayana-data`. Update and remove it with the same command as on a plain
Linux install: `sudo ayana-update`, `sudo ayana-update --check`, `sudo ayana-update --uninstall`
(see [Install and update](Install-and-update)). The log is `sudo docker logs -f ayana-ayana-1`.

## Install by hand

```bash
git clone https://github.com/YCR17/Ayana.git && cd Ayana
cp .env.example .env                    # every setting, with what it does
docker network create dokploy-network   # once; Dokploy already has it
docker compose up -d --build
```

To update: `git pull`, then `docker compose up -d --build`.

## Behind a proxy (the Dokploy way)

By default nothing is published on the host. Traefik or cloudflared reach the container over
`dokploy-network`, and host ports 80 and 443 stay free for Dokploy itself.

| Inside dokploy-network | What | Give it a domain like |
| :--- | :--- | :--- |
| `ayana:80` | Visitors, for every site you add | `shop.example.com`, ... |
| `ayana:9090` | The dashboard and its API | `ayana.example.com` |

The dashboard and the API share one address, so there is no CORS to set up. The live views use
WebSockets: the proxy must pass them on that domain (Traefik does by default).

Then set in `.env`:

- `AYANA_TRUSTED_PROXIES`: the subnet of `dokploy-network` (`docker network inspect
  dokploy-network`), so real visitor IPs from Traefik and Cloudflare are believed.
- `AYANA_PUBLIC_IP`: the server's public address, for the DNS records the dashboard shows.
- Leave `AYANA_HTTPS` empty: the proxy in front does HTTPS.

Open the dashboard's domain and create the first account.

## Straight on the host (no proxy)

In `docker-compose.yml`, uncomment the `ports` block so ports 80 and 443 lead to Ayana, then
either set `AYANA_HTTPS=:443` and `AYANA_ACME_EMAIL` in `.env` for HTTPS with automatic
certificates, or leave `AYANA_HTTPS` empty for plain HTTP. The dashboard is published on
`127.0.0.1:9090` (this machine only) unless `ADMIN_BIND` says otherwise.

To let sites send traffic to services on the Docker host itself, uncomment `extra_hosts` and use
`http://host.docker.internal:PORT`.

## Settings worth knowing

| Setting (`.env`) | What it does |
| :--- | :--- |
| `AYANA_ALIAS` | The name other containers reach Ayana by (default `ayana`) |
| `AYANA_TOKEN` | A master key for the API (`Authorization: Bearer ...`), for scripts. People sign in with accounts instead |
| `AYANA_ACME_EMAIL` | The Let's Encrypt / ZeroSSL account, when `AYANA_HTTPS` is on |
| `AYANA_GEOIP_COUNTRY`, `AYANA_GEOIP_ASN` | DB-IP Lite CSV files (in `GEOIP_DIR` on the host, `/geoip/...` inside) for the country and network filters |
| `AYANA_DEMO` | Sample backends and sample sites in an empty database |
| `AYANA_BUFFER` | Requests kept in memory for the Requests view |

## Coming from the two-container setup

Before 0.1 there were two containers, `ayana` and `ayana-dashboard`. Now there is one. Point the
dashboard's domain at `ayana:9090` instead of `ayana-dashboard:3000`, rebuild, and delete the old
`ayana-dashboard` container. Your data stays in the volume. (`docker compose up -d --remove-orphans`
removes it for you.)
