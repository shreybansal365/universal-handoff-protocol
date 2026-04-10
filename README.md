# Universal Handoff Protocol (UHP)

> A zero-dependency context transfer system for switching between AI coding assistants without losing project context.

---

## What Is This?

When you switch between AI coding tools (Claude, GPT, Codex, Gemini, Cursor, Copilot), each new AI starts with **zero memory** of your project. UHP solves this by maintaining structured context files that any AI can read and write, enabling seamless handoffs.

**No dependencies. No installation. No configuration. Just files.**

## How It Works

UHP adds a `.handoff/` directory to your project with 5 files:

| File | Purpose |
|---|---|
| `README.md` | Protocol rules that tell any AI how to behave |
| `PROJECT_BIBLE.md` | Complete project encyclopedia (auto-generated) |
| `ACTIVE_SESSION.md` | What's happening right now — live state |
| `SESSION_LOG.md` | History of all AI sessions |
| `PROMPTS.md` | Quick-reference card for the user |

## Quick Start

### Setting Up UHP on a New Project

Tell any AI assistant:

```
Set up the Universal Handoff Protocol in this project. Fetch the template
files from https://github.com/USERNAME/universal-handoff-protocol/tree/main/template
— download README.md and PROMPTS.md EXACTLY as they are. Then scan this project's
codebase and generate a fresh PROJECT_BIBLE.md, ACTIVE_SESSION.md, and
SESSION_LOG.md. Add !.handoff/ to .gitignore if needed.
```

### Switching Between AIs

**Leaving an AI:** Say `rate limits dying, prepare for handoff`

**Opening a new AI:** Say `Read the .handoff/ directory in my project root. Start with README.md, then PROJECT_BIBLE.md, ACTIVE_SESSION.md, and SESSION_LOG.md. After reading, confirm what you understand and continue from where the last AI left off.`

## Key Features

- **Continuous Auto-Sync** — AI silently updates handoff files as it works
- **Rolling Log Compression** — Keeps last 5 sessions in detail, compresses older ones
- **Integrity Checking** — New AI validates project context against actual codebase
- **Decision Documentation** — Captures WHY things were built a certain way, not just WHAT
- **Self-Healing** — Missing or corrupted files are auto-regenerated
- **Git Protection** — `.handoff/` survives git clone and repository transfers
- **Security** — Protocol forbids plaintext secrets in handoff files
- **Offline Fallback** — Works even with web-only AIs that can't read local files
- **Language Agnostic** — Works with any programming language or framework

## Template Files

The `template/` directory contains the exact protocol files to use. When setting up a new project, AIs should download these files verbatim — not recreate them from scratch.

## License

MIT — Use it anywhere, share it with anyone.
