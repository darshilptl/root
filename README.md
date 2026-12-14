# Root

**An AI agent that lives in your operating system.**

Most agents ask you to trust the model. Root is designed so you don't have to.

Root takes a request in plain language and carries it out on your computer, across files, the shell and desktop apps. It remembers you, learns from what worked and suggests what to do next. It runs offline by default, and nothing acts without passing a security layer the model can't reach.

> **Status: in development.** The architecture is complete, and the build starts with the foundation. There is no public release yet. This page describes what Root is designed to do; the source is private.

## Why Root

Today's coding agents are very good inside a project. Your computer is bigger than a project.

An agent that works across the whole machine needs three things: to know its user, to keep working without a connection, and to be safe even when the model is wrong. Root is designed around the third, because the first two aren't worth much without it.

## What sets it apart

### The model can't approve itself
Root separates thinking from authority. The model proposes an action, and a separate Rust process, running as a different system user, decides.

- **Every tool call is checked** before it runs. No answer means no.
- **Approval is exact.** Each approved command gets a signed, single-use permit for that command and nothing else.
- **Commands run in a sandbox** enforced by the kernel, with the network off unless a rule allows it.
- **Every decision is recorded** in an append-only log that shows tampering.
- **Root can't rewrite its own rules.** Policy and API keys stay out of the agent's reach.
- **Failure is safe.** If a security component stops, Root stops acting.

### It learns from outcomes
Root doesn't only count how often a skill is used. It's designed to learn whether the skill worked.

- Accepting, correcting or ignoring a result all teach it something.
- Useful skills rise, and stale ones retire.
- What it learns stays on your machine as readable knowledge. No model is retrained.

### It notices, then asks
Root is designed to spot routines in how you work and offer to take them over. Suggestions are always shown and never acted on without a yes. If you keep turning one down, Root gets quieter.

### It works offline
A small local model handles thinking on an ordinary laptop: the target is 8 GB of memory and no graphics card. Connecting a larger model from another provider is planned as an option. A better model will make Root more capable, never more privileged.

## What you could ask

| You say | Root's job |
|---|---|
| "Find the files that mention the login bug and summarise them." | Search, read and answer, without changing anything |
| "Open my project, start the server and tell me if it fails." | Run programs and report the cause |
| "Sort my downloads, but ask before deleting." | Work through the files and stop at the step you care about |
| "Every Friday, collect this week's notes into a report." | Schedule the job and run it through the same checks |
| "Do it the way I liked last time." | Use what it remembers and what worked |

## Architecture

```mermaid
flowchart LR
  You(["You"]) <--> UI["Terminal and desktop apps<br/>TypeScript"]
  UI <--> Core["Core<br/>Python, sandboxed<br/>reasoning, memory, learning"]
  Core <--> Model["Local model<br/>llama.cpp"]
  Core -->|"proposes an action"| Guard["Security daemon<br/>Rust, separate user<br/>policy, approvals, audit"]
  UI <-->|"your approval"| Guard
  Guard -->|"permits one action"| Run["Sandboxed command"]
  Run -->|"result, marked untrusted"| Core
```

Each language has one job:

| Layer | Language | Owns | Never does |
|---|---|---|---|
| Interfaces | TypeScript | What you see and steer | Reason or run commands |
| Core | Python | Reasoning, memory, learning, scheduling | Decide its own permissions |
| Security | Rust | Decisions, sandboxing, the audit log | Talk to the model |

Approval requests go straight from the security daemon to you. They never pass through the core, so the agent can't answer for you.

## How a request flows

1. **You ask** in the terminal or the desktop app, by text or voice.
2. **The core builds context** from the conversation, relevant memories and the skills that fit.
3. **The model proposes** an answer or an action.
4. **The security daemon decides:** allow, deny or ask you. The decision is recorded first.
5. **The action runs** in a fresh sandbox, with only the access it needs.
6. **The result returns as untrusted data**, because a file or web page can carry instructions aimed at the model.
7. **The loop continues** until the task is done. You can stop it at any moment.
8. **Root reflects** in the background, without slowing you down.

## Tech stack

| Area | Technology |
|---|---|
| Core | Python, Pydantic, asyncio |
| Security | Rust, bubblewrap, seccomp |
| Local model | llama.cpp, Qwen3 4B |
| Memory and search | SQLite, full-text and vector search |
| Terminal app | TypeScript, React, OpenTUI |
| Desktop app | TypeScript, React, Tauri |
| Communication | JSON-RPC over local sockets, with typed contracts generated from one source |
| Extensions | Model Context Protocol (MCP) |
| Repository | Turborepo, pnpm, uv, Cargo |

## Roadmap

| Stage | What it brings | State |
|---|---|---|
| Architecture | Decisions, security design, first specifications | Done |
| 1. Foundation | Isolated toolchain and quality checks | Next |
| 2. First working Root | Local model, shell, approvals, sandbox | Specified |
| 3. Daily use | Saved conversations, file editing, terminal app | Planned |
| 4. Memory | Long-term memory and skills | Planned |
| 5. Desktop | The desktop app | Planned |
| 6. Operating system | App control, MCP, scheduling, voice | Planned |
| 7. Learning | Outcome-based learning and proactive suggestions | Planned |

Linux comes first, then macOS, Windows, cloud and mobile.

## Principles

- **You stay in control.** You can see, stop or refuse anything.
- **Private by default.** Nothing phones home, and nothing leaves your machine unless you allow it.
- **Specified before it's built.** Every part is designed, checked against its sources and tested against its specification.
- **Simple over clever.** One job per component, with clear boundaries between them.

## Credits

Root stands on excellent open-source work:

- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** by Nous Research: the model for Root's agent loop, memory, skills and desktop chat
- **[OpenCode](https://github.com/anomalyco/opencode)** and **[OpenTUI](https://github.com/anomalyco/opentui)** by Anomaly: permission patterns, context compaction and the terminal interface
- **[Codex](https://github.com/openai/codex)** by OpenAI: the Linux sandbox design
- **[Monocode](https://github.com/hardbeat920/monocode)**: the desktop shell and multi-session layout
- **[Hex](https://github.com/anomalyco/hex)** by Anomaly: the approach to local speech input

Root adds its own security daemon, signed permits, tamper-evident audit log, outcome-based learning and proactive layer. Any code adapted from these projects will carry its original licence and credit.

## Author

Designed and built by **Darshil Patel**. For a walkthrough of the architecture, write to [pateldarshilwork@gmail.com](mailto:pateldarshilwork@gmail.com).

© 2026 Darshil Patel. All rights reserved.
