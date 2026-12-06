# Install and update

For a 64-bit Linux server (amd64 or arm64) with systemd, and root or sudo. For Docker, see
[Docker and Dokploy](Docker-and-Dokploy).

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/YCR17/Ayana/main/install.sh | sh
```

The installer downloads the newest release and checks it against its SHA-256 sum (if there is no
release, it builds Ayana from source instead). Then it:

- puts the program in `/usr/local/bin/ayana` (and `ayana-cli`),
- creates a system user `ayana` and a service, `ayana.service`, that runs as that user,
- keeps the data (database, certificates, the local CA) in `/var/lib/ayana`,
- leaves a command, `ayana-update`, for later.

At the end it prints the dashboard's address, port **9090** by default. Open it and **create the
first account straight away**: until you do, whoever opens the dashboard first can.

Options go after `sh -s --`:

```bash
# HTTPS with automatic certificates (ports 80 and 443 must reach this server)
curl -fsSL https://raw.githubusercontent.com/YCR17/Ayana/main/install.sh | sh -s -- --acme-email you@example.com
```

| Option | What it does |
| :--- | :--- |
| `--acme-email EMAIL` | Turns on HTTPS with Let's Encrypt and ZeroSSL certificates |
| `--https`, `--no-https` | HTTPS on or off (off is the default, right behind a proxy that does HTTPS) |
| `--http-port N`, `--https-port N` | Where visitors connect (default 80 and 443) |
| `--admin-port N` | The dashboard and its API (default 9090) |
| `--admin-bind ADDR` | Where the dashboard listens: `0.0.0.0` (default, every address) or `127.0.0.1` (this machine only; reach it over an SSH tunnel) |
| `--public-ip LIST` | This server's public address(es), for the DNS records the dashboard shows |
| `--trusted-proxies LIST` | Proxies whose `X-Forwarded-*` and `CF-*` headers are believed |
| `--demo` | Sample backends and sample sites in an empty database |
| `--mode docker` | Use Docker instead of systemd |
| `--version v1.2.3` | Install that release instead of the newest |
| `--dir PATH`, `--data-dir PATH` | Where the installer keeps its files, and where the data goes |

`--help` lists every option. The installer remembers your options in `/etc/ayana/install.conf`,
so later runs keep them.

### After installing

1. Open the dashboard and create the first account.
2. Point your domains (DNS A/AAAA records) at the server and add them as sites.
3. Open the ports in the firewall: 80 for visitors, 443 with HTTPS, and 9090 for the dashboard
   if it listens beyond this machine. The installer prints the exact commands for `ufw` and
   `firewalld` when either is on.

The dashboard is plain HTTP on port 9090. Put HTTPS in front of it (a domain through Ayana
itself, Traefik or cloudflared) or use `--admin-bind 127.0.0.1` with an SSH tunnel:

```bash
ssh -L 9090:127.0.0.1:9090 you@your-server    # then open http://127.0.0.1:9090
```

## Commands

The installer leaves one command behind, `ayana-update`. It runs the installer again with the
options you give it, so it updates, changes settings and removes Ayana.

| Command | What it does |
| :--- | :--- |
| `sudo ayana-update --check` | Says whether a newer version exists. Changes nothing |
| `sudo ayana-update` | Updates to the newest release, keeping your settings |
| `sudo ayana-update --version v1.2.3` | Installs that release (an older one too) |
| `sudo ayana-update --rebuild` | Installs again even if this version is already there |
| `sudo ayana-update --acme-email you@example.com` | Changes a setting, here turning on HTTPS. Every option above works this way |
| `sudo ayana-update --uninstall` | Removes Ayana and keeps its data and settings |
| `sudo ayana-update --uninstall --purge` | Removes Ayana and deletes the data too (asks first; `--yes` skips the question) |
| `ayana version` | The installed version |
| `sudo systemctl status ayana` | Whether it is running (`restart`, `stop` and `start` work too) |
| `sudo journalctl -u ayana -f` | The log |

## Updating

```bash
sudo ayana-update --check
sudo ayana-update
```

An update:

1. downloads the new version and checks its checksum,
2. stops Ayana for a few seconds,
3. copies the database to `/var/lib/ayana/backups` (the three newest copies are kept),
4. switches to the new version and starts it,
5. **puts the previous version back** if the new one does not start, and says so.

Your settings, sites and accounts stay as they are. If a newer version changed the database and
you go back to an older one, copy the database from `backups/` back over `ayana.db`.

Running the installer's `curl ... | sh` again does the same as `ayana-update`.

### Moving from an install with a separate dashboard

Before 0.1 the dashboard was a second service (`ayana-dashboard`, on Node.js, port 3000). The
installer removes it on the first update and keeps the address people used: the dashboard and
the API are one address now. If something calls the old API address (`127.0.0.1:9090`), point it
at the new one.

## Where things are

| What | Where |
| :--- | :--- |
| The program | `/usr/local/bin/ayana`, `/usr/local/bin/ayana-cli` |
| Settings the installer writes | `/etc/ayana/ayana.env` (rewritten on every run) |
| Settings of your own | `/etc/ayana/local.env` (never touched; restart after a change) |
| What the installer remembers | `/etc/ayana/install.conf` |
| Database, certificates, local CA | `/var/lib/ayana` |
| Database copies from updates | `/var/lib/ayana/backups` |
| The service | `/etc/systemd/system/ayana.service` |

## Problems

**Port already in use.** The installer names the port and the option to change it, for example
`--http-port 8080`. See what holds a port with `sudo ss -ltnp 'sport = :80'`.

**It did not start after an update.** The installer prints the log, restores the previous version
and says which database copy was made. The log is also `sudo journalctl -u ayana -e`.

**The sign-in page says it can't reach the edge.** The service is stopped or a proxy in front is
not passing `/v1` (WebSockets included). Check `sudo systemctl status ayana`.

**A build from source runs out of memory.** Only when there is no release for your version: add
swap and run the installer again.

## Releases

Pushing a tag such as `v1.2.3` builds Ayana for Linux, macOS and Windows and publishes it:
https://github.com/YCR17/Ayana/releases. The installer reads the newest one.

### Checking a download by hand

Every file (`ayana_linux_amd64.tar.gz`, `ayana_windows_amd64.zip`, ...) has a checksum file next
to it (`ayana_linux_amd64.tar.gz.sha256`), and `SHA256SUMS` lists them all. Put the file and its
checksum file in one folder:

```bash
sha256sum -c ayana_linux_amd64.tar.gz.sha256          # Linux
shasum -a 256 -c ayana_darwin_arm64.tar.gz.sha256     # macOS
```

```powershell
# Windows: the two hashes must be the same
(Get-FileHash .\ayana_windows_amd64.zip -Algorithm SHA256).Hash
(Get-Content .\ayana_windows_amd64.zip.sha256).Split(' ')[0]
```

The installer does this check itself before it installs anything.
