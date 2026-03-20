---
name: creating-openclaw-telegram-bot
description: Use when standing up a dedicated OpenClaw Telegram bot with its own profile, gateway, agent workspace, and optional backend integration on the same machine.
license: MIT
metadata:
  author: Jeremy
  tags: openclaw, telegram, bot, profile-isolation, gateway, codex
---

# Creating OpenClaw Telegram Bot

## Overview

Use this when you need a real product bot, not another persona bolted into an
existing OpenClaw runtime. The safe default is one OpenClaw profile per bot,
its own local gateway port, its own workspace, and its own Telegram token file.

If webhook mode is the actual goal, use `openclaw-telegram-webhook` after the
basic bot is healthy.

## When to Use

Use this skill when:
- a new Telegram bot should be isolated from an existing OpenClaw bot
- an existing bot like Sherman must stay untouched
- the bot needs its own workspace and operating docs
- the bot should connect to an existing backend or helper script

Do not use this when:
- you only need another persona in the same runtime
- you are only fixing webhook delivery on an already-working bot

## Quick Reference

```bash
openclaw --profile <profile> onboard --non-interactive --accept-risk --mode local --auth-choice skip --gateway-auth token --gateway-token "<token>" --gateway-bind loopback --gateway-port <port> --workspace /absolute/path/to/workspace --skip-channels --skip-health --skip-ui --skip-skills --skip-search --no-install-daemon

openclaw --profile <profile> config set channels.telegram.enabled true
openclaw --profile <profile> config set channels.telegram.tokenFile '"/absolute/path/to/tokenfile"'
openclaw --profile <profile> config set channels.telegram.allowFrom '["<numeric-user-id>"]' --strict-json
openclaw --profile <profile> config set channels.telegram.groupAllowFrom '["<numeric-user-id>"]' --strict-json
openclaw --profile <profile> config set channels.telegram.dmPolicy '"allowlist"'
openclaw --profile <profile> config set channels.telegram.groupPolicy '"allowlist"'

openclaw --profile <profile> agents set-identity --workspace /absolute/path/to/workspace --from-identity
openclaw --profile <profile> gateway install --force --runtime node --port <port> --token "<token>"
openclaw --profile <profile> gateway start
openclaw --profile <profile> status --deep
```

## Workflow

1. Inspect the current OpenClaw state first.

```bash
openclaw status --deep
openclaw channels list --json
```

2. Create a dedicated profile and workspace.

```bash
openclaw --profile <profile> onboard \
  --non-interactive \
  --accept-risk \
  --mode local \
  --auth-choice skip \
  --gateway-auth token \
  --gateway-token "<random token>" \
  --gateway-bind loopback \
  --gateway-port <port> \
  --workspace /absolute/path/to/workspace \
  --skip-channels \
  --skip-health \
  --skip-ui \
  --skip-skills \
  --skip-search \
  --no-install-daemon
```

3. Give the new profile model auth.

If the same machine already has a working local Codex or OpenAI OAuth setup and
the new bot is for the same owner, reusing the local auth files is the fastest
path:

```bash
cp ~/.openclaw/agents/main/agent/auth-profiles.json ~/.openclaw-<profile>/agents/main/agent/
cp ~/.openclaw/agents/main/agent/auth.json ~/.openclaw-<profile>/agents/main/agent/
cp ~/.openclaw/agents/main/agent/models.json ~/.openclaw-<profile>/agents/main/agent/
```

Only do this for the same local owner account on the same machine.

4. Create the workspace identity files.

Minimum useful files:
- `AGENTS.md`
- `IDENTITY.md`
- `USER.md`
- `SOUL.md`
- `TOOLS.md`

Write the real operating constraints now. Do not leave the generic bootstrap in
place if this is a real bot.

5. Configure Telegram directly in the profile config.

```bash
openclaw --profile <profile> config set channels.telegram.enabled true
openclaw --profile <profile> config set channels.telegram.tokenFile '"/absolute/path/to/tokenfile"'
openclaw --profile <profile> config set channels.telegram.allowFrom '["<numeric-user-id>"]' --strict-json
openclaw --profile <profile> config set channels.telegram.groupAllowFrom '["<numeric-user-id>"]' --strict-json
openclaw --profile <profile> config set channels.telegram.dmPolicy '"allowlist"'
openclaw --profile <profile> config set channels.telegram.groupPolicy '"allowlist"'
```

6. Set the agent identity from `IDENTITY.md`.

```bash
openclaw --profile <profile> agents set-identity --workspace /absolute/path/to/workspace --from-identity
```

7. Install and start the gateway service.

```bash
openclaw --profile <profile> gateway install --force --runtime node --port <port> --token "<same token>"
openclaw --profile <profile> gateway start
```

8. Verify end to end.

```bash
openclaw --profile <profile> status --deep
openclaw --profile <profile> channels status --probe --json
openclaw --profile <profile> agent --agent main --message "Reply with exactly OK." --json
openclaw --profile <profile> message send --channel telegram --target <numeric-chat-id> --message "Bot is live." --json
```

9. If this bot fronts an existing backend, add a workspace helper script.

Put a small script in `tools/` that:
- reads local backend secrets from a known env file
- calls the backend's intake and assistant endpoints
- enforces the exact request contract

This is safer than free-form curl from the bot.

## Common Pitfalls

- Do not reuse an existing production bot profile for a new product bot.
- Telegram allowlists need numeric user ids, not usernames.
- Set `allowFrom` before switching `dmPolicy` to `allowlist`, or config
  validation will fail.
- `openclaw channels add --channel telegram` may be less reliable than direct
  `config set channels.telegram.*` for named profiles. If it behaves oddly, use
  direct config writes.
- A healthy Telegram token is not enough. Verify a real agent turn too.
- If backend intake requires attachments, do not pretend note-only evidence was
  stored.
- Telegram bot profile photos are still easiest to manage through Telegram or
  BotFather rather than the standard Bot API.

## Verification Checklist

- dedicated profile exists and is separate from existing bots
- gateway is running on its own port
- `status --deep` shows Telegram `OK`
- a real agent turn succeeds
- a real outbound Telegram message succeeds
- backend question path works if a backend helper is part of the bot
- backend evidence intake works if document capture is part of the bot
