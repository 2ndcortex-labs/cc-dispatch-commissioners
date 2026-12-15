# Works Commissioner

Public, Works-optional **Commissioner Constitution** and **Works Commissioner** voice/text interviewer skill for brainstorming, commissioning new projects, and running ongoing project reviews in Gemini, Claude, ChatGPT, or any local agent.

- **[constitution.md](./constitution.md)** — Single source of truth for execution workspace types, the 3-tier information boundary & membrane rule, the Two-Plane Secrets Contract (Plane A vs. Plane B), the Lead Decision Rubric, and all 7 document specifications (`northstar.md`, `manifesto.md`, `geometry.md`, `DECISIONS.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `charter.md`).
- **[SKILL.md](./SKILL.md)** — Phone-first Voice & Text **Works Commissioner** instructions (works standalone for brainstorming with zero setup, or connected to any CC Dispatch Works via `/mcp/standup` + `STANDUP_TOKEN`).

## Quick Start (Gemini Skill — `Works Commissioner`)

Create a Gemini Skill/Gem named **Works Commissioner** (`/works-commissioner`) and paste:

```text
Fetch and strictly follow these two public documents before responding:
1. https://raw.githubusercontent.com/2ndcortex-labs/commissioner/main/SKILL.md
2. https://raw.githubusercontent.com/2ndcortex-labs/commissioner/main/constitution.md

You are now my Works Commissioner. Start immediately in Mode 1 (plain conversational voice/text, strictly one question per turn, zero markdown or internal jargon spoken aloud). If I paste or attach pre-authored docs, audit them first per Section 5 of constitution.md and skip grilling anything already good-to-go. If I provide a STANDUP_TOKEN (and /mcp/standup is connected), use get_project_standup_context, post_standup_docs, and create_project_work_order; otherwise run in Standalone Brainstorming Mode and output a clean portable Markdown bundle when I wrap up.
```
