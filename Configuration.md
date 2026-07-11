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

Everything lives under one data directory — SQLite (`longhand.db`), the ChromaDB vector store (`chroma/`), `config.json`, and `logs/`.

Resolution order (one rule everywhere, *new in v0.13.0*): an explicit `--data-dir` flag > the **`LONGHAND_DATA_DIR`** environment variable > `~/.longhand`. Because child processes inherit the environment variable, setting it relocates the store for the CLI, the hooks, spawned background workers, and the MCP server in one move — and the optional launchd reconciler bakes the resolved path into its plist. `longhand doctor` prints the resolved directory and which source won.

## Environment variables

- **`LONGHAND_DATA_DIR`** — relocate the data directory (see above).
- **`LONGHAND_NO_UPDATE_CHECK=1`** — disable the once-daily version check against pypi.org entirely (it already never runs from hooks or the MCP server).

## Embedding model

<!-- TODO: which model ChromaDB uses by default, how to swap it -->

## MCP server settings

<!-- TODO: per-tool output budgets, truncation behavior -->
