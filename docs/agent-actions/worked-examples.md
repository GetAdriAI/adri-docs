---
title: Worked examples
description: Six common setups, step by step.
---

# Worked examples

## 1. Releases to production need an approver

**Goal:** agents may release transports on development systems, but a release toward production waits for an approver.

1. In the draft, under **Add a common rule**, select **Add** on *Releases toward production need approval*.
2. Read the rule: it covers *Release a transport request or task* only when the system's landscape role is `prd` or unknown (`other`), and it needs approval by the default flow. See [Write a policy](./set-up/write-a-policy.md#4-read-a-rule-part-by-part).
3. **Save draft**, then on **Simulate** try *Release a transport request or task* with landscape role *Production*. The **Saved draft** column says *Needs approval*.
4. Activate with a reason. From then on, a release toward production shows **Waiting for approval** in the chat and appears in the approvers' **Approvals**.

Make sure every system has a landscape role under **Context Engine › Systems**; a system without one counts as production.

## 2. Agents never delete dictionary objects

**Goal:** no agent may delete SAP development objects.

1. The tempting way: search `ddic.delete_object`, tick that one operation, and choose **Refuse**. The editor warns that only ADT is covered, and that 44 enabler operations of the same action are not (see [Two routes into SAP](./learn/two-routes-into-sap.md)).
2. Select **Use the whole action**. The rule now covers *Delete SAP development objects* on every route, which is the same as the common rule *Agents never delete SAP objects*.
3. Write the reason the agent is told ("Dictionary deletions go through the CAB."), then save and activate.

If you really mean one route only, keep the single operation and accept the warning; the other route then gets the Deletions default.

## 3. Confirm before running code

**Goal:** scripts run only after the person the agent works for agrees.

1. Add the common rule *Confirm before running code*.
2. Activate. The next time the agent wants to run a script, the chat shows **Your confirmation** with **Confirm** and **Decline** (see [What members see in the chat](./use/in-the-chat.md)).

## 4. Hold every deletion for approval

**Goal:** anything that deletes, in SAP, BTP, Cloud Foundry, files or elsewhere, waits for an approver.

1. Select **Add a rule**, name it "Deletions need approval", open **Add actions** and tick the kind **Deletions**. Its actions show grey ticks, including ones Adri adds later.
2. Choose **Needs approval** and the flow (or leave the default flow).
3. Optionally set the **Deletions** default to *Needs approval* too, so nothing slips through.
4. Simulate a deletion, then activate. The requester sees **Waiting for approval**; the approver sees the exact call and decides.

## 5. An outage needs a quick transport

**Goal:** during an incident, an agent must release a fix without waiting for the usual approval.

1. On **Emergency access**, enter the reason (the incident), the actions (`sap.transport.*`), the systems, who it covers, and the hours (at most 4). Select **Open break-glass window**.
2. During the window, the covered calls go ahead, except rules marked *Emergency access cannot skip this rule*.
3. Afterwards the window stays listed with every call made under it, and someone it didn't cover reviews it. See [Emergency access](./use/emergency-access.md).

## 6. Read-only agents for a sensitive project

**Goal:** agents may look, never change.

1. Under **Start from a template**, choose *Read-only agents*: reads run, everything else is refused.
2. Review the rules in words, save, simulate a change (it should say *Refused*), and activate.
