---
title: "Dozable 0.60.86 - one Sessions page for every session — Dozable blog"
description: "Dozable 0.60.86 is on the stable channel. The dashboard has one Sessions page for sessions on your Mac and in Sandboxes, sorted by what needs you, with a Decks view and a touch key row for phones. The Ctrl-] menu opens the picker, and a session opened from a Deckosaurus terminal shows up with its agent."
date: 2026-12-23
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.86
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.86 - one Sessions page for every session

*23 December 2026 · Release news*

This release brings the stable channel from 0.60.82 to 0.60.86, so it covers four builds: 0.60.83, 0.60.84, 0.60.85
and 0.60.86. The biggest change is in the dashboard, which now has one list for every session. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now.

```sh
doz upgrade
```

## One Sessions page for every session

Sessions on your Mac and sessions in Sandboxes used to live on different pages. Now they are in one list, sorted by
what needs you: sessions waiting on you first, then the ones working, then the rest. A filter narrows the list to the
Mac or to the Sandboxes.

- **"On this Mac" is gone.** Its page and any links to it go to Sessions.
- **Ended sessions fold away.** They no longer fill the list. They sit in a closed "Recently ended" section that shows
  the newest five, each with Restart and Forget, and Clear ended forgets them all. In the command line, the same
  clean-up is `doz sessions @mac --forget-ended`.
- **Files for sessions on the Mac.** The Files panel lists a Mac session's folder, with that folder's `.dozignore`
  rules applied. On the command line it is `doz files @mac --session NAME`.
- A session started with no terminal attached (from the dashboard, a keep or an agent) now starts at 140×40 instead
  of 80×24.

## Agent attention for every session

When Claude Code or Antigravity waits on you, finishes, or stops with an error, the session is marked in the list and
the dashboard can notify you. This used to work for sessions in Sandboxes; it now works for sessions on your Mac too.

## A Decks view

Sessions ▸ Decks lays sessions out as columns of live terminals. Up to six run live, and the rest show a recent
picture of their screen. A strip of tiles at the top moves between decks by tap, drag or vertical scroll, and Focus
gives one deck the whole page. A focused terminal is limited to a readable width and centred.

Watch or Control is remembered for each deck for 15 minutes, so moving from deck to deck doesn't drop you out of
control.

## Phones and tablets

A row of keys sits above the on-screen keyboard: Esc, Tab, Ctrl, Alt, the arrows, ^C, | ~ / -, Home, End, Page Up and
Page Down. Tap Ctrl or Alt once to apply it to the next key, or twice to lock it.

Two bugs went with it. Typing on a phone's keyboard now reaches a controlled terminal, including autocorrect and
predictive text, and the tall flashing cursor at the left of a terminal when you switch to Control is gone.

## Open the picker from the Ctrl-] menu

The Ctrl-] menu in `doz attach` has a new key, **a** ("all sessions", as in `doz a`). It opens the session picker
with every session everywhere, starting on the session you were in. Choose one and you attach with the picker's usual
keys: Enter or **c** for control, **w** to watch, **1-9** and **Shift-1-9** by number.

Esc or Ctrl-C in the picker takes you back to the session you came from, in the same mode. When the terminal is too
small for the menu panel, the one-line menu offers it as "a all". Only `doz attach` has this key. `doz run`, `doz up`
and the other commands that attach have no picker.

## Attaching over ssh

The manual has a new section on attaching to sessions on a Mac from another computer. `ssh -t MAC doz a` opens the
session picker there, and `doz attach` and `doz hold --in` work the same way, for sessions on the Mac and in
Sandboxes. It explains why `-t` is needed, how to leave with Ctrl-] Ctrl-], and how to turn on Remote Login.

If ssh says `command not found: doz`, the cause is that ssh starts a zsh that isn't a login shell, so it never reads
`~/.zprofile`. The fix is one line in `~/.zshenv` on the Mac you connect to:

```sh
eval "$(/opt/homebrew/bin/brew shellenv)"
```

The section also says to attach to a daemon that the Mac's own login started, so your Keychain stays reachable, and it
covers reaching the Mac from away from home (Tailscale, `mosh`), with the dashboard as the alternative in a browser.

## A held session now shows up in Deckosaurus with its agent

Say you start a session with `doz hold claude` in an ordinary terminal, and later open it from a Deckosaurus
terminal. Deckosaurus passes the terminal's details to the program it starts, which a session started in a plain
terminal never had. Before, opening it only printed "started without this terminal's handoff - Ctrl-] r restarts it
connected", and the app never learned what the agent was: the tab lost its agent icon and showed no warning of its own.

Now the attach also connects the session to the terminal, once, so Deckosaurus sees the agent and shows its own
warning that the session started without this deck's handoff. The hint still prints, and nothing is sent to the
running agent. Ctrl-] **r** still restarts the agent connected.

The attach doesn't make the session look as if it had been started connected, so the next attach prints the hint
again until you restart it.

For tools that read sessions, `doz sessions ls --json` and `doz sessions watch` rows have a new field,
`startedWithHandoff`. It is true only when the running program was started or restarted with the terminal's details.
Nothing existing changes: the field is an addition, and the watch wire stays at version 1.

The [manual's terminals and sessions page](https://dozable.com/docs/terminals-and-sessions) has the keys, and the
[0.60.82 post](https://dozable.com/blog/doz-v0.60.82) covers the release before these four.
