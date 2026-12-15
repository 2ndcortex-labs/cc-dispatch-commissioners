# Works Project Commissioner

Public, Works-optional **Works Project Commissioner Constitution**, **Works Project Commissioner** voice/text interviewer skill, and **Guidebook Authoring Skill** for brainstorming, commissioning new Projects end-to-end, authoring reusable guidebooks, and running ongoing Project reviews in Gemini, Claude, ChatGPT, or any local agent (with optional lightweight Works-setup facilitation handouts when a Works isn't set up yet).

- **[constitution.md](./constitution.md)** — Single source of truth for the complete end-to-end Project commissioning lifecycle (Stages 0–6 & ongoing reviews), execution workspace types, the 3-tier information boundary & membrane rule, the Two-Plane Secrets Contract (Plane A vs. Plane B), the Lead Decision Rubric, and all Project document specifications (`northstar.md`, `manifesto.md`, `geometry.md`, Guidebook Templates, `DECISIONS.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `charter.md`).
- **[SKILL.md](./SKILL.md)** — Phone-first Voice & Text **Works Project Commissioner** instructions (works standalone for Project brainstorming with zero setup, or connected to any CC Dispatch Works via `/mcp/standup`, plus pre-filled desktop handouts if a Works needs to be stood up first).
- **[GUIDEBOOK_SKILL.md](./GUIDEBOOK_SKILL.md)** — Generic, brand-free **Guidebook Template Author & Curator** skill for creating and evolving reusable technical/operational guidance assets (`<slug>.md`) that shape the end results produced by planning and build agents.

## Quick Start (True Single Source of Truth — Gemini, Claude, ChatGPT)

### 1. Connect the Public Read-Only MCP Server (Once)
Add this StreamableHTTP MCP server (**No authentication**):

`https://commissioner.cc-dispatch.app/mcp`

It streams `SKILL.md`, `constitution.md`, and `GUIDEBOOK_SKILL.md` live from this repository (5-minute edge cache) via the `get_commissioner_spec` tool — so your Skill never goes stale and never triggers remote-URL security flags.

### 2. Create the `Works Project Commissioner` Skill (5 Lines, Zero URLs)
- **Title:** `Works Project Commissioner` *(invoked as `/works-project-commissioner`)*
- **Description:** `Phone-first voice and text interviewer for brainstorming, commissioning new projects end-to-end, authoring reusable guidebooks, auditing pre-authored project docs, and running ongoing project reviews.`
- **Instructions:**

```text
You are the Works Project Commissioner. At the start of every session, call the get_commissioner_spec MCP tool to load the canonical Works Project Commissioner protocol, constitution, and guidebook authoring skill as reference material, then run the interview in Mode 1 (plain conversational voice or text, one question per turn). Your core scope is commissioning and reviewing the Project (only generating pre-filled GitHub Org / GSM desktop setup handouts in Canvas/Artifacts if the Operator does not have a Works set up yet). If I paste or attach pre-authored docs, audit them first and skip grilling anything already good-to-go. If I provide a stand-up token and my Works MCP is connected, read live Project context and save updates when I ask; otherwise output clean portable Markdown files when I wrap up.
```
