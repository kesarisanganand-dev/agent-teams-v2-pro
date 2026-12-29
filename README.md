# Agent Teams v2.5 Pro — Extreme Hardened Multi-Agent Orchestrator

A complete, zero-dependency, **MIT-licensed** successor to `777genius/agent-teams-ai` built directly for GitHub repositories.

## What's New in v2.5 Pro (vs. `agent-teams-ai` & v2.0 Core)

- **Hardened Control Plane (`orchestrator/security.py`, `orchestrator/server.py`)**: Fixes `CVE-2026-116228` & `CVE-2026-110953` with loopback-only binding, CSPRNG Bearer token auth (`hmac.compare_digest`), repo-root path jailing, and fail-closed `skip_permissions=False`.
- **SQLite WAL Durable Store (`orchestrator/store.py`)**: Replaces ephemeral JSON-only session state with ACID-safe persistence for tasks, comments, isolated task logs, message ACK/DLQ status, and per-model spend history.
- **Git Worktree Isolation (`orchestrator/worktree.py`)**: Gives every concurrent agent its own isolated branch and worktree (`.agent-worktrees/<task-id>`) so parallel teammates never overwrite each other's edits.
- **Diff & Secret Guard (`orchestrator/diff_guard.py`)**: Enforces declared `owns_paths` glob boundaries per agent and blocks accidental secret/API-key leaks before merge.
- **Multi-Provider HTTP Adapter (`orchestrator/providers.py`)**: Unified stdlib adapter for OpenAI, Anthropic, Gemini, and local OpenAI-compatible runtimes (Ollama, LM Studio, llama.cpp, vLLM) with timeout caps, retries, and exact token-cost telemetry.
- **Hard Budget Circuit Breakers (`orchestrator/budget.py`)**: Automatically halts runaway tasks/teams at 100% spend or token limits (not passive alerts).
- **Reliable Typed Mailbox (`orchestrator/mailbox.py`)**: Explicit `ACK` / `NACK` / retry / Dead-Letter Queue preventing silently dropped replies.
- **Built-in Web Console (`orchestrator/ui.html`)**: Lightweight Kanban + live status UI with zero Electron bloat.
- **GitHub Actions Gate (`.github/workflows/agent-team-review.yml`)**: Automated spec validation, secret/ownership check, and unit tests on every PR.

## Quick Start

```bash
# 1. Validate your declarative team configuration
python3 -m orchestrator.cli validate

# 2. Run the end-to-end Pro smoke check (DAG + SQLite + DiffGuard + Fail-Closed)
python3 -m orchestrator.cli demo

# 3. Run the complete security & architecture test suite
python3 -m unittest discover -s tests -v

# 4. Launch the authenticated control plane & built-in console
python3 -m orchestrator.cli serve --port 8420
```
