# Inventory and plan (R-bot-hq-01)

Checked 2026-12-08 against `cryptonomicsed-byte/bot-hq` `main` (last push 2026-11-21). This file is the inventory and the proposed plan. It does not mark the checklist row done. Bino still approves.

## What this repo is

Bot HQ is a fork of [nickvasilescu/bot-hq](https://github.com/nickvasilescu/bot-hq). It is a chat app for a team of Hermes agents. Each agent has its own screen on one Orgo computer. Composio connects apps. xAI supplies voice and X research. The project describes itself as experimental and unofficial. License: MIT. Node 22 or newer.

GitHub's repo card still says **no primary language**. The language byte counts on the same day are not empty:

| Language | Bytes |
|---|---|
| TypeScript | 583,291 |
| CSS | 98,453 |
| Python | 98,409 |
| JavaScript | 63,123 |
| HTML | 8,236 |
| Shell | 7,683 |

Primary language in practice: **TypeScript**.

## Layout (158 files on main)

| Area | Role | Files |
|---|---|---|
| `server/` | Node server (Hono, SQLite, Hermes, Orgo, Composio, voice) | 46 |
| `web/` | React + Vite chat and screen viewer | 63 |
| `scripts/` | Install and pack helpers | 4 |
| `tests/` | End-to-end checks, plus one large sample audio file | 6 |
| `docs/` | Architecture, Orgo guide, xAI and Composio notes | 3 (before this file) |
| `assets/` | Icon, banner, two screenshots | 4 |
| Root | README, security, third-party notices, license, package workspaces | the rest |

Workspaces in `package.json`: `server` and `web`. Scripts: `dev`, `build`, `start`, `typecheck`.

## What is already written

- Chat that shows each step, a screen per bot, the owner's existing Hermes agent left as it is.
- App connections that wait for a person's OK.
- Voice, X search, routines, tasks, and a Library for files the bots make.
- One computer, up to four screens (Orgo's limit, as the README states).

## What this row asked for

Write the inventory and a proposed plan. Do not merge. Do not tick the checklist row.

## Proposed plan (not started here)

1. Leave this document for Bino to approve or reject.
2. After approval, the next coding pass can be a small README line that names TypeScript as the main language, so the "no code language" note is no longer the first fact people see. GitHub's own language card may still lag until it re-scans the repo.
3. Do not restart services, deploy, edit `/etc`, touch money or chain writes, or change Eco Control Center gate files from this fork.
4. Do not commit secrets. `.env.example` stays the only env file in git.

## Out of scope for this change

No product behavior changed. No dependency installs. No merge.
