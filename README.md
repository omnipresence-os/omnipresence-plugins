# Omnipresence plugins

MCP servers from [Omnipresence](https://getomnipresence.com) for AI search and SEO work, packaged as a Claude Code plugin marketplace.

| Plugin | What it does | Server URL |
|---|---|---|
| `omnipresence` | Tracks how your brand shows up in ChatGPT, Claude, Gemini and Perplexity answers: mention rate, the searches the models run, cited sources and share of voice against competitors. Comes with a tested AI search methodology and per-project memory. Needs an Omnipresence account; every plan starts with a 7-day trial. | `https://api.getomnipresence.com/mcp` |
| `gsc-bing-mcp` | Google Search Console and Bing Webmaster Tools in one server, with analysis tools such as striking distance, content decay and cannibalization. Read-only by default. [Source code](https://github.com/omnipresence-os/gsc-bing-mcp). | `https://mcp.getomnipresence.com/gsc-mcp` |

Both are remote servers. There is nothing to install or run locally, and no API key to paste: you sign in through your browser the first time a tool needs it.

## Install in Claude Code

```bash
claude plugin marketplace add omnipresence-os/omnipresence-plugins
claude plugin install omnipresence@omnipresence
claude plugin install gsc-bing-mcp@omnipresence
```

Then run `/mcp`, pick the server, and sign in.

## Use the servers in other clients

Each server is a standard remote MCP server over Streamable HTTP with OAuth, so any MCP client can add it by URL. Setup guides for Claude, ChatGPT, Cursor, Codex, GitHub Copilot and others are in the [Omnipresence docs](https://getomnipresence.com/docs/agent-mcp).

## Support and policies

- Support: omni@getomnipresence.com
- Privacy policy: https://getomnipresence.com/privacy
- Terms: https://getomnipresence.com/terms

This repository holds only plugin manifests and is MIT licensed. The Omnipresence service itself is a hosted product.
