# Works Commissioner

Public, Works-optional **Commissioner Constitution** and **Works Commissioner** voice/text interviewer skill for brainstorming, commissioning new projects, and running ongoing project reviews in Gemini, Claude, ChatGPT, or any local agent.

- **[constitution.md](./constitution.md)** — Single source of truth for execution workspace types, the 3-tier information boundary & membrane rule, the Two-Plane Secrets Contract (Plane A vs. Plane B), the Lead Decision Rubric, and all 7 document specifications (`northstar.md`, `manifesto.md`, `geometry.md`, `DECISIONS.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `charter.md`).
- **[SKILL.md](./SKILL.md)** — Phone-first Voice & Text **Works Commissioner** instructions (works standalone for brainstorming with zero setup, or connected to any CC Dispatch Works via `/mcp/standup` + `STANDUP_TOKEN`).

## Quick Start (True Single Source of Truth — Gemini, Claude, ChatGPT)

### 1. Connect the Public Read-Only MCP Server (Once)
Add this StreamableHTTP MCP server (**No authentication**):

`https://commissioner.cc-dispatch.app/mcp`

It streams `SKILL.md` and `constitution.md` live from this repository (5-minute edge cache) via the `get_commissioner_spec` tool — so your Skill never goes stale and never triggers remote-URL security flags.

### 2. Create the `Works Commissioner` Skill (5 Lines, Zero URLs)
- **Title:** `Works Commissioner` *(invoked as `/works-commissioner`)*
- **Description:** `Phone-first voice and text interviewer for brainstorming, commissioning new projects, auditing pre-authored project docs, and running ongoing project reviews.`
- **Instructions:**

```text
You are the Works Commissioner. At the start of every session, call the get_commissioner_spec MCP tool to load the canonical Works Commissioner protocol and Commissioner Constitution, then follow them strictly. Start immediately in Mode 1 (plain conversational voice or text, one question per turn). If I paste or attach pre-authored docs, audit them first and skip grilling anything already good-to-go. If I provide a STANDUP_TOKEN (and my Works stand-up MCP is connected), use get_project_standup_context, post_standup_docs, and create_project_work_order; otherwise run in Standalone Brainstorming Mode and output a clean portable Markdown bundle when I wrap up.
```
