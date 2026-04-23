# CLI Reference

Longhand exposes 21 commands via `longhand <command>`. This page documents every one with a one-line purpose, common flags, and an example.

<!-- TODO: flesh out each command with full flag reference and example output -->

## Setup & diagnostics

### `longhand setup`
One-shot orchestrator: ingest + analyze + install hooks + register MCP + doctor. Run once after install.

### `longhand doctor`
Verify installation. Checks database, hooks, MCP registration, index health. First thing to run when something isn't working.

<!-- TODO -->

---

## Ingest & analyze

### `longhand ingest [path]`
Discover and parse Claude Code JSONL files into SQLite + ChromaDB. Incremental by default.

### `longhand reconcile [--fix]`
Reconcile on-disk transcripts against the `sessions` table. Prints a summary of three buckets: fully indexed, ingested but `project_id IS NULL`, missing from sessions. With `--fix`, re-ingests the last two buckets using current project-inference logic — useful after upgrading to v0.6.0, or any time you suspect a `SessionEnd` hook failure left gaps. Idempotent; safe to run any time. *New in v0.6.0.*

### `longhand analyze [--all]`
Re-run extractors and analysis on existing sessions. Use `--all` after upgrading to re-process historical data with new logic.

<!-- TODO -->

---

## Browse & search

### `longhand sessions`
List ingested sessions with event and edit counts.

### `longhand projects`
List inferred projects with categories.

### `longhand search <query>`
Semantic search across all events. Accepts filters for session, project, tool, file, event_type.

### `longhand stats`
Storage footprint and indexing stats.

<!-- TODO -->

---

## Session inspection

### `longhand timeline <session-id>`
Chronological view of a session. Supports `--offset`, `--tail`, pagination.

### `longhand context <session-id>`
Get surrounding context for a specific event.

### `longhand diff <event-id>`
Show before/after diff for a single edit event.

<!-- TODO -->

---

## Recall & narrative

### `longhand recall "<question>"`
Proactive fuzzy recall. Time parsing + project match + episode search. The command you'll use most.

### `longhand status <project-name>`
Where did we leave off on X. Git-aware.

### `longhand continue <session-id>`
Pick up where you left off in a specific session.

### `longhand recap [--days N] [--project X]`
What have I been up to lately.

### `longhand patterns`
What bugs you keep fixing — recurring problem patterns across sessions.

### `longhand history <file>`
Every edit to a file across all sessions, chronologically.

### `longhand replay <session-id> <file>`
Reconstruct exact file state at a point in a past session.

### `longhand git-log [session-id]`
Extract git operations (commits, pushes, checkouts) from one or all sessions.

### `longhand export <session-id | latest-fix>`
Export a session or episode to a standalone markdown file.

<!-- TODO -->

---

## Hooks & integrations

### `longhand hook install | uninstall`
Wire the SessionEnd auto-ingest hook into `~/.claude/settings.json`.

### `longhand prompt-hook install | uninstall`
Wire the UserPromptSubmit auto-injection hook.

### `longhand mcp install | uninstall`
Register Longhand's MCP server with Claude Code / Claude Desktop.

### `longhand config`
View and tune hook behavior — relevance threshold, injection size, etc. See **[Configuration](Configuration)**.

<!-- TODO -->
