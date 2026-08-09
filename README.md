# Forgejo MCP

Cursor plugin / stdio MCP launcher for any [Forgejo](https://forgejo.org/) or [Gitea](https://gitea.com/) instance, wrapping [`@ric_/forgejo-mcp`](https://www.npmjs.com/package/@ric_/forgejo-mcp) (~103 tools for repos, issues, PRs, orgs, and users).

**Unofficial third-party plugin** — not affiliated with or endorsed by the Forgejo project.

The Forgejo logo in `assets/` is by [Caesar Schinas](https://caesarschinas.com/), licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [`assets/ATTRIBUTION.md`](assets/ATTRIBUTION.md).

## Install from Cursor Marketplace (after listing)

1. Open **Customize → MCPs / Plugins**
2. Find **Forgejo MCP**
3. Install and set **Forgejo URL** + **Access token** when prompted

## Install from this repo (manual)

### Option A — plugin files (recommended for Marketplace shape)

This repository is a Cursor plugin:

- `.cursor-plugin/plugin.json`
- `mcp.json` / `.mcp.json` (Forgejo MCP via `npx`)

Local test:

```bash
mkdir -p ~/.cursor/plugins/local
ln -sfn "$(pwd)" ~/.cursor/plugins/local/cursor-forgejo-mcp
# Developer: Reload Window in Cursor, then Configure FORGEJO_URL / FORGEJO_TOKEN
```

### Option B — thin launcher + `~/.cursor/mcp.json`

```bash
mkdir -p ~/.config/forgejo ~/.local/bin
cp mcp.env.example ~/.config/forgejo/mcp.env
chmod 600 ~/.config/forgejo/mcp.env
# set FORGEJO_URL and FORGEJO_TOKEN

cp scripts/forgejo-mcp-cursor ~/.local/bin/forgejo-mcp-cursor
chmod +x ~/.local/bin/forgejo-mcp-cursor
```

```json
{
  "mcpServers": {
    "forgejo": {
      "command": "/Users/YOUR_USER/.local/bin/forgejo-mcp-cursor",
      "args": []
    }
  }
}
```

## Access token

In Forgejo: **Settings → Applications → New access token** (v16+: `/user/settings/applications/tokens/new`).

Suggested scopes (no admin):

- `write:repository`, `write:issue`, `write:organization`, `write:user`, `write:notification`, `read:misc`

Optional helper for Proxmox-hosted Forgejo LXCs: `scripts/create-access-token.sh` (requires `PROXMOX_HOST`, `FORGEJO_CT`, `FORGEJO_USER`, `FORGEJO_URL`).

## Environment / variables

| Name | Required | Description |
|------|----------|-------------|
| `FORGEJO_URL` | yes | Instance URL, e.g. `https://forgejo.example.com` |
| `FORGEJO_TOKEN` | yes | Personal access token |
| `FORGEJO_MCP_PACKAGE` | no | Override package pin (launcher only); default `@ric_/forgejo-mcp@0.1.7` |
| `FORGEJO_ENV_FILE` | no | Launcher-only env file path |

## Security

- Prefer a dedicated least-privilege token; avoid admin scopes.
- Do not commit secrets. Keep local `mcp.env` mode `600`.
- Marketplace plugin config uses `${FORGEJO_URL}` / `${FORGEJO_TOKEN}` placeholders only.

## License

MIT
