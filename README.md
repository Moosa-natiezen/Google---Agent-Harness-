# Google - Agent Harness on Physical-Engineering's Last Exam (PLE)

Repository for the PLE Kaggle competition agent harness.

See [AGENTS.md](AGENTS.md) for the mandatory competition constraints that all coding sessions must follow.

## Local Workspace Layout

```text
.
├── AGENTS.md      # Mandatory competition constraints for all coding agents
├── LICENSE        # Apache-2.0 license
├── README.md      # This file
├── harness/       # Harness runtime code (serve.py, agent harness, WebSocket entrypoint)
├── prompts/       # Prompt templates and instructions used by the harness
├── tests/         # Tests for harness behavior and compliance checks
└── artifacts/     # Unpacked artifacts (<= 512 MiB, <= 10,000 files, no symlinks, no Git LFS)
```

## Compliance Summary

- Runtime container: `debian:bookworm`, 2 CPUs, 4 GiB RAM, read-only `/opt/harness` (<= 2 GiB compressed), writable 1 GiB `/tmp` and `$HOME`, 6-hour max task timeout.
- Startup: `serve.py` binds to `0.0.0.0:$PORT` within 120 seconds, completes the smoke test file write, and emits `done` over WebSocket.
- Secrets: no hardcoded API keys and no committed `.env` files. Stage 2 has no external internet or web search; model endpoints and keys come from environment variables.
- Artifacts: `artifacts/` must be unpacked, <= 512 MiB, <= 10,000 files, with no Git LFS and no symlinks.
