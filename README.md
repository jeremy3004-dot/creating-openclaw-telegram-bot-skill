# Creating OpenClaw Telegram Bot

Reusable skill for standing up a dedicated OpenClaw Telegram bot with:

- its own isolated OpenClaw profile
- its own gateway port and local service
- its own agent workspace and identity docs
- optional integration into an existing backend
- verification steps for Telegram health, agent health, and backend wiring

## Included

- `SKILL.md` with the full setup workflow
- guardrails for isolation, allowlists, and verification
- notes on pitfalls discovered during a real Tax Agent bot setup

## Local Installation

Copy this skill into your Codex or Claude skills directory, or install it from
the repo using your normal skill installation workflow.

## Why This Exists

This skill was extracted from a real production-style setup where a new
Telegram-facing OpenClaw Tax Agent had to be isolated from an existing bot,
connected to local OpenAI Codex auth, and verified against a live backend.
