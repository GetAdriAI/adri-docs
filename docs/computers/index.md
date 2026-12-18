---
title: Computers
description: Your own Linux computer in Adri, with a terminal in the browser, the adri CLI, coding agents and web apps you can publish.
---

# Computers

A **computer** is your own Linux machine inside your Adri project. It keeps its files between sessions, you open a terminal on it from the browser or from your own machine, and Adri's agents can work on it for you. You find your computers under **Computers** in the project's sidebar.

Each computer has these tabs:

| Tab | What it is for |
|---|---|
| **Overview** | Its state, resources and live use, with Start, Stop and Restart at the top. |
| **Files** | The files in its working folder, `/work`. They are kept when the computer stops. |
| **Terminal** | A shell on the computer, in the browser. Open several with **New terminal**. |
| **Apps** | Web apps the computer serves, each at its own address. See [Publish an app](./publish-an-app.md). |
| **Sharing** | Who else in the project can use the computer. |
| **Activity** | What happened on it: the commands run, the changes made and the outside hosts it connected to. |
| **Settings** | Its name, size and disk, when it stops on its own after being idle, and transferring or deleting it. |

> In every screenshot, the red box shows where to focus.

## What you can do on a computer

- [Use the adri CLI](./use-the-adri-cli.md). The `adri` command is already installed on every computer. It reaches your project's API: workflows, the SAP Enabler, Kanban and every other operation Adri offers.
- [Run Claude Code or Codex](./coding-agents.md). Install a coding agent with npm and let it work in `/work`, next to the `adri` CLI.
- [Publish an app](./publish-an-app.md). Serve a web app from the computer at its own address, release it, and publish it to Production through your project's approval flow.

## Where a computer may connect

Computers have no direct route to the internet. Every outside connection goes through Adri's egress proxy, and it reaches only the hosts your project allows under **Project settings › Computers › Network**: package registries you tick (PyPI, npm, GitHub and others), **Other allowed hosts** you list, or the open internet if you switch it on. Private and internal addresses are always blocked, and the computer's **Activity** tab records each host it connected to.

## Open a terminal from your own machine

The browser terminal is the quickest way in. From your own machine, the `adri` CLI opens the same shell:

```bash
adri computer list
adri computer ssh agent-tools
```

`adri computer ssh` works for the computer's owner and for people it is shared with. The computer must be running; start it from **Overview** first.
