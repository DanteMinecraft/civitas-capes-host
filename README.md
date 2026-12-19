# Civitas Capes v2 — public API and private admin

## Architecture
One Node service, two hostnames, strict host-based routing:
- `PUBLIC_HOST` (default `capedatabase.teamcivitas.net`): read-only `GET /capes.json`, `GET /players.json`, `GET /capes/<image>`, `GET /health`.
- `ADMIN_HOST` (default `capeadmin.teamcivitas.net`): password-protected admin UI and write API.
- Both read/write the same persistent `/data` directory.

The admin UI password is an additional application login. Protect the entire admin hostname with Cloudflare Access and allow only explicitly invited email addresses.

## Required environment variables
- `ADMIN_PASSWORD`: strong unique password, at least 16 characters.
- `COOKIE_SECRET`: random secret, at least 32 characters. Generate with `openssl rand -hex 32`.
- `PUBLIC_HOST=capedatabase.teamcivitas.net`
- `ADMIN_HOST=capeadmin.teamcivitas.net`
- `PORT=3000`
- `DATA_DIR=/data`

## Admin workflow
### Cape Manager
- View the complete cape catalog as texture previews with display names and IDs.
- Upload a texture and add it to the catalog in one workflow by entering its display name and ID.
- Delete a cape. Its player unlocks are removed, active assignments fall back to another unlocked cape (or `null`), and an unused locally hosted texture is deleted. Shared texture files are retained while another catalog entry references them.
- Advanced JSON editors remain available for bulk or exceptional edits.

### Player Manager
- Add one or many Minecraft UUIDs by pasting them into the add-player field (one per line; whitespace/comma/semicolon separators also work).
- Select a player, then click a cape to toggle its unlock, or drag a cape onto a player to unlock it.
- The first unlocked cape becomes active automatically when the player has no active cape.
- Advanced JSON editing remains available.

## Dokploy deployment
1. Deploy this repository as a Docker app/service and expose container port **3000**.
2. Add both domains to the same app/service, both targeting port 3000.
3. Add a persistent volume mounted at **`/data`**. Keep the existing volume containing `capes.json`, `players.json` and `capes/`.
4. Set the environment variables above.
5. Deploy and configure Cloudflare Access for the admin hostname.

## Preserve current database before deploying
Back up `/data/capes.json`, `/data/players.json`, and all `/data/capes/` files before deployment. Do not overwrite the persistent volume with the sample `data/` directory in this repository.

## Important notes
- Minecraft clients continue to use the same public URLs; no mod update is needed for these admin changes.
- Public player JSON exposes player UUIDs and cape assignments, as expected by the current mod design.
- The admin panel uses one shared app password. Cloudflare Access provides the invited-email allowlist. Individual app accounts and audit logging are not included.
- Back up `/data` regularly.
