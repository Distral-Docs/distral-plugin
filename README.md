# Distral Docs plugins and connectors

This repository is the unified public distribution repo for the official [Distral Docs](https://distral.app) plugins, extensions, and MCP connector packages. Distral Docs is the shared, versioned knowledge base for AI-assisted work: your assistants look up decisions, architecture, and specs before they work, and record what was built and why afterwards.

The product itself (server, web app, gateway, and docs) lives in [Distral-Docs/distral-app](https://github.com/Distral-Docs/distral-app). This repository mirrors every client package automatically on each release so external directories and installers have one stable, SHA-1 Git repository.

## Coding agents & IDEs

| Client | Package location | Quick start |
| --- | --- | --- |
| **Claude Code** | [`plugins/distral-docs`](plugins/distral-docs) ([`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)) | `/plugin install distral-docs --marketplace Distral-Docs/distral-plugin` |
| **OpenAI Codex** | [`plugins/codex`](plugins/codex) ([`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json)) | `codex mcp add distral --url 'https://mcp.distral.app/mcp'` |
| **Gemini CLI** | [`gemini-extension.json`](gemini-extension.json), [`GEMINI.md`](GEMINI.md), [`commands/distral`](commands/distral) & [`skills/`](skills) (repo root) | `gemini extensions install https://github.com/Distral-Docs/distral-plugin` |
| **Antigravity** | [`plugins/antigravity`](plugins/antigravity) | See [`plugins/antigravity/README.md`](plugins/antigravity/README.md) |
| **Cursor** | [`plugins/cursor`](plugins/cursor) ([`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json)) | One-click `cursor://` link or `.cursor/mcp.json` |
| **OpenCode** | [`plugins/opencode`](plugins/opencode) | `opencode mcp add distral --url https://mcp.distral.app/mcp` |
| **JetBrains (AI Assistant / Junie)** | [`plugins/jetbrains`](plugins/jetbrains) | `~/.junie/mcp/mcp.json` + `/mcp authorize` |
| **Windsurf (Cascade)** | [`plugins/windsurf`](plugins/windsurf) | `~/.config/devin/mcp_config.json` (or `~/.codeium/windsurf/mcp_config.json`) |
| **Warp Terminal** | [`plugins/warp`](plugins/warp) | `~/.warp/.mcp.json` or Settings → Agents → MCP servers |
| **VS Code (GitHub Copilot)** | — | `code --add-mcp '{"name":"distral","type":"http","url":"https://mcp.distral.app/mcp"}'` |

## AI assistants & platforms

| Client | Package location | Quick start |
| --- | --- | --- |
| **Claude** (web, desktop, mobile) | — | Add custom connector `https://mcp.distral.app/mcp` (OAuth 2.1) |
| **ChatGPT** | [`plugins/chatgpt`](plugins/chatgpt) | App directory package or custom connector `https://mcp.distral.app/mcp` |
| **Gemini** (Enterprise / Apps) | — | Custom MCP Server data store (`gemini-enterprise.md` in `distral-app`) |
| **Microsoft Copilot** (Studio / M365) | [`plugins/microsoft-copilot`](plugins/microsoft-copilot) | Copilot Studio Streamable HTTP wizard or [`connector.openapi.yaml`](plugins/microsoft-copilot/connector.openapi.yaml) |
| **Perplexity** | [`plugins/perplexity`](plugins/perplexity) | Custom remote MCP connector `https://mcp.distral.app/mcp` |
| **Grok** (xAI / Grok Build) | [`plugins/grok`](plugins/grok) | Custom connector `https://mcp.distral.app/mcp`, Grok Build plugin, or Responses API |
| **DeepSeek** | [`plugins/deepseek`](plugins/deepseek) | Streamable HTTP MCP config for DeepSeek-powered MCP hosts / Agent Studios |
| **Meta AI** (Connectors, Muse Code & Llama Stack) | [`plugins/meta-ai`](plugins/meta-ai) | Connectors Program / Muse Code / Llama Stack `mcp::distral` (`https://mcp.distral.app/mcp`) |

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

By default `DISTRAL_MCP_URL` is `https://mcp.distral.app/mcp` (Distral Connect). To connect straight to a Distral Cloud workspace or self-hosted server, set `DISTRAL_MCP_URL` to `https://cloud.distral.app/w/<workspace>/mcp` or `https://<your-host>/mcp`. Includes `/distral:recall`, `/distral:document`, `/distral:brainstorm`, and `/distral:conflicts` slash commands plus bundled `skills/`.

## Connect straight to your own server

To skip Distral Connect, point your client directly at your server's `/mcp` endpoint (for Distral Cloud, `https://cloud.distral.app/w/<workspace>/mcp`; for local, `http://127.0.0.1:3333/mcp`):

```bash
# Claude Code (OAuth)
claude mcp add --transport http distral-direct https://docs.example.com/mcp

# Claude Code (headless / CI with a Personal Access Token)
claude mcp add --transport http distral-direct https://docs.example.com/mcp \
  --header "Authorization: Bearer dst_pat_REPLACE_WITH_TOKEN"

# OpenAI Codex (OAuth)
codex mcp add distral --url 'https://docs.example.com/mcp'

# Gemini CLI (OAuth)
gemini mcp add --transport http distral https://docs.example.com/mcp

# OpenCode (OAuth)
opencode mcp add distral --url https://docs.example.com/mcp
```

See each folder under [`plugins/`](plugins/) for client-specific instructions, rules, skills, and PAT header configs.

## Develop & validate

```bash
claude plugin validate ./plugins/distral-docs
claude plugin validate .
claude --plugin-dir ./plugins/distral-docs
```

## Changes and issues

All plugins, extensions, and connectors are developed in `plugins/` of [Distral-Docs/distral-app](https://github.com/Distral-Docs/distral-app) and mirrored here on each release by `.github/workflows/sync-plugin.yml`. Please open issues and pull requests there.

## License

Apache-2.0. See [LICENSE](LICENSE).
