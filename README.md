# Sift AI MCP Server

Connect Claude, ChatGPT, Codex, Cursor, or any MCP-compatible client to **Sift AI** (`https://www.getsift.ai`) for social care, customer support cases, conversations, analytics, playbooks, and human-confirmed replies.

- **Remote MCP URL (Streamable HTTP):** `https://mcp.getsift.ai/mcp`
- **Authentication:** Personal OAuth 2.0 (PKCE + dynamic client registration) or `Authorization: Bearer <SIFT_API_KEY>`
- **Documentation:** https://docs.getsift.ai/docs/developer/mcp
- **Quickstart:** https://docs.getsift.ai/docs/developer/mcp-quickstart

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http siftgpt https://mcp.getsift.ai/mcp
```

### Codex
```bash
codex mcp add siftgpt --url https://mcp.getsift.ai/mcp
```

### Generic MCP JSON Config
```json
{
  "mcpServers": {
    "sift": {
      "url": "https://mcp.getsift.ai/mcp"
    }
  }
}
```

## Available Tools

- **`execute`** — Discover Sift operation schemas (`sift.spec()`) and run permission-checked reads, analytics queries, joins, and supported workspace changes.
- **`list_skills` / `read_skill` / `read_skill_file`** — Load Sift playbooks and workspace-specific agent skills (also exposed via the MCP Skills Extension `skill://` resources).
- **`prepare_reply` / `review_reply` / `open_reply` (and batch variants)** — Draft exact customer replies with mandatory human confirmation before sending.
- **`list_orgs` / `switch_org`** — Switch active organizations when connected across multiple Sift workspaces.
- **`report_feedback`** — Report tool or schema feedback to the Sift team.
