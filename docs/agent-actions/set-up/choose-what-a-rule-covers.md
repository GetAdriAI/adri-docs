---
title: Choose what a rule covers
description: Use the action picker to pick kinds, actions, patterns and single SAP operations.
---

# Choose what a rule covers

**Add actions** on a rule opens the picker inside the rule's card.

- On the **left** are the six kinds; open one (▸) to see its actions.
- On the **right** are the single SAP operations of the action you choose.
- The line under the search box says how much there is to choose from.

When you're done, select **Done choosing**.

> In every screenshot, the red box shows where to focus.

![The picker: kinds and actions on the left](/img/agent-actions/choose-what-a-rule-covers/1.png)

## What the checkboxes mean

| Box | Meaning |
|---|---|
| empty | Not covered. |
| dash | Partly covered: some actions of this kind, or some operations of this action. |
| tick | Covered by this pick. An action covers its operations on every route, including ones added later; a kind covers all its actions. |
| grey tick | Covered by a broader pick ("via Deletions", "via its action"). Untick the broader pick to change it. |

**Picks add up.** A call that fits any pick matches the rule: ticking "Deletions" and "Release a transport request or task" covers both.

## Pick a whole kind

Tick a kind to cover every action in it, including actions Adri adds later. Its actions then show grey ticks. For example, "Deletions need approval" is one tick on **Deletions**.

## See an action's operations

Select **Operations** next to an action to list its single SAP operations on the right. Filter them by route (**ADT** or **enabler**, with counts) and by **Group** (an enabler service or an ADT area). The list shows 100 at a time; **Show more** lists the next page.

If the rule already picks the whole action, its operations show grey ticks ("via its action"):

![The operations of Release a transport request or task](/img/agent-actions/choose-what-a-rule-covers/2.png)

Ticking single operations covers only those calls, on their route. Read [Two routes into SAP](../learn/two-routes-into-sap.md) before you do.

## Search everything at once

The search box finds kinds, actions and single operations together, and counts every match. **Pick all shown by the filters** picks every operation the filters show (up to 500 at once).

![Searching for "delete"](/img/agent-actions/choose-what-a-rule-covers/3.png)

You can also type a **pattern** and add it as typed:

- `sap.transport.*` covers every transport action;
- `mcp:vendor/*` covers every tool of a third-party MCP server named `vendor`;
- an operation id such as `enabler:adtcts#*` offers **Add operation**.

## Quick reference

| Pick | Covers |
|---|---|
| A kind | Every action of that kind, now and later. |
| An action | All its operations on every route, now and later. |
| A pattern | Every action whose id matches (`sap.transport.*`, `mcp:server/*`). |
| A single operation | That exact call on its route only. |
