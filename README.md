# tldw-sdlc — TLDW built with AI-native SDLC

[Русская версия / Russian version](README.ru.md)

A portfolio case of moving from backend C# development into AI-native delivery: this repository builds its own application with a Python orchestrator and a multi-agent team.

## What this repository is

**TLDW** is a Telegram bot that turns a YouTube link into a structured note for Obsidian. The application is developed by an autonomous loop:

- `orchestrator/` — the `aidevteam` package (Python). One `./aidevteam run` is one SDLC cycle: the orchestrator finds work (spec tasks, inbox drafts, new commits, failure reports) and carries it through roles to an autonomous commit in `main`, gated by independent review, tests and smoke checks.
- `dsh/roles/` — headless DeepSeek Harness (DSH) role overlays: analyst, planner, developer, reviewer. The agent backend is switchable in `aidevteam.toml` (`[agents] backend = "dsh" | "opencode"`).
- `specs/` — product vision, spec → plan → tasks artifacts, and an inbox for ideas.
- `app/` — the actual bot: Python source, tests, `SKILL.md` skills and a project Memory Bank (ADRs and cycle cost facts).

The application code is present in the repository. Earlier versions of this README said it did not exist yet; that was written before cycle 1 and is no longer true.

## Results on `main` (27 Nov 2026)

- **17 SDLC cycles**, cycles 1–17, app version **0.22.0**.
- **31 commits: 19 authored by `aidevteam-agent`, 12 by the human owner** — the history shows which changes were produced by agents and which were made by the engineer designing the loop.
- **44 test modules** (29 in `app/tests/`, 15 in `orchestrator/tests/`), **25 architecture decision records** and **17 cycle cost reports** in `app/memory/`.
- **90 Python files, ~1.19 MB** of Python in the public tree, plus Docker images for local and container runs.
- Example: cycle 10 delivered all ten tasks of spec 002 in one increment with one independent review (`APPROVE`, eight non-blocking comments): 93.58M tokens, ~2 hours, 97.8% of tokens served from cache.

## From C# developer to AI-native delivery

Before this project I worked as a C# developer at TravelLine: a public accommodation-search API used for guest booking (up to 100 RPS, p95 latency below 500 ms), several builds with 20+ interacting microservices, automated tests, on-call and solution design. That background is still visible in the loop: explicit contracts, deterministic gates and incident-style failure reports.

What changed is the unit of work. Instead of implementing tickets by hand, I decompose a vague request into tasks with acceptance criteria, design the harness — roles, state, isolation, verification gates, cost accounting and recovery — and let agents write the code while I own the review and the result. This repository is the evidence of that transition, not a claim that an agent can be left unsupervised.

**Scope, honestly:** this is a personal project and the primary target user in `specs/product.md` is the author. It proves the build method; it is not a customer deployment or a production adoption story.

## Quick start

1. Install the DSH CLI so that `dsh --version` works. The wrapper finds the Desktop app CLI at the standard path; for another path set `AIDEVTEAM_DSH_BIN`:

```bash
export AIDEVTEAM_DSH_BIN="/path/to/dsh"
```

2. Put the key in `.env`:

```bash
cp .env.example .env
# DEEPSEEK_API_KEY=...
```

3. From the repository root:

```bash
./aidevteam doctor   # dsh, version, roles, key, artifacts
./aidevteam status   # what is in the project
./aidevteam next     # preview of the next cycle, deterministic, no LLM
./aidevteam add      # first piece of work: the analyst turns a request into tasks
./aidevteam run      # one SDLC cycle
```

The `specs/001-mvp/` skeleton is intentionally without tasks: the first cycle gets work from a draft (`aidevteam add` / `add task "…"`) or from edits to `specs/product.md`.

Everything runs in the current shell: python3 (≥ 3.9), git and DSH on the host are required; the wrapper creates `.aidevteam/venv` on first run. The application has its own interpreter — its stack and commands are in `app/AGENTS.md`.

Container mode: `AIDEVTEAM_DOCKER=1 ./aidevteam …` builds a DSH image from `docker/Dockerfile.dsh` (Python 3.12 + Node 24 + `@deepseek-ai/dsh`). The first build takes several minutes and ~2.8 GB; DSH profile and sessions live in `.aidevteam/dsh-home` on the host. Orchestrator code is read from the mounted workspace (`PYTHONPATH=/workspace/orchestrator/src`), so edits under `orchestrator/` need no rebuild; rebuild only after dependency or DSH version changes:

```bash
docker image rm aidevteam-dsh:0.1.0   # the next AIDEVTEAM_DOCKER=1 run rebuilds it
```

Docker Desktop CLI lives in `~/.docker/bin` — the wrapper adds it to `PATH` when `docker` is not found. The reviewer runs in a read-only sandbox in the container; if the kernel/container does not support sandbox-local, set `agents.dsh.reviewer_permission_mode = "danger-full-access"` — the cycle still checks that review did not modify the worktree.

