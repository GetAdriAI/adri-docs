---
title: Test and activate a policy
description: Simulate a draft, try it in log-only mode, save, and activate it with a reason.
---

# Test and activate a policy

> In every screenshot, the red box shows where to focus.

## 1. Save the draft

At the end of the draft, **Save draft** keeps your changes without affecting agents. **Discard changes** drops unsaved edits. Unsaved changes are marked, and the page warns you before you leave.

![Save draft, the reason, and Activate draft](/img/agent-actions/test-and-activate/1.png)

## 2. Simulate

On the **Simulate** tab, pick actions an agent might take, optionally a system and its landscape role, and select **Simulate**. Each row shows what the **saved draft** and the **active policy** would decide, and which rule decided. **Nothing runs and nothing is recorded.**

![Simulate: a release to production needs approval; creating a transport and deleting objects are allowed](/img/agent-actions/test-and-activate/3.png)

- Simulate reads the **saved** draft. Save first, then simulate.
- Facts you don't state count as unknown, and unknown counts against the call (see [When Adri cannot tell](../learn/how-decisions-are-made.md#when-adri-cannot-tell)). In the example, the release to production names "Releasing someone else's transport" because Simulate can't know who owns the transport.
- For exact checks, **Simulate exact tool calls (JSON)** takes the calls an agent would make.

## 3. Try it on real work: log only

**Switch to log only** (under the active policy) records what the policy *would* have decided without stopping anything. The **Activity** tab then counts, per rule, how often it would have refused, asked or held a call. Use it to try a big change on real work first.

![Switch to log only](/img/agent-actions/test-and-activate/2.png)

Switching to log only loosens the policy, so it follows the same review as any loosening change (below).

## 4. Activate

Write a **Reason for the change**, then select **Activate draft**. The reason goes into the audit trail.

- **A change that only tightens the policy activates at once**: new rules that refuse, ask or need approval, stricter defaults, lower limits, longer retention, extra approval steps.
- **Anything else loosens it**: removing or editing a rule, relaxing a default, adding an Allow. A loosening change waits for **another policy manager's review**. They see who wrote it, your reason and every rule it adds, removes or changes, and approve or reject it under **Approvals › Waiting for you**. You can withdraw it while it waits.
- **A project with one policy manager** has nobody to review. There the change activates on your confirmation, and the audit trail marks it unreviewed.

While the "Two strict rules are off" banner shows, a loosening change activates at once, marked unreviewed.

Every activation becomes a new numbered version. When an approved call is about to run, Adri checks the current policy again: if it now refuses the call, the request is cancelled, and if the policy changed in between, the call is decided again under the new version.
