---
title: "Dozable 0.60.90 - Antigravity runs on its own, and Remote Control is on — Dozable blog"
description: "Dozable 0.60.90 is on the stable channel. doz hold agy now starts Antigravity the same way every time, full screen and without stopping to ask, and an older session can be brought up to that without losing its conversation. Held Claude Code and agy sessions, and a workspace's manager and workers, start with Remote Control on. A fenced agy starts now."
date: 2026-12-30
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.90
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.90 - Antigravity runs on its own, and Remote Control is on

*30 December 2026 · Release news*

This release is about agents you leave running: they keep going without stopping to ask you something, and you can
reach them from your phone. It's on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as
0.60.90.

```sh
doz upgrade
```

## Antigravity, the same at every start

`doz hold agy` runs Antigravity with its permissions bypassed (marked, like any other bypass), its own terminal sandbox
off, and full screen so the mouse works. Until now some starts missed part of that: a restart, a kept agent coming back,
or a session from before `agy` was a built-in could come up inline, or stop and ask for approval. Now every start gets
the same flags: a restart, the panel's `r`, a kept agent's restart and a fenced one.

- **An older session** that runs a plain `agy` is never changed behind your back. `doz hold agy` says so in one line and
  attaches as before. `doz hold agy --restart-built-in` restarts it with the built-in's flags, and its conversation
  continues. Run it again and it says there was nothing to restart.
- **A kept session** stays kept when you do this from your own terminal. If an agent does it, the keep is cleared and
  This Mac's page says why, because bypassing permissions makes the agent more powerful.
- **Your own `--settings`** after `--` is merged into the built-in's, so agy gets exactly one. A settings file there is
  refused, and the message gives you the command that takes one.

## Remote Control is on

Held Claude Code and agy sessions now start with their own Remote Control, so you can pick them up from your phone. The
flag is added at each start and never written into the session's command. A workspace's manager and workers get it too.

Three settings decide it, all on by default:

- `agent.claude_remote_control` for Claude Code;
- `agent.agy_remote_control` for agy;
- `agent.workspace_remote_control` for a workspace's agents. A workspace agent needs both its program's setting and this
  one.

A space file's own `remote_control: true` or `false` on an agent wins over all three. The
[settings reference](https://dozable.com/docs/settings-reference) lists them.

**A fenced Claude Code is the exception.** The fence signs it in with this Mac's own login, but it hands that login over
in a way Claude Code treats as inference-only, so Remote Control can't work there. Dozable leaves it out, and the start
says why. A worker that needs Remote Control can run unfenced (`--isolation unfenced`), which means it acts as you.

## A fenced agy starts

`doz hold agy --fenced` used to fail at the start. A fenced agy now runs with a home of its own: your agy settings, keys
and installation id are copied in at each start, and your own `~/.gemini` folder is only read, never written.

It needs three things a fence keeps closed, and you give them by name:

- `--any-local-port`, for its language server. Without it, a fenced agy isn't started, and the message says why.
- `--keychain`, where its sign-in is kept. Without it, agy asks you to sign in.
- Google's hosts in its permissions. The start lists any that were refused, with the `doz net allow` words.

[Sessions on this Mac](https://dozable.com/docs/sessions-on-this-mac) has the full command, and `doz guide agy` prints it
in short.

## Also fixed

agy's subcommands, such as `agy conversations list`, and one-off print runs no longer get `--remote-control`, which made
them exit.
