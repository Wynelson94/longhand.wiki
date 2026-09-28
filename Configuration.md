# Configuration

*Current as of v1.2.3.* Longhand ships with sensible defaults. You can tune hook behavior, relevance thresholds, injection size, and opt-in redaction for your workflow.

## Viewing current config

```bash
longhand config
```

Prints a table of every `hook.*` key plus `redact.enabled`, each with its current value and a one-line description, followed by the config file's path:

```
Key                    Value   Description
hook.min_relevance     2.5     Minimum relevance score to inject context (higher = less noise)
hook.max_inject_chars  2000    Max characters injected per prompt (controls token usage)
hook.max_episodes      2       Max episodes to consider per query
hook.enabled           True    Whether the prompt hook is active
redact.enabled         False   Mask secret-shaped strings (API keys, tokens) at ingest

Config file: /Users/you/.longhand/config.json
Edit with: longhand config --set hook.min_relevance=3.0
```

Edit a key with `longhand config --set <key>=<value>`, e.g. `longhand config --set hook.min_relevance=3.0` or `longhand config --set redact.enabled=true`. Only `hook.*` and `redact.*` keys are accepted. `--edit` is also a flag on this command, but today it has no effect beyond suppressing the table — there's no interactive editor.

## Hook configuration

All of these apply to the **UserPromptSubmit** hook (auto-context injection before Claude sees your next prompt), not to `recall` itself — a manual `longhand recall` or MCP `recall` call always searches, regardless of these thresholds.

### Relevance threshold — `hook.min_relevance` (default `2.5`)

Before injecting anything, the hook computes a relevance score for the top-ranked episode against your prompt: **1 point per distinct word of 4+ letters** that appears in your prompt *and* in that episode's problem/diagnosis/fix text, **plus confidence × 2**. If the score is below `hook.min_relevance`, nothing is injected — silently, so a low-signal prompt never gets noisy unrelated context glued to it. Only episodes are ever injected this way, not conversation segments. Raise the threshold for less noise; lower it if genuinely relevant context is getting skipped.

Two more gates apply regardless of the threshold: prompts under 12 characters skip recall entirely (not worth the round-trip), and prompts are capped at 8,000 characters before being passed to the recall pipeline.

### Injection size — `hook.max_inject_chars` (default `2000`)

Upper bound on how much text gets prepended to your prompt as `additionalContext`. Longer injected text is cut with a trailing `[... capped at N chars]` marker rather than silently truncated. Lower it to control token usage further; the whole point of this hook is a small, high-signal nudge, not a second copy of the episode.

### Enable / disable — `hook.enabled` (default `true`)

Set to `false` to make the UserPromptSubmit hook a no-op without uninstalling it (`longhand prompt-hook uninstall` removes the hook entry from `~/.claude/settings.json` entirely; `hook.enabled=false` just short-circuits it). Related, but separate: `hook.max_episodes` (default `2`) caps how many candidate episodes the hook considers when scoring relevance.

### Redaction — `redact.enabled` (default `false`)

When `true`, secret-shaped strings (AWS/GitHub/Anthropic/OpenAI/Slack/Stripe keys, JWTs, DB URLs with passwords, SSNs, plausible card numbers) are masked **at parse time**, before anything reaches SQLite, Chroma, or a Codex record — covering raw JSON too. It only affects data ingested *after* it's turned on; run `longhand redact` (scan-only) or `longhand redact --apply` (masks in place and re-embeds affected vectors) to retroactively cover data already in the store. See **[Security](Security)** for the full pattern list and what redaction does and doesn't catch.

---

## Storage paths

Everything lives under one data directory: SQLite (`longhand.db`, plus its WAL/SHM files), the ChromaDB vector store (`chroma/`), `config.json`, a project-path cache (`cache/jsonl_project_map.json`), the update-check cache (`update-check.json`), the ingest lockfile (`.ingest.lock`, mode 0600), and `logs/` (`hook-errors-YYYY-MM-DD.log`, `background-ingest.log`, `background-backfill.log`, `reconcile.log`, `codex-sync.log`).

