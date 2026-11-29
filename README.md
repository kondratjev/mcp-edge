# mcp-edge

Shared HTTPS edge for MCP servers running on one VPS. Caddy terminates TLS,
joins the external `mcp-edge` Docker network, and exposes each server under its
own secret path. Application repositories stay independent and contain no
standalone proxy or knowledge of each other.

## Routes

| Server   | URL                                      | Upstream        |
| -------- | ---------------------------------------- | --------------- |
| FatSecret | `https://<DOMAIN>/<MCP_SECRET>/fatsecret/mcp` | `fatsecret:8000` |
| FitDays   | `https://<DOMAIN>/<MCP_SECRET>/fitdays/mcp`   | `fitdays:8000`   |

Every other path returns 404. Remote MCP clients cannot send auth headers, so
the secret path is the access control. Guard each URL like a password.

## Setup

1. Copy `.env.example` to `.env`, set `DOMAIN` and `MCP_SECRET`
   (`openssl rand -hex 24`). Point DNS at the VPS.
2. Create the shared network once:
   ```bash
   docker network create mcp-edge
   ```
3. Start the edge:
   ```bash
   docker compose up -d --build
   ```

The edge reaches application containers by their service names on `mcp-edge`.
Each application repository starts its MCP with `PORT=8000` on that network and
publishes no host ports.

## Deploy

```bash
SYNC_ENV=1 VPS_SSH=user@host VPS_DIR=/opt/mcp-edge ./scripts/deploy.sh
```

Later deploys can omit `SYNC_ENV=1`. The script pushes the current branch, clones
the repository on first use, copies `.env` when requested, and rebuilds Caddy.

## Add another MCP

1. Attach the new server container to `mcp-edge` with a unique service name and
   `PORT=8000`.
2. Add a `handle_path /{$MCP_SECRET}/<name>/*` route in `Caddyfile` before the
   final `respond 404`.
3. Reload the edge:
   ```bash
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

## Migration from a Caddy bundled with an application

If an application stack currently owns ports 80/443:

1. Stop only its Caddy: `docker compose stop caddy` in that application
   directory. The MCP container keeps running.
2. Deploy this edge.
3. Redeploy that application in shared-edge mode so its compose file removes
   the old Caddy container and attaches the app to `mcp-edge`.

There is a short window between stopping the old Caddy and starting this one.
