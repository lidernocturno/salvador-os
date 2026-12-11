# Salvador OS

A personal **multi-agent operating layer**. I describe what I need — in chat or by voice — and a team of AI agents plans it, builds it, and checks each other's work. Usually a first draft lands in minutes while I'm still talking to the system.

Built and run by a solo security consultant to automate real work for small businesses.

## What it does

- Ask in plain language, by **text or voice**, for things like: a landing page, a sales chatbot, a short promo video, a script, or a research brief.
- The request is **routed to the right agent**, built, and **independently verified** before it is called done.
- It runs on a small fleet of always-on machines, so work keeps moving even when I step away, and picks back up after a restart.

## Team roles

| Role | Does |
|------|------|
| **Orchestrator** | Receives the request, splits it into tasks, assigns each one. |
| **Managers** | Domain leads (research, development, business) that delegate within their area. |
| **Researcher** | Gathers and compares sources before anything gets built. |
| **Developer** | Writes and edits the code or content. |
| **Voice bots** | Take requests and give updates by phone / voice. |

> **Core rule:** the agent that *does* a task never *closes* it — a different agent verifies the result first.

## Flow

```mermaid
flowchart LR
  U[Request: text or voice] --> O[Orchestrator]
  O --> A[Assign to the right agent]
  A --> X[Execute]
  X --> V[Independent verification]
  V -- pass --> D[Deliver]
  V -- needs work --> A
```

## Tools (by name)

Grok · Claude · Codex · Hermes · OpenClaw · n8n · Tailscale · Coolify · Obsidian.

Several model families are orchestrated side by side, each picked for the job and with automatic fallback — Grok is a first-class "manager" agent in the system.

## Lessons learned

- **Token economy.** Local tools do the heavy compute; the agents orchestrate and review. Cheaper and faster.
- **Separate machines by function.** Don't mix roles on one box — it's easier to reason about and to secure.
- **Security first.** Least privilege, secrets never in code, and human approval for anything risky (sending, paying, deleting).
- **Verification is a role, not an afterthought.** Cross-checking between agents catches more than any single agent would.

## About

Pentester & security consultant building practical multi-agent automation for small businesses in Mexico.
Site: [lidernocturno.dev](https://lidernocturno.dev)

---

*This repository is a high-level overview of the system's design. It intentionally contains no code, configuration, credentials, or infrastructure details.*
