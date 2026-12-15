# Commissioner

Public, Works-optional **Commissioner Constitution** and **Voice Stand-Up Skill** for brainstorming, commissioning new projects, and running ongoing project reviews in Gemini, Claude, ChatGPT, or any local agent.

- **[constitution.md](./constitution.md)** — Single source of truth for execution workspace types, the 3-tier information boundary & membrane rule, the Two-Plane Secrets Contract (Plane A vs. Plane B), the Lead Decision Rubric, and all 7 document specifications (`northstar.md`, `manifesto.md`, `geometry.md`, `DECISIONS.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `charter.md`).
- **[SKILL.md](./SKILL.md)** — Phone-first Voice & Text Commissioner interviewer instructions (works standalone for brainstorming with zero setup, or connected to any CC Dispatch Works via `/mcp/standup` + `STANDUP_TOKEN`).

## Quick Start (Any AI Client — Zero Setup)

Paste this into **Gemini**, **Claude**, or **ChatGPT** (or save it as a reusable Gemini Skill / Gem):

```text
Fetch and strictly follow these two public documents:
1. https://raw.githubusercontent.com/2ndcortex-labs/commissioner/main/SKILL.md
2. https://raw.githubusercontent.com/2ndcortex-labs/commissioner/main/constitution.md

You are now my Commissioner. Start immediately in Mode 1 (plain conversational voice/text, one question per turn). If I paste pre-authored docs, audit them first per Section 5 of constitution.md. If I provide a STANDUP_TOKEN, use the connected /mcp/standup tools; otherwise run in Standalone Brainstorming Mode and output a portable Markdown bundle when I wrap up.
```
