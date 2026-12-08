---
title: Agent Actions
description: Decide what Adri's agents may do in your SAP systems and other tools, which actions wait for a person, and who decides.
---

# Agent Actions

**Agent Actions** lets you decide what Adri's agents may do in your project: in your SAP systems, in BTP, in Kanban, in the code sandbox and in third-party tools. Every time an agent is about to act, Adri checks your project's **policy** first, and the policy gives one of four answers:

| Outcome | What happens |
|---|---|
| **Allow** | The agent goes ahead. |
| **Ask the requester to confirm** | The person the agent works for confirms it in the chat. Nothing runs until they select **Confirm**. |
| **Needs approval** | An approval flow decides. The request waits in **Approvals** for the people you named; once approved, the action runs. |
| **Refuse** | The agent is told no, with your reason, and passes it on. |

It applies to every agent and every way of reaching one: the code agent on the web and in VS Code, custom agents, the research agent, sub-agents, Kanban task agents, workflows, and outside agents such as Claude Code connected through the Adri MCP server. Scripts the agent runs in the code sandbox cannot wait for a person, so for them an action that would ask or wait is refused.

You find it under **Project settings › Agent Actions**.

![The Agent Actions page and its five tabs](/img/agent-actions/index/1.png)

> In every screenshot, the red box shows where to focus.

:::tip The one thing to remember
A rule covers what you pick. To stop or hold something, pick the **action** ("Delete SAP development objects") or a whole **kind** ("Deletions"), not a single SAP operation: the same change can often reach SAP another way. [Two routes into SAP](./learn/two-routes-into-sap.md) explains why.
:::

## Who does what

| Person | Does |
|---|---|
| **Policy managers**: Admins, or the Project Owner while the project has no Admin | Write the policy, choose who approves, activate changes, open emergency windows and read the audit trail. |
| **Approvers**: usually members with the **Change Approver** role | Decide requests under **Approvals › Waiting for you**. |
| **Members** | Work with agents as usual. When the policy asks, they confirm in the chat, or wait for an approval and are told when it is decided. |

## With no policy

A project with no active policy behaves as it always has: agents may do whatever their modes allow. Nothing changes until a policy manager activates a policy.

## "Two strict rules are off for now"

While this banner shows on the Agent Actions page, two safeguards are switched off for every project:

- **Separation of duties.** Admins may approve their own agents' requests, one Admin approval answers every step of a flow, and a change that loosens the policy activates without a second Admin's review.
- **Authenticator codes.** Nothing asks for a code from an authenticator app.

When your organisation turns them on, the banner goes away, and the behaviour these pages describe for approvers, reviews and codes applies.

## Where to go next

**Learn**
- [How a decision is made](./learn/how-decisions-are-made.md)
- [Two routes into SAP](./learn/two-routes-into-sap.md)

**Set up** (policy managers)
- [Write a policy](./set-up/write-a-policy.md)
- [Choose what a rule covers](./set-up/choose-what-a-rule-covers.md)
- [Defaults and approval flows](./set-up/defaults-and-approval-flows.md)
- [Approvers and the Change Approver role](./set-up/approvers.md)
- [Test and activate a policy](./set-up/test-and-activate.md)
- [Policy templates](./set-up/templates.md)

**Use**
- [Approve or deny requests](./use/approve-requests.md)
- [What members see in the chat](./use/in-the-chat.md)
- [Change plans](./use/change-plans.md)
- [Emergency access](./use/emergency-access.md)
- [Third-party MCP tool changes](./use/mcp-tool-changes.md)
- [Audit trail and export](./use/audit-trail.md)

**Examples**
- [Worked examples](./worked-examples.md)
