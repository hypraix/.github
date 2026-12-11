# MCP discovery JSON pointer

This note points maintainers at the estate-wide MCP discovery JSON standard used by `hypraix` and `hyper-activity-tech`. It is not an announcement that any organization surface currently publishes a remote MCP.

When a surface later exposes a real remote MCP, discovery uses SEP-2127 Server Cards and an AI Catalog:

- Server Card required fields are `$schema`, `name`, `version`, and `description`.
- Primary discovery is `/.well-known/ai-catalog.json`.
- The recommended card location is `GET <streamable-http-url>/server-card`.
- `/.well-known/mcp/server-card.json` is the compatibility copy of the same card.

Cards carry public identity and connection metadata only. They omit tools, resources, prompts, and credential values.

Do not publish a live card, and do not describe one on this organization profile, until that surface actually exposes the remote MCP and the public metadata is approved.
