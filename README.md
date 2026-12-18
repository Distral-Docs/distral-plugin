# Distral Docs plugin for Claude Code

This repository holds the official Claude Code plugin for [Distral Docs](https://distral.app), the shared, versioned knowledge base for AI-assisted work. The plugin connects Claude to a Distral Docs server, hosted or self-hosted, so Claude can look up decisions, architecture and specs before it works and record what it built and why afterwards.

The product itself, including the server, web app and docs, lives in [Distral-Docs/distral-app](https://github.com/Distral-Docs/distral-app). This repository carries only the plugin, in [`plugins/distral-docs`](plugins/distral-docs), and a marketplace file that lists it.

## Install

In Claude Code:

```
/plugin marketplace add Distral-Docs/distral-plugin
/plugin install distral-docs@distral
```

The plugin connects to `https://mcp.distral.app/mcp`, Distral Connect. The first time Claude Code connects, it opens your browser: type your Distral server's address on that page and sign in there. Run `/mcp` if you need to sign in again.

## Connect straight to your own server

To skip Distral Connect, add your server yourself, then turn off the plugin's own `distral` server in `/mcp` so you don't have two. The plugin's skills work with either.

```bash
claude mcp add --transport http distral-direct https://docs.example.com/mcp
```

For a Distral Cloud workspace, use `https://cloud.distral.app/w/<workspace>/mcp`. For a local server, use `http://127.0.0.1:3333/mcp`. Claude Code signs you in with OAuth the first time it connects.

For headless or CI use, add the server with a Personal Access Token minted under **MCP Tokens & Setup** in the Distral web app:

```bash
claude mcp add --transport http distral-direct https://docs.example.com/mcp \
  --header "Authorization: Bearer dst_pat_REPLACE_WITH_TOKEN"
```

## Develop

```bash
claude plugin validate ./plugins/distral-docs
claude plugin validate .
claude --plugin-dir ./plugins/distral-docs
```

## Changes and issues

The plugin is developed in `plugins/distral-docs` of [distral-app](https://github.com/Distral-Docs/distral-app) and copied here on each release. Please open issues and pull requests there.

## License

Apache-2.0. See [LICENSE](LICENSE).
