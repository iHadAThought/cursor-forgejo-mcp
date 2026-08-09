# Forgejo MCP

Cursor stdio MCP launcher for any [Forgejo](https://forgejo.org/) / Gitea instance, wrapping [`@ric_/forgejo-mcp`](https://www.npmjs.com/package/@ric_/forgejo-mcp). Secrets stay in `~/.config/forgejo/mcp.env`; Cursor only runs a thin launcher over **stdio**.

## Requirements

- Node.js 20+ (`npx`)
- Network reachability to your Forgejo (or Gitea) instance
- A personal access token with least-privilege scopes

## Setup

### 1. Credentials (not in git)

```bash
mkdir -p ~/.config/forgejo
cp mcp.env.example ~/.config/forgejo/mcp.env
chmod 600 ~/.config/forgejo/mcp.env
# Edit ~/.config/forgejo/mcp.env — set FORGEJO_URL and FORGEJO_TOKEN
```

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `FORGEJO_URL` | yes | — | Instance URL, e.g. `https://forgejo.example.com` |
| `FORGEJO_TOKEN` | yes | — | Personal access token |
| `FORGEJO_MCP_PACKAGE` | no | `@ric_/forgejo-mcp@0.1.7` | Override package pin |
| `FORGEJO_ENV_FILE` | no | `~/.config/forgejo/mcp.env` | Env file path |

### 2. Create an access token

In Forgejo: **Settings → Applications → New access token** (on Forgejo v16+: `/user/settings/applications/tokens/new`).

Suggested scopes (no admin):

- `write:repository`, `write:issue`, `write:organization`, `write:user`, `write:notification`, `read:misc`

If your Forgejo runs in a Proxmox LXC and you administer it over SSH, you can also use `scripts/create-access-token.sh` (set `PROXMOX_HOST`, `FORGEJO_CT`, `FORGEJO_USER`, and `FORGEJO_URL` — there are no baked-in host defaults).

### 3. Cursor launcher

```bash
mkdir -p ~/.local/bin
cp scripts/forgejo-mcp-cursor ~/.local/bin/forgejo-mcp-cursor
chmod +x ~/.local/bin/forgejo-mcp-cursor
```

Register in `~/.cursor/mcp.json`:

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

Reload Cursor MCP (or restart Cursor). Tools appear under the `forgejo` server (~103 tools: repos, issues, PRs, orgs, users).

## Smoke test

```bash
~/.local/bin/forgejo-mcp-cursor
```

Should start and wait on stdio (Ctrl+C is fine once env is set). In Cursor, list repos or get the authenticated user.

## Security notes

- Prefer a dedicated token with the scopes above; do not grant admin scopes unless required.
- Keep `~/.config/forgejo/mcp.env` mode `600` and out of git.
- This MCP is stdio-only (no remote HTTP listener).
- An older env path `~/.config/forgejo-mcp/.env` is still accepted by the launcher for compatibility.
