# mcp-edge

Shared HTTPS edge for MCP servers running on one VPS. Caddy terminates TLS and
joins the external `mcp-edge` Docker network. Application containers publish
their own routes through Docker labels; the edge discovers them automatically,
so adding an MCP does not require editing this repository.

## Routes

| Server    | URL                                           | Container label path              |
| --------- | --------------------------------------------- | --------------------------------- |
| FatSecret | `https://<DOMAIN>/<MCP_SECRET>/fatsecret/mcp` | `/{$MCP_SECRET}/fatsecret/*`      |
| FitDays   | `https://<DOMAIN>/<MCP_SECRET>/fitdays/mcp`   | `/{$MCP_SECRET}/fitdays/*`        |

Every other path returns 404. Remote MCP clients cannot send auth headers, so
the secret path is the access control. Guard each URL like a password.

## Setup

1. Copy `.env.example` to `.env`, set `DOMAIN` and `MCP_SECRET`
   (`openssl rand -hex 24`). Point DNS at the VPS.
2. Create the shared network once:
   ```bash
   docker network create mcp-edge
   ```
3. Deploy the application containers first, then this edge. The edge starts with
   no routes until it sees labels on the `mcp-edge` network.
4. Start the edge:
   ```bash
   docker compose up -d
   ```

Caddy certificates stay in the `caddy_data` volume across rebuilds and image
changes.

## Deploy

```bash
SYNC_ENV=1 VPS_SSH=user@host VPS_DIR=/opt/mcp-edge ./scripts/deploy.sh
```

Later deploys can omit `SYNC_ENV=1`. The script pushes the current branch, clones
the repository on first use, copies `.env` when requested, and recreates Caddy.

## Add another MCP

Attach the new server container to `mcp-edge` with a unique service name,
`PORT=8000`, and these labels:

```yaml
labels:
  caddy: "{$$DOMAIN}"
  caddy.handle_path: "/{$$MCP_SECRET}/<name>/*"
  caddy.handle_path.0_reverse_proxy: "{{upstreams 8000}}"
```

The `$$` escapes Compose interpolation; the container receives `{$DOMAIN}` and
`{$MCP_SECRET}`, which Caddy resolves from this repository's `.env`. Reloading
is automatic when the container starts or its labels change.

## Migration from one bundled Caddy

To avoid downtime while moving a server from a Caddy bundled in an application
repository:

1. Deploy the application with the new labels. Its old Caddy keeps serving the
   static route in the meantime.
2. Deploy this edge. It replaces the old Caddy container, discovers the labels,
   and reuses the existing `caddy_data` volume.
3. Verify `/healthz` and the MCP endpoint on each application.

The old application Caddyfile and standalone compose file are no longer needed.
