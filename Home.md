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
- **[MCP Tools Reference](MCP-Tools-Reference)** — the 17 tools Claude agents can call, with a decision tree and [token budget](MCP-Tools-Reference#token-budget)
- **[CLI Reference](CLI-Reference)** — the 21 commands you can run from the terminal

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

To upgrade later: `pip install -U longhand`.

---

## Token cost

The most common question: *does Longhand consume a lot of tokens when Claude uses it?*

**No — every MCP tool is capped by design.** A full `recall` across 100+ sessions returns ~4K tokens. Reading one raw session JSONL directly costs 10–50× more. Longhand itself makes zero API calls; the only tokens consumed are the MCP payload Claude reads back. Full breakdown, per-tool caps, and tuning knobs: **[MCP Tools Reference → Token budget](MCP-Tools-Reference#token-budget)**.

---

## Current status

v0.5.8 — stable, daily-driver tested, security-audited (zero critical findings). Validated against 107 real Claude Code sessions, 53,668 events, 665 git operations, 376 problem→fix episodes, 299 conversation segments across 37 inferred projects. 140 unit tests passing.

Main repo: [github.com/Wynelson94/longhand](https://github.com/Wynelson94/longhand)
