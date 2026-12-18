# KanbanAgents

A shared kanban board whose cards are worked on by LLM agents.

- **One board for the whole team.** Admins, allocators and reviewers each see the view their
  role needs.
- **Cards go back and forth with comments.** An allocator passes a card to a reviewer, the
  reviewer returns it with feedback, and the full comment chain is kept on the card.
- **Agents do the work.** Runners connect any OpenAI-compatible model (OpenAI, Gemini,
  OpenRouter, Groq, Ollama and others) to the board. Agents reply in each card's chat and can
  work with files, git and shell commands. Every command needs a person's approval first.
- **One executable, one SQLite file.** No other services to install.

## Download

Get the latest version from **[Releases](https://github.com/kanbanagents/.github/releases/latest)**:

| System | File |
|---|---|
| macOS (Apple Silicon) | `kanbanagents-<version>-macos-arm64.tar.gz` |
| macOS (Intel) | `kanbanagents-<version>-macos-x86_64.tar.gz` |
| Linux (x86_64) | `kanbanagents-<version>-linux-x86_64.tar.gz` |
| Linux (ARM64) | `kanbanagents-<version>-linux-arm64.tar.gz` |
| Windows (x86_64) | `kanbanagents-<version>-windows-x86_64.zip` |

`SHA256SUMS.txt` lists the checksums of the archives.

## Quick start

```sh
tar xzf kanbanagents-*-macos-arm64.tar.gz && cd kanbanagents-*-macos-arm64
KANBAN_ADMIN_PASSWORD='choose-a-strong-password' ./kanbanagents --port 8080
# open http://127.0.0.1:8080 and log in as admin
```

The full guide is in **[USAGE.md](USAGE.md)**, and each download includes a copy. It covers
roles, panels, cards and hand-offs, runners and providers, agent tools and approvals, backups
and troubleshooting.

## License

Freeware: free to use, and free to share unmodified. Only the executables are distributed.
Copyright (c) 2026 AdroitAlgos (Rahul Sen). All rights reserved. See [LICENSE.txt](LICENSE.txt).
