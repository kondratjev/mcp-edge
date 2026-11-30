# 🛰️ mcp-edge

[![Caddy](https://img.shields.io/badge/Caddy-2.13.1-1F88C0?logo=caddy)](https://caddyserver.com/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![MCP](https://img.shields.io/badge/MCP-2025--06--18-7C3AED)](https://modelcontextprotocol.io/)

Shared HTTPS edge for MCP servers running on one VPS. Caddy terminates TLS and
joins the external `mcp-edge` Docker network. Application containers publish
their own routes through Docker labels; the edge discovers them automatically,
so adding another MCP does not require editing this repository.

One domain, one secret path prefix, any number of MCP containers.

## ✨ What It Does

- 🔐 **TLS for every MCP** — Caddy obtains and renews certificates from one
  `DOMAIN`.
- 🏷️ **Label discovery** — `caddy-docker-proxy` watches Docker labels and
  reloads Caddy when a container starts, stops or changes.
- 🚦 **One secret prefix** — routes look like
  `https://<DOMAIN>/<MCP_SECRET>/<name>/mcp`.
- 🚫 **404 by default** — unknown paths do not fall through to an empty Caddy
  response.
- 🧩 **No per-server proxy config** — each MCP owns its labels; this repository
  stays generic.
- 💾 **Persistent certificates** — `caddy_data` survives rebuilds and image
  upgrades.

## 🚦 Routing

The edge listens on `80` and `443`. A container that joins `mcp-edge` and
declares the labels below gets a route:

| Public URL | Container target |
|---|---|
| `https://<DOMAIN>/<MCP_SECRET>/<name>/mcp` | labeled container on port `8000` |
| `https://<DOMAIN>/<MCP_SECRET>/<name>/healthz` | same container |

Every other path returns `404`. Remote MCP clients cannot send auth headers, so
the secret path is the access control. Guard each URL like a password.

## 🚀 Setup

Point DNS at the VPS, then from your machine:

```bash
git clone https://github.com/kondratjev/mcp-edge.git
cd mcp-edge
cp .env.example .env   # set DOMAIN and MCP_SECRET: openssl rand -hex 24
SYNC_ENV=1 VPS_SSH=user@host VPS_DIR=/opt/mcp-edge ./scripts/deploy.sh
```

The script creates the `mcp-edge` network, clones the repository on the VPS on
first use, and starts Caddy. Deploy or restart application containers after
that; the edge discovers their labels and reloads itself automatically. Routes
can appear later — Caddy keeps running with no routes until a labeled container
joins the network.

Caddy certificates stay in the `caddy_data` volume across rebuilds and image
changes.

## 📦 Deploy

```bash
SYNC_ENV=1 VPS_SSH=user@host VPS_DIR=/opt/mcp-edge ./scripts/deploy.sh
```

Later deploys can omit `SYNC_ENV=1`. The script pushes the current branch,
clones the repository on first use, copies `.env` when requested, and recreates
Caddy.

## ➕ Add an MCP

Attach the new server container to `mcp-edge` with a unique service name,
`PORT=8000`, and these labels:

```yaml
services:
  my-mcp:
    networks:
      - mcp-edge
    expose:
      - "8000"
    environment:
      PORT: "8000"
    labels:
      caddy: "{$$DOMAIN}"
      caddy.handle_path: "/{$$MCP_SECRET}/my-mcp/*"
      caddy.handle_path.0_reverse_proxy: "{{upstreams 8000}}"

networks:
  mcp-edge:
    external: true
```

The `$$` escapes Compose interpolation; the container receives `{$DOMAIN}` and
`{$MCP_SECRET}`, which Caddy resolves from this repository's `.env`. Reloading
is automatic when the container starts or its labels change. The `handle_path`
directive strips the prefix before forwarding, so the MCP sees `/mcp`, not
`/<MCP_SECRET>/my-mcp/mcp`.

## 🔁 Migration From a Bundled Caddy

To avoid downtime while moving a server from a Caddy bundled in an application
repository:

1. Deploy the application with the new labels. Its old Caddy keeps serving the
   static route in the meantime.
2. Deploy this edge. It replaces the old Caddy container, discovers the labels,
   and reuses the existing `caddy_data` volume.
3. Verify `/healthz` and the MCP endpoint on each application.

The old application Caddyfile and standalone compose file are no longer needed.

## 🔐 Security

- The proxy mounts the Docker socket read-only. Docker API access is still
  root-equivalent: anyone who can create containers or labels on this host can
  change routes. Restrict host access.
- The secret path is the only authentication for remote clients that cannot
  send headers. Rotate `MCP_SECRET` if it leaks, then redeploy the edge and the
  application containers.
- Only Caddy publishes host ports. Application containers stay on the internal
  `mcp-edge` network.
- Caddy's admin API is not published on the host.
- Keep `.env` at mode `0600`; it contains `MCP_SECRET`.

## 🧪 Verify

```bash
curl -fsS https://<DOMAIN>/<MCP_SECRET>/<name>/healthz
curl -fsS -X POST https://<DOMAIN>/<MCP_SECRET>/<name>/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"probe","version":"1"}}}'
```

An unknown path should return `404`.
