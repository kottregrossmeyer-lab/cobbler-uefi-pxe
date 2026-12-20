# Add a web frontend

The CLI is enough to build the stack. If you want a browser UI for distros, profiles, and systems, use Cobbler's official web UI instead of writing one.

Upstream: <https://github.com/cobbler/cobbler-web> (Angular, MIT).

This page assumes the stack from the [README](../README.md) is already running, including the Debian fix in [debian-dual-nic.md](debian-dual-nic.md).

## What it is

`cobbler-web` is a static Angular app. It runs in the browser and calls the Cobbler API directly. It has no backend of its own and stores nothing on the server.

That matters for two reasons:

- The browser must be able to reach the Cobbler API URL you configure.
- If the UI and the API are on different origins, Cobbler must send CORS headers. The simplest way to avoid that is to serve both under the same hostname through one reverse proxy.

## The only file you write

The upstream image ships everything except one config file. You create `app-config.json` and mount it at `/config/app-config.json`:

```json
{
  "cobblerUrls": ["https://pxe-web.example.com/cobbler_api"]
}
```

`cobblerUrls` is a list, so you can point one UI at more than one Cobbler server. A plain string is password login. An object adds `authMode` / `ssoLoginUrl` for Kerberos, which this guide does not cover.

The URL must be the API root, not the web UI root. In the container stack it is usually `http://<seed-server>/cobbler_api` behind Traefik; put your TLS terminator in front and use `https://.../cobbler_api`.

## Run it

```bash
mkdir -p /opt/cobbler-web
cat > /opt/cobbler-web/app-config.json <<'EOF'
{
  "cobblerUrls": ["https://pxe-web.example.com/cobbler_api"]
}
EOF

docker run -d --name cobbler-web --restart unless-stopped \
  -p 127.0.0.1:8080:8080 \
  -v /opt/cobbler-web/app-config.json:/config/app-config.json:ro \
  ghcr.io/cobbler/cobbler-web:main
```

The container listens on 8080 as UID 101. Keep the published port on loopback and put your reverse proxy in front.

Pin the image tag or digest for repeatable deployments. `main` moves.

## Reverse proxy

The least fragile setup is a dedicated hostname with the UI at `/` and the API at `/cobbler_api` on the same origin. Then the browser never makes a cross-origin request.

```nginx
server {
    listen 443 ssl;
    server_name pxe-web.example.com;

    ssl_certificate     /etc/ssl/pxe-web.crt;
    ssl_certificate_key /etc/ssl/pxe-web.key;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /cobbler_api {
        proxy_pass http://127.0.0.1:80/cobbler_api;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

If your proxy terminates TLS and forwards plain HTTP to the container, set:

```bash
-e COBBLER_WEB_ABSOLUTE_REDIRECT=off
```

Otherwise nginx may redirect the browser to `http://...:8080/...` after login.

If you must serve the UI under a subpath, set `COBBLER_WEB_BASE_PATH=/cobbler_web` and proxy the subpath without stripping it. The upstream deployment doc covers the details.

## Login and API access

`cobbler-web` logs in with Cobbler API credentials. The container stack's default API user is created during the stack setup; change the password before exposing the UI. Do not reuse the Cobbler API account for the host root password.

If the API is reachable but the UI shows a network error, check:

1. The URL in `app-config.json` ends in `/cobbler_api`.
2. The browser can open that URL directly.
3. The Cobbler API is sending CORS headers, or the UI and API share an origin.
4. The TLS certificate is trusted by the browser.

## What it does not do

`cobbler-web` manages Cobbler objects: distros, profiles, systems, and the boot menu. It does not replace the portal layer. It has no per-host password vault, no deployment state machine, and no install progress.

If you need those, keep the portal (or call the Cobbler API from your own service) and use `cobbler-web` only for object management. The two can share the same Cobbler backend; they do not need to share a database.

## Security

- Treat the UI as an admin surface. Put it behind a VPN, an identity-aware proxy, or at least a strong password and TLS.
- The API credentials live in the browser session. Do not expose the UI on a public network without TLS.
- Keep the Cobbler XML-RPC port 25151 on loopback. The only public API path should be the one your reverse proxy exposes.
- The UI is client-side. Blocking it does not block the API; secure the API separately.

## Upstream references

- Repository: <https://github.com/cobbler/cobbler-web>
- Deployment notes: <https://github.com/cobbler/cobbler-web/blob/main/docs-additonal/deployment.md>
- Configuration file: `/config/app-config.json` in the container, documented in the deployment notes above.
