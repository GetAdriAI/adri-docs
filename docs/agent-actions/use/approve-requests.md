---
title: Approve or deny requests
description: For approvers - find requests waiting for you, read what the agent wants to do, and decide.
---

# Approve or deny requests

This page is for **approvers**: people an approval flow names, usually members with the Change Approver role.

> In every screenshot, the red box shows where to focus.

## 1. Find what waits for you

When an agent's action needs your decision, you get an email and the **Approvals** entry in the project's sidebar shows a count. Open **Approvals**:

- **Waiting for you**: requests you can decide now.
- **Your requests**: what your own agents asked for.
- **All requests** (policy managers only): everything in the project, with a **State** filter.

![Waiting for you](/img/agent-actions/approve-requests/1.png)

The email carries only the action's name, the project, who asked, when it expires and a link. Arguments and SAP data are shown only in the app after you sign in, and the link only opens the request: it never decides it.

## 2. Read the request

Select a request to open it.

![A request: the exact call, who decides, Approve and Deny](/img/agent-actions/approve-requests/2.png)

| Section | What it tells you |
|---|---|
| **Read before this request** | Content from outside Adri and SAP that the conversation read before asking: web pages, uploaded files, third-party tools, newest first. Text there could have steered the agent; read the request with that in mind. |
| **The exact call** | The tool and exactly the arguments that will run. Passwords, keys and tokens are masked. |
| **Who decides** | Each step, who may decide it, and where it stands. |
| **Steps** | For a [change plan](./change-plans.md), every call in order. |

You see the request, never the conversation.

## 3. Decide

Write a **Comment** (needed to deny, so the requester knows why) and select **Approve** or **Deny**.

- If the flow asks for it, Adri asks for a code from your **authenticator app** first; the first time, it helps you set one up.
- Your decision is tied to what you saw. If the request changed while you read it, Adri says so and shows it again.
- **Deny** ends the request. **Approve** moves it to the next step, or, after the last step, lets it run.

The requester's chat updates, and the agent is told. Once approved, the call runs exactly as shown, once.

## Several at once

Tick requests in the list to **deny** or **cancel** several at once, with one reason. There is no bulk approve: every approval is a deliberate decision.

## States

| State | Meaning |
|---|---|
| Waiting | Waiting for a decision. |
| Approved | Approved, not run yet. |
| Ran | Ran after approval. |
| Failed | Approved but the call failed, or nobody was left who may decide. |
| Denied | Someone said no. |
| Expired | Nobody decided in time. It never runs. |
| Cancelled | The requester or a policy manager cancelled it. |
| Set aside | A newer request for the same object replaced it, or the policy changed before it ran. |

![All requests, for policy managers](/img/agent-actions/approve-requests/3.png)

## Requests from outside agents

Outside agents (Claude Code, Codex and others connected through the Adri MCP server) make requests the same way. They check back with the `approval_status` tool and, once approved, run the call with `run_approved_action`, which runs only that exact call, once.
