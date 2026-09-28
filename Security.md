# Security

*Current as of v1.2.3.* Longhand's threat model, trust boundaries, and hardening live in [SECURITY.md](https://github.com/Wynelson94/longhand/blob/main/SECURITY.md) in the main repo. That's the canonical document — this page is a summary and a pointer.

## TL;DR

- **Local-only.** Nothing you stored ever leaves your machine. Network activity is limited to the one-time embedding-model download (~80MB, cached outside the data directory), an optional once-daily version check against pypi.org, and commands you explicitly run. The version check is opt-out (`LONGHAND_NO_UPDATE_CHECK=1`) and structurally excluded from the actual hook/plumbing entry points (`ingest-session`, `ingest-live`, `__prompt-hook-run`, `mcp-server`, `context`, `backfill-episodes`) — but it *does* fire on exit of `shared-mcp`, `mcp serve`, `demo`, and the scheduled reconciler's `reconcile --fix`, gated by a 24-hour cache so that's rarely more than once a day in practice. `longhand doctor` forces a fresh check on every run. See **[Configuration](Configuration)** for the full picture.
- **No shell, ever.** The only subprocesses are fixed, list-form argv (`launchctl`, a detached `python -m longhand ingest` self-heal worker) — nothing derived from JSONL content is ever executed.
- **Parameterized SQL everywhere.** No user-supplied value is interpolated into SQL — every filter goes through a bound parameter, and `LIKE` wildcards are escaped.
- **Read-only on source files.** `~/.claude/projects/` (and Codex's `~/.codex/`) are never written to.
- **Fail-open hooks.** A Longhand crash inside a hook returns `{}` and Claude Code proceeds as if Longhand wasn't there — enforced by `tests/test_hook_guarantees.py`.

## What's defended against

SECURITY.md's threat table currently lists 10 rows: command injection via tool output, SQL injection via search queries, path traversal via `file_path` filters, OOM via oversized JSONL files (500MB/file, 50MB/line hard caps), OOM via huge hook prompts (256KB stdin bound), DoS via pathological `LIKE` patterns (filter strings capped and escaped), a hook crash reaching Claude Code (fail-open, try/except wraps everything), malformed JSONL crashing the ingestor (bad lines are skipped, parsing continues), duplicate UUIDs across subagent streams (disambiguated with a counter suffix at parse time), and embedding-service exfiltration (the local ONNX model never calls out). See the repo doc for the one-line mitigation on each.

## What's explicitly out of scope

Five items, not four:

- **Local filesystem read access** — if an attacker already has read access to your home directory, they already have the source JSONLs; storing the same data in `~/.longhand/` doesn't increase exposure.
- **A malicious MCP client** — the MCP server trusts its transport; don't point an untrusted client at your local stdio server.
- **Secrets in prompts that get written to JSONL** — mitigated, not solved, by opt-in redaction (`longhand config --set redact.enabled=true` plus `longhand redact --apply` for data ingested earlier). Detection is pattern-based, not exhaustive, so "don't paste secrets" remains the first line of defense.
- **A malicious Claude Code session** — Longhand assumes the JSONL in `~/.claude/projects/` came from a legitimate Claude Code instance; a hostile single line still can't do worse than get skipped by the line-length cap.
- **At-rest encryption** — Longhand stores plain SQLite and Chroma files. Use filesystem-level encryption (FileVault, LUKS) if you need this.

## Input bounds

- **Parser:** 500MB per session file, 50MB per JSONL line — a line over the limit is skipped, not crashed on, and the rest of the file keeps parsing.
- **Filters:** any user-supplied keyword/path/project filter is truncated to 500 characters before use.
- **Hooks:** stdin bounded to 256KB; prompts capped at 8,000 characters before reaching the recall pipeline.
- **Semantic MCP server:** `limit` capped at 1,000, total output capped at 200,000 characters (on the tools that cap output at all — see **[MCP Tools Reference](MCP-Tools-Reference)**), search queries capped at 2,000 characters.
- **Shared MCP server:** search phrases capped at 200 characters, `limit` capped at 50, text/raw-JSON reads served in 8,000-character slices, connection opened read-only, and every query runs against a fixed per-query work budget independent of any argument passed.
- **Codex capture:** up to 50 rollouts per run, each up to 16 MiB and 20,000 events; larger ones are deferred, never partially imported.

## Permissions

The `~/.longhand/` data directory and its `logs/` subdirectory are created with `mode=0o700` (owner-only), with a small number of known exceptions where a file can exist before that mode is enforced ([#99](https://github.com/Wynelson94/longhand/issues/99)). The ingest lockfile (`.ingest.lock`) is `0600`. The SQLite and Chroma files themselves inherit the process umask inside that `0700` directory.

## For auditors

Full audit notes, trust boundary diagrams, and parameterized-SQL guarantees are in [SECURITY.md](https://github.com/Wynelson94/longhand/blob/main/SECURITY.md). If you find something, open an issue or contact the maintainer directly.
