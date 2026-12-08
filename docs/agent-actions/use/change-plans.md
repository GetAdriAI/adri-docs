---
title: Change plans
description: Several governed steps approved once, then run in order, stopping at the first failure.
---

# Change plans

Some work needs several governed actions in a row: create a transport, add objects to it, then release it. As separate requests they would arrive one by one, in no clear order. A **change plan** puts them together: the approver sees every step at once and approves once.

## How it works

1. When a task needs more than one governed change, the agent **proposes a plan**: a title, the reason, and up to 20 ordered steps, each a tool call with its arguments.
2. Adri checks every step against the policy:
   - if any step is **refused**, the whole plan is refused, with that step's reason;
   - if no step needs confirmation or approval, the agent simply makes the calls;
   - otherwise the plan becomes **one request**, decided by every approval flow its steps need, each once.
3. Approvers see the steps as a numbered list under **Approvals**. A value one step takes from an earlier one (the transport number created in step 1, say) shows as "set by step 1".
4. Once approved, the steps **run in order**, exactly as shown. Adri **stops at the first failure** and runs nothing after it.
5. The agent is told what ran, what failed and what did not run, so it can propose a fix.

Nothing is rolled back automatically. Releases and deletions are never retried on their own.

## Members

Members don't do anything different: the agent chooses a plan when it fits, and the chat shows one request for the whole plan. Cancel it like any other request.
