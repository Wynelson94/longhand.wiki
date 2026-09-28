# Roadmap

Where Longhand is headed, what's actively being worked on, and where contributors can help.

## Current version

**v1.2.3** (2026-09-27) — a docs-accuracy pass turned into six user-facing fixes: the MCP timeline's `tail` now returns the true last N events even past 5,000 events in a session, `setup`'s closing hint points at `status --days 7` instead of the removed `recap`, `setup` and its MCP step are honest about registering Claude **Desktop** and printing the Claude Code command separately, retired-tool hints and recall footers point at `search(session_id=…, query=…, context_events=5)`, the MCP `reconcile` schema's stated default now matches its dry-run behavior, and `--skip-analysis` is documented as skipping analysis only — events are still stored and embedded. Full details in the [CHANGELOG](https://github.com/Wynelson94/longhand/blob/main/CHANGELOG.md). GitHub Releases exist for v1.0.0 through v1.2.2; the CHANGELOG is the canonical record either way.

---

## Shipped since v1.0 (not previously reflected on this page)

v1.0.0 itself was subtraction plus written promises — see below — but four minor releases have shipped real features since:

| Version | What shipped |
|---|---|
| 1.1.0 | Codex capture (`codex-sync`, the shared `longhand-shared` server) — see **[Codex](Codex)** |
| 1.2.0 | The Codex finalizer — archived threads get embeddings/episodes/project-inference on their own once quiet |
| 1.2.1 | Three MCP-path fixes: `get_session_timeline`'s `limit`/`offset` (previously ignored), the shared server's timeline ordering (previously interleaved subagent threads), and `search`'s auto-scope vs. explicit `session_id` (previously could intersect to zero hits) |
| 1.2.2 | The recall age-gap note ([#82](https://github.com/Wynelson94/longhand/issues/82)) — flags when the best match is much older than a newer alternative; Codex `compacted` records stop tripping the format-drift warning |
| 1.2.3 | The six docs-audit fixes listed above ([#95](https://github.com/Wynelson94/longhand/issues/95)) |

## v1.0 promises — status

v1.0 was deliberately boring: mostly subtraction, plus written promises about what would never silently break again.

| Item | Status |
|---|---|
| Remove 4 deprecated CLI commands (`recap`, `continue`, `patterns`, `reanalyze`) and 6 MCP tool listings — the MCP names keep *answering* forever with a migration note | Shipped 1.0.0 |
| `COMPATIBILITY.md` — five 1.0 promises, each with a named enforcement artifact (stable surface, forward data compatibility, hook guarantees, upstream-drift-never-silent, honest metrics) | Shipped 1.0.0 |
| Old-schema fixture database that must keep opening; zero self-deprecation warnings | Shipped 1.0.0 |
| Surface-consistency check (docs can't silently drift from the registered tool/command list) | Shipped 1.0.0 for README + `CLAUDE.md`; extended to runtime hint text in 1.2.3. The wiki and the plugin's own README aren't covered by this check yet ([#107](https://github.com/Wynelson94/longhand/issues/107)) — this audit-and-fix pass was a manual substitute for that gap. |
| MCP `reconcile` defaults to a dry run (`fix=true` required to apply) | Shipped 1.0.0; the tool's own schema text caught up to match in 1.2.3 |
| Windows support tier | Decided at 1.0.0: **best-effort**, not a supported tier. A non-blocking `windows-latest × py3.12` CI leg has been green since v0.13.0 — that's evidence, not a promotion. |

---

## Exploring (1.x — allowed by the v1.0 promises, deliberately after them)

- **Single-writer daemon** — replace the lockfile protocol with one writer process; internal change, no surface impact. Open.
- **ChromaDB replacement spike** — sqlite-vec or an FTS5 hybrid, measured with `scripts/recall_diff.py` before/after. Would drop the ~80MB ONNX download and the heaviest dependency. Open.
- **`raw_json` deduplication** — an `entries` table keyed by entry hash; the design exists, execution is 1.x. Open.
- **Local-model extraction experiments** — opt-in, local-only, layered on top of the deterministic rule-based core, which has hit its practical ceiling. Open.
- **Streaming ingest for >500MB transcripts**; **many-to-many session↔project attribution.** Both open.

## Known limitations (filed as issues, not silently accepted)

Each of these came out of a full accuracy pass against the code (2026-09-27) and is tracked individually rather than folded into a vague "known issues" note:

- [#96](https://github.com/Wynelson94/longhand/issues/96) — `config --set` writes `~/.longhand/config.json` unconditionally, ignoring a relocated `--data-dir`/`LONGHAND_DATA_DIR`; `--edit` is currently a no-op.
- [#97](https://github.com/Wynelson94/longhand/issues/97) — running `analyze` on an archived Codex session can block it from ever being finalized.
- [#98](https://github.com/Wynelson94/longhand/issues/98) — collection rebuilds (`analyze --all`) drop the CPU-pinned embedder configuration.
- [#99](https://github.com/Wynelson94/longhand/issues/99) — `~/.longhand` can be created without `0700` permissions in a small number of code paths.
- [#100](https://github.com/Wynelson94/longhand/issues/100) — `doctor`'s Claude Code MCP row checks `~/.claude.json` directly and misses plugin-provided servers.
- [#101](https://github.com/Wynelson94/longhand/issues/101) — the update check runs on exit of `shared-mcp`, `mcp serve`, and `demo` (and the scheduled reconciler), not just the interactive CLI.
- [#102](https://github.com/Wynelson94/longhand/issues/102) — `search`'s project auto-scope can't be deliberately combined with an explicit `session_id`; an explicit `session_id` just turns it off.
- [#103](https://github.com/Wynelson94/longhand/issues/103) — MCP output caps are inconsistent: 5 of 13 tools are tunable, 2 are fixed, 6 have no cap at all.
- [#104](https://github.com/Wynelson94/longhand/issues/104) — several CLI commands' session-prefix resolution scans only the 1,000 most recent sessions.
- [#105](https://github.com/Wynelson94/longhand/issues/105) — `mcp install` writes the macOS Claude Desktop config path regardless of host OS.
- [#106](https://github.com/Wynelson94/longhand/issues/106) — the `get_stats` tool description promises a `data_dir` field the response doesn't actually include.
- [#107](https://github.com/Wynelson94/longhand/issues/107) — the surface-consistency test suite doesn't cover the plugin README or this wiki.

## Help wanted

- **Documentation** — this wiki gets a full pass roughly per release; between passes, drift shows up as one of the issues above.
- **Language-specific error pattern matchers** in `longhand/extractors/errors.py` (per-command suppression context landed in v0.13).
- **New transcript entry-type shapes** for the drift-canary fixture corpora — `tests/fixtures/transcript_shapes/` (Claude Code) and `tests/fixtures/codex_shapes/` (Codex). `scripts/harvest_entry_shapes.py` turns a real transcript into a new fixture in about 5 minutes.

## Explicitly not planned

- **Cloud-hosted version** — would violate the local-only design principle. Everything stays on your machine.
- **An LLM in the ingest path** — analysis stays deterministic and free; any future model-assisted extraction will be opt-in, local, and layered on top.

---

## How to propose something

Open an issue at [github.com/Wynelson94/longhand/issues](https://github.com/Wynelson94/longhand/issues) with the problem you're trying to solve, not the feature you think solves it. Feature-first proposals get closed; problem-first proposals start a real conversation.
