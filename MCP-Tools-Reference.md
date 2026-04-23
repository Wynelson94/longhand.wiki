# MCP Tools Reference

Longhand exposes 17 tools to Claude agents via the MCP protocol. This page is the authoritative reference: what each tool does, when to reach for it, and which tools to avoid using together.

If you're writing prompts or building agents that talk to Longhand, the decision tree below is the most important section. Wrong tool choice is the biggest source of wasted tokens in recall flows.

---

## Token budget

Every tool caps its own output. The response truncates and appends a pagination hint before Claude ever sees it, so **the token cost per tool call is bounded by the cap — not by your history size.** A recall over 1,000 sessions costs the same as one over 10.

| Tool | Default output cap | Rough token equivalent |
|---|---:|---:|
| `search` | 12,000 chars | ~3,000 tokens |
| `recall` | 16,000 chars | ~4,000 tokens |
| `recall_project_status` | 16,000 chars | ~4,000 tokens |
| `get_session_timeline` | 16,000 chars | ~4,000 tokens |
| `get_latest_events` | 16,000 chars | ~4,000 tokens |
| `get_session_commits`, `find_commits` | 12,000 chars | ~3,000 tokens |
| `list_sessions`, `list_projects` | 16,000 chars | ~4,000 tokens |
| `search_in_context` | 20,000 chars | ~5,000 tokens |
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
**Use `recall` first.** It handles fuzzy time parsing, project matching, and episode retrieval in a single call. Do not manually search and paginate — `recall` was built for this exact use case.

### 2. "Find X in session Y" (you know the session)
**Use `search_in_context`.** Pass the session_id plus a natural language query. Returns semantic matches WITH surrounding conversation context (N events before and after each match). Do NOT paginate `get_session_timeline` manually looking for something.

### 3. "What happened in session X?" (you don't know what you're looking for)
**Use `get_session_timeline` with `summary_only: true` first** to scan the shape of the session. Then drill in with `search_in_context` once you know what to look for.

### 4. "What file did we edit?" or "Show me that file at that point"
**Use `get_file_history`** for chronological edit list across all sessions. **Use `replay_file`** to reconstruct exact file state at any point in any session.

### 5. "What did we commit?"
**Use `find_commits`** for cross-session commit search (by message, hash prefix, or branch). **Use `get_session_commits`** for every git operation in one specific session.

### 6. "Where did we leave off on project X?"
**Use `recall_project_status`** with the project name. Returns recent commits, unresolved issues, last session outcome, and conversation context in one call. Git-aware when git data exists, degrades gracefully without it.

---

## Anti-patterns

Avoid these — they waste tokens and return worse results:

- **Never paginate `get_session_timeline` in a loop** looking for something specific. Use `search_in_context` or `search` with a `session_id` filter instead.
- **Never use `search` without `session_id`** when you already know which session to look in. Unscoped search returns noise from all sessions.
- **Never skip `recall`** for "do you remember" questions. Manually stitching together `list_sessions` + `search` + `get_session_timeline` does worse than what `recall` does natively.

---

## Tool pairing patterns

### Pattern A — Find a discussion in a known session (2-3 calls max)
1. `list_sessions` → identify the session
2. `search_in_context(session_id, query)` → find the discussion with surrounding context
3. (Optional) `get_session_timeline` at a specific offset if you need more surrounding context

### Pattern B — Recall past work across sessions (1-2 calls)
1. `recall(query)` → get projects, episodes, narrative
2. (Optional) `search_in_context` to read the raw conversation around an episode

### Pattern C — Pick up a project where you left off (1 call)
1. `recall_project_status(project)` → recent commits, unresolved issues, last outcome, conversation context
2. (Optional) `search_in_context` to drill into a specific session from the results

### Pattern D — Investigate a file's history (2 calls)
1. `get_file_history(file_path)` → every edit chronologically
2. `replay_file(session_id, file_path)` → exact file state at a point in time

---

## The 16 tools

Grouped by use case.

### Recall & discovery

| Tool | Purpose |
|------|---------|
| `recall` | **Start here for "do you remember" queries.** Fuzzy time parsing, project matching, episode retrieval in one call. Returns projects, episodes (problem→fix pairs), diffs, verbatim thinking blocks, reconstructed file states, and a prebuilt markdown narrative. |
| `recall_project_status` | "Where did we leave off on X?" Returns recent commits, unresolved issues, last outcome, conversation context, and a drift check. Git-aware when git data exists. As of v0.6.0, the response also includes `session_count_indexed`, `session_count_on_disk`, `last_ingested_at`, `last_transcript_mtime`, `stale`, and `stale_reason` — when `stale: true`, there are on-disk transcripts that aren't ingested yet for this project, and the narrative is prefixed with a `⚠` pointing at `longhand reconcile --fix`. |
| `match_project` | Fuzzy project matching by name, category, or description. Useful for disambiguation when a query could match multiple projects. |
| `list_projects` | Browse all inferred projects. Compact by default, verbose mode includes aliases, keywords, and languages. |

### Search

| Tool | Purpose |
|------|---------|
| `search` | Semantic search across all events. Optional filters: `session_id`, `event_type`, `tool_name`, `file_path_contains`, `project_name`. Always use the most specific filter available to reduce noise. |
| `search_in_context` | Semantic search within one known session, returning N events before and after each match. The right tool when you know WHICH session to look in but need to FIND a specific discussion. |

### Session navigation

| Tool | Purpose |
|------|---------|
| `list_sessions` | List recent sessions, optionally filtered by project. Entry point when you don't know the session ID yet. |
| `get_session_timeline` | Chronological view of a session. Supports `tail`, `offset`, and `summary_only: true` for scanning without reading full content. |
| `get_project_timeline` | Session-level timeline for a project — recent sessions with outcomes. Broader view than `get_session_timeline`. |

### Problem→fix episodes

| Tool | Purpose |
|------|---------|
| `find_episodes` | Structured search for problem→fix pairs. Filters: `project_ids`, `since`, `until`, `keyword`, `has_fix`. Use when you want raw episode rows instead of a narrative. |
| `get_episode` | Full detail for one episode: diff, file state before and after, associated thinking blocks. |

### File reconstruction

| Tool | Purpose |
|------|---------|
| `replay_file` | Reconstruct a file's exact state at any point in any past session. Deterministic — applies every edit in sequence from the JSONL. |
| `get_file_history` | Every edit to a file across all sessions, chronologically. Broader view than `replay_file`. |

### Git operations

| Tool | Purpose |
|------|---------|
| `get_session_commits` | All git operations (commits, pushes, checkouts, merges) in a single session. |
| `find_commits` | Search all sessions by commit message, hash prefix, or branch name. |

### Stats

| Tool | Purpose |
|------|---------|
| `get_stats` | Storage footprint, session count, total events, vector index size. Useful for health checks. |

---

## Key filters

`search` and `search_in_context` accept these filters. Combine aggressively — specificity beats recall for almost every real query.

- `session_id` — supports prefix matching (first 8 chars usually enough)
- `event_type` — `user_message`, `assistant_text`, `tool_call`, `tool_result`, `thinking`, `system`
- `tool_name` — `Bash`, `Edit`, `Write`, `Read`, `Grep`, etc.
- `file_path_contains` — substring match on file path
- `project_name` — filter to one inferred project

---

## Output truncation

Every tool truncates output to a character budget (default varies by tool, usually 16000-20000). When output is truncated, the tool returns a hint about how to paginate or narrow the query. If you hit a truncation warning, your next call should either narrow filters or use `offset` / `limit` parameters — not call the same tool again and hope for different results.
