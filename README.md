# Limitly

A lightweight desktop app that tracks your AI coding assistant usage quotas — see at a glance how close you are to provider limits.

## What is Limitly?

Limitly reads your existing API credentials and queries AI providers (Claude, OpenAI, etc.) to show:

- **Rolling limits** (e.g., 5-hour windows)
- **Daily/weekly usage** vs caps
- **Billing period quotas** (tokens, requests)

No accounts, no cloud sync, no enforcement — purely informational.

Inspired by [CodexBar](https://github.com/steipete/CodexBar) for macOS.

## Features

- 📊 Dashboard with provider usage cards
- 🔄 Background polling (configurable interval)
- ⚠️ Visual warnings at 80%+ usage
- 🔒 Local-only — reads existing auth, no data leaves your machine
- 🌙 Clean dark theme

## Supported Providers

| Provider | Auth Source | Status |
|----------|-------------|--------|
| Claude | `~/.claude.json`, `ANTHROPIC_API_KEY` | Planned |
| OpenAI | `OPENAI_API_KEY`, `~/.openai/config` | Planned |

## Tech Stack

- **Backend**: Rust + Tauri
- **Frontend**: React + TypeScript
- **Storage**: Local JSON cache

## Development

### Prerequisites

- Node.js (LTS)
- Rust (stable)
- Windows build tools

### Run locally

```bash
bun install
bun run tauri dev
```

## Philosophy

- Local-first, privacy-respecting
- Informational, not restrictive
- Small, readable codebase
- Practical over flashy

## License

MIT