`git push` from the container goes over SSH: the wrapper forwards the host ssh-agent (Docker Desktop exposes `/run/host-services/ssh-auth.sock`); if the agent is empty it mounts `~/.ssh` read-only and uses `~/.ssh/id_ed25519` (`GIT_SSH_COMMAND`, `StrictHostKeyChecking=accept-new`). Pushing is not needed: `[git] push = "never"`, commits stay local.

### Switching to opencode

```toml
[agents]
backend = "opencode"
```

Roles for that path belong in `.opencode/agent/` (not present in this repository — add them if needed), entry point is `opencode auth login`. DSH remains the primary backend.

## Commands

| Command | What it does |
|---|---|
| `run` | execute one SDLC cycle (`--dry-run`, `--verbose`) |
| `next` | preview the next cycle — deterministic, no LLM |
| `status` | diagnostics: environment, specs, backlog, memory |
| `doctor` | check components: python, git, agent backend, roles, artifacts |
| `list tasks\|specs\|skills\|memory` | browse artifacts |
| `show task <ID>` | task card with acceptance criteria |
| `add` / `add task "…"` | interactive / one-line intake |
| `refine <D-ID>` | dialogue with the analyst about a draft |
| `plan [D-ID]` | turn ready drafts into tasks without a full cycle |
| `move <T-ID> current\|backlog` | move the increment watermark |
| `watch` | observe: run a cycle when work appears |
| `log [N]` | cycle journal |
| `app dev\|test\|stop` | run / test / stop the application |

Exit codes: `0` — success (including "no work"), `1` — preflight/gate, `2` — cycle failure (report in `.aidevteam/last-failure.md`).

## Application gates

`VERIFY` runs deterministic checks against the `app/` stack:

- **npm app** (`app/package.json`): `npm test`, `npm run lint` and smoke — `npm run dev` + `GET /health` → 200.
- **Python app** (`app/pyproject.toml`, `app/requirements.txt` or `*.py`): `pytest` over discovered `test_*.py` (interpreter `app/.venv` if present) and `ruff check .` if configured in `app/pyproject.toml`; smoke — `compileall` without network or tokens.
- no application — gates are skipped.

## Role models

A model is set as `provider/model[@effort]` in `aidevteam.toml`; a missing role uses `default`. Effort is DSH `reasoningEffort`: without `@`, the provider default is used; `@high`/`@max` buy deeper reasoning at a higher token cost. Levels are validated by DSH itself; for `deepseek-flash` these are `off|low|high|max`, and an unsupported level is rejected at startup (`UNSUPPORTED_REASONING_EFFORT`).

```toml
[agents.models]
default  = "deepseek-official/deepseek-flash"
analyst  = "deepseek-official/deepseek-flash@high"
reviewer = "deepseek-official/deepseek-flash@high"
```

The orchestrator passes the model as a separate `--patch`; `aidevteam doctor` prints the role map with effort. With an empty section, the DSH profile default applies.

## Security limits

The key lives in `.env` inside the working copy, and roles have `read`, `bash` and `web` with `danger-full-access`. An agent — including one influenced by draft content — can read the key and send it out. For local work this is an accepted risk; for CI or third-party requests keep the key outside the workspace (for example `agents.dsh.env_file = "~/.dsh/.env"`), restrict `tool-web`, or use the DSH credential service. The reviewer runs in a read-only sandbox and the cycle verifies that review did not change the worktree: this protects the code, but does not hide the key from other roles.

There are no secrets in the public repository: `.env` and `app/.env` are in `.gitignore`, bot tokens and API keys are set locally only.

## How to submit work

- **Dialogue:** `./aidevteam add` — the analyst asks 2–3 questions and files a request.
- **One line:** `./aidevteam add task "…" --desc "…"` → a draft in `specs/inbox/`; refine later with `./aidevteam refine D-001`.
- **Through git:** edit `specs/product.md` or a spec and commit — the next cycle picks it up.

## Autonomy rules

The agent commits to `main` itself, but only after independent reviewer approval, green tests/lint and a smoke check. SDLC paths (`orchestrator/`, `dsh/`, `docker/`, `aidevteam.toml`, the wrapper) are protected from changes outside `sdlc:` tasks. Autonomous commits are signed `aidevteam-agent`, so the history always shows what the agent did and what the human did.

## Structure

```
aidevteam              wrapper: environment + CLI entry point
aidevteam.toml         cycle, backend and model configuration
orchestrator/          aidevteam Python package (+ pytest)
dsh/roles/             DSH headless profile role overlays
docker/                container images
specs/                 product.md, spec skeletons, inbox drafts
app/                   Telegram bot: source, tests, skills/, memory/
```
