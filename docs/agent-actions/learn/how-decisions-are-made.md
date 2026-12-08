---
title: How a decision is made
description: Actions, kinds, single SAP operations, rules and defaults, and how Adri picks one outcome when several rules match.
---

# How a decision is made

## The words Agent Actions uses

| Word | Meaning |
|---|---|
| **Action** | Something an agent can do, in plain words: "Release a transport request or task", "Delete SAP development objects", "Run code in the sandbox". There are about 90. |
| **Kind** | One of six groups of actions (see below). Every action has exactly one kind. |
| **Single SAP operation** | One specific call into SAP, such as "Delete object" (`adt:service/ddic.delete_object`). There are more than 13,000, and each belongs to exactly one action. |
| **Route** | How an agent reaches SAP: **ADT** (the ABAP Development Tools connection) or the **enabler** (Adri's HTTP services installed in SAP). See [Two routes into SAP](./two-routes-into-sap.md). |
| **Rule** | What it applies to, optional conditions ("only when the system is production"), and an outcome. |
| **Default** | The outcome for each kind of action when no rule matches. |
| **Approval flow** | Who decides a request that needs approval, step by step, and how long they have. |
| **Draft / active policy** | You edit the draft; agents follow the active policy. Activating makes the draft active. |
| **Preview** | Some operations only look (a simulation or a dry run) unless the request asks them to run for real. A preview counts as a read. |

## The six kinds

| Kind | Covers |
|---|---|
| **Reads** | Looking at systems, code and data. |
| **Changes** | Creating or editing objects, tasks and settings. |
| **Deletions** | Deleting objects, apps or services. |
| **Releases and promotions** | Releasing transports, importing them, pushing apps: changes moving toward production. |
| **Access changes** | Roles, users, permissions and credentials, in SAP and in Adri. |
| **Calls to outside services** | Web requests and other systems. |

A tool from a third-party MCP server that Adri knows nothing about counts as a **Deletion** unless you say otherwise, because that is the worst it could do.

## The steps

1. **Adri names the action.** For SAP it also names the single operation and its route.
2. **Every rule that is on, whose picks fit the call and whose conditions hold, applies.**
3. **The strictest outcome wins:** Refuse, then Needs approval, then Ask the requester to confirm, then Allow.
4. **If no rule applies, the default for the action's kind decides.**

Because the strictest outcome wins, an **Allow** rule never overrides a stricter rule. To make an exception, put it in the stricter rule's conditions: "Releases need approval **only when** the system is production", not a separate "Releases on development are allowed".

## Conditions

A rule's **Only when** conditions test facts about the call, for example:

- the SAP system's **landscape role** (development, quality assurance, production, sandbox, or other), from **Context Engine › Systems**;
- the transport's **owner** and whether it belongs to someone else;
- who asked: their **roles** or their SAP user;
- which **agent** and which **client** (web, VS Code, workflow, MCP);
- whether the conversation **read outside content** (web pages, uploaded files, third-party tools) before the call.

### When Adri cannot tell

Sometimes a fact is unknown: a system without a landscape role, or a transport Adri cannot look up. Then Adri assumes the worst:

- for a rule that refuses, asks or waits for approval, an unknown fact **counts as matching**;
- for an Allow rule, it **does not match**.

So a release from a system with no landscape role is treated as a release toward production. Give every system a role under **Context Engine › Systems** to avoid surprises.

## When nobody can confirm

**Ask the requester to confirm** needs a person in a chat. When the call comes from somewhere that cannot show a card (a workflow step, an outside agent over MCP), it becomes **Needs approval** with the project's default approval flow, or is refused when the project has none.

Scripts the agent runs in the code sandbox never wait: an action that would ask or need approval is refused there, and the agent is told to call the tool directly so the request can be made.

## If Adri cannot check the policy

If something goes wrong while Adri checks the policy, the call is refused ("The action policy could not be checked; nothing was run"), unless it is a read. A request is never approved because something failed.
