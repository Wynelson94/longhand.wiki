# Troubleshooting

First step for any issue: run `longhand doctor`. It reports database, hook, MCP, and index health in one shot.

<!-- TODO: expand each section with root-cause explanation and exact fix -->

## Ingest

### "No sessions found"
<!-- TODO: check ~/.claude/projects/ exists and contains JSONL files -->

### Ingest is slow on first run
<!-- TODO: embedding generation is the bottleneck; one-time cost -->

### Ingest crashes midway
<!-- TODO: resume behavior, how to find the last good session, manual recovery -->

---

## Hooks

### SessionEnd hook didn't fire
<!-- TODO: verify entry in ~/.claude/settings.json, check Claude Code version compatibility -->

### UserPromptSubmit hook injecting too much / too little
<!-- TODO: tune hook.min_relevance and hook.max_inject_chars — see Configuration -->

---

## MCP

### Claude doesn't see Longhand's tools
<!-- TODO: restart Claude after `longhand mcp install`; verify MCP config entry -->

### MCP server crashes on startup
<!-- TODO: check logs, Python version, missing deps -->

---

## Recall

### `recall` returns nothing
<!-- TODO: try broader query; confirm sessions were actually ingested via `longhand sessions` -->

### `recall_project_status` says "No session history" but you remember working on the project
Run `longhand reconcile` to check for drift between `~/.claude/projects/` and the `sessions` table. Two common causes:

- **SessionEnd hook didn't fire** — the transcript is on disk but was never ingested (hook failure, Claude Code exit path that skipped hooks, transcript predates `longhand hook install`).
- **Project inference attributed to `$HOME`** — sessions launched from your home directory with `$HOME` as the first-event cwd got `project_id = NULL` on pre-0.6.0 ingest. Fixed at ingest time in v0.6.0 for new sessions.

Both are resolved by `longhand reconcile --fix`. The reconciler is idempotent — the `already_ingested` check plus `upsert_session` mean you can re-run safely.

As of v0.6.0, `recall_project_status` also surfaces a `stale: true` flag with a `stale_reason` string whenever it detects on-disk transcripts not ingested for the queried project. If an agent sees that flag and silently falls back to reading raw JSONLs, the recall skill is out of date — refresh `~/.claude/skills/recall/SKILL.md` from the repo.

### First `recall` is slow, subsequent are fast
<!-- TODO: ChromaDB lazy-loads embedding model; expected behavior -->

### Project matching returns the wrong project
<!-- TODO: use `match_project` directly, tune aliases in the project record -->

---

## Storage

### Database file is huge
<!-- TODO: how to prune, how to vacuum, what drives size -->

### Embedding index seems stale
<!-- TODO: `longhand analyze --all` to rebuild -->

---

## Codex

### `recall` can't see a Codex session
Codex threads are captured exact-record-only while they are being written (ingestion stage `archived`): verbatim and keyword-searchable, not yet embedded. Since 1.2.0 a thread is finalized — embedded, with episodes and project inference — on its own 30 minutes after its rollout stops changing, by `codex-sync` or `reconcile --fix`; `longhand codex-sync --semantic` does it immediately, and `analyze --all` never will, because it never embeds events. `doctor`'s "Codex finalizer" row is green while archived threads are still being written and yellow when one has been quiet past the bound with nothing finalizing it. One more thing to know: the semantic server keeps the index it opened with, so a Claude Code session that was already running when a thread was finalized will not see it until Claude Code restarts. The shared server's keyword `search` reads SQLite and always does.

### `doctor` says Codex rollouts are "new or changed since capture"
Run `longhand codex-sync`. `reconcile --fix` (and therefore the scheduled reconciler) captures them too; the row just means a thread has grown since the last capture.

### A Codex thread is missing entirely
Check `longhand codex-sync --dry-run`. `subagent: true` marks a thread Codex spawned for itself (its approval reviewer, for example) — skipped by default, `--include-subagents` captures it. `within_size_limit: false` means the rollout is over `--max-file-kb`; raise the bound and re-run.

### `doctor`'s "Transcript format" row names `event_msg/<kind>` or `response_item/<kind>`
Codex added a record kind Longhand has not dispositioned yet. The records are preserved as `unknown` events with their raw JSON intact — nothing is lost. Please report the kind on the issue tracker so it can be dispositioned in the next release.

---

## Still stuck

Open an issue at [github.com/Wynelson94/longhand/issues](https://github.com/Wynelson94/longhand/issues) with the output of `longhand doctor` and whatever command you ran. Include your OS, Python version, and Claude Code version.
