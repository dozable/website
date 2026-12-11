---
title: "Ctrl-Z no longer strands an agent — Dozable blog"
description: "In Dozable 0.60.67 a Claude Code session suspended with Ctrl-Z comes back by itself, and doz sessions fg or Ctrl-] z continues any stopped program."
date: 2026-12-11
topics: [release-news, tips]
url: https://dozable.com/blog/ctrl-z-in-a-held-agent
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Ctrl-Z no longer strands an agent

*11 December 2026 · Release news, Tips and tricks*

Press Ctrl-Z in Claude Code by mistake and it suspends itself and asks for `fg`:

```
Claude Code has been suspended. Run `fg` to bring Claude Code back.
```

In a plain terminal your shell gives it that `fg`. A program Dozable holds has no shell above it, so until now nothing
could, and the session sat there waiting for ever. You had to find its process and send it a signal yourself.

## It comes back by itself

From 0.60.67, about a second after your Ctrl-Z, when the program says it's suspended and asks for `fg`, Dozable
continues it. It redraws, and the frame says what happened:

```
claude was suspended (Ctrl-Z) — continued; nothing here can fg it
```

Nothing is typed into the program. Dozable only continues it when all three are true:

- the Ctrl-Z reached the program itself;
- the screen then says it was suspended and asks for `fg`;
- it is not stopped for some other reason.

So the things that use Ctrl-Z differently keep working as before:

- **Programs with their own Ctrl-Z**, such as Antigravity's undo, or vim and less run directly.
- **A held login shell** (`doz hold` with nothing after it). Ctrl-Z, the shell's message and its `fg` work as in any
  terminal, and Dozable stays out of the way.
- **A program stopped on purpose**, such as a debugger's stop, or a fenced session that Dozable stopped for a git config
  change. These are never continued by themselves.

## Continue one yourself

To continue a suspended or stopped program at any time, press **Ctrl-]** then **z** in the session, or from any
terminal:

```sh
doz sessions fg @mac claude
```

That does what a shell's `fg` would. The one exception is a fenced session stopped for a git config change: that stop
is a guard's decision, so it still continues only with `doz sessions resume @mac SESSION`, once the change is dealt
with.

Upgrade with `doz upgrade`.
[Ctrl-Z in a session](https://dozable.com/docs/terminals-and-sessions#ctrl-z-in-a-session) in the manual has the
details.
