# MCP Tools Reference

Longhand exposes **13 active tools** to Claude agents via the MCP protocol (plus six deprecated aliases that keep answering through 0.x — see the table at the bottom). This page is the authoritative reference: what each tool does, when to reach for it, and which tools to avoid using together.

If you're writing prompts or building agents that talk to Longhand, the decision tree below is the most important section. Wrong tool choice is the biggest source of wasted tokens in recall flows.

*Current as of v1.2.0.* Using Codex too? The four-tool **[shared server](#the-shared-server-longhand-shared-mcp)** is documented below.

---

## Token budget

Every tool caps its own output. The response truncates and appends a pagination hint before Claude ever sees it, so **the token cost per tool call is bounded by the cap — not by your history size.** A recall over 1,000 sessions costs the same as one over 10.

| Tool | Default output cap | Rough token equivalent |
|---|---:|---:|
| `search` | 12,000 chars | ~3,000 tokens |
| `search` in context mode (`context_events`) | 20,000 chars | ~5,000 tokens |
| `recall`, `recall_project_status` | 16,000 chars | ~4,000 tokens |
| `get_session_timeline` | 16,000 chars | ~4,000 tokens |
| `find_commits` | 12,000 chars | ~3,000 tokens |
| `list_sessions`, `list_projects` | 16,000 chars | ~4,000 tokens |
| Absolute ceiling (`MAX_OUTPUT_CHARS`) | 200,000 chars | ~50,000 tokens |

### Why this matters

- **Reading one raw session JSONL directly:** 50K–200K tokens per session (Claude Code sessions are typically 1–5MB each).
- **Bigger-context-window approaches:** every prompt pays the full history, every time.
- **Summarizer-based memory tools:** cheap per-query but they already threw away the thinking blocks.

Longhand is flat-cost, bounded, and makes zero API calls of its own. The only tokens consumed are the MCP payload Claude reads back.

### Tuning knobs

- **`max_chars`** — every tool accepts this parameter. Lower it per-call to shrink payloads further.
- **`summary_only: true`** — on `get_session_timeline`, drops the `content` field and shrinks payloads ~10×.
- **`limit` / `tail` / `offset`** — bound the number of events returned rather than the character count.
- **Filters (`session_id`, `project_name`, `file_path_contains`, `event_type`, `tool_name`)** — narrowing the search surface reduces noise and keeps results relevant inside the cap.

The absolute ceiling (`MAX_OUTPUT_CHARS = 200_000`) protects Claude from ever receiving a response large enough to blow out its context window — even if a future tool's default cap is raised.

---

## Decision tree

Start here when deciding which tool to call:

### 1. "Do you remember when..."
**Use `recall` first.** It handles fuzzy time parsing, project matching, and retrieval in a single call, returning a narrative built from conversation segments and session timelines — plus high-precision problem→fix episodes when the work left clean evidence. Do not manually search and paginate — `recall` was built for this exact use case.

### 2. "Find X in session Y" (you know the session)
**Use `search` with `session_id` + `context_events`.** Returns semantic matches WITH surrounding conversation context (N events before and after each match). Do NOT paginate `get_session_timeline` manually looking for something.

### 3. "What happened in session X?" (you don't know what you're looking for)
**Use `get_session_timeline` with `summary_only: true` first** to scan the shape of the session, then drill in with `search` (`session_id` + `context_events`) once you know what to look for. Use `tail: N` for how the session ended or the latest events.

### 4. "What file did we edit?" or "Show me that file at that point"
**Use `get_file_history`** for the chronological edit list across all sessions. **Use `replay_file`** to reconstruct exact file state at any point in any session.

### 5. "What did we commit?"
**Use `find_commits`.** Pass a `query` for cross-session commit search (by message, hash prefix, or branch); pass a `session_id` with no query for every git operation in that session, chronologically.

### 6. "Where did we leave off on project X?"
**Use `recall_project_status`** with the project name. Returns recent commits, unresolved issues, last session outcome, and conversation context in one call. Git-aware when git data exists, degrades gracefully without it.

### 7. "What did I do in Codex?"
Codex sessions live in the same archive with `codex:`-prefixed ids. This server lists and pages them (`list_sessions`, `get_session_timeline`) and `find_commits` sees commits made from Codex — but `recall` and semantic `search` only see a Codex session once it has been finalized — automatically, 30 minutes after the thread goes quiet (1.2.0), or immediately with `longhand codex-sync --semantic` — and only if this server started after that (it keeps the index it opened with). For anything active or recent, use the **[shared server](#the-shared-server-longhand-shared-mcp)**'s `search`.

---

## Anti-patterns

Avoid these — they waste tokens and return worse results:

- **Never paginate `get_session_timeline` in a loop** looking for something specific. Use `search` with `session_id` + `context_events` instead.
- **Never use `search` without `session_id`** when you already know which session to look in. Unscoped search returns noise from all sessions.
- **Never skip `recall`** for "do you remember" questions. Manually stitching together `list_sessions` + `search` + `get_session_timeline` does worse than what `recall` does natively.
- **Don't call the deprecated names** (`search_in_context`, `get_latest_events`, `get_project_timeline`, `get_session_commits`, `get_episode`, `match_project`). They still answer — with a migration preamble — but the surviving tools take the same parameters directly.

---

## Tool pairing patterns

### Pattern A — Find a discussion in a known session (2-3 calls max)
1. `list_sessions` → identify the session
2. `search(session_id, query, context_events)` → find the discussion with surrounding context
3. (Optional) `get_session_timeline` at a specific offset if you need even more surrounding context

### Pattern B — Recall past work across sessions (1-2 calls)
1. `recall(query)` → projects, narrative, and any high-precision episodes
2. (Optional) `search(session_id, context_events)` to read the raw conversation around a result

### Pattern C — Pick up a project where you left off (1 call)
1. `recall_project_status(project)` → recent commits, unresolved issues, last outcome, conversation context
2. (Optional) `search(session_id, ...)` to drill into a specific session from the results

### Pattern D — Investigate a file's history (2 calls)
1. `get_file_history(file_path)` → every edit chronologically
2. `replay_file(session_id, file_path)` → exact file state at a point in time

---

## The 13 tools

Grouped by use case.

### Recall & discovery

| Tool | Purpose |
|------|---------|
| `recall` | **Start here for "do you remember" queries.** Fuzzy time parsing, project matching, and retrieval in one call. Returns a prebuilt markdown narrative from conversation segments and session timelines, plus matched projects and — when the work left clean problem→fix evidence — high-precision episodes with diffs, verbatim thinking blocks, and reconstructed file states. |
| `recall_project_status` | "Where did we leave off on X?" Recent commits, unresolved issues, last outcome, conversation context, and a drift check (`stale` / `stale_reason` point at the `reconcile` tool when on-disk transcripts exceed what's indexed). |
| `list_projects` | Browse all inferred projects (compact by default; `verbose: true` adds aliases/keywords/languages). Pass **`match`** for fuzzy candidates with scored reasons — "which project did you mean?" |

### Search

| Tool | Purpose |
|------|---------|
| `search` | Semantic search across all events, with filters (`session_id`, `event_type`, `tool_name`, `file_path_contains`, `project_id`/`project_name`). Pass **`context_events`** with a `session_id` to get each match wrapped in N surrounding events — the windowed-reading mode. Queries that name a project auto-scope to it (the payload says so via `auto_scoped_to`) even when `session_id` is set — pass `project_id` explicitly when you mean one session. |

### Session navigation

| Tool | Purpose |
|------|---------|
| `list_sessions` | List recent sessions, optionally filtered by project path substring. Pass **`project_id`** (plus optional `since`/`until`) for that project's session timeline enriched with outcomes. |
| `get_session_timeline` | Chronological view of a session. `tail: N` = the last N events (how it ended, the latest user message); `offset`/`limit` paginate; `summary_only: true` scans without content. |

### Problem→fix episodes

| Tool | Purpose |
|------|---------|
| `find_episodes` | Structured search for problem→fix pairs (`project_ids`, `since`/`until`, `keyword`, `has_fix`, `min_confidence`). Pass **`episode_id`** instead for full detail on one episode: referenced events, diff, and post-fix file state. |

### File reconstruction

| Tool | Purpose |
|------|---------|
| `replay_file` | Reconstruct a file's exact state at any point in any past session. Deterministic — applies every edit in sequence from the JSONL. |
| `get_file_history` | Every edit to a file across all sessions, chronologically. |

### Git operations

| Tool | Purpose |
|------|---------|
| `find_commits` | With a `query`: search all sessions by commit message, hash prefix, or branch name. With a `session_id` and no query: that session's full chronological git story (commits, pushes, checkouts, merges — including the failed ones `git log` never shows). |

### Plans, stats, self-healing

| Tool | Purpose |
|------|---------|
| `list_plans` | Every Write/Edit to `~/.claude/plans/*.md` across your history, newest first — pair with `replay_file` to reconstruct an earlier version of a plan. |
| `get_stats` | Storage footprint, session/event/project/episode counts, vector index size. Health check. |
| `reconcile` | Re-ingest on-disk transcripts missing from the index (self-heal after a staleness banner). Dry run by default since 1.0 — **pass `fix: true`** to apply. With a Codex home present it also reports and, with `fix`, captures Codex rollouts and finalizes the quiet ones (`codex_on_disk`, `codex_pending`, `codex_skipped_subagents`, `codex_oversize`, `codex_ingested`, `codex_deferred`, and since 1.2.0 `codex_unfinalized`, `codex_settling`, `codex_finalized`). |

---

## The shared server: `longhand shared-mcp`

A second, deliberately small MCP server over the same SQLite archive — **four read-only keyword tools, no Chroma, no embedding model.** It is the server Codex talks to (`codex mcp add longhand -- longhand shared-mcp`), and, registered in Claude Code as `longhand-shared`, the way Claude searches Codex history by phrase. Setup on the **[Codex](Codex)** page.

| Tool | Purpose |
|------|---------|
| `list_sessions` | Recent sessions from both clients, newest first. `source: "codex"` or `"claude"` narrows to one client; `project` matches a substring of the project path; `limit`/`offset` paginate (max 50). |
| `search` | Find a **literal phrase** (up to 200 characters) in stored text — keyword matching, not semantic. Pass `session_id` to narrow; a broad query on a large archive can hit the server's instruction budget. |
| `get_session_timeline` | Consecutive events of one session; `offset`/`limit` paginate. |
| `get_event_text` | An exact 8,000-character slice of one event's text (`offset` pages through longer records), or its stored raw JSON with `raw: true`. |

What it does *not* do: `recall`, semantic search, file replay, episodes. Those stay on the 13-tool server above, which sees a Codex session once it has been finalized — on its own 30 minutes after the thread goes quiet (1.2.0), or immediately with `longhand codex-sync --semantic`.

---

## Deprecated tools (removed from the listing at v1.0)

All six still answer through 0.x — prefixed with a one-line migration note — and keep answering even after 1.0 removes them from the listing, so saved instructions never hard-fail.

| Deprecated | Use instead |
|---|---|
| `search_in_context` | `search` + `context_events` (with `session_id`) |
| `get_latest_events` | `get_session_timeline` + `tail` |
| `get_project_timeline` | `list_sessions` + `project_id` (+ `since`/`until`) |
| `get_session_commits` | `find_commits` + `session_id` (omit `query`) |
| `get_episode` | `find_episodes` + `episode_id` |
| `match_project` | `list_projects` + `match` |

---

## Key filters

`search` accepts these filters. Combine aggressively — specificity beats recall for almost every real query.

- `session_id` — supports prefix matching (first 8 chars usually enough)
- `context_events` — with `session_id`: wrap each match in its surrounding conversation
- `event_type` — `user_message`, `assistant_text`, `assistant_thinking`, `tool_call`, `tool_result`
- `tool_name` — `Bash`, `Edit`, `Write`, `Read`, `Grep`, etc.
- `file_path_contains` — substring match on file path
- `project_id` / `project_name` — filter to one inferred project

---

## Output truncation

Every tool truncates output to a character budget (default varies by tool, usually 12,000–20,000). When output is truncated, the tool returns a hint naming the parameters that actually exist on that tool. If you hit a truncation warning, your next call should narrow filters or use `offset` / `limit` / `tail` — not call the same tool again and hope for different results.
