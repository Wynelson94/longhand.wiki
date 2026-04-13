# Security

Longhand's threat model, trust boundaries, and hardening live in [SECURITY.md](https://github.com/Wynelson94/longhand/blob/main/SECURITY.md) in the main repo. That's the canonical document — this page is a summary and a pointer.

## TL;DR

- **Local-only.** No network calls from the core pipeline. Your data never leaves your machine.
- **No subprocess execution.** Longhand never shells out based on content from JSONL files.
- **Parameterized SQL everywhere.** No string concatenation in queries. Every filter goes through bind parameters.
- **Read-only on source files.** `~/.claude/projects/` is never written to.
- **Fail-open hooks.** A Longhand crash doesn't block Claude Code.

## What's defended against

<!-- TODO: list the 9 threats with one-line mitigations -->

- Command injection
- SQL injection
- Path traversal
- OOM via oversized input
- <!-- TODO: remaining threats -->

## What's explicitly out of scope

<!-- TODO: document the 4 out-of-scope items and why -->

- Filesystem read access for a user who already controls the machine
- Malicious MCP client
- Secrets in prompts that get written to JSONL
- <!-- TODO: the 4th -->

## Input bounds

<!-- TODO: MAX_FILE_SIZE_BYTES, MAX_LINE_LENGTH, MAX_FILTER_LENGTH, etc. from SECURITY.md -->

## For auditors

Full audit notes, trust boundary diagrams, and parameterized-SQL guarantees are in [SECURITY.md](https://github.com/Wynelson94/longhand/blob/main/SECURITY.md). If you find something, open an issue or contact the maintainer directly.
