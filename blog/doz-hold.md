---
title: "Hold a program in Dozable with doz hold — Dozable blog"
description: "Dozable 0.60.45 adds doz hold, one command to run Claude Code, a dev server or any program in a session for the folder you're in, so it keeps running when your terminal closes and the same command brings you back to it."
date: 2026-12-09
topics: [release-news, tips]
url: https://dozable.com/blog/doz-hold
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Hold a program in Dozable with doz hold

*9 December 2026 · Release news, Tips and tricks*

Most of the time you don't want to set anything up. You're in a project folder and you want Claude Code running there,
or your dev server, or a test run, and you want it to still be there when you close the terminal. In 0.60.45 that's one
command:

```sh
doz hold claude
```

That starts Claude Code in a Dozable session for this folder and attaches your terminal to it. Close the terminal, or
press Ctrl-] twice to detach, and Claude keeps working. Run `doz hold claude` again, from this terminal or another one,
and you're back in the same session, on the same screen.

## Anything you run

```sh
doz hold                                   # your shell, in a session for this folder
doz hold claude                            # Claude Code
doz hold claude -- --model opus            # with your own flags
doz hold web --keep -d -- npm run dev      # a dev server, restarted if it dies; -d starts it without attaching
doz hold logs -- tail -F log/development.log
doz hold test -- npm test                  # when it ends you see the exit code, and r runs it again
```

Each session is named after the folder, plus the name you give it: in a folder called `my-app` you get `my-app`,
`my-app-claude`, `my-app-web` and so on. `doz hold --list` shows them, with what each runs and whether it's running.
To come back to one, use the same words: `doz hold web`. `--watch` attaches read-only, so you can look at a server
without typing into it, and `--in DIR` holds a program in another folder.

## Done with it

`doz unhold claude` ends the session and releases it, after a question. Inside a session, Ctrl-] opens the menu, and
**q** quits and releases the hold session in one step, returning your terminal to the shell.

## What it can reach

A held program runs on your Mac as you, with your files, Keychain and network, just like running it in a terminal
yourself. That's the point: it's your own work, held for you. If you want the usual fence (the folder only, the
network through Dozable's proxy), add `--fenced`, or make it the default:

```sh
doz config set hold.fence on
```

## The status row is on

Every terminal attached to a session now keeps its bottom row for Dozable: which session it is, where it runs, whether
you're in control or watching, and the key for the menu. If you'd rather not have it, `--no-frame` turns it off for
one attach, and `doz config set ui.terminal_frame off` turns it off for good.

Upgrade with `doz upgrade`, then try `doz hold claude` in a project folder.
[Terminals and sessions](https://dozable.com/docs/terminals-and-sessions) in the manual has every option.
