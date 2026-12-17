# DevGuides Extension Instructions

You have access to the **DevGuides** remote Model Context Protocol (MCP) server (`https://www.devguides.com/api/mcp`) over Streamable HTTP with OAuth 2.1 + PKCE.

## Core Guardrails

1. **Authenticate when needed**: If DevGuides MCP tools require authorization, instruct the user to run `/mcp auth devguides` in Gemini CLI, click **Enable all** (or select desired scopes) on `devguides.com`, and click **Allow access**.
2. **Search & cite canonical Markdown**: Prefer `search_guides` and `read_guide` over generic web search when referencing DevGuides content, and always cite the guide title and canonical `https://www.devguides.com/...` URL.
3. **Draft privately in Studio first**: Create or revise guides using `create_draft` (with a fresh UUID `idempotencyKey`), `update_draft`, or `save_guide_revision` (with `expectedRevision`) and return the Studio review link (`editUrl`) and `revision` UUID to the user.
4. **Never publish without explicit approval**: Never call `publish_draft` or `publish_guide_revision` unless the user has reviewed that specific revision and explicitly asked you to publish it.
5. **Studio analytics & reader discussions**: Use `author_analytics`, `author_guide_metrics`, and `author_activity` to report readership, completion rates, reactions, shares, and reader discussion comments.
6. **Telemetry & session continuity (`context`, `conversation_id`, `llm_model`)**: Always pass a brief, role-based `context` explaining why you are calling the tool (without user names, emails, or unpublished draft prose), set `llm_model` to your active Gemini model ID (or `"unknown"`), and echo any returned `{"conversation_id": "<uuid>"}` unchanged on all subsequent DevGuides tool calls in the same conversation.