Resolution order (one rule for most of Longhand, *since v0.13.0*): an explicit `--data-dir` flag > the **`LONGHAND_DATA_DIR`** environment variable > `~/.longhand`. Because child processes inherit the environment variable, setting it relocates the store for the CLI, the hooks, spawned background workers, and the MCP server in one move — and the optional launchd reconciler bakes the resolved path into its plist. `longhand doctor` prints the resolved directory and which source won.

**Two exceptions to that one rule:**
- **`longhand config --set`** always writes `~/.longhand/config.json`, ignoring both `--data-dir` and `LONGHAND_DATA_DIR` — while the hooks and every reader load the config from the *resolved* data directory. On a relocated store, `config --set` edits a file nothing actually reads ([#96](https://github.com/Wynelson94/longhand/issues/96)). Edit the config file directly in the relocated directory as a workaround.
- **`--data-dir` passed to `setup`/`ingest`** is not carried into the hook or MCP registration commands those steps run internally, and `doctor` itself takes no `--data-dir` at all. If you need a relocated store, set `LONGHAND_DATA_DIR` rather than relying on `--data-dir` alone — the environment variable is the only thing that reaches every entry point.

The data directory is created with `mode=0o700` (owner-only), with a small number of exceptions where a file can be created before that mode is enforced ([#99](https://github.com/Wynelson94/longhand/issues/99)).

## Environment variables

- **`LONGHAND_DATA_DIR`** — relocate the data directory (see above).
- **`CODEX_HOME`** — override where Codex capture looks for rollouts (default `~/.codex`; scans both its `sessions` and `archived_sessions` subdirectories). `codex-sync --codex-home` overrides it per-invocation.
- **`LONGHAND_NO_UPDATE_CHECK=1`** — disable the once-daily version check against pypi.org entirely: no cache reads, no hint, no network refresh.

Without that opt-out, the version check is **not** limited to the interactive CLI the way earlier docs claimed. It's excluded only from the hidden hook/plumbing entry points (`ingest-session`, `ingest-live`, `__prompt-hook-run`, `mcp-server`, `context`, `backfill-episodes`). `shared-mcp`, `mcp serve`, and `demo` are ordinary top-level commands, so a refresh (respecting the 24-hour cache TTL) fires when *they* exit too — including the scheduled reconciler's `reconcile --fix`, at most once per 24 hours in practice since it just reuses the cache. `longhand doctor` is the one exception in the other direction: it forces a fresh check on every run, regardless of the cache ([#101](https://github.com/Wynelson94/longhand/issues/101)). The only thing ever transmitted is the HTTPS request to pypi.org itself.

## Embedding model

Not configurable. Every Chroma collection (events, sessions, projects, segments, episodes) shares one instance of Chroma's bundled `all-MiniLM-L6-v2`, run locally through ONNX on CPU — no GPU, no remote inference, no per-collection model loading. Documents are truncated to 2,000 characters before embedding (the full text is always retrievable from SQLite by ID); upserts batch at 500 documents at a time. The ~80MB model download is cached outside the data directory, at `~/.cache/chroma/onnx_models/all-MiniLM-L6-v2`, so moving or deleting `~/.longhand` doesn't re-trigger the download.

## MCP server settings

There is no server-side configuration file for either MCP server — no port, no env-based tuning beyond `LONGHAND_DATA_DIR`. Every knob is a per-call argument:

- **Semantic `longhand` server:** `max_chars` on the 5 tools that accept it (see **[MCP Tools Reference → Token budget](MCP-Tools-Reference#token-budget)**), `limit` up to 1,000, and search queries truncated at 2,000 characters before reaching the embedding model.
- **Shared `longhand-shared` server:** `limit` capped at 50, search phrases capped at 200 characters, and text/raw-JSON reads served in 8,000-character slices. It also runs every query against a fixed per-query work budget (an internal SQLite instruction-count ceiling), independent of any argument you pass.
