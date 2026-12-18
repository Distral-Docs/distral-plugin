# Distral Docs plugin for Claude Code

This repository holds the official Claude Code plugin for [Distral Docs](https://distral.app), the shared, versioned knowledge base for AI-assisted work. The plugin connects Claude Code to a Distral Docs server, hosted or self-hosted, so Claude can look up decisions, architecture and specs before it works and record what it built and why afterwards.

The product itself, including the server, web app and docs, lives in [Distral-Docs/distral-app](https://github.com/Distral-Docs/distral-app). This repository carries only the plugin, in [`plugins/distral-docs`](plugins/distral-docs), and a marketplace file that lists it.

## Install

In Claude Code:

```
/plugin marketplace add Distral-Docs/distral-plugin
/plugin install distral-docs@distral
```

When Claude Code asks for **Distral MCP URL**, keep the default or enter your own server's `/mcp` address. The [plugin README](plugins/distral-docs/README.md) explains each choice, what the plugin sends and where.

## Changes and issues

The plugin is developed in `plugins/distral-docs` of [distral-app](https://github.com/Distral-Docs/distral-app) and copied here on each release. Please open issues and pull requests there.

## License

Apache-2.0. See [LICENSE](LICENSE).
