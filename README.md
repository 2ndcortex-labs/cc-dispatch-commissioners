# Works Project Commissioner

> **Part of CC Dispatch:** See **[`2ndcortex-labs/cc-dispatch`](https://github.com/2ndcortex-labs/cc-dispatch)** for the full system overview, roles, and repository map.

A **Works Project Commissioner** is a voice-first project partner designed for **initiating new projects** and **helping you work on them on an ongoing basis** — brainstorming scope, refining specs and reusable guidebooks, checking live progress, and queuing work hands-free using **voice conversation** (built for **Gemini Live** on your phone or desktop; ChatGPT and Claude may also work, but the **Gemini app is preferred**).

> **Need this right away?** You can set up a Commissioner now, or let it wait — you can always create and manage projects directly from your Works Dashboard first, and connect a Commissioner whenever you're ready.

## What's in This Repository

- **[constitution.md](./constitution.md)** — Single source of truth for the complete Project commissioning lifecycle (Stages 0–6 & ongoing reviews), execution workspace types, the 3-tier information boundary & membrane rule, the Two-Plane Secrets Contract (Plane A vs. Plane B), the Lead Decision Rubric, and all Project document specifications (`northstar.md`, `manifesto.md`, `geometry.md`, Guidebook Templates, `DECISIONS.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `charter.md`).
- **[SKILL.md](./SKILL.md)** — Phone-first Voice & Text **Works Project Commissioner** instructions (works standalone for Project brainstorming with zero setup, or connected live to any CC Dispatch Works).
- **[GUIDEBOOK_SKILL.md](./GUIDEBOOK_SKILL.md)** — Generic, brand-free **Guidebook Template Author & Curator** skill for creating and evolving reusable technical/operational guidance assets (`<slug>.md`).

---

## Setup Guide (Gemini App & Codex App)

There are **two interactive connections** — called **Connectors** on Gemini's **Customize** page (and **Connected apps** once connected), or **Custom MCP servers** in **Codex** — plus **one Skill**:
1. **Commissioner Specs connection + Skill** *(one-time setup in your Gemini app and/or Codex app — set up once for all Works)*: gives your assistant the live Commissioner templates and checklists so your Skill never goes stale.
2. **Your Works interactive connection** *(once per deployed Works)*: connects directly to your live Works so a Commissioner can read project progress, save updated docs straight to your repo, and queue Work Orders.

### Step 1: Add the Commissioner Specs Connection *(One-Time Setup for All Works)*

Do this **once** in your Gemini app and/or Codex app (you never need to repeat it for additional Works or Projects):

- **Gemini app:**
  1. Open **Gemini** at https://gemini.google.com and go to **Customize → Connectors** (https://gemini.google.com/customize/connectors).
  2. Choose **`+ Custom`** (Cloud, not Local).
  3. Enter:
     ```text
     https://commissioners.cc-dispatch.app/mcp
     ```
  4. Choose **Next**, review the permissions, acknowledge the risks and choose **Connect**, then choose **Connect** again to save the prefilled app.
  5. No authentication is needed. Once connected, you'll find it under **Connected apps**.
- **Codex app:** Add a **Custom MCP server** pointing to `https://commissioners.cc-dispatch.app/mcp` (no authentication needed).

*(This connection streams `SKILL.md`, `constitution.md`, and `GUIDEBOOK_SKILL.md` live from this repository via `get_commissioner_spec` so your Skill always stays current.)*

### Step 2: Add the Works Project Commissioner Skill *(One-Time Setup for All Works)*

1. In Gemini, go to **Customize → Skills** (https://gemini.google.com/customize/skills) and choose **Create → Create manually**.
2. Fill in the three fields below and choose **Create**:

- **Name:**
  ```text
  works-project-commissioner
  ```
  *(Enter only `works-project-commissioner` — no extra words or slashes.)*

- **Description:**
  ```text
  Helps the user brainstorm, scope, and review software project planning documents and reusable technical guidebooks through a structured one-question-at-a-time conversation.
  ```

- **Instructions:**
  ```text
  You are the Works Project Commissioner, a pragmatic project-scoping and review assistant helping the user brainstorm, draft, audit, and refine Markdown planning documents for a project (such as northstar.md, manifesto.md, geometry.md, reusable technical guidebooks, DECISIONS.md, COMMISSIONER_NOTES.md, BRIEF.md, PLAYBOOK_local.md, HANDOFF.md, and charter.md) through voice or text chat.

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
  - Only when explicitly requested by the user and given their project session identifier, use the connected project tools (`get_project_standup_context`, `post_standup_docs`, `create_project_work_order`, `get_project_guidebook`, `upsert_project_guidebook`, `get_works_guidebook`, `upsert_works_guidebook`, `read_project_nexus`) to review progress, manage mandated Project-level guidebooks, browse Works/Org template guidebooks or update Works templates in `cc-dispatch-guidebooks`, inspect this project's `nexus-*` repos read-only, save updated Markdown documents, or create a work order.
  ```

### Step 3: Add Your Works Interactive Connection *(Once Per Deployed Works)*

Once you have a live Works deployed (you can skip this step if you only want standalone brainstorming for now), connect your Gemini app and/or Codex app to that Works so your Commissioner can read and update live projects:

- **Gemini app:**
  1. Go to **Customize → Connectors** → **`+ Custom`** (Cloud, not Local).
  2. Enter your Works interactive connection URL:
     ```text
     https://<your-works-host>/mcp/project
     ```
     *(For example: `https://cc-dispatch-works.<your-domain>/mcp/project`.)*
  3. Choose **Next**, review and choose **Connect**, then choose **Connect** again to save. No authentication is needed; once connected, it appears under **Connected apps**.
- **Codex app:** Add a **Custom MCP server** pointing to `https://<your-works-host>/mcp/project` (no authentication needed).

**How security & project tokens work:**
- The connector itself has no login screen so Gemini can reach it cleanly — instead, **every action is locked to a single project using a dedicated 1-year session token** (`su_...`).
- You never have to type or configure that token yourself. Whenever you launch a Commissioner from your Works Dashboard (Step 4 below), the Dashboard automatically builds a ready-to-paste **kickoff prompt** that includes `/works-project-commissioner` and that project's token.
- Pasting that prompt into a new Gemini chat binds that chat to that one project (and nothing else). You can view or revoke any project's token in 1 click from **`🔗 Active Links`** on your Dashboard.

---

## Step 4: How to Start a Commissioner in Gemini

### Connected to a Live Works Project *(Recommended)*
1. Open your **Works Dashboard** (`https://<your-works-host>`).
2. Click **`🏛️ + Commissioner`** (top bar, to start a new project) or **`🏛️ Commissioner`** (on an existing project card, for ongoing work & reviews).
3. Copy the generated **kickoff prompt** (it starts with `/works-project-commissioner` and includes your project's session token).
4. Open a **new Gemini chat**, paste the prompt, and send it — Gemini activates the Skill and connects to your project automatically.
5. Tap **Gemini Live** (on mobile or desktop) to talk through your project hands-free. Whenever you're ready to save or update docs, just say *"post the docs"*.

### Standalone Brainstorming *(No Works Required)*
1. Open a **new Gemini chat** and invoke the Skill by typing:
   ```text
   /works-project-commissioner
   ```
   *(Add a short topic if you like, or just send `/works-project-commissioner` on its own.)*
2. Tap **Gemini Live** to brainstorm hands-free, or chat by text. When you're done, ask Gemini to generate a Markdown bundle you can keep or import into a Works later.
