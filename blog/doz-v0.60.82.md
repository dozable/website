---
title: "Dozable 0.60.82 - watch a session straight from the picker — Dozable blog"
description: "Dozable 0.60.82 is on the stable channel. The session picker in doz attach numbers its sessions and can open one to watch as well as to control, a filter and a details box replace type-to-select, and the list stays up to date while it is open."
date: 2026-12-15
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.82
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.82 - watch a session straight from the picker

*15 December 2026 · Release news*

A few hours after 0.60.81, this release reworks the session picker you get from `doz attach` (or `doz a`) when you
don't name a session. It's on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as
0.60.82.

```sh
doz upgrade
```

## Control or watch, from the same list

Attaching in control lets you type into the session; watching shows it without letting a stray key reach the agent.
Until now the picker could only take control, and watching meant leaving it for `doz attach --watch NAME`. Now it
does both:

- **Enter** or **c** attaches in control; **w** watches.
- **The sessions are numbered**, as in the Ctrl-] menu. **1–9** attach to that row in control, and **Shift-1–9**
  watch it.
- **Shift-Enter** watches too, where your terminal tells it apart from Enter. Many terminals don't, so **w** is the
  key to rely on.

If you mostly watch, swap the default:

```sh
doz config set ui.picker_default watch
```

Then Enter and 1–9 watch, and Shift-1–9 take control. **c** and **w** always mean control and watch.

## A filter and a details box, instead of type-to-select

The picker used to narrow the list as you typed, which can't work once letters and digits are keys. Now **/** opens
a filter line: what you type keeps only the sessions whose name has it, and Enter goes back to the keys on the
narrowed list.

While you filter, **Tab** opens a box with the selected session's details. The arrows still move the selection with
the box open, and the box takes the same keys as the list, so you can read about a session and attach to it in one
place.

**Esc** goes back one step at a time: it closes the box, then clears the filter's text, then leaves the filter, and
only then closes the picker.

## What's fixed

- **The list stays up to date.** The picker refreshes every couple of seconds, so a session that starts, stops or
  starts waiting on you shows up while you look.
- **Esc closes the picker at once.** It used to wait for another key first.

Both had one cause: on macOS, waiting a limited time for a key from the terminal waited for the next key instead.
That is fixed for every place doz reads keys, not just the picker.

The [manual's terminals and sessions page](https://dozable.com/docs/terminals-and-sessions) has every key, and the
[0.60.81 post](https://dozable.com/blog/doz-v0.60.81) covers the release before this one.
