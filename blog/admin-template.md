---
title: "The Admin workspace template - one agent with your full access — Dozable blog"
description: "Dozable 0.60.47 adds the Admin workspace template, first in the list, with one Claude Code agent that runs unfenced and acts as you, for the jobs that need your whole Mac, and it says so plainly every time it starts."
date: 2026-12-09
topics: [release-news, tips]
url: https://dozable.com/blog/admin-template
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# The Admin workspace template - one agent with your full access

*9 December 2026 · Release news, Tips and tricks*

Every workspace template Dozable shipped until now kept its agents fenced: held to their folder, with the network
through Dozable's proxy and your Keychain closed. That's the right default for agents working on a project. But some
jobs are about the Mac itself, like tidying up, installing and updating tools, looking after other agents or signing a
build, and a fence gets in the way of every one of them.

0.60.47 adds a template for that, first in the list: **Admin**.

## What it is

One Claude Code agent, named `admin`, in a workspace with a room where you talk to it. It runs **unfenced**: it acts
as you, with your files, your Keychain and your network, just like a program you start in your own terminal. Nothing
filters what it reaches.

That's a real choice, so Dozable shows it wherever the agent appears:

- **In the dashboard**, the Admin card in New workspace carries "Unfenced — acts as you". When you choose it, the
  screen says what that means, and **Create and start** stays off until you tick "Yes, admin acts as me". The tick is
  never set for you.
- **In the terminal**, `doz workspace templates` lists it as `admin (unfenced · acts as you)`, and making one needs
  `--yes`, which is your confirmation:

  ```sh
  doz workspace new mac-admin --template admin --yes
  ```

- **At every start.** The confirmation isn't a one-time thing. Each time the workspace starts or wakes, the agent is
  confirmed again, and waking it from the dashboard asks for the same tick.

## When to use which

Use **Admin** when the work is the Mac itself and you'd otherwise do it in your own terminal. For work on a project,
**One agent** is right after it in the list: the same single agent, fenced to the project's folder. The other
templates (a builder and a reviewer, fix-it, video) keep their agents fenced or in a Sandbox, as before.

Upgrade with `doz upgrade`, then open New workspace in the dashboard, or run `doz workspace templates admin` to see the
whole template. [Workspaces](https://dozable.com/docs/workspaces) in the manual has the details.
