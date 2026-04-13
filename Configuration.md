# Configuration

Longhand ships with sensible defaults. You can tune hook behavior, relevance thresholds, and injection size for your workflow.

<!-- TODO: full config reference -->

## Viewing current config

```bash
longhand config
```

<!-- TODO: example output -->

## Hook configuration

### Relevance threshold
<!-- TODO: `hook.min_relevance` — how similar past context must be to your prompt before it gets injected -->

### Injection size
<!-- TODO: `hook.max_inject_chars` — upper bound on how much past context gets prepended to your prompt -->

### Enable / disable auto-injection
<!-- TODO: when you want Longhand passively watching vs only answering when asked -->

---

## Storage paths

<!-- TODO: where SQLite + ChromaDB live, how to relocate them -->

## Embedding model

<!-- TODO: which model ChromaDB uses by default, how to swap it -->

## MCP server settings

<!-- TODO: per-tool output budgets, truncation behavior -->
