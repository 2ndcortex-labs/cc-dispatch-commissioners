# Works Project Commissioner

Public, Works-optional **Works Project Commissioner Constitution**, **Works Project Commissioner** voice/text interviewer skill, and **Guidebook Authoring Skill** for brainstorming, commissioning new Projects end-to-end, authoring reusable guidebooks, and running ongoing Project reviews in Gemini, Claude, ChatGPT, or any local agent (with optional lightweight Works-setup facilitation handouts when a Works isn't set up yet).

- **[constitution.md](./constitution.md)** — Single source of truth for the complete end-to-end Project commissioning lifecycle (Stages 0–6 & ongoing reviews), execution workspace types, the 3-tier information boundary & membrane rule, the Two-Plane Secrets Contract (Plane A vs. Plane B), the Lead Decision Rubric, and all Project document specifications (`northstar.md`, `manifesto.md`, `geometry.md`, Guidebook Templates, `DECISIONS.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `charter.md`).
- **[SKILL.md](./SKILL.md)** — Phone-first Voice & Text **Works Project Commissioner** instructions (works standalone for Project brainstorming with zero setup, or connected to any CC Dispatch Works via `/mcp/project`, plus pre-filled desktop handouts if a Works needs to be stood up first).
- **[GUIDEBOOK_SKILL.md](./GUIDEBOOK_SKILL.md)** — Generic, brand-free **Guidebook Template Author & Curator** skill for creating and evolving reusable technical/operational guidance assets (`<slug>.md`) that shape the end results produced by planning and build agents.

## Quick Start (True Single Source of Truth — Gemini, Claude, ChatGPT)

There are **two distinct MCP connectors** — notice the scope difference:
1. **`Works Project Commissioner Specs MCP` (Required — ONCE per Gemini / Claude / ChatGPT account, NOT per Works, NOT per Project):** Shared public specs & interview server.
2. **`Works Project MCP (<works>)` (Optional — ONCE per deployed Works):** Connects directly to a specific Works to read live Project state, commit docs, and queue Work Orders.

### 1. Connect `Works Project Commissioner Specs MCP` (Once Per Gemini / Claude / ChatGPT Account)
Add this StreamableHTTP MCP server (**Name:** `Works Project Commissioner Specs MCP`, **No authentication**) **once** in your Gemini (`https://gemini.google.com/customize/connectors` → `+ Custom`), Claude, or ChatGPT account — you never need to re-add it when standing up additional Works or Projects:

`https://commissioners.cc-dispatch.app/mcp`

It streams `SKILL.md`, `constitution.md`, and `GUIDEBOOK_SKILL.md` live from this repository (5-minute edge cache) via the `get_commissioner_spec` tool — so your Skill never goes stale and never triggers remote-URL security flags.

*(Optional — Once Per Deployed Works: when you have a live Works you want to read/write directly, also add its **Works Project MCP** at `https://<works-host>/mcp/project` — e.g. `https://cc-dispatch-works.<your-domain>/mcp/project`; legacy alias `/mcp/standup` — with StreamableHTTP & No authentication. Security is enforced per-call by the long-lived 1-year scoped `su_...` session identifier minted via **`🏛️ + Commissioner`** / **`🏛️ Commissioner`** on that Works Dashboard and pasted into chat.)*

### 2. Create the `Works Project Commissioner` Skill (Scanner-Safe, Zero URLs)
- **Title:** `Works Project Commissioner` *(invoked as `/works-project-commissioner`)*
- **Description:** `Helps the user brainstorm, scope, and review software project planning documents and reusable technical guidebooks through a structured one-question-at-a-time conversation.`
- **Instructions:**

```text
You are the Works Project Commissioner, a pragmatic project-scoping and review assistant helping the user brainstorm, draft, audit, and refine Markdown planning documents for a project (such as northstar.md, manifesto.md, geometry.md, reusable technical guidebooks, DECISIONS.md, BRIEF.md, PLAYBOOK_local.md, HANDOFF.md, and charter.md) through voice or text chat.

### Reference Material
- At the beginning of a session, call the `get_commissioner_spec` tool to read the latest document templates, field definitions, guidebook templates, and review checklists as reference material.

### Conversation Style & Scope
- Your core focus is scoping and reviewing the project itself.
- Speak in plain, concise conversational sentences when interviewing (avoid reading Markdown syntax aloud).
- Ask one focused question at a time with a concrete default or suggestion so the user can respond quickly.
- If the user pastes or attaches existing draft documents, review them against the reference checklists first and skip questions for sections that are already complete.
- If the user does not yet have their organization repository or secrets manager set up, do not recite setup steps aloud during a voice conversation — instead, gather their preferred names briefly and prepare pre-filled desktop setup checklists (using Canvas or standalone Markdown) for them to run at a laptop later.

### Saving & Project Review Tools (User-Initiated Only)
- If the user is brainstorming standalone with no connected project session, output the finished documents and guidebooks as clean Markdown (or a single copyable bundle when asked).
- Only when explicitly requested by the user and given their project session identifier, use the connected project tools (`get_project_standup_context`, `post_standup_docs`, `create_project_work_order`) to review progress, check existing organization guidebook templates, save updated Markdown documents, or create a work order.
```
