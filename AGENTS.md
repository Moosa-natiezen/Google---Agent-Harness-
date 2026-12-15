# AGENTS.md — Mandatory Competition Constraints

This repository is for the **Google - Agent Harness on Physical-Engineering's Last Exam (PLE)** Kaggle competition. All future coding sessions and agents MUST follow the constraints below. These constraints are hard requirements. Do not relax them without a direct instruction from the repository owner.

## 1. Runtime Container

- Base image: `debian:bookworm`.
- Resources: 2 CPUs and 4 GiB RAM.
- `/opt/harness` is **read-only** and must be at most **2 GiB compressed**.
- `/tmp` and `$HOME` are writable and limited to **1 GiB** each.
- Maximum task timeout: **6 hours**.

Do not write to `/opt/harness` at runtime. Put temporary files in `/tmp` or `$HOME`, and respect the 1 GiB limit.

## 2. Startup Protocol

- `serve.py` MUST bind to `0.0.0.0:$PORT` within **120 seconds** of startup.
- It MUST complete the smoke test file write.
- It MUST emit `done` over WebSocket when startup is complete.

Do not add slow startup work (large downloads, model loads, long imports) before the server binds and completes this protocol.

## 3. Network & Secrets

- **Zero** hardcoded API keys, tokens, or credentials in source code, tests, configs, or commit history.
- Do **not** commit `.env` files. `.env` and `.env.*` are git-ignored.
- In **Stage 2**, external internet access and web search are blocked.
- In Stage 2, the model endpoint and keys are injected via environment variables:
  - Endpoint variables: `MODEL_BASE_URL`, `OPENAI_BASE_URL`, `ANTHROPIC_BASE_URL`, `GOOGLE_GEMINI_BASE_URL`.
  - Standard provider API key environment variables (for example `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY` / `GEMINI_API_KEY`).
- Read endpoints and keys from the environment only. Never print, log, or persist secret values.

## 4. Artifacts Rules

- `artifacts/` at the repository root must be **unpacked** (regular files and directories, not archives such as `.zip`, `.tar`, `.tar.gz`).
- Total size: **<= 512 MiB**.
- Total file count: **<= 10,000 files**.
- **No Git LFS.**
- **No symlinks.**
- `artifacts/` must NEVER be git-ignored. Check `.gitignore` before changing it.

## 5. Compliance Checklist for Every Change

Before committing or pushing, verify:

1. No secrets or `.env` files are staged.
2. `serve.py` still binds to `0.0.0.0:$PORT` within 120 seconds and emits `done` over WebSocket.
3. Runtime code does not rely on external internet access in Stage 2.
4. `artifacts/` stays unpacked, within the size and file-count limits, and contains no symlinks or Git LFS pointers.
5. `.gitignore` still does not exclude `artifacts/`.
