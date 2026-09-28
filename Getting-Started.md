# Getting Started

Five minutes from clone to your first `longhand recall` returning a real answer from your past sessions.

## Requirements

- **Python 3.10 or higher** — check with `python3 --version`
- **Claude Code** installed and used at least once (Longhand reads from `~/.claude/projects/`)
- **macOS or Linux**, tested platforms. **Windows: CI-tested, best-effort** — a `windows-latest × py3.12` leg runs non-blocking on every PR and has been green since v0.13.0, but it's evidence, not a support tier. The launchd background reconciler is macOS-only either way; `longhand hook install`, `prompt-hook install`, and manual `ingest`/`reconcile` work anywhere.
- **Disk:** typical users need 200–400MB; heavy daily use can reach ~5GB (roughly 12MB per session — SQLite + Chroma together). The ~80MB embedding model download is cached separately, outside the data directory.

If you've never run Claude Code, there's nothing for Longhand to ingest. Come back after you've had a few sessions.

---

## Install

```bash
pip install longhand
```

Confirm the CLI is on your PATH:

```bash
longhand --version
```

To upgrade later, run `pip install -U longhand`.

### Developer install (from source)

If you want to hack on Longhand itself, clone the repo and use editable mode:

```bash
git clone https://github.com/Wynelson94/longhand.git
cd longhand
pip install -e .
```

`pip install -e .` installs in editable mode so you can pull updates with `git pull` without reinstalling.

---

## Setup

One command wires up everything:

```bash
longhand setup
```

This does five steps in order (printed `1/5` through `5/5`), each of which you could also run on its own:

1. **Ingest** — discovers every JSONL file in `~/.claude/projects/` and parses every event (user messages, assistant text, tool calls, tool results, thinking blocks) into SQLite and ChromaDB. Analysis (project inference, episode extraction, segment clustering, outcome classification) runs inline as part of this step, not separately.
2. **Install SessionEnd + Stop hooks** — adds both to `~/.claude/settings.json`: SessionEnd runs the full ingest when a session closes; Stop runs a cheap live-tail on every assistant turn so an in-progress session is queryable before it ends.
3. **Install UserPromptSubmit hook** — auto-injects relevant past context before Claude sees your next prompt. Skip with `--skip-prompt-hook`.
4. **Install MCP server for Claude Desktop** — writes Claude Desktop's config directly. For Claude Code, setup prints the one-line `claude mcp add longhand -s user -- longhand mcp-server` command (or install the Longhand plugin, which wires this automatically). Skip with `--skip-mcp`.
5. **Doctor** — verifies all components wired correctly.

Other flags: `--skip-ingest` skips the backfill entirely; `--skip-analysis` stores and embeds events but defers episode/segment extraction to a later `longhand analyze --all` (useful for a huge `~/.claude/projects`); `--data-dir` points setup at a non-default store.

Setup takes about two minutes on a laptop with a year of sessions, and is safe to re-run — but re-running **re-ingests every session** rather than skipping what's already indexed (that incremental skip is `longhand ingest`'s behavior, not `setup`'s).

Want to see the shape of the output before pointing Longhand at your real history? `longhand demo` seeds a sandboxed store under `/tmp/longhand-demo-<timestamp>/` with 3 fictional sessions and walks through `recall` and `recall_project_status` — your real `~/.longhand` and `~/.claude` are never touched.

First-time ingest on a large history (100+ sessions) can take a few minutes because ChromaDB has to generate embeddings for every event. Subsequent `longhand ingest` runs are incremental — unchanged files are skipped by size — but re-running `longhand setup` always re-ingests everything.

---

## Your first recall

Ask it something in plain English:

```bash
longhand recall "that time we fixed the auth middleware"
```

You'll get back matched projects, relevant problem→fix episodes with diffs, conversation segments, and a prebuilt markdown narrative you can read top-to-bottom.

Try a fuzzy time reference:

```bash
longhand recall "the bug I was stuck on a couple weeks ago"
```

The time parser handles relative phrases — "yesterday," "last week," "a couple weeks ago," "this month," "a couple/few months ago," "last year," "recently," or "3 days ago" / "2 weeks ago" / "5 months ago" — no exact dates required. It does not parse calendar month names ("in March") or absolute dates; a query without a recognized phrase searches your whole history instead of a time window.

---

## Use it from inside Claude Code

Once the MCP server is registered — via the Longhand plugin, or `claude mcp add longhand -s user -- longhand mcp-server` — Claude can call recall tools during a live session. Try asking:

> "Do you remember the stripe webhook bug I fixed? Show me the diff."

Claude will call `recall` with your question, pull the episode, show you the fix, and continue the conversation with full context. No more re-explaining.

See the **[MCP Tools Reference](MCP-Tools-Reference)** for every tool Claude has access to.

---

## What if something didn't work

Run the built-in diagnostic:

```bash
longhand doctor
```

It reports the status of the database, the hooks, the MCP registration, and the index. Most first-run issues show up there with a clear fix.

If `doctor` looks clean but something still isn't working, see the **[Troubleshooting](Troubleshooting)** page.

---

## Common first-run gotchas

- **"No sessions found" on first ingest** — confirm Claude Code has actually written to `~/.claude/projects/`. If you're a brand-new Claude Code user with zero completed sessions, Longhand has nothing to read.
- **MCP tools not showing up in Claude Desktop** — restart Claude Desktop after `longhand setup` (or `longhand mcp install`) so it picks up the new config.
- **MCP tools not showing up in Claude Code** — `setup`/`mcp install` only write Claude Desktop's config. Run the command setup printed (`claude mcp add longhand -s user -- longhand mcp-server`), or install the Longhand plugin, which registers the server automatically via its bundled `.mcp.json`.
- **Slow first recall** — ChromaDB lazy-loads its embedding model on first query. First call in a fresh process takes about 0.6s; warm calls after that run at a ~128ms median (measured 2026-09-27, 792 sessions, Apple M4 — your numbers will vary with corpus size and hardware).
- **Hook didn't fire** — `longhand doctor` will tell you if the hooks are installed. Check that `~/.claude/settings.json` contains `SessionEnd` and `Stop` entries.

---

## Next steps

- **[MCP Tools Reference](MCP-Tools-Reference)** — learn what Claude can call
- **[CLI Reference](CLI-Reference)** — browse the 23 commands
- **[Codex](Codex)** — using Codex too? Capture its threads into the same archive and search both from either client
- **[Configuration](Configuration)** — tune hook behavior and relevance thresholds
