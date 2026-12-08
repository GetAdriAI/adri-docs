---
title: Emergency access
description: Open a short, recorded break-glass window so covered work can go ahead without waiting for approval during an outage.
---

# Emergency access

During an outage, waiting hours for an approver isn't an option. An **emergency window** (also called break-glass) lets chosen people go ahead without approval for a short time, with every call recorded and reviewed afterwards.

> In every screenshot, the red box shows where to focus.

## Before you start

- You are a **policy manager**.
- The policy allows emergency windows (**More settings** in the draft; on by default, up to 4 hours).

## 1. Open a window

Go to **Project settings › Agent Actions › Emergency access** and fill in **Open a window**:

- **Reason**: required. An incident or ticket number helps the review.
- **Actions**: action ids or patterns, separated by commas, such as `sap.transport.*`.
- **Systems**: system ids; empty covers every system.
- **Who it covers**: people, or everyone in chosen groups from your identity provider who is in the project.
- **Hours**: at most the policy's limit.

Select **Open break-glass window**. When your organisation has authenticator codes turned on, Adri asks for one first.

![Opening a two-hour window for transport actions](/img/agent-actions/emergency-access/1.png)

## While it is open

- For covered people, actions and systems, **Needs approval becomes Allow**.
- **Refuse** rules still refuse, and **Ask the requester to confirm** still asks.
- Rules marked **Emergency access cannot skip this rule** still need approval.
- Every policy manager and Change Approver is emailed when it opens, and every call made under it is recorded.

A window **cannot be extended**. A longer emergency opens a new window with a new reason, which notifies everyone again. The person who opened it, or any policy manager, can close it early.

## Afterwards: the review

When the window closes, a review lands in **Approvals › Waiting for you** for a policy manager or Change Approver who neither opened it nor was covered by it. They see every call made under the window and mark it **accepted** or **raised** for follow-up, with a comment. Daily reminders continue until it is reviewed. If nobody else is eligible, the opener reviews it and the window is marked self-reviewed.

Every window stays listed under **Windows**, with its calls and its review.
