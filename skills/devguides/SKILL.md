---
name: devguides
description: >-
  Search and read published technical guides on DevGuides, create or edit
  private Markdown drafts and revisions in DevGuides Studio, upload images or
  animations, inspect account-scoped Studio analytics, reactions, and
  discussions, and publish reviewed revisions. Use whenever the user mentions
  DevGuides, devguides.com, or DevGuides Studio.
---

# DevGuides Workflow Guide

This extension connects Gemini CLI to the remote **DevGuides** MCP server (`https://www.devguides.com/api/mcp`) using OAuth 2.1 + PKCE (`clientId: "devguides-gemini-cli"`, callback `http://localhost:41822/oauth/callback`).

## 1. Authentication & OAuth Scopes

Run `/mcp auth devguides` in Gemini CLI to sign in on `devguides.com`. Available scopes:
- `guides:read` — Search and read published technical guides (`search_guides`, `read_guide`, `public_stats`).
- `drafts:read`, `drafts:write` — List, read, create, and update private Markdown drafts (`list_drafts`, `read_draft`, `create_draft`, `update_draft`).
- `revisions:read`, `revisions:write` — Inspect and save private working copies of published guides (`list_guide_revisions`, `read_guide_revision`, `save_guide_revision`).
- `media:upload` — Upload PNG/JPEG/WebP images (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB) (`begin_media_upload`, `finish_media_upload`).
- `guides:publish` — Release an explicitly approved draft or working-copy revision (`publish_draft`, `publish_guide_revision`).
- `analytics:author` — Query Studio readership, 14-day view velocity, reading-depth completion, per-guide rankings, and reader discussion comments (`author_analytics`, `author_guide_metrics`, `author_activity`).

## 2. Studio-First Drafting, Media & Safe Publishing

1. **Create private drafts first**: Call `create_draft` with a fresh UUID `idempotencyKey`, structured GitHub Flavored Markdown (`bodyMarkdown`), normalized `topics`, and optional `Lab: ...` sections. Always return `editUrl` and `revision`.
2. **Preserve revision safety**: Pass the latest `revision` as `expectedRevision` on `update_draft` and `save_guide_revision`. On a `conflict`, read the latest draft/revision before reconciling edits.
3. **Upload diagrams & animations via presigned PUT**: Call `begin_media_upload`, HTTP `PUT` raw bytes to `uploadUrl` with the returned headers, then call `finish_media_upload`.
4. **Never publish unprompted**: Only call `publish_draft` or `publish_guide_revision` after the user explicitly approves that exact revision.
