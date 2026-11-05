# Codex

**One archive for Claude Code and Codex.** From 1.1.0, Longhand captures Codex Desktop and Codex CLI threads (the "rollouts" under `~/.codex/sessions` and `~/.codex/archived_sessions` — or wherever `$CODEX_HOME` points) into the same `~/.longhand` archive the Claude Code hooks write. Codex sessions are namespaced `codex:<thread-id>`, so nothing collides, and a question asked in either client can be answered from work done in the other.

*Current as of v1.3.1.* The repo copy of this guide is [`docs/codex.md`](https://github.com/Wynelson94/longhand/blob/main/docs/codex.md).

---

## Set up in three commands

```bash
pip install -U longhand
longhand codex-sync        # capture Codex threads on this machine (up to 50 per run; re-run or use --watch for the rest)
longhand doctor            # the "Codex capture" row confirms it
```

Then connect the shared keyword server to each client:

```bash
# Claude Code — alongside the existing `longhand` server
claude mcp add --scope user longhand-shared -- longhand shared-mcp

# Codex CLI
codex mcp add longhand -- longhand shared-mcp
```

Codex Desktop does not put `codex` on your PATH. Add the server to `~/.codex/config.toml` instead and restart the app:

```toml
[mcp_servers.longhand]
command = "longhand"
args = ["shared-mcp"]

# Only if your archive is not at ~/.longhand:
[mcp_servers.longhand.env]
LONGHAND_DATA_DIR = "/Users/you/.longhand"
```

Use an absolute path to `longhand` (`which longhand`) when the desktop app's PATH differs from your terminal's. If you relocated the archive with `LONGHAND_DATA_DIR`, set the same value for both clients and for the capture commands — one archive is the whole point.

---

## What each client sees

| | Claude Code `longhand` server (13 semantic tools) | `longhand shared-mcp` (4 keyword tools) |
|---|---|---|
| Lists and pages Codex sessions | yes | yes |
| Keyword search across both clients | no | yes (`search`, literal phrase) |
| `recall` and semantic search over Codex sessions | first `codex-sync`/`reconcile --fix` run after 30 quiet min (1.2.0) | no |
| Commits made in Codex | yes (`find_commits`) | through `search` |
| Loads the embedding model | yes | never |

The shared server exposes `list_sessions` (with `source="codex"|"claude"` and `project` substring filters), `search`, `get_session_timeline`, and `get_event_text`. Search matches literal phrases, not meaning, and needs an **exact** `session_id` (no prefix matching). Since 1.2.1, `get_session_timeline` orders by timestamp (sequence only breaks ties — sequence alone would interleave a subagent thread, which restarts its own sequence at 0 under the parent session_id) and returns `is_sidechain` on each row. It reads the same SQLite rows both clients write, never opens Chroma, and never loads a model; long texts and raw records page in 8,000-character slices. A broad query on a large archive can hit the server's instruction budget — narrow it to a session.

Capture runs in two passes, the Codex twin of Claude Code's Stop and SessionEnd hooks. A new or changed rollout is first captured **exact-record-only** (ingestion stage `archived`): every message, reasoning summary, tool call, and output is stored verbatim and keyword-searchable, with no vector model loaded — the same reason Claude's per-turn Stop hook skips embeddings. Codex sends no session-end signal, so quiet stands in for it: once a rollout has been untouched for 30 minutes (`--finalize-after`, in seconds) it gets the full pipeline — embeddings, episodes, project inference — and `recall` and semantic `search` see it (1.2.0). A finalized thread that resumes is captured exact-only again and finalized again once it settles: one re-embed per resume. `longhand codex-sync --semantic` runs the full pipeline on everything immediately, and `--no-finalize` keeps a run exact-only. **`analyze` is not a safe substitute** — it never embeds events, and running it on an archived Codex session actively stamps that session `analyzed`, which makes the finalizer skip it from then on ([#97](https://github.com/Wynelson94/longhand/issues/97)). Use `codex-sync --semantic` (or `reconcile --fix`) for Codex threads instead. `doctor` shows a "Codex finalizer" row while any thread is archived: green while they are still being written, yellow when one has been quiet past the bound and nothing has finalized it.

---

## Keeping capture current

`longhand reconcile --fix` runs both passes — captures new or changed Codex rollouts and finalizes the quiet ones — along with everything it already does for Claude transcripts, so the scheduled reconciler (`longhand schedule install-reconciler`, every 30 minutes on macOS) keeps Codex current and recallable with no extra setup. For an immediate run use `longhand codex-sync`; for a foreground loop, `longhand codex-sync --watch` (every 60 seconds until interrupted). On a 60-second schedule a thread is recallable about 30 minutes after its last message; the poller loads the embedding model only on the run that has a quiet thread to finalize, one thread per run.

### Faster capture with launchd (macOS)

The repo ships `scripts/com.longhand.codex-sync.plist.template`, a user LaunchAgent that runs `codex-sync --limit 8 --max-file-kb 16384 --max-events 20000` at login and every 60 seconds (a smaller per-scan `--limit` than the command's own default of 50, since this runs continuously rather than as a one-off catch-up). Fill in the interpreter that has Longhand installed and your home directory, then load it:

```bash
PY="$(command -v python3)"   # must be the Python that has longhand installed
mkdir -p ~/.longhand/logs
sed "s|__PYTHON__|$PY|g; s|__HOME__|$HOME|g" \
  scripts/com.longhand.codex-sync.plist.template \
  > ~/Library/LaunchAgents/com.longhand.codex-sync.plist
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.longhand.codex-sync.plist
```

The job exits between scans, so `state = not running` with `last exit code = 0` is normal. Inspect it with `launchctl print "gui/$(id -u)/com.longhand.codex-sync"` and `tail -n 5 ~/.longhand/logs/codex-sync.log`. launchd does not read your shell profile, so a relocated archive needs `LONGHAND_DATA_DIR` in the plist's `EnvironmentVariables`. To stop capture without deleting any archived history, `launchctl bootout "gui/$(id -u)"` the plist and remove it.

On Linux, run `--watch` in a persistent terminal or schedule `longhand codex-sync` with a systemd timer or cron. Windows isn't supported ([#112](https://github.com/Wynelson94/longhand/issues/112)); under WSL2, use `--watch` or cron as on Linux.

---

## What is captured, and what is not

- **Threads you drove.** Codex also spawns threads for itself — its "guardian" approval reviewer, for one — that re-quote the parent thread. `codex-sync` skips them by default so every search hit appears once; `--include-subagents` captures them.
- **Canonical items only.** Codex writes every message twice: once as a canonical `response_item` and once as a UI `event_msg` mirror. At the top level, three record types never carry conversation content and are skipped outright: `token_usage_record`, `world_state`, and (since 1.2.2) `compacted` — the record Codex writes when it compacts a thread's context window, whose `replacement_history` just re-lists messages the rollout already carries. Within `event_msg` specifically, ten more kinds are skipped: five that just mirror content the canonical `response_item` stream already provides (`agent_message`, `agent_reasoning`, `exec_command_end`, `patch_apply_end`, `user_message`) and five that are pure turn bookkeeping with no content of their own (`task_started`, `task_complete`, `item_completed`, `token_count`, `thread_settings_applied`). Reasoning is stored when Codex provides a readable summary; encrypted reasoning has no readable content and is skipped.
- **Bounds.** Per run: up to 50 sessions, each up to 16 MiB and 20,000 events. Larger rollouts are reported as `deferred`, never partially imported. Raise the bounds with `--limit`, `--max-file-kb`, and `--max-events`. These are input bounds, not a memory ceiling — the default capture never loads a model.
- **Drift is never silent.** A `response_item`/`event_msg` shape Longhand does not recognize is preserved as an `unknown` event with its raw JSON intact, and surfaces in `longhand doctor`'s "Transcript format" row as `response_item/<kind>` or `event_msg/<kind>`; an unrecognized *top-level* record type (not wrapped in either of those) surfaces under its own bare name instead. Since 1.2.2, a skip type that was stored as `unknown` before Longhand knew to skip it (like older `compacted` records) is treated as understood, not counted as drift. `tests/fixtures/codex_shapes/` regression-gates every known shape — it's a second fixture corpus alongside `tests/fixtures/transcript_shapes/` (Claude Code), but only the Claude Code one has a harvesting tool: `scripts/harvest_entry_shapes.py` scans `~/.claude/projects` and only checks against `transcript_shapes/entries.jsonl` — it has no Codex support. New Codex shapes are added to `tests/fixtures/codex_shapes/entries.jsonl` by hand.
- **Shell commands are understood; scripts are text.** Commands run through Codex's shell tools, and the `cmd:` literals inside its `exec` scripts, feed error detection and git extraction, so commits made from Codex show up in `find_commits` and `longhand git-log`. Patches and the rest of a script stay recorded text — they are not translated into Claude-style file replay.
- **Redaction and locks apply.** Opt-in secret redaction covers Codex records. Capture runs under the same ingest lock as the hooks; a Claude hook that fires while a capture holds the lock hands that turn to a background retry, which reads it as soon as the lock frees.

This is shared, retrievable history — not a transfer of a model's live context. Only locally saved rollouts are available.

---

## Backing up Codex threads

`longhand backup` (1.3.0+, opt-in) exports captured Codex rollouts alongside Claude transcripts — they live under `sessions/codex/` in the backup repository — and `longhand restore` brings them back through the same Codex adapter `codex-sync` uses. See **[Backup & Restore](Backup-and-Restore)**.

## Troubleshooting

- **`recall` can't see a Codex session** — either the thread is still active (it is finalized by the first `codex-sync` or `reconcile --fix` run after it has been quiet 30 minutes; `longhand codex-sync --semantic` indexes it now), or your Claude Code session was already open when it was finalized: the semantic server keeps the index it opened with, so restart Claude Code. The shared server's keyword `search` reads SQLite and finds it either way.
- **`doctor` says rollouts are "new or changed since capture"** — run `longhand codex-sync`; `reconcile --fix` also captures on its schedule.
- **A Codex thread is missing entirely** — check `longhand codex-sync --dry-run`: `subagent: true` means it is a thread Codex spawned for itself (skipped by default); `within_size_limit: false` means it is over `--max-file-kb`.
- **`doctor`'s "Transcript format" row names `event_msg/<kind>`** — Codex added a record kind Longhand has not dispositioned yet. It is preserved, not lost; please report the kind on the issue tracker.
