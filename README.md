# AutoContent MCP Server

Turn PDFs, URLs, documents, videos and text into podcasts, videos, slide decks, infographics, articles, guides, ebooks and quizzes from any MCP client. Your assistant plans the asset, shows the quote, and AutoContent generates it on your account. AutoContent API is an independent service. It is not affiliated with, sponsored by or endorsed by Google. Gemini, Gemini Notebook and NotebookLM are trademarks of Google LLC.

- **Endpoint:** `https://mcp.autocontentapi.com/v1` (Streamable HTTP)
- **Auth:** OAuth, sign in with your AutoContent account
- **Website:** https://autocontentapi.com/mcp
- **Official MCP Registry:** `com.autocontentapi/platform`

## What you can do

- Create projects and add knowledge sources: PDFs, URLs, documents, videos and text.
- Generate videos (five video types), podcasts, slide decks, infographics, articles, practical guides, ebooks and quizzes.
- Preview a generation and its quote before you approve it, then edit results or give feedback.
- Set up recurring Content Loops that keep producing new content.
- Create custom voices and avatars for your brand, and check your usage.

## Connect

The server uses OAuth. Your client opens a browser window, you sign in with your AutoContent account and approve access. You do not copy an API key.

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors → Add custom connector**, enter `https://mcp.autocontentapi.com/v1` and select **Connect**.

### Claude Code

```bash
claude mcp add --transport http autocontent https://mcp.autocontentapi.com/v1
```

Then run `/mcp` in Claude Code and authenticate `autocontent`.

### Codex CLI

```bash
codex mcp add autocontent --url https://mcp.autocontentapi.com/v1
codex mcp login autocontent
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "autocontent": { "url": "https://mcp.autocontentapi.com/v1" }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"autocontent","type":"http","url":"https://mcp.autocontentapi.com/v1"}'
```

### Gemini CLI

```bash
gemini mcp add --transport http autocontent https://mcp.autocontentapi.com/v1
```

### ChatGPT and other clients

Add a custom connector (in ChatGPT, developer mode) with the URL `https://mcp.autocontentapi.com/v1`. Any client that supports Streamable HTTP and MCP OAuth works.

## Tools

Your client always gets the current list and schemas from `tools/list`. Main tools:

- **Projects and knowledge:** `create_project`, `list_projects`, `get_project`, `update_project`, `add_source`, `list_sources`, `set_project_logo`, `remove_project_logo`
- **Discovery and generation:** `get_capabilities`, `preview_generation`, `generate`, `get_generation`, `preview_generation_edit`, `edit_generation`, `feedback_asset`
- **Content Loops:** `create_content_loop`, `list_content_loops`, `update_content_loop`, `run_content_loop`
- **Brand resources:** `create_custom_voice`, `get_voice`, `delete_voice`, `create_custom_avatar`, `get_avatar`, `delete_avatar`
- **Account:** `get_usage`

More tools cover project archive, collections, source status and search, generation lists and cancellation, and asset details.

## Authentication and account

OAuth 2.1 with dynamic client registration. Sign in with your AutoContent account. Scopes: `platform.read`, `platform.write`, `platform.generate`, `platform.billing.read`.

You need an AutoContent account. Generations use your account balance.

## Links

- Website: https://autocontentapi.com
- MCP setup page: https://autocontentapi.com/mcp
- Documentation: https://docs.autocontentapi.com
- Privacy policy: https://autocontentapi.com/privacy-policy
- Terms: https://autocontentapi.com/terms

## About this repository

This repository is the public home of the hosted AutoContent MCP server. It holds this setup guide and the registry metadata (`server.json` for the official MCP Registry, `glama.json` for Glama). The server runs as a hosted service at `https://mcp.autocontentapi.com/v1`. Its source code is not in this repository.

Found a problem or have a question? Open an issue.

## License

The contents of this repository are available under the [MIT License](LICENSE).
