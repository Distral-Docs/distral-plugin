# Distral Docs plugins and extensions

This repository is the unified public distribution repo for the official [Distral Docs](https://distral.app) plugins and extensions. Distral Docs is the shared, versioned knowledge base for AI-assisted work: your assistants look up decisions, architecture, and specs before they work, and record what was built and why afterwards.

The product itself (server, web app, gateway, and docs) lives in [Distral-Docs/distral-app](https://github.com/Distral-Docs/distral-app). This repository mirrors every client package automatically on each release so external directories and installers have one stable, SHA-1 Git repository.

| Client | Package location | Install |
| --- | --- | --- |
| **Claude Code** | [`plugins/distral-docs`](plugins/distral-docs) (via [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)) | `/plugin install distral-docs --marketplace Distral-Docs/distral-plugin` |
| **Gemini CLI** | [`gemini-extension.json`](gemini-extension.json) & [`GEMINI.md`](GEMINI.md) (repo root) | `gemini extensions install https://github.com/Distral-Docs/distral-plugin` |
| **Antigravity** | [`plugins/antigravity`](plugins/antigravity) | See [`plugins/antigravity/README.md`](plugins/antigravity/README.md) |
| **ChatGPT** | [`plugins/chatgpt`](plugins/chatgpt) | App directory package; see [`plugins/chatgpt/README.md`](plugins/chatgpt/README.md) |

## Claude Code

In Claude Code 2.1.275 or later:

```text
/plugin install distral-docs --marketplace Distral-Docs/distral-plugin
```

Or in two steps:

```text
/plugin marketplace add Distral-Docs/distral-plugin
/plugin install distral-docs@distral
```

The plugin connects to `https://mcp.distral.app/mcp`, Distral Connect. The first time Claude Code connects, it opens your browser: enter your Distral server's address on that page (or pick **Continue with Distral Cloud** once enabled) and sign in there. Run `/mcp` if you need to sign in again.

## Gemini CLI

```bash
gemini extensions install https://github.com/Distral-Docs/distral-plugin
```

Then sign in inside Gemini CLI:

```text
/mcp auth distral
```

By default `DISTRAL_MCP_URL` is `https://mcp.distral.app/mcp` (Distral Connect). To connect straight to a Distral Cloud workspace or self-hosted server, set `DISTRAL_MCP_URL` to `https://cloud.distral.app/w/<workspace>/mcp` or `https://<your-host>/mcp`.

## Connect straight to your own server

To skip Distral Connect, point your client directly at your server's `/mcp` endpoint (for Distral Cloud, `https://cloud.distral.app/w/<workspace>/mcp`; for local, `http://127.0.0.1:3333/mcp`):

```bash
# Claude Code (OAuth)
claude mcp add --transport http distral-direct https://docs.example.com/mcp

# Claude Code (headless / CI with a Personal Access Token)
claude mcp add --transport http distral-direct https://docs.example.com/mcp \
  --header "Authorization: Bearer dst_pat_REPLACE_WITH_TOKEN"

# Gemini CLI (OAuth)
gemini mcp add --transport http distral https://docs.example.com/mcp
```

If you use the Claude Code plugin alongside a direct server, turn off the plugin's own `distral` server in `/mcp` so you don't have two. The plugin's skills work with either.

## Develop & validate

```bash
claude plugin validate ./plugins/distral-docs
claude plugin validate .
claude --plugin-dir ./plugins/distral-docs
```

## Changes and issues

All plugins and extensions are developed in `plugins/` of [Distral-Docs/distral-app](https://github.com/Distral-Docs/distral-app) and mirrored here on each release by `.github/workflows/sync-plugin.yml`. Please open issues and pull requests there.

## License

Apache-2.0. See [LICENSE](LICENSE).
