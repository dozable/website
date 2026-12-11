---
title: "Dozable 0.60.67 - Ctrl-Z no longer strands an agent — Dozable blog"
description: "Dozable 0.60.67 is on the stable channel. A held agent suspended with Ctrl-Z comes back by itself, and doz sessions fg or Ctrl-] z continues any stopped program."
date: 2026-12-11
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.67
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.67 - Ctrl-Z no longer strands an agent

*11 December 2026 · Release news*

A small release with one fix you'll be glad of the first time your finger slips. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.67.

```sh
doz upgrade
```

## What's new

- **[Ctrl-Z no longer strands an agent](https://dozable.com/blog/ctrl-z-in-a-held-agent).** Claude Code suspends
  itself on Ctrl-Z and waits for an `fg` that a held session had no shell to give. Now Dozable continues it about a
  second later, and the frame says so. Programs that use Ctrl-Z for something else, and a held login shell's own job
  control, behave as before.
- **`doz sessions fg PLACE SESSION`** and **Ctrl-] z** continue a suspended or stopped program at any time. A fenced
  session stopped for a git config change still continues only with `doz sessions resume`.

The [0.60.65 post](https://dozable.com/blog/doz-v0.60.65) covers the release before this one.
