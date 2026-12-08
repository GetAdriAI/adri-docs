---
title: Defaults and approval flows
description: Set what each kind of action gets when no rule matches, and who decides approval requests, step by step.
---

# Defaults and approval flows

> In every screenshot, the red box shows where to focus.

## When no rule matches

Under **When no rule matches**, each kind of action has a default outcome for actions no rule covers. Below them, choose the approval flow to use when a rule or default says **Needs approval** without naming one.

![Defaults per kind, and the default approval flow](/img/agent-actions/defaults-and-approval-flows/1.png)

A new policy allows everything by default, which is how Adri behaved before you had a policy.

:::tip Recommended
Don't leave **Deletions**, **Releases and promotions** or **Access changes** on Allow. A stricter default catches anything a rule misses, including actions Adri adds later.
:::

## Approval flows

An approval flow says who decides, step by step. Steps run in order: step 2 opens only when step 1 is approved.

### Each step

For each step, choose:

- **Who approves**: anyone with one of the chosen **roles** (for example Admin or Change Approver), people in chosen **groups from your identity provider** (pushed by SCIM), or named **people**.
- **How many must approve**: any one of them, all of them, or a number.
- **Wait for a decision (hours)**, and what happens **if nobody decides**: the request expires, or it moves to the next step. A request is never approved because nobody answered.
- **Remind after (hours)**: approvers who haven't answered get one daily reminder email. Empty means no reminder.

![A flow's first step](/img/agent-actions/defaults-and-approval-flows/2.png)

One person decides at most one step of a request, so a two-step flow always means two people. If a step has nobody left who may decide (everyone is excluded, or already decided an earlier step), the request fails at once rather than waiting.

### The whole flow

![Settings for the whole flow](/img/agent-actions/defaults-and-approval-flows/3.png)

| Setting | Choices |
|---|---|
| **Approvers must comment** | To deny (default), Always, or Never. |
| **Code from an authenticator app** | For production systems (default), Always, or Never. "Production" means a system whose landscape role is production, other or unknown, and every access change. |
| **A request expires after (hours)** | Default 72. An expired request never runs. |
| **Once approved** | **Adri runs it in the background**: Adri runs the approved call at once, as the requester, even if nobody has the chat open. Where Adri can't do that (a tool that runs in VS Code, or an SAP system you sign in to in the browser), it hands the call back and the agent makes it the next time the conversation is open. **The agent makes the call again**: always hand it back. |
| **Who may never approve** | The requester (always), and optionally whoever wrote the custom agent and whoever activated this policy. |

The approved call runs **exactly as it was approved**: the same tool with the same arguments, once. If the agent tries anything different, that is a new request.

## More settings

Under **More settings** at the end of the draft:

| Setting | Default |
|---|---|
| Enforce the rules, or only record what they would decide (log only) | Enforce |
| A new third-party MCP tool: trust it the first time, or hold it for review | Trust the first time; see [MCP tool changes](../use/mcp-tool-changes.md) |
| Open requests per conversation, at most | 5 |
| Open requests per person, at most | 20 |
| Requests per person per hour, at most | 30 |
| Keep the audit trail (days) | 2,555 (seven years); at least 365 |
| Emergency windows, and how long one lasts at most (hours) | Allowed, 4 hours |

A request over a limit is refused with a plain message ("Too many actions are waiting for approval"), and policy managers are emailed, at most once a day per person.
