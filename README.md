# WAHA for FleetCart

This directory owns the WAHA container configuration and persistent WhatsApp session. FleetCart stays in the sibling `fleetcart` directory and calls the local API at `http://127.0.0.1:3001`.

## Local commands

Run from this directory:

```sh
docker compose up -d
docker compose ps
docker compose down
```

`.env` contains the local WAHA API key and image tag. Keep it private. `.sessions/` contains WhatsApp linked-device credentials. The container only listens on `127.0.0.1`.

The local Apple Silicon image is `devlikeapro/waha:noweb-arm`. The x86 VPS uses `devlikeapro/waha:noweb` and pairs its own WAHA session.

FleetCart's private `.env` must use the same `WAHA_API_KEY` as `WAHA_PROFILE_API_KEY` and the matching loopback port as `WAHA_PROFILE_BASE_URL`. See `../fleetcart/docs/WAHA_PROFILE_PHOTOS.md` for the Lead migration and sync command.

## AlmaLinux server installation

Keep the checked-out code in `~/public_html/waha`. Store `.env` and `.sessions/` separately in `~/waha`, outside the web document root. The Mac's linked-device session is not copied. Keep the generated key and password private.

### AlmaLinux with rootless Podman

The account's `docker` command may emulate Podman while `docker compose` fails because `podman-compose` is absent. First check that rootless Podman has subordinate UID and GID ranges:

```sh
grep '^immaserilaris:' /etc/subuid /etc/subgid
command -v newuidmap
command -v newgidmap
```

If either range is missing, ask the server administrator to allocate unique ranges of at least 65536 IDs in both files for `immaserilaris`. The administrator must check existing assignments before choosing numbers. After the administrator makes the change, run `podman system migrate` as `immaserilaris`. The error `potentially insufficient UIDs or GIDs available in user namespace ... lchown /etc/gshadow: invalid argument` means the image cannot be extracted until this is fixed.

Once the private `~/waha/.env` exists and Podman can extract images, run the container from the code directory:

```sh
cd ~/public_html/waha
mkdir -p "$HOME/waha/.sessions"
podman run -d --name fleetcart-waha-server --restart=unless-stopped \
  --env-file "$HOME/waha/.env" \
  -p 127.0.0.1:3001:3000 \
  -v "$HOME/waha/.sessions:/app/.sessions:Z" \
  docker.io/devlikeapro/waha:noweb
podman ps --filter name=fleetcart-waha-server
```

The `:Z` suffix lets the container use the private session directory on an SELinux host. The bind remains on server loopback. Rootless Podman restart after a host reboot also depends on the host's user service/linger configuration; verify it separately with the server administrator.

To reach the dashboard from a workstation, create an SSH tunnel such as `ssh -L 3001:127.0.0.1:3001 immaserilaris@server1`, then open `http://127.0.0.1:3001/dashboard` and pair the server's new session.
