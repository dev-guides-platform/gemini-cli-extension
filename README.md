# DevGuides Extension for Gemini CLI

Connect **Gemini CLI** directly to **[DevGuides](https://www.devguides.com)** (`https://www.devguides.com/api/mcp`) over Streamable HTTP MCP with OAuth 2.1 + PKCE (`clientId: "devguides-gemini-cli"`, callback `http://localhost:41822/oauth/callback`).

Search and read practical engineering field guides in clean GitHub Flavored Markdown, author and revise private drafts in DevGuides Studio, upload diagrams and animations, query Studio readership analytics and reader discussions, and publish reviewed revisions right from your terminal.

---

## Quick Install

```sh
gemini extensions install https://github.com/dev-guides-platform/gemini-cli-extension
```

Then start `gemini`, authenticate your DevGuides account, and select your desired permissions:

```text
/mcp auth devguides
```

On the DevGuides browser consent screen, click **Enable all** (or pick individual scopes) and click **Allow access**. *(Tip: Run `/mcp refresh` in Gemini CLI anytime after server updates to reload tool schemas.)*

---

## Included Components

- **`gemini-extension.json`** — Preconfigured remote Streamable HTTP MCP server + OAuth 2.1 PKCE scopes.
- **`GEMINI.md` & `skills/devguides/SKILL.md`** — Built-in context instructions and revision-gated publishing guardrails.
- **Custom Slash Commands (`commands/devguides/`)**:
  - `/devguides:search <query>` — Search published guides and pull canonical Markdown & code examples into context.
  - `/devguides:draft <topic or notes>` — Create a private Studio Markdown draft with a hands-on `Lab:` exercise and get its Studio review link.
  - `/devguides:analytics` — Summarize your 7-day/14-day views, reading-depth completion rates, top guides, and reader comments.

---

## OAuth Scopes & MCP Tools (18 Author Tools)

| Scope | Tools | Capabilities |
| --- | --- | --- |
| `guides:read` | `search_guides`, `read_guide`, `public_stats` | Search published guides by keyword/topic, read exact stored GitHub Flavored Markdown, and view catalog counts. |
| `drafts:read` | `list_drafts`, `read_draft` | List and read your private unpublished Studio drafts and edit links. |
| `drafts:write` | `create_draft`, `update_draft` | Create and update private Studio drafts with UUID `idempotencyKey` and `expectedRevision` protection. |
| `media:upload` | `begin_media_upload`, `finish_media_upload`, `import_media_from_url` | Upload PNG/JPEG/WebP covers & diagrams (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB), or import directly from a public HTTPS URL. |
| `guides:publish` | `publish_draft` | Publish an explicitly approved draft revision to a live canonical URL. |
| `revisions:read` | `list_guide_revisions`, `read_guide_revision` | Inspect pending private working copies of already-published guides. |
| `revisions:write` | `save_guide_revision` | Save edits to a published guide’s private working copy without changing the live page. |
| `revisions:read` + `guides:publish` | `publish_guide_revision` | Release an approved working-copy revision to the live guide URL. |
| `analytics:author` | `author_analytics`, `author_guide_metrics`, `author_activity` | Query 7-day and 14-day views, signed-in & guest reading depth, reaction breakdowns, shares, per-guide rankings, and reader discussion comments. |

---

## Manual `~/.gemini/settings.json` Alternative

If you prefer configuring MCP manually without installing the extension:

```json
{
  "mcpServers": {
    "devguides": {
      "httpUrl": "https://www.devguides.com/api/mcp",
      "oauth": {
        "enabled": true,
        "clientId": "devguides-gemini-cli",
        "redirectUri": "http://localhost:41822/oauth/callback",
        "scopes": [
          "guides:read",
          "drafts:read",
          "drafts:write",
          "media:upload",
          "guides:publish",
          "revisions:read",
          "revisions:write",
          "analytics:author"
        ]
      }
    }
  }
}
```

---

## Documentation, Support & Governance

- **Setup & Documentation:** [Connect Gemini CLI to DevGuides](https://www.devguides.com/docs/connect#gemini-cli) · [MCP Tool Reference](https://www.devguides.com/docs/tools)
- **Manage Connected Clients:** [Account → Connected clients](https://www.devguides.com/account#connections-heading)
- **Support:** [devguides.com/support](https://www.devguides.com/support) (`support@devguides.com`)
- **Policies:** [Privacy Policy](https://www.devguides.com/privacy) · [Terms of Service](https://www.devguides.com/terms)
- **License:** Distributed under the [MIT License](LICENSE) (`Copyright (c) 2026 WellSpun LLC`).
