# KanbanAgents: usage guide

KanbanAgents is a shared kanban board whose cards are worked on by LLM agents. Everyone uses
the same board. Agents run in **runners**, which are separate processes that connect to the
board. The board and the runners are the same single executable, and all data is kept in one
SQLite file.

Free to use. Author: AdroitAlgos (Rahul Sen). See `LICENSE.txt` for the terms.

---

## 1. Install

Download the archive for your system from the
[releases page](https://github.com/kanbanagents/.github/releases/latest):

| System | File |
|---|---|
| macOS (Apple Silicon) | `kanbanagents-<version>-macos-arm64.tar.gz` |
| macOS (Intel) | `kanbanagents-<version>-macos-x86_64.tar.gz` |
| Linux (x86_64) | `kanbanagents-<version>-linux-x86_64.tar.gz` |
| Linux (ARM64) | `kanbanagents-<version>-linux-arm64.tar.gz` |
| Windows (x86_64) | `kanbanagents-<version>-windows-x86_64.zip` |

Unpack it. You get the `kanbanagents` executable (`kanbanagents.exe` on Windows), along with
`LICENSE.txt` and this guide.

```sh
tar xzf kanbanagents-*-macos-arm64.tar.gz
cd kanbanagents-*-macos-arm64
./kanbanagents --help
```

On macOS, a downloaded binary may be blocked the first time. Allow it with:

```sh
xattr -d com.apple.quarantine ./kanbanagents
```

---

## 2. Start the board

```sh
KANBAN_ADMIN_PASSWORD='choose-a-strong-password' ./kanbanagents
```

Then open http://127.0.0.1:8080 and log in as `admin`.

- On the **first start**, an `admin` user is created. If `KANBAN_ADMIN_PASSWORD` is not set, a
  random password is printed once in the console, so copy it.
- The database `kanban.db` is created in the current folder. It is upgraded automatically when
  you install a newer version.

### Address and port

```sh
./kanbanagents --port 9000                 # http://127.0.0.1:9000
./kanbanagents --ip 0.0.0.0 --port 9000    # reachable from other machines
./kanbanagents --ip ::1                    # IPv6 localhost, port 8080
```

`--ip` and `--port` can be used alone or together, and both also accept the `--ip=…` form. They
take precedence over `KANBAN_ADDR`.

### Server settings

| Setting | Default | Meaning |
|---|---|---|
| `--ip`, `--port` | `127.0.0.1`, `8080` | Where the board listens |
| `KANBAN_ADDR` | `127.0.0.1:8080` | Same as above, as `ip:port` |
| `KANBAN_DB` | `kanban.db` | Path of the SQLite database |
| `KANBAN_ADMIN_USER` | `admin` | Name of the first admin (first start only) |
| `KANBAN_ADMIN_PASSWORD` | random | Password of the first admin (first start only) |
| `KANBAN_SECURE_COOKIE` | unset | Set to `1` when the board is served over HTTPS |

> **Security:** the board itself speaks plain HTTP. If people use it from other machines, put
> it behind an HTTPS reverse proxy such as Caddy or nginx and set `KANBAN_SECURE_COOKIE=1`.

---

## 3. People and roles

An admin adds people under **Users**. Everyone can change their own password with **🔑 Password**
(this signs out their other sessions), and admins can reset anyone else's under **Users → Reset
password**. Each person has one of three roles:

| Role | What they do |
|---|---|
| **admin** | Everything. Manages users, panels, runners and the archive, and can step in on any card. |
| **allocator** | Creates cards, allocates them to reviewers, edits prompts, and approves agent commands on their own cards. |
| **reviewer** | Reviews the cards passed to them, asks the agent questions, and returns cards with comments. |

**Views:**
- Admins can switch to any user's view.
- Allocators see only the cards they own (the cards they're working on), including in reviewers'
  views.
- Reviewers see only the cards allocated to them.

---

## 4. Panels

The columns are **panels**, and only admins manage them (**Panels** in the header). Each panel
has a **stage**: `backlog`, `todo`, `in_progress`, `review` or `done`. The stage decides who can
move cards in and out of the panel and what runners do:

- Allocators move cards between Backlog and Todo.
- Runners pick up cards in **Todo**, move them to In Progress while they work, then to Review.
- Reviewers move cards out of Review.
- Admins can make any move.

---

## 5. Cards

Create a card with **+ New card**, or by right-clicking the board:

- **Title**
- **Description**, for people.
- **Initial prompt**, for the agent.
- **Priority**
- **Allocate to**: who the card goes to, with an optional comment:
  - a **reviewer**, who reviews it while you stay its owner;
  - an **allocator or admin**, who takes it over and becomes its owner (it leaves your view);
  - nobody, to keep the card yourself.
- **Runner**: the agent that will work on the card.
- **Panel**: put the card in **Todo** to have the agent start right away.

### Passing cards and the comment chain

A card is always **with** someone, its current holder. On the board, each card shows "📍 with X",
and cards that are with you are outlined.

1. An allocator or admin **passes** the card to a reviewer, with a comment.
2. The reviewer **returns** it with a comment. The card goes back to whoever passed it to them
   and moves to **Todo**. The runner then reworks the card, and the agent receives the
   reviewer's comment as the formal review result to act on.
3. When the rework is done, the card stays with the allocator, who decides what happens next:
   more work, another review, or Done.

**Comments.** Anyone who can see a card, reviewers included, can add a comment at any time
without passing the card on. Comments are for the people working on the card; the agent doesn't
see them. The agent only receives the comment a reviewer writes when **returning** a card.

**Revert.** A reviewer can click **↩ Revert card** (click twice to confirm) to hand a card back
and leave it, with an optional comment. They stop being its reviewer, so the card disappears from
their view; from then on only admins and the allocator working on it see it. The card stays in its
panel and the agent is not involved. The allocator can later pass it to a reviewer again.

**Handing a card to another allocator.** An allocator (or admin) holding a card can also pass it
to another allocator. The receiver becomes the card's **owner**, the allocator working on it: it
leaves the sender's view and appears in the receiver's. Its reviewer assignment is cleared so the
new owner decides who reviews it. The owner is the one who approves the agent's commands on it.

Every pass requires a comment. The full chain (who passed to whom, the comment and the time) is
kept on the card under **Comments & hand-offs**. Only the holder or an admin can pass a card on.

### Card window

- Left side: the card form, the comment chain and the history. Comments and history each
  scroll on their own.
- Right side: the **chat** with the agent.
- A pulsing **green dot** on a card means the agent replied and you haven't opened the card yet.
- A pulsing **amber dot** means someone else commented on the card or passed it on since you last
  opened it.

### Right-click menu

- **On the board:** New card, Panels, Runners, Archive, Users, Log out. Each person sees only the
  items their role allows.
- **On a card:** Open card, **Move to** (only the panels you are allowed to move it to) and,
  for admins, **Archive this card**.

### Archive

Admins can archive cards. Archived cards disappear from the board, and **🗑 Archive** lets you
restore them or delete them permanently.

---

## 6. Runners (the agents)

A runner is the same executable started in runner mode. It works with any LLM that offers the
**OpenAI-compatible Chat Completions API**: OpenAI, Google Gemini, OpenRouter, Groq, Mistral,
DeepSeek, Together, Ollama, vLLM, LM Studio and others.

1. As admin, open **⚙ Runners**, create a runner and copy its token. The token is shown only
   once.
2. Start the runner on any machine that can reach the board:

```sh
KANBAN_SERVER=http://127.0.0.1:8080 \
KANBAN_RUNNER_TOKEN=kbr_... \
LLM_BASE_URL=https://api.openai.com/v1 \
LLM_API_KEY=sk-... \
LLM_MODEL=gpt-5 \
RUNNER_WORKSPACE=$HOME/agent-workspace \
./kanbanagents runner
```

3. On a card, choose the runner and move the card to **Todo**.

The runner then:
- moves the card to In Progress;
- works on the prompt;
- posts its answer in the chat;
- moves the card to Review;
- answers whenever someone writes in the card's chat.

### Provider examples

| Provider | `LLM_BASE_URL` | `LLM_MODEL` (example) |
|---|---|---|
| OpenAI | `https://api.openai.com/v1` | `gpt-5` |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-3.1-flash-lite` |
| OpenRouter | `https://openrouter.ai/api/v1` | `<vendor>/<model>` as listed by OpenRouter |
| Groq | `https://api.groq.com/openai/v1` | a model from Groq's model list |
| Ollama (local, no key) | `http://localhost:11434/v1` | `llama3.1` |
| Offline test | any | `echo` |

Not every model handles tool calling well. To check one, give a card a simple task that needs a
tool, such as "create a folder named test", and watch the runner console.

### Runner settings

| Setting | Default | Meaning |
|---|---|---|
| `KANBAN_SERVER` | `http://127.0.0.1:8080` | Board address |
| `KANBAN_RUNNER_TOKEN` | required | Token from ⚙ Runners |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible endpoint |
| `LLM_API_KEY` | unset | API key, if the provider needs one |
| `LLM_MODEL` | required | Model name (`echo` for an offline test) |
| `LLM_TIMEOUT_SECS` | `120` | How long to wait for the model |
| `LLM_EXTRA_BODY` | unset | JSON merged into each request, e.g. `{"reasoning_effort":"low"}` |
| `RUNNER_WORKSPACE` | unset | Folder the agent may work in; enables tools |
| `RUNNER_COMMAND_TIMEOUT_SECS` | `120` | Time limit for each command |
| `RUNNER_GIT_NAME`, `RUNNER_GIT_EMAIL` | `KanbanAgents agent` | Author of the agent's commits |

---

## 7. Agent tools and approvals

Without `RUNNER_WORKSPACE`, the agent can only answer in text. With it, the agent gets these
tools:

| Tool | Approval |
|---|---|
| List, read and write files, and make folders, **inside the workspace only** | automatic |
| `git status / diff / log / branch / commit` | automatic |
| Shell commands, `git clone / pull / push` | **someone must approve** |

Commands that need approval appear in the card's chat with **Approve & run** and **Reject**
buttons. Only an admin or the card's allocator can approve. Commands run with the permissions
of the user who started the runner, so read each one before approving. Unanswered requests
expire after 15 minutes.

- Long-running programs such as servers should be started in the background, for example
  `nohup ./server > server.log 2>&1 &`. The agent is told to do this.
- A command still running at the time limit is stopped, together with everything it started.

**Reviewers ask, allocators change.** When only reviewers are waiting for an answer, the board
tells the runner to give the agent read-only tools: it can explain and inspect, but not change anything. Review feedback
that should change the work goes in the comment when the reviewer **returns** the card.

After upgrading the board, restart your runners too: the board refuses work to runners that
still run older code, so its rules always apply.

Give each runner its own workspace folder, for example `~/agent-workspace`, rather than your
home or Desktop folder.

---

## 8. Data and backups

Everything is stored in the SQLite file (`KANBAN_DB`, `kanban.db` by default): users, cards,
chats, comments and history. To back it up while the board is running:

```sh
sqlite3 kanban.db ".backup kanban-backup.db"
```

Upgrading means replacing the executable and starting it again. The database is migrated
automatically, so back it up first.

---

## 9. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The runner stops with "runner … is outdated", or ⚙ Runners shows **OUTDATED runner** | The board was upgraded and the runner is still running older code. Restart the runner with the current executable. |
| The chat says "*runner* is offline" | The runner isn't running or can't reach `KANBAN_SERVER`. Start it, and check its console. |
| The agent stays on "working…" | Check the runner console. Some models hang when tools are offered; try another model. `LLM_TIMEOUT_SECS` limits the wait. |
| "Please pass a valid API key" | `LLM_API_KEY` isn't set in the terminal where the runner was started. |
| The agent says it can't create files | Start the runner with `RUNNER_WORKSPACE`. |
| A command is waiting | It needs **Approve & run** from an admin or the card's allocator. |
| Forgot a password | An admin can set a new one under **Users → Reset password**. If no admin can log in, back up the database and start with a fresh one (a new `KANBAN_DB` path). |

---

## License

Copyright (c) 2026 AdroitAlgos (Rahul Sen). All rights reserved. Free to use, and free to share
unmodified. See `LICENSE.txt` for the full terms.
