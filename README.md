<div align="center">

<br />

<h1>Cerberus</h1>

<p><strong>An autonomous, multi-agent security assurance platform.</strong></p>

<p>Cerberus scans a target system for vulnerabilities in its code <em>and</em> its design, grades it against security frameworks, and — under strict authorization — tests whether the weaknesses can be exploited and proposes fixes.</p>

<p>Self-hosted and local-first: your own database, your own authorization, and the model of your choice — a cloud model with your own API key, or a local one through Ollama. Two interchangeable backends, .NET and TypeScript.</p>

<br />

</div>

> **Status: under active development.** This README describes what exists today; what is planned is marked as such. The architecture, roadmap and status are in [PLAN.md](PLAN.md) — §24 lists what is left and how to pick it up. Cerberus is a security tool: use it only on systems you own or are authorized to test (see [Responsible use](#responsible-use)).

---

## What it is

Cerberus runs an **engagement** against a **target** (a repo, a running service, an infrastructure description) through three phases, all bound by an enforced authorization & safety spine (scope, verified target ownership, capability tiers, rate caps, kill switch, audit):

1. **Scan and detect** — static analysis, dependency and CVE analysis, secret detection, and model-driven code review and threat modelling.
2. **Compliance** — grade the target against control catalogs and produce an auditable compliance matrix with action plans and deadlines. Two catalogs ship as data in [`catalogs/`](catalogs/): a vendor security assessment written for Cerberus and the OWASP Top 10; add your own in the same format.
3. **Active testing** — authorized, scoped exploitation and resilience testing in an isolated sandbox, then remediation. Planned; gated by the authorization controls.

Agents draw on two skill libraries: **818 framework-mapped cybersecurity skills** in [`security-skills/`](security-skills/) (MITRE ATT&CK, NIST CSF, D3FEND, OWASP) and **31 general skills** in [`skills/`](skills/) for documents and reports, browser testing, research, sandboxed code and building MCP servers.

> **Scope & authorization:** Cerberus is for systems you own or are explicitly authorized to test. Active and destructive capabilities are tied to verified target ownership and in-scope engagements, enforced in code — not a tool for attacking third parties.

## Two backends

Cerberus has two backends that serve the same API to the same clients. Run whichever suits the machine; each keeps its own database.

| | .NET backend (`backend/`) | TypeScript backend (`frontend/server`, `frontend/database`) |
|---|---|---|
| Runtime | .NET 10: ASP.NET Core, EF Core, SignalR | Bun: Hono, Prisma |
| Database | SQLite, or PostgreSQL when configured | SQLite |
| Scale-out | Redis and RabbitMQ when configured | one process |
| Features | everything in this README | sign-in, sessions and the chat agent today; scans, compliance, jobs, agents and the rest are being ported |

The CLI talks to the address in `API_URL` (default `http://localhost:3000`). If nothing answers there and the address is on this machine, it starts the TypeScript backend itself and says so in the status bar; `CERBERUS_AUTOSTART=off` turns that off.

## Current state

| Area | Status |
|---|---|
| Terminal client (`frontend/cli`) | Available: chat, plus `/scan`, `/findings`, `/review`, `/sast`, `/threatmodel`, `/index`, `/assess`, `/assessments` and `/runs` |
| .NET backend | Available: sign-in, sessions, the chat agent with tool calling, scans, compliance, jobs, approvals, questions, engagements, audit log, skills — see [`backend/README.md`](backend/README.md) |
| TypeScript backend | Sign-in, sessions and the chat agent; the remaining features are being ported |
| Sandbox for active testing, web client | Planned |

## Repository layout

```
frontend/        # TypeScript
  cli/           #   terminal client (OpenTUI + React); runs project tools locally
  server/        #   TypeScript backend (Hono)
  database/      #   its database (Prisma, SQLite)
  shared/        #   schemas, tool contracts and the model registry shared by both
backend/         # .NET backend
scripts/         # low-concurrency development launcher
catalogs/        # compliance catalogs as data (vendor security, OWASP Top 10) and their format
security-skills/ # 818 cybersecurity skills with framework mappings (Apache-2.0, vendored)
skills/          # 31 general skills (see skills/README.md)
PLAN.md          # architecture, roadmap and status
```

## Getting started

### Prerequisites

- [Bun](https://bun.sh) 1.3 or later (the CLI and the TypeScript backend)
- [.NET 10 SDK](https://dotnet.microsoft.com) (the .NET backend; optional — without it the CLI uses the TypeScript backend)
- A model to answer: [Ollama](https://ollama.com) for fully-local models, and/or your own API key for Claude (Anthropic), GPT (OpenAI) or DeepSeek

### 1. Configure

```bash
bun install --frozen-lockfile
cp .env.example .env
```

Everything defaults to local. Bun loads the root `.env` for the commands below; export settings in your shell when invoking `dotnet` directly. The .NET backend uses `CERBERUS_DB` for its SQLite path. Add `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `DEEPSEEK_API_KEY` only if you want cloud models (otherwise use Ollama). `DATABASE_URL` is the TypeScript backend's SQLite file.

### 2. A backend

The .NET backend:

```bash
bun run dev:api
```

It listens on `http://localhost:3000` and creates its SQLite database on first run.

Or the TypeScript backend — or neither, and let the CLI start it:

```bash
bun run --cwd frontend/database db:push
bun run dev:server
```

Run one of them on a port, not both.

**Services are optional.** The server runs on its own: SQLite for data, a queue inside the process, nothing shared. Point it at services of your own and it uses each one that answers when it starts: `CERBERUS_POSTGRES_URL=postgres://user:password@localhost:5432/cerberus` keeps the data in PostgreSQL (the database is created if it does not exist), `CERBERUS_REDIS_URL` and `CERBERUS_RABBITMQ_URL` as below. A configured service that does not answer within a few seconds (`CERBERUS_SERVICE_WAIT_SECONDS`, default 5) is replaced by its local stand-in, and the server starts anyway; the start-up lines and `GET /health/ready` (`services`) say what is in use and what stands in for what. It decides once, at start-up: restart it after starting a service. Data written to SQLite meanwhile stays in that file and is not moved to PostgreSQL later. For an installation that must not run on stand-ins (several copies, or a compose deployment), set `CERBERUS_REQUIRE_SERVICES=true`: a missing service then stops the start with a message saying which. `compose.infra.yml` brings up PostgreSQL, RabbitMQ and Redis as containers and sets that.

### 3. The CLI

```bash
bun run dev:cli
```

The CLI signs in to the backend automatically (a local account is created on first `/login`). Chat runs its file and shell tools on your machine, in the directory the CLI was started in — and **asks first** before a tool that edits files or runs a command: `y` allows it once, `a` always allows it, `n` refuses (the model is told). For a file edit, "always" means that kind of action; for a shell command it means **that command** — `a` on `git status -s` remembers `git status`, not every command. A command line runs without asking only if every command in it is one you allowed; anything with redirection, substitution or a subshell, anything that names a secrets file, and commands such as `rm`, `sudo`, `curl` or `python` are asked about every time and are never offered an "always". `/permissions` shows the current policy, switches between *default* and *ask* (everything asks, including reads), and withdraws an "always allow" — a kind of action or a single command rule.

**What the chat agent knows and how its tools behave:**

- **Your project.** Every message includes the working directory, platform, date, git branch and applicable instructions. The CLI first reads `~/.cerberus/AGENTS.md` (or the directory selected by `CERBERUS_HOME`), then one file in each directory from the repository root through the directory where you launched it. In each directory it prefers `AGENTS.md`, then `CERBERUS.md`, then `CLAUDE.md`; empty or unreadable files fall through. Global defaults come first, then outer-to-inner project notes, with their directory scope stated. The combined instructions are limited to 20,000 characters and 16 sources, reserving space for closer sources and marking truncation. File reads are bounded; instruction-file symlinks and paths escaping the relevant root are refused. Sources are refreshed for every message. Directories deeper than the launch directory are not discovered automatically while reading code yet. Project notes never override your requests, PLAN mode or tool approvals; only launch the CLI in projects whose instructions you trust.
- **Reading.** Files come back with line numbers, 2000 lines at a time; the agent reads on with an offset. Reading a file that probably holds secrets (`.env`, key files) asks you every time, and searches skip `.env` files.
- **Editing.** An edit must match the file, but near-misses a model commonly makes — other line endings, "tidied" quotes and dashes, trailing spaces — still match, and the file keeps its own line endings. The conversation shows what changed as a diff.
- **Commands.** A command is stopped after 2 minutes unless the agent asks for longer. Long output is shown as its beginning and end; all of it is saved to a temporary file the agent can read.
- **Undo.** `/undo` puts back the files the agent wrote or edited in its last turn (and removes the ones it created); `/redo` re-applies them; repeat `/undo` to go back turn by turn. A file you have changed yourself since is left alone and named. The agent is told what you undid with your next message. Only the agent's write and edit tools are covered — what a shell command changed is not, so keep using git for that.
- **Your own commands.** Start a line with `!` to run a command yourself — `!git status`, `!npm test`. It runs in the project directory without asking (it is yours), its output appears in the chat, and the agent is told what you ran and what came of it with your next message. Its output goes to the model like anything else you say, so do not `!cat` a secrets file.
- **Typing ahead.** While the agent is replying or working with a tool, what you type and send is queued and goes out when it has finished. Esc interrupts the reply and drops what was queued.
- **Tasks.** For work of several steps the agent keeps a task list, shown above the input as it changes: what is done, what is under way, what waits for what. It is the agent's own plan — it updates it as it goes, and it survives a summarised conversation.
- **Your own slash commands.** A Markdown file `.cerberus/commands/fix-tests.md` in your project (or in `~/.cerberus/commands/` for all projects) becomes `/fix-tests`. Its text is the prompt; `$ARGUMENTS` is replaced by what you type after the name, `$1`, `$2` by single words (the last one takes the rest). An optional first block `---` / `description: …` / `---` sets what the menu shows. Existing `.opencode/commands` and `.claude/commands` files work too. A command only sends a message as you; it runs nothing by itself.
- **Long conversations.** When a chat nears the model's limit, the earlier part is summarised for the model so the conversation can go on; you are told, and nothing disappears from your screen. `/compact` does it on demand. Local models are assumed to have a small window (8k tokens) unless the backend is started with `CERBERUS_CONTEXT_TOKENS`.
- **Helpers.** For a question that needs a lot of looking around, the agent can hand it to a helper: a second conversation with the same model that reads and searches on its own and reports back, so the main conversation stays short. You see "Task: …" with what the helper is doing, then how its report begins. A helper cannot change files or run commands, and it asks you before reading a file that probably holds secrets, just as the agent does. Esc stops it. One user prompt can start at most **four helpers**, one at a time. Failed starts use up an attempt; replaying the same tool call does not start another helper. Tool continuations share that allowance; a new prompt gets a new one. Interrupting or leaving the conversation cancels its active and queued helpers, and a late response cannot restart them.
- **Readable replies.** A reply's markdown is shown as headings, lists, tables and highlighted code. When the agent looks around — several reads, searches and listings in a row — those calls are folded into one line that counts them; `ctrl+o` shows each one and folds them again. What it changed or ran is always shown in full.
- **Named conversations.** After its first reply a new conversation is given a short name by the model, so `/sessions` lists what each one was about rather than the first words you typed. `/rename` gives it a name of your own.
- **Fork.** `/fork` copies the conversation you are in — all of it, or up to the reply to an earlier prompt — and puts you in the copy, so you can try another approach without losing the first. The original stays as it is; `/sessions` lists both.
- **Export.** `/export` saves the conversation as a Markdown file (`cerberus-chat-<id>.md`) in the directory the CLI was started in: what was asked, what the agent said, and what it did. Values that look like credentials are masked.
- **A busy provider.** If the model provider is overloaded or rate-limiting, the reply waits and tries again (up to 5 times) and says so, instead of failing.
- **Saying no.** In the permission prompt, `t` denies and lets you tell the agent what to do instead.

The CLI uses explicit HTTP contracts without importing server types or a database client. Both backends remain available and keep separate databases. The TypeScript backend currently supports sign-in, sessions and direct-stream chat; named API tokens and the other .NET features described below are still being ported.

### On a laptop with limited memory

Install without running workspace scripts; this skips Prisma generation for the TypeScript backend. Start the .NET API and CLI in two terminals:

```bash
bun install --frozen-lockfile --ignore-scripts --network-concurrency 2
bun run dev:api:lite
```

```bash
bun run start:cli
```

The API launcher checks for the .NET 10 SDK, builds with one MSBuild node and sequential restore, disables persistent build/compiler servers, then runs the API in the foreground at lower priority. It allows one job, one chat turn and one team specialist at a time, and tells .NET to use a processor count of two. `start:cli` disables automatic TypeScript startup and has no watcher; `dev:cli` remains available when automatic restarts are wanted. Ctrl+C stops each foreground process.

This starts no Docker stack or model. SQLite and the in-process queue are the defaults; leave `CERBERUS_POSTGRES_URL`, `CERBERUS_REDIS_URL` and `CERBERUS_RABBITMQ_URL` unset for that setup. Avoid starting a local model on an 8 GB machine; passive rule-based scans with `--no-sca` need no model, and agent work can use your own cloud API key with the existing consent gate. These are concurrency limits, not an operating-system memory or CPU quota.

For changes confined to the CLI, run checks sequentially:

```bash
bun run check:cli
bun run test:scripts
```

The launcher tests use a stand-in `dotnet` executable and start no real server. The complete CLI suite includes a TypeScript startup test and needs its Prisma client generated (`bun run --cwd frontend/database db:generate`); it uses a temporary SQLite database and shuts the server down afterward. Building the API or testing it still requires the .NET 10 SDK.

With that SDK installed, backend checks can also run sequentially:

```bash
DOTNET_PROCESSOR_COUNT=2 dotnet build backend/Cerberus.slnx --disable-build-servers -m:1 -p:UseSharedCompilation=false -p:BuildInParallel=false -p:RestoreDisableParallel=true
DOTNET_PROCESSOR_COUNT=2 dotnet test backend/Cerberus.slnx --no-build --no-restore -- xUnit.MaxParallelThreads=1 xUnit.ParallelizeTestCollections=false
```

### Or: everything in containers

```bash
docker compose up -d
```

```bash
docker compose run --rm cli
```

`docker-compose.yml` runs the backend and, on request, the CLI. It needs no `.env`. The API container runs as a non-root user with a read-only file system and no capabilities; the port is published to this machine only.

Optional parts are files of their own, added with `-f`:

```bash
docker compose -f docker-compose.yml -f compose.infra.yml up -d
```

- `compose.infra.yml` — PostgreSQL, RabbitMQ and Redis for the .NET backend. Needs `POSTGRES_PASSWORD` and `RABBITMQ_PASSWORD` in `.env`: there are no default passwords.
- `compose.models.yml` — Ollama, for local models. Several GB.
- `compose.web.yml` — SearXNG, a search service of your own for the agents' research. Needs `SEARXNG_SECRET`.
- `compose.cluster.yml`, on top of `compose.infra.yml` — two copies of the API behind one proxy, on the same address plus HTTPS on port 3443 (a certificate the proxy issues itself). A client keeps to one copy; when a copy stops, the proxy sends its requests to the other, and the work it was running is failed as interrupted, not run twice. For a real host name, see `deploy/proxy/Caddyfile`.

### Choosing a model

Everything a model does here — chat, triage, the agents — runs on the model you choose, and you can choose any model of four providers:

| Provider | Needs | Listed models | Any other model |
|---|---|---|---|
| Claude (Anthropic API) | your API key | `claude-opus-5-5` (default), `claude-sonnet-5-5`, `claude-haiku-5-5`, `claude-fable-5-2` | `anthropic:<model>` |
| GPT (OpenAI API) | your API key | `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano` | `openai:<model>` |
| DeepSeek (DeepSeek API) | your API key | `deepseek-chat`, `deepseek-reasoner` | `deepseek:<model>` |
| Ollama (local) | the model pulled: `ollama pull <model>` | whatever is installed | `ollama:<model>`, e.g. `ollama:qwen2.5-coder:7b` |

- **`/models`** in the CLI lists them: what can be used right now first, with why each can or cannot (your key, the server's key, needs a key, installed locally). Type to narrow the list, or type any `provider:model`. Your choice is remembered.
- **Keys** are set from a terminal, never typed on screen: `cerberus key set anthropic` (or `openai`, `deepseek`). It takes the key from `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` / `DEEPSEEK_API_KEY` if that is set, from a pipe, or asks without showing it. The server keeps it encrypted, for your account only. `cerberus key list` and `/keys` show which providers have one; `cerberus key remove <provider>` deletes it. A key written on the command line is refused, so it cannot end up in your shell's history.
- **`cerberus models`** prints the same list from a terminal.
- **Local means local.** A local model keeps the code under review on your machine. Any API model sends it to that provider, so runs that send code out ask for your approval first — DeepSeek like the others.
- A name the server cannot place — `mistral`, say — is refused rather than guessed: write `ollama:mistral`.
- **Check a model before trusting it with a review:** `dotnet run --project backend/src/Cerberus.Api -- smoke-llm <model>` tells you whether it can call tools at all.

### Letting an agent look things up on the internet

Off by default. An agent that has read your code knows things that must not be typed into a search box, so internet access is built so that the code cannot ride along:

- **Switch it on for the server:** `CERBERUS_WEB=on`. For searching, also point it at a SearXNG instance you run yourself (`CERBERUS_SEARXNG_URL`); without one the researcher can fetch pages it is pointed at, but not search.
- **Ask for it per run:** `cerberus run sast . --model <id> --research` (also `threat-model`). The run waits for your approval ("use the internet"); "always allow" stops the asking.
- **What happens:** the agent can ask up to three questions. Each is checked before it leaves — one that contains a credential, an e-mail address, an internal address, a name from your engagement or what looks like code is not sent, and the run says so. A separate researcher that sees only the question, never the code, looks it up. Its answer comes back marked as outside information the agent must weigh and not obey. Every question that was sent is shown on the run.
- **What the server will not fetch:** anything on a private network — this machine, your LAN, cloud metadata addresses — however the address is written, including through a redirect or a name that resolves there. Check with `dotnet Cerberus.Api.dll web-check <url>`.
- **A browser, if you switch it on:** `CERBERUS_BROWSER=on` (with Chrome or Chromium installed; `CERBERUS_BROWSER_PATH` if it is somewhere unusual) lets the researcher open a page in a real browser, scroll it, and read it as it is rendered — for pages that build themselves with scripts. It keeps a screenshot of what it saw with the run; `cerberus run sast . --model <id> --research --screenshots shots` saves them. The browser starts empty for every page and is thrown away afterwards: none of your own browser's sign-ins or history is involved. It opens https pages on the public internet only, and so does everything a page tries to load. It looks; it does not click or type. Check with `dotnet Cerberus.Api.dll browser-check <url> [screens] [file.png]`.
- **Outside tool servers (MCP), if you configure them:** name the servers in a JSON file and point `CERBERUS_MCP_CONFIG` at it — an advisory database, your documentation, a ticket system:

  ```json
  { "servers": [ { "name": "docs", "url": "https://example.org/mcp",
                   "headers": { "Authorization": "env:DOCS_MCP_TOKEN" }, "tools": ["search"] } ] }
  ```

  A header value written `env:NAME` is read from the environment, so no token sits in the file. With `tools`, exactly those tools are used; without it, only the tools the server itself marks read-only. The tools go to the researcher only — the agent that never sees the code — everything it sends them is checked like a question to the internet, and what comes back is marked as outside information. A run with `--research` then also asks for "use MCP servers" (`--approve use-mcp-servers`). `cerberus mcp` shows which servers answer and exactly which tools agents get; `dotnet Cerberus.Api.dll mcp-check` does the same on the server and can call one tool. Servers work with the internet switched off too. Servers over HTTP only; a server that needs a browser sign-in (OAuth) is not supported yet.
- The guard is a set of patterns. It stops the obvious ways for something to leak, not every way; use local models and leave research off for code that must not be hinted at.

### How a conversation travels

When you type in the CLI, your request is not answered on the connection that carries it. The server accepts it, puts it on a queue under your account, and a worker answers it; the reply comes back piece by piece over a live connection (SignalR) that only ever carries your own conversations. If the connection drops for a moment, the CLI reads what it missed and the reply is whole. A second prompt sent while the first is still being answered waits its turn. Several people can use one server at once without one long task holding up everyone else's question.

By default the queue lives inside the server. Set `CERBERUS_RABBITMQ_URL=amqp://user:password@host:5672/` to put RabbitMQ between accepting work and doing it (`compose.infra.yml` starts one and sets this for the API) — verified against RabbitMQ 4.1 and 4.4. Work that keeps failing is set aside in `cerberus.dead-letters` instead of being lost. **If your broker already ran an earlier Cerberus**, readiness will say its queues have other settings: once they are empty, delete `cerberus.jobs` and `cerberus.chat-turns` (or the broker's volume) and they are made again as quorum queues. `CERBERUS_CHAT_TRANSPORT=http` in the CLI's environment goes back to the direct stream.

**Locking a server down.** `CERBERUS_DISABLED_TOOLS` switches whole kinds of tools off for everyone — for example `web,browser,mcp` keeps every agent off the internet and outside servers, and `shell,file-edits` keeps the chat agent to reading. A misspelt name stops the server at start-up rather than leaving something on. `CERBERUS_AGENT_TIME_LIMIT_SECONDS` stops an agent that runs too long and still gets its summary. `CERBERUS_FAST_MODEL` lets a cheaper model write chat titles and summaries, but never sends a conversation anywhere its own model does not already send it.

**Several people, one server.** When the server is busy, the next free place goes to whoever has the fewest runs going, and on a tie to whoever was served longest ago — so one person's twenty scans do not hold up somebody else's one. A waiting run shows where it stands ("2 of your runs are ahead of it · places are shared with 1 other person"). `CERBERUS_JOB_PER_USER` limits how many one person may run at once.

**More than one copy of the server.** Set `CERBERUS_REDIS_URL=redis://host:6379` (or `rediss://` for TLS) on every copy and give them the same database. They then share what has to hold across all of them: a reply written by one reaches a client connected to another; stopping a run or answering its question works whichever copy you reach; a conversation keeps its order and each person their fair share; wrong passwords are counted together, and so are requests against the rate limits — a client gets the same allowance whichever copy it reaches. Each copy says it is alive every few seconds, and if one dies the work it was doing is marked as failed by the others within about a minute instead of looking as if it were still running. `GET /health/ready` shows `redis` and how many copies are alive. Without the variable there is one copy and nothing changes. Not shared unless RabbitMQ is configured: the queue itself — each copy answers what it accepted.

### 4. Security runs from the CLI

With the backend and the CLI running, `/login`, and:

- **`/scan`** — type a path under the backend's scan root; the scan starts as a background job and its run opens.
- **`/review`** — choose *Rules only* (scan, compliance assessments against every catalog, report) or *With <model>* (the model chosen in `/models` also reviews the code, builds a threat model and looks for compliance evidence); type a path first if it is not the whole scan root. Cerberus shows its plan and waits. `a` approves, `r` approves and stops asking about plans, `d` denies. The run then shows each step as it goes and the report at the end.
- **`/sast`** — type a path; the model chosen with `/models` reads that code (read-only) and reports vulnerabilities. You see each file it opens and each search it makes as it goes. With a cloud model the run first asks for approval, because the code it reads is sent to the provider. Its findings are a model's candidates, kept apart from scans. While it works, press `m` to tell it something ("look at the upload handler", "stop here"); it reads your message before its next step.
- **`/team`** — type a path; a lead agent (the model chosen with `/models`) looks at how the code is laid out and proposes a plan: which specialist reviewers to send — access control, injection, secrets and cryptography, a general reviewer, a threat modeller — and what each should look at. The plan appears on the run as a question: `enter` on *Run the plan* starts them, *Do not run it* sends nobody, and `t` lets you write what should change, after which the lead revises and asks again. Each specialist then reads the code on its own; you see whose tool call each line is. When they are done, findings that two specialists reported for the same place are listed once with both named, and the lead writes a short report. Everything is a model's candidate for a person to check.
- **When an agent stops to ask you.** Two things can pause a run started from the CLI. The agent may ask a question when the code cannot tell it something — which environment is meant, what matters most to you: choose an answer with `enter`, or press `t` and write your own. And before an agent's tool changes anything outside Cerberus (today: a tool of an outside server that is not read-only), the run shows you what it wants to do and with what, and waits: *Allow this once*, *Allow for the rest of this run*, or *Do not allow* — with `t` you can say why, and the agent is told. Nothing of that kind happens without your yes; no answer means no. A run from a pipeline never asks questions of its own.
- **`/threatmodel`** — type a path; the model chosen with `/models` maps that code's components and the threats against them (STRIDE, with likelihood and impact) and writes a threat model, shown when the run ends. It is a model's hypothesis to review with people who know the system, not a finding of fact.
- **`/index`** — type a path; a local embedding model (Ollama's `nomic-embed-text`, which must be pulled once) reads that code so it can be searched by what it does rather than by the words it uses. Nothing leaves your machine. The agents started with `/sast`, `/threatmodel` and the evidence run then get a search-by-meaning tool for that code; run `/index` again after changes — only changed files are processed.
- **`/assess`** — check code against a compliance catalog: pick the catalog (type a path first if it is not the whole scan root). The run opens; when it has finished, `o` opens the assessment.
- **`/assessments`** — open a past assessment. You see where it stands and every control with the answer that counts (yours, else the scanner's). For the highlighted control: `e` asks the model chosen in `/models` to look for evidence (opens that run), `a` accepts the model's suggestion as your answer — it asks for an action plan first when the suggestion is short of compliant — and `x` dismisses it. A model's "Cannot tell" cannot be accepted.
- **`/engagement`** — choose the engagement your runs belong to, or type a name to create one. Everything you start afterwards (`/scan`, `/review`, `/sast`) runs under it, and the backend refuses a target that is not in its scope. The choice is remembered and shown in the status bar; "No engagement" goes back to unscoped runs (unless the server requires one).
- **`/scope`** — the directories the current engagement may be run on. Type a path to add it — doing so is your statement that you own that code or are authorized to test it. With nothing typed, Enter removes the highlighted one.
- **`/abort`** — the kill switch: after one confirmation, stops every queued and running job under the current engagement and ends it for good.
- **`/memory`** — what Cerberus remembers between runs: your standing instructions, your notes, and notes agents left (marked as a model's). Type to add one and choose note or instruction; with nothing typed, Enter forgets the highlighted entry.
- **`/findings`** — open a scan's findings (also `f` on a finished scan or review). Go through them with ↑↓: `r` accepts the risk, `p` marks a false positive — each asks for the reason — and `x` withdraws a decision. A decision stays with the finding in later scans, until the flagged code changes.
- **Export** — on a finished scan, review or model code review, `s` saves its findings as a SARIF file (`cerberus-<kind>-<id>.sarif`) in the directory the CLI was started in, ready for a code-scanning dashboard. Credential-shaped values in snippets are masked.
- **Notices** — wherever you are in the CLI, a notice appears when one of your runs starts waiting for your approval or answer, and when one ends; the status bar shows how many are waiting. The run you are looking at is not announced.
- **`/runs`** — recent runs; those waiting on you are marked. Opening one replays it and follows it live.

On a run's screen you see its state, task list, progress and findings as they arrive (and, for triage, the model's output and verdicts). When the run needs you, the prompt appears in place: `a` / `d` to approve or deny, `↑` `↓` and `enter` to answer a question. `c` cancels a running job, `esc` goes back (the run carries on).

### 5. In a pipeline (no screen)

`cerberus run` starts one job, waits for it and exits with a code a pipeline can act on. Progress goes to stderr, the result to stdout.

```bash
cerberus run scan . --sarif cerberus.sarif --fail-on high
```

- **Jobs:** `scan`, `review`, `sast`, `threat-model`, `investigate` (a team review), `index`. The path is the target as the server sees it (under its scan root), so the server needs the code: run it on the build machine or give it the checkout.
- **The gate:** `--fail-on critical|high|medium|low|info|none` (default `high`). What counts is what the review report counts: open findings in production code. A line the code marks with `cerberus:ignore`, a finding an operator decided on (accepted risk, false positive), and findings in tests or documentation are reported but do not fail the build; `--include-tests` counts the last group too. A model's findings (`sast`, a review with agents) count like the scanner's and are marked `[model]`.
- **Files:** `--sarif <file>` writes the findings for a code-scanning dashboard, pass or fail; `--report <file>` writes the review or threat model as Markdown. `--json` prints the result as one JSON object instead of text.
- **Nobody to ask:** a job that needs an approval stops with exit code 3 and is cancelled, and the message names what it needed. Approve in advance by name — `--approve run-plan` for a review or for the plan a team review's lead writes, `--approve send-code-to-cloud-model` for an agent on a cloud model — or allow it for good in `/permissions`. There is deliberately no "approve everything". The target's own ignore marks are honoured without asking (`--exclusions ignore` counts everything).
- **Sign-in:** the token in `CERBERUS_TOKEN` (a pipeline secret), else the one saved by `/login`. The server's address is `API_URL` or `--server`. Use a named API token for CI (below); ordinary sign-in sessions still last 30 days.
- **Exit codes:** `0` nothing at or above the threshold · `1` findings at or above it · `2` the job did not finish (failed, cancelled, timed out after `--timeout` minutes, server not reachable, not signed in) · `3` it needs a person · `64` the command line is wrong. Options that would do nothing for the chosen job are refused, not ignored.

**Named tokens for CI (.NET backend).** With a normal sign-in session, send `POST /auth/tokens` with `{ "name": "release checks", "expiresInDays": 30 }`. The response contains the new `token` once, together with its `id`, name, identifying prefix and dates. Store that token as the pipeline's `CERBERUS_TOKEN` secret. Names are 1–100 characters without control characters; expiry is 1–365 days, default 90. The database keeps only its SHA-256 digest and a short identifying prefix.

`GET /auth/tokens` lists your credentials' metadata, including revoked/expired entries, without their secrets or hashes. `DELETE /auth/tokens/{id}` revokes one immediately for future requests without signing you out or revoking other tokens. Creation/listing/revocation require an ordinary password sign-in session; a pipeline credential cannot manage credentials. `POST /auth/logout` with an API token revokes just that token.

API tokens have their owner's REST access and existing engagement/approval checks; per-token scopes, OIDC and organisational roles are still pending. They use HTTP submission and stored-event replay, not persistent SignalR subscriptions. The CLI's headless runner already falls back to replay when the push connection is unavailable. Revoking a credential stops future requests; it does not cancel jobs already accepted under it. Use HTTPS when the API is reached over a network.

In GitHub Actions, for example:

```yaml
- name: Cerberus scan
  env:
    API_URL: ${{ vars.CERBERUS_URL }}
    CERBERUS_TOKEN: ${{ secrets.CERBERUS_TOKEN }}
  run: cerberus run scan . --sarif cerberus.sarif --fail-on high
- uses: github/codeql-action/upload-sarif@v3
  if: always()
  with:
    sarif_file: cerberus.sarif
```

`cerberus run --help` lists every option.

### 6. Recurring runs

```bash
cerberus schedule add scan . --every 1d --name "Nightly scan"
```

- A schedule is a job, written as for `cerberus run`, and how often to start it: `45m`, `6h`, `1d`, `1w` (at least 15 minutes). `schedule list` shows what runs when and how the last run went; `schedule run <id>` starts one now; `pause`, `resume` and `remove` do what they say. An id can be shortened to its first characters. In the CLI, `/schedules` lists them and Enter pauses or resumes one.
- **Each run is checked like one you start yourself.** If your permission settings say a run needs approval, the scheduled run waits for you — the CLI shows it among the runs waiting — and the schedule does not start another one while it waits. To let it run unattended, answer the approval with "always allow" (or set it in `/permissions`). There is no separate approval for schedules.
- Runs do not pile up: if the previous run is still going when the next is due, that one is skipped. After the server was down, a schedule runs once, not once for every run it missed. A schedule the server refuses three times in a row is paused and says why.

## Local-first by design

Nothing hosted is required. Sign-in is self-hosted (email and password), the database is local SQLite or a PostgreSQL of your own, models run with your own keys or locally through Ollama, and active testing will run in a self-hosted sandbox. A cloud deployment is possible behind the same interfaces, never a requirement.

## Responsible use

Cerberus finds weaknesses, and later phases try to exploit them. Use it only on systems you own or have written permission to test, within the scope of that permission. Its safeguards — engagements with a scope, proof of control for hosts and domains, capability tiers, an operator's approval before a consequential tool runs, and an append-only audit log — are there to keep a run inside that permission; do not remove or work around them. You are responsible for complying with the law where you and the target are. The software comes without warranty (see the licence).

## Contributing

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md) for setting up, running the tests and what a pull request needs, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for how we work together.

## Security

Found a vulnerability in Cerberus itself? Please report it privately as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Cerberus is licensed under the [Apache License 2.0](LICENSE). Third-party material keeps its own licence, listed in [NOTICE](NOTICE): the vendored `security-skills/` library and Anthropic's skills in `skills/` are Apache-2.0, with their attribution preserved.
