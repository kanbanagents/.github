<h1 align="center">KanbanAgents</h1>

<p align="center">
  <b>A shared kanban board where AI agents do the work and your team stays in control.</b><br>
  One executable, one SQLite file. Runs on macOS, Linux and Windows.
</p>

<p align="center">
  <a href="https://github.com/kanbanagents/.github/releases/latest"><b>⬇ Download</b></a> ·
  <a href="https://github.com/kanbanagents/.github/blob/main/USAGE.md">Usage guide</a> ·
  <a href="https://github.com/kanbanagents/.github/releases">Release notes</a> ·
  <a href="https://github.com/kanbanagents/.github/blob/main/LICENSE.txt">License</a>
</p>

---

### How it works

1. **An allocator writes a card**: a description for people and a prompt for the agent.
2. **An agent picks it up.** A runner connects your choice of model to the board. The agent
   works on the card, replies in its chat, and moves it to Review.
3. **People review and pass it on.** Reviewers ask the agent questions and send the card back
   with comments. A returned card goes back to the agent, which works on the feedback.
4. **Everything is kept.** Each card keeps its chat, the whole chain of comments and hand-offs,
   and its history.

### Highlights

- 🧑‍🤝‍🧑 **Built for teams.** Admins, allocators and reviewers each see the view their role needs.
- 🔁 **Hand-offs with comments.** Allocate a card to a reviewer, or hand it to another allocator
  to take over. Every pass carries a comment, so the full conversation stays on the card.
- 🤖 **Any model.** Works with any OpenAI-compatible API: OpenAI, Gemini, OpenRouter, Groq,
  Ollama, vLLM and others.
- 🛠️ **Agents with tools, under supervision.** Agents can work with files and git inside a
  workspace folder. Shell commands, clone, pull and push wait for a person's approval in the chat.
- 🔒 **Reviewers ask, owners change.** Reviewer questions get read-only answers, so only the people
  responsible for a card can change the work.
- 🟢 **Never miss a reply.** Dots on cards show new agent replies and new comments.
- 📦 **Nothing to install.** Download, unpack and run. Your data stays in a single SQLite file on
  your machine.

### Quick start

```sh
KANBAN_ADMIN_PASSWORD='choose-a-strong-password' ./kanbanagents --port 8080
```

Open http://127.0.0.1:8080 and log in as `admin`. Then follow the
[usage guide](https://github.com/kanbanagents/.github/blob/main/USAGE.md) to add people and connect a runner.

---

<p align="center">
  Free to use (freeware) · Made by <b>AdroitAlgos (Rahul Sen)</b>
</p>
