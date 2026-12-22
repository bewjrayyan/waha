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

The local Apple Silicon image is `devlikeapro/waha:noweb-arm`. When moving to an x86 VPS, change `WAHA_IMAGE` in `.env` to `devlikeapro/waha:noweb`, create a fresh key if desired, and pair that server's own WAHA session. Put the directory outside the production web document root even though this local copy is under XAMPP `htdocs`.

FleetCart's private `.env` must use the same `WAHA_API_KEY` as `WAHA_PROFILE_API_KEY` and the matching loopback port as `WAHA_PROFILE_BASE_URL`. See `../fleetcart/docs/WAHA_PROFILE_PHOTOS.md` for the Lead migration and sync command.

## AlmaLinux server installation

Use an SSH account with permission to run Docker and Docker Compose. Keep WAHA in `~/waha`, beside `~/public_html`, because `.env` and `.sessions/` contain credentials. The server uses an x86 image and fresh secrets; the Mac's linked-device session is not copied.

```sh
cd ~
git clone https://github.com/bewjrayyan/waha.git waha
cd waha
docker --version
docker compose version
umask 077
mkdir -p .sessions
cat > .env <<EOF
WAHA_IMAGE=devlikeapro/waha:noweb
WAHA_PORT=3001
WHATSAPP_DEFAULT_ENGINE=NOWEB
WAHA_PRINT_QR=false
WAHA_API_KEY=$(openssl rand -hex 32)
WAHA_DASHBOARD_USERNAME=admin
WAHA_DASHBOARD_PASSWORD=$(openssl rand -hex 24)
EOF
chmod 600 .env
docker compose up -d
docker compose ps
```

If `docker --version`, `docker compose version`, or `docker compose up -d` fails due to missing Docker or socket permissions, arrange Docker installation/access through the VPS administrator. Do not expose port 3001 publicly; Compose binds it to `127.0.0.1`. To reach the dashboard from a workstation, create an SSH tunnel such as `ssh -L 3001:127.0.0.1:3001 immaserilaris@server1`, then open `http://127.0.0.1:3001/dashboard` and pair the server's new session. Keep the generated key and password private.

### AlmaLinux with Podman but no Compose provider

The account's `docker` command may emulate Podman while `docker compose` fails because `podman-compose` is absent. Once the private `.env` above exists, run the single WAHA container directly from `~/waha`:

```sh
cd ~/waha
mkdir -p .sessions
podman run -d --name fleetcart-waha-server --restart=unless-stopped \
  --env-file "$PWD/.env" \
  -p 127.0.0.1:3001:3000 \
  -v "$PWD/.sessions:/app/.sessions:Z" \
  docker.io/devlikeapro/waha:noweb
podman ps --filter name=fleetcart-waha-server
```

The `:Z` suffix lets the container use the private session directory on an SELinux host. The bind remains on server loopback. Rootless Podman restart after a host reboot also depends on the host's user service/linger configuration; verify it separately with the server administrator.
