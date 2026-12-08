---
title: Approvers and the Change Approver role
description: Give people the Change Approver role, set up authenticator apps, and know who may never approve.
---

# Approvers and the Change Approver role

Anyone an approval flow names can approve, by role, group or name. Most flows name the **Change Approver** role, so the usual setup is to give that role to the people who decide.

> In every screenshot, the red box shows where to focus.

## 1. Give someone the Change Approver role

1. Go to **Project settings › Members**.
2. In the person's row, select the **Roles** button (the shield) and tick **Change Approver**, then **Save roles**.

![The roles of a member](/img/agent-actions/approvers/2.png)

Their row now shows **Change Approver**. A warning next to it, **No authenticator app**, means they haven't set one up yet:

![A Change Approver without an authenticator app](/img/agent-actions/approvers/1.png)

If your company manages people through SCIM, an identity-provider group can grant the role instead (see [SCIM Provisioning](../../security-and-access/scim-provisioning.md)), or a flow can name the group directly.

## 2. Set up an authenticator app

Flows can ask approvers for a code from an authenticator app, by default for production systems. The first time an approver needs one, Adri shows a QR code to scan with any authenticator app (Google Authenticator, Microsoft Authenticator, 1Password and others) and recovery codes to keep. A code stays good for 10 minutes, so several decisions in a row need only one.

The same code protects opening an emergency window and activating a change that loosens the policy.

## Who may never approve

- **The requester**, always: nobody approves their own agent's request.
- **The person who wrote the custom agent**, when the flow says so.
- **The person who activated the policy**, when the flow says so.
- **Someone who already decided an earlier step** of the same request.

While the "Two strict rules are off" banner shows, Admins are exempt from the first rule: they may approve their own requests, and one Admin approval answers every step.

## What approvers see

Approvers see the **request**, never the conversation: the action in plain words, the exact call with its arguments, what the conversation read from outside Adri and SAP before asking, and who else decides. Passwords, keys and tokens in the arguments are masked. See [Approve or deny requests](../use/approve-requests.md).
