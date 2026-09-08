# Longhand

**Persistent local memory for Claude Code.** Every tool call, every file edit, every thinking block from every session — stored verbatim on your machine. Searchable, replayable, and recallable by fuzzy natural-language questions. Zero API calls. Zero summaries. Zero decisions made by an AI about what's worth remembering.

---

## The Inversion

Everyone is solving AI memory by making the context window bigger. 1M tokens. 2M tokens. Context-infinite.

Longhand goes the other direction. **The model doesn't need to carry the memory. The disk does.**

Your past sessions are already on disk, written by Claude Code itself, in JSONL files that contain every event verbatim. Longhand reads those files, indexes them locally, and gives you semantic recall over your entire history without sending a token through anyone else's API.

**Local. Complete. Yours.**

---

## Start here

- **[Getting Started](Getting-Started)** — install, setup, first recall in under 5 minutes
- **[Codex](Codex)** — one archive for Claude Code *and* Codex: capture Codex threads, search both from either client (1.1.0+)
- **[MCP Tools Reference](MCP-Tools-Reference)** — the 13 tools Claude agents can call, with a decision tree and [token budget](MCP-Tools-Reference#token-budget), plus the four-tool shared server
- **[CLI Reference](CLI-Reference)** — the 29 commands you can run from the terminal

## Going deeper

- **[Architecture](Architecture)** — parser → extractors → analysis → storage → recall
- **[Configuration](Configuration)** — hook tuning, relevance thresholds, injection size
- **[Security](Security)** — trust boundaries and threat model

## When things break

- **[Troubleshooting](Troubleshooting)** — hook not firing, MCP not showing up, ingest slow

## Where it's going

- **[Roadmap](Roadmap)** — known gaps, planned features, help wanted

---

## 30-second install

```bash
pip install longhand
longhand setup
longhand recall "that stripe webhook bug from last week"
```

That's it. `longhand setup` ingests your existing Claude Code history, installs the SessionEnd hook so new sessions auto-ingest, registers the MCP server so Claude can call `recall` during live sessions, and runs `longhand doctor` to verify everything wired correctly.

## Upgrading

```bash
pip install --upgrade longhand
```

**Coming from 0.5.x?** v0.6.0 fixed two failure modes that could cause `recall_project_status` to miss real sessions: multi-project sessions were attributed to `$HOME` (because project inference only looked at the first-event cwd), and there was no reconciliation for transcripts whose SessionEnd hook failed silently. Run this once to replay your history with the corrected logic:

```bash
longhand reconcile --fix
```

Idempotent. Prints a summary of drift (how many sessions were un-ingested, how many had `project_id IS NULL`) and, with `--fix`, re-ingests those buckets using the improved attribution. Typical throughput: ~1–2 sessions/sec.

**Coming from 0.5.8 or earlier?** Chain the upgrades — `longhand reconcile --fix && longhand analyze --all`. The first replays attribution; the second rebuilds episodes and embeddings with current extractors.

**Use Codex too?** After upgrading to 1.1.0, `longhand codex-sync` captures every Codex thread on the machine once; from then on `reconcile --fix` keeps them current. See **[Codex](Codex)**.

---

## Token cost

The most common question: *does Longhand consume a lot of tokens when Claude uses it?*

**No — every MCP tool is capped by design.** A full `recall` across 100+ sessions returns ~4K tokens. Reading one raw session JSONL directly costs 10–50× more. Longhand itself makes zero API calls; the only tokens consumed are the MCP payload Claude reads back. Full breakdown, per-tool caps, and tuning knobs: **[MCP Tools Reference → Token budget](MCP-Tools-Reference#token-budget)**.

---

## Current status

v1.2.0 — stable, daily-driver tested, security-audited (zero critical findings), on PyPI, available as a Claude Code plugin, and captures Codex Desktop / CLI threads into the same archive, indexing each one on its own once it goes quiet. Validated against 433 real Claude Code sessions across 37 inferred projects (measured 2026-08-12). 588 unit tests passing.

Main repo: [github.com/Wynelson94/longhand](https://github.com/Wynelson94/longhand)
