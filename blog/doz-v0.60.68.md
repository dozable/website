---
title: "Dozable 0.60.68 - hold an agent from another app's terminal — Dozable blog"
description: "Dozable 0.60.68 is on the stable channel. An agent started with doz hold in another app's terminal can now reach that app, through a handoff the app offers."
date: 2026-12-11
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.68
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.68 - hold an agent from another app's terminal

*11 December 2026 · Release news*

An agent held by Dozable can now stay connected to the app whose terminal you started it from. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.68.

```sh
doz upgrade
```

## What's new

- **[Hold an agent from another app's terminal](https://dozable.com/blog/hold-an-agent-from-an-apps-terminal).** In a
  terminal that offers a handoff (`AGENT_HOST_HANDOFF`), `doz hold claude`, `agy` or `codex` asks the app what the agent
  needs, checks it whole, starts the agent with it and tells the app which process it is. A fenced session never takes
  one, and `mac.terminal_handoff off` turns it off.
- **It follows you.** Attaching from another of the app's terminals connects the agent there, and **Ctrl-] r**
  restarts it connected to the terminal you're in.
- **It never stops a start.** If the handoff fails, the agent starts as before and Dozable says why. Only the
  variables' names are recorded, never their values.

The [0.60.67 post](https://dozable.com/blog/doz-v0.60.67) covers the release before this one.
