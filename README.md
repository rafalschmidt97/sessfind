![Rust](https://img.shields.io/badge/rust-stable-orange?logo=rust)
![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey)
[![sessfind](https://img.shields.io/crates/v/sessfind?label=sessfind)](https://crates.io/crates/sessfind)
[![sessfind-semantic](https://img.shields.io/crates/v/sessfind-semantic?label=sessfind-semantic)](https://crates.io/crates/sessfind-semantic)

# sessfind

**CLI tool to search and resume AI sessions across GitHub Copilot, Claude Code, OpenCode, Cursor, and Codex.**

*GitHub Copilot · Claude Code · OpenCode · Cursor · Codex*

[letsdev.it](https://letsdev.it)

![sessfind demo — search and resume an AI coding session](docs/assets/tui-demo.webp)

📖 **[Full Documentation](https://letsdev-it.github.io/sessfind/)**

---

`sessfind` indexes and searches your AI assistant sessions from **GitHub Copilot**, **Claude Code**, **OpenCode**, **Cursor**, and **Codex** in one place, and lets you **resume** a session from the UI or CLI. Ever had a conversation about a topic days ago and could not find it? `sessfind` is for that.

## Features

- Full-text search (BM25 ranking via tantivy), with plain multiword queries requiring every term
- Top-level sessions only — internal subagent calls and Herdr subagent children are excluded
- OpenCode V1 and V2 storage support, with migrated sessions deduplicated and V2 conversation previews
- Interactive TUI with split-pane layout, real-time filtering, and session preview
- Debounced interactive filtering keeps typing and held-key editing responsive
- Claude/OpenCode previews read native conversation text, including queued Claude prompts; unavailable sources show an explicitly labelled indexed fallback
- **VS Code extension** — browse, search, tag and resume sessions from a sidebar hub ([details](docs/usage/vscode.md))
- **Credential redaction** — API keys, tokens, passwords and private keys are replaced with `[REDACTED]` before indexing and in previews; source files are untouched ([details](docs/architecture/how-it-works.md#credential-redaction))
- Fuzzy substring matching as alternative search mode
- **Semantic search** — find conceptually similar sessions using ML embeddings (optional plugin)
- **LLM search** — agentic search using installed AI CLI tools (Claude Code, OpenCode, Copilot)
- Resume sessions directly in their recorded working directory, without creating folders or choosing another location
- Reconciled incremental indexing — adds and updates sessions and removes entries deleted at the source
- **Automatic indexing** — background watcher re-indexes on session changes ([details](docs/usage/automatic-indexing.md))
- **Agent skill** — use sessfind directly from GitHub Copilot CLI, Claude Code, or OpenCode ([details](docs/usage/agent-skill.md))
- Zero external runtime dependencies — single static binary

## Supported Sources

| Source | Session Location | Resume Command |
|--------|-----------------|----------------|
| **GitHub Copilot** | `~/.copilot/session-state/*/events.jsonl` | `copilot --resume=SESSION_ID` |
| **Claude Code** | `~/.claude/projects/*/` | `claude --resume SESSION_ID` |
| **OpenCode** | `~/.local/share/opencode/opencode.db` | `opencode --session SESSION_ID` |
| **Cursor** | `~/.cursor/projects/*/agent-transcripts/` | `cursor PROJECT_PATH` |
| **Codex** | `~/.codex/sessions/YYYY/MM/DD/*.jsonl` (`.jsonl.zst`) | `codex resume SESSION_ID` |

## Quick Install

```bash
cargo install sessfind
```

Requires Rust **1.88+**. See [Installation docs](https://letsdev-it.github.io/sessfind/getting-started/installation/) for prebuilt binaries and other options.

## Local fork development

This checkout is the personal fork at `https://github.com/rafalschmidt97/sessfind`.
The TUI banner marks it as `[local fork]` and links to this fork's GitHub repository.
On this machine, `~/.cargo/bin/sessfind` links to
`~/Developer/personal/sessfind/target/debug/sessfind` instead of a Cargo-installed copy.

After editing, rebuild from the checkout:

```bash
cargo build --locked -p sessfind --bin sessfind
sessfind --version
```

The incremental development build is immediately available through `sessfind`
in any directory. No reinstall or PR is needed. Rebuild after `cargo clean`
before using the linked command.

## Quick Start

```bash
# 1. Index your sessions
sessfind index

# 2. Launch the interactive TUI
sessfind
```

Use `sessfind --index-in-background` to open the TUI immediately and refresh its
catalog in the background on every launch. Use `sessfind --index` when the TUI
must wait for a complete refresh. See [Quick Start docs](https://letsdev-it.github.io/sessfind/getting-started/quick-start/) for more.

## LLM data use

Indexes, tags, and custom names stay local. Explicit LLM search sends the search
intent to the selected installed AI CLI. Project summarization is available
only from the CLI and sends session titles and excerpts from up to five recent
conversations after printing a disclosure. Recognized credentials are redacted
from everything sessfind indexes, displays, or sends. Provider billing and
limits remain authoritative.

## Documentation

- [Installation](https://letsdev-it.github.io/sessfind/getting-started/installation/)
- [Interactive TUI & Keybindings](https://letsdev-it.github.io/sessfind/usage/tui/)
- [VS Code Extension](https://letsdev-it.github.io/sessfind/usage/vscode/)
- [CLI Commands](https://letsdev-it.github.io/sessfind/usage/cli/)
- [Search Modes](https://letsdev-it.github.io/sessfind/usage/search-modes/) (FTS, Fuzzy, LLM, Semantic)
- [LLM Configuration](https://letsdev-it.github.io/sessfind/usage/llm-configuration/)
- [Automatic Indexing](docs/usage/automatic-indexing.md) (`sessfind watch`, shell hooks, cron)
- [Agent Skill](https://letsdev-it.github.io/sessfind/usage/agent-skill/) (use sessfind from Copilot CLI / Claude Code / OpenCode)
- [Semantic Search Plugin](https://letsdev-it.github.io/sessfind/plugins/semantic-search/)
- [Architecture & How It Works](https://letsdev-it.github.io/sessfind/architecture/how-it-works/)
- [Contributing](https://letsdev-it.github.io/sessfind/contributing/)

## License

[MIT](LICENSE) © [Let's Dev .IT](https://letsdev.it)
