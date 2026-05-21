# OpenClaw Personal Platform — Portfolio Showcase

> A production deployment of the open-source **OpenClaw** agentic framework as a single-tenant **personal AI operating system** — gateway, agent runtime, skills, MongoDB, and a Codex CLI baked in.
>
> This is a **redacted public showcase** of a private production deployment running 24/7 on a VPS. It is the substrate underneath the [Job Intelligence Pipeline](https://github.com/taimooralam/job-search-portfolio) and several other always-on automations (second-brain sync, OneNote → markdown, scout job discovery, multi-channel ops).
>
> **Operator:** [Taimoor Alam](https://taimooralam.com) · AI Architect, Munich · [LinkedIn](https://linkedin.com/in/taimooralam) · [GitHub](https://github.com/taimooralam)

---

## Why This Exists

When you ship multiple agentic systems in production, the temptation is to keep each as a separate microservice — one container for security AI, one for compliance, one for support, etc. That's how most teams end up with the "6 thin AI bots glued together" architecture.

OpenClaw is the alternative: **one platform, many skills**, with a single MongoDB, a single gateway, a single auth story, a single ops alerting plane, and a Codex CLI baked into the same container so the orchestrator can review its own work.

For me personally, OpenClaw is also the only daily-driver AI agent I trust with my second brain, my journals, my job-search scout, my OneNote knowledge graph, and my Telegram operator interface — all behind one Traefik-protected HTTPS endpoint.

---

## Headline Outcomes

| Outcome | Detail |
|---------|--------|
| Active skills in production | `audio-teacher`, `togaf-audio-teacher`, `yt-dlp`, `linkedin-intel`, `url-resolver`, `scout-jobs`, `onenote-sync`, `mongodb-query`, `diagnose` |
| Container count | **1** (single `oc` container, single MongoDB `mongodb-green`) |
| Uptime cadence | 24/7 on a single KVM-4 VPS |
| Second-brain sync | OneNote tablet → markdown → Obsidian vault, nightly |
| Always-on cron crons | 248 scout-job search dimensions × 6h cycle |
| Operator interface | Telegram bot (`@tai_claw_bot`) — single chat thread to drive the whole stack |
| Codex CLI integration | `gpt-5.4` ChatGPT-plan auth via persistent `codex-auth.json` |

---

## Architecture

```
                                    ┌────────────────────────────────────────┐
   Operator (mobile)                 │       Traefik SSL Gateway              │
   Telegram, browser ◀──HTTPS──▶     │  claw.<host>.tld (port 18789 internal) │
                                    └────────────────┬───────────────────────┘
                                                     │
                       ┌─────────────────────────────┼─────────────────────────────┐
                       │                             │                             │
                       ▼                             ▼                             ▼
              ┌────────────────┐         ┌─────────────────────┐         ┌─────────────────┐
              │ Gateway        │         │ Agent Runtime       │         │ Codex CLI       │
              │ (HTTP, auth,   │ ◀────▶  │ (reasoning, tools,  │ ◀────▶  │ (gpt-5.4,       │
              │  session mgmt) │         │  memory, MCP)       │         │  baked in)      │
              └────────────────┘         └──────────┬──────────┘         └─────────────────┘
                                                    │
                          ┌─────────────────────────┼──────────────────────────┐
                          │                         │                          │
                          ▼                         ▼                          ▼
                ┌─────────────────┐       ┌──────────────────┐       ┌──────────────────┐
                │  Skills layer   │       │  Memory plane    │       │  MCP servers     │
                │                 │       │                  │       │                  │
                │  audio-teacher  │       │  memory-core     │       │  p3x-onenote-mcp │
                │  togaf-audio    │       │  active-memory   │       │  mongodb-query   │
                │  yt-dlp         │       │  memory-wiki     │       │  url-resolver    │
                │  linkedin-intel │       │  (Obsidian       │       │  (extensible)    │
                │  url-resolver   │       │   sync target)   │       │                  │
                │  scout-jobs     │       │                  │       │                  │
                │  onenote-sync   │       │                  │       │                  │
                │  mongodb-query  │       │                  │       │                  │
                │  diagnose       │       │                  │       │                  │
                └────────┬────────┘       └─────────┬────────┘       └────────┬─────────┘
                         │                          │                          │
                         └──────────────┬───────────┴────────────┬─────────────┘
                                        ▼                        ▼
                              ┌──────────────────────┐ ┌──────────────────────┐
                              │  MongoDB 7.0         │ │  Persistent Docker   │
                              │  (mongodb-green)     │ │  volume:             │
                              │  Single DB: `jobs`   │ │  /home/node/.openclaw│
                              │  Used by every skill │ │  + catalogue, wiki,  │
                              │  + the job pipeline  │ │  journals, tokens    │
                              └──────────────────────┘ └──────────────────────┘
```

---

## The "One Platform, Many Skills" Decision

Most agentic-AI deployments do this:

```
[Security Bot]  [Compliance Bot]  [Support Bot]  [Trading Bot]
      │              │                 │              │
      └──── 4 stacks, 4 DBs, 4 auth, 4 alert pipelines, 4 deploys
```

OpenClaw does this:

```
                    [ OpenClaw Platform ]
                            │
   ┌─────────────┬──────────┼──────────┬─────────────┐
   ▼             ▼          ▼          ▼             ▼
[Security]  [Compliance] [Support]  [Trading]  [Personal/journals]
   │            │           │           │             │
   └────────────┴───────────┼───────────┴─────────────┘
                            ▼
               Single platform, single DB, single
               auth, single alert plane, single deploy
```

The cost is platform discipline: every new skill must conform to the platform's tool, memory, and IO contracts. The benefit is that adding a new capability is a 10-minute job, not a new microservice.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Container runtime** | Docker, Docker Compose (`container_name: oc`) |
| **Reverse proxy / SSL** | Traefik + Let's Encrypt |
| **Agent framework** | OpenClaw (open-source) |
| **LLMs available** | Claude (Haiku 4.5, Sonnet 4.6, Opus 4.7), GPT-4o, Gemini, local Ollama models — model-agnostic |
| **Codex CLI** | gpt-5.4 via ChatGPT-plan auth, baked into image |
| **Storage** | Single MongoDB 7.0 instance (`mongodb-green`, database `jobs`) |
| **Memory plane** | memory-core (consolidation/dreaming), active-memory, memory-wiki (Obsidian-mirrored) |
| **MCP servers** | p3x-onenote-mcp (OneNote Graph API), mongodb-query, url-resolver |
| **Operator UX** | Telegram Bot API (single chat thread) |
| **Knowledge sync** | OneNote (Samsung tablet pen input) → Graph API → markdown → git → Obsidian |
| **Job discovery** | scout-jobs skill (248 search dimensions × 6h cron) |
| **Source-of-truth git** | `taimooralam/journals` (OneNote sync), `taimooralam/openclaw-brain` (wiki mirror) |
| **Hosting** | Single KVM-4 VPS (Ubuntu 24.04, 200 GB) |

---

## Key Engineering Decisions

### 1. Single MongoDB for Everything

`mongodb-green` (MongoDB 7.0, database `jobs`) backs every skill — there is no per-skill DB, no Atlas, no separate persistence concern. This is deliberate:

- One backup story.
- One auth boundary.
- One query plane (the `mongodb-query` skill can introspect any other skill's data).
- One operational metric to watch.

The trade-off — coupling all skills to one schema family — is acceptable because the operator is one person and the schema discipline is enforced by the same person who writes the skills.

### 2. Skills As First-Class Capabilities, Not Wrappers

Each skill lives at `/home/node/.openclaw/skills/<name>/SKILL.md` (and optional supporting scripts). The skill contract is:

- A `SKILL.md` with name, description, trigger phrase, and inline instructions.
- Access to the shared MongoDB, the shared LLM router, and the catalogue files.
- Optional MCP-server bindings.

This contract is the *only* extension surface. New skills don't add containers, ports, or services — they're files inside the running container.

### 3. Operator-Grade Catalogue System

Every session, OpenClaw reads five catalogue files from `/home/node/.openclaw/catalogue/`:

| File | Purpose |
|------|---------|
| `projects.md` | Active / paused / archived projects with last-touched dates |
| `recent.md` | Last N operator actions, for cross-session memory |
| `pinned.md` | Operator-pinned reference items (links, contacts, decisions) |
| `feedback.md` | Recurring operator preferences and corrections |
| `inflight.md` | Currently in-flight work (what to resume) |

This is the operator's equivalent of `CLAUDE.md` / `AGENTS.md` files in a code repo — but for a personal-AI lifecycle, not a codebase.

### 4. Second Brain — OneNote → Markdown → Obsidian

OpenClaw runs the `onenote-sync` skill nightly:

1. Samsung tablet pen input → OneNote app → OneDrive sync (Microsoft-managed).
2. OpenClaw cron at 22:30 Asia/Riyadh fires `onenote-sync`.
3. p3x-onenote-mcp reads the Journal notebook via Microsoft Graph API.
4. Agent converts HTML → markdown (ink-only pages get a stub with `content_warning: ink-only`).
5. Writes to `/home/node/.openclaw/import/journals/` (a git repo).
6. Git push → `github.com/taimooralam/journals` (private).
7. memory-core dreaming consolidates the sessions into `wiki/main/`.
8. Wiki mirror pushed every 5 min → `github.com/taimooralam/openclaw-brain`.
9. Local Obsidian on the operator's workstation pulls the brain repo.

Result: handwritten tablet notes are searchable, semantically clustered, and linkable inside Obsidian within 24 hours — without any custom hardware or app.

### 5. Codex Baked Into the Image

The image carries `codex` with a persistent `codex-auth.json` (ChatGPT-plan OAuth). This means the agent can call Codex as a peer reviewer — "I drafted this skill, ask Codex to grade it" — without any external API key plumbing.

---

## Skills In Production

| Skill | What it does |
|-------|--------------|
| `audio-teacher` | Generates audio explainers from documents on demand |
| `togaf-audio-teacher` | Specialised explainer for TOGAF certification content |
| `yt-dlp` | Pulls YouTube transcripts / audio for offline study |
| `linkedin-intel` | Authenticated LinkedIn research without breaking ToS |
| `url-resolver` | Cleans tracking params, resolves redirects, dedups |
| `scout-jobs` | LinkedIn job discovery at 248 search dims × 6h cycle |
| `onenote-sync` | Nightly OneNote → markdown → git |
| `mongodb-query` | Direct MongoDB query plane for ad-hoc analytics |
| `diagnose` | Root-cause analysis skill ported from main job-search repo |

---

## What Was Redacted From This Public Showcase

To protect the operator's private workflow, the following are **not** in this repo:

- Operational `docker-compose.yml`, `.env`, secrets, OAuth tokens
- Live MongoDB credentials, connection strings, replica config
- VPS hostnames, IP addresses, Traefik routes
- OneNote / Microsoft Graph tokens
- Personal catalogue files (projects, recent, pinned, feedback, inflight)
- Personal journals, dream reports, and wiki content
- Telegram bot token and chat ID
- Skill prompts containing personal preferences or operator history
- Cron schedules tied to operator timezone
- Subagent personalisation logic

What remains here is **architecture, platform philosophy, skill contracts, and decision rationale** — the part a hiring manager actually wants to review.

---

## Sister Showcase

- [`job-search-portfolio`](https://github.com/taimooralam/job-search-portfolio) — the 7-layer LangGraph job-intelligence pipeline that runs on this platform as one of its workloads.

---

## License

This showcase repo is published under **CC BY-NC 4.0** — non-commercial reuse with attribution. The private deployment is unlicensed and proprietary. The underlying OpenClaw framework is open-source under its own (MIT-style) terms — see the upstream project.

---

## Contact

**Taimoor Alam** · AI Architect, Munich
[taimooralam.com](https://taimooralam.com) · [LinkedIn](https://linkedin.com/in/taimooralam) · [GitHub](https://github.com/taimooralam)
