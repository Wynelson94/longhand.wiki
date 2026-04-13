# Architecture

How Longhand turns a directory of JSONL files into sub-second semantic recall over your entire Claude Code history.

<!-- TODO: full architectural writeup with diagrams -->

## The pipeline

```
JSONL files (~/.claude/projects/)
    ↓
Parser (longhand/parser.py)
    ↓
Extractors (errors, file refs, topics, git)
    ↓
Per-session analysis (project inference, episode extraction, segment clustering, outcomes)
    ↓
Storage (SQLite + ChromaDB)
    ↓
Recall layer (time parsing, project matching, ranking, narrative)
    ↓
CLI + MCP server
```

<!-- TODO: explain each stage -->

## Core modules

### Parser
<!-- TODO: JSONL → Event, zero-loss, deterministic -->

### Extractors
<!-- TODO: per-event rules-based extraction; no LLM -->

### Analysis
<!-- TODO: per-session post-processing; runs at ingest, not at query time -->

### Storage
<!-- TODO: SQLite as source of truth, ChromaDB as search index, three collections -->

### Replay
<!-- TODO: deterministic file state reconstruction via sequential diff application -->

### Recall
<!-- TODO: query pipeline — time parsing, fuzzy project match, episode ranking, narrative assembly -->

### MCP server
<!-- TODO: protocol implementation, 16 tools, output truncation with pagination hints -->

---

## Key invariants

- **Everything is local.** SQLite and ChromaDB live in `~/.longhand/`. No network calls during recall.
- **No summarization.** Events are stored verbatim. The AI is never the gatekeeper of its own memory.
- **Deterministic analysis.** Rules-based, reproducible, same input → same output.
- **Fail-open hooks.** Claude Code proceeds even if Longhand crashes. Memory layer failure never blocks work.
- **Parameterized SQL everywhere.** No string concatenation, no command injection surface.

<!-- TODO: expand each invariant with the code that enforces it -->

---

## Where it lives on disk

<!-- TODO: directory layout of ~/.longhand/ -->

## Extending Longhand

<!-- TODO: adding a new extractor, a new analysis pass, a new MCP tool -->
